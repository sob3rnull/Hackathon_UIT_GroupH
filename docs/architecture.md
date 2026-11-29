# Architecture

Reviewed 29 November 2026 at `a539bc7e3bdf`.

WheeYaw is a UIT team hackathon prototype for ambulance assignment and hospital ranking using patient requirements, capability, availability and travel estimates.

## Component and data flow

```mermaid
flowchart LR
  D["Dispatcher and crew screens"] --> A["Next.js API routes"]
  A --> E["Ranking engine"]
  A --> S["Memory store or Supabase"]
  A -. configured .-> T["Claude and transcription"]
  A -. configured .-> M["Google routing APIs"]
```

- [src/lib/mediroute/backend.ts](../src/lib/mediroute/backend.ts) — Client calls to native Next.js endpoints.
- [src/lib/mediroute/engine.ts](../src/lib/mediroute/engine.ts) — Deterministic ambulance and hospital selection.
- [src/lib/mediroute/store.ts](../src/lib/mediroute/store.ts) — Memory or Supabase persistence.
- [src/app/api](../src/app/api) — Route handlers.
- [supabase/migrations](../supabase/migrations) — Schema and role policies.
- [n8n/ranking-core.js](../n8n/ranking-core.js) — Historical ranking integration/parity reference.

## Runtime and dependencies

Next.js, React, TypeScript, Supabase, Zod, Vitest; optional Claude, transcription and Google Maps APIs.

.env.example lists optional services. Blank Supabase settings select memory mode and skip authenticated operation. The current backend.ts explicitly retires n8n and no longer reads NEXT_PUBLIC_MEDIROUTE_API; use native /api routes. Database migrations and hosted access policies must be checked separately.

## Boundaries and limitations

- The existing README describes n8n as the active backend, contradicting backend.ts.
- Memory mode has no authentication and is unsuitable for real patient information.
- Production hospital-feed integration is not implemented; operational/clinical use is unvalidated.
- Claims that migrations and demo accounts work live cannot be verified from source alone.

See [security](security.md) for trust boundaries and [design decisions](design-decisions.md) for trade-offs.
