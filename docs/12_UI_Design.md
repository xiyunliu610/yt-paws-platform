# Y&T Paws Platform — UI Design

**Version:** 1.1
**Updated:** 2026-12-11
**Status:** Current V1 implementation baseline.

## 1. Principles

- English and Simplified Chinese are equal product surfaces; navigation, actions, errors, dates and system notifications must not be English-only.
- Role-based navigation exposes only actions the backend authorizes. Hiding UI is usability, never the security boundary.
- Destructive and financial actions require explicit confirmation, visible state and recoverable error feedback.
- Empty, loading, denied and failed states are designed states, not blank screens.
- The visual system uses warm neutral backgrounds, dark green primary actions and high-contrast status/error colors.

## 2. Navigation by role

| Role | Primary surfaces |
|---|---|
| Customer | Home, booking, pets, booking details/care reports, payments, notifications, profile/help |
| Staff | Assigned work, booking care information, daily report composition, notifications, profile |
| Owner/admin | Business home, booking lifecycle/assignment, staff/services/settings, payment verification/refunds, notifications |

The V1 `admin` UI is business-scoped and owner-equivalent. It is not a platform-superadmin console.

## 3. Shared interaction requirements

- Forms disable submission while pending and surface server validation without discarding entered data.
- Network sections expose retry actions when retry is safe.
- Dates use the selected locale while API/storage values remain ISO timestamps.
- Images have a non-image fallback; uploads enforce photo type/count/size before transfer.
- Payment state is read from the backend after provider return; redirects are not treated as proof of payment.
- Care information is visible only to the booking customer, assigned staff and same-business owner/admin.

## 4. Accessibility and store gate

Before store submission, verify dynamic text scaling, screen-reader labels for icon-only controls, color contrast, touch targets, keyboard avoidance, reduced-motion behavior and both language layouts on small and large physical devices. Accessibility failures on authentication, booking, payment, cancellation, refund or account deletion block release.

## 5. Known gaps

The repository does not yet contain automated screenshot/visual-regression or accessibility tests. Physical-device review, final store assets and provider-hosted Stripe screens remain release checklist items.

## 6. Planned UI for the rewrite (added 2026-12-11)

> Planned, not implemented. §1–§5 describe the shipped V1 screens. The new surfaces below follow the same principles (§1) and interaction rules (§3).

### 6.1 Language

The app has a CN/EN toggle (already a V1 requirement). User-typed task text is shown exactly as typed in the app and on the e-ink display; headings and button labels follow the viewer's language.

### 6.2 Navigation additions

| Role | New surfaces |
|---|---|
| Staff | Today's tasks (day view), add/edit task, private-task toggle, share a daily report link, voice button (V1.5) |
| Owner/admin | All of the above, plus device pairing and device list, shop rules (cancellation window, capacity rules, staff skills), bilingual service editor |
| Customer | No task or device screens. Opens shared report links in a browser (§6.5) |

### 6.3 Task screens

- Day view groups tasks by time, then untimed tasks; completed tasks are struck through and collapsed. Private tasks carry a lock marker.
- Create/edit form: title, date, optional start/end time, notes, assignee, visibility. Entered data is kept on a validation error (§3).
- Completing a task is one tap. Deleting needs explicit confirmation and is visible only to the creator, owner and admin.
- Times display in the business time zone; if the phone zone differs, a small notice says so.

### 6.4 E-ink board (Version 1.1)

- Canvas 480×800 portrait, four gray levels, black text on white, no animation or colour-only meaning.
- Layout, top to bottom: header (date and business name), task rows, footer (page up/down, last-refresh time).
- Each task row has one checkbox touch region and one row region; every region is at least 64×64 px so a finger can hit it. Regions are returned by the server with the image, never hard-coded in firmware.
- At most 8 task rows per page; longer lists page with footer buttons. Task text is truncated with an ellipsis, never scaled below a legible size.
- States designed as screens: not paired (shows how to pair), revoked (re-pair), offline (last known board with a "not updated" mark), empty day.
- Partial refresh for checkbox changes; full refresh on a timer to limit ghosting.

### 6.5 Shared report page (web)

Single read-only page: business name, pet name, report text and photos, date. No login, no phone, address, payment or account details. Expired and revoked links show the same plain "link expired" page. Works at phone width and loads without JavaScript framework dependencies so it opens quickly inside WhatsApp and WeChat in-app browsers.

### 6.6 Voice (V1.5)

A microphone button opens a listening sheet, then a **proposal card** that states the exact change (add/edit/delete, which task, which time). Nothing is saved until the user confirms. Deleting shows a second, separate confirmation. An unclear command shows "didn't catch that" with retry and a typed-edit option. The sheet states that audio is not stored.

### 6.7 Web dashboard (later)

Owner/staff screens reuse the mobile information architecture at desktop widths; no separate design is needed before the web phase starts.

### 6.8 Added accessibility checks

Task checkboxes and the microphone button need screen-reader labels; the proposal card must be readable by a screen reader before the confirm control; e-ink contrast and touch-target size are checked on the physical device.

## Change Log

| Date | Version | Change |
|---|---|---|
| 2026-08-08 | 1.0 | Recorded the shipped role navigation, bilingual/error-state rules and store accessibility gate. |
| 2026-12-11 | 1.1 | Added §6 planned UI: task screens, device pairing and shop rules, e-ink board layout, shared report page, voice proposal/confirmation flow and added accessibility checks; §1–§5 unchanged. |
