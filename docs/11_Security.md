# Y&T Paws Platform — Security

**Version:** 1.3
**Updated:** 2026-12-11
**Status:** §1–12 are the implemented V1 application baseline; production infrastructure and independent review remain launch gates. §13 describes **planned security design for the rewrite additions** (companion devices, shared report links, tasks, voice commands); none of §13 is implemented yet.

## 1. Security objectives

Protect customer identity, pet health/care data, booking operations and payment state; prevent cross-user/business access and financial state races; limit damage from credential theft; preserve auditable recovery without retaining unnecessary personal data.

## 2. Trust boundaries

The mobile App and all request bodies are untrusted. Authorization occurs in the backend. Stripe events cross a signature boundary; Expo, Resend, object storage and alert receivers are third-party processors. PostgreSQL and hosting secret storage are privileged infrastructure. A future AI provider is outside V1 and must remain behind an authenticated backend boundary.

## 3. Authentication and sessions

- Passwords are bcrypt hashes and DTOs enforce minimum input requirements.
- JWTs are signed with a production secret of at least 32 characters and have a fixed expiry.
- JWT validation reloads the User and checks `isActive`, `deletedAt`, `tokenVersion` and temporary-password state.
- Password change/reset, staff deactivation and account deletion increment `tokenVersion`, invalidating older JWTs on their next request.
- Staff receive generated temporary passwords and cannot use business APIs until changing them.
- Reset tokens use cryptographic randomness, store only hashes, expire and are single-use.
- Production cannot expose raw reset tokens.

Access JWTs carry an `AuthSession` ID. Random refresh tokens are stored only as hashes, rotate atomically and expire after 30 days. Logout revokes the current session; users can list/revoke individual devices; detected reuse revokes active sessions. Password/security changes still increment `tokenVersion` and remove every session.

## 4. Abuse prevention

Login failure counters lock an account temporarily after repeated failures. Persistent `SecurityEvent` rows enforce login and forgot-password limits using IP and normalized-email hash, while forgot-password responses do not reveal whether an account exists. Events also provide a limited security audit trail and are removed/expired under the documented retention policy.

Production should additionally enforce edge/WAF request limits and bot controls. Application limits are not a substitute for network-layer protection or provider quotas.

## 5. Authorization and tenancy

Controllers require JWT and role guards where appropriate; services enforce ownership, same-business membership and assigned-staff access. Customers access their pets/bookings/payments. Staff see assigned booking care/reports only. Owner/admin manage only their business. The V1 `admin` is business-scoped, not a platform superuser.

Financial actions re-check booking/payment ownership and business scope. Media upload signing is purpose- and role-scoped. UUID validation and DTO whitelist/forbid rules reject malformed IDs and unexpected body fields.

V1 permits only one Business. If onboarding is reopened, every customer discovery query and all tests must be reviewed for explicit tenant selection/isolation first.

## 6. Payment security

Stripe hosts card entry; this backend stores no PAN/CVC. Webhooks verify signatures against the raw body. Amounts derive from immutable booking price snapshots. Conditional writes, serializable booking transactions, partial unique indexes and Stripe idempotency keys protect duplicate payments/refunds. Ambiguous refunds remain pending for webhook/reconciliation rather than guessing.

Stripe live/test separation, dashboard access control, webhook rotation and reconciliation are operational responsibilities. WeChat confirmation is manual and requires owner/admin verification of the actual account.

## 7. Input, browser and network controls

- Global validation strips/forbids unknown fields and transforms DTO values.
- JSON bodies are limited to 1 MB; media uploads bypass the API through bounded presigned URLs.
- Production CORS requires explicit HTTPS origins and rejects wildcard/insecure origins.
- Public, object-storage and alert URLs require HTTPS.
- Trust proxy is fixed to one hop for hosting-proxy client IP handling.

CORS is not authentication, and native mobile requests may have no browser Origin. All endpoints still require normal JWT/ownership controls. Nest applies Helmet headers and a restrictive CSP (with inline allowances required by the small reset page); hosting must still terminate modern TLS, redirect HTTP and add/verify edge headers.

## 8. Media and secrets

Presigned uploads use random keys in a private bucket. New database values are authenticated `/media/files/:encodedKey` locators. The API verifies pet/report/business access and redirects to a 60-second signed GET. Legacy public URLs must be migrated; real-provider private-access verification remains a release gate.

Provider keys and JWT secrets exist only in backend/hosting secret storage. `EXPO_PUBLIC_*` values are public by design and must contain URLs/IDs only. Never commit `.env`, service-account JSON, signing keys or production exports. Rotate any secret suspected of exposure.

## 9. Privacy, deletion and retention

The App and external page provide deletion paths. Deletion disables access immediately, removes/anonymizes contact, pet-care, health, report media and notifications, while retaining minimal de-identified booking/payment facts needed for accounting, refunds, fraud and disputes. Public policy text and actual deletion code must stay aligned.

Collect only required fields, restrict support/log access, define production retention periods and document Stripe, Resend, Expo, storage and hosting processors in store privacy disclosures.

## 10. Logging, alerts and incident response

Operational alerts cover Stripe webhook failures, mail failures and stale refunds. Logs/alerts must exclude passwords, JWTs, reset tokens, object credentials, full provider payloads and unnecessary personal/media content.

Before public use, choose centralized error/log monitoring, define severity/on-call ownership and test incidents: leaked key, account compromise, cross-user access report, failed webhook, duplicate payment and unavailable database. Response includes containment/rotation, evidence preservation, customer/legal assessment, recovery/reconciliation and post-incident corrective work.

## 11. Production launch checklist

- Strong unique JWT secret and least-privilege provider credentials.
- Explicit HTTPS CORS/public/storage/alert domains.
- Live Stripe key and endpoint-specific webhook secret; dashboard MFA.
- Managed PostgreSQL TLS/private network, backups and restore test.
- Object-storage CORS/lifecycle and no legacy base64 data.
- Resend SPF/DKIM and restricted sender domain.
- APNs/FCM/EAS keys stored outside Git.
- Dependency and container vulnerability review.
- Full authorization E2E and physical-device regression.
- Privacy/Data Safety disclosures and support contact.
- Monitoring, alert receiver and incident owner confirmed.

## 12. Known limits and future hardening

Helmet/CSP, metadata-only request logging, global throttling, rotating per-device sessions, private signed media reads and push receipt processing are implemented. Platform-superadmin, centralized SIEM/error tracking, edge WAF configuration and independent penetration testing remain external gaps. Real private-bucket/provider/device verification, monitoring and penetration testing remain production evidence gates.

## 13. Planned: security for the rewrite additions (not implemented)

These controls accompany `01_Project_Overview.md` v0.25, `04_Database_Design.md` §9 and `05_API_Design.md` §10. §1–12 are unchanged: sessions, `tokenVersion`, abuse prevention, authorization, payments and media keep working as written.

### 13.1 Companion devices (e-ink display)

**Threats.** A stolen or lost device exposes the paired user's tasks; a guessed pairing code lets an attacker link their own device to someone else's account; a leaked device secret lets an attacker read and change that user's tasks; a device credential must never become a way into the rest of the API.

**Credential model.**
- A device has a public `deviceId` and a secret of at least 32 random bytes generated by the backend at pairing. Only a hash of the secret is stored (`Device.secretHash`); a fast hash such as SHA-256 is adequate because the secret is high-entropy random, not a password. Comparison is constant-time. The secret is returned once, in the pairing response, and never again.
- Requests send `Authorization: Device <deviceId>:<secret>`. A separate `DeviceAuthGuard` protects `/device/*` only. The user JWT guard rejects the `Device` scheme, and the device guard rejects `Bearer`, so the two credential types can never be substituted for each other.
- The device acts as one user, with one narrow scope: that user's tasks (view, toggle, soft delete after on-screen confirmation) and the voice-command endpoint. It cannot reach bookings, payments, pets, accounts, other users' private tasks or business settings. Authorization is re-evaluated against the paired user on every request, so deactivating or demoting the user takes effect immediately.
- A device never receives a user JWT, refresh token or `AuthSession`. Revocation is separate: a user can revoke their own devices, an owner/admin any device in the business; `status = revoked` takes effect on the next request, and the device is told to show a re-pair screen. A user may have at most 5 active devices.

**Pairing.**
- A code is six digits, valid 10 minutes, single use, and is created only by an authenticated user. Because six digits are guessable, pairing is rate limited per IP and per code (`05` §10.11), failures are logged as security events, and successful pairing sends the account holder an in-app notification ("a new device was paired") so an unexpected pairing is noticed and can be revoked.
- Only the device's own user can see their code; codes are never logged.

**Device-side requirements (firmware, V1.1).** TLS with certificate verification against a pinned root; never an insecure or unverified client. The secret is kept in non-volatile storage and not printed to serial logs. The screen shows task text, so a private task is visible to anyone looking at the device; screen cover is manual (`01` §16), and the owner can revoke a lost device from the app.

**Replay and staleness.** Each tap carries the screen `version`; the server rebuilds that screen and ignores a tap whose version no longer matches, so a delayed or replayed request cannot act on a different task than the one the user saw.

### 13.2 Shared daily-report links

**Threats.** Anyone who holds the link can view the report, including people it is forwarded to; links can be guessed, indexed by crawlers, leaked through the `Referer` header or the server logs, or outlive their purpose.

**Controls.**
- The token is at least 32 random bytes, encoded URL-safe; only its SHA-256 is stored (`DailyReportShare.tokenHash`) and lookup is by hash, so a database leak does not reveal usable links. The plain token is shown once, to the creator.
- Links expire (default 7 days, at most 30) and can be revoked at any time by the creator, the booking's customer, or the owner/admin; a revoked or expired link stops working immediately.
- Unknown, expired and revoked tokens return the same `404` page, so probing reveals nothing. The endpoint is rate limited by IP.
- The page shows only the pet name, that report's text and its media. It never shows the customer's name, phone, email, address, prices or any other report.
- Responses carry `Cache-Control: no-store`, `X-Robots-Tag: noindex, nofollow` and `Referrer-Policy: no-referrer`; the page loads no third-party scripts, fonts or trackers.
- Media on the page use signed storage URLs valid for 15 minutes, issued each time the page renders (the 60-second signed-GET redirect used for in-app reads cannot cover video playback, so this page is the one scoped exception; the exception applies only to media of that single report).
- **Logging.** Request logging must record the route pattern (`/s/:token`) and never the token value, including in error reports and the alert webhook payloads.
- **Residual risk, accepted and disclosed:** a link works for whoever receives it until it expires or is revoked, and chat apps may fetch it to build a preview. The sharing screen therefore states the expiry date, offers a revoke action, and the default lifetime is short.

### 13.3 Tasks

Tasks are authorized in the service layer, not only by route: a `private` task is readable and changeable only by its creator; a `business` task only by members of the same business; deletion follows `05` §10.6. Queries always filter by `businessId` and `deletedAt IS NULL`. Task titles are user-typed text: they are stored as typed, escaped wherever they are rendered (app, web client, e-ink image renderer) and length-limited by validation. Soft-deleted tasks are purged after 30 days.

### 13.4 Voice commands (V1.5)

Specified in `06_AI_Agent_Design.md` §13. The security-relevant points: audio is discarded right after transcription and never stored or logged; the transcript is not stored; the model has a closed, task-only tool set and no tool executes without human confirmation (two for deletes); every proposal is re-authorized at confirmation time; proposals expire after 5 minutes and execute at most once; the feature has its own flag, rate limits, spend ceiling and kill switch; provider keys exist only in backend secret storage. Privacy policy and store disclosures must be updated before it is enabled.

### 13.5 Shop settings and capacity rules

Only owner/admin can change the time zone, cancellation window, media retention and capacity rules, and each change is checked in the service layer. Lowering media retention can cause the next nightly job to delete older media permanently, so the app asks the owner to confirm. The retention job deletes only objects belonging to the business and only `ready` assets older than its configured period. Capacity checks run inside the existing serializable booking transaction.

### 13.6 Deletion and retention

Account deletion (§9) additionally revokes and destroys the user's device credentials, deletes their pairing codes, voice proposals and private tasks, and de-identifies the creator on business tasks they created (`04` §9.8). Expired pairing codes and voice proposals, expired share links, soft-deleted tasks and abandoned media uploads are purged by nightly jobs on the schedules in `04` §9.

### 13.7 Additional launch checks for these features

- Device guard and JWT guard cannot accept each other's credentials (tested).
- Pairing: rate limits active, a wrong or reused code gives the same response, the account is notified on success, the device limit is enforced under concurrent requests.
- Share page: headers present, same `404` for all invalid states, tokens absent from logs and alerts, signed media URLs expire.
- Firmware verifies TLS certificates and does not log the secret.
- Voice: provider configured for no retention and no training, disclosures updated, evaluation gates in `06` §13.9 passed, no audio or transcript in any log.
- Retention and purge jobs tested against a copy of real data volumes before enabling deletion.

## Change Log

| Date | Version | Change |
|---|---|---|
| 2026-08-07 | 1.0 | Documented implemented authentication, authorization, payment, media, deletion and configuration controls plus production responsibilities and known limits. |
| 2026-08-08 | 1.1 | Added Helmet/CSP, global throttling and privacy-safe request logging; elevated private media, monitoring, provider verification and penetration testing to explicit release evidence gates. |
| 2026-08-09 | 1.2 | Added rotating per-device refresh sessions and resource-authorized private media reads; retained real-provider verification as a release gate. |
| 2026-12-11 | 1.3 | Added §13, planned security design for the rewrite additions: companion-device credentials and pairing, shared report links, tasks, voice commands, shop settings, deletion and retention, and additional launch checks. §1–12 are unchanged. |
