# Nexcosmic Image Hosting Dashboard

**Nexcosmic Image Hosting Dashboard** adalah sebuah sistem pengelolaan gambar berbasis _Native PHP_ yang dirancang secara khusus untuk memfasilitasi kebutuhan manajemen gambar struktur komik (Manga, Manhwa, dan Manhua). Sistem ini beroperasi serupa dengan layanan CDN (Content Delivery Network) privat yang mencakup fitur manajemen rilis, sistem komunikasi internal antar staf, pengelolaan peran pengguna (Role-Based Access Control), serta antarmuka (User Interface) berdesain modern dengan pendekatan _Glassmorphism_ dan opsi _Dark Mode_.

Sistem ini ditujukan bagi komunitas atau grup _scanlation_ yang memerlukan infrastruktur penyimpanan gambar (Image Hosting) terpusat, mandiri, dan andal, tanpa ketergantungan pada platform atau layanan pihak ketiga.

---

## ⚠️ Disclaimer

**Sistem ini (dan pengembangnya) tidak mendukung, mempromosikan, atau mendistribusikan konten komik ilegal maupun bajakan.**
Kode ini (oleh pengembangnya juga dapat diasosiasikan dengan sistem _Mangabox_) dikembangkan secara mandiri murni sebagai proyek eksperimental (Proof of Concept) dan portofolio pengembangan web (_karena sekadar ingin dibuat saja_). Segala bentuk penyalahgunaan sistem ini untuk kegiatan pelanggaran hak cipta sepenuhnya berada di luar tanggung jawab pembuat kode. Pengguna diharapkan untuk mematuhi regulasi dan hukum hak cipta yang berlaku di yurisdiksi masing-masing.

---

## Fitur Utama

Arsitektur sistem ini dibangun dengan mengedepankan fungsionalitas dan keamanan yang terorganisasi:

### 1. Arsitektur Native PHP MVC & Clean Routing

Dibangun di atas kerangka kerja _Model-View-Controller_ (MVC) berbasis PHP murni untuk mempertahankan efisiensi dan struktur kode yang sistematis. Aplikasi ini memanfaatkan _Front-Controller_ (`index.php`) terpusat dan instruksi _rewrite_ `.htaccess` untuk mengimplementasikan format _Clean URLs_ (contoh: `/login`, `/dashboard`, `/manga/judul-komik/1`).

### 2. Privasi Akses & Keamanan Sistem

- **Default Blank Interface**: Akses menuju tautan utama (`/`) direkayasa untuk mengembalikan tampilan halaman kosong. Strategi ini digunakan untuk menyembunyikan eksistensi antarmuka sistem dari publik; hanya personel yang memiliki otorisasi serta mengetahui URL kredensial yang dapat menjangkau halaman login.
- **Database Security**: Komunikasi dengan basis data MariaDB/MySQL telah sepenuhnya diimplementasikan melalui **PDO Prepared Statements** untuk mencegah ancaman eksekusi eksploit _SQL Injection_.
- **Otorisasi Berjenjang**: Menerapkan manajemen _session_ berbasis peran pengguna (Role) secara hierarkis, yang mencakup otorisasi `Administrator`, `Uploader`, dan `Checker`.

### 3. Modul Pemrosesan Gambar Lanjutan

- **Multi-Image Upload**: Mendukung unggahan massal dalam jumlah banyak secara konkuren per penomoran chapter.
- **Auto WebP Conversion**: Gambar dengan tipe MIME konvensional (JPG/PNG/JPEG) akan dikonversi dan disesuaikan rasionya secara otomatis menuju ekstensi `.webp` melalui manipulasi _GD Library_. Mekanisme ini terbukti menghemat alokasi kapasitas server antara 60% hingga 80% sekaligus mengoptimasi latensi transfer data (_Bandwidth_) bagi _end-user_.
- **Automasi Hierarki File**: Direktori objek gambar digital diklasifikasikan dan di-generate secara dinamis menggunakan pengalamatan folder berbasis parameter judul _manga_ dan _chapter_.

### 4. Modernisasi UI/UX (Responsivitas & Glassmorphism)

- **Glassmorphism Concept**: Implementasi _CSS variables_ lanjutan yang memadukan properti transparansi akrilik, kalkulasi _backdrop-filter_, serta pergerakan animasi asinkron guna membentuk tata letak _dashboard_ yang premium dan mutakhir.
- Tata letak sistem dikalkulasi menggunakan prinsip desain _Mobile First_, mengakomodasi penyesuaian rasio layar untuk berbagai perangkat (_Smartphone, Tablet, Desktop_).

### 5. Saluran Komunikasi Internal

Difasilitasi dengan fitur sistem pesan sinkron antar pekerja maupun administrator dalam bentuk saluran publik (_Global Chat_) serta saluran tertutup (_Private Message_). Dirancang untuk mempermudah jalur koordinasi pekerjaan harian (seperti staf _Checker_ yang memeriksa draf dari _Uploader_).

### 6. Dasbor Analitik

Modul visualisasi data yang menampilkan kalkulasi persentase dan statistik mengenai keseluruhan utilisasi kapasitas server (_Storage Capacity_), matriks metadata unggahan (keseluruhan seri Manga, perhitungan persentase Chapter, jumlah absolut objek gambar), serta pemantauan log aktivitas staf.

---

## Keunggulan Kode (Repository Value)

1. **Lightweight & High Performance**: Mengeliminasi probabilitas latensi waktu proses eksekusi kode (overhead) yang sering ditemukan pada framework monolitik besar (_contoh: Laravel, Symfony_). Kinerja dalam merender file skrip berjalan minimalis layaknya mikrolayanan (_microservice_), yang mana ini menjadikannya opsi krusial untuk implementasi _image resolver_.
2. **Production Ready**: Mengimplementasi praktik-praktik standar keamanan industri aplikasi web; berupa validasi tipe MIME terketat, pelucutan integritas skrip terhaap upaya intrusi Cross-Site Scripting (XSS), implementasi fungsi skalar BCRYPT untuk kriptografi [*password hashing*], dan perlindungan larangan pelacakan direktori di sisi server (_directory indexing_ / sub-directory mutability).
3. **Modularitas Struktural**: Penempatan komponen dependensi diatur dalam lingkungan terisolasi; logika transaksi ditangani secara otonom di direktori `controllers/`, perenderan lapisan tampilan murni diserahkan kepada berkas di dalam `views/`, lalu manajemen manipulasi _state_ (pemrosesan data mentah) dikalkulasi secara eksternal melalui modul `api/`. Ekspansi fitur tambahan bebas disisipkan tanpa mencemari sistem _core logic_.
4. **Purpose-Built Niche**: Tidak seperti repositori loker penyimpanan awan korporat komersil (_misal Nextcloud atau Pydio_), penentuan relasi antar tabel (Database Schema) difokuskan dan didedikasikan sepenuhnya untuk agresi struktur basis data rilis sebuah komik (pengelompokan konvensional terhadap _Slug_ Serial dan volume/nomor _Chapter_).

---

## Struktur Direktori

- `api/` - Endpoint logika sekunder, memfasilitasi eksekusi asinkronus (skripting manipulasi _upload_ ataupun translasi format _image buffer_).
- `assets/` - Repositori gaya (_Stylesheets/CSS_), skrip klien (_JavaScript_), fontasi, dan _vendor_ pihak ketiga.
- `controllers/` - Entitas pemroses pusat lalu lintas data (`DashboardController`, `MangaController`, `AuthController`, dll).
- `core/` - Entri inisialisasi basis data abstraktif PDO, dan berkas sentral pengelola utilitas fungsi pembantu (_Helpers_).
- `views/` - Representasi dokumen _HyperText_ struktural dan mesin integrasi injeksi skrip PHP UI.
- `uploads/` - Induk repositori _blob_ file-system yang bertugas menghimpun objek statis terkonversi berdasarkan arsitektur _routing_ folder dinamik.

---

## Petunjuk Instalasi

1. Verifikasi spesifikasi infrastruktur piranti lunak OS/Server telah menjalankan **PHP 7.4 (atau versi di atasnya)** dan instansiasi DBMS **MySQL/MariaDB**. Pastikan modul/ekstensi PHP berupa `PDO_MYSQL` dan `GD Library` dalam _state_ aktif.
2. Migrasikan struktur bagan relasional (_Schema_) pada fail pendamping `database.sql` ke dalam sistem administrasi basis data SQL anda (misal: _phpMyAdmin / DBeaver_).
3. Rekonsiliasi variabel pendefinisian akses autentikasi (_Database Name, Username, TCP Password_) yang didefinisikan secara internal di dalam fail `core/config.php`.
4. Otoritaskan hak izin akses mutasi berkas penuh (_Read, Write, Execute - CHMOD 775/777_) untuk lingkungan sub-folder terhadap direktori `uploads/` guna menghidari resistensi tulis _System I/O_.
5. Buka penjelajah web lalu inisialisasi sesi pada halaman _entry-point_, contoh pemanggilan absolut: `https://[namadomain-anda.com]/login` (Dalam environment _localhost_: `http://localhost/imgur.nexcosmic/login`).
6. **Kredensial Default:**
   - **Username**: `admin`
   - **Password**: `admin123` *(Sesuai *record* regulasi `INSERT` dari fail cadangan `database.sql` pertama kali).*

> **Catatan:** Laksanakan rekonfigurasi pergantian kata sandi secepatnya lewat tata kelola _Profile_ di panel dasbor Anda demi menegakkan integritas standar operasi keamanan pasca peletakan di ranah produksi (Live Server)!
