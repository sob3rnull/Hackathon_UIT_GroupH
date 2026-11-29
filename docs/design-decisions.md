# Design decisions

## Evidence and interpretation

Documented in backend.ts: the client switched to local routes after an n8n webhook returned empty responses. Observed design keeps deterministic ranking and optional AI extraction separate. That is a concrete change evidenced in code comments, not a claim of clinical validation.

## Source anchors

- [src/lib/mediroute/backend.ts](../src/lib/mediroute/backend.ts) — Client calls to native Next.js endpoints.
- [src/lib/mediroute/engine.ts](../src/lib/mediroute/engine.ts) — Deterministic ambulance and hospital selection.
- [src/lib/mediroute/store.ts](../src/lib/mediroute/store.ts) — Memory or Supabase persistence.
- [src/app/api](../src/app/api) — Route handlers.
- [supabase/migrations](../supabase/migrations) — Schema and role policies.
- [n8n/ranking-core.js](../n8n/ranking-core.js) — Historical ranking integration/parity reference.

## Trade-offs visible in the implementation

- The existing README describes n8n as the active backend, contradicting backend.ts.
- Memory mode has no authentication and is unsuitable for real patient information.
- Production hospital-feed integration is not implemented; operational/clinical use is unvalidated.
- Claims that migrations and demo accounts work live cannot be verified from source alone.

## Proposed improvement

Correct the backend runbook first, then add authenticated API tests and a reproducible synthetic end-to-end scenario.

This proposal is retrospective reviewer analysis, not an accepted roadmap or an implemented feature. No record proving a comparison with unspecified alternative technologies was found in the reviewed material. Existing project guides remain the source for any explicitly documented original rationale.
