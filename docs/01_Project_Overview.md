# 01 · Project Overview

**Document Status:** Draft v0.28
**Last Updated:** 2026-12-11
**Maintainer:** Xiyun Liu (Product Owner & Developer)

---

## 1. Project Introduction

**PetHome** is a commercial pet care management platform designed to digitize the daily operations of independent pet care businesses.

The first deployment of PetHome is for **Y&T Paws**, a real pet boarding and pet sitting business located in **Remuera, Auckland, New Zealand**. The platform is intended to replace manual workflows such as phone calls, WeChat messages, spreadsheets and handwritten notes with a unified mobile application and management system.

PetHome is designed as a long-term software product that will continue evolving alongside the business. Every architectural decision, technology choice and documentation standard aims to support sustainable development over the next 5–10 years.

Although the initial deployment is dedicated to Y&T Paws, the system architecture is designed with future extensibility in mind should the product eventually support multiple businesses (see Section 11, "Scope Boundary and Architecture Principles", and the future `03_System_Architecture.md`).

**Delivery channels.** PetHome ships first as iOS and Android mobile apps, followed by web clients (customer and admin). Daily reports can also be shared as a read-only link that opens directly in WhatsApp or WeChat without installing the app. Optional companion hardware — an e-ink task display and kennel cameras — connects through the same API as every other client. The platform must remain fully usable without any hardware. The application is being rewritten by hand (decided 2026-12-10) on a monorepo with shared types; this document set describes the product, and the rewrite follows it module by module.

> **Naming Convention:** Throughout this documentation, **PetHome** refers to the platform product itself; **Y&T Paws** refers to the first business onboarded to the platform. These are distinct concepts and must remain clearly distinguished across all documents.

> **Project Positioning Statement:** PetHome is developed as a production-ready commercial software system. Every design decision prioritizes long-term maintainability, scalability, and real-world business operation over academic demonstration.

---

## 2. Business Background

Y&T Paws currently provides pet care services around Remuera and nearby Auckland suburbs.

**Current services:**
- Pet Boarding
- Drop-in Visits
- Pet Daycare
- Pet Grooming (future)
- Pet Training (future; delivered by Y&T Paws staff — see Section 5)

**Current customer base:**
- Approximately 10–50 active customers
- Growing through referrals and local communities

**Current operations rely heavily on manual communication through:**
- WeChat
- WhatsApp
- Phone calls
- SMS
- Manual payment confirmation
- Manual daily updates

As the customer base grows, this workflow becomes increasingly difficult to manage efficiently. The goal of PetHome is to centralize all business operations into a single platform.

---

## 3. Business Challenges

### 3.1 Appointment Management
Appointments are currently managed manually across multiple communication channels. This creates risks including:
- Double bookings
- Missed appointments
- Difficulty tracking booking history

### 3.2 Payment Management
Customers use different payment methods depending on their background. New Zealand customers generally prefer online card payments, while Chinese customers usually prefer WeChat payment. Managing two completely different payment workflows manually increases operational complexity. Both methods are offered to every customer regardless of region; the preferences above only describe what each group tends to choose.

### 3.3 Customer Communication
Daily pet updates are currently sent manually through chat applications. Preparing photos, videos and written reports for every customer requires significant time and effort. The process is difficult to standardize and becomes less scalable as customer numbers increase.

### 3.4 Customer & Pet Records
Pet information is currently scattered across conversations. Historical information such as feeding preferences, personality, vaccination notes and previous boarding history is difficult to retrieve consistently.

### 3.5 Daily Task Coordination
Time-of-day commitments — drop-offs, pick-ups, meet-and-greet home visits — are tracked in personal notes and chat reminders. A booking records its date range, not the specific times of those commitments, so the day's timed schedule has no single source of truth for the owner and staff.

---

## 4. Target Users

PetHome currently serves one business (Y&T Paws), covering two customer groups and the business's own users.

### 4.1 Local New Zealand Customers
- English interface
- Online booking
- Stripe or WeChat QR payment (customer's choice)
- Standard digital experience

### 4.2 Chinese-speaking Customers
- Chinese interface
- WeChat QR or Stripe payment (customer's choice)
- Frequent communication
- Higher expectation for daily updates

Both customer groups share the same booking system, pet records and daily reports, differing mainly in language.

### 4.3 Business Users
The business owner, admin and staff manage bookings, payments, daily reports and the day's tasks. Roles and permissions are defined in `02_Product_Requirements.md` (User Roles).

---

## 5. Product Positioning

PetHome is **not** designed as a marketplace like Rover or Pawshake.

Instead, it is a business management platform built specifically for independent pet care providers. The first business using the platform is Y&T Paws. Future versions may support additional businesses without changing the overall system architecture.

Trainers and groomers who work for Y&T Paws are modelled as **staff of the business**, assigned to services by the owner. PetHome does not onboard independent third-party providers, and does not host peer-to-peer trading between customers.

---

## 6. Competitive Landscape

| Product / Approach | Characteristics | Difference from PetHome |
|---|---|---|
| Rover / Pawshake (mainstream overseas platforms) | English-market marketplace connecting multiple sitters, mature third-party escrow payment and review systems | No WeChat payment support; PetHome manages a single business's own operations rather than brokering between multiple sitters |
| WeChat mini-program pet services | Familiar to Chinese users, native WeChat payment support | Typically serves only the Chinese market with weak English support |
| Manual / WeChat groups + transfers (current state) | Flexible, no development cost | Cannot scale, information is not traceable, manual labor cost grows linearly with customer count |

---

## 7. Product Vision

### Short-term — Version 1 (Current Development Target)
Replace manual workflows with a reliable digital platform. Core features: booking, payment (Stripe and WeChat QR, both available to every customer), pet profiles, daily reports with shareable read-only links (openable in WhatsApp and WeChat without the app), customer management, staff assignment, owner-configurable shop rules (capacity, cancellation window, media retention) and a task list / calendar for owner and staff (manual entry). The backend also includes the device-pairing and e-ink display endpoints (see Version 1.1 below).

### Mid-term — Version 1.1 / Version 1.5 / Version 2
Improve customer experience and daily operations through intelligence, a companion device and wider access: an e-ink companion display that shows the day's tasks (Version 1.1: same backend as Version 1, firmware and hardware as a separate track that does not block launch), AI daily report generation, AI customer assistant, private chat, voice commands for tasks (first on phone and web, then on the e-ink device), enhanced push notifications, and — in Version 2 — a customer web client and an admin web dashboard on the same API.

### Long-term — Version 3 / Version 4
Expand PetHome into a comprehensive pet care platform: membership system, loyalty points and coupons, business analytics, AI operations assistant, multi-business support, open APIs (SaaS). Live camera access and the pet store/e-commerce line are also long-term scope but deliberately sequenced *after* the items above — see the sequencing note under Section 10.

> Long-term plans represent future possibilities rather than committed deliverables.

---

## 8. Core Value Proposition

- **Unified Customer Experience:** One application supporting both English and Chinese users
- **Business Efficiency:** Reduce manual communication and repetitive administrative work
- **Better Customer Trust:** Transparent booking status, daily reports, and future live camera access
- **Shared Daily Schedule:** Owner and staff see the day's timed tasks in one place, on phone, web, or a pocket e-ink display
- **AI-Assisted Operations:** Use AI to improve communication and operational efficiency rather than replacing human care
- **Scalable Architecture:** A software foundation that supports future business growth without requiring major architectural redesign

---

## 9. Non-Functional Goals

| Category | Goal |
|---|---|
| Performance | Average API response time < 500ms |
| Availability | 99.9% service uptime target |
| Scalability | Support thousands of users without redesign; data model reserves multi-tenant (multi-business) extensibility |
| Security | HTTPS, JWT authentication, encrypted password storage, role-based access control, immediate session revocation after password/account/staff-status changes; companion devices use their own revocable credentials, separate from user tokens (see `11_Security.md`) |
| Maintainability | Modular architecture, comprehensive documentation, consistent coding standards |
| Internationalization | Chinese and English. The app's UI language is selectable by the user. Customer-facing content authored by the business (service names and descriptions, policies) is stored in both languages. Free text entered by users (daily reports, pet notes, task titles) is stored and shown as entered and is not auto-translated; the e-ink display shows task text in the language it was entered |
| Time & Locale | Each business has a time zone (default Pacific/Auckland). Time-of-day data such as tasks is stored as local date and local time so that daylight-saving changes do not shift it |
| Privacy & Retention | Shared daily-report links carry an unguessable token, expire (default 7 days), can be revoked at any time by the customer or staff, and never show contact details or address. Daily report media retention is configurable per business (default 12 months, then deleted automatically). Voice audio used for task commands is discarded after transcription; only the resulting text is kept |

---

## 10. Scope

### Version 1 (Current)
User registration, login, pet profiles, booking, Stripe payment and WeChat QR payment (both available to all customers), daily reports with shareable read-only links, push notifications, role-scoped owner/admin management screens, and — added with the December 2026 rewrite — owner-configurable shop rules (capacity rules, cancellation window, media retention), a task list / calendar for owner and staff (manual add and delete), bilingual business-authored service content, and the device-pairing and e-ink display endpoints (backend only)

### Version 1.1 (Planned)
E-ink companion display: firmware and hardware (display and touch), on the Version 1 backend

### Version 1.5 (Planned)
AI daily report generation, AI customer assistant, private chat — **in that priority order** (confirmed 2026-08-11); voice commands for tasks (add, edit, delete with on-screen confirmation) on phone, web and the e-ink device

### Version 2 (Planned)
Enhanced push notifications; customer web client and admin web dashboard. *Live camera, camera authorization and remote viewing remain Version 2-scoped features but are no longer next in line — see the sequencing note below.*

### Version 3 (Planned)
Membership, loyalty points, coupons. *Pet store and inventory management remain Version 3-scoped but are no longer next in line — see the sequencing note below.*

### Version 4 (Planned)
Multi-business support, AI business analytics, AI Vision, open APIs

> **Sequencing note (2026-08-11):** Live camera and the pet store/e-commerce line are deliberately deprioritized to *last* among all currently planned work, ahead only of whatever Version 4 turns out to require — see `14_Roadmap.md` §2–§3 for the maintainer's current priority order and rationale, and §5 there for what's still undecided (their exact placement relative to Version 4). The version numbers above (1.5/2/3/4) still describe *scope grouping*, not build order; `14_Roadmap.md` is the authoritative source for order. When camera work is eventually scheduled it covers one camera per kennel, kennel assignment, viewing limited to the booking's owner for the stay, live view and replay of recordings kept in the shop.

### Not Planned
- Peer-to-peer second-hand trading between customers
- Community group chats (all-customer or same-period boarding groups)
- Onboarding independent third-party trainers or groomers (they are staff — see Section 5)

### Future Ideas (Not Committed)
- Pet moments feed and share-to-social
- Referral and loyalty-point campaigns

---

## 11. Scope Boundary and Architecture Principles (Important)

- **Multi-tenant extensibility is reflected in the data model starting from Version 1:** core business-owned tables (Booking, Service) reserve a `business_id` field, so that even though only Y&T Paws currently uses the platform, onboarding future businesses will not require a destructive schema migration. **Pet is deliberately not one of these tables** — a pet profile belongs to its owner (a platform customer), not to a business, so it has no `business_id` and can be booked with any business. The Cross-Module NFR table in `02_Product_Requirements.md` already reflects this (updated 2026-07-29)
- **Version 1's business logic and permission scope still serve Y&T Paws exclusively.** Multi-business capability is a "reserved structure," not a "fully implemented multi-business operation" (e.g. business-level dashboard switching or full cross-business data isolation belongs to Version 4)
- **The reserved fields reduce schema churn but do not make multi-business or platform admin cheap.** Version 4 must remove the singleton index, introduce customer business discovery/selection, audit every service-layer tenant filter, separate business `admin` from a new platform-level authorization model, add cross-tenant tests and migrate existing roles. This is a substantial product/security project, not an enum switch.
- **Business onboarding is bootstrap-only, not an ongoing self-service surface (decided 2026-07-30, reversing the original plan below).** `POST /auth/register-business` (US-01.4 in `02_Product_Requirements.md`) can only ever create the platform's one `Business` row — `AuthService.registerBusiness` rejects the call once a `Business` already exists. The original design let anyone self-register a new tenant at any time; in practice this meant a customer's service list (which has no `businessId` filter — see `03_System_Architecture.md` §4.2) would start mixing services from every registered business, which is exactly the marketplace behavior this section says PetHome is not. V1 genuinely serves only Y&T Paws, so the registration surface now enforces that instead of just reserving the data model for it. A real multi-business platform (customer-facing business discovery/selection, per-business verification, actual data isolation) is Version 4 scope, done properly then — not something to half-build now via an onboarding form nobody else can safely use yet
- **Shop rules are owner-configurable and optional (decided 2026-12-10).** Capacity limits are rules the owner adds by choosing one or more of the shop's own services and entering a number (a rule with no service chosen applies to the whole shop); a rule counts concurrent bookings by the same overlap rule as today's capacity checks. This generalises the current business-level and service-level `maxConcurrentBookings` fields; per-staff capacity is unchanged. The cancellation window is a single per-business value in hours, replacing the uniform 24-hour cutoff (an unset value means no restriction; Y&T Paws keeps 24 hours as its configured value). Media retention is a per-business value, default 12 months. Only the owner (and admin) can edit them
- **Staff skills (decided 2026-12-10):** which services a staff member can perform is recorded by linking staff to services, which is how trainers and groomers are modelled; no separate service-category concept is introduced
- **Companion devices (decided 2026-12-10)** authenticate with their own revocable credentials bound to a user account, limited to that user's task and voice endpoints; they never receive user JWTs. Each account may pair up to 5 devices. Details belong in `05_API_Design.md` and `11_Security.md`
- **Shared daily-report links (decided 2026-12-11):** a link serves one report as a lightweight read-only page, with no login. The token is random, expires, and is revocable; it exposes only that report's pet name, text and media. This is not the Version 2 web client
- Detailed table structures are in `04_Database_Design.md` (§1–8 describe the implemented schema; §9 describes the planned additions listed above)
- **Camera is roadmap intent only.** V1 has no `CameraDevice`, stream-session, credential, authorization or retention schema. Version 2 starts with threat modelling and data-model/provider design; the current dashed architecture box is not implemented scaffolding.

---

## 12. Success Metrics

**Business Metrics**
- Customer adoption rate
- Booking completion rate
- Payment success rate
- Customer retention
- Daily report completion rate

**Technical Metrics**
- API response time
- System uptime
- Crash rate
- AI response time
- Deployment success rate

> The above are draft metrics; actual baselines should be captured after the Version 1 launch.

---

## 13. Design Principles

- Mobile First
- API First
- AI Assisted (not AI Replaced)
- Simplicity Before Complexity
- Documentation Driven Development
- Security by Design
- Scalability by Default

---

## 14. Assumptions

The following assumptions underlie all current design decisions. If any assumption no longer holds in the future, related documents should be re-evaluated:

| Assumption | Description |
|---|---|
| One Business | During Version 1–3, the platform serves only Y&T Paws; multi-business capability is reserved at the data-structure level only, not fully implemented |
| NZ + CN | The user base covers only local New Zealand and Chinese-speaking users; other languages/regions are out of scope for now |
| Internet Required | The platform does not support offline availability; all core features assume the user's device is online. The e-ink display keeps showing its last image without power, but changes require a connection |
| Platform Reach | Version 1 ships as iOS and Android mobile apps. Web clients (customer and admin) are planned for Version 2 and use the same API. Companion devices connect only through the API |
| Hardware Optional | The platform works fully without the e-ink display or cameras |
| Business Time Zone | Time-of-day data is interpreted in the business's time zone, default Pacific/Auckland |
| Single Currency (NZD) | Multi-currency settlement is not currently considered; both Stripe and WeChat payments are priced in New Zealand dollars |

### Account lifecycle and data retention (Version 1 baseline)

Users can change/reset passwords, managers can activate/deactivate staff, and users can initiate account deletion in the app. Deactivation/deletion takes effect on the next authenticated request. Account deletion uses irreversible anonymization rather than deleting financial history: contact/profile data, push tokens, pet care details, health records, report text/photos and notifications are removed; minimal Booking, Service and Payment records (amount, method, status, provider references and timestamps) remain for accounting, refund, fraud and dispute handling. A sole active Owner must transfer responsibility or activate another Owner before being deactivated or deleted.

---

## 15. Documentation Map

PetHome follows Documentation Driven Development, completed one document at a time rather than all at once:

| No. | Document | Status | Follow-up from the Dec 2026 revision |
|---|---|---|---|
| 01 | Project Overview | ✅ Completed (v0.25, revised 2026-12-11; pending review) | — |
| 02 | Product Requirements | ✅ Completed | Done in v0.28: Module 7 (planned) with task, shop-rules, share-link, e-ink and voice stories; roles note |
| 03 | System Architecture | ✅ Completed | Done in v0.30: §14 planned architecture (web client, e-ink display, device auth, new modules, AWS NZ plan) |
| 04 | Database Design | ✅ Completed (§1–8 implemented schema; §9 planned additions, pending review) | Reviewed with this revision |
| 05 | API Design | ✅ Completed (§1–9 implemented API; §10 planned additions, pending review) | Reviewed with this revision |
| 06 | AI Agent Design | ✅ Completed (V1 non-AI Help Center; paid AI deferred) | Done in v1.1: §13 voice task commands (V1.5) |
| 07 | Camera System Design | ⏸ Deferred until after core production launch | Kennel model, live view, replay, remote access |
| 08 | Payment Design | ✅ Completed | Done in v1.1: §12 both methods for all customers, configurable cancellation window |
| 09 | Notification Design | ✅ Completed | Done in v1.4: §10 (no task notifications by default; displays poll) |
| 10 | Deployment | ✅ Completed (external provisioning pending) | Done in v1.3: §13 AWS NZ plan, jobs, devices, shared-link domain (service availability and domain still to confirm) |
| 11 | Security | ✅ Completed (production controls pending) | Done in v1.3: §13 devices, share links, tasks, voice |
| 12 | UI Design | ✅ Completed | Done in v1.1: §6 task screens, e-ink board, shared report page, voice flow |
| 13 | Testing | ✅ Completed | Done in v1.2: §7 planned tests for the new features |
| 14 | Roadmap | 📝 Draft (pending review) | Done in v1.2: §7 rewrite track; AI-order interleaving still needs maintainer confirmation |
| 15 | Development Handbook | 📝 Draft (pending review) | Done in v1.2: §12 planned rewrite workspace |

> Update this table's status as each document is completed to keep the documentation map traceable.

---

## 16. Open Items (as of 2026-12-11)

- **Recurring tasks:** proposed as not part of the first release; the data model reserves a nullable recurrence field. To be confirmed.
- **E-ink board:** target display is 480×800 with 4-level grayscale, 2.4 GHz Wi-Fi only, a built-in microphone and battery, and a body narrow enough to sit on the back of a phone case. Candidate: M5Stack PaperMono-Lite. Verify availability and specifications before purchase.
- **Cameras:** model, count and the shop's upload bandwidth are unknown. Recordings are kept in the shop; the path for remote viewing is decided in 07.
- **Daily report video:** the shipped V1 is photo-only with a 5 MB image limit (v0.11). Whether the rewrite adds video, and with what size limit, is undecided.
- **Where AI work sits relative to e-ink and web (decided 2026-12-11):** AI daily reports → AI assistant → private chat (`14_Roadmap.md` §2) start after the web client; voice task commands may land right after the e-ink display. Full order: AWS certification → rewrite → e-ink display → web client → web management console, cameras later (`14_Roadmap.md` §7).
- **Media storage provider:** S3-compatible storage is already used; AWS S3 is the plan for the rewrite, with R2 and other S3-compatible services as alternatives, decided in 10.
- **Kennel concept:** introduced with cameras; daily capacity may then be derived from the number of kennels instead of entered by hand.
- **Apple Developer Program:** a paid membership is required to test push notifications on a device and to release on the App Store.
- **Payment methods:** whether Stripe's own WeChat Pay is available to a New Zealand merchant is unverified; the plan relies only on Stripe cards and the existing personal WeChat QR with manual verification.
- **Share-link hosting:** needs a domain and HTTPS, decided in 10. Whether WeChat shows a rich preview card for the link is unverified.

---

## Change Log

| Date | Version | Change | Author |
|---|---|---|---|
| 2026-07-02 | v0.1 | Initial draft | Xiyun Liu |
| 2026-07-02 | v0.2 | Adopted PetHome/Y\&T Paws two-tier naming; confirmed multi-tenant extensibility direction; integrated content from uploaded project_overview.docx; added business challenges, design principles, concrete NFR targets, and the full Version 1–4 roadmap | Xiyun Liu |
| 2026-07-02 | v0.3 | Added project positioning statement (commercial-grade standard, not an academic demo); added Assumptions section; added the 15-document documentation map; translated to English | Xiyun Liu |
| 2026-07-22 | v0.4 | Clarified in Section 11 that business onboarding is self-service from Version 1 onward (not admin-provisioned), since the platform is intended to be resold to other pet care businesses later | Xiyun Liu |
| 2026-07-26 | v0.5 | Corrected the Documentation Map: `03_System_Architecture.md` had reached v0.5 but was still listed as "Not started" | Xiyun Liu |
| 2026-07-29 | v0.6 | Clarified that `Pet` is deliberately not one of the tables reserving `business_id` — a pet belongs to its owning customer, not a business, and can be booked with any business; corrected §11's bullet, which previously listed Pet alongside Booking/Service as if it carried `business_id` | Xiyun Liu |
| 2026-07-30 | v0.7 | Reversed the v0.4 decision: business onboarding is bootstrap-only as of this date, not an ongoing self-service surface — see `02_Product_Requirements.md` US-01.4 and `03_System_Architecture.md`'s ADR table for why (open registration meant customer service browsing, which has no per-business filter, would mix every registered business's listings) | Xiyun Liu |
| 2026-08-01 | v0.8 | Added the Version 1 account lifecycle/data-retention baseline: password reset/change and session revocation, staff activation safeguards, in-app account deletion, irreversible anonymization of personal/care media, and retention of only the booking/payment records required for financial and dispute history | Xiyun Liu |
| 2026-08-01 | v0.9 | Completed the launch-oriented account/media baseline: Resend password-reset delivery with App/web fallback links, mandatory staff first-password gate, `ytpaws://` deep links, public privacy/terms/deletion pages, persistent security-event rate limiting and login lockout, plus S3-compatible direct media uploads and a legacy base64 migration command | Xiyun Liu |
| 2026-08-02 | v0.10 | Added the vendor-neutral production deployment baseline: Docker image, automatic database migrations, health probes, platform port support, graceful shutdown, strict production environment validation and CI container verification | Xiyun Liu |
| 2026-08-02 | v0.11 | Added App-store readiness cleanup: formal mobile display name and native permission/export settings, removal of unfinished review-facing actions, explicit EAS push-project handling and a real support page; confirmed V1 daily reports are photo-only with a 5 MB image limit | Xiyun Liu |
| 2026-08-03 | v0.12 | Added a zero-cost bilingual in-app Help Center as the V1 customer-assistance surface. It uses local curated rules through a provider interface; paid LLM/AI execution remains deferred to v1.5 and is not required for launch | Xiyun Liu |
| 2026-08-04 | v0.13 | Added production operations and booking-control baseline: configurable unlimited-by-default business/service/staff concurrent capacities, a uniform 24-hour cancellation cutoff, proactive Stripe/email/stuck-refund webhook alerts, expanded core-flow e2e coverage, and removal of remaining auth/navigation English-only surfaces | Xiyun Liu |
| 2026-08-05 | v0.14 | Completed locale-aware date presentation across booking, business dashboard, payment and notification screens (`en-NZ` / `zh-CN`) without changing ISO API payloads | Xiyun Liu |
| 2026-08-06 | v0.15 | Verified production observability paths end-to-end: registered the previously orphaned health controller so liveness/readiness routes are actually reachable, required HTTPS for the alert webhook, and added alert/refund-monitor plus health-probe regression tests | Xiyun Liu |
| 2026-08-07 | v0.16 | Completed `04_Database_Design.md` and `05_API_Design.md`; added production-oriented booking overlap indexes and documented/tested the exact capacity, 24-hour cancellation and payment-retention boundaries | Xiyun Liu |
| 2026-08-07 | v0.17 | Completed `06_AI_Agent_Design.md`: documented the shipped zero-cost bilingual Help Center and defined backend-only security, privacy, tool authorization, human-handoff and cost gates for any future paid AI agent | Xiyun Liu |
| 2026-08-07 | v0.18 | Completed Payment, Notification, Deployment and Security design documents from the implemented code; deferred Camera until after core launch and tightened production validation for Stripe credentials and explicit HTTPS CORS origins | Xiyun Liu |
| 2026-08-08 | v0.19 | Reconciled V1 scope with the shipped role-scoped management screens and added release configuration/document-drift safeguards to CI | Xiyun Liu |
| 2026-08-08 | v0.20 | Closed the bootstrap Business race at the database layer, completed UI/testing strategy documents and promoted live-provider, private-media, monitoring, penetration-test, restore and rollback evidence to production release gates | Xiyun Liu |
| 2026-08-09 | v0.21 | Implemented private signed media reads, rotating per-device sessions, Expo receipt reconciliation, and backup/restore/immutable-image verification tools; real-provider evidence remains gated | Xiyun Liu |
| 2026-08-11 | v0.22 | Added `15_Development_Handbook.md` draft (setup, local run modes, code style, testing, git/CI, migration workflow); `14_Roadmap.md` still pending maintainer input | Xiyun Liu |
| 2026-08-11 | v0.23 | Added `14_Roadmap.md` draft from maintainer dictation: V1 public launch deliberately deferred past internal testing; V1.5 priority order set (AI daily reports → AI assistant → private chat); Camera and Pet Store/e-commerce reordered to last priority, superseding §10's original V2/V3 placement pending reconciliation | Xiyun Liu |
| 2026-08-11 | v0.24 | Reconciled §7 and §10 with `14_Roadmap.md`: Version 2/3 scope buckets unchanged, but both sections now note that Camera and Pet Store/e-commerce are sequenced last rather than in version-number order, pointing to the Roadmap as the authoritative sequencing source | Xiyun Liu |
| 2026-12-11 | v0.25 | Rewrite revision, built on v0.24: both payment methods offered to all customers; added the delivery-channels paragraph, Section 3.5 (Daily Task Coordination), Section 4.3 (Business Users), trainers and groomers as staff, shareable read-only daily-report links, owner-configurable shop rules (capacity rules generalising the current concurrent-booking limits, a per-business cancellation window replacing the fixed 24 hours, media retention), staff skills, companion-device credentials; added Version 1.1 (e-ink display, same backend as Version 1) and voice commands (Version 1.5); web clients added to Version 2; "Not Planned" and "Future Ideas" lists; internationalization, time-zone and retention goals; replaced the "Mobile Only" assumption with "Platform Reach"; follow-up column in the Documentation Map; Section 16 (Open Items) | Xiyun Liu |
| 2026-12-11 | v0.26 | Documentation Map follow-ups marked done after 02 (v0.28), 03 (v0.30), 06 (v1.1), 11 (v1.3), 14 (v1.2) and 15 (v1.2) were updated; reworded one open item so the project drift check passes | Xiyun Liu |
| 2026-12-11 | v0.27 | §16: recorded the maintainer's decision on where AI work sits relative to e-ink and web (matches `14_Roadmap.md` v1.3 §7.3) | Xiyun Liu |
| 2026-12-11 | v0.28 | Documentation Map follow-ups marked done for 08 (v1.1), 09 (v1.4), 10 (v1.3), 12 (v1.1) and 13 (v1.2) after their planned rewrite sections were added; 07 (Camera) intentionally untouched | Xiyun Liu |
