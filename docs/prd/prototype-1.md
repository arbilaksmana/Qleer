# PRD: Prototype-1 (Qleer)

**Status:** Kerangka DISETUJUI (1 Oktober 2026) · Rincian v2 **DRAF untuk ditinjau** (asumsi baru ada di §19) · **Tanggal:** 1 Oktober 2026
**Cakupan:** hanya Prototype-1 (loop capture) untuk menjalankan Experiment 1. Ini **bukan** PRD V1 penuh; PRD V1 baru ditulis jika gate G1–G4 lolos (Decision 30).
**Sumber kebenaran:** `docs/knowledge/founder-lock.md`. Jika dokumen ini bertentangan dengannya, Founder Lock menang.

---

## 0. Cara membaca dokumen ini

PRD ini menjawab: **apa yang dilihat dan dialami user, bagaimana tiap layar dan aturan berperilaku, dan kapan Prototype-1 dianggap selesai.**

Yang **tidak disalin** ke sini (cukup ikuti rujukannya):

| Topik | Ada di |
|---|---|
| Model data Item, tipe, field, konversi tipe | Founder Lock §9 |
| State capture (`processing → ready_for_review → active`, `failed`) | Founder Lock §8 |
| Aturan Attention, `needs_decision`, dasar reminder | Founder Lock §10 |
| Batas AI, skema keluaran, aturan ekstraksi, confidence | `ai-behavior.md` §3–§6 |
| Metrik dan ambang Experiment 1, gate | `validation-plan.md` §5, §8 |
| Fixture (ground truth) | `docs/validation/fixtures.md` |

Penomoran: **US** user story · **FR** kebutuhan fungsional · **AC** kriteria penerimaan · **EV** event log · **NFR** non-fungsional · **R** risiko · **A** asumsi rincian (§19).
Istilah: *capture* = masukan mentah dari user; *item* = hasil terstruktur. Keduanya satu entitas `Item` yang dibedakan oleh `capture_state`.

---

## 1. Tujuan

### 1.1 Hipotesis yang diuji (H01)

> Jika user dapat menangkap informasi lebih cepat dan informasi itu tetap memiliki konteks, user akan mengurangi ketergantungan pada Notes/WhatsApp untuk informasi penting.

### 1.2 Tujuan Prototype-1

1. Membuat loop capture yang cukup andal agar peserta mau memakainya sungguhan selama 14 hari.
2. Menghasilkan data untuk gate G2 (capture berulang), G3 (konteks, item dibuka kembali), dan G4 (kepercayaan AI).
3. Menjawab pertanyaan teknis yang baru terlihat saat dipakai nyata (mis. kapan pemrosesan berjalan; lihat O7).

### 1.3 Bukan tujuan

Attention View, Project, Commitment, deteksi update/duplikat, proxy AI, Android, dan semua item DEFERRED (Founder Lock §14, §17.4). Prototype-1 juga **bukan** produk yang siap rilis publik.

### 1.4 Keputusan yang didukung

| Gate | Dijawab oleh | Event/sumber data |
|---|---|---|
| G1 Problem | Wawancara (di luar prototipe) | Catatan wawancara |
| G2 Capture berulang | ≥ 1 capture pada hari 8–10 | EV03 |
| G3 Konteks | Item dibuka ≥ 24 jam setelah dibuat, bukan dari notifikasi; wawancara | EV09 |
| G4 Kepercayaan AI | Preview dikonfirmasi tanpa koreksi kritis; dikonfirmasi ≤ 24 jam | EV06, EV04 |

---

## 2. Pengguna dan skenario

### 2.1 Peserta

Pengguna iPhone yang lolos screening perilaku (`validation-plan.md` §4): menerima pekerjaan dari ≥ 3 sumber, memakai Notes/chat pribadi sebagai penampung, pernah kehilangan informasi/deadline dalam 30 hari terakhir. Sebagian bukan teman dekat. Target rekrut 8; minimum 5 selesai.

### 2.2 Tiga skenario acuan

Dipakai sebagai alur uji penerimaan (§14).

| ID | Skenario | Alur singkat |
|---|---|---|
| SK-A | Poster lomba/acara dari Instagram | Bagikan tautan postingan → tersimpan → buka Qleer → Review (Event, tanggal) → Terima → pengingat terjadwal |
| SK-B | Pesan WhatsApp berisi tugas ("Proposal dikumpulkan Jumat") | Bagikan teks → Review (Task, deadline Jumat dihitung dari waktu capture) → Terima |
| SK-C | Screenshot LMS dari Photos | Import → OCR → AI → Review → Terima. Sepuluh hari kemudian: Cari kata kunci → buka item → lihat screenshot asli |

---

## 3. Prasyarat dan dependensi

Build dimulai setelah Spike 0 selesai dan hasilnya tercatat di `docs/validation/spike-log.md`. Aturan keputusan: S1, S2, S6, S7, S8 gagal berarti stack ditinjau ulang (`validation-plan.md` §3.2).

| Spike / item | Memengaruhi | Bila gagal |
|---|---|---|
| S1 Input dari tiap sumber | FR1.1, SK-A, SK-B | Jalur screenshot saja |
| S2 Ekstensi hanya menyimpan mentah | FR1.1, FR1.4, §10 | Tinjau stack |
| S3 OCR Indonesia/Inggris | FR2.1 | Teks + screenshot; catat risiko akurasi |
| S4 Metadata tautan Instagram | FR2.2 | Jalur screenshot disepakati |
| S5 CloudKit dari React Native | §10 Penyimpanan | Penyimpanan lokal (Decision 24) |
| S6 AI API pada fixture | FR3, pilihan penyedia (O1) | Tinjau stack/ambisi |
| S7 Notifikasi lokal | FR9 | Tinjau stack |
| S8 Build + TestFlight | Distribusi | Tinjau stack |
| O7 Kapan pemrosesan berjalan | FR4.5, FR9.8 | Lihat §17 R1 |

Keluaran Spike 0 yang dibutuhkan PRD ini: batas waktu Prototype-1 (O3), keputusan fallback penyimpanan, penyedia AI (O1), kebutuhan Apple Developer Program (O2), jawaban O7.

---

## 4. Cakupan

Berdasarkan Founder Lock §17.2, kolom Prototype-1.

| # | Fitur | Status | Kebutuhan |
|---|---|---|---|
| 1 | Share Extension | Masuk | FR1.1 |
| 2 | Import screenshot/foto | Masuk | FR1.2 |
| 3 | Teks langsung | Masuk | FR1.3 |
| 4 | OCR Apple Vision | Masuk | FR2.1 |
| 5 | Metadata tautan | Masuk (tergantung S4) | FR2.2 |
| 6 | Klasifikasi dan ekstraksi AI | Masuk | FR3 |
| 7 | State capture + Review/Edit | Masuk | FR4, FR5 |
| 8 | Item 4 tipe, edit, koreksi tipe, hapus | Masuk | FR6 |
| 9 | Task TODO/DONE | Masuk | FR7 |
| 10 | Lampiran lihat/hapus | Masuk | FR10 |
| 11 | Deadline reminder | Masuk | FR9 |
| 12 | Daftar item + Search | Masuk | FR11 |
| 13 | Archive | Masuk | FR12 |
| 14 | Privasi + onboarding | Masuk | FR13, §7.2 |
| 15 | Attention View | **Tidak** | Hanya baris "N item menunggu review" |
| 16 | Project manual | **Tidak** | |
| 17 | CloudKit | Bersyarat (S5) | §10 |
| 18 | Proxy AI | **Tidak** | Risiko diterima (Founder Lock §15.3) |

---

## 5. User stories

Prioritas: **P0** = tanpa ini Experiment 1 tidak valid; **P1** = dalam cakupan, tetapi boleh menyusul lewat pembaruan TestFlight di minggu pertama eksperimen.

| ID | Sebagai peserta, saya ingin… | P | FR |
|---|---|---|---|
| US-01 | membagikan sesuatu dari aplikasi lain tanpa harus membuka Qleer | P0 | FR1.1 |
| US-02 | mengimpor screenshot/foto dari galeri | P0 | FR1.2 |
| US-03 | menempel teks atau tautan langsung di Qleer | P1 | FR1.3 |
| US-04 | menambah catatan singkat (opsional) saat menyimpan | P0 | FR1.1 |
| US-05 | yakin capture tidak hilang walau offline atau AI gagal | P0 | FR1.4, FR4 |
| US-06 | hasil terstruktur otomatis (tipe, judul, tanggal) | P0 | FR3 |
| US-07 | diperingatkan bila deadline sudah lewat atau tanggal ambigu | P0 | FR3, FR8 |
| US-08 | tahu field mana yang AI kurang yakin | P0 | FR5.3 |
| US-09 | menerima hasil AI dengan satu ketukan | P0 | FR5.5 |
| US-10 | mengedit tipe, judul, tanggal sebelum menerima | P0 | FR5.4 |
| US-11 | membuang capture yang tidak perlu | P0 | FR5.6 |
| US-12 | mengulang proses atau mengisi manual bila AI gagal | P0 | FR4.4 |
| US-13 | melihat semua item beserta statusnya dalam satu daftar | P0 | FR6.1 |
| US-14 | membuka detail dan melihat sumber serta lampiran asli | P0 | FR10 |
| US-15 | mengubah tipe item tanpa kehilangan data | P1 | FR6.3 |
| US-16 | menandai Task selesai | P0 | FR7 |
| US-17 | meng-archive item yang tidak relevan lagi | P1 | FR12 |
| US-18 | mencari kembali item lewat kata kunci | P0 | FR11 |
| US-19 | diingatkan sebelum deadline/acara | P0 | FR9 |
| US-20 | pengingat tetap jalan walau item belum saya konfirmasi (berlabel) | P0 | FR9.6 |
| US-21 | pengingat ikut berubah saat saya mengedit tanggal | P0 | FR9.7 |
| US-22 | tahu data apa yang disimpan dan dikirim ke AI | P0 | FR13.1 |
| US-23 | menghapus lampiran, item, atau seluruh data | P0 | FR13 |
| US-24 | (founder) mengukur metrik tanpa melihat isi item | P0 | FR14 |
| US-25 | (peserta) melihat dan mengirim log metadata saya | P0 | FR14.4 |

---

## 6. Alur end-to-end dan state

```
Share / Import / Teks
  → simpan capture mentah (processing)            [instan, tanpa menunggu]
  → app memproses saat berjalan: OCR + metadata tautan (di perangkat)
  → teks ke AI API → JSON terstruktur (disimpan sebagai ai_snapshot)
  → ready_for_review                              [reminder untuk tanggal terdeteksi mulai berjalan, berlabel]
  → user Terima / Edit / Buang
  → active                                        [reminder tanpa label]
```

Spesifikasi state: Founder Lock §8. Tabel transisi dan efek sampingnya:

| Dari → ke | Pemicu | Efek samping |
|---|---|---|
| (baru) → `processing` | Capture tersimpan | EV03; item muncul di daftar "Memproses…" |
| `processing` → `ready_for_review` | JSON valid tersimpan | EV04; `ai_snapshot` terisi; jadwalkan reminder (berlabel); banner review bertambah |
| `processing` → `failed` | Kegagalan permanen (FR4.3) | EV04, EV18; tombol Coba lagi / Isi manual |
| `failed` → `processing` | User menekan Coba lagi | Hitungan percobaan direset |
| `failed` → `ready_for_review` | User Isi manual lalu simpan | EV08; bukan hasil AI, `ai_snapshot` kosong |
| `ready_for_review` → `active` | User menekan Terima | EV06; jadwalkan ulang reminder tanpa label |
| `ready_for_review` → (hapus) | User Buang | EV07; reminder dibatalkan |

**Kapan pemrosesan berjalan** adalah pertanyaan terbuka (O7): Share Extension hanya menyimpan, sedangkan OCR dan AI berjalan di app utama. Sampai O7 terjawab, PRD mengasumsikan **pemrosesan berjalan saat app dibuka (foreground)** dan melanjutkan antrean saat app dibuka lagi. Dampaknya pada reminder dibahas di FR9.8 dan R1.

---

## 7. Spesifikasi layar

### 7.0 Navigasi

```
Daftar item (home)
 ├─ [+] Capture ──► kembali ke Daftar
 ├─ [baris item] ─► Review (jika ready_for_review/failed) atau Detail (jika active)
 ├─ [kolom cari] ─► hasil pencarian (di layar yang sama) ─► Detail
 └─ [⚙] Pengaturan & Privasi
Onboarding: hanya sekali, sebelum Daftar item
Share Extension: di luar app (sheet sistem)
```

Tanpa tab bar (A2). Home adalah daftar item, bukan Attention (Attention tidak dibangun di Prototype-1).

### 7.1 Share Extension

| Aspek | Spesifikasi |
|---|---|
| Tujuan | Menyimpan masukan mentah secepat mungkin, tanpa memproses |
| Tampilan | Sheet kecil: pratinjau (thumbnail gambar / kartu URL / cuplikan teks), kolom catatan opsional satu baris, tombol **Simpan** |
| Perilaku | Simpan menulis payload mentah + catatan + waktu ke penyimpanan bersama dengan app, menampilkan "Tersimpan" ±1 detik, lalu menutup sendiri. Tidak memanggil OCR/AI/jaringan |
| Beberapa gambar sekaligus | Setiap gambar menjadi satu capture terpisah (A3) |
| Tipe tidak didukung | Pesan "Jenis ini belum didukung Qleer"; tidak ada yang disimpan |
| Gagal menyimpan | Pesan "Gagal menyimpan. Coba lagi."; sheet **tidak** menutup sendiri |
| Catatan | Mengisi catatan tidak wajib; tombol Simpan selalu aktif |

### 7.2 Onboarding

Empat langkah, ± 15 menit termasuk sesi dengan founder (`validation-plan.md` §5.2).

| Langkah | Isi | Perilaku |
|---|---|---|
| 1. Sambutan | Nama, tagline *Think qleerly. Act intentionally.*, satu kalimat janji ("Simpan dari mana saja. Qleer membantu memahami; kamu yang memutuskan.") | Lanjut |
| 2. Persetujuan privasi | Apa yang disimpan di perangkat; apa yang dikirim ke penyedia AI (hanya teks, bukan gambar); cara menghapus; peringatan data pihak ketiga pada screenshot; kolom **kode peserta** (mis. P01) | Wajib centang "Saya mengerti" sebelum lanjut. Persetujuan tertulis tetap diambil di luar app (Founder Lock §16) |
| 3. Aktifkan Share Extension | Panduan bergambar: buka lembar Bagikan → Lainnya → aktifkan Qleer → pindahkan ke Favorit. Tombol "Coba berbagi" | iOS tidak punya API untuk memeriksa status ekstensi. Langkah selesai otomatis saat capture pertama masuk, atau user menekan "Lewati" (EV02 dicatat) |
| 4. Izin notifikasi | Penjelasan: "Hanya untuk pengingat deadline dan acara" | Memicu dialog izin iOS. Jika ditolak: catatan "Pengingat tidak akan muncul. Ubah di Pengaturan iOS" dan tautan ke pengaturan |

Selesai → Daftar item (kosong, dengan keadaan kosong §7.3). **Tidak ada data contoh** agar metrik tidak tercemar.

### 7.3 Daftar item (home)

| Elemen | Spesifikasi |
|---|---|
| Header | "Qleer"; ikon **+** (Capture) dan **⚙** (Pengaturan) |
| Kolom cari | Mengetik membuka hasil pencarian (§7.7) |
| Banner review | Muncul bila ada item `ready_for_review`: "N item menunggu review". Ketuk menerapkan filter "Menunggu review". Hanya penanda/hitungan, bukan layar antrean terpisah (Founder Lock §8.3) |
| Filter | **Aktif** (default; `visibility = ACTIVE`, semua `capture_state`) · **Menunggu review** · **Arsip** |
| Baris item | Ikon tipe · judul · baris kedua: tanggal terkait (deadline/mulai) dalam bentuk manusiawi · penanda state: "Memproses…" (spinner), "Siap direview", "Gagal diproses" · penanda "Perlu keputusan" bila `needs_decision` · Task `DONE` dicoret dan diredam |
| Urutan | Dibuat terbaru dulu. Tanpa skor, ranking, atau pengurutan prioritas |
| Aksi baris | Ketuk membuka (Review jika `ready_for_review`/`failed`, selain itu Detail). Geser: Archive, Hapus (dengan konfirmasi) |
| Keadaan kosong | "Belum ada apa-apa. Coba bagikan poster dari Instagram atau pesan dari WhatsApp ke Qleer." |
| Pull to refresh | Menjalankan ulang antrean pemrosesan yang tertunda |

### 7.4 Capture (tambah dari dalam app)

Ketuk **+** → lembar pilihan:

| Pilihan | Perilaku |
|---|---|
| Foto / screenshot | Pemilih foto sistem; boleh memilih beberapa (setiap foto satu capture) |
| Tempel teks / tautan | Kolom teks dengan tombol Tempel. Jika isinya hanya satu URL, diperlakukan sebagai input URL |

Keduanya diikuti kolom catatan opsional dan tombol **Simpan**. Setelah simpan: kembali ke Daftar, baris baru "Memproses…" di paling atas.

### 7.5 Review / Edit

Layar untuk item `ready_for_review` dan `failed`. **Edit dilakukan langsung di layar yang sama** (tanpa mode edit terpisah).

| Bagian | Spesifikasi |
|---|---|
| Sumber | Thumbnail gambar / kartu tautan / cuplikan teks; ketuk untuk memperbesar |
| Peringatan | Banner di atas bila ada `warnings` (mis. "Batas pendaftaran 20 Sep sudah lewat", "Tanggal ambigu: 03/10") |
| Field | Tipe (empat segmen) · Judul · Deskripsi · Deadline (tanggal + sakelar "Dengan jam") · untuk Event: Mulai, Selesai (opsional), Lokasi · Perlu keputusan (sakelar) · Catatan |
| Ketidakyakinan | Field berconfidence rendah diberi penanda "Kemungkinan, periksa" (`ai-behavior.md` §6). Field yang tidak ditemukan dikosongkan dengan placeholder "Tidak ditemukan" (tidak dikarang) |
| Pratinjau pengingat | Satu baris: "Pengingat: 4 Okt 08.00 · 5 Okt 08.00 (belum dikonfirmasi)" atau "Tidak ada pengingat: <alasan>" (§8 FR9.9). Diperbarui langsung saat tanggal diedit |
| Aksi | **Terima** (utama) · **Buang** (sekunder, dengan konfirmasi) |
| Validasi | Judul tidak boleh kosong saat Terima ("Beri judul dulu"). Tanggal tidak divalidasi paksa |
| Kembali tanpa memilih | Item tetap `ready_for_review`; tidak ada yang hilang |
| Varian `failed` | Pesan "Qleer belum bisa memahami ini." · tombol **Coba lagi** dan **Isi manual** (formulir sama dengan field kosong; tipe awal Information) |
| Varian tautan tanpa metadata | Petunjuk: "Tautan ini tidak bisa dibaca. Bagikan screenshot postingannya untuk hasil lebih baik." |

### 7.6 Detail item

| Bagian | Spesifikasi |
|---|---|
| Header | Judul (dapat diedit) · penanda tipe · penanda "Arsip" bila ARCHIVED |
| Field | Sama dengan Review; ketuk field untuk mengedit langsung |
| Lampiran | Gambar asli (ketuk memperbesar) · Teks OCR (lipat/buka) · Metadata tautan (judul, caption, tombol "Buka tautan") · sumber (`source_kind`) · setiap lampiran punya **Hapus lampiran** (konfirmasi) |
| Catatan | Teks bebas |
| Riwayat | Log perubahan: "Tipe diubah Task → Event · 3 Okt 10.21" |
| Aksi | **Ubah tipe** · **Selesai** (hanya Task; dapat dibatalkan) · **Arsipkan / Kembalikan** · **Hapus item** (konfirmasi) |
| Reminder | Setiap perubahan tanggal, tipe, Done, Archive, atau hapus menjadwalkan ulang/membatalkan pengingat (FR9.7) |

### 7.7 Pencarian

| Aspek | Spesifikasi |
|---|---|
| Cakupan | Judul, deskripsi, catatan, teks OCR, metadata tautan; item ARCHIVED ikut dicari (Founder Lock §12) |
| Perilaku | Tak peka huruf besar/kecil dan aksen; beberapa kata berarti semuanya harus cocok (AND); hasil muncul saat mengetik |
| Hasil | Baris item + label tempat ditemukan kecil ("di teks gambar", "di catatan"); item arsip ditandai "Arsip" |
| Kosong | "Tidak ada hasil untuk '…'." |

### 7.8 Pengaturan & Privasi

| Bagian | Isi |
|---|---|
| Privasi | Ringkasan apa yang disimpan dan dikirim; teks persetujuan |
| Hapus data | Hapus semua lampiran · Hapus semua item · Hapus seluruh data (konfirmasi dua langkah) |
| Notifikasi | Status izin + tautan ke Pengaturan iOS |
| Bantuan | Cara mengaktifkan Share Extension |
| Eksperimen | Kode peserta · **Ekspor log eksperimen** (lihat pratinjau metadata, lalu bagikan lewat lembar Bagikan) |
| Tentang | Versi build |

---

## 8. Spesifikasi fungsional

Format: kebutuhan, lalu kriteria penerimaan (AC).

### FR1 Capture

- **FR1.1 Share Extension** menerima URL, teks, dan gambar; menyimpan mentah bersama catatan opsional, waktu, dan `source_kind` (upaya terbaik: dari domain URL; selain itu `other`).
  - AC: share dari Instagram, WhatsApp, dan Photos (jalur yang lolos di S1) menghasilkan satu capture tersimpan.
  - AC: ekstensi tidak memanggil OCR, AI, atau jaringan; sheet menutup < 2 detik pada kondisi normal (hipotesis NFR2).
- **FR1.2 Import** foto/screenshot dari galeri, satu atau banyak.
- **FR1.3 Teks langsung**; satu URL tunggal diperlakukan sebagai input URL.
- **FR1.4 Penyimpanan seketika:** payload mentah ditulis sebelum proses apa pun dan tidak boleh hilang.
  - AC: mematikan paksa app tepat setelah Simpan tidak menghilangkan capture.
  - AC: capture dari ekstensi yang belum diambil app tetap ada setelah perangkat dihidupkan ulang.
- **FR1.5 Pengambilan capture** (*ingestion*): saat app dibuka, capture dari ekstensi dipindahkan ke penyimpanan app dan masuk antrean pemrosesan.

### FR2 OCR dan metadata tautan

- **FR2.1 OCR** Apple Vision di perangkat untuk setiap gambar; hasil disimpan sebagai lampiran teks OCR. Bahasa pengenalan mengikuti hasil S3.
  - AC: fixture F1 dan F2 menghasilkan teks yang memuat tanggal dan jam pada poster.
  - AC: OCR gagal tidak menghentikan proses bila masih ada teks lain (catatan, judul tautan). Jika tidak ada teks sama sekali: `failed` (gambar tidak dikirim ke AI; O5).
- **FR2.2 Metadata tautan:** untuk input URL, ambil judul/caption/gambar pratinjau tanpa login, batas waktu 10 detik.
  - AC: gagal tidak menghentikan proses; Review menampilkan petunjuk screenshot (§7.5).
- **FR2.3** Gambar pratinjau yang berhasil diambil ikut di-OCR.

### FR3 Pemrosesan AI

- **FR3.1 Input** hanya teks: hasil OCR, judul/caption tautan, catatan user, serta konteks (waktu capture, zona waktu perangkat, `source_kind`). **Gambar asli tidak dikirim.**
- **FR3.2 Keluaran** JSON sesuai `ai-behavior.md` §4, divalidasi oleh app sebelum dipakai (§9).
  - AC: keluaran tidak valid dicoba ulang satu kali; jika tetap tidak valid → `failed`.
- **FR3.3** Hasil valid pertama disimpan tak berubah sebagai `ai_snapshot`.
- **FR3.4 Batas waktu:** 30 detik per panggilan (A7). Kegagalan jaringan atau 5xx: tetap `processing`, dicoba ulang dengan jeda bertahap.
- **FR3.5 Batas biaya:** kunci API khusus dengan batas biaya keras di sisi penyedia (Founder Lock §15.3) dan batas panggilan harian per perangkat sebagai pengaman kedua (nilai ditetapkan setelah S6).
- **FR3.6** Panggilan AI berada di balik antarmuka `AIClient` agar penyedia (O1) dapat diganti.
- **FR3.7** AI mematuhi semua batas di `ai-behavior.md` §3: tidak ada prioritas, next action, breakdown, atau penentuan selesai.

### FR4 State, antrean, dan kegagalan

- **FR4.1** State dan transisi mengikuti §6.
- **FR4.2 Antrean:** pemrosesan berurutan (maksimal 2 paralel, A6), melanjutkan otomatis saat app dibuka atau koneksi kembali.
- **FR4.3 `failed`** terjadi bila: keluaran AI tetap tidak valid setelah satu percobaan ulang; tidak ada teks sama sekali untuk diproses; atau 3 percobaan berturut-turut gagal oleh kesalahan non-jaringan. Item tetap tersimpan sebagai data mentah.
- **FR4.4** Dari `failed`: **Coba lagi** atau **Isi manual**.
- **FR4.5 Kapan berjalan:** sampai O7 terjawab, pemrosesan berjalan saat app berada di foreground. Indikator "Memproses…" menunjukkan antrean yang belum selesai.
- **FR4.6 Offline:** capture tersimpan; pemrosesan menunggu koneksi; tidak ada pesan galat yang mengganggu.
  - AC: capture dibuat dalam mode pesawat muncul di daftar "Memproses…" dan diproses otomatis setelah online.

### FR5 Review

- **FR5.1** Item `ready_for_review` tampil di daftar dengan penanda dan dihitung di banner.
- **FR5.2** Membuka Review menampilkan sumber, peringatan, dan field hasil AI (§7.5).
- **FR5.3** Field berconfidence rendah bertanda "Kemungkinan, periksa"; field yang tidak ada di sumber dibiarkan kosong.
- **FR5.4** Edit langsung: tipe, judul, deskripsi, deadline (+ jam), `start_at`/`end_at`/lokasi (Event), `needs_decision`, catatan.
- **FR5.5 Terima** mengubah state menjadi `active`; tidak ada auto-confirm dalam kondisi apa pun.
  - AC: item tidak pernah berubah ke `active` tanpa aksi user.
- **FR5.6 Buang** menghapus capture setelah konfirmasi; reminder dibatalkan.
- **FR5.7** EV06 dihitung dengan membandingkan nilai akhir terhadap `ai_snapshot` saat Terima (tipe, deadline, `start_at` = field kritis).

### FR6 Item dan tipe

- **FR6.1** Daftar item menampilkan semua item `ACTIVE` dengan penanda state (§7.3).
- **FR6.2** Empat tipe sesuai Founder Lock §9.1.
- **FR6.3 Ubah tipe** tanpa kehilangan data; field yang tidak relevan disembunyikan, bukan dihapus. Information → Task: `task_status = TODO`, `deadline` dipertahankan, `needs_decision = false` (Founder Lock §9.5). Tidak ada konversi ke Project.
- **FR6.4** `needs_decision` hilang ketika tipe menjadi Task, item di-archive, atau user menandai "sudah diputuskan" (Founder Lock §10.2).
- **FR6.5** Setiap perubahan field dicatat di `history`.

### FR7 Task

- **FR7.1** Task punya `TODO`/`DONE`; hanya user yang menekan **Selesai**; Selesai dapat dibatalkan.
- **FR7.2** Menandai selesai membatalkan reminder item itu; membatalkan selesai menjadwalkannya kembali (A10).

### FR8 Tanggal dan waktu

- **FR8.1** `deadline` (batas bertindak) dan `start_at`/`end_at` (pelaksanaan) dibedakan (Founder Lock §9.2).
- **FR8.2** Tanggal relatif dihitung dari waktu capture dan zona waktu perangkat; zona eksplisit di sumber (WIB/WITA/WIT) diutamakan dan disimpan.
- **FR8.3** Deadline tanpa jam dianggap 23.59 untuk keperluan overdue (Founder Lock §9.3).
- **FR8.4** `end_at` tidak dikarang bila sumber hanya menulis "s/d selesai".
  - AC: F2 menghasilkan `start_at` 3 Okt 2026 09.30 WIB, `end_at` kosong.
  - AC: F1 menghasilkan `deadline` 20 Sep dan `start_at` 30 Sep 10.00 WIB.

### FR9 Reminder

Dasar aturan: Founder Lock §10.3. Rincian berikut mengisi celah teknis.

- **FR9.1 Pemicu:** `deadline` (semua tipe) dan `start_at` (Event). Satu item dapat punya hingga empat pengingat.
- **FR9.2 Jika pemicu punya jam:** pengingat pada T − 24 jam dan pukul 08.00 hari H. Pengingat 08.00 dilewati bila T ≤ 08.00.
- **FR9.3 Jika tanpa jam:** pengingat 08.00 pada H−1 dan 08.00 pada H.
- **FR9.4 Zona waktu:** zona eksplisit dari sumber diutamakan, selain itu zona perangkat.
- **FR9.5 Pengingat yang waktunya sudah lewat** saat penjadwalan dilewati; yang masih di depan tetap dijadwalkan. Deadline yang sudah lewat tidak menghasilkan pengingat dan memunculkan peringatan di Review.
- **FR9.6 Belum dikonfirmasi:** pengingat tetap terjadwal dengan label "(belum dikonfirmasi)" selama `capture_state` bukan `active`.
- **FR9.7 Penjadwalan ulang:** setiap perubahan `deadline`, `start_at`, `has_time`, tipe, Terima, Selesai, Archive, atau hapus membatalkan semua pengingat item itu lalu menghitung ulang (A10 untuk Selesai/Archive).
- **FR9.8 Syarat berjalan:** pengingat baru dijadwalkan setelah item diproses (tanggal baru diketahui setelah AI). Selama O7 belum terjawab, capture yang belum diproses belum punya pengingat (R1).
- **FR9.9 Pratinjau di Review:** "Pengingat: …" atau "Tidak ada pengingat: <alasan>" dengan alasan: *deadline sudah lewat* · *waktunya terlalu dekat* · *tidak ada tanggal*.
- **FR9.10 Batas sistem:** iOS menyimpan maksimal 64 notifikasi lokal tertunda per app (verifikasi di S7). App menjadwalkan **60 yang paling dekat** dan menyelaraskan ulang saat app dibuka dan setelah setiap perubahan.
- **FR9.11 Ketuk notifikasi** membuka Detail (atau Review bila belum dikonfirmasi); dicatat EV12 dan EV09 (`from = notification`).
- **FR9.12 Tidak ada** notifikasi inactivity, AI, atau rekomendasi; tidak ada konfigurasi pengguna.

Teks notifikasi (A13):

| Kasus | Judul | Isi |
|---|---|---|
| Deadline | judul item | "Deadline besok 17.00" / "Deadline hari ini" |
| Acara | judul item | "Acara besok 09.30" / "Acara hari ini 09.30" |
| Belum dikonfirmasi | judul item | isi di atas + " (belum dikonfirmasi)" |

Contoh penghitungan (sekarang = 1 Okt 2026, 20.00 WIB, zona WIB):

| # | Masukan | Pengingat yang dijadwalkan |
|---|---|---|
| 1 | Task, deadline 5 Okt, tanpa jam | 4 Okt 08.00 · 5 Okt 08.00 |
| 2 | Task, deadline 5 Okt 17.00 | 4 Okt 17.00 · 5 Okt 08.00 |
| 3 | Task, deadline 2 Okt 18.00 | 2 Okt 08.00 saja (T−24 jam = 1 Okt 18.00 sudah lewat) |
| 4 | Task, deadline 2 Okt 07.00 | Tidak ada ("waktunya terlalu dekat") |
| 5 | Event F2, mulai 3 Okt 09.30 | 2 Okt 09.30 · 3 Okt 08.00 |
| 6 | Event, deadline 2 Okt (tanpa jam) + mulai 5 Okt 10.00 | 2 Okt 08.00 (deadline) · 4 Okt 10.00 · 5 Okt 08.00 (acara); 1 Okt 08.00 sudah lewat |
| 7 | Task, deadline 20 Sep | Tidak ada + peringatan "deadline sudah lewat" |

### FR10 Lampiran

- **FR10.1** Disimpan: gambar asli, teks OCR, metadata tautan (Decision 15).
- **FR10.2** User dapat melihat tiap lampiran dan menghapusnya satu per satu.
- **FR10.3** Menghapus lampiran tidak menghapus item. Menghapus teks OCR menghilangkannya dari hasil pencarian.

### FR11 Search

- **FR11.1** Pencarian kata kunci pada judul, deskripsi, catatan, teks OCR, metadata tautan; ARCHIVED ikut dicari.
- **FR11.2** Tak peka huruf dan aksen; AND antar-kata; hasil seketika.
  - AC: item dari 10 hari lalu dapat ditemukan lewat kata yang hanya ada di teks OCR-nya.

### FR12 Archive

- **FR12.1** Archive adalah `visibility`, bukan status. Hanya user yang meng-archive.
- **FR12.2** ARCHIVED hilang dari filter Aktif, tetap ada di filter Arsip dan pencarian; riwayat tetap.
- **FR12.3** Pengingat item ARCHIVED dibatalkan; mengembalikan ke Aktif menjadwalkannya kembali (A10).
- **FR12.4** Event/Information yang tanggalnya lewat tetap tampil di daftar (aturan sembunyi hanya berlaku di Attention, yang tidak ada di Prototype-1).

### FR13 Privasi dan penghapusan

- **FR13.1** Persetujuan di onboarding menjelaskan apa yang disimpan dan dikirim.
- **FR13.2** Hapus: satu lampiran, satu item, semua lampiran, semua item, seluruh data (konfirmasi; seluruh data dua langkah).
- **FR13.3** Penghapusan menghapus pengingat terkait dan menghapus data dari perangkat.
- **FR13.4** Penghapusan **tidak** menghapus log eksperimen yang sudah diekspor user; log tidak berisi isi item.

### FR14 Logging dan ekspor

- **FR14.1** Catat event EV01–EV18 (§11), hanya metadata.
- **FR14.2** Tidak ada judul, teks, teks OCR, URL, kata pencarian, atau nama pihak ketiga pada log.
- **FR14.3** Setiap log menyertakan `participant_code` dan versi build.
- **FR14.4 Ekspor:** Pengaturan → Ekspor log eksperimen menampilkan pratinjau JSON, lalu membagikannya lewat lembar Bagikan. Tidak ada pengiriman otomatis ke server (A15, O8).
  - AC: ekspor memuat semua data yang dibutuhkan untuk menghitung seluruh metrik di §11.

---

## 9. Kontrak AI dari sisi app

Aturan perilaku AI ada di `ai-behavior.md`; bagian ini hanya bentuk antarmukanya.

**Masukan** (semua teks):

```json
{
  "captured_at": "2026-09-30T08:12:00+07:00",
  "timezone": "Asia/Jakarta",
  "source_kind": "instagram",
  "ocr_text": "...",
  "link_title": "...",
  "link_caption": "...",
  "user_note": "..."
}
```

**Keluaran** (contoh benar untuk fixture F2; `end_at` sengaja `null`):

```json
{
  "type": "event",
  "title": "Give & Connect (volunteer)",
  "description": null,
  "deadline": null,
  "start_at": { "value": "2026-10-03T09:30:00+07:00", "has_time": true },
  "end_at": null,
  "location": "Bandung",
  "needs_decision": true,
  "confidence": { "type": "high", "deadline": "high", "start_at": "high" },
  "warnings": []
}
```

**Aturan validasi sisi app:**

| Aturan | Bila dilanggar |
|---|---|
| `type` salah satu dari 4 nilai | Tidak valid |
| Tanggal berformat ISO 8601 bersama zona waktu | Tidak valid |
| `end_at` tidak sebelum `start_at` | Kosongkan `end_at` + tambah peringatan |
| `deadline`/`start_at` yang sudah lewat | Valid; tambah peringatan "sudah lewat"; tanpa pengingat |
| Field tambahan di luar skema | Diabaikan |
| Hanya satu item per capture | Ambil item pertama; abaikan sisanya |

Keluaran tidak valid → satu percobaan ulang → `failed` (FR3.2).

---

## 10. Arsitektur app (tingkat kebutuhan)

Rincian teknis diputuskan setelah Spike 0. Yang wajib ada pada tingkat PRD:

| Komponen | Tanggung jawab | Catatan |
|---|---|---|
| Share Extension | Menyimpan payload mentah ke penyimpanan bersama | Tanpa OCR/AI/jaringan (S2) |
| `Storage` (antarmuka) | CRUD item, lampiran, riwayat, antrean | Dua implementasi dapat dipertukarkan: lokal dan CloudKit (Decision 24) |
| `OCRService` | Apple Vision, di perangkat | S3 |
| `LinkMetadataFetcher` | Judul/caption/gambar dari URL | S4 |
| `AIClient` (antarmuka) | Satu panggilan: teks masuk, JSON keluar | Penyedia dapat diganti (O1) |
| `ProcessingQueue` | State machine capture, percobaan ulang | FR4 |
| `ReminderScheduler` | Hitung dan jadwalkan pengingat, batas 60 | FR9 |
| `EventLogger` | Catat EV01–EV18, ekspor | FR14 |

Aturan: sinkronisasi CloudKit tidak dibangun di Prototype-1 jika S5 gagal; peserta satu perangkat tidak membutuhkannya.

---

## 11. Instrumentasi

Setiap event membawa `ts` (UTC), `participant_code`, `app_build`. **Tidak boleh** memuat judul, teks, teks OCR, URL, kata pencarian, atau nama.

| ID | Event | Properti |
|---|---|---|
| EV01 | `app_opened` | |
| EV02 | `onboarding_step` | `step`, `action` (selesai/lewati) |
| EV03 | `capture_created` | `capture_id`, `via` (share/import/text), `source_kind`, `input_types[]`, `has_note`, `image_count` |
| EV04 | `processing_finished` | `capture_id`, `outcome` (ready/failed), `attempts`, `ocr_ms`, `ai_ms`, `since_capture_s`, `link_meta` (ok/failed/na), `warning_codes[]` |
| EV05 | `review_opened` | `item_id`, `from` (list/filter/notification) |
| EV06 | `item_confirmed` | `item_id`, `type_final`, `type_changed`, `deadline_changed`, `start_at_changed`, `title_edited`, `low_conf_fields[]`, `has_deadline`, `has_start_at`, `pending_age_s` |
| EV07 | `item_discarded` | `item_id`, `pending_age_s`, `from` |
| EV08 | `manual_fill_used` | `item_id` |
| EV09 | `item_opened` | `item_id`, `type`, `age_s`, `from` (list/search/notification) |
| EV10 | `search_performed` | `query_len`, `result_count`, `opened_result` |
| EV11 | `reminders_scheduled` | `item_id`, `count`, `unconfirmed` |
| EV12 | `reminder_opened` | `item_id`, `kind` (lead/morning), `unconfirmed` |
| EV13 | `task_done` | `item_id`, `age_s`, `undone` |
| EV14 | `item_archived` | `item_id`, `restored` |
| EV15 | `type_changed` | `item_id`, `from`, `to`, `where` (review/detail) |
| EV16 | `data_deleted` | `scope` (attachment/item/all), `count` |
| EV17 | `log_exported` | `event_count` |
| EV18 | `error` | `area` (share/ocr/link/ai/storage/notification), `code` |

Pemetaan ke metrik `validation-plan.md` §5.3:

| Metrik | Dihitung dari |
|---|---|
| Aktif hari ke-10 | EV03 pada hari 8–10 per peserta |
| Capture rate | Median EV03 per peserta per hari |
| Capture penting | EV06 dengan `type_final = task` atau `has_deadline`/`has_start_at` benar |
| Return | EV09 dengan `age_s ≥ 86400` dan `from ≠ notification` |
| Search | EV10 |
| Konfirmasi tanpa koreksi kritis | EV06 dengan ketiga `*_changed` salah (tipe, deadline, `start_at`) |
| Pending age | `pending_age_s` pada EV06; persentase ≤ 24 jam |
| Reminder dibuka | EV12 dibagi total pengingat terjadwal (EV11) |
| Penundaan pemrosesan (untuk O7) | `since_capture_s` pada EV04 |
| Migrasi kebiasaan, Trust | Check-in dan wawancara (bukan log) |

---

## 12. Persyaratan non-fungsional

Semua angka adalah **hipotesis** yang diverifikasi di Spike 0 atau saat dogfooding.

| ID | Kategori | Persyaratan |
|---|---|---|
| NFR1 | Keandalan | Capture tidak boleh hilang pada kondisi: app dimatikan paksa, offline, AI gagal, perangkat restart (FR1.4) |
| NFR2 | Kinerja | Sheet Share Extension menutup < 2 detik; hasil AI muncul < 30 detik pada koneksi normal (diukur di S6) |
| NFR3 | Privasi | Hanya teks yang dikirim ke AI; log hanya metadata; user dapat menghapus semuanya (Founder Lock §16) |
| NFR4 | Keamanan | Kunci API tidak ada di repositori atau log; kunci dibatasi biaya dan dicabut setelah validasi |
| NFR5 | Aksesibilitas | Mendukung Dynamic Type, label VoiceOver untuk kontrol utama, kontras memadai, mode gelap mengikuti sistem |
| NFR6 | Lokalisasi | Antarmuka berbahasa Indonesia; judul hasil AI mengikuti bahasa sumber (`ai-behavior.md` §5.5) |
| NFR7 | Kompatibilitas | iPhone saja; versi iOS minimum mengikuti Expo SDK yang dipilih (diputuskan di S8) |
| NFR8 | Dapat diganti | Penyimpanan dan penyedia AI di balik antarmuka (§10) |
| NFR9 | Pengamatan | Kesalahan dicatat sebagai EV18 (kode saja, tanpa isi) |

---

## 13. Kasus tepi

| Situasi | Perilaku yang diharapkan |
|---|---|
| Bagikan gambar tanpa teks terbaca | OCR kosong; jika tidak ada catatan/teks lain → `failed` ("Qleer belum bisa memahami ini") |
| Tautan Instagram tanpa metadata | Lanjut dengan URL saja; Review menampilkan petunjuk screenshot |
| AI mengembalikan dua tanggal yang tertukar | User memperbaiki di Review; terhitung koreksi di EV06 |
| Tanggal ambigu (03/10) | Confidence rendah + peringatan; pengingat tetap berlabel |
| Capture dibuat offline | Tetap tersimpan; diproses saat online |
| App dimatikan saat memproses | Saat dibuka kembali, antrean dilanjutkan; tidak ada duplikat |
| Izin notifikasi ditolak | Tidak ada pengingat; catatan di Pengaturan + tautan ke pengaturan iOS |
| Zona waktu perangkat berubah | Pengingat dihitung ulang saat app dibuka |
| Deadline diedit ke masa lalu | Pengingat dibatalkan; pratinjau "deadline sudah lewat" |
| Item dikonfirmasi setelah deadline lewat | Tidak ada pengingat; item tetap aktif |
| Pengumuman yang sama dibagikan dua kali | Dua item terpisah; user menghapus manual (risiko diterima, Decision 12) |
| Lebih dari 60 pengingat | Hanya 60 terdekat yang dijadwalkan; sisanya menunggu penyelarasan |
| Menghapus lampiran gambar | Teks OCR tetap ada kecuali dihapus sendiri |
| Tipe tak didukung dari Share (mis. file PDF) | Ditolak dengan pesan; tidak ada yang disimpan |
| Penyimpanan perangkat penuh | Pesan "Penyimpanan penuh"; capture ditolak, tidak ada data setengah tersimpan |
| Peserta mengganti perangkat | Di luar cakupan (tanpa sinkronisasi); diberitahukan saat onboarding bila lokal |

---

## 14. Rencana uji

**Uji berbasis fixture.** Setiap perubahan prompt/model dijalankan terhadap seluruh fixture (`docs/validation/fixtures.md`; target 20) dan hasilnya dibandingkan dengan ground truth. Dicatat: persentase tipe benar, `deadline`/`start_at` benar, `end_at` tidak dikarang.

**Uji manual per sumber × masukan:**

| Sumber | Masukan |
|---|---|
| Instagram | tautan postingan |
| WhatsApp | teks; gambar; gambar + teks |
| Safari | tautan |
| Photos | satu gambar; banyak gambar |
| Dalam app | foto; teks; satu URL |

**Uji kondisi:** online/offline/mode pesawat di tengah proses; app dimatikan paksa di tengah proses; izin notifikasi ditolak; zona waktu diubah; ukuran teks Dynamic Type besar; mode gelap; penyimpanan hampir penuh.

**Uji penerimaan skenario:** SK-A, SK-B, SK-C (§2.2) dijalankan penuh sampai pengingat dan pencarian.

**Dogfooding:** founder memakai Prototype-1 sendiri minimal 5 hari sebelum peserta (A14) dan mencatat bug capture hilang atau kebingungan alur.

---

## 15. Operasional Experiment 1

| Tahap | Isi |
|---|---|
| Sebelum mulai | Persetujuan tertulis ditandatangani · undangan TestFlight terkirim · kode peserta dibagikan · kunci API khusus dengan batas biaya aktif · peserta diberi tahu bahwa screenshot dapat berisi data pihak ketiga |
| Onboarding (±15 menit) | Pasang → persetujuan → aktifkan Share Extension → izin notifikasi → coba berbagi sekali (§7.2) |
| Selama 14 hari | Check-in mingguan 3 pertanyaan (A12): (1) informasi penting apa yang kamu simpan di Qleer vs Notes/WhatsApp minggu ini? (2) pernah membuka atau mencari item lama? ketemu? (3) apa yang membuatmu malas memakainya? |
| Log | Peserta mengekspor log di hari 7 dan 14 lewat Pengaturan (§7.8) |
| Wawancara akhir (15 menit) | Skala kepercayaan 1–5 + alasan; migrasi kebiasaan; reminder berguna atau tidak |
| Berhenti sementara | Bug yang menghilangkan capture (perbaiki dulu) · batas biaya API tercapai |
| Setelah selesai | Kunci API dicabut; data peserta dihapus bila diminta |

---

## 16. Urutan pembangunan

Irisan vertikal; masing-masing bisa dijalankan dan diuji di perangkat. **Estimasi jam diisi setelah Spike 0 (O3).**

| Tahap | Isi | Selesai bila |
|---|---|---|
| M1 | Share → simpan mentah → Daftar item (tanpa OCR/AI) | Share dari 3 sumber muncul di daftar, juga setelah app dimatikan |
| M2 | OCR + metadata tautan | F1 dan F2: teks tanggal/jam terbaca |
| M3 | AI + validasi + state machine + Review | F1 dan F2 mencapai Review dengan hasil sesuai ground truth atau selisih terlihat |
| M4 | Reminder (FR9 penuh) | Semua contoh di tabel §8 FR9 lolos; batas 60 diuji |
| M5 | Detail, edit, Selesai, Archive, Search, Hapus, Pengaturan | SK-C lengkap; hapus data berfungsi |
| M6 | Onboarding, EV01–EV18, ekspor log, build TestFlight, dogfooding | DoD (§18) terpenuhi |

Jika melewati batas waktu (O3): Experiment 1 versi Wizard-of-Oz (Founder Lock §18); hasil ditandai sebagai uji nilai alur kerja, bukan friction native.

---

## 17. Risiko

| ID | Risiko | Dampak | Mitigasi |
|---|---|---|---|
| R1 | **Pemrosesan hanya berjalan saat app dibuka** (O7): capture yang dibagikan tetapi app tidak dibuka belum punya pengingat | Melemahkan janji inti "tidak terlewat"; menunda review | Ukur `since_capture_s` (EV04); uji di S2 apakah ekstensi bisa menjalankan OCR+AI sendiri; catat sebagai temuan, jangan menambah notifikasi baru tanpa keputusan |
| R2 | Instagram membatasi metadata tanpa login (S4) | Tautan tidak terbaca | Jalur screenshot; petunjuk di Review |
| R3 | Batas memori/waktu Share Extension (S2) | Ekstensi dimatikan sistem | Ekstensi hanya menyimpan mentah |
| R4 | OCR lemah pada font dekoratif atau bahasa Indonesia (S3) | Tanggal salah | Review wajib; confidence rendah ditandai |
| R5 | Batas 64 notifikasi tertunda | Pengingat jauh tidak terjadwal | Jadwalkan 60 terdekat, selaraskan saat app dibuka (S7 memverifikasi) |
| R6 | Item `ready_for_review` menumpuk (inbox de facto) | Friction, G4 gagal | Ukur pending age; banner hanya hitungan |
| R7 | Kunci API tertanam di bundle | Penyalahgunaan/biaya | Mitigasi Founder Lock §15.3 |
| R8 | Biaya/latensi AI melampaui perkiraan (S6) | Penyedia diganti | `AIClient` dapat diganti; batas harian |
| R9 | Peserta terlalu sopan (direkrut dari lingkaran dekat) | Hasil bias | Sebagian peserta bukan teman dekat; ukur perilaku, bukan opini |
| R10 | Tanpa sinkronisasi, ganti perangkat menghilangkan data | Kehilangan data peserta | Diberitahukan saat onboarding bila penyimpanan lokal |

---

## 18. Kriteria selesai Prototype-1 (Definition of Done)

- [ ] Share dari Instagram, WhatsApp, dan Photos menghasilkan capture tersimpan (jalur yang lolos di S1).
- [ ] Fixture F1 dan F2 menghasilkan hasil sesuai ground truth, atau selisihnya terlihat dan bisa diperbaiki di Review.
- [ ] Seluruh fixture yang terkumpul dijalankan dan akurasinya dicatat (tipe, `deadline`, `start_at`).
- [ ] Deadline yang sudah lewat (F1) memunculkan peringatan dan tidak menjadwalkan pengingat; pengingat yang waktunya sudah lewat dilewati, yang masih di depan tetap terjadwal (tujuh contoh FR9 lolos).
- [ ] Notifikasi lokal muncul tepat waktu saat app tertutup dan dijadwalkan ulang saat item diedit; batas 60 dijaga.
- [ ] Capture tetap tersimpan saat offline, saat AI gagal, dan setelah app dimatikan paksa.
- [ ] Tidak ada item yang menjadi `active` tanpa aksi user.
- [ ] User dapat menghapus lampiran, item, dan seluruh data.
- [ ] Semua event EV01–EV18 tercatat dan ekspor log memuat data untuk semua metrik di §11.
- [ ] Build terpasang lewat TestFlight di iPhone peserta.
- [ ] Onboarding dapat diselesaikan dalam ± 15 menit; usahakan tanpa bantuan langsung dan catat langkah yang membuat peserta tersangkut.
- [ ] Kunci API khusus dengan batas biaya keras; tidak ada di repositori atau log; dapat dicabut setelah validasi (Founder Lock §15.3).
- [ ] Jawaban O7 (kapan pemrosesan berjalan) tercatat di `spike-log.md` dan `decision-log.md`.
- [ ] Dogfooding founder ≥ 5 hari tanpa insiden capture hilang.

---

## 19. Asumsi rincian yang perlu dikonfirmasi

Ini keputusan desain yang saya ambil agar PRD dapat dibangun. Founder Lock tidak mengaturnya. Tandai setuju atau ubah.

| ID | Asumsi | Alasan singkat |
|---|---|---|
| A1 | Antarmuka berbahasa Indonesia | Target peserta Indonesia |
| A2 | Home = Daftar item; tanpa tab bar; Attention tidak ada | Sesuai cakupan Prototype-1 |
| A3 | Banyak gambar dari satu share = satu capture per gambar | AI tidak membuat banyak item dari satu capture |
| A4 | Banner review menerapkan filter di daftar yang sama, bukan layar antrean | Founder Lock §8.3 melarang layar antrean terpisah |
| A5 | Buang = menghapus capture seluruhnya (dengan konfirmasi) | "Membuang hasil AI" tidak didefinisikan lebih jauh |
| A6 | Pemrosesan maksimal 2 paralel; `failed` setelah 3 kegagalan non-jaringan | Menjaga biaya dan kesederhanaan |
| A7 | Batas waktu panggilan AI 30 detik | Nilai awal; diukur di S6 |
| A8 | Daftar diurut terbaru dulu | Tanpa prioritas/ranking |
| A9 | Isi manual membuat tipe awal Information | Tipe paling netral |
| A10 | Selesai dan Archive membatalkan pengingat; membatalkan keduanya menjadwalkan kembali | Item tidak relevan tidak perlu mengingatkan; Founder Lock diam soal ini |
| A11 | Pengingat 08.00 hari H dilewati bila pemicu pukul ≤ 08.00 | Menghindari pengingat setelah waktunya |
| A12 | Tiga pertanyaan check-in mingguan seperti §15 | Validation Plan menyebut 3 pertanyaan tanpa isinya |
| A13 | Notifikasi: judul = judul item, isi = "Deadline/Acara besok/hari ini …" | Singkat dan tidak menyuruh |
| A14 | Dogfooding founder ≥ 5 hari sebelum peserta | Menangkap bug capture hilang lebih dulu |
| A15 | Log dikumpulkan lewat **ekspor manual** oleh peserta, bukan pengiriman otomatis | Founder Lock tidak memiliki backend; mencegah infrastruktur baru dan menjaga privasi |

---

## 20. Item OPEN yang memengaruhi dokumen ini

O1 penyedia AI · O2 anggaran/Apple Developer Program · O3 batas waktu Prototype-1 · O4 perilaku jika user tidak login iCloud (tidak relevan bila penyimpanan lokal) · O5 kirim gambar ke AI jika OCR gagal (default: tidak) · **O7** kapan pemrosesan berjalan jika app tidak dibuka · **O8** kanal pengumpulan log tanpa backend (usulan: A15). Daftar lengkap: Founder Lock §21.
