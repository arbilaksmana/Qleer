# V1 Scope Boundaries - Todolist App

## Purpose

Dokumen ini mendefinisikan batasan fitur V1 berdasarkan:

-   Founder Lock v1.0
-   Product Decision Log
-   Validation Plan

Tujuannya adalah menjaga agar V1 fokus pada core problem:

> Membantu user menangkap informasi penting, menjaga konteks, dan
> mengetahui apa yang perlu diperhatikan.

------------------------------------------------------------------------

# V1 Product Goal

Membuktikan apakah workflow berikut memberikan value:

    Capture information

    ↓

    AI understands information

    ↓

    User confirms

    ↓

    Context preserved

    ↓

    User can find and revisit information

------------------------------------------------------------------------

# V1 Core Experience

## 1. Capture

User dapat memasukkan informasi melalui:

### Must Have

-   Share Extension
-   Screenshot capture/import
-   Text capture

Contoh:

-   screenshot Instagram event,
-   screenshot WhatsApp deadline,
-   text reminder,
-   URL artikel.

------------------------------------------------------------------------

# 2. AI Processing

AI membantu mengubah informasi mentah menjadi struktur yang dapat
digunakan.

## AI Responsibilities

AI dapat:

-   mendeteksi tipe informasi,
-   mengambil judul,
-   mengambil deadline/tanggal,
-   mengambil detail penting,
-   membuat struktur item.

------------------------------------------------------------------------

## AI Tidak Melakukan

AI tidak:

-   menentukan prioritas,
-   membuat jadwal user,
-   membuat next action,
-   membuat task breakdown,
-   menyuruh user mengerjakan sesuatu.

------------------------------------------------------------------------

# 3. User Confirmation

Hasil AI ditampilkan sebelum menjadi item aktif.

Flow:

    Capture

    ↓

    AI Processing

    ↓

    Preview

    ↓

    User Confirm/Edit

    ↓

    Active Item

Tujuan:

-   meningkatkan trust,
-   memberikan kontrol kepada user.

------------------------------------------------------------------------

# 4. Item Management

Semua hasil capture menggunakan satu model Item.

## Item Type

    Task

    Event

    Reference

    Information

------------------------------------------------------------------------

## Task

Task memiliki:

    TODO

    DONE

Selesai ketika user menekan Done.

------------------------------------------------------------------------

## Event

Digunakan untuk:

-   acara,
-   deadline event,
-   jadwal tertentu.

------------------------------------------------------------------------

## Reference

Digunakan untuk:

-   artikel,
-   dokumen,
-   sumber informasi.

------------------------------------------------------------------------

## Information

Digunakan untuk:

-   informasi yang belum membutuhkan tindakan,
-   opportunity,
-   hal yang perlu diputuskan.

------------------------------------------------------------------------

# 5. Attachment

V1 mendukung penyimpanan:

-   screenshot asli,
-   hasil OCR text.

User dapat:

-   melihat attachment,
-   menghapus attachment.

------------------------------------------------------------------------

# 6. Attention View

## Goal

Membantu user memahami:

> Apa yang perlu saya perhatikan?

------------------------------------------------------------------------

## Attention Menampilkan

-   deadline mendekat,
-   overdue task,
-   item membutuhkan keputusan,
-   perubahan informasi,
-   item lama tidak diperbarui.

------------------------------------------------------------------------

## Attention Tidak Menampilkan

-   rekomendasi pekerjaan,
-   next action,
-   "kerjakan ini sekarang".

------------------------------------------------------------------------

# 7. Reminder

## V1 Notification

Hanya:

    Deadline Reminder

------------------------------------------------------------------------

Tidak termasuk:

-   AI productivity reminder,
-   task recommendation,
-   inactivity reminder.

------------------------------------------------------------------------

# 8. Authentication

## Model

Anonymous account sebagai default.

Optional:

-   Sign in with Apple
-   Google Sign In

------------------------------------------------------------------------

Tujuan:

Mengurangi friction onboarding.

------------------------------------------------------------------------

# V1 Must Have Features

  Feature                  Status
  ------------------------ -----------
  iOS Native App           Must Have
  Share Extension          Must Have
  Screenshot Capture       Must Have
  AI Classification        Must Have
  Deadline Extraction      Must Have
  User Confirmation Flow   Must Have
  Item Model               Must Have
  Task TODO/DONE           Must Have
  Attachment Storage       Must Have
  Deadline Reminder        Must Have

------------------------------------------------------------------------

# Experimental Features

Fitur yang dapat diuji setelah core loop berjalan.

## Commitment Context

Contoh:

    Class Database

    Monday

    08.00-10.00

Batas:

-   hanya konteks,
-   tidak melakukan scheduling.

------------------------------------------------------------------------

## App Intent / Shortcut

Contoh:

-   Back Tap automation,
-   Siri Shortcut.

------------------------------------------------------------------------

# Out of Scope V1

## Productivity Planning

Tidak termasuk:

-   daily planner,
-   time blocking,
-   calendar replacement,
-   automatic scheduling.

------------------------------------------------------------------------

## AI Agent Behavior

Tidak termasuk:

-   autonomous planning,
-   task recommendation,
-   priority decision,
-   personal productivity coach.

------------------------------------------------------------------------

## Task Management Complexity

Tidak termasuk:

-   automatic subtasks,
-   dependency management,
-   advanced project planning.

------------------------------------------------------------------------

## Collaboration

Tidak termasuk:

-   team workspace,
-   sharing,
-   collaboration.

------------------------------------------------------------------------

## Advanced Knowledge System

Tidak termasuk:

-   knowledge graph,
-   AI memory,
-   semantic knowledge base.

------------------------------------------------------------------------

## Advanced AI Infrastructure

Tidak termasuk:

-   full local AI model,
-   custom LLM training.

------------------------------------------------------------------------

# Technical Boundary

## Platform

iOS Native.

------------------------------------------------------------------------

## AI Architecture Direction

Hybrid:

Device:

    Image

    ↓

    Apple Vision OCR

    ↓

    Text extraction

Cloud:

    Text

    ↓

    AI Processing

    ↓

    Structured Item

------------------------------------------------------------------------

# V1 Success Criteria

V1 dianggap berhasil jika:

1.  User menggunakan capture workflow secara berulang.
2.  User memasukkan informasi penting ke aplikasi.
3.  User membuka kembali item yang pernah disimpan.
4.  User merasa konteks pekerjaan lebih mudah ditemukan dibanding
    Notes/WhatsApp.

------------------------------------------------------------------------

# Scope Principle

Setiap fitur baru harus menjawab salah satu:

    Does this improve capture?

    Does this preserve context?

    Does this improve awareness?

Jika tidak, fitur tersebut tidak masuk prioritas V1.
