# Founder Lock — Qleer

**Terakhir diperbarui:** 30 September 2026 (basis v1.1; menggantikan v1.0 di `docs/archive/v1.0/`)

Dokumen ini adalah **sumber kebenaran tunggal** untuk spesifikasi produk V1. Dokumen lain merujuk ke sini dan tidak menduplikasi spesifikasi. Riwayat perubahan: git dan `decision-log.md`.

---

## 0. Cara Membaca

**Hierarki otoritas** jika dokumen bertentangan:

1. Founder Lock (termasuk daftar Must Have di §17)
2. Decision Log
3. PRD (`docs/prd/`)
4. README dan AGENTS.md
5. Dokumen pendukung

**Label status** (dipakai konsisten di semua dokumen):

| Label | Arti |
|---|---|
| FINAL | Tidak dibahas ulang tanpa data baru |
| PROVISIONAL | Berlaku untuk V1, tetapi diuji dan boleh berubah karena hasil validasi atau spike |
| OPEN | Belum diputuskan |
| DEFERRED | Sengaja ditunda ke setelah V1 |

Perubahan pada dokumen ini dilakukan lewat entri baru di Decision Log; riwayat versi lewat git.

---

## 1. Product Intent — FINAL

Produk ini dimulai sebagai **personal productivity tool** untuk menyelesaikan problem pribadi founder, dan dapat berkembang menjadi produk publik jika terbukti bernilai.

Problem yang dialami langsung oleh founder:

- informasi masuk dari banyak sumber,
- banyak tanggung jawab berjalan paralel,
- Notes dan WhatsApp dipakai sebagai penyimpanan sementara,
- sulit mengingat kembali konteks pekerjaan.

Filosofi: produk tidak menggantikan cara manusia bekerja. Produk membantu menangkap dan menjaga konteks pekerjaan **tanpa menambah beban administrasi**.

Kriteria berhenti (§19) berlaku untuk **pengembangan menjadi produk publik**. Founder tetap boleh memakai prototipe secara pribadi.

---

## 2. Sumber Daya dan Batasan — FINAL

| Item | Nilai |
|---|---|
| Developer | Founder, tunggal |
| Waktu | ± 10 jam per minggu |
| Pengalaman iOS | Pemula |
| Stack | React Native + Expo (development build / EAS, bukan Expo Go) |
| Perangkat uji | iPhone milik founder |
| Peserta validasi | 5–10 orang, memakai prototipe iOS lewat TestFlight |
| Penyedia AI | OPEN (kandidat utama: OpenAI API) |
| Apple Developer Program / anggaran | OPEN (kemungkinan diperlukan untuk TestFlight, CloudKit, dan ekstensi di perangkat; verifikasi di Spike 0) |

**Implikasi:**

- Scope harus dipangkas per fase (§18); tidak semua Must Have V1 dibangun di prototipe pertama.
- Komponen berisiko teknis harus lolos **Spike 0** sebelum dibangun (§15, `validation-plan.md`).
- Setiap fitur baru menambah jam kerja dan wajib lolos Founder Rule (§20).

---

## 3. Target User — FINAL

Individu dengan banyak tanggung jawab paralel yang menerima informasi pekerjaan dari berbagai sumber. Contoh: mahasiswa aktif dengan project/freelance/organisasi, freelancer, early professional dengan side project.

**Kualifikasi (berbasis perilaku, bukan demografi):**

- menerima pekerjaan dari minimal tiga sumber berbeda,
- memakai Notes atau chat pribadi sebagai penampung informasi,
- pernah kehilangan informasi atau deadline (idealnya dalam 30 hari terakhir),
- mengelola beberapa konteks pekerjaan sekaligus,
- **memakai iPhone** (syarat untuk peserta uji prototipe).

---

## 4. Core Problem — FINAL

> User kehilangan pekerjaan penting karena informasi datang dari banyak sumber, tersimpan tersebar, dan kehilangan konteks ketika ingin dikerjakan kembali.

**Hero problem:** user lupa atau kehilangan informasi penting karena informasi tersebar.

**Masalah sekunder:** bingung ketika banyak deadline bersamaan; sulit menemukan konteks pekerjaan; tidak tahu kondisi pekerjaan secara keseluruhan.

**Bukan masalah yang diselesaikan:** manajemen waktu, planning harian, optimasi kalender, peningkatan produktivitas secara langsung.

---

## 5. Positioning — FINAL

**Nama:** Qleer. **Tagline:** *Think qleerly. Act intentionally.* (Decision 33)

Produk adalah: **AI Capture Assistant + Context Preservation Layer + Attention Awareness.**

Produk bukan: todo app biasa, AI project manager, calendar replacement, productivity coach.

---

## 6. Hero Feature dan Capture

### 6.1 Alur hero — FINAL

```
Capture → AI memahami → User review → Item aktif → Konteks tersimpan
```

### 6.2 Sumber capture V1 — FINAL (prioritas)

1. Share Extension (URL, teks, gambar)
2. Import screenshot / foto
3. Teks langsung di dalam app

Eksplorasi setelah V1: App Intent, Shortcut, Back Tap, Siri, voice.

### 6.3 Temuan awal Share Input Audit — 30 September 2026

Diuji oleh founder dengan berbagi ke **Notes** di iPhone:

| Sumber | Yang tersimpan di Notes | Implikasi |
|---|---|---|
| Instagram (bagikan postingan) | Nama akun sebagai judul + URL postingan dengan pratinjau tautan | Ekstensi kemungkinan menerima **URL**, bukan isi postingan. Caption dan gambar poster harus diambil dari URL, atau user membagikan screenshot |
| WhatsApp gambar + teks | Hanya gambar | Caption bisa hilang; andalkan OCR gambar dan catatan opsional |
| WhatsApp teks saja | Teks | Langsung dapat diproses |
| Foto / gambar | Gambar | OCR |

**Catatan:** ini perilaku ekstensi Notes. Ekstensi milik kita bisa menerima jenis item berbeda, jadi hasilnya harus diverifikasi ulang dengan ekstensi uji yang mencatat semua tipe item yang diterima (Spike S1).

---

## 7. Filosofi dan Batas AI — FINAL

AI adalah **assistant yang memahami informasi**, bukan manager yang mengatur hidup user.

**AI boleh:** mengambil informasi, mengklasifikasi, mengambil deadline/tanggal, membuat struktur item, membuat ringkasan, menandai ketidakpastian.

**AI tidak boleh:**

- menentukan prioritas,
- membuat workflow atau next action,
- menyuruh user mengerjakan sesuatu,
- membuat breakdown task otomatis,
- mengatur jadwal user,
- menentukan task selesai,
- membuat Project,
- mengubah item yang sudah ada tanpa persetujuan (di V1 tidak ada fitur yang melakukannya; lihat §13).

Detail perilaku: `ai-behavior.md`.

---

## 8. Capture State Model — PROVISIONAL

Menggantikan model "preview lalu konfirmasi sebelum tersimpan" di v1.0.

### 8.1 Prinsip

**Capture tidak boleh hilang.** Begitu user membagikan sesuatu, item mentah tersimpan seketika di perangkat. AI bekerja di belakang layar. User mengonfirmasi hasil AI saat membuka app.

### 8.2 State

```
processing ──► ready_for_review ──► active
     │
     └──► failed (bisa diulang)
```

| State | Arti |
|---|---|
| `processing` | Capture tersimpan; OCR/AI sedang berjalan atau menunggu koneksi |
| `ready_for_review` | Hasil AI siap; menunggu user melihat dan menerima/mengedit |
| `active` | User sudah mengonfirmasi; item masuk perilaku normal |
| `failed` | AI/OCR gagal; item tetap tersimpan sebagai data mentah, dapat diulang atau diisi manual |

### 8.3 Aturan

1. Capture langsung tersimpan; tidak ada layar yang harus ditunggu user.
2. Tidak ada auto-confirm. AI tidak pernah mengaktifkan item sendiri.
3. Item `processing` dan `ready_for_review` muncul di daftar item dengan penanda, bukan di layar antrean terpisah. Attention hanya menampilkan satu baris hitungan (§10).
4. **Reminder tetap aktif** untuk deadline yang terdeteksi walau item belum dikonfirmasi. Notifikasinya berlabel "(belum dikonfirmasi)".
5. Offline: capture mentah tersimpan; pemrosesan berjalan saat online.
6. User dapat menerima, mengedit (tipe, judul, tanggal), atau membuang hasil AI.

### 8.4 Yang diuji

Hipotesis H03 (`validation-plan.md` §10): apakah model ini menambah kepercayaan tanpa berubah menjadi inbox de facto. Metrik: waktu sampai dikonfirmasi, persentase dikonfirmasi ≤ 24 jam, jumlah item menumpuk.

---

## 9. Data Model — FINAL (struktur), PROVISIONAL (detail field)

### 9.1 Item

Semua hasil capture memakai satu entitas `Item`.

**Tipe:** `task`, `event`, `reference`, `information`

**Field umum (semua tipe):**

| Field | Keterangan |
|---|---|
| `id`, `type`, `title`, `description` | Dasar |
| `source_kind` | `instagram`, `whatsapp`, `web`, `photos`, `manual`, `other` (upaya terbaik; tidak selalu terdeteksi) |
| `source_url` | Opsional |
| `attachments` | Gambar asli, teks OCR, metadata tautan (judul, caption, gambar pratinjau) |
| `notes` | Catatan user |
| `history` | Log perubahan |
| `visibility` | `ACTIVE` / `ARCHIVED` |
| `capture_state` | Lihat §8 |
| `needs_decision` | Boolean |
| `deadline` | Opsional, semua tipe. Tanggal atau tanggal+jam, dengan penanda `has_time` dan zona waktu |
| `ai_snapshot` | Keluaran AI awal; dipakai untuk mengukur tingkat koreksi (§5.3 di `validation-plan.md`) |
| `project_id` | Opsional |
| `created_at`, `updated_at` | Dasar |

**Field khusus tipe:**

| Tipe | Field tambahan |
|---|---|
| Task | `task_status` (`TODO` / `DONE`), `completed_at` |
| Event | `start_at`, `end_at` (opsional), `location` (opsional) |
| Reference | tidak ada |
| Information | tidak ada |

### 9.2 Semantik `deadline`

`deadline` adalah **batas waktu untuk bertindak**: tenggat Task, batas pendaftaran, atau batas keputusan. Waktu berlangsungnya Event disimpan di `start_at`/`end_at`, bukan di `deadline`.

Contoh: poster acara dengan batas pendaftaran 20 September dan pelaksanaan 30 September → `deadline` = 20 September; `start_at` = 30 September.

### 9.3 Tanggal dan zona waktu

- Tanggal relatif ("Jumat", "besok") dihitung dari waktu capture dan zona waktu perangkat.
- Zona waktu yang tertulis di sumber (WIB/WITA/WIT) diutamakan dan disimpan.
- Deadline tanpa jam dianggap 23.59 untuk keperluan penentuan overdue.

### 9.4 Project

Project adalah **container**, bukan tipe Item.

| Field | Keterangan |
|---|---|
| `id`, `title`, `description` | Dasar |
| `visibility` | `ACTIVE` / `ARCHIVED` |
| `completed_at` | Diisi user jika project dianggap selesai |
| `created_at`, `updated_at` | Dasar |

Aturan: dibuat manual oleh user; AI tidak membuat Project dan (di V1) tidak menyarankan penautan. Item boleh tanpa Project.

### 9.5 Konversi tipe

- Mengubah tipe tidak menghapus data; field yang tidak relevan disembunyikan, bukan dihapus.
- Information → Task: `task_status` = `TODO`, `deadline` dipertahankan, `needs_decision` menjadi `false`.
- Tidak ada konversi ke Project. User membuat Project lalu menautkan item.

### 9.6 Tidak ada di V1

`area_id` (Area dihapus), `parent_id` (subtask ditunda), `effort`.

---

## 10. Attention dan Reminder

### 10.1 Attention

**Pertanyaan yang dijawab:** "Apa yang perlu saya perhatikan?" Bukan "Apa yang harus saya kerjakan?"

Hanya item dengan `visibility = ACTIVE` dan `capture_state = active` (untuk Task: belum `DONE`). Item `processing` / `ready_for_review` tidak masuk sinyal lain; mereka hanya dihitung pada sinyal "Menunggu review" (§8.3).

| Sinyal | Kondisi | Contoh alasan yang ditampilkan |
|---|---|---|
| Deadline mendekat | `deadline` dalam ≤ 7 hari | "Deadline 3 hari lagi" |
| Event mendekat | `start_at` dalam ≤ 7 hari | "Acara Sabtu, 3 Oktober" |
| Overdue | Task `TODO` dengan `deadline` lewat | "Lewat 2 hari" |
| Perlu keputusan | `needs_decision` = true dan tanggal terkait belum lewat | "Pendaftaran ditutup 5 hari lagi" |
| Tidak diperbarui | Task `TODO` tanpa perubahan data ≥ 14 hari | "Belum ada perubahan 14 hari" |
| Menunggu review | Ada item `ready_for_review` | "3 item menunggu review" |

**Aturan tampilan:**

- "Perubahan data" = edit field, catatan, lampiran, atau status. **Membuka item bukan aktivitas.**
- Event dan Information yang semua tanggal terkaitnya sudah lewat tidak tampil di Attention. Ini aturan tampilan: item tidak berubah dan tetap bisa dicari.
- Urutan berdasarkan tanggal terdekat. Tidak ada skor, ranking, atau prioritas.
- Setiap baris menampilkan alasan.

**Attention tidak menampilkan:** rekomendasi tindakan, next action, "kerjakan ini sekarang", perubahan informasi (dihapus dari V1 karena belum terdefinisi).

Status: struktur FINAL; ambang 7 dan 14 hari PROVISIONAL.

### 10.2 `needs_decision`

- Diisi AI untuk ajakan/peluang yang belum menjadi komitmen (lomba, undangan, tawaran).
- Hilang ketika user: mengubah tipe menjadi Task, meng-archive, atau menandai "sudah diputuskan".
- Tidak tampil lagi di Attention setelah tanggal terkait lewat.

### 10.3 Reminder — PROVISIONAL

| Aspek | Aturan |
|---|---|
| Pemicu | `deadline` (semua tipe) dan `start_at` (Event) |
| Waktu | 24 jam sebelum, dan pukul 08.00 pada hari H |
| Tanpa jam | Pengingat pukul 08.00 pada H-1 dan H |
| Zona waktu | Mengikuti perangkat; zona eksplisit dari sumber diutamakan |
| Item belum dikonfirmasi | Tetap terjadwal, berlabel "(belum dikonfirmasi)" |
| Deadline sudah lewat saat capture | Tidak ada pengingat; preview menampilkan peringatan |
| Waktu pengingat sudah lewat, deadline belum | Pengingat yang waktunya sudah lewat saat penjadwalan dilewati; yang masih di depan tetap dijadwalkan (mis. deadline 10 jam lagi: pengingat 24 jam sebelum dilewati) |
| Konfigurasi user | Tidak ada di V1 |
| Tidak ada | Notifikasi inactivity, notifikasi AI, notifikasi rekomendasi |

---

## 11. Archive — FINAL

Archive adalah **visibility**, bukan status.

- `task_status` menjawab: "Apakah selesai?"
- `visibility` menjawab: "Apakah masih relevan?"

Item `ARCHIVED`: keluar dari Attention, tetap bisa dicari, history tetap tersedia. Berlaku untuk semua tipe dan Project. Hanya user yang meng-archive.

---

## 12. Search Minimal — FINAL

Pencarian kata kunci sederhana pada: judul, deskripsi, catatan, teks OCR, dan metadata tautan. Item `ARCHIVED` ikut dicari.

Tidak termasuk: semantic search, knowledge graph.

---

## 13. Perubahan pada Item Lama

- **Prinsip (FINAL):** perubahan apa pun yang diinisiasi AI pada item yang sudah ada membutuhkan persetujuan user.
- **V1 (FINAL):** hanya create dan edit manual. AI tidak mendeteksi bahwa capture baru adalah update dari item lama.
- **DEFERRED:** deteksi update ("kelas pindah Jumat") dan deteksi duplikat (pengumuman yang sama dari beberapa grup). Risiko diterima; user menangani manual.

---

## 14. Ditunda atau Dihapus dari V1

| Item | Status | Catatan |
|---|---|---|
| Commitment (jadwal tetap) | DEFERRED | Hanya diuji sebagai mockup (Experiment 3) |
| Effort Size | DEFERRED | Belum terbukti mendukung capture → konteks → awareness |
| Subtask (`parent_id`) | DEFERRED | AI breakdown juga dilarang |
| Area | Dihapus dari V1 | Tidak didefinisikan; tidak ada `area_id` |
| Saran AI untuk menautkan ke Project | DEFERRED | Project manual tetap masuk V1 |
| Deteksi update dan duplikat | DEFERRED | §13 |
| Sign in with Apple / Google, akun anonim | Dihapus | Digantikan identitas iCloud (§15) |
| "Recent changes" di Attention | DEFERRED | Belum terdefinisi |
| Android | DEFERRED | |

---

## 15. Platform dan Arsitektur

### 15.1 Alur teknis — PROVISIONAL

```
Share / Import
   → simpan capture mentah (lokal)
   → [di perangkat] OCR (Apple Vision) + ambil metadata tautan
   → [cloud] AI API: teks masuk → JSON terstruktur keluar
   → ready_for_review
```

Hanya **teks** (hasil OCR, judul/caption tautan, catatan) yang dikirim ke penyedia AI. Gambar asli tidak dikirim di V1.

### 15.2 Pilihan dan risiko

| Komponen | Pilihan | Status | Risiko utama | Gate |
|---|---|---|---|---|
| Platform | iOS-first | FINAL | Peserta dan pengguna harus memakai iPhone | — |
| Framework | React Native + Expo (development build) | PROVISIONAL | Expo Go tidak menjalankan modul native kustom; founder pemula iOS | S1, S8 |
| Share Extension | Ekstensi iOS; hanya menyimpan capture mentah, proses berat di app utama | PROVISIONAL | Ekstensi dibatasi memori dan waktu; dukungan Expo perlu config plugin/pustaka pihak ketiga (verifikasi) | S1, S2 |
| OCR | Apple Vision di perangkat | PROVISIONAL | Dukungan bahasa Indonesia dan kualitas pada poster berfont dekoratif (verifikasi) | S3 |
| Metadata tautan | Ambil judul/caption/gambar dari URL | PROVISIONAL | Instagram dapat membatasi akses tanpa login | S4 |
| AI | API penyedia; input teks, output JSON | OPEN (kandidat OpenAI) | Akurasi ID/EN, biaya, latensi | S6 |
| Penyimpanan | CloudKit (iCloud pribadi user) | PROVISIONAL | Tidak ada dukungan Expo siap pakai; kemungkinan butuh modul native (Swift); user harus login iCloud | S5 |
| Akun | Tanpa akun aplikasi; identitas iCloud | PROVISIONAL | Mengikuti CloudKit | S5 |
| Notifikasi | Notifikasi lokal terjadwal | PROVISIONAL | Penjadwalan ulang saat item diedit | S7 |
| Distribusi | TestFlight | PROVISIONAL | Perlu Apple Developer Program berbayar (verifikasi) | S8 |

**Fallback penyimpanan (aturan keputusan):** jika S5 (CloudKit dari React Native) melebihi batas waktu spike, Prototype-1 memakai **penyimpanan lokal di perangkat** dengan lapisan penyimpanan yang bisa diganti. Sinkronisasi ditunda ke V1. Peserta uji satu perangkat tidak membutuhkan sinkronisasi.

### 15.3 Panggilan AI langsung dari app (tanpa proxy) — PROVISIONAL, RISIKO DITERIMA

Kunci API akan tertanam di aplikasi dan dapat diekstrak (variabel `EXPO_PUBLIC_*` dimasukkan ke bundle). Diterima **hanya** untuk uji tertutup dengan syarat:

- kunci khusus proyek dengan batas biaya bulanan yang keras,
- distribusi hanya lewat TestFlight ke peserta yang dikenal,
- kunci dicabut/diganti setelah validasi,
- kunci tidak masuk repositori,
- **gerbang keras:** proxy backend wajib ada sebelum rilis publik (App Store).

---

## 16. Privasi Minimum — FINAL

Untuk uji tertutup:

1. Peserta memberi persetujuan tertulis singkat: apa yang disimpan, apa yang dikirim ke penyedia AI (teks, bukan gambar), dan bagaimana menghapus.
2. Screenshot dapat berisi data pihak ketiga (nama, percakapan). User diberi tahu dan disarankan memotong bagian tidak perlu.
3. User dapat menghapus lampiran, item, dan seluruh data.
4. Log eksperimen hanya mencatat **metadata** (jumlah, waktu, perubahan tipe/tanggal), bukan isi item, kecuali peserta secara eksplisit mengizinkan.
5. Retensi di penyedia AI mengikuti kebijakan API penyedia; jangan berasumsi, verifikasi kebijakan terbaru saat memilih penyedia.

Sebelum rilis publik: kajian UU Pelindungan Data Pribadi (UU No. 27 Tahun 2022) dengan ahli hukum, kebijakan privasi, dan pemeriksaan ketentuan App Store (mis. penghapusan akun bila ada akun).

---

## 17. Scope V1 — FINAL

Bagian ini memegang **daftar Must Have kanonik**. Dokumen lain tidak boleh membuat daftar sendiri.

### 17.1 Tujuan V1

Membuktikan bahwa alur berikut memberi nilai:

```
Capture → AI memahami → User review → Konteks tersimpan → User menemukan dan menindaklanjuti kembali
```

| Nilai | Pertanyaan | Diuji lewat |
|---|---|---|
| Capture value | Apakah user lebih mudah memasukkan informasi dibanding Notes/WhatsApp? | Experiment 1 |
| Context value | Apakah user lebih mudah memahami kembali asal dan alasan sebuah item? | Experiment 1 (return, wawancara) |
| Attention value | Apakah "Apa yang perlu saya perhatikan?" lebih membantu dibanding daftar biasa? | Experiment 2 |

### 17.2 Must Have V1

| # | Fitur | V1 | Prototype-1 | Catatan |
|---|---|---|---|---|
| 1 | Share Extension (URL, teks, gambar) | Ya | Ya | Ekstensi hanya menyimpan capture mentah |
| 2 | Import screenshot / foto | Ya | Ya | |
| 3 | Teks langsung di dalam app | Ya | Ya | |
| 4 | OCR di perangkat (Apple Vision) | Ya | Ya | Verifikasi bahasa Indonesia (S3) |
| 5 | Pengambilan metadata tautan (judul, caption, gambar) | Ya | Ya | Bergantung hasil S4; fallback: user membagikan screenshot |
| 6 | Klasifikasi dan ekstraksi AI (output terstruktur) | Ya | Ya | Termasuk peringatan deadline sudah lewat |
| 7 | Capture state model dan layar review/edit | Ya | Ya | §8 |
| 8 | Item model 4 tipe + edit, koreksi tipe, hapus | Ya | Ya | §9 |
| 9 | Task `TODO` / `DONE` | Ya | Ya | User menentukan selesai |
| 10 | Lampiran: lihat dan hapus | Ya | Ya | |
| 11 | Deadline reminder (notifikasi lokal) | Ya | Ya | §10.3 |
| 12 | Daftar item dan Search minimal | Ya | Ya | Di Prototype-1 banner "N item menunggu review" ada di daftar |
| 13 | Archive (visibility) | Ya | Ya | §11 |
| 14 | Kontrol privasi dan onboarding minimum | Ya | Ya | Aktifkan Share Extension, izin notifikasi, catatan privasi (§16) |
| 15 | Attention View | Ya | **Tidak** | Diuji dulu sebagai mockup (Experiment 2) |
| 16 | Project manual | Ya | **Tidak** | Tanpa saran AI |
| 17 | Sinkronisasi CloudKit | Ya | **Bersyarat** | Aturan fallback di §15.2 |
| 18 | Proxy AI (backend) | **Wajib sebelum rilis publik** | Tidak | §15.3 |

### 17.3 Eksperimental (hanya jika hasil validasi mendukung)

- **Commitment** (jadwal tetap): hanya mockup di Experiment 3.
- **App Intent / Shortcut / Back Tap:** eksplorasi capture yang lebih cepat.

### 17.4 Di luar scope

| Kategori | Yang tidak termasuk |
|---|---|
| Perencanaan | Daily planner, time blocking, calendar replacement, penjadwalan otomatis |
| Perilaku AI agen | Perencanaan otonom, rekomendasi task, keputusan prioritas, coach produktivitas |
| Kompleksitas task | Subtask otomatis, dependency, perencanaan proyek lanjutan |
| Kolaborasi | Workspace tim, berbagi, peran |
| Pengetahuan lanjutan | Knowledge graph, AI memory, semantic knowledge base |
| Infrastruktur AI | Model lokal penuh, pelatihan LLM sendiri |
| Lainnya | Gamification, habit tracker, voice capture |

Yang ditunda atau dihapus dari V1: lihat §14.

### 17.5 Kriteria sukses V1

1. User menggunakan alur capture berulang.
2. User memasukkan informasi penting ke aplikasi.
3. User membuka kembali item yang pernah disimpan, bukan hanya lewat notifikasi.
4. User merasa konteks lebih mudah ditemukan dibanding Notes/WhatsApp.
5. Hasil AI cukup dipercaya (mayoritas dikonfirmasi tanpa koreksi kritis).

Ambang numerik: `validation-plan.md` §5.4 dan §8.

### 17.6 Aturan scope

Setiap fitur baru harus lolos Founder Rule (§20). Fitur yang lolos harus muat dalam ± 10 jam per minggu.

---

## 18. Fase Kerja — PROVISIONAL

| Fase | Isi | Keluaran |
|---|---|---|
| 0a | **Spike 0** (± 2 minggu, ≈ 20 jam): verifikasi S1–S8 | Keputusan fallback; estimasi Prototype-1 |
| 0b | **Wawancara masalah** 5–8 orang (paralel, mulai sekarang) | Gate G1 |
| 0c | **Hypothesis PRD** untuk Prototype-1 (paralel dengan Spike 0) | Dokumen requirement prototipe |
| 1 | **Prototype-1** + **Experiment 1** (14 hari, 5–10 peserta) | Gate G2–G4 |
| 2 | **Experiment 2 dan 3** (mockup Attention dan Commitment) | Bentuk Attention final |
| 3 | Keputusan lanjut/berhenti → **PRD V1 penuh** hanya jika gate lolos | |

**Batas waktu Prototype-1:** OPEN; diisi setelah Spike 0.

**Fallback validasi:** jika Prototype-1 melewati batas waktunya, Experiment 1 dijalankan dalam versi Wizard-of-Oz (kanal chat) agar validasi tidak menunggu build. Hasilnya menguji nilai alur kerja, bukan friction native, dan harus ditandai demikian.

---

## 19. Validasi dan Kriteria Berhenti

Detail: `validation-plan.md`.

**Hipotesis inti:** jika user dapat menangkap informasi lebih cepat dan informasi itu tetap memiliki konteks, user akan mengurangi ketergantungan pada Notes/WhatsApp untuk informasi penting.

**Eksperimen utama:** Capture Replacement Test memakai prototipe iOS.

**Berhenti atau ubah arah jika:**

- kurang dari sekitar 30% peserta aktif di hari ke-10, atau mayoritas kembali ke Notes/WhatsApp untuk item penting;
- Spike 0 menunjukkan Share Extension tidak dapat menerima input yang dibutuhkan dan tidak ada jalur alternatif;
- gate G1 gagal (problem tidak terlihat pada user lain).

Angka bersifat hipotesis dan diperbarui setelah ada baseline.

---

## 20. Founder Rule — FINAL

Setiap fitur baru harus menjawab:

> Apakah fitur ini membantu user menangkap informasi, menjaga konteks, atau memahami apa yang perlu diperhatikan?

Jika tidak, bukan prioritas V1. Untuk fitur yang lolos, tambahkan pertanyaan: **apakah muat dalam ± 10 jam per minggu?**

---

## 21. Item OPEN

| # | Item | Catatan |
|---|---|---|
| O1 | Penyedia AI | Kandidat OpenAI API; evaluasi di Spike S6 dengan fixture |
| O2 | Anggaran dan Apple Developer Program | Verifikasi kebutuhan |
| O3 | Batas waktu Prototype-1 | Setelah Spike 0 |
| O4 | Perilaku app jika user tidak login iCloud | Blok, atau mode lokal? |
| O5 | Kirim gambar ke AI jika OCR gagal | Default: tidak (privasi); user mengisi manual |
| O6 | Konfirmasi keputusan berlabel PROVISIONAL | Tinjau di `decision-log.md`; ubah menjadi FINAL atau revisi setelah Spike 0 dan eksperimen |
| O7 | Kapan pemrosesan berjalan jika user tidak membuka app (batas background iOS) | Verifikasi di S2: bisakah ekstensi menjalankan OCR + AI sendiri, atau capture menunggu app dibuka. Menentukan kapan reminder untuk tanggal terdeteksi mulai aktif |
| O8 | Kanal pengumpulan log eksperimen tanpa backend | Usulan: ekspor manual oleh peserta (`docs/prd/prototype-1.md` §19, A15) |
