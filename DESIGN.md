# DESIGN.md

Terjemahan `PRD Qleer.md` (versi 7, draf) menjadi panduan membangun. Dokumen ini tidak menambah kebutuhan baru. Jika bertentangan dengan PRD, PRD yang berlaku.

Penanda yang dipakai:

- **[Tafsir]**: kesimpulan dari PRD yang tidak tertulis langsung. Boleh dipakai, tetapi sebutkan saat melaporkan pekerjaan.
- **TB-xx**: belum diputuskan (bagian 11). Berhenti dan tanyakan, jangan ditebak.

## 1. Prinsip desain

1. **Tangkap lebih cepat daripada mencatat di Notes.** Tidak ada formulir sebelum isi tersimpan.
2. **Ingatkan tanpa menunggu Qleer dibuka.**
3. **Selalu tunjukkan asalnya.** Tugas membawa kutipan dan sumber asli.
4. **Pengguna yang memutuskan.** Hasil AI adalah usulan sampai pengguna menekan Simpan.
5. **Jujur saat tidak tahu.** Waktu yang kosong, perkiraan, atau ambigu ditampilkan apa adanya.

## 2. Urutan proses yang wajib

Urutan ini tidak boleh ditukar (PRD bagian 5).

1. Tangkap lewat Share, double tap, atau teks yang ditempel atau diketik.
2. Simpan isi mentah di iPhone, lalu tampilkan tanda “tertangkap”.
3. Baca teks dari gambar dengan Vision.
4. Samarkan OTP, nomor telepon, email, dan nomor rekening.
5. Kirim teks yang sudah disamarkan ke AI.
6. Jika gagal: capture tetap tersimpan, dengan pilihan Coba lagi atau Isi manual. Pop up tetap tampil, sesuai TB-01 di bagian 7.
7. Jika berhasil: **jadwalkan pengingat lebih dulu.**
8. Jika ambigu: tanyakan dengan pilihan jawaban.
9. Tampilkan ringkasan dengan tombol Simpan, Ubah, dan Buang.

| Pilihan pengguna | Hasil |
| --- | --- |
| Simpan | Aktif, pengingat biasa |
| Diabaikan | Menunggu review, pengingat berlabel “belum dikonfirmasi” |
| Buang | Dihapus, pengingat dibatalkan |

## 3. Layar

Hanya ada lima layar (PRD bagian 10). Jangan menambah layar lain.

### 3.1 Pop up konfirmasi

FR-05, FR-07, FR-13, FR-16, FR-17

| Elemen | Aturan |
| --- | --- |
| Ringkasan | Judul dan waktu |
| Kutipan asal | Potongan kalimat dari sumber |
| Saran pengingat | Bisa diketuk untuk diubah. Pengguna boleh langsung Simpan tanpa mengubahnya |
| Tombol | Simpan, Ubah, Buang |

| Keadaan | Tampilan |
| --- | --- |
| Satu tugas | Ringkasan dan tiga tombol |
| Beberapa tugas | Satu pop up dengan tombol “Simpan semua” |
| Ambigu | Pertanyaan dengan pilihan jawaban, misalnya “Jumat ini atau Jumat depan?” |
| Tenggat hari ini tanpa jam | Menanyakan jamnya |
| Tenggat sudah lewat | Peringatan, tanpa pengingat |

Tempat tampilnya bergantung pada cara menangkap (PRD bagian 11):

- **Share:** ringkasan dan tombol tampil di lembar Share.
- **Double tap:** snippet interaktif App Intents, tinggi maksimal 400 pt.

#### Capture yang hanya berisi tautan (TB-02, belum boleh dibangun)

Disetujui Agung pada 24 Desember 2026. **Jangan dibangun sebelum Abenk setuju dan kebutuhan ini masuk PRD.**

Qleer menyimpan tautan, tetapi tidak membuka atau mengambil isinya. Ini berlaku untuk semua tautan, termasuk Instagram dan LMS. Jangan memakai oEmbed atau scraping: Meta melarang isi dari oEmbed diekstrak atau disimpan, dan Instagram melarang pengambilan data otomatis tanpa izin.

1. Jika ada teks yang berguna selain tautan, proses seperti biasa. Jika ragu, anggap ada teks **[Tafsir]**.
2. Jika hanya ada tautan dan nama akun, simpan tautannya di LAMPIRAN, jangan panggil AI, dan beri status Gagal dibaca.
3. Tampilkan: “Qleer belum bisa membaca isi tautan. Screenshot postingannya, atau isi manual.”
4. Tombolnya Isi manual dan Buang. Coba lagi tidak ditampilkan, karena hasilnya akan sama.
5. Jika diabaikan, notifikasi cadangan TB-01 berlaku. Isinya menyebut sumbernya, misalnya “Belum terbaca: tautan Instagram” **[Tafsir]**.

Batas yang diterima: screenshot menjadi capture baru, jadi capture tautannya dibuang sendiri oleh pengguna. Isi yang dikirim Instagram ke lembar Share Qleer harus diuji di iPhone, karena bukti yang ada hanya satu uji ke Notes.

#### Beberapa tugas dalam satu pop up (TB-08, belum boleh dibangun)

Disetujui Agung pada 24 Desember 2026. **Jangan dibangun sebelum Abenk setuju dan aturan ini masuk PRD.**

1. Tampilkan daftar judul dan waktu, dengan tombol Simpan semua.
2. Ketuk satu item untuk membuka ringkasannya, dengan tombol Simpan, Ubah, dan Buang.
3. Setelah dipilih, kembali ke item yang tersisa. Jika tinggal satu, tampilkan sebagai pop up satu tugas.
4. Item yang diabaikan menjadi Menunggu review.

| Keadaan | Aturan |
| --- | --- |
| Ada item yang ambigu | Simpan semua tidak menyimpannya. Pertanyaannya tampil setelah itu. Jika diabaikan, tetap Menunggu review |
| Lebih dari 4 item | Tampilkan 4 dulu, dengan teks “4 dari 7 tugas”. Simpan semua hanya menyimpan yang terlihat, lalu sisanya muncul |

Tidak ada tombol “Buang semua”. Angka 4 adalah perkiraan awal dari batas tinggi 400 pt. Uji di iPhone dengan ukuran teks yang diperbesar.

Tombol Ubah, untuk satu maupun beberapa tugas:

| Cara menangkap | Yang terjadi |
| --- | --- |
| Share | Mengubah langsung di lembar Share |
| Double tap | Mengubah di pop up, tanpa membuka Qleer. Tanggal, jam, jenis, dan waktu pengingat memakai tombol pilihan. Judul diketik di kotak ketik iOS |

Untuk mengetik judul, tombolnya menjalankan App Intent yang meminta nilai. Kolom ketik tidak dipasang langsung di snippet. Uji ini lebih awal di iPhone. **Hanya jika ujinya gagal**, mengubah judul membuka Detail tugas di Qleer.

### 3.2 Daftar tugas

FR-08, FR-15

- Kolom cari. Pencarian mencakup judul, catatan, dan teks dari gambar.
- Item bertanggal, urut dari waktu terdekat.
- Kelompok “Tanpa tenggat” untuk item tanpa tanggal.
- Penanda “Menunggu review” pada item yang belum dikonfirmasi.
- Tidak ada skor, prioritas, atau saran tugas mana yang dikerjakan dulu.

Usulan TB-01, belum boleh dibangun: capture yang belum terbaca tampil paling atas, dengan penanda “Diproses” atau “Gagal dibaca”. Yang gagal punya tombol Coba lagi, Isi manual, dan Buang. Untuk capture yang hanya berisi tautan, Coba lagi tidak ditampilkan (TB-02).

### 3.3 Detail tugas

FR-09, FR-10, FR-12, FR-17

- Judul, jenis, waktu, dan catatan. Judul, jenis, dan waktu bisa diubah.
- Sumber asli, berupa pesan atau gambar yang bisa dibuka.
- Jadwal pengingat, bisa diubah.
- Tombol Selesai dan Hapus.

Mengubah waktu selalu menjadwalkan ulang pengingatnya.

### 3.4 Perkenalan

FR-07, US-09

1. Cara mengaktifkan penangkapan.
2. Pilihan jam senggang: pagi 08.00, siang 13.00, sore 16.00, atau malam 19.00. Jika tidak dipilih, pakai malam.
3. Izin notifikasi.
4. Persetujuan privasi. Jelaskan bahwa nama dan isi obrolan masih bisa ikut terkirim ke AI.

### 3.5 Pengaturan

FR-12, US-09

Jam senggang, status izin, penjelasan data yang dikirim, hapus semua gambar, dan hapus semua data.

### 3.6 Pengingat (notifikasi)

FR-06, FR-11

- Tombol **Selesai**: membatalkan pengingat lain milik tugas itu.
- Tombol **Tunda**: 1 jam lagi, atau besok pukul 08.00. Sembunyikan pilihan yang melewati tenggat. Jika tenggat kurang dari 1 jam lagi, Tunda tidak muncul.
- Label “belum dikonfirmasi” selama statusnya Menunggu review.
- Notifikasi Time Sensitive hanya untuk tenggat kurang dari 1 jam.

## 4. Teks antarmuka

Pakai teks ini persis seperti di PRD:

`tertangkap` · `Simpan` · `Ubah` · `Buang` · `Simpan semua` · `Selesai` · `Tunda` · `Hapus` · `Coba lagi` · `Isi manual` · `Menunggu review` · `belum dikonfirmasi` · `Tanpa tenggat`

| Keadaan | Contoh tampilan |
| --- | --- |
| Tanggal ada, jam tidak ada | “Jumat, jam belum diketahui”, dengan tombol untuk mengisinya |
| Waktu perkiraan | “sekitar 18.30” |

Teks lain yang dibutuhkan harus singkat, berbahasa Indonesia, dan tidak menyuruh pengguna memprioritaskan sesuatu. Sebutkan teks baru itu saat melaporkan pekerjaan.

## 5. Status

| Dari | Ke | Pemicu |
| --- | --- | --- |
| Diproses | Menunggu review | AI berhasil |
| Diproses | Gagal dibaca | AI gagal, offline, atau hanya berisi tautan |
| Gagal dibaca | Diproses | Coba lagi |
| Gagal dibaca | Menunggu review | Isi manual |
| Gagal dibaca | Dihapus | Buang |
| Menunggu review | Aktif | Simpan |
| Menunggu review | Dihapus | Buang |
| Aktif | Selesai | Tandai selesai |
| Selesai | Aktif | Dibatalkan |
| Aktif | Dihapus | Hapus |

Perpindahan yang tidak ada di tabel ini tidak boleh dibuat (TB-06).

Dua bagian tabel ini berasal dari TB-01 dan TB-02, jadi belum boleh dibangun sebelum Abenk setuju:

- **Gagal dibaca → Dihapus: Buang.** Tanpa ini, capture yang gagal tidak bisa dibuang.
- **Pemicu “offline, atau hanya berisi tautan”** pada Diproses → Gagal dibaca. Di PRD versi 6, pemicunya hanya “AI gagal”.

Keenam status itu tersimpan di dua entitas:

| Status di PRD bagian 8 | Disimpan sebagai |
| --- | --- |
| Diproses | `CAPTURE.status = diproses` |
| Gagal dibaca | `CAPTURE.status = gagal` |
| Menunggu review | `TUGAS.status = review` |
| Aktif | `TUGAS.status = aktif` |
| Selesai | `TUGAS.status = selesai` |
| Dihapus | Datanya dihapus, karena ERD tidak punya nilai status ini **[Tafsir]** |

## 6. Data

Pakai empat entitas ini. Jangan menambah entitas atau kolom tanpa persetujuan.

| Entitas | Kolom |
| --- | --- |
| CAPTURE | `id`, `waktu_tangkap`, `cara` (share, double tap, manual), `sumber` (whatsapp, instagram, lms, lain), `teks_mentah`, `catatan`, `status` (diproses, berhasil, gagal) |
| TUGAS | `id`, `capture_id`, `judul`, `jenis` (tugas, acara), `catatan`, `tenggat`, `waktu_mulai`, `punya_jam`, `waktu_perkiraan`, `kutipan_asal`, `status` (review, aktif, selesai), `hasil_ai_awal` |
| LAMPIRAN | `id`, `capture_id`, `jenis` (gambar, tautan), `lokasi_berkas` atau `url`, `teks_ocr` |
| PENGINGAT | `id`, `tugas_id`, `waktu_kirim`, `jenis` (saran, diubah pengguna, tunda), `status` (terjadwal, terkirim, batal) |

- Satu CAPTURE punya nol atau lebih TUGAS dan LAMPIRAN. Satu TUGAS punya nol atau lebih PENGINGAT.
- `hasil_ai_awal` diisi sekali dari jawaban pertama AI, lalu tidak diubah.
- Jam senggang disimpan sebagai pengaturan aplikasi.
- Tidak ada entitas pengguna dan tidak ada akun. Data hanya ada di satu iPhone.

**Jenis item:**

- **Tugas:** hal yang perlu dikerjakan. Informasi tanpa tanggal juga disimpan sebagai tugas tanpa tenggat.
- **Acara:** hal yang punya waktu mulai. Tugas memakai `tenggat`, dan acara memakai `waktu_mulai` **[Tafsir]**.

### Acara dengan batas daftar (TB-03, belum boleh dibangun)

Disetujui Agung pada 24 Desember 2026. **Jangan dibangun sebelum Abenk setuju dan aturan ini masuk PRD.**

Batas daftar dan acaranya disimpan sebagai dua TUGAS dari CAPTURE yang sama, tanpa kolom baru. Setiap item hanya punya satu waktu, jadi satu `punya_jam` dan satu `waktu_perkiraan` sudah cukup. Menekan Selesai setelah mendaftar juga tidak membatalkan pengingat acaranya.

| Batas daftar | Hasil |
| --- | --- |
| Belum lewat | Tugas “Daftar: [nama acara]” dan acaranya, dalam satu pop up dengan “Simpan semua” |
| Sudah lewat | Acara saja. Batasnya masuk ke catatan, dan pop up memperingatkan bahwa pendaftaran sudah ditutup |
| Tidak disebut | Acara saja |

- Sudah lewat atau belum diperiksa oleh kode, bukan oleh AI **[Tafsir]**.
- Jam selesai masuk ke catatan, karena ERD tidak punya kolomnya.

Contoh dari poster nyata: kunjungan perusahaan 30 September 2026, 10.00–12.00 WIB, batas pendaftaran 20 September 2026 tanpa jam. Jam senggang malam.

| Ditangkap | Item | Pengingat |
| --- | --- | --- |
| 10 Sep 10.00 | Tugas: daftar, 20 Sep, jam belum diketahui | 17 Sep 19.00, 19 Sep 19.00, 20 Sep 08.00 |
| 10 Sep 10.00 | Acara: 30 Sep 10.00 | 27 Sep 19.00, 29 Sep 19.00, 30 Sep 08.00 |
| 25 Sep 10.00 | Acara saja, dengan peringatan pendaftaran ditutup | 29 Sep 19.00, 30 Sep 08.00 |

## 7. Pengingat

Aturan lengkap ada di PRD bagian 7. Periksa dengan urutan ini, lalu berhenti pada baris pertama yang cocok. Urutannya **[Tafsir]**, sedangkan isinya dari PRD.

| No. | Keadaan | Pengingat |
| --- | --- | --- |
| 1 | Tanggal tidak ditemukan | Tidak ada |
| 2 | Sudah lewat | Tidak ada, tampilkan peringatan |
| 3 | Hari ini, tanpa jam | Tanyakan jamnya. Jika tidak dijawab: pukul 15.00, atau segera jika sudah lewat |
| 4 | Kurang dari 2 jam lagi | Segera |
| 5 | Hari ini | 2 jam sebelum tenggat |
| 6 | Besok sampai 7 hari lagi | Sehari sebelumnya, dan hari H |
| 7 | Lebih dari 7 hari lagi | 3 hari sebelumnya, sehari sebelumnya, dan hari H |

- Pengingat sebelum hari H memakai jam senggang.
- Pengingat hari H pukul 08.00. Jika tenggatnya sebelum pukul 10.00, pakai 2 jam sebelum tenggat.
- Waktu yang sudah lewat tidak dijadwalkan.
- Tenggat tanpa jam baru dianggap lewat setelah harinya berakhir.
- Untuk acara, waktu mulai diperlakukan seperti tenggat. Jika ada batas pendaftaran, keduanya diingatkan (cara menyimpannya di bagian 6, TB-03).
- Jika ambigu dan belum dijawab, pakai kemungkinan yang paling awal.

### Kasus uji

Kasus 1–3 berasal dari PRD. Kasus 4–8 diturunkan dari aturannya.

| No. | Ditangkap | Isi | Jam senggang | Pengingat |
| --- | --- | --- | --- | --- |
| 1 | Senin | “Bab 2 kumpulin Jumat” | Pagi | Kamis 08.00, Jumat 08.00 |
| 2 | Senin | “Bab 2 kumpulin Jumat” | Malam | Kamis 19.00, Jumat 08.00 |
| 3 | Senin 10.00 | “Kumpulkan nanti jam 5 sore” | Bebas | Senin 15.00 |
| 4 | Senin 20.00 | Tenggat Selasa 07.00 | Malam | Selasa 05.00 |
| 5 | Senin 10.00 | Tenggat Senin 11.00 | Bebas | Segera |
| 6 | Senin 16.00 | Tenggat hari ini, jam tidak dijawab | Bebas | Segera |
| 7 | Senin | Tenggat Rabu minggu depan, tanpa jam | Malam | Minggu 19.00, Selasa 19.00, Rabu 08.00 |
| 8 | Rabu, 30 Sep 2026 | Poster acara Sabtu, 3 Okt, 09.30 s/d selesai | Malam | 2 Okt 19.00, 3 Okt 07.30 |

Kasus 8 berasal dari poster nyata. Jam selesainya tidak disebut, jadi tidak boleh dikarang.

### Notifikasi cadangan (TB-01, belum boleh dibangun)

Disetujui Agung pada 24 Desember 2026. **Jangan dibangun sebelum Abenk setuju dan kebutuhan ini masuk PRD.**

Tujuannya: capture yang dibuat offline atau gagal dibaca tetap diingatkan, walau Qleer tidak dibuka lagi.

**Pop up tetap tampil saat offline atau AI gagal.** OCR berjalan di iPhone, jadi teksnya tetap terbaca. Isi yang pasti saja, dan kosongkan yang butuh AI.

| Bagian pop up | Saat offline atau AI gagal |
| --- | --- |
| Teks asli | Dari pesan atau hasil OCR |
| Judul | Sementara, diambil dari kalimat pertama. Bisa diubah |
| Tanggal dan jam | Kosong, dengan tombol untuk mengisinya. **Jangan menebak** |
| Tombol | Coba lagi, Isi manual, Buang |

- Jika tanggal diisi manual, pakai aturan pengingat biasa. AI tidak boleh menimpa isian pengguna saat internet kembali.
- Jika pop up diabaikan, notifikasi cadangan di bawah ini berlaku.
- Jangan mengenali tanggal dengan aturan sendiri tanpa AI. Itu di luar versi pertama.

**Aturan notifikasi cadangan:**

1. Saat menangkap, simpan isi mentah, lalu jadwalkan notifikasi cadangan 15 menit kemudian.
2. Jika AI berhasil atau pengguna mengisi manual, batalkan cadangan dan pakai aturan pengingat biasa. Jika capture dibuang, batalkan cadangannya.
3. Jika offline, kirim ulang saat internet kembali, selama iOS mengizinkan. Jangan mengandalkan ini saja, karena iOS menghentikannya jika aplikasi ditutup paksa.
4. Jika masih belum terbaca setelah notifikasi pertama, ingatkan sekali lagi pada jam senggang berikutnya, lalu berhenti.

| Bagian | Aturan |
| --- | --- |
| Isi, satu capture | “Belum terbaca: ‘Kumpulkan nanti jam 5 sore…’”, memakai teks yang sudah disamarkan |
| Isi, beberapa capture | Satu notifikasi gabungan, misalnya “3 capture belum dibaca” |
| Capture baru saat cadangan sudah terjadwal | Ikut dihitung, tanpa menunda jadwal yang ada **[Tafsir]** |
| Saat diketuk | Membuka Daftar tugas |
| Penyimpanan | Tidak masuk PENGINGAT, karena belum ada tugasnya. Tidak perlu kolom baru **[Tafsir]** |

| Ditangkap | Keadaan | Jam senggang | Notifikasi cadangan |
| --- | --- | --- | --- |
| Senin 10.00 | Offline sampai besok | Malam | Senin 10.15, Senin 19.00 |
| Senin 18.50 | Offline sampai lusa | Malam | Senin 19.05, Selasa 19.00 |
| Senin 10.00 | AI berhasil pukul 10.05 | Bebas | Tidak ada |
| Senin 10.00 | Offline, tanggal diisi manual di pop up | Bebas | Tidak ada |

Batas yang diterima: tenggat kurang dari 15 menit lagi masih bisa terlewat saat offline. Angka 15 menit adalah perkiraan awal. Munculnya notifikasi setelah aplikasi ditutup paksa harus diuji di iPhone.

### Batas notifikasi iOS (TB-04, belum boleh dibangun)

Disetujui Agung pada 24 Desember 2026. **Jangan dibangun sebelum Abenk setuju dan aturan ini masuk PRD.**

iOS diperkirakan membatasi 64 notifikasi terjadwal per aplikasi. Laporan tentang notifikasi mana yang dibuang saat melewati batas saling bertentangan, jadi Qleer tidak boleh melewatinya.

Pasang paling banyak 60 pengingat, dengan urutan ini:

1. Pengingat dengan jenis tunda.
2. Pengingat terakhir setiap item, mulai dari yang terdekat.
3. Pengingat lainnya, mulai dari yang terdekat.

- Empat tempat sisanya untuk notifikasi cadangan TB-01 dan ruang aman.
- Semua pengingat tetap tersimpan di PENGINGAT. Status `terjadwal` mencakup yang masih menunggu tempat **[Tafsir]**.
- Hitung ulang setiap kali pengguna menangkap sesuatu, menekan Selesai atau Tunda, mengubah atau menghapus item, atau membuka Qleer.
- Hitung dari PENGINGAT, bukan dari daftar notifikasi iOS **[Tafsir]**.
- Jangan mengandalkan penyegaran latar belakang, karena waktunya tidak dijamin.

| Keadaan, tanpa pengingat tunda | Yang dipasang |
| --- | --- |
| 10 item, masing-masing 3 pengingat | Semua 30 |
| 30 item, masing-masing 3 pengingat | 30 pengingat terakhir, ditambah 30 lainnya yang terdekat |
| 70 item, masing-masing 1 pengingat | 60 yang terdekat, 10 menunggu tempat |

Batas yang diterima: jika lebih dari 60 item bertanggal aktif, item terjauh belum punya pengingat sampai ada tempat dan daftarnya dihitung ulang. Uji di iPhone: berapa batasnya, dan apakah lembar Share dan Qleer berbagi batas yang sama.

## 8. AI

**Masukan:** hanya teks yang sudah disamarkan, ditambah waktu tangkap sebagai acuan “besok” atau “Jumat” **[Tafsir]**. Gambar tidak pernah dikirim.

**Keluaran untuk setiap tugas:** judul, jenis, tenggat atau waktu mulai, ada atau tidaknya jam, tanda perkiraan, kutipan asal, dan catatan. Satu pesan bisa menghasilkan beberapa tugas. Jika ambigu, sertakan pilihan jawabannya.

| Masukan | Hasil yang benar |
| --- | --- |
| “Bab 2 kumpulin Jumat jam 5 sore” | Judul, tanggal Jumat, 17.00 |
| “Bab 2 Jumat, presentasi Senin” | Dua tugas |
| “Bab 2 kumpulin Jumat, formatnya Times New Roman 12” | Satu tugas, format masuk ke catatan |
| “Abis magrib” | Sekitar 18.30, ditandai perkiraan |
| Pesan tanpa tanggal | Tugas tanpa tenggat |

- Periksa jawaban AI sebelum dipakai. Jawaban yang tidak bisa dibaca dianggap gagal **[Tafsir]**.
- Target: tanggal dan jam benar pada minimal 90 dari 100 kalimat uji.

## 9. Teknologi

| Kebutuhan | Teknologi | Ditulis dengan |
| --- | --- | --- |
| Menangkap dari aplikasi lain | Share Extension | Swift |
| Double tap | Back Tap dan Pintasan | Swift (App Intents) |
| Pop up dari double tap | App Intents, snippet interaktif | Swift |
| Membaca teks gambar | Vision | Bawaan iOS |
| Menyamarkan data | NSDataDetector, ditambah aturan sendiri untuk OTP dan rekening | Bawaan iOS |
| Pengingat | User Notifications, tanpa server | Bawaan iOS |
| Mencari | Core Spotlight | Bawaan iOS |
| Berbagi data Share dan aplikasi | App Group | Bawaan iOS |
| Daftar, detail, perkenalan, pengaturan | React Native + Expo | TypeScript **[Tafsir]** |

Jangan memakai Foundation Models atau AlarmKit di versi pertama.

Penyamaran tidak boleh merusak tanggal dan jam. Angka seperti “17.00” atau “2026” mirip OTP, jadi uji keduanya bersamaan.

## 10. Tampilan visual

PRD tidak menentukan warna merek, logo, font, atau ikon (TB-12). Sampai diputuskan:

- pakai komponen, warna, dan font bawaan iOS;
- jangan membuat palet, logo, ilustrasi, atau animasi sendiri.

Aturan sementara ini sejalan dengan PRD bagian 11, yang mendahulukan fitur bawaan iOS.

## 11. Belum diputuskan

Jika pekerjaan menyentuh salah satu hal ini, **berhenti dan tanyakan**. Setelah diputuskan, pindahkan jawabannya ke bagian terkait dan hapus barisnya.

TB-01, TB-02, TB-03, TB-04, dan TB-08 sudah ditulis di draf PRD versi 7. Setelah Abenk setuju, hapus kelima barisnya dan tanda “belum boleh dibangun” di bagian terkait.

| ID | Pertanyaan | Kenapa penting | Terkait |
| --- | --- | --- | --- |
| TB-01 | Apakah Abenk setuju dengan pop up saat offline dan notifikasi cadangan di bagian 7? | Agung sudah setuju. Tanpa aturan ini, capture offline atau gagal dibaca tidak punya pengingat | FR-01, FR-06, FR-08, FR-18 |
| TB-02 | Apakah Abenk setuju dengan aturan tautan di bagian 3.1 dan tombol Buang untuk capture gagal? | Agung sudah setuju. Uji ke Notes pada 30 September 2026 hanya menerima tautan dan nama akun, sedangkan PRD hanya mengatur teks dan gambar | FR-01, FR-02, FR-05, FR-08, FR-19 |
| TB-03 | Apakah Abenk setuju batas daftar dan acaranya disimpan sebagai dua item, sesuai bagian 6? | Agung sudah setuju. `punya_jam` dan `waktu_perkiraan` hanya satu per item, sedangkan waktunya bisa dua | FR-04, FR-06, FR-13 |
| TB-04 | Apakah Abenk setuju dengan aturan 60 pengingat di bagian 7? | Agung sudah setuju. Batas iOS diperkirakan 64 notifikasi terjadwal per aplikasi, dan perlu diuji | FR-06 |
| TB-05 | Share atau double tap yang dibangun lebih dulu? | Ditentukan lewat uji Pintasan. Hasilnya juga menentukan apakah iOS 26 tetap dibutuhkan | FR-01, FR-05 |
| TB-06 | Apa yang terjadi jika Selesai ditekan pada tugas Menunggu review? Bisakah item Selesai dihapus? | Perpindahannya tidak ada di diagram status. Untuk Gagal dibaca, lihat TB-02 | FR-11, FR-12 |
| TB-07 | Jika satu gambar dipakai beberapa tugas, apa yang terjadi pada gambarnya saat satu tugas dihapus? | Gambar milik capture, bukan milik tugas | FR-12 |
| TB-08 | Apakah Abenk setuju dengan aturan pop up beberapa tugas dan tombol Ubah di bagian 3.1? | Agung sudah setuju. PRD hanya menyebut “Simpan semua”, dan TB-03 membuat satu poster menjadi dua item | FR-05, FR-13, FR-16, FR-17 |
| TB-09 | Di mana pilihan jawaban yang ambigu disimpan jika belum dijawab? | ERD tidak punya kolomnya | FR-16 |
| TB-10 | Apa yang tampil jika izin notifikasi ditolak? | Pengingat tidak akan muncul sama sekali | FR-06 |
| TB-11 | Penyedia AI mana yang dipakai, dan di mana kuncinya disimpan? | Kunci di dalam aplikasi bisa diambil orang lain | FR-04 |
| TB-12 | Warna, logo, dan ikon Qleer | Tidak ada di PRD | Semua layar |
| TB-13 | Penyimpanan lokal apa yang dipakai, dan di folder mana kode dibuat? | Memengaruhi struktur proyek. Penyimpanan harus bisa dibaca Share dan aplikasi lewat App Group | FR-01 |
| TB-14 | Di layar mana pengguna menempel atau mengetik teks? | Tidak ada tempatnya di lima layar PRD | FR-14 |

Pencatatan pemakaian atau analitik juga tidak ada di PRD. Jangan menambahkannya kecuali diminta.

## 12. Peta FR

| FR | Bagian di dokumen ini | Terhambat oleh |
| --- | --- | --- |
| FR-01 Menangkap | 2, 9 | TB-01, TB-02, TB-05, TB-13 |
| FR-02 Membaca gambar | 2, 9 | TB-02 |
| FR-03 Menyamarkan data | 2, 9 | |
| FR-04 Mengisi otomatis | 6, 8 | TB-03, TB-11 |
| FR-05 Pop up | 3.1 | TB-02, TB-05, TB-08 |
| FR-06 Pengingat tanpa membuka aplikasi | 2, 3.6, 7 | TB-01, TB-03, TB-04, TB-10 |
| FR-07 Saran waktu | 7 | |
| FR-08 Daftar tugas | 3.2 | TB-01, TB-02 |
| FR-09 Sumber asli | 3.3 | |
| FR-10 Mengubah tugas | 3.3 | |
| FR-11 Selesai dan Tunda | 3.6 | TB-06 |
| FR-12 Menghapus | 3.3, 3.5 | TB-06, TB-07 |
| FR-13 Beberapa tugas | 3.1, 6, 8 | TB-03, TB-08 |
| FR-14 Teks tempel atau ketik | 2 | TB-14 |
| FR-15 Mencari | 3.2, 9 | |
| FR-16 Bertanya jika ambigu | 3.1, 8 | TB-08, TB-09 |
| FR-17 Mengubah pengingat | 3.1, 3.3 | TB-08 |
| FR-18 Offline atau AI gagal | 3.1, 3.2, 7 | TB-01 |
| FR-19 Hanya berisi tautan | 3.1, 3.2 | TB-02 |
