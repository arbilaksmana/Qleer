# SESSION.md: Posisi Terakhir

**Diperbarui:** 24 Desember 2026

> Timpa file ini di akhir setiap sesi kerja. Maksimal satu layar. Isinya hanya posisi dan langkah berikutnya, bukan spesifikasi.

## Fase

Desain UI/UX, langsung tanpa wireframe terpisah. Belum ada kode, dan belum ada uji di iPhone.

## Terakhir dikerjakan

- PRD Qleer versi 8 disetujui Agung dan Abenk, dan menjadi sumber kebenaran (MD dan PDF).
- Yang baru di versi 7 dan 8: capture saat offline atau AI gagal (FR-18), capture yang hanya berisi tautan (FR-19), acara dengan batas daftar menjadi dua item, batas 60 pengingat, mengelola beberapa tugas di pop up, tombol “+”, peringatan izin notifikasi, dan kelompok “Selesai”. Aturan rincinya ada di `DESIGN.md`.
- Dokumen lama di `docs/` dan folder `app/` yang kosong sudah dihapus. Isinya masih ada di riwayat git, commit `8824286`.

## Sedang berjalan / terhambat

Beberapa FR belum bisa dibangun penuh karena keputusannya belum ada. Daftarnya di `DESIGN.md` bagian 11.

## Langkah berikutnya

1. Putuskan arah visual: warna, font, ikon, dan gaya (TB-12).
2. Desain UI/UX pop up konfirmasi, lalu Daftar tugas, Detail tugas dan notifikasi, Perkenalan, dan Pengaturan.
3. Bersamaan dengan desain, jalankan uji Pintasan untuk memilih Share atau double tap (TB-05).
4. Uji asumsi di PRD bagian 14 pada iPhone sebelum membangun fitur. Yang pertama: pengingat muncul tanpa membuka Qleer, lalu mengetik judul dari pop up double tap.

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
