# Y&T Paws Platform — Testing Strategy

**Version:** 1.2
**Updated:** 2026-12-11
**Status:** Implemented baseline; external-provider certification remains blocked pending provisioned accounts.

## 1. Quality gates

Every change must pass locked dependency installation, Prisma generation/migration, backend build, backend unit coverage thresholds, backend E2E tests, generated OpenAPI drift, production Docker build, App TypeScript checks, App policy tests and documentation/configuration drift checks. CI uploads the backend coverage artifact.

## 2. Test layers

| Layer | Current purpose | Gate |
|---|---|---|
| Backend unit | Provider errors, mail, alerts, refund monitoring, media authorization and payment state helpers | CI |
| Backend E2E | Real Nest module graph and PostgreSQL constraints/transactions/authorization | CI with isolated PostgreSQL |
| App policy | Release URL validation and care-information visibility | CI |
| Type/build | API/App compilation and production container artifact | CI |
| Provider integration | Stripe live webhook/refund, real WeChat account, Resend domain, S3/R2 and Expo APNs/FCM | Production release evidence gate |
| Security/operations | Penetration test, monitoring event, backup restore and rollback drill | Production release evidence gate |

## 3. E2E coverage map

Tests are grouped by risk domain rather than one file per Nest module. File count is therefore not a coverage metric.

| E2E suite | Covered behavior |
|---|---|
| `app.e2e-spec.ts` | Auth protection, public support, health/readiness and database-enforced single-Business invariant |
| `auth-security.e2e-spec.ts` | Staff status, JWT/refresh rotation, per-device revocation, password/reset security, rate limits, account deletion and retention |
| `booking-permissions.e2e-spec.ts` | Pets, health records, care details, reports permissions, notifications, multi-device tokens, capacities, assignment and cancellation |
| `payments.e2e-spec.ts` | Services/business settings, price snapshots, Stripe/WeChat concurrency, webhooks, refunds and duplicate-payment recovery |

Media upload roles and protected read authorization have focused unit tests. Push receipt success/error cleanup has unit coverage. Gaps that remain release-relevant are real private object-storage behavior, receipts on physical devices and live-provider timing; mocks cannot certify those.

## 4. Required regression boundaries

- Authorization tests include an allowed user and a same-business or cross-customer denied user.
- Money/state transitions test duplicate and concurrent delivery, not only happy paths.
- Tenant assumptions must have a PostgreSQL constraint test; application `count` checks alone are insufficient.
- New device/session data must test multi-device behavior and targeted removal.
- Every production configuration guard needs positive and negative tests.
- A fixed bug must receive a regression test at the lowest layer that can reproduce it faithfully.

## 5. Coverage policy

Jest coverage instrumentation is enabled with the reviewed initial global floor: statements 13%, branches 12%, functions 12%, lines 12%. These deliberately low baseline thresholds prevent regression while E2E-only paths are not counted by unit instrumentation. Critical-flow and database-race E2E boundaries remain mandatory.

## 6. Release certification

Each release variable uses `owner|verifiedAt|expiresAt|reference`. The checker rejects missing owners, future/malformed verification dates, expired evidence and non-traceable references, then emits an uploaded validation manifest.

## 7. Planned test strategy for the rewrite (added 2026-12-11)

> Planned, not implemented. §1–§6 describe the shipped gates. The rewrite keeps every gate there and adds the cases below, following the same rules as §4 (an allowed user and a denied user; duplicate and concurrent delivery; PostgreSQL constraints, not only application checks).

| Area | Required tests |
|---|---|
| Tasks | Permission matrix (business member vs customer; creator/owner/admin delete vs other staff); private tasks never returned to others; `scope=all` and `scope=mine` results; soft delete hidden and purged after 30 days (job is idempotent); end before start rejected; minutes-since-midnight round trip including a daylight-saving day in `Business.timezone` |
| Devices | Pairing code single use, expiry after 10 minutes, hashed at rest; sixth active device rejected; device credential accepted only on `/device/*` and rejected elsewhere; revoked device gets `401`; stale `version` on `POST /device/actions` is rejected and re-rendered; duplicate action after reconnect does not toggle twice |
| Display rendering | Golden-image tests for the board (empty day, full page, long Chinese and English titles, private marker, completed tasks); touch-region map matches the drawn rows; image is exactly the documented size and format |
| Shared report links | Valid link shows only report text and photos; expired and revoked links return no content; token stored as SHA-256 hash; token redacted in logs; unauthenticated route has no cookies and is rate limited |
| Capacity rules | Parity suite: the new `CapacityRule` model must give the same accept/reject results as the current `maxConcurrentBookings` tests (overlap rule `existing.startDate < requested.endDate AND existing.endDate > requested.startDate`, boundaries, released capacity); concurrent bookings still serialize |
| Cancellation window | Configured window at, before and after the exact cutoff in the business time zone; default 24 hours |
| Media | Completion confirmation required before a report shows a photo; retention job deletes only expired assets; authorization still re-checked on every signed read |
| Voice (V1.5) | Evaluation gates from `06_AI_Agent_Design.md` §13.8; prompt-injection cases inside task titles and spoken text cannot add tools or touch non-task data; delete requires two confirmations enforced by the server; customers rejected; no audio or transcript persisted; feature off when `VOICE_COMMANDS_ENABLED` is unset |
| Monorepo / contract | CI runs both the OpenAPI drift check and a shared-types check so `packages/shared` cannot diverge from the API; the project drift check keeps covering the core documents |

**Hardware and providers.** Real e-ink firmware, Wi-Fi reconnection, partial-refresh ghosting and the speech provider cannot be certified by mocks. They join the release-evidence gate (§6) as device-test and provider-test entries when those features are about to ship.

**Learning-project note.** The rewrite is written by hand; tests are written together with each module rather than after the whole app, so the CI gates stay green throughout.

## Change Log

| Date | Version | Change |
|---|---|---|
| 2026-08-08 | 1.0 | Defined repository and external-provider gates, mapped real E2E coverage and separated mock confidence from production certification. |
| 2026-08-10 | 1.1 | Added enforced coverage floors/artifacts, generated OpenAPI drift and structured expiring release evidence. |
| 2026-12-11 | 1.2 | Added §7 planned tests for tasks, devices, display rendering, shared links, capacity parity, cancellation window, media, voice and the monorepo contract; §1–§6 unchanged. |
