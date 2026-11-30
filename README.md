ASPARA

Sistem informasi pelaporan jalan rusak Kabupaten Bogor.

ASPARA merupakan aplikasi web untuk pelaporan kerusakan jalan, pemantauan laporan, dan pengelolaan data kerusakan jalan. Masyarakat dapat mengirim laporan, melihat status laporan, serta mengetahui lokasi kerusakan melalui peta.

Fitur

- Pelaporan jalan rusak
- Pengecekan status laporan
- Peta lokasi kerusakan jalan
- Statistik laporan
- Riwayat pelaporan
- Pengelolaan laporan oleh admin dan petugas
- Manajemen data laporan

Teknologi

- Laravel 12
- PHP
- MySQL
- Bootstrap
- JavaScript
- Vite

Instalasi

Clone repository:

git clone <repository-url>
cd ASPARA

Install dependency:

composer install
npm install

Setup environment:

cp .env.example .env
php artisan key:generate

Konfigurasi database pada file ".env", lalu jalankan migrasi:

php artisan migrate

Jalankan aplikasi:

npm run dev
php artisan serve

Aplikasi dapat diakses melalui "http://127.0.0.1:8000".

Status

Currently under development.

.
