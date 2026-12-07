CARA DEPLOY — WEBSITE PONDOK PESANTREN AL FATTAH
================================================

ISI PAKET
---------
- index.html              : File utama website (sudah mandiri, semua foto & aset sudah
                            inline di dalam file ini, kecuali gambar preview di bawah).
- assets/og-share.jpg     : Gambar preview 1200x630 untuk kartu share WhatsApp/Facebook.
- README-DEPLOY.txt       : File ini.

CARA DEPLOY
-----------
1. Upload SEMUA isi zip ini ke hosting kamu (Vercel, Netlify, cPanel, dll).
2. Pastikan index.html ada di folder root (bukan di dalam subfolder).
3. Pastikan folder assets ikut ter-upload — gambar preview ada di assets/og-share.jpg.
4. Buka domain kamu dan cek semua seksi tampil.

PENTING: OPEN GRAPH (PREVIEW WHATSAPP)
---------------------------------------
Di dalam index.html sudah terpasang lengkap meta tags Open Graph & Twitter Card:
judul "Pondok Pesantren Al Fattah — Membentuk Generasi Qur'ani yang Berakhlak
Mulia", deskripsi pesantren, dan gambar preview og-share.jpg.

Saat ini og:image masih memakai URL sementara dari Muse:
  https://muse.ai/files/1470411576161699/1492276772836909/f5magq6mg6a9ktg9xvvcbo71/og-share.jpg
URL ini KEDALUWARSA pada 9 Desember 2026. Supaya preview tampil permanen,
setelah deploy lakukan ini di index.html:

1. Cari baris ini (ada 3 tempat: og:image, og:image:secure_url, twitter:image):
     https://muse.ai/files/1470411576161699/1492276772836909/f5magq6mg6a9ktg9xvvcbo71/og-share.jpg
   Ganti ketiganya dengan:
     https://DOMAIN-KAMU/assets/og-share.jpg
   (ganti DOMAIN-KAMU dengan domain deploy kamu, contoh:
    https://alfattah-tigaraksa.vercel.app/assets/og-share.jpg)

2. Tambahkan satu baris ini di dalam <head>, di dekat meta og lainnya:
     <meta property="og:url" content="https://DOMAIN-KAMU/">

3. Simpan, lalu deploy ulang.

TES PREVIEW WHATSAPP
--------------------
- Tes kirim link di chat WhatsApp BARU, bukan chat lama — WhatsApp menyimpan
  preview lama per chat.
- Kalau preview belum muncul, tunggu beberapa menit lalu coba lagi, atau
  tambah ?v=2 di ujung link (contoh: https://DOMAIN-KAMU/?v=2).
- Cek juga alamat ini bisa dibuka dan menampilkan foto:
  https://DOMAIN-KAMU/assets/og-share.jpg

CATATAN
-------
- Nomor WhatsApp di website: +62 818-794-742 (wa.me/62818794742).
- Alamat: Pasir Bolang, Kec. Tigaraksa, Kabupaten Tangerang, Banten 15720.
- Tidak ada Google Maps embed di halaman ini (sengaja dihapus karena diblokir
  saat tampil); alamat tertulis sebagai teks + tautan "Lihat di Google Maps".
- Website memakai animasi Lenis + GSAP (CDN standar). Bila CDN tidak termuat,
  halaman tetap tampil utuh.
