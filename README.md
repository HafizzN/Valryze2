# Valryze HR Portal

Sistem manajemen SDM dan presensi digital untuk perusahaan, terdiri dari portal web (Laravel) dan aplikasi mobile (Flutter) yang memakai data yang sama.

Valryze menyatukan presensi, shift, cuti, izin, lembur, payroll, surat, dan laporan dalam satu sistem, dengan alur persetujuan dan hak akses sesuai peran.

<!-- Tambahkan 2 sampai 4 screenshot di sini, misalnya:
![Dashboard](docs/dashboard.png)
![Presensi mobile](docs/mobile-check-in.png)
-->

## Fitur utama

**Presensi**
- Check-in dan check-out dengan foto dan lokasi GPS, lewat web atau aplikasi mobile
- Validasi radius lokasi kantor (geofencing) dengan rumus Haversine
- Pemeriksaan indikasi GPS palsu di server
- Shift kerja, keterlambatan, dan pulang lebih awal

**Pengajuan dan persetujuan**
- Pengajuan cuti, izin, dan lembur
- Persetujuan berjenjang untuk cuti dan lembur: manager divisi, lalu HRD
- Persetujuan satu tahap untuk izin
- Penambahan jatah cuti otomatis setiap bulan

**Administrasi SDM**
- Data karyawan, divisi, jabatan, shift, dan lokasi kantor
- Pengaturan gaji pokok, tunjangan, potongan BPJS, dan pajak
- Surat, dokumen perusahaan, pengumuman, dan kalender hari libur

**Laporan dan pengawasan**
- Laporan kehadiran, keterlambatan, cuti, izin, dan sebaran lokasi presensi
- Ekspor laporan kehadiran ke PDF dan Excel
- Log aktivitas pengguna untuk audit

**Notifikasi**
- Notifikasi di aplikasi dan push notification lewat Firebase Cloud Messaging
- Pengingat presensi dan ulang tahun terjadwal

## Peran pengguna

| Peran | Akses utama |
| --- | --- |
| Super Admin | Seluruh fitur, termasuk pengaturan perusahaan, pengguna, dan log audit |
| HRD | Data karyawan, master data, payroll, laporan, dan persetujuan akhir |
| Manager | Presensi tim, laporan, payroll, dan persetujuan tahap pertama untuk divisinya |
| Karyawan | Presensi, pengajuan, riwayat, dan dokumen |

## Alur persetujuan cuti

```mermaid
flowchart LR
    A[Karyawan mengajukan] --> B{Manager}
    B -->|Setuju| C{HRD}
    B -->|Tolak| E[Ditolak]
    C -->|Setuju| D[Disetujui dan tercatat di presensi]
    C -->|Tolak| E
```

HRD dan Super Admin juga dapat menyetujui pengajuan secara langsung.

## Teknologi

| Bagian | Teknologi |
| --- | --- |
| Backend dan API | PHP 8.2+, Laravel 12, Spatie Laravel Permission |
| Web | Blade, Tailwind CSS, Alpine.js, Vite |
| Mobile | Flutter (Dart) |
| Database | MySQL |
| Laporan | Laravel DomPDF, Laravel Excel |
| Pengujian | PHPUnit |

## Menjalankan di komputer lokal

Yang dibutuhkan: PHP 8.2+, Composer, Node.js, dan MySQL.

```bash
git clone https://github.com/HafizzN/Valryze2.git
cd Valryze2
composer install
npm install
cp .env.example .env
php artisan key:generate
```

Buat database kosong, lalu sesuaikan `.env`. File contohnya memakai pengaturan production, jadi ubah nilai berikut untuk pemakaian lokal:

```dotenv
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000
SESSION_SECURE_COOKIE=false

DB_DATABASE=valryze
DB_USERNAME=nama_user_database
DB_PASSWORD=password_database
```

Siapkan database dan jalankan aplikasi:

```bash
php artisan migrate --seed
php artisan storage:link
composer run dev
```

Buka http://localhost:8000. Akun contoh untuk setiap peran dibuat oleh `database/seeders/DatabaseSeeder.php`. Akun itu hanya untuk pengembangan, jadi ganti password-nya sebelum aplikasi dipasang di server.

Untuk menjalankan tugas terjadwal secara lokal:

```bash
php artisan schedule:work
```

### Aplikasi mobile

Ubah `baseUrl` di `mobile/lib/services/api_service.dart` ke alamat API Anda, lalu:

```bash
cd mobile
flutter pub get
flutter run
```

Push notification memerlukan proyek Firebase sendiri. Simpan kredensialnya di variabel `FIREBASE_CREDENTIALS` atau di `storage/app/firebase-service-account.json`, dan jangan masukkan ke Git.

## Pengujian

```bash
php artisan test
```

Pengujian mencakup autentikasi, presensi (web dan API), cuti, izin, lembur, payroll, laporan, kalender, dan notifikasi.

## Struktur proyek

```text
app/Http/Controllers/       Logika portal web
app/Http/Controllers/Api/   API untuk aplikasi mobile
app/Services/               Geofencing, watermark foto, dan push notification
app/Console/Commands/       Tugas terjadwal
database/                   Migrasi dan data contoh
mobile/                     Aplikasi Flutter
tests/                      Pengujian otomatis
```

Panduan penggunaan lengkap tersedia di [BUKU_PANDUAN.md](BUKU_PANDUAN.md).

## Pembuat

Hafizul Hanif, mahasiswa S-1 Bisnis Digital, Universitas Negeri Padang
[GitHub](https://github.com/HafizzN) | [LinkedIn](https://www.linkedin.com/in/hafizul-hanif-0a51b1289)
