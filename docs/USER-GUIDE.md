# User Guide — Kos Bima Putra
 
Versi: 1.0.0
Tanggal: 05 Desember 2026
Kelompok: Kelas B - Kelompok 4
Anggota: Farid Ilham Alghifari (2488010066), Dawwas zakka sutiono (2488010015), Hanifah Eka Fauziah (2488010060), Muhammad Dhiyaul Haque (2488010041)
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
 
**KATA PENGANTAR**

Puji syukur penulis panjatkan ke hadirat Allah SWT atas limpahan rahmat dan karunia-Nya, sehingga penulis dapat menyelesaikan proyek dan laporan "Aplikasi Manajemen Kos Bima Putra" ini untuk memenuhi tugas mata kuliah Pemrograman Mobile. Aplikasi ini dirancang untuk pengelola dan penghuni kos guna mengatasi pengelolaan kos yang masih manual, seperti pencatatan data penghuni, pemantauan pembayaran sewa, dan penanganan keluhan yang mudah terlewat. Pengelola dapat memantau kondisi kos melalui dasbor, mengelola data penghuni, memantau pembayaran, dan menindaklanjuti keluhan, sedangkan penghuni dapat melihat informasi hunian, melaporkan keluhan langsung dari ponsel, dan mengelola akunnya, dengan pilihan masuk melalui email, akun Google, atau kode OTP nomor HP. Penulis mengucapkan terima kasih kepada Bapak Mohamad Firdaus, M.Kom selaku dosen pengampu, seluruh anggota Kelompok 4 atas kerja samanya, serta semua pihak yang telah membantu. Penulis menyadari laporan ini masih memiliki kekurangan, sehingga kritik dan saran yang membangun sangat diharapkan, dan semoga laporan ini bermanfaat bagi pembaca serta pengembangan aplikasi sejenis.

Cirebon, 5 Desember 2026

Penulis, Kelompok 4
 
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

Aplikasi ini memiliki dua peran, yaitu Pengelola dan Penghuni. Peran tidak dipilih pengguna saat masuk, tetapi dibaca otomatis dari data akun yang terdaftar di database, sehingga setiap pengguna langsung diarahkan ke tampilan dashboard sesuai dengan peran masing-masing.

**Pengelola**
* **Cara mendaftar :** Tidak ada pendaftaran mandiri dari aplikasi. Akun Pengelola disiapkan oleh pengembang dengan mengatur peran akun menjadi pengelola di database. 
* **Cara masuk :** Email dan password, nomor HP dan password, kode OTP SMS, akun Google, sesuai dengan akun yang terdaftar.
* **Yang bisa dilakukan :** Memantau kondisi kos di dashoard, mengelola data penghuni, mencatat dan memnatau pembayaran, serta menindaklanjuti keluhan. Pengelola juga mengelola akun penghuni yaitu : membuat akun nomor HP, mengatur ulang password, menghubungkan akun yang sudah terdaftar ke data penghuni, dan menandai penghuni yang sudah keluar.

**Penghuni**
* **Cara Mendaftar :** Terdapat dua cara. Pertama, mendaftar sendiri lewat halaman Daftar dengan nama, email, dan password kemudian verifikasi lewat tautan yang dikirim ke email, atau langsung menggunakan akun Google. Kedua, Pengelola membuat akun dengan nomor HP. Akun yang mendaftar sendiri belum tertaut ke data penghuni manapun sampai Pengelola menghubungkannya secara manual.
* **Cara Masuk :** Email dan password, nomor HP dan password, kode OTP SMS, atau akun Google. Penghuni yang belum dihubungkan yang sudah tidak aktif ditolak dan diminta menghubungi pengelola.
* **Yang bisa dilakukan :** Melihat beranda berisi informasi hunian dan pembayaran, melaporkan keluhan, membaca pengumuman, serta mengelola akun (mengubah password, email, nomor HP, dan hubungkan akun Google).
 
### Masuk (login)
 
Bagian ini menjelaskan cara masuk ke aplikasi Kos Bima Putra. Peran pengguna (Pengelola atau Penghuni) dikenali otomatis dari akun, sehingga tidak perlu dipilih saat masuk.

**1. Halaman beranda**

Saat aplikasi dibuka, halaman beranda Kos Bima Putra tampil lebih dulu. Halaman ini bisa dilihat siapa saja tanpa masuk dan berisi:

- Nama kos dan tombol **Masuk** di pojok kanan atas.
- Lencana "Berdiri sejak 2000 · 35 kamar", judul, dan deskripsi singkat (hunian dua lantai di Jalan Perjuangan No. 72 dengan pengawasan CCTV).
- Tombol **Masuk** berwarna biru di bawah deskripsi (fungsinya sama dengan tombol di pojok kanan atas).
- Ringkasan angka: 35 kamar, 25+ tahun beroperasi, dan pantauan CCTV 24 jam.
- Foto kos beserta keterangan lokasi dan jam gerbang dikunci (22.00).
- Bagian **Fasilitas & Layanan**.

Untuk masuk, ketuk tombol **Masuk**.

**2. Halaman masuk**

Layar **Masuk** menyediakan dua tab: **Email** (tampil lebih dulu) dan **Nomor HP**.

**3. Langkah-langkah masuk**

* **Cara A. Email dan password**

    1. Pastikan tab **Email** aktif.
    2. Isi kolom **Email**, misalnya `nama@email.com`.
    3. Isi kolom **Password**. Ketuk ikon mata untuk menampilkan atau menyembunyikan password.
    4. Ketuk **Masuk**.

* **Cara B. Nomor HP dan password**

    1. Ketuk tab **Nomor HP**, lalu pastikan pilihan **Password** aktif.
    2. Isi kolom **Nomor HP** dengan format +62, misalnya `+62 812-3456-7890`.
    3. Isi kolom **Password**.
    4. Ketuk **Masuk**.

* **Cara C. Kode SMS (OTP)**

    1. Ketuk tab **Nomor HP**, lalu pilih **Kode SMS (OTP)**.
    2. Isi kolom **Nomor HP** dengan nomor yang terdaftar di akun.
    3. Ketuk **Kirim Kode SMS**.
    4. Di layar **Masukkan kode OTP**, isi 6 digit kode dari SMS. Kode berlaku 5 menit.
    5. Ketuk **Verifikasi**.
    6. Jika SMS belum datang, tunggu hitung mundur 60 detik selesai, lalu ketuk **Kirim ulang kode**.

* **Alternatif. Masuk dengan Google**

    1. Ketuk **Masuk dengan Google** di bagian bawah kartu masuk.
    2. Pilih akun Google yang sudah terhubung ke akun Kos Bima Putra.

**4. Setelah berhasil masuk**

- **Pengelola** diarahkan ke dasbor.
- **Penghuni** diarahkan ke beranda penghuni.
- **Penghuni baru** yang belum dihubungkan oleh Pengelola hanya dapat membuka halaman Akun sampai Pengelola menghubungkannya.

**5. Jika masuk gagal**

| Pesan yang tampil | Penyebab dan tindakan |
|---|---|
| Email wajib diisi / Password wajib diisi | Kolom masih kosong. Isi kolom tersebut. |
| Format email tidak valid | Email tidak lengkap. Periksa tanda @ dan domain. |
| Masukkan nomor HP valid dengan format +62… | Nomor tidak valid. Periksa penulisan nomor. |
| Email/nomor HP atau password salah. | Email atau nomor salah, password salah, atau akun belum terdaftar. Periksa kembali, atau daftar dulu bila belum punya akun. |
| Email belum diverifikasi… | Buka email verifikasi (cek juga folder spam), klik tautannya, lalu masuk lagi. |
| Akun sudah tidak aktif. Hubungi pengelola kos. | Akun penghuni sudah dinonaktifkan. Hubungi pengelola. |
| Kode OTP salah. Sisa percobaan: … | Kode salah. Masukkan ulang dengan benar. |
| Kode kedaluwarsa. Minta kode baru. | Kode lewat 5 menit. Ketuk **Kirim ulang kode**. |
| Terlalu banyak kode salah. Dikunci … | Salah kode 5 kali berturut-turut. Tunggu 5 menit. |

> **Catatan:** Aplikasi sengaja tidak membedakan email salah, password salah, dan akun belum terdaftar. Ketiganya menampilkan pesan yang sama supaya orang lain tidak dapat menebak akun yang terdaftar. Demikian pula, jika nomor HP belum terdaftar, layar OTP tetap tampil tetapi SMS tidak akan dikirim. Hubungi pengelola untuk mendaftarkan nomor tersebut.

**6. Lupa password atau belum punya akun**

- **Lupa password:** di tab **Email**, ketuk **Lupa password?**, isi email akun, lalu buka tautan yang dikirim untuk membuat password baru.
- **Belum punya akun:** ketuk **Belum punya akun? Daftar dengan email** di bagian bawah layar.
- **Kembali ke awal:** ketuk **← Kembali ke beranda**.

## 4. Panduan per Fitur

## Panduan Pengelola

Setelah masuk, Pengelola melihat **enam menu** di bagian bawah layar: **Dashboard**, **Penghuni**, **Pembayaran**, **AI Forecasting**, **Keluhan**, dan **Pengumuman**. Setiap panduan di bawah memakai langkah bernomor (satu aksi per langkah) dan menyebutkan apa yang dilakukan bila gagal.

---

### 4.1 Dashboard

![Dashboard Pengelola](gambar/pengelola-dashboard.png)

Dashboard memberi ringkasan kondisi kos bulan berjalan. Di bagian atas tertulis bulan dan tahun, alamat kos, serta nama Pengelola yang sedang masuk.

**Yang ada di layar**

| Bagian | Isi |
|---|---|
| **Status Kamar** | Jumlah kamar terisi dibanding total (contoh 15 / 35), bilah persentase, serta jumlah kamar terisi dan tidak terisi. |
| **Pemasukan Bulan Ini** | Total pembayaran lunas bulan ini dalam jutaan rupiah, beserta persentase naik (▲) atau turun (▼) dibanding bulan lalu. Ada tautan **Lihat prediksi AI →**. |
| **Tagihan Menunggak** | Jumlah penghuni yang belum lunas bulan ini dan total nominalnya. |
| **Keluhan Aktif** | Jumlah keluhan yang belum selesai, dengan tautan **Lihat papan keluhan →**. |
| **Status Tagihan Bulan Ini** | Daftar penghuni beserta kamar, periode, nominal, dan lencana **Menunggu** (belum bayar) atau **Lunas**. |

**Langkah**
1. Ketuk tab **Dashboard** di bagian bawah layar.
2. Baca empat kartu ringkasan di bagian atas.
3. Geser layar ke bawah untuk melihat **Status Tagihan Bulan Ini**.
4. Ketuk **Lihat papan keluhan →** untuk langsung membuka menu Keluhan.
5. Ketuk **Lihat prediksi AI →** untuk membuka menu AI Forecasting.
6. Ketuk **Akun** di pojok kanan atas untuk membuka halaman profil.
7. Ketuk **Keluar** di pojok kanan atas untuk langsung mengakhiri sesi dan kembali ke halaman beranda, tanpa dialog konfirmasi.

**Bila gagal**
- Jika angka bernilai 0 atau daftar kosong, berarti belum ada data pembayaran bulan ini. Catat pembayaran lewat menu Pembayaran.
- Jika data tidak muncul sama sekali, periksa koneksi internet, lalu pindah ke tab lain dan kembali ke Dashboard.

---

### 4.2 Penghuni

![Data Penghuni & Kamar](gambar/pengelola-penghuni.png)

Menu **Penghuni** ("Data Penghuni & Kamar") berisi semua penghuni aktif. Setiap kartu menampilkan nama, nomor kamar, **Tipe Sewa**, **No. WA**, dan **Tgl Masuk**.

**Mencari penghuni**
1. Ketuk tab **Penghuni**.
2. Ketuk kolom **Cari nama / kamar…**.
3. Ketik nama, nomor kamar, atau nomor HP. Daftar menyaring otomatis.
4. Ketuk ikon WhatsApp hijau di samping nomor untuk menghubungi penghuni.

**Menambah penghuni baru**
1. Ketuk tombol **+** di pojok kanan bawah.
2. Isi **Nama lengkap**.
3. Isi **No. Kamar**, misalnya A-12.
4. Isi **No. HP** penghuni. Nomor ini dipakai penghuni untuk masuk.
5. Isi **Password awal** (minimal 8 karakter).
6. Isi **Tanggal masuk** dengan format YYYY-MM-DD, atau kosongkan untuk memakai hari ini.
7. Aktifkan atau matikan pilihan **Kirim info aturan kos via WhatsApp**.
8. Ketuk **Simpan**. Pesan "Penghuni & akun login dibuat ✓" menandakan berhasil.
9. Sampaikan nomor HP dan password awal kepada penghuni.

**Mengatur password penghuni**
1. Pada kartu penghuni, ketuk **Atur Password**.
2. Isi **Password baru** (minimal 8 karakter).
3. Ketuk **Konfirmasi**.
4. Sampaikan password baru kepada penghuni.

**Menandai penghuni keluar**
1. Pada kartu penghuni, ketuk **Penghuni Keluar**.
2. Baca keterangan: status penghuni menjadi Keluar dan akunnya diblokir. Data riwayat tidak dihapus.
3. Ketuk **Konfirmasi**.

**Bila gagal**

| Pesan | Tindakan |
|---|---|
| Nama wajib diisi / Nomor kamar wajib diisi / Nomor HP wajib diisi (untuk login) | Lengkapi kolom yang kosong. |
| Password awal minimal 8 karakter | Gunakan password yang lebih panjang. |
| Nomor kamar tidak ditemukan | Periksa penulisan nomor kamar. |
| Kamar sudah terisi penghuni aktif | Pilih kamar lain, atau tandai penghuni lama **Keluar** lebih dulu. |
| Akun lama ditemukan | Nomor HP pernah dipakai penghuni sebelumnya. Ketuk **Aktifkan kembali** untuk memakai akun lama dengan password baru, atau **Batal**. |

---

### 4.3 Pembayaran

![Catat Pembayaran](gambar/pengelola-pembayaran.png)

Menu **Pembayaran** dipakai untuk mencatat pembayaran sewa, membuat kuitansi, dan merekap siapa yang sudah atau belum membayar.

**Mencatat pembayaran**
1. Ketuk tab **Pembayaran**.
2. Pada **Catat Pembayaran**, pilih **Penghuni** dari daftar. Nominal terisi otomatis sesuai harga sewa kamarnya.
3. Pilih **Metode**: **Transfer** atau **Cash**.
4. Pilih **Bulan** dan **Tahun** tagihan.
5. Periksa **Nominal (Rp)**. Ubah jika jumlah yang dibayar berbeda.
6. Ketuk **Simpan & Buat Kuitansi**. Pesan "Pembayaran tersimpan ✓" menandakan berhasil.

**Kuitansi digital**

1. Geser layar ke bawah ke bagian **Preview Kuitansi Digital**.
2. Periksa isi kuitansi: nomor kuitansi, nama penghuni, nomor kamar, periode, metode, tanggal, dan jumlah. Cap **LUNAS** muncul di kuitansi.
3. Lencana **Pratinjau** (kuning) berarti belum disimpan. Lencana **Tersimpan** (hijau) berarti sudah tersimpan.
4. Ketuk **Bagikan ke WhatsApp** untuk mengirim isi kuitansi ke penghuni.

**Rekap pembayaran**
1. Geser layar ke bagian **Rekap Pembayaran**.
2. Pilih **Bulan** dan **Tahun**.
3. Lihat jumlah **Sudah bayar** (hijau) dan **Belum bayar** (merah), serta total pemasukan periode tersebut.
4. Pilih **Semua**, **Sudah bayar**, atau **Belum bayar** untuk menyaring daftar penghuni.
5. Geser lebih jauh untuk melihat **Riwayat Transaksi** dan **Terlambat Bayar**.

**Bila gagal**
- "Nominal wajib diisi": isi nominal dengan angka lebih dari 0.
- "Gagal menyimpan": periksa koneksi internet, lalu ketuk **Simpan & Buat Kuitansi** lagi.
- Jika daftar penghuni kosong, tambahkan penghuni lebih dulu di menu Penghuni.

---

### 4.4 AI Forecasting

![AI Forecasting Keuangan](gambar/pengelola-forecasting.png)

Menu **AI Forecasting** ("AI Forecasting Keuangan") menampilkan prakiraan pendapatan bulanan Kos Bima Putra berdasarkan data pembayaran yang sudah tercatat.

**Yang ada di layar**
- **Kartu prediksi:** perkiraan pendapatan bulan depan (contoh: Januari 2027) dalam rupiah, dengan lencana **Indikatif** yang berarti angka ini perkiraan kasar, bukan jaminan.
- **Pendapatan Aktual & Prediksi:** grafik batang per bulan. Biru untuk bulan lengkap, biru muda untuk bulan berjalan yang belum lengkap, dan oranye untuk prediksi.
- **Tren Pendapatan:** arah pendapatan (Naik atau Turun), besar perubahan per bulan, dan jumlah bulan yang dihitung.
- **Evaluasi Model:** nama model yang dipakai (rata-rata bergerak 3 bulan) dan catatan kualitas data.
- **Rekomendasi:** saran singkat berdasarkan tren dan prediksi.

**Langkah**
1. Ketuk tab **AI Forecasting**.
2. Lihat angka prediksi pada kartu biru di bagian atas.
3. Geser ke bawah untuk membaca grafik, tren, evaluasi model, dan rekomendasi.
4. Ketuk **Muat ulang** di pojok kanan atas setelah ada pembayaran baru supaya prediksi diperbarui.

**Bila gagal**
- Jika muncul keterangan bahwa model belum dapat dievaluasi atau rentang belum tersedia, data pembayaran belum cukup. Lanjutkan mencatat pembayaran tiap bulan.
- Jika grafik atau angka tidak muncul, ketuk **Muat ulang** dan periksa koneksi internet.

---

### 4.5 Keluhan

![Monitoring & Tindak Lanjut Keluhan](gambar/pengelola-keluhan.png)

Menu **Keluhan** ("Monitoring & Tindak Lanjut Keluhan") menampilkan keluhan penghuni dalam empat tahap:

| Tahap | Arti |
|---|---|
| **Masuk** | Keluhan baru dari penghuni. |
| **Ditangani Mandiri** | Sedang ditangani langsung oleh Pengelola. |
| **Perlu Teknisi** | Perlu bantuan teknisi. |
| **Selesai** | Keluhan sudah tuntas. |

**Menindaklanjuti keluhan**
1. Ketuk tab **Keluhan**.
2. Ketuk salah satu tab di bagian atas (**Semua**, **Masuk**, **Ditangani Mandiri**, **Perlu Teknisi**, **Selesai**) untuk menyaring tahap.
3. Baca tiket: kategori dan ringkasan keluhan, nomor kamar, tanggal, serta prioritas (**Urgent**, **Sedang**, atau **Rendah**).
4. Ketuk tombol panah **→** pada tiket untuk memindahkannya satu tahap ke kanan. Pesan "Tiket dipindahkan ke: …" menandakan berhasil.
5. Ulangi langkah 4 sampai tiket mencapai **Selesai**.
6. Ketuk **Dashboard** di pojok kanan atas untuk kembali ke Dashboard.

**Pengingat Pengelola**
1. Geser ke bagian bawah halaman, ke catatan kuning **Pengingat Pengelola**.
2. Ketuk kolom **Tulis pengingat… (Enter)**.
3. Ketik pengingat, lalu tekan Enter.
4. Ketuk sebuah pengingat untuk mencoretnya sebagai selesai. Ketuk lagi untuk membatalkan.

**Bila gagal**
- "Belum ada tiket di kolom ini": belum ada keluhan pada tahap tersebut. Ini bukan kesalahan.
- Tiket hanya bisa dipindahkan maju, tidak bisa dikembalikan ke tahap sebelumnya.
- Jika muncul "Gagal memindahkan", periksa koneksi internet lalu coba lagi.

---

### 4.6 Pengumuman

![Pengumuman Pengelola](gambar/pengelola-pengumuman.png)

Menu **Pengumuman** dipakai untuk mengirim informasi ke seluruh penghuni. Penghuni menerimanya di menu **Info** (lihat 4.10).

**Mengirim pengumuman**
1. Ketuk tab **Pengumuman**.
2. Isi **Judul**, misalnya "Air mati sementara".
3. Pilih **Kategori**: **Info**, **Penting**, atau **Rutin**.
4. Isi **Isi pengumuman**.
5. Ketuk **Kirim Pengumuman**.
6. Periksa pengumuman yang terkirim di **Riwayat Pengumuman** (judul, kategori, isi, dan tanggal).

**Bila gagal**
- Bila ada kolom yang kosong, peringatan muncul di bawah kolom tersebut. Lengkapi lalu kirim lagi.

---

### 4.7 Akun Saya (profil)

![Akun Saya](gambar/pengelola-akun.png)

Halaman **Akun Saya** menampilkan nama, peran, email, nomor HP, dan metode masuk akun. Pengelola dapat mengubah password, email, dan nomor HP dari sini.

**Membuka halaman Akun**
1. Ketuk tab **Dashboard**.
2. Ketuk **Akun** di pojok kanan atas.
3. Ketuk panah kembali di pojok kiri atas untuk keluar dari halaman ini.

**Ubah Password**
1. Ketuk **Ubah Password** sampai formulirnya terbuka.
2. Isi **Password saat ini**.
3. Isi **Password baru**, lalu **Ulangi password baru**.
4. Ketuk **Simpan password**.

**Ubah Email**
1. Ketuk **Ubah Email**.
2. Isi **Email baru**.
3. Isi **Password saat ini (verifikasi identitas)**.
4. Ketuk **Kirim tautan konfirmasi**.
5. Buka email baru (cek juga folder spam), lalu klik tautan konfirmasi. Email baru berlaku setelah tautan diklik.

**Ubah Nomor HP**
1. Ketuk **Ubah Nomor HP**.
2. Isi **Nomor HP baru**.
3. Isi **Password saat ini (verifikasi identitas)**.
4. Ketuk **Kirim kode OTP**. Kode dikirim lewat SMS ke nomor baru.
5. Masukkan kode, lalu ketuk **Verifikasi nomor**.

**Keluar**
1. Geser ke bagian bawah halaman Akun.
2. Ketuk **Keluar** (tombol merah). Sesi langsung berakhir tanpa dialog konfirmasi.

**Bila gagal**
- "Password saat ini salah.": periksa kembali password lama.
- "Password minimal 8 karakter" atau "Password terlalu lemah": gunakan kombinasi huruf dan angka yang lebih panjang.
- Jika tautan konfirmasi email tidak datang, tunggu beberapa menit dan periksa folder spam. Jika muncul "Terlalu banyak permintaan email", tunggu lalu coba lagi.
- Jika kode OTP tidak datang, tunggu hitung mundur selesai lalu kirim ulang.
    
---

## Panduan Penghuni

Setelah masuk, Penghuni melihat **empat menu** di bagian bawah layar: **Beranda**, **Lapor**, **Info**, dan **Keluar**. Nomor merah pada gambar di bagian ini sama dengan nomor langkah.

### 4.8 Beranda Penghuni

![Beranda Penghuni](gambar/penghuni-beranda.png)

**Tujuan:** layar utama penghuni — melihat lama menghuni, status pembayaran bulan ini, dan jalan pintas ke semua fitur penghuni.

**Prasyarat:** masuk sebagai Penghuni dengan akun yang sudah dihubungkan pengelola dan berstatus aktif.

**Langkah**
1. Masuk dengan akun penghuni. Beranda tampil dengan sapaan "Halo" dan nama Anda.
2. Baca kartu biru di bagian atas: **Lama menghuni** (jumlah hari) dan nomor kamar, tanggal masuk, serta status **Pembayaran** bulan berjalan (contoh: "Belum bayar" atau "Lunas").
3. Ketuk **Gabung Grup WhatsApp Koordinasi** (tombol hijau). WhatsApp terbuka untuk bergabung ke grup koordinasi kos.
4. Ketuk **Laporkan Masalah / Keluhan Kos** (tombol oranye) untuk membuat keluhan baru (lihat 4.13).
5. Gunakan empat jalan pintas: **Izin Malam** (4.9), **Pengumuman** (4.10), **Aturan** (4.11), dan **Bukti Bayar** (4.12).
6. Geser layar ke bawah untuk melihat **Keluhan Saya** dan **Riwayat Tagihan** (daftar tagihan per bulan beserta statusnya, misalnya "Lunas").
7. Pindah antarlayar lewat bilah bawah: **Beranda**, **Lapor**, **Info**, dan **Keluar**. Ketuk **Keluar** untuk langsung mengakhiri sesi, tanpa dialog konfirmasi.
8. Ketuk ikon profil di pojok kanan atas untuk membuka **Akun Saya** (4.14).

![Beranda Penghuni setelah digeser](gambar/penghuni-beranda-gulir.png)

**Bila gagal**
- Bila yang tampil adalah layar Akun Saya dan bukan Beranda, akun Anda belum dihubungkan pengelola (lihat Troubleshooting).

---

### 4.9 Izin Pulang Malam

![Izin Pulang Malam](gambar/penghuni-izin-malam.png)

**Tujuan:** memberi tahu pengelola bahwa Anda akan pulang setelah gerbang dikunci (pukul 22.00), agar pengelola tidak menunggu.

**Prasyarat:** masuk sebagai Penghuni.

**Langkah**
1. Di Beranda, ketuk **Izin Malam**. Jendela **Izin Pulang Malam** terbuka.
2. Isi **Perkiraan jam tiba** (contoh: 23:00).
3. Pilih **Alasan** dari daftar pilihan (contoh: "Kuliah / tugas kelompok").
4. Isi **Catatan** bila perlu — kolom ini opsional (contoh: pulang dijemput teman).
5. Ketuk **Kirim Izin**.
6. Pesan **Izin terkirim ke pengelola ✓** muncul sebentar di bagian bawah layar, lalu Anda kembali ke Beranda.

Untuk membatalkan sebelum mengirim, ketuk tombol **X** di kanan atas jendela.

![Izin terkirim](gambar/penghuni-izin-terkirim.png)

**Bila gagal**
- Bila ada kolom yang kosong, peringatan muncul di bawah kolom tersebut. Lengkapi lalu kirim lagi.
- Periksa koneksi internet lalu kirim ulang. Aturan kos mewajibkan konfirmasi ke pengelola untuk pulang malam (lihat 4.11).

---

### 4.10 Info: Pengumuman & Notifikasi

![Info — Pengumuman](gambar/penghuni-info-pengumuman.png)

**Tujuan:** membaca pengumuman dan pengingat dari pengelola kos.

**Prasyarat:** masuk sebagai Penghuni.

**Langkah**
1. Ketuk tab **Info** di bilah bawah, atau ketuk **Pengumuman** di Beranda. Layar **Info** ("Pengumuman dan pengingat dari pengelola kos") tampil.
2. Ketuk tab **Pengumuman** atau **Notifikasi** di bagian atas.
3. Di tab **Pengumuman**, baca kartu pengumuman: judul, lencana kategori (contoh: **Penting**), isi, dan tanggal. Di tab **Notifikasi**, baca pengingat dari pengelola; bila belum ada, tampil tulisan "Belum ada notifikasi".
4. Ketuk **Beranda** di bilah bawah untuk kembali.

![Info — Notifikasi](gambar/penghuni-info-notifikasi.png)

**Bila gagal**
- "Belum ada notifikasi" bukan kesalahan: pengelola belum mengirim pengingat.
- Bila daftar tidak muncul, periksa koneksi internet lalu buka kembali tab **Info**.

---

### 4.11 Aturan & Kontak Darurat

![Aturan & Kontak Darurat](gambar/penghuni-aturan.png)

**Tujuan:** membaca aturan kos dan menghubungi pengelola.

**Prasyarat:** masuk sebagai Penghuni.

**Langkah**
1. Di Beranda, ketuk **Aturan**. Jendela **Aturan & Kontak Darurat** terbuka.
2. Baca daftar aturan. Pada contoh: gerbang dikunci pukul 22.00, pulang malam wajib konfirmasi ke pengelola, kerusakan fasilitas dilaporkan lewat aplikasi atau WhatsApp, dan jaga kebersihan serta ketenangan bersama.
3. Di bagian bawah terdapat nama pengelola kos. Ketuk tombol hijau **Hubungi**. WhatsApp terbuka untuk menghubungi pengelola.
4. Ketuk tombol **X** untuk menutup jendela.

**Bila gagal**
- Bila WhatsApp tidak terbuka saat **Hubungi** diketuk, pastikan aplikasi WhatsApp terpasang di HP (belum teruji).

---

### 4.12 Unggah Bukti Bayar

![Unggah Bukti Bayar](gambar/penghuni-bukti-bayar.png)

**Tujuan:** mengirim bukti transfer pembayaran sewa.

**Prasyarat:** masuk sebagai Penghuni dan sudah memiliki foto bukti transfer di HP.

**Langkah**
1. Di Beranda, ketuk **Bukti Bayar**. Jendela **Unggah Bukti Bayar** terbuka.
2. Pilih **Periode** pembayaran dari daftar (contoh: November 2026).
3. Isi **Nominal (Rp)** dengan angka saja, tanpa titik atau koma (contoh: 1200000).
4. Ketuk kotak **Ketuk untuk pilih foto**, lalu pilih foto bukti transfer dari galeri.
5. Ketuk **Kirim Bukti**.

Untuk membatalkan sebelum mengirim, ketuk tombol **X** di kanan atas jendela.

**Catatan:** pada versi ini bukti yang terkirim belum terlihat oleh pengelola di aplikasi. Pembayaran dianggap tercatat setelah pengelola mencatatnya sendiri di menu Pembayaran (lihat 4.3).

**Bila gagal**
- Bila ada kolom yang kosong, peringatan muncul di bawah kolom tersebut. Pastikan periode, nominal, dan foto sudah terisi, lalu kirim lagi.
- Periksa bahwa koneksi internet aktif.

---

### 4.13 Lapor Keluhan

![Keluhan Baru](gambar/penghuni-lapor-kosong.png)

**Tujuan:** melaporkan kerusakan atau masalah di kos kepada pengelola.

**Prasyarat:** masuk sebagai Penghuni.

**Langkah**
1. Ketuk tab **Lapor** di bilah bawah, atau ketuk **Laporkan Masalah / Keluhan Kos** di Beranda. Layar **Keluhan Baru** terbuka.
2. Pilih kategori: **Wi-Fi**, **Fasilitas**, **Air**, atau **Listrik**. Kategori terpilih berwarna biru.
3. Isi **Ceritakan masalahnya** dengan penjelasan singkat (contoh: air di kamar mandi mati sejak pagi).
4. Ketuk kotak **Ketuk untuk memilih foto** untuk melampirkan **Foto bukti**. Format JPG/PNG, maksimal 5 MB. Foto yang terpilih ditandai centang dan nama berkasnya.
5. Ketuk **Kirim Laporan**.
6. Keluhan yang terkirim muncul di bagian **Keluhan Saya** pada Beranda, berstatus **Masuk**, lengkap dengan tanggal dilaporkan dan bilah tahapan. Ketuk tombol panah kembali untuk keluar dari layar ini.

![Keluhan Baru terisi](gambar/penghuni-lapor-terisi.png)

**Bila gagal**
- Bila ada kolom yang kosong, peringatan muncul di bawah kolom tersebut. Lengkapi lalu kirim lagi.
- Bila foto tidak bisa dipilih, pastikan formatnya JPG/PNG dan ukurannya tidak melebihi 5 MB (belum teruji).

---

### 4.14 Akun Saya (Penghuni)

![Akun Saya Penghuni](gambar/penghuni-akun.png)

Halaman **Akun Saya** menampilkan nama, peran, email, nomor HP, dan metode masuk akun. Penghuni juga dapat menghubungkan akun Google dari sini. Layar ini menjadi layar awal bagi akun yang belum dihubungkan pengelola. Tampilannya sama dengan Akun Saya milik Pengelola (4.7).

**Mengenal layar**
1. Ketuk ikon profil di pojok kanan atas Beranda. Layar **Akun Saya** terbuka.
2. Baca kartu di atas: nama, **Peran**, **Email**, **Nomor HP**, dan **Metode masuk** (contoh: Nomor HP). Email kosong bila akun masuk dengan nomor HP.
3. Ketuk **Ubah Password** untuk membuka formulirnya.
4. Ketuk **Ubah Email** untuk membuka formulirnya.
5. Ketuk **Ubah Nomor HP** untuk membuka formulirnya.
6. Ketuk **Hubungkan akun Google** dan pilih akun Google. Google ditambahkan sebagai cara masuk ke akun yang sama, tidak membuat akun baru.
7. Ketuk **Keluar** (tombol merah) untuk langsung mengakhiri sesi, tanpa dialog konfirmasi.
8. Ketuk panah kembali di pojok kiri atas untuk kembali ke Beranda.

**Ubah Password**

![Ubah Password](gambar/penghuni-ubah-password.png)

1. Ketuk **Ubah Password** sampai formulirnya terbuka.
2. Isi **Password saat ini**.
3. Isi **Password baru** (minimal 8 karakter, kombinasi huruf dan angka).
4. Isi **Ulangi password baru**.
5. Ketuk **Simpan password**.
6. Bila lupa password atau belum punya password, ketuk **Lupa password / belum punya password? Verifikasi dengan kode**.

**Ubah Email**

![Ubah Email](gambar/penghuni-ubah-email.png)

1. Ketuk **Ubah Email**. Email saat ini ditampilkan ("belum ada" bila kosong).
2. Isi **Email baru**.
3. Isi **Password saat ini (verifikasi identitas)**.
4. Ketuk **Kirim tautan konfirmasi**.
5. Buka email baru (cek juga folder spam), lalu klik tautan konfirmasi. Email baru berlaku setelah tautan diklik.

**Ubah Nomor HP**

![Ubah Nomor HP](gambar/penghuni-ubah-nomor-hp.png)

1. Ketuk **Ubah Nomor HP**. Nomor saat ini ditampilkan dengan sebagian digit tersamar.
2. Isi **Nomor HP baru** (diawali +62).
3. Isi **Password saat ini (verifikasi identitas)**.
4. Ketuk **Kirim kode OTP**. Kode dikirim lewat SMS ke nomor baru.
5. Masukkan kode, lalu ketuk **Verifikasi nomor**.

**Bila gagal**
- Bila ada kolom yang kosong, peringatan muncul di bawah kolom tersebut.
- "Password saat ini salah.": periksa kembali password lama.
- "Password minimal 8 karakter" atau "Password terlalu lemah": gunakan kombinasi huruf dan angka yang lebih panjang.
- Bila tautan konfirmasi email tidak datang, tunggu beberapa menit dan periksa folder spam. Bila muncul "Terlalu banyak permintaan email", tunggu lalu coba lagi.
- Bila kode OTP tidak datang, tunggu hitung mundur selesai lalu kirim ulang.
- Bila **Hubungkan akun Google** gagal, periksa koneksi internet lalu coba lagi.
     
 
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
 