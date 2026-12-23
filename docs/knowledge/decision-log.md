# Decision Log — Qleer

**Terakhir diperbarui:** 30 September 2026 (basis v1.1)

## Purpose

Mencatat **mengapa** sebuah keputusan diambil, alternatif yang ditolak, dan statusnya. Spesifikasi lengkap ada di `founder-lock.md`; log ini tidak menduplikasinya.

## Aturan

- Hierarki: Founder Lock → Decision Log → PRD → dokumen pendukung.
- Decision Log hanya memuat **alasan dan alternatif**; spesifikasi tidak ditulis di sini.
- Status: **FINAL**, **PROVISIONAL**, **OPEN**, **DEFERRED**, **SUPERSEDED** (digantikan keputusan lain yang disebut eksplisit).
- Penomoran 01–22 dipertahankan dari v1.0 agar rujukan lama tetap valid. Keputusan baru mulai dari 23.

---

## Decision 01: Capture-First — FINAL

**Decision:** Produk berfokus pada capture terlebih dahulu; user tidak dipaksa membuat struktur sebelum memasukkan informasi.

**Reason:** Masalah utama bukan ketiadaan task manager, melainkan informasi tersebar dan konteks hilang.

**Rejected:** Planning-first (membuat project/struktur dulu), karena menambah friction.

---

## Decision 02: Bukan AI Project Manager — FINAL

**Decision:** AI berperan sebagai Capture Assistant, Context Assistant, Information Organizer. Bukan project manager, coach, atau pengambil keputusan.

**Reason:** AI tidak memiliki seluruh konteks hidup user.

---

## Decision 03: Task Lifecycle Sederhana — FINAL

**Decision:** Task hanya `TODO → DONE`.

**Reason:** Status tambahan menambah administrasi.

**Rejected:** Planned, Active, Review, Cancelled. (Kebutuhan "tidak relevan lagi" dijawab oleh Archive, Decision 11.)

---

## Decision 04: User Menentukan Selesai — FINAL

**Decision:** Task selesai ketika user menekan Done. AI tidak menentukan completion.

**Reason:** Definisi selesai bersifat subjektif.

---

## Decision 05: Klasifikasi AI — FINAL

**Decision:** Empat tipe: Task, Event, Reference, Information.

**Opportunity** bukan tipe. Peluang (lomba, undangan, tawaran) disimpan sebagai `type = information` dengan `needs_decision = true`.

`needs_decision` hilang ketika user mengubah tipe menjadi Task, meng-archive, atau menandai "sudah diputuskan" (spesifikasi: Founder Lock §10.2). Konversi Information → Task mempertahankan data. **Tidak ada konversi ke Project**; user membuat Project secara manual lalu menautkan item.

**Reason:** Empat tipe cukup; "opportunity" adalah keadaan keputusan user, bukan objek.

**Rejected:** Tipe kelima "Opportunity".

---

## Decision 06: One Item Model — FINAL

**Decision:** Semua hasil capture memakai satu entitas `Item`. Skema lengkap di Founder Lock §9.

**Perubahan dari v1.0:** `area_id` dan `parent_id` dihapus dari V1; `deadline` menjadi field umum semua tipe; ditambah `capture_state`, `needs_decision`, `source_kind`, `source_url`, `ai_snapshot`; Event punya `start_at`/`end_at`.

**Reason:** Memudahkan perubahan tipe, koreksi AI, penyimpanan konteks, dan pengukuran koreksi.

---

## Decision 07: Project Manual — FINAL

**Decision:** Project adalah container, bukan tipe Item. Dibuat **manual** oleh user. AI tidak membuat Project dan, di V1, tidak menyarankan penautan ke Project. Project masuk V1 (bukan di Prototype-1).

**Reason:** Project adalah struktur kerja user; membuatnya adalah keputusan organisasi. Saran AI adalah bagian yang paling mahal dan bisa menunggu.

**Rejected:** Project otomatis dari AI; Project ditunda seluruhnya (tugas dari kuliah, startup, dan freelance cepat bercampur tanpa Project).

---

## Decision 08: Attention, Bukan Recommendation — FINAL

**Decision:** Home menjawab "Apa yang perlu saya perhatikan?", bukan "Apa yang harus saya kerjakan?". Komposisi dan aturan: Founder Lock §10.1 (lihat Decision 28 untuk ambang).

**Reason:** Masalahnya adalah awareness ketika banyak pekerjaan aktif, bukan daftar perintah.

---

## Decision 09: AI Tidak Membuat Next Action — FINAL

**Decision:** AI tidak otomatis membuat langkah berikutnya, breakdown task, atau rekomendasi tindakan.

**Reason:** AI tidak tahu kemampuan, prioritas, dan kondisi aktual user.

**Catatan:** Filter yang dipicu user (mis. "tampilkan yang kecil") dan saran yang didorong sistem adalah hal berbeda; keduanya di luar V1 (bergantung pada Effort, Decision 10).

---

## Decision 10: Effort Size Ditunda — DEFERRED

*(Sebelumnya berlabel SUPERSEDED, yang ambigu; kini DEFERRED.)*

**Decision:** Effort Size tidak masuk V1.

**Reason:** Belum terbukti mendukung alur capture → konteks → awareness. Attention tidak memakainya.

**Future:** Dipertimbangkan jika muncul kebutuhan filter yang dipicu user untuk waktu luang singkat.

---

## Decision 11: Archive sebagai Visibility — FINAL

**Decision:** Archive bukan status, melainkan `visibility` (`ACTIVE` / `ARCHIVED`), berlaku untuk semua tipe Item dan Project.

**Behavior:** Keluar dari Attention, tetap bisa dicari, history tetap. Hanya user yang meng-archive. Item Event/Information yang tanggalnya sudah lewat otomatis tidak tampil di Attention sebagai **aturan tampilan** (tidak mengubah data, sehingga tidak perlu approval).

**Reason:** `task_status` menjawab "apakah selesai?"; `visibility` menjawab "apakah masih relevan?".

---

## Decision 12: AI Create vs Modify — FINAL (prinsip) / DEFERRED (fitur)

**Decision:**

- Membuat item baru: AI boleh membantu.
- Mengubah item lama yang diinisiasi AI: butuh approval user.
- **V1:** hanya create dan edit manual. Deteksi update ("kelas pindah Jumat") dan deteksi duplikat **ditunda**.

**Reason:** Mencocokkan capture baru dengan item lama adalah kemampuan AI yang paling sulit dan tidak diperlukan untuk memvalidasi hipotesis inti. Contoh update di dokumen lama memakai Commitment yang bukan bagian V1.

**Risiko diterima:** Pengumuman yang sama dari beberapa grup dapat menjadi item ganda; user menghapus manual.

---

## Decision 13: Capture State Model — PROVISIONAL

**Decision:** Capture langsung tersimpan sebagai item mentah. AI berjalan di background. State: `processing → ready_for_review → active` (+ `failed`). Tidak ada auto-confirm. Reminder untuk deadline terdeteksi tetap aktif walau item belum dikonfirmasi, berlabel "(belum dikonfirmasi)". Spesifikasi: Founder Lock §8.

**Reason:**

- Menghilangkan risiko capture hilang jika user menutup preview.
- Menjaga kecepatan capture (user tidak menunggu AI).
- Deadline dari screenshot yang belum dikonfirmasi tetap tidak terlewat, yaitu masalah inti produk.

**Rejected:**

- Konfirmasi sinkron sebelum tersimpan: user menunggu AI; reminder baru aktif setelah konfirmasi; capture bisa hilang.
- Langsung aktif tanpa konfirmasi: mengurangi kontrol dan kepercayaan (tetap diuji sebagai varian, H03).

**Risiko:** Item `ready_for_review` menumpuk menjadi inbox de facto.

**Validation:** Ukur waktu sampai dikonfirmasi dan persentase dikonfirmasi ≤ 24 jam (`validation-plan.md`, Experiment 1).

---

## Decision 14: Arsitektur Pemrosesan AI — PROVISIONAL

**Decision:** Hybrid: OCR di perangkat (Apple Vision) + pengambilan metadata tautan; teks dikirim ke AI API untuk klasifikasi dan ekstraksi terstruktur. Gambar asli tidak dikirim ke AI di V1.

**Reason:** Menyeimbangkan privasi, kualitas AI, dan kecepatan pengembangan.

**Validasi:** Spike S3, S4, S6.

---

## Decision 15: Attachment Policy — FINAL

**Decision:** Gambar asli, teks OCR, dan metadata tautan disimpan. User dapat melihat dan menghapus.

**Reason:** Gambar membawa konteks yang mungkin hilang dari OCR (mis. logo penyelenggara, tata letak).

---

## Decision 16: Platform iOS-First dengan React Native + Expo — FINAL (platform) / PROVISIONAL (stack)

**Decision:** Platform pertama iOS. Diimplementasikan dengan React Native + Expo (development build), bukan Swift native.

**Reason:** Produk bergantung pada Share Extension, notifikasi lokal, Apple Vision, dan ekosistem iOS. Stack dipilih founder; developer tunggal, ± 10 jam/minggu, pemula iOS.

**Risiko:** Share Extension dan modul native (Vision, CloudKit) di Expo memerlukan config plugin/modul kustom. Diverifikasi di Spike 0.

**Catatan:** Menggantikan formulasi "iOS Native First" di v1.0.

---

## Decision 17: Identitas dan Akun — PROVISIONAL

*(Menggantikan "Anonymous account + optional account linking" dari v1.0: **SUPERSEDED** oleh keputusan ini dan Decision 24.)*

**Decision:** Tidak ada akun aplikasi di V1. Identitas mengikuti akun iCloud user melalui CloudKit. Sign in with Apple dan Google dihapus dari V1.

**Reason:** Tanpa backend akun, onboarding lebih ringan, dan beban pengembangan lebih kecil.

**Fallback:** Jika CloudKit tidak layak (Decision 24), penyimpanan lokal tanpa akun.

---

## Decision 18: Notification Policy — PROVISIONAL

**Decision:** V1 hanya **deadline reminder**. Pemicu: `deadline` (semua tipe) dan `start_at` (Event). Waktu: 24 jam sebelum dan 08.00 hari H; tanpa jam → 08.00 H-1 dan H. Tanpa konfigurasi user. Item belum dikonfirmasi tetap terjadwal, berlabel. Deadline yang sudah lewat saat capture tidak dijadwalkan dan diberi peringatan di preview. Spesifikasi: Founder Lock §10.3.

**Tidak termasuk:** notifikasi rekomendasi AI, inactivity, produktivitas.

**Reason:** Menghindari notification fatigue; konfigurasi adalah administrasi.

**Penambahan (1 Okt 2026):** pengingat yang waktunya sudah lewat saat penjadwalan dilewati, yang masih di depan tetap dijadwalkan. Mencegah notifikasi "24 jam sebelum" muncul seketika setelah capture.

---

## Decision 19: Commitment — DEFERRED

**Decision:** Commitment (jadwal tetap) tidak masuk V1. Diuji hanya sebagai mockup (Experiment 3).

**Reason:** Belum punya konsumen jelas; membutuhkan recurrence, exception, dan zona waktu yang mendorong produk menjadi kalender.

**Kondisi ditinjau ulang:** Experiment 3 menunjukkan Commitment membuat Attention jauh lebih berguna.

---

## Decision 20: Validasi Sebelum Scaling — FINAL

**Decision:** Sebelum membangun fitur kompleks: (1) wawancara user, (2) Capture Replacement Test, (3) tes konsep Attention. Riset saat ini berasal dari pengalaman founder (n=1).

**Reason:** Menghindari membangun fitur berdasarkan asumsi.

---

## Decision 21: Target Validasi — PROVISIONAL

**Decision:** Experiment 1 menguji: "Apakah user mau mengganti sebagian workflow Notes/WhatsApp untuk capture informasi penting?" Kanal: prototipe iOS langsung (bukan Wizard-of-Oz), 5–10 peserta, 14 hari. Ukuran dan ambang: `validation-plan.md`.

**Sinyal sukses:** capture berulang, item dibuka kembali, item membantu pekerjaan; bukan sekadar jumlah capture.

---

## Decision 22: V1 Philosophy — FINAL

**Decision:** Setiap fitur harus membantu salah satu: capture informasi, menjaga konteks, atau meningkatkan awareness. Untuk yang lolos: harus muat dalam ± 10 jam/minggu.

---

## Decision 23: Penyedia AI — OPEN

**Decision:** Belum dipilih. Kandidat utama: OpenAI API.

**Kriteria evaluasi (Spike S6, fixture bahasa Indonesia/Inggris):** akurasi ekstraksi tanggal/judul/tipe, kepatuhan pada output JSON terstruktur, latensi, biaya per capture, kebijakan penggunaan dan retensi data API.

---

## Decision 24: Penyimpanan dan Sinkronisasi — PROVISIONAL

**Decision:** Target penyimpanan: CloudKit (iCloud pribadi user), dengan sinkronisasi antar perangkat.

**Reason:** Tidak perlu membangun backend dan akun sendiri; data tetap di iCloud user (menguntungkan privasi).

**Risiko:** Tidak ada dukungan Expo siap pakai; kemungkinan butuh modul native Swift; pengguna harus login iCloud.

**Aturan fallback:** Jika S5 melebihi batas waktu spike, Prototype-1 memakai penyimpanan lokal di balik lapisan yang bisa diganti; sinkronisasi masuk V1 setelah validasi.

---

## Decision 25: Panggilan AI Tanpa Proxy — PROVISIONAL, RISIKO DITERIMA

**Decision:** Untuk uji tertutup, app memanggil AI API langsung.

**Risiko:** Kunci API dapat diekstrak dari bundle.

**Mitigasi wajib:** kunci khusus dengan batas biaya keras, hanya TestFlight ke peserta dikenal, kunci dicabut setelah validasi, tidak masuk repositori.

**Gerbang keras:** Proxy backend wajib sebelum rilis publik.

---

## Decision 26: Search Minimal — FINAL

**Decision:** Pencarian kata kunci pada judul, deskripsi, catatan, teks OCR, dan metadata tautan; item ARCHIVED ikut dicari.

**Reason:** "Cari kembali konteks" adalah problem inti; tanpa search, kriteria sukses "mudah menemukan kembali" tidak terukur.

---

## Decision 27: Subtask Tidak Masuk V1 — FINAL

**Decision:** Tidak ada subtask. `parent_id` dihapus dari V1.

**Reason:** Subtask adalah pintu menuju manajemen proyek kompleks; AI breakdown juga dilarang (Decision 09).

---

## Decision 28: Aturan Attention — PROVISIONAL

**Decision:** Sinyal Attention: deadline mendekat (≤ 7 hari), event mendekat (≤ 7 hari), overdue, perlu keputusan, tidak diperbarui (Task `TODO` tanpa perubahan data ≥ 14 hari), menunggu review. Membuka item tidak dihitung sebagai aktivitas. Event/Information yang tanggalnya lewat tidak tampil. Tanpa skor/ranking. Detail: Founder Lock §10.1.

**Reason:** Aturan eksplisit mencegah Attention menjadi task list dengan nama lain dan membuat alasan tiap baris dapat dijelaskan.

**Validasi:** Experiment 2 (ambang 7 dan 14 hari adalah tebakan awal).

---

## Decision 29: Fase Kerja dan Cakupan Prototype-1 — PROVISIONAL

**Decision:** Spike 0 → Prototype-1 (loop capture) → Experiment 1. Attention dan Project **tidak** dibangun di Prototype-1; Attention diuji dulu lewat mockup (Experiment 2). Tabel scope: `founder-lock.md` §17.2.

**Reason:** Dengan ± 10 jam/minggu, prototipe pertama harus membuktikan hipotesis inti (capture replacement) dengan komponen paling sedikit.

**Fallback:** Jika Prototype-1 melewati batas waktu, Experiment 1 dijalankan sebagai Wizard-of-Oz.

---

## Decision 30: Gerbang Hypothesis PRD dan PRD V1 — FINAL

**Decision:** Sekarang ditulis **Hypothesis PRD** yang dibatasi pada Prototype-1. **PRD V1 penuh** hanya ditulis jika decision rule di `validation-plan.md` (gate G1–G4) terpenuhi.

**Reason:** Validation Plan mensyaratkan bukti sebelum PRD V1; PRD sebelum bukti akan berisi asumsi yang tampak seperti keputusan.

---

## Decision 31: Privasi Minimum untuk Uji Tertutup — FINAL

**Decision:** Persetujuan peserta; hanya teks dikirim ke penyedia AI; user dapat menghapus lampiran/item/semua data; log eksperimen hanya metadata kecuali diizinkan. Detail: Founder Lock §16.

**Reason:** Screenshot mengandung data pihak ketiga.

---

## Decision 32: Riwayat Perubahan Lewat Decision Log dan Git — FINAL

**Decision:** Tidak ada `CHANGELOG.md` terpisah. Perubahan arah dan spesifikasi dicatat sebagai entri Decision Log (alasan, alternatif, status); riwayat isi dokumen oleh git.

**Reason:** Decision Log sudah memuat alasan, alternatif yang ditolak, status, dan catatan perubahan (mis. "Perubahan dari v1.0" di Decision 06, SUPERSEDED di Decision 17). File tambahan hanya menduplikasi dan menjadi satu tempat lagi yang bisa usang.

**Rejected:** `CHANGELOG.md` terpisah.

---

## Decision 33: Nama dan Tagline — FINAL (nama) / OPEN (ketersediaan)

**Decision:** Nama produk **Qleer** (menggantikan nama kerja "Todolist App V1"). Tagline: *Think qleerly. Act intentionally.*

**Reason:** Pilihan founder. Tagline selaras dengan batas AI: user yang berpikir jernih dan memutuskan, AI hanya membantu memahami.

**Catatan:** "Act intentionally" berarti user bertindak atas keputusannya sendiri. Tagline tidak boleh dipakai sebagai pembenaran fitur rekomendasi atau next action (Decision 09).

**Risiko:** Ketersediaan nama (App Store, domain, merek) belum dicek. Cek sebelum rilis publik; tidak menghalangi Prototype-1.

