# Dokumentasi Operasional — NG Hotel Management (Hotel PMS)

| Item | Nilai |
| --- | --- |
| Versi | 2.1 |
| Tanggal | 2026-11-29 |
| Commit acuan | `d26f113` (`main`) |
| Audiens | Front desk, kasir, night auditor, admin properti, developer |
| Dokumen terkait | `docs/PRD.md`, `docs/TECH_SPEC.md`, `docs/TECH_SPEC_SUPABASE.md`, `AGENTS.md` |

> Dokumen ini adalah panduan operasional **terkini**. Jika perilaku aplikasi berubah, perbarui dokumen ini bersama kode.

---

## Daftar Isi

1. [Ringkasan & Teknologi](#1-ringkasan--teknologi)
2. [Arsitektur Singkat](#2-arsitektur-singkat)
3. [Peta Navigasi & Peran](#3-peta-navigasi--peran)
4. [Alur UX End-to-End](#4-alur-ux-end-to-end)
5. [Panduan per Modul](#5-panduan-per-modul)
6. [Aturan Bisnis & Batasan](#6-aturan-bisnis--batasan)
7. [Setup, Pengembangan & Deployment](#7-setup-pengembangan--deployment)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Ringkasan & Teknologi

**NG Hotel Management** adalah SPA zero-build untuk operasional hotel: reservasi, front desk, folio, kasir/shift, night audit, housekeeping, GCF, NSG, corporate, dan laporan.

| Lapisan | Teknologi |
| --- | --- |
| Frontend | Vanilla JavaScript ES6 Modules, Tailwind CSS via CDN, Phosphor Icons |
| Backend | Supabase (PostgreSQL + PostgREST + RPC + Storage) |
| Build | Tidak ada (zero-build) |
| Hosting | Static hosting (Vercel / `python3 -m http.server`) |

**Prinsip operasional:** semua uang harus terjejak di `folio_transactions`, semua posting terikat sesi kasir dan business date, dan setiap perubahan status kamar/reservasi harus terlihat di dashboard/tape chart.

---

## 2. Arsitektur Singkat

```mermaid
flowchart LR
    HTML[index.html] --> APP[js/app.js]
    APP --> MOD[js/modules/*]
    MOD --> SVC[js/services/*]
    MOD --> UTL[js/utils/*]
    MOD --> CFG[js/config/supabase.js]
    CFG --> SB[(Supabase: PostgREST + RPC + Storage)]
```

- `js/app.js` mengimpor seluruh modul dan memasang handler ke `window` agar `onclick` di HTML bekerja.
- `js/services/` berisi logika reusable: `guestService.js` (GCF) dan `ocrService.js` (OCR.space).
- `js/modules/` berisi orkestrasi UI per domain.
- Business date tunggal: `window.currentHotelDate` dari `system_settings.current_hotel_date`.

---

## 3. Peta Navigasi & Peran

### 3.1 Sidebar

| Grup | Menu | Tipe |
| --- | --- | --- |
| Frontdesk (accordion) | Dashboard & Tape Chart | View `#frontdesk-view` |
| | Room Forecast | View `#room-forecast-view` |
| | Non-Stay Guest (NSG) | View `#nsg-view` |
| — | Housekeeping | View `#housekeeping-view` |
| — | Corporate / Travel Agent | View `#corporate-view` |
| — | Guest Profiles (GCF) | View `#view-guest-profiles` |
| — | Night Audit | View `#night-audit-view` |
| — | Daily Reports | Modal `#modal-daily-reports` |
| Reports | Cashier Report | View `#cashier-report-view` |
| | Daily Revenue Report (DRR) | View `#report-drr-view` |
| | Cancel List | View `#cancel-list-view` |
| — | Settings | View `#admin-settings-view` |

**Topbar:** tombol **Logbook** (badge pending), badge shift aktif, **Open Shift**, **Close Shift**.

> Di drawer mobile, menu **Cashier Report** tidak ditampilkan. Gunakan desktop atau handler `switchView('cashier-report')`.

### 3.2 Peran operasional

| Peran | Fokus | Menu utama |
| --- | --- | --- |
| Front Desk | Arrival, in-house, departure, reservasi, grup, GCF | Dashboard & Tape Chart, Reservation, Group, GCF, Housekeeping, NSG, Cancel List |
| Kasir | Posting charge/payment, transfer, checkout, shift | Folio, Cashier Report, Logbook |
| Night Auditor | Tutup hari & laporan | Night Audit, EOD, Daily Reports, DRR |
| Admin | Master data & konfigurasi | Settings, Corporate, GCF merge, Reports |

Aplikasi belum memiliki login/role di UI; pembatasan sebenarnya ada di RLS Supabase.

---

## 4. Alur UX End-to-End

### 4.1 Startup

1. Buka aplikasi di browser (HTTP/HTTPS, bukan `file://`).
2. `initApp()` membaca nama properti dan business date.
3. Dashboard & tape chart dimuat; status shift dan logbook disiapkan.
4. Jika Supabase gagal terhubung, banner status berubah merah dan data tidak muncul.

### 4.2 Alur harian front desk

```mermaid
flowchart TD
    A[Startup] --> B[Dashboard: pilih tanggal]
    B --> C[Tab Arrival]
    C --> D{Kamar sudah ada?}
    D -->|Belum| E[Assign Room -> pilih kamar VC]
    D -->|Sudah| F[Check-in]
    E --> F
    F --> G[Tab In-House -> buka Folio]
    G --> H[Posting charge/payment]
    H --> I[Tab Departure -> Check-out]
    I --> J[Balance harus 0]
    J --> K[Selesai]
```

### 4.3 Alur reservasi baru

1. Klik **+ New Reservation** (atau drag di tape chart).
2. Isi **Guest & Booker Info**:
   - pilih Guest Type, Card Type, Title;
   - isi Nama Tamu (wajib) dan Nomor Telepon (wajib);
   - isi identitas KTP (manual, autocomplete GCF, atau OCR).
3. Isi **Stay Details**: check-in, check-out, nights, ETA/ETD, adult/child.
4. Isi **Room & Pricing**: room type (wajib), rate code (wajib), room number (opsional), rate, meal plan, segment, source, voucher, corporate, diskon, qty, extrabed.
5. Periksa **Daily Rate Breakdown**; ubah rate per tanggal bila perlu.
6. Opsional: tambah deposit di Card D.
7. Klik **Save Reservation**.
8. Sistem memvalidasi field wajib, bentrok kamar, dan menyimpan reservasi + daily rates.

### 4.4 Alur check-in

1. Buka **Arrival List**.
2. Jika belum ada kamar → **Assign Room** → pilih kamar → simpan.
3. Klik **Check-in**.
4. Sistem menolak bila:
   - kamar bentrok dengan reservasi lain;
   - status kamar bukan **VC**.
5. Sukses → reservasi `CHECKED_IN`, kamar `OC`, dashboard/tape chart refresh.

### 4.5 Alur folio & checkout

1. Buka folio dari **In-House**/**Departure** atau tombol **Open Folio** di edit reservasi.
2. Tab **Folio Pribadi**:
   - lihat Expected Total dan Current Balance;
   - **+ Add Charge**, **+ Add Payment**, **+ Paid Out**;
   - pilih transaksi → **Transfer Selected Item(s)** atau **Move to Master Folio**;
   - **Void** wajib alasan.
3. Tab **Master Folio** (bila grup):
   - lihat kamar terhubung dan transaksi konsolidasi;
   - **+ Add Master Charge**, **Bayar Master Folio**, **Cetak Master Invoice**.
4. Klik **Process Check-out**.
5. Checkout ditolak bila balance ≠ 0.
6. Sukses → reservasi `CHECKED_OUT`, kamar `VD`.

### 4.6 Alur group booking

1. Klik **+ New Group Reservation**.
2. Isi nama grup, corporate (opsional), check-in/out.
3. Tambah baris allotment: tipe kamar, qty, agreed rate. Minimal 1 baris.
4. Simpan → grup muncul di tab **Group Bookings**.
5. Aksi **Split Rooms** → rooming list → isi nama tamu per kamar → simpan.
6. Setiap kamar menjadi reservasi individual; tagihan dapat dikonsolidasi ke master folio.
7. **Cancel** grup ditolak bila ada deposit aktif di master folio.

### 4.7 Alur kasir & night audit

```mermaid
flowchart TD
    A[Open Shift] --> B[Posting transaksi]
    B --> C[Cashier Report: shift OPEN]
    C --> D[Tutup Shift & Setoran]
    D --> E[Hitung pecahan + petty cash]
    E --> F[Submit: hitung over/short]
    F --> G[Night Audit: checklist]
    G --> H{Semua aman?}
    H -->|Tidak| I[Selesaikan pending / tutup shift]
    I --> G
    H -->|Ya| J[Jalankan Night Audit]
    J --> K[EOD Report + business date +1]
```

### 4.8 Alur cancel & reactivate

1. Dari edit reservasi → **Cancel Booking**.
2. Jika ada deposit → pilih **Refund Deposit** atau **Cancellation Fee**.
3. Isi alasan → status `Cancelled`.
4. Buka **Reports → Cancel List**.
5. **View** untuk melihat detail; **Reactivate** untuk memilih kamar baru dan menyimpan kembali sebagai `GUARANTEED`.

---

## 5. Panduan per Modul

### 5.1 Dashboard & Tape Chart

**Dashboard (kiri):**

| Kontrol | Fungsi |
| --- | --- |
| Date picker | Memilih tanggal operasional yang ditampilkan |
| Filter Tipe Kamar | Menyaring arrival/in-house/departure |
| Smart Search | Cari No. reservasi, booking reference, nama tamu, nomor kamar |
| Refresh Dashboard | Memuat ulang data |

**Tab:**
- **Arrival List** — counter jumlah arrival; aksi **Assign Room** atau **Check-in**.
- **In-House List** — aksi **Folio**.
- **Departure List** — aksi **Check-out** (membuka folio).
- **Group Bookings** — sub-tab **Active Groups** / **Cancel List**; aksi **Split Rooms**, **Edit**, **Cancel**.

**Aturan:**
- NSG, kamar virtual, dan kamar `pm-*` disembunyikan.
- Reservasi `Cancelled`/`CHECKED_OUT` tidak dimuat.
- Qty > 1 menampilkan tombol **Split Reservasi**.

**Tape Chart (kanan):**

| Kontrol | Fungsi |
| --- | --- |
| Today | Kembali ke business date |
| ◀ / ▶ | Geser 7 hari |
| Jump to Date | Lompat ke tanggal |
| Filter tipe kamar | Saring baris kamar |
| Quick Search (Enter) | Cari reservasi, pindah grid, sorot kapsul 3 detik |

**Warna kapsul:**
- Biru: `GUARANTEED`/`Reserved`.
- Hijau: `CHECKED_IN`/`Checkin`.
- Kuning: `TENTATIVE`.
- Merah: OOO; Abu-abu: OOS.
- Panel bawah: **Unassigned Reservations** (belum ada kamar).

**Drag-to-book:** drag dari tanggal A ke B pada baris kamar yang sama → modal reservasi terisi otomatis (check-out = tanggal akhir + 1).

### 5.2 Room Forecast

1. Buka **Frontdesk → Room Forecast**.
2. Pilih **Start Date** (default business date).
3. Tabel menampilkan 14 hari dengan baris:
   - Room Total
   - Out of Order
   - Room Available
   - Room Occupied
   - Room Sold
   - Compliment / House Use
   - % Occupancy (merah bila > 90%)

> ADR/RevPAR tidak ada di sini; lihat **DRR**.

### 5.3 Membuat reservasi

**Tab Details — Card A (Guest & Booker):**

| Field | Wajib | Catatan |
| --- | --- | --- |
| Guest Type | ✓ | Staying / Non-Staying |
| Booker Name | — | Bisa diisi otomatis dari GCF |
| Card Type | — | Individual/Corporate/Travel Agent |
| Title | — | Mr./Mrs./Ms./Dr. |
| Foto ID | — | Upload/webcam/scan |
| Tipe Identitas | — | KTP/Paspor/SIM |
| NIK | — | 16 digit |
| Nama Lengkap | ✓ | Autocomplete GCF |
| Tempat/Tanggal Lahir | — | |
| Jenis Kelamin | — | Laki-laki/Perempuan |
| Alamat, RT/RW, Kel/Desa, Kecamatan, Kab/Kota, Provinsi | — | Struktur KTP |
| Kewarganegaraan | — | Default Indonesia |
| Phone | ✓ | |
| Email | — | |

**Card B (Stay):** Check-in, Check-out, Nights, ETA, ETD, Adult, Child.

**Card C (Room & Pricing):** Room Type (wajib), Room Number, Rate Code (wajib), Room Rate, Meal Plan, Segment, Source, Voucher, Corporate, Diskon, Qty, Group Name, Extrabed, Total Preview, Daily Rate Breakdown.

**Card D (Status & Deposit):** Status (`GUARANTEED`, `6PM_HOLD`, `ORAL_CONFIRM`, `TENTATIVE`), Add Deposit, riwayat deposit, komentar, Save to GCF.

**Langkah:**
1. Pilih tanggal → grid daily rate terbentuk.
2. Pilih tipe kamar & rate code → rate otomatis (bisa override).
3. Pilih kamar (opsional) → sistem cek bentrok.
4. Tambah deposit (opsional).
5. Simpan.

**Multi-kamar (Qty > 1):**
- Group Name wajib.
- Sistem membuat `group_bookings`, reservasi induk `-1`, anak `-2..n`, dan satu `master_folios`.
- Anak dibuat tanpa kamar; assign kamar lewat edit/rooming list.

**Edit reservasi:**
- Jika nama tamu diubah, tautan GCF lama dilepas.
- Jika ada data identitas dan belum tertaut GCF, profil dibuat/di-upsert berdasarkan NIK.
- Daily rates diganti (delete + insert).

**Reactivate:**
- Dari Cancel List → **Reactivate**.
- Pilih kamar baru → **Save & Reactivate** → status `GUARANTEED`.

### 5.4 OCR KTP/Paspor

1. Pastikan Admin sudah mengisi **Settings → Invoice Setting → OCR.space API Key**.
2. Di modal reservasi, unggah foto atau ambil via webcam.
3. Klik **Scan KTP/Paspor (OCR)**.
4. Field yang dikenali terisi otomatis:
   - NIK, Nama, Tempat/Tanggal Lahir, Jenis Kelamin;
   - Alamat, RT/RW, Kel/Desa, Kecamatan, Kab/Kota, Provinsi, Kewarganegaraan.
5. Periksa hasil; perbaiki bila perlu; simpan.
6. Bila hasil kosong, gunakan foto lebih terang atau isi manual.

**Catatan:** gambar dikompres maks 800 px JPEG 0.7 sebelum dikirim; OCR.space dipanggil langsung dari browser dengan `OCREngine=2`.

### 5.5 GCF (Guest Card File)

1. Buka **Guest Profiles (GCF)**.
2. Tab: **All**, **Individual**, **Company**, **Travel Agent**.
3. Cari berdasarkan nama/HP/email/NIK/perusahaan.
4. Aksi baris:
   - **Edit** → modal 3 tab (Basic, Contacts, Rates);
   - **Riwayat** → stay history;
   - **Hapus** → hapus profil + kontak/rate.
5. **Merge Profiles** untuk menggabungkan duplikat.

**Editor Basic:** identitas, kontak, alamat, negara/kota, pekerjaan (khusus GCF), credit limit/sales/contract expiry/diskon untuk company.

### 5.6 Folio & pembayaran

1. Buka folio dari dashboard atau edit reservasi.
2. Tab **Folio Pribadi**:
   - **+ Add Charge** → pilih item `extra_charges`/custom, qty, unit price, kategori.
   - **+ Add Payment** → nominal, payment method, reference.
   - **+ Paid Out** → kas keluar.
   - **Void** → alasan wajib.
   - **Transfer Selected Item(s)** / **Move to Master Folio**.
3. Tab **Master Folio**:
   - lihat total charges/payments/balance;
   - tambah charge/payment master;
   - cetak master invoice.
4. **Print Folio** untuk invoice personal.
5. **Process Check-out** hanya bila balance 0.
6. Untuk NSG, tombol berubah menjadi **Close Bill** → status `INACTIVE`.

### 5.7 Kasir & shift

**Open Shift:**
- Topbar → **Open Shift** → nama kasir, shift (Pagi/Siang/Malam), opening float → simpan (RPC).
- Atau dari **Cashier Report** saat belum ada sesi → form nama kasir + opening float → simpan.

**Selama shift:**
- **Cashier Report** menampilkan ringkasan shift dan tombol **Tutup Shift & Setoran**.
- Nominal kas seharusnya disembunyikan (blind drop).

**Tutup shift:**
1. Klik **Tutup Shift & Setoran**.
2. Isi qty pecahan: Rp100.000, 50.000, 20.000, 10.000, 5.000, 2.000, 1.000, 500.
3. Isi **petty cash retained** (default opening float).
4. Submit.
5. Sistem menghitung:
   - `system_net_cash` = cash payment − paid out;
   - `system_expected_cash` = opening float + net cash;
   - `remittance_amount` = declared cash − petty cash;
   - `over_short` = declared cash − expected cash.
6. Laporan shift ditampilkan.

**Logbook:**
- Topbar → **Logbook**.
- Tambah catatan: kategori, nomor kamar, pesan.
- Tandai **Selesai** untuk resolve.
- Badge merah menunjukkan jumlah pending.

### 5.8 Night Audit

1. Buka **Night Audit**.
2. Periksa empat kartu:
   - Tanggal Bisnis Saat Ini;
   - Pending Arrivals;
   - Pending Departures;
   - Shift Kasir Terbuka.
3. Bila ada kendala, banner merah dan tombol audit nonaktif.
4. Klik **Jalankan Night Audit** → konfirmasi.
5. Sistem memposting room charge, memajukan business date, menyimpan riwayat.
6. **EOD Report** terbuka otomatis; bisa dicetak.
7. Riwayat audit dapat dicetak ulang dari **Seksi C**.

### 5.9 Laporan

**Daily Reports (modal):**
- Pilih tanggal.
- Seksi 1: Summary Cashier (Cash/Card/Transfer/Grand Total).
- Seksi 2: Guest Balances (in-house).
- Seksi 3: Check-out List.
- Cetak via `window.print()`.

**DRR:**
- Pilih tanggal.
- KPI: Occupancy, ADR, RevPAR, Total Gross Revenue (Today vs MTD).
- Revenue breakdown: Room, F&B, Other.
- Room statistics: inventory, OOO, available, occupied.
- Cashier collections per payment method.
- Cetak laporan.

**Cashier Report:**
- State belum ada shift → form open shift.
- State OPEN → ringkasan + tutup shift.
- State CLOSED → laporan shift siap cetak.

**Cancel List:**
- Daftar reservasi `Cancelled` + alasan.
- Aksi **View** dan **Reactivate**.

### 5.10 Housekeeping

1. Buka **Housekeeping**.
2. Setiap kartu kamar menampilkan status dan tipe kamar.
3. Quick action:
   - VD → **Mark Clean (VC)**;
   - VC → **Mark Dirty (VD)**.
4. Dropdown **Update Status**: VD, VC, OC, OD, OOO, OOS.
5. Memilih **OOO/OOS** membuka modal blokir: tipe blok, tanggal mulai/selesai, alasan.
6. Simpan → `room_blocks` dibuat dan `rooms.status` diperbarui.

### 5.11 NSG / Paymaster

1. Buka **Frontdesk → Non-Stay Guest (NSG)**.
2. Klik **+ New NSG Account**.
3. Isi nama akun dan keterangan.
4. Simpan → nomor `NSG-...`, status `ACTIVE`, `room_rate = 0`.
5. **Open Folio** untuk charge/payment.
6. **Close Bill** → status `INACTIVE`.

### 5.12 Corporate / Travel Agent

1. Buka **Corporate / Travel Agent**.
2. Tambah/edit profil: nama perusahaan, NPWP, PIC, billing address, term of payment, credit limit.
3. Profil muncul sebagai **Bill Receiver (Corporate)** di reservasi dan pilihan corporate di group booking.

### 5.13 Settings

10 tab: Room Types, Rooms, Meal Plans, Rate Structure, Tax & Service, Extra Charges, Payment Methods, Invoice Setting, Market Segments, Revenue Centers.

**Invoice Setting:**
- Prefix invoice, footer notes, RC terms.
- OCR.space API Key (disimpan ke `system_settings`).
- Simpan → key di-cache di `window.cachedOcrApiKey`.

**Room bulk:** nomor kamar dapat diisi beberapa sekaligus dengan pemisah koma.

---

## 6. Aturan Bisnis & Batasan

1. **Business date** selalu dari `system_settings.current_hotel_date`, bukan `new Date()`.
2. **Check-in** hanya untuk kamar `VC` dan tanpa bentrok tanggal.
3. **Check-out** hanya bila balance folio = 0.
4. **Void** wajib alasan; transaksi tetap tampil sebagai jejak audit.
5. **Posting** membutuhkan sesi kasir aktif.
6. **Night audit** tidak boleh dijalankan bila ada pending arrival/departure atau shift `OPEN`.
7. **Cancel group** ditolak bila master folio memiliki deposit.
8. **Kamar virtual/PM** tidak dihitung dalam okupansi fisik.
9. **NSG** ditutup dengan **Close Bill** (`INACTIVE`), bukan checkout.
10. **Deposit** reservasi diposting sebagai `PAYMENT` setelah reservasi tersimpan.
11. **Multi-kamar** membuat reservasi induk + anak dan satu master folio.
12. **Realtime** hanya untuk `rooms`; modul lain perlu refresh manual.
13. **OCR key** plaintext dan dipanggil langsung dari browser (risiko keamanan).
14. **Tidak ada auth/role UI**; kontrol ada di RLS.
15. **Dua jalur open/close shift** (RPC vs insert/update langsung) masih ada.

---

## 7. Setup, Pengembangan & Deployment

### 7.1 Menjalankan lokal

```bash
# Zero-build: tidak perlu npm install
python3 -m http.server 8000
# buka http://localhost:8000
```

### 7.2 Verifikasi wajib sebelum commit

```bash
for f in js/app.js js/config/*.js js/utils/*.js js/services/*.js js/modules/*.js; do
  cp "$f" "/tmp/$(basename "$f" .js).mjs"
  node --check "/tmp/$(basename "$f" .js).mjs" || echo "SYNTAX ERROR: $f"
done
```

Cek ID yang dicari JS tetapi tidak ada di HTML:

```bash
python3 - <<'PY'
import re, glob
html = open('index.html', encoding='utf-8', errors='replace').read()
ids = set(re.findall(r'\bid="([^"]+)"', html))
for f in glob.glob('js/**/*.js', recursive=True):
    src = open(f, encoding='utf-8', errors='replace').read()
    missing = {m for m in re.findall(r"getElementById\(\s*['\"]([^'\"]+)['\"]", src) if m not in ids}
    if missing:
        print(f, '->', ', '.join(sorted(missing)))
PY
```

### 7.3 E2E

```bash
pip install playwright && playwright install chromium
python3 -m http.server 8000 &
python3 test_guest_lifecycle.py
```

Test menulis data nyata ke Supabase. Jangan jalankan ke produksi.

### 7.4 Deployment

- Deploy sebagai file statis (Vercel/Netlify/Nginx).
- Tidak ada langkah build.
- Pastikan `index.html` dan folder `js/` ter-deploy bersama.
- Konfigurasi Supabase ada di `js/config/supabase.js` (URL + publishable key).

---

## 8. Troubleshooting

| Gejala | Penyebab umum | Solusi |
| --- | --- | --- |
| Halaman kosong / tombol mati | Modul gagal parse/import | `node --check` semua file; cek Console |
| Data tidak muncul | Supabase/RLS/query error | Cek Console & banner status; verifikasi RLS |
| `invalid input syntax for type uuid` | String kosong ke kolom uuid | Sanitasi ke `null` |
| `invalid input syntax for type date` | Tanggal kosong/salah format | Gunakan `formatDateISO` |
| GCF tidak muncul | RPC pencarian error | Fallback query; cek `rpc_search_guest_cards` |
| Routing tidak tersimpan | `folio_routing_rules` tidak ada | Buat tabel atau biarkan nonaktif |
| Check-in gagal | Kamar bukan VC / bentrok | Ubah status kamar / pilih kamar lain |
| Check-out gagal | Balance ≠ 0 | Lunasi folio / void transaksi |
| Night audit diblokir | Pending arrival/departure/shift OPEN | Selesaikan di modul terkait |
| Over/short ≠ 0 | Kas fisik tidak cocok | Periksa denomination, paid out, void |
| Business date tidak maju | Night audit gagal | Cek `fn_execute_night_audit` & `system_settings` |
| OCR tidak mengisi field | Key kosong / foto buram | Isi key di Settings; foto lebih terang |

**Urutan diagnosis:**
1. Buka Console browser, catat error pertama.
2. Jalankan `node --check`.
3. Cocokkan tabel/kolom/RPC dengan `docs/TECH_SPEC_SUPABASE.md`.
4. Periksa data & policy RLS di Supabase.
5. Jika mengubah perilaku/skema, perbarui dokumen ini dan `docs/PRD.md`.
