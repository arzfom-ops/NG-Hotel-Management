# TECH SPEC SUPABASE — Skema Database & Kontrak RPC

| Item | Nilai |
| --- | --- |
| Versi | 2.1 |
| Tanggal | 2026-11-29 |
| Commit acuan | `d26f113` (`main`) |
| Cakupan | 33 tabel, 1 storage bucket, 14 RPC |
| Metode | Inferensi dari `supabase.from()`, `select()`, payload `insert/update/upsert`, nama parameter RPC, dan dokumen lama |
| Dokumen terkait | `docs/TECH_SPEC.md`, `docs/PRD.md`, `docs/dokumentasi.md` |

> **Batas validitas.** Tidak ada koneksi langsung ke database pada sesi dokumentasi. Kolom bertanda *(asumsi)* belum diverifikasi. Jika kode dan dokumen berbeda, kode adalah kebenaran.

---

## 1. Gambaran Skema

| Jenis objek | Jumlah | Daftar |
| --- | ---: | --- |
| Tabel | 33 | `bed_types`, `cashier_sessions`, `contract_rates`, `corporate_profiles`, `departments`, `extra_charges`, `folio_routing_rules`, `folio_transactions`, `group_allotments`, `group_bookings`, `guest_card_files`, `guest_contacts`, `invoice_settings`, `main_group_segments`, `master_cities`, `master_folios`, `meal_plan_breakdowns`, `meal_plans`, `night_audit_history`, `outlets`, `payment_methods`, `properties`, `rate_plan_prices`, `rate_plans`, `reservation_daily_rates`, `reservations`, `room_blocks`, `room_types`, `rooms`, `segment_codes`, `shift_logbooks`, `system_settings`, `tax_and_service` |
| Storage bucket | 1 | `guest_documents` |
| RPC | 14 | lihat §4 |

Catatan:
- `guest_documents` bukan tabel; ia adalah bucket storage.
- `folio_routing_rules` dirujuk kode, tetapi keberadaannya **belum terverifikasi**. Kode menerima `PGRST205` dan menonaktifkan fitur routing.
- `guest_card_contacts` dan `guest_card_contract_rates` **tidak ada** di database (404 `PGRST205`); gunakan `guest_contacts` dan `contract_rates`.

---

## 2. ERD

```mermaid
erDiagram
    propeties ||--o{ rooms : "hotel"
    bed_types ||--o{ room_types : bed_type_id
    room_types ||--o{ rooms : room_type_id
    room_types ||--o{ reservations : room_type_id
    rooms ||--o{ reservations : room_id
    rooms ||--o{ room_blocks : room_id

    guest_card_files ||--o{ reservations : guest_card_id
    guest_card_files ||--o{ guest_contacts : guest_card_id
    guest_card_files ||--o{ contract_rates : guest_card_id

    corporate_profiles ||--o{ reservations : corporate_id
    corporate_profiles ||--o{ group_bookings : corporate_id

    group_bookings ||--o{ group_allotments : group_id
    group_bookings ||--o{ reservations : group_booking_id
    group_bookings ||--o{ master_folios : group_id

    reservations ||--o{ reservation_daily_rates : reservation_id
    reservations ||--o{ folio_transactions : reservation_id
    reservations ||--o{ folio_routing_rules : source_reservation_id

    master_folios ||--o{ folio_transactions : master_folio_id
    cashier_sessions ||--o{ folio_transactions : cashier_session_id
    cashier_sessions ||--o{ shift_logbooks : shift_id
    payment_methods ||--o{ folio_transactions : payment_method_id

    meal_plans ||--o{ meal_plan_breakdowns : meal_plan_id
    meal_plans ||--o{ rate_plans : meal_plan_id
    rate_plans ||--o{ rate_plan_prices : rate_plan_id
    segment_codes ||--o{ rate_plans : segment_id
    main_group_segments ||--o{ segment_codes : main_group_id
    departments ||--o{ outlets : department_id
    outlets ||--o{ meal_plan_breakdowns : outlet_id
```

---

## 3. Kamus Tabel

### 3.1 `reservations`

Menyimpan reservasi individu, grup (parent/child), dan NSG.

| Kolom | Tipe (inferensi) | Catatan |
| --- | --- | --- |
| `id` | uuid PK | |
| `reservation_number` | text | `RES-<timestamp>-<rand>`, `RES-<base>-1..n`, `NSG-...` |
| `booking_reference` | text | Basis nomor grup |
| `guest_profile_id` | uuid | Form mengirim `null` |
| `guest_card_id` | uuid FK → `guest_card_files` | `fk_reservations_guest_card` |
| `guest_name` | text | |
| `booker_name` | text | |
| `guest_type` | text | `Staying Guest` / `Non-Staying Guest` |
| `country` | text | Default `Indonesia` |
| `check_in_date`, `check_out_date` | date | |
| `nights` | int | |
| `eta`, `etd` | time | |
| `adult`, `child` | int | |
| `room_type_id` | uuid FK → `room_types` | |
| `room_id` | uuid FK → `rooms` | Nullable |
| `rate_plan_id` | uuid FK → `rate_plans` | |
| `room_rate` | numeric | |
| `qty`, `extrabed_qty` | int | |
| `meal_plan_id` | uuid FK → `meal_plans` | |
| `segment_id` | uuid FK → `segment_codes` | |
| `reservation_source` | text | Direct/Traveloka/Tiket/Agoda/Phone/Email/Walk-in |
| `voucher_number` | text | |
| `corporate_id` | uuid FK → `corporate_profiles` | |
| `group_booking_id` | uuid FK → `group_bookings` | |
| `group_id` | uuid* | Duplikat `group_booking_id` |
| `parent_reservation_id` | uuid | Child grup dikirim `null` |
| `comment` | text | |
| `routing_type` | text | Default `NONE` |
| `status` | text | Lihat §5 |
| `cancel_reason` | text | |
| `document_url` | text | Public URL `guest_documents` |
| `master_folio_id` | uuid* | Dipakai beberapa query |
| `folio_number` | text* | |
| `created_at` | timestamptz | |

### 3.2 `reservation_daily_rates`

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| `id` | uuid PK | |
| `reservation_id` | uuid FK → `reservations` | |
| `stay_date` | date | Satu baris per malam |
| `room_rate` | numeric | |
| `meal_plan_id` | uuid FK → `meal_plans` | |

Pola simpan: `delete where reservation_id` lalu `insert` seluruh baris.

### 3.3 `group_bookings`

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| `id` | uuid PK | |
| `group_name` | text | |
| `corporate_id` | uuid FK → `corporate_profiles` | |
| `contact_person` | text | JSON `{check_in_date, check_out_date, status}` |
| `status` | text | `Active`, `Cancelled`, `SPLIT` |
| `folio_number` | text* | |
| `created_at` | timestamptz | |

### 3.4 `group_allotments`

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| `id` | uuid PK | |
| `group_id` | uuid FK → `group_bookings` | |
| `room_type_id` | uuid FK → `room_types` | |
| `blocked_qty` | int | Di-set 0 saat grup dibatalkan |
| `agreed_rate` | numeric | |

### 3.5 `rooms` & `room_blocks`

**`rooms`**: `id`, `room_number`, `room_type_id` FK, `room_view`, `floor`, `building`, `status`, `is_virtual` (bool).

**`room_blocks`**: `id`, `room_id` FK, `block_type` (`OOO`/`OOS`), `start_date`, `end_date`, `reason`.

Aturan:
- Kamar `is_virtual = true` atau `room_number` berawalan `pm-` tidak ditampilkan di dashboard/tape chart/forecast.
- Blok OOO/OOS juga mengubah `rooms.status`.

### 3.6 `guest_card_files`

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| `id` | uuid PK | |
| `name`, `full_name` | text | Nama tampil |
| `first_name`, `last_name` | text* | Ditulis GCF editor |
| `company_name` | text* | Profil company |
| `card_type` | text | `Individual` / `Corporate` / `Travel Agent` |
| `title` | text | Mr./Mrs./Ms./Dr. |
| `id_card_type` | text | `KTP` / `PASSPORT` / `SIM` |
| `id_card_no` | text | NIK / nomor identitas |
| `birth_place` | text | |
| `birth_date` | date | Kode masih membaca alias `birthdate` |
| `gender` | text | `Laki-laki` / `Perempuan` |
| `sex` | text | Duplikat fungsi `gender` |
| `address` | text | |
| `rt_rw` | text | |
| `village` | text | |
| `sub_district` | text | |
| `city` | text | |
| `province` | text | |
| `country`, `nationality` | text | Default `Indonesia` |
| `phone`, `mobile_no`, `phone_number` | text | Alias |
| `email` | text | |
| `occupation` | text | Khusus GCF editor |
| `credit_limit` | numeric | Profil company |
| `sales_id` | text | |
| `contract_expired_date` | date | |
| `discount_pct` | numeric | |
| `special_discount`, `discount` | numeric* | Alias |
| `comments`, `notes` | text | |
| `created_at` | timestamptz | |

### 3.7 `guest_contacts` & `contract_rates`

**`guest_contacts`**: `id`, `guest_card_id` FK, `name`, `department`, `function_title`, `phone`, `email`.

**`contract_rates`**: `id`, `guest_card_id` FK, `room_type_id`, `price_code`, `valid_from`, `valid_to`.

### 3.8 `corporate_profiles`

| Kolom | Tipe |
| --- | --- |
| `id` | uuid PK |
| `company_name` | text |
| `npwp` | text |
| `pic_name` | text |
| `billing_address` | text |
| `term_of_payment` | int (hari) |
| `credit_limit` | numeric |

### 3.9 `folio_transactions`

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| `id` | uuid PK | |
| `reservation_id` | uuid FK | Null untuk transaksi master-only |
| `master_folio_id` | uuid FK → `master_folios` | |
| `cashier_session_id` | uuid FK → `cashier_sessions` | Wajib untuk posting |
| `transaction_type` | text | `CHARGE` / `PAYMENT` / `PAID_OUT` |
| `type` | text | Duplikat |
| `description` | text | |
| `category` | text | |
| `payment_method_id` | uuid FK → `payment_methods` | |
| `qty` | int | |
| `unit_price`, `amount`, `total` | numeric | |
| `charge`, `credit` | numeric | CHARGE → `charge`, PAYMENT → `credit` |
| `reference_number` | text | |
| `transaction_date` | timestamptz | |
| `hotel_business_date` | date | `window.currentHotelDate` |
| `created_by` | text | Nama kasir |
| `created_at` | timestamptz | |
| `is_void`, `is_voided` | boolean | Dua kolom untuk tujuan sama |
| `void_reason`, `voided_by`, `voided_at` | text/timestamptz | Jejak audit |
| `status`, `folio_number`, `booking_reference`, `cancel_reason` | text* | Jalur legacy |

### 3.10 `master_folios`

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| `id` | uuid PK | |
| `folio_number` | text | `MFOL-...` |
| `booking_reference` | text | |
| `group_id` | uuid* | |

### 3.11 `cashier_sessions`

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| `id` | uuid PK | |
| `user_id` | uuid* | |
| `user_name` | text | |
| `shift_name` | text | Pagi/Siang/Malam |
| `business_date` | date | |
| `status` | text | `OPEN` / `CLOSED` |
| `opening_float` | numeric | |
| `opened_at`, `closed_at` | timestamptz | |
| `declared_total_cash` | numeric | |
| `petty_cash_retained` | numeric | |
| `remittance_amount` | numeric | |
| `system_expected_cash` | numeric | |
| `system_net_cash` | numeric | |
| `over_short` | numeric | |
| `denominations_json` | jsonb | `{ "100000": qty, ... }` |

### 3.12 `shift_logbooks`

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| `id` | uuid PK | |
| `shift_id` | uuid FK → `cashier_sessions` | Nullable |
| `category` | text | Front Office/Housekeeping/Engineering/General |
| `room_number` | text | Nullable |
| `message` | text | |
| `is_resolved` | bool | |
| `created_by` | text | |
| `created_at` | timestamptz | |

### 3.13 `night_audit_history`

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| `id` | uuid PK | |
| `business_date` | date | |
| `total_revenue` | numeric | |
| `total_tax_service` | numeric* | Dibaca dari riwayat |
| `total_occupied` | int | |
| `occupancy_rate` | numeric | |
| `executed_by` | text | |
| `executed_at` | timestamptz | |

### 3.14 Konfigurasi & master

| Tabel | Kolom |
| --- | --- |
| `properties` | `id`*, `name` |
| `bed_types` | `id`, `name` |
| `room_types` | `id`, `name`, `base_price`, `bed_type_id` FK |
| `meal_plans` | `id`, `code`, `name` |
| `meal_plan_breakdowns` | `id`, `meal_plan_id` FK, `item_name`, `amount`, `outlet_id` FK |
| `rate_plans` | `id`, `rate_code`, `rate_name`, `segment_id` FK, `meal_plan_id` FK, `allow_override`, `cancellation_policy` |
| `rate_plan_prices` | `id`, `rate_plan_id` FK, `room_type_id` FK, `price` |
| `segment_codes` | `id`, `segment_code`, `description`, `main_group_id` FK |
| `main_group_segments` | `id`, `name` |
| `departments` | `id`, `name`, `created_at` |
| `outlets` | `id`, `name`, `department_id` FK, `created_at` |
| `payment_methods` | `id`, `name`, `method_type`, `type`, `is_active` |
| `tax_and_service` | `id`, `type`, `name`, `percentage` |
| `extra_charges` | `id`, `name`, `category`, `price`, `is_taxable` |
| `invoice_settings` | `id`, `prefix`, `footer_notes`, `rc_terms` |
| `system_settings` | `setting_key` (PK/unique), `setting_value` |
| `master_cities` | `name` |
| `folio_routing_rules` | `id`*, `source_reservation_id` FK, `route_type`, `category_name`, `article_id` *(belum terverifikasi)* |

### 3.15 `system_settings`

| `setting_key` | Isi | Penulis | Pembaca |
| --- | --- | --- | --- |
| `current_hotel_date` | `YYYY-MM-DD` | Night audit RPC | `app.getHotelBusinessDate`, `night_audit` |
| `ocr_space_api_key` | API key OCR.space (plaintext) | `settings.handleSaveInvoiceSetting` | `settings.getOcrSpaceApiKey`, `reservation.processOCRImage` |

---

## 4. Kontrak RPC

Semua RPC dipanggil melalui `supabaseClient.rpc(nama, params)`. Parameter mengikuti nama di kode; signature database **wajib diverifikasi** sebelum diubah.

### 4.1 `fn_pre_night_audit_check()`

- **Parameter:** —
- **Pemanggil:** `night_audit.fetchPreAuditCheck`
- **Return (inferensi):**
  ```json
  {
    "current_hotel_date": "YYYY-MM-DD",
    "pending_arrivals": 0,
    "pending_departures": 0,
    "is_audit_running": false
  }
  ```
- **Catatan:** jumlah shift `OPEN` dihitung terpisah oleh client dari `cashier_sessions`.

### 4.2 `fn_execute_night_audit(p_user_name TEXT)`

- **Pemanggil:** `night_audit.handleExecuteNightAudit`
- **Return (inferensi):**
  ```json
  {
    "new_business_date": "YYYY-MM-DD",
    "previous_business_date": "YYYY-MM-DD",
    "executed_at": "timestamptz",
    "executed_by": "text",
    "total_occupied": 0,
    "total_revenue": 0,
    "total_tax_service": 0
  }
  ```
- **Efek:** posting room charge, majukan `system_settings.current_hotel_date`, tulis `night_audit_history`.
- **Catatan:** tidak ada fallback di client.

### 4.3 `fn_generate_daily_financial_report(p_business_date DATE)`

- **Pemanggil:** `reports.fetchDailyReports`
- **Return (inferensi):**
  ```json
  {
    "summary_cashier": { "cash": 0, "card": 0, "transfer": 0, "grand_total": 0 },
    "guest_balances": [
      { "room_number": "101", "guest_name": "A", "check_in_date": "...", "check_out_date": "...", "balance": 0 }
    ],
    "checked_out_list": []
  }
  ```
- **Pemakaian:** modal **Daily Reports** (3 seksi).

### 4.4 `rpc_get_daily_revenue_report(p_report_date DATE)`

- **Pemanggil:** `reports.fetchDailyRevenueReport`
- **Return (inferensi):**
  ```json
  {
    "statistics": {
      "occ_percent_today": 0, "occ_percent_mtd": 0,
      "total_inventory": 0, "ooo_today": 0,
      "net_available_today": 0, "occupied_today": 0
    },
    "kpi": { "adr_today": 0, "adr_mtd": 0, "revpar_today": 0, "revpar_mtd": 0 },
    "revenue": {
      "room_today": 0, "room_mtd": 0,
      "fnb_today": 0, "fnb_mtd": 0,
      "other_today": 0, "other_mtd": 0,
      "total_today": 0, "total_mtd": 0
    },
    "payments_today": [ { "payment_method": "Cash", "amount": 0 } ],
    "payments_mtd": [ { "payment_method": "Cash", "amount": 0 } ]
  }
  ```

### 4.5 `rpc_open_cashier_shift(p_cashier_name TEXT, p_shift_name TEXT, p_opening_float NUMERIC)`

- **Pemanggil:** `shift.handleOpenShift`
- **Return (inferensi):** `{ "success": true, "shift_id": "uuid" }`
- **Catatan:** jalur `cashier.handleOpenCashierShiftSubmit` memakai insert langsung, bukan RPC.

### 4.6 `rpc_close_cashier_shift(p_shift_id UUID, p_actual_cash NUMERIC, p_cash_drop NUMERIC, p_notes TEXT)`

- **Pemanggil:** `shift.executeCloseShift`
- **Return (inferensi):** `{ "success": true, "opening_float": 0, "actual_cash": 0, "system_cash": 0, "cash_drop": 0, "variance": 0 }`
- **Catatan:** jalur modal denominasi (`cashier.handleCloseCashierShiftSubmit`) memakai update langsung ke `cashier_sessions`.

### 4.7 `rpc_get_available_physical_rooms(p_room_type_id UUID, p_check_in DATE, p_check_out DATE, p_current_res_id UUID)`

- **Pemanggil:** `reservation.getAvailablePhysicalRoomsFallback`
- **Return (inferensi):** array kamar fisik yang tidak bentrok.

### 4.8 `rpc_post_folio_transaction(...)`

- **Pemanggil:** `folio.handleSaveFolioTransaction`
- **Parameter:** `p_reservation_id`, `p_master_folio_id`, `p_transaction_type`, `p_description`, `p_category`, `p_qty`, `p_unit_price`, `p_amount`, `p_payment_method_id`, `p_reference_number`, `p_cashier_session_id`, `p_hotel_business_date`.
- **Return (inferensi):** `{ "success": true, "transaction_id": "uuid" }`
- **Fallback:** insert langsung ke `folio_transactions` bila RPC error.

### 4.9 `rpc_transfer_folio_transaction(p_transaction_ids UUID[], p_target_reservation_id UUID, p_target_master_folio_id UUID)`

- **Pemanggil:** `folio.executeTransferBill`, `folio.handleTransferSingleToMaster`
- **Fallback:** update `reservation_id`/`master_folio_id` per transaksi.

### 4.10 `rpc_transfer_folio_transactions(p_transaction_ids UUID[], p_target_personal_folio_id UUID, p_target_master_folio_id UUID)`

- **Pemanggil:** `folio.handleMoveToMasterFolio`
- **Catatan:** signature berbeda dari §4.9; dipakai untuk batch transfer.

### 4.11 `rpc_void_folio_transaction(p_transaction_id UUID, p_void_reason TEXT)`

- **Pemanggil:** `folio.handleVoidTransaction`
- **Efek:** set `is_void`/`is_voided`, `void_reason`, `voided_by`, `voided_at`.

### 4.12 `rpc_split_group_reservation(p_reservation_id UUID)`

- **Pemanggil:** `reservation.splitGroupReservation`
- **Efek:** pecah reservasi grup menjadi reservasi individual.
- **Fallback:** JS membuat `group_bookings`, reservasi anak, dan menyalin `reservation_daily_rates`.

### 4.13 `rpc_process_checkout(p_reservation_id UUID)`

- **Pemanggil:** `folio.handleProcessCheckout`
- **Return (inferensi):** `{ "success": true }`
- **Fallback:** update `reservations.status = 'CHECKED_OUT'` dan `rooms.status = 'VD'`.

### 4.14 `rpc_search_guest_cards(p_query TEXT, p_card_type TEXT)`

- **Pemanggil:** `guestService.searchGuestCards`
- **Catatan:** kode mengirim juga alias `query` dan `card_type`.
- **Fallback:** query `guest_card_files` dengan `ilike` pada `name`, `email`, `phone`, `mobile_no`, `id_card_no` (limit 20).

---

## 5. Enum & Nilai Status

| Domain | Nilai | Sumber |
| --- | --- | --- |
| Reservasi pra-inap | `Reserved`, `GUARANTEED`, `CONFIRMED`, `TENTATIVE`, `6PM_HOLD`, `ORAL_CONFIRM` | Form + filter arrival |
| Reservasi in-house | `Checkin`, `CHECKED_IN`, `Checked In` | Check-in |
| Reservasi selesai | `Checkout`, `CHECKED_OUT`, `Checked Out` | Checkout |
| Reservasi batal | `Cancelled`, `CANCELLED` | Cancel |
| NSG | `ACTIVE`, `INACTIVE` | NSG / Close Bill |
| Kamar | `VC`, `VD`, `OC`, `OD`, `OOO`, `OOS`, `CLEAN`, `DIRTY` | Housekeeping |
| Cashier session | `OPEN`, `CLOSED` | Shift |
| Group booking | `Active`, `Cancelled`, `SPLIT` | Group |
| Transaksi | `CHARGE`, `PAYMENT`, `PAID_OUT` | Folio |

---

## 6. Indeks & Optimasi

Rekomendasi indeks (belum tentu terpasang):

```sql
CREATE INDEX IF NOT EXISTS idx_folio_tx_shift
  ON folio_transactions (cashier_session_id, created_at);
CREATE INDEX IF NOT EXISTS idx_folio_tx_user_date
  ON folio_transactions (created_by, hotel_business_date);
CREATE INDEX IF NOT EXISTS idx_folio_tx_reservation
  ON folio_transactions (reservation_id);
CREATE INDEX IF NOT EXISTS idx_folio_tx_master
  ON folio_transactions (master_folio_id);

CREATE INDEX IF NOT EXISTS idx_reservations_dates
  ON reservations (check_in_date, check_out_date);
CREATE INDEX IF NOT EXISTS idx_reservations_status
  ON reservations (status);
CREATE INDEX IF NOT EXISTS idx_reservations_group
  ON reservations (group_booking_id);
CREATE INDEX IF NOT EXISTS idx_reservations_guest_card
  ON reservations (guest_card_id);

CREATE INDEX IF NOT EXISTS idx_rooms_number
  ON rooms (room_number);
CREATE INDEX IF NOT EXISTS idx_room_blocks_dates
  ON room_blocks (start_date, end_date);

CREATE INDEX IF NOT EXISTS idx_cashier_sessions_date_status
  ON cashier_sessions (business_date, status);
CREATE INDEX IF NOT EXISTS idx_night_audit_history_date
  ON night_audit_history (business_date DESC);

CREATE INDEX IF NOT EXISTS idx_gcf_id_card_no
  ON guest_card_files (id_card_no);
CREATE INDEX IF NOT EXISTS idx_gcf_phone
  ON guest_card_files (phone);
```

Catatan performa:
- Close shift mengagregasi seluruh `folio_transactions` per `cashier_session_id`; indeks komposit wajib ada agar tidak lambat.
- Tape chart dan forecast mengambil reservasi yang beririsan 14 hari; indeks tanggal membantu.
- GCF fallback tanpa RPC dibatasi `limit(20)`.

---

## 7. Pola Integrasi Data

### 7.1 Embed foreign key eksplisit

PostgREST membutuhkan nama constraint untuk embed yang tidak ambigu:

```js
.from('reservations')
.select(`
  *,
  guest_card_files!fk_reservations_guest_card (full_name, first_name, last_name),
  room_types (name),
  rooms (room_number, is_virtual)
`)
```

### 7.2 Fallback saat kolom/tabel tidak tersedia

```js
const { data, error } = await supabaseClient
  .from('group_bookings')
  .select('..., status, ...')
  .order('created_at', { ascending: false });

if (error) {
  // ulangi tanpa kolom status
}
```

```js
if (isMissingTableError(error)) {
  dbCapabilities.folioRoutingRules = false;
}
```

### 7.3 RPC-first, fallback insert/update

Operasi keuangan memakai RPC lalu fallback langsung. Night audit dan open shift versi RPC **tidak** memakai fallback.

### 7.4 Sanitasi nilai sebelum menulis

- `uuid`/`date`/`time` kosong → `null`, bukan `""`.
- `numeric` → angka valid atau `0`/`null`, bukan `NaN`.
- `text` kosong → `null` bila kolom nullable.

---

## 8. Storage

| Bucket | Path | Akses | Penulis |
| --- | --- | --- | --- |
| `guest_documents` | `{Hotel}_{ResNumber}_{GuestName}_ID.jpg` | upload `upsert: true`, `contentType: image/jpeg`; `getPublicUrl` | `reservation.handleSaveReservation` |

- Kompresi: maks 800 px, JPEG 0.7.
- URL disimpan ke `reservations.document_url`.
- Tidak ada cleanup saat reservasi dibatalkan.

---

## 9. Environment & Deployment

| Item | Nilai |
| --- | --- |
| Supabase URL | `https://xvoibranzxbtcyvaphll.supabase.co` |
| Key | `sb_publishable_...` (publishable/anon) di `js/config/supabase.js` |
| Hosting | Static hosting (Vercel atau `python3 -m http.server 8000`) |
| Build | Tidak ada (zero-build) |
| Variabel environment | Tidak ada; URL/key hardcoded |

### 9.1 Checklist keamanan

- [ ] RLS aktif di **semua** tabel.
- [ ] Policy membatasi tulis ke role yang berwenang.
- [ ] Bucket `guest_documents` tidak publik-write; pertimbangkan signed URL.
- [ ] API key OCR tidak diekspos di log/commit.
- [ ] Service role key **tidak** pernah ditaruh di `js/config/supabase.js`.

### 9.2 Lokal

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

ES modules memerlukan HTTP(S), bukan `file://`.

---

## 10. Troubleshooting

| Gejala | Kemungkinan penyebab | Tindakan |
| --- | --- | --- |
| Semua tombol mati | `app.js` gagal parse/import | Jalankan `node --check` semua modul; cek Console |
| `invalid input syntax for type uuid` | String kosong dikirim ke kolom uuid | Sanitasi ke `null` |
| `invalid input syntax for type date` | Tanggal kosong/format salah | Gunakan `formatDateISO` |
| `PGRST205` | Tabel/kolom tidak ada | Cek `dbCapabilities`; buat tabel atau ubah query |
| Data GCF tidak muncul | RPC pencarian error | Fallback query `guest_card_files`; cek `rpc_search_guest_cards` |
| Routing folio tidak bisa disimpan | Tabel `folio_routing_rules` belum ada | Buat tabel atau biarkan fitur nonaktif |
| Check-in ditolak | Kamar bukan `VC` atau bentrok | Ubah status kamar / pilih kamar lain |
| Check-out ditolak | Balance ≠ 0 | Lunasi folio atau void transaksi |
| Night audit diblokir | Pending arrival/departure atau shift `OPEN` | Selesaikan di Frontdesk / Cashier Report |
| Over/short tidak 0 | Kas fisik tidak cocok | Periksa denomination, paid out, dan void |
| Business date tidak berubah | Night audit gagal / RPC error | Cek `fn_execute_night_audit` dan `system_settings` |

### Eskalasi

1. Cek Console browser untuk error pertama.
2. Jalankan verifikasi sintaks `node --check`.
3. Cocokkan nama tabel/kolom/RPC dengan dokumen ini.
4. Periksa data di Supabase (RLS, constraint, tipe kolom).
5. Jika mengubah signature RPC, catat di PR dan perbarui dokumen ini.
