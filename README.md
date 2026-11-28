
<!-- BANNER UTAMA -->

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:211B35,50:71539D,100:B49AD8&height=230&section=header&text=Meal%20Plan&fontSize=55&fontColor=FFFFFF&fontAlignY=35&desc=Sistem%20Perencanaan%20Pola%20Makan%20Sehat&descSize=19&descAlignY=57" alt="Banner Meal Plan"/>
</p>

<h3 align="center">
  Sistem Perencanaan Pola Makan Sehat
</h3>

<p align="center">
  Aplikasi Web • Manajemen Nutrisi • Perencanaan Makan • REST API
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white"/>
  <img src="https://img.shields.io/badge/PHP-8.3-777BB4?style=for-the-badge&logo=php&logoColor=white"/>
  <img src="https://img.shields.io/badge/Filament-3-FDAE4B?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Livewire-3-4E56A6?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Proyek-Capstone%20Project-71539D?style=flat-square"/>
  <img src="https://img.shields.io/badge/Deployment-Pernah%20Dideploy-9575CD?style=flat-square"/>
  <img src="https://img.shields.io/badge/Tahun-2026-71539D?style=flat-square"/>
</p>

<p align="center">
  <a href="#tentang-proyek">Tentang Proyek</a> •
  <a href="#fitur-utama">Fitur</a> •
  <a href="#teknologi-yang-digunakan">Teknologi</a> •
  <a href="#arsitektur-sistem">Arsitektur</a> •
  <a href="#tampilan-aplikasi">Tampilan</a> •
  <a href="#instalasi-lokal">Instalasi</a>
</p>

---

## Tentang Proyek

**Meal Plan (Sistem Pola Makan Sehat)** merupakan aplikasi berbasis web yang dirancang untuk membantu pengguna mengelola kebutuhan nutrisi, menyusun rencana makan harian, memantau konsumsi makanan, serta mengatur daftar belanja dalam satu sistem yang terintegrasi.

Aplikasi ini menghitung estimasi kebutuhan kalori harian berdasarkan data tubuh dan tingkat aktivitas pengguna dengan menggunakan persamaan Harris-Benedict revisi.

Proyek ini dikembangkan sebagai Capstone Project di Universitas Esa Unggul dengan menerapkan konsep pengembangan perangkat lunak, perancangan sistem informasi, pengelolaan basis data, autentikasi pengguna, serta deployment berbasis container.

### Tujuan Pengembangan

- Mempermudah pengguna dalam merencanakan pola makan sehari-hari.
- Memberikan estimasi kebutuhan kalori berdasarkan kondisi tubuh pengguna.
- Membantu pengguna memantau konsumsi makanan dan asupan nutrisi.
- Mengintegrasikan rencana makan dengan pengelolaan daftar belanja.
- Menyediakan sistem pengelolaan data melalui panel administrator.
- Mendukung pengembangan dan integrasi aplikasi melalui REST API.

---

## Fitur Utama

### 01. Autentikasi dan Profil Pengguna

- Registrasi akun menggunakan email dan kata sandi.
- Login dan logout pengguna.
- Autentikasi Google apabila konfigurasi OAuth tersedia.
- Pengelolaan informasi profil pengguna.
- Pengelolaan usia, jenis kelamin, tinggi badan, dan berat badan.
- Pengaturan tingkat aktivitas pengguna.
- Perubahan kata sandi.
- Pembatasan akses berdasarkan peran dan kepemilikan data.

### 02. Dashboard Pengguna

- Menampilkan estimasi kebutuhan kalori harian.
- Menampilkan jumlah kalori yang telah dikonsumsi.
- Menampilkan sisa atau kelebihan kalori.
- Ringkasan konsumsi protein, karbohidrat, dan lemak.
- Menampilkan jadwal makan harian.
- Menampilkan status konsumsi makanan.
- Ringkasan makanan tambahan.
- Rekomendasi menu makanan sehat.

### 03. Koleksi Makanan

- Pencarian makanan berdasarkan nama atau deskripsi.
- Penyaringan berdasarkan kategori dan jenis makanan.
- Pengelolaan makanan pribadi, publik, dan rekomendasi.
- Informasi kalori, protein, karbohidrat, dan lemak.
- Informasi porsi dan deskripsi makanan.
- Penambahan, pembaruan, dan penghapusan makanan pribadi.
- Penambahan makanan langsung ke rencana makan.
- Pengelolaan gambar makanan global oleh administrator.

### 04. Perencanaan Makan

- Penyusunan rencana makan berdasarkan tanggal.
- Pembagian waktu makan menjadi sarapan, makan siang, makan malam, dan cemilan.
- Pemilihan makanan berdasarkan koleksi yang tersedia.
- Pengaturan jumlah porsi makanan.
- Penambahan catatan pada setiap menu.
- Penandaan status makanan sudah atau belum dikonsumsi.
- Perhitungan total kalori secara otomatis.
- Perbandingan total kalori dengan target harian.
- Penghapusan item makanan atau seluruh rencana pada tanggal tertentu.

### 05. Pencatatan Makanan Tambahan

- Pencatatan makanan yang dikonsumsi di luar rencana makan.
- Pengaturan tanggal, waktu makan, dan jumlah porsi.
- Pencatatan kalori, protein, karbohidrat, dan lemak.
- Pembaruan otomatis pada ringkasan konsumsi harian.
- Penyimpanan makanan tambahan ke koleksi pribadi.

### 06. Pengelolaan Daftar Belanja

- Penambahan, perubahan, dan penghapusan item belanja.
- Pencarian dan penyaringan item.
- Pengaturan jumlah, satuan, kategori, dan catatan.
- Pencatatan informasi nutrisi makanan.
- Penandaan status sudah atau belum dibeli.
- Pengelompokan item berdasarkan kategori.
- Pembersihan item belanja yang telah selesai.
- Integrasi item makanan yang telah dibeli dengan rencana makan.

### 07. Panel Administrator

Panel administrator dikembangkan menggunakan Filament untuk mempermudah pengelolaan data aplikasi.

Fitur administrator meliputi:

- Pengelolaan pengguna.
- Pengelolaan peran dan hak akses.
- Pengelolaan kategori makanan.
- Pengelolaan data makanan.
- Pengelolaan makanan publik dan rekomendasi.
- Pengelolaan bahan makanan.
- Pengelolaan rencana dan detail rencana makan.
- Pengelolaan daftar belanja.
- Pengaturan nama dan subjudul website.
- Pengelolaan logo website.
- Pengaturan latar belakang halaman autentikasi.
- Pengelolaan gambar makanan global.
- Pemantauan catatan aktivitas.

### 08. REST API dan Integrasi

- Autentikasi berbasis token menggunakan Laravel Sanctum.
- Penyediaan layanan API untuk sumber daya Filament.
- Dokumentasi endpoint menggunakan Scramble.
- Mendukung pengembangan dan integrasi aplikasi lebih lanjut.

---

## Aktor dan Hak Akses

| Aktor | Hak Akses |
| :--- | :--- |
| Pengguna | Mengelola profil, data tubuh, koleksi makanan, rencana makan, konsumsi harian, makanan tambahan, dan daftar belanja. |
| Administrator | Mengelola pengguna, peran, izin, kategori makanan, rekomendasi, data aplikasi, dan pengaturan website. |

Sistem menerapkan pembatasan akses berdasarkan peran, izin, dan kepemilikan data masing-masing pengguna.

---

## Teknologi yang Digunakan

<p align="center">
  <img src="https://skillicons.dev/icons?i=laravel,php,html,css,mysql,docker,nginx,git,github,vscode&perline=10"/>
</p>

| Komponen | Teknologi |
| :--- | :--- |
| Framework Backend | Laravel 12 |
| Bahasa Pemrograman | PHP 8.3 |
| Antarmuka Pengguna | Blade dan Livewire 3 |
| Panel Administrator | Filament v3 |
| Pengelolaan Hak Akses | Filament Shield |
| Basis Data | MariaDB |
| Object-Relational Mapping | Eloquent ORM |
| Autentikasi API | Laravel Sanctum |
| Dokumentasi API | Scramble |
| Layanan API | Rupadana Filament API Service |
| Web Server | Nginx |
| Lingkungan Pengembangan | Docker dan Docker Compose |
| Version Control | Git dan GitHub |
| Deployment Sebelumnya | Virtual Private Server (VPS) |
| Perhitungan Kalori | Persamaan Harris-Benedict Revisi |

---

## Arsitektur Sistem

```mermaid
flowchart TD
    A[Pengguna] --> C[Nginx Web Server]
    B[Administrator] --> C

    C --> D[Blade dan Livewire]
    C --> E[Panel Filament]

    D --> F[Laravel Application]
    E --> F

    F --> G[Autentikasi dan Otorisasi]
    F --> H[Perhitungan Kalori]
    F --> I[Pengelolaan Makanan dan Nutrisi]
    F --> J[REST API]

    G --> K[Eloquent ORM]
    H --> K
    I --> K
    J --> K

    K --> L[(MariaDB Database)]
```

Aplikasi menggunakan Docker untuk menjalankan layanan PHP, Nginx, dan MariaDB dalam lingkungan pengembangan yang terintegrasi.

### Alur Kerja Sistem

1. Pengguna melakukan registrasi atau login.
2. Pengguna melengkapi informasi profil dan data tubuh.
3. Sistem menghitung estimasi kebutuhan kalori harian.
4. Pengguna memilih makanan dan menyusun rencana makan.
5. Sistem menghitung total kalori dan informasi nutrisi.
6. Pengguna mencatat konsumsi makanan harian.
7. Sistem memperbarui ringkasan pada dashboard.
8. Pengguna dapat mengelola kebutuhan belanja makanan.

---

## Tampilan Aplikasi

Bagian ini menampilkan antarmuka dan hasil pengembangan aplikasi Meal Plan.

| Halaman | Keterangan |
| :--- | :--- |
| Login dan Registrasi | Antarmuka autentikasi pengguna. |
| Dashboard | Ringkasan kebutuhan kalori dan konsumsi harian. |
| Koleksi Makanan | Pengelolaan makanan dan informasi nutrisi. |
| Rencana Makan | Penyusunan jadwal makan harian. |
| Makanan Tambahan | Pencatatan konsumsi di luar rencana makan. |
| Daftar Belanja | Pengelolaan kebutuhan belanja makanan. |
| Profil Pengguna | Pengelolaan informasi pribadi dan data tubuh. |
| Panel Administrator | Pengelolaan seluruh data aplikasi. |

Dokumentasi visual aplikasi akan ditambahkan melalui tangkapan layar asli dari hasil pengembangan.

<!--
Aktifkan bagian berikut setelah screenshot berhasil diunggah.

### Halaman Login

![Halaman Login](docs/screenshots/login.png)

### Halaman Registrasi

![Halaman Registrasi](docs/screenshots/register.png)

### Dashboard Pengguna

![Dashboard](docs/screenshots/dashboard.png)

### Koleksi Makanan

![Koleksi Makanan](docs/screenshots/makanan.png)

### Rencana Makan

![Rencana Makan](docs/screenshots/meal-plan.png)

### Makanan Tambahan

![Makanan Tambahan](docs/screenshots/makanan-tambahan.png)

### Daftar Belanja

![Daftar Belanja](docs/screenshots/daftar-belanja.png)

### Profil Pengguna

![Profil Pengguna](docs/screenshots/profil.png)

### Panel Administrator

![Panel Administrator](docs/screenshots/admin-panel.png)
-->

---

## Struktur Proyek

```text
meal-plan-web-app/
├── db/
├── docs/
├── nginx/
├── php/
├── src/
│   ├── app/
│   │   ├── Filament/
│   │   ├── Http/
│   │   ├── Livewire/
│   │   ├── Models/
│   │   ├── Policies/
│   │   └── Providers/
│   ├── bootstrap/
│   ├── config/
│   ├── database/
│   │   ├── migrations/
│   │   └── seeders/
│   ├── public/
│   ├── resources/
│   │   └── views/
│   ├── routes/
│   ├── storage/
│   ├── tests/
│   ├── artisan
│   ├── composer.json
│   └── package.json
├── .gitignore
├── docker-compose.yml
└── README.md
```

---

## Persyaratan Sistem

Sebelum menjalankan aplikasi pada lingkungan pengembangan baru, pastikan perangkat memiliki:

- Git.
- Docker Desktop atau Docker Engine.
- Docker Compose.
- Node.js dan npm.
- Browser modern.
- Sertifikat SSL lokal untuk konfigurasi HTTPS.

PHP dan Composer dapat dijalankan melalui container Docker sehingga tidak wajib dipasang langsung pada perangkat.

---

## Instalasi Lokal

> Panduan berikut ditujukan untuk instalasi baru. Jangan mengganti APP_KEY, menimpa konfigurasi lingkungan, atau melakukan reset database pada aplikasi yang sudah berjalan.

### 1. Clone Repository

```bash
git clone https://github.com/adeliarizkycantika/meal-plan-web-app.git

cd meal-plan-web-app
```

Akses repository diperlukan apabila repository masih bersifat Private.

### 2. Konfigurasi Lingkungan

Untuk instalasi baru, salin file konfigurasi contoh.

```bash
cp src/.env.example src/.env
```

Sesuaikan konfigurasi aplikasi, basis data, email, dan Google OAuth apabila digunakan.

### 3. Konfigurasi HTTPS Lokal

Aplikasi menggunakan domain lokal berikut:

```text
https://project.test
```

Buat sertifikat SSL dan private key secara mandiri menggunakan perangkat seperti mkcert.

Pastikan konfigurasi hostname dan lokasi sertifikat sesuai dengan pengaturan Nginx.

Jangan menggunakan private key yang sebelumnya pernah terpublikasi.

### 4. Menjalankan Docker

```bash
docker compose up -d --build
```

### 5. Instalasi Dependensi PHP

```bash
docker compose exec php composer install
```

### 6. Inisialisasi Laravel

Khusus instalasi baru yang belum memiliki APP_KEY:

```bash
docker compose exec php php artisan key:generate
```

Jalankan migrasi dan seeder hanya pada basis data pengembangan yang sesuai.

```bash
docker compose exec php php artisan migrate --seed
```

### 7. Konfigurasi Storage

```bash
docker compose exec php php artisan storage:link
```

### 8. Instalasi Aset Frontend

```bash
cd src

npm install

npm run build

cd ..
```

### 9. Membersihkan Cache Aplikasi

```bash
docker compose exec php php artisan optimize:clear
```

### 10. Memeriksa Status Container

```bash
docker compose ps
```

---

## Konfigurasi Lingkungan

Konfigurasi utama aplikasi berada pada:

```text
src/.env
```

Berikut merupakan contoh variabel konfigurasi yang diperlukan.

```dotenv
APP_NAME="Meal Plan"
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=https://project.test

DB_CONNECTION=mariadb
DB_HOST=db
DB_PORT=3306
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=
```

Konfigurasi tambahan untuk autentikasi Google:

```dotenv
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=
```

Konfigurasi layanan email:

```dotenv
MAIL_MAILER=
MAIL_HOST=
MAIL_PORT=
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=
MAIL_FROM_ADDRESS=
MAIL_FROM_NAME="${APP_NAME}"
```

Jangan memublikasikan konfigurasi asli, password, token, API key, maupun kredensial lainnya ke repository.

---

## Akses Panel Administrator

Panel administrator menggunakan Filament dengan pembatasan akses berdasarkan peran dan izin.

Pada instalasi baru, akun Filament dapat dibuat menggunakan:

```bash
docker compose exec php php artisan make:filament-user
```

Peran dan izin administrator harus diberikan sesuai dengan konfigurasi aplikasi.

Informasi akun dan kata sandi administrator tidak dicantumkan pada dokumentasi publik.

---

## Pengujian dan Quality Assurance

Aplikasi menyediakan dukungan pengujian melalui Laravel.

```bash
docker compose exec php php artisan test
```

### Skenario Pengujian

| Modul | Skenario Pengujian |
| :--- | :--- |
| Autentikasi | Registrasi, login, dan logout. |
| Profil | Perubahan informasi pribadi dan data tubuh. |
| Nutrisi | Perhitungan kebutuhan kalori harian. |
| Koleksi Makanan | Penambahan, perubahan, penghapusan, pencarian, dan penyaringan data. |
| Rencana Makan | Penyusunan menu dan status konsumsi. |
| Makanan Tambahan | Pencatatan makanan di luar rencana. |
| Daftar Belanja | Pengelolaan item dan status pembelian. |
| Administrator | Pengelolaan data dan hak akses. |
| Antarmuka | Responsivitas pada desktop, tablet, dan perangkat mobile. |

Daftar tersebut merupakan cakupan skenario pengujian dan bukan pernyataan bahwa seluruh pengujian telah berhasil.

---

## Dokumentasi API

Aplikasi menggunakan Laravel Sanctum sebagai autentikasi berbasis token dan Scramble untuk dokumentasi endpoint API.

Layanan API dikembangkan untuk mendukung integrasi dan pengembangan aplikasi lebih lanjut.

Lokasi dokumentasi endpoint serta hak akses mengikuti konfigurasi route pada aplikasi.

Token autentikasi dan informasi sensitif lainnya tidak boleh dicantumkan pada dokumentasi publik.

---

## Pengalaman Deployment

Aplikasi Meal Plan sebelumnya telah melalui proses deployment menggunakan Virtual Private Server (VPS).

Tahapan deployment meliputi:

- Konfigurasi lingkungan aplikasi.
- Konfigurasi Docker dan container.
- Instalasi dependensi PHP dan Laravel.
- Pengelolaan basis data MariaDB.
- Pembangunan aset frontend.
- Konfigurasi Nginx.
- Konfigurasi domain dan HTTPS.
- Pemeriksaan ketersediaan aplikasi.

### Status Deployment

| Lingkungan | Status |
| :--- | :--- |
| Pengembangan Lokal | Terkonfigurasi |
| Docker Environment | Terkonfigurasi |
| Deployment VPS | Pernah Dideploy |
| Live Demo | Saat Ini Tidak Tersedia |

Aplikasi sebelumnya dapat diakses melalui lingkungan hosting. Namun, akses live demo saat ini tidak tersedia karena masa aktif hosting telah berakhir.

---

## Kompetensi Teknis dalam Proyek

Proyek ini mencakup penerapan berbagai konsep pengembangan perangkat lunak, antara lain:

- Full-Stack Web Development.
- Software Engineering.
- System Analysis and Design.
- Perancangan dan pengelolaan basis data.
- Pengembangan antarmuka pengguna.
- Autentikasi dan otorisasi.
- Pengelolaan data berbasis CRUD.
- Implementasi logika bisnis.
- Pengembangan dan dokumentasi REST API.
- Containerization menggunakan Docker.
- Konfigurasi web server.
- Deployment aplikasi.
- Software Testing dan Quality Assurance.
- Dokumentasi teknis perangkat lunak.

---

## Catatan Keamanan

- Jangan memasukkan file `.env` ke repository.
- Jangan memublikasikan password, token, dan private key.
- Gunakan sertifikat SSL yang dibuat secara mandiri.
- Terapkan pembatasan akses berdasarkan peran.
- Lakukan validasi terhadap input pengguna.
- Lakukan pencadangan basis data secara berkala.
- Gunakan HTTPS pada lingkungan produksi.
- Nonaktifkan APP_DEBUG pada lingkungan produksi.
- Periksa keamanan riwayat commit sebelum memublikasikan repository.
- Hindari perintah reset database pada lingkungan yang memiliki data penting.

---

## Pengembang

<table>
  <tr>
    <td>
      <strong>Adelia Rizky Cantika</strong>
      <br/>
      Mahasiswa Teknik Informatika
      <br/>
      Fakultas Ilmu Komputer
      <br/>
      Universitas Esa Unggul
      <br/><br/>
      <a href="https://github.com/adeliarizkycantika">
        <img src="https://img.shields.io/badge/GitHub-Lihat%20Profil-211B35?style=for-the-badge&logo=github&logoColor=white"/>
      </a>
    </td>
  </tr>
</table>

---

## Lisensi dan Penggunaan

Proyek ini dikembangkan untuk kebutuhan akademik Capstone Project di Universitas Esa Unggul.

Hak penggunaan, pengembangan, dan distribusi mengikuti hak dan izin pemilik proyek.

Dokumentasi ini tidak memberikan lisensi perangkat lunak sumber terbuka secara otomatis.

---

## Disclaimer

Aplikasi ini memberikan estimasi kebutuhan kalori dan informasi nutrisi berdasarkan data yang dimasukkan oleh pengguna.

Informasi yang ditampilkan berfungsi sebagai alat bantu perencanaan pola makan dan tidak menggantikan diagnosis, rekomendasi medis, maupun konsultasi dengan dokter atau ahli gizi.

---

<p align="center">
  <i>Terus belajar, mengembangkan, dan menciptakan solusi melalui teknologi.</i>
</p>

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:211B35,50:71539D,100:B49AD8&height=100&section=footer" alt="Footer"/>
</p>
