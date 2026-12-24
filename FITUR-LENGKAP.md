# RasaKita — ruang lingkup platform lengkap

## Sudah ada pada aplikasi web saat ini
- Direktori menu publik, pencarian, kategori, urut harga.
- Detail makanan, harga, informasi penjual, telepon/WhatsApp.
- Login/register admin dan pengelolaan menu sendiri.
- Upload foto ke Supabase Storage.
- PostgreSQL, RLS, dan sinkronisasi data menu lintas perangkat setelah Supabase dikonfigurasi.

## Fondasi database disertakan
- Profil customer/penjual/admin.
- Pesanan dan rincian pesanan.
- Status pesanan dan status pembayaran.
- Ulasan/rating.
- Kupon diskon.

## Belum aktif untuk transaksi nyata
- UI keranjang dan checkout end-to-end.
- Dashboard operasional penjual/admin untuk memproses order.
- Ongkir dan pelacakan kurir.
- Payment gateway live.
- Notifikasi email/WhatsApp/push.
- Moderasi dan verifikasi penjual.

Fitur transaksi memerlukan implementasi backend tepercaya. Pembayaran online memerlukan akun merchant dan webhook payment gateway. Jangan pernah menaruh secret key gateway atau Supabase service-role key di frontend.
