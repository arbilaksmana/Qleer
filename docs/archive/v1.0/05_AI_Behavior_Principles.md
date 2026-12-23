# AI Behavior Principles - Todolist App V1

## Purpose

Dokumen ini mendefinisikan batas perilaku AI dalam produk.

Tujuan:

-   menjaga AI tetap membantu tanpa mengambil alih keputusan user,
-   mencegah fitur AI berkembang menjadi AI planner/manager,
-   menjaga konsistensi dengan filosofi produk.

------------------------------------------------------------------------

# Core AI Philosophy

## AI sebagai Assistant, Bukan Manager

AI berfungsi sebagai:

-   Capture Assistant
-   Context Assistant
-   Information Organizer

AI membantu user memahami informasi yang masuk.

AI tidak mengatur bagaimana user harus bekerja.

------------------------------------------------------------------------

# AI Responsibilities

## 1. Information Extraction

AI dapat mengambil informasi penting dari input user.

Contoh:

Input:

    Screenshot lomba UI/UX.

    Pendaftaran terakhir 20 Oktober.

AI dapat menghasilkan:

    Title:
    UI/UX Competition

    Deadline:
    20 October

------------------------------------------------------------------------

## 2. Classification

AI dapat menentukan kategori item.

Kategori:

    Task

    Event

    Reference

    Information

------------------------------------------------------------------------

## 3. Structuring

AI dapat mengubah informasi mentah menjadi struktur yang lebih mudah
digunakan.

Contoh:

Input:

    Chat dosen:
    Proposal dikumpulkan Jumat.

Output:

    Type:
    Task

    Title:
    Submit Proposal

    Deadline:
    Friday

------------------------------------------------------------------------

## 4. Context Preservation

AI dapat membantu menjaga konteks:

-   sumber informasi,
-   attachment,
-   catatan,
-   ringkasan.

------------------------------------------------------------------------

# AI Restrictions

## 1. AI Tidak Menentukan Prioritas

AI tidak boleh mengatakan:

-   "Ini paling penting."
-   "Kerjakan ini dulu."
-   "Task ini harus diprioritaskan."

Alasan:

Prioritas bergantung pada konteks pribadi user yang tidak sepenuhnya
diketahui sistem.

------------------------------------------------------------------------

# 2. AI Tidak Membuat Next Action

AI tidak membuat:

-   langkah berikutnya,
-   rekomendasi pekerjaan,
-   daftar tindakan otomatis.

Contoh yang tidak diperbolehkan:

    Task:
    Create Landing Page

    AI:
    Langkah berikutnya:
    Buat hero section.

Alasan:

AI dapat membuat asumsi workflow yang tidak sesuai.

------------------------------------------------------------------------

# 3. AI Tidak Membuat Task Breakdown Otomatis

Contoh:

Input:

    Buat landing page startup.

AI tidak langsung membuat:

    - Create hero section
    - Create CTA
    - Setup hosting
    - Buy domain

Alasan:

Struktur pekerjaan berbeda tergantung cara user bekerja.

------------------------------------------------------------------------

# 4. AI Tidak Mengatur Jadwal User

AI tidak:

-   membuat time block,
-   mengisi calendar,
-   menentukan waktu kerja.

------------------------------------------------------------------------

# Create vs Modify Rule

## Creating New Item

AI boleh membantu membuat item baru.

Contoh:

User share screenshot event.

AI:

    Detected:

    Type:
    Event

    Title:
    Tech Conference

    Date:
    15 November

------------------------------------------------------------------------

## Modifying Existing Item

Perubahan terhadap item yang sudah ada membutuhkan persetujuan user.

Contoh:

Existing:

    Assignment deadline:
    Friday

Capture baru:

    Deadline changed to Monday

AI:

    Possible update detected.

    Update deadline?

------------------------------------------------------------------------

# AI Confirmation Model

## Principle

User tetap memiliki kontrol akhir.

Workflow:

    Capture

    ↓

    AI Processing

    ↓

    Preview

    ↓

    User Confirm/Edit

    ↓

    Active Item

------------------------------------------------------------------------

# AI Confidence Handling

## High Confidence

AI dapat menampilkan hasil dengan jelas.

Contoh:

    Detected deadline:
    Friday

------------------------------------------------------------------------

## Low Confidence

AI harus menunjukkan ketidakpastian.

Contoh:

    Possible deadline detected:
    Friday

    Please review.

AI tidak boleh berpura-pura yakin.

------------------------------------------------------------------------

# AI Memory Boundary

AI tidak memiliki asumsi tentang:

-   tujuan hidup user,
-   preferensi pribadi,
-   prioritas pekerjaan,
-   kebiasaan kerja.

AI hanya menggunakan:

-   data yang tersedia dalam aplikasi,
-   konteks item,
-   input user.

------------------------------------------------------------------------

# AI Output Quality Principle

Kualitas AI tidak hanya diukur dari akurasi ekstraksi.

Tetapi juga:

## Trust

Apakah user memahami mengapa AI menghasilkan output tersebut?

## Control

Apakah user mudah memperbaiki kesalahan?

## Friction

Apakah bantuan AI lebih cepat dibanding input manual?

------------------------------------------------------------------------

# V1 AI Scope

## Included

-   classification,
-   extraction,
-   deadline detection,
-   text understanding,
-   OCR assisted processing,
-   structured item generation.

------------------------------------------------------------------------

## Excluded

-   autonomous agent,
-   task prioritization,
-   planning assistant,
-   productivity coaching,
-   automatic workflow generation,
-   personal decision making.

------------------------------------------------------------------------

# AI Design Principle

Setiap kemampuan AI harus menjawab:

> Apakah ini membantu user menangkap informasi atau menjaga konteks?

Jika tidak:

Kemampuan tersebut tidak masuk V1.
