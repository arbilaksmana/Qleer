# AGENTS.md

Aturan kerja untuk AI coding agent di repo **Qleer**. File ini mengatur cara bekerja. Apa yang dibangun ada di PRD.

## Baca dulu, sesuai urutan

1. `SESSION.md`: posisi terakhir dan langkah berikutnya.
2. `PRD Qleer.md`: **sumber kebenaran**. Semua aturan produk ada di sini: layar, status, data, dan pengingat. `PRD Qleer.pdf` isinya sama, dengan diagram dalam bentuk gambar.
3. `DESIGN.md`: aturan visual, yaitu warna, font, jarak, dan komponen. Wajib dibaca sebelum membuat atau mengubah tampilan.

Jika bertentangan: PRD → `DESIGN.md` → `AGENTS.md` → `README.md`. Sebutkan konfliknya kepada pengguna, jangan memilih diam-diam.

Dokumen lama (Founder Lock, Decision Log, PRD Prototype-1) sudah dihapus dan hanya ada di riwayat git. **Jangan menjadikannya acuan**, karena isinya bertentangan dengan PRD.

## Aturan utama: jangan mengarang

1. **Setiap perubahan harus punya nomor FR** dari PRD bagian 6, atau kebutuhan non-fungsional dari bagian 12. Tidak ada nomornya berarti tidak dibangun.
2. **Kerjakan hanya yang diminta.** Jangan menambah fitur, layar, tombol, pengaturan, kolom data, status, notifikasi, atau teks antarmuka yang tidak disebut di PRD. Jangan menambah warna, font, atau gaya komponen yang tidak ada di `DESIGN.md`.
3. **Jika informasinya tidak ada, berhenti dan tanyakan.** Cek dulu PRD bagian 15. Hal yang tercatat di sana belum diputuskan, jadi jangan diisi dengan tebakan.
4. **Jangan membangun yang ada di PRD bagian 13**: suara, widget, Android, sinkronisasi iCloud, project, subtugas, prioritas, kolaborasi, pembacaan notifikasi atau screenshot otomatis, arsip, akun, dan pembayaran.
5. **Minta persetujuan sebelum** menambah library atau layanan luar, mengubah model data, menghapus file, atau mengubah PRD.
6. **Jangan menulis ulang kode yang sudah berjalan** jika tidak diperlukan untuk FR yang sedang dikerjakan.

## Batas yang tidak boleh dilanggar

**AI di dalam Qleer**

- Tidak menentukan prioritas dan tidak menandai tugas selesai.
- Tidak membuat tugas menjadi Aktif. Hanya tombol Simpan yang melakukannya (FR-05).
- Tidak mengarang jam atau tanggal. Perkiraan harus ditandai, dan yang ambigu ditanyakan (PRD bagian 7).

**Data dan privasi**

- Isi mentah disimpan sebelum proses apa pun, dan tidak boleh hilang (FR-01).
- Gambar tidak pernah dikirim keluar iPhone (FR-02).
- Data sensitif disamarkan sebelum teks dikirim ke AI (FR-03).
- Kunci API, isi capture, dan data pribadi tidak boleh masuk repo atau log. Repo ini publik, jadi kalimat uji harus karangan.
- Kunci API hanya ada di server perantara, bukan di aplikasi (PRD bagian 11).

**Pengingat**

- Pengingat dijadwalkan sebelum pop up dijawab, dan tidak boleh menunggu Qleer dibuka (FR-06).

## Konvensi teknis

- React Native + Expo. Expo Go hanya untuk mencoba layar biasa. Qleer yang utuh berupa development build, karena lembar Share dan pop up ditulis dengan Swift. Pembagiannya ada di PRD bagian 11.
- Dikerjakan dari Windows, tanpa Mac, dan sebisa mungkin gratis. Jangan mengusulkan langkah yang butuh Mac atau layanan berbayar tanpa menyebutkannya.
- Kode dibuat di folder utama repo. Data disimpan di SQLite di dalam App Group.
- Desain layar dibuat di Figma dan mengikuti `DESIGN.md`.
- Minimal iOS 26, iPhone 11 atau lebih baru.
- Pakai teknologi bawaan iOS di PRD bagian 11 sebelum mencari library.
- Nama entitas dan kolom mengikuti ERD di PRD bagian 9 apa adanya. Identifier lain dalam bahasa Inggris.
- Antarmuka, dokumen, dan komunikasi dalam bahasa Indonesia.

## Cara bekerja

1. Sebelum menulis kode, sebutkan FR yang dikerjakan, file yang akan diubah, dan pertanyaan yang masih terbuka.
2. Kerjakan satu langkah kecil yang bisa dijalankan dan diuji.
3. Uji terhadap kolom “Diterima jika” di PRD bagian 6. Untuk pengingat, pakai juga kasus uji di PRD bagian 7.
4. Laporkan apa yang sudah diuji, di mana (iPhone atau simulator), dan apa yang belum. Jangan menyebut selesai jika belum diuji.
5. Di akhir sesi, timpa `SESSION.md` dengan posisi terbaru.

Jika pengguna memutuskan hal baru tentang produk, minta persetujuannya untuk mencatatnya di PRD, lalu hapus dari bagian 15. Keputusan visual dicatat di `DESIGN.md`.
