# SISCOM — Sistem Informasi Stok dan Gudang

Aplikasi web untuk membantu operasional inventaris gudang: mengelola data barang dan pemasok, mencatat pergerakan stok, serta melihat laporan persediaan.

## Fitur

- Dashboard ringkasan inventaris.
- Pengelolaan kategori barang, barang, dan pemasok.
- Pencatatan stok masuk dan stok keluar.
- Tampilan stok tersedia dan laporan transaksi masuk/keluar.
- Autentikasi akun dan alur reset kata sandi.

## Teknologi

- PHP dengan ekstensi `mysqli`.
- MySQL atau MariaDB.
- PHPMailer untuk pengiriman email pada alur reset kata sandi.

## Menjalankan secara lokal

1. Siapkan server PHP dan MySQL/MariaDB.
2. Buat database, lalu impor skema dan data awal dari `db_gudang.sql`.
3. Sesuaikan konfigurasi koneksi database di `functions.php` untuk lingkungan lokal. Simpan kredensial hanya di konfigurasi lokal; jangan commit rahasia ke repositori.
4. Jalankan aplikasi melalui server PHP (misalnya Apache atau PHP built-in server) dan buka URL lokalnya.
5. Jika menggunakan reset kata sandi, sesuaikan konfigurasi email/SMTP untuk layanan yang digunakan.

> GitHub Pages tidak menjalankan PHP. Untuk demo publik, deploy aplikasi ke hosting yang mendukung PHP dan MySQL/MariaDB.

## Catatan deployment

Ganti kredensial atau akun contoh yang mungkin disertakan dalam data awal sebelum digunakan di lingkungan nyata. Gunakan konfigurasi rahasia yang sesuai dengan platform hosting dan jangan unggah kata sandi, token, atau kredensial SMTP.
