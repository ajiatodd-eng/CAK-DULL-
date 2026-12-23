WARUNG CAK DULL — PERBAIKAN MENU & EFEK

Isi folder:
- index.html — aplikasi kalkulator dagangan.
- manifest.webmanifest — identitas PWA.
- sw.js — cache aplikasi; versi cache diperbarui agar perbaikan terbaca.
- icon.svg — ikon aplikasi.

Pembaruan yang diterapkan:
- Tahu Rp3.000 dan Tempe Rp2.000 ditambahkan ke bagian LAUK.
- Nasi Setengah Rp4.000.
- Nasi sendiri Rp6.000; jika dipesan bersama lauk, harga Nasi menjadi Rp5.000.
- Paket Nasi Bebek tetap Rp20.000 (Bebek Rp15.000 + Nasi Rp5.000).
- Nasi Bebek + Nasi Setengah = Rp24.000.
- Animasi pembuka, animasi ketukan, dan efek suara berbeda untuk tambah, kurangi, hapus, pembayaran, undo, reset, dan selesai.

Cara mencoba:
1. Ekstrak ZIP.
2. Buka index.html untuk mencoba fungsi utama.
3. Untuk PWA/offline, unggah seluruh isi folder ke hosting HTTPS (misalnya GitHub Pages atau Netlify), menggantikan file lama.
4. Di Chrome Android, muat ulang situs. Jika masih menampilkan versi lama, tutup aplikasi PWA sepenuhnya lalu buka lagi; bila perlu hapus cache situs dari pengaturan Chrome.
5. Instal/tambahkan ke layar utama melalui menu Chrome jika belum terpasang.

Catatan:
- Audio browser memerlukan interaksi pertama pengguna; bunyi pembuka dipicu pada sentuhan pertama karena pembatasan autoplay Android/Chrome.
- Aplikasi tidak menggunakan login, database, atau backend. Rekap harian disimpan di browser HP ini saja. Pesanan aktif berada di memori halaman.
- Membuka file HTML langsung tidak mengaktifkan service worker; hosting HTTPS diperlukan untuk PWA/offline.

Pembaruan 22-12-2026: suara lebih keras dan berbeda tiap tombol, ringkasan gaya nota, cap LUNAS, angka jumlah, usap pesanan ke kiri untuk hapus, rekap harian. Rumus harga tidak diubah.
