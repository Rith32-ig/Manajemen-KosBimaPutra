# User Guide — Kos Bima Putra
 
Versi: 1.0.0
Tanggal: 05 Desember 2026
Kelompok: Kelas B - Kelompok 4
Anggota: Farid Ilham Alghifari (24880100  ), Dawwas zakka sutiono (24880100  ), Hanifah Eka Fauziah (24880100  ), Muhammad Dhiyaul Haque (2488010041)
Mata Kuliah: Pemrograman Mobile I
Dosen: Mohamad Firdaus, M.Kom
Universitas Islam Negeri Siber Syekh Nurjati Cirebon
 
> Panduan ini ditulis dari APK versi di atas. Bila versi aplikasi berubah,
> periksa kembali langkah dan screenshot di bawah — jangan mengikuti panduan
> dari versi lama. Screenshot di panduan ini diambil dari APK di perangkat,
> bukan dari mockup.
 
## Daftar Isi
 
1. Pengantar
2. Cara Instalasi
3. Akun & Peran
4. Panduan per Fitur
   - 4.1 Dashboard
   - 4.2 Menu
   - 4.3 Pesanan
   - 4.4 Laporan
   - 4.5 Pelanggan
   - 4.6 Prediksi Permintaan (Fitur AI)
5. Troubleshooting
6. FAQ
7. Changelog
 
## 1. Pengantar
 
[isi — 1 paragraf: aplikasi ini untuk siapa, masalah apa yang diselesaikan,
apa saja yang bisa dilakukan. Contoh: NasbakPintar adalah aplikasi pencatatan
dan penjualan nasi bakar untuk warung — admin mengelola menu, pesanan, dan
laporan, pelanggan memesan dari HP, kurir mengantar pesanan.]
 
Pengguna panduan ini: [isi — mis. admin warung, pelanggan, kurir].
 
## 2. Cara Instalasi

Aplikasi Kos Bima Putra dipasang di HP Android dari berkas APK yang dibagikan oleh Kelompok 4. Aplikasi ini tidak tersedia di Google Play Store.

### Langkah pemasangan

1. Unduh berkas APK dari https://drive.google.com/drive/folders/1CzizPV2f03EaM3G91la4QNd6b33uaG6C ke HP Android Anda.
2. Buka berkas APK lewat aplikasi **File Saya** atau dari notifikasi unduhan.
3. Bila muncul peringatan "Instal dari sumber tidak dikenal", ketuk **Pengaturan** lalu aktifkan **Izinkan dari sumber ini** untuk aplikasi yang Anda pakai membuka APK (misalnya Chrome atau File Saya).
4. Kembali ke layar pemasangan, lalu ketuk **Instal**.
5. Bila Google Play Protect menampilkan peringatan, ketuk **Detail** lalu **Tetap instal**. Peringatan ini muncul karena aplikasi tidak berasal dari Play Store.
6. Setelah selesai, ketuk **Buka** atau cari ikon **Kos Bima Putra** di layar utama.

### Saat pertama kali dibuka

- Aplikasi menampilkan layar Landing dengan tombol **Masuk** berwarna biru.
- Aplikasi tidak meminta izin khusus saat pertama dibuka.
- Pastikan HP terhubung ke internet, karena login dan data dibaca dari server.
- Untuk **Masuk dengan Google**, aplikasi membuka jendela pemilihan akun Google, lalu kembali ke aplikasi secara otomatis.

### Informasi build

- File APK: `[KosBimaPutra-v1.0.0.apk]`, dibuild pada 05 Desember 2026
- Versi: 1.0.0
- Perangkat yang diuji: HP Android (Realme 9 pro, Android 13)
- Ukuran berkas: 108.8 MB

> Bila pemasangan gagal dengan pesan "Aplikasi tidak terpasang", hapus
> versi lama aplikasi (bila ada), lalu instal ulang.
 
## 3. Akun & Peran
 
[isi — tiga peran aplikasi: admin, pelanggan, kurir. Untuk tiap peran tulis:
cara mendaftar, cara masuk, dan apa saja yang bisa dilakukan.]
 
### Masuk (login)
 
1. Buka aplikasi — layar "Masuk ke Akun Anda" tampil.
2. Isi Email dan Password, lalu ketuk "Masuk sebagai Pelanggan".
3. Atau ketuk "Masuk dengan Google" untuk masuk memakai akun Google.
4. Bila muncul kotak "Email belum dikonfirmasi", buka email konfirmasi
   dari Supabase (periksa juga folder spam) atau ketuk
   "Kirim ulang email konfirmasi".
 
> Perhatian: tombol "Lupa Password?" pada layar login saat ini belum
> berfungsi (versi [isi]). Bila lupa password, hubungi pengelola.
> Tombol "Demo Admin (tanpa autentikasi)" hanya ada di development build
> dan TIDAK ADA di APK rilis — jangan dipakai sebagai cara masuk, dan jangan
> ditulis sebagai fitur di panduan ini.

## 4. Panduan per Fitur
 
Setiap panduan mengikuti pola yang sama: tujuan fitur, prasyarat, langkah
bernomor (satu aksi per langkah), apa yang terlihat di layar, dan apa yang
dilakukan bila gagal.
 
### 4.1 Dashboard Pengelola
[isi — ikuti pola di atas. Layar acuan: src/screens/admin/DashboardScreen.tsx.
Yang ada di layar: sapaan "Selamat datang, [nama]", kartu Total Pesanan,
Pendapatan Hari Ini, Dine-in / Take Away / Delivery, dan seksi Menu Terlaris.
Bila tidak ada data hari ini, tampil "Belum ada data hari ini". Tarik layar
ke bawah untuk memuat ulang. Ikon keluar di kanan atas mengeluarkan akun
dan kembali ke layar login.]
### 4.2 Data Penghuni

### 4.3 Pembayaran & Rekap

### 4.4 Prediksi Pendapatan (Fitur AI)

### 4.5 Akun Saya

### 4.6 Beranda Penghuni

### 4.7 Kirim Bukti Pembayaran

### 4.8 Lapor Keluhan

### 4.9 Pengumuman

### 4.10 Akun Saya (Penghuni)

### 
 
[isi — ikuti pola di atas. Layar acuan: src/screens/admin/DashboardScreen.tsx.
Yang ada di layar: sapaan "Selamat datang, [nama]", kartu Total Pesanan,
Pendapatan Hari Ini, Dine-in / Take Away / Delivery, dan seksi Menu Terlaris.
Bila tidak ada data hari ini, tampil "Belum ada data hari ini". Tarik layar
ke bawah untuk memuat ulang. Ikon keluar di kanan atas mengeluarkan akun
dan kembali ke layar login.]
 
 
## 5. Troubleshooting
 
[isi — salin dari Langkah 4 modul praktikum Pertemuan 13. Pola tiap item:
gejala → penyebab → perbaikan. Jangan menulis perbaikan yang belum dicoba.]
 
## 6. FAQ
 
[isi — pertanyaan yang sering ditanyakan pengguna. Contoh: apakah aplikasi
butuh internet? (fitur prediksi on-device tetap jalan tanpa internet;
data pesanan dan laporan butuh koneksi ke server). Tulis jawaban dari
perilaku aplikasi yang benar-benar diuji.]
 
## 7. Changelog
 
| Versi | Tanggal | Perubahan |
| ----- | ------- | --------- |
| [isi] | [isi]   | [isi — mis. tambah tab Prediksi, perbaiki label MA7] |
 
> Aturan: setiap build baru (naik versi) wajib memeriksa ulang panduan ini
> — langkah, screenshot, dan changelog diperbarui bersamaan dengan rilis.
