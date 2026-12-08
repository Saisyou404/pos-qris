# POS QRIS

Aplikasi Point of Sale (kasir) berbasis web dengan pembayaran **tunai** dan **QRIS** (Midtrans).
Dibangun dengan Laravel 12 dan MySQL, dengan dua peran pengguna: **admin** dan **kasir**.

<!--
Tambahkan screenshot di sini setelah file gambarnya ada di folder docs/screenshots, contoh:

![Halaman transaksi kasir](docs/screenshots/transaksi.png)
![Dashboard admin](docs/screenshots/dashboard-admin.png)
-->

## Fitur

**Admin**
- Dashboard ringkasan
- Kelola produk (soft delete, jadi data produk di transaksi lama tetap tampil) dan kategori
- Laporan transaksi beserta rincian itemnya
- Melihat laporan harian yang dikirim kasir

**Kasir**
- Transaksi penjualan dengan pembayaran tunai (uang diterima dan kembalian dihitung otomatis) atau QRIS
- Status pembayaran QRIS diperbarui otomatis lewat webhook Midtrans, dengan polling dari halaman kasir sebagai jalur cadangan
- Cetak struk dan riwayat transaksi
- Input dan riwayat laporan harian

**Umum**
- Login berbasis sesi dengan pembatasan akses per peran (middleware)

## Keputusan Teknis

- **Webhook yang diverifikasi.** Callback Midtrans divalidasi dengan signature SHA-512 sebelum diproses, jadi notifikasi palsu ditolak.
- **Aman terhadap callback ganda.** Pemrosesan status berjalan di dalam database transaction dengan `lockForUpdate`.
- **Jalur cadangan.** Halaman kasir mengecek status pembayaran secara berkala, jadi transaksi tetap selesai walau webhook telat masuk.
- **Rahasia di `.env`.** Kunci Midtrans dibaca lewat konfigurasi dan tidak ada di kode maupun riwayat commit.

## Tech Stack

- PHP 8.2+ dan Laravel 12
- MySQL
- Blade, Vite
- Midtrans (`midtrans/midtrans-php`) untuk pembayaran QRIS

## Struktur Database

Tabel utama: `pengguna`, `kategori`, `produk`, `transaksi`, `detail_transaksi`,
`pembayaran_qris`, `cetak_struk`, dan `laporan_kasir`.

<!-- Tambahkan gambar ERD di sini kalau sudah dibuat: ![ERD](docs/erd.png) -->

## Instalasi

Prasyarat: PHP 8.2+, Composer, Node.js, dan MySQL (mis. lewat Laragon).

1. Clone repo dan masuk ke foldernya:

   ```bash
   git clone https://github.com/Saisyou404/pos-qris.git
   cd pos-qris
   ```

2. Pasang dependensi:

   ```bash
   composer install
   npm install
   npm run build
   ```

3. Salin file konfigurasi dan buat kunci aplikasi:

   ```bash
   copy .env.example .env      # Windows (di macOS/Linux: cp .env.example .env)
   php artisan key:generate
   ```

4. Buat database kosong bernama `pos_qris` di MySQL, lalu cek `DB_USERNAME` dan `DB_PASSWORD` di `.env`.

5. Isi kunci Midtrans **Sandbox** di `.env` (ambil dari dashboard Midtrans):

   ```env
   MIDTRANS_SERVER_KEY=
   MIDTRANS_CLIENT_KEY=
   MIDTRANS_IS_PRODUCTION=false
   ```

6. Jalankan migrasi dan seeder akun:

   ```bash
   php artisan migrate --seed
   ```

7. (Opsional) Isi contoh kategori dan produk:

   ```bash
   php artisan db:seed --class=KategoriSeeder
   php artisan db:seed --class=ProdukSeeder
   ```

8. Jalankan aplikasi:

   ```bash
   php artisan serve
   ```

   Atau buka lewat virtual host Laragon, misalnya `http://pos-qris.test`.

> Alternatif langkah 6 dan 7: impor `database/pos_qris.sql` langsung ke database `pos_qris`.

## Akun Demo

| Peran | Email            | Password   |
|-------|------------------|------------|
| Admin | `admin@pos.test` | `admin123` |
| Kasir | `kasir@pos.test` | `kasir123` |

Akun ini hanya untuk demo lokal. Ganti passwordnya bila aplikasi dipasang di server sungguhan.

## Mencoba Pembayaran QRIS

- Gunakan mode **Sandbox** Midtrans dan simulator pembayarannya.
- Untuk menerima webhook di komputer lokal, buka akses publik ke `http://localhost` (mis. dengan ngrok), lalu isi
  **Payment Notification URL** di dashboard Midtrans dengan `https://<alamat-publik>/midtrans/callback`.
- Tanpa webhook pun, status pembayaran tetap terbarui lewat polling dari halaman kasir.

## Catatan Pengembangan

Pengembangan dilakukan di branch `dev`, sedangkan `main` berisi versi yang sudah stabil.
