# Product Knowledge Base - Todolist App V1

## Purpose

Dokumen ini merupakan ringkasan utama mengenai arah produk, problem yang
diselesaikan, prinsip desain, dan batasan V1.

Dokumen ini menjadi entry point untuk memahami produk sebelum membaca
dokumen detail.

------------------------------------------------------------------------

# Product Overview

## Product Name

Todolist App V1

## Product Category

AI-powered productivity tool.

Namun positioning produk bukan sebagai todo list biasa.

------------------------------------------------------------------------

# Product Positioning

## Core Positioning

> AI Capture Assistant yang membantu user menangkap informasi penting,
> menjaga konteks, dan memahami apa yang perlu diperhatikan.

------------------------------------------------------------------------

## Product Is Not

Produk bukan:

-   simple todo list,
-   calendar replacement,
-   AI project manager,
-   automatic productivity coach.

------------------------------------------------------------------------

# Core Problem

## Problem Statement

User kehilangan pekerjaan penting karena informasi datang dari banyak
sumber, tersimpan tersebar, dan kehilangan konteks ketika ingin
digunakan kembali.

------------------------------------------------------------------------

## Current User Behavior

Informasi datang dari:

-   WhatsApp,
-   Instagram,
-   email,
-   LMS,
-   website,
-   komunitas,
-   percakapan.

Kemudian disimpan secara manual:

-   Notes,
-   chat dengan diri sendiri,
-   screenshot,
-   bookmark.

Masalah:

    Information arrives

    ↓

    Temporary storage

    ↓

    Information buried

    ↓

    Context lost

    ↓

    Missed action

------------------------------------------------------------------------

# Target User

## Primary User

Individu dengan banyak tanggung jawab paralel.

Contoh:

-   mahasiswa dengan project/freelance/organisasi,
-   freelancer,
-   early professional dengan side project.

------------------------------------------------------------------------

## Behavioral Characteristics

User:

-   menerima informasi dari banyak sumber,
-   memiliki beberapa pekerjaan berjalan bersamaan,
-   menggunakan Notes atau chat pribadi sebagai temporary storage,
-   pernah kehilangan informasi atau deadline.

------------------------------------------------------------------------

# Core Product Philosophy

## Capture First

User tidak perlu membuat struktur terlebih dahulu.

Flow:

    Information appears

    ↓

    Capture

    ↓

    AI understands

    ↓

    User confirms

    ↓

    Context preserved

------------------------------------------------------------------------

# Hero Feature

## AI Capture Assistant

Fungsi utama:

Mengubah informasi mentah menjadi item terstruktur.

Input:

-   screenshot,
-   text,
-   shared content.

Output:

-   Task,
-   Event,
-   Reference,
-   Information.

------------------------------------------------------------------------

# AI Role

## AI Can

AI dapat:

-   mengambil informasi penting,
-   mendeteksi deadline,
-   mengklasifikasi tipe informasi,
-   membantu menjaga konteks.

------------------------------------------------------------------------

## AI Cannot

AI tidak:

-   menentukan prioritas,
-   membuat next action,
-   membuat task breakdown otomatis,
-   mengatur jadwal user,
-   mengambil keputusan user.

------------------------------------------------------------------------

# Core Workflow

    Capture

    ↓

    AI Processing

    ↓

    User Review

    ↓

    Item Created

    ↓

    Attention / Reminder

------------------------------------------------------------------------

# Item Model

Semua hasil capture menggunakan satu model Item.

## Item Types

    Task

    Event

    Reference

    Information

------------------------------------------------------------------------

## Task

Untuk pekerjaan yang membutuhkan tindakan.

Lifecycle:

    TODO

    ↓

    DONE

------------------------------------------------------------------------

## Event

Untuk informasi berbasis waktu.

Contoh:

-   seminar,
-   konferensi,
-   jadwal acara.

------------------------------------------------------------------------

## Reference

Untuk informasi yang ingin disimpan.

Contoh:

-   artikel,
-   dokumen,
-   sumber belajar.

------------------------------------------------------------------------

## Information

Untuk informasi yang belum membutuhkan tindakan.

Contoh:

-   opportunity,
-   informasi yang perlu diputuskan.

------------------------------------------------------------------------

# Attention Experience

Tujuan halaman utama:

> Apa yang perlu saya perhatikan?

------------------------------------------------------------------------

Attention menampilkan:

-   deadline dekat,
-   overdue,
-   item membutuhkan keputusan,
-   perubahan informasi,
-   item lama tidak diperbarui.

------------------------------------------------------------------------

Attention tidak:

-   memilih pekerjaan user,
-   memberikan instruksi,
-   memberikan next action.

------------------------------------------------------------------------

# Reminder

V1 hanya mendukung:

-   deadline reminder.

Tidak termasuk:

-   AI recommendation reminder,
-   productivity reminder,
-   inactivity reminder.

------------------------------------------------------------------------

# Platform Direction

## Platform

iOS Native First.

------------------------------------------------------------------------

## Reason

Produk memanfaatkan:

-   Share Extension,
-   App Intent,
-   Shortcut,
-   Vision Framework,
-   Siri ecosystem.

------------------------------------------------------------------------

# AI Architecture Direction

Hybrid approach.

## Device Side

    Image

    ↓

    Apple Vision OCR

    ↓

    Text extraction

------------------------------------------------------------------------

## Cloud Side

    Text

    ↓

    AI Processing

    ↓

    Structured Item

------------------------------------------------------------------------

# V1 Scope Summary

## Included

-   iOS application,
-   Share Extension,
-   screenshot capture,
-   AI classification,
-   deadline extraction,
-   user confirmation,
-   Item model,
-   Task TODO/DONE,
-   attachment storage,
-   deadline reminder.

------------------------------------------------------------------------

## Excluded

-   automatic planning,
-   calendar replacement,
-   collaboration,
-   AI agent,
-   automatic prioritization,
-   automatic task breakdown,
-   full local AI model.

------------------------------------------------------------------------

# Success Vision

Jika produk berhasil:

Sebelum:

> Saya harus mengingat semua informasi yang masuk.

Sesudah:

> Saya memiliki sistem yang menjaga informasi penting saya dan
> konteksnya.

------------------------------------------------------------------------

# Documentation Reference

Dokumen terkait:

-   Founder Lock
-   Product Decision Log
-   AI Behavior Principles
-   User Workflow Model
-   V1 Scope Boundaries
-   Validation Plan
