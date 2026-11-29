# Development log

This is a retrospective reconstruction from Git evidence, prepared 29 November 2026. Dates below are recorded Git author timestamps with their original offsets, not independently verified dates when the work was performed. Commit subjects describe recorded changes, not proof that tests or deployments succeeded.

The table samples the earliest and later changes reachable from the reviewed default-branch commit `a539bc7e3bdfe664e9cac21ed65548f6d6f7d6ed`. It is not a fabricated day-by-day log or an exhaustive list of commits.

| Recorded timestamp | Commit | Recorded subject | Changed paths (sample) |
|---|---|---|---|
| 2026-07-21T15:37:20+06:30 | [9c099771](https://github.com/sob3rnull/Hackathon_UIT_GroupH/commit/9c099771f8a91f581973833f8bd8c10c924829a7) | Scaffold topic-agnostic hackathon shell | `.env.example`, `.gitignore`, `AGENTS.md`, `CLAUDE.md` (+35 other paths) |
| 2026-07-22T15:23:55+06:30 | [4af5c145](https://github.com/sob3rnull/Hackathon_UIT_GroupH/commit/4af5c1457a00ff46b6a0564c3c309f719cbc1045) | Build MediRoute: capacity-aware ambulance routing | `.env.example`, `PLAN.md`, `README.md`, `package-lock.json` (+23 other paths) |
| 2026-07-23T00:03:16+06:30 | [78d8f6c1](https://github.com/sob3rnull/Hackathon_UIT_GroupH/commit/78d8f6c10ab9b8bebd65344f44db4d0a835683f3) | feat(auth): login, reset and sign-out flows, plus demo seed data | `src/app/auth/callback/route.ts`, `src/app/auth/signout/route.ts`, `src/app/login/page.tsx`, `src/app/pending/page.tsx` (+5 other paths) |
| 2026-07-23T13:31:59+06:30 | [b4825536](https://github.com/sob3rnull/Hackathon_UIT_GroupH/commit/b4825536e184df4ea95b4c7ad70cbd4d6e4b3fbd) | feat(home): add hospital/ambulance impact gallery to the donation page | `src/app/page.tsx`, `src/components/mediroute/impact-gallery.tsx`, `src/lib/i18n/dictionaries/en.ts`, `src/lib/i18n/dictionaries/my.ts` |
| 2026-07-24T01:49:31+06:30 | [2e1cfb96](https://github.com/sob3rnull/Hackathon_UIT_GroupH/commit/2e1cfb96d97043a3cdfec4739ae68cbdedad5a48) | feat(voice): "Say it again" — re-dictate after a transcript | `src/components/mediroute/voice-input.tsx`, `src/lib/i18n/dictionaries/en.ts`, `src/lib/i18n/dictionaries/my.ts` |
| 2026-07-24T02:14:41+06:30 | [c8279aae](https://github.com/sob3rnull/Hackathon_UIT_GroupH/commit/c8279aaef3ef765cb5189fdaa9b3c5eb7f3f1449) | feat(triage): finer condition taxonomy + hospital capability badge | `src/components/mediroute/hospital-choice-list.tsx`, `src/lib/i18n/dictionaries/en.ts`, `src/lib/i18n/dictionaries/my.ts`, `src/lib/mediroute/keyword-triage.test.ts` (+3 other paths) |
| 2026-07-24T02:21:03+06:30 | [a539bc7e](https://github.com/sob3rnull/Hackathon_UIT_GroupH/commit/a539bc7e3bdfe664e9cac21ed65548f6d6f7d6ed) | [Credential example omitted; use your private configuration.] | `src/app/api/cron/gps-heartbeat/route.ts` |

## What the record cannot establish

- The date the idea was first conceived, work done before Git, and unrecorded alternatives are unknown.
- A commit called final, fix or test does not establish completion, correctness or a passing check.
- Team contributions are not inferred from commit counts or authorship percentages.
- Other remote branches were inventoried; this log follows the reviewed default branch.

## Current verification

Audit run: a fresh npm ci completed, 45 Vitest tests passed, and npm run build succeeded on Node 24.11.1. The build reports the existing middleware-to-proxy deprecation. Hosted policies, external APIs and clinical behavior were not validated.

Vitest covers ranking, keyword triage, OTP and historical n8n parity. Tests do not establish clinical safety or confirm hosted database policy deployment.
