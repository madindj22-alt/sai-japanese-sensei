# SAI Japanese Sensei

Guru privat AI untuk belajar bahasa Jepang (JLPT N5→N1) dan bahasa Inggris,
dengan penjelasan bahasa Indonesia. Aplikasi Android Kotlin + Jetpack Compose,
offline-first, tanpa langganan wajib.

## Status (MVP 0.1.0)
Berfungsi: Beranda + jadwal 5 sesi JST, Belajar (kosakata berwarna, kanji +
latihan menulis, tata bahasa, kurikulum N5–N1), Reading Practice Jepang &
Inggris, Kuis 6+ jenis soal dengan penjelasan & SRS, tes penempatan,
Progres + evaluasi mingguan bergrafik, Pengaturan lengkap, AI Sensei lokal,
notifikasi sesi (WorkManager), audio TTS perangkat (ja/en), mode gelap,
hapus data, bagikan progres. Progres tersimpan di Room/SQLite dan tetap ada
setelah aplikasi ditutup.

Belum aktif (jujur, bukan tombol palsu):
- Kirim WhatsApp: modul backend siap di `backend/whatsapp/`, butuh akun
  WhatsApp Business + token + template disetujui Meta. Lihat README-nya.
- AI generatif eksternal: antarmuka `AiProvider` siap; aktivasi lewat backend
  setelah persetujuan biaya. Tutor lokal menjawab dari kurikulum.
- Isi kurikulum: struktur N5–N1 lengkap; isi awal N5 terkurasi
  (750 kosakata, 375 kanji, 155 pola tata bahasa, 62 bacaan). Perluasan per level
  adalah tahap konten berikutnya dengan pemeriksaan kualitas.

Aturan warna: satu kosakata = satu warna tersimpan (`colorIndex` di database)
untuk tulisan Jepang, furigana, romaji, arti Indonesia, dan arti Inggris,
konsisten di semua halaman, dengan varian terang/gelap.

## Menjalankan
Prasyarat: JDK 17, Android SDK platform 35, Gradle 8.9+ (atau Android Studio).

```bash
# sesuaikan local.properties: sdk.dir=/path/ke/android-sdk
gradle :app:assembleDebug        # APK: app/build/outputs/apk/debug/app-debug.apk
gradle :app:testDebugUnitTest    # uji logika inti
cd backend/whatsapp && node --test
```
Di Android Studio: Open folder proyek ini, tunggu Gradle sync, Run ▶.

Pasang APK di HP: salin `app-debug.apk`, buka di Android, izinkan instalasi
dari sumber ini bila diminta. Min. Android 8.0 (API 26).

## Struktur
```
app/src/main/java/com/sai/sensei/
  MainActivity.kt  kerangka, Beranda, Progres/evaluasi, Pengaturan
  Screens.kt       Belajar, Reading, Kuis, AI Sensei
  Ui.kt            komponen + sistem warna kosakata di UI + TTS
  Data.kt          model + seed kurikulum terkurasi
  Engine.kt        palet warna, SRS, gerbang level, generator kuis, tutor lokal
  Db.kt            Room: progres, hasil kuis, sesi, pengaturan
  Notify.kt        WorkManager notifikasi sesi JST
backend/whatsapp/  server Cloud API resmi (token hanya di server)
docs/TAHAP1-ARSITEKTUR.md  analisis, biaya, rencana tahap 1–10
```

## Keamanan & privasi
Tidak ada API key/token di APK. Data belajar lokal di perangkat; ada tombol
hapus data. Izin: hanya notifikasi (pengingat sesi). Izin mikrofon akan diminta
nanti hanya bila fitur latihan berbicara benar-benar diaktifkan.
