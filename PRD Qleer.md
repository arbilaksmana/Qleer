# PRD Qleer

**Status:** versi 9, final. Disahkan 24 Desember 2026.

Dokumen ini memuat semua aturan produk: kebutuhan, perilaku layar, status, data, dan pengingat. Aturan visual ada di `DESIGN.md`.

Penanda yang dipakai:

- **[Tafsir]**: kesimpulan yang belum diputuskan secara khusus. Boleh dipakai, tetapi sebutkan saat melaporkan pekerjaan.
- **TB-xx**: belum diputuskan (bagian 15). Berhenti dan tanyakan, jangan ditebak.

## 1. Ringkasan produk

Qleer menangkap tugas dari layar iPhone tanpa mengetik, memahami waktunya, lalu mengingatkan pengguna sebelum terlambat.

| Bagian | Isi |
| --- | --- |
| Masalah | Tugas datang dari banyak tempat saat pengguna sibuk. Mencatatnya butuh beberapa langkah, jadi ditunda, lalu tenggelam. |
| Pengguna | Mahasiswa yang juga bekerja atau berorganisasi, dan memakai iPhone |
| Kebiasaan sekarang | Menyimpan di Notes, chat ke diri sendiri, atau screenshot yang tidak pernah dibuka lagi |
| Janji | Sekali ditangkap, tugas dan acara yang punya waktu pasti diingatkan, lengkap dengan asalnya |
| Pembeda | Satu tempat untuk semua tugas dari mana pun datangnya: WhatsApp, Instagram, LMS, dan aplikasi lain |

## 2. Tujuan produk

1. Menangkap informasi lebih cepat daripada mencatat di Notes.
2. Mengingatkan tanpa menunggu pengguna membuka aplikasi.
3. Menjaga sumber asli, supaya pengguna tahu tugas itu datang dari mana.
4. Membiarkan pengguna yang memutuskan. AI tidak menentukan prioritas dan tidak menandai tugas selesai.
5. Jujur saat tidak tahu. Waktu yang kosong, perkiraan, atau ambigu ditampilkan apa adanya.

## 3. Use case

*Diagram: Pengguna cukup menangkap dan mengonfirmasi, sisanya dikerjakan Qleer (Use case diagram · 1 aktor, 9 use case, 2 sistem luar)*

+ Qleer
  + Tangkap informasi (highlighted)
  + Konfirmasi hasil AI (highlighted)
  + Ubah tugas
  + Lihat dan cari item
  + Selesaikan atau tunda
  + Hapus data
  + Samarkan data sensitif
  + Pahami tugas dan waktu
  + Jadwalkan pengingat
+ Layanan AI
+ Notifikasi iOS
+ Garis putus-putus = «include», selalu ikut dijalankan. Oval berwarna = langkah inti pengguna.
+ Tangkap informasi ⇢ Samarkan data sensitif
+ Tangkap informasi ⇢ Pahami tugas dan waktu
+ Tangkap informasi ⇢ Jadwalkan pengingat
+ Ubah tugas ⇢ Jadwalkan pengingat
+ Tangkap informasi — Hapus data: Pengguna
+ Tangkap informasi — Konfirmasi hasil AI, Ubah tugas, Lihat dan cari item, Selesaikan atau tunda
+ Pahami tugas dan waktu — Layanan AI
+ Jadwalkan pengingat — Notifikasi iOS

Setiap kali pengguna menangkap informasi, Qleer selalu menyamarkan data sensitif, meminta AI memahami isinya, dan menjadwalkan pengingat.

## 4. User story

| ID | Sebagai pengguna, saya ingin... | Prioritas |
| --- | --- | --- |
| US-01 | menangkap informasi dari aplikasi lain tanpa membuka Qleer | Wajib |
| US-02 | tugas dan waktunya terisi otomatis, supaya tidak mengetik | Wajib |
| US-03 | memeriksa hasil AI sebelum tersimpan sebagai tugas aktif | Wajib |
| US-04 | diingatkan walau belum membuka Qleer sejak menangkap | Wajib |
| US-05 | diingatkan untuk tugas yang tenggatnya hari ini juga | Wajib |
| US-06 | melihat pesan atau gambar asli dari sebuah tugas | Wajib |
| US-07 | memperbaiki judul dan waktu yang salah dibaca | Wajib |
| US-08 | menandai selesai atau menunda langsung dari pengingat | Wajib |
| US-09 | tahu data apa yang dikirim ke AI, dan bisa menghapus semuanya | Wajib |
| US-10 | satu pesan berisi dua tugas menjadi dua tugas terpisah | Wajib |
| US-11 | menempel atau mengetik teks sendiri bila tidak bisa dibagikan | Sebaiknya |
| US-12 | mencari item lama dari kata yang saya ingat | Wajib |
| US-13 | diingatkan pada waktu yang cocok dengan jadwal saya, dan bisa mengubahnya | Wajib |

## 5. Alur utama

*Diagram: Pengingat dijadwalkan sebelum pengguna menjawab pop up (Alur utama · dari menangkap sampai diingatkan)*

+ Tangkap lewat Share atau double tap
+ Simpan isi mentah di iPhone
+ Baca teks, samarkan data sensitif
+ AI membaca tugas dan waktunya
+ Berhasil dibaca?
+ Pop up dengan teks yang terbaca, tanggal kosong
+ Notifikasi “Belum terbaca”
+ Jadwalkan pengingat
+ Isinya jelas?
+ Pop up bertanya ulang, dengan pilihan jawaban
+ Pop up App Intent: ringkasan, tombol
+ Pilihan pengguna
+ Aktif · Pengingat biasa
+ Menunggu review · Berlabel belum dikonfirmasi
+ Dihapus · Pengingat dibatalkan
+ Pengingat muncul: Selesai atau Tunda
+ Tangkap lewat Share atau double tap → Simpan isi mentah di iPhone
+ Simpan isi mentah di iPhone → Baca teks, samarkan data sensitif
+ Baca teks, samarkan data sensitif → AI membaca tugas dan waktunya
+ AI membaca tugas dan waktunya → Berhasil dibaca?
+ Berhasil dibaca? → Jadwalkan pengingat: Ya
+ Jadwalkan pengingat → Isinya jelas?
+ Isinya jelas? → Pop up App Intent: ringkasan, tombol: Ya
+ Pop up App Intent: ringkasan, tombol → Pilihan pengguna
+ Berhasil dibaca? → Pop up dengan teks yang terbaca, tanggal kosong: Tidak, atau offline
+ Pop up dengan teks yang terbaca, tanggal kosong → AI membaca tugas dan waktunya: Coba lagi, atau internet kembali
+ Pop up dengan teks yang terbaca, tanggal kosong → Jadwalkan pengingat: Isi manual
+ Pop up dengan teks yang terbaca, tanggal kosong → Dihapus: Buang
+ Pop up dengan teks yang terbaca, tanggal kosong → Notifikasi “Belum terbaca”: Diabaikan, AI belum berhasil
+ Isinya jelas? → Pop up bertanya ulang, dengan pilihan jawaban: Ambigu
+ Pop up bertanya ulang, dengan pilihan jawaban → Pop up App Intent: ringkasan, tombol: Dijawab
+ Pilihan pengguna → Menunggu review: Diabaikan
+ Pilihan pengguna → Aktif: Simpan
+ Pilihan pengguna → Dihapus: Buang
+ Aktif → Pengingat muncul: Selesai atau Tunda
+ Menunggu review → Pengingat muncul: Selesai atau Tunda

Urutan ini memastikan pengingat sudah ada walau pop up tidak sempat dijawab.

Jika capture hanya berisi tautan, AI tidak dipanggil. Pop up meminta screenshot atau isian manual.

### Urutan yang wajib

Urutan ini tidak boleh ditukar. Tidak ada formulir sebelum isi tersimpan.

1. Tangkap lewat Share, double tap, atau teks yang ditempel atau diketik.
2. Simpan isi mentah di iPhone, lalu tampilkan tanda “tertangkap”.
3. Baca teks dari gambar dengan Vision.
4. Samarkan OTP, nomor telepon, email, dan nomor rekening.
5. Kirim teks yang sudah disamarkan ke AI.
6. Jika gagal: capture tetap tersimpan, dengan pilihan Coba lagi atau Isi manual. Pop up tetap tampil, sesuai bagian 7 (FR-18).
7. Jika berhasil: **jadwalkan pengingat lebih dulu.**
8. Jika ambigu: tanyakan dengan pilihan jawaban.
9. Tampilkan ringkasan dengan tombol Simpan, Ubah, dan Buang.

## 6. Kebutuhan fungsional

| ID | Kebutuhan | Diterima jika | US |
| --- | --- | --- | --- |
| FR-01 | Menangkap dari WhatsApp, Instagram, LMS, dan aplikasi lain | Isi mentah tersimpan, termasuk saat offline atau aplikasi ditutup paksa | US-01 |
| FR-02 | Membaca teks dari gambar di iPhone | Gambar tidak pernah dikirim keluar iPhone | US-01 |
| FR-03 | Menyamarkan OTP, nomor telepon, email, dan nomor rekening | Data itu diganti sebelum teks dikirim ke AI | US-09 |
| FR-04 | Mengisi judul, jenis, waktu, dan kutipan asal | “Bab 2 kumpulin Jumat jam 5 sore” menghasilkan judul, tanggal Jumat, dan 17.00 | US-02 |
| FR-05 | Menampilkan pop up App Intent berisi ringkasan dan tombol Simpan, Ubah, Buang | Tugas tidak menjadi aktif tanpa pengguna menekan Simpan | US-03 |
| FR-06 | Menjadwalkan pengingat tanpa membuka aplikasi | Pengingat muncul walau Qleer tidak dibuka sejak menangkap | US-04 |
| FR-07 | Menyarankan waktu pengingat dari jarak tenggat dan jam senggang pengguna | Mengikuti aturan di bagian 7 | US-05 |
| FR-08 | Menampilkan daftar tugas, dengan “Menunggu review” dipisahkan | Item yang belum dikonfirmasi tampil di kelompok “Menunggu review”. Item bertanggal urut dari yang terdekat. Item tanpa tanggal tampil di kelompok “Tanpa tenggat”. Item yang selesai tampil di kelompok “Selesai” | US-03 |
| FR-09 | Menampilkan sumber asli di detail tugas | Pesan atau gambar asli bisa dibuka | US-06 |
| FR-10 | Mengubah judul, jenis, dan waktu | Pengingat ikut dijadwalkan ulang | US-07 |
| FR-11 | Menyediakan Selesai dan Tunda pada pengingat | Selesai membatalkan pengingat lain. Tunda menawarkan 1 jam atau besok pukul 08.00 | US-08 |
| FR-12 | Menghapus satu tugas, gambarnya, semua gambar, atau semua data | Gambar tersimpan sampai dihapus pengguna, atau sampai tugas terakhir yang memakainya dihapus. Menghapus tugas ikut membatalkan pengingatnya | US-09 |
| FR-13 | Memisahkan beberapa tugas dalam satu pesan | “Bab 2 Jumat, presentasi Senin” menghasilkan dua tugas. Setiap item bisa disimpan, diubah, atau dibuang sendiri di pop up | US-10 |
| FR-14 | Menerima teks yang ditempel atau diketik | Dibuka dari tombol “+” di Daftar tugas, lalu diproses sama seperti capture lain | US-11 |
| FR-15 | Mencari kata di judul, catatan, dan teks dari gambar | Item ditemukan walau katanya hanya ada di dalam gambar | US-12 |
| FR-16 | Meminta konfirmasi ulang jika isi atau waktunya ambigu | Pop up bertanya dengan pilihan jawaban, misalnya “Jumat ini atau Jumat depan?” | US-03 |
| FR-17 | Mengubah waktu pengingat di pop up dan di detail tugas | Pengguna bisa langsung Simpan tanpa mengubah apa pun | US-13 |
| FR-18 | Menangani capture saat offline atau AI gagal | Pop up tetap menampilkan teks yang terbaca, dengan tanggal kosong yang bisa diisi. Jika diabaikan dan AI belum berhasil, notifikasi muncul 15 menit setelah ditangkap, walau Qleer tidak dibuka | US-04 |
| FR-19 | Menangani capture yang hanya berisi tautan | Tautan tersimpan dan isinya tidak dibuka. Pengguna diminta memakai screenshot, mengisi manual, atau membuang | US-01 |

FR-01 mendukung Share dan double tap. Keduanya masuk versi pertama. Share dibangun lebih dulu, lalu double tap.

### Jenis item

Qleer hanya mengenali dua jenis:

- **Tugas:** hal yang perlu dikerjakan, dengan atau tanpa tenggat. Informasi tanpa tanggal juga disimpan sebagai tugas tanpa tenggat.
- **Acara:** hal yang punya waktu mulai, seperti seminar, rapat, dan lomba.

Detail di pesan yang sama masuk ke catatan item itu. Contoh: “Bab 2 kumpulin Jumat, formatnya Times New Roman 12” menjadi satu tugas dengan format di catatannya.

Jika acara punya batas daftar yang belum lewat, Qleer membuat dua item: tugas “Daftar: [nama acara]” dan acaranya. Jika batasnya sudah lewat, Qleer hanya membuat acaranya, mencatat batas itu, dan memperingatkan bahwa pendaftaran sudah ditutup.

### Acara dengan batas daftar

Batas daftar dan acaranya disimpan sebagai dua TUGAS dari CAPTURE yang sama, tanpa kolom baru. Setiap item hanya punya satu waktu, jadi satu `punya_jam` dan satu `waktu_perkiraan` sudah cukup. Menekan Selesai setelah mendaftar juga tidak membatalkan pengingat acaranya.

| Batas daftar | Hasil |
| --- | --- |
| Belum lewat | Tugas “Daftar: [nama acara]” dan acaranya, dalam satu pop up dengan “Simpan semua” |
| Sudah lewat | Acara saja. Batasnya masuk ke catatan, dan pop up memperingatkan bahwa pendaftaran sudah ditutup |
| Tidak disebut | Acara saja |

- Sudah lewat atau belum diperiksa oleh kode, bukan oleh AI **[Tafsir]**.
- Jam selesai masuk ke catatan, karena model data di bagian 9 tidak punya kolomnya.

Contoh dari poster nyata: kunjungan perusahaan 30 September 2026, 10.00–12.00 WIB, batas pendaftaran 20 September 2026 tanpa jam. Jam senggang malam.

| Ditangkap | Item | Pengingat |
| --- | --- | --- |
| 10 Sep 10.00 | Tugas: daftar, 20 Sep, jam kosong | 17 Sep 19.00, 19 Sep 19.00, 20 Sep 08.00 |
| 10 Sep 10.00 | Acara: 30 Sep 10.00 | 27 Sep 19.00, 29 Sep 19.00, 30 Sep 08.00 |
| 25 Sep 10.00 | Acara saja, dengan peringatan pendaftaran ditutup | 29 Sep 19.00, 30 Sep 08.00 |

## 7. Aturan pengingat dan waktu

Qleer menyarankan waktu pengingat, dan pengguna bisa mengubahnya. Jika pop up diabaikan, saran itu tetap berjalan.

**Jam senggang** dipilih sekali saat perkenalan: pagi 08.00, siang 13.00, sore 16.00, atau malam 19.00. Jika tidak dipilih, Qleer memakai malam.

| Tenggat | Saran pengingat |
| --- | --- |
| Lebih dari 7 hari lagi | 3 hari sebelumnya, sehari sebelumnya, dan hari H |
| Besok sampai 7 hari lagi | Sehari sebelumnya dan hari H |
| Hari ini | 2 jam sebelum tenggat |
| Kurang dari 2 jam lagi | Segera |
| Sudah lewat | Tidak ada, tampilkan peringatan |
| Tanggal tidak ditemukan | Tidak ada, item disimpan tanpa tenggat |

- Pengingat sebelum hari H memakai jam senggang. Pengingat hari H muncul pukul 08.00.
- Jika tenggatnya sebelum pukul 10.00, pengingat hari H muncul 2 jam sebelumnya.
- Waktu yang sudah lewat tidak dijadwalkan.

Contoh, dengan pesan yang ditangkap hari Senin:

- “Bab 2 kumpulin Jumat”, jam senggang pagi: Kamis 08.00 dan Jumat 08.00.
- “Bab 2 kumpulin Jumat”, jam senggang malam: Kamis 19.00 dan Jumat 08.00.
- “Kumpulkan nanti jam 5 sore”, ditangkap pukul 10.00: hari itu pukul 15.00.

### Urutan pemeriksaan

Periksa dengan urutan ini, lalu berhenti pada baris pertama yang cocok **[Tafsir]**.

| No. | Keadaan | Pengingat |
| --- | --- | --- |
| 1 | Tanggal tidak ditemukan | Tidak ada |
| 2 | Sudah lewat | Tidak ada, tampilkan peringatan |
| 3 | Hari ini, tanpa jam | Tanyakan jamnya. Jika tidak dijawab: pukul 15.00, atau segera jika sudah lewat |
| 4 | Kurang dari 2 jam lagi | Segera |
| 5 | Hari ini | 2 jam sebelum tenggat |
| 6 | Besok sampai 7 hari lagi | Sehari sebelumnya, dan hari H |
| 7 | Lebih dari 7 hari lagi | 3 hari sebelumnya, sehari sebelumnya, dan hari H |

### Tenggat tanpa jam

- **Jangan mengarang jam.** Tampilkan tanggalnya, dengan tombol “Isi jam” di tempat jam.
- **Anggap terlewat setelah harinya berakhir**, bukan pada pagi hari H.
- **Jika tenggatnya hari ini, pop up menanyakan jamnya.** Jika tidak dijawab, pengingat muncul pukul 15.00, atau segera jika sudah lewat.

### Waktu yang tidak pasti

Untuk waktu yang tidak pasti, AI memberi perkiraan yang ditandai. “Abis magrib” tampil sebagai 18.30 dengan garis bawah putus-putus, tanpa kata “sekitar”, dan pengguna bisa mengubahnya.

Jika ada lebih dari satu kemungkinan, Qleer bertanya lewat pop up. Selama belum dijawab, pengingat memakai kemungkinan yang paling awal, pilihan jawabannya tersimpan di `hasil_ai_awal`, dan pertanyaannya tampil lagi di Detail tugas.

### Kasus uji pengingat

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

### Acara dan Tunda

Untuk acara, waktu mulai diperlakukan seperti tenggat. Batas daftar menjadi tugas sendiri dengan pengingatnya sendiri.

**Tunda** punya dua pilihan: 1 jam lagi atau besok pukul 08.00. Pilihan yang melewati tenggat tidak ditampilkan. Jika tenggat kurang dari 1 jam lagi, Tunda tidak muncul.

### Capture yang belum terbaca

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

Capture yang hanya berisi tautan mengikuti aturan notifikasi yang sama.

### Batas jumlah pengingat

iOS diperkirakan membatasi 64 notifikasi terjadwal per aplikasi. Laporan tentang notifikasi mana yang dibuang saat melewati batas saling bertentangan, jadi Qleer tidak boleh melewatinya.

Pasang paling banyak 60 pengingat, dengan urutan ini:

1. Pengingat dengan jenis tunda.
2. Pengingat terakhir setiap item, mulai dari yang terdekat.
3. Pengingat lainnya, mulai dari yang terdekat.

- Empat tempat sisanya untuk notifikasi cadangan dan ruang aman.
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

## 8. Status tugas

*Diagram: Tugas hanya menjadi aktif setelah pengguna menekan Simpan (Status tugas · 6 status)*

+ Diproses
+ Menunggu review
+ Aktif (highlighted)
+ Selesai
+ Gagal dibaca
+ Dihapus
+ Diproses → Menunggu review: AI berhasil
+ Menunggu review → Aktif: Simpan
+ Menunggu review → Selesai: Tandai selesai
+ Aktif → Selesai: Tandai selesai
+ Selesai → Aktif: Dibatalkan
+ Diproses → Gagal dibaca: AI gagal, offline, atau hanya berisi tautan
+ Gagal dibaca → Diproses: Coba lagi
+ Gagal dibaca → Menunggu review: Isi manual
+ Gagal dibaca → Dihapus: Buang
+ Menunggu review → Dihapus: Buang
+ Aktif → Dihapus: Hapus
+ Selesai → Dihapus: Hapus

Pengingat tetap berjalan pada status Menunggu review, dengan label “belum dikonfirmasi”.

Perpindahan yang tidak ada di diagram ini tidak boleh dibuat.

Keenam status itu tersimpan di dua entitas:

| Status | Disimpan sebagai |
| --- | --- |
| Diproses | `CAPTURE.status = diproses` |
| Gagal dibaca | `CAPTURE.status = gagal` |
| Menunggu review | `TUGAS.status = review` |
| Aktif | `TUGAS.status = aktif` |
| Selesai | `TUGAS.status = selesai` |
| Dihapus | Datanya dihapus, karena ERD tidak punya nilai status ini **[Tafsir]** |

## 9. Model data (ERD)

*Diagram: Satu capture bisa menghasilkan beberapa tugas, dan tiap tugas punya pengingatnya sendiri (ERD · 4 entitas)*

+ Satu capture bisa menghasilkan beberapa tugas dengan pengingat sendiri
+ CAPTURE · id (PK) waktu\_tangkap cara: share, double tap, manual sumber: whatsapp, instagram, lms, lain teks\_mentah catatan status: diproses, berhasil, gagal
+ TUGAS (highlighted) · id (PK) capture\_id (FK) judul jenis: tugas, acara catatan tenggat waktu\_mulai punya\_jam waktu\_perkiraan kutipan\_asal status: review, aktif, selesai hasil\_ai\_awal
+ LAMPIRAN · id (PK) capture\_id (FK) jenis: gambar, tautan lokasi\_berkas atau url teks\_ocr
+ PENGINGAT · id (PK) tugas\_id (FK) waktu\_kirim jenis: saran, diubah pengguna, tunda status: terjadwal, terkirim, batal
+ CAPTURE — TUGAS: menghasilkan · 1 · 0..\*
+ CAPTURE — LAMPIRAN: memiliki · 1 · 0..\*
+ TUGAS — PENGINGAT: diingatkan lewat · 1 · 0..\*

- **Tidak ada entitas pengguna.** Data disimpan di satu iPhone tanpa akun.
- **Capture dipisah dari tugas.** Repo menyatukannya. Pemisahan ini dibutuhkan karena satu pesan bisa menghasilkan beberapa tugas.
- **`hasil_ai_awal`** menyimpan jawaban pertama AI, termasuk pilihan jawaban jika ambigu, supaya koreksi pengguna bisa dibandingkan.

Aturan tambahan:

- Jangan menambah entitas atau kolom tanpa persetujuan.
- `hasil_ai_awal` diisi sekali dari jawaban pertama AI, lalu tidak diubah.
- Tugas memakai `tenggat`, dan acara memakai `waktu_mulai` **[Tafsir]**.
- Jam senggang disimpan sebagai pengaturan aplikasi, jadi tidak perlu entitas sendiri.

## 10. Layar

Hanya ada lima layar, ditambah notifikasi pengingat. Jangan menambah layar lain.

| Layar | Isi utama |
| --- | --- |
| Pop up konfirmasi | Ringkasan tugas, kutipan asal, saran pengingat, dan tombol. Semua dikelola di sini tanpa membuka Qleer |
| Daftar tugas | Kolom cari, tombol “+”, item menurut waktu terdekat, dan kelompoknya |
| Detail tugas | Semua kolom, sumber asli, jadwal pengingat, Selesai, Hapus |
| Perkenalan | Cara mengaktifkan penangkapan, pilihan jam senggang, izin notifikasi, persetujuan privasi |
| Pengaturan | Jam senggang, status izin, penjelasan data yang dikirim, hapus semua gambar, hapus semua data |

### Pop up konfirmasi

FR-05, FR-07, FR-13, FR-16, FR-17

| Elemen | Aturan |
| --- | --- |
| Ringkasan | Kotak kalender berisi hari, tanggal, dan bulan, misalnya “Jum 8 Jan”. Di sebelahnya judul, lalu jam. Tanggal tidak ditulis dua kali |
| Kutipan asal | Potongan kalimat dari sumber |
| Saran pengingat | Bisa diketuk untuk diubah. Pengguna boleh langsung Simpan tanpa mengubahnya |
| Tombol | Buang dan Ubah berupa ikon, Simpan berupa teks. Di lembar Share, ketiganya sebaris |

| Keadaan | Tampilan |
| --- | --- |
| Satu tugas | Ringkasan dan tiga tombol |
| Tanggal kosong | Tombol untuk mengisi tanggal, menggantikan kotak kalender **[Tafsir]** |
| Beberapa tugas | Satu pop up dengan tombol “Simpan semua” |
| Ambigu | Pertanyaan dengan pilihan jawaban, misalnya “Jumat ini atau Jumat depan?” |
| Tanggal ada, jam kosong | Tombol “Isi jam” di tempat jam |
| Tenggat hari ini tanpa jam | Menanyakan jamnya |
| Tenggat sudah lewat | Peringatan, tanpa pengingat |
| Offline atau AI gagal | Teks yang terbaca, dengan tombol Coba lagi, Isi manual, dan Buang (bagian 7) |
| Hanya berisi tautan | Permintaan screenshot, dengan tombol Isi manual dan Buang |

Tempat tampilnya bergantung pada cara menangkap (bagian 11):

- **Share:** ringkasan dan tombol tampil di lembar Share.
- **Double tap:** snippet interaktif App Intents, tinggi maksimal 400 pt. Simpan adalah tombol utama bawaan Apple. Ubah dan Buang dipasang di dalam isi pop up.

Apple selalu menambahkan tombol Batal di snippet konfirmasi. Di Qleer, **Batal sama dengan diabaikan**: tugas menjadi Menunggu review dan pengingatnya tetap berjalan. Yang membuang hanya tombol Buang.

#### Capture yang hanya berisi tautan (FR-19)

Qleer menyimpan tautan, tetapi tidak membuka atau mengambil isinya. Ini berlaku untuk semua tautan, termasuk Instagram dan LMS. Jangan memakai oEmbed atau scraping: Meta melarang isi dari oEmbed diekstrak atau disimpan, dan Instagram melarang pengambilan data otomatis tanpa izin.

1. Jika ada teks yang berguna selain tautan, proses seperti biasa. Jika ragu, anggap ada teks **[Tafsir]**.
2. Jika hanya ada tautan dan nama akun, simpan tautannya di LAMPIRAN, jangan panggil AI, dan beri status Gagal dibaca.
3. Tampilkan: “Qleer belum bisa membaca isi tautan. Screenshot postingannya, atau isi manual.”
4. Tombolnya Isi manual dan Buang. Coba lagi tidak ditampilkan, karena hasilnya akan sama.
5. Jika diabaikan, notifikasi cadangan di bagian 7 berlaku. Isinya menyebut sumbernya, misalnya “Belum terbaca: tautan Instagram” **[Tafsir]**.

Batas yang diterima: screenshot menjadi capture baru, jadi capture tautannya dibuang sendiri oleh pengguna. Isi yang dikirim Instagram ke lembar Share Qleer harus diuji di iPhone, karena bukti yang ada hanya satu uji ke Notes.

#### Beberapa tugas dalam satu pop up (FR-13)

1. Tampilkan daftar judul dan waktu, dengan susunan baris yang sama seperti Daftar tugas, dan tombol Simpan semua.
2. Ketuk satu item untuk membuka ringkasannya, dengan tombol Simpan, Ubah, dan Buang.
3. Setelah dipilih, kembali ke item yang tersisa. Jika tinggal satu, tampilkan sebagai pop up satu tugas.
4. Item yang diabaikan menjadi Menunggu review.

| Keadaan | Aturan |
| --- | --- |
| Ada item yang ambigu | Simpan semua tidak menyimpannya. Pertanyaannya tampil setelah itu. Jika diabaikan, tetap Menunggu review |
| Lebih dari 4 item | Tampilkan 4 dulu, dengan teks “4 dari 7 tugas”. Simpan semua hanya menyimpan yang terlihat, lalu sisanya muncul |

Tidak ada tombol “Buang semua”. Angka 4 adalah perkiraan awal dari batas tinggi 400 pt. Uji di iPhone dengan ukuran teks yang diperbesar.

#### Tombol Ubah

Berlaku untuk satu maupun beberapa tugas:

| Cara menangkap | Yang terjadi |
| --- | --- |
| Share | Mengubah langsung di lembar Share |
| Double tap | Mengubah di pop up, tanpa membuka Qleer. Tanggal, jam, jenis, dan waktu pengingat memakai tombol pilihan. Judul diketik di kotak ketik iOS |

Untuk mengetik judul, tombolnya menjalankan App Intent yang meminta nilai. Kolom ketik tidak dipasang langsung di snippet. Uji ini lebih awal di iPhone. **Hanya jika ujinya gagal**, mengubah judul membuka Detail tugas di Qleer.

### Daftar tugas

FR-08, FR-15

- Kolom cari. Pencarian mencakup judul, catatan, dan teks dari gambar.
- Setiap baris berisi judul dan tanggal di kiri, lalu jam di kanan.
- Tidak ada penanda “Menunggu review” di dalam baris, karena sudah menjadi judul kelompok.
- Tidak ada skor, prioritas, atau saran tugas mana yang dikerjakan dulu.

Urutan dari atas ke bawah:

| Urutan | Kelompok | Isi |
| --- | --- | --- |
| 1 | Capture yang belum terbaca | Penanda dan tombolnya dijelaskan di bawah |
| 2 | “Menunggu review” | Tugas yang belum dikonfirmasi, urut dari waktu terdekat. Yang tanpa tanggal di akhir **[Tafsir]** |
| 3 | Tugas aktif bertanggal | Urut dari waktu terdekat |
| 4 | “Tanpa tenggat” | Tugas aktif tanpa tanggal |
| 5 | “Selesai” | Tertutup sampai diketuk **[Tafsir]** |

Kelompok yang kosong tidak ditampilkan **[Tafsir]**.

Capture yang belum terbaca memakai penanda “Diproses” atau “Gagal dibaca”. Yang gagal punya tombol Coba lagi, Isi manual, dan Buang. Untuk capture yang hanya berisi tautan, Coba lagi tidak ditampilkan (FR-19).

- **Tombol “+”** membuka tempat menempel atau mengetik teks. Hasilnya diproses seperti capture lain dan tampil di pop up yang sama (FR-14).
- **Izin notifikasi ditolak:** tampilkan peringatan di bagian atas, dengan tombol ke Pengaturan iPhone (FR-06).
- **Tugas di kelompok “Selesai”** bisa dibatalkan atau dihapus (FR-08).
- **Selesai pada tugas Menunggu review** langsung menjadikannya Selesai. Jika dibatalkan, tugas menjadi Aktif, karena menekan Selesai dianggap sudah mengonfirmasi tugasnya **[Tafsir]** (FR-11).

### Detail tugas

FR-09, FR-10, FR-12, FR-17

- Semua kolom tugas: judul, jenis, waktu, dan catatan. Judul, jenis, dan waktu bisa diubah.
- Sumber asli, berupa pesan atau gambar yang bisa dibuka.
- Jadwal pengingat, bisa diubah.
- Pertanyaan dengan pilihan jawaban, selama waktunya masih ambigu (FR-16).
- Tombol Selesai dan Hapus.

Mengubah waktu selalu menjadwalkan ulang pengingatnya.

#### Menghapus gambar (FR-12)

Satu gambar bisa dipakai beberapa tugas, karena gambar milik capture.

| Yang dihapus | Akibatnya pada gambar |
| --- | --- |
| Satu tugas, dan masih ada tugas lain yang memakai gambarnya | Gambar tetap ada |
| Tugas terakhir yang memakainya | Gambar ikut terhapus |
| Gambarnya langsung | Hilang dari semua tugas terkait. Qleer memberi tahu dulu |

Tugas yang dibuang dari pop up dihitung sama seperti tugas yang dihapus **[Tafsir]**.

### Perkenalan

FR-07, US-09

1. Cara mengaktifkan penangkapan.
2. Pilihan jam senggang: pagi 08.00, siang 13.00, sore 16.00, atau malam 19.00. Jika tidak dipilih, pakai malam.
3. Izin notifikasi.
4. Persetujuan privasi. Jelaskan bahwa nama dan isi obrolan masih bisa ikut terkirim ke AI.

### Pengaturan

FR-12, US-09

Jam senggang, status izin, penjelasan data yang dikirim, hapus semua gambar, dan hapus semua data.

### Pengingat (notifikasi)

FR-06, FR-11

- Tombol **Selesai**: membatalkan pengingat lain milik tugas itu.
- Tombol **Tunda**: 1 jam lagi, atau besok pukul 08.00. Sembunyikan pilihan yang melewati tenggat. Jika tenggat kurang dari 1 jam lagi, Tunda tidak muncul.
- Label “belum dikonfirmasi” selama statusnya Menunggu review.
- Notifikasi Time Sensitive hanya untuk tenggat kurang dari 1 jam. Selama memakai akun Apple gratis, pakai notifikasi biasa (bagian 11).

### Teks antarmuka

Pakai teks ini apa adanya:

`tertangkap` · `Simpan` · `Ubah` · `Buang` · `Simpan semua` · `Selesai` · `Tunda` · `Hapus` · `Coba lagi` · `Isi manual` · `Menunggu review` · `belum dikonfirmasi` · `Tanpa tenggat` · `Isi jam`

| Keadaan | Contoh tampilan |
| --- | --- |
| Tanggal di daftar | “Jumat, 8 Jan”. Tahun ditulis hanya jika berbeda dari tahun ini |
| Tanggal ada, jam tidak ada | “Jumat, 8 Jan”, dengan tombol “Isi jam” |
| Waktu perkiraan | “18.30” dengan garis bawah putus-putus |

Teks lain yang dibutuhkan harus singkat, berbahasa Indonesia, dan tidak menyuruh pengguna memprioritaskan sesuatu. Sebutkan teks baru itu saat melaporkan pekerjaan.

## 11. Teknologi bawaan iOS

Qleer memakai fitur bawaan iOS lebih dulu. Layanan luar hanya dipakai untuk AI yang membaca teks.

| Kebutuhan | Teknologi iOS | Catatan |
| --- | --- | --- |
| Menangkap dari aplikasi lain | Share Extension | Ringkasan dan tombolnya tampil di lembar Share |
| Menangkap dengan double tap | [Back Tap](https://support.apple.com/111772) dan Pintasan | Perlu diaktifkan sendiri oleh pengguna di Pengaturan iPhone |
| Pop up ringkasan dan tombol | [App Intents, snippet interaktif](https://developer.apple.com/documentation/appintents/snippetintent) | Alasan versi minimal iOS 26. Isinya harus ringkas, [tinggi maksimal 400 pt](https://developer.apple.com/design/human-interface-guidelines/snippets) |
| Membaca teks dari gambar | Vision, OCR bawaan iOS | Berjalan di iPhone. Hasil untuk teks Indonesia perlu diuji |
| Menyamarkan data sensitif | [NSDataDetector](https://developer.apple.com/documentation/foundation/nsdatadetector) | Mengenali nomor telepon dan tautan. OTP dan rekening perlu aturan sendiri |
| Pengingat, Selesai, Tunda | User Notifications | Dijadwalkan di iPhone, tanpa server |
| Tenggat kurang dari 1 jam | [Notifikasi Time Sensitive](https://developer.apple.com/design/human-interface-guidelines/managing-notifications) | Menembus mode Fokus, tetapi tidak menembus mode senyap. Butuh akun Apple Developer berbayar, jadi menyusul |
| Mencari item | [Core Spotlight](https://developer.apple.com/documentation/corespotlight) | Item juga bisa dicari dari layar utama iPhone |
| Berbagi data antara Share dan aplikasi | App Group | Data tetap di iPhone |

Dua teknologi ini belum dipakai di versi pertama:

- **AI bawaan Apple (Foundation Models).** [Daftar bahasa Apple Intelligence](https://support.apple.com/121115) belum memuat bahasa Indonesia, dan fiturnya perlu iPhone 15 Pro atau lebih baru. Jika nanti didukung, AI bisa berjalan tanpa mengirim teks keluar.
- **AlarmKit.** [Alarm ini menembus mode senyap dan Fokus](https://developer.apple.com/documentation/alarmkit/scheduling-an-alarm-with-alarmkit), jadi terlalu mengganggu untuk pengingat biasa.

### Membaca teks dengan AI

**Masukan:** hanya teks yang sudah disamarkan, ditambah waktu tangkap sebagai acuan “besok” atau “Jumat” **[Tafsir]**. Gambar tidak pernah dikirim.

**Keluaran untuk setiap tugas:** judul, jenis, tenggat atau waktu mulai, ada atau tidaknya jam, tanda perkiraan, kutipan asal, dan catatan. Satu pesan bisa menghasilkan beberapa tugas. Jika ambigu, sertakan pilihan jawabannya.

| Masukan | Hasil yang benar |
| --- | --- |
| “Bab 2 kumpulin Jumat jam 5 sore” | Judul, tanggal Jumat, 17.00 |
| “Bab 2 Jumat, presentasi Senin” | Dua tugas |
| “Bab 2 kumpulin Jumat, formatnya Times New Roman 12” | Satu tugas, format masuk ke catatan |
| “Abis magrib” | 18.30, ditandai perkiraan |
| Pesan tanpa tanggal | Tugas tanpa tenggat |

- Periksa jawaban AI sebelum dipakai. Jawaban yang tidak bisa dibaca dianggap gagal **[Tafsir]**.

Penyamaran tidak boleh merusak tanggal dan jam. Angka seperti “17.00” atau “2026” mirip OTP, jadi uji keduanya bersamaan.

### Penyedia AI dan server perantara

Aplikasi tidak menghubungi AI secara langsung. Teks yang sudah disamarkan dikirim ke server perantara, lalu server meneruskannya ke AI.

| Bagian | Keputusan |
| --- | --- |
| Server | [Cloudflare Workers](https://developers.cloudflare.com/workers/platform/limits/) paket gratis, dengan akun Agung |
| AI pertama | [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/platform/pricing/) dalam jatah gratis. Modelnya dipilih dari hasil 100 kalimat uji |
| AI cadangan | Claude Haiku 5.5, berbayar. Dipakai jika hasil uji Workers AI di bawah target bagian 12 |

- Kunci API hanya ada di server, bukan di aplikasi dan bukan di repo.
- Server hanya meneruskan teks. Isinya tidak disimpan dan tidak dicatat di log.
- Server hanya menerima permintaan dari aplikasi Qleer milik Agung dan Abenk.
- Jika jatah gratis habis, permintaan dianggap gagal dan mengikuti FR-18.
- Jangan memakai Gemini API gratis, karena [isinya dipakai Google dan bisa dibaca peninjau manusia](https://aistudio.google.com/docs/terms).

### Penyimpanan dan letak kode

Data disimpan di SQLite di dalam App Group, supaya bisa dibaca lembar Share dan aplikasi. Kode dibuat di folder utama repo. Uji penyimpanan ini dengan percobaan kecil sebelum membangun fitur.

### Membangun dan memasang

Dikerjakan tanpa Mac, dari Windows, dan sebisa mungkin gratis.

| Bagian | Cara menjalankan |
| --- | --- |
| Daftar tugas, Detail tugas, Perkenalan, Pengaturan, dan pengingat biasa | Expo Go, selama tidak butuh kode native tambahan |
| Lembar Share, pop up double tap, App Group, dan logo aplikasi | Development build. Dibuat di GitHub Actions, lalu dipasang dari Windows lewat Sideloadly |

Expo Go [tidak bisa ditambah kode native](https://docs.expo.dev/develop/development-builds/faq/), jadi Qleer yang utuh tetap berupa development build.

- Akun Apple gratis membuat aplikasi harus dipasang ulang setiap 7 hari. TestFlight, App Store, dan Time Sensitive tidak tersedia, sedangkan [App Group tersedia](https://developer.apple.com/help/account/reference/supported-capabilities-ios/).
- Sideloadly bukan buatan Apple dan meminta login Apple ID. Pakai Apple ID cadangan.
- **Yang diuji paling awal:** aplikasi kosong dengan lembar Share dan App Group, karena jalur ini belum terbukti (bagian 14).

Jika lembar Share gagal lewat jalur gratis, ikuti urutan ini:

1. Tampilkan Pintasan di menu Share. Pintasan meneruskan teks atau gambar ke App Intent Qleer.
2. Jika itu juga gagal, atau Qleer tidak bisa dipasang sama sekali, daftar akun Apple Developer berbayar.

## 12. Kebutuhan non-fungsional

| Aspek | Kebutuhan |
| --- | --- |
| Keandalan | Capture tidak hilang saat offline, AI gagal, atau iPhone dimulai ulang |
| Kecepatan | Secepat mungkin. Tanda “tertangkap” langsung tampil, lalu ringkasan menyusul dalam 3 detik pada koneksi normal |
| Akurasi | Tanggal dan jam benar pada minimal 90 dari 100 kalimat uji bahasa Indonesia. Kalimatnya karangan, bukan obrolan asli, karena repo ini publik |
| Privasi | Hanya teks yang sudah disamarkan dikirim ke AI. Pengguna diberi tahu bahwa nama dan isi obrolan masih bisa ikut |
| Bahasa | Antarmuka berbahasa Indonesia, sumber boleh Indonesia, Inggris, atau campuran |
| Platform | iPhone 11 atau lebih baru dengan minimal iOS 26, dibuat dengan React Native + Expo (TypeScript **[Tafsir]**). Lembar Share dan pop up ditulis dengan Swift |
| Pemakai versi pertama | Hanya Agung dan Abenk |

## 13. Di luar cakupan versi pertama

- Suara, widget, Android, dan sinkronisasi iCloud
- Project, subtugas, prioritas, dan kolaborasi
- Membaca notifikasi atau semua screenshot secara otomatis
- Mengambil isi tautan secara otomatis
- Mengenali tanggal tanpa AI
- Arsip, karena Selesai dan Hapus sudah cukup
- Akun dan pembayaran
- TestFlight dan App Store
- Pencatatan pemakaian atau analitik

Jenis information dan reference dari repo juga tidak dipakai.

## 14. Asumsi yang belum diuji di iPhone

1. Pengingat bisa dijadwalkan tanpa membuka Qleer.
2. Lembar Share dan pop up dari Swift bisa berjalan di proyek Expo.
3. Vision cukup akurat untuk teks bahasa Indonesia.
4. Ringkasan bisa tampil dalam 3 detik, dan 90 dari 100 kalimat uji terbaca benar.
5. Judul bisa diketik dari pop up double tap tanpa membuka Qleer. Jika gagal, mengubah judul membuka Detail tugas.
6. Notifikasi “Belum terbaca” tetap muncul setelah aplikasi ditutup paksa.
7. iOS menerima 60 pengingat terjadwal, termasuk yang dipasang dari lembar Share.
8. Instagram hanya mengirim tautan ke lembar Share, bukan caption atau gambarnya.
9. Aplikasi dengan lembar Share dan App Group bisa dipasang dari Windows lewat Sideloadly dengan akun Apple gratis. **Uji ini paling awal.**

## 15. Belum diputuskan

Jika pekerjaan menyentuh salah satu hal ini, **berhenti dan tanyakan**. Setelah diputuskan, pindahkan jawabannya ke bagian terkait dan hapus barisnya.

Saat ini tidak ada. Pertanyaan baru dicatat di sini dengan ID TB-xx, mulai dari nomor 17.

## 16. Referensi

| Referensi | Yang dipakai di dokumen ini |
| --- | --- |
| [Template PRD Lenny Rachitsky](https://www.atlassian.com/software/confluence/templates/lennys-product-requirements) | Masalah, pengguna, dan bentuk solusi di bagian awal |
| [Panduan PRD Atlassian](https://www.atlassian.com/agile/product-management/requirements) | User story, di luar cakupan, dan pertanyaan terbuka |
| [Panduan PRD AltexSoft](https://altexsoft.com/blog/product-requirements-document) | Kriteria penerimaan, dan pemisahan PRD dari dokumen teknis |
| [PRD Prototype-1 di repo Qleer](https://github.com/arbilaksmana/Qleer/blob/8824286a9a73cd21952b0b44bf3e990a21fe86e8/docs/prd/prototype-1.md) | Penomoran kebutuhan, aturan status, dan batas AI |

Template itu tidak mewajibkan use case diagram dan ERD. Keduanya ditambahkan agar kebutuhan Qleer lebih mudah diterjemahkan ke rancangan teknis.
