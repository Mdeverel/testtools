# MD Kratos Management Laundry

Aplikasi manajemen laundry: dashboard, pesanan, penjemputan, pengantaran, pelanggan, layanan dan harga, serta nota (cetak, WhatsApp, salin).
Data tersimpan di perangkat (localStorage) dan aplikasi bisa dipakai offline.

## Struktur
- `www/` : aplikasi web (index.html, manifest, service worker, ikon)
- `assets/` : ikon sumber untuk APK
- `capacitor.config.json`, `package.json` : pembungkus Android (Capacitor 6)
- `.github/workflows/build-apk.yml` : build APK otomatis
- `.github/workflows/pages.yml` : (opsional) hosting PWA di GitHub Pages

## Membangun APK
1. Push repo ini ke branch `main`. Build berjalan otomatis (atau tab **Actions** > **Build APK** > **Run workflow**).
2. Setelah hijau (sekitar 5-8 menit), buka run tersebut, bagian **Artifacts**, unduh **Laundry-APK**, ekstrak, lalu pasang `Laundry.apk` di HP (izinkan "sumber tidak dikenal").
3. Untuk membuat halaman Release dengan APK siap unduh: buat tag, misalnya `git tag v1.0.0 && git push origin v1.0.0`.

APK yang dihasilkan bertanda tangan debug, cukup untuk dipakai sendiri. Untuk Google Play diperlukan build release yang ditandatangani (keystore sendiri).

## Hosting PWA (opsional)
Settings > Pages > Source: **GitHub Actions**, lalu jalankan workflow **Deploy PWA ke GitHub Pages** dari tab Actions.

## Catatan
- Folder `android/` dibuat ulang oleh workflow di setiap build, jadi tidak disimpan di repo.
- Setelah mengubah isi `www/`, naikkan nomor versi `CACHE` di `www/sw.js`.
- Tombol Cetak dan Bagikan di nota bergantung pada dukungan WebView Android; tombol WhatsApp dan Salin teks tetap berfungsi.
