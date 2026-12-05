# TABEL SKALA PRIORITAS && TINGKAT KESULITAN FITUR

**Subsistem Serah Terima dan Setoran Kas Booth (Modul K6 Penerimaan Donasi Luring) – Baitulmal Tazkia · Kelompok 8**

| IDENTITAS DOKUMEN | KETERANGAN |
| :--- | :--- |
| **Nomor dokumen induk** | SKPL-BMTZ-K08-2026-v1.1 |
| **Versi** | 1.1 - Rincian 8 Functional Requirements (FR-01 s.d. FR-08) |
| **Tanggal penyusunan** | 3 Desember 2026 |
| **Standar acuan** | ISO/IEC/IEEE 29148:2018 - Requirements Engineering |
| **Tim pengembang** | Kelompok 8 (3 Anggota — Bobot Lingkup Ringkas) — Serah Terima dan Setoran Kas Booth |
| **Program studi** | Sistem Informasi, STMIK Tazkia |

---

## 1. Tabel Prioritas dan Tingkat Kesulitan

| ID & Nama Fitur | Aktor / Role | Skala Kesulitan (1-5) | Kategori Kesulitan | Prioritas MoSCoW | Alasan Singkat Kesulitan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **FR-01** – Sinkronisasi Ringkasan Penutupan Sesi Booth | Sistem Hulu (Kelompok 7 – Penerimaan Donasi di Booth) | 4 | Hard | Must Have | Memerlukan integrasi antarsistem melalui kontrak API, validasi skema payload, dan penanganan ketergantungan tanpa *foreign key* lintas basis data. |
| **FR-02** – Serah Terima Kas Tahap 1 (Petugas Booth ke Koordinator) | Petugas Booth dan Koordinator Booth | 3 | Medium | Must Have | Membutuhkan pencatatan rincian per pecahan uang dan alur persetujuan dua pihak (penyerah dan penerima) sebelum status dinyatakan selesai. |
| **FR-03** – Pencocokan Uang Tunai Fisik dengan Ringkasan Sesi Booth | Koordinator Booth dan Sistem | 3 | Medium | Must Have | Melibatkan perhitungan otomatis total pecahan uang fisik terhadap catatan penutupan sesi serta penandaan status cocok atau selisih. |
| **FR-04** – Serah Terima Kas Tahap 2 (Koordinator ke Bagian Keuangan) | Koordinator Booth dan Bagian Keuangan BMTZ | 3 | Medium | Must Have | Memerlukan validasi ulang rincian pecahan uang lintas peran dan konfirmasi dua pihak sebelum kas dinyatakan siap setor ke bank. |
| **FR-05** – Pencatatan Setoran Tunai ke Rekening Bank & Bukti Setor | Bagian Keuangan BMTZ | 2 | Easy | Must Have | Pencatatan formulir setoran bank, nominal, rekening tujuan, dan unggahan berkas bukti setor merupakan proses input terstruktur yang relatif sederhana. |
| **FR-06** – Pencocokan Setoran Bank dengan Mutasi Rekening | Bagian Keuangan BMTZ dan Sistem Hulu (Settlement) | 4 | Hard | Must Have | Bergantung pada konsumsi baris mutasi dari kelompok Kanal Pembayaran Digital dan Settlement serta pencegahan pencocokan ganda pada satu mutasi. |
| **FR-07** – Pencatatan, Penelusuran & Penyelesaian Selisih Kas | Koordinator Booth, Petugas Booth, dan Bagian Keuangan BMTZ | 4 | Hard | Must Have | Membutuhkan pelacakan status bertahap lintas tahap serah terima/setoran, larangan penghapusan catatan selisih, serta kewajiban dasar penyelesaian tertulis. |
| **FR-08** – Jejak Audit (*Audit Trail*) Permanen & Ringkasan Rekonsiliasi | Sistem, Bagian Keuangan BMTZ, dan Pimpinan / Auditor | 4 | Hard | Must Have | Membutuhkan penyimpanan riwayat perubahan status secara *append-only* (anti-ubah/hapus), pencatatan identitas pelaku serta waktu, dan agregasi rekap rekonsiliasi. |

> **Dasar Pertimbangan Penilaian:** Skala 1 berarti sangat mudah dan 5 berarti sangat rumit. Penilaian mempertimbangkan kerumitan aturan bisnis, jumlah bagian sistem yang terlibat, kebutuhan keamanan dan integritas audit, serta ketergantungan lintas kelompok. Kategori **Easy** untuk skala 1 sampai 2, **Medium** untuk skala 3, dan **Hard** untuk skala 4 sampai 5.
>
> **Catatan:** Skala kesulitan, kategori kesulitan, prioritas MoSCoW, dan alasan kesulitan merupakan penilaian teknis berdasarkan karakteristik kebutuhan pada *Workbook Proyek Kelompok 8 Baitulmal Tazkia* (Bobot Lingkup Ringkas – 3 Anggota). Seluruh butir `FR-01` sampai `FR-08` berstatus *Must Have* sesuai lingkup inti workbook dan akan divalidasi kembali bersama PIC Baitulmal Tazkia.

---

## 2. Checklist Konfirmasi Client

Isi kolom terakhir untuk fitur yang tidak dibutuhkan atau memerlukan penyesuaian aturan bisnis dari PIC Baitulmal Tazkia. Biarkan kosong jika fitur tersebut tetap diperlukan sesuai spesifikasi.

| ID & Nama Fitur | Prioritas MoSCoW | Tidak Dibutuhkan / Catatan Client |
| :--- | :---: | :--- |
| **FR-01** – Sinkronisasi Ringkasan Penutupan Sesi Booth | Must Have | |
| **FR-02** – Serah Terima Kas Tahap 1 (Petugas Booth ke Koordinator) | Must Have | |
| **FR-03** – Pencocokan Uang Tunai Fisik dengan Ringkasan Sesi Booth | Must Have | |
| **FR-04** – Serah Terima Kas Tahap 2 (Koordinator ke Bagian Keuangan) | Must Have | |
| **FR-05** – Pencatatan Setoran Tunai ke Rekening Bank & Bukti Setor | Must Have | |
| **FR-06** – Pencocokan Setoran Bank dengan Mutasi Rekening | Must Have | |
| **FR-07** – Pencatatan, Penelusuran & Penyelesaian Selisih Kas | Must Have | |
| **FR-08** – Jejak Audit (*Audit Trail*) Permanen & Ringkasan Rekonsiliasi | Must Have | |

---

## 3. Rincian Kebutuhan Fungsional (Spesifikasi Lengkap)

Bagian ini memuat deskripsi dan ketentuan lengkap untuk kedelapan kebutuhan fungsional (`FR-01` s.d. `FR-08`) **Subsistem Serah Terima dan Setoran Kas Booth** yang selaras dengan dokumen *Software Requirements Specification* (`SKPL-BMTZ-K08-2026-v1.1`) dan Workbook Proyek Kelompok 8.

### Modul 1: Penerimaan Sesi Booth & Serah Terima Tunai Berjenjang

#### FR-01: Sinkronisasi Ringkasan Penutupan Sesi Booth
* **Deskripsi:** Sistem harus menyediakan mekanisme integrasi (*endpoint*/klien API) untuk mengambil dan menyimpan data ringkasan penutupan sesi booth beserta identitas petugasnya dari kelompok hulu (Kelompok 7 – Penerimaan Donasi di Booth).
* **Ketentuan:** Pengambilan data dilakukan secara otonom melalui kontrak API resmi tanpa mengakses langsung tabel basis data kelompok lain (tidak ada *foreign key* lintas database). Data sesi wajib memuat atribut `id_sesi`, `kode_booth`, `waktu_tutup`, `id_petugas`, dan `total_tunai_tercatat`.

#### FR-02: Serah Terima Kas Tahap 1 (Petugas Booth ke Koordinator Booth)
* **Deskripsi:** Sistem harus mencatat proses serah terima uang tunai dari Petugas Booth kepada Koordinator Booth setelah sesi booth ditutup, lengkap dengan rincian jumlah lembar/keping per pecahan uang.
* **Ketentuan:** Setiap transaksi serah terima Tahap 1 wajib dikonfirmasi oleh dua belah pihak (pihak yang menyerahkan dan pihak yang menerima). Catatan serah terima yang baru diinput sepihak berstatus `MENUNGGU_KONFIRMASI` dan hanya berubah menjadi `SELESAI` setelah kedua pihak melakukan konfirmasi.

#### FR-03: Pencocokan Uang Tunai Fisik dengan Ringkasan Sesi Booth
* **Deskripsi:** Sistem harus membandingkan secara otomatis total nominal uang tunai fisik hasil penghitungan per pecahan uang terhadap nominal ringkasan penutupan sesi booth yang diterima dari kelompok hulu.
* **Ketentuan:** Apabila total fisik sama dengan nominal ringkasan sesi, sistem menandai status pencocokan sebagai `SESUAI`. Apabila terdapat perbedaan nominal (lebih atau kurang), sistem menghitung selisih secara otomatis dan menandai status `SELISIH` untuk ditindaklanjuti pada pencatatan selisih kas.

#### FR-04: Serah Terima Kas Tahap 2 (Koordinator Booth ke Bagian Keuangan)
* **Deskripsi:** Sistem harus mencatat penyerahan uang tunai lanjutan dari Koordinator Booth kepada Bagian Keuangan BMTZ beserta rincian per pecahan uang.
* **Ketentuan:** Sama seperti Tahap 1, serah terima Tahap 2 mewajibkan konfirmasi dari Koordinator Booth sebagai pihak yang menyerahkan dan Bagian Keuangan BMTZ sebagai pihak yang menerima sebelum status transaksi ditetapkan `SELESAI` dan dana dinyatakan siap setor ke bank.

---

### Modul 2: Penyetoran Bank & Rekonsiliasi Mutasi Rekening

#### FR-05: Pencatatan Setoran Tunai ke Rekening Bank & Bukti Setor
* **Deskripsi:** Sistem harus menyediakan antarmuka bagi Bagian Keuangan BMTZ untuk mencatat penyetoran uang tunai hasil kas booth ke rekening bank resmi Baitulmal Tazkia beserta lampiran/referensi bukti setor.
* **Ketentuan:** Setiap catatan setoran bank wajib memuat identitas penyetor, rekening bank tujuan, tanggal dan waktu penyetoran, nominal setoran, referensi serah terima yang disetorkan, serta berkas bukti setor (format JPG, PNG, atau PDF maksimal 5 MB) dengan status awal `MENUNGGU_REKONSILIASI_MUTASI`.

#### FR-06: Pencocokan Setoran Bank dengan Mutasi Rekening
* **Deskripsi:** Sistem harus mengonsumsi baris mutasi rekening berupa setoran tunai yang disediakan oleh kelompok hulu (Kelompok Kanal Pembayaran Digital dan Settlement) dan mencocokkannya dengan catatan setoran bank yang telah diinput oleh Bagian Keuangan.
* **Ketentuan:** Kelompok 8 tidak mengimpor file mutasi rekening secara mandiri. Satu baris mutasi rekening yang sudah berstatus `TERCOCOKKAN` dengan suatu catatan setoran bank tidak boleh dicocokkan ulang ke setoran lain (sistem wajib menolak pencocokan ganda dengan status kesalahan `HTTP 422`), kecuali melalui mekanisme pembatalan/koreksi yang sah dan tercatat dalam *audit trail*.

---

### Modul 3: Penelusuran Selisih Kas & Jejak Audit Permanen

#### FR-07: Pencatatan, Penelusuran & Penyelesaian Selisih Kas
* **Deskripsi:** Sistem harus mencatat setiap selisih kas yang muncul pada tahap mana pun (baik saat pencocokan sesi booth, serah terima berjenjang, maupun pencocokan setoran bank) beserta pihak-pihak yang mengonfirmasi.
* **Ketentuan:** Catatan selisih kas dilarang keras dihapus dari sistem. Penelusuran selisih dilakukan dengan memperbarui status secara bertahap (`TERBUKA` -> `DALAM_PENELUSURAN` -> `SELESAI`) dan hanya dapat ditutup menjadi `SELESAI` apabila disertai keterangan penyelesaian tertulis serta identitas pelaku yang menetapkan penyelesaian.

#### FR-08: Jejak Audit (*Audit Trail*) Permanen & Ringkasan Rekonsiliasi
* **Deskripsi:** Sistem harus menyimpan jejak audit permanen atas seluruh aktivitas serah terima berjenjang, pencocokan mutasi bank, dan perubahan status selisih kas, serta menyajikan tampilan ringkasan rekonsiliasi bagi Bagian Keuangan dan Pimpinan/Auditor.
* **Ketentuan:** Log audit bersifat *append-only* (tidak dapat diubah atau dihapus melalui operasi aplikasi) dan wajib merekam status sebelum, status sesudah, keterangan perubahan, identitas aktor/pelaku, serta stempel waktu (*timestamp*) secara kronologis. Seluruh data pribadi spesifik dikelola sesuai ketentuan UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi.
