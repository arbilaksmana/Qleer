# DESIGN.md

Terjemahan `PRD Qleer.md` (versi 6) menjadi panduan membangun. Dokumen ini tidak menambah kebutuhan baru. Jika bertentangan dengan PRD, PRD yang berlaku.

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
6. Jika gagal: capture tetap tersimpan, dengan pilihan Coba lagi atau Isi manual.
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

### 3.2 Daftar tugas

FR-08, FR-15

- Kolom cari. Pencarian mencakup judul, catatan, dan teks dari gambar.
- Item bertanggal, urut dari waktu terdekat.
- Kelompok “Tanpa tenggat” untuk item tanpa tanggal.
- Penanda “Menunggu review” pada item yang belum dikonfirmasi.
- Tidak ada skor, prioritas, atau saran tugas mana yang dikerjakan dulu.

Capture dengan status Gagal dibaca harus bisa ditemukan pengguna, supaya Coba lagi dan Isi manual bisa dipakai. PRD belum menyebut tempatnya (TB-01).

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
| Diproses | Gagal dibaca | AI gagal |
| Gagal dibaca | Diproses | Coba lagi |
| Gagal dibaca | Menunggu review | Isi manual |
| Menunggu review | Aktif | Simpan |
| Menunggu review | Dihapus | Buang |
| Aktif | Selesai | Tandai selesai |
| Selesai | Aktif | Dibatalkan |
| Aktif | Dihapus | Hapus |

Perpindahan yang tidak ada di tabel ini tidak boleh dibuat (TB-06).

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
- **Acara:** hal yang punya waktu mulai. Batas pendaftarannya disimpan di `tenggat`, dan waktu acaranya di `waktu_mulai` **[Tafsir]**.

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
- Untuk acara, waktu mulai diperlakukan seperti tenggat. Jika ada batas pendaftaran, keduanya diingatkan.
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

| ID | Pertanyaan | Kenapa penting | Terkait |
| --- | --- | --- | --- |
| TB-01 | Apa yang terjadi pada capture yang dibuat offline atau gagal dibaca, jika Qleer tidak dibuka lagi? Di mana pengguna melihatnya? | Tanggalnya belum diketahui, jadi tidak ada pengingat. Ini melanggar janji utama | FR-01, FR-06 |
| TB-02 | Bagaimana membaca isi tautan Instagram? | Uji ke Notes pada 30 September 2026 hanya menerima tautan dan nama akun. PRD hanya mengatur teks dan gambar | FR-01, FR-02 |
| TB-03 | Bagaimana menyimpan acara yang jamnya diketahui, tetapi batas daftarnya tanpa jam? | `punya_jam` dan `waktu_perkiraan` hanya satu, sedangkan waktunya bisa dua | ERD, FR-04 |
| TB-04 | Apa yang dilakukan jika pengingat melebihi batas iOS? | Batasnya diperkirakan 64 notifikasi terjadwal per aplikasi, dan perlu diuji | FR-06 |
| TB-05 | Share atau double tap yang dibangun lebih dulu? | Ditentukan lewat uji Pintasan. Hasilnya juga menentukan apakah iOS 26 tetap dibutuhkan | FR-01, FR-05 |
| TB-06 | Apa yang terjadi jika Selesai ditekan pada tugas Menunggu review? Bisakah item Selesai atau Gagal dibaca dihapus? | Perpindahannya tidak ada di diagram status | FR-11, FR-12 |
| TB-07 | Jika satu gambar dipakai beberapa tugas, apa yang terjadi pada gambarnya saat satu tugas dihapus? | Gambar milik capture, bukan milik tugas | FR-12 |
| TB-08 | Pada pop up beberapa tugas, bagaimana mengubah atau membuang satu saja? | PRD hanya menyebut “Simpan semua” | FR-13 |
| TB-09 | Di mana pilihan jawaban yang ambigu disimpan jika belum dijawab? | ERD tidak punya kolomnya | FR-16 |
| TB-10 | Apa yang tampil jika izin notifikasi ditolak? | Pengingat tidak akan muncul sama sekali | FR-06 |
| TB-11 | Penyedia AI mana yang dipakai, dan di mana kuncinya disimpan? | Kunci di dalam aplikasi bisa diambil orang lain | FR-04 |
| TB-12 | Warna, logo, dan ikon Qleer | Tidak ada di PRD | Semua layar |
| TB-13 | Penyimpanan lokal apa yang dipakai, dan di folder mana kode dibuat? | Memengaruhi struktur proyek. Penyimpanan harus bisa dibaca Share dan aplikasi lewat App Group | FR-01 |
| TB-14 | Di layar mana pengguna menempel atau mengetik teks? | Tidak ada tempatnya di lima layar PRD | FR-14 |

Pencatatan pemakaian atau analitik juga tidak ada di PRD. Jangan menambahkannya kecuali diminta.

### Contoh nyata untuk TB-03

Poster kunjungan perusahaan: acara 30 September 2026, 10.00–12.00 WIB, dengan batas pendaftaran 20 September 2026 tanpa jam. Jika ditangkap pada 30 September, batas daftarnya sudah lewat dan harus memunculkan peringatan.

## 12. Peta FR

| FR | Bagian di dokumen ini | Terhambat oleh |
| --- | --- | --- |
| FR-01 Menangkap | 2, 9 | TB-01, TB-02, TB-05, TB-13 |
| FR-02 Membaca gambar | 2, 9 | TB-02 |
| FR-03 Menyamarkan data | 2, 9 | |
| FR-04 Mengisi otomatis | 8 | TB-03, TB-11 |
| FR-05 Pop up | 3.1 | TB-05 |
| FR-06 Pengingat tanpa membuka aplikasi | 2, 3.6, 7 | TB-01, TB-04, TB-10 |
| FR-07 Saran waktu | 7 | |
| FR-08 Daftar tugas | 3.2 | |
| FR-09 Sumber asli | 3.3 | |
| FR-10 Mengubah tugas | 3.3 | |
| FR-11 Selesai dan Tunda | 3.6 | TB-06 |
| FR-12 Menghapus | 3.3, 3.5 | TB-06, TB-07 |
| FR-13 Beberapa tugas | 3.1, 8 | TB-08 |
| FR-14 Teks tempel atau ketik | 2 | TB-14 |
| FR-15 Mencari | 3.2, 9 | |
| FR-16 Bertanya jika ambigu | 3.1, 8 | TB-09 |
| FR-17 Mengubah pengingat | 3.1, 3.3 | |
