# WheeYaw — Ambulance and hospital routing prototype

WheeYaw is a UIT team hackathon prototype for ambulance assignment and hospital ranking using patient requirements, capability, availability and travel estimates.

**Status:** Prototype or proof of concept. Source reviewed on 29 November 2026 at `a539bc7e3bdf`. This status does not imply production readiness.

[Architecture](docs/architecture.md) · [Development log](docs/development-log.md) · [Design decisions](docs/design-decisions.md) · [Security](docs/security.md) · [Earlier project reference](docs/project-reference.md)

## What is implemented

| Location | Responsibility |
|---|---|
| [src/lib/mediroute/backend.ts](src/lib/mediroute/backend.ts) | Client calls to native Next.js endpoints |
| [src/lib/mediroute/engine.ts](src/lib/mediroute/engine.ts) | Deterministic ambulance and hospital selection |
| [src/lib/mediroute/store.ts](src/lib/mediroute/store.ts) | Memory or Supabase persistence |
| [src/app/api](src/app/api) | Route handlers |
| [supabase/migrations](supabase/migrations) | Schema and role policies |
| [n8n/ranking-core.js](n8n/ranking-core.js) | Historical ranking integration/parity reference |

**Stack:** Next.js, React, TypeScript, Supabase, Zod, Vitest; optional Claude, transcription and Google Maps APIs.

## Setup and run

Commands below start in the repository root unless an explicit directory change is shown.

.env.example lists optional services. Blank Supabase settings select memory mode and skip authenticated operation. The current backend.ts explicitly retires n8n and no longer reads NEXT_PUBLIC_MEDIROUTE_API; use native /api routes. Database migrations and hosted access policies must be checked separately.

```powershell
npm.cmd ci
npm.cmd test
npm.cmd run dev
```

## Verification

Vitest covers ranking, keyword triage, OTP and historical n8n parity. Tests do not establish clinical safety or confirm hosted database policy deployment.

Audit run: a fresh npm ci completed, 45 Vitest tests passed, and npm run build succeeded on Node 24.11.1. The build reports the existing middleware-to-proxy deprecation. Hosted policies, external APIs and clinical behavior were not validated.

## Known limitations

- The existing README describes n8n as the active backend, contradicting backend.ts.
- Memory mode has no authentication and is unsuitable for real patient information.
- Production hospital-feed integration is not implemented; operational/clinical use is unvalidated.
- Claims that migrations and demo accounts work live cannot be verified from source alone.

## Proposed next step

Correct the backend runbook first, then add authenticated API tests and a reproducible synthetic end-to-end scenario.

## License

No project license file is present at the repository root in this snapshot. No new license has been selected; retain all existing third-party notices.

## Team contribution

The owner identifies his contributions as backend implementation, AI agents and deployment. The application is team work; no award is attributed to this project here.
