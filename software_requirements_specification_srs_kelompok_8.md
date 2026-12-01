# DOKUMEN REKAYASA KEBUTUHAN PERANGKAT LUNAK
## SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
### SUBSISTEM PENDATAAN DAN VERIFIKASI PENERIMA MANFAAT (MUSTAHIK) — BAITULMAL TAZKIA (BMTZ)

| IDENTITAS DOKUMEN | KETERANGAN |
| :--- | :--- |
| **Nomor dokumen** | SKPL-BMTZ-K08-2026-v1.0 |
| **Versi** | 1.0 - Draf untuk validasi baseline |
| **Tanggal penyusunan** | 1 Desember 2026 |
| **Standar acuan** | ISO/IEC/IEEE 29148:2018 - Requirements Engineering |
| **Tim pengembang** | Kelompok 8 - Pendataan dan Verifikasi Penerima Manfaat |
| **Program studi** | Sistem Informasi, STMIK Tazkia |

> *Dokumen kerja akademik. Mengacu pada standar rekayasa kebutuhan ISO/IEC/IEEE 29148:2018 untuk proyek pengembangan sistem terintegrasi Baitulmal Tazkia (BMTZ); bukan sertifikat kepatuhan atau sertifikasi produk.*

---

## KENDALI DOKUMEN

| Atribut | Nilai |
| :--- | :--- |
| **Judul** | SRS Subsistem Pendataan dan Verifikasi Penerima Manfaat (Mustahik) - BMTZ |
| **Pemilik dokumen** | Kelompok 8 - Pendataan dan Verifikasi Penerima Manfaat |
| **Pengelola versi** | Business Analyst & Technical Writer Kelompok 8; nama penanggung jawab final perlu dikonfirmasi |
| **Klasifikasi** | Dokumen proyek akademik; distribusi sesuai kebutuhan ekosistem proyek BMTZ |
| **Status persetujuan** | Draf; belum disahkan sebagai baseline |
| **Dokumen sumber** | Hasil elisitasi, wawancara PIC BMTZ, dan spesifikasi kebutuhan Kelompok 8 |

### Riwayat Perubahan

| Versi | Tanggal | Ringkasan Perubahan | Status |
| :--- | :--- | :--- | :--- |
| 0.1 | 20 November 2026 | Sumber awal SRS/SKPL Kelompok 8 - Pendataan dan Verifikasi Penerima Manfaat. | Sumber awal |
| 1.0 | 1 Desember 2026 | Penataan struktur 14 bab lengkap, daftar isi bertitik pemimpin, kebutuhan ber-ID, tiga diagram BPMN, kamus data, kontrak API, verifikasi, RTM, risiko, dan lampiran. | Draf untuk validasi |

### Konvensi dan Catatan Kesesuaian

Kata **“harus/wajib”** menyatakan persyaratan yang wajib dipenuhi; **“sebaiknya”** menyatakan rekomendasi; dan **“boleh”** menyatakan pilihan. **“TBD”** berarti keputusan belum ditetapkan. Setiap kebutuhan diberi ID unik, prioritas awal, sumber, dan kriteria verifikasi.

Dokumen disusun dengan mengacu pada ISO/IEC/IEEE 29148:2018. Penggunaan referensi ini bertujuan menjamin ketertelusuran dan kualitas spesifikasi kebutuhan perangkat lunak proyek akademik, dan tidak berarti dokumen atau sistem telah tersertifikasi. [1]

---

## DAFTAR ISI

* 1\. Pendahuluan ............................................................................................................ 5
  * 1.1 Tujuan Dokumen .................................................................................................. 5
  * 1.2 Latar Belakang Masalah ....................................................................................... 5
  * 1.3 Ruang Lingkup Sistem .......................................................................................... 5
  * 1.4 Konvensi Penulisan Persyaratan ........................................................................... 5
  * 1.5 Referensi ............................................................................................................ 5
* 2\. Deskripsi Umum Sistem ............................................................................................ 6
  * 2.1 Perspektif Produk .................................................................................................. 6
  * 2.2 Kelas Pengguna .................................................................................................... 6
  * 2.3 Batasan Desain dan Implementasi ......................................................................... 6
  * 2.4 Asumsi dan Ketergantungan .................................................................................. 7
  * 2.5 Di Luar Lingkup .................................................................................................... 7
* 3\. Konteks Sistem dan Antarmuka Eksternal .................................................................. 8
  * 3.1 Konteks Sistem ..................................................................................................... 8
  * 3.2 Antarmuka Eksternal ............................................................................................ 8
  * 3.3 Antarmuka Pengguna ............................................................................................ 8
  * 3.4 Antarmuka Perangkat Lunak dan Komunikasi ....................................................... 8
* 4\. Kebutuhan Fungsional Sistem .................................................................................... 9
  * 4.1 Daftar Kebutuhan Fungsional ............................................................................... 9
  * 4.2 Spesifikasi Detail dan Kriteria Penerimaan .......................................................... 10
* 5\. Model Proses Bisnis dan Diagram BPMN .................................................................. 11
  * 5.1 BPMN 1 - Alur Pendaftaran dan Pendataan Calon Penerima Manfaat ...................... 11
  * 5.2 BPMN 2 - Alur Verifikasi Lapangan, Skoring Kelayakan, dan Penetapan Asnaf ....... 12
  * 5.3 BPMN 3 - Alur Validasi Kelayakan Mustahik via API dan Pembaruan Status Berkala .. 12
* 6\. Kebutuhan Data dan Kamus Data Terperinci ............................................................. 13
  * 6.1 Aturan Integritas, Privasi Data, dan Audit ............................................................ 14
* 7\. Kontrak API dan Spesifikasi Payload ......................................................................... 15
  * 7.1 Daftar Endpoint .................................................................................................... 15
  * 7.2 Contoh Payload Pengajuan Pendataan Mustahik ................................................... 15
  * 7.3 Contoh Respons Verifikasi dan Penetapan Asnaf .................................................. 15
  * 7.4 Contoh Respons Jika NIK Duplikat atau Dokumen Tidak Lengkap .......................... 16
* 8\. Kebutuhan Non-Fungsional ........................................................................................ 17
* 9\. Aturan Bisnis dan Kepatuhan Syariah ....................................................................... 18
* 10\. Rencana Verifikasi, Skenario Pengujian, dan Kriteria Penerimaan .......................... 19
  * 10.1 Jenis Verifikasi ................................................................................................... 19
* 11\. Matriks Ketertelusuran Kebutuhan (RTM) ................................................................ 20
* 12\. Analisis Risiko dan Keputusan Terbuka ................................................................... 21
* 13\. Elaborasi Arsitektur, Logika, dan Spesifikasi Teknis ................................................ 22
  * 13.1 Skema Relasional dan Indeks Pencarian Mustahik ............................................... 22
  * 13.2 Autentikasi, RBAC, dan Perlindungan Data Pribadi (UU PDP) .............................. 22
  * 13.3 Logika Skoring Kelayakan, Golongan 8 Asnaf, dan Masa Berlaku ......................... 22
  * 13.4 Mekanisme Pengelolaan Dokumen Survei dan Audit Trail ................................... 22
  * 13.5 Pengujian, Backup, dan Pemulihan .................................................................... 22
* 14\. Persetujuan Dokumen dan Pengesahan Baseline ..................................................... 23

---

## DAFTAR GAMBAR DAN TABEL

### Daftar Gambar
* Gambar 1. BPMN 2.0 - Proses pendaftaran dan pendataan calon penerima manfaat .............. 11
* Gambar 2. BPMN 2.0 - Proses verifikasi lapangan, skoring kelayakan, dan penetapan asnaf ... 12
* Gambar 3. BPMN 2.0 - Alur validasi kelayakan mustahik via API dan pembaruan status berkala .. 12

### Daftar Tabel
* Tabel 1. Identitas, kendali dokumen, dan riwayat perubahan ............................................... 2
* Tabel 2. Kelas pengguna ...................................................................................................... 6
* Tabel 3. Asumsi dan ketergantungan ................................................................................... 7
* Tabel 4. Antarmuka eksternal ............................................................................................. 8
* Tabel 5. Antarmuka perangkat lunak dan komunikasi .......................................................... 8
* Tabel 6. Kebutuhan fungsional ............................................................................................ 9
* Tabel 7. Kamus data ............................................................................................................ 13
* Tabel 8. Kontrak API ........................................................................................................... 15
* Tabel 9. Kebutuhan non-fungsional .................................................................................... 17
* Tabel 10. Aturan bisnis ........................................................................................................ 18
* Tabel 11. Rencana verifikasi dan skenario pengujian ........................................................... 19
* Tabel 12. Matriks ketertelusuran kebutuhan (RTM) ............................................................ 20
* Tabel 13. Analisis risiko dan keputusan terbuka .................................................................. 21

---

## 1. PENDAHULUAN

### 1.1 Tujuan Dokumen
Dokumen *Software Requirements Specification* (SRS) ini menetapkan kebutuhan fungsional, non-fungsional, aturan bisnis, serta batas perilaku Subsistem Pendataan dan Verifikasi Penerima Manfaat (Mustahik) pada aplikasi terintegrasi Baitulmal Tazkia (BMTZ). Dokumen menjadi acuan bersama untuk analisis, desain basis data dan antarmuka, implementasi, integrasi lintas kelompok, pengujian, dan penerimaan perangkat lunak oleh Kelompok 8 serta pemangku kepentingan terkait.

### 1.2 Latar Belakang Masalah
Hasil observasi dan wawancara awal dengan pengelola program Baitulmal Tazkia menunjukkan bahwa pendataan calon penerima manfaat (mustahik) serta pencatatan hasil survei kelayakan sebagian masih menggunakan formulir cetak, *spreadsheet* terpisah, dan pengiriman foto dokumen melalui WhatsApp. Kondisi tersebut menimbulkan risiko duplikasi data penerima berdasarkan NIK/Nomor KK, keterlambatan rekapitulasi hasil survei lapangan, kesulitan memastikan ketepatan golongan 8 asnaf sesuai ketentuan syariah, serta keterbatasan jejak audit saat status kelayakan mustahik diperbarui. Temuan ini perlu divalidasi bersama pemilik proses BMTZ sebelum ditetapkan sebagai *baseline* final.

### 1.3 Ruang Lingkup Sistem
1. Pencatatan profil calon penerima manfaat (perorangan maupun lembaga/keluarga) beserta validasi keunikan NIK/Nomor KK untuk mencegah pendaftaran ganda.
2. Pengelolaan unggahan dokumen persyaratan administratif (KTP, Kartu Keluarga, Surat Keterangan Tidak Mampu/Rekomendasi, dan foto kondisi rumah).
3. Pencatatan hasil survei lapangan (*fact-finding*) dan perhitungan skor kelayakan ekonomi/sosial mustahik.
4. Alur verifikasi berjenjang dan penetapan status kelayakan beserta kategori 8 golongan asnaf (*Fakir, Miskin, Amil, Muallaf, Riqab, Gharimin, Fisabilillah, Ibnu Sabil*) oleh pihak berwenang.
5. Penyediaan layanan REST API untuk pemeriksaan status aktif, kategori asnaf, dan kelayakan mustahik oleh subsistem penyaluran bantuan, serta pencatatan riwayat perubahan status (*audit trail*) dan re-verifikasi berkala.

### 1.4 Konvensi Penulisan Persyaratan
Kebutuhan ditulis sebagai pernyataan tunggal yang spesifik dan dapat diuji. Penomoran ID menggunakan awalan `FR` untuk kebutuhan fungsional, `NFR` untuk kebutuhan non-fungsional, `BR` untuk aturan bisnis, `IF` untuk antarmuka eksternal, `TC` untuk *test case*, `REQ` untuk kebutuhan yang ditelusuri dalam RTM, serta `OD` untuk keputusan terbuka. Prioritas *Must/Should/Could* pada dokumen ini merupakan prioritas awal yang disepakati tim.

### 1.5 Referensi
* **[1]** ISO/IEC/IEEE 29148:2018, *Systems and software engineering — Life cycle processes — Requirements engineering*. https://www.iso.org/standard/72089.html
* **[2]** Hasil elisitasi, wawancara pemangku kepentingan, dan dokumen spesifikasi kebutuhan Kelompok 8 Baitulmal Tazkia (BMTZ) 2026.
* **[3]** Undang-Undang Republik Indonesia Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP).
* **[4]** Pedoman Penyaluran Zakat dan Kriteria 8 Asnaf Baitulmal Tazkia; detail kebijakan internal dikonfirmasi sebelum baseline.

---

## 2. DESKRIPSI UMUM SISTEM

### 2.1 Perspektif Produk
Subsistem bertindak sebagai *master data registry* dan *verification engine* bagi seluruh penerima manfaat (mustahik) dalam ekosistem 12 kelompok terintegrasi BMTZ. Sistem berada di hulu proses penyaluran bantuan, menyediakan data mustahik terverifikasi bagi subsistem penyaluran dana/program serta pelaporan lembaga. Rancangan menggunakan aplikasi web berlapis yang memisahkan antarmuka pengguna, layanan logika bisnis, dan basis data relasional.

### 2.2 Kelas Pengguna

| Kelas Pengguna | Aktivitas Utama | Akses yang Diharapkan |
| :--- | :--- | :--- |
| **Staf Pendataan / Admin Program** | Menginput pendaftaran calon mustahik, mengunggah berkas administratif, memeriksa kelengkapan awal, dan menjadwalkan survei. | Akses operasional berbasis peran untuk pembuatan dan pembaruan profil sebelum dikunci. |
| **Petugas Survei Lapangan (Surveyor)** | Melakukan kunjungan lapangan, mengisi instrumen survei ekonomi/sosial, dan mengunggah bukti foto dokumentasi survei. | Akses khusus daftar tugas survei miliknya (mendukung tampilan *mobile-friendly* di lapangan). |
| **Komite Verifikasi / Approver & DPS** | Meninjau profil, berkas, dan skor hasil survei; menetapkan keputusan disetujui/ditolak serta kategori 8 asnaf. | Akses persetujuan sesuai kewenangan; setiap keputusan, catatan, dan waktu persetujuan dicatat. |
| **Manajemen / Pimpinan & Auditor** | Memantau statistik sebaran mustahik per asnaf/wilayah, status verifikasi, dan jejak audit perubahan data. | Akses baca (*read-only*) pada dashboard, laporan rekapitulasi, dan audit log. |

### 2.3 Batasan Desain dan Implementasi
* Aplikasi disarankan menggunakan arsitektur modular berlapis *Controller-Service-Repository* agar mudah dipelihara dan diuji.
* Komunikasi data sensitif dan identitas kependudukan wajib diamankan dengan HTTPS/TLS dan pembatasan akses berbasis peran (RBAC).
* Basis data wajib mendukung transaksi ACID untuk menjaga konsistensi perubahan status verifikasi dan pencatatan riwayat audit.
* Sesuai UU PDP, seluruh fase pengembangan dan pengujian wajib menggunakan data sintetis (*dummy*) hingga persetujuan pemrosesan data resmi ditandatangani.

### 2.4 Asumsi dan Ketergantungan

| ID | Asumsi / Ketergantungan | Dampak jika Tidak Terpenuhi | Status |
| :--- | :--- | :--- | :--- |
| **ASM-01** | Subsistem Penyaluran Bantuan (Kelompok hilir) menyepakati kontrak endpoint pengecekan status mustahik. | Integrasi validasi kelayakan sebelum pencairan bantuan dapat tertunda. | Perlu validasi |
| **ASM-02** | BMTZ/DPS menetapkan bobot kriteria skoring survei dan masa berlaku status verifikasi mustahik. | Parameter skoring otomatis dan pengingat re-verifikasi berisiko tidak sesuai kebijakan. | Belum final |
| **ASM-03** | Layanan penyimpanan berkas (*object storage*) dan gateway notifikasi tersedia serta kredensialnya aman. | Unggahan dokumen KTP/KK/foto survei atau notifikasi status dapat terhambat. | Perlu validasi |
| **ASM-04** | Petugas survei lapangan memiliki perangkat ponsel/tablet dengan koneksi internet memadai saat input hasil survei. | Penginputan hasil survei harus dilakukan setelah kembali ke area dengan jaringan. | Perlu validasi |

### 2.5 Di Luar Lingkup
* Penghimpunan dana donasi, pembayaran zakat/infak oleh muzakki, dan penerbitan e-kuitansi donatur.
* Proses pencairan dana tunai, transfer bantuan ke rekening mustahik, dan manajemen stok logistik bantuan.
* Integrasi langsung ke server Dukcapil Kementerian Dalam Negeri (validasi NIK dilakukan terhadap keunikan basis data internal BMTZ dan pemeriksaan fisik KTP/KK).
* Pembuatan jurnal akuntansi umum lembaga pada sistem pelaporan keuangan.

---

## 3. KONTEKS SISTEM DAN ANTARMUKA EKSTERNAL

### 3.1 Konteks Sistem
Secara logis, subsistem Kelompok 8 mengelola siklus hidup data penerima manfaat mulai dari registrasi, verifikasi administratif, survei lapangan, hingga penetapan kelayakan dan golongan asnaf. Setelah status mustahik aktif, subsistem menyediakan layanan verifikasi kelayakan bagi subsistem penyaluran bantuan dan mengirimkan ringkasan statistik penerima manfaat ke subsistem pelaporan.

### 3.2 Antarmuka Eksternal

| ID | Sistem / Pihak | Arah | Informasi | Ketentuan |
| :--- | :--- | :--- | :--- | :--- |
| **IF-01** | Subsistem Penyaluran Bantuan (Kelompok Hilir) | Dua arah | Permintaan pengecekan kelayakan mustahik dan balasan status aktif/asnaf. | REST API; autentikasi Bearer Token; respons konsisten termasuk alasan penolakan. |
| **IF-02** | Subsistem Pelaporan & Dashboard Manajemen | Keluar | Agregat jumlah mustahik terverifikasi per kategori asnaf, wilayah, dan periode. | Definisi agregat dan periode disepakati bersama tim integrasi. |
| **IF-03** | Object Storage / Penyimpanan Dokumen | Dua arah | Berkas digital KTP, KK, SKTM, dan foto dokumentasi survei lapangan. | Format JPG/PNG/PDF maksimal 5 MB; akses terproteksi berbasis izin. |
| **IF-04** | Staf Pendataan, Surveyor, Komite & Pimpinan | Dua arah via UI | Formulir pendataan, instrumen survei, layar persetujuan verifikasi, dan laporan. | Autentikasi aman dan otorisasi berbasis peran (RBAC). |

### 3.3 Antarmuka Pengguna
* Formulir pendaftaran calon mustahik dengan validasi format NIK 16 digit, nomor telepon, alamat domisili, dan pengunggahan berkas pendukung.
* Antarmuka survei lapangan yang responsif untuk perangkat seluler (*mobile-friendly*) sehingga surveyor mudah mengisi skor kondisi ekonomi dan mengunggah foto.
* Panel verifikasi dan persetujuan bagi Komite/Approver yang menampilkan perbandingan data profil, dokumen terlampir, dan hasil survei dalam satu layar.
* Pesan kesalahan harus informatif dalam bahasa Indonesia serta tidak membocorkan informasi teknis sensitif.

### 3.4 Antarmuka Perangkat Lunak dan Komunikasi

| Aspek | Persyaratan / Rancangan |
| :--- | :--- |
| **Protokol** | REST API berbasis HTTP; seluruh komunikasi data sensitif menggunakan HTTPS/TLS. |
| **Format** | JSON UTF-8 untuk pertukaran data API; JPG, PNG, atau PDF untuk dokumen persyaratan dan foto survei. |
| **Autentikasi** | Bearer Token / JWT untuk API antarsubsistem; RBAC untuk pengguna internal aplikasi. |
| **Basis data** | PostgreSQL atau MySQL dengan dukungan transaksi ACID dan constraint unik; keputusan final TBD. |
| **Waktu** | Timestamp mengikuti standar ISO 8601 dengan zona waktu operasional WIB (+07:00). |
| **Versi API** | Endpoint menggunakan prefix `/api/v1/`; perubahan yang mematahkan kompatibilitas memerlukan proses migrasi. |

---

## 4. KEBUTUHAN FUNGSIONAL SISTEM

### 4.1 Daftar Kebutuhan Fungsional
Kebutuhan berikut diturunkan dari hasil elisitasi Kelompok 8. Kriteria penerimaan dirumuskan agar setiap kebutuhan dapat diuji secara objektif dan dikonfirmasi saat *review baseline*:

| ID | Fitur | Pernyataan Kebutuhan | Kriteria Penerimaan | Prioritas |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01** | Registrasi & pendataan calon mustahik | Sistem harus menyediakan formulir pendataan calon penerima manfaat (nama lengkap, NIK 16 digit, No. KK, alamat, kontak, kategori pengajuan) dan menolak duplikasi NIK. | Data valid tersimpan dengan ID unik dan status `MENUNGGU_VERIFIKASI`; NIK duplikat ditolak dengan pesan jelas. | Must |
| **FR-02** | Unggah & validasi dokumen persyaratan | Sistem harus mendukung unggah dan pratinjau dokumen pendukung (KTP, KK, SKTM/Surat Rekomendasi) dalam format JPG/PNG/PDF maksimal 5 MB per berkas. | Berkas tersimpan aman dan terhubung ke profil mustahik; format tidak sah atau > 5 MB ditolak. | Must |
| **FR-03** | Pencatatan survei lapangan & skoring | Sistem harus menyediakan formulir input hasil survei lapangan (kondisi rumah, tanggungan, penghasilan, foto lokasi) dan menghitung skor kelayakan secara otomatis. | Surveyor dapat menyimpan hasil survei beserta foto; total skor kelayakan terhitung sesuai bobot kriteria. | Must |
| **FR-04** | Verifikasi berjenjang & penetapan 8 Asnaf | Sistem harus menyediakan alur persetujuan verifikasi oleh Komite/Approver untuk menetapkan status `TERVERIFIKASI` atau `DITOLAK` serta memilih golongan 8 asnaf. | Status berubah sesuai keputusan; penetapan `TERVERIFIKASI` tanpa memilih golongan asnaf ditolak. | Must |
| **FR-05** | API validasi kelayakan mustahik | Sistem harus menyediakan endpoint `GET /api/v1/beneficiaries/{id}/eligibility` untuk memeriksa status aktif, kategori asnaf, dan masa berlaku verifikasi mustahik. | Mengembalikan HTTP 200 dengan status `ELIGIBLE` untuk mustahik aktif, atau `INELIGIBLE`/`EXPIRED` beserta alasannya. | Must |
| **FR-06** | Riwayat status (*audit trail*) & re-verifikasi | Sistem harus mencatat setiap perubahan profil penting dan status verifikasi dalam log historis (tidak ditimpa) serta mendukung pembaruan verifikasi berkala. | Riwayat mencatat status lama, status baru, alasan, pelaku, dan waktu perubahan secara permanen. | Must |

### 4.2 Spesifikasi Detail dan Kriteria Penerimaan
* **FR-01 (Pencegahan Duplikasi NIK):** Staf pendataan mengisi biodata calon mustahik dan sistem melakukan pengecekan keunikan NIK secara *real-time* sebelum menyimpan. Jika NIK sudah terdaftar pada mustahik aktif atau dalam proses verifikasi, sistem menampilkan referensi ID mustahik yang sudah ada.
* **FR-02 (Kelengkapan Berkas):** Setiap jenis dokumen wajib ditandai status kelengkapannya (*Lengkap / Belum Lengkap / Tidak Valid*). Pengajuan tidak dapat diteruskan ke tahap penetapan akhir apabila dokumen wajib belum terpenuhi.
* **FR-03 (Skoring Objektif):** Instrumen survei menghitung skor berdasarkan indikator objektif (pendapatan per kapita keluarga, kondisi tempat tinggal, jumlah tanggungan, dan kondisi kesehatan/kerentanan) sebagai dasar rekomendasi bagi Komite Verifikasi.
* **FR-04 (Transparansi Keputusan):** Keputusan penolakan wajib disertai alasan tertulis agar dapat dipertanggungjawabkan kepada pemohon maupun pimpinan BMTZ.

---

## 5. MODEL PROSES BISNIS DAN DIAGRAM BPMN

Diagram berikut menggunakan notasi BPMN 2.0: *start event* untuk awal proses, *end event* untuk akhir proses, *task* untuk aktivitas, *exclusive gateway* untuk keputusan, *sequence flow* (`-->`) untuk urutan aktivitas dalam satu pool/lane, dan *message flow* (`-.->`) untuk pertukaran pesan antar-pool.

### 5.1 BPMN 1 - Alur Pendaftaran dan Pendataan Calon Penerima Manfaat

```mermaid
flowchart LR
    subgraph POOL_PEMOHON["POOL / PEMOHON / PIC"]
        Start1((Mulai)) --> Task1["Input profil mustahik,\nNIK, KK & unggah berkas"]
    end

    subgraph POOL_SISTEM1["POOL / SISTEM BMTZ - KEL. 8"]
        Task2["Validasi format & cek\nduplikasi NIK/KK"] --> Gw1{"NIK unik &\nlengkap?"}
        Gw1 -- "Tidak" --> TaskErr["Tolak pendaftaran\n(HTTP 422 / duplikat)"]
        Gw1 -- "Ya" --> Task3["Simpan profil & status\nMENUNGGU_VERIFIKASI"]
    end

    subgraph POOL_ADMIN["POOL / PETUGAS ADMINISTRASI"]
        Task4["Tinjau kelengkapan\ndokumen administratif"] --> End1(((Siap Survei)))
    end

    Task1 -. "Message flow" .-> Task2
    Task3 -. "Message flow" .-> Task4
```

*Gambar 1. BPMN 2.0 - Proses pendaftaran dan pendataan calon penerima manfaat*

**Ringkasan:** Pemohon atau petugas menginput profil calon mustahik beserta dokumen persyaratan; sistem memvalidasi kelengkapan format dan keunikan NIK/KK. Jika duplikat atau tidak lengkap, pengajuan ditolak; jika valid, data disimpan dengan status `MENUNGGU_VERIFIKASI` dan diteruskan ke petugas administrasi untuk peninjauan berkas sebelum survei lapangan.

### 5.2 BPMN 2 - Alur Verifikasi Lapangan, Skoring Kelayakan, dan Penetapan Asnaf

```mermaid
flowchart LR
    subgraph POOL_SURVEYOR["POOL / PETUGAS SURVEI LAPANGAN"]
        Start2((Jadwal Survei)) --> TaskS1["Input hasil survei, foto\nrumah & skor ekonomi"]
    end

    subgraph POOL_KOMITE["POOL / KOMITE & SISTEM BMTZ (K8)"]
        TaskS2["Hitung skor kelayakan &\nrekomendasi 8 Asnaf"] --> Gw2{"Layak\ndisetujui?"}
        Gw2 -- "Tidak" --> TaskTolak["Tetapkan status DITOLAK\n& catat alasan"]
        Gw2 -- "Ya" --> TaskSetuju["Tetapkan TERVERIFIKASI\n& aktifkan ID Mustahik"] --> End2(((Terverifikasi)))
    end

    TaskS1 -. "Message flow" .-> TaskS2
```

*Gambar 2. BPMN 2.0 - Proses verifikasi lapangan, skoring kelayakan, dan penetapan asnaf*

**Ringkasan:** Petugas survei lapangan menginput hasil observasi rumah, kondisi ekonomi, dan dokumentasi foto. Sistem menghitung skor kelayakan serta menampilkan rekomendasi golongan 8 asnaf kepada Komite Verifikasi. Jika disetujui, sistem menetapkan status `TERVERIFIKASI` dan mengaktifkan ID Mustahik; jika tidak layak, status ditetapkan `DITOLAK` beserta catatan alasannya.

### 5.3 BPMN 3 - Alur Validasi Kelayakan Mustahik via API dan Pembaruan Status Berkala

```mermaid
flowchart LR
    subgraph POOL_HILIR["POOL / SUBSISTEM PENYALURAN (HILIR)"]
        Start3((Permintaan Cek)) --> TaskH1["Kirim GET validasi\nstatus & asnaf mustahik"]
    end

    subgraph POOL_MUSTAHIK["POOL / SISTEM MUSTAHIK - KEL. 8"]
        TaskM1["Cek status aktif, masa\nberlaku & kuota bantuan"] --> TaskM2["Kirim respons status\n(ELIGIBLE / EXPIRED)"] --> TaskM3["Catat log akses &\nre-verifikasi berkala"] --> End3(((Selesai)))
    end

    TaskH1 -. "Message flow" .-> TaskM1
```

*Gambar 3. BPMN 2.0 - Alur validasi kelayakan mustahik via API dan pembaruan status berkala*

**Ringkasan:** Subsistem penyaluran bantuan mengirimkan permintaan pengecekan status mustahik melalui REST API. Sistem memeriksa status verifikasi aktif, golongan asnaf, dan masa berlaku kelayakan, lalu mengirimkan respons terstandar dan mencatat log akses serta jadwal re-verifikasi berkala.

---

## 6. KEBUTUHAN DATA DAN KAMUS DATA TERPERINCI

Model data berikut merangkum entitas utama dalam subsistem pendataan dan verifikasi penerima manfaat. Tipe data dan *constraint* yang tercantum menjadi acuan desain skema basis data:

| Entitas | Atribut | Tipe / Aturan Usulan | Keterangan |
| :--- | :--- | :--- | :--- |
| `mustahik` | `id_mustahik` | UUID, PK | ID unik internal penerima manfaat. |
| `mustahik` | `kode_mustahik` | VARCHAR(32), UNIQUE | Nomor registrasi mustahik yang mudah dibaca (mis. `MST-2026-0001`). |
| `mustahik` | `nik`, `no_kk` | CHAR(16), UNIQUE (`nik`) | Nomor Induk Kependudukan (unik) dan Nomor Kartu Keluarga. |
| `mustahik` | `nama_lengkap`, `alamat`, `no_telepon` | VARCHAR, TEXT | Identitas dasar dan alamat domisili penerima manfaat. |
| `mustahik` | `golongan_asnaf` | Enum: `FAKIR` / `MISKIN` / `AMIL` / `MUALLAF` / `RIQAB` / `GHARIMIN` / `FISABILILLAH` / `IBNU_SABIL` | Kategori 8 golongan asnaf sesuai penetapan syariah. |
| `mustahik` | `status_verifikasi`, `berlaku_hingga` | Enum; Date | Status (`MENUNGGU_VERIFIKASI`, `SURVEI`, `TERVERIFIKASI`, `DITOLAK`, `KEDALUWARSA`) dan batas masa berlaku. |
| `dokumen_mustahik` | `id_dokumen`, `id_mustahik` | UUID PK, FK | Relasi dokumen ke entitas `mustahik`. |
| `dokumen_mustahik` | `jenis_dokumen`, `file_path`, `status_validasi` | Enum (`KTP`/`KK`/`SKTM`/`FOTO`); VARCHAR | Jenis berkas persyaratan, lokasi penyimpanan aman, dan hasil cek administratif. |
| `survei_lapangan` | `id_survei`, `id_mustahik`, `id_surveyor` | UUID PK, FK | Relasi survei ke mustahik dan petugas surveyor. |
| `survei_lapangan` | `tanggal_survei`, `skor_kelayakan`, `catatan_survei` | Timestamp; Decimal(5,2); TEXT | Waktu kunjungan lapangan, hasil perhitungan skor, dan catatan fakta lapangan. |
| `riwayat_verifikasi` | `id_riwayat`, `id_mustahik`, `status_sebelum`, `status_sesudah`, `catatan`, `id_aktor`, `waktu_ubah` | UUID PK/FK; Enum; TEXT; Timestamp | Jejak audit *append-only* setiap perubahan status verifikasi dan penetapan keputusan. |

### 6.1 Aturan Integritas, Privasi Data, dan Audit
* Setiap pengajuan mustahik wajib memiliki NIK 16 digit yang unik dan terhubung dengan minimal dokumen identitas (KTP/KK) sebelum dapat diverifikasi.
* Catatan pada tabel `riwayat_verifikasi` bersifat historis (*append-only*) dan tidak boleh dihapus atau ditimpa oleh operasi aplikasi normal.
* Akses terhadap atribut sensitif (NIK, No. KK, berkas KTP/KK, dan catatan kondisi ekonomi) dibatasi ketat berdasarkan peran pengguna dan dicatat dalam log akses sesuai prinsip UU PDP.

---

## 7. KONTRAK API DAN SPESIFIKASI PAYLOAD

Endpoint di bawah ini mendefinisikan kontrak layanan subsistem Kelompok 8 baik untuk antarmuka internal maupun integrasi dengan subsistem penyaluran dan pelaporan.

### 7.1 Daftar Endpoint

| Metode & Endpoint | Konsumen / Penyedia | Fungsi | Respons Utama |
| :--- | :--- | :--- | :--- |
| `POST /api/v1/beneficiaries` | Penyedia: Kel. 8;<br>Konsumen: UI Pendataan | Mendaftarkan calon penerima manfaat baru dan memvalidasi keunikan NIK. | `201 Created`; `422` jika NIK duplikat/tidak valid. |
| `POST /api/v1/beneficiaries/{id}/surveys` | Penyedia: Kel. 8;<br>Konsumen: UI Surveyor | Menyimpan hasil survei lapangan dan menghitung skor kelayakan. | `201 Created`; `404` jika ID tidak ditemukan. |
| `PATCH /api/v1/beneficiaries/{id}/verify` | Penyedia: Kel. 8;<br>Konsumen: UI Komite/Approver | Menetapkan keputusan verifikasi (`TERVERIFIKASI`/`DITOLAK`) dan kategori 8 asnaf. | `200 OK`; `422` jika berkas wajib belum lengkap. |
| `GET /api/v1/beneficiaries/{id}/eligibility` | Penyedia: Kel. 8;<br>Konsumen: Subsistem Penyaluran | Memeriksa status kelayakan aktif, asnaf, dan masa berlaku mustahik sebelum penyaluran. | `200 OK` (`ELIGIBLE` / `INELIGIBLE`). |

### 7.2 Contoh Payload Pengajuan Pendataan Mustahik

```json
{
  "nik": "3201051508900004",
  "no_kk": "3201051002150012",
  "nama_lengkap": "Siti Aminah (Data Sintetis)",
  "no_telepon": "081298765432",
  "alamat_domisili": "Kp. Babakan Madang RT 02/RW 04, Sentul, Kab. Bogor",
  "jumlah_tanggungan": 4,
  "penghasilan_bulanan": 1200000.00,
  "usulan_asnaf": "MISKIN"
}
```

### 7.3 Contoh Respons Verifikasi dan Penetapan Asnaf

```json
{
  "status": "SUCCESS",
  "id_mustahik": "MST-20261201-0142",
  "status_verifikasi": "TERVERIFIKASI",
  "golongan_asnaf": "MISKIN",
  "skor_kelayakan": 84.50,
  "berlaku_hingga": "2027-06-01"
}
```

### 7.4 Contoh Respons Jika NIK Duplikat atau Dokumen Tidak Lengkap

```json
{
  "status": "REJECTED",
  "reason": "DUPLICATE_NIK",
  "message": "NIK 3201051508900004 sudah terdaftar dengan kode mustahik MST-20261118-0089.",
  "existing_beneficiary_id": "MST-20261118-0089"
}
```

---

## 8. KEBUTUHAN NON-FUNGSIONAL

| ID | Kategori | Persyaratan | Verifikasi |
| :--- | :--- | :--- | :--- |
| **NFR-01** | Kinerja | Waktu muat daftar mustahik, pencarian berbasis NIK/nama, dan respons API pengecekan kelayakan ditargetkan $\le 2$ detik pada kondisi jaringan normal. | Uji kinerja endpoint dan kueri database pada lingkungan uji. |
| **NFR-02** | Keamanan & Privasi | Komunikasi menggunakan HTTPS/TLS, API dilindungi autentikasi token, akses fitur dibatasi RBAC, serta data uji wajib menggunakan data sintetis sesuai UU PDP. | Uji konfigurasi TLS, uji akses lintas peran (`HTTP 403`), dan audit data. |
| **NFR-03** | Integritas Data | Perubahan status verifikasi mematuhi prinsip ACID; pencatatan riwayat verifikasi bersifat *append-only* dan tidak dapat dihapus atau ditimpa. | Uji transaksi bersamaan dan pengujian penolakan penghapusan riwayat. |
| **NFR-04** | Kebergunaan & Mobile | Formulir survei lapangan dapat diakses dan diisi dengan baik pada layar ponsel pintar (lebar $\ge 360\text{ px}$) tanpa gulir horizontal. | Inspeksi antarmuka pada viewport mobile dan UAT bersama surveyor. |
| **NFR-05** | Pemulihan & Backup | Basis data didukung skrip migrasi otomatis dari kosong, prosedur backup harian terjadwal, serta endpoint *health check* untuk pemantauan layanan. | Uji pemulihan skema database dan pengecekan status *health check*. |

---

## 9. ATURAN BISNIS DAN KEPATUHAN SYARIAH

| Kode | Aturan | Ketentuan |
| :--- | :--- | :--- |
| **BR-01** | Keunikan Identitas Mustahik | Satu NIK aktif tidak boleh terdaftar pada lebih dari satu profil mustahik guna mencegah penerimaan bantuan ganda. |
| **BR-02** | Wajib Verifikasi Sebelum Penyaluran | Mustahik tidak boleh ditetapkan berstatus `ELIGIBLE` untuk penyaluran zakat sebelum melewati pemeriksaan berkas, survei (jika dipersyaratkan), dan persetujuan Komite. |
| **BR-03** | Kesesuaian 8 Golongan Asnaf | Setiap penerima dana zakat wajib diklasifikasikan ke dalam salah satu dari 8 golongan asnaf yang sah menurut ketentuan syariah dan disahkan oleh otoritas BMTZ/DPS. |
| **BR-04** | Imutabilitas Jejak Keputusan | Keputusan verifikasi yang telah disahkan tidak boleh dihapus secara diam-diam; perubahan status hanya dilakukan melalui pembaruan status tercatat atau proses re-verifikasi berkala. |

> *Catatan: Kriteria detail penetapan fakir/miskin, ambang batas pendapatan (had kifayah), dan pengecualian survei untuk kondisi darurat wajib divalidasi dan disahkan oleh manajemen/DPS Baitulmal Tazkia sebelum baseline final.*

---

## 10. RENCANA VERIFIKASI, SKENARIO PENGUJIAN, DAN KRITERIA PENERIMAAN

| ID Test | Area | Langkah / Skenario | Kriteria Hasil |
| :--- | :--- | :--- | :--- |
| **TC-01** | Pendaftaran & anti-duplikasi | Kirim pendaftaran calon mustahik baru dengan NIK valid, lalu kirim ulang pendaftaran dengan NIK yang sama. | Pengajuan pertama tersimpan (`201 Created`); pengajuan kedua ditolak `HTTP 422` (`DUPLICATE_NIK`). |
| **TC-02** | Unggah dokumen persyaratan | Unggah berkas KTP dan KK berformat PDF ukuran 1,5 MB, lalu uji unggah file $> 5\text{ MB}$. | Berkas 1,5 MB tersimpan dan dapat dipratinjau; berkas $> 5\text{ MB}$ ditolak dengan pesan error jelas. |
| **TC-03** | Survei & skoring kelayakan | Input hasil survei lapangan lengkap dengan skor indikator ekonomi dan foto rumah. | Data survei tersimpan dan skor kelayakan terhitung otomatis sesuai rumus bobot. |
| **TC-04** | Penetapan verifikasi & asnaf | Komite Verifikasi menyetujui pengajuan dengan memilih golongan asnaf `MISKIN`. | Status berubah menjadi `TERVERIFIKASI`, golongan asnaf tersimpan, dan masa berlaku aktif. |
| **TC-05** | API pengecekan kelayakan | Panggil `GET /api/v1/beneficiaries/{id}/eligibility` untuk mustahik `TERVERIFIKASI` dan mustahik `DITOLAK`. | Mustahik terverifikasi mengembalikan `ELIGIBLE`; mustahik ditolak mengembalikan `INELIGIBLE`. |
| **TC-06** | Audit trail & keamanan RBAC | Ubah status verifikasi mustahik dan uji akses endpoint persetujuan menggunakan akun staf biasa. | Perubahan status tercatat pada `riwayat_verifikasi`; akses tanpa wewenang ditolak `HTTP 403`. |

### 10.1 Jenis Verifikasi
* Inspeksi dokumen kontrak API, aturan bisnis, kepatuhan struktur ISO/IEC/IEEE 29148, dan perlindungan data pribadi.
* Pengujian fungsional unit dan integrasi pada setiap endpoint API dan alur antarmuka pengguna.
* Pengujian integrasi lintas subsistem menggunakan *mock server* untuk memastikan kompatibilitas dengan modul penyaluran.
* Demonstrasi dan *User Acceptance Testing* (UAT) bersama PIC Baitulmal Tazkia menggunakan data sintetis.

---

## 11. MATRIKS KETERTELUSURAN KEBUTUHAN (RTM)

| ID REQ | Kebutuhan | Persyaratan / Aturan Terkait | Verifikasi |
| :--- | :--- | :--- | :--- |
| **REQ-01** | Pendataan calon mustahik dengan pencegahan duplikasi NIK | FR-01; BR-01 | TC-01 |
| **REQ-02** | Pengelolaan dokumen persyaratan administratif mustahik | FR-02; IF-03 | TC-02 |
| **REQ-03** | Pencatatan survei lapangan dan perhitungan skor kelayakan | FR-03; NFR-04 | TC-03 |
| **REQ-04** | Persetujuan verifikasi berjenjang dan klasifikasi 8 asnaf | FR-04; BR-02; BR-03 | TC-04 |
| **REQ-05** | Layanan API validasi status kelayakan bagi subsistem penyaluran | FR-05; IF-01; NFR-01 | TC-05 |
| **REQ-06** | Pencatatan riwayat perubahan status (*audit trail*) permanen | FR-06; BR-04; NFR-03 | TC-06 |
| **REQ-07** | Keamanan akses, RBAC, dan perlindungan data pribadi (UU PDP) | NFR-02; IF-04 | TC-06 & Uji Keamanan |

---

## 12. ANALISIS RISIKO DAN KEPUTUSAN TERBUKA

| ID | Risiko / Isu Terbuka | Dampak | Mitigasi / Keputusan yang Diperlukan |
| :--- | :--- | :--- | :--- |
| **OD-01** | Kriteria dan bobot skoring kelayakan mustahik belum dibakukan secara tertulis | Hasil penilaian antarsurveyor berpotensi tidak seragam. | Konfirmasi indikator penilaian dan ambang batas skor bersama PIC/DPS BMTZ sebelum baseline. |
| **OD-02** | Masa berlaku status verifikasi mustahik dan jadwal re-verifikasi berkala | Mustahik yang kondisi ekonominya membaik bisa tetap tercatat aktif tanpa evaluasi ulang. | Tetapkan durasi masa berlaku (misal 6 atau 12 bulan) bersama manajemen BMTZ. |
| **OD-03** | Kebocoran atau penyalahgunaan data sensitif KTP/KK penerima manfaat | Pelanggaran terhadap UU No. 27 Tahun 2022 (UU PDP) dan kepercayaan publik. | Terapkan enkripsi penyimpanan, pembatasan akses RBAC ketat, dan gunakan 100% data sintetis selama pengembangan. |
| **OD-04** | Perbedaan skema kontrak API dengan subsistem penyaluran bantuan | Kegagalan pertukaran data saat integrasi lintas kelompok. | Bekukan kontrak OpenAPI v1 lebih awal dan lakukan uji integrasi menggunakan *mock server*. |

---

## 13. ELABORASI ARSITEKTUR, LOGIKA, DAN SPESIFIKASI TEKNIS

Bagian ini merangkum rancangan teknis yang mendukung implementasi subsistem agar andal, aman, dan selaras dengan kebutuhan operasional BMTZ.

### 13.1 Skema Relasional dan Indeks Pencarian Mustahik
Basis data relasional dinormalisasi hingga 3NF dengan pemisahan tabel master mustahik, dokumen persyaratan, hasil survei lapangan, dan riwayat verifikasi. Indeks basis data diterapkan pada kolom `nik`, `kode_mustahik`, `golongan_asnaf`, dan `status_verifikasi` untuk mempercepat pencarian dan pengecekan kelayakan via API.

### 13.2 Autentikasi, RBAC, dan Perlindungan Data Pribadi (UU PDP)
Setiap permintaan ke antarmuka maupun endpoint API wajib melalui autentikasi dan pemeriksaan otorisasi berbasis peran (RBAC). Akses pengunduhan berkas KTP/KK hanya diberikan kepada peran yang berwenang dan dicatat dalam audit log. Selama fase akademik sebelum perjanjian pemrosesan data ditandatangani, seluruh basis data diisi data sintetis.

### 13.3 Logika Skoring Kelayakan, Golongan 8 Asnaf, dan Masa Berlaku
Perhitungan skor kelayakan dijalankan pada lapisan *service* berdasarkan parameter indikator survei yang dapat dikonfigurasi. Saat Komite Verifikasi menyetujui pengajuan, sistem menetapkan tanggal kedaluwarsa verifikasi otomatis sehingga subsistem dapat menandai mustahik yang memerlukan survei ulang berkala.

### 13.4 Mekanisme Pengelolaan Dokumen Survei dan Audit Trail
Berkas unggahan divalidasi berdasarkan *MIME type* dan ukuran file di sisi server, diberi nama berkas unik berbasis UUID agar tidak saling menimpa, dan disimpan pada penyimpanan terproteksi. Seluruh perubahan status verifikasi dijalankan dalam transaksi ACID dan menghasilkan entri baru pada tabel `riwayat_verifikasi`.

### 13.5 Pengujian, Backup, dan Pemulihan
Pengujian mencakup *unit test* pada logika skoring dan validasi duplikasi NIK serta *integration test* pada endpoint API. Skema basis data dikelola menggunakan migrasi terversi dan dilengkapi prosedur backup harian otomatis.

---

## 14. PERSETUJUAN DOKUMEN DAN PENGESAHAN BASELINE

Dokumen Spesifikasi Kebutuhan Perangkat Lunak (SRS) ini diajukan sebagai dasar validasi kebutuhan Subsistem Pendataan dan Verifikasi Penerima Manfaat (Mustahik) Baitulmal Tazkia. Baseline final berlaku setelah kebutuhan fungsional, diagram BPMN, kontrak API, dan kriteria verifikasi disetujui oleh pihak terkait.

| Project Manager / Tim Kelompok 8 | Dosen / Pendamping Akademik | Perwakilan Klien / BMTZ |
| :--- | :--- | :--- |
| **Nama:** ____________________<br>**Tanggal:** __________________<br>**Tanda tangan:** ______________ | **Nama:** ____________________<br>**Tanggal:** __________________<br>**Tanda tangan:** ______________ | **Nama:** ____________________<br>**Tanggal:** __________________<br>**Tanda tangan:** ______________ |