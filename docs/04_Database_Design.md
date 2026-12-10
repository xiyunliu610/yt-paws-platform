# Y&T Paws Platform — Database Design

**Version:** 1.4
**Updated:** 2026-12-11
**Status:** §1–8 are implemented and describe the current Prisma/PostgreSQL schema. §9 describes **planned additions for the rewrite** (tasks, companion devices, shared report links, bilingual services, capacity rules, shop settings, voice-command proposals); nothing in §9 exists in `schema.prisma` yet.

## 1. Scope and source of truth

PostgreSQL is the transactional store and Prisma is the data-access layer. The executable source of truth is `yt-paws-backend/prisma/schema.prisma` plus the ordered SQL migrations in `yt-paws-backend/prisma/migrations`. This document explains that implementation; it does not replace migrations.

V1 intentionally supports one onboarded `Business`. Core rows already carry `businessId` where tenancy matters so a later multi-business release can extend the product without redesigning bookings and payments.

## 2. Relationship overview

```mermaid
erDiagram
  Business ||--o{ User : employs
  Business ||--o{ Service : offers
  Business ||--o{ Booking : receives
  User ||--o{ Pet : owns
  User ||--o{ Booking : creates
  User o|--o{ Booking : assigned
  Pet ||--o{ PetHealthRecord : has
  Pet ||--o{ Booking : attends
  Service ||--o{ Booking : selected
  Booking ||--o{ Payment : payment_history
  Payment ||--o{ StripeCheckoutAttempt : attempts
  Booking ||--o{ DailyReport : reports
  User ||--o{ Notification : receives
  User ||--o{ PasswordResetToken : resets
  User o|--o{ SecurityEvent : audit
```

## 3. Enumerations

| Enum | Values | Meaning |
|---|---|---|
| `Role` | `customer`, `staff`, `owner`, `admin` | `admin` is a business-scoped manager in V1, not a cross-business platform administrator. |
| `BookingStatus` | `pending`, `confirmed`, `in_progress`, `completed`, `cancelled` | Booking lifecycle. |
| `PaymentMethod` | `stripe`, `wechat_qr` | Supported payment rails. |
| `PricingUnit` | `flat`, `per_day` | One charge or calendar-day pricing. |
| `PaymentStatus` | `pending`, `pending_verification`, `paid`, `failed`, `refunded`, `cancelled`, `refund_pending` | Payment and refund state machine. |
| `CheckoutAttemptStatus` | `pending`, `succeeded`, `expired` | Individual Stripe Checkout Session state. |

## 4. Tables

### 4.1 Business and identity

| Model | Important fields | Rules |
|---|---|---|
| `Business` | `id`, `name`, `region?`, `wechatQrCodeUrl?`, `maxConcurrentBookings?`, timestamps | A null capacity means unlimited. QR code is an object-storage URL. |
| `User` | `businessId?`, unique `email`, password hash, profile fields, `locale`, `role`, `isActive`, `tokenVersion`, `mustChangePassword`, lockout fields, staff capacity, `deletedAt?` | Locale selects `en`/`zh` notification payloads; token version invalidates every session after security-sensitive changes. |
| `AuthSession` | `userId`, unique hashed refresh token, token version, device name, expiry/revocation/last-used timestamps | Rotating refresh-token session per device; access JWT carries its session ID. |
| `PushDevice` / `PushTicket` | unique Expo token; ticket ID, receipt status, attempts and next-check time | Multi-device delivery, receipt reconciliation and invalid-token cleanup. |
| `PasswordResetToken` | `userId`, unique `tokenHash`, `expiresAt`, `usedAt?` | Only the hash is stored. Tokens are one-use and cascade-delete with the user. Indexed by user and expiry. |
| `SecurityEvent` | `userId?`, `type`, `ipAddress?`, `emailHash?`, `metadata?`, `createdAt` | Persistent login/reset audit and rate-limit evidence. User deletion sets the relation null. Indexed for IP, email hash and user lookups. |

### 4.2 Pet care catalogue

| Model | Important fields | Rules |
|---|---|---|
| `Pet` | profile fields, `photoUrl?`, `ownerId`, timestamps | Access is owner-scoped except booking-specific care-details access for assigned staff/managers. |
| `PetHealthRecord` | `petId`, `type`, `date`, `nextDate?`, `notes?` | Health history belongs to a pet; V1 accepts the product-defined record type string. |
| `Service` | `businessId`, `name`, `description?`, decimal `price`, `pricingUnit`, `durationMinutes?`, `maxConcurrentBookings?`, `isActive` | Archive-only lifecycle through `isActive`; null capacity means unlimited. |

### 4.3 Booking and operations

| Model | Important fields | Rules |
|---|---|---|
| `Booking` | business/customer/staff/pet/service FKs, `unitPrice`, `pricingUnit`, `status`, `startDate`, `endDate` | Price and pricing unit are snapshots. End must be after start. Active overlap checks cover pet, business, service and assigned staff. Cancelled/completed rows do not consume capacity. |
| `DailyReport` | `bookingId`, `text?`, `mediaUrls[]`, `createdAt` | At least useful text/media is validated by the API. Media values are object-storage URLs. |
| `Notification` | `userId`, `title`, `body`, `readAt?`, `createdAt` | Created as booking/payment side effects; clients list and mark read. |

Capacity is concurrency-based, not a daily counter. An overlap uses the half-open interval rule `existing.startDate < requested.endDate AND existing.endDate > requested.startDate`; adjacent bookings therefore do not overlap. Business, service and staff limits are independently configurable, and null means no cap.

### 4.4 Payments

| Model | Important fields | Rules |
|---|---|---|
| `Payment` | `bookingId`, `method`, decimal `amount`, `status`, reference/audit fields, refund fields, `stripeRefundId?` | Full refunds only in V1. A booking cancellation does not mutate or refund its payment. |
| `StripeCheckoutAttempt` | `paymentId`, unique `sessionId`, `status`, `paymentIntentId?`, `createdAt` | Every new Checkout Session is retained so delayed webhooks can be reconciled safely. |

Three hand-written partial unique indexes enforce financial invariants that Prisma cannot express:

- one pending Stripe payment per booking;
- one active WeChat payment per booking;
- at most one `paid` or `refund_pending` payment across methods per booking.

Stripe refund requests use the Payment ID as the provider idempotency key. `refund_pending` reserves the paid slot during the provider call; reconciliation handles a crash after Stripe succeeds but before the final database write.

## 5. Index strategy

Primary keys are UUIDs and user email, push-device token, reset-token hash, and Stripe Session ID are unique. `business_singleton_unique` is a PostgreSQL expression index over a constant and atomically permits at most one V1 `Business`; it must only be dropped as part of the complete multi-business launch. Booking capacity queries use composite indexes on `(resourceId, status, startDate, endDate)` for pet, business, service and assigned staff. Customer history uses `(customerId, createdAt)`. Security-event, push-device and reset-token indexes support delivery, persistent rate limits and expiry cleanup.

The overlap checks run in serializable transactions. PostgreSQL indexes reduce the candidate set; the transaction isolation prevents two simultaneous requests from both observing spare capacity and committing beyond the configured cap.

## 6. Deletion and retention

Account deletion immediately disables authentication, increments `tokenVersion`, removes reset credentials and personal push access, and anonymizes identity fields. Pet/profile media and non-required personal care data are removed according to the implemented deletion service. Booking and payment records required for transaction, refund, tax, dispute and audit obligations are retained in de-identified form. Financial records must never be hard-deleted through an App endpoint.

The external account-deletion page and privacy policy must describe the same behavior. Production retention periods remain a legal/business configuration decision and must be stated before store submission.

## 7. Media storage

PostgreSQL stores object URLs, not image bytes. The media service issues short-lived S3/R2-compatible presigned PUT URLs for approved MIME types, size limits and purposes (`pet`, `report`, `wechat-qr`). Bucket CORS and lifecycle policies are production infrastructure settings.

## 8. Migration and production operations

- Apply committed migrations with `prisma migrate deploy`; never use `db push` in production.
- Review generated migrations with `--create-only`, because Prisma cannot model the partial payment indexes and may propose dropping them.
- Back up the production database automatically and test restoration.
- Run `/health/ready` after deployment; it performs a real database query.
- Monitor failed migrations, payment/webhook errors, long-lived `refund_pending` rows and backup age.

## 9. Planned additions for the rewrite (not implemented)

These changes come from the December 2026 revision (`01_Project_Overview.md` v0.25). The rewrite is a hand-built, from-scratch application, so they are written as a target schema; if any of them is also applied to the existing backend, it needs an ordinary Prisma migration (reviewed with `--create-only`, §8). Conventions below match §1–8: UUID primary keys, `Decimal(10,2)` money, native enums, hand-written SQL for partial indexes and `CHECK` constraints.

**What the rewrite does not redesign.** Authentication sessions (`AuthSession`, `tokenVersion`), push delivery (`PushDevice`, `PushTicket`), password reset, security events, payments and refunds, `User.locale`, and the private signed media-read flow stay exactly as in §4. A separate refresh-token table or `User.pushToken` field is **not** added.

### 9.1 Changed tables

| Model | Change | Rules |
|---|---|---|
| `Business` | Add `timezone` (IANA name, default `'Pacific/Auckland'`), `cancellationWindowHours Int?`, `mediaRetentionMonths Int` (default 12, `CHECK >= 1`). Remove `maxConcurrentBookings` (replaced by §9.3) | `timezone` decides "today" and how task times are read. `cancellationWindowHours` replaces the uniform 24-hour cutoff: a customer may cancel only if the booking starts at least that many hours away; null means no restriction. Migration sets Y&T Paws to 24 so behaviour is unchanged. Only owner/admin edit these |
| `Service` | Replace `name` / `description` with `nameZh?`, `nameEn?`, `descriptionZh?`, `descriptionEn?` (`CHECK nameZh IS NOT NULL OR nameEn IS NOT NULL`). Remove `maxConcurrentBookings` (replaced by §9.3) | The API returns both languages plus a resolved `name` / `description` in the caller's language, falling back to the other language when one is empty. Business-authored content is stored in both languages (01 §9) |
| `DailyReport` | Media moves from `mediaUrls String[]` to `MediaAsset` rows (§9.7) | `text` stays as typed, never translated |

`User.maxConcurrentBookings` (per-staff capacity) is unchanged.

### 9.2 Staff skills

| Model | Fields | Rules |
|---|---|---|
| `StaffService` | composite key `(staffId → User, serviceId → Service)`, both cascade on delete | Records which services a staff member can perform; this is how trainers and groomers are modelled (01 §5). The API rejects a link when the user's `businessId` differs from the service's, or the user is a customer. There is no service-category field |

### 9.3 Capacity rules

| Model | Fields | Rules |
|---|---|---|
| `CapacityRule` | `businessId`, `maxConcurrentBookings Int` (`CHECK > 0`), timestamps | Optional, owner-defined. No rows = unlimited |
| `CapacityRuleService` | composite key `(ruleId, serviceId)`, both cascade on delete | The services a rule applies to. **A rule with no linked services applies to the whole shop** |

This generalises the two nullable columns it replaces: a whole-shop rule is the old business-level limit, a rule linked to one service is the old service-level limit, and a rule linked to several services limits them together (for example "boarding (standard) and boarding (deluxe): at most 5 at once"). **Counting is unchanged from §4.3:** for each rule that applies to the requested service, count active bookings (not cancelled or completed) of the rule's services, or of all services when the rule has none, that overlap the requested range by `existing.startDate < requested.endDate AND existing.endDate > requested.startDate`; reject when that count plus the new booking would exceed `maxConcurrentBookings`. All applicable rules must pass. The check runs in the same serializable transaction as the existing pet, business and staff overlap checks. The existing `(serviceId, status, startDate, endDate)` and `(businessId, status, startDate, endDate)` booking indexes serve it.

### 9.4 Tasks

| Model | Important fields | Rules |
|---|---|---|
| `Task` | `businessId`, `createdById`, `visibility` (`business` \| `private`), `assigneeId?`, `title`, `notes?`, `date` (`@db.Date`), `startMinute?`, `endMinute?`, `status` (`todo` \| `done`), `completedAt?`, `recurrenceRule?`, `deletedAt?`, timestamps | Shop-wide or personal to-do items; the source for the app task list, the web client and the e-ink display (01 §3.5) |

- **Text.** `title` and `notes` are stored and shown exactly as typed, in whichever language they were entered; they are never translated. A task has no pet reference: "9:00 Mars drop-off" carries the pet name as free text.
- **Date and time.** `date` is the local calendar date in `Business.timezone`. `startMinute` / `endMinute` are minutes since local midnight (0–1439), not a SQL `time`, because Prisma returns `time` columns as a `Date` pinned to 1970-01-01 UTC, which invites time-zone bugs; an integer sorts correctly and has no zone. Null `startMinute` means no specific time. `CHECK endMinute IS NULL OR (startMinute IS NOT NULL AND endMinute > startMinute)`. Because time of day is stored as local time, daylight-saving changes cannot shift a task. (Bookings keep their own `DateTime` range as in §4.3; timed commitments live in Tasks.)
- **Visibility.** `business` tasks are visible to every member of the business; `private` tasks only to their creator. `CHECK visibility = 'business' OR assigneeId IS NULL`. `assigneeId` null means not assigned to anyone in particular.
- **Ordering** (every client and the e-ink renderer): open tasks before done; tasks with no time first, in creation order; then timed tasks by `startMinute`. `ORDER BY (status = 'done'), (startMinute IS NOT NULL), startMinute, createdAt`.
- **Recurring tasks** are not built; `recurrenceRule` is a reserved nullable text column intended for an iCalendar RRULE.
- **Deletion.** Soft delete through `deletedAt`; every read filters it out; a nightly job removes rows 30 days after deletion.
- **Indexes.** `(businessId, date) WHERE deletedAt IS NULL`, `(assigneeId, date) WHERE deletedAt IS NULL`, `(createdById, visibility)`.

### 9.5 Companion devices

| Model | Important fields | Rules |
|---|---|---|
| `Device` | `userId` (cascade), `businessId`, `name`, `secretHash`, `status` (`active` \| `revoked`), `screenWidth`, `screenHeight`, `grayLevels`, `lastImageHash?`, `lastSeenAt?`, `revokedAt?`, `createdAt` | A paired e-ink display. It authenticates with its own secret and never with a user JWT (01 §11). Only a hash of a long random secret is stored; the plain secret exists only on the device. `lastImageHash` lets the backend answer "unchanged" so the device skips a refresh |
| `PairingCode` | `userId` (cascade), `code` (6 digits), `expiresAt` (creation + 10 minutes), `usedAt?`, `createdAt` | Single-use code the user types into the device. Partial unique index `(code) WHERE usedAt IS NULL`; a nightly job deletes rows expired for more than a day |

A user may have at most 5 `active` devices. The pairing transaction locks the user row (`SELECT … FOR UPDATE`), counts active devices, then inserts. Revoking sets `status = 'revoked'` rather than deleting, leaving an audit trail. Index `(userId, status)`. Pairing-code attempts are rate limited by IP and code, because six digits alone are guessable.

### 9.6 Shared daily-report links

| Model | Important fields | Rules |
|---|---|---|
| `DailyReportShare` | `reportId` (cascade), unique `tokenHash` (SHA-256 of the random token in the URL), `createdById`, `expiresAt` (default creation + 7 days), `revokedAt?`, `createdAt` | Lets anyone holding the link view **one** report in a browser, with no login (01 §3.3, §11). The plain token is shown once, at creation. A link is valid while `revokedAt IS NULL AND expiresAt > now()`. A report can have several links. The public page exposes only that report's text, media and pet name — never the customer, address, phone or price. A nightly job deletes rows expired for more than 30 days |

### 9.7 Daily-report media

| Model | Important fields | Rules |
|---|---|---|
| `MediaAsset` | `businessId`, `reportId?` (cascade), `uploaderId`, `kind` (`photo` \| `video`), unique `objectKey`, `mimeType`, `sizeBytes?`, `status` (`pending` \| `ready` \| `deleted`), `readyAt?`, `deletedAt?`, `createdAt` | One uploaded file attached to a daily report. It replaces the `mediaUrls` array so the system knows **when** a file was confirmed, which retention needs |

The upload flow is §7's, unchanged: the media service issues a presigned PUT URL, the client uploads directly, and reads go through the authorised signed-GET redirect; the new row only records state. A nightly retention job takes `ready` assets whose `readyAt` is older than `Business.mediaRetentionMonths` (read at run time, so a changed setting applies to existing media), deletes the object, then marks the row `deleted`; it also deletes `pending` rows older than 24 hours. Indexes `(reportId)` and `(businessId, status, readyAt)`. Pet photos and the WeChat QR code are not `MediaAsset` rows and are not subject to report-media retention.

### 9.8 Deletion and account-deletion rules for the new tables

- Deleting a `Booking`'s reports cascades to their media rows and share links; the retention job also removes the stored files.
- Account deletion (§6): the user's `Device` rows are revoked and their secrets destroyed, `PairingCode` rows deleted, their private `Task` rows deleted, and business tasks they created keep the row with the creator de-identified. Report text and media are removed as §6 already requires.
- A `Service` that has bookings cannot be deleted, only archived (unchanged); `StaffService` and `CapacityRuleService` rows cascade with their service or staff member.

### 9.9 Decisions behind §9 (accepted 2026-12-11)

| # | Decision |
|---|---|
| D1 | Task times are integer minutes since local midnight, not SQL `time` |
| D2 | Soft-deleted tasks are purged after 30 days |
| D3 | Capacity is counted by the existing overlap rule (concurrent bookings), not by a per-night counter; the earlier "count each night" proposal is dropped |
| D4 | Notifications keep the implemented model (title and body rendered in the recipient's `User.locale` when created); no `messageKey` / `params` columns. The earlier proposal to store keys is dropped |
| D5 | The rewrite starts from a new schema; no data migration unless the current database holds real customer data |

### 9.10 Voice-command proposals *(V1.5)*

| Model | Important fields | Rules |
|---|---|---|
| `VoiceProposal` | `userId` (cascade), `deviceId?` (set null), `intent` (`add` \| `edit` \| `delete`), `payload` (jsonb, the validated fields), `targetTaskId?`, `status` (`pending` \| `awaiting_second_confirmation` \| `executed` \| `cancelled` \| `expired`), `expiresAt` (creation + 5 minutes), `createdAt` | Holds a parsed voice command between "show it to the user" and "confirm" (`06_AI_Agent_Design.md` §13.5). Confirmation is a conditional update on `status`, so it executes at most once. **No audio and no transcript are stored.** A nightly job deletes rows one day after `expiresAt`. Index `(userId, status, expiresAt)` |

## Change Log

| Date | Version | Change |
|---|---|---|
| 2026-08-10 | 1.2 | Added constrained User locale for recipient-language notification delivery. |
| 2026-08-07 | 1.0 | Documented the implemented PostgreSQL/Prisma model, capacity indexes, payment constraints, deletion retention and migration operations. |
| 2026-08-09 | 1.1 | Added per-device auth sessions and persistent Expo ticket/receipt state; corrected the retired User push-token field. |
| 2026-12-11 | 1.3 | Added §9, planned additions for the rewrite: Business time zone, cancellation window and media retention; bilingual Service fields; StaffService; CapacityRule and CapacityRuleService (generalising the current concurrent-booking columns); Task; Device and PairingCode; DailyReportShare; MediaAsset; deletion and retention rules. §1–8 describe the implemented schema and are unchanged. |
| 2026-12-11 | 1.4 | Added §9.10, `VoiceProposal` (voice-command proposals awaiting confirmation; no audio or transcript stored). |
