# SESSION.md: Posisi Terakhir

**Diperbarui:** 24 Desember 2026

> Timpa file ini di akhir setiap sesi kerja. Maksimal satu layar. Isinya hanya posisi dan langkah berikutnya, bukan spesifikasi.

## Fase

Sebelum membangun. Belum ada kode, dan belum ada uji di iPhone.

## Terakhir dikerjakan

- PRD Qleer versi 7 disetujui Agung dan Abenk, dan menjadi sumber kebenaran (MD dan PDF).
- Yang baru di versi 7: capture saat offline atau AI gagal (FR-18), capture yang hanya berisi tautan (FR-19), acara dengan batas daftar menjadi dua item, batas 60 pengingat, dan mengelola beberapa tugas di pop up. Aturan rincinya ada di `DESIGN.md`.
- Dokumen lama di `docs/` dan folder `app/` yang kosong sudah dihapus. Isinya masih ada di riwayat git, commit `8824286`.

## Sedang berjalan / terhambat

Beberapa FR belum bisa dibangun penuh karena keputusannya belum ada. Daftarnya di `DESIGN.md` bagian 11.

## Langkah berikutnya

1. Jalankan uji Pintasan untuk memilih Share atau double tap (TB-05).
2. Uji asumsi di PRD bagian 14 pada iPhone sebelum membangun fitur. Yang pertama: pengingat muncul tanpa membuka Qleer, lalu mengetik judul dari pop up double tap.
3. Putuskan hal lain di `DESIGN.md` bagian 11 sebelum mengerjakan FR yang terkait.

## Hasil uji asumsi (PRD bagian 14)

| Asumsi | Status | Hasil |
| --- | --- | --- |
| Pengingat terjadwal tanpa membuka Qleer | Belum diuji | |
| Lembar Share dan pop up Swift berjalan di proyek Expo | Belum diuji | |
| Vision akurat untuk teks bahasa Indonesia | Belum diuji | |
| Ringkasan tampil dalam 3 detik | Belum diuji | |
| 90 dari 100 kalimat uji terbaca benar | Belum diuji | |
| Judul bisa diketik dari pop up double tap | Belum diuji | |
| Notifikasi “Belum terbaca” muncul setelah aplikasi ditutup paksa | Belum diuji | |
| iOS menerima 60 pengingat, termasuk dari lembar Share | Belum diuji | |
| Instagram hanya mengirim tautan ke lembar Share | Belum diuji | Satu uji ke Notes, 30 September 2026: hanya tautan dan nama akun |
