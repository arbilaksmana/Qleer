# Founder Lock v1.0

## Purpose

Dokumen ini berisi keputusan fundamental founder mengenai arah produk sebelum masuk ke tahap:

- Validation Plan
- Hypothesis PRD
- Technical Architecture
- Prototype Development

Dokumen ini menjadi sumber referensi utama ketika terdapat konflik keputusan desain.

---

# 1. Product Intent

## Decision

Produk ini dimulai sebagai:

> Personal productivity tool untuk menyelesaikan problem pribadi founder, yang dapat berkembang menjadi produk publik jika terbukti memiliki value.

---

## Reason

Founder memiliki direct experience terhadap problem:

- banyak informasi masuk dari berbagai sumber,
- banyak tanggung jawab berjalan paralel,
- menggunakan Notes dan WhatsApp sebagai tempat penyimpanan sementara,
- kesulitan mengingat kembali konteks pekerjaan.

---

## Product Philosophy

Produk tidak dibuat untuk menggantikan cara manusia bekerja.

Produk dibuat untuk:

> Membantu manusia menangkap dan menjaga konteks pekerjaan tanpa menambah beban administrasi.

---

# 2. Target User

## Primary User

Individu dengan banyak tanggung jawab paralel yang menerima informasi pekerjaan dari berbagai sumber.

Contoh:

- mahasiswa aktif dengan project/freelance/organisasi,
- freelancer,
- early professional dengan side project.

---

## User Qualification

Target user bukan berdasarkan demografi saja.

Kriteria:

- menerima pekerjaan dari minimal beberapa sumber berbeda,
- menggunakan Notes/chat pribadi sebagai tempat menyimpan informasi,
- pernah kehilangan informasi atau deadline,
- mengelola beberapa konteks pekerjaan sekaligus.

---

# 3. Core Problem

## Problem Statement

> User kehilangan pekerjaan penting karena informasi datang dari banyak sumber, tersimpan tersebar, dan kehilangan konteks ketika ingin dikerjakan kembali.

---

## Problem Flow

Current state:

```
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
```

---

# 4. Product Positioning

## Positioning

Bukan:

```
Another Todo App
```

Bukan:

```
AI Project Manager
```

---

Produk adalah:

```
AI Capture Assistant
+
Context Preservation Layer
+
Attention Awareness
```

---

# 5. Hero Problem

## Primary Problem

User lupa atau kehilangan informasi penting karena informasi tersebar.

---

## Secondary Problems

- Bingung ketika banyak deadline bersamaan.
- Sulit menemukan kembali konteks pekerjaan.
- Tidak tahu kondisi pekerjaan secara keseluruhan.

---

## Non-Core Problem

Produk tidak menyelesaikan:

- manajemen waktu,
- planning harian,
- calendar optimization,
- peningkatan produktivitas secara langsung.

---

# 6. Hero Feature

## AI Capture Assistant

Core workflow:

```
Capture

↓

AI Understanding

↓

User Confirmation

↓

Structured Item

↓

Context Preserved
```

---

## Capture Source V1

Prioritas:

1. Share Extension
2. Screenshot capture/import
3. Text input

---

## Future Exploration

- App Intent
- Shortcut automation
- Back Tap workflow
- Siri capture
- Voice capture

---

# 7. AI Philosophy

## AI Role

AI berfungsi sebagai:

> Assistant yang memahami informasi, bukan manager yang mengatur hidup user.

---

## AI Responsibilities

AI boleh:

```
Extract information

Classify content

Extract deadline/date

Create structured representation

Summarize information
```

---

## AI Restrictions

AI tidak boleh:

```
Decide priority

Create workflow automatically

Tell user what to do

Create task breakdown automatically

Manage user's schedule
```

---

# 8. AI Interaction Model

## Create Item

Flow:

```
User captures information

↓

AI processes

↓

Preview generated item

↓

User confirms

↓

Item becomes active
```

---

## Modify Existing Item

Perubahan terhadap item lama membutuhkan approval.

Contoh:

Existing:

```
Database Class
Monday 08.00
```

Capture baru:

```
Class moved Friday
```

AI:

```
Possible update detected.

Apply change?
```

---

# 9. Data Model Principle

## One Item Model

Semua hasil capture menggunakan entity Item.

---

## Item Types

```
Task

Event

Reference

Information
```

---

## Common Fields

```
id

type

title

description

source

attachments

notes

history

visibility

created_at

updated_at
```

---

## Relations

Optional:

```
area_id

project_id

parent_id
```

---

# 10. Task Model

Task memiliki tambahan:

```
task_status

TODO

DONE
```

Optional:

```
deadline
```

---

## Task Completion

Definisi selesai:

User menentukan selesai.

Flow:

```
TODO

↓

User clicks Done

↓

DONE
```

---

# 11. Archive Model

Archive bukan status.

Archive adalah visibility.

---

Model:

```
visibility:

ACTIVE

ARCHIVED
```

---

Archive:

- keluar dari Attention,
- tetap searchable,
- history tetap tersedia.

---

# 12. Project Model

Project bukan Item Type.

Project adalah container.

---

Project digunakan ketika:

- pekerjaan memiliki outcome,
- memiliki beberapa task,
- membutuhkan konteks bersama.

---

AI tidak membuat project otomatis.

AI hanya dapat menyarankan hubungan dengan project yang sudah ada.

---

# 13. Attention Philosophy

## Purpose

Home experience menjawab:

> Apa yang perlu saya perhatikan?

---

Bukan:

> Apa yang harus saya kerjakan sekarang?

---

## Attention dapat menampilkan:

- deadline dekat,
- perubahan informasi,
- task yang lama tidak diperbarui,
- item yang membutuhkan keputusan.

---

## Attention tidak memberikan:

- rekomendasi tindakan,
- next action,
- instruksi kerja.

---

# 14. Commitment Decision

## Status

PROVISIONAL.

---

## Concept

Commitment adalah informasi jadwal tetap user.

Contoh:

```
Kuliah Database

Monday

08.00-10.00
```

---

## V1 Limitation

Jika masuk:

- hanya konteks,
- tidak melakukan scheduling,
- tidak membuat time blocking.

---

## Validation Required

Harus diuji apakah Commitment meningkatkan usefulness Attention.

---

# 15. Effort Size Decision

## Status

DITUNDA.

---

Reason:

Effort belum terbukti membantu core workflow.

---

Tidak masuk V1.

---

# 16. Notification Policy

## V1

Hanya:

```
Deadline Reminder
```

---

Tidak termasuk:

- AI recommendation notification,
- inactivity reminder,
- productivity reminder.

---

# 17. Authentication Model

## Decision

Anonymous Account + Optional Account Linking.

---

Default:

```
User opens app

↓

Anonymous account created

↓

User can start using immediately
```

---

Optional:

```
Sign in with Apple

Google Sign In
```

---

Reason:

Mengurangi onboarding friction.

---

# 18. Platform Decision

## Decision

iOS Native First.

---

Reason:

Produk sangat bergantung pada:

- Share Extension,
- App Intent,
- Shortcut,
- Vision Framework,
- iOS ecosystem.

---

# 19. AI Architecture Direction

## Decision

Hybrid AI.

---

## Device Side

```
Screenshot

↓

Apple Vision OCR

↓

Text extraction
```

---

## Cloud Side

```
Text

↓

AI classification

↓

Information extraction

↓

Structured Item
```

---

Reason:

Menyeimbangkan:

- privacy,
- development speed,
- AI quality.

---

# 20. V1 Scope

## Must Have

```
iOS App

Share Extension

Screenshot capture

AI extraction

AI classification

Task/Event/Reference/Information

User confirmation

Task TODO/DONE

Attachment storage

Deadline reminder
```

---

# 21. Explicitly Out of Scope V1

Tidak termasuk:

```
Calendar replacement

Full planner

AI agent

Automatic prioritization

Automatic task breakdown

Team collaboration

Gamification

Habit tracker

Advanced knowledge graph

Full local AI model
```

---

# 22. Validation Assumption

## Core Hypothesis

Jika user dapat menangkap informasi lebih cepat dan informasi tersebut tetap memiliki konteks, user akan mengurangi ketergantungan pada Notes/WhatsApp.

---

## Primary Experiment

Wizard-of-Oz capture test.

---

## Success Signals

Mengukur:

- user tetap capture setelah beberapa hari,
- item dibuka kembali,
- informasi penting masuk ke sistem,
- user merasa lebih percaya dibanding Notes.

---

# 23. Founder Rule

Setiap fitur baru harus menjawab:

> Apakah fitur ini membantu user menangkap informasi, menjaga konteks, atau memahami apa yang perlu diperhatikan?

Jika tidak:

Fitur tersebut bukan prioritas V1.