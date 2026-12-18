# Panduan Siswa: Bangun Final Project Dari Nol (7 Langkah ala Raspberry Pi)

**Editor:** `https://editor.raspberrypi.org/en/projects/blank-python-starter` (atau `https://trinket.io/` mode Python 3)  
**Aturan Utama:** Kerjakan **satu langkah sampai berhasil klik Run**, baru lanjut ke langkah berikutnya!

---

## Langkah 0 — Jangkar Proyek (Anti-Melenceng!)
Sebelum mengetik satu baris kode pun, kunci **1 kalimat tujuan proyekmu** di [03-Worksheet-Siswa.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-06/03-Worksheet-Siswa.md) dan tulis sebagai komentar di baris paling atas editor:

```python
# Judul Proyek: ...
# Tujuan      : Program untuk ... agar user bisa ...
```
> **Kenapa ini penting?** Supaya di tengah jalan kamu tidak tergoda menambah fitur aneh yang membuat proyekmu berantakan dan tidak selesai tepat waktu.

---

## Langkah 1 — Panggung Awal & Variabel Status (`print`, `input`, Variabel)
### Kenapa Pakai Sintaks Ini?
- `print()` membuat tampilan awal jelas sehingga pengguna langsung tahu apa nama programmu dan cara memakainya.
- `input()` membuka komunikasi **2 arah** dengan pengguna.
- **Variabel** bertugas menyimpan data yang nilainya akan **berubah-ubah** selama program berjalan (seperti skor, nyawa, ronde, atau saldo).

### Step Awal (Ketik & Sesuaikan)
```python
print("=" * 42)
print("   NAMA PROYEKMU DI SINI   ")
print("=" * 42)

nama_user = input("Siapa namamu? ").strip()
skor = 0
nyawa = 3   # Ganti nama variabel sesuai proyekmu (misal: saldo, poin, energi)
```

### Pilihan Kreasimu (Sesuai Kategori Proyek)
- **Game:** Tambahkan variabel `hp = 100` atau `level = 1`.
- **Quiz:** Tambahkan variabel `skor = 0` dan `nyawa = 3`.
- **Tools / Simulasi:** Tambahkan variabel `saldo = 0` atau `target = int(input(...))`.

> **Jaga Fokus:** Cukup buat **2–3 variabel status** saja dulu. Jangan membuat 10 variabel sekaligus!  
> **Tes Run Sekarang!** Pastikan muncul garis judul dan pertanyaan nama tanpa error.

---

## Langkah 2 — Gudang Data (`list` atau `set`)
### Kenapa Pakai Sintaks Ini?
- Bayangkan kalau kamu punya 5 soal atau 5 item: membuat variabel `soal1`, `soal2`, `soal3`, `soal4`, `soal5` tidak bisa diulang otomatis!
- **`list` (`[...]`)** menyatukan banyak data ke dalam **satu wadah berurutan** agar bisa dipilih acak (`random.choice`) atau diproses satu per satu dengan loop.
- **`set` (`set()`)** dipakai khusus jika kamu butuh koleksi **anti-duplikat** (misal menyimpan kunci/tebakan yang sudah pernah dipakai agar tidak dobel).

### Step Awal (Ketik di Bawah Variabel Awal)
```python
import random  # Taruh baris import ini di paling atas file jika ingin acak data!

# Pola netral: isi minimal 3-5 item sesuai proyekmu
daftar_utama = ["item_1", "item_2", "item_3"]
```

### Pilihan Kreasimu
- **Game:** `daftar_musuh = ["Slime", "Goblin", "Naga"]` atau `opsi = ["batu", "gunting", "kertas"]`.
- **Quiz:** Buat 2 list sejajar: `daftar_soal = [...]` dan `daftar_kunci = [...]`.
- **Tools / Simulasi:** `kejadian = ["Bonus +10rb", "Jajan -5rb", "Aman"]` atau `riwayat = []`.

> **Jaga Fokus:** Isi **3–5 item saja dulu** agar kamu cepat masuk ke logika inti. Nanti kalau semua sudah jalan, baru boleh tambah item lagi!  
> **Tes Run Sekarang!** Tambahkan sementara `print("Jumlah data:", len(daftar_utama))` lalu klik Run (hapus baris tes ini setelah berhasil).

---

## Langkah 3 — Mesin Logika (`def` Function + `return`)
### Kenapa Pakai Sintaks Ini?
- **`def`** membungkus satu tugas penting (seperti menghitung damage, mengecek jawaban, atau memproses keputusan) menjadi satu "mesin" rapi yang bisa dipanggil berkali-kali tanpa menulis ulang kodenya.
- **`return`** mengembalikan hasil perhitungan dari dalam mesin ke program utama agar bisa dipakai untuk mengubah `skor` atau `nyawa`.
- **Kenapa harus ditulis di atas loop utama?** Karena Python membaca file dari **atas ke bawah**—mesinnya harus didaftarkan dulu sebelum dipanggil!

### Step Awal (Ketik di Bawah `list`, Sebelum Loop Utama)
```python
# Fungsi inti untuk memproses satu aksi/aturan proyekmu
def proses_aksi(masukan_user, kunci_atau_target):
    # Ganti logika sederhana ini dengan aturan proyekmu sendiri!
    if masukan_user == kunci_atau_target:
        return "berhasil"
    else:
        return "gagal"
```

### Pilihan Kreasimu
- **Game:** `def hitung_damage(min_dmg, max_dmg):` yang mengembalikan angka acak `random.randint(...)`.
- **Quiz:** `def cek_jawaban(jawab, kunci):` yang mengembalikan `True` atau `False`.
- **Tools / Simulasi:** `def hitung_persen(sekarang, target):` yang mengembalikan persentase progres.

> **Jaga Fokus:** Buat **1 fungsi inti yang paling dibutuhkan** proyekmu dulu. Jangan membuat banyak fungsi yang belum dipakai!  
> **Tes Run Sekarang!** Coba panggil fungsimu 1 kali dengan `print(proses_aksi(...))` untuk memastikan hasilnya sesuai, lalu lanjut ke Langkah 4.

---

## Langkah 4 — Mesin Pengulang (`for` atau `while` Loop)
### Kenapa Pakai Sintaks Ini?
Pilih salah satu jenis loop sesuai cara kerja proyekmu:
- Pakai **`for` loop** jika jumlah putarannya **sudah pasti** (misalnya menanyakan semua soal di dalam `list` dari awal sampai akhir).
- Pakai **`while` loop** jika program harus terus berulang **selama kondisi tertentu masih terpenuhi** (misal selama `nyawa > 0`, selama `saldo < target`, atau menu yang berulang sampai user ketik `"keluar"`).

### Step Awal (Pilih Salah Satu Pola)
**Opsi A (`for` loop untuk daftar pasti):**
```python
for i in range(len(daftar_utama)):
    print(f"\nPutaran ke-{i + 1}: {daftar_utama[i]}")
```
**Opsi B (`while` loop untuk kondisi/nyawa):**
```python
while nyawa > 0:
    print(f"\nSisa nyawa: {nyawa} | Skor: {skor}")
    aksi = input("Masukkan pilihanmu (atau 'keluar'): ").strip().lower()
    if aksi == "keluar":
        break
```

> **Jaga Fokus (Wajib Anti-Infinite Loop!):** Jika memilih `while`, pastikan di dalam loop ada cara untuk berhenti (`nyawa -= 1` atau `break`)!  
> **Tes Run Sekarang!** Pastikan loop berputar dan bisa berhenti normal (tekan tombol Stop merah jika ternyata berputar terus).

---

## Langkah 5 — Otak Keputusan di Dalam Loop (`if / elif / else` + Ubah Variabel)
### Kenapa Pakai Sintaks Ini?
- **`if / elif / else`** membuat program merespons secara cerdas sesuai pilihan pengguna—hanya **satu cabang** yang paling cocok yang akan dijalankan per putaran.
- **Kenapa harus menjorok (`Tab`) ke dalam loop?** Karena keputusan ini harus dievaluasi ulang di **setiap putaran**!
- Di dalam cabang inilah kamu memanggil fungsi `def` dari Langkah 3 dan mengubah variabel status (`skor += 10`, `nyawa -= 1`).

### Step Awal (Ketik Menjorok di Dalam Loop Langkah 4)
```python
    # Contoh struktur keputusan di dalam loop (perhatikan spasi Tab!)
    hasil = proses_aksi(aksi, "target")  # Panggil fungsi Langkah 3

    if hasil == "berhasil":
        skor += 10
        print("Mantap! Poin bertambah.")
    elif aksi == "bantuan":
        print("Petunjuk: ...")
    else:
        nyawa -= 1
        print("Kurang tepat! Nyawa berkurang.")
```

### Pilihan Kreasimu
- **Game:** `if aksi == "serang":` / `elif aksi == "bertahan":` / `elif aksi == "ramuan":` / `else:`.
- **Quiz:** `if benar:` (tambah skor + combo) / `elif jawab == "skip":` (pakai bantuan) / `else:` (nyawa berkurang).
- **Tools / Simulasi:** `if pilih == "nabung":` / `elif pilih == "setengah":` / `else:` (jajan).

> **Jaga Fokus:** Jangan membuat terlalu banyak cabang sekaligus—pastikan alur **Berhasil**, **Salah/Gagal**, dan **Input Tidak Dikenal (`else`)** berjalan dulu!  
> **Tes Run Sekarang!** Uji skenario menang maupun salah sampai loop selesai.

---

## Langkah 6 — Layar Penutup & Fitur Seru (Di Luar Loop)
### Kenapa Pakai Sintaks Ini?
- Baris kode yang ditulis **sejajar di kiri (tidak menjorok ke dalam loop)** baru dijalankan **setelah seluruh putaran loop selesai**.
- Ini tempat terbaik untuk menampilkan rekap skor akhir, menentukan **Level / Predikat (`if / elif / else`)**, atau menampilkan **pesan acak / statistik**.

### Step Awal (Ketik Sejajar Kiri di Bawah Loop)
```python
print("\n" + "=" * 42)
print(f"SELESAI! Skor akhir {nama_user}: {skor}")

# Menentukan predikat/hasil akhir dengan if / elif / else
if skor >= 30:
    print("Predikat: S — LUAR BIASA!")
elif skor >= 10:
    print("Predikat: A — KEREN!")
else:
    print("Predikat: B — AYO COBA LAGI!")
```

> **Jaga Fokus:** Kalau proyekmu sudah jalan mulus sampai sini, barulah boleh menambah 1 fitur ekstra (misalnya menyimpan riwayat ke `list` dan mencetak `max(riwayat)`, atau menambah pesan pujian acak dengan `random.choice()`).  
> **Tes Run Sekarang!** Mainkan/jalankan proyekmu dari awal sampai layar penutup muncul!

---

## Langkah 7 — Audit Anti-Crash, Komentar `#`, & Simpan Link
### Kenapa Pakai Sintaks Ini?
- Program yang siap dipamerkan tidak boleh langsung mati hanya karena pengguna menekan `Enter` kosong, mengetik huruf kapital, atau mengetik huruf saat diminta angka.
- Komentar **`#`** membuat orang lain (guru, teman, dan juri *Coolest Projects*) mudah memahami cara kerja kodemu dalam sekejap.

### Tugas Finalisasi
1. **Pasang `.strip().lower()`** pada semua `input()` pilihan teks.
2. **Pasang `.isdigit()`** jika ada `input()` angka agar tidak crash `ValueError`:
   ```python
   teks_angka = input("Masukkan angka: ").strip()
   if teks_angka.isdigit():
       angka = int(teks_angka)
   else:
       print("Bukan angka, diatur otomatis ke 1.")
       angka = 1
   ```
3. **Tulis komentar `#`** di atas bagian Data (`list`), di atas fungsi `def`, di atas Loop utama, dan di blok Penutup.
4. **Cek 9 Syarat Kode PDF** pada [03-Worksheet-Siswa.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-06/03-Worksheet-Siswa.md), lalu tekan **Save** dan catat **Link Proyekmu**!

---

## Langkah Penutup — Rekam Video Demo (1–2 Menit)
1. Siapkan naskah singkatmu di **Worksheet Bagian B**.
2. Rekam video singkat **1–2 menit** yang memperlihatkan:
   - **20 detik pertama:** Perkenalan dirimu, judul proyek, dan tujuan proyek.
   - **50 detik tengah:** Tekan **Run** dan tunjukkan proyekmu bekerja dari awal sampai selesai.
   - **30 detik akhir:** Tunjukkan 1 fungsi `def` atau `list`/`loop` di editor dan jelaskan cara kerjanya!
