# Security considerations

This is a source-based review of `a539bc7e3bdf`, prepared 29 November 2026; it is not a security certification or exhaustive penetration test.

## Trust boundaries

- Use synthetic patients and locations during demonstrations.
- Supabase authorization depends on the deployed policies and server-client configuration, not navigation visibility.
- Optional AI and transcription providers receive input; do not submit personal patient data during a portfolio demo.

## Known implementation limits

- The existing README describes n8n as the active backend, contradicting backend.ts.
- Memory mode has no authentication and is unsuitable for real patient information.
- Production hospital-feed integration is not implemented; operational/clinical use is unvalidated.
- Claims that migrations and demo accounts work live cannot be verified from source alone.

## Evidence

- [src/lib/mediroute/backend.ts](../src/lib/mediroute/backend.ts) — Client calls to native Next.js endpoints.
- [src/lib/mediroute/engine.ts](../src/lib/mediroute/engine.ts) — Deterministic ambulance and hospital selection.
- [src/lib/mediroute/store.ts](../src/lib/mediroute/store.ts) — Memory or Supabase persistence.
- [src/app/api](../src/app/api) — Route handlers.
- [supabase/migrations](../supabase/migrations) — Schema and role policies.
- [n8n/ranking-core.js](../n8n/ranking-core.js) — Historical ranking integration/parity reference.

## Verification still required

Vitest covers ranking, keyword triage, OTP and historical n8n parity. Tests do not establish clinical safety or confirm hosted database policy deployment.

Correct the backend runbook first, then add authenticated API tests and a reproducible synthetic end-to-end scenario.

Do not put credentials, real personal records or internal topology into public issues or demonstration artifacts. Report suspected sensitive-data exposure privately to the maintainers; no dedicated security contact or response SLA is asserted here.
