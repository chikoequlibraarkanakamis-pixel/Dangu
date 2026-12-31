# Dangu

Aplikasi pemutar musik Android, rebuild dari basis open-source (GPL-3.0) dengan tema, ikon, dan fitur khas Dangu.

- **Package**: `id.dangu.music`
- **Versi saat ini**: 5.21.0 (code 672)
- **Lisensi**: GPL-3.0 — lihat lisensi komponen pihak ketiga di `app/licenses/` (JAudioTagger LGPL-2.1+, dan lain-lain) setelah source di-unzip

## Cara build (otomatis via GitHub Actions)

Isi repo:

1. `Dangu-source.zip`: source lengkap aplikasi (folder `dangu/`)
2. `.github/workflows/build.yml`: workflow build
3. `catatan.txt`: daftar perubahan yang tampil di popup pembaruan
4. `README.md`: berkas ini

Kunci tanda tangan **tidak disimpan di repo**. Workflow mengambilnya dari GitHub Secrets (Settings → Secrets and variables → Actions):

- `KEYSTORE_BASE64`: isi keystore dalam bentuk base64 (format PKCS12, alias `androiddebugkey`)
- `KEYSTORE_PASSWORD`: kata sandi keystore

Setiap kali `Dangu-source.zip` atau `build.yml` diperbarui di `main`, GitHub Actions otomatis:

1. Mengekstrak `Dangu-source.zip` ke folder `dangu/`
2. Membuat APK release (`:app:assembleRelease`)
3. Memeriksa tanda tangan APK
4. Menerbitkan `Dangu.apk` dan `version.json` di tab **Releases**

Bisa juga dipicu manual: tab **Actions** → "Build APK Dangu" → **Run workflow**.

> Versi lama dengan package `id.dangu.music.preview` tidak tertimpa. Versi release terpasang sebagai aplikasi terpisah, jadi pindahkan data lewat cadangkan lalu pulihkan.

## Merilis versi baru

1. Ubah source di folder `dangu/`, lalu naikkan `versionCode` dan `versionName` di `dangu/app/build.gradle.kts`
2. Kompres ulang jadi `Dangu-source.zip` (folder `dangu/` harus ada di root zip)
3. Perbarui `catatan.txt`
4. Commit keduanya ke `main` dalam satu commit
5. Tunggu build selesai di tab Actions

## Pembaruan di dalam aplikasi

Dangu membaca `version.json` dari rilis terbaru di GitHub, jadi repo ini harus publik. Kalau **Pembaruan otomatis** aktif, APK baru diunduh sendiri, lalu Android meminta persetujuan untuk menginstal.

## Cadangan otomatis

Pengguna memilih satu folder dan jadwal (harian, mingguan, 2 minggu, atau bulanan). Cadangan dibuat saat aplikasi ditinggalkan dan sudah jatuh tempo. Setelah instal ulang, pilih folder yang sama untuk memulihkan. Lagu unduhan dan login server pribadi tidak ikut.

## Catatan

Fitur, status pengerjaan, dan riwayat diskusi proyek ini dicatat terpisah (tidak disertakan di repo publik ini).

<!-- catatan:mulai -->
## Yang baru di 5.21.0

- Cadangan otomatis terjadwal: harian, mingguan, 2 minggu, atau bulanan
- Playlist dan pengaturan bisa dipulihkan setelah instal ulang
- Layar tetap menyala saat mengunduh pembaruan
- Kebijakan privasi diperbarui

<!-- catatan:selesai -->
