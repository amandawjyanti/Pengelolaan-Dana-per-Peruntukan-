# DOKUMEN REKAYASA KEBUTUHAN PERANGKAT LUNAK

## SOFTWARE REQUIREMENTS SPECIFICATION (SRS)

### SUBSISTEM SERAH TERIMA DAN SETORAN KAS BOOTH — BAITULMAL TAZKIA (BMTZ)

| IDENTITAS DOKUMEN | KETERANGAN |
| :--- | :--- |
| **Nomor dokumen** | SKPL-BMTZ-K08-2026-v1.0 |
| **Versi** | 1.0 - Draf revisi (8 Functional Requirements) untuk validasi baseline |
| **Tanggal penyusunan** | 3 Desember 2026 |
| **Standar acuan** | ISO/IEC/IEEE 29148:2018 (Subklausul 8.5.2 & Klausul 9.6) |
| **Modul / Subsistem** | Modul K6 Penerimaan Donasi Luring — Serah Terima dan Setoran Kas Booth |
| **Tim pengembang** | Kelompok 8 (Anggota 3 orang — Bobot Lingkup Ringkas) |
| **Kelompok pasangan** | Kelompok 7 — Penerimaan Donasi di Booth |
| **Tim pendamping** | Tim 3 Keuangan dan Kepatuhan (MISI.501, MISI.504, MISI.506) |
| **Program studi** | Sistem Informasi, STMIK Tazkia |

> **Catatan Konvensi & Baseline:** Kata **“harus/wajib”** menyatakan persyaratan wajib (*mandatory*); **“sebaiknya”** menyatakan rekomendasi (*recommended*); dan **“boleh”** menyatakan pilihan (*optional*). Dokumen ini disusun mengikuti kerangka wajib `docs/srs.md` pada Workbook Proyek Kelompok 8 agar lolos pemeriksaan otomatis Tingkat B dan siap ditinjau pada *walkthrough* bersama PIC Baitulmal Tazkia menuju *sign-off baseline*.

---

## 1. Introduction

### 1.1 Purpose

Dokumen *Software Requirements Specification* (SRS) ini mendefinisikan secara lengkap, terukur, dan dapat diuji seluruh kebutuhan fungsional (`FR-01` s.d. `FR-08`) maupun nonfungsional (`NFR-01` s.d. `NFR-05`) untuk **Subsistem Serah Terima dan Setoran Kas Booth** pada **Baitulmal Tazkia (BMTZ)**.

Dokumen ini ditujukan sebagai kontrak acuan (*baseline*) bagi:
1. **PIC Operasional Donasi Luring & Bagian Keuangan Baitulmal Tazkia** sebagai dasar validasi proses bisnis saat ini (*as-is*) dan persetujuan penerimaan sistem (*User Acceptance Test*).
2. **Tim Pengembang Kelompok 8** dalam merancang arsitektur berlapis (*controller-service-repository*), basis data relasional, antarmuka pengguna responsif, serta pengujian otomatis pada fase konstruksi.
3. **Kelompok Hulu Terkait** (Kelompok 7 — *Penerimaan Donasi di Booth* dan Kelompok *Kanal Pembayaran Digital dan Settlement*) serta **Tim Pendamping Semester 5** untuk menyepakati batas lingkup dan kontrak antarmuka API.
4. **Dosen Pengampu Mata Kuliah Terintegrasi** (`MISI.302`, `MISI.303`, `MISI.304`, `MISI.305`) sebagai dasar penilaian keterlacakan (*traceability*) sesuai kepatuhan CMMI Tingkat 3.

### 1.2 Scope

Subsistem **Serah Terima dan Setoran Kas Booth** merupakan bagian dari **Modul K6 Penerimaan Donasi Luring** (berita acara konfirmasi kebutuhan sistem `BMT-KKS-001` tanggal 12 November 2026). Subsistem ini mendigitalkan proses *as-is* perpindahan uang tunai dari titik penghimpunan di booth hingga masuk ke rekening bank Baitulmal Tazkia, tanpa mengubah urutan tugas maupun pemegang wewenang pada proses *as-is*.

**Task Proses As-Is yang Didukung Aplikasi (Dalam Lingkup):**
1. Sinkronisasi dan penerimaan data ringkasan penutupan sesi booth dari subsistem hulu *Penerimaan Donasi di Booth* (Kelompok 7).
2. Pencatatan serah terima uang tunai tahap 1 dari **Petugas Booth** kepada **Koordinator Booth** beserta rincian pecahan uang dan konfirmasi dua pihak.
3. Pencocokan nominal uang tunai fisik hasil hitung ulang dengan ringkasan penutupan sesi booth.
4. Pencatatan serah terima uang tunai tahap 2 dari **Koordinator Booth** kepada **Bagian Keuangan** beserta rincian pecahan uang dan konfirmasi dua pihak.
5. Pencatatan penyetoran uang tunai ke rekening bank beserta unggahan/referensi bukti setor.
6. Pencocokan bukti setoran bank dengan baris mutasi rekening yang diterima dari subsistem hulu *Kanal Pembayaran Digital dan Settlement* (termasuk pencegahan pencocokan ganda).
7. Pencatatan, penelusuran bertahap, dan penyelesaian selisih kas yang muncul pada tahap mana pun tanpa menghapus catatan selisih.
8. Pencatatan jejak audit (*audit trail*) permanen dan penyajian riwayat rekonsiliasi kas.

**Task yang Tetap Manual / Di Luar Lingkup Aplikasi (Out of Scope):**
1. Penghitungan fisik lembar uang kertas dan koin secara manual oleh petugas/koordinator/staf keuangan di lokasi.
2. Pengangkutan fisik uang tunai menuju bank atau brankas penyimpanan.
3. Pencatatan transaksi donasi per donatur dan penutupan sesi kasir booth (dikerjakan oleh **Kelompok 7 — Penerimaan Donasi di Booth**).
4. Pengunduhan/impor file mutasi rekening bank dan pencocokan pembayaran digital (dikerjakan oleh **Kelompok Kanal Pembayaran Digital dan Settlement**).
5. Pencatatan jurnal akuntansi buku besar (dikerjakan oleh sistem **Balaka**).

### 1.3 Product perspective

Subsistem ini dibangun sebagai aplikasi web mandiri lengkap dengan basis data relasional dan *deployment* sendiri, serta berinteraksi dengan subsistem hulu melalui kontrak API terstandar:

```text
+-----------------------------------+      +------------------------------------------+
| Kelompok 7 (Hulu)                 |      | Kelompok Hulu                            |
| Penerimaan Donasi di Booth        |      | Kanal Pembayaran Digital & Settlement    |
+-----------------+-----------------+      +--------------------+---------------------+
                  |                                             |
                  | GET Ringkasan Penutupan Sesi                | GET Baris Mutasi Rekening
                  | & Identitas Petugas (IF-01)                 | (Setoran Tunai) (IF-02)
                  v                                             v
+-------------------------------------------------------------------------------------+
|                   SUBSISTEM SERAH TERIMA DAN SETORAN KAS BOOTH                      |
|                                   (KELOMPOK 8)                                      |
|                                                                                     |
|  [FR-01 Sinkron Sesi] -> [FR-02 Serah Terima 1] -> [FR-03 Cocok Fisik vs Sesi]     |
|                                                           |                         |
|  [FR-06 Cocok Mutasi] <- [FR-05 Setoran Bank]   <- [FR-04 Serah Terima 2]           |
|             |                                             |                         |
|             +----------------------+----------------------+                         |
|                                    v                                                |
|             [FR-07 Selisih Kas (Tanpa Hapus)] & [FR-08 Audit Trail Permanen]        |
+-------------------------------------------------------------------------------------+
                                              |
                                              v
                              (Tidak memiliki kelompok hilir)
```

**Model Proses As-Is & Batas Sistem:**
* Merujuk pada model proses *as-is* dalam format BPMN 2.0 XML (`docs/bpmn/as-is-setoran-kas.bpmn`) yang disusun pada Minggu 2–3.
* **Dugaan Kondisi As-Is yang Dikonfirmasi pada Elisitasi (Subbab 3.1 Workbook):**
  * *Dugaan 1:* Belum ada pencocokan sistematis antara jumlah uang tunai yang diterima petugas booth dan jumlah yang disetorkan ke rekening bank.
  * *Dugaan 2:* Setoran tunai booth masuk sebagai satu baris mutasi per booth (perlu dikonfirmasi apakah beberapa booth pernah digabung dalam satu penyetoran).
  * *Dugaan 3:* Serah terima saat ini didokumentasikan menggunakan tanda tangan basah di atas kertas berita acara manual.
* Subsistem ini **tidak memiliki kelompok hilir**, sehingga penjadwalan rilis (*cutover*) Kelompok 8 ditempatkan pada **Gelombang 3 (Minggu 16)** setelah seluruh kelompok hulunya beroperasi.

### 1.4 Product functions

Secara ringkas, subsistem ini menyediakan delapan fungsi kebutuhan utama (yang dipetakan pada *Use Case Diagram* `docs/uml/use-case-k08.puml`):
1. **Sinkronisasi Ringkasan Penutupan Sesi Booth (`FR-01`):** Mengambil dan menyimpan referensi penutupan sesi booth dari kelompok hulu Kelompok 7.
2. **Serah Terima Kas Tahap 1 — Petugas Booth ke Koordinator (`FR-02`):** Mencatat penyerahan uang tunai per pecahan dari petugas booth ke koordinator dengan konfirmasi dua pihak.
3. **Pencocokan Kas Fisik dengan Ringkasan Sesi Booth (`FR-03`):** Membandingkan nominal fisik hasil hitung pecahan terhadap nominal tercatat penutupan sesi booth untuk mendeteksi kecocokan atau selisih awal.
4. **Serah Terima Kas Tahap 2 — Koordinator ke Bagian Keuangan (`FR-04`):** Mencatat penyerahan uang tunai per pecahan dari koordinator ke bagian keuangan dengan konfirmasi dua pihak.
5. **Pencatatan Setoran Tunai ke Rekening Bank (`FR-05`):** Mencatat transaksi penyetoran kas ke rekening bank BMTZ beserta lampiran bukti setor.
6. **Pencocokan Setoran Bank dengan Mutasi Rekening (`FR-06`):** Memadankan bukti setoran bank dengan baris mutasi rekening dari kelompok Settlement serta mencegah klaim ganda atas satu mutasi.
7. **Pengelolaan & Penyelesaian Selisih Kas (`FR-07`):** Mencatat tiket selisih pada tahap mana pun, melarang penghapusan catatan selisih, dan memproses penyelesaian bertahap hingga tuntas.
8. **Audit Trail Permanen & Riwayat Rekonsiliasi (`FR-08`):** Menyimpan log historis imutabel (*append-only*) dan menyajikan laporan ringkasan status rekonsiliasi.

### 1.5 User characteristics

Karakteristik pengguna disusun berdasarkan *lane* pada model BPMN proses *as-is* dan *Stakeholder Register* (domain: Operasional Donasi Luring):

| Peran Pengguna | Deskripsi & Tanggung Jawab | Lingkungan Kerja & Tingkat Keahlian |
| :--- | :--- | :--- |
| **Petugas Booth** | Staf/relawan yang menghimpun donasi tunai di lokasi booth acara, menghitung uang fisik saat penutupan sesi, dan menyerahkan kas kepada Koordinator Booth (`FR-02`). | Bekerja secara *mobile* di lapangan/lokasi acara menggunakan ponsel pintar; membutuhkan layar isian pecahan uang yang ringkas dan cepat. |
| **Koordinator Booth** | Penanggung jawab lapangan yang menerima serah terima tunai dari Petugas Booth (`FR-02`), mencocokkan fisik dengan ringkasan sesi (`FR-03`), dan menyerahkan kas ke Bagian Keuangan (`FR-04`). | Bekerja di lapangan maupun kantor sekretariat menggunakan ponsel/tablet/laptop; terbiasa menggunakan *spreadsheet* dan pesan singkat. |
| **Bagian Keuangan** | Staf keuangan BMTZ yang menerima uang tunai dari Koordinator Booth (`FR-04`), menyetorkannya ke rekening bank beserta bukti setor (`FR-05`), mencocokkan mutasi rekening (`FR-06`), dan menyelesaikan selisih (`FR-07`). | Bekerja di kantor Baitulmal Tazkia (Sentul, Bogor) menggunakan komputer desktop/laptop; teliti terhadap pembukuan dan rekonsiliasi kas. |
| **Manajemen / Auditor Internal** | Pimpinan operasional dan pemeriksa kepatuhan yang memantau rekapitulasi setoran kas, rasio selisih kas, dan jejak audit serah terima (`FR-08`, akses baca / *read-only*). | Bekerja di kantor menggunakan laptop; membutuhkan ringkasan status yang transparan dan dapat ditelusuri. |

### 1.6 Limitations

1. **Pelindungan Data Pribadi (UU No. 27 Tahun 2022):** Seluruh pengembangan dan pengujian pada fase sebelum penandatanganan Perjanjian Pemrosesan Data (antara Baitulmal Tazkia dan STMIK Tazkia) serta Perjanjian Kerahasiaan per mahasiswa **wajib menggunakan 100% data sintetis**.
2. **Keamanan Kredensial:** Kredensial *production*, *client secret* OAuth, dan *signing key* **dilarang keras** ditulis di dalam kode sumber atau disimpan di dalam *repository* Git.
3. **Isolasi Basis Data Antarsubsistem:** Subsistem Kelompok 8 **dilarang** mengakses tabel basis data milik kelompok lain secara langsung dan tidak boleh memiliki *foreign key* lintas subsistem; seluruh pertukaran data wajib melalui kontrak API.
4. **Larangan Penghapusan Data Selisih:** Catatan selisih kas (`FR-07`) dan catatan *audit trail* (`FR-08`) tidak boleh dihapus atau ditimpa melalui fitur aplikasi apa pun.
5. **Lingkup Ringkas (3 Anggota):** Sesuai pembagian beban workbook, fungsi sistem difokuskan pada siklus inti serah terima, setoran bank, pencocokan mutasi, dan penyelesaian selisih tanpa membangun modul jurnal akuntansi atau *payment gateway*.

### 1.7 Assumptions and dependencies

**Asumsi Proyek:**
1. Ringkasan penutupan sesi booth dari Kelompok 7 sudah memuat identitas sesi, identitas booth, petugas penanggung jawab, waktu tutup sesi, dan total nominal tunai tercatat.
2. Baris mutasi rekening yang dikirim oleh kelompok *Kanal Pembayaran Digital dan Settlement* sudah difilter atau ditandai untuk transaksi setoran tunai beserta tanggal nilai dan nominalnya.
3. Perangkat petugas dan koordinator di lapangan memiliki akses koneksi internet untuk melakukan konfirmasi serah terima secara digital.

**Ketergantungan Antarkelompok & Rencana Mitigasi:**

| Pihak Terkait | Arah | Data / Layanan yang Dibutuhkan | Mitigasi Jika Terjadi Keterlambatan |
| :--- | :--- | :--- | :--- |
| **Kelompok 7 — Penerimaan Donasi di Booth** | Hulu | Ringkasan penutupan sesi booth beserta total tunai tercatat dan identitas petugas (`IF-01`). | Menggunakan data contoh JSON sesuai kontrak API v1.1 dan *mock server* hingga Kelompok 7 *go-live* pada Gelombang 1/2. |
| **Kelompok Kanal Pembayaran Digital dan Settlement** | Hulu | Daftar baris mutasi rekening bank berupa setoran tunai (`IF-02`). | Menggunakan dataset simulasi mutasi rekening terstandar sesuai kontrak API hingga kelompok hulu beroperasi. |
| **Tim 3 Keuangan dan Kepatuhan (Semester 5)** | Pendamping | Peninjauan kontrak API (`RC-1`), audit keamanan & *observability* (`RC-4`), serta evaluasi arsitektur (`RC-5`). | Pekerjaan konstruksi tetap berjalan sesuai jadwal proyek apabila jadwal peninjauan tertunda. |

### 1.8 Apportioning of requirements

Prioritas kebutuhan ditetapkan menggunakan metode **MoSCoW** (*Must have, Should have, Could have, Won't have*) yang disesuaikan dengan kapasitas konstruksi tim beranggotakan 3 orang pada Minggu 9–16:

| ID Kebutuhan | Nama Fitur | Prioritas MoSCoW | Keterangan / Alokasi |
| :--- | :--- | :--- | :--- |
| **FR-01** | Sinkronisasi ringkasan penutupan sesi booth dari kelompok hulu | **Must have** | Lingkup inti rilis v0.9 & UAT wajib |
| **FR-02** | Pencatatan serah terima kas tahap 1 (Petugas Booth $\rightarrow$ Koordinator) | **Must have** | Lingkup inti rilis v0.9 & UAT wajib |
| **FR-03** | Pencocokan uang tunai fisik dengan ringkasan sesi booth | **Must have** | Lingkup inti rilis v0.9 & UAT wajib |
| **FR-04** | Pencatatan serah terima kas tahap 2 (Koordinator $\rightarrow$ Bagian Keuangan) | **Must have** | Lingkup inti rilis v0.9 & UAT wajib |
| **FR-05** | Pencatatan setoran tunai ke rekening bank & unggah bukti setor | **Must have** | Lingkup inti rilis v0.9 & UAT wajib |
| **FR-06** | Pencocokan setoran bank dengan baris mutasi rekening | **Must have** | Lingkup inti rilis v0.9 & UAT wajib |
| **FR-07** | Pencatatan, penelusuran bertahap & penyelesaian selisih kas | **Must have** | Lingkup inti rilis v0.9 & UAT wajib |
| **FR-08** | *Audit trail* permanen & riwayat rekonsiliasi | **Must have** | Lingkup inti rilis v0.9 & UAT wajib |
| **CR-01** | Integrasi otomatis pembacaan OCR bukti transfer/setor bank | **Won't have** | Dicatat sebagai kandidat *change request* / *roadmap* jangka menengah |
| **CR-02** | Notifikasi pengingat otomatis via WhatsApp Gateway jika setoran tertunda $> 24$ jam | **Could have** | Dievaluasi sebagai alur kerja n8n pada Minggu 6; di luar inti aplikasi jika kapasitas penuh |

---

## 2. References

1. **Workbook Proyek:** Endy Muhardin, *Workbook Proyek: Serah Terima dan Setoran Kas Booth — Kelompok 8 Baitulmal Tazkia Modul K6 Penerimaan Donasi Luring*, Program Studi Sistem Informasi, STMIK Tazkia, Gasal 2026/2027.
2. **Standar Rekayasa Kebutuhan:** ISO/IEC/IEEE 29148:2018, *Systems and software engineering — Life cycle processes — Requirements engineering* (Subklausul 8.5.2 dan Klausul 9.6).
3. **Regulasi Nasional:** Undang-Undang Republik Indonesia Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP).
4. **Berita Acara Klien:** Berita Acara Konfirmasi Kebutuhan Sistem Baitulmal Tazkia Nomor `BMT-KKS-001` tanggal 12 November 2026.
5. **Artefak Internal Kelompok 8 (di dalam Repository):**
   * Piagam Proyek dan *Stakeholder Register* (`docs/stakeholder-register.md`)
   * Catatan Wawancara Verbatim & Daftar Periksa Observasi PIC (`docs/elisitasi/wawancara-pic-k6.md`)
   * Analisis Kondisi As-Is & Diagram Fishbone (`docs/analisis-as-is.md`)
   * Model Proses As-Is BPMN 2.0 (`docs/bpmn/as-is-setoran-kas.bpmn`)
   * Peta Ketergantungan Antarkelompok (`docs/peta-ketergantungan.md`)

---

## 3. Specific requirements

### 3.1 External interfaces

#### A. Antarmuka Pengguna (User Interfaces — `UI-01` s.d. `UI-05`)

1. **`UI-01` Layar Daftar Sesi Booth & Serah Terima Tahap 1:** Antarmuka web responsif (lebar layar $\ge 360\text{ px}$ tanpa gulir horizontal) untuk memilih sesi penutupan booth dari Kelompok 7 dan menginput rincian pecahan uang (`Rp100.000`, `Rp50.000`, `Rp20.000`, `Rp10.000`, `Rp5.000`, `Rp2.000`, `Rp1.000`, serta uang logam `Rp1.000`, `Rp500`, `Rp200`, `Rp100`) saat penyerahan dari Petugas Booth ke Koordinator Booth.
2. **`UI-02` Layar Konfirmasi & Pencocokan Kas Koordinator:** Menampilkan perbandingan langsung antara nominal tercatat sesi booth dengan hasil hitung fisik per pecahan, beserta tombol konfirmasi penerimaan dua pihak.
3. **`UI-03` Layar Serah Terima Tahap 2 (Koordinator ke Keuangan):** Formulir penyerahan kas dari Koordinator Booth ke Bagian Keuangan per pecahan uang beserta konfirmasi penerimaan oleh staf Bagian Keuangan.
4. **`UI-04` Layar Setoran Bank & Rekonsiliasi Mutasi:** Antarmuka dua panel bagi Bagian Keuangan untuk menginput data setoran bank (beserta unggah bukti setor JPG/PNG/PDF maksimal $5\text{ MB}$) dan memadankannya dengan daftar baris mutasi rekening yang tersedia.
5. **`UI-05` Layar Penelusuran Selisih & Audit Trail:** Menampilkan daftar tiket selisih kas beserta status penelusuran bertahap, log riwayat perubahan status (*timeline* imutabel), dan rekapitulasi rekonsiliasi.

#### B. Antarmuka Antarsistem (System Interfaces — `IF-01` & `IF-02`)

| ID Antarmuka | Pemilik Data | Arah & Protokol | Data yang Dipertukarkan | Perkiraan Volume | Batas Waktu Respons |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`IF-01`** | Kelompok 7 (*Penerimaan Donasi di Booth*) | Hulu $\rightarrow$ Kelompok 8 (`REST API / JSON over HTTPS`) | `id_sesi`, `kode_booth`, `nama_acara`, `id_petugas`, `nama_petugas`, `waktu_tutup_sesi`, `total_tunai_tercatat` | $\pm 10 - 50$ sesi per hari acara (puncak akhir pekan/Ramadan) | $\le 2$ detik per permintaan |
| **`IF-02`** | Kelompok *Kanal Pembayaran Digital dan Settlement* | Hulu $\rightarrow$ Kelompok 8 (`REST API / JSON over HTTPS`) | `id_mutasi`, `nomor_rekening`, `tanggal_mutasi`, `nominal_kredit`, `keterangan_bank`, `status_terpakai` | $\pm 5 - 30$ baris mutasi setoran per hari | $\le 2$ detik per permintaan |

---

### 3.2 Functions

#### `FR-01` — Sinkronisasi Ringkasan Penutupan Sesi Booth dari Kelompok Hulu
* **User Story:** *Sebagai Koordinator Booth dan Petugas Booth, saya ingin sistem menarik dan menyimpan ringkasan penutupan sesi booth dari subsistem Penerimaan Donasi di Booth (Kelompok 7), sehingga saya memiliki angka acuan resmi untuk mencocokkan uang tunai fisik.*
* **Prioritas:** Must have | **Rujukan BPMN:** `TASK-01`
* **Acceptance Criteria (Given-When-Then):**
  1. **Given** Kelompok 7 telah menutup sesi booth dengan `id_sesi = SESI-BTH01-01` dan `total_tunai_tercatat = Rp 2.500.000`, **When** sistem atau pengguna menyinkronkan data sesi dari endpoint `IF-01`, **Then** ringkasan sesi tersimpan di tabel lokal `sesi_booth_ringkasan` dengan status awal `MENUNGGU_SERAH_TERIMA`.
  2. **Given** ringkasan sesi dengan `id_sesi = SESI-BTH01-01` sudah tersimpan di basis data Kelompok 8, **When** dilakukan permintaan sinkronisasi ulang atas `id_sesi` yang sama, **Then** sistem menolak pembuatan duplikat (`HTTP 422` / idempoten) dan menjaga integritas data sesi yang sudah ada.

#### `FR-02` — Pencatatan Serah Terima Kas Tahap 1 (Petugas Booth $\rightarrow$ Koordinator) Per Pecahan & Konfirmasi Dua Pihak
* **User Story:** *Sebagai Petugas Booth dan Koordinator Booth, saya ingin perpindahan uang tunai dari petugas booth ke koordinator dicatat per pecahan uang dan wajib dikonfirmasi kedua pihak, sehingga tidak ada catatan sepihak yang dianggap sah.*
* **Prioritas:** Must have | **Rujukan BPMN:** `TASK-02`, `TASK-03`
* **Acceptance Criteria (Given-When-Then):**
  1. **Given** Petugas Booth memilih sesi yang sudah ditutup dan menginput rincian pecahan uang fisik senilai `Rp 2.500.000`, **When** Petugas Booth mengirimkan formulir serah terima tahap `BOOTH_KE_KOORDINATOR`, **Then** sistem menyimpan catatan serah terima dan rincian pecahannya dengan status `MENUNGGU_KONFIRMASI_PENERIMA` (belum berstatus `SELESAI`).
  2. **Given** transaksi serah terima tahap 1 berstatus `MENUNGGU_KONFIRMASI_PENERIMA`, **When** Koordinator Booth memverifikasi fisik uang per pecahan dan menekan konfirmasi terima, **Then** status serah terima berubah menjadi `SELESAI`, waktu konfirmasi kedua pihak tercatat, dan tanggung jawab kas berpindah ke Koordinator Booth.
  3. **Given** pengguna yang sedang masuk adalah Petugas Booth yang membuat pengajuan serah terima tersebut, **When** pengguna tersebut mencoba mengonfirmasi penerimaan atas transaksinya sendiri, **Then** sistem menolak permintaan tersebut (`HTTP 403`).

#### `FR-03` — Pencocokan Uang Tunai Fisik dengan Ringkasan Sesi Booth
* **User Story:** *Sebagai Koordinator Booth, saya ingin sistem membandingkan total uang tunai fisik hasil hitung pecahan dengan nominal ringkasan penutupan sesi booth, sehingga setiap selisih langsung terdeteksi sejak titik awal.*
* **Prioritas:** Must have | **Rujukan BPMN:** `TASK-04`, `GW-01`
* **Acceptance Criteria (Given-When-Then):**
  1. **Given** ringkasan sesi booth tercatat `Rp 2.500.000`, **When** hasil konfirmasi serah terima tahap 1 memiliki total fisik pecahan `Rp 2.500.000`, **Then** sistem menandai hasil pencocokan sesi sebagai `COCOK` dengan `nominal_selisih = Rp 0`.
  2. **Given** ringkasan sesi booth tercatat `Rp 2.500.000`, **When** hasil hitung fisik pecahan yang dikonfirmasi berjumlah `Rp 2.450.000`, **Then** sistem menandai pencocokan sebagai `SELISIH` dengan `nominal_selisih = -Rp 50.000` dan otomatis membuka tiket selisih pada tahap `PENCOCOKAN_SESI` (`FR-07`).

#### `FR-04` — Pencatatan Serah Terima Kas Tahap 2 (Koordinator $\rightarrow$ Bagian Keuangan) Per Pecahan & Konfirmasi Dua Pihak
* **User Story:** *Sebagai Koordinator Booth dan Bagian Keuangan, saya ingin penyerahan kas dari koordinator ke bagian keuangan dicatat per pecahan uang dan dikonfirmasi dua pihak, sehingga rantai custody uang tunai terlacak utuh hingga pusat.*
* **Prioritas:** Must have | **Rujukan BPMN:** `TASK-05`, `TASK-06`
* **Acceptance Criteria (Given-When-Then):**
  1. **Given** Koordinator Booth memegang kas dari satu atau lebih serah terima tahap 1 yang telah `SELESAI`, **When** Koordinator membuat pengajuan serah terima tahap `KOORDINATOR_KE_KEUANGAN` beserta rincian pecahan uang, **Then** sistem menyimpan transaksi dengan status `MENUNGGU_KONFIRMASI_PENERIMA`.
  2. **Given** Bagian Keuangan menghitung ulang fisik uang dan mengonfirmasi penerimaan dengan jumlah yang sesuai, **When** konfirmasi disimpan, **Then** status berubah menjadi `SELESAI` dan kas siap disetorkan ke rekening bank.
  3. **Given** Bagian Keuangan menemukan perbedaan jumlah fisik saat menerima kas dari Koordinator Booth, **When** Bagian Keuangan mengonfirmasi penerimaan dengan mencatat nominal aktual yang diterima, **Then** sistem menetapkan status `SELESAI_DENGAN_SELISIH` dan otomatis membuka tiket selisih pada tahap `KOORDINATOR_KE_KEUANGAN` (`FR-07`).

#### `FR-05` — Pencatatan Setoran Tunai ke Rekening Bank Beserta Bukti Setor
* **User Story:** *Sebagai Bagian Keuangan, saya ingin mencatat penyetoran uang tunai ke rekening bank BMTZ beserta lampiran bukti setornya, sehingga setiap kas yang keluar dari brankas keuangan menuju bank terdokumentasi resmi.*
* **Prioritas:** Must have | **Rujukan BPMN:** `TASK-07`
* **Acceptance Criteria (Given-When-Then):**
  1. **Given** Bagian Keuangan memiliki saldo kas terkonfirmasi dari serah terima tahap 2, **When** Bagian Keuangan mengisi formulir setoran bank (tanggal setor, bank/rekening tujuan, nominal setor, referensi serah terima terkait, dan mengunggah file bukti setor berformat JPG/PNG/PDF maksimal $5\text{ MB}$), **Then** sistem menyimpan transaksi setoran dengan kode unik dan status `MENUNGGU_REKONSILIASI`.
  2. **Given** Bagian Keuangan mengunggah berkas bukti setor dengan ukuran $> 5\text{ MB}$ atau format di luar JPG/PNG/PDF, **When** formulir dikirimkan, **Then** sistem menolak unggahan (`HTTP 422` / `HTTP 413`) dengan pesan kesalahan berbahasa Indonesia yang jelas.

#### `FR-06` — Pencocokan Setoran Bank dengan Baris Mutasi Rekening (Pencegahan Pencocokan Ganda)
* **User Story:** *Sebagai Bagian Keuangan, saya ingin mencocokkan catatan setoran bank dengan baris mutasi rekening dari subsistem Settlement tanpa risiko satu mutasi diklaim dua kali, sehingga validitas dana masuk di rekening bank terjamin.*
* **Prioritas:** Must have | **Rujukan BPMN:** `TASK-08`, `GW-02`
* **Acceptance Criteria (Given-When-Then):**
  1. **Given** terdapat setoran bank berstatus `MENUNGGU_REKONSILIASI` senilai `Rp 4.950.000` dan baris mutasi kredit dari `IF-02` (`id_mutasi = MUT-2026-019`) senilai `Rp 4.950.000` yang belum terpakai, **When** Bagian Keuangan memadankan keduanya, **Then** status setoran berubah menjadi `TERECONCILIASI` dan `MUT-2026-019` dikunci sebagai sudah terpakai.
  2. **Given** baris mutasi `MUT-2026-019` sudah terhubung ke suatu bukti setor (`UNIQUE`), **When** Bagian Keuangan mencoba memadankan `MUT-2026-019` ke bukti setor lain, **Then** sistem menolak permintaan tersebut (`HTTP 422`) dan menampilkan kode setoran yang telah menggunakan mutasi tersebut.
  3. **Given** Bagian Keuangan memadankan setoran bank senilai `Rp 4.950.000` dengan baris mutasi bernominal `Rp 4.900.000`, **When** pencocokan dikonfirmasi, **Then** sistem menetapkan status `SELISIH_SETORAN` dan otomatis membuka tiket selisih pada tahap `SETORAN_KE_BANK` (`FR-07`).

#### `FR-07` — Pencatatan, Penelusuran Bertahap & Penyelesaian Selisih Kas (Tanpa Hapus Catatan)
* **User Story:** *Sebagai Bagian Keuangan dan Koordinator Booth, saya ingin setiap selisih kas dicatat permanen, ditelusuri statusnya secara bertahap hingga selesai, dan tidak dapat dihapus, sehingga penyebab selisih selalu terinvestigasi tuntas.*
* **Prioritas:** Must have | **Rujukan BPMN:** `TASK-09`, `TASK-10`, `TASK-11`
* **Acceptance Criteria (Given-When-Then):**
  1. **Given** terdeteksi selisih kas pada tahap pencocokan sesi (`FR-03`), serah terima (`FR-02`/`FR-04`), atau pencocokan mutasi (`FR-06`), **When** tiket selisih terbentuk, **Then** sistem menyimpan kode tiket, tahap kejadian, nominal selisih (kurang/lebih), pihak terkait, dan status awal `TERBUKA`.
  2. **Given** tiket selisih berstatus `TERBUKA`, **When** Bagian Keuangan mencatat hasil investigasi, **Then** status tiket dapat diperbarui menjadi `DALAM_PENELUSURAN` dan selanjutnya menjadi `SELESAI` hanya apabila kolom dasar penyelesaian tertulis diisi (minimal $10$ karakter).
  3. **Given** tiket selisih berada pada status apa pun, **When** pengguna atau permintaan API mencoba menghapus (`DELETE`) entitas selisih tersebut, **Then** sistem menolak penghapusan (`HTTP 405` / `HTTP 403`) sesuai aturan workbook bahwa selisih tidak boleh dihapus.

#### `FR-08` — Jejak Audit (*Audit Trail*) Permanen & Riwayat Rekonsiliasi
* **User Story:** *Sebagai Bagian Keuangan dan Auditor Internal, saya ingin setiap perubahan status serah terima, setoran bank, dan penyelesaian selisih tercatat dalam log audit yang tidak dapat diubah maupun dihapus serta dapat dilihat ringkasannya.*
* **Prioritas:** Must have | **Rujukan BPMN:** `TASK-12`
* **Acceptance Criteria (Given-When-Then):**
  1. **Given** terjadi pembuatan atau perubahan status pada serah terima (`FR-02`, `FR-04`), pencocokan setoran (`FR-06`), atau selisih kas (`FR-07`), **When** transaksi basis data berhasil di-*commit*, **Then** sistem otomatis menyisipkan entri baru ke tabel `log_audit` yang memuat tipe entitas, ID entitas, status lama, status baru, alasan/catatan, ID aktor, dan stempel waktu ISO 8601 (`+07:00`).
  2. **Given** entri pada tabel `log_audit` telah tersimpan, **When** dilakukan percobaan pengubahan (`UPDATE`) atau penghapusan (`DELETE`) melalui aplikasi, **Then** sistem menolak tindakan tersebut sehingga sifat *append-only* terjaga.
  3. **Given** Bagian Keuangan atau Auditor membuka halaman ringkasan rekonsiliasi dan memilih rentang tanggal acara, **When** filter diterapkan, **Then** sistem menampilkan total kas sesi booth, total kas terserah-terimakan tahap 1 & 2, total setoran terekonciliasi, dan daftar selisih terbuka/selesai.

---

### 3.3 Usability requirements

1. **Kemudahan Input Pecahan Uang (`NFR-U01`):** Formulir pencatatan serah terima tahap 1 dan tahap 2 (`FR-02`, `FR-04`) harus menyediakan daftar pecahan mata uang rupiah terstruktur dengan perhitungan subtotal otomatis sehingga pengguna dapat menyelesaikan pencatatan satu transaksi serah terima dalam waktu $\le 2$ menit dan maksimal $4$ langkah interaksi.
2. **Responsivitas Perangkat Lapangan (`NFR-U02`):** Seluruh layar yang digunakan Petugas Booth dan Koordinator Booth (`UI-01`, `UI-02`, `UI-03`) harus terbaca dengan jelas pada layar ponsel dengan lebar minimal $360\text{ px}$ tanpa memerlukan pengguliran horizontal (*horizontal scrolling*).
3. **Pesan Kesalahan Informatif (`NFR-U03`):** Setiap kegagalan validasi masukan atau pelanggaran aturan bisnis (seperti pencocokan mutasi ganda atau konfirmasi sepihak) harus menampilkan pesan kesalahan berbahasa Indonesia yang menjelaskan penyebab dan cara memperbaikinya, tanpa menampilkan *stack trace* teknis.

### 3.4 Performance requirements

1. **Waktu Respons Transaksi & API (`NFR-P01`):** Seluruh operasi simpan transaksi serah terima, hitung pecahan, pencocokan mutasi, dan pemanggilan antarmuka API (`IF-01`, `IF-02`) harus merespons dalam waktu $\le 2$ detik pada beban normal hingga $20$ pengguna aktif bersamaan.
2. **Kapasitas Data & Unggahan (`NFR-P02`):** Sistem harus mendukung penyimpanan minimal $10.000$ catatan transaksi serah terima dan mengizinkan unggahan berkas bukti setor bank (JPG, PNG, atau PDF) dengan ukuran maksimal $5\text{ MB}$ per berkas.

### 3.5 Logical database requirements

Struktur basis data relasional dirancang secara mandiri tanpa *foreign key* yang merujuk tabel milik subsistem lain:

1. **`sesi_booth_ringkasan`:** Menyimpan salinan referensi penutupan sesi dari Kelompok 7 (`id_sesi_kas`, `id_sesi_hulu`, `kode_booth`, `id_petugas`, `nominal_tercatat`, `nominal_fisik`, `nominal_selisih`, `status_pencocokan`, `waktu_tutup_sesi`).
2. **`serah_terima_kas`:** Menyimpan catatan perpindahan kas berjenjang (`id_serah_terima`, `nomor_ba`, `tahap` \[`BOOTH_KE_KOORDINATOR` | `KOORDINATOR_KE_KEUANGAN`\], `id_penyerah`, `id_penerima`, `nominal_diserahkan`, `nominal_diterima`, `status`, `waktu_serah`, `waktu_konfirmasi`).
3. **`detail_pecahan_kas`:** Menyimpan rincian jumlah lembar/keping per pecahan rupiah untuk setiap pencatatan hitung fisik dan serah terima (`id_detail`, `referensi_tipe`, `referensi_id`, `nominal_pecahan`, `jumlah_satuan`, `subtotal`).
4. **`setoran_bank`:** Menyimpan data penyetoran tunai ke bank (`id_setoran`, `kode_setoran`, `tanggal_setor`, `rekening_tujuan`, `nominal_setor`, `path_bukti_setor`, `id_mutasi_hulu` \[`UNIQUE`\], `status_rekonsiliasi`, `id_staf_keuangan`).
5. **`selisih_kas`:** Menyimpan catatan selisih yang tidak dapat dihapus (`id_selisih`, `kode_selisih`, `tahap_kejadian`, `referensi_id`, `nominal_selisih`, `pihak_terkait`, `status_penyelesaian` \[`TERBUKA` | `DALAM_PENELUSURAN` | `SELESAI`\], `dasar_penyelesaian`, `diselesaikan_oleh`, `waktu_selesai`).
6. **`log_audit`:** Tabel *append-only* untuk seluruh perubahan status (`id_audit`, `entitas_tipe`, `entitas_id`, `status_sebelum`, `status_sesudah`, `catatan`, `id_aktor`, `waktu_ubah`).

**Masa Simpan Data & Privasi:** Data transaksi keuangan dan jejak audit disimpan selama minimal $5$ tahun sesuai ketentuan akuntabilitas lembaga pengelola zakat. Atribut identitas petugas (`nama`, `email`, `pengenal_akun_google`) diklasifikasikan sebagai data pribadi yang dilindungi sesuai UU No. 27 Tahun 2022.

### 3.6 Design constraints

1. **Arsitektur Berlapis (*Layered Architecture*):** Aplikasi wajib memisahkan lapisan *Controller*, *Service* (tempat seluruh aturan bisnis dan batas transaksi database berada), dan *Repository* (akses data melalui ORM tanpa *raw SQL* yang mengekspos skema).
2. **Integrasi Kontrak API:** Seluruh komunikasi dengan Kelompok 7 dan Kelompok *Kanal Pembayaran Digital dan Settlement* wajib mengikuti spesifikasi dokumen OpenAPI yang diterbitkan pada Minggu 5 dan diperbarui pada versi `1.1` sebelum Minggu 9.
3. **Konfigurasi Eksternal:** Seluruh parameter koneksi basis data, URL layanan hulu, dan kredensial autentikasi wajib dimuat melalui variabel lingkungan (*environment variables*) di luar *repository* kode.

### 3.7 Standards compliance

1. **Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP):** Penerapan pembatasan akses berbasis peran (*least privilege*), penggunaan data sintetis selama belum ada Perjanjian Pemrosesan Data tertulis, serta perlindungan data identitas pengguna.
2. **Tata Kelola Pengelolaan Zakat & Akuntabilitas Keuangan Baitulmal Tazkia:** Transparansi perpindahan dana umat melalui prinsip konfirmasi dua pihak (*dual-control*) dan larangan penghapusan catatan selisih kas.
3. **Standar Dokumen & Proses:** Kepatuhan struktur SRS terhadap ISO/IEC/IEEE 29148:2018 dan tata kelola pengembangan perangkat lunak CMMI Tingkat 3 (*Defined*).

### 3.8 Software system attributes

1. **Keamanan & Otorisasi (`NFR-S01`):** Autentikasi pengguna menggunakan akun Google melalui **OpenID Connect (*Authorization Code Flow*)** dengan validasi *ID token* di sisi server (*issuer, audience, signature, expiration*). Otorisasi berbasis peran (*RBAC*) diperiksa secara terpusat di sisi server pada setiap *endpoint* API (diukur melalui pengujian penetrasi peran rendah memanggil *endpoint* peran tinggi menghasilkan `HTTP 403`).
2. **Keandalan & Integritas Transaksi (`NFR-R01`):** Setiap operasi penyimpanan yang mengubah lebih dari satu tabel (misalnya konfirmasi serah terima yang memicu pembuatan tiket selisih dan penulisan `log_audit`) wajib dijalankan dalam satu transaksi atomik (ACID) sehingga seluruh perubahan dibatalkan apabila salah satu langkah gagal.
3. **Ketersediaan (`NFR-A01`):** Layanan menyediakan *endpoint* pemeriksaan kesehatan (`/actuator/health` atau `/api/v1/health`) yang merespons `HTTP 200` selama jam operasional acara penghimpunan donasi BMTZ.
4. **Kemudahan Pemeliharaan (`NFR-M01`):** Kode sumber mengikuti prinsip SOLID, bebas dari duplikasi fungsi berulang, memiliki penanganan pengecualian terpusat (*global error handler*), serta dilengkapi *unit test* pada *service layer* dan *integration test* pada seluruh *endpoint* kategori *Must have*.

### 3.9 Supporting information

Artefak pendukung yang dirujuk dalam dokumen ini (disimpan terpisah dan bebas dari data pribadi asli):
* Contoh formulir Berita Acara Serah Terima Kas Booth *as-is* (`docs/lampiran/contoh-ba-serah-terima.pdf`).
* Contoh struktur JSON ringkasan penutupan sesi booth dari Kelompok 7 (`docs/api/sample-sesi-booth.json`).
* Contoh struktur JSON baris mutasi rekening dari Kelompok *Kanal Pembayaran Digital dan Settlement* (`docs/api/sample-mutasi-setoran.json`).

---

## 4. Verification

Verifikasi pemenuhan setiap kebutuhan pada SRS ini dilakukan melalui empat metode sesuai matriks berikut:

| Metode Verifikasi | Deskripsi Pelaksanaan | Tahap Pengujian |
| :--- | :--- | :--- |
| **Inspeksi (*Inspection*)** | Pemeriksaan kode sumber, pemindaian *secret* otomatis pada *pipeline* CI/CD, pemeriksaan skema basis data, serta verifikasi konsistensi diagram UML dengan kode. | Pemeriksaan Tingkat B & RC-4 (Minggu 13) |
| **Analisis (*Analysis*)** | Pengukuran waktu respons transaksi/API dan peninjauan cakupan pengujian (*line coverage* & *branch coverage*) pada *service layer*. | Minggu 12 & Minggu 13 |
| **Pengujian Otomatis (*Test*)** | Eksekusi *unit test* terisolasi (*mock repository*) dan *integration test* otomatis menggunakan skenario *Given-When-Then* untuk seluruh kebutuhan *Must have* (`FR-01` s.d. `FR-08`). | Minggu 12 & Minggu 13 |
| **Demonstrasi (*Demonstration*)** | Pengujian penerimaan pengguna (*User Acceptance Test* / UAT) langsung bersama PIC Baitulmal Tazkia pada lingkungan *staging/production* menggunakan data sintetis. | Minggu 13–14 (UAT) & Minggu 16 (UAS) |

---

## 5. Appendices

### 5.1 Daftar Istilah Domain, Akronim, dan Singkatan

* **Booth:** Gerai atau meja penerimaan donasi luring milik Baitulmal Tazkia yang dibuka pada lokasi atau acara tertentu.
* **Serah Terima Berjenjang:** Perpindahan tanggung jawab fisik uang tunai secara bertahap dari Petugas Booth ke Koordinator Booth (`FR-02`), lalu dari Koordinator Booth ke Bagian Keuangan (`FR-04`).
* **Pecahan Uang:** Satuan nominal mata uang rupiah (lembar uang kertas maupun keping uang logam) yang dihitung secara terpisah untuk memudahkan verifikasi ulang.
* **Mutasi Rekening:** Catatan transaksi kredit/debet pada rekening bank BMTZ yang disediakan oleh subsistem *Kanal Pembayaran Digital dan Settlement*.
* **Selisih Kas:** Perbedaan nominal antara uang tunai fisik yang dihitung dengan nominal yang tercatat pada ringkasan sesi booth, serah terima sebelumnya, atau mutasi rekening bank.
* **BMTZ:** Baitulmal Tazkia.
* **PIC:** *Person in Charge* (penanggung jawab bidang di Baitulmal Tazkia).
* **RBAC:** *Role-Based Access Control* (kendali akses berbasis peran).
* **RTM:** *Requirements Traceability Matrix* (matriks ketertelusuran kebutuhan).
* **UAT:** *User Acceptance Test* (pengujian penerimaan oleh pengguna).

### 5.2 Requirements Traceability Matrix (RTM)

| ID Kebutuhan | Prioritas | ID Elemen BPMN (As-Is) | Rancangan Kelas / Layanan | Kasus Uji (UAT / Integration) | Metode Verifikasi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-01** | Must | `TASK-01` | `SesiBoothRingkasan`, `SesiSinkronService` | `TC-01` (Sinkronisasi sesi & tolak duplikat `id_sesi`) | Test & Inspection |
| **FR-02** | Must | `TASK-02`, `TASK-03` | `SerahTerimaKas`, `SerahTerimaTahap1Service` | `TC-02` (Serah terima Booth $\rightarrow$ Koordinator & konfirmasi 2 pihak) | Test & Demonstration |
| **FR-03** | Must | `TASK-04`, `GW-01` | `PencocokanSesiService`, `DetailPecahanKas` | `TC-03` (Hitung fisik cocok vs selisih terhadap sesi) | Test & Demonstration |
| **FR-04** | Must | `TASK-05`, `TASK-06` | `SerahTerimaTahap2Service`, `DetailPecahanKas` | `TC-04` (Serah terima Koordinator $\rightarrow$ Keuangan & konfirmasi 2 pihak) | Test & Demonstration |
| **FR-05** | Must | `TASK-07` | `SetoranBank`, `SetoranBankService` | `TC-05` (Input setoran bank & validasi bukti setor $\le 5\text{ MB}$) | Test & Demonstration |
| **FR-06** | Must | `TASK-08`, `GW-02` | `RekonsiliasiMutasiService` | `TC-06` (Padankan mutasi & tolak klaim mutasi ganda HTTP 422) | Test & Demonstration |
| **FR-07** | Must | `TASK-09`, `TASK-10`, `TASK-11` | `SelisihKas`, `SelisihKasService` | `TC-07` (Update status selisih bertahap & tolak DELETE) | Test & Inspection |
| **FR-08** | Must | `TASK-12` | `LogAudit`, `AuditTrailService` | `TC-08` (Log *append-only* & ringkasan rekonsiliasi) | Test & Inspection |
| **NFR-S01** | Must | `LANE-ALL` | `SecurityConfig`, `OAuth2Validator` | `TC-09` (Tolak akses peran tidak berwenang HTTP 403) | Test & Inspection |
| **NFR-P01** | Must | `IF-01`, `IF-02` | `ApiClientHulu`, `RekonsiliasiController` | `TC-10` (Uji waktu respons $\le 2$ detik) | Analysis & Test |

### 5.3 Daftar Kandidat Change Request (Di Luar Baseline v1.0)

Sesuai aturan workbook bahwa perubahan proses atau fitur tambahan di luar lingkup inti dicatat sebagai kandidat *change request* untuk dievaluasi pada Minggu 5–6:
1. **`CR-01` — Ekstraksi Otomatis Nominal Bukti Setor Bank (OCR):** Pembacaan otomatis nominal dan tanggal dari foto struk ATM/teller bank untuk mempercepat pengisian formulir setoran.
2. **`CR-02` — Pengingat Otomatis Keterlambatan Setoran (Workflow n8n):** Pengiriman pengingat melalui alur kerja n8n apabila kas hasil serah terima koordinator belum disetorkan ke rekening bank melewati batas waktu yang ditetapkan BMTZ.