# Dangu

Aplikasi pemutar musik Android, rebuild dari basis open-source (GPL-3.0) dengan tema, ikon, dan fitur khas Dangu.

- **Package**: `id.dangu.music`
- **Versi saat ini**: 5.18.0 (code 666)
- **Lisensi**: GPL-3.0 — lihat lisensi komponen pihak ketiga di `app/licenses/` (JAudioTagger LGPL-2.1+, dan lain-lain) setelah source di-unzip

## Cara build (otomatis via GitHub Actions)

Isi repo:

1. `Dangu-source.zip`: source lengkap aplikasi (folder `dangu/`)
2. `.github/workflows/build.yml`: workflow build
3. `README.md`: berkas ini

Kunci tanda tangan **tidak disimpan di repo**. Workflow mengambilnya dari GitHub Secrets (Settings → Secrets and variables → Actions):

- `KEYSTORE_BASE64`: isi keystore dalam bentuk base64 (format PKCS12, alias `androiddebugkey`)
- `KEYSTORE_PASSWORD`: kata sandi keystore

Setiap kali `Dangu-source.zip` atau `build.yml` diperbarui di `main`, GitHub Actions otomatis:

1. Mengekstrak `Dangu-source.zip` ke folder `dangu/`
2. Membuat APK release (`:app:assembleRelease`)
3. Memeriksa tanda tangan APK
4. Menerbitkan `Dangu.apk` di tab **Releases**

Bisa juga dipicu manual: tab **Actions** → "Build APK Dangu" → **Run workflow**.

> Versi lama dengan package `id.dangu.music.preview` tidak tertimpa. Versi release terpasang sebagai aplikasi terpisah, jadi pindahkan data lewat cadangkan lalu pulihkan.

## Update aplikasi

1. Edit/ganti isi folder `dangu/` di komputer atau sumber lain
2. Kompres ulang jadi `Dangu-source.zip` (folder `dangu/` harus ada di root zip)
3. Upload/replace file `Dangu-source.zip` di repo ini, commit ke `main`
4. Tunggu build selesai di tab Actions, lalu unduh APK dari Releases

## Catatan

Fitur, status pengerjaan, dan riwayat diskusi proyek ini dicatat terpisah (tidak disertakan di repo publik ini).
