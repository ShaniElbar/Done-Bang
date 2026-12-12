# DoneBang — Task & Productivity Management Web App

**DoneBang** adalah aplikasi manajemen tugas (*to-do list* & *project management*) berbasis web yang dibangun menggunakan **Laravel 12**, **Tailwind CSS v4**, dan **Vite**. Aplikasi ini memudahkan pengguna untuk mengatur tugas harian (*Inbox*, *Today*, *Upcoming*), mengelompokkan tugas berdasarkan kategori/proyek (*Projects*), serta menyesuaikan tampilan aplikasi dengan berbagai pilihan tema.

---

## 🛠️ Teknologi yang Digunakan

* **Backend:** PHP ^8.2, Laravel 12
* **Frontend:** Blade Template, Tailwind CSS v4, Vite
* **Database:** MySQL (Laragon / XAMPP)
* **Autentikasi:** Laravel Auth & Google OAuth (Socialite)

---

## 📋 Prasyarat (Requirements)

Sebelum melakukan instalasi, pastikan perangkat Anda sudah terpasang:
1. **PHP >= 8.2** & **Composer**
2. **Node.js & NPM**
3. **Laragon** atau **XAMPP** (untuk menjalankan MySQL & Apache)
4. **Git**

---

## 🚀 Panduan Instalasi (Menggunakan MySQL)

Ikuti langkah-langkah berikut untuk menjalankan proyek ini di lingkungan lokal:

### 1. Clone Repository
```bash
git clone https://github.com/ShaniElbar/Done-Bang.git
cd shanielbar-done-bang
```

### 2. Nyalakan Service & Buat Database
1. Buka **Laragon** (klik **Start All**) atau **XAMPP Control Panel** (klik **Start** pada modul **Apache** dan **MySQL**).
2. Buka **phpMyAdmin** melalui browser (`http://localhost/phpmyadmin`) atau HeidiSQL.
3. Buat database baru dengan nama **`done_bang`** (gunakan *Collation* `utf8mb4_unicode_ci`).

### 3. Install Dependency & Siapkan File `.env`
Jalankan perintah berikut di terminal pada direktori root proyek:
```bash
composer install
npm install
copy .env.example .env
php artisan key:generate
```
*(Catatan: Jika menggunakan Git Bash, macOS, atau Linux, ganti perintah `copy` menjadi `cp`)*

### 4. Konfigurasi Database di `.env`
Buka file `.env`, cari bagian konfigurasi database (`DB_CONNECTION`), hapus tanda `#` pada baris yang dikomentari, dan sesuaikan menjadi:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=done_bang
DB_USERNAME=root
DB_PASSWORD=
```
*(Biarkan `DB_PASSWORD=` kosong apabila menggunakan pengaturan bawaan Laragon/XAMPP).*

### 5. Migrasi Database, Seeder Tema, & Storage Link
Jalankan perintah berikut secara berurutan untuk membuat tabel, mengisi data tema bawaan aplikasi, dan menghubungkan folder penyimpanan (*storage*):
```bash
php artisan migrate
php artisan db:seed --class=ThemeSeeder
php artisan storage:link
```

### 6. Jalankan Server Aplikasi
Anda dapat menjalankan server Laravel dan Vite secara bersamaan dengan satu perintah:
```bash
composer run dev
```
Atau jalankan secara terpisah menggunakan dua terminal:
* **Terminal 1 (Backend Laravel):**
  ```bash
  php artisan serve
  ```
* **Terminal 2 (Frontend Vite):**
  ```bash
  npm run dev
  ```

Setelah server aktif, buka browser dan akses **`http://127.0.0.1:8000`**.

---

## 🔑 Konfigurasi Opsional: Login dengan Google (OAuth)

Jika ingin mengaktifkan fitur **Login with Google**, tambahkan kredensial Google Cloud Console Anda ke dalam file `.env`:
```env
GOOGLE_CLIENT_ID=isi_client_id_anda
GOOGLE_CLIENT_SECRET=isi_client_secret_anda
GOOGLE_REDIRECT_URI=http://127.0.0.1:8000/auth/google/callback
```

---

## ⚠️ Catatan Penting (Troubleshooting)

### Error `404 Not Found` Setelah Registrasi Akun Baru
Pada `app/Http/Controllers/User/UserController.php`, halaman utama pengguna (*Inbox*, *Today*, *Upcoming*) memanggil query berikut:
```php
$categoryDetail = Category::where('user_id', $user->id)->firstOrFail();
```
Karena pengguna yang baru mendaftar belum memiliki data *Project/Category*, aplikasi akan menampilkan halaman `404 Not Found`. 

**Solusi:**
* Ubah `.firstOrFail()` menjadi `.first()` pada file `app/Http/Controllers/User/UserController.php` (dan sesuaikan pengecekan variabelnya di Blade jika null), **ATAU**
* Tambahkan minimal 1 baris data secara manual pada tabel `categories` untuk `user_id` yang bersangkutan melalui phpMyAdmin.
