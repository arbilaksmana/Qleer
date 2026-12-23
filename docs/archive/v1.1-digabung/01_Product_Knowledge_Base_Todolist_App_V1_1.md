# Product Knowledge Base - Todolist App V1.1

**Versi:** 1.1 · **Tanggal:** 30 September 2026

## Purpose

Entry point untuk memahami produk sebelum membaca dokumen detail. Ringkasan ini **tidak menduplikasi spesifikasi**; spesifikasi lengkap ada di `09_Founder_Lock_v1.1`. Jika ada perbedaan, Founder Lock yang berlaku.

## Product Overview

**Nama:** Todolist App V1 (nama kerja)

**Kategori:** AI-powered capture and context tool. Bukan todo list biasa.

**Positioning:**

> AI Capture Assistant yang membantu user menangkap informasi penting, menjaga konteks, dan memahami apa yang perlu diperhatikan.

**Produk bukan:** simple todo list, calendar replacement, AI project manager, productivity coach otomatis.

## Origin

Dimulai sebagai personal productivity tool untuk problem pribadi founder; dapat berkembang menjadi produk publik jika terbukti bernilai. Riset saat ini berasal dari pengalaman founder (n=1), sehingga validasi mendahului PRD penuh.

## Core Problem

> User kehilangan pekerjaan penting karena informasi datang dari banyak sumber, tersimpan tersebar, dan kehilangan konteks ketika ingin digunakan kembali.

```
Informasi masuk → Simpan sementara (WhatsApp/Notes/Save Post) → Terkubur → Konteks hilang → Tindakan terlewat
```

## Target User

Individu dengan banyak tanggung jawab paralel yang menerima informasi dari banyak sumber: mahasiswa aktif dengan project/freelance/organisasi, freelancer, early professional dengan side project.

Kualifikasi berbasis perilaku: menerima pekerjaan dari ≥ 3 sumber, memakai Notes/chat pribadi sebagai penampung, pernah kehilangan informasi atau deadline. Peserta uji prototipe: pengguna iPhone.

## Filosofi

**Capture first.** User tidak perlu membuat struktur sebelum memasukkan informasi. Capture tidak boleh hilang: begitu dibagikan, langsung tersimpan.

**AI membantu memahami; user memutuskan.** AI tidak menentukan prioritas, next action, jadwal, atau penyelesaian.

## Alur Inti

```
Informasi muncul
   → Capture (Share / import / teks)
   → Tersimpan seketika (mentah)
   → OCR + AI memahami di belakang layar
   → ready_for_review
   → User menerima atau mengedit
   → Item aktif, konteks tersimpan
   → Attention / Reminder
```

State: `processing → ready_for_review → active` (+ `failed`). Reminder tetap aktif untuk deadline terdeteksi walau belum dikonfirmasi (Founder Lock §8).

## Model Data

Satu entitas **Item** dengan tipe: **Task** (TODO/DONE), **Event**, **Reference**, **Information**. Peluang (lomba, undangan) adalah Information dengan `needs_decision`.

- `deadline` = batas untuk bertindak (semua tipe); `start_at`/`end_at` = waktu pelaksanaan Event.
- `visibility` ACTIVE/ARCHIVED; Archive bukan status.
- **Project** adalah container manual; tidak ada Area dan tidak ada subtask di V1.

## Attention dan Reminder

**Attention** menjawab "Apa yang perlu saya perhatikan?": deadline mendekat, event mendekat, overdue, perlu keputusan, tidak diperbarui, menunggu review. Tidak ada rekomendasi, next action, skor, atau ranking.

**Reminder V1:** hanya deadline reminder (24 jam sebelum dan 08.00 hari H), tanpa konfigurasi.

## Platform dan Arsitektur

- iOS-first, React Native + Expo (development build).
- Share Extension → simpan mentah → OCR Apple Vision di perangkat → teks ke AI API → item terstruktur.
- Penyimpanan target CloudKit (fallback lokal); tanpa akun aplikasi.
- Penyedia AI: OPEN (kandidat OpenAI API).
- Uji tertutup: panggilan AI langsung dari app dengan risiko diterima (proxy wajib sebelum rilis publik).

## Scope

Daftar Must Have kanonik: `06_V1_Scope_Boundaries_v1.1`. Prototype-1 hanya memuat loop capture; Attention diuji dulu lewat mockup; Project dan sinkronisasi menyusul.

**Ditunda:** Effort Size, Commitment, subtask, deteksi update/duplikat, saran AI ke Project, Android.

## Status Validasi

| Aktivitas | Status |
|---|---|
| Spike 0 (kelayakan teknis) | Belum dimulai |
| Wawancara masalah (5–8 orang) | Belum dimulai |
| Hypothesis PRD (Prototype-1) | Boleh ditulis setelah dokumen v1.1 disetujui |
| Experiment 1 (5–10 peserta, prototipe iOS, 14 hari) | Menunggu Prototype-1 |
| PRD V1 penuh | Menunggu gate G1–G4 |

## Success Vision

Sebelum: "Saya harus mengingat semua informasi yang masuk."

Sesudah: "Saya punya sistem yang menjaga informasi penting saya dan konteksnya."

## Peta Dokumen

| Dokumen | Fungsi |
|---|---|
| `09_Founder_Lock_v1.1` | Sumber kebenaran spesifikasi |
| `03_Product_Decision_Log_v1.1` | Alasan dan status keputusan |
| `06_V1_Scope_Boundaries_v1.1` | Daftar Must Have kanonik |
| `10_Validation_Plan_v1.1` | Spike, eksperimen, metrik, gate |
| `04_User_Workflow_Model_v1.1` | Alur pengguna |
| `05_AI_Behavior_Principles_v1.1` | Aturan perilaku AI |
| `07_Open_Questions_and_Validation_Hypothesis_v1.1` | Hipotesis, risiko, pertanyaan terbuka |
| `08_Product_North_Star_Experience_v1.1` | Pengalaman ideal |
| `02_User_Research_Insights` | Riset awal (tidak berubah) |
| `CHANGELOG.md` | Perubahan v1.0 → v1.1 |
