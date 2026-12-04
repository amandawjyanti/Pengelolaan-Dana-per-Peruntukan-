# Dokumentasi Proyek: Serah Terima dan Setoran Kas Booth
### Kelompok 8 — Modul K6: Penerimaan Donasi Luring | Baitulmal Tazkia
**Program Studi Sistem Informasi — STMIK Tazkia (Tahun Akademik Gasal 2026/2027)**  
*Mata Kuliah: MISI.302–305 (Semester 3)*

---

## 📌 Ringkasan Informasi Proyek

Repositori ini merupakan **pusat dokumentasi proyek** bagi **Kelompok 8** dalam menganalisis dan merancang kebutuhan sistem **Serah Terima dan Setoran Kas Booth** untuk **Baitulmal Tazkia**, mengacu pada penyusunan ulang prioritas kebutuhan pada berita acara **BMT-KKS-001** tanggal **12 November 2026**.

| Atribut | Keterangan |
| :--- | :--- |
| **Kelompok** | Kelompok 8 |
| **Modul** | K6 — Penerimaan Donasi Luring |
| **Subsistem** | Serah Terima dan Setoran Kas Booth |
| **Pasangan Kelompok** | Kelompok 7 (*Penerimaan Donasi di Booth*) |
| **Gelombang *Go-Live*** | Gelombang 3 |
| **Bobot & Anggota** | Bobot ringkas, 3 orang |
| **Tim Portofolio (Semester 5)** | Tim 3 — Keuangan dan Kepatuhan (*Observability dan Operasi*, MISI.501, MISI.504, MISI.506) |

---

## 🎯 Lingkup Awal & Sumber Kebutuhan

Berdasarkan **Lembar Pendaftaran Kelompok dan Tim (Proyek Terintegrasi Baitulmal Tazkia)**, ruang lingkup awal subsistem **Serah Terima dan Setoran Kas Booth** meliputi:

1. **Serah Terima Uang Tunai Berjenjang**: Proses serah terima uang tunai secara berjenjang dari petugas *booth* kepada koordinator, lalu dari koordinator kepada bagian keuangan.
2. **Pencocokan Kas Fisik dengan Sesi *Booth***: Pencocokan uang tunai fisik dengan ringkasan penutupan sesi *booth*.
3. **Pencatatan Setoran & Rekonsiliasi Mutasi**: Pencatatan setoran ke rekening bank beserta bukti setornya, lalu pencocokan dengan baris mutasi rekening dari kelompok **Kanal Pembayaran Digital dan Settlement** (Kelompok 6).
4. **Penanganan Selisih Kas**: Pencatatan selisih kas beserta penelusuran dan penyelesaiannya.

### Asal Sumber Lingkup
* **BMT-KKS-001 (Modul K6)**: Modul Penerimaan Donasi Luring yang dikonfirmasi Baitulmal Tazkia.
* **Kebutuhan Implisit**: Pencocokan setoran dengan baris mutasi rekening dari **Kelompok 6** (*Kanal Pembayaran Digital dan Settlement*).

### Autentikasi & Hak Akses
* Seluruh subsistem menggunakan mekanisme *login* staf dengan **akun Google** dan **tabel peran milik subsistem masing-masing**.

---

## 🔗 Keterkaitan dengan Kelompok Lain

Dalam ekosistem Proyek Terintegrasi Baitulmal Tazkia, subsistem Kelompok 8 berinteraksi langsung dengan subsistem berikut:

* **Kelompok 7 — Penerimaan Donasi di Booth** *(Pasangan, Modul K6)*: Menghasilkan ringkasan penutupan sesi *booth* (jumlah donasi per metode pembayaran) sebagai dasar serah terima uang tunai.
* **Kelompok 6 — Kanal Pembayaran Digital dan Settlement** *(Modul K4)*: Menyediakan baris mutasi rekening bank Baitulmal Tazkia untuk dicocokkan dengan catatan setoran kas *booth*.
* **Kelompok 11 — Laporan Penghimpunan dan Tutup Periode** *(Modul K10)*: Memerlukan pernyataan bagian keuangan pada saat tutup periode bahwa uang tunai *booth* periode tersebut sudah disetor ke rekening, beserta selisih yang masih ditelusuri.

---

## 🏁 Tujuan Proyek

1. Mendokumentasikan analisis proses bisnis serah terima, verifikasi kas fisik, penyetoran ke bank, serta penanganan selisih kas *booth* beserta usulan perbaikannya.
2. Menyusun spesifikasi kebutuhan sistem (*Software Requirements Specification* - SRS) dan matriks keterlacakan kebutuhan (*Requirements Traceability Matrix* - RTM).
3. Mengidentifikasi pemangku kepentingan (*stakeholder*), analisis risiko, dan studi kelayakan.
4. Menjadi dokumen acuan resmi bagi tim pengembang sebelum fase implementasi dimulai.

---

## 📁 Struktur Folder Repositori

Saat ini repositori difokuskan untuk penyimpanan dokumen proyek. Struktur teknis kode sumber akan ditambahkan saat fase konstruksi dimulai:

```text
Serah Terima dan Setoran Kas Booth/
├── docs/             # Berisi seluruh dokumen proyek berformat Markdown (.md)
│                     # (Piagam Proyek, Stakeholder Register, SRS, RTM, Risk Register, dsb.)
├── CONTRIBUTING.md   # Aturan resmi kolaborasi Git, pembuatan branch, dan format .md
└── README.md         # Ringkasan informasi proyek Kelompok 8
```

---

## 👥 Tim & Pembagian Tugas (3 Orang — Bobot Ringkas)

Dokumen di dalam folder `docs/` disusun secara bertahap oleh anggota tim sesuai pembagian peran:
* **Business Analyst (BA)**: Memimpin elisitasi kebutuhan, pemetaan alur serah terima dan rekonsiliasi kas *booth*, serta penyusunan draf SRS dan RTM.
* **System Architect / Technical Lead**: Menyusun rancangan arsitektur sistem, integrasi data antar-subsistem (Kelompok 7, Kelompok 6, dan Kelompok 11), skema peran staf, dan dokumen teknis perancangan.
* **Project & Quality Lead**: Melengkapi Piagam Proyek, *stakeholder register*, *risk register*, studi kelayakan, dan skenario pengujian.

---

## 📖 Panduan Kolaborasi

Seluruh anggota tim yang akan membuat atau memperbarui dokumen diwajibkan membaca aturan kolaborasi pada file:  
👉 **[CONTRIBUTING.md](CONTRIBUTING.md)** (Memuat aturan *branch* masing-masing peran, standar penulisan file `.md`, serta alur *clone* dan *pull* dari *branch* `main`).
