# Product Decision Log - Todolist App V1

## Purpose

Dokumen ini mencatat keputusan strategis produk, alasan pengambilan keputusan, alternatif yang dipertimbangkan, serta dampaknya terhadap arah produk.

Decision Log digunakan untuk:
- Menjaga konsistensi keputusan produk.
- Mencegah keputusan lama muncul kembali.
- Membedakan keputusan final dan hipotesis yang masih perlu divalidasi.

---

## Decision Authority

Ketika terdapat konflik antar dokumen, prioritas keputusan:
1. Founder Lock
2. Product Decision Log
3. Product Knowledge Base
4. Supporting Documents

---

## Decision 01: Capture-First sebagai Core Experience

### Status
**FINAL**

### Decision
Produk berfokus pada capture informasi terlebih dahulu.
User tidak dipaksa membuat struktur pekerjaan sebelum memasukkan informasi.

**Workflow utama:**
```text
Information appears
↓
Capture
↓
AI understands
↓
User confirms
↓
Structured Item
```

### Reason
Problem utama user bukan tidak memiliki task manager. 
Problem utama:
- Informasi datang dari banyak sumber.
- Informasi tersimpan tersebar.
- Konteks hilang ketika ingin kembali mengerjakan.

### Rejected Alternative
Planning-first workflow. 

Contoh:
- Membuat project dahulu.
- Membuat struktur dahulu.
- Mengatur task dahulu.

*Ditolak karena menambah friction.*

---

## Decision 02: Produk Bukan AI Project Manager

### Status
**FINAL**

### Decision
AI berperan sebagai:
- Capture Assistant
- Context Assistant
- Information Organizer

Bukan sebagai:
- Project Manager
- Productivity Coach
- Decision Maker

### Reason
AI tidak memiliki seluruh konteks kehidupan user. Keputusan pekerjaan tetap berada pada user.

---

## Decision 03: Task Lifecycle Sederhana

### Status
**FINAL**

### Decision
Task hanya memiliki lifecycle:
```text
TODO
↓
DONE
```

### Reason
Status tambahan meningkatkan kompleksitas. User sudah memahami definisi selesai.

### Rejected Alternative
Status:
- Planned
- Active
- Review
- Cancelled

*Ditolak karena menambah administrasi.*

---

## Decision 04: User Menentukan Selesai

### Status
**FINAL**

### Decision
Task selesai ketika user menekan Done.
AI tidak menentukan task selesai.

### Reason
Definisi selesai bersifat subjektif.

---

## Decision 05: AI Classification Model

### Status
**FINAL**

### Decision
Capture diklasifikasikan menjadi:
- Task
- Event
- Reference
- Information

### Reason
Empat kategori cukup mewakili kebutuhan tanpa menambah kompleksitas.

### Opportunity Handling
Opportunity bukan kategori baru. 

Contoh: *"Lomba UI/UX"*

Disimpan sebagai:
```yaml
Type: Information
Metadata:
  needs_decision: true
```
Jika user memutuskan ikut, user dapat mengubah menjadi Task/Project.

---

## Decision 06: One Item Model

### Status
**FINAL**

### Decision
Semua hasil capture menggunakan satu entity `Item`.

### Structure
```yaml
Item:
  type: [Task, Event, Reference, Information]
  visibility: [Active, Archived]
```

### Common Data
- `title`
- `description`
- `source`
- `attachments`
- `notes`
- `history`
- `created_at`
- `updated_at`

### Relations
Optional:
- `area_id`
- `project_id`
- `parent_id`

### Reason
Memudahkan:
- Perubahan tipe.
- Koreksi AI.
- Penyimpanan konteks.

---

## Decision 07: Project Tidak Dibuat Otomatis

### Status
**FINAL**

### Decision
AI tidak membuat Project baru secara otomatis. AI hanya dapat menyarankan hubungan dengan project yang sudah ada.

### Reason
Project adalah struktur kerja user. Membuat project baru adalah keputusan organisasi.

---

## Decision 08: Attention, Bukan Recommendation

### Status
**FINAL**

### Decision
Home experience menjawab:
> "Apa yang perlu saya perhatikan?"

Bukan:
> "Apa yang harus saya kerjakan sekarang?"

**Attention dapat menunjukkan:**
- Deadline dekat.
- Overdue.
- Perubahan informasi.
- Item membutuhkan keputusan.
- Item lama tidak diperbarui.

**Attention tidak memberikan:**
- Next action.
- Rekomendasi pekerjaan.
- Instruksi.

---

## Decision 09: AI Tidak Membuat Next Action

### Status
**FINAL**

### Decision
AI tidak otomatis membuat:
- Langkah berikutnya.
- Breakdown task.
- Rekomendasi tindakan.

### Reason
AI tidak memiliki konteks penuh mengenai:
- Kemampuan user.
- Prioritas.
- Kondisi aktual.

---

## Decision 10: Effort Size Ditunda

### Status
**SUPERSEDED**

### Previous Decision
Effort Size sebagai metadata task.

### Updated Decision
Effort Size tidak masuk V1.

### Reason
Effort belum terbukti membantu core workflow:
```text
Capture
↓
Context
↓
Attention
```

### Future Consideration
Effort dapat digunakan jika fitur user-driven filtering dan short availability workflow dibutuhkan.

---

## Decision 11: Archive sebagai Visibility

### Status
**FINAL**

### Decision
Archive bukan status. Archive adalah visibility layer.

```yaml
visibility:
  - ACTIVE
  - ARCHIVED
```

### Archive Behavior
Item yang di-archive:
- Keluar dari Attention.
- Tetap searchable.
- History tetap tersimpan.

### Reason
TODO/DONE menjawab: *"Apakah selesai?"*
Archive menjawab: *"Apakah masih relevan?"*

---

## Decision 12: AI Create vs Modify

### Status
**FINAL**

### Decision
Aturan AI berbeda antara membuat item baru dan mengubah item lama.

### Create
AI boleh membantu membuat item baru.
*Contoh:*
Screenshot lomba -> `Information created`

### Modify
Perubahan item lama membutuhkan approval.
*Contoh:*
Deadline berubah -> `AI: Possible update detected. Apply change?`

---

## Decision 13: Confirmation Model

### Status
**PROVISIONAL**

### Decision
Capture tidak menjadi inbox. Namun, hasil AI harus dapat direview sebelum menjadi item aktif.

**Workflow:**
```text
Capture
↓
AI Processing
↓
Preview
↓
User Confirm
↓
Active Item
```

### Validation Needed
Uji apakah confirmation menambah trust atau menambah friction.

---

## Decision 14: AI Processing Architecture

### Status
**PROVISIONAL**

### Decision
Menggunakan pendekatan hybrid.

**Device Side:**
```text
Image
↓
Apple Vision OCR
↓
Text extraction
```

**Cloud Side:**
```text
Text
↓
AI Classification
↓
Structured Item
```

### Reason
Menyeimbangkan:
- Privacy.
- AI quality.
- Development speed.

---

## Decision 15: Attachment Policy

### Status
**FINAL**

### Decision
Screenshot asli dan hasil OCR disimpan.

### Reason
Gambar memiliki konteks yang mungkin hilang dari OCR.

### Requirement
User dapat:
- Melihat attachment.
- Menghapus attachment.

---

## Decision 16: iOS Native First

### Status
**FINAL**

### Decision
Platform pertama: iOS Native.

### Reason
Produk memanfaatkan:
- Share Extension
- App Intent
- Shortcut
- Vision Framework
- Siri ecosystem

---

## Decision 17: Authentication Model

### Status
**FINAL**

### Decision
Anonymous account sebagai default.
Optional account linking:
- Sign in with Apple
- Google Sign In

### Reason
Mengurangi onboarding friction.

**Workflow:**
```text
Open App
↓
Anonymous Account
↓
Capture
↓
Optional Account Linking
```

---

## Decision 18: Notification Policy

### Status
**PROVISIONAL**

### Decision
V1 hanya memiliki: `Deadline Reminder`

Tidak termasuk:
- AI recommendation notification.
- Inactivity notification.

### Reason
Menghindari notification fatigue.

---

## Decision 19: Commitment

### Status
**PROVISIONAL**

### Decision
Commitment belum menjadi core feature.
Jika masuk V1, hanya sebagai konteks.

*Contoh:*
```text
Class Database
Monday
08.00-10.00
```

Tidak melakukan:
- Scheduling.
- Time blocking.
- Automatic planning.

### Validation
Harus diuji apakah Commitment meningkatkan usefulness Attention.

---

## Decision 20: Validation Before Scaling

### Status
**FINAL**

### Decision
Sebelum membangun fitur kompleks, lakukan validasi:
1. User interview.
2. Wizard-of-Oz capture experiment.
3. Attention prototype testing.

### Reason
Current research masih berasal dari founder experience (n=1).

---

## Decision 21: Validation Target

### Status
**PROVISIONAL**

### Experiment 1 Objective
Menguji:
> "Apakah user mau mengganti sebagian workflow Notes/WhatsApp untuk capture informasi penting?"

### Success Signal
Bukan jumlah capture saja. Yang dilihat:
- Capture berulang.
- Item dibuka kembali.
- Item membantu pekerjaan.

---

## Decision 22: V1 Philosophy

### Status
**FINAL**

### Decision
Setiap fitur harus membantu salah satu:
1. Capture information
2. Preserve context
3. Increase awareness

Jika tidak memenuhi salah satu poin di atas, fitur tersebut bukan prioritas V1.