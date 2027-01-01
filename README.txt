LATIHANKU — Aplikasi latihan harian

ISI FOLDER
- index.html       aplikasi utama
- manifest.json    identitas PWA
- sw.js            dukungan offline dasar
- icon-192.png     ikon aplikasi
- icon-512.png     ikon aplikasi

CARA MENJALANKAN
1. Buka index.html di browser untuk mencoba versi web lokal.
2. Untuk memasang sebagai PWA, unggah SELURUH isi folder ke hosting HTTPS (misalnya GitHub Pages).
3. Buka alamat HTTPS tersebut di Chrome Android.
4. Pilih menu browser > Tambahkan ke layar utama / Install app.

CATATAN
- Riwayat tersimpan di localStorage browser/perangkat yang digunakan.
- Data tidak otomatis tersinkron ke perangkat lain.
- Notifikasi hanya meminta izin browser dan tidak menjadwalkan pengingat latar belakang.
- Untuk pembaruan, unggah semua file dan ubah nama cache di sw.js bila perlu memaksa pembaruan.
