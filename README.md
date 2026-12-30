# Dangu

Aplikasi pemutar musik Android, rebuild dari basis open-source (GPL-3.0) dengan tema, ikon, dan fitur khas Dangu.

- **Package**: `id.dangu.music`
- **Versi saat ini**: 5.18.0 (code 666)
- **Lisensi**: GPL-3.0 — lihat lisensi komponen pihak ketiga di `app/licenses/` (JAudioTagger LGPL-2.1+, dan lain-lain) setelah source di-unzip

## Cara build (otomatis via GitHub Actions)

Repo ini sengaja cuma berisi 3 hal:

1. `Dangu-source.zip` — source lengkap aplikasi (folder `dangu/`)
2. `dangu.keystore` — debug keystore standar Android, dipakai biar hasil APK antar-build selalu punya tanda tangan yang sama (jadi update APK gak perlu copot-pasang)
3. `.github/workflows/build.yml` — workflow build

Setiap kali `Dangu-source.zip` diperbarui dan di-push ke `main`, GitHub Actions otomatis:
1. Ekstrak `Dangu-source.zip` → folder `dangu/`
2. Build APK debug (`:app:assembleDebug`)
3. Terbitkan hasilnya di tab **Releases** sebagai `Dangu.apk`

Bisa juga dipicu manual lewat tab **Actions** → pilih workflow "Build APK Dangu" → **Run workflow**.

## Update aplikasi

1. Edit/ganti isi folder `dangu/` di komputer atau sumber lain
2. Kompres ulang jadi `Dangu-source.zip` (folder `dangu/` harus ada di root zip)
3. Upload/replace file `Dangu-source.zip` di repo ini, commit ke `main`
4. Tunggu build selesai di tab Actions, lalu unduh APK dari Releases

## Catatan

Fitur, status pengerjaan, dan riwayat diskusi proyek ini dicatat terpisah (tidak disertakan di repo publik ini).
