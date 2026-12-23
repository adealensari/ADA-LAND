# A.D.A LAND Android Cloud Build — TEST v0.1

Paket ini adalah proyek Android Studio minimal yang membungkus prototype 3D berbasis Three.js di dalam Android WebView. Ini dipilih agar build APK bisa dijalankan melalui GitHub Actions dari HP tanpa memasang Unity di HP.

## Fitur test
- Menu masuk dan nama pemain lokal
- Dunia 3D sederhana: tanah, pepohonan, pegunungan, rumah desa
- Karakter third-person sederhana
- Joystick sentuh, lari, lompat, tombol aksi
- HUD HP/lapar/haus
- Kotak chat lokal untuk uji tampilan

## Batasan penting
Ini BELUM MMORPG online. Chat hanya lokal, tidak ada akun server, pemain lain, NPC dagang, pertanian, berburu, atau penyimpanan cloud. Ini prototype untuk mengetes tampilan dan kontrol di Android. Three.js dimuat dari CDN, sehingga koneksi internet diperlukan saat menjalankan prototype.

## Build APK tanpa komputer
1. Buat akun GitHub dari browser HP.
2. Buat repository baru, misalnya `ada-land-android`.
3. Upload seluruh isi folder ZIP ini ke root repository (bukan folder ZIP-nya).
4. Buka tab **Actions**. Jika diminta, aktifkan GitHub Actions.
5. Pilih workflow **Build A.D.A LAND APK**, lalu tekan **Run workflow**.
6. Tunggu sampai selesai. Buka hasil run, bagian **Artifacts**, unduh `ADA-LAND-TEST-APK`.
7. Ekstrak ZIP artifact dan instal APK di HP. Android mungkin meminta izin instal aplikasi dari sumber tersebut.

## Jika workflow tidak muncul
Pastikan file `.github/workflows/android-apk.yml` ikut ter-upload dengan struktur folder yang benar.

## Build lokal
Buka folder ini dengan Android Studio, tunggu Gradle sync, lalu jalankan task `:app:assembleDebug`. APK berada di `app/build/outputs/apk/debug/app-debug.apk`.
