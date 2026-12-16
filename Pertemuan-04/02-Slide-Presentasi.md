# Slide Presentasi — Pertemuan 4
## Build Sprint & Bug Hunt (Proyek Individu)

---

## Slide 1: Hari Ini Kamu Jadi Creator Seutuhnya!
# Dari Latihan → Karya Asli Milikmu!

Kemarin kita sudah punya semua alatnya:
- `input()` & `print()` / `f-string`
- Variabel, `int()`, `str`
- `list` / `set` + `.split()` / `.join()`
- `def` + `return` + `# comments`
- `if / elif / else` + `for` / `while`

**Hari ini:** Saatnya merakit semuanya jadi **Proyek Individu**!

> **Speaker Notes (Guru):**
> Bangun rasa percaya diri siswa. Ingatkan bahwa proyek tidak harus sepanjang 500 baris—yang penting idenya jelas, jalan mulus, dan orisinal!

---

## Slide 2: Pilih Jalur Proyekmu (Bebas!)
# Mau Bikin Apa Hari Ini?

| Jalur A: Mini Game | Jalur B: Quiz / Edukasi | Jalur C: Tools Harian |
| :--- | :--- | :--- |
| Suit Batu-Gunting-Kertas vs Bot | Kuis Trivia Sains / Sejarah / Game | Password Generator Anti-Hacker |
| Petualangan Teks (Pilih Jalan!) | Flashcard Kosakata Inggris | Kalkulator Target Tabungan |
| Tebak Kata / Tebak Angka Level | Kuis Matematika Cepat | Pemilih Menu / Jadwal Acak |

**Aturan Emas:** Bikin versi sederhana yang **JALAN DULU**, baru tambah fitur keren!

> **Speaker Notes (Guru):**
> Beri waktu 10 menit untuk mengisi Blueprint di Worksheet dan Pitch 30 detik ke teman sebelah.

---

## Slide 3: Anatomi Proyek Python yang Rapi
# Susun Kodemu Seperti Ini:

```python
# 1. Import modul (kalau butuh acak)
import random

# 2. Data awal (List / Variabel)
pilihan = ["batu", "gunting", "kertas"]

# 3. Kumpulan Fungsi (def)
def cek_menang(pemain, bot):
    # logika penentu menang/kalah
    return hasil

# 4. Program Utama (Loop)
while True:
    # input user, panggil fungsi, tampilkan hasil
```

> **Speaker Notes (Guru):**
> Tunjukkan bahwa memisahkan bagian Data, Fungsi, dan Loop Utama akan membuat program jauh lebih mudah diperbaiki kalau ada error.

---

## Slide 4: Kamus Kilat Membaca Error
# Jangan Panik Kalau Muncul Teks Merah!

| Pesan Error | Artinya Apa? | Cek Bagian Ini! |
| :--- | :--- | :--- |
| **`SyntaxError`** | Salah tulis aturan Python | Lupa `:`, tutup `)`, atau tutup `"` |
| **`IndentationError`** | Spasi masuk tidak rapi | Cek `Tab` / 4 spasi di dalam `if`/`def`/`while` |
| **`NameError`** | Nama tidak dikenal | Typo nama variabel atau fungsi |
| **`TypeError`** | Tipe data tidak cocok | Menggabung teks & angka tanpa `f-string` |

**Tips:** Selalu lihat **nomor baris (`line ...`)** yang ditunjuk pesan error!

> **Speaker Notes (Guru):**
> Tekankan bahwa programmer profesional pun bertemu pesan error setiap hari. Bedanya, mereka membaca nomor baris dan jenis error-nya.

---

## Slide 5: Sesi Build Sprint (40 Menit)
# Fokus Bangun Versi 1 (MVP)

**Checklist Mini Hari Ini:**
- [ ] Program bisa dijalankan tanpa error
- [ ] Ada minimal 1 `list` dan 1 `def`
- [ ] Ada `if/elif/else` dan `for`/`while`
- [ ] **WAJIB:** Save proyek & catat link-nya sebelum menit ke-63!

> **Speaker Notes (Guru):**
> Berkeliling kelas secara aktif. Bantu siswa memecah masalah besar menjadi bagian kecil.

---

## Slide 6: Sesi Seru — BUG HUNT!
# Tukar Kursi & Jadi Penguji Game Temanmu!

Tugasmu sebagai **QA Tester**:
1. Coba mainkan program temanmu seperti pemain biasa
2. Coba ketik huruf besar/kecil atau jawaban aneh — **apakah programnya tahan banting?**
3. Tulis **1 pujian**, **1 bug/error yang ditemukan**, dan **1 ide fitur seru** di Worksheet temanmu!

> **Speaker Notes (Guru):**
> Buat suasana seru seperti sedang uji coba game beta. Pastikan feedback tetap sopan dan membangun!
