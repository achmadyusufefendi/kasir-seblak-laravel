# Kasir Seblak Wajan Mama Suka

Aplikasi kasir berbasis web untuk usaha Seblak Wajan Mama Suka (Lamongan),
dibangun dengan Laravel dan MySQL.

## Studi Kasus
Pencatatan transaksi di Seblak Wajan Mama Suka masih manual (buku dan kalkulator),
sehingga rawan salah hitung dan rekap laporan lambat. Aplikasi ini mengotomatiskan
transaksi, pengelolaan barang, dan laporan penjualan.

## Fitur
- Login
- Kelola kategori dan barang
- Transaksi penjualan dan cetak struk
- Laporan penjualan dan ekspor Excel

## Teknologi
Laravel, PHP, MySQL, Blade, Eloquent ORM, Git/GitHub

## Desain dan Prototype
- Figma: https://www.figma.com/design/aqTKp4Hv4gHm7HhU6DOJMs/Master-Yusuf-Seblak
- Click prototype web: (isi link)

## Cara Instalasi
1. `git clone https://github.com/USERNAME/kasir-seblak-laravel.git`
2. `composer install`
3. `cp .env.example .env` lalu atur koneksi database
4. `php artisan key:generate`
5. `php artisan migrate --seed`
6. `php artisan serve`

## Struktur Cabang
`main` (stabil) · `develop` (pengembangan) · `feature/*` (per fitur)

## Penulis
Nama Anda, NPM
