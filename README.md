# Remake Studio 3D Anak - proyek APK Android

Cara paling mudah (tanpa Android Studio):
1. Buat repository baru di github.com, unggah semua isi folder ini (termasuk folder .github).
2. Buka tab Actions, jalankan "Build APK" (Run workflow).
3. Setelah selesai (sekitar 5-8 menit), unduh artifact "remake-studio-apk" berisi app-debug.apk.
4. Kirim ke HP Android, buka file APK, izinkan "instal dari sumber tidak dikenal".

Catatan:
- Aplikasi butuh internet saat dibuka (pustaka 3D dimuat dari CDN).
- Di versi APK, naskah dibuat dengan template otomatis (fitur penulisan oleh Claude hanya ada di halaman claude.ai).
- Menyimpan hasil rekaman video di WebView Android mungkin perlu plugin tambahan (Filesystem/Share).
- APK ini mode debug untuk dipakai sendiri. Untuk Play Store perlu build release dan tanda tangan.
