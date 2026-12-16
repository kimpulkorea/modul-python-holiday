# Tantangan Coding — Pertemuan 3
**Editor:** `https://editor.raspberrypi.org/en/projects/blank-python-starter` (atau Trinket Python 3)

---

## Level 1 — Warm-Up: Gatekeeper Taman Hiburan
**Misi:** Buat program pengecek tiket wahana ekstrem:
1. Tanya `tinggi` badan (dalam cm, pakai `int()`) dan apakah punya `tiket_vip` (`"ya"` atau `"tidak"`).
2. Gunakan `if`, `elif`, `else` + `and` / `or`:
   - Jika tinggi `>= 140` **dan** `tiket_vip == "ya"` → tampilkan `"Langsung masuk jalur cepat!"`
   - `elif` tinggi `>= 140` → tampilkan `"Boleh naik, silakan antre reguler."`
   - `else` → tampilkan `"Maaf, belum memenuhi batas tinggi wahana."`

---

## Level 2 — Core Challenge: Pilih Satu Tantangan!

### Pilihan A: Tebak Angka Rahasia Ber-Nyawa (`while` loop)
**Misi:**
1. Gunakan `import random` lalu `target = random.randint(1, 20)`.
2. Beri pemain **5 nyawa**.
3. Gunakan `while nyawa > 0:` untuk meminta tebakan pemain.
4. Beri petunjuk `"Terlalu KECIL"` atau `"Terlalu BESAR"` dengan `if / elif / else`.
5. Jika tebakan benar, ucapkan selamat dan hentikan loop dengan `break`. Jika nyawa habis, tampilkan angka rahasianya!

### Pilihan B: Mini Quiz Battle (`for` loop + `list`)
**Misi:**
1. Buat 2 buah `list`: `pertanyaan = [...]` dan `kunci = [...]` (minimal **3 soal** bertema bebas: sains, game, atau teka-teki).
2. Buat variabel `skor = 0`.
3. Gunakan `for i in range(len(pertanyaan)):` untuk menampilkan soal satu per satu, meminta jawaban pengguna, dan membandingkannya dengan `kunci[i]` (pakai `.lower()`!).
4. Jika benar, tambah `skor += 10` (atau `skor = skor + 10`). Di akhir, tampilkan skor total dan predikatnya!

---

## Level 3 — Boss Challenge: Sistem "Main Lagi?" & Statistik Skor
**Misi:**
Upgrade game Level 2 milikmu dengan membungkus seluruh game di dalam `while True:` (loop utama):
- Setiap selesai 1 ronde, tanya `"Mau main lagi? (ya/tidak): "`.
- Jika pengguna jawab `"tidak"`, gunakan `break` untuk keluar dan ucapkan terima kasih.
- Simpan semua skor tiap ronde ke dalam sebuah `list` bernama `riwayat_skor`, lalu tampilkan skor tertinggi menggunakan `max(riwayat_skor)` di akhir permainan!
