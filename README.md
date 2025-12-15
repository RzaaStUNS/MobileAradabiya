UAS Pemrograman Mobile

Aplikasi ini dibangun untuk memenuhi tugas Ujian Akhir Semester (UAS) mata kuliah **Pemrograman Mobile**. Terdiri dari:
- **Frontend**: Flutter (mobile + web)
- **Backend**: Laravel API (RESTful)
- **Database**: MySQL (via XAMPP)

Fitur utama: **CRUD Menu** lengkap untuk admin, dengan tampilan modern dan responsif.

---

## 📂 Struktur Proyek
Flutter Mobile/
├── backend_ranu/ ← Laravel backend
└── flutter_tugas_uas_aradabiya/ ← Flutter frontend

---

## 🛠️ Prasyarat

Sebelum menjalankan, pastikan kamu sudah menginstal:

- [Flutter SDK](https://flutter.dev)
- [XAMPP](https://www.apachefriends.org) (atau MySQL + Apache lainnya)
- [Composer](https://getcomposer.org)
- [Git](https://git-scm.com)

> 💡 Pastikan **Apache dan MySQL di XAMPP sudah dijalankan**.

---

## 🚀 Cara Menjalankan Aplikasi

### 1. **Import Database**
- Buka **phpMyAdmin** (biasanya di `http://localhost/phpmyadmin`)
- Buat database baru bernama: `aradabiya`
- Import file SQL:  
  `flutter_tugas_uas_aradabiya/aradabiya.sql`

### 2. **Konfigurasi Laravel Backend**
Masuk ke folder backend:
```bash
cd backend_ranu
```
Salin file .env.example menjadi .env 
cp .env.example .env
Buka file .env, pastikan konfigurasi database sesuai:
DB_DATABASE=aradabiya
DB_USERNAME=root
DB_PASSWORD=
Install dependensi Laravel:
composer install
Generate application key:
php artisan key:generate
Jalankan Laravel dengan akses jaringan:
```
php artisan serve --host=0.0.0.0 --port=8000
```
⚠️ Jangan tutup terminal ini! Backend harus tetap berjalan.

Qwen3-Max
12:24 AM
Tentu, Rza! Berikut adalah README.md yang lengkap, jelas, dan indah untuk proyek UAS-mu. File ini akan membantu teman-temanmu menjalankan aplikasi Flutter + Laravel dengan lancar.

✅ Simpan sebagai: README.md di root folder proyek (satu level dengan flutter_tugas_uas_aradabiya/ dan backend_ranu/)
markdown
12345678910111213

## 📂 Struktur Proyek

Flutter Mobile/
├── backend_ranu/ ← Laravel backend
└── flutter_tugas_uas_aradabiya/ ← Flutter frontend

12345678910111213141516171819202122232425262728

---

## 🛠️ Prasyarat

Sebelum menjalankan, pastikan kamu sudah menginstal:

- [Flutter SDK](https://flutter.dev)
- [XAMPP](https://www.apachefriends.org) (atau MySQL + Apache lainnya)
- [Composer](https://getcomposer.org)

Salin file .env.example menjadi .env:
bash
1
Buka file .env, pastikan konfigurasi database sesuai:
env
123
DB_DATABASE=aradabiya
DB_USERNAME=root
DB_PASSWORD=
Install dependensi Laravel:
bash
1
Generate application key:
bash
1
php artisan key:generate
Jalankan Laravel dengan akses jaringan:
bash
1
⚠️ Jangan tutup terminal ini! Backend harus tetap berjalan.

3. Konfigurasi Flutter Frontend
Buka file:
flutter_tugas_uas_aradabiya/lib/services/api_config.dart
Ganti baseUrl dengan IP LAN laptop-mu:
```
class ApiConfig {
  // Ganti 192.168.x.x dengan IP-mu!
  static const String baseUrl = 'http://192.168.x.x:8000/api';
}
```
💡 Cek IP LAN:

Windows: Buka CMD → ketik ipconfig → cari IPv4 Address
Mac/Linux: Buka terminal → ketik ifconfig → cari inet di en0/wlan0
Jalankan Aplikasi Flutter

```
cd flutter_tugas_uas_aradabiya
flutter pub get
flutter run
```
Pilih perangkat: Chrome (untuk demo web) atau Android/iOS emulator
Login dengan akun admin:
Username: admin
Password: password
🔑 Akun Default

🧪 Catatan Penting
Aplikasi harus dijalankan di perangkat yang terhubung ke jaringan yang sama (karena pakai IP LAN).
Jika muncul error "Gagal memuat menu", pastikan:
Laravel masih berjalan (php artisan serve)
IP di api_config.dart benar
XAMPP (MySQL) aktif
Untuk demo di kelas, pastikan laptop terhubung ke Wi-Fi yang sama dengan proyektor/HP teman.
🎯 Fitur yang Diimplementasikan
✅ Login multi-role (admin, staff)
✅ Dashboard admin
✅ CRUD Menu lengkap (tanpa gambar)
✅ Validasi form
✅ Responsif di web & mobile
✅ Error handling
