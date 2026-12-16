# Slide Presentasi — Pertemuan 2
## Data Squad (`List`, `Split/Join`) & Mesin Fungsi (`def`)

---

## Slide 1: Icebreaker — Loker & Mesin Jus!
# Masalah Hari Ini: Data Banyak & Kode Panjang

Bayangkan kamu bikin game dengan **50 karakter**...
Masa harus bikin `karakter1`, `karakter2`, ..., `karakter50`?

Hari ini kita pelajari 2 jurus pro:
1. **`List`** → Rak loker untuk menyimpan banyak data sekaligus
2. **`Function (def)`** → "Mesin jus" agar kode tidak perlu ditulis berulang-ulang

> **Speaker Notes (Guru):**
> Lakukan simulasi sticky notes di papan tulis sebelum masuk ke kode. Pastikan semua siswa hafal aturan pertama list: indeks selalu mulai dari **0**.

---

## Slide 2: Mengenal `List` — Rak Loker Bernomor 0
# Menyimpan & Mengubah Banyak Data

```python
squad = ["Raka", "Sinta", "Bima"]
# Indeks:   0        1       2

print(squad[0])        # Raka
squad.append("Dina")   # Tambah ke paling belakang
squad.remove("Sinta")  # Hapus "Sinta"
print(len(squad))      # Hitung jumlah isi list
```

**Tebak Cepat:** Setelah `"Sinta"` dihapus, siapa yang ada di `squad[1]`?

> **Speaker Notes (Guru):**
> Minta 2–3 siswa menjawab cepat. Ini sering menjebak karena siswa mengira indeks tetap tidak bergeser setelah `.remove()`.

---

## Slide 3: `.split()` & `.join()`
# Mengubah Teks ↔ List dengan Sekejap!

```python
# 1. Memecah kalimat menjadi List
input_user = "Nasi Goreng,Bakso,Mie Ayam"
menu = input_user.split(",")
print(menu)   # ['Nasi Goreng', 'Bakso', 'Mie Ayam']

# 2. Menggabungkan List menjadi 1 teks rapi
tampilan = " | ".join(menu)
print(tampilan)  # Nasi Goreng | Bakso | Mie Ayam
```

> **Speaker Notes (Guru):**
> Tunjukkan betapa bergunanya `.split()` ketika meminta pengguna memasukkan banyak nama atau kata dalam satu kali `input()`.

---

## Slide 4: Bonus Kilat — `Set` & `Tuple`
# Saudara Dekat dari `List`

| Tipe Koleksi | Bentuk Kurung | Ciri Khas Utama |
| :--- | :--- | :--- |
| **`list`** | `["a", "b", "a"]` | Bisa diubah, urut, boleh duplikat *(Paling sering dipakai!)* |
| **`set`** | `{"a", "b"}` | Otomatis **membuang data kembar/duplikat** |
| **`tuple`** | `("a", "b")` | **Terkunci**, isinya tidak bisa ditambah/dihapus |

```python
angka = [1, 2, 2, 3, 3, 3]
print(set(angka))  # {1, 2, 3}
```

> **Speaker Notes (Guru):**
> Cukup 3–4 menit di slide ini. Fokus utama siswa tetap pada `list` dan `def`, sedangkan `set` dikenalkan sebagai trik cepat anti-duplikat.

---

## Slide 5: Menulis Kode Bersih dengan `# Comments`
# Catatan untuk Diri Sendiri & Orang Lain

```python
# Ini komentar: diabaikan oleh komputer, tapi dibaca oleh manusia!
nama = "Aulia"  # Menyimpan nama pemain
```

**Kenapa Wajib Pakai `#`?**
- Di **Final Project (Hari 5)** nanti, komentar wajib ada!
- Supaya saat proyekmu dibuka lagi minggu depan (atau dinilai juri *Coolest Projects*), semua paham cara kerjanya.

> **Speaker Notes (Guru):**
> Tekankan bahwa programmer profesional selalu menulis komentar untuk menjelaskan *tujuan* sebuah blok kode.

---

## Slide 6: Mesin Fungsi — `def` & `return`
# Buat Sekali, Pakai Berkali-kali!

```python
# Membuat mesin fungsi
def hitung_diskon(harga, diskon_persen):
    potongan = harga * (diskon_persen / 100)
    hasil = harga - potongan
    return hasil   # Mengirim hasil keluar dari mesin

# Memanggil fungsi
bayar = hitung_diskon(100000, 20)
print("Total bayar:", bayar)
```

### Ingat Bedanya:
- `print(...)` → Cuma **menampilkan** tulisan ke layar
- `return ...` → **Mengembalikan hasil** agar bisa disimpan ke variabel & dihitung lagi

> **Speaker Notes (Guru):**
> Tanyakan ke kelas: *"Apa jadinya kalau baris di dalam `def` tidak digeser ke kanan (tidak di-Tab)?"* Jawab: `IndentationError`!

---

## Slide 7: Misi Hari 2!
# Worksheet + Tantangan Squad Picker & Secret Message

1. Isi **Worksheet Hari 2** (10 menit) — jangan nyontek laptop!
2. Buka **Tantangan Coding Hari 2** di Raspberry Pi Code Editor.
3. Tips Tambahan untuk Level 2:
   ```python
   import random
   terpilih = random.choice(daftar_nama)  # Memilih 1 item acak dari list!
   ```
4. **Menit ke-74:** Tukar layar dengan teman untuk cek `# comments` dan `def`!

> **Speaker Notes (Guru):**
> Kenalkan `import random` + `random.choice()` secara singkat saat siswa mulai masuk Level 2, karena fitur acak ini membuat program siswa jauh lebih hidup dan seru.
