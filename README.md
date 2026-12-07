# COACH AI CYCLING — PWA v1.3

## Fitur
- Dashboard jarak total, jumlah aktivitas, total elevasi, dan jarak terjauh.
- Impor manual file Strava GPX, TCX, dan CSV ringkasan sederhana.
- Hitung jarak dan elevasi dari track GPS GPX/TCX; durasi dihitung dari timestamp jika tersedia.
- Riwayat tersimpan di browser perangkat (localStorage).
- Ekspor cadangan JSON.
- Grafik jarak per aktivitas dan kecepatan rata-rata (jika durasi tersedia).
- Ringkasan jarak 7 hari terakhir.
- Target long ride dapat diubah (20–300 km; default 70 km).
- Hapus aktivitas satu per satu jika salah impor.
- Indikator progres jarak terjauh menuju patokan latihan 70 km.
- Program latihan awal persiapan long distance.
- Service worker untuk cache/offline setelah di-host melalui HTTPS.

## Cara memasang di Android
1. Ekstrak folder proyek.
2. Upload seluruh isi folder ke hosting statis HTTPS (misalnya GitHub Pages atau Netlify).
3. Buka URL HTTPS di Chrome Android.
4. Pilih menu ⋮ → Install app atau Tambahkan ke layar utama.

Membuka index.html langsung dapat dipakai untuk mencoba UI dasar, tetapi instalasi PWA dan service worker memerlukan HTTPS atau localhost.

## Impor aktivitas Strava
1. Buka aktivitas di Strava.
2. Pilih menu tiga titik → Export GPX.
3. Di aplikasi pilih tab Upload Strava → Pilih file aktivitas.
4. File diproses lokal di browser; tidak dikirim ke server.

GPX/TCX lebih disarankan. CSV yang didukung adalah CSV ringkasan sederhana yang memiliki kolom Distance. Format ekspor CSV Strava bisa berbeda-beda; jika gagal, gunakan Export GPX per aktivitas.

## Pembaruan v1.3
- Riwayat lama tetap menggunakan penyimpanan browser yang sama.
- Setelah mengunggah file versi baru ke hosting, tutup lalu buka ulang aplikasi. Jika tampilan lama masih tersimpan, refresh halaman atau tutup aplikasi sepenuhnya lalu buka kembali.

## Batasan versi 1.2
- Belum ada sinkronisasi Strava otomatis, GPS tracking, login, cloud backup, atau sinkronisasi antarperangkat.
- Analisis Coach berbasis aturan sederhana, bukan AI generatif.
- Riwayat disimpan di localStorage; ekspor backup sebelum membersihkan data browser atau pindah perangkat.
- File impor diproses di perangkat. Data lokasi dalam GPX/TCX dapat sensitif; simpan file dengan aman.

## Pembaruan v1.3
- Program long ride 4 minggu dihitung otomatis berdasarkan target pilihan (20–300 km).
- Titik awal menggunakan jarak terjauh dari aktivitas 6 minggu terakhir; jika belum ada data, memakai titik awal konservatif maksimal 55 km.
- Sasaran minggu 2 dan 3 bertambah bertahap, minggu 4 menjadi minggu pemulihan.
- Mengubah target di Dashboard langsung memperbarui rencana pada tab Program latihan.
- Penyimpanan aktivitas dan pengaturan tetap memakai localStorage yang sama seperti v1.3.

Catatan: rencana adalah panduan umum, bukan penilaian medis. Jangan mengejar angka jika belum pulih, merasa sakit, cuaca buruk, atau rute tidak aman.
