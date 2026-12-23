# User Workflow Model v1.1 - Todolist App V1

**Versi:** 1.1 · **Tanggal:** 30 September 2026

## Purpose

Menjelaskan bagaimana user berinteraksi dengan produk, dari menerima informasi sampai informasi menjadi konteks yang dapat dipakai kembali. Dasar untuk UX, validasi prototipe, dan PRD. Spesifikasi rinci: `09_Founder_Lock_v1.1`.

## 1. Masalah Saat Ini

```
Informasi masuk → Simpan sementara (WhatsApp / Notes / Save Post) → Terkubur → Konteks hilang → Tugas atau peluang terlewat
```

## 2. Prinsip Workflow

> Capture first, organize lightly.

- User tidak membuat struktur sebelum memasukkan informasi.
- **Capture tidak boleh hilang**: langsung tersimpan begitu dibagikan.
- Produk mengikuti alur kerja user yang berubah-ubah, bukan sebaliknya.

## 3. Alur Utama

### Step 1: Informasi muncul

Sumber: pesan WhatsApp, postingan Instagram, screenshot, email, website, LMS.

### Step 2: Capture

Tiga jalur:

1. **Share Extension** (URL, teks, gambar)
2. **Import** screenshot/foto
3. **Teks** langsung di app

Ekstensi hanya menyimpan capture mentah, lalu selesai. Field catatan opsional boleh ada, tanpa kewajiban mengisi.

### Step 3: Diproses di belakang layar (`processing`)

- OCR di perangkat (gambar).
- Pengambilan metadata tautan (judul, caption, gambar pratinjau).
- Teks dikirim ke AI: klasifikasi, judul, tanggal, `needs_decision`.
- Offline: capture menunggu, diproses saat online.
- Gagal: `failed`, item tetap tersimpan; bisa diulang atau diisi manual.

### Step 4: Review (`ready_for_review`)

Saat user membuka app, item siap direview tampil dengan penanda di daftar. User dapat:

- menerima,
- mengedit (tipe, judul, tanggal),
- membuang.

Tidak ada auto-confirm. Reminder untuk deadline terdeteksi sudah berjalan sejak `processing`, berlabel "(belum dikonfirmasi)".

### Step 5: Item aktif (`active`)

Item mengikuti perilaku normal: Attention, reminder, pencarian.

## 4. Realita Input per Sumber

Hasil awal uji berbagi ke Notes (30 September 2026); belum diverifikasi untuk ekstensi kita (Spike S1):

| Sumber | Yang diterima | Alur di produk |
|---|---|---|
| Instagram (bagikan postingan) | URL + nama akun | Ambil metadata/gambar dari URL, OCR gambar. Jika gagal: minta user membagikan screenshot |
| WhatsApp teks | Teks | Langsung ke AI |
| WhatsApp gambar + teks | Kemungkinan hanya gambar | OCR gambar; catatan opsional untuk caption |
| Foto / screenshot | Gambar | OCR |

**Contoh nyata (fixture F1):** poster Company Visit dengan dua tanggal, pelaksanaan 30 September dan batas pendaftaran 20 September. Pada capture 30 September, batas pendaftaran sudah lewat. AI menampilkan peringatan di preview, tidak menjadwalkan reminder untuk tanggal yang lewat.

## 5. Alur per Tipe

| Tipe | Contoh | Perilaku |
|---|---|---|
| Task | "Submit proposal Jumat" | `TODO` → user menekan Done |
| Event | Seminar 15 November; poster acara | Punya `start_at`; tampil sebagai event mendekat |
| Reference | Artikel competitor | Disimpan dengan sumber dan ringkasan; bisa dicari |
| Information | Info lomba; ajakan volunteer | Bisa `needs_decision`; dapat diubah menjadi Task |

**Peluang** (lomba, undangan): Information + `needs_decision`. Jika user memutuskan ikut, ubah menjadi Task (data dipertahankan). `needs_decision` hilang setelah diubah, di-archive, atau ditandai "sudah diputuskan".

## 6. Project

Project adalah container manual. User membuat Project lalu menautkan item. AI tidak membuat Project dan di V1 tidak menyarankan penautan. Item boleh tanpa Project. (Tidak ada di Prototype-1.)

## 7. Perubahan pada Item Lama

**V1:** hanya edit manual oleh user. Capture baru selalu menjadi item baru; AI tidak mendeteksi bahwa itu update dari item lama, dan tidak mendeteksi duplikat (DEFERRED).

**Prinsip yang tetap:** setiap perubahan yang diinisiasi AI pada item lama butuh persetujuan.

## 8. Attention

Saat membuka app, user melihat: **Apa yang perlu saya perhatikan?**

Sinyal: deadline mendekat (≤ 7 hari), event mendekat (≤ 7 hari), overdue, perlu keputusan, tidak diperbarui (Task `TODO` ≥ 14 hari tanpa perubahan data), menunggu review. Setiap baris menampilkan alasan.

Attention tidak: memilih pekerjaan, memberi next action, atau memberi skor. Membuka item tidak dihitung sebagai aktivitas. (Bentuk final diuji di Experiment 2; tidak ada di Prototype-1.)

## 9. Reminder

```
Deadline / start_at mendekat → 24 jam sebelum + 08.00 hari H → notifikasi lokal
```

Tidak ada notifikasi inactivity, notifikasi AI, atau rekomendasi. Tidak ada konfigurasi.

## 10. Archive

Digunakan ketika item tidak lagi relevan (mis. pendaftaran ditutup). Item ARCHIVED: keluar dari Attention, tetap tersimpan, tetap bisa dicari. Event/Information yang tanggalnya lewat otomatis tidak tampil di Attention tanpa mengubah data.

## 11. Search

Pencarian kata kunci pada judul, deskripsi, catatan, teks OCR, dan metadata tautan. Archive ikut dicari.

## 12. Koreksi Error

AI tidak selalu benar. User harus mudah: mengubah tipe, memperbaiki tanggal, mengedit judul, membuang hasil AI, menghapus item.

## 13. Skenario Kegagalan yang Dihindari

| Kegagalan | Pencegah |
|---|---|
| Terlalu banyak setup saat capture | Capture satu langkah; struktur menyusul |
| User menjadi operator AI | Tanpa pertanyaan berulang; AI tidak meminta keputusan selain review |
| Antrean review menumpuk (inbox de facto) | Ukur pending age; tampilkan hanya sebagai penanda/hitungan, bukan layar antrean |
| Capture hilang saat proses gagal | Simpan mentah dulu |
| Reminder salah karena AI salah | Label "(belum dikonfirmasi)"; koreksi mudah |

## 14. Loop V1 Lengkap

```
Informasi muncul → Capture (tersimpan seketika) → AI memahami → User review
→ Item aktif → Konteks tersimpan → Attention / Reminder → User menyelesaikan atau meng-archive
```

## 15. Non-Goals

Tidak ada: penjadwalan otomatis, time blocking, rekomendasi task AI, pengganti kalender, manajemen proyek otomatis.
