# Struktur Arsitektur & Desain Sistem
## Proyek: Serah Terima dan Setoran Kas Booth (Kelompok 8 — Baitulmal Tazkia)

**Modul:** K6 — Penerimaan Donasi Luring  
**Subsistem:** Serah Terima dan Setoran Kas Booth  
**Acuan SRS:** `SKPL-BMTZ-K08-2026-v1.1` (ISO/IEC/IEEE 29148:2018)  
**Kode WBS:** `1.3.1` — Arsitektur Sistem & Kontrak OpenAPI v1  
**Tim Pengembang:** Kelompok 8 (Bobot ringkas — 3 Anggota)  
**Tim Pendamping (Semester 5):** Tim 3 — Keuangan dan Kepatuhan (*Observability dan Operasi*)  

---

## 1. Tujuan & Prinsip Arsitektur

Dokumen ini menetapkan struktur arsitektur perangkat lunak untuk **Subsistem Serah Terima dan Setoran Kas Booth** agar siap diimplementasikan pada fase konstruksi (Minggu 9–16) oleh tim beranggota 3 orang, dengan mematuhi seluruh batasan desain (*Design Constraints*) dan atribut kualitas (`NFR-01` s.d. `NFR-05`) pada SRS `SKPL-BMTZ-K08-2026-v1.1`.

### Prinsip Desain Utama
1. **Otonomi Subsistem & Integrasi Berbasis Kontrak**: Subsistem memiliki basis data sendiri. Komunikasi dengan subsistem hulu (**Kelompok 7** dan **Kelompok 6**) hanya melalui **REST API OpenAPI v1** tanpa akses tabel langsung maupun *foreign key* lintas database.
2. **Pemisahan Tanggung Jawab (*Layered Architecture* + SOLID)**: Pemisahan tegas antara **Controller**, **Service**, dan **Repository** dengan *Dependency Injection*. Logika bisnis dilarang berada di *Controller*, dan *query* basis data dilarang berada di *Service*.
3. **Integritas Transaksional (ACID)**: Operasi kritikal (konfirmasi serah terima berjenjang, pencocokan mutasi bank, dan pembaruan status selisih kas) berjalan dalam satu transaksi atomik (*rollback* 100% bila gagal).
4. **Imutabilitas Audit (*Append-Only*)**: Catatan selisih kas dan jejak audit tidak dapat dihapus atau diubah secara destruktif melalui operasi aplikasi.
5. **Keamanan & Kepatuhan UU PDP (UU No. 27/2022)**: *Zero hardcoded secrets*, autentikasi Google OpenID Connect + verifikasi TOTP untuk akses data pribadi spesifik, otorisasi RBAC terpusat, serta penggunaan data sintetis selama pengembangan dan pengujian.

---

## 2. Arsitektur Konteks & Ekosistem Sistem

Subsistem Kelompok 8 berperan sebagai sistem pencatatan perpindahan fisik kas *booth* hingga rekonsiliasi setoran bank, menjadi titik akhir rekonsiliasi sebelum pelaporan akuntansi umum (Balaka).

```text
+-----------------------+       +-------------------------+
|    Petugas Booth      |       |    Koordinator Booth    |
| (Ponsel >= 360px)     |       | (Web / Ponsel >= 360px) |
+-----------+-----------+       +------------+------------+
            |                                |
            +---------------+----------------+
                            | HTTPS/TLS (IF-03)
                            v
+-----------------------------------------------------------------------+
|             SUBSISTEM KELOMPOK 8: SERAH TERIMA & SETORAN KAS          |
|                                                                       |
|  [ Web UI Responsif ] <---> [ REST API & Aplikasi Backend ]           |
|                                  |                                    |
|                                  v                                    |
|                       [ Basis Data Kelompok 8 ]                       |
|                   + [ Penyimpanan Bukti Setor (JPG/PNG/PDF) ]         |
+------+-------------------------------+-------------------------+------+
       ^                               ^                         ^
       | IF-01: REST API               | IF-02: REST API         | Auth
       | (Timeout <= 2s, JSON)         | (Timeout <= 2s, JSON)   | OIDC
+------+------------------+   +--------+---------------+   +-----+------+
| Kelompok 7              |   | Kelompok 6             |   | Google     |
| Penerimaan Donasi Booth |   | Pembayaran Digital &   |   | OpenID     |
| (Ringkasan Tutup Sesi)  |   | Settlement (Mutasi)    |   | Connect    |
+-------------------------+   +------------------------+   +------------+

Pengguna Internal Lainnya (via IF-03 HTTPS/TLS):
* Bagian Keuangan BMTZ      -> Terima Tahap 2, Input Setoran Bank, Cocokkan Mutasi, Selesaikan Selisih
* Pimpinan / Auditor        -> Akses baca (read-only) Ringkasan Rekonsiliasi, Selisih Kas, & Audit Trail
```

---

## 3. Arsitektur Berlapis (*Layered Architecture*) & Struktur Direktori

Mengacu pada Batasan Desain SRS Bagian 3.6, aplikasi backend disusun dalam empat lapisan utama dengan arah ketergantungan searah ke bawah:

```text
[ 1. Presentation / API Layer ]   -> Controller, Request/Response DTO, Input Validation, GlobalErrorHandler
               |
               v  (memanggil kontrak interface / service via Dependency Injection)
[ 2. Application / Service Layer ] -> Business Logic, Aturan Konfirmasi, Pencocokan, Transaksi ACID, Audit Trigger
               |
               v  (memanggil abstraksi repository)
[ 3. Domain & Persistence Layer ]  -> Entity / Domain Model, Repository Interface & Implementasi Query
               |
               v
[ 4. Infrastructure & Integration ] -> SecurityConfig (OIDC + TOTP + RBAC), HTTP Client (IF-01, IF-02),
                                       File Storage (Bukti Setor), Flyway Migrations, Health Check
```

### Struktur Direktori Kode yang Direkomendasikan

```text
serah-terima-kas-booth/
├── docs/                                # Dokumentasi proyek (SRS, WBS, Schedule, Architecture, dll.)
│   └── bpmn/                            # Model proses bisnis BPMN 2.0 (*.bpmn)
├── db/
│   └── migration/                       # Skrip migrasi skema Flyway (V1__init.sql, V2__..., dst.)
└── src/
    ├── config/                          # Konfigurasi aplikasi & keamanan
    │   ├── SecurityConfig               # Konfigurasi Google OIDC, TOTP, & RBAC
    │   ├── GlobalExceptionHandler       # Penanganan error seragam (Bahasa Indonesia, tanpa stack trace)
    │   └── HealthCheckController        # Endpoint pemantauan kesehatan sistem (NFR-05)
    ├── integration/                     # Klien API eksternal & DTO kontrak OpenAPI v1
    │   ├── BoothSessionClient           # Klien HTTP untuk IF-01 (Kelompok 7, timeout <= 2s)
    │   └── BankMutationClient           # Klien HTTP untuk IF-02 (Kelompok 6, timeout <= 2s)
    ├── modules/
    │   ├── session/                     # FR-01: Sinkronisasi ringkasan penutupan sesi booth
    │   │   ├── BoothSessionController
    │   │   ├── BoothSessionSyncService
    │   │   ├── SesiBoothRingkasanRepository
    │   │   └── SesiBoothRingkasan
    │   ├── handover/                    # FR-02, FR-03, FR-04: Serah terima berjenjang & hitung fisik
    │   │   ├── HandoverController       # Termasuk POST /api/v1/handovers
    │   │   ├── HandoverService
    │   │   ├── CashMatchingService
    │   │   ├── SerahTerimaKasRepository
    │   │   ├── SerahTerimaKas
    │   │   └── RincianPecahanKas
    │   ├── deposit/                     # FR-05, FR-06: Setoran bank, bukti setor, & rekonsiliasi mutasi
    │   │   ├── DepositController
    │   │   ├── DepositService
    │   │   ├── ReconciliationService
    │   │   ├── SetoranBankRepository
    │   │   ├── SetoranBank
    │   │   └── MutasiRekening
    │   ├── discrepancy/                 # FR-07: Pencatatan, penelusuran, & penyelesaian selisih kas
    │   │   ├── DiscrepancyController
    │   │   ├── DiscrepancyService
    │   │   ├── SelisihKasRepository
    │   │   └── SelisihKas
    │   └── audit/                       # FR-08: Jejak audit append-only & ringkasan rekonsiliasi
    │       ├── AuditController
    │       ├── AuditLogService
    │       ├── AuditLogRepository
    │       └── AuditLog
    └── storage/                         # Abstraksi penyimpanan berkas bukti setor (JPG/PNG/PDF)
```

---

## 4. Pemetaan Komponen Desain ke FR & NFR (Selaras RTM SRS Bagian 5.2)

| ID FR | Komponen Controller | Komponen Service & Integrasi | Entitas & Repository | Aturan Bisnis Utama |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01** | `BoothSessionController` | `BoothSessionSyncService`, `BoothSessionClient` (`IF-01`) | `SesiBoothRingkasan`, `SesiBoothRingkasanRepository` | Sinkronisasi `id_sesi`, `kode_booth`, `waktu_tutup`, `id_petugas`, `total_tunai_tercatat` dari Kel. 7 tanpa FK lintas DB. |
| **FR-02** | `HandoverController` | `HandoverService` | `SerahTerimaKas` (Tahap 1), `RincianPecahanKas` | Status awal `MENUNGGU_KONFIRMASI`; berubah `SELESAI` hanya setelah konfirmasi petugas & koordinator. |
| **FR-03** | `HandoverController` | `CashMatchingService` | `SerahTerimaKas`, `SesiBoothRingkasan` | Hitung otomatis total pecahan fisik vs nominal sesi; tandai `SESUAI` atau `SELISIH`. |
| **FR-04** | `HandoverController` | `HandoverService` | `SerahTerimaKas` (Tahap 2), `RincianPecahanKas` | Penyerahan Koordinator → Keuangan dengan input pecahan & konfirmasi dua pihak sebelum berstatus siap setor. |
| **FR-05** | `DepositController` | `DepositService`, `FileStorageService` | `SetoranBank`, `SetoranBankRepository` | Simpan setoran bank, referensi serah terima, & lampiran bukti setor (JPG/PNG/PDF) dengan status `MENUNGGU_REKONSILIASI_MUTASI`. |
| **FR-06** | `DepositController` | `ReconciliationService`, `BankMutationClient` (`IF-02`) | `SetoranBank`, `MutasiRekening` | Konsumsi mutasi dari Kel. 6; tolak pencocokan ganda dengan **HTTP 422**; kunci keunikan melalui `UNIQUE(id_mutasi_bank)`. |
| **FR-07** | `DiscrepancyController` | `DiscrepancyService` | `SelisihKas`, `SelisihKasRepository` | Larang operasi `DELETE`; status bertahap (`TERBUKA` → `DALAM_PENELUSURAN` → `SELESAI`); wajib alasan tertulis & ID pelaku. |
| **FR-08** | `AuditController` | `AuditLogService`, `SecurityConfig` | `AuditLog`, `AuditLogRepository` | Simpan log *append-only* (status lama, status baru, alasan, ID pelaku, timestamp ISO 8601 WIB) & rekap rekonsiliasi. |

---

## 5. Arsitektur Keamanan, Autentikasi, & RBAC (`NFR-03`)

### 5.1 Alur Autentikasi & Otorisasi
1. **Login Staf (Google OpenID Connect)**:
   * Seluruh staf masuk melalui Google OIDC; backend (`SecurityConfig`) wajib memvalidasi **issuer**, **audience**, **signature**, dan **expiry** token di sisi server.
2. **Verifikasi OTP Berbasis TOTP**:
   * Akses terhadap data pribadi spesifik (seperti `id_petugas_booth`, `id_penyerah`, `id_penerima`, `id_penyetor` sesuai definisi tabel SRS Bagian 3.5) dilindungi dengan tantangan verifikasi TOTP sesuai `IF-03` dan `NFR-03`.
3. **Otorisasi RBAC Terpusat (Tabel Peran Subsistem)**:
   * Setiap *endpoint* dilindungi oleh kebijakan peran dari tabel peran internal milik Kelompok 8. Permintaan dari peran yang tidak berwenang ditolak secara konsisten dengan **HTTP 403**.

### 5.2 Matriks Hak Akses Berbasis Peran (RBAC)

| Kemampuan / Modul | Petugas Booth | Koordinator Booth | Bagian Keuangan BMTZ | Pimpinan / Auditor Internal |
| :--- | :---: | :---: | :---: | :---: |
| Lihat ringkasan sesi *booth* (`FR-01`) | Baca (miliknya/terkait) | Baca | Baca | Baca (*read-only*) |
| Serah terima Tahap 1 — buat & konfirmasi serah (`FR-02`) | Buat & Konfirmasi Serah | Konfirmasi Terima | — | Baca (*read-only*) |
| Pencocokan fisik vs sesi (`FR-03`) | Baca | Hitung & Konfirmasi | Baca | Baca (*read-only*) |
| Serah terima Tahap 2 (`FR-04`) | — | Buat & Konfirmasi Serah | Konfirmasi Terima | Baca (*read-only*) |
| Catat setoran bank & unggah bukti (`FR-05`) | — | Baca | Buat & Kelola | Baca (*read-only*) |
| Pencocokan mutasi bank (`FR-06`) | — | — | Eksekusi Rekonsiliasi | Baca (*read-only*) |
| Catat & selesaikan selisih kas (`FR-07`) | Baca / Klarifikasi | Catat & Telusuri | Telusuri & Tetapkan `SELESAI` | Baca (*read-only*) |
| Lihat *audit trail* & ringkasan rekonsiliasi (`FR-08`) | — | Terbatas | Baca | Baca (*read-only*) |

### 5.3 Manajemen Rahasia & Perlindungan Data
* Kredensial database, *client secret* OAuth Google, *signing key*, dan konfigurasi API key hulu disimpan melalui *environment variables* / *secret manager* di luar *repository* Git (*zero hardcoded secrets*).
* Selama fase pengembangan dan pengujian hingga perjanjian pemrosesan data dan NDA ditandatangani, seluruh isi basis data menggunakan **data sintetis** (UU No. 27/2022).

---

## 6. Arsitektur Integrasi & Ketahanan Transaksi

### 6.1 Kontrak Integrasi Hulu (OpenAPI v1)
* **`IF-01` (dari Kelompok 7 — Penerimaan Donasi di Booth)**:
  * Arah: Masuk ke Kelompok 8 (*pull/sync* atau *webhook* terotentikasi sesuai kesepakatan OpenAPI v1).
  * Format & Batas: JSON UTF-8 dengan atribut minimum `id_sesi`, `kode_booth`, `waktu_tutup`, `id_petugas`, `total_tunai_tercatat`; *timeout* klien HTTP maksimal **2 detik**.
  * Idempotensi: Sinkronisasi ulang untuk `id_sesi` yang sudah ada tidak boleh menduplikasi entri sesi.
* **`IF-02` (dari Kelompok 6 — Kanal Pembayaran Digital & Settlement)**:
  * Arah: Masuk ke Kelompok 8; Kelompok 8 tidak menyediakan fitur unggah file mutasi rekening mandiri.
  * Format & Batas: JSON UTF-8 berisi `id_mutasi`, `tanggal_mutasi`, `rekening_tujuan`, `nominal_kredit`, `referensi_bank`; *timeout* maksimal **2 detik**.
* **Strategi Pengembangan & Uji (`ASM-01`, `ASM-02`)**:
  * Sebelum API produksi Kelompok 7 dan Kelompok 6 aktif, komponen `BoothSessionClient` dan `BankMutationClient` diarahkan ke *mock server* terstruktur melalui konfigurasi *base URL* (memanfaatkan prinsip *Dependency Inversion*).

### 6.2 Ketahanan & Transaksi ACID (`NFR-04`)
* Setiap pembaruan status pada `HandoverService`, `ReconciliationService`, dan `DiscrepancyService` dibungkus dalam satu transaksi basis data ACID bersama penulisan ke `AuditLogRepository`.
* Jika pencatatan audit log gagal atau validasi bisnis gagal (misalnya `id_mutasi_bank` sudah berstatus `TERCOCOKKAN`), seluruh transaksi di-*rollback* 100% dan mengembalikan respons error yang sesuai (mis. **HTTP 422**).

---

## 7. Arsitektur Data, Migrasi, & Penyimpanan Berkas

### 7.1 Entitas Logis & Batasan Integritas
1. **`sesi_booth_ringkasan`**: `id_sesi` (PK), `kode_booth`, `id_petugas_booth`, `nominal_sesi`, `waktu_tutup` (retensi minimal 5 tahun).
2. **`serah_terima_kas`**: `id_serah_terima` (PK), `id_sesi` (FK), `tahap_serah_terima` (`TAHAP_1` / `TAHAP_2`), `id_penyerah`, `id_penerima`, `nominal_total`, `status_konfirmasi`, `waktu_konfirmasi`.
3. **`rincian_pecahan_kas`**: `id_pecahan` (PK), `id_serah_terima` (FK), `nominal_pecahan`, `jumlah_lembar_keping`, `subtotal` (invarian: jumlah seluruh `subtotal` wajib sama dengan `nominal_total`).
4. **`setoran_bank`**: `id_setoran` (PK), `id_penyetor`, `rekening_tujuan`, `nominal_setor`, `bukti_setor_path`, `id_mutasi_bank` (`UNIQUE` nullable), `status_rekonsiliasi`.
5. **`selisih_kas`**: `id_selisih` (PK), `sumber_tahap`, `nominal_selisih`, `status_selisih` (`TERBUKA` / `DALAM_PENELUSURAN` / `SELESAI`), `catatan_penyelesaian`, `id_aktor`, `waktu_ubah` (tanpa operasi `DELETE`).
6. **`audit_log`**: Menyimpan riwayat kronologis *append-only* (status sebelum, status sesudah, alasan, `id_aktor`, `timestamp` ISO 8601 WIB) tanpa izin `UPDATE` maupun `DELETE` di level aplikasi.
7. **Tabel Peran Subsistem (RBAC)**: Menyimpan pemetaan akun staf terhadap peran (`PETUGAS_BOOTH`, `KOORDINATOR_BOOTH`, `KEUANGAN_BMTZ`, `AUDITOR_PIMPINAN`).

### 7.2 Skema Migrasi & Kinerja (`NFR-01`, `NFR-02`)
* Seluruh definisi tabel, *foreign key* internal, *constraint* `UNIQUE`, dan indeks dikelola terversi melalui skrip migrasi otomatis (mis. **Flyway**) dari basis data kosong hingga versi terkini.
* Untuk memenuhi target `p95 <= 2,0 detik` pada kapasitas minimal 50.000 catatan serah terima/pecahan dan 200.000 baris `audit_log` per tahun, indeks dibuat pada kolom pencarian utama (`id_sesi`, `status_konfirmasi`, `status_rekonsiliasi`, `status_selisih`, serta pasangan indeks entitas & `timestamp` pada `audit_log`).

### 7.3 Penyimpanan Bukti Setor (`FR-05`)
* Berkas bukti setor divalidasi tipe dan ukurannya (format **JPG, PNG, atau PDF**) di lapisan *Service*, disimpan di penyimpanan file terisolasi dengan nama berkas acak/terindeks (bukan nama asli dari pengguna), dan hanya path/referensi aman yang disimpan pada kolom `bukti_setor_path`.

---

## 8. Observabilitas, Antarmuka UI, & Penanganan Kesalahan (`NFR-05`, `USA-01`, `USA-02`)

1. **Antarmuka Web Responsif (`IF-03`, `USA-01`)**:
   * Dirancang *mobile-first* agar berjalan mulus pada lebar layar ponsel pintar `>= 360 px` tanpa gulir horizontal, serta memungkinkan petugas/koordinator menyelesaikan pencatatan serah terima dan rincian pecahan maksimal dalam 3 langkah layar.
2. **Global Error Handler (`USA-02`, `NFR-05`)**:
   * Seluruh pengecualian ditangkap secara terpusat dan dikembalikan dalam format JSON seragam berbahasa Indonesia yang memberi panduan perbaikan (tanpa pernah membocorkan *stack trace*, kueri SQL, atau informasi internal server).
3. **Health Check & Monitoring**:
   * Tersedia *endpoint health check* terstandar untuk memantau status aplikasi dan koneksi basis data, selaras dengan kapabilitas platform **Observability dan Operasi** pada **Tim 3 Semester 5**.
4. **Kesiapan Ekstensi Opsional (*Should / Could Have*)**:
   * Modul ekspor berita acara PDF/CSV (*Should Have*) ditambahkan sebagai layanan baca terpisah di lapisan *Service*, sedangkan kandidat pengingat otomatis via *workflow engine* n8n (`CR-02`, *Could Have*) dipisahkan sebagai *event/scheduler* eksternal agar inti aplikasi tetap ringkas.

---

## 9. Referensi Terkait

* [work-breakdown-structure.md](work-breakdown-structure.md) — Kode WBS `1.3.1` s.d. `1.3.3` & `1.4.1` s.d. `1.4.4`
* [project-schedule.md](project-schedule.md) — Jadwal perancangan (Minggu 5–8) dan konstruksi (Minggu 9–16)
* [CONTRIBUTING.md](../CONTRIBUTING.md) — Aturan kolaborasi Git dan format dokumen `.md`
