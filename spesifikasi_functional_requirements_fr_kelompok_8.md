# DOKUMEN REKAYASA KEBUTUHAN PERANGKAT LUNAK
## FUNCTIONAL REQUIREMENTS (FR)
### SUBSISTEM PENDATAAN DAN VERIFIKASI PENERIMA MANFAAT (MUSTAHIK) — BAITULMAL TAZKIA (BMTZ)

| IDENTITAS DOKUMEN | KETERANGAN |
| :--- | :--- |
| **Nomor dokumen induk** | SKPL-BMTZ-K08-2026-v1.0 |
| **Versi** | 1.0 - Draf untuk validasi baseline |
| **Tanggal penyusunan** | 1 Desember 2026 |
| **Standar acuan** | ISO/IEC/IEEE 29148:2018 - Requirements Engineering |
| **Tim pengembang** | Kelompok 8 - Pendataan dan Verifikasi Penerima Manfaat |
| **Program studi** | Sistem Informasi, STMIK Tazkia |

> **Konvensi Penulisan:** Kata **“harus/wajib”** menyatakan persyaratan yang wajib dipenuhi; **“sebaiknya”** menyatakan rekomendasi; dan **“boleh”** menyatakan pilihan. Setiap kebutuhan fungsional diberi ID unik (`FR-01` s.d. `FR-06`), prioritas awal (*Must/Should/Could*), aktor terkait, kriteria penerimaan yang dapat diuji, serta keterkaitannya dengan aturan bisnis (`BR`), antarmuka (`IF`), dan kasus uji (`TC`) pada SRS `SKPL-BMTZ-K08-2026-v1.0`.

---

## 1. DAFTAR KEBUTUHAN FUNGSIONAL SISTEM

Kebutuhan berikut diturunkan dari hasil elisitasi Kelompok 8. Kriteria penerimaan dirumuskan agar setiap kebutuhan dapat diuji secara objektif dan dikonfirmasi saat *review baseline*:

| ID | Fitur | Pernyataan Kebutuhan | Kriteria Penerimaan | Prioritas |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01** | Registrasi & pendataan calon mustahik | Sistem harus menyediakan formulir pendataan calon penerima manfaat (nama lengkap, NIK 16 digit, No. KK, alamat, kontak, kategori pengajuan) dan menolak duplikasi NIK. | Data valid tersimpan dengan ID unik dan status `MENUNGGU_VERIFIKASI`; NIK duplikat ditolak dengan pesan jelas. | Must |
| **FR-02** | Unggah & validasi dokumen persyaratan | Sistem harus mendukung unggah dan pratinjau dokumen pendukung (KTP, KK, SKTM/Surat Rekomendasi) dalam format JPG/PNG/PDF maksimal 5 MB per berkas. | Berkas tersimpan aman dan terhubung ke profil mustahik; format tidak sah atau $> 5\text{ MB}$ ditolak. | Must |
| **FR-03** | Pencatatan survei lapangan & skoring | Sistem harus menyediakan formulir input hasil survei lapangan (kondisi rumah, tanggungan, penghasilan, foto lokasi) dan menghitung skor kelayakan secara otomatis. | Surveyor dapat menyimpan hasil survei beserta foto; total skor kelayakan terhitung sesuai bobot kriteria. | Must |
| **FR-04** | Verifikasi berjenjang & penetapan 8 Asnaf | Sistem harus menyediakan alur persetujuan verifikasi oleh Komite/Approver untuk menetapkan status `TERVERIFIKASI` atau `DITOLAK` serta memilih golongan 8 asnaf. | Status berubah sesuai keputusan; penetapan `TERVERIFIKASI` tanpa memilih golongan asnaf ditolak. | Must |
| **FR-05** | API validasi kelayakan mustahik | Sistem harus menyediakan endpoint `GET /api/v1/beneficiaries/{id}/eligibility` untuk memeriksa status aktif, kategori asnaf, dan masa berlaku verifikasi mustahik. | Mengembalikan HTTP 200 dengan status `ELIGIBLE` untuk mustahik aktif, atau `INELIGIBLE`/`EXPIRED` beserta alasannya. | Must |
| **FR-06** | Riwayat status (*audit trail*) & re-verifikasi | Sistem harus mencatat setiap perubahan profil penting dan status verifikasi dalam log historis (tidak ditimpa) serta mendukung pembaruan verifikasi berkala. | Riwayat mencatat status lama, status baru, alasan, pelaku, dan waktu perubahan secara permanen. | Must |

---

## 2. SPESIFIKASI DETAIL KEBUTUHAN FUNGSIONAL

### FR-01 — Registrasi & Pendataan Calon Mustahik (Pencegahan Duplikasi NIK)

| Atribut Spesifikasi | Keterangan |
| :--- | :--- |
| **Aktor / Pengguna Terkait** | Staf Pendataan / Admin Program |
| **Prioritas** | Must |
| **Ketertelusuran (RTM)** | BR-01, IF-04, REQ-01, TC-01 |
| **Pernyataan Kebutuhan** | Sistem harus menyediakan formulir pendataan calon penerima manfaat (perorangan maupun lembaga/keluarga) yang mencakup nama lengkap, NIK 16 digit, Nomor KK 16 digit, alamat domisili, nomor telepon, kategori pengajuan, serta usulan golongan asnaf, dan wajib menolak pendaftaran dengan NIK yang sudah terdaftar. |

**Kriteria Penerimaan & Perilaku Detail:**
* Staf pendataan mengisi biodata calon mustahik dan sistem melakukan pengecekan format serta keunikan NIK 16 digit secara *real-time* sebelum menyimpan.
* Jika NIK belum terdaftar (unik) dan seluruh atribut wajib valid, sistem menghasilkan `id_mustahik` (UUID) serta `kode_mustahik` (mis. `MST-2026-0001`) dan menyimpan profil dengan status awal `MENUNGGU_VERIFIKASI` (`HTTP 201 Created`).
* Jika NIK sudah terdaftar pada profil mustahik aktif atau dalam proses verifikasi, sistem menolak pengajuan (`HTTP 422` / `DUPLICATE_NIK`) dan menampilkan referensi ID/kode mustahik yang sudah ada.

---

### FR-02 — Unggah & Validasi Dokumen Persyaratan Administratif

| Atribut Spesifikasi | Keterangan |
| :--- | :--- |
| **Aktor / Pengguna Terkait** | Staf Pendataan / Admin Program |
| **Prioritas** | Must |
| **Ketertelusuran (RTM)** | IF-03, IF-04, REQ-02, TC-02 |
| **Pernyataan Kebutuhan** | Sistem harus mendukung pengunggahan, validasi format/ukuran, dan pratinjau dokumen pendukung administratif (KTP, Kartu Keluarga, Surat Keterangan Tidak Mampu/Surat Rekomendasi, dan foto kondisi rumah) dalam format JPG, PNG, atau PDF dengan ukuran maksimal 5 MB per berkas. |

**Kriteria Penerimaan & Perilaku Detail:**
* Berkas unggahan divalidasi berdasarkan *MIME type* (JPG/PNG/PDF) dan ukuran maksimal $5\text{ MB}$ di sisi server, diberi nama unik berbasis UUID agar tidak saling menimpa, dan disimpan pada penyimpanan terproteksi (`dokumen_mustahik`).
* Berkas yang melebihi $5\text{ MB}$ atau berformat di luar ketentuan ditolak dengan pesan kesalahan bahasa Indonesia yang jelas.
* Setiap jenis dokumen wajib ditandai status kelengkapannya (*Lengkap / Belum Lengkap / Tidak Valid*). Pengajuan tidak dapat diteruskan ke tahap penetapan akhir apabila dokumen wajib belum terpenuhi.

---

### FR-03 — Pencatatan Survei Lapangan & Skoring Kelayakan Otomatis

| Atribut Spesifikasi | Keterangan |
| :--- | :--- |
| **Aktor / Pengguna Terkait** | Petugas Survei Lapangan (Surveyor) |
| **Prioritas** | Must |
| **Ketertelusuran (RTM)** | ASM-02, NFR-04, REQ-03, TC-03 |
| **Pernyataan Kebutuhan** | Sistem harus menyediakan formulir input hasil survei lapangan (*fact-finding*) yang mencakup kondisi tempat tinggal, jumlah tanggungan, penghasilan per kapita keluarga, kondisi kesehatan/kerentanan, catatan fakta lapangan, dan unggahan foto lokasi, serta menghitung skor kelayakan secara otomatis. |

**Kriteria Penerimaan & Perilaku Detail:**
* Antarmuka survei lapangan responsif untuk perangkat seluler (lebar $\ge 360\text{ px}$ tanpa gulir horizontal) agar mudah diisi di lokasi kunjungan.
* Instrumen survei menghitung skor kelayakan (`skor_kelayakan`) secara objektif berdasarkan bobot kriteria yang dikonfigurasi pada lapisan *service* sebagai dasar rekomendasi bagi Komite Verifikasi.
* Hasil survei tersimpan pada entitas `survei_lapangan` (`POST /api/v1/beneficiaries/{id}/surveys`) beserta identitas surveyor, waktu kunjungan, dan dokumentasi foto.

---

### FR-04 — Verifikasi Berjenjang & Penetapan Golongan 8 Asnaf

| Atribut Spesifikasi | Keterangan |
| :--- | :--- |
| **Aktor / Pengguna Terkait** | Komite Verifikasi / Approver & DPS |
| **Prioritas** | Must |
| **Ketertelusuran (RTM)** | BR-02, BR-03, REQ-04, TC-04 |
| **Pernyataan Kebutuhan** | Sistem harus menyediakan alur persetujuan verifikasi berjenjang oleh Komite/Approver untuk meninjau profil, berkas, dan skor hasil survei, lalu menetapkan status `TERVERIFIKASI` atau `DITOLAK` serta memilih salah satu dari golongan 8 asnaf. |

**Kriteria Penerimaan & Perilaku Detail:**
* Panel verifikasi menampilkan perbandingan data profil, dokumen terlampir, dan hasil survei dalam satu layar.
* Penetapan status `TERVERIFIKASI` (`PATCH /api/v1/beneficiaries/{id}/verify`) wajib memilih satu dari 8 golongan asnaf sesuai syariah (`FAKIR`, `MISKIN`, `AMIL`, `MUALLAF`, `RIQAB`, `GHARIMIN`, `FISABILILLAH`, `IBNU_SABIL`) serta menetapkan masa berlaku verifikasi (`berlaku_hingga`); pengajuan tanpa pilihan golongan asnaf atau berkas wajib yang belum lengkap ditolak (`HTTP 422`).
* Keputusan penolakan (`DITOLAK`) wajib disertai catatan alasan tertulis agar dapat dipertanggungjawabkan kepada pemohon maupun pimpinan BMTZ.

---

### FR-05 — Layanan REST API Validasi Kelayakan Mustahik

| Atribut Spesifikasi | Keterangan |
| :--- | :--- |
| **Aktor / Pengguna Terkait** | Subsistem Penyaluran Bantuan (Kelompok Hilir) |
| **Prioritas** | Must |
| **Ketertelusuran (RTM)** | IF-01, NFR-01, NFR-02, REQ-05, TC-05 |
| **Pernyataan Kebutuhan** | Sistem harus menyediakan endpoint `GET /api/v1/beneficiaries/{id}/eligibility` terautentikasi Bearer Token/JWT bagi subsistem penyaluran bantuan untuk memeriksa status aktif, kategori golongan asnaf, skor kelayakan, dan masa berlaku verifikasi mustahik. |

**Kriteria Penerimaan & Perilaku Detail:**
* Endpoint merespons dalam waktu $\le 2$ detik pada kondisi jaringan normal dengan format JSON UTF-8 dan timestamp ISO 8601 (WIB `+07:00`).
* Mengembalikan `HTTP 200` dengan status `ELIGIBLE` beserta `golongan_asnaf` dan `berlaku_hingga` untuk mustahik berstatus `TERVERIFIKASI` yang masih dalam masa berlaku.
* Mengembalikan status `INELIGIBLE` atau `EXPIRED` disertai alasan penolakan yang konsisten apabila mustahik belum terverifikasi, ditolak, atau telah melewati tanggal `berlaku_hingga`.

---

### FR-06 — Pencatatan Riwayat Status (*Audit Trail*) & Re-Verifikasi Berkala

| Atribut Spesifikasi | Keterangan |
| :--- | :--- |
| **Aktor / Pengguna Terkait** | Sistem Otomatis, Komite Verifikasi, Manajemen / Auditor |
| **Prioritas** | Must |
| **Ketertelusuran (RTM)** | BR-04, NFR-03, REQ-06, TC-06 |
| **Pernyataan Kebutuhan** | Sistem harus mencatat setiap perubahan profil penting dan perubahan status verifikasi ke dalam log historis permanen (*append-only*) tanpa menimpa data sebelumnya, serta mendukung pembaruan verifikasi (re-verifikasi) secara berkala. |

**Kriteria Penerimaan & Perilaku Detail:**
* Setiap perubahan status verifikasi dijalankan dalam transaksi ACID dan menghasilkan entri baru pada tabel `riwayat_verifikasi` yang mencatat `status_sebelum`, `status_sesudah`, `catatan/alasan`, `id_aktor`, dan `waktu_ubah`.
* Catatan pada tabel `riwayat_verifikasi` bersifat imutabel (*append-only*) dan tidak boleh dihapus atau diubah melalui operasi aplikasi normal.
* Sistem menandai profil mustahik yang mendekati atau melewati tanggal `berlaku_hingga` menjadi `KEDALUWARSA` agar dapat dijadwalkan proses re-verifikasi berkala.

---

## 3. MATRIKS KETERTELUSURAN FUNCTIONAL REQUIREMENTS (FR)

| ID FR | ID REQ | Endpoint / Antarmuka Terkait | Aturan Bisnis & NFR | ID Test Case |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01** | REQ-01 | `POST /api/v1/beneficiaries` (IF-04) | BR-01, NFR-02 | TC-01 |
| **FR-02** | REQ-02 | Object Storage Dokumen (IF-03, IF-04) | NFR-02 | TC-02 |
| **FR-03** | REQ-03 | `POST /api/v1/beneficiaries/{id}/surveys` | ASM-02, NFR-04 | TC-03 |
| **FR-04** | REQ-04 | `PATCH /api/v1/beneficiaries/{id}/verify` | BR-02, BR-03, NFR-03 | TC-04 |
| **FR-05** | REQ-05 | `GET /api/v1/beneficiaries/{id}/eligibility` (IF-01) | NFR-01, NFR-02 | TC-05 |
| **FR-06** | REQ-06 | Tabel `riwayat_verifikasi` & Modul Re-verifikasi | BR-04, NFR-03 | TC-06 |