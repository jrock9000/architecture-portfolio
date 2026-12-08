# OCP (Onyx Communication Platform): public architecture view

A self-hosted, multi-tenant platform on bare metal that runs six products, with no hyperscaler. This view is safe to share. It leaves out the hosting provider, node names and sizes, addresses, domains, ports and secrets, and it shows each tier as one box rather than its real placement.

## Platform layers

```mermaid
flowchart TB
    classDef edge fill:#065f46,stroke:#34d399,color:#fff
    classDef ctl fill:#1e3a8a,stroke:#60a5fa,color:#fff
    classDef ai fill:#7c2d12,stroke:#fb923c,color:#fff
    classDef data fill:#5b21b6,stroke:#a78bfa,color:#fff
    classDef ops fill:#374151,stroke:#9ca3af,color:#fff

    U([Users and devices]) --> EDGE

    subgraph EDGE["Edge"]
        CDN["CDN / WAF<br/>tunnelled ingress, no open ports"]
        GW["API gateway<br/>Kong"]
        IDP["Identity<br/>Keycloak, OIDC, workload identity"]
    end

    subgraph TEN["Tenant products (one namespace each)"]
        T1[PMITY Tech Institute]
        T2[Genie Marketing]
        T3[WebeTucking]
        T4[Blessed Love Connection]
        T5[EspeciallyMe]
        T6[Buns App]
    end

    subgraph AGT["Agent plane"]
        OCPSH["OCPSH<br/>admission, approvals, evidence"]
        SKH["Skill Hub<br/>skills + tenant bindings"]
        AG["Role agents<br/>SRE, security, marketing, instructor ..."]
    end

    subgraph AIP["AI plane"]
        RT["LLM router<br/>OpenAI, Claude, Llama, DeepSeek"]
        GR[NeMo Guardrails]
        RAG["RAG<br/>Kafka Streams + Weaviate"]
        VOX["Voice + media<br/>open source TTS / transcription"]
    end

    subgraph DAT["Data plane (replicated across nodes)"]
        PG[("Postgres<br/>RLS per tenant")]
        EV[["Kafka + NATS<br/>events"]]
        OBJ[("MinIO<br/>object storage")]
        CACHE[(Redis)]
    end

    subgraph OPS["Operations"]
        GIT["GitOps<br/>Argo CD sync waves"]
        SUP["Supply chain<br/>Harbor, signed images, Trivy, Kyverno"]
        OBS["Observability<br/>OpenTelemetry, Prometheus, Loki, Jaeger, Grafana"]
    end

    CDN --> GW --> TEN
    IDP -.-> GW
    TEN --> AGT
    AG --> OCPSH
    OCPSH --- SKH
    OCPSH --> RT
    RT --> GR
    AG --> RAG
    TEN --> VOX
    TEN --> DAT
    AGT --> DAT
    RAG --> EV
    GIT --> TEN
    GIT --> AGT
    SUP --> GIT
    OBS -.-> TEN
    OBS -.-> AGT
    OBS -.-> AIP

    class CDN,GW,IDP edge
    class OCPSH,SKH,AG ctl
    class RT,GR,RAG,VOX ai
    class PG,EV,OBJ,CACHE data
    class GIT,SUP,OBS ops
```

## Physical shape (sanitized)

```mermaid
flowchart LR
    classDef node fill:#1e3a8a,stroke:#60a5fa,color:#fff
    classDef edge fill:#065f46,stroke:#34d399,color:#fff

    NET([Internet]) --> E["Edge node<br/>tunnel + ingress"]
    subgraph CL["k3s cluster on bare metal"]
        N1["Node A<br/>control + data"]
        N2["Node B<br/>control + data"]
        N3["Node C<br/>archive + data"]
    end
    E <-. "encrypted mesh (WireGuard)" .-> N1
    E <-. mesh .-> N2
    E <-. mesh .-> N3
    N1 <-. mesh .-> N2
    N2 <-. mesh .-> N3
    N1 <-. mesh .-> N3

    class N1,N2,N3 node
    class E edge
```
