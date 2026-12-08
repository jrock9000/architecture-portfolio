# EspeciallyMe: AI fashion and global tailor marketplace (retired)

EspeciallyMe was an AI fashion platform. Users captured their body measurements with guided diagrams, got outfit advice from an AI stylist based on their role, workplace and event, and planned the week from their own closet. They could also post a custom garment job to a global tailor marketplace, where vendors bid and payment was held in escrow. It had a mobile-first Next.js web app, a React Native (Expo) phone app and a TypeScript Fastify API, and it ran as an OCP tenant. The site has been taken down, but the code remains.

This view leaves out hostnames, addresses and credentials.

## System view

```mermaid
flowchart TB
    classDef client fill:#065f46,stroke:#34d399,color:#fff
    classDef api fill:#1e3a8a,stroke:#60a5fa,color:#fff
    classDef ai fill:#7c2d12,stroke:#fb923c,color:#fff
    classDef data fill:#5b21b6,stroke:#a78bfa,color:#fff
    classDef ocp fill:#374151,stroke:#9ca3af,color:#fff

    subgraph CL["Clients"]
        WEBC["Web app<br/>Next.js, mobile-first"]
        MOB["Phone app<br/>React Native / Expo,<br/>native camera for closet photos"]
    end

    subgraph API["EspeciallyMe API (Fastify, TypeScript)"]
        AUTH["Auth + profile"]
        MEAS["Measurements<br/>guided capture, validation,<br/>casual / formal / athletic fits"]
        STY["AI stylist<br/>context engine: role, work setting,<br/>event, style preference"]
        CLO["Dress Me<br/>closet items, weekly plans,<br/>gap analysis"]
        MKT["Tailor marketplace<br/>job posting, vendor bids, reviews"]
        COM["Commerce<br/>quick buy, ordering, checkout"]
        ADM["Admin + audit log"]
    end

    subgraph AIL["AI layer"]
        OCL["Styling provider<br/>OpenClaw agent client<br/>(mock provider for tests)"]
        GOV["OCPSH + LLM router + guardrails"]
    end

    subgraph OCPS["Shared OCP services (client libraries)"]
        ESC["Escrow"]
        PAYS["Payments<br/>adaptive gateway: Stripe, BNPL"]
        MSG["Messaging + notifications"]
        VID["Video sessions<br/>(tailor consultations)"]
    end

    subgraph DAT["Data + events"]
        PG[("Postgres<br/>users, measurements, closet,<br/>styling, marketplace, payments")]
        OUT[["Event outbox with retry"]]
        KAF[["Kafka<br/>domain events"]]
        MED[("Media storage<br/>garment + body images")]
    end

    WEBC & MOB --> AUTH
    WEBC & MOB --> MEAS & STY & CLO & MKT & COM
    STY --> OCL --> GOV
    CLO --> OCL
    MKT --> ESC
    COM --> PAYS
    MKT --> MSG
    MKT --> VID
    AUTH & MEAS & STY & CLO & MKT & COM & ADM --> PG
    MEAS & STY & CLO & MKT & COM --> OUT --> KAF
    CLO --> MED

    class WEBC,MOB client
    class AUTH,MEAS,STY,CLO,MKT,COM,ADM api
    class OCL,GOV ai
    class PG,OUT,KAF,MED data
    class ESC,PAYS,MSG,VID ocp
```

## Marketplace flow

```mermaid
sequenceDiagram
    autonumber
    participant U as Customer
    participant E as EspeciallyMe API
    participant V as Tailor vendors
    participant X as OCP escrow
    participant P as Payments

    U->>E: Post custom job (garment, fit profile, budget)
    E-->>V: Job published (event)
    V->>E: Bids
    U->>E: Accept bid
    E->>P: Charge (card or BNPL)
    P-->>X: Funds held in escrow
    V->>U: Video consultation, then delivery
    U->>E: Confirm + review
    E->>X: Release to vendor
```

## Engineering practices shown

- Repositories and providers sit behind interfaces, so styling and payment providers can be swapped and tests run against mocks or an in-memory Postgres-compatible adapter.
- The outbox pattern makes domain events reach Kafka reliably, with retries.
- Shared platform capabilities (escrow, payments, messaging, video) are used through OCP service clients instead of being rebuilt in each product.
