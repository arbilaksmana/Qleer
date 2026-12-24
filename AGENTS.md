# AGENTS.md

Aturan kerja untuk AI coding agent di repo **Qleer**. File ini mengatur cara bekerja. Apa yang dibangun ada di PRD.

## Baca dulu, sesuai urutan

1. `SESSION.md`: posisi terakhir dan langkah berikutnya.
2. `PRD Qleer.md`: **sumber kebenaran**. `PRD Qleer.pdf` isinya sama, dengan diagram dalam bentuk gambar.
3. `DESIGN.md`: terjemahan PRD ke layar, status, data, dan aturan pengingat, plus daftar hal yang belum diputuskan.

Jika bertentangan: PRD → `DESIGN.md` → `AGENTS.md` → `README.md`. Sebutkan konfliknya kepada pengguna, jangan memilih diam-diam.

Dokumen lama (Founder Lock, Decision Log, PRD Prototype-1) sudah dihapus dan hanya ada di riwayat git. **Jangan menjadikannya acuan**, karena isinya bertentangan dengan PRD.

## Aturan utama: jangan mengarang

1. **Setiap perubahan harus punya nomor FR** dari PRD bagian 6, atau kebutuhan non-fungsional dari bagian 12. Tidak ada nomornya berarti tidak dibangun.
2. **Kerjakan hanya yang diminta.** Jangan menambah fitur, layar, tombol, pengaturan, kolom data, status, notifikasi, atau teks antarmuka yang tidak disebut di PRD atau `DESIGN.md`.
3. **Jika informasinya tidak ada, berhenti dan tanyakan.** Cek dulu `DESIGN.md` bagian 11. Hal yang tercatat di sana belum diputuskan, jadi jangan diisi dengan tebakan.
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
- Kunci API, isi capture, dan data pribadi tidak boleh masuk repo atau log. Repo ini publik.

**Pengingat**

- Pengingat dijadwalkan sebelum pop up dijawab, dan tidak boleh menunggu Qleer dibuka (FR-06).

## Konvensi teknis

- React Native + Expo dengan development build, bukan Expo Go. Lembar Share dan pop up ditulis dengan Swift.
- Minimal iOS 26, iPhone 11 atau lebih baru.
- Pakai teknologi bawaan iOS di PRD bagian 11 sebelum mencari library.
- Nama entitas dan kolom mengikuti ERD di PRD bagian 9 apa adanya. Identifier lain dalam bahasa Inggris.
- Antarmuka, dokumen, dan komunikasi dalam bahasa Indonesia.

## Cara bekerja

1. Sebelum menulis kode, sebutkan FR yang dikerjakan, file yang akan diubah, dan pertanyaan yang masih terbuka.
2. Kerjakan satu langkah kecil yang bisa dijalankan dan diuji.
3. Uji terhadap kolom “Diterima jika” di PRD bagian 6. Untuk pengingat, pakai juga kasus uji di `DESIGN.md` bagian 7.
4. Laporkan apa yang sudah diuji, di mana (iPhone atau simulator), dan apa yang belum. Jangan menyebut selesai jika belum diuji.
5. Di akhir sesi, timpa `SESSION.md` dengan posisi terbaru.

Jika pengguna memutuskan hal baru, catat di `DESIGN.md` dan hapus dari daftar “belum diputuskan”. Jika keputusan itu mengubah kebutuhan produk, minta pengguna memperbarui PRD.
