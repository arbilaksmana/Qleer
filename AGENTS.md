# AGENTS.md

Aturan kerja untuk AI coding agent di repo **Qleer** (*Think qleerly. Act intentionally.*). File ini **menunjuk** ke dokumen; jangan menyalin isinya ke sini atau ke tempat lain.

## Baca dulu

0. `SESSION.md`: posisi terakhir dan langkah berikutnya. Baca pertama.
1. `docs/knowledge/founder-lock.md`: sumber kebenaran. Jika bertentangan dengan dokumen lain, Founder Lock menang.
2. `docs/prd/prototype-1.md`: cakupan pekerjaan saat ini.
3. `docs/knowledge/ai-behavior.md`: sebelum menyentuh apa pun yang terkait AI, prompt, atau ekstraksi.
4. `docs/knowledge/decision-log.md`: sebelum mengusulkan perubahan arah; cek apakah sudah pernah diputuskan atau ditolak.

## Fase saat ini

Spike 0 → Prototype-1 (loop capture saja) → Experiment 1. Posisi terbaru ada di `SESSION.md`.

**Jangan membangun** di Prototype-1: Attention View, Project, atau apa pun yang berstatus DEFERRED di Founder Lock §14 dan §17. Sinkronisasi CloudKit bersyarat (lihat Founder Lock §15.2).

## Batas AI (tidak boleh dilanggar dalam kode maupun prompt)

- Tidak menentukan prioritas, next action, breakdown task, atau jadwal.
- Tidak menentukan task selesai; hanya user yang menekan Done.
- Tidak membuat Project, tidak mendeteksi update/duplikat item lama (V1).
- Tidak ada auto-confirm: item hanya menjadi `active` lewat aksi user.
- Tidak mengarang informasi yang tidak ada di sumber; field dikosongkan dan `confidence` diturunkan.

## Konvensi teknis

- iOS-first, React Native + Expo **development build** (bukan Expo Go).
- Share Extension hanya menyimpan capture mentah; proses berat di app utama.
- OCR di perangkat (Apple Vision). **Hanya teks** yang dikirim ke AI API; gambar asli tidak dikirim.
- AI mengembalikan JSON terstruktur sesuai skema di `ai-behavior.md` §4; validasi sebelum dipakai.
- Capture harus langsung tersimpan sebelum proses apa pun; capture tidak boleh hilang.
- Model data, state, dan aturan reminder: ikuti Founder Lock §8–§10. Jangan menambah field atau state tanpa entri Decision Log.
- Lapisan penyimpanan harus bisa diganti (CloudKit ↔ lokal).
- **Kunci API tidak boleh masuk repositori** atau log. Panggilan AI langsung dari app hanya untuk uji tertutup (Founder Lock §15.3).
- Log eksperimen hanya mencatat metadata, bukan isi item.

## Cara bekerja

- Setiap fitur baru harus lolos Founder Rule (Founder Lock §20): membantu capture, konteks, atau awareness, dan muat ± 10 jam per minggu. Jika tidak jelas, tanyakan sebelum membangun.
- Kerjakan per langkah kecil yang bisa dijalankan dan diuji di perangkat; laporkan apa yang diverifikasi dan apa yang belum.
- Jika menemukan konflik atau celah di dokumen, sebutkan; jangan memilih diam-diam. Perbaikan spesifikasi dilakukan di dokumen sumbernya, bukan dengan menduplikasi aturan.
- Di akhir sesi kerja, perbarui `SESSION.md` (timpa, jangan menambah di bawah): hanya posisi dan langkah berikutnya, tanpa menyalin spesifikasi atau riwayat.
- Hasil Spike dicatat di `docs/validation/spike-log.md`. Keputusan baru dicatat sebagai entri baru di `docs/knowledge/decision-log.md`.
- Gunakan Bahasa Indonesia untuk dokumen dan komunikasi; kode dan identifier dalam bahasa Inggris.

## Struktur repo

```
SESSION.md        posisi terakhir (volatil)
docs/knowledge/   spesifikasi dan keputusan (stabil)
docs/prd/         PRD
docs/validation/  fixture, spike log, wawancara (terus bertambah)
docs/archive/     arsip dokumen lama; JANGAN dijadikan acuan
app/              kode aplikasi
```
