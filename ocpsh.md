# OCPSH: governed path for every agent action on OCP


## Request flow

```mermaid
sequenceDiagram
    autonumber
    participant A as Agent (OpenClaw / PMITY Instructor)
    participant AD as Compatibility adapter
    participant IB as Workload identity broker
    participant SH as OCPSH
    participant HU as Human approver
    participant R as Shared LLM router
    participant G as NeMo Guardrails
    participant M as Model provider (OpenAI, Claude, Llama, DeepSeek)

    A->>AD: Request (tool or model call)
    AD->>IB: Exchange projected pod JWT (RFC 8693)
    IB-->>AD: Short-lived tokens, server-derived tenant + subject
    AD->>SH: Admission against tenant binding + tool policy
    SH-->>AD: Execution envelope (lease + fencing token)
    opt Action needs approval
        SH->>HU: Suspend, store encrypted payload, request approval
        HU-->>SH: Approve (decided_by, role, evidence_ref)
        SH-->>AD: Resume with one-time assertion, digest re-checked
    end
    AD->>R: Execute with execution key
    R->>G: Input check
    R->>M: Model call
    M-->>R: Output
    R->>G: Output check
    R-->>AD: Result (buffered)
    AD->>SH: Outcome + evidence
    SH-->>AD: Receipt (record_sha256)
    AD->>AD: Recompute hash, must match
    AD-->>A: Release result
```

## Components

```mermaid
flowchart LR
    subgraph Tenant["Tenant namespace"]
        A[Agent] --> AD[Compatibility adapter]
    end
    subgraph Control["OCP governance plane"]
        IB[Workload identity broker]
        SH["OCPSH<br/>admission, envelopes,<br/>approvals, evidence"]
        SK["Skill Hub<br/>skill catalog + bindings"]
        PG[("Postgres with RLS<br/>tenant bindings, outbox")]
    end
    subgraph Inference["Inference plane"]
        R[Shared LLM router]
        G[NeMo Guardrails]
        M[Model providers]
    end
    AD -- identity --> IB
    AD -- "admit / approve / receipt" --> SH
    SH --- SK
    SH --- PG
    AD -- execution key --> R
    R --> G
    R --> M
    IB -. tokens .-> SH
    IB -. tokens .-> R
```
