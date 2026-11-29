# PRD — NG Hotel Management (Hotel Property Management System)

| Item | Nilai |
| --- | --- |
| Versi dokumen | 2.1 |
| Tanggal | 2026-11-29 |
| Status | Sinkron dengan commit `d26f113` (`main`) |
| Dokumen terkait | `docs/TECH_SPEC.md`, `docs/TECH_SPEC_SUPABASE.md`, `docs/dokumentasi.md`, `docs/AUDIT_REPORT.md`, `AGENTS.md` |

> PRD ini adalah sumber kanonik untuk perilaku produk dan alur UX. Jika kode dan dokumen berbeda, kode adalah kebenaran; perbarui dokumen.

---

## 1. Ringkasan Produk

**NG Hotel Management** adalah Property Management System (PMS) berbasis web untuk hotel skala kecil–menengah. Aplikasi berjalan sebagai SPA tanpa proses build (zero-build) dan memakai Supabase (PostgreSQL + PostgREST + RPC + Storage) sebagai backend.

Tujuan produk:

1. Menggantikan papan tulis/Excel operasional front office dengan satu sumber data.
2. Menjaga konsistensi siklus hidup tamu: reservasi → check-in → posting tagihan → pelunasan → check-out → night audit.
3. Menyediakan kontrol kasir (shift, blind drop, over/short) dan jejak audit transaksi.
4. Mempercepat registrasi tamu Indonesia melalui form berbasis KTP dan pemindaian OCR.

### 1.1 Prinsip produk

| Prinsip | Konsekuensi desain |
| --- | --- |
| Cepat dipakai di front desk | Dashboard dan tape chart berada dalam satu view; edit lewat modal tanpa pindah halaman. |
| Data tamu sekali input | GCF (Guest Card File) sebagai master; autofill ke reservasi. |
| Semua uang harus terjejak | Setiap charge/payment masuk `folio_transactions`, terikat sesi kasir & business date. |
| Operasional tidak boleh "hilang" | Status kamar (VC/VD/OC/OD/OOO/OOS) dan blokir kamar tercatat. |
| Identitas tamu sesuai konteks Indonesia | Form KTP: NIK 16 digit, tempat/tanggal lahir, RT/RW, kel/desa, kecamatan, kab/kota, provinsi. |

---

## 2. Peran Pengguna

Aplikasi **belum memiliki autentikasi/otorisasi berbasis peran** di sisi klien. Peran di bawah adalah **persona operasional** yang menentukan modul mana yang dipakai sehari-hari.

### 2.1 Admin / Hotel Manager

| Aspek | Detail |
| --- | --- |
| Tujuan | Menjaga konfigurasi properti dan kebijakan harga tetap benar. |
| Modul utama | Settings (10 tab), Night Audit, Laporan (Daily Reports, DRR, Cashier Report), Corporate, GCF merge. |
| Kewenangan khas | Mengisi **OCR.space API Key**, prefix invoice & terms, rate plan, tax & service, payment method, outlet & department. |
| KPI | Kelengkapan master data, akurasi rate, tidak ada audit yang tertunda. |

### 2.2 Front Desk / Resepsionis

| Aspek | Detail |
| --- | --- |
| Tujuan | Memproses kedatangan, menginap, dan keberangkatan tamu tanpa antre. |
| Modul utama | Dashboard & Tape Chart, Room Forecast, Reservation, Group, GCF, Housekeeping, NSG, Cancel List. |
| Kewenangan khas | Buat/ubah reservasi, assign kamar, check-in, cetak registration card, blokir kamar, cari profil tamu, reactivate reservasi batal. |
| KPI | Waktu check-in, akurasi data identitas, zero double-booking. |

### 2.3 Kasir (Cashier)

| Aspek | Detail |
| --- | --- |
| Tujuan | Mencatat pembayaran/charge dan menutup shift dengan kas yang cocok. |
| Modul utama | Folio (pribadi & master), Cashier Report, Shift (open/close), Logbook. |
| Kewenangan khas | Posting charge/payment/paid-out, void dengan alasan, transfer tagihan, proses check-out, hitung denominasi. |
| KPI | Selisih kas (over/short) = 0, tidak ada transaksi tanpa sesi shift. |

### 2.4 Night Auditor (bisa dirangkap Admin)

| Aspek | Detail |
| --- | --- |
| Tujuan | Menutup hari bisnis dan menerbitkan laporan EOD. |
| Modul utama | Night Audit, EOD Report, riwayat audit, rekonsiliasi kasir. |
| Prasyarat | Tidak ada arrival/departure tertunda, tidak ada sesi kasir `OPEN`. |

### 2.5 Batasan peran saat ini

- Semua pengguna yang membuka aplikasi dapat mengakses semua menu.
- Nama kasir diambil dari `localStorage` (`cashierName`), default `'Admin'`.
- Pembatasan akses yang sebenarnya bergantung pada **RLS Supabase**, bukan pada UI.

---

## 3. Glosarium

| Istilah | Arti |
| --- | --- |
| **Business Date** | Tanggal operasional hotel, disimpan di `system_settings.current_hotel_date`. Tidak selalu sama dengan tanggal kalender. |
| **Tape Chart** | Matriks kamar × tanggal (14 hari) untuk melihat okupansi dan melakukan drag-select booking. |
| **GCF** | Guest Card File — master profil tamu/perusahaan/travel agent. |
| **NSG** | Non-Staying Guest / Paymaster — akun untuk transaksi tanpa menginap. |
| **Folio** | Kumpulan transaksi tagihan milik satu reservasi (personal) atau satu grup (master). |
| **Master Folio** | Folio gabungan untuk grup/korporat; menampung tagihan hasil routing/transfer. |
| **Routing** | Aturan pemindahan otomatis charge ke master folio berdasarkan kategori/artikel. |
| **Void** | Pembatalan transaksi dengan alasan wajib; tetap tampil di laporan sebagai jejak audit. |
| **Paid Out** | Pengeluaran kas dari drawer (bukan penjualan). Mengurangi kas fisik, bukan revenue. |
| **Blind Drop** | Metode tutup shift: sistem tidak menampilkan kas seharusnya sebelum kasir menghitung fisik. |
| **Over/Short** | Selisih antara kas fisik dihitung dan kas seharusnya. |
| **Denomination** | Kalkulator pecahan uang (Rp100.000 s/d Rp500) untuk menghitung kas fisik. |
| **Remittance** | Setoran = total kas dideklarasi − petty cash yang ditahan. |
| **VC / VD / OC / OD** | Vacant Clean, Vacant Dirty, Occupied Clean, Occupied Dirty. |
| **OOO / OOS** | Out of Order / Out of Service — kamar diblokir. |
| **DRR** | Daily Revenue Report. |
| **EOD** | End of Day — laporan penutupan hari. |
| **KTP** | Kartu Tanda Penduduk (identitas Indonesia, NIK 16 digit). |
| **Compliment / House Use** | Kamar terisi tanpa tarif (room_rate = 0). |
| **Reactivate** | Menghidupkan kembali reservasi berstatus `Cancelled` dengan memilih kamar baru. |

---

## 4. Ruang Lingkup Fitur & Navigasi

### 4.1 Peta modul & navigasi

| Grup | Menu | View/aksi |
| --- | --- | --- |
| Frontdesk (accordion) | Dashboard & Tape Chart | `#frontdesk-view` |
| | Room Forecast | `#room-forecast-view` |
| | Non-Stay Guest (NSG) | `#nsg-view` |
| — | Housekeeping | `#housekeeping-view` |
| — | Corporate / Travel Agent | `#corporate-view` |
| — | Guest Profiles (GCF) | `#view-guest-profiles` |
| — | Night Audit | `#night-audit-view` |
| — | Daily Reports | modal `#modal-daily-reports` |
| Reports (grup) | Cashier Report | `#cashier-report-view` |
| | Daily Revenue Report (DRR) | `#report-drr-view` |
| | Cancel List | `#cancel-list-view` |
| — | Settings | `#admin-settings-view` |

Catatan implementasi:

- **Dashboard dan Tape Chart berada dalam satu view** (`#frontdesk-view`): dashboard di kolom kiri, Room Allotment (tape chart) di kolom kanan.
- Topbar memuat tombol **Logbook**, badge shift, **Open Shift**, dan **Close Shift**.
- Drawer mobile tidak menampilkan menu **Cashier Report**; akses lewat desktop atau handler `switchView('cashier-report')`.
- Total: **11 view** dan **37 container modal** di `index.html`.

### 4.2 Peta alur UX utama

```mermaid
flowchart LR
    A[Buka aplikasi] --> B[initApp: properti + business date + master data]
    B --> C[Dashboard & Tape Chart]
    C --> D{Ada arrival?}
    D -->|Ya| E[Assign kamar / Check-in]
    E --> F[Folio: charge / payment]
    D -->|Tidak| G[Buat reservasi baru / grup]
    G --> C
    F --> H{Balance = 0?}
    H -->|Belum| F
    H -->|Sudah| I[Check-out]
    I --> J[Tutup shift kasir]
    J --> K[Night Audit]
    K --> L[EOD Report & tanggal bisnis +1]
```

---

## 5. UX Flow End-to-End

### 5.1 Startup

1. Browser memuat `index.html`, lalu `js/app.js` mengimpor seluruh modul.
2. `initApp()` membaca `properties` (nama hotel) dan `system_settings.current_hotel_date`.
3. `window.currentHotelDate` diisi; dashboard, tape chart, master kamar, dan status shift dimuat.
4. Jika koneksi gagal, banner status Supabase berubah merah dan handler inline tidak berfungsi karena modul tidak termuat.

### 5.2 Arrival → Check-in

1. Buka **Frontdesk → Dashboard & Tape Chart**.
2. Pilih tanggal (default business date) pada date picker dashboard.
3. Tab **Arrival List** menampilkan reservasi yang `check_in_date` = tanggal terpilih dan status masih pra-check-in.
4. Jika belum ada kamar, tombol **Assign Room** membuka edit reservasi.
5. Setelah kamar dipilih, tombol **Check-in** memvalidasi:
   - kamar tidak bentrok pada periode inap;
   - status kamar harus **VC**.
6. Sukses: reservasi `CHECKED_IN`, kamar `OC`, dashboard dan tape chart di-refresh.

### 5.3 In-house → Folio → Check-out

1. Tab **In-House List** menampilkan semua reservasi berstatus check-in.
2. Tombol **Folio** membuka modal folio pribadi.
3. Kasir menambah charge/payment/paid-out; setiap posting memakai business date dan sesi kasir aktif.
4. Tab **Departure List** menampilkan reservasi yang `check_out_date` = tanggal terpilih.
5. Tombol **Check-out** membuka folio; proses checkout ditolak bila **balance ≠ 0**.
6. Sukses: reservasi `CHECKED_OUT`, kamar `VD` (fallback bila RPC checkout tidak tersedia).

### 5.4 Walk-in reservation

1. Klik **+ New Reservation** (atau drag di tape chart).
2. Isi identitas tamu (manual, autocomplete GCF, atau OCR KTP).
3. Tentukan tanggal inap → grid **Daily Rate Breakdown** dibuat per malam.
4. Pilih tipe kamar, rate code, dan (opsional) nomor kamar.
5. Opsional: tambah deposit.
6. Simpan → reservasi dibuat, dashboard/tape chart/cancel list di-refresh.

### 5.5 Group booking → split → rooming list → master folio

1. Klik **+ New Group Reservation**.
2. Isi nama grup, corporate (opsional), tanggal inap, dan satu/lebih baris **allotment** (tipe kamar, qty, agreed rate).
3. Simpan → `group_bookings` + `group_allotments` dibuat; grup muncul di tab **Group Bookings**.
4. Aksi **Split Rooms** membuka rooming list; setiap kamar allotment dipecah menjadi reservasi individual.
5. Reservasi anak dapat ditautkan ke **Master Folio**; charge dapat ditransfer ke master.
6. **Cancel** grup hanya diizinkan bila tidak ada deposit aktif pada master folio.

### 5.6 Cashier shift → Night Audit → EOD

1. Buka shift dari topbar (**Open Shift**) atau dari halaman Cashier Report saat belum ada sesi.
2. Selama shift, halaman **Cashier Report** menampilkan status **OPEN** dan menyembunyikan kas seharusnya (blind drop).
3. Klik **Tutup Shift & Setoran** → hitung pecahan uang, isi petty cash, submit.
4. Sistem menghitung `system_net_cash`, `system_expected_cash`, `remittance_amount`, dan `over_short`, lalu menutup sesi.
5. Buka **Night Audit** → checklist prasyarat (pending arrival, pending departure, shift terbuka).
6. Jika semua aman, **Jalankan Night Audit** → konfirmasi → `fn_execute_night_audit`.
7. Business date maju +1 hari; modal **EOD Report** terbuka otomatis; riwayat audit dapat dicetak ulang.

### 5.7 Cancel → Reactivate

1. Dari edit reservasi, klik **Cancel Booking**.
2. Jika folio memiliki deposit (balance < 0), muncul modal settlement: **Refund Deposit** atau **Cancellation Fee**.
3. Isi alasan pembatalan (prompt) → status `Cancelled`, alasan tersimpan.
4. Reservasi pindah ke **Cancel List** (menu Reports).
5. Dari Cancel List, **View** membuka detail; **Reactivate** membuka edit reservasi dengan pilihan kamar dikosongkan dan status kembali `GUARANTEED` saat disimpan.

---

## 6. Modul Frontdesk, Tape Chart & Room Forecast

### 6.1 Frontdesk Dashboard

**Tujuan:** satu layar untuk arrival, in-house, departure, dan group pada satu business date.

**Kontrol:**
- Date picker (`#dash-date-picker`).
- Filter tipe kamar (`#dash-room-type-filter`).
- Smart search (`#dash-smart-search`) untuk No. reservasi, booking reference, nama tamu, atau nomor kamar.
- Tombol **Refresh Dashboard**.

**Tab & counter:**
- **Arrival List** — status pra-check-in: `Reserved`, `GUARANTEED`, `CONFIRMED`, `6PM_HOLD`, `ORAL_CONFIRM`, `TENTATIVE`.
- **In-House List** — status `Checkin`, `CHECKED_IN`, `Checked In`.
- **Departure List** — `check_out_date` = tanggal terpilih dan sudah in-house.
- **Group Bookings** — sub-tab **Active Groups** dan **Cancel List**.

**Kolom tabel:** No. Reservasi, Nama Tamu, Tanggal Inap, Tipe Kamar, Room Rate, Nomor Kamar, Aksi.

**Aksi per baris:**
- Arrival tanpa kamar → **Assign Room**.
- Arrival dengan kamar → **Check-in**.
- In-house → **Folio**.
- Departure → **Check-out** (membuka folio).
- Qty > 1 → **Split Reservasi**.
- Semua baris → **Edit**.

**Aturan bisnis:**
- Reservasi `Non-Staying Guest`, kamar virtual, dan kamar `pm-*` **disembunyikan** dari dashboard operasional.
- Reservasi berstatus `Cancelled`, `Checkout`, dan `CHECKED_OUT` tidak dimuat.
- Group count hanya menghitung grup yang tidak `Cancelled`.

### 6.2 Tape Chart (Room Allotment)

**Tujuan:** melihat okupansi 14 hari dan membuat reservasi dengan drag.

**UX flow:**
1. Grid: baris = kamar fisik, kolom = 14 tanggal (mulai dari business date atau tanggal yang dipilih).
2. Kontrol: **Today**, **◀ 7 hari**, **7 hari ▶**, **Jump to Date**, **filter tipe kamar**, **quick search**.
3. Drag dari sel tanggal A ke tanggal B pada baris kamar yang sama → lepas mouse → modal reservasi terbuka dengan room, check-in, dan check-out terisi.
4. Reservasi tampil sebagai kapsul:
   - `GUARANTEED`/`Reserved` → biru;
   - `CHECKED_IN`/`Checkin` → hijau;
   - `TENTATIVE` → kuning;
   - OOO → merah; OOS → abu-abu.
5. Klik kapsul → edit reservasi.
6. Reservasi tanpa kamar ditampilkan di panel **Unassigned Reservations**.
7. **Quick search** (Enter) mencari No. reservasi/nama tamu, memindahkan grid ke tanggal check-in, dan menyorot kapsul selama 3 detik.
8. Perubahan status kamar dari modul lain di-render ulang melalui **realtime subscription** pada tabel `rooms`.

**Edge case:**
- Drag lintas kamar diabaikan (hanya satu `roomId`).
- Arah drag terbalik dinormalisasi.
- Check-out otomatis = tanggal akhir + 1 hari.
- Kamar `is_virtual` dan `pm-*` tidak ditampilkan.

### 6.3 Room Forecast

Menampilkan proyeksi **14 hari** mulai dari **Start Date** yang dipilih.

Baris metrik per tanggal:
- **Room Total** (kamar fisik, tanpa virtual/PM).
- **Out of Order** (blok OOO/OOS aktif).
- **Room Available** = Room Total − OOO − Occupied.
- **Room Occupied** (qty reservasi aktif).
- **Room Sold** (qty dengan `room_rate > 0`).
- **Compliment / House Use** = Occupied − Sold.
- **% Occupancy** = Occupied / (Room Total − OOO); sel > 90% diberi warna merah.

> Room Forecast **tidak** menampilkan ADR/RevPAR. Metrik ADR/RevPAR ada di **Daily Revenue Report (DRR)**.

---

## 7. Modul Reservasi

### 7.1 Struktur modal

Modal `#reservationModal` memiliki 2 tab:

1. **Reservation Details** — 4 kartu:
   - **A. Guest & Booker Info**
   - **B. Stay Details**
   - **C. Room & Pricing**
   - **D. Status, Deposit, Comment, GCF**
2. **Folio Routing (Master Bill)** — dual-list kategori/artikel yang dirutekan.

Footer berubah menurut mode:
- **Create:** `Save Reservation`.
- **Edit:** `Check-In`, `Cancel Booking`, `Print Reg Card`, `Group Split` (muncul untuk grup), `Open Folio`, `Update Data`.
- **Reactivate:** tombol berubah menjadi `Save & Reactivate`.

### 7.2 Field form reservasi berbasis KTP

Form mengikuti struktur KTP Indonesia, **tanpa** field agama, status perkawinan, dan pekerjaan.

**Field identitas (Card A):**

| Urutan UI | Label | ID elemen | Wajib | Catatan |
| --- | --- | --- | --- | --- |
| 1 | Guest Type | `res-guest-type` | ✓ | `Staying Guest` / `Non-Staying Guest` |
| 2 | Reserve / Booker Name | `res-booker-name` | — | Tombol **Cari GCF** di samping |
| 3 | Card Type | `res-card-type` | — | Individual / Corporate / Travel Agent |
| 4 | Title | `res-title` | — | Mr./Mrs./Ms./Dr. |
| 5 | Foto ID / Paspor | `res-upload-doc`, `webcamModal`, `res-doc-preview` | — | Upload, kamera, scan OCR, clear |
| 6 | Tipe Identitas | `res-identity-type` | — | `KTP` (default) / `PASSPORT` (label Paspor) / `SIM`; di-set otomatis oleh OCR |
| 6a | NIK / No. Identitas | `res-id-card-no` | — | 16 digit untuk KTP |
| 7 | Nama Lengkap | `res-guest-name` | ✓ | Autocomplete GCF |
| 8 | Tempat Lahir | `res-birth-place` | — | |
| 9 | Tanggal Lahir | `res-birth-date` | — | `type=date` |
| 10 | Jenis Kelamin | `res-gender` | — | `Laki-laki` / `Perempuan` |
| 11 | Alamat Jalan | `res-address` | — | |
| 12 | RT/RW | `res-rt-rw` | — | Format `000/000` |
| 13 | Kel/Desa | `res-village` | — | |
| 14 | Kecamatan | `res-sub-district` | — | |
| 15 | Kabupaten/Kota | `res-city` | — | Input teks |
| 16 | Provinsi | `res-province` | — | Input teks |
| 17 | Kewarganegaraan | `res-nationality` | — | Default `Indonesia` |
| 18 | Phone Number | `res-phone` | ✓ | |
| 19 | Email Address | `res-email` | — | |

**Field menginap (Card B):** Check-in, Check-out, Nights, ETA, ETD, Adult, Child.

**Field kamar & harga (Card C):** Room Type, Room Number (opsional), Rate Code, Room Rate/Night, Meal Plan, Market Segment, Reservation Source, Voucher Number, Bill Receiver (Corporate), Diskon (%), Qty (jumlah kamar), Group Name (muncul jika Qty > 1), Extrabed, Total Preview, dan **Daily Rate Breakdown** (per tanggal: rate + meal plan).

**Field status & deposit (Card D):** Status reservasi, **Add Deposit** (nominal + payment method), riwayat deposit, komentar, checkbox **Save to GCF**.

**Pilihan status di form:** `GUARANTEED`, `6PM_HOLD`, `ORAL_CONFIRM`, `TENTATIVE`. Default `GUARANTEED`.

### 7.3 Alur simpan reservasi

**Reservasi tunggal (Qty = 1):**
1. Validasi field wajib: Nama Tamu, Nomor Telepon, Tanggal Check-in, Tanggal Check-out, Tipe Kamar, Rate Code.
2. Bila nomor kamar dipilih, cek bentrok tanggal.
3. Bila nama tamu diubah saat edit, tautan GCF lama dilepas agar tidak menimpa profil orang lain.
4. Bila ada data identitas dan tamu belum tertaut GCF, profil GCF dibuat/di-upsert (berdasarkan `id_card_no`) lalu ditautkan.
5. Upload dokumen identitas (opsional) ke bucket `guest_documents` dengan nama `{Hotel}_{ResNumber}_{GuestName}_ID.jpg`.
6. Insert `reservations` + `reservation_daily_rates`.
7. Deposit (jika ada) diposting sebagai transaksi `PAYMENT` ke folio.
8. Routing rules (jika ada) disimpan ke `folio_routing_rules`.
9. Tutup modal dan refresh dashboard/tape chart/cancel list.

**Multi-kamar (Qty > 1):**
1. `group_bookings` dibuat dengan `group_name`, `corporate_id`, dan `contact_person` JSON `{check_in_date, check_out_date, status}`.
2. Reservasi induk `-1` dibuat dengan kamar terpilih.
3. Reservasi anak `-2..n` dibuat tanpa kamar (`room_id = null`).
4. Satu `master_folios` dibuat dengan `folio_number = MFOL-...`.
5. Daily rates disalin ke setiap reservasi.
6. Group Name wajib diisi.

### 7.4 Check-in

**Prasyarat:**
- Reservasi punya `room_id`.
- Kamar tidak bentrok pada periode inap.
- `rooms.status = 'VC'`.

**Hasil:** `reservations.status = 'CHECKED_IN'`, `rooms.status = 'OC'`, dashboard & tape chart di-refresh.

### 7.5 Pembatalan reservasi

1. Klik **Cancel Booking**.
2. Sistem menghitung saldo folio (CHARGE − PAYMENT).
3. Bila saldo < 0 (ada deposit), modal **Deposit Settlement** muncul:
   - **Refund Deposit** → insert CHARGE sebesar deposit agar balance 0.
   - **Cancellation Fee** → insert CHARGE sebesar deposit agar balance 0.
4. Pengguna mengisi alasan pembatalan.
5. `reservations.status = 'Cancelled'`, `cancel_reason` disimpan; reservasi masuk **Cancel List**.

### 7.6 Reactivate reservasi

1. Buka **Reports → Cancel List**.
2. Klik **Reactivate** pada reservasi batal.
3. Modal edit terbuka dengan data terisi, pilihan kamar dikosongkan, tombol menjadi **Save & Reactivate**.
4. Pilih kamar baru → simpan → status kembali `GUARANTEED`.

### 7.7 Group Booking & Rooming List

- **New Group Reservation**: nama grup, corporate (opsional), check-in/out, dan repeater **allotment** (room type, qty, agreed rate).
- Data allotment disimpan di `group_allotments`.
- **Split Rooms**: memecah grup menjadi reservasi individual (`rpc_split_group_reservation`, dengan fallback JS yang membuat reservasi anak).
- **Rooming List**: memetakan tamu ke kamar fisik; dapat memilih profil GCF per baris.
- **Cancel group**: ditolak bila master folio memiliki deposit aktif; jika tidak, `status = 'Cancelled'` dan `blocked_qty` allotment di-set 0.

---

## 8. Fitur OCR.space Mandiri (Self-Service)

### 8.1 Konsep

Hotel mengelola sendiri API key OCR.space. Tidak ada key bawaan di aplikasi dan tidak ada server perantara: **browser memanggil `https://api.ocr.space/parse/image` langsung** dengan key yang disimpan Admin.

### 8.2 Alur Admin (sekali setup)

1. Buka **Settings → Invoice Setting**.
2. Isi field **OCR.space API Key** (`#setting-ocr-api-key`).
3. Klik **Save Changes**.
4. Sistem menyimpan key ke `system_settings` dengan `setting_key = 'ocr_space_api_key'` (upsert, konflik pada `setting_key`).
5. Key di-cache di memori (`cachedOcrApiKey` + `window.cachedOcrApiKey`).
6. Saat tab Invoice Setting dibuka kembali, key dimuat ulang dari database.

**Aturan:**
- Field bertipe `password` agar tidak terbaca sekilas.
- Key disimpan sebagai teks biasa (bukan hash) — lihat risiko di §16.
- Bila key kosong, tombol scan menampilkan pesan agar Admin mengisi key.

### 8.3 Alur Resepsionis (pemakaian harian)

1. Buka modal reservasi (baru atau edit).
2. Unggah foto KTP/Paspor **atau** ambil foto lewat kamera (`#webcamModal`).
3. Pratinjau muncul di `#res-doc-preview`.
4. Klik **Scan KTP/Paspor (OCR)** (`#btn-scan-ocr`).
5. Sistem:
   1. Mengambil key dari cache/`system_settings`.
   2. Mengompres gambar menjadi base64 JPEG (maks 800px, kualitas 0.7).
   3. Mengirim `POST` multipart ke OCR.space (`OCREngine=2`, `scale=true`, `detectOrientation=true`, `language=eng`).
   4. Membaca `ParsedResults[0].ParsedText`.
   5. Mem-parsing teks menjadi field KTP melalui `ocrService.parseKtpText()`.
6. Field yang berhasil dikenali terisi otomatis; pengguna **wajib memeriksa** sebelum menyimpan.
7. Bila tidak ada field yang cocok, muncul peringatan agar isi manual.

**Field yang diisi otomatis:** NIK, Nama, Tempat Lahir, Tanggal Lahir, Jenis Kelamin, Alamat, RT/RW, Kel/Desa, Kecamatan, Kab/Kota, Provinsi, Kewarganegaraan. Untuk paspor: tipe identitas di-set `PASSPORT`.

**Pesan kesalahan yang diharapkan:**
- Key belum diatur → arahkan ke Settings.
- Tidak ada foto → minta unggah/ambil foto.
- Hasil kosong/gambar buram → minta foto lebih terang.
- HTTP/API error → tampilkan pesan error.

---

## 9. Modul GCF (Guest Card File)

### 9.1 Daftar & pencarian
- Tab: **All**, **Individual**, **Company**, **Travel Agent**.
- Pencarian: nama, HP, email, NIK/KTP, perusahaan.
- Pencarian memakai RPC `rpc_search_guest_cards`, dengan fallback query langsung ke `guest_card_files` (limit 20).

### 9.2 Editor profil (3 tab)
1. **Basic** — identitas: tipe kartu, title, nama depan/belakang atau nama perusahaan, NIK + tipe identitas, tanggal lahir, jenis kelamin, pekerjaan (khusus GCF), alamat, negara/kota, telepon, email; untuk company: credit limit, sales exec, contract expiry, diskon.
2. **Contacts** — daftar contact person perusahaan (`guest_contacts`).
3. **Rates** — contract rate per tipe kamar (`contract_rates`).

### 9.3 Fitur lain
- **Stay History**: riwayat reservasi per profil.
- **Merge Profiles**: menggabungkan profil duplikat (dipilih sumber & target, relasi dipindahkan).
- **Delete**: menghapus profil beserta kontak/rate terkait.

### 9.4 Perbedaan dengan form reservasi
GCF memuat **pekerjaan** (karena konteks profil perusahaan/individu), sedangkan form reservasi KTP **tidak** memuat pekerjaan, agama, maupun status perkawinan.

---

## 10. Modul Folio & Pembayaran

### 10.1 Struktur
- Dua tab: **Folio Pribadi** (per reservasi) dan **Master Folio** (grup/korporat).
- Header menampilkan nomor folio, tamu, kamar, nomor reservasi.
- Ringkasan: **Expected Total** (room rate × nights) dan **Current Balance** (Total Charge − Total Payment).
- Master Folio menampilkan total charges, total payments, master balance, daftar kamar terhubung, dan tabel transaksi konsolidasi.

### 10.2 Aksi transaksi
| Aksi | Perilaku |
| --- | --- |
| **Add Charge** | Pilih item dari `extra_charges` (atau custom), qty, unit price, kategori. |
| **Add Payment** | Nominal + payment method + reference number. |
| **Add Paid Out** | Kas keluar dari drawer; bukan revenue. |
| **Void** | Wajib alasan; transaksi tetap tampil sebagai jejak audit. |
| **Transfer Selected Item(s)** | Pilih transaksi (checkbox) → pindahkan ke reservasi/master folio lain. |
| **Move to Master Folio** | Pindahkan seluruh tagihan terpilih ke master folio. |
| **Print Folio / Invoice** | Cetak dokumen tagihan (prefix & footer dari `invoice_settings`). |
| **Cetak Master Invoice** | Cetak invoice gabungan master folio. |
| **Bayar Master Folio** | Payment langsung ke master folio. |
| **+ Add Master Charge** | Charge langsung ke master folio. |

### 10.3 Aturan penting
- Semua posting membutuhkan **sesi shift kasir aktif**; jika tidak ada, transaksi ditolak.
- Posting memakai RPC `rpc_post_folio_transaction`; bila gagal, sistem **fallback** ke insert langsung ke `folio_transactions`.
- Transfer memakai `rpc_transfer_folio_transaction` / `rpc_transfer_folio_transactions`.
- Void memakai `rpc_void_folio_transaction`.
- **Check-out ditolak bila balance ≠ 0.**
- NSG menggunakan istilah **Close Bill** (status `INACTIVE`) alih-alih check-out.
- Reservasi anak (child room) menampilkan badge tautan ke Master Folio dan tidak menampilkan tab Master.

### 10.4 Folio Routing
Dual-list pada modal reservasi: kategori (**Room**, **F&B**) dan artikel dari `extra_charges`. Aturan disimpan di `folio_routing_rules` per reservasi sumber. Jika tabel belum tersedia (PGRST205), fitur menampilkan notice dan dinonaktifkan sampai tabel dibuat.

---

## 11. Modul Kasir & Shift

### 11.1 Open Shift
Dua jalur UI:
- **Topbar → Open Shift** (`#openShiftModal`): nama kasir, nama shift (Pagi/Siang/Malam), opening float → RPC `rpc_open_cashier_shift`.
- **Cashier Report saat belum ada sesi**: form nama kasir + opening float → insert langsung ke `cashier_sessions`.

Sesi aktif disimpan di `localStorage` (`activeShiftId`, `activeCashierSessionId`, `cashierName`, `shiftName`) dan `window.currentCashierSessionId`.

### 11.2 Selama shift
- **Cashier Report** menampilkan state:
  1. **Belum ada shift** → form open shift.
  2. **Shift OPEN** → ringkasan shift berjalan + tombol **Tutup Shift & Setoran**; nominal kas seharusnya **disembunyikan** (blind drop).
  3. **Shift CLOSED** → laporan shift siap cetak.
- Klasifikasi transaksi: cash payment, bank transfer, credit card, city ledger, paid out, void.

### 11.3 Close Shift (Denomination Calculator)
1. Kasir membuka modal tutup shift (`#modal-close-cashier-shift`).
2. Menghitung fisik uang per pecahan: Rp100.000, 50.000, 20.000, 10.000, 5.000, 2.000, 1.000, 500.
3. Mengisi **petty cash retained** (default = opening float) dan melihat **remittance**.
4. Submit → sistem menghitung:

| Metrik | Formula |
| --- | --- |
| `system_net_cash` | Total cash payment − total paid out |
| `system_expected_cash` | Opening float + system net cash |
| `remittance_amount` | Total declared cash − petty cash retained |
| `over_short` | Total declared cash − system expected cash |

5. Sesi diperbarui (`status = 'CLOSED'`, `closed_at`, `denominations_json`).
6. Laporan shift ditampilkan/di-refresh.

> Ada dua implementasi penutupan: `cashier.js` (update langsung, dipakai modal denominasi) dan `shift.js` (RPC `rpc_close_cashier_shift`, dipakai modal close-shift legacy). Keduanya harus menghasilkan metrik yang sama.

### 11.4 Logbook Handover
- Catatan serah terima antar shift: kategori (Front Office/Housekeeping/Engineering/General), nomor kamar, pesan, status selesai.
- Disimpan di `shift_logbooks`, dapat ditandai resolved.
- Badge jumlah pending tampil di topbar.

---

## 12. Modul Night Audit & Laporan

### 12.1 Night Audit
1. Buka menu **Night Audit** → `fn_pre_night_audit_check` mengembalikan tanggal bisnis, jumlah arrival/departure tertunda, dan status audit berjalan.
2. Client juga menghitung sesi `cashier_sessions` berstatus `OPEN` pada business date.
3. Empat kartu checklist: **Tanggal Bisnis Saat Ini**, **Pending Arrivals**, **Pending Departures**, **Shift Kasir Terbuka**.
4. Bila ada prasyarat gagal, banner merah dan tombol **Jalankan Night Audit** dinonaktifkan.
5. Konfirmasi → `fn_execute_night_audit(p_user_name)`.
6. Sistem memposting room charge, memajukan `current_hotel_date`, dan menyimpan riwayat di `night_audit_history`.
7. **EOD Flash Report** terbuka otomatis dan dapat dicetak; riwayat audit dapat dicetak ulang dari Seksi C.

### 12.2 Laporan
| Laporan | Sumber | Isi |
| --- | --- | --- |
| **Daily Reports** (modal) | `fn_generate_daily_financial_report` | Summary cashier (Cash/Card/Transfer/Grand Total), daftar saldo tamu in-house, daftar check-out. |
| **Daily Revenue Report (DRR)** | `rpc_get_daily_revenue_report` | KPI OCC/ADR/RevPAR/Revenue (Today vs MTD), revenue breakdown (Room/F&B/Other), room statistics, cashier collections per payment method. |
| **Cashier Report** | Query `cashier_sessions` + `folio_transactions` | Transaksi per sesi, klasifikasi, selisih, laporan siap cetak. |
| **Cancel List** | Query `reservations` status `Cancelled` | Reservasi batal + alasan + aksi View/Reactivate. |

Semua laporan dapat dicetak melalui `window.print()`.

---

## 13. Modul NSG & Corporate

### 13.1 NSG / Paymaster
- Akun non-menginap untuk menampung tagihan (mis. function room, laundry korporat).
- Nomor otomatis `NSG-xxxxxx-xxxx`, `guest_type = 'Non-Staying Guest'`, `room_rate = 0`, status `ACTIVE`.
- Dapat diisi charge/payment; ditutup dengan **Close Bill** → `INACTIVE`.
- Tidak muncul di dashboard operasional & tape chart.

### 13.2 Corporate & Travel Agent
- Field: nama perusahaan, NPWP, PIC, billing address, term of payment (hari), credit limit.
- Menjadi pilihan **Bill Receiver (Corporate)** pada reservasi.
- Dapat dikaitkan ke group booking.

---

## 14. Modul Settings (Admin)

10 tab konfigurasi:

| Tab | Data | Tabel |
| --- | --- | --- |
| Room Types | Bed type + kategori kamar + base price | `bed_types`, `room_types` |
| Rooms | Nomor kamar (bisa bulk, dipisah koma), tipe, view, floor, building | `rooms` |
| Meal Plans | Kode & nama paket + rincian item per outlet | `meal_plans`, `meal_plan_breakdowns` |
| Rate Structure | Rate plan + harga per tipe kamar + segment + meal plan + cancellation policy | `rate_plans`, `rate_plan_prices` |
| Tax & Service | Tipe, nama, persentase | `tax_and_service` |
| Extra Charges | Nama, kategori, harga, kena pajak | `extra_charges` |
| Payment Methods | Nama, tipe, status aktif | `payment_methods` |
| Invoice Setting | Prefix invoice, footer notes, RC terms, **OCR.space API Key** | `invoice_settings`, `system_settings` |
| Market Segments | Main group + segment code | `main_group_segments`, `segment_codes` |
| Revenue Centers | Department + outlet | `departments`, `outlets` |

**Perilaku UI:** setiap tab memuat datanya saat pertama dibuka; simpan/hapus memakai modal; tabel langsung di-refresh setelah mutasi.

---

## 15. Kebutuhan Non-Fungsional

| Aspek | Target |
| --- | --- |
| Waktu muat awal | < 3 detik pada koneksi 4G (CDN Tailwind + Supabase). |
| Interaksi | Feedback < 300 ms; operasi jaringan memakai spinner/disable tombol. |
| Konsistensi | Semua nominal diformat `Rp` (id-ID); semua tanggal ISO `YYYY-MM-DD` untuk data, `dd Mmm` untuk tampilan. |
| Auditabilitas | Void wajib alasan; transaksi menyimpan `created_by`, `cashier_session_id`, `hotel_business_date`. |
| Keandalan | Operasi kritikal punya fallback bila RPC gagal (kecuali night audit & open shift via RPC). |
| Kompatibilitas | Browser modern (Chrome/Edge/Safari/Firefox terbaru), responsif mobile (drawer sidebar). |
| Aksesibilitas dasar | Label form, `aria-label` pada nav, tombol berikon + teks. |
| Keamanan | RLS Supabase wajib aktif per tabel; key OCR hanya untuk Admin. |

---

## 16. Batasan & Gap yang Diketahui

1. Tidak ada autentikasi/otorisasi per peran di sisi UI; kontrol sebenarnya ada di RLS.
2. API key OCR disimpan plaintext di `system_settings` dan di-cache di `window`.
3. Realtime hanya berlangganan tabel `rooms`; perubahan reservasi/folio tidak otomatis tersinkron antar tab.
4. Duplikasi logika yang belum dikonsolidasi: `sanitizeUuid` (folio/group/reservation), kompresi gambar (blob/base64), gender (`gender` vs `sex`).
5. Enum status tidak terpusat; beberapa ejaan status ditangani dengan normalisasi.
6. Tabel `folio_routing_rules` belum terverifikasi ada di database; kode menonaktifkan fitur bila menerima PGRST205.
7. Beberapa alur masih memakai `alert()`/`prompt()`/`confirm()` legacy.
8. Tidak ada paginasi pada beberapa query (mis. `rooms`, `guest_card_files` fallback limit 20).
9. Dua jalur open/close shift (RPC vs insert/update langsung) perlu disatukan.
10. `AUDIT_REPORT.md` masih merekam kondisi commit `e0f800e`; beberapa temuannya sudah diperbaiki.

---

## 17. Roadmap yang Disarankan

| Prioritas | Item |
| --- | --- |
| P2 | Autentikasi + role-based UI, RLS audit, enkripsi key OCR, proxy OCR, signed URL dokumen. |
| P3 | Konstanta status terpusat, konsolidasi `sanitizeUuid` & kompresi gambar, satukan jalur open/close shift, pemisahan modal dari `index.html`, CI `node --check`, paginasi query. |
