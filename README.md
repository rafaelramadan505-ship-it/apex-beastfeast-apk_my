# Apex Beastfeast: Infinite Frontier
Developed by RAFZZDEV

## Cara dapat APK tanpa pasang Android Studio (gratis)
1. Buat akun di github.com, lalu buat repository baru (kosong).
2. Upload SEMUA isi folder ini (www, package.json, capacitor.config.json, folder .github).
3. Buka tab Actions > Build APK > Run workflow. Tunggu sekitar 5-10 menit.
4. Setelah hijau, buka run itu, unduh artifact "apex-beastfeast-apk", ekstrak, pasang app-debug.apk di HP.
   (Izinkan "install dari sumber tidak dikenal" di pengaturan HP.)

## Cara build di komputer sendiri
Butuh Node 20, JDK 17, Android Studio/SDK.
  npm install
  npx cap add android
  npx cap sync android
  cd android && ./gradlew assembleDebug
APK ada di android/app/build/outputs/apk/debug/app-debug.apk

## Catatan
- Di dalam APK, chat dan pemain online hanya simulasi. Online sungguhan butuh backend (misalnya Firebase atau server WebSocket).
- Login dan koin disimpan di HP saja dan bisa diubah pemain.
- APK debug cocok untuk uji. Untuk Play Store perlu build rilis bertanda tangan (AAB).
