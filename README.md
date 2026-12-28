# Udarasa

> Asma terkendali, walau udara tak bersahabat.

Udarasa adalah aplikasi Android untuk memantau asma dan polusi udara. Pengguna menjawab 4 pertanyaan gejala dan boleh menambah angka tiupan napas. Aplikasi menggabungkannya dengan data polusi, lalu menampilkan status **Aman**, **Hati-hati**, atau **Waspada** beserta langkah yang perlu dilakukan.

Proyek mata kuliah Pengembangan Aplikasi Bergerak, Informatika, Universitas Islam Indonesia.

**Aplikasi ini bersifat edukasi dan bukan pengganti dokter.**

## Fitur

- **Cek Gejala:** 4 pertanyaan ya/tidak, lalu muncul status dan langkahnya.
- **Ukur Napas:** mencatat angka tiupan napas dan membandingkannya dengan angka terbaik pengguna.
- **Catat Obat:** mencatat obat pencegah dan obat darurat, dengan peringatan bila obat darurat terlalu sering dipakai.
- **Polusi:** kategori udara saat ini, perkiraan beberapa hari, dan waktu yang lebih aman untuk keluar.
- **Riwayat:** hasil cek sebelumnya, bisa disaring dan dihapus.
- **Asisten AI:** menjawab pertanyaan seputar asma setelah pengguna memberi izin.
- **Notifikasi:** peringatan polusi dan pengingat obat.

Cek gejala, tiupan napas, catatan obat, dan riwayat tetap berjalan tanpa internet.

## Cara status ditentukan

Aplikasi memakai pohon keputusan dengan tiga pertanyaan:

| Urutan | Pertanyaan | Ya | Tidak |
|---|---|---|---|
| 1 | Gejala 3–4 "Ya" atau tiupan napas di bawah 50%? | Waspada, selesai | Lanjut |
| 2 | Gejala 1–2 "Ya" atau tiupan napas 50–79%? | Sementara Hati-hati | Sementara Aman |
| 3 | PM2.5 mulai 55,5 µg/m³? | Naik satu tingkat | Status tetap |

Data yang belum ada dilewati. Aturan ini belum diuji secara klinis.

## Tim APKita

| Bagian | Isi | Penanggung jawab |
|---|---|---|
| 1. Fondasi | Navigasi, tema, pengaturan, Onboarding, Profil, penyambung antarbagian | (Azhar Rasyid WIsnadi 23523051) |
| 2. Pencatatan | Ukur Napas, Catat Obat, database Room | (Orian Edsel Devanindra 24523149) |
| 3. Polusi | Halaman Polusi, data Open-Meteo, lokasi, waktu aman keluar | (Muhammad Zayyan Achnaf 24523147) |
| 4. Penilaian Risiko | Cek Gejala, pohon keputusan, Hasil Cek, Riwayat | (Luqman Hakim Ar-Razi 24523222) |
| 5. Pendukung | Beranda, Asisten AI, tugas latar belakang, notifikasi | (Fairuz Ahnaf susatyo 24523222) |

Repositori ini disusun ulang pada 28 Desember 2026, setelah aplikasi selesai, untuk mencatat pembagian tanggung jawab tiap anggota. Riwayat pengembangan sejak 5 Desember 2026 ada di [repositori lama](https://github.com/Lhizaaa/Udarasa).

## Teknologi

| Kebutuhan | Yang dipakai |
|---|---|
| Bahasa dan tampilan | Kotlin, Jetpack Compose, Material 3 |
| Arsitektur | MVVM, StateFlow, Navigation Compose |
| Penyimpanan | Room, DataStore |
| Jaringan | Retrofit, kotlinx.serialization |
| Latar belakang dan lokasi | WorkManager, Play Services Location |
| Asisten | Google Gemini |

## Susunan kode

Kode utama ada di `app/src/main/java/com/udarasa/app/`.

```
data/          database, API, pengaturan, dan repository
domain/        aturan penilaian dan model data
ui/            halaman, komponen, tema, dan navigasi
worker/        cek polusi dan pengingat obat terjadwal
notification/  notifikasi
di/            pembuatan objek yang dipakai bersama
```

## Menjalankan

Butuh Android Studio versi terbaru dan emulator atau HP dengan Android 8.0 ke atas.

1. Clone repositori ini, buka foldernya di Android Studio, lalu tunggu Gradle Sync selesai.
2. Jalankan konfigurasi `app`.
3. Opsional, untuk Asisten AI: isi `GEMINI_API_KEY` dan `GEMINI_MODEL` di `local.properties`. Tanpa kunci, Asisten berjalan dalam mode demo. Jangan commit file ini.

Menjalankan unit test:

```
./gradlew testDebugUnitTest
```

## Privasi

Catatan kesehatan disimpan di HP pengguna dan tidak ikut backup. Aplikasi hanya meminta lokasi perkiraan. Pertanyaan ke Asisten baru dikirim ke Gemini setelah pengguna memberi izin, tanpa nama dan koordinat.

## Sumber data

Data kualitas udara: Copernicus Atmosphere Monitoring Service (CAMS) via [Open-Meteo.com](https://open-meteo.com/), lisensi [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Data diolah oleh Udarasa (maksimum harian dan kategori AQI).
