# Smart Agritech & Agribisnis Galon 15L (1–730 HST)
Paket aplikasi siap pakai berbasis **Web (PWA Offline)** dan **Android (PWA Install / Native APK Capacitor)** dengan tema warna **Hitam Obsidian, Biru Langit, dan Emas**.

## Struktur Paket
- `www/index.html` — Aplikasi utama lengkap (Kalkulator Nutrisi, Kalender Checklist, Cuaca Live, Deteksi Penyakit Kamera/Galeri, Biologi Tanah, dan Laba/Rugi).
- `www/manifest.json` — Konfigurasi Progressive Web App (PWA) agar bisa di-install langsung ke Layar Utama Android/Desktop.
- `www/sw.js` — Service Worker agar aplikasi dapat berjalan penuh secara **offline** di kebun tanpa sinyal internet.
- `www/icon.svg` — Ikon aplikasi resolusi tinggi.
- `package.json` & `capacitor.config.json` — Konfigurasi build untuk mengubah aplikasi ini menjadi file **Android `.apk` / `.aab`** menggunakan Capacitor & Android Studio.

---

## Cara 1: Langsung Pakai di Web & Install ke Android (Tanpa Coding)
1. **Di Laptop/PC:** Klik ganda file `www/index.html` untuk langsung membukanya di Chrome/Edge.
2. **Install ke HP Android sebagai Aplikasi:**
   - Unggah isi folder `www/` ke hosting gratis (seperti Netlify Drop, Vercel, atau GitHub Pages) atau buka via server lokal.
   - Buka tautan tersebut di **Google Chrome Android**.
   - Ketuk menu titik tiga (**⋮**) di pojok kanan atas → pilih **"Tambahkan ke Layar Utama" (Install App)**.
   - Aplikasi akan terpasang dengan ikon **15L**, berjalan layar penuh tanpa bilah URL, dan tetap berfungsi saat offline!

---

## Cara 2: Compile Menjadi File `.APK` Android Native
Jika Anda ingin menghasilkan file installer `.apk` untuk dibagikan langsung:
1. Pastikan **Node.js** dan **Android Studio** sudah terpasang di komputer Anda.
2. Buka terminal di folder utama paket ini, lalu jalankan:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. Tambahkan izin kamera dan GPS pada `android/app/src/main/AndroidManifest.xml` (contoh tersedia di `android_permissions_example.xml`).
4. Di Android Studio, klik menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**. File `app-debug.apk` siap dipasang di HP Android mana pun.
