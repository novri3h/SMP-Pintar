# SMP Pintar
Belajar Seru untuk Siswa SMP Kelas 7-9 🚀

<img width="332" height="335" alt="Screenshot 2026-12-28 101131" src="https://github.com/user-attachments/assets/e44a9529-8f5b-429a-814c-bf65b7bba648" />

# 🎓 SMP Pintar — Platform Belajar Interaktif SMP

> Aplikasi web edukasi gamifikasi untuk siswa SMP (Kelas 7–9) dengan sistem level, XP, dan penghargaan (achievements).

🔗 **Live Demo:** https://novri3h.github.io/SMP-Pintar/

## 📌 Tentang Proyek

**SMP Pintar** adalah platform belajar interaktif yang dirancang untuk siswa SMP dengan pendekatan **gamifikasi**. Aplikasi ini membantu siswa memilih kelas, mata pelajaran, dan mengikuti kuis untuk mengumpulkan XP, naik level, serta membuka penghargaan (badges/achievements).

- **Nama Aplikasi:** SMP Pintar
- **Tagline:** Mentari Senja • Bapak Ono
- **Target Pengguna:** Siswa SMP Kelas 7, 8, dan 9

## 🧭 Struktur Halaman (Dashboard Utama)

### 🔝 Header / Top Bar
| Elemen | Keterangan |
|---|---|
| 🎓 Logo | Ikon toga (graduation cap) dengan background gradient ungu-pink |
| **Nama Aplikasi** | "SMP Pintar" |
| **Tagline** | "Mentari Senja • Bapak Ono" |
| 🔴 **Badge Level** | `Lv 1` — level pengguna saat ini |
| ⭐ **Badge Bintang** | `0` — jumlah bintang/XP terkumpul |

### 🎉 Banner Sambutan
- **Background:** Gradient ungu → pink (kiri ke kanan)
- **Judul:** "Halo, Pelajar Hebat! 👋"
- **Deskripsi:** "Pilih kelasmu dulu ya, lalu pilih mata pelajaran yang ingin dipelajari!"
- **Dekorasi:** Ikon toga besar semi-transparan di pojok kanan

### 🎒 Section: Pilih Kelas
Judul section dengan ikon tas sekolah 🎒: **"Pilih Kelas"**

Tiga kartu kelas dalam grid 3 kolom:

| Kartu | Ikon | Judul | Subtitle | Status |
|---|---|---|---|---|
| **Kelas 7** | 🌟 Bintang kuning | Kelas 7 | Permulaaan SMP | ✅ **Aktif/terpilih** (border biru) |
| **Kelas 8** | 🚀 Roket | Kelas 8 | Menengah | Belum dipilih |
| **Kelas 9** | 🏆 Piala | Kelas 9 | Persiapan Ujian | Belum dipilih |

### ➡️ Tombol CTA (Call-to-Action)
- **Teks:** "Lanjut Pilih Mapel →"
- **Style:** Tombol lebar penuh, gradient ungu, rounded corners
- **Fungsi:** Melanjutkan ke halaman pemilihan mata pelajaran setelah kelas dipilih

### 🏆 Section: Penghargaan Saya (Achievements)
Judul section dengan ikon piala 🏆: **"Penghargaan Saya"**

Grid 3×3 berisi **9 badge penghargaan** (saat ini semua dalam status *locked/terkunci* — berwarna abu-abu):

| No | Nama Badge | Ikon | Syarat Perolehan |
|----|------------|------|------------------|
| 1 | **Pemula** | 🎯 Target | Selesaikan 1 kuis |
| 2 | **Rajin** | 💧 Tetesan api | Selesaikan 5 kuis |
| 3 | **Tekun** | 💎 Berlian | Selesaikan 10 kuis |
| 4 | **Sempurna** | 💯 Angka 100 | Nilai 100 |
| 5 | **Bintang** | ⭐ Bintang | 100 XP |
| 6 | **Super** | 🌟 Bintang ledakan | 500 XP |
| 7 | **Cerdas** | 🎓 Toga | Coba semua mapel |
| 8 | **Juara** | 👑 Mahkota | Level 5 |
| 9 | **Master** | 🏅 Medali | 1000 XP |

> 💡 Badge yang belum terbuka ditampilkan dalam warna abu-abu (disabled state). Badge yang sudah terbuka kemungkinan akan berwarna penuh.

## 🎨 Desain UI/UX

### Palet Warna
| Elemen | Warna |
|---|---|
| Background | Gradient ungu muda → pink lembut |
| Header | Putih dengan shadow |
| Banner | Gradient ungu `#7C3AED` → pink `#EC4899` |
| Kartu Kelas Aktif | Biru muda dengan border biru `#3B82F6` |
| Kartu Kelas Inaktif | Putih |
| Tombol CTA | Ungu `#6366F1` |
| Badge Level | Ungu `#7C3AED` |
| Badge Bintang | Kuning-oranye `#F59E0B` |
| Badge Achievement (locked) | Abu-abu muda |

### Gaya Visual
- **Tema:** Playful, ramah anak, gamifikasi
- **Layout:** Card-based, rounded corners besar (~16–24px)
- **Ikon:** Emoji native untuk kesederhanaan dan daya tarik visual
- **Tipografi:** Sans-serif modern, bold untuk judul
- **Responsif:** Grid 3 kolom untuk desktop, kemungkinan 1 kolom untuk mobile

## ✨ Fitur Utama

1. **Pemilihan Kelas (7, 8, 9)** — Hierarki belajar sesuai jenjang SMP
2. **Pemilihan Mata Pelajaran** — Lanjutan setelah kelas dipilih (lihat screenshot sebelumnya)
3. **Sistem Level & XP** — `Lv 1` dengan pengumpulan bintang/XP
4. **Sistem Penghargaan (Achievements)** — 9 badge dengan syarat berbeda:
   - 🎯 Berbasis kuis (1, 5, 10 kuis)
   - 💯 Berbasis nilai (nilai sempurna)
   - ⭐ Berbasis XP (100, 500, 1000 XP)
   - 🎓 Berbasis eksplorasi (coba semua mapel)
   - 👑 Berbasis level (Level 5)
5. **Gamifikasi Penuh** — Level, XP, bintang, dan badges untuk memotivasi belajar
6. **Banner Sambutan Personal** — Sapaan ramah untuk engagement pengguna


## 🛠️ Tech Stack

- HTML, CSS (Tailwind CSS / custom), JavaScript
- Atau framework: React / Vue / Next.js
- State Management: untuk level, XP, dan badge (localStorage / backend)
- Routing: React Router / Vue Router (untuk navigasi Kelas → Mapel → Kuis)
- Ikon: Emoji native atau library seperti Lucide/Phosphor Icons


## 🚀 Cara Menggunakan

1. Buka aplikasi di browser
2. Lihat **level** dan **bintang** di pojok kanan atas
3. Pilih **kelas** (7, 8, atau 9)
4. Klik **"Lanjut Pilih Mapel"** untuk memilih mata pelajaran
5. Ikuti kuis untuk mendapatkan XP dan membuka **penghargaan**
6. Kumpulkan semua 9 badge untuk menjadi **Master**!

## 🎯 Target Pengguna

- 👨‍🎓 Siswa SMP Kelas 7, 8, dan 9
- 👩‍🏫 Guru sebagai media pembelajaran interaktif
- 👨‍👩‍👧 Orang tua untuk memantau progress belajar

## 📄 Lisensi

[![MIT license](https://img.shields.io/badge/License-MIT-blue.svg)](https://lbesson.mit-license.org/) [![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)

## Credit
> 𝕋𝕣𝕚 𝕙𝕒𝕣𝕥𝕠𝕟𝕠


[![My Blogs](https://img.shields.io/badge/Blogger-FF5722?style=for-the-badge&logo=blogger&logoColor=white)](https://bit.ly/M-UMKM) [![Tik Tok](https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@_.n.a.d_) [![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/semut.nunggings/) [![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/nadhif.studio/) [![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://www.twitter.com/@ThE_dUduLs/)
