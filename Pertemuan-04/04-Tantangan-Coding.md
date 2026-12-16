# Tantangan Coding — Pertemuan 4
**Misi Utama:** Membangun **Draft MVP Proyek Akhir Individu** di `https://editor.raspberrypi.org/en/projects/blank-python-starter` (atau Trinket Python 3).

> Jika kamu sudah punya ide orisinal sendiri dari **Worksheet Bagian A**, langsung bangun proyekmu!  
> Jika butuh inspirasi atau kerangka awal, pilih salah satu **Starter Ide (dari referensi Raspberry Pi / PDF)** di bawah ini lalu kembangkan menjadi unik versi kamu sendiri.

---

## Starter Ide 1 (Jalur Game): Rock, Paper, Scissors Deluxe
**Target Fitur:**
- `list` berisi `["batu", "gunting", "kertas"]`
- `def tentukan_pemenang(pemain, bot):` yang me-`return` `"menang"`, `"kalah"`, atau `"seri"`
- `while` loop untuk bermain beberapa ronde (misal sistem *Best of 3* atau pakai skor pemain vs bot)
- **Ide Pengembangan Unik:** Tambahkan jurus rahasia, nyawa, atau komentar bot yang kocak setiap kali kamu kalah!

**Starter Kerangka Kode:**
```python
import random

# Pilihan yang tersedia
opsi = ["batu", "gunting", "kertas"]

def cek_hasil(pemain, bot):
    if pemain == bot:
        return "seri"
    elif (pemain == "batu" and bot == "gunting") or \
         (pemain == "gunting" and bot == "kertas") or \
         (pemain == "kertas" and bot == "batu"):
        return "menang"
    else:
        return "kalah"

# TODO: Tambahkan while loop, skor pemain & bot, dan pesan seru!
```

---

## Starter Ide 2 (Jalur Tools Harian): Password Generator Anti-Hacker
**Target Fitur:**
- Menggunakan `list` karakter (huruf, angka, simbol) dan `random.choice()`
- `def buat_password(panjang):` menggunakan `for` loop untuk menyusun password acak
- `if/elif/else` untuk mengecek apakah panjang password sudah aman (`>= 8` karakter) atau masih lemah
- **Ide Pengembangan Unik:** Bisa membuat 3 pilihan sekaligus dan menyimpannya ke dalam `list` riwayat password!

---

## Starter Ide 3 (Jalur Quiz Edukasi): Kuis Bertingkat + Bonus Nyawa
**Target Fitur:**
- Minimal 2 `list` (pertanyaan & jawaban) atau `list` kategori
- `def jalankan_kuis():` menggunakan `for` loop + `if/else` untuk mengecek jawaban
- Sistem **Skor** dan **Combo/Bonus** jika menjawab benar berturut-turut
- **Ide Pengembangan Unik:** Beri tema favoritmu (misal: *Kuis Fakta Unik Luar Angkasa*, *Trivia Olahraga*, atau *Tebak Istilah Coding*).

---

## Starter Ide 4 (Bebas / Kustom): Secure Message / Kalkulator Target Tabungan
- **Secure Message:** Membuat pesan rahasia dengan menggeser/mengacak huruf memakai fungsi `def`, `for` loop, dan `list`.
- **Kalkulator Target Tabungan:** Pengguna memasukkan target barang impian, harga, dan uang saku mingguan (`input`), lalu program menghitung berapa minggu menabung dengan `while`/`for` loop dan memberi saran penghematan dari `list` tips!

---

## Target Akhir Pertemuan 4
Pastikan sebelum sesi selesai, proyekmu sudah:
1. Bisa dijalankan dari awal sampai akhir.
2. Diuji oleh minimal **1 teman** saat sesi *Bug Hunt*.
3. **Disimpan (Save / Copy Link)** agar siap dipoles di Pertemuan 5!
