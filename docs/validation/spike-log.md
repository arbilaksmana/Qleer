# Spike Log (Spike 0)

Catatan hasil uji kelayakan teknis S1–S8. Definisi uji dan kriteria lolos: `docs/knowledge/validation-plan.md` §3.2. Time-box: ± 2 minggu (≈ 20 jam).

Isi satu baris per uji setelah selesai. Hasil yang mengubah keputusan harus dicatat juga di `docs/knowledge/decision-log.md`.

| # | Uji | Wajib | Status | Tanggal | Hasil singkat | Keputusan / dampak |
|---|---|---|---|---|---|---|
| S1 | Ekstensi menerima item dari Instagram, WhatsApp (teks, gambar, gambar+teks), Safari, Photos; catat semua tipe item | Ya | Belum | | | |
| S2 | Ekstensi hanya menyimpan capture mentah; stabil | Ya | Belum | | | |
| S3 | OCR Apple Vision pada fixture (ID/EN, poster dekoratif) | Ya | Belum | | | |
| S4 | Metadata/gambar dari URL Instagram tanpa login (atau fallback screenshot disepakati) | Salah satu jalur | Belum | | | |
| S5 | CRUD + sinkronisasi CloudKit dari React Native | Tidak (ada fallback lokal) | Belum | | | |
| S6 | Panggilan AI API pada fixture: JSON valid, akurasi, latensi, biaya | Ya | Belum | | | |
| S7 | Notifikasi lokal terjadwal saat app tertutup; jadwal ulang saat edit | Ya | Belum | | | |
| S8 | Pipeline build + TestFlight (EAS); Apple Developer Program terverifikasi | Ya | Belum | | | |

Status: `Belum` / `Berjalan` / `Lolos` / `Gagal`.

## Aturan keputusan (ringkasan)

- S1, S2, S6, S7, S8 gagal → tinjau ulang stack (mis. Swift native) atau turunkan ambisi.
- S5 gagal → penyimpanan lokal untuk Prototype-1.
- S3 dan S4 gagal → capture berbasis screenshot + teks; metadata tautan ditunda.

## Yang wajib dicatat tambahan

- **S2 / O7:** apakah ekstensi dapat menjalankan OCR + panggilan AI sendiri dalam batas memori dan waktu, atau capture hanya diproses saat app dibuka. Catat juga berapa lama setelah share app boleh berjalan di background.
- **S7:** batas notifikasi lokal tertunda per app (diperkirakan 64) dan perilaku saat melebihi; uji juga jadwal ulang saat item diedit.

## Keluaran Spike 0

- [ ] Batas waktu Prototype-1 (mengisi item OPEN O3 di `founder-lock.md`)
- [ ] Keputusan fallback penyimpanan (S5)
- [ ] Keputusan penyedia AI (O1, dari S6)
- [ ] Kebutuhan Apple Developer Program / anggaran (O2, dari S8)
- [ ] Jawaban O7: kapan pemrosesan berjalan jika app tidak dibuka (dari S2)

## Catatan temuan

(Tambahkan catatan bebas per tanggal di sini.)
