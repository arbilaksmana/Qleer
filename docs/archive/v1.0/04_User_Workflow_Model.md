# User Workflow Model - Todolist App V1

## Purpose

Dokumen ini menjelaskan bagaimana user berinteraksi dengan produk dari
awal menerima informasi sampai informasi tersebut menjadi konteks yang
dapat digunakan kembali.

Workflow ini menjadi dasar:

-   UX design,
-   product flow,
-   validation prototype,
-   PRD V1.

------------------------------------------------------------------------

# Core User Problem

Current workflow:

    Information arrives

    ↓

    Temporary storage

    (WhatsApp / Notes / Save Post)

    ↓

    Information buried

    ↓

    Context lost

    ↓

    Forgotten task or missed opportunity

------------------------------------------------------------------------

# Product Workflow Principle

Produk menggunakan pendekatan:

> Capture first, organize lightly.

User tidak perlu membuat struktur terlebih dahulu sebelum memasukkan
informasi.

------------------------------------------------------------------------

# Main User Journey

## Step 1: Information Appears

User menemukan informasi dari berbagai sumber.

Contoh:

-   WhatsApp message,
-   Instagram post,
-   screenshot,
-   email,
-   website,
-   chat.

------------------------------------------------------------------------

## Step 2: Capture

User mengirim informasi ke aplikasi.

V1:

-   Share Extension,
-   Screenshot capture/import,
-   Text capture.

Flow:

    External Source

    ↓

    Share

    ↓

    Todolist App

------------------------------------------------------------------------

# Step 3: AI Understanding

AI memproses informasi.

AI melakukan:

-   classification,
-   extraction,
-   structuring.

Contoh:

Input:

    Screenshot lomba startup.

    Deadline pendaftaran:
    20 Oktober.

AI menghasilkan:

    Type:
    Information

    Title:
    Startup Competition

    Deadline:
    20 October

    Needs Decision:
    Yes

------------------------------------------------------------------------

# Step 4: User Review

Sebelum menjadi item aktif, user melihat hasil AI.

Flow:

    AI Result

    ↓

    Preview

    ↓

    User Confirm/Edit

User dapat:

-   menerima,
-   mengubah,
-   membatalkan.

------------------------------------------------------------------------

# Step 5: Item Created

Setelah dikonfirmasi, informasi menjadi Item.

Jenis Item:

    Task

    Event

    Reference

    Information

------------------------------------------------------------------------

# Item Workflow

## Task

Untuk pekerjaan yang membutuhkan tindakan.

Example:

    Submit assignment

    Deadline:
    Friday

    Status:
    TODO

Selesai:

    User clicks Done

    ↓

    DONE

------------------------------------------------------------------------

## Event

Untuk informasi berbasis waktu.

Example:

    Tech Conference

    Date:
    15 November

------------------------------------------------------------------------

## Reference

Untuk informasi yang ingin disimpan.

Example:

    Competitor analysis article

------------------------------------------------------------------------

## Information

Untuk informasi yang belum membutuhkan tindakan.

Example:

    Startup competition

    Needs decision:
    Yes

------------------------------------------------------------------------

# Project Relationship

Project bukan hasil capture otomatis.

Project adalah container.

Flow:

    Item

    ↓

    User links to existing Project

AI dapat membantu menyarankan hubungan.

AI tidak membuat Project baru tanpa persetujuan.

------------------------------------------------------------------------

# Modification Workflow

## New Information

AI dapat membuat item baru.

Example:

    New screenshot

    ↓

    New Information Item

------------------------------------------------------------------------

## Existing Item Update

Perubahan item lama membutuhkan approval.

Example:

Existing:

    Assignment deadline:
    Friday

New capture:

    Deadline changed Monday

AI:

    Possible update detected.

    Apply change?

------------------------------------------------------------------------

# Attention Workflow

## Purpose

Saat user membuka aplikasi, user ingin mengetahui:

> Apa yang perlu saya perhatikan?

------------------------------------------------------------------------

Attention menampilkan:

-   deadline mendekat,
-   overdue,
-   item membutuhkan keputusan,
-   item lama tidak diperbarui.

------------------------------------------------------------------------

Attention tidak:

-   memilih pekerjaan user,
-   memberi next action,
-   menyuruh user mengerjakan sesuatu.

------------------------------------------------------------------------

# Reminder Workflow

V1:

    Deadline approaching

    ↓

    Notification

Tidak ada:

-   AI productivity reminder,
-   recommended action notification.

------------------------------------------------------------------------

# Archive Workflow

Archive digunakan ketika item tidak lagi relevan.

Example:

    Competition registration closed

    ↓

    Archive

Archive:

-   tidak muncul di Attention,
-   tetap tersimpan,
-   tetap dapat dicari.

------------------------------------------------------------------------

# Search Workflow

User dapat mencari kembali informasi.

Search membantu menemukan:

-   task,
-   reference,
-   attachment,
-   OCR text.

------------------------------------------------------------------------

# Error Correction Principle

AI tidak selalu benar.

User harus mudah:

-   mengubah tipe,
-   memperbaiki deadline,
-   mengedit judul,
-   menghapus item.

------------------------------------------------------------------------

# V1 Complete User Loop

    Information appears

    ↓

    Capture

    ↓

    AI understands

    ↓

    User confirms

    ↓

    Context preserved

    ↓

    Attention / Reminder

    ↓

    User completes task

------------------------------------------------------------------------

# Non-Goals

Workflow V1 tidak mencakup:

-   automatic planning,
-   daily scheduling,
-   AI task recommendation,
-   calendar replacement,
-   automatic project management.
