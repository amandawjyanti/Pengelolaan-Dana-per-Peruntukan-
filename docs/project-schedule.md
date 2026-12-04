# Project Schedule (Jadwal Proyek)
## Proyek: Serah Terima dan Setoran Kas Booth (Kelompok 8 — Baitulmal Tazkia)

**Modul:** K6 — Penerimaan Donasi Luring  
**Subsistem:** Serah Terima dan Setoran Kas Booth  
**Pasangan Kelompok:** Kelompok 7 (*Penerimaan Donasi di Booth*)  
**Gelombang *Cutover / Go-Live*:** Gelombang 3  
**Bobot Tim:** Bobot ringkas (3 orang)  
**Tim Pendamping (Semester 5):** Tim 3 — Keuangan dan Kepatuhan (*Observability dan Operasi*)  
**Acuan:** SRS `SKPL-BMTZ-K08-2026-v1.1` & [work-breakdown-structure.md](work-breakdown-structure.md)  

---

## 1. Tujuan & Asumsi Penjadwalan

Dokumen *Project Schedule* ini menyelaraskan jadwal seluruh paket kerja pada [work-breakdown-structure.md](work-breakdown-structure.md) dengan linimasa **Workbook Proyek Kelompok 8** dan **SRS `SKPL-BMTZ-K08-2026-v1.1`** (Semester Gasal 2026/2027, MISI.302–305):

1. **Minggu 1 – 8 (Analisis, *Baseline* SRS, & Perancangan)**:
   * Minggu 1: *Stakeholder Register*.
   * Minggu 2: Wawancara verbatim & observasi PIC, konfirmasi dugaan *as-is* (`ASM-03`), serta peta ketergantungan antarkelompok.
   * Minggu 4: *Baseline* SRS awal (`ASM-03`).
   * Minggu 5: Kelompok 7 menerbitkan kontrak API `IF-01` (`ASM-01`) dan evaluasi kandidat *Change Request* (`CR-01`, `CR-02`).
   * Minggu 6: Evaluasi fitur *Could Have* / strategi otomasi *to-be* (MISI.305).
   * Minggu 7 – 8: Pemutakhiran SRS v1.1 (`FR-01` s.d. `FR-08`), perancangan basis data Flyway, arsitektur SOLID, dan *mock server* integrasi.
2. **Minggu 9 – 16 (Konstruksi, Pengujian, UAT, & Kesiapan *Cutover* Gelombang 3)**:
   * Sesuai Bagian 1.8 SRS, fase konstruksi oleh tim berbobot ringkas (3 orang) dilaksanakan pada **Minggu 9 hingga Minggu 16**, mendahulukan seluruh kebutuhan *Must Have* (`FR-01`–`FR-08`, `NFR-01`–`NFR-05`) sebelum fitur *Should Have*.
3. **Pengembangan dengan Data Sintetis**:
   * Seluruh pengembangan dan pengujian hingga Minggu 16 menggunakan data sintetis hingga perjanjian pemrosesan data (BMTZ–STMIK Tazkia) dan NDA mahasiswa ditandatangani (UU No. 27/2022).

---

## 2. Tonggak Penting (*Milestones*)

| Kode | Tonggak (*Milestone*) | Target Waktu | Kriteria Penyelesaian |
| :--- | :--- | :--- | :--- |
| **M1** | **Inisiasi & Wawancara PIC Selesai** | Akhir Minggu 2 | *Stakeholder Register* (M1), catatan wawancara verbatim PIC, peta ketergantungan, dan konfirmasi dugaan *as-is* selesai. |
| **M2** | **Baseline SRS Awal & Pemodelan BPMN** | Akhir Minggu 4 | Model BPMN 2.0 *As-Is* (`T-01`–`T-12`) dan draf *baseline* SRS awal disusun sebelum masuk validasi kontrak API (`ASM-03`). |
| **M3** | **Kontrak API Hulu & Evaluasi CR** | Minggu 5 – 6 | Kontrak API `IF-01` dari Kelompok 7 diterima (`ASM-01`), evaluasi `CR-01`/`CR-02` (M5) dan opsi otomasi n8n (M6) diputuskan. |
| **M4** | **Pemutakhiran SRS v1.1 & Desain Siap Konstruksi** | Akhir Minggu 8 | `SKPL-BMTZ-K08-2026-v1.1` (`FR-01`–`FR-08`, RTM, `TC-01`–`TC-08`), desain DB Flyway, arsitektur, dan UI mockup siap dibangun. |
| **M5** | **Konstruksi Inti (*Must Have*) Selesai** | Akhir Minggu 13 | Seluruh fitur `FR-01` s.d. `FR-08`, Google OIDC + TOTP + RBAC, dan transaksi ACID selesai diimplementasikan dan lulus `TC-01`–`TC-08`. |
| **M6** | **UAT Lulus & Siap *Cutover* Gelombang 3** | Minggu 15 – 16 | Uji keamanan & kinerja (`p95 <= 2,0s`) lulus, UAT bersama PIC BMTZ selesai, Lembar Persetujuan ditandatangani, dan sistem siap *cutover* gelombang ke-3. |

---

## 3. Jadwal Aktivitas Proyek (Berbasis WBS & SRS v1.1)

### 3.1 Fase 1.1 — Inisiasi, Riset Awal, dan Perencanaan (Minggu 1 – 3)

| Kode WBS | Nama Task | Durasi | Jadwal | Dependensi | Peran Penanggung Jawab | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1.1.1** | Piagam Proyek & *Stakeholder Register* | 1 minggu | Minggu 1 | - | Project & Quality Lead | Draf / Terdaftar di Ref. SRS |
| **1.1.2** | Wawancara PIC, Peta Ketergantungan, & Validasi *As-Is* | 1 minggu | Minggu 2 | 1.1.1 | Business Analyst | Draf / Terdaftar di Ref. SRS |
| **1.1.3** | Penyusunan WBS, Pembagian Peran, & Jadwal | 1 minggu | Minggu 2 – 3 | 1.1.1 | Seluruh Tim | Selesai (Selaras SRS v1.1) |
| **1.1.4** | *Risk Register* & Studi Kelayakan | 1 minggu | Minggu 3 | 1.1.2 | Project & Quality Lead | Belum Mulai |

### 3.2 Fase 1.2 — Analisis Proses Bisnis & Rekayasa Kebutuhan (Minggu 3 – 8)

| Kode WBS | Nama Task | Durasi | Jadwal | Dependensi | Peran Penanggung Jawab | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1.2.1** | Pemodelan BPMN 2.0 *As-Is* (`T-01`–`T-12`) | 1 minggu | Minggu 3 | 1.1.2 | Business Analyst | Draf untuk Validasi |
| **1.2.2** | Spesifikasi NFR, Keamanan (OIDC + TOTP), & Antarmuka | 1 minggu | Minggu 3 – 4 | 1.2.1 | Business Analyst & System Architect | Draf untuk Validasi |
| **1.2.3** | Spesifikasi Modul 1 (`FR-01`, `FR-02`, `FR-03`) | 1 minggu | Minggu 3 – 4 | 1.2.1 | Business Analyst | Draf untuk Validasi |
| **1.2.4** | Spesifikasi Modul 2 (`FR-04`, `FR-05`, `FR-06`) | 1 minggu | Minggu 3 – 4 | 1.2.1 | Business Analyst | Draf untuk Validasi |
| **1.2.5** | Spesifikasi Modul 3 (`FR-07`, `FR-08`) | 1 minggu | Minggu 4 | 1.2.3, 1.2.4 | Business Analyst | Draf untuk Validasi |
| **1.2.6** | Penyusunan *Baseline* SRS (`SKPL-BMTZ-K08-2026-v1.1`) & RTM | 2 fase | Minggu 4 (v0.1/1.0) & Minggu 7–8 (v1.1) | 1.2.2 – 1.2.5 | Business Analyst | Draf untuk Validasi (v1.1) |
| **1.2.7** | Evaluasi *Change Request* (`CR-01`, `CR-02`) & *Could Have* | 2 minggu | Minggu 5 – 6 | 1.2.6 (M4), `ASM-01` | Business Analyst & Project Lead | Menunggu Evaluasi |

### 3.3 Fase 1.3 — Perancangan Sistem, Basis Data, dan Antarmuka (Minggu 5 – 8)

| Kode WBS | Nama Task | Durasi | Jadwal | Dependensi | Peran Penanggung Jawab | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1.3.1** | Arsitektur Sistem & Kontrak OpenAPI v1 (`IF-01`, `IF-02`) | 2 minggu | Minggu 5 – 7 | 1.2.2, `ASM-01` | System Architect / Technical Lead | Belum Mulai |
| **1.3.2** | Perancangan Basis Data Logis & Skrip Flyway | 2 minggu | Minggu 6 – 7 | 1.2.3 – 1.2.5 | System Architect / Technical Lead | Belum Mulai |
| **1.3.3** | Perancangan UI Web Responsif (`IF-03`, `USA-01`–`02`) | 2 minggu | Minggu 7 – 8 | 1.2.6, 1.3.2 | System Architect / Technical Lead | Belum Mulai |

### 3.4 Fase 1.4 — Konstruksi / Implementasi Sistem (Minggu 9 – 14)

| Kode WBS | Nama Task | Durasi | Jadwal | Dependensi | Peran Penanggung Jawab | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1.4.1** | Setup Proyek, Flyway, Data Sintetis, & Auth (OIDC + TOTP + RBAC) | 2 minggu | Minggu 9 – 10 | 1.3.1, 1.3.2 | System Architect / Developer | Belum Mulai |
| **1.4.2** | Implementasi Modul 1 (`FR-01`, `FR-02`, `FR-03`) | 2 minggu | Minggu 10 – 11 | 1.4.1 | Developer / Tim Konstruksi | Belum Mulai |
| **1.4.3** | Implementasi Modul 2 (`FR-04`, `FR-05`, `FR-06`) | 2 minggu | Minggu 11 – 12 | 1.4.1, 1.4.2 | Developer / Tim Konstruksi | Belum Mulai |
| **1.4.4** | Implementasi Modul 3 (`FR-07`, `FR-08`) & `NFR-05` | 2 minggu | Minggu 12 – 13 | 1.4.2, 1.4.3 | Developer / Tim Konstruksi | Belum Mulai |
| **1.4.5** | Fitur *Should Have* (Ekspor Berita Acara & Rekonsiliasi PDF/CSV) | 1 minggu | Minggu 14 | 1.4.4 | Developer / Tim Konstruksi | Opsional / Pasca *Must Have* |

### 3.5 Fase 1.5 — Verifikasi, Pengujian, dan Kesiapan *Cutover* (Minggu 12 – 16)

| Kode WBS | Nama Task | Durasi | Jadwal | Dependensi | Peran Penanggung Jawab | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1.5.1** | Pengujian Unit & Integrasi (`TC-01` s.d. `TC-08` + Mock API) | 2 minggu | Minggu 12 – 13 | 1.4.2 – 1.4.4 | Project & Quality Lead | Belum Mulai |
| **1.5.2** | Pengujian Keamanan (RBAC 403, Secrets) & Kinerja (`p95 <= 2,0s`) | 1 minggu | Minggu 14 | 1.4.4, 1.5.1 | Project & Quality Lead | Belum Mulai |
| **1.5.3** | UAT bersama PIC BMTZ, Pengesahan *Baseline*, & *Cutover* Gelombang 3 | 2 minggu | Minggu 15 – 16 | 1.5.1, 1.5.2 | Seluruh Tim | Belum Mulai |

---

## 4. Linimasa Visual (Gantt Chart)

```text
Kode  | Nama Task (Ringkas)                     | M01 M02 M03 M04 M05 M06 M07 M08 M09 M10 M11 M12 M13 M14 M15 M16
------+-----------------------------------------+----------------------------------------------------------------
1.1.1 | Piagam & Stakeholder Register           |  ■   .   .   .   .   .   .   .   .   .   .   .   .   .   .   .
1.1.2 | Wawancara PIC & Peta Ketergantungan     |  .   ■   .   .   .   .   .   .   .   .   .   .   .   .   .   .
1.1.3 | WBS, Peran (3 Orang), & Schedule        |  .   ■   ■   .   .   .   .   .   .   .   .   .   .   .   .   .
1.1.4 | Risk Register & Studi Kelayakan         |  .   .   ■   .   .   .   .   .   .   .   .   .   .   .   .   .
1.2.1 | Pemodelan BPMN 2.0 As-Is (T-01..T-12)   |  .   .   ■   .   .   .   .   .   .   .   .   .   .   .   .   .
1.2.2 | Spesifikasi NFR, Keamanan, & Antarmuka  |  .   .   ■   ■   .   .   .   .   .   .   .   .   .   .   .   .
1.2.3 | Spesifikasi Modul 1 (FR-01..FR-03)      |  .   .   ■   ■   .   .   .   .   .   .   .   .   .   .   .   .
1.2.4 | Spesifikasi Modul 2 (FR-04..FR-06)      |  .   .   ■   ■   .   .   .   .   .   .   .   .   .   .   .   .
1.2.5 | Spesifikasi Modul 3 (FR-07..FR-08)      |  .   .   .   ■   .   .   .   .   .   .   .   .   .   .   .   .
1.2.6 | Baseline SRS (v0.1 -> v1.1) & RTM       |  .   .   .   ■   .   .   ■   ■   .   .   .   .   .   .   .   .
1.2.7 | Evaluasi CR-01, CR-02 & Could Have      |  .   .   .   .   ■   ■   .   .   .   .   .   .   .   .   .   .
1.3.1 | Arsitektur & Kontrak OpenAPI (IF-01/02) |  .   .   .   .   ■   ■   ■   .   .   .   .   .   .   .   .   .
1.3.2 | Desain Basis Data Logis & Flyway        |  .   .   .   .   .   ■   ■   .   .   .   .   .   .   .   .
1.3.3 | Desain UI Responsif (IF-03, USA-01/02)  |  .   .   .   .   .   .   ■   ■   .   .   .   .   .   .   .
1.4.1 | Setup, Flyway, Data Sintetis, OIDC+TOTP |  .   .   .   .   .   .   .   .   ■   ■   .   .   .   .   .   .
1.4.2 | Konstruksi Modul 1 (FR-01..FR-03)       |  .   .   .   .   .   .   .   .   .   ■   ■   .   .   .   .   .
1.4.3 | Konstruksi Modul 2 (FR-04..FR-06)       |  .   .   .   .   .   .   .   .   .   .   ■   ■   .   .   .   .
1.4.4 | Konstruksi Modul 3 (FR-07..FR-08) & NFR |  .   .   .   .   .   .   .   .   .   .   .   ■   ■   .   .   .
1.4.5 | Fitur Should Have (Ekspor PDF/CSV)      |  .   .   .   .   .   .   .   .   .   .   .   .   .   ■   .   .
1.5.1 | Unit & Integration Test (TC-01..TC-08)  |  .   .   .   .   .   .   .   .   .   .   .   ■   ■   .   .   .
1.5.2 | Uji Keamanan (RBAC 403) & Kinerja (p95) |  .   .   .   .   .   .   .   .   .   .   .   .   .   ■   .   .
1.5.3 | UAT PIC, Pengesahan, & Cutover Gel. 3   |  .   .   .   .   .   .   .   .   .   .   .   .   .   .   ■   ■
```

---

## 5. Jalur Kritis & Titik Sinkronisasi Wajib

### Jalur Kritis (*Critical Path*)
`1.1.1` → `1.1.2` → `1.2.1` → `1.2.3 / 1.2.4` → `1.2.5` → `1.2.6` → `1.3.2` → `1.4.1` → `1.4.2` → `1.4.3` → `1.4.4` → `1.5.1` → `1.5.2` → `1.5.3`

### Titik Sinkronisasi & Mitigasi Ketergantungan
1. **Minggu 2 (`ASM-03`)**: Konfirmasi dugaan *as-is* bersama PIC BMTZ (pencocokan setoran, penggabungan setoran antar-*booth*, dan prosedur selisih kas) sebelum *baseline* SRS Minggu 4.
2. **Minggu 5 (`ASM-01`, `CR-01`)**: Menerima kontrak API `IF-01` (ringkasan penutupan sesi *booth*) dari Kelompok 7; bila belum tersedia, gunakan data contoh terstruktur sesuai peta ketergantungan Minggu 2.
3. **Minggu 6 (`ASM-02`, `CR-02`)**: Memastikan kesiapan skema `IF-02` (baris mutasi setoran tunai) dari Kelompok Kanal Pembayaran Digital dan Settlement serta evaluasi opsi otomasi n8n; gunakan *mock server* hingga gelombang *cutover* ke-3.
4. **Minggu 15–16 (Gelombang *Cutover* ke-3)**: Pelaksanaan UAT menggunakan data sintetis (atau data riil setelah perjanjian pemrosesan data dan NDA ditandatangani), pengesahan Lembar Persetujuan *Baseline* SRS oleh Tim Kelompok 8, Dosen Pengampu, dan PIC Baitulmal Tazkia.

---

## 6. Pemantauan & Pembaruan Jadwal

* Status setiap *task* diperbarui berkala melalui *Pull Request* pada *branch* kerja masing-masing peran sesuai panduan [CONTRIBUTING.md](../CONTRIBUTING.md).
* Pergeseran jadwal terkait kesiapan API hulu (Kelompok 7 dan Kelompok 6) dikomunikasikan kepada **Tim 3 — Keuangan dan Kepatuhan** (Semester 5).
