# Slide Presentasi — Pertemuan 3
## The Game Brain (`Conditionals` & `Loops`)

---

## Slide 1: Icebreaker — Gerbang Logika Kelas!
# Hari Ini Program Kita Belajar "Berpikir" & "Mengulang"

Sebuah game tidak seru kalau jalannya lurus terus!
Hari ini kita kasih program kita **OTAK**:
1. **Mengambil Keputusan:** `if`, `elif`, `else`
2. **Mengulang Aksi:** `for` loop & `while` loop

> **Speaker Notes (Guru):**
> Jalankan permainan berdiri/duduk selama 10–12 menit di awal. Pastikan siswa merasakan langsung beda antara `and` vs `or`, serta `for` vs `while`.

---

## Slide 2: Boolean & Operator Perbandingan
# Jawaban Komputer Cuma 2: `True` atau `False`

| Simbol | Arti | Contoh | Hasil |
| :--- | :--- | :--- | :--- |
| `==` | Sama dengan | `5 == 5` | `True` |
| `!=` | Tidak sama dengan | `5 != 3` | `True` |
| `>` / `<` | Lebih besar / kecil | `10 < 4` | `False` |
| `>=` / `<=` | Lebih besar/kecil sama dengan | `7 >= 7` | `True` |

**Hati-hati:**  
`=` itu **mengisi variabel** (`nyawa = 3`)  
`==` itu **membandingkan** (`nyawa == 0`)

> **Speaker Notes (Guru):**
> Tanyakan: *"Kalau `("apel" == "Apel")` hasilnya True atau False?"* (False! Huruf besar & kecil berbeda, itu sebabnya kita pakai `.lower()` pada input user).

---

## Slide 3: Pengambilan Keputusan — `if / elif / else`
# Memilih Jalur Berdasarkan Kondisi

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

**Tantangan Logika:** Apa jadinya kalau `if skor >= 50:` ditaruh paling atas, lalu kita masukkan angka `95`?

> **Speaker Notes (Guru):**
> Jelaskan aturan emas `if/elif/else`: Python memeriksa dari atas ke bawah, dan langsung berhenti begitu menemukan 1 kondisi yang `True`.

---

## Slide 4: Menggabungkan Syarat — `and`, `or`, `not`
# Kondisi Ganda dalam Game

- **`and`** → **KEDUANYA** harus benar (`kunci == True and nyawa > 0`)
- **`or`** → **SALAH SATU** benar saja sudah cukup (`peran == "Admin" or peran == "Guru"`)
- **`not`** → Membalikkan `True` jadi `False`, dan sebaliknya

> **Speaker Notes (Guru):**
> Kaitkan lagi dengan icebreaker tadi: mana yang lebih gampang terpenuhi, syarat pakai `and` atau pakai `or`?

---

## Slide 5: `for` Loop — Mengulang dengan Jumlah Jelas
# Cocok untuk List & Hitungan Pasti

```python
# 1. Mengulang sesuai jumlah angka
for i in range(1, 6):
    print("Level", i)

# 2. Mengambil isi List satu per satu!
inventori = ["Pedang", "Tameng", "Ramuan"]
for barang in inventori:
    print("Kamu punya:", barang)
```

> **Speaker Notes (Guru):**
> Tunjukkan bahwa `for item in list:` jauh lebih rapi daripada memanggil `list[0]`, `list[1]`, `list[2]` satu per satu.

---

## Slide 6: `while` Loop — Ulangi Selama Kondisi Benar
# Cocok untuk Sistem Nyawa & Menu Game

```python
nyawa = 3

while nyawa > 0:
    tebak = input("Password rahasia: ").lower()
    if tebak == "python":
        print("Akses diterima!")
        break   # Keluar paksa dari loop!
    nyawa = nyawa - 1
    print("Salah! Sisa nyawa:", nyawa)
```

**AWAS INFINITE LOOP!** Pastikan variabel kondisi (`nyawa`) berubah atau ada `break`!

> **Speaker Notes (Guru):**
> Jelaskan fungsi `break` sebagai "pintu darurat" untuk langsung keluar dari perulangan saat pemain sudah berhasil menebak dengan benar.

---

## Slide 7: Misi Hari 3 & Bocoran Hari 4!
# Saatnya Bikin Quiz Battle / Game Tebak Angka!

1. Kerjakan **Worksheet Hari 3** (10 menit).
2. Pilih & selesaikan **Tantangan Coding Hari 3** di editor.
3. **Preview Besok (Hari 4):** Kamu akan merancang **Proyek Individu Bebas** (*Game, Quiz Edukasi, atau Tools Harian*). Mulai pikirkan idemu malam ini!

> **Speaker Notes (Guru):**
> Pastikan siswa menyimpan/memahami pola `while` + `if/elif/else` + `list` hari ini karena ketiga konsep ini adalah inti dari hampir semua Final Project besok.
