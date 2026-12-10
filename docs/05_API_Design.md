# Y&T Paws Platform — API Design

**Version:** 1.6
**Updated:** 2026-12-11
**Status:** §1–9 are the implemented REST API inventory for the current NestJS backend. §10 describes **planned additions for the rewrite** (tasks, companion devices, shared report links, shop rules, voice commands); none of §10 is implemented yet.

## 1. Conventions

- JSON over HTTPS; production terminates TLS at the hosting platform or reverse proxy.
- Authenticated calls send `Authorization: Bearer <JWT>`.
- UUID path parameters are validated. Unknown body fields are rejected by the global validation pipe.
- Dates are ISO 8601 strings in UTC. Money is stored as PostgreSQL decimal and serialized as JSON numbers by the global interceptor.
- Success uses the natural HTTP status (`200`, `201`); validation/authorization/conflict failures use NestJS JSON errors with `statusCode`, `message`, and `error` where applicable.
- There is no `/api/v1` prefix in the shipped V1 contract. Migration path: first add `/api/v1` aliases without removing existing routes; ship an App using only the aliases; measure/support the minimum old App version through a published sunset window; then freeze unprefixed routes and put the first breaking contract under `/api/v2`. A prefix must never be introduced by breaking installed store clients in place.
- `openapi.json` is generated from Nest controllers and DTO metadata. CI regenerates it and rejects drift; `/api/docs` is exposed outside production and only in production when `ENABLE_API_DOCS=true`.

Roles are `customer`, `staff`, `owner`, and business-scoped `admin`. JWT validation also checks `isActive`, `deletedAt`, `tokenVersion`, and the temporary-password gate. Staff with `mustChangePassword=true` may only complete the password-change flow before accessing business endpoints.

## 2. Public and health endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Basic service response. |
| GET | `/health/live` | Process liveness. |
| GET | `/health/ready` | Readiness with `SELECT 1` database probe. |
| GET | `/privacy` | Hosted privacy policy page. |
| GET | `/terms` | Hosted service terms page. |
| GET | `/account-deletion` | External deletion instructions/request page. |
| GET | `/support` | Public support page. |
| GET | `/reset-password` | Browser fallback for password-reset deep links. |

## 3. Authentication and staff

| Method | Path | Access | Request / result |
|---|---|---|---|
| POST | `/auth/register` | Public | Customer email/password/profile → user and JWT. |
| POST | `/auth/login` | Public | Credentials → user and JWT; persistent lockout/rate-limit checks apply. |
| POST | `/auth/refresh` | Refresh token | Atomically rotate the hashed refresh token and return a new access/refresh pair. |
| POST | `/auth/logout` | JWT | Revoke the caller's current device session. |
| GET | `/auth/sessions` | JWT | List active device sessions without token hashes. |
| DELETE | `/auth/sessions/:id` | JWT | Revoke one caller-owned device session. |
| PATCH | `/auth/locale` | JWT | Persist `en` or `zh` for recipient-specific server notifications. |
| POST | `/auth/forgot-password` | Public | Email → generic response; sends one-use reset link without disclosing account existence. |
| POST | `/auth/reset-password` | Public | Token and new password → new JWT; token is hashed, expiring and single-use. |
| PATCH | `/auth/change-password` | JWT | Current/new password → new JWT and invalidation of older sessions. |
| DELETE | `/auth/account` | JWT | Password confirmation → account anonymization/deletion result. |
| POST | `/auth/register-business` | Public bootstrap only | Creates the first business and owner; rejects after a Business exists. |
| POST | `/auth/staff` | owner/admin | Creates staff and returns a temporary password. |
| GET | `/auth/staff` | owner/admin | Lists staff in the caller's business. |
| PATCH | `/auth/staff/:id/status` | owner/admin | `{ isActive }`; cannot disable self or the last active owner. |
| PATCH | `/auth/staff/:id/capacity` | owner/admin | Nullable positive concurrent-booking limit. |

Login and forgot-password protections are backed by `SecurityEvent` records keyed by IP and normalized-email hash. Production must keep `EXPOSE_PASSWORD_RESET_TOKEN=false`.

## 4. Pets and care records

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/pets` | JWT customer | Create an owned pet. |
| GET | `/pets` | JWT | List caller-owned pets. |
| GET | `/pets/:id` | JWT owner of pet | Read one pet. |
| PATCH | `/pets/:id` | JWT owner of pet | Update profile and object-storage photo URL. |
| POST | `/pets/:id/health-records` | JWT owner of pet | Add vaccination/deworming record. |
| GET | `/pets/:id/health-records` | JWT owner of pet | List health history. |

Staff do not receive general pet access. Booking-specific care information is exposed only through `/bookings/:id/care-details` to the customer, assigned staff, or same-business manager.

## 5. Services, business and media

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/services` | JWT | Customers receive active services for the V1 business; managers receive their business catalogue. |
| POST | `/services` | owner/admin | Create service, price/pricing unit and optional capacity. |
| PATCH | `/services/:id` | owner/admin | Update or archive a service. Services are not hard-deleted. |
| GET | `/businesses/me` | owner/admin | Read business settings. |
| PATCH | `/businesses/me` | owner/admin | Update name/region/QR URL/business capacity. Explicit null clears nullable values. |
| POST | `/media/upload-url` | JWT, purpose-scoped | Request a presigned object-storage upload URL for `pet`, `report`, or `wechat-qr`. |
| GET | `/media/files/:encodedKey` | JWT, resource-scoped | Authorize media access and redirect to a 60-second signed object URL. |

Media upload is two-step: request URL, then PUT directly to a private bucket. PostgreSQL stores an authenticated API locator, never a new public object URL. Reads re-check pet/report/business authorization before issuing a 60-second signed GET redirect.

## 6. Bookings and reports

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/bookings/mine` | JWT | Customer: own bookings; staff: assigned bookings; manager: business bookings. |
| POST | `/bookings` | JWT customer | Create booking with pet/service/time; snapshots price and checks overlap/capacity transactionally. |
| GET | `/bookings/:id/care-details` | customer/assigned staff/manager | Minimum booking-scoped pet health and contact data. |
| PATCH | `/bookings/:id/cancel` | customer or manager | Cancel pending/confirmed booking strictly earlier than 24 hours before start. Does not refund Payment. |
| PATCH | `/bookings/:id/assign` | owner/admin | Assign same-business active staff with staff-capacity check. |
| PATCH | `/bookings/:id/status` | owner/admin | Advance permitted booking states. |
| POST | `/reports/:bookingId` | assigned staff/manager | Create text/media daily report. |
| GET | `/reports/:bookingId` | customer/assigned staff/manager | List reports for an authorized booking. |

Booking states follow `pending → confirmed → in_progress → completed`; eligible pending/confirmed bookings may become `cancelled`. Capacity null means unlimited. Active overlap checks apply independently to pet, business, service and assigned staff.

## 7. Payments

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/payments/stripe/webhook` | Stripe signature | Raw-body verified Checkout/refund event processing. |
| POST | `/payments/stripe/:bookingId` | booking customer | Create/reuse Stripe payment and a fresh Checkout Session using the supplied allow-listed return URL. |
| POST | `/payments/wechat/:bookingId` | booking customer | Create/reuse WeChat QR payment instructions. |
| PATCH | `/payments/:id/mark-paid` | payment customer | Customer declares WeChat transfer sent. |
| PATCH | `/payments/:id/verify` | owner/admin | Confirm WeChat receipt. |
| PATCH | `/payments/:id/refund` | owner/admin | Full refund with reason; Stripe is provider-driven, WeChat requires explicit confirmation of manual transfer. |
| POST | `/payments/:id/reconcile-refund` | owner/admin | Recover a Stripe payment left in `refund_pending`. |
| GET | `/payments/mine` | JWT customer | Customer payment history. |
| GET | `/payments/business` | owner/admin | Business payment queue/history. |
| GET | `/payments/:id` | authorized JWT | Read one payment subject to ownership/business rules. |

Amounts come from the Booking snapshot, never from App input. Stripe webhook authenticity uses `STRIPE_WEBHOOK_SECRET`; Session IDs and PaymentIntent IDs are persisted. Database partial unique indexes and provider idempotency keys protect retries and cross-method races. Switching methods expires/cancels the superseded active attempt where possible.

## 8. Notifications

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/notifications/mine` | JWT | List caller notifications. |
| PATCH | `/notifications/:id/read` | notification owner | Mark one row read. |
| PATCH | `/notifications/register-device` | JWT | Upsert one Expo device token; a user may own multiple device rows. |
| PATCH | `/notifications/unregister-device` | JWT | Remove only the supplied current-device token on logout. |

In-app notification rows are authoritative. The server selects English or Chinese from the recipient's persisted locale before storing and pushing the message. Remote push fans out to every registered device and remains best-effort.

## 9. Security and operational behavior

- CORS is configured from production allow-lists; raw wildcard production CORS is prohibited.
- Passwords use bcrypt; reset tokens are never stored in plaintext.
- Authorization is enforced in services as well as route roles, including ownership, business scope and assigned-staff checks.
- Stripe webhook, mail delivery and refund reconciliation failures emit operational alerts.
- Clients may retry read calls. Financial mutation retries are safe only where documented idempotency/database invariants apply.
- `/health/live` is for process probes; `/health/ready` is for rollout and traffic readiness.

## 10. Planned additions for the rewrite (not implemented)

These endpoints support `01_Project_Overview.md` v0.25 and the schema in `04_Database_Design.md` §9. Everything in §1–9 stays as shipped: authentication sessions, refresh, password reset, push registration, payments and refunds, `/media/upload-url`, `/media/files/:encodedKey`, and the existing path style (no prefix yet; new routes follow the same `/api/v1` alias migration described in §1). Items marked *(V1.5)* are specified now so schema and clients are ready, but ship later.

### 10.1 Conventions for the new endpoints

| Topic | Rule |
|---|---|
| Errors | The NestJS error shape of §1 (`statusCode`, `message`, `error`). Statuses: `400` validation (including unknown fields), `401` not authenticated, `403` not allowed, `404` not found **or not yours** (never confirms that another business's ids exist), `409` conflict with current state, `410` expired, `422` well-formed but rejected, `429` rate limited |
| Dates and times | Existing endpoints keep ISO 8601 UTC instants. **Task** endpoints use local values in the business's time zone: `date` is `YYYY-MM-DD`; `startTime` / `endTime` are `HH:mm` (24-hour), converted to and from `startMinute` / `endMinute` in 04 §9.4 |
| Language | Server-rendered text follows `User.locale` (§3 `PATCH /auth/locale`), else `Accept-Language` (`zh` or `en`), else `en`. User-typed text is returned as typed |
| Idempotency | `POST /tasks` accepts an optional `Idempotency-Key` header (any unique string, kept 24 hours); a repeat returns the original task |
| Device credential | Companion devices send `Authorization: Device <deviceId>:<secret>`. It is accepted **only** on `/device/*`; user JWTs are never accepted there, and a device credential is never accepted anywhere else |
| Roles | `C` customer, `S` staff, `O` owner, `A` admin (business-scoped). "Business member" = S, O or A of the resource's business |

### 10.2 Services and staff skills

| Method | Path | Access | Change |
|---|---|---|---|
| GET | `/services` | JWT | Each item now returns `nameZh`, `nameEn`, `descriptionZh`, `descriptionEn` plus resolved `name` / `description` in the caller's language (the other language when one is empty); managers also get `staffIds`. Customers still see active services only |
| POST | `/services` | owner/admin | At least one of `nameZh` / `nameEn` is required. The per-service capacity field is removed (see §10.4) |
| PATCH | `/services/:id` | owner/admin | Same fields; price changes affect only later bookings |
| PUT | `/services/:id/staff` | owner/admin | Body `{ "staffIds": [...] }` replaces the list of staff who can perform the service. Every id must be a staff, owner or admin of the same business |

### 10.3 Business settings

| Method | Path | Access | Change |
|---|---|---|---|
| GET | `/businesses/me` | owner/admin (full); staff (name and `timezone` only) | Adds `timezone`, `cancellationWindowHours`, `mediaRetentionMonths`. Staff need the time zone to show task times |
| PATCH | `/businesses/me` | owner/admin | Accepts `timezone` (valid IANA name), `cancellationWindowHours` (integer ≥ 0, or null for no restriction), `mediaRetentionMonths` (integer ≥ 1). The business-level capacity field is removed. The app confirms with the owner before saving a smaller retention value, because the next nightly job can delete older media |

### 10.4 Capacity rules and booking checks

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/businesses/me/capacity-rules` | owner/admin | `[{ id, maxConcurrentBookings, serviceIds }]`; empty `serviceIds` = whole shop |
| POST | `/businesses/me/capacity-rules` | owner/admin | Body `maxConcurrentBookings` (integer > 0) and `serviceIds` (may be empty; each must be one of the business's services) |
| PATCH | `/businesses/me/capacity-rules/:id` | owner/admin | Change the number and/or replace `serviceIds` |
| DELETE | `/businesses/me/capacity-rules/:id` | owner/admin | The limit no longer applies |

`POST /bookings` keeps every check in §6 (pet, business, service and staff overlap in one serializable transaction) and additionally applies all capacity rules that cover the requested service, using the counting rule in 04 §9.3; a full rule returns `409`. `PATCH /bookings/:id/cancel` now compares the booking's start with `Business.cancellationWindowHours` instead of a fixed 24 hours: a customer inside the window gets `409`; an owner or admin may always cancel; null means no restriction. Changing a rule, the window or the time zone never alters existing bookings.

### 10.5 Daily-report media and reports

Report media keeps the two-step presigned flow of §5; the new part is a confirmation step so the backend knows when a file became available.

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/media/upload-url` | JWT, purpose-scoped | With `purpose: "report"` the body also needs `bookingId`, `kind` (`photo` \| `video`), `mimeType`, `sizeBytes`; the response adds `assetId`. Existing purposes `pet` and `wechat-qr` are unchanged |
| POST | `/media/:assetId/complete` | the uploader | Call after the PUT succeeds. The server checks the object exists and the size matches, then marks the asset `ready` |
| DELETE | `/media/:assetId` | the uploader while unattached; owner/admin any time | Removes the file |
| POST | `/reports/:bookingId` | assigned staff/manager | Body now `text?` and `mediaIds?` (each must be `ready`, uploaded by the caller for this booking and not yet attached, else `409`). Booking must be `in_progress` |
| GET | `/reports/:bookingId` | as §6 | Each report returns its text and `media[]` with `id`, `kind`, `mimeType` and a media locator read through the existing authorised signed-GET redirect |

Limits are configuration, not schema. The shipped V1 is photo-only with a 5 MB image limit (01 v0.11). Whether the rewrite adds video, and its size limit (the proposal was 150 MB with client-side compression, at most 10 files per report), is an open item in 01 §16.

### 10.6 Tasks

Business members only (staff, owner, admin); customers have no tasks. Task object: `id`, `title`, `notes`, `date`, `startTime`, `endTime` (both null when untimed), `status` (`todo` \| `done`), `visibility` (`business` \| `private`), `assigneeId`, `createdById`, `completedAt`, `createdAt`, `updatedAt`. `recurrenceRule` is not exposed.

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/tasks` | business member | Query `date=YYYY-MM-DD`, or `from` and `to` (at most 62 days); `scope=all` (default) or `mine`. `all` = every business task plus the caller's own private tasks; `mine` = tasks assigned to the caller plus the caller's own private tasks. Soft-deleted tasks never appear. Sorted by the rule in 04 §9.4 |
| POST | `/tasks` | business member | Required `title`, `date`. Optional `notes`, `startTime`, `endTime` (needs `startTime`, must be later), `visibility` (default `business`), `assigneeId` (only with `business`; must be a business member) |
| PATCH | `/tasks/:id` | see below | Update any of those fields plus `status` |
| DELETE | `/tasks/:id` | see below | Soft delete, `204`; purged after 30 days |

| Action | Business task | Private task |
|---|---|---|
| View | any business member | creator only |
| Edit, mark done / undone | any business member | creator only |
| Delete | creator, owner, admin | creator only |

Changing `visibility` from `business` to `private` is allowed only for the creator and clears `assigneeId`. Titles and notes are stored and returned exactly as typed.

### 10.7 Companion devices

Pairing links a physical display to a user account. The user asks for a code in the app, then types it on the device.

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/devices/pairing-codes` | business member | Creates a 6-digit code valid 10 minutes: `{ code, expiresAt }`. `409` if the account already has 5 active devices |
| POST | `/devices/pair` | Public, rate limited | Called **by the device**. Body `code`, `name?`, `screen: { width, height, grayLevels }`, `firmware?`. Returns `201 { deviceId, secret }`; the secret is shown **once**. Unknown, expired and used codes all return the same `422`; a full account returns `409` |
| GET | `/devices` | business member | The caller's own devices: `id`, `name`, `status`, `screen`, `lastSeenAt`, `createdAt` |
| PATCH | `/devices/:id` | owner of the device | Rename |
| DELETE | `/devices/:id` | owner of the device; owner/admin for any device of the business | Revoke immediately; the next device call gets `401` |

### 10.8 Device display and actions (`/device/*`, device credential only)

The backend renders the whole screen as an image and says which rectangles are touchable, so the device is thin: it draws what it is given and reports taps. Screen state (which day, which page, whether a delete confirmation is showing) travels in an opaque `view` string the server creates and the device returns unchanged, so the server stores no per-device screen state.

| Method | Path | Purpose |
|---|---|---|
| GET | `/device/display` | Current screen. Query `view?` (missing = today, first page). Sends and honours `If-None-Match: <version>`; `304` when nothing changed |
| GET | `/device/display/image` | Image bytes for a `version` |
| POST | `/device/actions` | Body `{ "regionId": "r3", "version": "…" }`; runs the tapped region's action as the paired user and returns the next screen |
| POST | `/device/heartbeat` | Optional `{ batteryPercent, rssi, firmware }`; updates `lastSeenAt`; `204` |
| POST | `/device/voice/commands` | *(V1.5)* same as §10.9 |

`GET /device/display` returns `version` (hash of the image), `view`, `image` (`format` `gray4` = 4 levels, 2 bits per pixel, four pixels per byte, row by row, 96,000 bytes at 480×800, or `mono1` = 1 bit per pixel; `width`, `height`, `url`, `bytes`), `regions` (`id`, `x`, `y`, `w`, `h`, `action` in image pixels) and `refreshAfterSec` (default 900; a tap or the button wakes the device sooner). The image is rendered at the stored `screenWidth` × `screenHeight` for the device's `grayLevels`. The server decides what each region means (`day.prev`, `day.next`, `task.toggle`, `task.delete`, `page.next`, `page.prev`, `voice.start`, `confirm.yes`, `confirm.no`); the device sends only `regionId`.

- A tap on a task's checkbox toggles it and redraws. A tap on delete redraws a confirmation screen with Yes / No regions; only `confirm.yes` soft-deletes. If `version` no longer matches the current screen, the tap is ignored and the current screen is returned, so a stale tap cannot act on the wrong task.
- The screen shows the paired user's tasks for the day with `scope=all` semantics (private ones marked), in the standard order, completed tasks struck through and collapsed. Task text appears in the language it was typed in; headings and button labels follow the paired user's locale. The renderer needs a font stack covering Chinese and English.
- A device may only read and change the paired user's tasks and call the voice endpoint. Any `401` means it was revoked and it should show a re-pair screen. Details are in `11_Security.md`.

### 10.9 Voice commands *(V1.5)*

One flow serves phone, web and the e-ink device. Audio is sent to the backend, transcribed, interpreted, **never executed without confirmation**, and discarded immediately after transcription. Provider-agnostic design, tool set, safety rules and evaluation gates are in `06_AI_Agent_Design.md` §13. Proposals are kept in the `VoiceProposal` table (`04_Database_Design.md` §9.10); neither audio nor transcript is stored.

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/voice/commands` | business member (a device uses `/device/voice/commands`) | `multipart/form-data`: `audio` (at most 15 s and 1 MB), `localeHint?`. Returns a **proposal**; nothing changes yet |
| POST | `/voice/commands/:proposalId/confirm` | the same caller | Executes the proposal |
| POST | `/voice/commands/:proposalId/cancel` | the same caller | Discards it |

A proposal contains `proposalId`, `transcript`, `intent` (`add` \| `edit` \| `delete`), `task` (for `edit`, only the changed fields), `target` (the existing task for `edit` / `delete`), `requiresDoubleConfirmation` and `expiresAt` (5 minutes). Chinese, English and mixed speech are supported; titles keep the words as spoken, and relative dates are resolved in the business's time zone. If speech cannot be understood the call returns `422` and nothing is guessed; if several tasks match, `422` lists the candidates. A **delete** needs two confirmations, enforced by the server: the first `confirm` returns `202 { "status": "awaiting_second_confirmation" }`, the second performs the soft delete. A proposal can be confirmed once and expires after 5 minutes (`410`).

### 10.10 Shared daily-report links

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/report-shares` | the booking's customer; business member | Body `reportId`, optional `expiresInDays` (1–30, default 7). Returns `{ id, url, expiresAt }`; the `url` containing the token is returned **only here** and is handed to the system share sheet |
| GET | `/report-shares?reportId=…` | same | Existing links: `id`, `createdAt`, `expiresAt`, `revokedAt`, creator. The token is never shown again |
| DELETE | `/report-shares/:id` | creator; the booking's customer; owner/admin | Revoke at once |
| GET | `/s/:token` | Public, rate limited | Server-rendered read-only page (no login, no JavaScript needed): pet name, report text, photos and videos, a small footer. Language `?lang=zh` or `?lang=en`, else `Accept-Language`, else `en`; report text is shown as typed |

The token is hashed and looked up; unknown, expired and revoked links all show the same `404` page. The page never shows the customer's name, phone, address, email, prices or other reports. Media on it use signed URLs that expire after 15 minutes (re-opening the link issues fresh ones). Headers: `Cache-Control: no-store`, `X-Robots-Tag: noindex, nofollow`, `Referrer-Policy: no-referrer`. It must work in the in-app browsers of WhatsApp and WeChat. It is not the Version 2 web client; it has no login and no other routes.

### 10.11 Rate limits for the new endpoints

Configuration values, tunable. Per IP unless stated.

| Scope | Limit |
|---|---|
| `POST /devices/pair` | 5 per minute, and 10 failed codes per hour |
| `POST /devices/pairing-codes` | 5 per hour per user |
| `GET /device/display`, `POST /device/actions` | 1 request per 3 seconds per device (burst 5) |
| `POST /voice/commands` | 10 per minute per user |
| `GET /s/:token` | 60 per minute |

Exceeded: `429` with `Retry-After`. The existing login, forgot-password and general limits in §3 and §9 are unchanged.

### 10.12 Permission summary for the new endpoints

| Capability | C | S | O | A | Device |
|---|---|---|---|---|---|
| Tasks (shared and own private) | — | ✅ | ✅ | ✅ | the paired user's tasks only |
| Pair and manage own devices | — | ✅ | ✅ | ✅ | — |
| Revoke any device of the business | — | — | ✅ | ✅ | — |
| Edit staff skills, capacity rules, shop rules | — | — | ✅ | ✅ | — |
| Create and revoke share links | own booking | ✅ | ✅ | ✅ | — |
| Voice commands | — | ✅ | ✅ | ✅ | ✅ |
| Public share page | anyone with the link | | | | |

### 10.13 Decisions behind §10 (accepted 2026-12-11)

| # | Decision |
|---|---|
| A1 | New routes use the existing unprefixed style and follow the `/api/v1` alias migration in §1; the earlier proposal to prefix everything with `/v1` now is dropped |
| A2 | Any business member may edit or complete a shared task; only the creator, owner or admin may delete it |
| A4 | The e-ink device may sleep 15 minutes between polls (`refreshAfterSec` 900); a tap or the button wakes it |
| A5 | The two confirmations for a voice delete are enforced by the server |
| A6 | The e-ink screen shows all shared business tasks plus the user's own private ones |
| — | Error codes are not invented: the existing NestJS error shape is kept; the earlier custom `error.code` envelope is dropped |

Upload limits (A3) are not decided; see §10.5 and 01 §16.

## Change Log

| Date | Version | Change |
|---|---|---|
| 2026-08-07 | 1.0 | Recorded the implemented endpoint inventory, access rules, state transitions, media flow and payment guarantees. |
| 2026-08-08 | 1.1 | Added a backward-compatible API-version migration path, multi-device notification contract and CI controller-route drift detection; explicitly recorded the remaining lack of generated OpenAPI schemas. |
| 2026-08-09 | 1.2 | Added refresh/logout/session-revocation endpoints and authenticated private-media reads. |
| 2026-08-10 | 1.3 | Added generated OpenAPI drift enforcement, account locale updates and recipient-language notifications. |
| 2026-12-11 | 1.4 | Added §10, planned additions for the rewrite: services (bilingual, staff skills), business settings, capacity rules and the configurable cancellation window, report-media confirmation, tasks, companion-device pairing and display endpoints, voice commands (V1.5), shared report links and the public share page, rate limits and permissions. §1–9 describe the implemented API and are unchanged. |
| 2026-12-11 | 1.5 | §10.9 now points to 06 §13 and the `VoiceProposal` table for proposal storage. |
| 2026-12-11 | 1.6 | §10: corrected the `gray4` image size (4 levels = 2 bits per pixel = 96,000 bytes at 480×800; the earlier 192,000 assumed 16 levels). |
