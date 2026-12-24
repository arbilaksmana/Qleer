# SESSION.md: Posisi Terakhir

**Diperbarui:** 24 Desember 2026

> Timpa file ini di akhir setiap sesi kerja. Maksimal satu layar. Isinya hanya posisi dan langkah berikutnya, bukan spesifikasi.

## Fase

Desain UI/UX, langsung tanpa wireframe terpisah. Belum ada kode, dan belum ada uji di iPhone.

## Terakhir dikerjakan

- PRD versi 9 dan `DESIGN.md` sudah final. Tidak ada lagi pertanyaan terbuka di PRD bagian 15.
- Gaya yang dipilih: “Kertas hitam putih”, dengan logo kertas terlipat berbentuk Q.
- Yang baru diputuskan: Share dibangun dulu, server perantara dan AI gratis di Cloudflare, SQLite di App Group, arti tombol Batal, aturan hapus gambar, serta cara membangun tanpa Mac. Rinciannya di PRD bagian 10 dan 11.

## Sedang berjalan / terhambat

Tidak ada yang terhambat. Jalur pemasangan gratis ke iPhone belum terbukti (PRD bagian 14 nomor 9). Pemakaian GitHub Actions di repo ini perlu persetujuan Abenk sebagai pemilik repo.

## Langkah berikutnya

1. Desain di file Figma milik Abenk, di halaman baru. Urutannya: pop up konfirmasi, Daftar tugas, Detail tugas dan notifikasi, Perkenalan, lalu Pengaturan.
2. Uji aplikasi kosong dengan lembar Share dan App Group di iPhone, lewat GitHub Actions dan Sideloadly.
3. Uji asumsi lain di PRD bagian 14 sebelum membangun fitur. Yang pertama: pengingat muncul tanpa membuka Qleer, lalu mengetik judul dari pop up double tap.
4. Siapkan 100 kalimat uji karangan untuk membandingkan model AI.

## Hasil uji asumsi (PRD bagian 14)

| Asumsi | Status | Hasil |
| --- | --- | --- |
| Aplikasi dengan lembar Share dan App Group bisa dipasang dari Windows lewat Sideloadly | Belum diuji, paling awal | |
| Pengingat terjadwal tanpa membuka Qleer | Belum diuji | |
| Lembar Share dan pop up Swift berjalan di proyek Expo | Belum diuji | |
| Vision akurat untuk teks bahasa Indonesia | Belum diuji | |
| Ringkasan tampil dalam 3 detik | Belum diuji | |
| 90 dari 100 kalimat uji terbaca benar | Belum diuji | |
| Judul bisa diketik dari pop up double tap | Belum diuji | |
| Notifikasi “Belum terbaca” muncul setelah aplikasi ditutup paksa | Belum diuji | |
| iOS menerima 60 pengingat, termasuk dari lembar Share | Belum diuji | |
| Instagram hanya mengirim tautan ke lembar Share | Belum diuji | Satu uji ke Notes, 30 September 2026: hanya tautan dan nama akun |
