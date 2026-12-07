# Proyek Kelompok 4 — Kos Bima Putra

Repositori bersama proyek **Kos Bima Putra** (Kelompok 4), aplikasi mobile manajemen kos berbasis peran (**Pengelola** dan **Penghuni**) menggunakan Expo (React Native) dan Supabase untuk memantau kondisi kamar, mengelola data penghuni & akun login, mencatat serta merekap pembayaran sewa, menindaklanjuti keluhan, hingga memprakirakan pendapatan bulanan.

## Rilis & Unduh Aplikasi (`v1.0.0`)

Berkas **APK Android (`v1.0.0`)** dan arsip **Source Code (`.zip`)** tersedia melalui tautan berikut:

| Artefak Rilis | Tautan | Keterangan |
|---|---|---|
| **Unduh APK (`v1.0.0`)** | [Google Drive (`KosBimaPutra-v1.0.0.apk`)](https://drive.google.com/drive/folders/1CzizPV2f03EaM3G91la4QNd6b33uaG6C) | Berkas **`.apk`** Android (`version 1.0.0`, dibuild 5 Desember 2026, ukuran `108.9 MB`, Expo SDK 58, diuji pada Realme 9 Pro / Android 13). |
| **Source Code (`.zip`)** | [Unduh `main.zip`](https://github.com/Rith32-ig/Manajemen-KosBimaPutra/archive/refs/heads/main.zip) | Arsip source code dari branch `main` repositori [Manajemen-KosBimaPutra](https://github.com/Rith32-ig/Manajemen-KosBimaPutra). |
| **Panduan Instalasi APK** | [User Guide — Cara Instalasi](./docs/USER-GUIDE.md#2-cara-instalasi) | Langkah pemasangan berkas `.apk` pada perangkat Android serta catatan penggunaan awal. |

## Dokumentasi & Laporan (Komponen UAS)

- [Laporan Fitur AI Prakiraan Pendapatan (Pertemuan 11)](./Laporan-Praktikum-Pertemuan11.md)
- [Laporan Revisi CRUD Akun Penghuni & Login Google (Pertemuan 10)](./Laporan-Praktikum-Pertemuan10.md)
- [Laporan Integrasi Database Supabase (Pertemuan 9)](./Laporan-Praktikum-Pertemuan9.md)
- [Laporan Perbaikan Pasca-UTS](./PerbaikanUTS.md)
- [User Guide (Panduan Pengguna)](./docs/USER-GUIDE.md) · [Versi DOCX](./docs/USER-GUIDE.docx)
- [Skrip Video Demo](./docs/SKRIP-VIDEO-DEMO.md)
- [Folder Screenshot APK (35 tangkapan layar)](./docs/screenshot/)

## Menjalankan Proyek

Kode sumber aplikasi Expo (`src/`, `app.json`, `package.json`) berada langsung di direktori utama repositori ini. Siapkan variabel lingkungan Supabase dari [`.env.example`](./.env.example) (`EXPO_PUBLIC_SUPABASE_URL` dan `EXPO_PUBLIC_SUPABASE_KEY`), lalu jalankan:

```bash
npm install
npx expo start
```

Perintah tambahan untuk pengembangan:

```bash
npx expo lint        # Pemeriksaan linter
npx tsc --noEmit     # Pemeriksaan tipe TypeScript
```

## Tim Pengembang (Kelas B — Kelompok 4)

Mata Kuliah **Pemrograman Mobile I** · Dosen Pengampu: **Mohamad Firdaus, M.Kom** · Universitas Islam Negeri Siber Syekh Nurjati Cirebon

| Nama | NIM |
|---|---|
| Farid Ilham Alghifari | `2488010066` |
| Dawwas Zakka Sutiono | `2488010015` |
| Hanifah Eka Fauziah | `2488010060` |
| Muhammad Dhiyaul Haque | `2488010041` |
