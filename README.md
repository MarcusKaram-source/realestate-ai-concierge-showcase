# WhatsApp AI Real Estate Concierge

An always-on WhatsApp concierge for real estate agencies. It answers inbound leads, qualifies intent in Arabic or English, searches live inventory, alerts a sales rep, and books a Cal.com appointment. A private client portal gives each agency its own metrics, property imports, and conversation logs.

## The problem

Ads generate inquiries faster than sales teams can answer them. Leads wait for a reply, intent goes unrecorded, and agents spend their time on conversations that were never qualified. Agencies need a first response that is immediate and consistent, without adding headcount.

## What the system does

- Replies to WhatsApp messages through the official Meta Cloud API, with an optional WAHA transport for local demos.
- Groups rapid messages from one sender into a single conversation turn, then qualifies budget, purpose, and property type through tool calling.
- Searches tenant-scoped inventory and applies a budget buffer before presenting listings.
- Alerts the sales rep with a sanitized lead summary and a direct chat link.
- Books real Cal.com slots only after the lead agrees and supplies a valid email and time.
- Transcribes WhatsApp voice notes with an OpenAI-compatible audio endpoint, then runs the transcript through the same conversation path.
- Sends approved-template follow-ups inside the 24-hour WhatsApp session window.
- Ingests Meta Lead Ads and can push qualified leads to a webhook or REST CRM.
- Exposes a private Next.js portal for dashboards, CSV imports, and conversation review.

## Architecture

```mermaid
flowchart LR
  subgraph Sources
    WA[WhatsApp Cloud API]
    WN[WAHA demo]
    LA[Meta Lead Ads]
    VM[Voice note]
  end

  subgraph Edge
    SG[Signature and tenant check]
  end

  subgraph Core
    WH[Webhook and validation]
    DB[Redis debounce 3s]
    AI[LLM with tool calling]
    TOOLS[Search, profile, alert, booking]
  end

  subgraph Delivery
    OB[Outbox and approved templates]
    Q[BullMQ nudges and CRM sync]
    CAL[Cal.com]
  end

  subgraph Data
    PG[(PostgreSQL tenant scoped)]
    R[(Redis queues and rate limits)]
  end

  subgraph Portal
    UI[Next.js client portal]
    AUTH[Email and password sessions]
  end

  WA --> SG --> WH
  WN --> SG --> WH
  LA --> SG --> WH
  VM --> DB
  WH --> DB --> AI --> TOOLS
  TOOLS --> OB
  TOOLS --> CAL
  Q --> OB
  AI --> PG
  OB --> PG
  Q --> R
  UI --> AUTH --> PG
```

## Delivery phases

| Phase | Outcome |
|---|---|
| 1 | Live demo and pilot engine: webhook, debounced conversation, AI qualification, inventory lookup, sales alerts |
| 2 | Multi-tenant production engine: Lead Ads, follow-up nudges, CRM sync, template outbox |
| 3 | Self-serve operations: client portal, Cal.com booking, voice transcription |

## Security posture

- Official Meta Cloud API endpoints only, with HMAC signature verification on every inbound event.
- Tenant isolation in every query. Sessions, properties, leads, and messages are scoped by the signed-in tenant id.
- Secrets stay server-side. No provider key is exposed to the browser.
- scrypt password hashing, hashed session tokens, HTTP-only cookies, and Redis-backed login rate limits.
- HTTPS-only outbound calls with timeouts and redirects disabled.
- Fail-closed boundaries: invalid signatures, placeholder secrets, and invalid payloads are rejected.
- Private portal pages are `noindex, nofollow`; `robots.txt` disallows all.

## Demo status

No public demo is hosted yet. The app runs locally with Docker; its seeded listings and scripted qualification send no real WhatsApp message or booking. Setup steps are in the private implementation repository.

## Contact

To request a walkthrough with your own inventory, open an issue at https://github.com/MarcusKaram-source/realestate-ai-concierge-showcase/issues.
