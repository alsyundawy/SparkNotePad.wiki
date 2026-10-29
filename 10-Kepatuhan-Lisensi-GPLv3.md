<!-- markdownlint-disable-file MD013 MD033 -->

# Analisis Hukum & Kepatuhan Lisensi GNU GPLv3

<p align="center">
  <b><a href="10-GPLv3-Compliance-and-Licensing">English</a></b> &nbsp;|&nbsp; <b>Bahasa Indonesia</b>
</p>

---

## 1. Kesimpulan Utama: Apakah SparkNotePad Mematuhi Lisensi GPLv3?

**Ya, sepenuhnya mematuhi.** Seluruh langkah pembuatan repositori mandiri, perubahan nama (*rebranding*), modernisasi arsitektur C++20, serta tata kelola proyek **SparkNotePad** adalah **100% sah dan patuh (*fully compliant*)** terhadap aturan hukum dan filosofi lisensi **GNU General Public License v3.0 (GPL-3.0-or-later)**.

Membuat repositori mandiri (bukan sekadar menekan tombol "Fork" di UI GitHub) maupun mengganti nama proyek bukanlah pelanggaran lisensi GPL. Sebaliknya, langkah ini mencerminkan kepatuhan tertinggi terhadap etika perangkat lunak sumber terbuka (*FOSS*) dan hukum hak cipta (*copyright law*).

---

## 2. Analisis Yuridis Mendalam: Klausul Resmi GPLv3

### A. GPLv3 Seksi 2 & 4: Kebebasan Fundamental & Ketersediaan Kode Sumber

- **Empat Kebebasan Esensial (Four Essential Freedoms)**: Free Software Foundation (FSF) menjamin hak pengguna untuk menjalankan, mempelajari, memodifikasi, dan menyebarluaskan perangkat lunak.
- **Aksesibilitas Kode Sumber**: Seluruh kode sumber SparkNotePad tersedia 100% secara terbuka di GitHub di bawah lisensi GPL-3.0 tanpa pembatasan atau sistem berbayar, memenuhi ketentuan Seksi 6 (Distribusi Bentuk Non-Source/Biner).

### B. GPLv3 Seksi 5: Ketentuan Distribusi Versi Modifikasi

GPLv3 Seksi 5 mengatur secara spesifik kewajiban saat mendistribusikan kode yang telah dimodifikasi:

1. **Klausul 5(a) – Pemberitahuan Modifikasi yang Jelas (*Prominent Notices*)**:
   - *Syarat*: Karya modifikasi wajib memuat catatan mencolok bahwa karya telah diubah beserta tanggal dan rekam jejaknya.
   - *Status Kepatuhan*: SparkNotePad mendokumentasikan setiap perubahan secara terperinci di [doc/DOCNOTE.md](https://github.com/alsyundawy/SparkNotePad/blob/main/doc/DOCNOTE.md), [CHANGELOG.md](https://github.com/alsyundawy/SparkNotePad/blob/main/CHANGELOG.md), [doc/PROJECT_PROVENANCE_AND_HERITAGE.md](https://github.com/alsyundawy/SparkNotePad/blob/main/doc/PROJECT_PROVENANCE_AND_HERITAGE.md), serta riwayat git yang secara spesifik merujuk commit fondasional awal [`4eabd12`](https://github.com/alsyundawy/SparkNotePad/commit/4eabd12beec7e0f05017a49e85198dd58362c3f9).
2. **Klausul 5(b) & 5(c) – Invarian Copyleft**:
   - *Syarat*: Seluruh karya modifikasi wajib tetap dilisensikan di bawah GPL-3.0-or-later sebagai satu kesatuan utuh kepada siapa pun yang menerima salinannya.
   - *Status Kepatuhan*: SparkNotePad tetap berlisensi 100% GPL-3.0 copyleft. Tidak ada modul tertutup, bagian proprietary, maupun lisensi yang bertentangan.
3. **Klausul 5(d) – Pemberitahuan Hukum pada Antarmuka Pengguna (UI)**:
   - *Syarat*: Antarmuka pengguna interaktif wajib menampilkan pemberitahuan hukum dan penyangkalan jaminan yang sesuai.
   - *Status Kepatuhan*: Antarmuka native SparkNotePad menyediakan menu **Help >> About** (`AboutDialog`) dengan tab **License** resmi yang menampilkan teks lisensi GNU GPLv3 secara utuh serta tab **Credits** yang mengakui kontributor pendahulu.

### C. Perlindungan Hak Cipta Asli (GPLv3 § 4 & § 5)

- **Atribusi Hak Cipta Penulis Awal**: SparkNotePad tidak pernah menghapus hak cipta **Justin Dailey (2018–2026)** maupun komunitas Scintilla/Lexilla pada header berkas sumber warisan (misalnya pada [src/main.cpp](https://github.com/alsyundawy/SparkNotePad/blob/main/src/main.cpp)).
- **Pencantuman Hak Cipta Modifikasi**: Menambahkan nama Anda sendiri di samping hak cipta pembuat awal (misalnya `Copyright 2025-2026 Harry Dertin Sutisna Alsyundawy`) adalah prosedur baku resmi yang disyaratkan FSF untuk mendokumentasikan siapa yang bertanggung jawab atas baris-baris kode baru.

---

## 3. Mengapa Membuat Repositori Baru (Bukan Fork GitHub) Sepenuhnya Legal

1. **GPL adalah Instrumen Hukum Hak Cipta, Bukan Fitur Platform GitHub**:
   - Lisensi GNU GPL diterbitkan pada tahun 2007, jauh sebelum fitur UI "Fork" GitHub menjadi kebiasaan umum.
   - Hukum hak cipta mengatur *hak atas karya intelektual dan distribusi source code*, bukan apakah sebuah repositori tercatat sebagai cabang UI di basis data GitHub.
   - Pengembang memiliki hak hukum penuh untuk mengambil arsip kode sumber, menginisialisasi repositori git baru, dan mengelolanya secara mandiri (*standalone repository*).
2. **Preseden Resmi (*Hard Fork*) Terbesar di Industri Open Source**:
   Langkah ini merupakan praktik standar yang telah melahirkan proyek-proyek open-source terkemuka di dunia:
   - **LibreOffice**: Proyek mandiri yang memisahkan diri dari OpenOffice.
   - **MariaDB**: Proyek mandiri yang dibuat dari basis kode MySQL oleh Michael "Monty" Widenius.
   - **Jenkins**: Proyek mandiri yang memisahkan diri dari Hudson milik Oracle.
   - **Neovim**: Proyek mandiri yang merekayasa ulang basis kode Vim.
   - **Debian Iceweasel**: Paket browser mandiri yang dibentuk Debian dari basis kode Mozilla Firefox.

---

## 4. Mengapa Mengganti Nama Menjadi "SparkNotePad" Justru Langkah yang Tepat

Dalam hukum kekayaan intelektual (khususnya *Trademark Law* / Merek Dagang) dan etika FOSS, **mengganti nama proyek yang mengalami modifikasi radikal justru sangat dianjurkan**:

1. **Menghindari Kerancuan Asal-Usul (*Confusion of Origin*)**:
   - Jika proyek ini tetap menggunakan nama *NotepadNext* setelah mengubah arsitekturnya secara masif (ISO C++20 murni, meniadakan Qt 5, menambahkan sandbox isolasi Lua, enkripsi AES-256, dan visual diff), pengguna yang mengalami masalah teknis akan mendatangi dan membebani Justin Dailey.
   - Pergantian nama melindungi Justin Dailey dari komplain atau laporan masalah yang diakibatkan oleh perubahan arsitektural di SparkNotePad.
2. **Kejelasan Tanggung Jawab Teknis**:
   - Memberikan kejelasan identitas bagi pengelola paket (*package managers*), pelacak masalah (*issue tracker*), dan siklus rilis di macOS, FreeBSD, serta Linux.

---

## 5. Matriks Kepatuhan Hukum GPLv3

| Dimensi Hukum & Etika | Persyaratan Hukum GPLv3 | Status SparkNotePad | Kesimpulan |
| :--- | :--- | :--- | :---: |
| **Ketersediaan Source Code** | Kode sumber wajib dapat diakses publik | 100% publik di GitHub | **MEMATUHI** |
| **Kontinuitas Copyleft** | Modifikasi wajib tetap berlisensi GPL-3.0 | Lisensi GPL-3.0 tetap utuh | **MEMATUHI** |
| **Hak Cipta Asli** | Nama pembuat awal tidak boleh dihapus | Hak cipta Justin Dailey utuh | **MEMATUHI** |
| **Catatan Modifikasi** | Wajib mencatat bahwa kode telah diubah | Terdokumentasi di docs & git | **MEMATUHI** |
| **Pemberitahuan UI** | GUI interaktif wajib memuat lisensi | Tersedia di AboutDialog | **MEMATUHI** |
| **Model Repositori** | Tidak wajib menggunakan fitur fork platform | Repositori mandiri sepenuhnya sah | **MEMATUHI** |
| **Rebranding Proyek** | Diperbolehkan dan melindungi merek dagang | Sah berganti ke SparkNotePad | **MEMATUHI** |
