# Genie Marketing: an agent-run marketing agency on OCP

[geniemarketing.us](https://geniemarketing.us) sells done-for-you marketing to small businesses. An owner answers a three-minute intake. From there, agents research the market, write a one-page plan, and produce posts, ads, emails and short videos from the owner's own brand files. Agents also schedule and report on the work. Nothing goes live without owner approval. Genie runs the OCPMA agency engine as its own OCP tenant, and it was cut over to production in November 2026.

This view leaves out the hosting provider, internal hostnames, addresses and credentials.

## System view

```mermaid
flowchart TB
    classDef edge fill:#065f46,stroke:#34d399,color:#fff
    classDef app fill:#1e3a8a,stroke:#60a5fa,color:#fff
    classDef agent fill:#7c2d12,stroke:#fb923c,color:#fff
    classDef data fill:#5b21b6,stroke:#a78bfa,color:#fff
    classDef ops fill:#374151,stroke:#9ca3af,color:#fff

    O([Business owner]) --> CDN["CDN / WAF + tunnelled ingress"]
    ST([Agency staff]) --> CDN
    CDN --> WEB["Branded web app<br/>intake, my campaigns, resume a case"]

    subgraph TEN["Genie tenant namespace"]
        WEB --> IAPI["Intake API (2 replicas)<br/>signed images"]
        WEB --> MAPI["Agency / marketing API<br/>campaigns, plans, drafts, revisions"]
        IAPI --> Q[["Brief queue<br/>(no duplicate dispatch)"]]
        Q --> DISP["Dispatcher worker<br/>(singleton)"]
        MAPI --> BROK["Social account broker<br/>owner-consented OAuth"]
        UP["Brand-file intake<br/>quarantine, malware scan,<br/>encrypted object storage"]
        WEB --> UP
    end

    subgraph AGT["Agent pipeline (OCPMA engine)"]
        R1["Research<br/>market + competitors,<br/>sources cited"]
        R2["Plan<br/>who, offer, message,<br/>channel, timing"]
        R3["Create<br/>posts, ads, emails, video"]
        R4["Schedule + report"]
        POL{{"Campaign policy gate<br/>staff-activated per tenant"}}
    end

    DISP --> POL
    POL -- active --> R1 --> R2 --> R3
    R3 --> APR{{"Owner approval"}}
    APR -- approved --> R4
    R4 --> BROK

    subgraph PLT["Shared OCP services"]
        IDP["Keycloak<br/>owner, member + staff identities,<br/>signed business claims"]
        GOV["OCPSH + LLM router + guardrails"]
        MAIL["Email<br/>inbound routing, sender-restricted<br/>SMTP relay, SPF / DKIM / DMARC"]
        PAY["Stripe checkout"]
    end

    subgraph DAT["Data"]
        PG[("Postgres<br/>per-business credentials + RLS,<br/>audit history")]
        OBJ[("Encrypted object storage")]
    end

    WEB -.-> IDP
    MAPI -.-> IDP
    R1 & R2 & R3 --> GOV
    IAPI --> MAIL
    WEB --> PAY
    IAPI & MAPI & DISP --> PG
    UP --> OBJ

    OBS["Ops: Argo CD sync waves, Jaeger traces,<br/>route and DNS probes every minute,<br/>restore drills per business"] -.-> TEN

    class CDN edge
    class WEB,IAPI,MAPI,DISP,BROK,UP app
    class R1,R2,R3,R4,POL,APR agent
    class PG,OBJ,Q data
    class IDP,GOV,MAIL,PAY,OBS ops
```

## Customer journey

```mermaid
sequenceDiagram
    autonumber
    participant O as Owner
    participant W as Genie web
    participant I as Intake API
    participant M as Email
    participant D as Dispatcher
    participant A as Agents
    participant S as Staff

    O->>W: Answer intake (about 3 min)
    W->>I: Submit brief
    I->>M: Send verification link
    M-->>O: Branded email
    O->>W: Verify, return later, resume the same case
    I->>D: Queue brief once
    S->>D: Review + activate campaign policy
    D->>A: Research, plan, create
    A-->>W: Drafts for this business only
    O->>W: Download, request revision or approve
    W->>A: Revision or approved schedule
    A-->>O: Posts go out, reports follow
```

## Engineering practices shown

- Every release ships as a signed image through GitOps waves, with acceptance evidence recorded for each change.
- Isolation is tested, not assumed. In tests, two separate businesses can each recover only their own brief, and anonymous or cross-business reads are refused.
- Cutover rehearsed on restored data: record counts and attachments reconciled, one system accepting new work per case, rollback ready.
