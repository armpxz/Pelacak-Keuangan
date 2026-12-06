# Build APK Android (Capacitor)

## Cara 1: Otomatis via GitHub (tanpa install apa pun)
1. Upload project ini ke repo GitHub milikmu.
2. Buka tab **Actions** > **Build Android APK** > **Run workflow**.
3. Setelah selesai (~5-10 menit), unduh artifact `money-tracker-apk` > `app-debug.apk`.

## Cara 2: Di komputer sendiri
Butuh Node 18+, JDK 17, Android Studio (Android SDK).
```
npm install --legacy-peer-deps
npm run build
npx cap add android
npm run android:sync
cd android && ./gradlew assembleDebug
```
APK: `android/app/build/outputs/apk/debug/app-debug.apk`
(atau `npx cap open android` untuk membuka di Android Studio).

## Catatan
- Data tersimpan lokal di PouchDB, jadi aplikasi jalan offline.
- Login/sync cloud (Auth0 + CouchDB milik pengembang asli) kemungkinan tidak jalan di APK; pemakaian lokal tidak terpengaruh.
- Ekspor data (save-file) bisa tidak berfungsi di WebView; perlu plugin Capacitor Filesystem/Share jika dibutuhkan.
