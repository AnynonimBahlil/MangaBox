# Nexcosmic Image Hosting Dashboard

**Nexcosmic Image Hosting Dashboard** adalah sebuah sistem pengelolaan gambar berbasis Native PHP yang didesain secara khusus untuk kebutuhan web komik (Manhwa, Manhua, dan Manga). Sistem kerjanya mirip seperti Imgur atau penyedia CDN tertutup (private CDN), namun mencakup fitur manajemen Manga, Chapter, sistem Chat antar admin, pengelolaan Members (roles), serta UI (User Interface) yang kekinian dengan tema _Glassmorphism_ dan mode gelap (Dark Mode).

Sistem ini sangat cocok untuk grup _Scanlation_ atau komunitas komik yang butuh tempat penyimpanan gambar (Image Hosting) aman terpusat tanpa bergantung pada layanan eksternal.

---

## 🌟 Fitur Unggulan

Sistem ini dibangun dengan beberapa fitur utama yang sangat fungsional dan terorganisir:

### 1. 🚀 Native PHP MVC & Routing ("Pretty URLs")

Dibangun dengan struktur _Custom MVC (Model-View-Controller)_ Native agar program tetap ringan dan terstruktur rapi. Dilengkapi Front-Controller (`index.php`) dan konfigurasi `.htaccess` untuk menciptakan _Clean URLs_ (contoh: `/login`, `/dashboard`, `/manga/judul-komik/1`).

### 2. 🛡️ Keamanan & Privasi (Blank Homepage)

- Halaman utama (`/`) sengaja dikonfigurasi menampilan **Layar Putih Kosong (Blank Page)**. Tujuannya adalah menyembunyikan sistem administrasi dari public view; hanya admin yang mengetahui rute `/login` yang bisa mengaksesnya.
- Keamanan level database terjamin berkat penggunaan **PDO Prepared Statements** untuk mencegah eksploitasi SQL Injection.
- **Sistem Session & Role Base Access** (Administrator, Uploader, Checker).

### 3. 🖼️ Advanced Image Upload & WebP Conversion

- **Multi-Image Upload**: Mudah saat meng-upload puluhan bahkan ratusan gambar per-chapter komik secara langsung.
- **Auto WebP Conversion**: Gambar (JPG/PNG) otomatis dikonversi ke format `.webp` menggunakan GD Library. Hal ini sangat efektif menghemat ruang penyimpanan Server (Storage) hingga 60%-80% dan menghemat bandwidth pengguna.
- **Struktur Folder Otomatis**: Hasil unggahan secara otomatis di kelompokan berdasarkan _manga_ dan _chapter_.

### 4. 🎨 Modern UI/UX (Glassmorphism & Responsiveness)

- **Glassmorphism Design**: Tampilan antarmuka Dashboard dan Login Page yang sangat mewah bergaya akrilik (kaca transparan), bayangan yang halus, dan animasi yang mulus.
- Cocok untuk dibuka disemua device (**Mobile Responsive**).

### 5. 💬 Sistem Chat Internal

Terdapat fitur komunikasi langsung antar anggota staff/admin (Global Chat & Private Message). Fitur ini memperlancar kolaborasi internal (seperti Checker dan Uploader).

### 6. 📊 Dashboard Analytics

Memberikan statistik langsung tentang pemakaian ruang server (Storage Analytics), jumlah total Manga, Chapter, file gambar yang diunggah, serta aktivitas user/admin.

---

## 💎 Kenapa Kode/Repository Ini "Bagus"?

1. **Lightweight (Sangat Ringan)**: Karena menggunakan murni PHP Native 7.4+ tanpa bergantung pada framework besar seperti Laravel atau CodeIgniter. Performanya sangat cepat yang mana sangat dibutuhkan untuk server _Image Hosting_ untuk merender gambar secepat mungkin.
2. **Siap Dipakai (Production Ready)**: Kode sudah menangani best-practice umum keamanan seperti validasi mime-type upload, proteksi XSS pada tampilan data, password hashing berbasis BCRYPT, dan manajemen sub-direktori upload.
3. **Mudah Di-kustomisasi (Modular)**: Logika terpisah di `controllers/`, views terpisah di `views/`, dan asset (css/js) ada di `assets/`. Jika butuh mengubah tampilan atau menambah fitur, Anda tahu tepatnya dimana letak kodenya.
4. **Fokus pada Niche (Scanlation)**: Tidak seperti self-hosted drive biasa (seperti Nextcloud), fitur di repository ini langsung terfokus pada _Manga, Chapter_, dan _Roles_ sehingga cocok dipakai secara _plug-and-play_ oleh website baca komik lokal/internasional.

---

## 🛠️ Struktur Folder Singkat

- `api/` - Endpoint file pengumpulan logic proses di belakang layar (seperti script upload).
- `assets/` - Style CSS (contoh login.css style glassmorphism) dan file JS.
- `controllers/` - Otak dari aplikasi (DashboardController, MangaController, AuthController, dll).
- `core/` - File database konfig PDO & File sistem function dasar.
- `views/` - Render template UI html/php.
- `uploads/` - Lokasi berkas gambar yang tersimpan otomatis secara aman.

---

## 🚀 Cara Pemasangan (Instalasi)

1. Pastikan server web anda menggunakan PHP 7.4 atau terbaru beserta database MySQL/MariaDB. Jangan lupa mengaktifkan ektensi `php_pdo_mysql` dan `php_gd`.
2. Buka `database.sql` lalu import ke database phpMyAdmin anda.
3. Ubah settingan konfigurasi Database Anda di dalam file `core/config.php`
4. Pastikan folder server membolehkan hakakses tulis (Write Permission) terhadap `uploads/`.
5. Akses website anda melewati `{namadomainanda}/login` (untuk localhost bisa dengan `localhost/imgur.nexcosmic/login`).
6. **Default Login:**
   - **Username**: `admin`
   - **Password**: `admin123` _(Sesuai settingan insert di `database.sql` pertama kali atau buat akun admin baru)._

> **Catatan:** Jangan lupa ubah password via dashboard Profile setelah pertama kali login demi keamanan!
