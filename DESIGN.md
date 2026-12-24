---
version: alpha
name: Qleer
description: Kertas hitam putih. Tampilan bawaan iOS yang tenang, dengan waktu sebagai bagian yang paling mudah dibaca.
colors:
  primary: "#111111"
  on-primary: "#FFFFFF"
  light:
    background: "#F2F2F7"
    surface: "#FFFFFF"
    text: "#000000"
    text-secondary: "#626267"
    primary-soft: "#E6E6EA"
    danger: "#C4161C"
  dark:
    background: "#000000"
    surface: "#1C1C1E"
    text: "#FFFFFF"
    text-secondary: "#AEAEB2"
    primary: "#FFFFFF"
    on-primary: "#000000"
    primary-soft: "#3A3A3C"
    danger: "#FF8A84"
  logo:
    background: "#111111"
    paper: "#FFFFFF"
    fold: "#9A9AA0"
typography:
  large-title:
    fontFamily: SF Pro
    fontSize: 34px
    fontWeight: 700
    lineHeight: 41px
  title:
    fontFamily: SF Pro
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
  time:
    fontFamily: SF Pro
    fontSize: 20px
    fontWeight: 700
    lineHeight: 25px
  headline:
    fontFamily: SF Pro
    fontSize: 17px
    fontWeight: 600
    lineHeight: 22px
  body:
    fontFamily: SF Pro
    fontSize: 17px
    fontWeight: 400
    lineHeight: 22px
  subheadline:
    fontFamily: SF Pro
    fontSize: 15px
    fontWeight: 400
    lineHeight: 20px
  footnote:
    fontFamily: SF Pro
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  touch-min: 44px
rounded:
  tile: 12px
  card: 16px
  bubble: 18px
  full: 9999px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.headline}"
    rounded: "{rounded.full}"
    height: 50px
  button-secondary:
    backgroundColor: "{colors.light.primary-soft}"
    textColor: "{colors.primary}"
    typography: "{typography.headline}"
    rounded: "{rounded.full}"
    height: 50px
  button-icon-edit:
    backgroundColor: "{colors.light.primary-soft}"
    textColor: "{colors.primary}"
    rounded: "{rounded.full}"
    width: 50px
    height: 50px
  button-icon-discard:
    backgroundColor: "{colors.light.primary-soft}"
    textColor: "{colors.light.danger}"
    rounded: "{rounded.full}"
    width: 50px
    height: 50px
  button-delete:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.light.danger}"
    typography: "{typography.body}"
    height: 44px
  button-fill-time:
    backgroundColor: "{colors.light.primary-soft}"
    textColor: "{colors.primary}"
    typography: "{typography.subheadline}"
    rounded: "{rounded.full}"
  calendar-tile:
    backgroundColor: "{colors.light.primary-soft}"
    textColor: "{colors.light.text}"
    rounded: "{rounded.tile}"
    width: 56px
    height: 64px
  calendar-tile-day:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.footnote}"
  source-quote:
    backgroundColor: "{colors.light.primary-soft}"
    textColor: "{colors.light.text}"
    typography: "{typography.subheadline}"
    rounded: "{rounded.bubble}"
  task-row:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.light.text}"
    typography: "{typography.body}"
    padding: 16px
  status-label:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.light.text-secondary}"
    typography: "{typography.footnote}"
---

# DESIGN.md: Design system Qleer

**Status:** final. Disahkan 24 Desember 2026.

File ini hanya mengatur tampilan. Perilaku, isi layar, dan teks ada di `PRD Qleer.md`, dan PRD yang berlaku jika keduanya bertentangan. Formatnya mengikuti [DESIGN.md dari Google Labs](https://github.com/google-labs-code/design.md), jadi bisa dibaca alat desain dan agent. Di iOS, `1px` di file ini berarti 1 pt.

## Overview

**Kertas hitam putih.** Qleer terasa seperti secarik catatan: tenang, tanpa hiasan, dan langsung terbaca. Yang menonjol hanya judul, waktu, dan tombol Simpan. Selebihnya memakai tampilan bawaan iOS.

Tiga kata ini dipakai untuk menguji setiap pilihan visual. Ini bukan slogan.

| Kata | Artinya di layar |
| --- | --- |
| Tenang | Hanya hitam, putih, dan abu-abu. Merah hanya untuk Buang, Hapus, dan yang sudah lewat |
| Cepat | Judul, waktu, dan Simpan terbaca tanpa menggulir |
| Jujur | Waktu yang kosong atau perkiraan terlihat berbeda dari waktu yang pasti |

## Colors

- **Hitam (`primary`):** tombol utama dan ikon yang bisa diketuk. Di mode gelap menjadi putih.
- **Abu-abu (`primary-soft`):** latar tombol sekunder, kotak kalender, dan kutipan asal.
- **Bahaya (`danger`):** Buang, Hapus, dan tenggat yang sudah lewat. Ini satu-satunya warna di aplikasi.
- **Latar dan teks:** pakai warna semantik iOS, yaitu `systemGroupedBackground`, `secondarySystemGroupedBackground`, `label`, dan `separator`. Nilai hex di atas hanya untuk desain di Figma.
- **`text-secondary`** sengaja lebih gelap daripada `secondaryLabel` bawaan, supaya kontrasnya cukup untuk teks kecil.

Warna tombol sama dengan warna teks. Karena itu, hal yang bisa diketuk harus dikenali dari **bentuknya**: kapsul, lingkaran, atau panah kecil.

Setiap warna harus berfungsi di mode terang dan gelap. Kontras teks minimal 4,5:1. Status tidak boleh dibedakan dengan warna saja.

## Typography

Pakai SF Pro lewat gaya teks bawaan iOS, bukan ukuran tetap, supaya Dynamic Type berfungsi.

| Token | Gaya iOS | Dipakai untuk |
| --- | --- | --- |
| `large-title` | Large Title | Judul layar |
| `title` | Title 2 | Judul tugas di pop up dan Detail tugas, angka di kotak kalender |
| `time` | Title 3, tebal | Jam di pop up dan daftar |
| `headline` | Headline | Tombol dan judul kelompok |
| `body` | Body | Judul tugas di daftar, isi kolom |
| `subheadline` | Subheadline | Tanggal di daftar, kutipan asal, “Isi jam” |
| `footnote` | Footnote | Penanda status, keterangan, hari dan bulan di kotak kalender |

Jam memakai angka dengan lebar tetap (`monospacedDigit`). Jangan memakai teks di bawah 13 pt pada ukuran bawaan.

## Layout

- Jarak hanya memakai kelipatan 4: 4, 8, 12, 16, dan 24.
- Tepi layar 16 pt. Jarak antarkelompok 24 pt.
- Area ketuk minimal 44 × 44 pt.
- **Snippet double tap maksimal 400 pt.** Isinya harus tetap muat saat teks diperbesar. Jika tidak muat, potong kutipan asal lebih dulu, bukan judul, waktu, atau tombol.

### Susunan pop up

Dari atas ke bawah:

1. Kotak kalender di kiri. Di kanannya judul, lalu jam di bawah judul.
2. Kutipan asal.
3. Saran pengingat.
4. Tombol.

Di lembar Share, tombolnya satu baris: Buang, Ubah, lalu Simpan yang mengisi sisa lebar. Di double tap, Buang dan Ubah ada di dalam isi pop up, sedangkan Simpan disediakan Apple di bawahnya.

### Susunan baris daftar

- Kiri: judul, lalu tanggal di bawahnya.
- Kanan: jam atau tombol “Isi jam”, **tepat di tengah tinggi baris**, yaitu di antara judul dan tanggal.
- Tidak ada penanda di bawah tanggal atau di bawah jam. “Menunggu review” adalah judul kelompok.

## Elevation & Depth

- Pakai Liquid Glass hanya dari komponen bawaan iOS, seperti toolbar, lembar, dan tombol mengambang.
- Isi seperti daftar tugas dan kutipan memakai latar solid, bukan kaca.
- Jangan menambah bayangan sendiri. Kedalaman dibuat dari perbedaan `background` dan `surface`.
- Latar snippet disediakan sistem. Jangan menutupnya dengan latar sendiri.

## Shapes

- Tombol teks berbentuk kapsul dan tombol ikon berbentuk lingkaran.
- Kelompok daftar bersudut 16 pt dan kotak kalender bersudut 12 pt.
- Kutipan asal berbentuk balon pesan: sudut 18 pt, dengan sudut kiri bawah 4 pt.
- Jika iOS sudah menentukan sudut sebuah komponen, pakai bawaan iOS.

## Motion

Pakai transisi bawaan iOS saja. Tidak ada gerakan khusus dan tidak ada animasi yang berulang.

## Voice & Content Strategy

Teks antarmuka yang wajib ada di PRD bagian 10.

- Bahasa Indonesia sehari-hari, singkat, tanpa tanda seru.
- Huruf besar hanya di awal kalimat dan nama.
- Tombol memakai kata kerja: “Simpan”, bukan “OK”.
- Jam ditulis dengan titik: 17.00.
- Pesan gagal menyebut yang terjadi dan langkah berikutnya, tanpa menyalahkan pengguna.

## Components

Pakai komponen bawaan iOS lebih dulu. Kolom terakhir berisi hal yang khusus untuk Qleer.

| Komponen | Dasar iOS | Aturan Qleer |
| --- | --- | --- |
| Tombol Simpan, Simpan semua | Tombol utama | `button-primary`. Selalu berupa teks, karena ikon centang mudah dikira “Selesai” |
| Tombol Ubah di pop up | Tombol ikon | `button-icon-edit`, ikon `pencil` |
| Tombol Buang di pop up | Tombol ikon destruktif | `button-icon-discard`, ikon `trash` |
| Tombol Coba lagi, Isi manual | Tombol sekunder | `button-secondary` |
| Tombol Hapus | Tombol destruktif | `button-delete`, tanpa latar berwarna |
| Kotak kalender | Buatan sendiri | `calendar-tile`. Hari di pita atas, lalu angka tanggal, lalu bulan. Hari dan bulan disingkat tiga huruf |
| Tombol “Isi jam” | Tombol kecil | `button-fill-time`. Tampil di tempat jam |
| Kutipan asal | Teks biasa | `source-quote`. Maksimal 2 baris di pop up |
| Saran pengingat | Baris yang bisa diketuk | Ikon `bell`, waktu, lalu panah kecil |
| Baris tugas | List | Judul 1–2 baris. Seluruh baris membuka Detail tugas |
| Kolom cari | Search field | Bawaan iOS |
| Tombol “+” | Tombol toolbar | Ikon `plus` |
| Judul kelompok | Header section | `headline`. Dipakai untuk “Menunggu review” dan “Tanpa tenggat” |
| Kelompok “Selesai” | Disclosure group | Judul tugas dicoret dan memakai `text-secondary` |
| Peringatan izin notifikasi | Baris di atas daftar | Ikon `bell.slash`, teks, dan tombol |

Setiap tombol ikon wajib punya label VoiceOver yang sama dengan namanya, misalnya “Ubah” dan “Buang”.

### Tampilan waktu

| Keadaan | Tampilan |
| --- | --- |
| Pasti | Teks biasa: “17.00” |
| Perkiraan | “18.30” dengan garis bawah putus-putus. VoiceOver menyebutnya sebagai perkiraan |
| Jam kosong | Tombol “Isi jam” |
| Sudah lewat | Ikon `exclamationmark.triangle` dan warna `danger` |

### Penanda status

Semua penanda berupa ikon dan teks.

| Status | Ikon SF Symbols |
| --- | --- |
| Diproses | `ellipsis.circle` |
| Gagal dibaca | `exclamationmark.circle` |
| Selesai | `checkmark.circle` |

### Logo dan ikon aplikasi

Secarik kertas dengan huruf **Q**. Sudut kanan bawah kertas terlipat, dan lipatannya menjadi ekor Q. Warnanya hanya hitam, putih, dan abu-abu, tanpa teks lain.

```svg
<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <rect width="100" height="100" fill="#111111"/>
  <path d="M20 18h60v40L58 80H20z" fill="#FFFFFF"/>
  <path d="M80 58 58 80V62q0-4 4-4z" fill="#9A9AA0"/>
  <circle cx="48" cy="47" r="15" fill="none" stroke="#111111" stroke-width="9"/>
</svg>
```

Jangan membulatkan sudut luarnya, karena iOS melakukannya sendiri.

## Do's and Don'ts

- Pakai balon kutipan hanya untuk teks yang benar-benar berasal dari sumber.
- Uji setiap layar di mode terang, mode gelap, dan ukuran teks terbesar.
- Jangan menambah warna lain, termasuk untuk logo.
- Jangan memakai gradien, ilustrasi, emoji sebagai ikon, atau kilau khas AI.
- Jangan memakai warna untuk menandai prioritas. Qleer tidak punya prioritas.
- Jangan menambah lingkaran centang di baris daftar. PRD menempatkan Selesai di Detail tugas dan notifikasi.
- Jangan meniru warna, ikon, atau logo aplikasi di daftar referensi.

## Referensi

| Referensi | Yang dipelajari |
| --- | --- |
| [Things 3](https://github.com/Meliwat/awesome-ios-design-md/tree/main/design-md/productivity/things-3) | Ruang kosong yang lega |
| [Apple Notes](https://github.com/Meliwat/awesome-ios-design-md/tree/main/design-md/productivity/apple-notes) | Terasa bawaan iPhone, dan pembanding langsung untuk kecepatan mencatat |
| [Todoist](https://github.com/Meliwat/awesome-ios-design-md/tree/main/design-md/productivity/todoist) | Kepadatan baris tugas, tanpa warna prioritasnya |
| [Structured](https://apps.apple.com/us/app/structured-daily-planner/id1499198946) | Waktu yang mudah dipindai |
| [Apple HIG](https://developer.apple.com/design/human-interface-guidelines) | Dasar semua komponen, terutama [snippet](https://developer.apple.com/design/human-interface-guidelines/snippets) |
