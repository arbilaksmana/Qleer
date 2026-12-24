# Qleer

> *Think qleerly. Act intentionally.*

Qleer menangkap tugas dari layar iPhone tanpa mengetik, memahami waktunya, lalu mengingatkan pengguna sebelum terlambat.

## Masalah

Tugas datang dari WhatsApp, Instagram, LMS, dan tempat lain saat pengguna sibuk. Mencatatnya butuh beberapa langkah, jadi ditunda, lalu tenggelam.

## Cara kerja

1. Pengguna menangkap informasi lewat Share atau double tap.
2. Qleer menyimpan isi aslinya, menyamarkan data sensitif, lalu AI membaca tugas dan waktunya.
3. Pengingat langsung dijadwalkan.
4. Pop up menampilkan ringkasan. Pengguna memilih Simpan, Ubah, atau Buang.

AI hanya membantu memahami. Pengguna yang memutuskan.

## Status

Dokumen produk dan desain sudah final. Belum ada kode. Posisi terakhir ada di [`SESSION.md`](SESSION.md).

**Platform:** iPhone 11 atau lebih baru dengan minimal iOS 26. Dibuat dengan React Native + Expo, serta Swift untuk lembar Share dan pop up. Versi pertama hanya untuk Agung dan Abenk.

## Dokumen

| File | Fungsi |
| --- | --- |
| [`PRD Qleer.md`](PRD%20Qleer.md) | **Sumber kebenaran**: semua aturan produk |
| [`PRD Qleer.pdf`](PRD%20Qleer.pdf) | Isi yang sama, dengan diagram bergambar |
| [`DESIGN.md`](DESIGN.md) | Aturan visual: warna, font, jarak, dan komponen |
| [`AGENTS.md`](AGENTS.md) | Aturan kerja untuk AI coding agent |
| [`SESSION.md`](SESSION.md) | Posisi terakhir dan langkah berikutnya |

Jika dokumen bertentangan, PRD yang berlaku.
