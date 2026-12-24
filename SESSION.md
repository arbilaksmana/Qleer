# SESSION.md: Posisi Terakhir

**Diperbarui:** 24 Desember 2026

> Timpa file ini di akhir setiap sesi kerja. Maksimal satu layar. Isinya hanya posisi dan langkah berikutnya, bukan spesifikasi.

## Fase

Sebelum membangun. Belum ada kode, dan belum ada uji di iPhone.

## Terakhir dikerjakan

- PRD Qleer versi 6 masuk ke repo (MD dan PDF) dan menjadi sumber kebenaran.
- Dokumen lama di `docs/` dan folder `app/` yang kosong dihapus karena bertentangan dengan PRD atau tidak terpakai. Isinya masih ada di riwayat git, commit `8824286`.
- `AGENTS.md` dan `README.md` disesuaikan dengan PRD, dan `DESIGN.md` ditambahkan.
- TB-01, TB-02, TB-03, TB-04, dan TB-08 disetujui Agung dan dicatat di `DESIGN.md`. Kelimanya **belum boleh dibangun** sampai Abenk setuju.
- `PRD Qleer.md` dinaikkan ke versi 7 sebagai draf dengan kelima keputusan itu, termasuk FR-18 dan FR-19. `PRD Qleer.pdf` masih versi 6.

## Sedang berjalan / terhambat

Beberapa FR belum bisa dibangun penuh karena keputusannya belum ada. Daftarnya di `DESIGN.md` bagian 11.

## Langkah berikutnya

1. Minta Abenk meninjau PRD versi 7. Setelah setuju: ubah status PRD, buat ulang PDF dan diagramnya, lalu hapus tanda “belum boleh dibangun” di `DESIGN.md`.
2. Jalankan uji Pintasan untuk memilih Share atau double tap (TB-05).
3. Uji asumsi di PRD bagian 14 pada iPhone sebelum membangun fitur. Yang pertama: pengingat muncul tanpa membuka Qleer. Uji juga mengetik judul dari pop up double tap.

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
