# Validation Plan — Qleer

**Terakhir diperbarui:** 30 September 2026 (basis v1.1)

## 1. Purpose

Menjelaskan bagaimana produk divalidasi sebelum development penuh:

- membuktikan bahwa problem ada pada user selain founder,
- menguji perubahan perilaku capture,
- memverifikasi kelayakan teknis sebelum membangun,
- mengurangi risiko membangun fitur yang tidak dipakai.

**Semua angka di dokumen ini adalah hipotesis awal.** Angka diperbarui setelah ada baseline.

## 2. Hipotesis Inti dan Batasan

**Problem:** individu dengan banyak tanggung jawab paralel kehilangan pekerjaan penting karena informasi datang dari banyak sumber dan kehilangan konteks.

**Solusi:** AI Capture Assistant yang mengubah informasi mentah menjadi item terstruktur dapat mengurangi ketergantungan pada Notes/WhatsApp untuk informasi penting.

**Batasan:**

- Insight awal berasal dari pengalaman founder (n=1).
- Sampel 5–10 peserta: persentase sangat kasar. Tafsirkan sebagai jumlah orang, bukan statistik.
- Peserta wajib pengguna iPhone; hasil tidak mewakili pengguna Android.
- Peserta yang direkrut dari lingkaran dekat cenderung sopan; usahakan sebagian bukan teman dekat.

## 3. Fase 0: Spike 0 dan Share Input Audit

**Time-box:** ± 2 minggu (≈ 20 jam). Tujuan: memutuskan apa yang benar-benar bisa dibangun oleh developer tunggal pemula iOS dengan React Native + Expo, dan menentukan estimasi Prototype-1.

### 3.1 Hasil awal (30 September 2026)

Dari uji berbagi ke Notes oleh founder: Instagram → nama akun + URL postingan; WhatsApp gambar+teks → hanya gambar; WhatsApp teks saja → teks. Ini bukan bukti untuk ekstensi kita; lihat S1.

### 3.2 Checklist

| # | Uji | Lolos jika | Wajib? |
|---|---|---|---|
| S1 | Ekstensi uji di development build menerima item dari Instagram, WhatsApp (teks, gambar, gambar+teks), Safari, Photos. Catat **semua** tipe item yang diterima tiap sumber | Input yang dibutuhkan (URL/teks/gambar) diterima dari minimal Instagram, WhatsApp, Photos | Ya |
| S2 | Ekstensi hanya menyimpan capture mentah ke penyimpanan bersama; proses berat berjalan di app utama | Capture tersimpan stabil tanpa ekstensi dimatikan sistem | Ya |
| S3 | OCR Apple Vision pada fixture (bahasa Indonesia dan Inggris, poster dekoratif) | Tanggal dan jam pada fixture terbaca benar pada sebagian besar kasus | Ya |
| S4 | Ambil judul, caption, dan gambar pratinjau dari URL Instagram tanpa login | Metadata dan gambar cukup untuk OCR, **atau** fallback screenshot disepakati | Salah satu jalur harus lolos |
| S5 | CRUD dan sinkronisasi satu entitas lewat CloudKit dari React Native | Berfungsi dalam batas waktu spike | Tidak (ada fallback lokal) |
| S6 | Panggilan AI API pada fixture: output JSON terstruktur valid | JSON valid, akurasi cukup, latensi dan biaya per capture dapat diterima | Ya |
| S7 | Notifikasi lokal terjadwal saat app tertutup; jadwal ulang saat item diedit | Notifikasi muncul tepat waktu | Ya |
| S8 | Pipeline build dan TestFlight (EAS) berjalan; Apple Developer Program terverifikasi | Build dapat dipasang di iPhone peserta | Ya |

**Aturan keputusan:**

- S1, S2, S6, S7, S8 gagal → tinjau ulang stack (mis. Swift native) atau turunkan ambisi sebelum lanjut.
- S5 gagal → fallback penyimpanan lokal (Decision 24).
- S3 dan S4 gagal → capture berbasis screenshot + teks; metadata tautan ditunda; catat sebagai risiko akurasi.

**Keluaran:** batas waktu Prototype-1 (mengisi item OPEN O3) dan keputusan fallback.

### 3.3 Fixture (Test Set)

Fixture adalah contoh capture nyata dengan ground truth yang ditetapkan founder. Target: 20 fixture sebelum evaluasi S6 dianggap layak. Daftar dan isinya ada di `docs/validation/fixtures.md`. Hasil spike dicatat di `docs/validation/spike-log.md`.

## 4. Fase 0b: Wawancara Masalah

**Mulai sekarang; tidak menunggu prototipe.**

- **Jumlah:** 5–8 orang.
- **Screening (perilaku):** menerima pekerjaan dari ≥ 3 sumber; memakai Notes/chat pribadi sebagai penampung; pernah kehilangan informasi/deadline dalam 30 hari terakhir.
- **Komposisi:** mahasiswa aktif proyek/organisasi, freelancer, founder mahasiswa, early professional; sebagian bukan teman dekat.
- **Fokus pertanyaan:** kejadian nyata terakhir (bukan opini umum), tempat informasi disimpan, apa yang terjadi ketika lupa, cara mencari kembali.
- **Gate G1:** ≥ 60% dari yang diwawancarai menceritakan kejadian nyata dalam 30 hari terakhir dengan detail spesifik.

## 5. Experiment 1: Capture Replacement Test

### 5.1 Objective

Menguji apakah user bersedia mengganti sebagian kebiasaan capture Notes/WhatsApp dengan prototipe, dan apakah item tersimpan berguna saat dibuka kembali.

### 5.2 Desain

| Aspek | Nilai |
|---|---|
| Peserta | 5–10 orang (target rekrut 8; minimum 5 selesai) yang lolos screening §4 dan memakai iPhone |
| Kanal | Prototype-1 (iOS) via TestFlight |
| Durasi | 14 hari |
| Cakupan prototipe | Kolom "Prototype-1" di `founder-lock.md` §17.2 |
| Onboarding | 15 menit: aktifkan Share Extension, izin notifikasi, persetujuan privasi |
| Check-in | 3 pertanyaan singkat setiap minggu; wawancara 15 menit di akhir |

### 5.3 Metrik

| Metrik | Definisi | Sumber |
|---|---|---|
| Aktif hari ke-10 | Peserta dengan ≥ 1 capture pada hari 8–10 | Log |
| Capture rate | Median capture per peserta per hari | Log |
| Capture penting | Capture yang menghasilkan item ber-`deadline`/`start_at` atau bertipe Task | Log |
| Migrasi kebiasaan | Perbandingan informasi penting yang disimpan di app vs Notes/WhatsApp | Check-in mingguan |
| Return | Peserta yang membuka ≥ 1 item ≥ 24 jam setelah dibuat, bukan dari notifikasi | Log |
| Search | Jumlah pencarian per peserta | Log |
| Konfirmasi tanpa koreksi kritis | Persentase preview yang dikonfirmasi tanpa mengubah tipe/`deadline`/`start_at` (`ai_snapshot` vs hasil akhir) | Log (metadata saja) |
| Pending age | Waktu median `ready_for_review → active`; persentase dikonfirmasi ≤ 24 jam | Log |
| Reminder | Persentase pengingat yang dibuka; persepsi kegunaan | Log + check-in |
| Trust | Skala 1–5 "saya percaya hasil AI" + alasan | Wawancara akhir |

**Privasi log:** hanya metadata (jumlah, waktu, perubahan tipe/tanggal). Isi item tidak dikumpulkan kecuali peserta secara eksplisit mengizinkan.

### 5.4 Ambang (hipotesis)

| Hasil | Tafsir |
|---|---|
| ≥ 60% peserta aktif di hari ke-10 (n=5 → ≥ 3; n=10 → ≥ 6) **dan** sebagian besar peserta membuka kembali ≥ 1 item | **Lanjut** |
| 30–60% aktif | **Iterasi** satu siklus (7 hari) dengan satu variabel yang diubah |
| < 30% aktif, atau mayoritas kembali ke Notes/WhatsApp untuk item penting | **Berhenti atau ubah arah** |

**Variabel yang dapat diuji di siklus iterasi:** hasil AI langsung aktif dengan undo (H03, Flow B) untuk sebagian peserta, atau perubahan kanal capture.

### 5.5 Fallback

Jika Prototype-1 melewati batas waktu (O3), jalankan versi **Wizard-of-Oz**: peserta mengirim capture lewat kanal chat, founder mensimulasikan AI dan membalas dengan item terstruktur. Tandai hasilnya sebagai penguji nilai alur kerja, **bukan** friction Share Extension native.

## 6. Experiment 2: Attention Concept Test

**Tujuan:** menguji apakah bentuk Attention membantu user memahami kondisi pekerjaan lebih cepat dibanding daftar biasa.

**Varian (mockup, diisi dengan 10–15 item nyata atau standar):**

| Varian | Isi |
|---|---|
| A. Risk Attention | Deadline dekat, overdue, tidak diperbarui |
| B. Context Attention | A + item perlu keputusan + konteks singkat sumber |
| C. Action Recommendation | Item yang disarankan dikerjakan sekarang (**hanya probe desain**, bukan rencana build; bertentangan dengan Decision 09) |
| D. Baseline | Daftar biasa berurut tanggal |

**Metode:** 5 peserta; tiap peserta melihat semua varian dalam urutan diacak; tugas: "Apa yang perlu kamu perhatikan minggu ini?" Ukur waktu menjawab, kesesuaian dengan jawaban yang benar, dan preferensi.

**Keberhasilan (hipotesis):** varian A/B lebih cepat atau lebih jelas daripada D menurut ≥ 60% peserta. Jika varian C menang jelas, tinjau ulang Decision 09 secara sadar (bukan diam-diam).

## 7. Experiment 3: Commitment Value Test

**Tujuan:** menguji apakah jadwal tetap menambah nilai pada Attention.

**Metode:** mockup Attention dengan dan tanpa baris jadwal tetap (mis. "Selasa: kuliah 08.00–10.00, 13.00–15.00"), ditampilkan apa adanya tanpa tafsiran ("penuh", "fleksibel"). Tanya: apakah informasi ini mengubah apa yang akan kamu lihat/kerjakan?

**Keberhasilan (hipotesis):** ≥ 60% peserta menyatakan informasi ini mengubah perhatian mereka **dan** menyebut contoh konkret. Jika tidak, Commitment tetap DEFERRED.

## 8. Decision Rule: Sebelum PRD V1 Penuh

**Hypothesis PRD** (untuk Prototype-1) boleh ditulis sekarang. **PRD V1 penuh** dibuat hanya jika seluruh gate terpenuhi:

| Gate | Kondisi |
|---|---|
| G1 Problem | ≥ 60% pewawancara menceritakan kejadian nyata 30 hari terakhir (§4) |
| G2 Capture berulang | ≥ 60% peserta aktif di hari ke-10 (§5.4) |
| G3 Konteks | ≥ 60% peserta membuka kembali ≥ 1 item (bukan dari notifikasi) dan menyatakan konteks lebih mudah ditemukan dibanding Notes/WhatsApp |
| G4 Kepercayaan AI | ≥ 60% preview dikonfirmasi tanpa koreksi kritis; mayoritas item dikonfirmasi ≤ 24 jam (indikator inbox tidak menumpuk) |

Jika ada gate yang tidak terpenuhi: revisi hipotesis sebelum development besar. Jika G2 di bawah 30%: berhenti atau ubah arah (Founder Lock §19).

## 9. Etika dan Persetujuan

- Persetujuan tertulis singkat sebelum mulai (Founder Lock §16).
- Peserta boleh berhenti dan meminta data dihapus kapan saja.
- Screenshot berisi data pihak ketiga; peserta diberi tahu dan disarankan memotong bagian yang tidak perlu.
- Data mentah item tidak dilihat founder kecuali diizinkan.

## 10. Hipotesis (H01–H08)

Nomor H dipakai sebagai rujukan di Decision Log dan Founder Lock.

| # | Pertanyaan | Asumsi saat ini | Diuji lewat |
|---|---|---|---|
| H01 | Apakah user mau memakai app sebagai tempat capture informasi penting dibanding Notes/WhatsApp? | User tidak butuh tempat mencatat baru; butuh cara lebih baik menangkap, menjaga konteks, dan menemukan kembali | Experiment 1 |
| H02 | Apakah user percaya AI mengubah informasi mentah menjadi struktur yang berguna? | Diterima selama hasil bisa diedit dan kesalahan mudah diperbaiki | Experiment 1 (koreksi, jenis kesalahan, penerimaan) |
| H03 | Apakah user membutuhkan review sebelum item aktif? | Review menambah kepercayaan tetapi bisa menambah friction | Experiment 1; varian Flow B (langsung aktif + undo) di siklus iterasi |
| H04 | Bentuk Attention mana yang paling membantu? | Risk dan Context Attention; Action Recommendation bukan default (melanggar batas AI) | Experiment 2 |
| H05 | Apakah jadwal tetap (Commitment) membantu memahami kondisi pekerjaan? | Mungkin berguna sebagai konteks, bukan planner | Experiment 3 |
| H06 | Apakah reminder selain deadline memberi nilai? | V1 hanya deadline; yang lain berisiko notification fatigue | Setelah V1 |
| H07 | Apakah ukuran pekerjaan (Effort) membantu user? | Ditunda; belum mendukung capture → konteks → awareness | Setelah V1 |
| H08 | Jalur capture mana yang paling natural? | Share Extension prioritas; App Intent/Shortcut/Back Tap eksplorasi | Spike S1; setelah V1 |

## 11. Risiko Produk

| Risiko | Masalah | Mitigasi |
|---|---|---|
| Menjadi Notes app baru | User hanya menyimpan, tidak kembali memakai | Ukur return behavior (§5.3) |
| AI terlalu banyak asumsi | Struktur tidak sesuai | Review user, output bisa diedit, batas AI (`ai-behavior.md` §3) |
| Capture friction | User tetap memilih Notes karena lebih cepat | Share Extension satu langkah, simpan mentah dulu |
| Scope explosion | Produk melebar jadi planner/kalender/PM/agen | Founder Lock dan Founder Rule (§20) |
| Inbox de facto | Item `ready_for_review` menumpuk | Ukur pending age (§5.3), G4 |
