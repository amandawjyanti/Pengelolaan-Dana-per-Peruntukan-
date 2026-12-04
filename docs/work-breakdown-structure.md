# Work Breakdown Structure (WBS)
## Proyek: Serah Terima dan Setoran Kas Booth (Kelompok 8 — Baitulmal Tazkia)

**Modul:** K6 — Penerimaan Donasi Luring  
**Subsistem:** Serah Terima dan Setoran Kas Booth  
**Pasangan Kelompok:** Kelompok 7 (*Penerimaan Donasi di Booth*)  
**Gelombang *Go-Live / Cutover*:** Gelombang 3  
**Bobot Tim:** Bobot ringkas (3 orang)  
**Mata Kuliah (Semester 3):** MISI.302, MISI.303, MISI.304, MISI.305  
**Tim Pendamping (Semester 5):** Tim 3 — Keuangan dan Kepatuhan (*Observability dan Operasi*)  
**Acuan Dokumen:** `SKPL-BMTZ-K08-2026-v1.1` (ISO/IEC/IEEE 29148:2018), Berita Acara **BMT-KKS-001** (12 November 2026), & Workbook Proyek Kelompok 8 Gasal 2026/2027  

---

## 1. Tujuan Dokumen

Dokumen *Work Breakdown Structure* (WBS) ini memecah seluruh pekerjaan proyek subsistem **Serah Terima dan Setoran Kas Booth** dari fase inisiasi, analisis proses bisnis dan spesifikasi kebutuhan (`FR-01` s.d. `FR-08` pada SRS `SKPL-BMTZ-K08-2026-v1.1`), perancangan sistem, konstruksi/implementasi (Minggu 9–16), hingga verifikasi dan *User Acceptance Testing* (UAT) menjelang gelombang *cutover* ke-3.

### Batas Integrasi Antarsubsistem (SRS Bagian 1.3)
* **Hulu (1):** Kelompok 7 (*Penerimaan Donasi di Booth*) — menyediakan ringkasan penutupan sesi *booth* (`IF-01`).
* **Hulu (2):** Kelompok Kanal Pembayaran Digital dan Settlement (Kelompok 6) — menyediakan baris mutasi setoran tunai rekening bank (`IF-02`).
* **Hilir:** Tidak ada kelompok hilir langsung; subsistem ini merupakan titik akhir rekonsiliasi setoran kas *booth* sebelum pelaporan akuntansi umum (Balaka). *(Catatan: Koordinasi pelaporan tutup periode tetap memperhatikan kebutuhan pemantauan/pernyataan kas booth apabila diperlukan pada modul pelaporan).*

---

## 2. Struktur Hierarkis WBS

```text
1.0 Serah Terima dan Setoran Kas Booth (Kelompok 8 — SKPL-BMTZ-K08-2026-v1.1)
├── 1.1 Inisiasi, Riset Awal, dan Perencanaan Proyek
│   ├── 1.1.1 Penyusunan Piagam Proyek & Stakeholder Register
│   ├── 1.1.2 Wawancara Verbatim PIC, Observasi, Peta Ketergantungan, & Validasi As-Is
│   ├── 1.1.3 Penyusunan WBS, Pembagian Peran (3 Orang), & Project Schedule
│   └── 1.1.4 Penyusunan Risk Register & Studi Kelayakan
├── 1.2 Analisis Proses Bisnis dan Rekayasa Kebutuhan (SRS & RTM)
│   ├── 1.2.1 Pemodelan Proses Bisnis As-Is BPMN 2.0 (T-01 s.d. T-12)
│   ├── 1.2.2 Spesifikasi Kebutuhan Non-Fungsional, Keamanan (OIDC + TOTP + RBAC), & Antarmuka
│   ├── 1.2.3 Spesifikasi Modul 1: Sesi Booth & Serah Terima Berjenjang (FR-01, FR-02, FR-03)
│   ├── 1.2.4 Spesifikasi Modul 2: Setoran Bank & Rekonsiliasi Mutasi (FR-04, FR-05, FR-06)
│   ├── 1.2.5 Spesifikasi Modul 3: Selisih Kas & Audit Trail Permanen (FR-07, FR-08)
│   ├── 1.2.6 Penyusunan & Baseline SRS (SKPL-BMTZ-K08-2026-v1.1), Prioritas MoSCoW, & RTM
│   └── 1.2.7 Evaluasi Kandidat Change Request (CR-01, CR-02) & Fitur Should/Could Have
├── 1.3 Perancangan Sistem, Basis Data, dan Antarmuka
│   ├── 1.3.1 Perancangan Arsitektur (Controller-Service-Repository, SOLID) & Kontrak OpenAPI v1
│   ├── 1.3.2 Perancangan Basis Data Logis & Skema Migrasi Terversi (Flyway)
│   └── 1.3.3 Perancangan Antarmuka Pengguna Web Responsif (IF-03, USA-01, USA-02)
├── 1.4 Konstruksi / Implementasi Sistem (Bobot Ringkas — 3 Anggota)
│   ├── 1.4.1 Penyiapan Proyek, Migrasi DB, Data Sintetis UU PDP, & Keamanan (OIDC, TOTP, RBAC)
│   ├── 1.4.2 Implementasi Modul 1 (FR-01, FR-02, FR-03)
│   ├── 1.4.3 Implementasi Modul 2 (FR-04, FR-05, FR-06)
│   ├── 1.4.4 Implementasi Modul 3 (FR-07, FR-08) & Observabilitas (Health Check, Global Error Handler)
│   └── 1.4.5 Implementasi Fitur Should Have (Ekspor Rekap Berita Acara & Rekonsiliasi PDF/CSV)
└── 1.5 Verifikasi, Pengujian, dan Kesiapan Cutover (Gelombang 3)
    ├── 1.5.1 Pengujian Unit (Service Layer) & Pengujian Integrasi (TC-01 s.d. TC-08)
    ├── 1.5.2 Pengujian Keamanan (RBAC HTTP 403, Zero Hardcoded Secrets) & Kinerja (p95 <= 2,0s)
    └── 1.5.3 User Acceptance Testing (UAT) bersama PIC, Persetujuan Baseline, & Cutover Gelombang 3
```

---

## 3. Rincian Paket Kerja (Task Breakdown)

### 3.1 Fase 1.1 — Inisiasi, Riset Awal, dan Perencanaan Proyek

| Kode WBS | Nama Task | Rincian Pekerjaan | Peran Penanggung Jawab | Keluaran (*Deliverable*) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1.1.1** | Piagam Proyek & *Stakeholder Register* | Merumuskan piagam proyek dan memetakan *stakeholder*: Petugas *Booth*, Koordinator *Booth*, Bagian Keuangan BMTZ, Pimpinan/Auditor Internal, Kelompok 7, Kelompok 6, Tim 3 Sem. 5, serta PIC BMTZ. | Project & Quality Lead | `docs/project-charter.md`, `docs/stakeholder-register.md` | Draf / Terdaftar di Ref. SRS |
| **1.1.2** | Wawancara PIC & Peta Ketergantungan | Melakukan wawancara verbatim dan observasi PIC, mengonfirmasi dugaan *as-is* (`ASM-03`: penggabungan setoran, pencocokan mutasi, prosedur selisih), serta menyusun peta ketergantungan antarkelompok (`ASM-01`, `ASM-02`). | Business Analyst | Catatan Wawancara PIC & Peta Ketergantungan | Draf / Terdaftar di Ref. SRS |
| **1.1.3** | Penyusunan WBS, Peran, & Jadwal Proyek | Mendekomposisi paket kerja sesuai SRS `SKPL-BMTZ-K08-2026-v1.1` untuk tim 3 orang dan menyusun jadwal 16 minggu (termasuk fase konstruksi Minggu 9–16). | Seluruh Tim | `docs/work-breakdown-structure.md`, `docs/project-schedule.md` | Selesai (Selaras SRS v1.1) |
| **1.1.4** | *Risk Register* & Studi Kelayakan | Mengidentifikasi risiko integrasi hulu (keterlambatan API Kel. 7/Kel. 6), risiko data pribadi UU PDP, dan kelayakan teknis bobot ringkas. | Project & Quality Lead | `docs/risk-register.md`, `docs/feasibility-study.md` | Belum Mulai |

### 3.2 Fase 1.2 — Analisis Proses Bisnis dan Rekayasa Kebutuhan

| Kode WBS | Nama Task | Rincian Pekerjaan | Peran Penanggung Jawab | Keluaran (*Deliverable*) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1.2.1** | Pemodelan BPMN 2.0 *As-Is* | Memodelkan alur bisnis menjadi 3 diagram BPMN (`T-01` s.d. `T-12`): serah terima berjenjang & hitung fisik, setoran bank & mutasi, serta penelusuran selisih kas (*append-only*). | Business Analyst | `docs/bpmn/*.bpmn` & Gambar 1–3 SRS | Draf untuk Validasi |
| **1.2.2** | Spesifikasi NFR, Keamanan, & Antarmuka | Menetapkan `IF-01`, `IF-02`, `IF-03`, `USA-01`–`02`, `NFR-01`–`05` (Google OIDC, verifikasi TOTP untuk data pribadi spesifik, RBAC, transaksi ACID, UU PDP / data sintetis). | Business Analyst & System Architect | SRS Bagian 3.1, 3.3, 3.4, 3.6–3.8 | Draf untuk Validasi |
| **1.2.3** | Spesifikasi Modul 1 (`FR-01`–`FR-03`) | Merinci `FR-01` (sinkronisasi sesi *booth* dari Kel. 7), `FR-02` (serah terima Tahap 1 per pecahan + konfirmasi dua pihak), dan `FR-03` (pencocokan nominal fisik vs ringkasan sesi). | Business Analyst | SRS Bagian 3.2 (`FR-01`–`FR-03`) | Draf untuk Validasi |
| **1.2.4** | Spesifikasi Modul 2 (`FR-04`–`FR-06`) | Merinci `FR-04` (serah terima Tahap 2 ke Keuangan + konfirmasi dua pihak), `FR-05` (setoran bank + bukti JPG/PNG/PDF), dan `FR-06` (pencocokan mutasi Kel. 6 + tolak ganda HTTP 422). | Business Analyst | SRS Bagian 3.2 (`FR-04`–`FR-06`) | Draf untuk Validasi |
| **1.2.5** | Spesifikasi Modul 3 (`FR-07`–`FR-08`) | Merinci `FR-07` (selisih kas bertahap `TERBUKA` → `DALAM_PENELUSURAN` → `SELESAI`, larangan hapus, alasan tertulis) dan `FR-08` (*audit trail* permanen *append-only* & ringkasan rekonsiliasi). | Business Analyst | SRS Bagian 3.2 (`FR-07`–`FR-08`) | Draf untuk Validasi |
| **1.2.6** | Penyusunan & *Baseline* SRS + RTM | Menyusun SRS `SKPL-BMTZ-K08-2026-v1.1` (standar ISO/IEC/IEEE 29148:2018), tabel prioritas MoSCoW & *Checklist* Client, serta RTM (`FR-01`–`FR-08` ↔ BPMN ↔ Desain ↔ `TC-01`–`TC-08`). | Business Analyst | `docs/srs.md` (`SKPL-BMTZ-K08-2026-v1.1`), `docs/rtm.md` | Draf untuk Validasi |
| **1.2.7** | Evaluasi *Change Request* (`CR-01`, `CR-02`) | Mengkaji kandidat `CR-01` (penggabungan setoran kolektif lintas *booth*), `CR-02` (notifikasi otomasi n8n), serta kelayakan jadwal `Should/Could Have`. | Business Analyst & Project Lead | SRS Bagian 1.8 & Bagian 5.3 | Menunggu Evaluasi Minggu 5–6 |

### 3.3 Fase 1.3 — Perancangan Sistem, Basis Data, dan Antarmuka

| Kode WBS | Nama Task | Rincian Pekerjaan | Peran Penanggung Jawab | Keluaran (*Deliverable*) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1.3.1** | Arsitektur Sistem & Kontrak OpenAPI v1 | Merancang arsitektur *Controller–Service–Repository* (*Dependency Injection*, SOLID), kontrak API `IF-01` & `IF-02`, serta *endpoint* internal seperti `POST /api/v1/handovers`. | System Architect / Technical Lead | `docs/architecture-design.md`, `docs/integration-spec.md` | Belum Mulai |
| **1.3.2** | Perancangan Basis Data Logis & Migrasi | Merancang tabel `sesi_booth_ringkasan`, `serah_terima_kas`, `rincian_pecahan_kas`, `setoran_bank` (`UNIQUE` `id_mutasi_bank`), `selisih_kas`, `audit_log` (*append-only*), tabel peran RBAC, serta skrip migrasi terversi (Flyway). | System Architect / Technical Lead | `docs/database-design.md` | Belum Mulai |
| **1.3.3** | Perancangan UI Responsif (`IF-03`) | Merancang *wireframe* responsif (lebar viewport `>= 360 px`), alur input pecahan maksimal 3 langkah (`USA-01`), pesan validasi bahasa Indonesia (`USA-02`), dan dashboard audit *read-only*. | System Architect / Technical Lead | `docs/ui-design.md` | Belum Mulai |

### 3.4 Fase 1.4 — Konstruksi / Implementasi Sistem (Minggu 9 – 16)

| Kode WBS | Nama Task | Rincian Pekerjaan | Peran Penanggung Jawab | Keluaran (*Deliverable*) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1.4.1** | Pondasi Proyek, Flyway, & Keamanan (`NFR-03`) | Inisialisasi *codebase*, konfigurasi migrasi Flyway, *seed* data sintetis (UU PDP), Google OpenID Connect (validasi *issuer, audience, signature, expiry*), TOTP, RBAC, dan *zero hardcoded secrets*. | System Architect / Developer | Modul Auth, RBAC, & Skema DB | Belum Mulai |
| **1.4.2** | Implementasi Modul 1 (`FR-01`–`FR-03`) | Mengembangkan `BoothSessionSyncService` (`IF-01`), `HandoverService` Tahap 1 + `RincianPecahanKas` + konfirmasi dua pihak, dan `CashMatchingService` (deteksi status `SESUAI`/`SELISIH`). | Developer / Tim Konstruksi | Fitur `FR-01`, `FR-02`, `FR-03` | Belum Mulai |
| **1.4.3** | Implementasi Modul 2 (`FR-04`–`FR-06`) | Mengembangkan `HandoverService` Tahap 2, `DepositService` + unggah bukti setor (JPG/PNG/PDF), dan `ReconciliationService` (`IF-02` + tolak pencocokan ganda HTTP 422). | Developer / Tim Konstruksi | Fitur `FR-04`, `FR-05`, `FR-06` | Belum Mulai |
| **1.4.4** | Implementasi Modul 3 (`FR-07`–`FR-08`) & NFR | Mengembangkan `DiscrepancyService` (tanpa hapus, status bertahap, alasan tertulis), `AuditLog` *append-only* (timestamp ISO 8601 WIB), ringkasan rekonsiliasi, *health check*, dan *global error handler*. | Developer / Tim Konstruksi | Fitur `FR-07`, `FR-08`, & `NFR-05` | Belum Mulai |
| **1.4.5** | Fitur *Should Have* (Ekspor PDF/CSV) | Mengembangkan fitur ekspor rekap berita acara serah terima & rekonsiliasi ke PDF/CSV apabila seluruh butir *Must Have* (`FR-01`–`FR-08`) sudah lulus uji. | Developer / Tim Konstruksi | Fitur Ekspor PDF/CSV | Opsional / Pasca *Must Have* |

### 3.5 Fase 1.5 — Verifikasi, Pengujian, dan Kesiapan *Cutover*

| Kode WBS | Nama Task | Rincian Pekerjaan | Peran Penanggung Jawab | Keluaran (*Deliverable*) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1.5.1** | Pengujian Unit & Integrasi (`TC-01`–`TC-08`) | Menyusun dan mengeksekusi *unit test* pada *service layer* (dengan *line & branch coverage* terukur) serta *integration test* menggunakan *mock server* `IF-01`/`IF-02` untuk seluruh skenario `TC-01` s.d. `TC-08`. | Project & Quality Lead | `docs/test-plan.md` & Laporan Hasil Uji | Belum Mulai |
| **1.5.2** | Pengujian Keamanan, Kinerja, & UU PDP | Menguji penolakan akses lintas peran (HTTP 403), *rollback* transaksi ACID 100%, waktu respons `p95 <= 2,0 detik` (50 pengguna bersamaan), pemindaian *hardcoded secrets*, dan kepatuhan data sintetis. | Project & Quality Lead | Laporan Uji Keamanan & Kinerja | Belum Mulai |
| **1.5.3** | UAT PIC & Kesiapan *Cutover* Gelombang 3 | Melakukan *User Acceptance Testing* (UAT) bersama PIC Baitulmal Tazkia, penandatanganan Lembar Persetujuan *Baseline* SRS, validasi lintas kelompok (Kel. 7, Kel. 6, Tim 3 Sem. 5), dan kesiapan *cutover* gelombang ke-3. | Seluruh Tim | Berita Acara UAT & Persetujuan *Baseline* | Belum Mulai |

---

## 4. Matriks Keterlacakan Lingkup FR, NFR, dan WBS

| ID SRS / FR | Ringkasan Kebutuhan | Kategori MoSCoW & Kesulitan | Kode WBS Terkait | ID Uji |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01** | Sinkronisasi ringkasan penutupan sesi *booth* dari Kel. 7 (`IF-01`) | *Must Have* · Hard (4) | `1.2.3`, `1.3.1`, `1.4.2`, `1.5.1` | `TC-01` |
| **FR-02** | Serah terima kas Tahap 1 (Petugas *Booth* → Koordinator) per pecahan & konfirmasi 2 pihak | *Must Have* · Medium (3) | `1.2.3`, `1.3.2`, `1.4.2`, `1.5.1` | `TC-02` |
| **FR-03** | Pencocokan nominal uang tunai fisik dengan ringkasan sesi *booth* | *Must Have* · Medium (3) | `1.2.3`, `1.4.2`, `1.5.1` | `TC-03` |
| **FR-04** | Serah terima kas Tahap 2 (Koordinator → Bagian Keuangan) per pecahan & konfirmasi 2 pihak | *Must Have* · Medium (3) | `1.2.4`, `1.3.2`, `1.4.3`, `1.5.1` | `TC-04` |
| **FR-05** | Pencatatan setoran tunai ke rekening bank beserta bukti setor (JPG/PNG/PDF) | *Must Have* · Easy (2) | `1.2.4`, `1.3.2`, `1.4.3`, `1.5.1` | `TC-05` |
| **FR-06** | Pencocokan setoran bank dengan mutasi rekening Kel. 6 (`IF-02`) & tolak ganda HTTP 422 | *Must Have* · Hard (4) | `1.2.4`, `1.3.1`, `1.4.3`, `1.5.1` | `TC-06` |
| **FR-07** | Pencatatan, penelusuran bertahap, & penyelesaian selisih kas tanpa hapus | *Must Have* · Hard (4) | `1.2.5`, `1.3.2`, `1.4.4`, `1.5.1` | `TC-07` |
| **FR-08** | Jejak audit (*audit trail*) permanen *append-only* & ringkasan rekonsiliasi | *Must Have* · Hard (4) | `1.2.5`, `1.3.2`, `1.4.4`, `1.5.1` | `TC-08` |
| **NFR-01 – NFR-05 & USA-01 – USA-02** | Kinerja `p95 <= 2,0s`, kapasitas, Google OIDC + TOTP + RBAC, ACID, SOLID, UI >= 360px | *Must Have* | `1.2.2`, `1.3.1`, `1.3.3`, `1.4.1`, `1.4.4`, `1.5.2` | `TC-02`, `TC-04`, `TC-07`, `TC-08` |
| **Should / Could / Won't Have** | Ekspor PDF/CSV (*Should*), Pengingat n8n (`CR-02`, *Could*), Setoran Kolektif (`CR-01`, *Won't*) | *Should / Could / Won't* | `1.2.7`, `1.4.5` | — |

---

## 5. Catatan Alur Kerja Repositori

Sesuai panduan pada [CONTRIBUTING.md](../CONTRIBUTING.md), seluruh dokumentasi berformat `.md` disimpan di folder `docs/` dan dikerjakan pada *branch* terpisah sesuai peran (`docs/<peran>-<nama-tugas-atau-dokumen>`) sebelum digabungkan melalui *Pull Request* ke *branch* `main`.
