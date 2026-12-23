# Open Questions & Validation Hypothesis - Todolist App V1

## Purpose

Dokumen ini mencatat hal-hal yang belum dianggap keputusan final.

Tujuannya:

-   membedakan keputusan final dan asumsi,
-   menentukan apa yang perlu divalidasi,
-   mencegah pembangunan fitur berdasarkan asumsi yang belum terbukti.

------------------------------------------------------------------------

# Validation Principle

Tidak semua pertanyaan harus dijawab melalui diskusi.

Beberapa keputusan hanya dapat diketahui melalui:

-   interview user,
-   prototype testing,
-   behavioral experiment.

------------------------------------------------------------------------

# Hypothesis 01: Capture Replacement

## Question

Apakah user bersedia menggunakan aplikasi sebagai tempat capture
informasi penting dibanding Notes/WhatsApp?

------------------------------------------------------------------------

## Current Assumption

User tidak membutuhkan tempat mencatat baru.

User membutuhkan cara yang lebih baik untuk:

-   menangkap informasi,
-   menjaga konteks,
-   menemukan kembali informasi.

------------------------------------------------------------------------

## Validation Method

Experiment:

Capture Replacement Test.

------------------------------------------------------------------------

## Success Signal

User:

-   melakukan capture secara berulang,
-   memasukkan informasi penting,
-   membuka kembali item yang tersimpan.

------------------------------------------------------------------------

# Hypothesis 02: AI Classification Trust

## Question

Apakah user percaya AI mengubah informasi mentah menjadi struktur yang
berguna?

------------------------------------------------------------------------

## Current Assumption

User menerima AI selama:

-   hasil dapat diedit,
-   user tetap memiliki kontrol,
-   kesalahan mudah diperbaiki.

------------------------------------------------------------------------

## Validation Method

Mengukur:

-   jumlah koreksi,
-   jenis kesalahan,
-   tingkat penerimaan hasil AI.

------------------------------------------------------------------------

# Hypothesis 03: Confirmation Flow

## Question

Apakah user membutuhkan review sebelum item aktif?

------------------------------------------------------------------------

## Current Assumption

Confirmation meningkatkan trust.

Namun dapat menambah friction.

------------------------------------------------------------------------

## Validation Needed

Bandingkan:

Flow A:

    Capture

    ↓

    AI

    ↓

    Confirm

    ↓

    Saved

Flow B:

    Capture

    ↓

    AI

    ↓

    Saved

------------------------------------------------------------------------

# Hypothesis 04: Attention Model

## Question

Apa bentuk halaman utama yang paling membantu user?

------------------------------------------------------------------------

## Variants

## Risk Attention

Menampilkan:

-   deadline dekat,
-   overdue,
-   item tidak diperbarui.

------------------------------------------------------------------------

## Context Attention

Menampilkan:

-   deadline,
-   event,
-   perubahan informasi,
-   konteks pekerjaan.

------------------------------------------------------------------------

## Action Recommendation

Menampilkan:

-   task yang disarankan.

------------------------------------------------------------------------

## Current Direction

Action Recommendation tidak menjadi default karena bertentangan dengan
AI boundary.

------------------------------------------------------------------------

# Hypothesis 05: Commitment Value

## Question

Apakah fixed schedule membantu user memahami kondisi pekerjaan?

------------------------------------------------------------------------

## Current Assumption

Commitment mungkin berguna sebagai konteks.

Bukan sebagai planner.

------------------------------------------------------------------------

## Validation Needed

Apakah user merasa:

-   lebih memahami minggu mereka,
-   lebih mudah melihat kondisi pekerjaan.

------------------------------------------------------------------------

# Hypothesis 06: Notification Value

## Question

Apakah reminder selain deadline memberikan value?

------------------------------------------------------------------------

## Current Decision

V1:

Deadline reminder only.

------------------------------------------------------------------------

## Future Exploration

Kemungkinan:

-   inactivity reminder,
-   awareness reminder.

Namun harus diuji karena dapat menyebabkan notification fatigue.

------------------------------------------------------------------------

# Hypothesis 07: Effort Metadata

## Question

Apakah mengetahui ukuran pekerjaan membantu user?

------------------------------------------------------------------------

## Current Decision

Ditunda dari V1.

------------------------------------------------------------------------

## Reason

Belum terbukti mendukung core loop:

Capture → Context → Awareness.

------------------------------------------------------------------------

# Hypothesis 08: Platform Entry Point

## Question

Capture method mana yang paling natural?

------------------------------------------------------------------------

## Candidates

-   Share Extension
-   Screenshot workflow
-   App Intent
-   Shortcut
-   Back Tap

------------------------------------------------------------------------

## Current Direction

Share Extension menjadi prioritas.

Automation menjadi eksplorasi.

------------------------------------------------------------------------

# Product Risks

## Risk 01: Menjadi Notes App Baru

Problem:

User hanya menyimpan informasi tetapi tidak kembali menggunakannya.

------------------------------------------------------------------------

Mitigation:

Mengukur return behavior.

------------------------------------------------------------------------

## Risk 02: AI Terlalu Banyak Asumsi

Problem:

AI membuat struktur yang tidak sesuai.

------------------------------------------------------------------------

Mitigation:

-   user confirmation,
-   editable output,
-   AI boundary.

------------------------------------------------------------------------

## Risk 03: Capture Friction

Problem:

User tetap memilih Notes karena lebih cepat.

------------------------------------------------------------------------

Mitigation:

Prioritaskan native iOS integration.

------------------------------------------------------------------------

## Risk 04: Scope Explosion

Problem:

Produk berkembang menjadi:

-   planner,
-   calendar,
-   project manager,
-   AI agent.

------------------------------------------------------------------------

Mitigation:

Gunakan Founder Lock sebagai batas keputusan.

------------------------------------------------------------------------

# Future Decisions After Validation

Keputusan berikut ditunda sampai ada data:

-   Commitment masuk V1 atau tidak.
-   Search complexity.
-   Advanced AI capability.
-   Automation workflow.
-   Notification expansion.
-   Effort metadata.
