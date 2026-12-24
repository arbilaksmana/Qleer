# SESSION.md: Posisi Terakhir

**Diperbarui:** 24 Desember 2026

> Timpa file ini di akhir setiap sesi kerja. Maksimal satu layar. Isinya hanya posisi dan langkah berikutnya, bukan spesifikasi.

## Fase

Sebelum membangun. Belum ada kode, dan belum ada uji di iPhone.

## Terakhir dikerjakan

- PRD Qleer versi 6 masuk ke repo (MD dan PDF) dan menjadi sumber kebenaran.
- Dokumen lama di `docs/` dan folder `app/` yang kosong dihapus karena bertentangan dengan PRD atau tidak terpakai. Isinya masih ada di riwayat git, commit `8824286`.
- `AGENTS.md` dan `README.md` disesuaikan dengan PRD, dan `DESIGN.md` ditambahkan.

## Sedang berjalan / terhambat

Beberapa FR belum bisa dibangun penuh karena keputusannya belum ada. Daftarnya di `DESIGN.md` bagian 11.

## Langkah berikutnya

1. Putuskan hal terbuka di `DESIGN.md` bagian 11, mulai dari TB-01 sampai TB-04.
2. Jalankan uji Pintasan untuk memilih Share atau double tap (TB-05).
3. Uji asumsi di PRD bagian 14 pada iPhone sebelum membangun fitur. Yang pertama: pengingat muncul tanpa membuka Qleer.

## Hasil uji asumsi (PRD bagian 14)

| Asumsi | Status | Hasil |
| --- | --- | --- |
| Pengingat terjadwal tanpa membuka Qleer | Belum diuji | |
| Lembar Share dan pop up Swift berjalan di proyek Expo | Belum diuji | |
| Vision akurat untuk teks bahasa Indonesia | Belum diuji | |
| Ringkasan tampil dalam 3 detik | Belum diuji | |
| 90 dari 100 kalimat uji terbaca benar | Belum diuji | |
