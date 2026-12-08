# Husayn Campbell: architecture portfolio

This repo is a public overview of systems I designed and built from bare metal up, meant for reviewers. The production code is private. This repo shows the architecture, with infrastructure details such as providers, hosts, addresses and secrets removed.

## OCP (Onyx Communication Platform)

OCP is a self-hosted, multi-tenant platform on bare-metal k3s. It runs every product below, and it has no hyperscaler dependency.

- GitOps with Argo CD sync waves, signed images (Harbor, Trivy, Kyverno), and full observability (OpenTelemetry, Prometheus, Loki, Jaeger)
- Data: Postgres with per-tenant row-level security, Kafka and NATS, MinIO, Redis
- AI: an LLM router across OpenAI, Claude, Llama and DeepSeek, NeMo Guardrails, and RAG on Kafka Streams and Weaviate
- Diagram: [diagrams/ocp-platform.md](diagrams/ocp-platform.md)

## OCPSH: governance for agent actions

Every agent action on OCP passes through OCPSH:

- Admission against tenant-bound tool policies
- Execution envelopes with leases and fencing
- Approvals that suspend and resume safely
- Hashed outcome and evidence receipts

A workload identity broker sets tenant and actor, so agents can't choose them.

- Diagram: [diagrams/ocpsh.md](diagrams/ocpsh.md)

## PMITY Tech Institute and the AI module studio

The studio is built entirely on open source tools. You upload documents, text, voice or video, and it transcribes them, drafts the documents, narrates in the author's cloned voice and builds finished course modules. It built the whole of [pmity.com](https://pmity.com). Nothing ships until every check passes. Every lab command is checked against a real VM run, and every narration is transcribed and scored against its script: 140 narrations, all scoring at least 0.93.

- Diagram: [diagrams/pmity.md](diagrams/pmity.md)
- Public class VM: [jrock9000/pmity-starter-vm](https://github.com/jrock9000/pmity-starter-vm)

## Netsh: a trust layer between AI agents and infrastructure

Netsh is written in Rust. It gives passkey sign-in, scoped short-lived tokens, a QUIC mesh on self-hosted relays, and an unprivileged host agent that serves MCP tools. Phone approvals and a kill switch are enforced at the gateways. It also provides evidence-grounded distributed memory, where agents can't record a fact until kernel traces confirm the effect. It is now in testing on mobile and real hosts.

- Diagram and design: [diagrams/netsh.md](diagrams/netsh.md)

## Genie Marketing: an agent-run marketing agency

Genie runs the OCPMA agency engine. Agents research the market, write the plan, and produce posts, ads, emails and video from the owner's brand files. Each campaign passes through a staff-activated policy gate and owner approval. Underneath are per-business database isolation, encrypted brand-file intake with malware scanning, owner-consented social account connections, and branded email. Production cutover was in Nov 2026.

- Diagram: [diagrams/genie-marketing.md](diagrams/genie-marketing.md)

## EspeciallyMe: AI fashion and a tailor marketplace (retired)

EspeciallyMe offered guided measurement capture, an AI stylist driven by role and event context, closet planning, and a global tailor marketplace with bidding and escrow. It had Next.js web and React Native mobile apps on a TypeScript API, used OCP's shared escrow, payments, messaging and video services, and sent events to Kafka through an outbox.

- Diagram: [diagrams/especiallyme.md](diagrams/especiallyme.md)

## Products on OCP

Each product was built from bare metal up, with the goal of running autonomously.

| Product | What it is |
| --- | --- |
| [pmity.com](https://pmity.com) | AI and infrastructure learning platform |
| [geniemarketing.us](https://geniemarketing.us) | Done-for-you marketing run by the OCPMA agent |
| [webetucking.com](https://webetucking.com) | Local deals marketplace |
| [blessedloveconnection.com](https://blessedloveconnection.com) | Intentional dating and couples |
| EspeciallyMe | AI fashion and tailor marketplace (retired; see diagram) |
| Buns App | Retired |

The diagrams use [Mermaid](https://mermaid.js.org) and render directly on GitHub.
