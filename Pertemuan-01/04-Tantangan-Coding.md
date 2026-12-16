# Tantangan Coding — Pertemuan 1
**Editor:** `https://editor.raspberrypi.org/en/projects/blank-python-starter` (atau Trinket Python 3)

---

## Level 1 — Warm-Up: Kartu Identitas Digital
**Misi:** Buat program yang menanyakan **nama**, **asal sekolah**, dan **umur** pengguna menggunakan `input()`, lalu tampilkan kartu identitas rapi dengan garis pembatas menggunakan `f-string`.

**Contoh Tampilan yang Diharapkan:**
```text
Siapa namamu? Aulia
Asal sekolahmu? SMPN 1
Umurmu berapa? 14

==============================
KARTU IDENTITAS CODER
Nama    : AULIA
Sekolah : SMPN 1
Umur    : 14 tahun
==============================
```
> **Petunjuk:** Gunakan `.upper()` untuk membuat nama otomatis menjadi huruf kapital semua!

---

## Level 2 — Core Challenge: Bot Pembuat Julukan & Agen Rahasia
**Misi:** Kembangkan rancangan dari **Worksheet Bagian B** menjadi program interaktif penuh!

**Syarat Program:**
1. Meminta minimal **3 input** dari pengguna (minimal ada 1 angka yang diubah dengan `int()`).
2. Menggunakan minimal **2 trik String Magic** (pilih dari: *slicing* `[0:3]`, balik kata `[::-1]`, `.replace()`, atau `.upper()`/`.lower()`).
3. Melakukan minimal **1 perhitungan matematika** dari angka yang dimasukkan pengguna.
4. Menampilkan hasil menggunakan **f-string** dengan tampilan menarik.

**Contoh Ide Output:**
```text
=== BOT AGEN RAHASIA ===
Nama panggilan: Bintang
Makanan favorit: Bakso
Angka hoki (1-99): 12

Halo Bintang!
Kode Agenmu     : BIN-BAKSO
Password Rahasia: gnatnib12
Level Energi    : 84%
```

---

## Level 3 — Boss Challenge: Sensor Kata & Kalkulator Umur Masa Depan
**Misi (Untuk yang sudah selesai Level 2):**
Buat program yang:
1. Meminta pengguna menulis **1 kalimat bebas** (contoh: *"Aku malas banget hari ini karena hujan"*).
2. Secara otomatis mengubah kata negatif menjadi positif menggunakan `.replace()` (misal `"malas"` → `"rajin"`, `"susah"` → `"gampang"`).
3. Meminta **tahun lahir** pengguna, lalu menghitung berapa umur mereka di tahun **2035** dan **2045**.
4. Menampilkan panjang jumlah huruf pada kalimat tersebut menggunakan `len(kalimat)`.

**Bonus Eksplorasi:** Bagaimana cara mengambil **3 huruf terakhir** dari nama pengguna memakai *slicing*? Coba uji di editor!
