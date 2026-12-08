# PMITY Tech Institute: how the platform builds and runs itself

All of pmity.com is produced by the PMITY AI module studio and runs on OCP: the course pages, topic modules, labs, narration, video and instructor sessions. The studio uses only open source tools. This view leaves out the hosting provider, addresses, domains other than pmity.com, and secrets.

## From upload to published course

```mermaid
flowchart LR
    classDef in fill:#374151,stroke:#9ca3af,color:#fff
    classDef studio fill:#7c2d12,stroke:#fb923c,color:#fff
    classDef check fill:#065f46,stroke:#34d399,color:#fff
    classDef out fill:#1e3a8a,stroke:#60a5fa,color:#fff

    subgraph IN["Uploads"]
        D[Documents]
        TX[Text / notes]
        V[Voice recordings]
        VID[Video]
    end

    subgraph ST["PMITY AI module studio (open source tools)"]
        SC["Scribe<br/>transcribe + structure"]
        DOC["Document builder<br/>concepts, steps, labs,<br/>Teach this, interview questions"]
        VOX["PMITY Voice<br/>narration in the author's cloned voice"]
        VG["Video + animated<br/>course boards"]
        FMT["Course format engine<br/>topic modules, pages, kit, guide"]
    end

    subgraph QA["Release gate: nothing ships unless every check passes"]
        C1["Term + prompt checks<br/>every concept defined first"]
        C2["Lab check<br/>every command and output<br/>matches a real VM run"]
        C3["Voice check<br/>transcribe narration,<br/>score vs script, pass at 0.90 or higher"]
    end

    subgraph OUT["Published on OCP"]
        SITE["pmity.com<br/>course pages + topic modules"]
        VM["Class VM image<br/>+ student kit"]
        INS["PMITY AI Instructor<br/>live sessions"]
    end

    D & TX & V & VID --> SC --> DOC --> FMT
    DOC --> VOX --> FMT
    DOC --> VG --> FMT
    FMT --> C1 --> C2 --> C3
    C3 --> SITE
    C3 --> VM
    C3 --> INS

    class D,TX,V,VID in
    class SC,DOC,VOX,VG,FMT studio
    class C1,C2,C3 check
    class SITE,VM,INS out
```

## How a live AI Instructor session runs

```mermaid
sequenceDiagram
    autonumber
    participant S as Student (pmity.com)
    participant P as PMITY web app
    participant OM as OCPMA (orchestration)
    participant SH as OCPSH + Skill Hub
    participant I as PMITY AI Instructor
    participant VX as PMITY Voice
    participant L as Lab environment
    participant DB as Postgres (per-tenant RLS)

    S->>P: Start module
    P->>OM: Session request
    OM->>SH: Admit course + bind instructor skills
    SH-->>OM: Admission + execution envelope
    OM->>I: Run session (state machine)
    loop Each lesson step
        I->>VX: Narrate step
        VX-->>S: Audio in the author's voice
        S->>L: Run the command
        L-->>I: Observed output
        I->>I: Compare with expected result
    end
    I->>SH: Outcome + evidence
    SH->>DB: Signed outcome record
    SH-->>P: Receipt, progress saved
```

## Where PMITY sits on OCP

```mermaid
flowchart TB
    U([Students, instructors, institutions]) --> EDGE["Edge<br/>CDN/WAF, gateway, Keycloak sign-in"]
    EDGE --> WEB["PMITY web app<br/>(OCP tenant)"]
    WEB --> AG["Agent plane<br/>OCPMA, OCPSH, Skill Hub, AI Instructor"]
    WEB --> ST["Module studio<br/>scribe, docs, voice, video"]
    AG --> AI["AI plane<br/>LLM router (OpenAI, Claude, Llama, DeepSeek),<br/>guardrails, RAG"]
    ST --> AI
    WEB & AG & ST --> DATA["Data<br/>Postgres, Kafka/NATS, MinIO"]
    OPS["GitOps + signed images + observability"] -.-> WEB & AG & ST
```
