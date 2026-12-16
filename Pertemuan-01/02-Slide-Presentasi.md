# Slide Presentasi — Pertemuan 1
## Python Identity, String Magic & Interactive Chatbot

---

## Slide 1: Selamat Datang di Python Holiday Program!
# Misi 5 Hari: Dari Nol Jadi Pembuat Program!

- Bahasa paling populer di dunia: **AI, Data Science, Game, & Software**
- Target kita di Hari 5: **1 Karya Python Mandiri** + **Video Demo 1–2 Menit**
- Peluang keren: Modal awal menuju **Coolest Projects Indonesia 2026**!

> **Speaker Notes (Guru):**
> Tanyakan ke kelas: *"Aplikasi atau game apa yang paling sering kalian pakai? Tahukah kalian di balik YouTube, Instagram, dan AI ada kode Python?"* Bangun antusiasme bahwa di kelas ini mereka bukan cuma pengguna teknologi, tapi pembuatnya.

---

## Slide 2: Icebreaker — Guru Jadi Robot!
# Aturan Main: "Robot Super Harfiah"

- Guru adalah komputer yang **tidak bisa menebak**
- Tugas kalian: Beri perintah **langkah demi langkah** supaya robot berhasil menulis **"HAI"** di papan tulis
- Jika instruksimu kurang jelas → **ERROR!**

> **Speaker Notes (Guru):**
> Jalankan permainan selama 8–9 menit sebelum siswa menyentuh laptop. Tegaskan bahwa error bukan berarti gagal, tapi tanda komputer minta instruksi yang lebih tepat.

---

## Slide 3: Senjata Pertama — `print()` & Teks
# Menyapa Dunia Lewat Layar

```python
print("Halo Kelas 3 SMP!")
print("=" * 25)
print("Hari 1: Python Identity")
```

**Tebak dulu sebelum di-Run:**
Apa hasil dari `"=" * 25`?
- A. Error
- B. Tulisan `=25`
- C. Garis `=========================`

> **Speaker Notes (Guru):**
> Minta siswa angkat tangan memilih A, B, atau C sebelum menekan Run di Raspberry Pi Code Editor.

---

## Slide 4: Variabel & 3 Tipe Data Inti
# Variabel = Kotak Penyimpanan Berlabel

```python
nama = "Raka"       # str  (String / Teks - pakai tanda kutip)
umur = 14           # int  (Integer / Bilangan bulat)
tinggi = 162.5      # float (Desimal - pakai titik, bukan koma!)
```

**Ingat 3 Aturan Nama Variabel:**
1. Tidak boleh ada spasi (pakai `_`, contoh: `nama_lengkap`)
2. Tidak boleh diawali angka (`1nama` ❌, `nama1` ✅)
3. Huruf besar & kecil dianggap beda (`Nama` ≠ `nama`)

> **Speaker Notes (Guru):**
> Tekankan kesalahan paling sering bagi pemula Indonesia: menulis desimal pakai koma (`162,5`), padahal Python wajib pakai titik (`162.5`).

---

## Slide 5: Mengobrol dengan Pengguna — `input()`
# Membuat Program Jadi 2 Arah!

```python
nama = input("Siapa namamu? ")
print("Halo", nama, "selamat datang!")
```

### WASPADA JEBAKAN!
Kenapa kode di bawah ini **ERROR**?
```python
tahun = input("Tahun lahir? ")
umur = 2026 - tahun
```
**Rahasia Penting:** `input()` SELALU menghasilkan **teks (`str`)**, bukan angka!

> **Speaker Notes (Guru):**
> Demo error-nya di layar terlebih dahulu agar siswa melihat `TypeError`. Baru tunjukkan solusinya di slide berikutnya.

---

## Slide 6: Typecasting & Operator Aritmatika
# Mengubah Teks Jadi Angka dengan `int()`

```python
tahun = int(input("Tahun lahir? "))
umur = 2026 - tahun
print("Umurmu tahun ini:", umur)
```

| Operator | Fungsi | Contoh | Hasil |
| :--- | :--- | :--- | :--- |
| `+` `-` `*` | Tambah, kurang, kali | `5 * 2` | `10` |
| `/` | Bagi (hasil desimal) | `7 / 2` | `3.5` |
| `//` | Bagi bulat (buang sisa) | `7 // 2` | `3` |
| `%` | Sisa bagi (modulo) | `7 % 2` | `1` |
| `**` | Pangkat | `3 ** 2` | `9` |

> **Speaker Notes (Guru):**
> Tanyakan: *"Kalau `10 % 3` hasilnya berapa?"* (Jawab: `1`, sisa bagi). Modulo ini nanti sering dipakai di game!

---

## Slide 7: String Magic Lab!
# Trik Rahasia Mengolah Teks

```python
teks = "PYTHON"
# Indeks: 0 1 2 3 4 5

print(teks[0])      # P (huruf pertama)
print(teks[0:3])    # PYT (indeks 0, 1, 2 — angka 3 tidak ikut!)
print(teks[-1])     # N (huruf paling belakang)
print(teks[::-1])   # NOHTYP (membalik kata!)
```

### Plus 3 Jurus Tambahan:
- `.upper()` / `.lower()` → ubah huruf besar / kecil
- `.replace("lama", "baru")` → ganti kata otomatis
- `f"Halo {nama}, umurmu {umur}"` → **f-string** (gabung teks & variabel super rapi!)

> **Speaker Notes (Guru):**
> Ajak siswa mencoba `nama[::-1]` pada nama mereka sendiri di editor. Biasanya langsung seru melihat nama mereka dibalik.

---

## Slide 8: Misi Sekarang!
# Tantangan Coding & Tukar Uji Coba

1. Kerjakan **Worksheet Bagian A & B** terlebih dahulu (10 menit).
2. Buka **Tantangan Coding Hari 1** di Raspberry Pi Code Editor.
3. Selesaikan **Level 1 → Level 2 (Chatbot / Generator Julukan)** → **Level 3 (Bonus)**.
4. **Menit ke-74:** Tukar tempat duduk dan uji program buatan teman sebelahmu!

> **Speaker Notes (Guru):**
> Berkeliling membantu siswa yang mengalami error kutip tidak ditutup atau lupa tanda kurung. Jangan langsung mengetikkan untuk mereka—tunjuk barisnya dan ajak mereka membaca pesan error bersama.
