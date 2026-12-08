# Netsh: a trust layer between AI agents and infrastructure

Netsh is written in Rust. Agents and people reach servers only through scoped, short-lived tokens and phone approvals. Every agent action is checked against what the kernel actually observed. Memory is grounded in evidence: an agent cannot record a fact until a kernel or telemetry trace confirms the effect. The software is built and is now in testing on mobile and real hosts.

## Distributed layout

```mermaid
flowchart LR
  subgraph clients["Clients"]
    phone["Phone PWA<br/>passkey, approvals, kill switch"]
    laptop["Enrolled laptop<br/>netsh CLI"]
    other["Any other computer<br/>view and request only"]
    agents["AI agents<br/>planner, executors, verifier"]
  end

  subgraph control["Control plane (standalone VM)"]
    ctl["netsh-control<br/>sign-up, passkeys, approvals,<br/>Biscuit token minting, audit"]
    raft[("openraft log<br/>ACLs, revocations, approvals")]
    mcp["MCP endpoint per workspace<br/>context injection, caching"]
    cases["Case engine and<br/>autonomy ladder L0 to L4"]
  end

  subgraph relays["Relays (multi-region, GeoDNS)"]
    relay["netsh-relay<br/>forwards ciphertext only"]
  end

  subgraph net["Customer network (outbound 443 only, no inbound ports)"]
    gw["Gateway node<br/>netsh-connector + host agent"]
    subgraph node["Each node"]
      ha["netsh-host-agent<br/>unprivileged, MCP tools,<br/>PTYs, fact collection"]
      helper["Privileged helpers<br/>root session helper,<br/>CAP_BPF and CAP_PERFMON"]
      obs["Kernel observation<br/>eBPF via Aya, bpftrace, DTrace,<br/>ETW on Windows"]
      edge[("redb edge store<br/>single writer per node")]
    end
  end

  subgraph data["Data layer"]
    kafka[("Kafka log<br/>keyed tenant_id:node_id, RF 3")]
    streams["Kafka Streams processors<br/>ingest-validator, claim-effect,<br/>case-grouper, case-engine"]
    ktables[("KTables<br/>node state, tool cache, summaries")]
    pg[("Postgres projections<br/>facts, observed graph, pgvector")]
    blobs[("Blob store<br/>content-addressed media")]
    otel["OTel Collector"]
    jaeger["Jaeger v2"]
  end

  phone -- "passkey, approve" --> ctl
  laptop -- "link code approved on phone" --> ctl
  other -. "every change approved on phone" .-> ctl
  ctl --> raft
  ctl -- "scoped, session-bound Biscuit" --> laptop
  agents --> mcp
  mcp --> cases
  cases -- "push, content-free" --> phone

  laptop == "QUIC, end to end encrypted" ==> relay
  mcp == "signed requests" ==> relay
  relay ==> gw
  gw -- "verifies every request,<br/>forwards streams" --> ha
  raft -. "revocations, kill switch" .-> gw
  ha --> helper
  helper --> obs
  obs -- "effects, trace IDs" --> ha
  ha --> edge

  edge -- "sync on reconnect" --> kafka
  otel --> kafka
  otel --> jaeger
  kafka --> streams
  streams --> ktables
  streams --> pg
  streams -- "verification results, cases" --> cases
  kafka -- "hash only" --> blobs
  ktables -- "context assembly" --> mcp
  pg -- "context assembly" --> mcp
```

## Key design points

- **Secure fabric:** passkey sign-in, Biscuit tokens bound to a session key and scoped per task (minutes long), a QUIC mesh on self-hosted relays that carries ciphertext only, and nodes that open no inbound ports. A kill switch is enforced at the gateways.
- **Kernel observation:** eBPF through Aya (pure Rust), bpftrace and DTrace on Linux, and ETW on Windows. Each run is time-boxed and CPU-budgeted, and its kernel events are joined to OpenTelemetry traces by trace ID.
- **Distributed memory:** Kafka is the permanent log. Each node writes facts about itself into a local redb store, as the only writer for that node. KTables hold the latest state, and Postgres with pgvector serves the projections. Ordering uses hybrid logical clocks (HLC), there are no distributed transactions, and openraft holds ACLs and revocations, because memory may be eventually consistent but revocation may not.
- **Anti-hallucination rules:** agent statements stay claims until effects confirm them. Gateways require citations for statements about system state. Content read from files, logs or web pages is tainted and never becomes an instruction.
- **Agent runtime:** a planner with no execution rights, executors that each hold one scoped token per step, and a read-only verifier from a different model family. Specs compile into probes and eval cases. Autonomy is earned per action class, based on a verified track record.
