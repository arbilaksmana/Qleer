# User Research Insights — Qleer

## 1. Research Context

Dokumen ini berisi pemahaman terhadap masalah user, perilaku saat ini, workflow yang berjalan, serta pain points yang menjadi dasar pengembangan produk.

Primary research dilakukan berdasarkan pengalaman penggunaan langsung dari persona awal:

> Mahasiswa aktif dengan banyak komitmen paralel.

Konteks aktivitas:

- Kuliah dengan banyak mata kuliah
- Mengembangkan startup/project pribadi
- Mengerjakan freelance
- Aktif dalam komunitas IT
- Mengikuti lomba atau event
- Mengelola banyak deadline secara bersamaan

---

# 2. Primary User Persona

## Persona

### Active Student / Early Professional

User yang tidak hanya memiliki aktivitas akademik, tetapi juga menjalankan berbagai pekerjaan dan project paralel.

Contoh aktivitas:

```
Academic
├── Tugas kuliah
├── Project mata kuliah
└── Deadline assignment

Startup
├── Product development
├── User research
└── Business preparation

Freelance
├── Client request
├── Revision
└── Delivery

Community
├── Event
├── Collaboration
└── Networking

Competition
├── Research
├── Proposal
└── Submission
```

---

# 3. User Characteristics

## Banyak sumber pekerjaan

Informasi pekerjaan tidak datang dari satu tempat.

Sumber informasi:

- WhatsApp group
- Chat pribadi
- Instagram post
- Threads
- LMS kampus
- Email
- Browser
- Diskusi langsung

---

## Bekerja secara paralel

User jarang menyelesaikan satu hal sampai selesai sebelum berpindah ke hal lain.

Contoh:

```
Pagi:
Kuliah

Siang:
Freelance

Sore:
Startup

Malam:
Competition preparation
```

---

## Menggunakan waktu fleksibel

User tidak selalu memiliki blok waktu kerja formal.

Contoh:

- menunggu kelas
- perjalanan
- istirahat makan
- jeda antar aktivitas

User sering mengambil kesempatan kecil untuk mengerjakan pekerjaan.

---

## Tidak ingin melakukan administrasi produktivitas

User sudah mampu membuat daftar pekerjaan.

Masalahnya bukan membuat task.

Masalahnya adalah:

- menjaga daftar tetap relevan,
- mengetahui apa yang perlu diperhatikan,
- mengingat konteks pekerjaan sebelumnya.

---

# 4. Current Workflow

## Cara user saat ini menangkap informasi

Flow:

```
Informasi muncul

↓

Simpan sementara

↓

Pindahkan manual ke Notes / Notion

↓

Review kembali ketika ingat

↓

Kerjakan jika masih relevan
```

---

# 5. Current Tools Used

## Notes

Digunakan untuk:

- mencatat todo cepat,
- menyimpan ide,
- daftar pekerjaan.

Kelebihan:

- cepat,
- selalu tersedia.

Kekurangan:

- tidak memiliki konteks,
- tidak memahami hubungan antar pekerjaan.

---

## WhatsApp Self Chat

Digunakan sebagai inbox pribadi.

Contoh:

- forward informasi tugas,
- menyimpan link,
- mencatat reminder.

Kelebihan:

- sangat cepat,
- tempat informasi pertama muncul.

Kekurangan:

- informasi mudah tenggelam,
- sulit dicari kembali.

---

## Notion

Digunakan untuk project yang lebih serius.

Contoh:

- startup tracker,
- progress project.

Kelebihan:

- struktur kuat,
- cocok untuk dokumentasi.

Kekurangan:

- membutuhkan maintenance,
- terlalu berat untuk capture cepat.

---

# 6. Main Pain Points

## Pain Point 1: Information Fragmentation

### Problem

Informasi pekerjaan tersebar di berbagai platform.

Contoh:

```
Tugas kuliah:
LMS

Event:
Instagram

Diskusi:
WhatsApp

Research:
Browser

Ide:
Notes
```

Akibat:

User harus mengingat sendiri lokasi setiap informasi.

---

## Pain Point 2: Capture Friction

### Problem

User sering menemukan informasi penting ketika sedang melakukan aktivitas lain.

Contoh:

- melihat lomba saat browsing Instagram,
- mendapat tugas saat chat WhatsApp,
- mendapat ide saat diskusi.

Karena proses mencatat terlalu banyak langkah, user hanya menyimpan secara sementara.

---

## Pain Point 3: Context Loss

### Problem

User lupa alasan dan latar belakang sebuah task.

Contoh:

Task:

```
Competitor Analysis
```

Beberapa hari kemudian:

- kenapa saya melakukan ini?
- sumber informasinya dari mana?
- apa insight sebelumnya?

User harus mencari ulang.

---

## Pain Point 4: Overload ketika Banyak Task Aktif

### Problem

Ketika jumlah pekerjaan meningkat, user bingung menentukan perhatian.

Contoh:

```
Academic:
3 deadline

Startup:
5 pekerjaan

Freelance:
2 request

Competition:
1 submission
```

Masalah:

Bukan tidak memiliki task.

Masalah:

Tidak tahu kondisi keseluruhan.

---

## Pain Point 5: Planning Tidak Sesuai Realita

### Problem

Rencana sering berubah.

Penyebab:

- jadwal kuliah berubah,
- deadline bergeser,
- pekerjaan lebih besar dari perkiraan,
- muncul pekerjaan baru.

Akibat:

Planning harus terus disesuaikan.

---

# 7. Existing Behavior When Task Is Not Completed

Ketika task tidak selesai:

## Jika masih relevan

User:

- melanjutkan pekerjaan,
- reschedule secara manual,
- menyesuaikan dengan task lain.

---

## Jika sudah tidak relevan

Contoh:

- pendaftaran event sudah tutup,
- kesempatan sudah lewat.

Task ditinggalkan.

---

# 8. Current Productivity Problem Definition

Problem bukan:

> "User membutuhkan aplikasi untuk membuat daftar tugas."

User sudah bisa membuat daftar.

Problem sebenarnya:

> "User membutuhkan sistem yang membantu menangkap informasi, menjaga konteks, dan memahami pekerjaan yang perlu diperhatikan ketika banyak hal berjalan bersamaan."

---

# 9. Product Opportunity

Berdasarkan pain point di atas, peluang produk adalah:

## 1. Capture Assistant

Membantu user menangkap informasi dari berbagai sumber.

---

## 2. Context Preservation

Menyimpan hubungan antara:

- task,
- sumber informasi,
- attachment,
- aktivitas sebelumnya.

---

## 3. Attention Awareness

Membantu user melihat:

- deadline dekat,
- pekerjaan yang tertunda,
- perubahan kondisi.

Bukan menentukan apa yang harus dilakukan.

---

# 10. Key Insights

## Insight 1

User tidak kekurangan tempat menyimpan task.

User kekurangan sistem yang memahami konteks.

---

## Insight 2

Capture harus lebih cepat daripada mencatat manual.

Jika capture membutuhkan banyak langkah, user akan kembali menggunakan WhatsApp atau Notes.

---

## Insight 3

User tidak membutuhkan planner yang mengatur hidup.

User membutuhkan sistem yang membantu ketika kondisi berubah.

---

## Insight 4

Informasi pekerjaan memiliki nilai setelah terhubung dengan konteks.

Contoh:

Screenshot competitor tanpa konteks:

```
gambar random
```

Screenshot competitor dalam task:

```
Competitor Analysis
→ Startup MVP
→ Research phase
```

memiliki nilai lebih tinggi.

---

# 11. Research Assumptions to Validate

Hal yang masih perlu diuji:

1. Apakah user lain memiliki masalah yang sama dengan persona awal?

2. Apakah AI capture benar-benar mengurangi friction dibanding Notes/WhatsApp?

3. Berapa banyak automation yang dianggap membantu sebelum terasa mengganggu?

4. Apakah Attention View membantu user mengambil keputusan lebih cepat?

5. Apakah user mau menyimpan evidence dan knowledge jika prosesnya sangat ringan?

---

# Summary

User bukan membutuhkan aplikasi untuk membuat lebih banyak task.

User membutuhkan sistem yang:

```
Menangkap informasi
        ↓
Memahami konteks
        ↓
Menjaga memori pekerjaan
        ↓
Menunjukkan hal penting
```

Nilai utama produk berada pada pengurangan beban mengingat, bukan penambahan fitur manajemen tugas.