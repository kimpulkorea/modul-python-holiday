# Pertemuan 3 — Modul Guru Lengkap: The Game Brain (`Conditionals` & `Loops`)

- **Durasi:** 90 Menit (Tatap Muka / Offline)
- **Target Siswa:** Kelas 3 SMP
- **Platform Utama:** Raspberry Pi Code Editor / Trinket Python 3
- **Cakupan Materi PDF:** *Comparisons and Booleans, Conditionals: If, Else, Elif (Exercise & Improve), While Loops, For Loops and nesting.*

---

## 1. Tujuan Pembelajaran
Di akhir sesi 90 menit, siswa mampu:
1. Menggunakan tipe data Boolean (`True`/`False`), operator perbandingan (`==`, `!=`, `>`, `<`, `>=`, `<=`), dan operator logika (`and`, `or`, `not`).
2. Membedakan dengan tegas fungsi `=` (penugasan) vs `==` (perbandingan).
3. Mengendalikan alur program dengan `if`, `elif`, dan `else`, termasuk menyusun urutan kondisi yang logis.
4. Menggunakan `for` loop (`range()` & iterasi `list`) untuk jumlah perulangan pasti, serta `while` loop (`break` / kondisi berhenti) untuk perulangan dinamis.
5. Menggunakan `random.randint()`, operator `+=`, dan `max()` dalam pembuatan game kuis atau tebak angka.

---

## 2. Dokumentasi Teknis Guru (Referensi Lengkap Materi Hari 3)

### 2.1 Tipe Data Boolean (`bool`) & Operator Perbandingan
- Python hanya mengenal dua nilai Boolean: **`True`** dan **`False`** (huruf `T` dan `F` **wajib kapital!** Menulis `true` tanpa kutip memicu `NameError`).
- Setiap ekspresi perbandingan menghasilkan `bool`:
  - `==` (sama dengan), `!=` (tidak sama dengan), `>`, `<`, `>=`, `<=`.
  - **Perbedaan Fatal `=` vs `==`:**
    - `skor = 10` → mengisi nilai `10` ke variabel `skor`.
    - `skor == 10` → membandingkan isi `skor` dengan `10`.
    - Menulis `if skor = 10:` langsung memicu `SyntaxError` di Python.
  - **Perbandingan Antar Tipe Data:**
    - `"10" == 10` bernilai **`False`** (tidak error, tetapi tipe `str` dan `int` tidak pernah sama!).
    - `"10" > 5` memicu **`TypeError`** (tidak bisa membandingkan lebih besar/kecil antara `str` dan `int`).
    - `"apel" == "Apel"` bernilai **`False`** (case-sensitive). Selalu normalkan input teks user dengan `.lower()`.

---

### 2.2 Operator Logika (`and`, `or`, `not`) & Urutan Prioritas
| Operator | Aturan Evaluasi | Contoh | Hasil |
| :---: | :--- | :--- | :---: |
| `and` | `True` **hanya jika kedua sisi** `True` | `(level >= 5) and ("ya" == "ya")` | `True` |
| `or` | `True` jika **minimal salah satu** `True` | `(5 > 10) or (2 == 2)` | `True` |
| `not` | Membalik nilai Boolean | `not True` | `False` |

**Catatan Penting untuk Guru:**
- **Urutan Prioritas:** `not` dievaluasi paling dulu, lalu `and`, terakhir `or`. Gunakan tanda kurung `(...)` jika menggabungkan `and` dan `or` agar tidak membingungkan!
- **Jebakan Bahasa Manusia:** Siswa sering menulis `if pilihan == "batu" or "kertas":` — ini **SALAH LOGIKA!** Di Python, `"kertas"` yang tidak kosong selalu dianggap `True`, sehingga kondisi itu selalu bernilai `True`! Penulisan yang benar wajib lengkap di kedua sisi: `if pilihan == "batu" or pilihan == "kertas":` (atau `if pilihan in ["batu", "kertas"]:`).

---

### 2.3 Percabangan `if`, `elif`, `else`
**Mekanisme Eksekusi:**
1. Python mengecek dari atas ke bawah.
2. Begitu menemukan **1 cabang yang bernilai `True`**, Python menjalankan blok yang menjorok (*indented*) di cabang tersebut lalu **langsung melompati semua sisa `elif` dan `else`**.
3. **Kenapa Urutan Kondisi Penting?**
   ```python
   if skor >= 50:
       print("Epic")
   elif skor >= 90:
       print("Mythic")   # TIDAK AKAN PERNAH TERSENTUH! Karena 95 >= 50 sudah True duluan!
   ```
   Selalu urutkan kondisi rentang dari yang **paling ketat / paling tinggi (`>= 90`) ke yang paling rendah (`>= 50`)**.
4. **Beda `if` berurutan vs `if / elif`:**
   - Pakai `if ... elif ... else` jika hanya boleh ada **1 pemenang/hasil** (contoh: penentuan rank nilai).
   - Pakai `if` terpisah-pisah jika **beberapa kondisi bisa terpenuhi sekaligus** (contoh: cek apakah bonus poin A aktif AND bonus poin B aktif).

---

### 2.4 `for` Loop, `range()`, & Nested Loop
1. **Fungsi `range()`:**
   - `range(3)` → menghasilkan urutan `0, 1, 2` (mulai dari `0`, berhenti sebelum `3`).
   - `range(1, 6)` → menghasilkan `1, 2, 3, 4, 5` (`start` ikut, `stop` **tidak ikut**).
   - `range(0, 10, 2)` → melangkah 2 per 2: `0, 2, 4, 6, 8`.
   - `range(5, 0, -1)` → hitung mundur: `5, 4, 3, 2, 1`.
2. **Dua Cara Mengulang `list`:**
   - **Cara 1 (Langsung ambil isi):** `for barang in inventori:` → paling bersih jika hanya butuh nilainya.
   - **Cara 2 (Pakai Indeks — dipakai di Tantangan Quiz Battle!):**
     ```python
     for i in range(len(pertanyaan)):
         jawaban = input(pertanyaan[i])
         if jawaban.lower() == kunci[i]:
             ...
     ```
     Dipakai saat kita perlu menyelaraskan **2 list sekaligus** pada indeks `i` yang sama (`pertanyaan[i]` dengan `kunci[i]`).
3. **Nested `for` Loop (Referensi PDF *For Loops and nesting*):**
   - Loop di dalam loop: untuk setiap 1 putaran loop luar, loop dalam selesai berputar penuh. Contoh praktis bila ditanya siswa:
     ```python
     for level in range(1, 3):
         for stage in range(1, 4):
             print(f"Level {level} - Stage {stage}")
     ```
     Menghasilkan 2 × 3 = 6 kombinasi (`Level 1 - Stage 1` ... `Level 2 - Stage 3`).

---

### 2.5 `while` Loop, `break`, `continue`, & Infinite Loop
1. **Cara Kerja `while kondisi:`**
   - Sebelum setiap putaran, Python mengevaluasi `kondisi`. Jika `True`, jalankan isi loop; jika `False`, lewati loop dan lanjut ke kode di bawahnya.
2. **Kontrol Alur di Dalam Loop:**
   - **`break`:** Menghentikan loop **seketika** dan langsung keluar ke baris setelah loop (sangat berguna saat pemain menebak benar atau memilih keluar dari menu `while True:`).
   - **`continue`:** Melewati sisa baris di putaran saat ini dan **langsung kembali mengecek kondisi** ke atas loop (berguna jika ingin mengulang pertanyaan saat input tidak valid).
3. **Mencegah & Mengatasi *Infinite Loop*:**
   - Terjadi ketika kondisi `while` selalu `True` dan tidak ada perubahan variabel atau `break` (misal lupa menulis `nyawa = nyawa - 1` atau `nyawa -= 1`).
   - Jika siswa mengalami browser macet/mencetak teks tanpa henti: tekan tombol **Stop** (ikon kotak merah) di Raspberry Pi Code Editor/Trinket, atau refresh tab.

---

### 2.6 Fungsi & Operator Pendukung di Tantangan Hari 3
1. **`random.randint(a, b)`:**
   - Mengembalikan bilangan bulat acak antara `a` sampai `b` (**keduanya IKUT!** Berbeda dengan `range(1, 20)` yang berhenti di `19`, `random.randint(1, 20)` bisa menghasilkan `1` maupun `20`).
2. **Operator Penugasan Singkat (`+=`, `-=`):**
   - `skor += 10` sama persis dengan `skor = skor + 10`.
   - `nyawa -= 1` sama persis dengan `nyawa = nyawa - 1`.
3. **Fungsi `max(daftar)`:**
   - Dipakai di **Level 3 Boss Challenge** untuk mencari nilai tertinggi dalam `list` (`max(riwayat_skor)`).
   - **Kasus Tepi:** Jika `riwayat_skor` masih kosong `[]`, `max([])` memicu `ValueError: max() arg is an empty sequence`. Pastikan minimal 1 ronde sudah selesai dan `.append()` ke list sebelum memanggil `max()`.

---

## 3. Persiapan Guru Sebelum Kelas
1. Siapkan ruang sedikit di dekat meja siswa untuk permainan berdiri/duduk saat icebreaker "Gerbang Logika Kelas".
2. Cetak [03-Worksheet-Siswa.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-03/03-Worksheet-Siswa.md) dan siapkan [04-Tantangan-Coding.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-03/04-Tantangan-Coding.md).

---

## 4. Alur Mengajar Lengkap & Panduan Slide-by-Slide (90 Menit)

### Segmen A: Pembukaan & Icebreaker "Gerbang Logika & Loop Kelas" (00–12' | 12 Menit) — *Slide 1*
1. **Gerbang Logika Fisik (6 Menit):** Seluruh siswa berdiri.
   - Ronde 1: *"If kalian suka bakso `and` datang lebih awal: angkat tangan! Elif suka bakso saja: tepuk tangan 1x! Else: jongkok!"*
   - Ronde 2: *"If bulan lahir ganjil `or` pakai jam tangan: duduk! Else: tetap berdiri!"*
   - **Tanya:** *"Mengapa kelompok pertama tidak ikut melakukan aksi `else`?"* → Karena dalam `if/elif/else`, hanya **1 jalur** yang dijalankan!
2. **Simulasi Fisik `for` vs `while` (6 Menit):**
   - `for`: *"Ulangi `for i in range(4)`: tepuk meja 4 kali!"* (Jumlah pasti).
   - `while`: *"Tepuk tangan pelan `while` jempol saya belum terangkat!"* (Berhenti bergantung kondisi).

---

### Segmen B: Live Interactive Coding 1 — Boolean & `if/elif/else` (12–26' | 14 Menit) — *Slide 2–4*
1. **Slide 2 & 4 (`==`, `!=`, `and`, `or`, `not`):** Jelaskan beda `=` vs `==` dan contoh kesalahan `"apel" == "Apel"` (`False`).
2. **Slide 3 (Penentu Rank Game + Eksperimen Urutan Salah):**
   ```python
   skor = int(input("Skormu (0-100): "))

   if skor >= 90:
       print("Rank: MYTHIC!")
   elif skor >= 75:
       print("Rank: LEGEND!")
   elif skor >= 50:
       print("Rank: EPIC!")
   else:
       print("Rank: WARRIOR!")
   ```
   - **Eksperimen 2 Arah:** Tukar baris `if skor >= 50:` ke paling atas, masukkan angka `95`, dan biarkan siswa melihat sendiri kenapa hasilnya salah menjadi `"EPIC!"`.

---

### Segmen C: Live Interactive Coding 2 — `for` Loop & `while` Loop (26–42' | 16 Menit) — *Slide 5–6*
1. **Slide 5 (`for` Loop pada `range()` dan `list`):**
   ```python
   for i in range(1, 6):
       print(f"Level {i}")

   inventori = ["Pedang", "Tameng", "Ramuan"]
   for barang in inventori:
       print("Kamu punya:", barang)
   ```
   - Jika ada waktu 2 menit, tunjukkan 1 contoh singkat nested loop (`for` di dalam `for`).
2. **Slide 6 (`while` Loop + `break`):**
   ```python
   nyawa = 3

   while nyawa > 0:
       tebak = input(f"[Nyawa {nyawa}] Password rahasia: ").lower()
       if tebak == "python":
           print("Akses diterima!")
           break
       nyawa -= 1
       print("Salah!")

   if nyawa == 0:
       print("Game Over! Nyawa habis.")
   ```

---

### Segmen D: Aktivitas Worksheet (42–52' | 10 Menit)
- Siswa mengerjakan [03-Worksheet-Siswa.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-03/03-Worksheet-Siswa.md) Bagian A, B, dan C (menyiapkan ide Proyek Individu untuk Hari 4).
- Bahas Bagian A & B secara cepat bersama kelas.

---

### Segmen E: Tantangan Coding & Uji Coba Berpasangan (52–82' | 30 Menit) — *Slide 7*
- Sebelum Level 2 dimulai, tuliskan di papan tulis sintaks `random.randint(1, 20)` (untuk Pilihan A) dan cara mengambil isi 2 list paralel `pertanyaan[i]` / `kunci[i]` (untuk Pilihan B).
- Siswa mengerjakan [04-Tantangan-Coding.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-03/04-Tantangan-Coding.md) (Level 1 → Level 2 Pilihan A/B → Level 3 Boss).
- **Menit 76–82:** Siswa mencoba game/kuis teman sebangkunya lalu diskusi kelas: *"Untuk membuat menu utama yang terus muncul sampai user pilih 'Keluar', lebih cocok `for` atau `while`?"*

---

### Segmen F: Penutup & Pengumuman Proyek Hari 4 (82–90' | 8 Menit)
- Minta siswa menyimpan ide **Bagian C Worksheet** untuk dibawa besok saat **Build Sprint Proyek Individu (bebas: Game / Quiz / Tools Harian)**.
- **Misi Rumah Opsional:** Latihan *Conditionals & Loops* di Scrimba (`https://scrimba.com/learn-python-c03`) atau HackerRank (`https://www.hackerrank.com/domains/python`).

---

## 5. Pembahasan Lengkap Worksheet (`03-Worksheet-Siswa.md`)

### Pembahasan Bagian A (Tebak Output)
1. `x = 15` → `if x > 20:` (`False`) → `elif x > 10:` (`True`) → **`Sedang`**. (`else` tidak dijalankan karena `elif` sudah `True`).
2. `for n in range(3): print("Go", n)` → `range(3)` berisi `0, 1, 2`.
   - Baris 1: `Go 0`
   - Baris 2: `Go 1`
   - Baris 3: `Go 2`
3. `angka = 1`, `while angka <= 3:` mencetak `1`, lalu `angka` jadi `2` → cetak `2`, jadi `3` → cetak `3`, jadi `4` → `4 <= 3` adalah `False`, loop berhenti! Output: `1`, `2`, `3` (masing-masing di baris baru).

### Pembahasan Bagian B (Flowchart Mini)
- Operator yang benar adalah **`and`** (`if level >= 5 and punya_kunci == "ya":`).
- Jika **True:** `"Selamat! Pintu Level Boss terbuka!"`
- Jika **False:** `"Syarat belum cukup! Naikkan level dan cari Kunci Emas."`

---

## 6. Solusi Referensi & Coaching Semua Tantangan (`04-Tantangan-Coding.md`)

### Solusi Level 1 — Warm-Up: Gatekeeper Taman Hiburan
```python
print("=== CEK TIKET WAHANA EKSTREM ===")
tinggi = int(input("Masukkan tinggi badanmu (cm): "))
tiket_vip = input("Apakah punya tiket VIP? (ya/tidak): ").lower()

if tinggi >= 140 and tiket_vip == "ya":
    print("Langsung masuk jalur cepat!")
elif tinggi >= 140:
    print("Boleh naik, silakan antre reguler.")
else:
    print("Maaf, belum memenuhi batas tinggi wahana.")
```

### Solusi Level 2 (Pilihan A) — Tebak Angka Rahasia Ber-Nyawa
```python
import random

target = random.randint(1, 20)
nyawa = 5

print("=== TEBAK ANGKA RAHASIA (1-20) ===")
while nyawa > 0:
    tebakan = int(input(f"[Nyawa: {nyawa}] Masukkan tebakanmu: "))
    if tebakan == target:
        print("BOOM! Tebakanmu tepat! Kamu menang!")
        break
    elif tebakan < target:
        print("Terlalu KECIL! Naikkan lagi.")
    else:
        print("Terlalu BESAR! Turunkan lagi.")
    nyawa -= 1

if nyawa == 0:
    print(f"Yah, nyawa habis! Angka rahasianya adalah {target}.")
```

### Solusi Level 2 (Pilihan B) — Mini Quiz Battle
```python
# Daftar pertanyaan dan kunci jawaban yang sejajar indeksnya
pertanyaan = [
    "1. Ibukota Indonesia yang baru bernama? ",
    "2. Planet terdekat dari Matahari adalah? ",
    "3. Hasil dari 12 * 3 adalah? "
]
kunci = ["nusantara", "merkurius", "36"]

skor = 0
print("=== MINI QUIZ BATTLE ===")

for i in range(len(pertanyaan)):
    jawaban = input(pertanyaan[i]).strip().lower()
    if jawaban == kunci[i]:
        print("BENAR! +10 poin\n")
        skor += 10
    else:
        print(f"SALAH! Jawaban yang benar: {kunci[i]}\n")

print(f"Kuis selesai! Skor akhirmu: {skor} / {len(pertanyaan) * 10}")
```

### Solusi Level 3 — Boss Challenge: Sistem "Main Lagi?" & Statistik Skor
```python
import random

riwayat_skor = []

while True:
    target = random.randint(1, 20)
    nyawa = 5
    skor_ronde = 0
    print("\n=== RONDE BARU: TEBAK ANGKA (1-20) ===")

    while nyawa > 0:
        tebakan = int(input(f"[Nyawa: {nyawa}] Tebakanmu: "))
        if tebakan == target:
            skor_ronde = nyawa * 20   # Sisa nyawa jadi poin bonus!
            print(f"MENANG! Skor ronde ini: {skor_ronde}")
            break
        elif tebakan < target:
            print("Terlalu KECIL!")
        else:
            print("Terlalu BESAR!")
        nyawa -= 1

    if nyawa == 0:
        print(f"Kalah! Angkanya adalah {target}. Skor: 0")

    riwayat_skor.append(skor_ronde)

    lanjut = input("Mau main lagi? (ya/tidak): ").strip().lower()
    if lanjut == "tidak":
        break

print("\n=== STATISTIK PERMAINAN ===")
print("Riwayat skor:", riwayat_skor)
print("Skor tertinggi:", max(riwayat_skor))
```

---

## 7. Troubleshooting & FAQ Teknis Hari 3

| Masalah / Error di Layar Siswa | Penyebab Umum | Solusi Cepat Guru |
| :--- | :--- | :--- |
| `SyntaxError: invalid syntax` di baris `if` | Lupa menuliskan titik dua `:` di akhir `if`, `elif`, `else`, `for`, atau `while`, atau memakai `=` alih-alih `==`. | Cek ujung kanan baris `if`/`elif`/`else` dan pastikan pakai `==` untuk membandingkan. |
| Program berjalan terus tanpa henti (*Infinite Loop*) | Lupa mengurangi `nyawa -= 1` di dalam `while` atau lupa `break` saat menang. | Tekan tombol **Stop** merah, lalu tambahkan pengubah kondisi atau `break`. |
| Kondisi `elif` tidak pernah dijalankan meski angka cocok | Urutan kondisi terbalik (misal `>= 50` ditaruh sebelum `>= 90`), atau salah menulis `if x == "a" or "b":`. | Urutkan kondisi dari paling spesifik/tinggi ke rendah, dan tulis ulang kedua sisi `or`. |
| `NameError: name 'true' is not defined` | Menulis `true`/`false` dengan huruf kecil. | Ubah menjadi `True` / `False` (kapital di awal). |
| `ValueError` saat memasukkan jawaban angka | Mengetik huruf pada `int(input())`. | Ingatkan isi angka bulat saat tes; teknik pencegah crash input ini akan dibahas tuntas di Pertemuan 4! |
