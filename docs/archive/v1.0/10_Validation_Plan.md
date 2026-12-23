# Validation Plan - Todolist App V1

## Purpose

Dokumen ini menjelaskan bagaimana produk akan divalidasi sebelum masuk
tahap development penuh.

Tujuan: - membuktikan problem, - menguji perubahan perilaku user, -
mengurangi risiko membangun fitur yang tidak digunakan.

## Core Hypothesis

Problem: Individu dengan banyak tanggung jawab paralel kehilangan
pekerjaan penting karena informasi datang dari banyak sumber dan
kehilangan konteks.

Solution: AI Capture Assistant yang mengubah informasi mentah menjadi
item terstruktur dapat mengurangi ketergantungan pada Notes/WhatsApp
sebagai tempat penyimpanan sementara.

# Experiment 1: Capture Replacement Test

## Objective

Menguji apakah user bersedia menggunakan workflow capture baru dibanding
kebiasaan saat ini.

## Target User

Individu dengan: - banyak tanggung jawab paralel, - banyak sumber
informasi, - kebiasaan memakai Notes atau chat pribadi.

## Method

Wizard-of-Oz Prototype:

Capture information ↓ AI processing simulation ↓ Structured Item ↓ User
review ↓ Saved context

## Duration

14 hari.

## Metrics

-   capture adoption,
-   important capture adoption,
-   return behavior,
-   AI trust.

# Experiment 2: Attention Concept Test

Menguji apakah user membutuhkan awareness terhadap kondisi pekerjaan.

Variants: - Risk Attention, - Context Attention, - Action
Recommendation.

# Experiment 3: Commitment Value Test

Menguji apakah fixed schedule membantu user memahami konteks pekerjaan.

# Validation Limitations

Insight awal berasal dari founder experience (n=1).

Wizard-of-Oz menguji workflow value, bukan keseluruhan pengalaman native
iOS.

# Decision Rule Before PRD

PRD V1 dibuat jika: 1. Problem terlihat pada beberapa user. 2. Capture
workflow digunakan berulang. 3. User membutuhkan penyimpanan konteks. 4.
AI output cukup dipercaya.

Jika tidak terpenuhi, revisi hypothesis sebelum development besar.
