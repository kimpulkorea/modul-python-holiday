# Pertemuan 2 — Modul Guru Lengkap: Data Squad (`List`, `Split/Join`) & Mesin Fungsi (`def`)

- **Durasi:** 90 Menit (Tatap Muka / Offline)
- **Target Siswa:** Kelas 3 SMP
- **Platform Utama:** Raspberry Pi Code Editor / Trinket Python 3
- **Cakupan Materi PDF (Disesuaikan 90 Menit):** *List (Basics, continued, Exercise), Split and Join, Comments, Function, Return Statement*, plus pengenalan ringan *Sets* & *Tuples*. *(Comparisons & Booleans ditempatkan di Pertemuan 3).*

---

## 1. Tujuan Pembelajaran
Di akhir sesi 90 menit, siswa mampu:
1. Menyimpan, mengakses (indeks positif & negatif), menambah (`.append()`), dan menghapus (`.remove()`) data dalam `list`.
2. Mengubah string menjadi list dengan `.split()` dan menggabungkan list menjadi string dengan `.join()`.
3. Mengenal perbedaan praktis antara `list`, `set` (anti-duplikat), dan `tuple` (terkunci).
4. Menulis komentar (`#`) untuk mendokumentasikan alur dan tujuan kode.
5. Membuat fungsi modular menggunakan `def`, menerima parameter, mengembalikan nilai dengan `return`, serta membedakan fungsi `return` vs `print()`.
6. Menggunakan `import random` dan `random.choice()` untuk proyek mini acak.

---

## 2. Dokumentasi Teknis Guru (Referensi Lengkap Materi Hari 2)

### 2.1 `List` — Struktur Koleksi Berurutan & Dapat Diubah (*Mutable*)
**Sintaks:**
```python
squad = ["Raka", "Sinta", "Bima"]
kosong = []
campur = ["Raka", 14, True]  # Python mengizinkan tipe data campuran dalam 1 list
```
**Operasi & Method Penting:**
1. **Akses & Ubah Elemen:**
   - Indeks dimulai dari `0` (`squad[0]` → `"Raka"`), indeks negatif dari `-1` (`squad[-1]` → `"Bima"`).
   - *Mutable*: `squad[1] = "Bagas"` langsung mengganti isi indeks 1.
   - Slicing juga berlaku di list: `squad[0:2]` → `["Raka", "Sinta"]`.
   - Mengakses indeks yang tidak ada memicu `IndexError: list index out of range`.
2. **Menambah Elemen:**
   - `squad.append("Dina")`: Menambah 1 item ke **posisi paling belakang**. (Mengubah list secara *in-place* dan mengembalikan `None`! **Jebakan klasik:** jangan menulis `squad = squad.append("Dina")` karena `squad` akan berubah menjadi `None`!).
   - `squad.insert(0, "Ketua")`: Menyisipkan item pada indeks tertentu (opsional jika ditanya siswa).
3. **Menghapus Elemen:**
   - `squad.remove("Sinta")`: Menghapus **kemunculan pertama** yang nilainya sama persis (case-sensitive).
   - **Jebakan:** Jika item tidak ada di list, muncul `ValueError: list.remove(x): x not in list`. Selain itu, semua elemen setelahnya **otomatis bergeser ke kiri** (indeks berubah!).
   - Alternatif hapus berdasarkan indeks: `squad.pop(1)` (menghapus dan mengembalikan item di indeks 1; tanpa argumen menghapus item terakhir).
4. **Menghitung Panjang:** `len(squad)` mengembalikan jumlah item (`int`).

---

### 2.2 `.split()` dan `.join()` — Jembatan String ↔ List
1. **`teks.split(pemisah)` (String → List):**
   - `"Nasi Goreng,Bakso,Mie Ayam".split(",")` → `['Nasi Goreng', 'Bakso', 'Mie Ayam']`.
   - **Perbedaan penting `.split()` tanpa argumen vs `.split(" ")`:**
     - `"Halo   Dunia".split()` (kosong) otomatis membuang spasi ganda/kosong → `['Halo', 'Dunia']`.
     - `"Halo   Dunia".split(" ")` memecah setiap 1 spasi sehingga menghasilkan string kosong di tengah → `['Halo', '', '', 'Dunia']`.
   - **Jebakan Input User (Koma + Spasi):** Jika siswa mengetik `"Raka, Sinta, Bima"` lalu di-`.split(",")`, elemen kedua berisi `" Sinta"` (ada spasi di depan!).
     - **Solusi:** Gunakan `.strip()` saat mencetak (`ketua.strip()`) atau jelaskan ke siswa untuk mengetik tanpa spasi setelah koma (`Raka,Sinta,Bima`) saat menguji.
2. **`pemisah.join(daftar)` (List → String):**
   - Sintaks terbalik dari dugaan pemula: **string pemisahnya ditaruh di depan**, list-nya di dalam kurung!
   - `" | ".join(["A", "B", "C"])` → `"A | B | C"`.
   - **Syarat Mutlak:** Semua isi list **wajib bertipe `str`**! Jika ada angka seperti `" | ".join([1, 2, 3])`, akan muncul `TypeError: sequence item 0: expected str instance, int found`.

---

### 2.3 `Set` dan `Tuple` (Pengenalan Ringan & Referensi Guru)
Meskipun porsi di kelas dibuat ringan agar fokus ke `list` dan `def`, guru perlu menguasai detailnya jika siswa bereksperimen:

1. **`set` (Himpunan Unik & Tidak Berurutan):**
   - Ditulis dengan kurung kurawal `{"a", "b"}` atau dikonversi dari list dengan `set(daftar)`.
   - **Sifat 1 (Unik):** Duplikat otomatis dihapus. `set([1, 2, 2, 3])` → `{1, 2, 3}`.
   - **Sifat 2 (Unordered):** Tidak punya indeks! Mencoba `unik[0]` memicu `TypeError: 'set' object is not subscriptable`. Jika perlu diindeks setelah dibersihkan, ubah kembali dengan `list(set(daftar))`.
   - **Jebakan:** Set kosong dibuat dengan `set()`, **BUKAN `{}`** (karena `{}` di Python adalah dictionary kosong!).
   - Operasi himpunan (jika ditanya siswa): `a | b` (union/gabungan), `a & b` (intersection/irisan).
2. **`tuple` (Koleksi Terkunci / *Immutable*):**
   - Ditulis dengan kurung biasa `("x", "y")`.
   - Bisa diindeks (`koordinat[0]`), tetapi **tidak bisa diubah**, `.append()`, atau `.remove()` (`TypeError: 'tuple' object does not support item assignment`).
   - Cocok untuk data konstan seperti koordinat `(10, 20)` atau daftar hari.
   - **Jebakan 1 elemen:** `(5)` adalah integer `5`; tuple 1 elemen wajib pakai koma di belakang: `(5,)`.

---

### 2.4 `# Comments` (Komentar Kode)
- Semua teks setelah tanda `#` pada satu baris diabaikan oleh interpreter Python (kecuali jika `#` berada di dalam string `"#halo"`).
- **Best Practice yang diajarkan ke siswa:**
  - Komentar ditulis untuk menjelaskan **mengapa/tujuan** sebuah blok kode, bukan mengulang sintaks secara harfiah (Contoh bagus: `# Hitung diskon khusus member`; contoh kurang bagus: `# Kalikan harga dengan 0.2`).

---

### 2.5 `Function` (`def`), Parameter, `return`, & Scope
**Anatomi Lengkap:**
```python
def hitung_diskon(harga, diskon_persen):   # Parameter: harga, diskon_persen
    potongan = harga * (diskon_persen / 100)
    hasil = harga - potongan
    return hasil                           # Nilai balik (Output mesin)

bayar = hitung_diskon(100000, 20)          # Argumen: 100000, 20
```
**Konsep Penting untuk Guru:**
1. **Definisi vs Pemanggilan (*Define vs Call*):**
   - Menulis `def sapa(): ...` **belum menjalankan isi fungsi**. Fungsi baru berjalan saat dipanggil dengan tanda kurung: `sapa()`.
   - Jika siswa memanggil `sapa` tanpa `()`, tidak error tetapi fungsi tidak jalan (hanya merujuk ke objek fungsi `<function sapa>`).
2. **Parameter vs Argumen:**
   - **Parameter** adalah nama variabel di dalam `def hitung(a, b):`.
   - **Argumen** adalah nilai nyata yang dikirim saat memanggil `hitung(10, 20)`. Jumlah argumen harus cocok dengan jumlah parameter, jika tidak muncul `TypeError: missing/takes X positional arguments`.
3. **`return` vs `print()`:**
   - `print()` hanya mengirim teks ke layar/konsol; hasil pemanggilan fungsi tetap `None`.
   - `return` mengirimkan nilai kembali ke baris pemanggil agar bisa disimpan ke variabel atau diolah lebih lanjut (`bayar * 2`), **sekaligus langsung menghentikan eksekusi fungsi** (baris kode di bawah `return` dalam fungsi yang sama tidak akan dijalankan).
   - **Multiple Return (dipakai di Tantangan Level 3!):** Python bisa mengembalikan lebih dari satu nilai sekaligus: `return jumlah, hasil_set` (secara internal dikemas sebagai tuple) dan bisa langsung ditangkap oleh 2 variabel: `jml, daftar_unik = bersihkan_daftar(teks)`.
4. **Scope (Variabel Lokal vs Global):**
   - Variabel yang dibuat di dalam `def` (misal `potongan`) bersifat **lokal**: hanya hidup selama fungsi berjalan dan tidak dikenal di luar fungsi (`NameError` jika dipanggil di luar). Solusinya: kirim keluar lewat `return`!

---

### 2.6 Modul `random` (`random.choice()`)
- Di Level 2 kita mengenalkan `import random` (taruh di baris paling atas file).
- `random.choice(daftar)` memilih 1 elemen secara acak dari `list` atau `tuple` (atau 1 karakter acak dari `str`).
- **Catatan:** `random.choice()` **tidak bisa** langsung dipakai pada `set`! Harus `random.choice(list(my_set))` jika datanya berupa `set`. Jika list kosong `[]`, muncul `IndexError: Cannot choose from an empty sequence`.

---

## 3. Persiapan Guru Sebelum Kelas
1. Tempel 4–5 *sticky notes* bertuliskan nama makanan/game di papan tulis dan beri label indeks `0, 1, 2, 3, ...` di bawahnya.
2. Cetak [03-Worksheet-Siswa.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-02/03-Worksheet-Siswa.md) dan siapkan [04-Tantangan-Coding.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-02/04-Tantangan-Coding.md).

---

## 4. Alur Mengajar Lengkap & Panduan Slide-by-Slide (90 Menit)

### Segmen A: Pembukaan & Icebreaker "Loker Indeks 0 & Mesin Jus" (00–12' | 12 Menit) — *Slide 1*
1. **Review Kilat Hari 1 (2 Menit):** Tanya lisan: *"Bagaimana cara membalik string?"* (`[::-1]`), *"Apa tipe data hasil `input()`?"* (`str`).
2. **Simulasi Fisik `List` (5 Menit):**
   - Gunakan *sticky notes* di papan tulis. Minta 1 siswa mengambil indeks `2`, menempelkan 1 sticky note di paling belakang (`.append()`), dan mencabut item tertentu (`.remove()`).
   - Tunjukkan pergeseran nomor indeks setelah item dicabut!
3. **Analogi Mesin Jus untuk `def` (5 Menit):**
   - Gambar blender di papan: Input bahan (`parameter`) → Proses blender (`body def`) → Jus keluar ke gelas (`return`). Tegaskan bedanya menuangkan ke gelas (`return`, bisa diminum/diolah lagi) vs cuma memotret jusnya (`print`, cuma dilihat di layar).

---

### Segmen B: Live Interactive Coding 1 — List, Split/Join & Bonus Set/Tuple (12–28' | 16 Menit) — *Slide 2–4*
1. **Slide 2 — `List` (8 Menit):**
   ```python
   squad = ["Raka", "Sinta", "Bima"]
   print(squad[0])          # Raka
   squad.append("Dina")     # Tambah ke belakang
   squad.remove("Sinta")    # Hapus Sinta
   print("Jumlah:", len(squad))
   print(squad)
   ```
   - **Tebak Output 2 Arah:** *"Siapa sekarang yang ada di `squad[1]`?"* (Jawab: `"Bima"`, karena `"Sinta"` sudah dihapus).
   - Ingatkan jangan menulis `squad = squad.append("Dina")`.
2. **Slide 3 — `.split()` & `.join()` (4 Menit):**
   ```python
   input_user = input("Tulis 3 makanan (pisahkan koma tanpa spasi): ")
   menu = input_user.split(",")
   print("List:", menu)
   print("Gabung:", " | ".join(menu))
   ```
3. **Slide 4 — Bonus Kilat `Set` & `Tuple` (4 Menit):**
   - Jalankan contoh singkat:
     ```python
     angka = [1, 2, 2, 3, 3, 3]
     print("Set unik:", set(angka))
     koordinat = (10, 20)
     print("Tuple:", koordinat[0])
     ```
   - Sampaikan bahwa hari ini fokus utama tetap pada `list` dan `def`; `set` adalah senjata rahasia anti-duplikat.

---

### Segmen C: Live Interactive Coding 2 — `# Comments`, `def` & `return` (28–42' | 14 Menit) — *Slide 5–6*
1. **Slide 5 — `# Comments` (2 Menit):** Tunjukkan contoh penulisan `#` yang baik di atas kode.
2. **Slide 6 — `def` & `return` (12 Menit):**
   - Ketik fungsi dengan `return` lalu bandingkan jika diganti `print`:
     ```python
     # Fungsi menghitung harga setelah diskon
     def hitung_diskon(harga, diskon_persen):
         potongan = harga * (diskon_persen / 100)
         hasil = harga - potongan
         return hasil

     bayar = hitung_diskon(100000, 20)
     print("Total bayar:", bayar)
     print("Jika beli 2:", bayar * 2)
     ```
   - **Demo Eksperimen:** Ubah sementara `return hasil` menjadi `print(hasil)`, lalu tekan Run! Biarkan siswa melihat error `TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'` pada baris `bayar * 2`. Ini cara paling ampuh agar siswa benar-benar paham arti `None` dan pentingnya `return`!

---

### Segmen D: Aktivitas Worksheet (42–52' | 10 Menit)
- Siswa mengerjakan [03-Worksheet-Siswa.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-02/03-Worksheet-Siswa.md) Bagian A & B secara mandiri/diskusi meja sebelum menyentuh laptop.
- Bahas cepat jawaban Bagian A dan periksa 2–3 contoh rancangan fungsi siswa di Bagian B.

---

### Segmen E: Tantangan Coding & Code Review Berpasangan (52–80' | 28 Menit) — *Slide 7*
- Sebelum siswa masuk Level 2, tulis 2 baris ini di papan tulis dan jelaskan fungsinya:
  ```python
  import random
  terpilih = random.choice(daftar_nama)
  ```
- Siswa mengerjakan [04-Tantangan-Coding.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-02/04-Tantangan-Coding.md) (Level 1 → Level 2 Pilihan A/B → Level 3 Boss).
- **Menit 74–80 (Code Review Berpasangan):** Tukar posisi dengan teman sebangku, jalankan kode teman, lalu isi **Worksheet Bagian C** (cek `# komentar` dan `def`).

---

### Segmen F: Mini Showcase & Refleksi (80–90' | 10 Menit)
- 2–3 siswa mendemokan *Squad Picker* atau *Encoder Pesan Rahasia* mereka di depan kelas.
- **Refleksi:** Tanyakan siswa mengisi perbedaan `print()` vs `return` di Worksheet Bagian C, lalu minta 2 siswa membacakannya.
- **Misi Rumah Opsional:** Latihan *List, Split/Join, Function* di Scrimba (`https://scrimba.com/learn-python-c03`) atau lihat proyek *Team Chooser / Secure Message* di Raspberry Pi (`https://projects.raspberrypi.org/en/pathways/python-module-1`).

---

## 5. Pembahasan Lengkap Worksheet (`03-Worksheet-Siswa.md`)

### Pembahasan Bagian A (Tebak Output)
1. `tim = ["Adi", "Budi", "Cici"]`, `tim.append("Dodi")`, `tim.remove("Budi")`, `print(tim[1])`
   - **Jawaban:** `Cici`
   - **Trace Baris demi Baris:**
     - Awal: `["Adi", "Budi", "Cici"]`
     - Setelah `.append("Dodi")`: `["Adi", "Budi", "Cici", "Dodi"]`
     - Setelah `.remove("Budi")`: `["Adi", "Cici", "Dodi"]`
     - Maka indeks `0` = `"Adi"`, indeks `1` = **`"Cici"`**, indeks `2` = `"Dodi"`.
2. `buah = "apel-jeruk-mangga"`, `hasil = buah.split("-")`, `print(hasil)`
   - **Jawaban:** `['apel', 'jeruk', 'mangga']`
   - **Penjelasan:** `.split("-")` membuang tanda `-` dan memotong teks di setiap posisi `-` menjadi elemen `list`.
3. `def tambah(a, b): return a + b`, `total = tambah(3, 4) * 2`, `print(total)`
   - **Jawaban:** `14`
   - **Penjelasan:** `tambah(3, 4)` mengembalikan `7`, lalu `7 * 2` menjadi `14`.

---

## 6. Solusi Referensi & Coaching Semua Tantangan (`04-Tantangan-Coding.md`)

### Solusi Level 1 — Warm-Up: Pengelola Playlist / Makanan Favorit
```python
# Membuat list awal berisi 3 lagu favorit
playlist = ["Laskar Pelangi", "Hati-Hati di Jalan", "Rungkad"]

# Menambahkan 1 item baru dari input pengguna
lagu_baru = input("Masukkan judul lagu baru: ")
playlist.append(lagu_baru)

# Menampilkan detail list
print("Lagu pertama :", playlist[0])
print("Lagu terakhir:", playlist[-1])
print("Total lagu   :", len(playlist))
print("Daftar lagu  :", " -> ".join(playlist))
```

### Solusi Level 2 (Pilihan A) — Random Squad / Tugas Picker
```python
import random

# Fungsi untuk memilih 1 ketua tim secara acak dari list
def pilih_ketua(daftar):
    ketua = random.choice(daftar)
    return ketua.strip()  # .strip() membuang spasi berlebih setelah koma

print("=== RANDOM SQUAD PICKER ===")
# Meminta input nama dipisah koma dan memecahnya jadi list
teks_nama = input("Masukkan nama teman (pisahkan koma): ")
daftar_anggota = teks_nama.split(",")

# Memanggil fungsi dan menampilkan hasil
ketua_terpilih = pilih_ketua(daftar_anggota)
print("Anggota tim  :", " & ".join(daftar_anggota))
print(f"Ketua terpilih: {ketua_terpilih.upper()}!")
```

### Solusi Level 2 (Pilihan B) — Encoder Pesan Rahasia Sederhana
```python
# Fungsi untuk menyandikan pesan dengan membalik setiap kata dan menggabungkan dengan #
def rahasiakan(pesan):
    kata_list = pesan.split(" ")
    kata_balik = pesan[::-1]              # Membalik seluruh huruf pesan
    kata_list_balik = kata_balik.split(" ")
    hasil = "#".join(kata_list_balik)
    return hasil

print("=== ENCODER PESAN RAHASIA ===")
kalimat = input("Tulis pesan rahasia: ")
sandi = rahasiakan(kalimat)
print("Pesan tersandi:", sandi)
```
*(Catatan guru: Siswa juga bisa cukup membalik urutan kata saja dengan `kata_list[::-1]` lalu `"#".join(kata_list[::-1])`—keduanya benar!)*

### Solusi Level 3 — Boss Challenge: Pembersih Daftar Tamu Anti-Kembar
```python
# Fungsi membersihkan duplikat menggunakan set dan mengembalikan jumlah & data unik
def bersihkan_daftar(teks_nama):
    daftar_kotor = teks_nama.split(",")
    tamu_unik = set(daftar_kotor)
    return len(tamu_unik), tamu_unik

print("=== PEMBERSIH DAFTAR TAMU ===")
input_tamu = input("Masukkan daftar tamu (misal Ani,Budi,Ani,Cici,Budi): ")

jumlah, daftar_bersih = bersihkan_daftar(input_tamu)
print(f"Jumlah tamu unik: {jumlah} orang")
print("Daftar bersih   :", ", ".join(daftar_bersih))
```
- **Catatan Guru:** Jika siswa memasukkan `"Ani, Budi, Ani"` (ada spasi setelah koma pada sebagian nama), `"Ani"` dan `" Budi"` dianggap berbeda oleh `set`. Ini kesempatan bagus mengajarkan konsistensi format input!

---

## 7. Troubleshooting & FAQ Teknis Hari 2

| Masalah / Error di Layar Siswa | Penyebab Umum | Solusi Cepat Guru |
| :--- | :--- | :--- |
| `AttributeError: 'NoneType' object has no attribute 'append'` | Menulis `squad = squad.append("Dina")` sebelumnya sehingga `squad` berubah menjadi `None`. | Hapus `squad =`, cukup tulis `squad.append("Dina")`. |
| `TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'` | Fungsi memakai `print()` instead of `return`, lalu nilainya dikalikan di luar fungsi. | Ganti `print(...)` di baris terakhir fungsi menjadi `return ...`. |
| `IndentationError: expected an indented block` | Baris setelah `def nama():` tidak menjorok ke dalam (tidak di-Tab/4 spasi). | Tekan `Tab` pada seluruh baris di dalam badan fungsi. |
| `TypeError: sequence item 0: expected str instance, int found` | Memanggil `", ".join(list_angka)` saat isi list berisi `int`. | Pastikan isi list adalah `str` (atau konversi tiap item jadi string). |
| `NameError: name 'random' is not defined` | Memanggil `random.choice(...)` tanpa menulis `import random` di paling atas. | Tambahkan `import random` di baris ke-1. |
| `ValueError: list.remove(x): x not in list` | Menghapus kata yang salah ketik atau beda huruf besar/kecil dengan isi list. | Cek ejaan persisnya di dalam list. |
