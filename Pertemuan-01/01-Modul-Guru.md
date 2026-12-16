# Pertemuan 1 — Modul Guru Lengkap: Python Identity, String Magic & Interactive Chatbot

- **Durasi:** 90 Menit (Tatap Muka / Offline)
- **Target Siswa:** Kelas 3 SMP (Usia 14–15 tahun)
- **Platform Utama:** Raspberry Pi Code Editor (`https://editor.raspberrypi.org/en/projects/blank-python-starter`)
- **Platform Alternatif:** Trinket (`https://trinket.io/`) — *wajib mode Python 3*
- **Cakupan Materi PDF:** *Course Introduction, Running Python, Print Statement, Variables, Datatypes & Typecasting, Arithmetic Operators, String Basics / Slicing, String Part 2: Find/Replace & Formatting, User Input.*

---

## 1. Tujuan Pembelajaran
Di akhir sesi 90 menit, siswa mampu:
1. Menjalankan kode Python 3 di browser dan memahami bahwa komputer membaca instruksi secara harfiah dan berurutan dari atas ke bawah.
2. Membuat variabel dengan aturan penamaan yang sah serta membedakan tipe data `str`, `int`, dan `float`.
3. Menerima masukan dari pengguna via `input()` dan melakukan *typecasting* (`int()`, `str()`, `float()`) untuk menghindari `TypeError`.
4. Mengolah teks menggunakan *string indexing/slicing*, `.upper()`/`.lower()`, `.replace()`, `len()`, dan *f-string*.
5. Membangun program interaktif 2 arah (*Chatbot / Generator Julukan*) dan mengujinya bersama teman sebangku.

---

## 2. Dokumentasi Teknis Guru (Referensi Lengkap Materi Hari 1)
> Bagian ini disusun layaknya dokumentasi resmi agar guru memahami bukan hanya sintaks dasar, tetapi juga **perilaku internal, batasan, kasus tepi (*edge cases*), dan potensi pertanyaan kritis siswa kelas 3 SMP** untuk seluruh materi pada Slide, Worksheet, dan Tantangan Coding Hari 1.

### 2.1 Lingkungan Eksekusi: Raspberry Pi Code Editor vs Trinket
- **Raspberry Pi Code Editor** memakai **Python 3** murni di browser. Fitur modern seperti *f-string* (`f"Halo {nama}"`) berjalan 100% normal.
- **Perhatian jika memakai Trinket (`trinket.io`):**
  - Akun gratis Trinket memiliki mode Python (lama/Python 2) dan Python 3. Di Python 2, `f"..."` akan memunculkan `SyntaxError`, dan `7 / 2` menghasilkan `3` (bukan `3.5`).
  - **Solusi guru:** Pastikan tab editor adalah **Python 3** (atau gunakan Raspberry Pi Code Editor sebagai standar kelas). Jika terpaksa berada di Python 2, ganti `f"Halo {nama}"` dengan `"Halo {}".format(nama)` atau `print("Halo", nama)`.

---

### 2.2 Fungsi `print()`
**Sintaks:**
```python
print(*objects, sep=' ', end='\n')
```
**Perilaku penting yang perlu guru kuasai:**
1. **Memisahkan argumen dengan koma (`,`) vs tanda tambah (`+`):**
   - `print("Umur:", 14)` → Valid! Koma otomatis menyisipkan **1 spasi** di antara argumen dan bisa mencampur `str` dengan `int`/`float`.
   - `print("Umur: " + 14)` → **ERROR (`TypeError`)!** Operator `+` hanya bisa menggabungkan `str` dengan `str`. Jika ingin pakai `+`, angka harus diubah dengan `str(14)`.
2. **Repetisi String dengan `*`:**
   - `"=" * 25` menghasilkan `"========================="`. Hanya bekerja untuk `str * int` (atau `int * str`). Jika `str * float` (misal `"=" * 2.5`) atau `str * str`, muncul `TypeError`.
3. **Baris Baru (`\n`) dan Tanda Kutip di Dalam Teks:**
   - Jika siswa bertanya *"Kak, gimana kalau mau nulis tanda kutip di dalam kalimat?"*: gunakan kutip berbeda (`print("Kata Budi, 'Halo!'")`) atau karakter escape (`\"`).
   - `\n` di dalam string memaksa teks turun ke baris baru.

---

### 2.3 Variabel & Aturan Penamaan (*Identifiers*)
Variabel di Python adalah **label/referensi** yang menunjuk ke sebuah nilai di memori (sering dianalogikan sebagai "kotak berlabel").
```python
nama = "Raka"
nama = "Sinta"   # Nilai lama ("Raka") tertimpa; sekarang nama merujuk ke "Sinta"
```
**Aturan Resmi Penamaan Variabel Python:**
1. Hanya boleh memakai huruf (`a-z`, `A-Z`), angka (`0-9`), dan garis bawah (`_`).
2. **Tidak boleh diawali angka:** `pemain1` (sah), `1pemain` (`SyntaxError`).
3. **Tidak boleh mengandung spasi atau tanda hubung:** `nama lengkap` atau `nama-lengkap` salah; gunakan `snake_case` seperti `nama_lengkap`.
4. **Case-sensitive:** `umur`, `Umur`, dan `UMUR` adalah 3 variabel yang berbeda.
5. **Hindari menimpa kata kunci & fungsi bawaan (*Built-in Shadowing*):**
   - Kata kunci (*keywords*) seperti `if`, `else`, `for`, `while`, `def`, `return`, `True`, `False` akan langsung memicu `SyntaxError` jika dijadikan nama variabel.
   - **Jebakan fatal:** Menulis `print = "halo"` atau `input = 5` **TIDAK langsung error**, tetapi merusak fungsi `print()`/`input()` sehingga baris berikutnya yang memanggil `print(...)` akan error: `TypeError: 'str' object is not callable`! *(Cara mengatasinya: hapus/ganti nama variabel tersebut lalu jalankan ulang program).*

---

### 2.4 Tipe Data Inti & *Typecasting*
Tiga tipe data dasar hari ini (dapat dicek kapan saja dengan `print(type(variabel))`):

| Tipe | Nama | Contoh Nilai | Catatan Penting & Jebakan |
| :--- | :--- | :--- | :--- |
| `str` | String (Teks) | `"Halo"`, `'123'` | Apa pun di dalam tanda kutip `'...'` atau `"..."` adalah teks, termasuk `"123"`. |
| `int` | Integer (Bilangan bulat) | `14`, `-5`, `0` | Tidak punya batas panjang digit di Python. |
| `float` | Floating-point (Desimal) | `162.5`, `3.0` | **Wajib pakai titik (`.`), bukan koma (`,`)!** Jika siswa menulis `tinggi = 162,5`, Python menganggapnya *tuple* `(162, 5)` yang akan error saat dihitung! |

**Fungsi Konversi (*Typecasting*):**
- `int(x)`: Mengubah teks angka bulat atau float ke `int`.
  - `int("10")` → `10`
  - `int(3.9)` → `3` *(membuang desimal, BUKAN membulatkan ke atas!)*
  - `int("3.5")` atau `int("abc")` → **`ValueError: invalid literal for int()`**!
- `float(x)`: Mengubah teks desimal/bulat ke `float`. `float("3.5")` → `3.5`.
- `str(x)`: Mengubah angka ke teks agar bisa digabung dengan `+` atau di-slicing. `str(2026)` → `"2026"`.

---

### 2.5 `input()` — Interaksi Pengguna
**Sintaks:**
```python
jawaban = input("Tulis pertanyaan di sini: ")
```
**Aturan Mutlak:**
- `input()` **selalu mengembalikan tipe data `str`**, bahkan jika pengguna mengetik angka `14`.
- Untuk menerima input angka bulat langsung, bungkus dengan `int()`:
  ```python
  tahun = int(input("Tahun lahir? "))
  ```
- **Kasus Tepi:** Jika pengguna mengetik `"dua ribu sepuluh"` atau langsung menekan `Enter` (string kosong `""`) saat program menjalankan `int(input(...))`, program akan berhenti dengan `ValueError`. (Validasi aman untuk ini akan dipelajari di Pertemuan 3–4).

---

### 2.6 Operator Aritmatika Lengkap
Digunakan pada Slide 6 dan Tantangan Level 2 & 3:

| Operator | Nama | Contoh | Hasil | Penjelasan Teknis |
| :---: | :--- | :--- | :---: | :--- |
| `+` | Penjumlahan | `5 + 2` | `7` | Jika salah satu `float`, hasil jadi `float`. Pada `str + str`, menjadi penggabungan (*concatenation*). |
| `-` | Pengurangan | `5 - 2` | `3` | Tidak berlaku untuk `str`. |
| `*` | Perkalian | `5 * 2` | `10` | Pada `str * int`, mengulang string. |
| `/` | Pembagian | `6 / 2` | `3.0` | **Di Python 3, `/` SELALU menghasilkan `float`**, meskipun habis dibagi! |
| `//` | Pembagian Bulat (*Floor Division*) | `7 // 2` | `3` | Membulatkan ke bawah ke bilangan bulat terdekat (`-7 // 2` → `-4`). |
| `%` | Modulo (Sisa Bagi) | `7 % 2` | `1` | Sangat berguna untuk mengecek genap/ganjil (`x % 2 == 0`) atau membatasi angka agar berputar di rentang `0..99` (`(angka * 7) % 100`). |
| `**` | Perpangkatan | `3 ** 2` | `9` | `3` pangkat `2`. Akar kuadrat bisa ditulis `9 ** 0.5` (`3.0`). |

**Urutan Eksekusi (PEMDAS):** Tanda kurung `()` → Pangkat `**` → Kali/Bagi/Modulo (`*`, `/`, `//`, `%`) dari kiri ke kanan → Tambah/Kurang (`+`, `-`) dari kiri ke kanan.  
Contoh di Tantangan Level 2: `(angka * 7) % 100` — kurung memastikan perkalian dilakukan dulu sebelum sisa bagi `100`.

---

### 2.7 String Indexing, Slicing, Methods, `len()`, & f-String
1. **Indexing (`teks[i]`):**
   Untuk `teks = "PYTHON"` (panjang 6):
   - Indeks positif dari kiri: `P(0) Y(1) T(2) H(3) O(4) N(5)`
   - Indeks negatif dari kanan: `P(-6) Y(-5) T(-4) H(-3) O(-2) N(-1)`
   - Mengakses indeks di luar batas (misal `teks[10]`) memicu `IndexError: string index out of range`.

2. **Slicing (`teks[start:stop:step]`):**
   - Aturan utama: `start` **ikut**, `stop` **TIDAK ikut** (*half-open interval*).
   - `teks[0:3]` → mengambil indeks `0, 1, 2` → `"PYT"`.
   - `teks[:3]` → sama dengan `[0:3]` (awal otomatis `0`).
   - `teks[2:]` → dari indeks `2` sampai habis → `"THON"`.
   - `teks[-3:]` *(dipakai pada Bonus Eksplorasi Level 3!)* → mengambil **3 karakter terakhir** (`"HON"`).
   - **Keunggulan Slicing dibanding Indexing:** Slicing **TIDAK error** jika panjang string lebih pendek dari batas! Misal `"Al"[-3:]` tetap aman menghasilkan `"Al"`, dan `"Al"[0:3]` menghasilkan `"Al"`.
   - **`teks[::-1]` (Membalik String):** `start` kosong, `stop` kosong, `step = -1` artinya melangkah mundur 1 per 1 dari karakter paling belakang sampai paling depan → `"NOHTYP"`.

3. **String Immutability & Methods:**
   - String bersifat *immutable* (tidak bisa diubah di tempat). Menulis `teks[0] = "J"` akan error (`TypeError`).
   - Method seperti `.upper()`, `.lower()`, dan `.replace()` **tidak mengubah variabel asli**, melainkan mengembalikan **string baru**.
     ```python
     nama = "raka"
     nama.upper()    # Ini tidak tersimpan ke variabel nama!
     print(nama)     # Tetap "raka"
     nama = nama.upper()  # Harus disimpan ulang jika ingin permanen
     ```
   - `.replace(lama, baru)`: Mengganti **semua** kemunculan substring `lama` dengan `baru` (case-sensitive: `"Malas"` tidak terganti oleh `.replace("malas", "rajin")` kecuali teks di-`.lower()` dulu!). Bisa dirangkai (*chaining*): `kalimat.replace("a", "i").replace("u", "e")`.
   - `len(teks)`: Fungsi bawaan (bukan method!) untuk menghitung total karakter termasuk **spasi dan tanda baca**. `len("Hai ")` bernilai `4`.

4. **f-String (`f"..."`):**
   - Ditempatkan huruf `f` (atau `F`) tepat sebelum tanda kutip pembuka.
   - Ekspresi Python apa pun boleh diletakkan di dalam `{...}`, misalnya `f"Halo {nama.upper()}, tahun 2035 umurmu {2035 - tahun}"`.

---

## 3. Persiapan Guru Sebelum Kelas
1. Buka `https://editor.raspberrypi.org/en/projects/blank-python-starter` di layar proyektor dan perbesar ukuran zoom browser (`Ctrl` + `+`) hingga kode jelas terlihat dari meja paling belakang.
2. Cetak [03-Worksheet-Siswa.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-01/03-Worksheet-Siswa.md) dan siapkan [04-Tantangan-Coding.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-01/04-Tantangan-Coding.md) (cetak atau bagikan sebagai file/tampilkan di proyektor).
3. Siapkan spidol papan tulis dan botol minum tertutup / spidol bertutup untuk icebreaker.

---

## 4. Alur Mengajar Lengkap & Panduan Slide-by-Slide (90 Menit)

### Segmen A: Pembukaan & Icebreaker "Robot Super Harfiah" (00–12' | 12 Menit) — *Slide 1–2*
- **Slide 1 (Hook 3 Menit):** Sampaikan target 5 hari: membuat karya Python individu (Game/Quiz/Tools) + Video Demo 1–2 menit sebagai pijakan awal menuju *Coolest Projects Indonesia 2026*. Lempar pertanyaan pemantik: *"Aplikasi atau game apa yang paling sering kalian pakai? Tahukah kalian Python dipakai di YouTube, Instagram, sampai AI?"*
- **Slide 2 (Game Fisik 9 Menit):**
  1. Guru memegang spidol tertutup di depan papan tulis: *"Saya Robot Python v0.1. Saya tidak bisa menebak. Perintahkan saya menulis kata 'HAI' di papan tulis."*
  2. Eksekusi perintah siswa secara harfiah: jika siswa bilang *"Tulis HAI"*, tempelkan tutup spidol ke papan lalu katakan *"Error: tinta tidak keluar!"*; jika bilang *"Buka tutupnya"*, tarik tutupnya dengan satu tangan tapi tidak dilepas, dsb.
  3. **Poin Pembelajaran:** Komputer butuh instruksi yang **urut, detail, dan sesuai aturan bahasa (sintaks)**.

---

### Segmen B: Live Interactive Coding 1 — Print, Variabel & Typecasting (12–35' | 23 Menit) — *Slide 3–6*
> **Aturan Kelas 2 Arah:** Setiap kali selesai mengetik 2–3 baris kode, **BERHENTI**, minta siswa menebak output sebelum menekan tombol **Run**.

1. **Slide 3 — `print()` & Repetisi (5 Menit):**
   - Ketik kode di proyektor:
     ```python
     print("Halo Kelas 3 SMP!")
     print("=" * 25)
     print("Hari 1: Python Identity")
     ```
   - Lakukan kuis tebak pilihan A/B/C dari Slide 3. Setelah di-Run, tanya siswa: *"Bagaimana kalau `"=" * 25` diganti `"=" + 25`?"* — tunjukkan bahwa itu memicu `TypeError`.

2. **Slide 4 — Variabel & 3 Tipe Data (8 Menit):**
   - Gambar 3 kotak berlabel di papan tulis (`nama`, `umur`, `tinggi`).
   - Ketik di editor dan minta siswa mengetik bersama di laptop masing-masing:
     ```python
     nama = "Raka"
     umur = 14
     tinggi = 162.5
     print("Nama:", nama, "| Umur:", umur, "| Tinggi:", tinggi)
     ```
   - Tekankan 3 aturan penamaan variabel dan jebakan titik vs koma (`162.5` vs `162,5`).

3. **Slide 5–6 — `input()`, Jebakan `str` vs `int`, & Aritmatika (10 Menit):**
   - **Sengaja buat error dulu:**
     ```python
     tahun = input("Tahun lahir? ")
     umur = 2026 - tahun
     print("Umurmu:", umur)
     ```
   - Saat `TypeError` muncul, ajak siswa membaca pesan error: `unsupported operand type(s) for -: 'int' and 'str'`.
   - Jelaskan solusi `int(input(...))` dan praktikkan tabel operator Slide 6 (`+`, `-`, `*`, `/`, `//`, `%`, `**`).
   - **Pertanyaan Cek Pemahaman:** *"Apa beda hasil `7 / 2`, `7 // 2`, dan `7 % 2`?"* (Pastikan mereka menjawab `3.5`, `3`, dan `1`).

---

### Segmen C: Live Interactive Coding 2 — String Magic Lab (35–50' | 15 Menit) — *Slide 7*
1. Tulis kata `PYTHON` beserta nomor indeks `0 1 2 3 4 5` dan `-6 -5 -4 -3 -2 -1` di papan tulis.
2. Demo langsung:
   ```python
   nama = input("Siapa namamu? ")
   print(f"Halo {nama.upper()}!")
   print("Huruf pertama:", nama[0])
   print("3 huruf awal :", nama[0:3])
   print("Huruf terakhir:", nama[-1])
   print("Nama dibalik :", nama[::-1])

   kalimat = "Aku malas belajar coding karena susah"
   baru = kalimat.replace("malas", "semangat").replace("susah", "seru")
   print(baru)
   print("Panjang kalimat:", len(baru), "karakter")
   ```
3. **Interaksi 2 Arah:** Tunjuk 2 siswa untuk menebak hasil `nama[0:3]` dan `nama[::-1]` dari nama mereka sendiri di papan tulis sebelum dijalankan.

---

### Segmen D: Aktivitas Worksheet (50–60' | 10 Menit)
- Arahkan siswa mengerjakan [03-Worksheet-Siswa.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-01/03-Worksheet-Siswa.md) **Bagian A** (tanpa menyentuh laptop!) dan **Bagian B** (wawancara teman sebangku untuk merancang Chatbot).
- Setelah 7 menit, bahas cepat seluruh soal Bagian A (lihat Bagian 5 modul ini untuk pembahasan rinci).

---

### Segmen E: Tantangan Coding & Tukar Uji Coba (60–80' | 20 Menit) — *Slide 8*
- Arahkan siswa mengerjakan [04-Tantangan-Coding.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-01/04-Tantangan-Coding.md):
  - Menit 60–74: Siswa menyelesaikan Level 1 dan Level 2 (bagi yang cepat lanjut Level 3 + Bonus Eksplorasi). Guru berkeliling membantu dengan pendekatan *debugging bersama* (bukan langsung mengetikkan kode).
  - Menit 74–80: **Pair Testing!** Siswa bertukar laptop/kursi dengan teman sebangku, menjalankan program milik teman, dan mengisi **Worksheet Bagian C**.

---

### Segmen F: Mini Showcase, Refleksi & Misi Rumah (80–90' | 10 Menit)
1. **Mini Showcase (5 Menit):** Minta 2–3 siswa membacakan julukan/output lucu yang muncul saat mencoba chatbot temannya.
2. **Refleksi (3 Menit):** Tanya acak ke 3 siswa: *"Jebakan Python mana yang paling bikin kamu kaget hari ini?"*
3. **Misi Rumah Opsional (2 Menit):** Siswa yang ingin latihan tambahan bisa mencoba topik *Print, Variables, String, User Input* di Scrimba (`https://scrimba.com/learn-python-c03`, batas 3 exercise/hari) atau Codedex (`https://www.codedex.io/python`).

---

## 5. Pembahasan Lengkap Worksheet (`03-Worksheet-Siswa.md`)

### Pembahasan Bagian A (Tebak Output)
1. `angka_a = "5"`, `angka_b = "3"`, `print(angka_a + angka_b)`
   - **Jawaban:** `53`
   - **Penjelasan untuk Siswa:** Karena ada tanda kutip, `"5"` dan `"3"` bertipe `str` (teks), bukan `int`. Operator `+` pada string berarti **menempelkan teks**, bukan menjumlahkan secara matematika.
2. `kode = "SMP3Keren"`, `print(kode[0:4])`, `print(kode[-1])`
   - **Jawaban Baris 1:** `SMP3` (indeks `0`='S', `1`='M', `2`='P', `3`='3'; indeks `4`='K' tidak ikut).
   - **Jawaban Baris 2:** `n` (indeks `-1` selalu mengambil karakter paling akhir).
3. `harga = int("10")`, `print(harga * 2)`
   - **Jawaban:** `20`
   - **Penjelasan:** `int("10")` mengubah teks menjadi angka bulat `10`, sehingga `10 * 2` menjadi `20` (berbeda dengan `"10" * 2` yang hasilnya `"1010"`!).
4. `pesan = "Saya lapar"`, `hasil = pesan.replace("lapar", "semangat").upper()`, `print(hasil)`
   - **Jawaban:** `SAYA SEMANGAT`
   - **Penjelasan:** Langkah pertama `.replace("lapar", "semangat")` menghasilkan `"Saya semangat"`. Langkah kedua `.upper()` mengubah seluruh huruf menjadi kapital.

### Panduan Pemeriksaan Bagian B & C
- Pastikan di **Bagian B**, siswa memiliki minimal 1 pertanyaan angka (`int`) agar melatih *typecasting* di Level 2.
- Di **Bagian C**, dorong siswa menulis komentar spesifik tentang program temannya (bukan sekadar "bagus").

---

## 6. Solusi Referensi & Coaching Semua Tantangan (`04-Tantangan-Coding.md`)

### Solusi Level 1 — Warm-Up: Kartu Identitas Digital
```python
# Meminta data identitas dari pengguna
nama = input("Siapa namamu? ")
sekolah = input("Asal sekolahmu? ")
umur = int(input("Umurmu berapa? "))

# Menampilkan kartu identitas dengan f-string
print()
print("=" * 30)
print("KARTU IDENTITAS CODER")
print(f"Nama    : {nama.upper()}")
print(f"Sekolah : {sekolah}")
print(f"Umur    : {umur} tahun")
print("=" * 30)
```
- **Catatan Guru:** Jika siswa lupa `int()` pada `umur`, program sebenarnya masih bisa berjalan saat hanya dicetak dengan f-string, **tetapi** ingatkan mereka untuk membiasakan `int()` untuk data angka agar siap dihitung.

### Solusi Level 2 — Core Challenge: Bot Pembuat Julukan & Agen Rahasia
```python
print("=== BOT AGEN RAHASIA ===")
nama = input("Nama panggilan: ")
makanan = input("Makanan favorit: ")
angka = int(input("Angka hoki (1-99): "))

# Pengolahan string magic dan aritmatika
kode_nama = nama[0:3].upper()
sandi_terbalik = nama[::-1].lower()
level_energi = (angka * 7) % 100

print("-" * 35)
print(f"Halo {nama}!")
print(f"Kode Agenmu     : {kode_nama}-{makanan.upper()}")
print(f"Password Rahasia: {sandi_terbalik}{angka}")
print(f"Level Energi    : {level_energi}%")
```
- **Jika siswa ingin Level Energi tidak pernah `0%`:** bisa pakai `((angka * 7) % 100) + 1`.

### Solusi Level 3 — Boss Challenge: Sensor Kata & Kalkulator Umur Masa Depan
```python
print("=== DETEKTOR KALIMAT & MESIN WAKTU ===")
kalimat = input("Tulis 1 kalimat bebas: ")
tahun_lahir = int(input("Tahun lahirmu: "))

# Mengganti kata negatif menjadi positif (dirangkai .replace)
kalimat_positif = kalimat.replace("malas", "rajin").replace("susah", "gampang")

# Menghitung umur di masa depan
umur_2035 = 2035 - tahun_lahir
umur_2045 = 2045 - tahun_lahir

# Bonus eksplorasi: 3 huruf terakhir dari kalimat/kata
tiga_akhir = kalimat[-3:]

print("-" * 40)
print(f"Versi Positif  : {kalimat_positif}")
print(f"Jumlah Huruf   : {len(kalimat)} karakter")
print(f"3 Karakter Akhir: {tiga_akhir}")
print(f"Umur di 2035   : {umur_2035} tahun")
print(f"Umur di 2045   : {umur_2045} tahun")
```
- **Jawaban Bonus Eksplorasi (`nama[-3:]`):** Indeks `-3` menunjuk ke huruf ke-3 dari belakang, lalu tanda titik dua tanpa angka akhir (`:`) artinya ambil terus sampai paling belakang. Jika panjang nama hanya 2 huruf (misal `"Al"`), `nama[-3:]` tetap aman menghasilkan `"Al"` tanpa error!

---

## 7. Troubleshooting & FAQ Teknis Hari 1

| Masalah / Error di Layar Siswa | Penyebab Umum | Solusi Cepat Guru |
| :--- | :--- | :--- |
| `SyntaxError: unterminated string literal` / `EOL while scanning string` | Lupa menutup tanda kutip `"` atau mencampur pembuka `"` dengan penutup `'`. | Arahkan siswa ke ujung kanan baris yang ditunjuk panah `^` dan samakan tanda kutipnya. |
| `SyntaxError: invalid syntax` pada `f"..."` | Editor berjalan di mode **Python 2** (sering terjadi jika pakai Trinket gratis mode lama). | Pindah ke Raspberry Pi Code Editor atau pilih mode Python 3; alternatifnya gunakan `.format()`. |
| `TypeError: unsupported operand type(s) for -: 'int' and 'str'` | Mengurangi/mengalikan hasil `input()` secara langsung tanpa `int()`. | Bungkus input dengan `int(input(...))`. |
| `ValueError: invalid literal for int() with base 10: '...'` | Siswa mengetik huruf/kata (atau koma desimal) saat program meminta `int(input())`. | Minta siswa memasukkan angka bulat saja saat tes (validasi input aman akan dibahas di Pertemuan 4). |
| `TypeError: 'str' object is not callable` saat memanggil `print(...)` | Siswa sempat menulis variabel bernama `print = "..."` di baris atas. | Ganti nama variabelnya (misal jadi `teks_cetak = "..."`), lalu jalankan ulang. |
