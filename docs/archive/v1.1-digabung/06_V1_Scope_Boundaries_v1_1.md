# V1 Scope Boundaries v1.1 - Todolist App

**Versi:** 1.1 · **Tanggal:** 30 September 2026

## 1. Purpose

Mendefinisikan batas fitur V1 berdasarkan `09_Founder_Lock_v1.1`, `03_Product_Decision_Log_v1.1`, dan `10_Validation_Plan_v1.1`. Dokumen ini memegang **daftar Must Have kanonik**. Dokumen lain tidak boleh membuat daftar sendiri.

**Tujuan V1:** membuktikan bahwa alur berikut memberi nilai.

```
Capture → AI memahami → User review → Konteks tersimpan → User menemukan dan menindaklanjuti kembali
```

## 2. Hipotesis dan Bukti yang Dibutuhkan

| Nilai | Pertanyaan | Diuji lewat |
|---|---|---|
| Capture value | Apakah user lebih mudah memasukkan informasi dibanding Notes/WhatsApp? | Experiment 1 |
| Context value | Apakah user lebih mudah memahami kembali asal dan alasan sebuah item? | Experiment 1 (return behavior, wawancara) |
| Attention value | Apakah "Apa yang perlu saya perhatikan?" lebih membantu dibanding daftar biasa? | Experiment 2 |

## 3. Fase

| Fase | Isi |
|---|---|
| Spike 0 | Verifikasi kelayakan teknis (`10_Validation_Plan` §3) |
| Prototype-1 | Loop capture; dipakai Experiment 1 |
| V1 | Prototype-1 + fitur bertanda "V1" di bawah, hanya jika gate validasi lolos |

## 4. Must Have V1 (Kanonik)

| # | Fitur | V1 | Prototype-1 | Catatan |
|---|---|---|---|---|
| 1 | Share Extension (URL, teks, gambar) | Ya | Ya | Ekstensi hanya menyimpan capture mentah |
| 2 | Import screenshot / foto | Ya | Ya | |
| 3 | Teks langsung di dalam app | Ya | Ya | |
| 4 | OCR di perangkat (Apple Vision) | Ya | Ya | Verifikasi bahasa Indonesia (S3) |
| 5 | Pengambilan metadata tautan (judul, caption, gambar) | Ya | Ya | Bergantung hasil S4; fallback: user membagikan screenshot |
| 6 | Klasifikasi dan ekstraksi AI (output terstruktur) | Ya | Ya | Termasuk peringatan deadline sudah lewat |
| 7 | Capture state model (`processing → ready_for_review → active`) dan layar review/edit | Ya | Ya | Founder Lock §8 |
| 8 | Item model 4 tipe + edit, koreksi tipe, hapus | Ya | Ya | Founder Lock §9 |
| 9 | Task `TODO` / `DONE` | Ya | Ya | User menentukan selesai |
| 10 | Lampiran: lihat dan hapus | Ya | Ya | |
| 11 | Deadline reminder (notifikasi lokal) | Ya | Ya | Founder Lock §10.3 |
| 12 | Daftar item dan Search minimal | Ya | Ya | Di Prototype-1 banner "N item menunggu review" ada di daftar |
| 13 | Archive (visibility) | Ya | Ya | |
| 14 | Kontrol privasi (persetujuan, hapus data) dan onboarding minimum | Ya | Ya | Aktifkan Share Extension, izin notifikasi, catatan privasi |
| 15 | Attention View | Ya | **Tidak** | Diuji dulu sebagai mockup (Experiment 2) |
| 16 | Project manual | Ya | **Tidak** | Tanpa saran AI |
| 17 | Sinkronisasi CloudKit | Ya | **Bersyarat** | Lihat aturan fallback (Decision 24) |
| 18 | Proxy AI (backend) | **Wajib sebelum rilis publik** | Tidak | Decision 25 |

## 5. Eksperimental (hanya jika hasil validasi mendukung)

- **Commitment** (jadwal tetap): hanya mockup di Experiment 3.
- **App Intent / Shortcut / Back Tap:** eksplorasi capture yang lebih cepat.

## 6. Ditunda (DEFERRED) dari V1

- Effort Size
- Deteksi update dari capture baru dan deteksi duplikat
- Saran AI untuk menautkan item ke Project
- Subtask
- "Recent changes" di Attention
- Android
- Voice capture

## 7. Dihapus dari V1

- Area
- Sign in with Apple / Google dan akun anonim (digantikan identitas iCloud)

## 8. Di Luar Scope

| Kategori | Yang tidak termasuk |
|---|---|
| Perencanaan | Daily planner, time blocking, calendar replacement, penjadwalan otomatis |
| Perilaku AI agen | Perencanaan otonom, rekomendasi task, keputusan prioritas, coach produktivitas |
| Kompleksitas task | Subtask otomatis, dependency, perencanaan proyek lanjutan |
| Kolaborasi | Workspace tim, berbagi, peran |
| Pengetahuan lanjutan | Knowledge graph, AI memory, semantic knowledge base |
| Infrastruktur AI | Model lokal penuh, pelatihan LLM sendiri |
| Gamification, habit tracker | Semua |

## 9. Batas Teknis

Lihat Founder Lock §15. Ringkasan: iOS-first, React Native + Expo (development build), OCR di perangkat, teks dikirim ke AI API, penyimpanan CloudKit (fallback lokal), tanpa akun aplikasi.

## 10. Kriteria Sukses V1

Berhasil jika:

1. User menggunakan alur capture berulang.
2. User memasukkan informasi penting ke aplikasi.
3. User membuka kembali item yang pernah disimpan, bukan hanya lewat notifikasi.
4. User merasa konteks lebih mudah ditemukan dibanding Notes/WhatsApp.
5. Hasil AI cukup dipercaya (mayoritas dikonfirmasi tanpa koreksi kritis).

Ambang numerik: `10_Validation_Plan_v1.1` §4 dan §7.

## 11. Aturan Scope

Setiap fitur baru harus menjawab salah satu:

```
Apakah ini meningkatkan capture?
Apakah ini menjaga konteks?
Apakah ini meningkatkan awareness?
```

Jika tidak, bukan prioritas V1. Fitur yang lolos harus muat dalam ± 10 jam per minggu.
