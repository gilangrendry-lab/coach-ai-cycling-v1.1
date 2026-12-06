# COACH AI CYCLING — PWA v1.1

## Fitur
- Dashboard jarak total, jumlah aktivitas, total elevasi, dan jarak terjauh.
- Impor manual file Strava GPX, TCX, dan CSV ringkasan sederhana.
- Hitung jarak dan elevasi dari track GPS GPX/TCX; durasi dihitung dari timestamp jika tersedia.
- Riwayat tersimpan di browser perangkat (localStorage).
- Ekspor cadangan JSON.
- Grafik jarak per aktivitas dan kecepatan rata-rata (jika durasi tersedia).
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

## Batasan versi 1.1
- Belum ada sinkronisasi Strava otomatis, GPS tracking, login, cloud backup, atau sinkronisasi antarperangkat.
- Analisis Coach berbasis aturan sederhana, bukan AI generatif.
- Riwayat disimpan di localStorage; ekspor backup sebelum membersihkan data browser atau pindah perangkat.
- File impor diproses di perangkat. Data lokasi dalam GPX/TCX dapat sensitif; simpan file dengan aman.
