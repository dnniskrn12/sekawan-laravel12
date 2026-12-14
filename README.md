# SEKAWAN (Sistem Kepegawaian Non-ASN) - Laravel 12

<div align="center">
  <img src="https://img.shields.io/badge/Laravel-12.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel" style="margin-right: 8px;" />
  <img src="https://img.shields.io/badge/PHP-8.2+-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" style="margin-right: 8px;" />
  <img src="https://img.shields.io/badge/Blade-Engine-F05340?style=for-the-badge&logo=laravel&logoColor=white" alt="Blade" style="margin-right: 8px;" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License" style="margin-right: 8px;" />
</div>

---

### 📝 Deskripsi

**Sekawan Laravel 12** adalah aplikasi web modern berbasis framework Laravel yang dirancang untuk mengelola alur kerja organisasi secara efisien, terstruktur, dan aman. Berfokus pada pengelolaan multi-peran, sistem ini memfasilitasi interaksi data yang transparan antara Administrator, Pimpinan, dan Pengguna umum demi mewujudkan sistem operasional yang terintegrasi.

Dibangun dengan arsitektur MVC yang bersih dan memanfaatkan keunggulan Laravel Blade, repositori ini menghadirkan pengalaman antarmuka yang responsif, manajemen profil akun yang fleksibel, serta fondasi autentikasi komprehensif yang siap dikembangkan ke skala produksi perusahaan.

---

### ✨ Fitur Utama

*   🔑 **Autentikasi Multi-Peran Komprehensif**
    *   Mendukung pemisahan hak akses berbasis peran secara ketat (*Admin*, *Pimpinan*, dan *User*).
    *   Dilengkapi alur autentikasi lengkap: Register, Login, Email Verification, dan Reset Password.
*   📊 **Dashboard Khusus Admin & Pimpinan**
    *   Tampilan dasbor analitik dan kontrol khusus untuk peran `AdminController` dan `PimpinanController`.
    *   Kemudahan pemantauan performa dan eksekusi instruksi manajerial dalam satu tempat.
*   👤 **Manajemen Profil Terintegrasi**
    *   Modul `ProfileController` untuk pembaruan profil pengguna, kata sandi, dan preferensi akun.
    *   Validasi data sisi server yang kuat untuk menjaga integritas data pengguna.
*   🛡️ **Keamanan Tingkat Tinggi Bawaan Laravel**
    *   Proteksi CSRF bawaan, enkripsi password via bcrypt, serta sanitasi query database anti-SQL Injection.

---

### 🛠️ Tech Stack

*   🐘 **Backend Core:** PHP 8.2+
*   ⚡ **Framework:** Laravel 12
*   🎨 **Templating Engine:** Blade Template Engine
*   🗄️ **Database:** MySQL / PostgreSQL / MariaDB (Dukungan SQLite untuk pengujian)
*   📦 **Package Manager:** Composer (PHP) & NPM (Frontend Assets)
*   ⚙️ **Environment Tools:** Dotenv Configuration, Git Attributes & EditorConfig

---

### 🚀 Instalasi & Menjalankan

Ikuti panduan langkah-demi-langkah berikut untuk menjalankan proyek ini di lingkungan lokal Anda:

#### 1. Clone Repositori
```bash
git clone https://github.com/dnniskrn12/sekawan-laravel12
```

#### 2. Masuk ke Direktori Proyek
```bash
cd sekawan-laravel12
```

#### 3. Install Dependensi Proyek
Pastikan Composer dan NPM telah terpasang di perangkat Anda:
```bash
composer install
npm install
```

#### 4. Konfigurasi Environment & Database
Salin file environment dan sesuaikan kredensial database Anda:
```bash
cp .env.example .env
```
Generate application key:
```bash
php artisan key:generate
```
Jalankan migrasi database:
```bash
php artisan migrate
```

#### 5. Jalankan Proyek
Jalankan compiler aset frontend dan server lokal Laravel secara bersamaan:
```bash
# Terminal 1: Kompilasi aset
npm run dev

# Terminal 2: Jalankan web server lokal
php artisan serve
```
Buka browser dan akses aplikasi melalui `http://127.0.0.1:8000`.

---



## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
