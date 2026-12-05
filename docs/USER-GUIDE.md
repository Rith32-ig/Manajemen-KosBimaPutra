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
**Tujuan**: layar utama penghuni — melihat lama menghuni, status pembayaran bulan ini, dan jalan pintas ke semua fitur penghuni.

**Prasyarat**: login sebagai Penghuni dengan akun yang sudah dihubungkan pengelola dan berstatus aktif.

1. Masuk dengan akun penghuni. Beranda tampil dengan sapaan "Halo" dan nama Anda.
2. Baca kartu biru di bagian atas: Lama menghuni (jumlah hari), nomor kamar, tanggal masuk, dan status Pembayaran bulan berjalan (contoh: "Belum bayar" atau "Lunas").
3. Ketuk Gabung Grup WhatsApp Koordinasi (tombol hijau) untuk membuka grup koordinasi kos.
4. Ketuk Laporkan Masalah / Keluhan Kos (tombol oranye) untuk membuat keluhan baru (lihat 4.10).
5. Gunakan empat jalan pintas: Izin Malam (4.6), Pengumuman (4.7), Aturan (4.8), dan Bukti Bayar (4.9).
6. Gulir ke bawah untuk melihat Keluhan Saya dan Riwayat Tagihan (daftar tagihan per bulan beserta statusnya, misalnya "Lunas").
7. Pindah antarlayar lewat bilah bawah: Beranda, Lapor, Info, dan Keluar. 
8. Ketuk Keluar untuk mengakhiri sesi dan kembali ke layar login.
9. Ketuk ikon profil di kanan atas untuk membuka Akun Saya (4.11).

**Bila gagal**: bila yang tampil adalah layar Akun dan bukan Beranda, akun Anda belum dihubungkan pengelola (lihat Troubleshooting).

### 4.6 Izin Pulang Malam
 
**Tujuan:** memberi tahu pengelola bahwa Anda akan pulang setelah gerbang dikunci (pukul 22.00), agar pengelola tidak menunggu.

**Prasyarat:** login sebagai Penghuni.
 
1. Di Beranda, ketuk **Izin Malam**. Jendela **Izin Pulang Malam** terbuka.
2. Isi **Perkiraan jam tiba** (contoh: 23:00).
3. Pilih **Alasan** dari daftar pilihan (contoh: "Kuliah / tugas kelompok").
4. Isi **Catatan** bila perlu — kolom ini opsional (contoh: pulang dijemput teman).
5. Ketuk **Kirim Izin**.
6. Untuk membatalkan, ketuk tombol **X** di kanan atas jendela.
 
**Bila gagal:** periksa koneksi internet lalu kirim ulang. Ingatlah bahwa aturan kos mewajibkan konfirmasi ke pengelola untuk pulang malam (lihat 4.8).
 
### 4.7 Pengumuman
 
**Tujuan:** membaca informasi dari pengelola kos.
**Prasyarat:** login sebagai Penghuni.
 
1. Ketuk tab **Info** di bilah bawah, atau ketuk **Pengumuman** di Beranda.
2. Layar **Pengumuman — Dari pengelola kos** tampil. Pengumuman dari pengelola muncul di layar ini.
3. Ketuk **Beranda** di bilah bawah untuk kembali.
 
**Catatan:** bila pengelola belum membuat pengumuman, layar ini tampil kosong seperti pada gambar.
 
### 4.8 Aturan & Kontak Darurat
 
**Tujuan:** membaca aturan kos dan menghubungi pengelola.
**Prasyarat:** login sebagai Penghuni.
 
1. Di Beranda, ketuk **Aturan**. Jendela **Aturan & Kontak Darurat** terbuka.
2. Baca daftar aturan. Pada contoh: gerbang dikunci pukul 22.00, pulang malam wajib konfirmasi ke pengelola, kerusakan fasilitas dilaporkan lewat aplikasi atau WhatsApp, dan jaga kebersihan serta ketenangan bersama.
3. Di bagian bawah terdapat nama pengelola kos. Ketuk tombol hijau **Hubungi** untuk menghubungi pengelola lewat WhatsApp.
4. Ketuk tombol **X** untuk menutup jendela.
 
**Bila gagal:** bila tombol Hubungi tidak membuka WhatsApp, pastikan aplikasi WhatsApp terpasang di HP.
 
### 4.9 Unggah Bukti Bayar
 
**Tujuan:** mengirim bukti transfer pembayaran sewa.

**Prasyarat:** login sebagai Penghuni dan sudah memiliki foto bukti transfer di HP.
 
1. Di Beranda, ketuk **Bukti Bayar**. Jendela **Unggah Bukti Bayar** terbuka.
2. Pilih **Periode** pembayaran dari daftar (contoh: November 2026).
3. Isi **Nominal (Rp)** dengan angka saja, tanpa titik atau koma (contoh: 1200000).
4. Ketuk kotak **Ketuk untuk pilih foto**, lalu pilih foto bukti transfer dari galeri.
5. Ketuk **Kirim Bukti**.
6. Untuk membatalkan, ketuk tombol **X** di kanan atas jendela.
 

**Bila gagal:** pastikan periode, nominal, dan foto sudah terisi sebelum mengirim, dan koneksi internet aktif.
 
### 4.10 Lapor Keluhan
 
**Tujuan:** melaporkan kerusakan atau masalah di kos kepada pengelola.

**Prasyarat:** login sebagai Penghuni.
 
1. Ketuk tab **Lapor** di bilah bawah, atau ketuk **Laporkan Masalah / Keluhan Kos** di Beranda. Layar **Keluhan Baru** terbuka.
2. Pilih kategori: **Wi-Fi**, **Fasilitas**, **Air**, atau **Listrik**. Kategori terpilih berwarna biru.
3. Isi **Ceritakan masalahnya** dengan penjelasan singkat (contoh: air di kamar mandi mati sejak pagi).
4. Ketuk kotak **Ketuk untuk memilih foto** untuk melampirkan **Foto bukti**. Format JPG/PNG, maksimal 5 MB.
5. Ketuk **Kirim Laporan**.
6. Keluhan yang sudah dikirim dapat dilihat di bagian **Keluhan Saya** pada Beranda. Ketuk tombol panah kembali untuk keluar dari layar ini.
 
**Bila gagal:** bila foto tidak bisa dipilih, pastikan formatnya JPG/PNG dan ukurannya tidak melebihi 5 MB.
 
### 4.11 Akun Saya
 
**Tujuan:** melihat data akun dan mengelola cara masuk. Layar ini juga menjadi layar awal bagi akun yang belum dihubungkan pengelola.
**Prasyarat:** login (Penghuni maupun Pengelola).
 
1. Ketuk ikon profil di kanan atas Beranda. Layar **Akun Saya** terbuka.
2. Bagian atas menampilkan nama, **Peran**, **Email**, **Nomor HP**, dan **Metode masuk** (contoh: Nomor HP).
3. Untuk mengganti password: ketuk **Ubah Password**, isi password baru (minimal 8 karakter), lalu simpan.
4. Untuk mengganti email: ketuk **Ubah Email**, isi email baru, lalu simpan.
5. Untuk mengganti nomor HP: ketuk **Ubah Nomor HP**, isi nomor baru, lalu simpan.
6. Untuk menambah Google sebagai cara masuk: ketuk **Hubungkan akun Google** dan pilih akun Google. Google ditambahkan ke akun yang sama, tidak membuat akun baru.
7. Ketuk **Keluar** (tombol merah) untuk mengakhiri sesi, atau tombol panah kembali untuk kembali ke Beranda.
 
**Catatan:** pada contoh, kolom Email kosong karena akun ini masuk dengan nomor HP. Mengisinya lewat **Ubah Email** menambah email sebagai data akun.
 
**Bila gagal:** bila Hubungkan akun Google gagal, periksa koneksi internet lalu coba lagi.
 
## 5. Troubleshooting

Pola: gejala → penyebab → perbaikan. Perbaikan yang belum dicoba ditandai "belum teruji".
 
| Gejala | Penyebab yang paling mungkin | Perbaikan |
|---|---|---|
| Setelah mendaftar sendiri, hanya layar Akun Saya yang terbuka | Akun belum dihubungkan ke data penghuni (disengaja agar tidak tertaut ke penghuni yang salah) | Minta pengelola memakai **Hubungkan Akun**, lalu masuk ulang (teruji — bukti laporan Pertemuan 10) |
| Pesan "Akun sudah tidak aktif" saat masuk | Penghuni berstatus Keluar dan akunnya diblokir | Hubungi pengelola; bila kembali tinggal, pengelola dapat mengaktifkan kembali akun lama (teruji) |
| Pendaftaran email ditolak | Email sudah dipakai akun Google | Masuk dengan **Masuk dengan Google** (teruji) |
| Kotak "Email belum dikonfirmasi" | Tautan konfirmasi belum diklik | Buka email konfirmasi dari Supabase, periksa folder spam (belum teruji di APK) |
| Login OTP SMS tidak bisa dipakai | Kirim SMS memerlukan biaya per SMS (kendala nyata, laporan Pertemuan 10) | Masuk dengan email, nomor HP + password, atau Google; atau minta pengelola mengatur ulang password |
| Tambah penghuni ditolak | Nomor kamar tidak ada atau sudah terisi | Periksa nomor kamar (belum teruji di APK) |
| Layar Prediksi menampilkan "Data belum mencukupi" | Kurang dari 3 bulan lengkap dengan pembayaran Lunas | Catat pembayaran tiap bulan sampai cukup (teruji — 15 unit test, laporan Pertemuan 11) |
| MAE/RMSE dan rentang tidak muncul | Riwayat belum mencapai 5 bulan lengkap | Normal; tunggu data bertambah (teruji) |
| Penghuni melihat "akses ditolak" di Prediksi | Fitur hanya untuk Pengelola | Masuk sebagai Pengelola (teruji — bukti laporan Pertemuan 11) |
| Prediksi memakai jalur cadangan | Migrasi fungsi `riwayat_pendapatan_bulanan()` belum dijalankan di Supabase | Jalankan migrasi sesuai urutan nama file; untuk tim pengembang (belum teruji) |
| Login Google tidak kembali ke aplikasi saat dijalankan lewat Expo Go | Alamat callback `exp://…` berubah bila IP laptop berubah | Daftarkan alamat baru di Redirect URLs Supabase; tidak berlaku untuk APK rilis; untuk tim pengembang (kendala nyata) |
| Foto keluhan atau bukti bayar tidak bisa dilampirkan | Format atau ukuran tidak sesuai | Pakai JPG/PNG maksimal 5 MB (belum teruji) |
 
[isi — tambahkan masalah lain yang benar-benar terjadi saat menguji APK]
 
## 6. FAQ
 
**Apakah aplikasi butuh internet?**
Ya. Masuk, data penghuni, pembayaran, dan prediksi dibaca dari server (Supabase). [isi — konfirmasi dari pengujian offline di APK]
 
**Siapa saja yang bisa memakai aplikasi ini?**
Dua peran: Pengelola (mengelola penghuni, pembayaran, rekap, dan prediksi) dan Penghuni (beranda, izin malam, pengumuman, aturan, bukti bayar, keluhan, akun). Peran ditentukan oleh data akun, lalu pengguna diarahkan sesuai perannya.
 
**Di mana data saya disimpan?**
Di Supabase (database dan autentikasi). Aplikasi menyimpan sesi masuk di perangkat agar Anda tetap masuk setelah aplikasi dibuka kembali.
 
**Bagaimana cara memperbarui aplikasi?**
Instal APK versi baru (versi = versionName di app.json). [isi — konfirmasi bahwa belum ada pembaruan otomatis (OTA); jangan ditulis sebagai fitur]
 
**Apakah data penghuni yang keluar hilang?**
Tidak. Statusnya menjadi Keluar dan akunnya diblokir; data pembayaran dan keluhan tetap tersimpan.
 
**Seberapa akurat prediksi pendapatan?**
Bergantung pada jumlah bulan data. Di bawah 6 bulan hasilnya hanya indikatif; mulai 6 bulan model dipilih otomatis. Hasil tetap perkiraan, bukan jaminan.
 
## 7. Changelog
 
| Versi | Tanggal | Perubahan |
| ----- | ------- | --------- |
| 1.0.0 | 05 Desember 2026 | Panduan pertama. Mencakup: satu form masuk untuk semua peran; rekap pembayaran sudah/belum bayar dengan filter bulan dan tahun; akun penghuni dikelola pengelola (tambah, atur password, hubungkan akun, penghuni keluar); masuk dengan Google, pendaftaran, lupa password, Akun Saya; tab Prediksi dan penghapusan peran pemilik; fitur penghuni (izin pulang malam, pengumuman, aturan, bukti bayar, lapor keluhan). |
 
> Aturan: setiap build baru (naik versi) wajib memeriksa ulang panduan ini
> — langkah, screenshot, dan changelog diperbarui bersamaan dengan rilis.
 