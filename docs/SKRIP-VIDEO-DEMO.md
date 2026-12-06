# Skrip Video Demo — Kos Bima Putra

Versi aplikasi: 1.0.0 (sama dengan versi di `docs/USER-GUIDE.md`)
Tanggal build APK: 05 Desember 2026 (berkas `KosBimaPutra-v1.0.0.apk`)
Durasi target: 5–10 menit (rekomendasi pengajaran; yang dinilai adalah
kelengkapan alur dan kejelasan narasi). Skrip di bawah berdurasi ±9 menit 45 detik.
Perangkat rekam: Realme 9 Pro, Android 13 [isi: ubah bila merekam di perangkat lain]
Perekam layar: [isi: mis. perekam bawaan Android / OBS]
Pengisi suara: [isi: nama anggota]

> Video mengikuti user guide (`docs/USER-GUIDE.md`) — urutan adegan sama dengan
> urutan panduan, supaya penonton bisa mengikuti panduan sambil menonton.
> Rekam dari APK terbaru yang dipasang di perangkat: perilaku rilis (termasuk
> label prediksi) hanya terlihat di APK yang sudah terpasang.

## Cara memakai skrip ini

- **Kolom Narasi** adalah kalimat yang diucapkan. Bacakan dengan tenang, satu kalimat satu napas.
- **Kolom Yang dilakukan di layar** adalah urutan ketukan. Lakukan **pelan**; tunggu 1–2 detik setelah tiap ketukan agar penonton sempat melihat.
- **Kolom Teks di layar** adalah tulisan yang ditambahkan saat penyuntingan (judul adegan atau penanda), supaya penonton awam tahu sedang di bagian mana.
- Tulisan dalam `[isi: ...]` dilengkapi sebelum merekam.
- Pakai bahasa sehari-hari. Hindari istilah teknis (misalnya "database", "token", "RLS") kecuali di adegan prediksi, itu pun dijelaskan dengan kata sederhana.

## Gaya bicara

- Kecepatan sedang, jelas, tidak terburu-buru.
- Sebut nama tombol persis seperti di layar ("ketuk **Simpan & Buat Kuitansi**").
- Setiap pindah layar, ucapkan dulu "Sekarang kita buka ...", baru ketuk.
- Hindari kata "nah", "oke", "eh" berulang; potong saat menyunting.

## Checklist sebelum merekam

- [ ] APK yang terinstal adalah hasil build TERBARU (catat tanggal build di atas)
- [ ] Data yang tampil adalah data REAL dari Supabase, bukan data contoh
- [ ] Dua akun demo siap: satu **Pengelola** dan satu **Penghuni** aktif yang sudah dihubungkan ke data penghuni (catat peran saja; JANGAN tulis password atau email pribadi)
- [ ] Satu **kamar kosong** untuk demo tambah penghuni (nomor kamar: [isi]), beserta nomor HP demo (diawali +62) dan password awal demo (min. 8 karakter). Penghuni demo ini dipakai ulang di adegan 5 (pembayaran) dan adegan 10 (masuk sebagai Penghuni)
- [ ] Data pembayaran Lunas sudah ada minimal **3 bulan lengkap**, supaya kartu prediksi tampil (bila kurang, layar hanya menulis "Data belum mencukupi")
- [ ] Sudah ada minimal satu keluhan berstatus **Masuk** untuk dipindahkan di adegan 7
- [ ] Kartu prediksi sudah dicoba sekali; label yang tampil: [isi]
- [ ] Butir yang di User Guide bertanda *belum teruji* (**Cetak PDF**, **Ingatkan**, tombol WhatsApp, lampiran foto keluhan) dicoba dulu; bila belum teruji, cukup tunjukkan tombolnya dan jangan diketuk
- [ ] Jangan mendemokan masuk dengan **Kode SMS (OTP)**: layanan SMS belum aktif sehingga kode bisa tidak datang. Cukup tunjukkan pilihannya
- [ ] Notifikasi dimatikan; mode jangan ganggu dinyalakan; baterai cukup
- [ ] Tidak ada data pribadi di layar (email asli, nomor HP asli, notifikasi pesan); gunakan akun dan nomor demo
- [ ] Ikon mata pada kolom **Password** tidak diketuk, supaya password tidak terlihat
- [ ] Suara jelas, ruangan tenang; layar HP tidak terpotong dan tidak miring

## Ringkasan adegan

| No | Waktu | Adegan | Bagian User Guide |
| -- | ----- | ------ | ----------------- |
| 1 | 0:00–0:35 | Pembuka | 1 dan 2 |
| 2 | 0:35–1:20 | Masuk sebagai Pengelola | 3 |
| 3 | 1:20–1:55 | Dashboard | 4.1 |
| 4 | 1:55–3:00 | Penghuni | 4.2 |
| 5 | 3:00–4:00 | Pembayaran | 4.3 |
| 6 | 4:00–4:50 | AI Forecasting | 4.4 |
| 7 | 4:50–5:25 | Keluhan | 4.5 |
| 8 | 5:25–5:55 | Pengumuman | 4.6 |
| 9 | 5:55–6:15 | Akun Saya (Pengelola) dan keluar | 4.7 |
| 10 | 6:15–7:00 | Masuk sebagai Penghuni dan Beranda | 3 dan 4.8 |
| 11 | 7:00–7:40 | Lapor Keluhan | 4.13 |
| 12 | 7:40–8:20 | Info dan Aturan | 4.10 dan 4.11 |
| 13 | 8:20–9:00 | Izin Pulang Malam dan Bukti Bayar | 4.9 dan 4.12 |
| 14 | 9:00–9:20 | Akun Saya (Penghuni) | 4.14 |
| 15 | 9:20–9:45 | Penutup | — |

## Adegan rinci

### Adegan 1 — Pembuka (0:00–0:35) · User Guide Bagian 1 dan 2

**Teks di layar:** "Kos Bima Putra — Aplikasi Pengelolaan Kos" · "Versi 1.0.0"
**Yang dilakukan di layar:** tampilkan halaman beranda (nama kos, lencana "Berdiri sejak 2000 · 35 kamar", tombol **Masuk** berwarna biru). Geser pelan ke bagian **Fasilitas & Layanan**, lalu kembali ke atas.
**Narasi:**
"Halo. Ini Kos Bima Putra, aplikasi di HP Android untuk mengelola kos. Selama ini pencatatannya manual. Dengan aplikasi ini, pengelola bisa memantau kos, mencatat pembayaran sewa, dan menindaklanjuti keluhan. Penghuni bisa melihat status pembayaran dan melapor keluhan langsung dari HP. Ada dua pengguna: Pengelola dan Penghuni. Kita mulai dari Pengelola, lalu Penghuni. Ini versi 1.0.0, dipasang dari berkas APK."

### Adegan 2 — Masuk sebagai Pengelola (0:35–1:20) · User Guide Bagian 3

**Teks di layar:** "Satu form masuk untuk semua peran" · "Peran dikenali otomatis"
**Yang dilakukan di layar:**
1. Ketuk **Masuk**. Tunjukkan dua tab: **Email** dan **Nomor HP**.
2. Ketuk tab **Nomor HP**; tunjukkan pilihan **Password** dan **Kode SMS (OTP)** (hanya ditunjukkan, jangan kirim kode). Tunjukkan juga tombol **Masuk dengan Google**.
3. (Opsional) Kembali ke tab **Email**, isi email dan password yang salah, ketuk **Masuk**; tunjukkan pesan "Email/nomor HP atau password salah."
4. Isi **Email** dan **Password** akun **Pengelola** (jangan ketuk ikon mata), lalu ketuk **Masuk**.
5. Tunggu sampai Dashboard tampil.
**Narasi:**
"Untuk masuk, ketuk Masuk. Ada beberapa cara: email dan password, nomor HP dengan password atau kode SMS, atau akun Google. Kita tidak diminta memilih peran, karena aplikasi mengenali peran dari akunnya. Kalau salah memasukkan data, pesannya sengaja dibuat sama untuk email salah, password salah, maupun akun yang belum terdaftar, supaya orang lain tidak bisa menebak siapa saja yang punya akun. Sekarang saya masuk dengan akun Pengelola, dan langsung dibawa ke Dashboard. Di bawah ada enam menu: Dashboard, Penghuni, Pembayaran, AI Forecasting, Keluhan, dan Pengumuman."

### Adegan 3 — Dashboard (1:20–1:55) · User Guide 4.1

**Teks di layar:** "Dashboard: ringkasan kos bulan ini"
**Yang dilakukan di layar:**
1. Biarkan layar **Dashboard** tampil; sorot bulan, tahun, dan nama Pengelola di bagian atas.
2. Sorot empat kartu: **Status Kamar**, **Pemasukan Bulan Ini**, **Tagihan Menunggak**, **Keluhan Aktif**.
3. Geser pelan ke bawah ke **Status Tagihan Bulan Ini**; sorot lencana **Menunggu** dan **Lunas**.
**Narasi:**
"Ini Dashboard, ringkasan kos bulan berjalan. Kartu pertama menunjukkan berapa kamar yang terisi dari total tiga puluh lima. Lalu pemasukan bulan ini dari pembayaran yang sudah lunas, dibandingkan dengan bulan lalu. Ada juga jumlah tagihan yang menunggak dan keluhan yang belum selesai. Lebih ke bawah ada daftar penghuni beserta status tagihannya: Menunggu berarti belum bayar, Lunas berarti sudah."

### Adegan 4 — Penghuni (1:55–3:00) · User Guide 4.2

**Teks di layar:** "Mengelola data penghuni"
**Yang dilakukan di layar:**
1. Ketuk tab **Penghuni**. Tunjukkan kartu penghuni (nama, kamar, **Tipe Sewa**, **No. WA**, **Tgl Masuk**).
2. Ketuk kolom **Cari nama / kamar…**, ketik satu nama; daftar menyaring. Hapus pencarian.
3. Ketuk tombol **+**. Isi **Nama lengkap**, **No. Kamar** (kamar kosong), **No. HP**, **Password awal**; kosongkan **Tanggal masuk**.
4. Matikan pilihan **Kirim info aturan kos via WhatsApp**.
5. Ketuk **Simpan**; tunjukkan pesan "Penghuni & akun login dibuat ✓".
6. Pada kartu penghuni demo yang baru, ketuk **Atur Password**, isi **Password baru**, ketuk **Konfirmasi**.
7. Ketuk **Hubungkan Akun** pada satu kartu; tunjukkan kolom **Cari nama / email / nomor HP…**; ketuk **Batal**.
8. Tunjukkan tombol **Penghuni Keluar** tanpa mengetuknya.
**Narasi:**
"Di menu Penghuni ada semua penghuni aktif. Pengelola bisa mencari berdasarkan nama atau nomor kamar. Untuk menambah penghuni baru, ketuk tanda plus, isi nama, nomor kamar, nomor HP, dan password awal. Nomor HP ini yang nanti dipakai penghuni untuk masuk. Setelah disimpan, penghuni dan akun loginnya langsung dibuat. Kalau penghuni lupa password, pengelola bisa mengatur ulang lewat tombol Atur Password. Ada juga Hubungkan Akun, untuk menautkan akun yang sudah ada ke data penghuni. Penautan ini selalu manual oleh pengelola, supaya tidak tertukar. Terakhir, tombol Penghuni Keluar dipakai bila penghuni pindah: statusnya menjadi Keluar dan akunnya diblokir, tetapi riwayatnya tidak dihapus."
**Catatan perekam:** pakai kamar kosong dan nomor HP demo; jangan ketuk **Penghuni Keluar** pada penghuni sungguhan.

### Adegan 5 — Pembayaran (3:00–4:00) · User Guide 4.3

**Teks di layar:** "Mencatat pembayaran dan rekap"
**Yang dilakukan di layar:**
1. Ketuk tab **Pembayaran**.
2. Pada **Catat Pembayaran**, pilih **Penghuni** demo; tunjukkan **Nominal (Rp)** terisi otomatis.
3. Pilih **Metode** (**Transfer** atau **Cash**), lalu **Bulan** dan **Tahun** tagihan.
4. Ketuk **Simpan & Buat Kuitansi**; tunjukkan pesan "Pembayaran tersimpan ✓".
5. Geser ke **Preview Kuitansi Digital**; sorot cap **LUNAS** dan lencana **Tersimpan**. Tunjukkan tombol **Cetak PDF** dan **Bagikan ke WhatsApp** (ketuk hanya bila sudah teruji).
6. Geser ke **Rekap Pembayaran**; pilih **Bulan** dan **Tahun**; sorot jumlah **Sudah bayar** (hijau) dan **Belum bayar** (merah).
7. Ketuk **Semua**, **Sudah bayar**, dan **Belum bayar** bergantian.
8. Geser ke **Riwayat Transaksi** dan **Terlambat Bayar**.
**Narasi:**
"Di menu Pembayaran, pengelola mencatat sewa yang masuk. Pilih penghuninya, dan nominal terisi otomatis sesuai harga sewa kamarnya. Pilih metode, bulan, dan tahun, lalu ketuk Simpan dan Buat Kuitansi. Kuitansi digital langsung tampil lengkap dengan cap Lunas, dan bisa dibagikan ke penghuni lewat WhatsApp. Di bagian Rekap, pengelola melihat siapa saja yang sudah dan belum bayar pada bulan tertentu, lengkap dengan total pemasukannya. Daftarnya bisa disaring. Di bawahnya ada riwayat transaksi dan daftar penghuni yang terlambat bayar."
**Catatan perekam:** **Cetak PDF** dan **Ingatkan** bertanda *belum teruji* di User Guide; jangan menyebutnya "sudah berfungsi" bila belum dicoba.

### Adegan 6 — AI Forecasting (4:00–4:50) · User Guide 4.4

**Teks di layar:** "Perkiraan pendapatan bulan depan" · "Bantuan, bukan kepastian"
**Yang dilakukan di layar:**
1. Ketuk tab **AI Forecasting**.
2. Tunjukkan kartu biru perkiraan pendapatan bulan depan beserta lencananya.
3. Geser ke **Pendapatan Aktual & Prediksi**; jelaskan warna batang (biru: bulan lengkap, biru muda: bulan berjalan, oranye: prediksi).
4. Geser ke **Tren Pendapatan**, **Evaluasi Model**, dan **Rekomendasi**.
5. Ketuk **Muat ulang** di pojok kanan atas.
**Narasi:**
"Ini fitur perkiraan pendapatan. Aplikasi memakai catatan pembayaran bulan-bulan sebelumnya untuk memperkirakan pendapatan bulan depan. Perhatikan lencana kecil ini: [isi: bacakan label PERSIS seperti di layar; contoh pada User Guide: 'Indikatif']. Artinya [isi: terjemahan sederhana, mis. 'perkiraan kasar karena datanya masih sedikit, bukan jaminan']. Grafik menunjukkan pendapatan tiap bulan dan satu batang oranye untuk prediksi. Di bawahnya ada arah tren, nama cara hitung yang dipakai, yaitu rata-rata bergerak tiga bulan, dan saran singkat untuk pengelola. Perlu diingat, ini bantuan untuk perencanaan, bukan kepastian."
**Catatan perekam:** bacakan label APA ADANYA. Bila layar menulis bahwa ukuran kesalahan atau rentang belum tersedia, sampaikan apa adanya; jangan mengaku model sudah teruji akurat. Hasil evaluasi lengkap ada di laporan (Tabel 4.6).

### Adegan 7 — Keluhan (4:50–5:25) · User Guide 4.5

**Teks di layar:** "Masuk → Ditangani Mandiri → Perlu Teknisi → Selesai"
**Yang dilakukan di layar:**
1. Ketuk tab **Keluhan**. Tunjukkan tab **Semua**, **Masuk**, **Ditangani Mandiri**, **Perlu Teknisi**, dan **Selesai**.
2. Ketuk tab **Masuk**; baca satu tiket (kategori, nomor kamar, tanggal, prioritas **Urgent**/**Sedang**/**Rendah**).
3. Ketuk tombol panah **→** pada tiket; tunjukkan pesan "Tiket dipindahkan ke: …".
4. Geser ke bawah ke catatan kuning **Pengingat Pengelola**; ketuk kolom **Tulis pengingat… (Enter)**, ketik satu pengingat, tekan Enter, lalu ketuk pengingat itu untuk mencoretnya.
**Narasi:**
"Di menu Keluhan, semua keluhan penghuni tampil sebagai tiket dalam empat tahap: Masuk, Ditangani Mandiri, Perlu Teknisi, dan Selesai. Tiap tiket menunjukkan jenis masalah, nomor kamar, tanggal, dan seberapa mendesak. Saat keluhan mulai ditangani, ketuk panah ini untuk memindahkannya satu tahap. Perlu diingat, tiket hanya bisa maju, tidak bisa dikembalikan. Di bagian bawah ada catatan Pengingat Pengelola untuk menulis hal yang perlu diingat, dan bisa dicoret kalau sudah beres."
**Catatan perekam:** siapkan tiket demo; tiket yang dipindahkan tidak bisa dikembalikan.

### Adegan 8 — Pengumuman (5:25–5:55) · User Guide 4.6

**Teks di layar:** "Mengirim informasi ke seluruh penghuni"
**Yang dilakukan di layar:**
1. Ketuk tab **Pengumuman**.
2. Isi **Judul** ("[isi: judul demo, mis. Air mati sementara]"); pilih **Kategori** **Penting**; isi **Isi pengumuman**.
3. Ketuk **Kirim Pengumuman**.
4. Geser ke **Riwayat Pengumuman**; tunjukkan pengumuman yang baru terkirim.
**Narasi:**
"Di menu Pengumuman, pengelola menyampaikan informasi ke semua penghuni. Isi judul dan pesannya, pilih kategori Info, Penting, atau Rutin, lalu ketuk Kirim Pengumuman. Yang sudah terkirim tercatat di Riwayat Pengumuman. Nanti kita lihat pengumuman ini muncul di sisi penghuni."

### Adegan 9 — Akun Saya (Pengelola) dan keluar (5:55–6:15) · User Guide 4.7

**Teks di layar:** "Akun Saya"
**Yang dilakukan di layar:**
1. Ketuk tab **Dashboard**, lalu ketuk **Akun** di pojok kanan atas.
2. Sorot nama dan peran (tutup atau samarkan email dan nomor HP saat menyunting).
3. Tunjukkan tombol **Ubah Password**, **Ubah Email**, dan **Ubah Nomor HP** (jangan disimpan).
4. Geser ke bawah dan ketuk **Keluar** (tombol merah).
**Narasi:**
"Di halaman Akun, pengelola bisa melihat data akunnya dan mengubah password, email, atau nomor HP. Karena ini data penting, aplikasi meminta password saat ini untuk memastikan yang mengubah benar pemiliknya. Sekarang saya keluar. Perhatikan, keluar langsung mengakhiri sesi tanpa pertanyaan konfirmasi."

### Adegan 10 — Masuk sebagai Penghuni dan Beranda (6:15–7:00) · User Guide Bagian 3 dan 4.8

**Teks di layar:** "Sekarang sebagai Penghuni"
**Yang dilakukan di layar:**
1. Di halaman beranda, ketuk **Masuk**, lalu ketuk tab **Nomor HP** dan pilih **Password**.
2. Isi **Nomor HP** penghuni demo (format +62) dan **Password**; ketuk **Masuk**.
3. Tunjukkan Beranda: sapaan "Halo" dan nama; kartu biru (**Lama menghuni**, nomor kamar, tanggal masuk, status **Pembayaran**).
4. Tunjukkan tombol hijau **Gabung Grup WhatsApp Koordinasi** dan tombol oranye **Laporkan Masalah / Keluhan Kos** (jangan diketuk).
5. Tunjukkan empat jalan pintas: **Izin Malam**, **Pengumuman**, **Aturan**, **Bukti Bayar**.
6. Geser ke bawah: **Keluhan Saya** dan **Riwayat Tagihan**.
7. Tunjukkan empat menu di bawah: **Beranda**, **Lapor**, **Info**, **Keluar**.
**Narasi:**
"Sekarang kita pindah ke sisi Penghuni. Saya masuk dengan nomor HP dan password yang tadi dibuatkan pengelola. Penghuni langsung dibawa ke Beranda, bukan ke Dashboard pengelola, karena aplikasi mengenali perannya. Di kartu biru ada lama menghuni, nomor kamar, dan status pembayaran bulan ini. Karena tadi pengelola sudah mencatat pembayaran, statusnya Lunas. Di bawahnya ada jalan pintas ke fitur penghuni, lalu daftar keluhan saya dan riwayat tagihan. Menu penghuni lebih ringkas, hanya empat: Beranda, Lapor, Info, dan Keluar."

### Adegan 11 — Lapor Keluhan (7:00–7:40) · User Guide 4.13

**Teks di layar:** "Melapor keluhan dari HP"
**Yang dilakukan di layar:**
1. Ketuk tab **Lapor**. Tunjukkan pilihan kategori: **Wi-Fi**, **Fasilitas**, **Air**, **Listrik**.
2. Pilih **Air**; kategori terpilih berwarna biru.
3. Isi **Ceritakan masalahnya** ("[isi: contoh, mis. air di kamar mandi mati sejak pagi]").
4. (Opsional, bila fitur foto sudah teruji) ketuk kotak **Ketuk untuk memilih foto** dan pilih satu foto JPG/PNG maksimal 5 MB.
5. Ketuk **Kirim Laporan**.
6. Kembali ke Beranda; geser ke **Keluhan Saya**; tunjukkan keluhan baru berstatus **Masuk** beserta bilah tahapan.
**Narasi:**
"Kalau ada yang rusak, penghuni tinggal ketuk Lapor. Pilih jenis masalahnya, misalnya Air, lalu ceritakan singkat apa yang terjadi. Foto boleh dilampirkan sebagai bukti. Ketuk Kirim Laporan. Keluhan ini muncul di Keluhan Saya dengan status Masuk, dan di saat yang sama langsung terlihat di papan keluhan milik pengelola, jadi tidak perlu lagi menyampaikan lewat chat."

### Adegan 12 — Info dan Aturan (7:40–8:20) · User Guide 4.10 dan 4.11

**Teks di layar:** "Pengumuman dan aturan kos"
**Yang dilakukan di layar:**
1. Ketuk tab **Info**. Pada tab **Pengumuman**, tunjukkan pengumuman yang dikirim di adegan 8 (judul, lencana **Penting**, isi, tanggal).
2. Ketuk tab **Notifikasi**; tunjukkan isinya (atau tulisan "Belum ada notifikasi").
3. Ketuk **Beranda**, lalu ketuk **Aturan**. Tunjukkan daftar aturan dan tombol hijau **Hubungi** (jangan diketuk bila tidak ingin membuka WhatsApp).
4. Ketuk tombol **X** untuk menutup.
**Narasi:**
"Di menu Info, penghuni membaca pengumuman dari pengelola. Ini pengumuman yang tadi kita kirim, lengkap dengan kategori Penting. Ada juga tab Notifikasi untuk pengingat dari pengelola; kalau belum ada, tertulis Belum ada notifikasi, dan itu bukan kesalahan. Dari Beranda, tombol Aturan menampilkan aturan kos, seperti gerbang dikunci pukul sepuluh malam, beserta tombol Hubungi untuk menghubungi pengelola lewat WhatsApp."

### Adegan 13 — Izin Pulang Malam dan Bukti Bayar (8:20–9:00) · User Guide 4.9 dan 4.12

**Teks di layar:** "Izin pulang malam" · "Unggah bukti bayar"
**Yang dilakukan di layar:**
1. Di Beranda, ketuk **Izin Malam**. Isi **Perkiraan jam tiba** (misalnya 23:00), pilih **Alasan**, isi **Catatan** (opsional), ketuk **Kirim Izin**; tunjukkan pesan **Izin terkirim ke pengelola ✓**.
2. Ketuk **Bukti Bayar**. Pilih **Periode**, isi **Nominal (Rp)** dengan angka saja (misalnya 1200000), ketuk kotak **Ketuk untuk pilih foto** dan pilih satu foto, lalu ketuk **Kirim Bukti**.
**Narasi:**
"Dua fitur lagi di Beranda. Izin Malam dipakai penghuni yang akan pulang setelah gerbang dikunci: isi perkiraan jam tiba dan alasannya, lalu kirim. Bukti Bayar dipakai untuk mengirim foto bukti transfer: pilih periode, isi nominal, pilih foto, lalu kirim. Satu hal yang jujur perlu disampaikan: pada versi 1.0.0 dua fitur ini baru berupa tampilan. Tombol kirimnya menampilkan pesan, tetapi datanya belum tersimpan, sehingga belum terlihat oleh pengelola. Pembayaran dianggap tercatat setelah pengelola mencatatnya sendiri di menu Pembayaran."
**Catatan perekam:** sesuaikan narasi dengan kondisi APK saat direkam. Jangan mengatakan pengelola menerima izin atau bukti bila datanya belum tersimpan (lihat Subbab 5.2 laporan).

### Adegan 14 — Akun Saya (Penghuni) (9:00–9:20) · User Guide 4.14

**Teks di layar:** "Akun Saya (Penghuni)"
**Yang dilakukan di layar:**
1. Ketuk ikon profil di pojok kanan atas Beranda.
2. Sorot nama, **Peran**, dan **Metode masuk** (samarkan email dan nomor HP saat menyunting).
3. Tunjukkan tombol **Ubah Password**, **Ubah Email**, **Ubah Nomor HP**, dan **Hubungkan akun Google** (tanpa menyimpan).
4. Ketuk panah kembali di pojok kiri atas.
**Narasi:**
"Dari ikon profil, penghuni membuka halaman Akun Saya. Tampilannya sama seperti milik pengelola: bisa mengubah password, email, dan nomor HP. Di sini penghuni juga bisa menambahkan akun Google sebagai cara masuk tambahan ke akun yang sama, tanpa membuat akun baru."

### Adegan 15 — Penutup (9:20–9:45)

**Teks di layar:** "Terima kasih" · "Kos Bima Putra v1.0.0"
**Yang dilakukan di layar:** ketuk **Keluar** pada menu bawah; berhenti di halaman beranda (Landing).
**Narasi:**
"Itu tadi cara memakai Kos Bima Putra dari sisi Pengelola dan Penghuni. Dua hal yang jujur perlu disampaikan. Pertama, perkiraan pendapatan masih berlabel indikatif karena datanya baru beberapa bulan, jadi hanya bantuan perencanaan. Kedua, beberapa fitur penghuni masih berupa tampilan, seperti Izin Malam dan Bukti Bayar. Aplikasi ini dibagikan dalam bentuk berkas APK, dan publikasi ke Play Store menunggu arahan dosen. Panduan lengkap ada di User Guide. Terima kasih sudah menonton."

## Setelah merekam

- [ ] Tonton ulang seluruh video sebelum dikirim
- [ ] Cek audio: narasi jelas, tidak ada suara lain, volume rata
- [ ] Potong bagian diam, salah ketik, atau layar loading yang lama
- [ ] Tambahkan teks judul tiap adegan (kolom **Teks di layar**)
- [ ] Pastikan nama tombol di video sama dengan yang tertulis di User Guide
- [ ] Pastikan tidak ada password, email pribadi, atau nomor HP asli terlihat di layar (samarkan saat menyunting)
- [ ] Nama file: `video-demo-kosbimaputra-v1.0.0.mp4` (versi sama dengan versi di User Guide)
- [ ] Periksa sekali lagi: label prediksi di video cocok dengan label di APK yang
      sama (bila tidak cocok, video direkam dari build lama — rekam ulang)
- [ ] Penghuni demo (kamar, nomor HP, pembayaran) tersimpan di data sungguhan; bila perlu, tandai **Keluar** setelah merekam (riwayatnya tetap tersimpan) dan perbarui angka di laporan bila jumlah penghuni berubah
- [ ] Unggah dan tulis tautannya di laporan UAS (Tabel A.1)
