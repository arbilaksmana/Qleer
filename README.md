# Qleer

> *Think qleerly. Act intentionally.*

**AI Capture Assistant** yang membantu menangkap informasi penting, menjaga konteksnya, dan memahami apa yang perlu diperhatikan. Bukan todo list biasa, bukan kalender, bukan AI project manager.

## Masalah

Informasi pekerjaan datang dari banyak sumber (WhatsApp, Instagram, LMS, email), disimpan sementara di Notes atau chat pribadi, lalu terkubur dan kehilangan konteks. Akibatnya tugas dan peluang terlewat.

## Pengalaman yang dituju

Saat menemukan sesuatu yang penting, user bisa menyimpannya dalam beberapa detik lewat Share. AI memahami di belakang layar, user mengonfirmasi, konteks tersimpan. Saat membuka app, user melihat "Apa yang perlu saya perhatikan?", bukan daftar perintah. AI menyarankan pemahaman; manusia yang memutuskan.

## Status

Fase 0: validasi sebelum build. Posisi terakhir dan langkah berikutnya ada di [`SESSION.md`](SESSION.md). Gate dan metrik: `docs/knowledge/validation-plan.md`.

Platform: iOS-first, React Native + Expo (development build). Developer tunggal, ± 10 jam per minggu.

## Peta dokumen

| File | Fungsi |
|---|---|
| `SESSION.md` | Posisi terakhir dan langkah berikutnya (selalu diperbarui di akhir sesi) |
| `AGENTS.md` | Aturan kerja untuk AI coding agent |
| `docs/knowledge/founder-lock.md` | **Sumber kebenaran** spesifikasi, termasuk daftar Must Have (§17) |
| `docs/knowledge/decision-log.md` | Mengapa sebuah keputusan diambil; alternatif yang ditolak |
| `docs/knowledge/ai-behavior.md` | Batas dan aturan perilaku AI, skema keluaran, aturan ekstraksi |
| `docs/knowledge/validation-plan.md` | Spike, eksperimen, metrik, gate, hipotesis, risiko |
| `docs/knowledge/user-research.md` | Riset awal (bahan bukti; n=1 founder) |
| `docs/prd/prototype-1.md` | Hypothesis PRD untuk Prototype-1 |
| `docs/validation/fixtures.md` | Contoh capture + ground truth untuk menguji OCR/AI |
| `docs/validation/spike-log.md` | Hasil uji S1–S8 |
| `docs/validation/interviews/` | Catatan wawancara masalah |
| `docs/archive/` | Arsip v1.0 dan v1.1 yang sudah digabung. Bukan acuan |

Jika dokumen bertentangan: Founder Lock → Decision Log → dokumen pendukung. README hanya ringkasan.

## Struktur folder

```
qleer/
├── README.md
├── SESSION.md
├── AGENTS.md
├── docs/
│   ├── knowledge/
│   ├── prd/
│   ├── validation/
│   └── archive/
└── app/            ← kode (dibuat setelah Spike 0)
```
