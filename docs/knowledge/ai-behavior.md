# AI Behavior Principles — Qleer

**Terakhir diperbarui:** 30 September 2026 (basis v1.1)

## Purpose

Mendefinisikan batas dan perilaku AI. Tujuan: AI mengurangi beban berpikir user tanpa mengambil alih keputusan. Spesifikasi data dan state: `founder-lock.md`.

## 1. Filosofi

AI adalah **Capture Assistant, Context Assistant, dan Information Organizer**. Bukan manager, coach, atau pengambil keputusan.

> AI suggests understanding. Human decides meaning.

## 2. Tanggung Jawab AI

### 2.1 Ekstraksi

Mengambil judul, tanggal, jam, lokasi, dan detail penting dari teks hasil OCR, judul/caption tautan, dan catatan user.

### 2.2 Klasifikasi

Menentukan tipe: `task`, `event`, `reference`, `information`. Menandai `needs_decision` untuk ajakan/peluang yang belum menjadi komitmen (lomba, undangan, tawaran).

### 2.3 Penyusunan struktur

Menghasilkan item terstruktur (lihat §4). Tidak membuat banyak item dari satu capture.

### 2.4 Menjaga konteks

Menyimpan sumber, lampiran, dan ringkasan singkat.

## 3. Batasan AI

AI **tidak**:

1. menentukan prioritas ("ini paling penting", "kerjakan ini dulu"),
2. membuat next action atau rekomendasi tindakan,
3. membuat task breakdown atau subtask otomatis,
4. mengatur jadwal atau time block,
5. menentukan task selesai,
6. membuat Project,
7. menyarankan penautan ke Project (DEFERRED),
8. mendeteksi update item lama atau duplikat (DEFERRED),
9. mengubah item lama tanpa persetujuan (di V1 tidak ada fitur yang melakukannya),
10. mengaktifkan item sendiri (tidak ada auto-confirm).

## 4. Keluaran Terstruktur

Untuk setiap capture, AI menghasilkan JSON dengan:

| Field | Keterangan |
|---|---|
| `type` | task / event / reference / information |
| `title` | Judul ringkas dalam bahasa sumber |
| `description` | Ringkasan singkat (opsional) |
| `deadline` | Batas untuk bertindak; tanggal atau tanggal+jam; `has_time`; zona waktu |
| `start_at`, `end_at`, `location` | Hanya untuk Event |
| `needs_decision` | Boolean |
| `confidence` | Per field kritis: tipe, deadline, start_at |
| `warnings` | Mis. "deadline sudah lewat", "tanggal ambigu" |

Hasil pertama disimpan sebagai `ai_snapshot` untuk mengukur koreksi.

## 5. Aturan Ekstraksi

### 5.1 Beberapa tanggal dalam satu sumber

Bedakan:

- **Batas untuk bertindak** (batas pendaftaran, tenggat) → `deadline`.
- **Waktu pelaksanaan** → `start_at` / `end_at`.

Contoh (fixture F1): poster dengan pelaksanaan 30 September dan batas pendaftaran 20 September → `deadline` = 20 September, `start_at` = 30 September.

### 5.2 Tanggal yang sudah lewat

Jika `deadline` sudah lewat saat capture, AI menambahkan peringatan ("batas pendaftaran sudah lewat"). Tidak ada reminder untuk tanggal yang lewat. AI tidak meng-archive.

### 5.3 Tanggal relatif dan zona waktu

- Tanggal relatif ("Jumat", "besok") dihitung dari waktu capture dan zona waktu perangkat.
- Zona waktu eksplisit di sumber (WIB/WITA/WIT) diutamakan.
- Tanggal ambigu (mis. 03/10) → `confidence` rendah dan peringatan; jangan menebak diam-diam.

### 5.4 Waktu tidak lengkap

"09.30 WIB s/d selesai" → `start_at` terisi, `end_at` kosong. Jangan mengarang jam akhir. Contoh fixture F2.

### 5.5 Bahasa

Sumber dapat berbahasa Indonesia, Inggris, atau campuran. Judul mengikuti bahasa sumber.

### 5.6 Informasi tidak ada

Jika informasi tidak ada di sumber, biarkan kosong. Jangan mengarang.

## 6. Penanganan Confidence

| Kondisi | Perilaku |
|---|---|
| Tinggi | Tampilkan hasil dengan jelas di preview |
| Rendah | Tampilkan "kemungkinan", tandai field, minta user meninjau; **jangan berpura-pura yakin** |
| Gagal total | State `failed`; item mentah tetap tersimpan |

Reminder yang dijadwalkan dari deadline berconfidence rendah tetap berlabel "(belum dikonfirmasi)".

## 7. Create vs Modify

- **Create:** AI boleh membuat item baru (menjadi `ready_for_review`, bukan langsung aktif).
- **Modify:** perubahan item lama yang diinisiasi AI butuh approval. V1 tidak memiliki fitur ini.

## 8. Data yang Dikirim ke AI

- **Dikirim:** teks hasil OCR, judul/caption tautan, catatan user.
- **Tidak dikirim (V1):** gambar asli. Jika OCR gagal, user mengisi manual (OPEN O5).
- Nama pihak ketiga dapat muncul di teks; user diberi tahu (`founder-lock.md` §16).

## 9. Kualitas AI

Diukur bukan hanya dari akurasi ekstraksi:

| Aspek | Pertanyaan | Metrik |
|---|---|---|
| Akurasi | Apakah tipe dan tanggal benar? | Persentase dikonfirmasi tanpa koreksi kritis (tipe/`deadline`/`start_at`) |
| Kepercayaan | Apakah user paham mengapa AI menghasilkan output ini? | Skala kepercayaan, alasan (wawancara) |
| Kontrol | Apakah kesalahan mudah diperbaiki? | Waktu koreksi; jumlah langkah |
| Friction | Apakah lebih cepat dibanding input manual? | Waktu dari share sampai dikonfirmasi |

Evaluasi awal memakai fixture (`docs/validation/fixtures.md`).

## 10. Kegagalan yang Dihindari

| Kegagalan | Dampak | Pencegah |
|---|---|---|
| Terlalu banyak otomatisasi | User kehilangan kontrol | Batasan §3 |
| Konteks salah | Informasi salah tempat | Tipe/tanggal mudah diedit |
| Suggestion fatigue | User mengabaikan AI | Tanpa saran yang didorong sistem |
| Terlalu yakin | Kepercayaan runtuh saat salah | Confidence dan peringatan §6 |

## 11. Desain AI

Setiap kemampuan AI harus menjawab: apakah ini membantu user menangkap informasi atau menjaga konteks? Jika tidak, tidak masuk V1.

AI gagal jika user merasa: "Saya harus menjelaskan semuanya ke AI", "Saya harus memeriksa pekerjaan AI terus", atau "Ini lebih ribet daripada Notes".
