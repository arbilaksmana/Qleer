# PRD Qleer

**Status:** versi 8, disetujui Agung dan Abenk pada 24 Desember 2026.

Dokumen ini hanya membahas produk.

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
| FR-08 | Menampilkan daftar tugas, dengan “Menunggu review” ditandai | Item bertanggal urut dari yang terdekat. Item tanpa tanggal tampil di kelompok “Tanpa tenggat”. Item yang selesai tampil di kelompok “Selesai” | US-03 |
| FR-09 | Menampilkan sumber asli di detail tugas | Pesan atau gambar asli bisa dibuka | US-06 |
| FR-10 | Mengubah judul, jenis, dan waktu | Pengingat ikut dijadwalkan ulang | US-07 |
| FR-11 | Menyediakan Selesai dan Tunda pada pengingat | Selesai membatalkan pengingat lain. Tunda menawarkan 1 jam atau besok pukul 08.00 | US-08 |
| FR-12 | Menghapus satu tugas, gambarnya, semua gambar, atau semua data | Gambar tersimpan sampai dihapus pengguna. Menghapus tugas ikut membatalkan pengingatnya | US-09 |
| FR-13 | Memisahkan beberapa tugas dalam satu pesan | “Bab 2 Jumat, presentasi Senin” menghasilkan dua tugas. Setiap item bisa disimpan, diubah, atau dibuang sendiri di pop up | US-10 |
| FR-14 | Menerima teks yang ditempel atau diketik | Dibuka dari tombol “+” di Daftar tugas, lalu diproses sama seperti capture lain | US-11 |
| FR-15 | Mencari kata di judul, catatan, dan teks dari gambar | Item ditemukan walau katanya hanya ada di dalam gambar | US-12 |
| FR-16 | Meminta konfirmasi ulang jika isi atau waktunya ambigu | Pop up bertanya dengan pilihan jawaban, misalnya “Jumat ini atau Jumat depan?” | US-03 |
| FR-17 | Mengubah waktu pengingat di pop up dan di detail tugas | Pengguna bisa langsung Simpan tanpa mengubah apa pun | US-13 |
| FR-18 | Menangani capture saat offline atau AI gagal | Pop up tetap menampilkan teks yang terbaca, dengan tanggal kosong yang bisa diisi. Jika diabaikan dan AI belum berhasil, notifikasi muncul 15 menit setelah ditangkap, walau Qleer tidak dibuka | US-04 |
| FR-19 | Menangani capture yang hanya berisi tautan | Tautan tersimpan dan isinya tidak dibuka. Pengguna diminta memakai screenshot, mengisi manual, atau membuang | US-01 |

FR-01 mendukung Share dan double tap. Versi pertama membangun cara yang paling sering dipakai saat uji Pintasan.

### Jenis item

Qleer hanya mengenali dua jenis:

- **Tugas:** hal yang perlu dikerjakan, dengan atau tanpa tenggat. Informasi tanpa tanggal juga disimpan sebagai tugas tanpa tenggat.
- **Acara:** hal yang punya waktu mulai, seperti seminar, rapat, dan lomba.

Detail di pesan yang sama masuk ke catatan item itu. Contoh: “Bab 2 kumpulin Jumat, formatnya Times New Roman 12” menjadi satu tugas dengan format di catatannya.

Jika acara punya batas daftar yang belum lewat, Qleer membuat dua item: tugas “Daftar: [nama acara]” dan acaranya. Jika batasnya sudah lewat, Qleer hanya membuat acaranya, mencatat batas itu, dan memperingatkan bahwa pendaftaran sudah ditutup.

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

### Tenggat tanpa jam

- **Jangan mengarang jam.** Tampilkan “Jumat, jam belum diketahui”, dan sediakan tombol untuk mengisinya.
- **Anggap terlewat setelah harinya berakhir**, bukan pada pagi hari H.
- **Jika tenggatnya hari ini, pop up menanyakan jamnya.** Jika tidak dijawab, pengingat muncul pukul 15.00, atau segera jika sudah lewat.

### Waktu yang tidak pasti

Untuk waktu yang tidak pasti, AI memberi perkiraan yang ditandai. “Abis magrib” tampil sebagai “sekitar 18.30”, dan pengguna bisa mengubahnya.

Jika ada lebih dari satu kemungkinan, Qleer bertanya lewat pop up. Selama belum dijawab, pengingat memakai kemungkinan yang paling awal.

### Acara dan Tunda

Untuk acara, waktu mulai diperlakukan seperti tenggat. Batas daftar menjadi tugas sendiri dengan pengingatnya sendiri.

**Tunda** punya dua pilihan: 1 jam lagi atau besok pukul 08.00. Pilihan yang melewati tenggat tidak ditampilkan. Jika tenggat kurang dari 1 jam lagi, Tunda tidak muncul.

### Capture yang belum terbaca

Saat offline atau AI gagal, OCR tetap berjalan di iPhone. Pop up menampilkan teks yang terbaca dan judul sementara dari kalimat pertama. **Tanggal dan jam dibiarkan kosong, tidak ditebak.** Pengguna bisa mengisinya saat itu juga, dan AI tidak menimpa isian pengguna.

Jika pop up diabaikan:

- Qleer mencoba lagi saat internet kembali, selama iOS mengizinkan.
- Jika AI belum berhasil dalam 15 menit setelah ditangkap, muncul notifikasi berisi potongan teksnya, misalnya “Belum terbaca: ‘Kumpulkan nanti jam 5 sore…’”.
- Jika masih belum terbaca, Qleer mengingatkan sekali lagi pada jam senggang berikutnya, lalu berhenti.
- Beberapa capture digabung menjadi satu notifikasi.
- Notifikasi ini batal jika AI berhasil, pengguna mengisi manual, atau capture dibuang.

Capture yang hanya berisi tautan mengikuti aturan notifikasi yang sama.

### Batas jumlah pengingat

Qleer memasang paling banyak 60 pengingat sekaligus karena iOS membatasi jumlahnya. Pengingat yang ditunda didahulukan, lalu pengingat terakhir setiap item, lalu pengingat lain yang terdekat. Sisanya tetap tersimpan dan dipasang saat ada tempat.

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
- **`hasil_ai_awal`** menyimpan jawaban pertama AI, supaya koreksi pengguna bisa dibandingkan.

Jam senggang disimpan sebagai pengaturan aplikasi, jadi tidak perlu entitas sendiri.

## 10. Layar

| Layar | Isi utama |
| --- | --- |
| Pop up konfirmasi | Ringkasan judul dan waktu, kutipan asal, saran pengingat yang bisa diketuk untuk diubah, tombol Simpan, Ubah, Buang. Semua dikelola di pop up tanpa membuka Qleer, termasuk mengetik judul. Jika ada beberapa tugas, satu pop up menampilkan daftarnya dengan tombol “Simpan semua”, dan setiap item bisa diketuk untuk disimpan, diubah, atau dibuang sendiri. Paling banyak 4 item tampil sekaligus, dan Simpan semua hanya menyimpan item yang terlihat dan tidak ambigu. Jika ambigu, pertanyaan dengan pilihan jawaban. Jika offline atau AI gagal, teks yang terbaca dengan tombol Coba lagi, Isi manual, dan Buang. Jika hanya berisi tautan: “Qleer belum bisa membaca isi tautan. Screenshot postingannya, atau isi manual.”, dengan tombol Isi manual dan Buang |
| Daftar tugas | Kolom cari, item menurut waktu terdekat, penanda “Menunggu review”, kelompok “Tanpa tenggat”. Capture yang belum terbaca tampil paling atas, dengan penanda “Diproses” atau “Gagal dibaca”. Yang gagal punya tombol Coba lagi, Isi manual, dan Buang. Coba lagi tidak tampil jika hanya berisi tautan. Tombol “+” untuk menempel atau mengetik teks, dan hasilnya tampil di pop up yang sama. Kelompok “Selesai” di bagian bawah bisa dibuka, dan tugasnya bisa dibatalkan atau dihapus. Jika izin notifikasi ditolak, peringatan di bagian atas dengan tombol ke Pengaturan iPhone |
| Detail tugas | Semua kolom, sumber asli, jadwal pengingat, Selesai, Hapus |
| Perkenalan | Cara mengaktifkan penangkapan, pilihan jam senggang, izin notifikasi, persetujuan privasi |
| Pengaturan | Jam senggang, status izin, penjelasan data yang dikirim, hapus semua gambar, hapus semua data |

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
| Tenggat kurang dari 1 jam | [Notifikasi Time Sensitive](https://developer.apple.com/design/human-interface-guidelines/managing-notifications) | Menembus mode Fokus, tetapi tidak menembus mode senyap |
| Mencari item | [Core Spotlight](https://developer.apple.com/documentation/corespotlight) | Item juga bisa dicari dari layar utama iPhone |
| Berbagi data antara Share dan aplikasi | App Group | Data tetap di iPhone |

Dua teknologi ini belum dipakai di versi pertama:

- **AI bawaan Apple (Foundation Models).** [Daftar bahasa Apple Intelligence](https://support.apple.com/121115) belum memuat bahasa Indonesia, dan fiturnya perlu iPhone 15 Pro atau lebih baru. Jika nanti didukung, AI bisa berjalan tanpa mengirim teks keluar.
- **AlarmKit.** [Alarm ini menembus mode senyap dan Fokus](https://developer.apple.com/documentation/alarmkit/scheduling-an-alarm-with-alarmkit), jadi terlalu mengganggu untuk pengingat biasa.

## 12. Kebutuhan non-fungsional

| Aspek | Kebutuhan |
| --- | --- |
| Keandalan | Capture tidak hilang saat offline, AI gagal, atau iPhone dimulai ulang |
| Kecepatan | Secepat mungkin. Tanda “tertangkap” langsung tampil, lalu ringkasan menyusul dalam 3 detik pada koneksi normal |
| Akurasi | Tanggal dan jam benar pada minimal 90 dari 100 kalimat uji bahasa Indonesia |
| Privasi | Hanya teks yang sudah disamarkan dikirim ke AI. Pengguna diberi tahu bahwa nama dan isi obrolan masih bisa ikut |
| Bahasa | Antarmuka berbahasa Indonesia, sumber boleh Indonesia, Inggris, atau campuran |
| Platform | iPhone 11 atau lebih baru dengan minimal iOS 26, dibuat dengan React Native + Expo. Lembar Share dan pop up ditulis dengan Swift |

## 13. Di luar cakupan versi pertama

- Suara, widget, Android, dan sinkronisasi iCloud
- Project, subtugas, prioritas, dan kolaborasi
- Membaca notifikasi atau semua screenshot secara otomatis
- Mengambil isi tautan secara otomatis
- Mengenali tanggal tanpa AI
- Arsip, karena Selesai dan Hapus sudah cukup
- Akun dan pembayaran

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

## 15. Referensi

| Referensi | Yang dipakai di dokumen ini |
| --- | --- |
| [Template PRD Lenny Rachitsky](https://www.atlassian.com/software/confluence/templates/lennys-product-requirements) | Masalah, pengguna, dan bentuk solusi di bagian awal |
| [Panduan PRD Atlassian](https://www.atlassian.com/agile/product-management/requirements) | User story, di luar cakupan, dan pertanyaan terbuka |
| [Panduan PRD AltexSoft](https://altexsoft.com/blog/product-requirements-document) | Kriteria penerimaan, dan pemisahan PRD dari dokumen teknis |
| [PRD Prototype-1 di repo Qleer](https://github.com/arbilaksmana/Qleer/blob/8824286a9a73cd21952b0b44bf3e990a21fe86e8/docs/prd/prototype-1.md) | Penomoran kebutuhan, aturan status, dan batas AI |

Template itu tidak mewajibkan use case diagram dan ERD. Keduanya ditambahkan agar kebutuhan Qleer lebih mudah diterjemahkan ke rancangan teknis.
