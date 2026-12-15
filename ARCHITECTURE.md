# Architecture Overview

This document describes how the concierge behaves at a system level. It contains no implementation code and no credentials.

## Data flow

```mermaid
sequenceDiagram
  participant Lead
  participant WhatsApp
  participant Concierge
  participant Redis
  participant Database
  participant Sales

  Lead->>WhatsApp: Sends a message or voice note
  WhatsApp->>Concierge: Signed webhook event
  Concierge->>Concierge: Verify signature, resolve tenant
  alt Voice note
    Concierge->>Redis: Queue transcription job
    Redis-->>Concierge: Transcript pushed into the debounce buffer
  else Text
    Concierge->>Redis: Buffer message for 3 seconds
  end
  Redis-->>Concierge: Joined conversation turn
  Concierge->>Database: Load profile and recent messages
  Concierge->>Concierge: LLM turn with scoped tools
  Concierge->>Database: Persist lead profile and messages
  alt Qualified and agreed to a call
    Concierge->>Sales: Sanitized alert with chat link
    Concierge->>Concierge: Optional Cal.com booking
  else Still qualifying
    Concierge->>Redis: Schedule approved-template nudge
  end
  Concierge->>WhatsApp: Send reply through the outbox
```

## Reliability patterns

- **Debounce**: Consecutive messages from one sender within a three-second window are joined into one turn, with message ids deduplicated and per-sender rate limits.
- **Outbox**: Outbound replies are stored first and delivered separately. Failed deliveries retry on a timer without replaying the conversation.
- **Dead letter queue**: A conversation burst that exhausts its retry budget is moved to a Redis dead-letter key and emits a sanitized ops alert. A replay tool only deletes the key after a successful replay.
- **BullMQ jobs**: Nudges, CRM sync, and voice transcription run as delayed or retrying jobs on the same Redis instance, so webhook responses stay fast.
- **Idempotency**: Meta message ids and Lead Ads event ids are checked before ingestion, so redelivery does not create duplicate leads.
- **Fail closed**: Missing secrets, invalid signatures, non-https endpoints, and malformed payloads are rejected before any state change.

## Multi-tenant security model

```mermaid
flowchart TB
  U[Portal user] --> S[Tenant scoped session]
  S --> Q[Query with tenant id predicate]
  Q --> D[(Shared PostgreSQL schema)]
  W[Webhook phone number id] --> T[Tenant lookup]
  T --> D
  K[Request payload] --> V[Schema validation]
  V --> T
  D --> O[Scoped response]
```

- Each user belongs to one tenant. The tenant id comes from the server-side session, never from the request body or query string.
- Every read and write on leads, properties, messages, and metrics carries a tenant predicate. Webhook tenants are resolved from the registered WhatsApp phone number id, never from message text.
- Portal sessions use random tokens stored as hashes, HTTP-only cookies, expiry, and Redis-backed rate limits on sign-in.
- Provider keys and database credentials remain on the server. The browser bundle contains no secrets.
- Private pages are excluded from indexing. Outbound integrations use HTTPS with timeouts and no redirects.

## Operational surfaces

- `/health` reports database and Redis availability.
- A local test-chat endpoint is disabled in production unless explicitly opted in and requires a bearer token.
- The private portal provides dashboard metrics, CSV property import, and conversation logs for the signed-in tenant.
