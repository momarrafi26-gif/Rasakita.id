# RasaKita Pro — aplikasi direktori menu dengan database cloud

Aplikasi web statis yang memakai **Supabase** untuk database PostgreSQL, autentikasi email/password, Row Level Security (RLS), dan penyimpanan foto di Supabase Storage.

## Fitur

- Direktori menu publik, pencarian, filter kategori, pengurutan harga.
- Detail menu: harga, kategori, deskripsi, penjual, nomor telepon, alamat, jam operasional.
- Tombol telepon dan WhatsApp.
- Akun admin: daftar/masuk/keluar.
- Admin dapat menambah, mengubah, dan menghapus menu miliknya sendiri.
- Upload foto JPG/PNG/WebP sampai 5 MB.
- Data disimpan di cloud; pengunjung perangkat lain melihat data yang sama.
- Kebijakan database RLS: publik hanya membaca menu terbit; setiap akun hanya mengelola baris miliknya.
- Tidak ada service-role key di frontend.

## Setup database cloud (sekali saja)

1. Buat proyek di [Supabase](https://supabase.com/).
2. Buka **SQL Editor → New query**.
3. Salin seluruh isi `supabase/schema.sql`, lalu klik **Run**.
4. Buka **Project Settings → API**. Salin Project URL dan anon/public key (atau publishable key yang didukung proyek).
5. Duplikat `config.example.js` menjadi `config.js`, kemudian isi:
   ```js
   export const SUPABASE_URL = 'https://PROJECT_ID.supabase.co';
   export const SUPABASE_ANON_KEY = 'ANON_OR_PUBLISHABLE_KEY';
   ```
   Jangan pernah memasukkan `service_role` key ke website.
6. Jalankan lewat web server lokal atau hosting static (misalnya GitHub Pages, Netlify, atau Vercel). Karena menggunakan JavaScript module, jangan membuka `index.html` dengan skema `file://`.
7. Buka website, tekan **Masuk admin → Buat akun**, daftarkan email dan password. Jika email confirmation aktif, konfirmasi email dulu.
8. Masuk dan mulai menambahkan menu. Pengunjung tidak perlu login untuk melihat daftar.

## Deploy GitHub Pages

- Upload `index.html`, `config.js`, dan folder `supabase/` ke repository.
- Aktifkan GitHub Pages di Settings → Pages.
- File `config.js` berisi URL dan anon/publishable key yang memang dirancang untuk klien publik. Keamanan data ditegakkan dengan RLS.
- Jangan commit password, service-role key, atau rahasia server.

## Catatan penting

- Database dan foto berada di cloud Supabase. Aplikasi membutuhkan koneksi internet.
- Pengguna yang membuat akun bisa membuat dan mengelola menu miliknya sendiri. Untuk operasional satu bisnis, cukup gunakan satu akun admin yang dipercaya dan jangan bagikan kredensialnya.
- Fitur saat ini belum mencakup checkout, pembayaran, keranjang, pesanan, notifikasi, moderasi admin multi-level, atau verifikasi nomor telepon.
- Untuk produksi, aktifkan proteksi tambahan di Supabase Auth (email confirmation, rate limits, CAPTCHA bila perlu), siapkan backup database, dan review kebijakan RLS sebelum membuka pendaftaran publik.


## Fitur marketplace tambahan dalam skema database

Versi paket ini juga menyiapkan tabel dasar untuk:
- Profil pengguna dan peran customer/seller/admin.
- Pesanan, item pesanan, status pesanan, dan status pembayaran.
- Ulasan dan rating.
- Kupon diskon.

### Catatan implementasi produksi
Tabel marketplace di atas adalah fondasi database. Checkout pelanggan, dashboard pesanan penjual/admin, perhitungan ongkir, dan antarmuka ulasan/kupon masih perlu dihubungkan ke UI dan fungsi backend tepercaya sebelum dipakai untuk transaksi nyata. Jangan mengubah status pembayaran dari browser. Integrasi payment gateway (Midtrans/Xendit) memerlukan akun merchant, server-side secret, webhook, dan backend/serverless function; secret tidak boleh disimpan di `config.js`.
