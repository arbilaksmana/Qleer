# Fixtures — Test Set Capture

**Terakhir diperbarui:** 30 September 2026

Fixture dipakai untuk menguji OCR (S3), metadata tautan (S4), dan ekstraksi AI (S6), serta sebagai bahan uji regresi prompt. Aturan ekstraksi: `docs/knowledge/ai-behavior.md` §5. Target: 20 fixture.

**Privasi:** jangan mencatat kontak pribadi atau data pihak ketiga pada poster/chat. Simpan file gambar aslinya di luar repositori (atau di folder yang di-ignore git).

**Ground truth** ditetapkan founder. Evaluasi S6 baru dianggap layak setelah 20 fixture terkumpul.

Dua fixture awal (dari screenshot founder, diambil 30 September 2026):

**F1: Instagram, bagikan tautan (Company Visit IDX 2026)**

- Sumber: URL postingan Instagram; poster memuat pelaksanaan dan batas pendaftaran.
- Isi poster: pelaksanaan 30 September 2026, 10.00–12.00 WIB, Gedung BEI Jakarta Selatan; batas pendaftaran 20 September 2026.
- Usulan hasil AI: `event`; `start_at` 30 Sep 2026 10:00 WIB; `end_at` 12:00; `deadline` 20 Sep 2026 → **sudah lewat saat capture**; tidak ada reminder; preview menampilkan peringatan.
- Menguji: dua tanggal berbeda dalam satu poster (pelaksanaan vs batas pendaftaran), zona waktu eksplisit, deadline yang sudah lewat, teks di dalam gambar (bukan di caption), URL sebagai input.

**F2: Gambar poster (Give & Connect, volunteer)**

- Sumber: gambar poster (tanpa caption).
- Isi poster: Sabtu, 3 Oktober 2026, 09.30 WIB sampai selesai; LKSA di Bandung; ajakan volunteer dengan tautan pendaftaran singkat.
- Usulan hasil AI: `event`; `start_at` 3 Okt 2026 09:30 WIB; `end_at` kosong; `location` Bandung; `needs_decision` = true; tanpa `deadline`.
- Menguji: hari + tanggal, "s/d selesai" tanpa jam akhir, tidak ada batas pendaftaran, ajakan yang butuh keputusan user.

**Fixture tambahan yang perlu dikumpulkan:** teks WhatsApp dengan tanggal relatif ("Jumat"), WhatsApp gambar+caption, screenshot LMS/email, teks bahasa Inggris, informasi tanpa tanggal, kasus yang mudah salah tipe (Reference vs Task), tanggal ambigu (format d/m vs m/d).

## Template fixture baru

```
**Fn: <sumber>, <cara capture> (<judul singkat>)**

- Sumber: ...
- Isi: ...
- Usulan hasil AI: `type`; `start_at`; `end_at`; `deadline`; `needs_decision`; peringatan
- Menguji: ...
```

## Status koleksi

| # | Kasus | Status |
|---|---|---|
| F1 | Instagram URL, dua tanggal, deadline lewat | Ada |
| F2 | Poster volunteer, "s/d selesai" | Ada |
| F3 | WhatsApp teks, tanggal relatif ("Jumat") | Belum |
| F4 | WhatsApp gambar + caption | Belum |
| F5 | Screenshot LMS / email | Belum |
| F6 | Teks bahasa Inggris | Belum |
| F7 | Informasi tanpa tanggal | Belum |
| F8 | Mudah salah tipe (Reference vs Task) | Belum |
| F9 | Tanggal ambigu (d/m vs m/d) | Belum |
| F10–F20 | Tambahkan dari capture nyata | Belum |
