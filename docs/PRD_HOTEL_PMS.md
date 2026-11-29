# PRD (EN) — Hotel Property Management System (Companion Summary)

> **STATUS: LEGACY / SUPERSEDED (updated 2026-11-29, commit `d26f113`).**
> Dokumen ini dipertahankan sebagai **ringkasan eksekutif berbahasa Inggris**. Sumber kanonik dan paling detail:
> - `docs/PRD.md` — product requirements + UX flow (Bahasa Indonesia)
> - `docs/TECH_SPEC.md` — arsitektur, modul, binding
> - `docs/TECH_SPEC_SUPABASE.md` — skema tabel & kontrak RPC
> - `docs/dokumentasi.md` — panduan operasional langkah demi langkah
>
> Isi di bawah sudah disinkronkan dengan sistem terkini dan tidak lagi memuat klaim lama (mis. "build rusak", "OCR ganda", "modul belum terhubung").

---

## 1. Executive Summary

**NG Hotel Management** is a zero-build, browser-based Property Management System for small-to-medium hotels. It runs as a static SPA (vanilla ES6 modules, Tailwind CDN, Phosphor Icons) on top of Supabase (PostgreSQL + PostgREST + RPC + Storage).

The system covers the full guest lifecycle: reservation → check-in → folio charges/payments → checkout → cashier shift close → night audit → EOD reporting. It also provides group booking with allotments and master folios, guest card files (GCF) with KTP/OCR, housekeeping, non-staying guest (NSG) accounts, corporate profiles, and management reports.

---

## 2. Current Module Snapshot

| Area | Entry point | Key capability |
| --- | --- | --- |
| Frontdesk Dashboard | `#frontdesk-view` | Arrival / In-House / Departure / Group tabs, smart search, counters |
| Tape Chart | `#frontdesk-view` (right panel) | 14-day room grid, drag-to-book, reservation capsules, OOO/OOS blocks, unassigned panel |
| Room Forecast | `#room-forecast-view` | 14-day room total / OOO / available / occupied / sold / compliment / occupancy |
| Reservations | `#reservationModal` | 2 tabs (Details, Routing), 4 cards, KTP fields, GCF autofill, OCR, daily rates, deposit |
| Group Booking | `#groupBookingModal`, `#roomingListModal` | Allotments, split rooms, rooming list, master folio, cancel with deposit guard |
| Folio | `#folioModal`, `#masterFolioModal` | Personal/master folios, charge/payment/paid-out, void, transfer, routing, print |
| Cashier & Shift | `#cashier-report-view`, topbar | Open/close shift, blind drop, denomination calculator, over/short, logbook |
| Night Audit | `#night-audit-view` | Pre-audit checklist, execute audit, EOD report, history/re-print |
| Reports | `#modal-daily-reports`, `#report-drr-view`, `#cancel-list-view` | Daily financial report, DRR (OCC/ADR/RevPAR), cancel list + reactivate |
| Housekeeping | `#housekeeping-view` | VC/VD/OC/OD/OOO/OOS, room block modal |
| NSG / Paymaster | `#nsg-view` | Non-staying accounts, close bill (`INACTIVE`) |
| Corporate | `#corporate-view` | Company profiles, credit limit, term of payment |
| GCF | `#view-guest-profiles` | Profiles, contacts, contract rates, stay history, merge |
| Settings | `#admin-settings-view` | 10 configuration tabs incl. OCR.space key |

Navigation: sidebar with Frontdesk accordion, Housekeeping, Corporate, GCF, Night Audit, Daily Reports (modal), Reports group (Cashier Report, DRR, Cancel List), Settings. Mobile uses a drawer; Cashier Report is desktop-only in the drawer.

---

## 3. Roles

The UI has **no authentication or role enforcement**. Roles below are operational personas; real access control must be implemented with Supabase RLS.

| Persona | Responsibilities |
| --- | --- |
| Front Desk | Arrivals, in-house, departures, reservations, groups, GCF, housekeeping, NSG, cancel/reactivate |
| Cashier | Folio postings, transfers, void, checkout, shift open/close, logbook |
| Night Auditor | Pre-audit checks, night audit, EOD report, reconciliation |
| Admin / Manager | Settings, rates, taxes, payment methods, invoice/OCR config, reports, corporate, GCF merge |

Cashier name is read from `localStorage.cashierName` (default `'Admin'`).

---

## 4. Core UX Flows

### 4.1 Arrival → Check-in

1. Open **Dashboard & Tape Chart**, select a date.
2. **Arrival List** shows reservations due on that date with pre-check-in status.
3. If no room: **Assign Room** → choose a room → save.
4. **Check-in** validates no date overlap and `rooms.status = 'VC'`.
5. Result: reservation `CHECKED_IN`, room `OC`.

### 4.2 In-house → Folio → Checkout

1. **In-House List** → **Folio**.
2. Add charge / payment / paid-out; transfer to master or another folio; void with reason.
3. **Departure List** → **Check-out**.
4. Checkout is rejected when folio balance ≠ 0.
5. Result: reservation `CHECKED_OUT`, room `VD`.

### 4.3 New Reservation

1. **+ New Reservation** (or drag on tape chart).
2. Fill Guest & Booker Info (name + phone required), identity (manual/GCF/OCR), stay dates, room type + rate code (required), optional room, deposit.
3. Daily rate breakdown is generated per night and editable.
4. Save → reservation + daily rates created; dashboard/tape chart refreshed.
5. Qty > 1 creates `group_bookings`, parent `-1`, children `-2..n`, and one `master_folios`.

### 4.4 OCR KTP/Paspor

1. Admin stores OCR.space API key in **Settings → Invoice Setting**.
2. Upload or capture ID photo.
3. Click **Scan KTP/Paspor (OCR)**.
4. OCR.space returns text; `ocrService.parseKtpText()` fills NIK, name, birth place/date, gender, address, RT/RW, village, sub-district, city, province, nationality.
5. User reviews and saves.

### 4.5 Group Booking

1. **+ New Group Reservation** → name, corporate (optional), dates, allotment rows (room type, qty, agreed rate).
2. **Split Rooms** → rooming list → guest names per room.
3. Charges can be consolidated into the master folio.
4. Cancel is blocked when the master folio has active deposits.

### 4.6 Cashier → Night Audit

1. Open shift (topbar or Cashier Report).
2. Post transactions during the shift.
3. Close shift: denomination calculator → petty cash → submit → system computes net cash, expected cash, remittance, over/short.
4. Night Audit pre-check blocks when pending arrivals/departures or open shifts exist.
5. Execute audit → business date +1, room charges posted, EOD report opens.

### 4.7 Cancel → Reactivate

1. **Cancel Booking**; if deposit exists choose **Refund Deposit** or **Cancellation Fee**.
2. Provide cancellation reason → status `Cancelled`.
3. **Reports → Cancel List** → **Reactivate** → choose room → save as `GUARANTEED`.

---

## 5. Business Rules

1. Business date comes from `system_settings.current_hotel_date`, never `new Date()`.
2. Check-in requires a `VC` room and no overlapping reservation.
3. Checkout requires folio balance = 0.
4. Every posting requires an active cashier session and records `hotel_business_date`.
5. Void requires a reason and keeps the original record as an audit trail.
6. Night audit cannot run with pending arrivals/departures or `OPEN` shifts.
7. Group cancel is blocked when the master folio has deposits.
8. Virtual/PM rooms are excluded from occupancy and operational views.
9. NSG closes with **Close Bill** (`INACTIVE`), not checkout.
10. Reservations with qty > 1 create parent/child reservations plus one master folio.

---

## 6. Non-Functional Requirements

| Aspect | Target |
| --- | --- |
| Initial load | < 3 s on 4G (CDN + Supabase) |
| Interaction feedback | < 300 ms; spinner/disabled state during network calls |
| Formatting | Currency `Rp` (id-ID); dates ISO for data, `dd Mmm` for display |
| Auditability | Void reason, `created_by`, `cashier_session_id`, `hotel_business_date` |
| Reliability | Critical financial operations use RPC-first with direct fallback; night audit and RPC shift path have no fallback |
| Compatibility | Modern Chrome/Edge/Safari/Firefox; responsive drawer on mobile |
| Security | RLS required on every table; OCR key restricted to Admin |

---

## 7. Known Constraints

- No UI authentication/authorization; RLS is the only real boundary.
- OCR API key is stored in plaintext in `system_settings` and cached on `window`.
- Realtime is limited to the `rooms` table.
- Duplicate helpers remain: `sanitizeUuid` (3 variants), image compression (blob/base64), gender (`gender` vs `sex`).
- Status enums are not centralized; multiple spellings are normalized in code.
- `folio_routing_rules` existence is unverified; the feature degrades gracefully on `PGRST205`.
- Two open/close shift paths exist: RPC (`shift.js`) and direct insert/update (`cashier.js`).
- No pagination on several queries.
- `docs/AUDIT_REPORT.md` still records the `e0f800e` audit; several findings are already fixed.

---

## 8. Document Map

| Question | Read |
| --- | --- |
| What should the product do? | `docs/PRD.md` |
| How is the code organized? | `docs/TECH_SPEC.md` |
| What tables/columns/RPCs exist? | `docs/TECH_SPEC_SUPABASE.md` |
| How do I operate each screen? | `docs/dokumentasi.md` |
| What rules must developers follow? | `AGENTS.md` |
| What was found in the last audit? | `docs/AUDIT_REPORT.md` (historical, commit `e0f800e`) |
