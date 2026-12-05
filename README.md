# FlipperHP Controller (GitHub APK Package)

Paket siap upload ke repository GitHub untuk membangun APK **FlipperHP** secara otomatis via **GitHub Actions**.

## Isi Paket
- `www/index.html`: Antarmuka kontrol IR & koneksi ESP32 (`192.168.4.1`) dengan dukungan format file `.ir` Flipper Zero.
- `.github/workflows/build_apk.yml`: Workflow otomatis untuk mengompilasi proyek Capacitor menjadi `app-debug.apk` dan menyimpannya di menu **Artifacts**.

## Cara Pakai di GitHub
1. Buat repository baru di GitHub.
2. Ekstrak file ZIP ini dan upload seluruh isinya ke repository tersebut.
3. Buka tab **Actions** -> jalankan **Build FlipperHP APK** -> unduh artifact **FlipperHP-APK**.
