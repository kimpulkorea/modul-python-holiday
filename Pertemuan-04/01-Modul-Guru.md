# Pertemuan 4 — Modul Guru Lengkap: Build Sprint & Bug Hunt (Proyek Individu)

- **Durasi:** 90 Menit (Tatap Muka / Offline)
- **Target Siswa:** Kelas 3 SMP
- **Platform Utama:** Raspberry Pi Code Editor / Trinket Python 3
- **Cakupan Materi PDF:** *Make Mini Game Project* (memilih ide proyek, menyusun langkah kerja, menulis kode mandiri, testing, *fixing bugs*, dan menambah detail skor/instruksi/pesan seru) — diarahkan ke proyek individu bertema bebas (*Game, Quiz Edukasi, atau Tools Harian*).

---

## 1. Tujuan Pembelajaran
Di akhir sesi 90 menit, siswa mampu:
1. Merancang *blueprint* proyek individu (input, struktur data `list`/`set`, fungsi `def`, percabangan, dan loop) sebelum mulai menulis kode.
2. Menyusun struktur program Python yang rapi dan mudah dibaca (Import → Data → Fungsi → Program Utama).
3. Membaca *Traceback* pesan error Python dan memperbaiki bug umum secara mandiri.
4. Menerapkan sanitasi input sederhana (`.strip().lower()`, `.isdigit()`) agar program tahan terhadap input tidak terduga saat diuji orang lain.
5. Melakukan *QA Playtesting / Bug Hunt* pada proyek teman secara objektif dan konstruktif.

---

## 2. Dokumentasi Teknis Guru (Referensi Lengkap Materi Hari 4)

### 2.1 Arsitektur Standar Program Python Mini
Ketika proyek mulai lebih dari 20–30 baris, siswa sering menaruh kode secara acak sehingga muncul error `NameError: name '...' is not defined` karena fungsi/variabel dipanggil sebelum didefinisikan. Ajarkan urutan baku ini:
```python
# 1. IMPORT MODUL (di baris paling atas)
import random

# 2. DATA AWAL & KONSTANTA (List / Set / Variabel global awal)
opsi = ["batu", "gunting", "kertas"]

# 3. DEFINISI FUNGSI (def) - Python hanya "mendaftarkan" mesinnya, belum menjalankan
def cek_hasil(pemain, bot):
    ...

# 4. PROGRAM UTAMA (Main Loop / Eksekusi)
while True:
    ...
```
**Aturan Emas:** Fungsi `def` **wajib ditulis di atas** baris yang memanggilnya. Jika siswa menulis pemanggilan `cek_hasil()` di baris 5 lalu mendefinisikan `def cek_hasil():` di baris 20, Python akan melempar `NameError`!

---

### 2.2 Anatomi Membaca *Traceback* & Kamus Error Lengkap
Ajarkan siswa membaca pesan error Python **dari baris paling bawah ke atas**:
```text
Traceback (most recent call last):
  File "main.py", line 14, in <module>
    cek_skor(poin)
NameError: name 'poin' is not defined
```
1. **Baris paling bawah:** Jenis Error + Penjelasan singkat (`NameError: name 'poin' is not defined`).
2. **Tepat di atasnya:** Nomor baris (`line 14`) dan cuplikan kode penyebabnya.
3. **Catatan khusus `SyntaxError`:** Jika ada tanda kurung `(` atau tanda kutip `"` yang lupa ditutup di baris 10, Python sering kali baru melaporkannya di **baris 11**! Jadi jika baris yang ditunjuk terlihat normal, selalu cek **1 baris di atasnya**.

**Kamus 6 Error Paling Sering Saat Build Sprint:**

| Error | Arti Teknis | Penyebab Tersering di Kelas 3 SMP | Cara Mengajari Siswa Memperbaikinya |
| :--- | :--- | :--- | :--- |
| `SyntaxError` | Aturan penulisan bahasa salah | Lupa `:` setelah `if`/`elif`/`else`/`def`/`for`/`while`, lupa tutup `)` atau `"`, pakai `=` di dalam `if`. | Cek baris yang ditunjuk DAN 1 baris di atasnya. |
| `IndentationError` | Spasi menjorok tidak konsisten | Mencampur spasi manual dengan `Tab`, atau lupa menggeser kode di dalam `def`/`if`/`while`. | Hapus spasi di awal baris bermasalah lalu tekan `Tab` ulang secara seragam. |
| `NameError` | Variabel/fungsi belum dikenal | Salah ketik (*typo* misal `skro` vs `skor`), huruf besar/kecil beda, memanggil fungsi sebelum `def`-nya ditulis, atau memanggil variabel lokal `def` di luar fungsi. | Cocokkan ejaan huruf per huruf atau cek urutan `def` di atas pemanggilan. |
| `TypeError` | Operasi antar tipe data tidak cocok | Menggabungkan `str + int` dengan `+`, memanggil variabel seperti fungsi (`skor()`), atau lupa argumen saat memanggil fungsi. | Gunakan `f-string`, cek nama variabel vs fungsi, atau cek jumlah parameter di `def`. |
| `ValueError` | Tipe benar, tapi nilainya tidak bisa diproses | Memasukkan teks huruf ke `int(input(...))`, atau `.remove("item")` yang tidak ada di list. | Gunakan pengecekan `.isdigit()` sebelum `int()`, atau cek `if item in list:` sebelum `.remove()`. |
| `IndexError` | Mengakses nomor indeks yang tidak ada | Memanggil `list[3]` padahal isi list cuma 3 item (indeks `0, 1, 2`), atau `random.choice([])` pada list kosong. | Cek `len(list)` dan ingat indeks terakhir adalah `len(list) - 1`. |

---

### 2.3 Teknik Membuat Input "Tahan Banting" (Untuk Persiapan Bug Hunt)
Saat sesi *Bug Hunt*, teman penguji pasti sengaja memasukkan spasi, huruf kapital, atau angka yang salah. Guru dapat membekali siswa 3 jurus praktis berikut:

1. **Membersihkan Input Teks dengan `.strip().lower()`:**
   ```python
   pilih = input("Pilih (batu/gunting/kertas): ").strip().lower()
   ```
   - `.strip()` membuang spasi tidak sengaja di awal/akhir (`" batu "` → `"batu"`).
   - `.lower()` menyeragamkan huruf (`"BATU"` → `"batu"`).

2. **Mengecek Angka Sebelum `int()` dengan `.isdigit()` (Tanpa `try-except` rumit):**
   ```python
   teks = input("Masukkan panjang password (angka): ").strip()
   if teks.isdigit():
       panjang = int(teks)
   else:
       print("Harus berupa angka bulat positif! Diatur ke 8.")
       panjang = 8
   ```
   - **Batasan `.isdigit()` (untuk diketahui guru):** `.isdigit()` bernilai `True` hanya untuk digit `0–9` positif (bernilai `False` untuk angka negatif seperti `"-5"` atau desimal `"3.5"`). Untuk keperluan game/tools SMP, ini sangat mudah dipahami.
   - *(Opsional untuk siswa mahir yang bertanya tentang `try...except`)*:
     ```python
     try:
         angka = int(input("Masukkan angka: "))
     except ValueError:
         print("Input tidak valid, harus angka!")
     ```

3. **Pemecahan Baris Panjang (`\` atau Tanda Kurung `(...)`):**
   - Pada Starter Ide 1 di [04-Tantangan-Coding.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-04/04-Tantangan-Coding.md), muncul karakter `\` (*line continuation*):
     ```python
     elif (pemain == "batu" and bot == "gunting") or \
          (pemain == "gunting" and bot == "kertas"):
     ```
   - **Peringatan Penting untuk Guru:** Tidak boleh ada **spasi** setelah tanda `\` di ujung baris, jika ada spasi muncul `SyntaxError`! Cara yang jauh lebih aman adalah membungkus seluruh kondisi di dalam satu tanda kurung besar `(...)` sehingga tidak perlu `\` sama sekali:
     ```python
     elif (
         (pemain == "batu" and bot == "gunting")
         or (pemain == "gunting" and bot == "kertas")
         or (pemain == "kertas" and bot == "batu")
     ):
     ```

---

### 2.4 Menyimpan & Membagikan Proyek (`Save / Link`)
- **Di Raspberry Pi Code Editor:** Klik tombol **Save** (atau login akun gratis Raspberry Pi) dan salin URL proyek dari address bar browser. Untuk cadangan ekstra aman di kelas offline, minta siswa juga **copy-paste seluruh kode mereka ke Notepad/Google Docs/email** atau file `.py` di laptop jika memakai komputer sekolah yang bergantian!
- **Di Trinket:** Klik **Save** lalu menu **Share → Link** untuk menyalin tautan permanen.

---

## 3. Persiapan Guru Sebelum Kelas
1. Cetak [03-Worksheet-Siswa.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-04/03-Worksheet-Siswa.md) dan siapkan [04-Tantangan-Coding.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-04/04-Tantangan-Coding.md).
2. Pastikan siswa membawa catatan ide dari Pertemuan 3 (Bagian C Worksheet Pertemuan 3).

---

## 4. Alur Mengajar Lengkap & Panduan Slide-by-Slide (90 Menit)

### Segmen A: Pembukaan — Pitch Ide 30 Detik & Blueprint (00–15' | 15 Menit) — *Slide 1–2*
1. **Inspirasi Jalur Proyek Bebas (4 Menit):** Tampilkan Slide 2. Tekankan bahwa proyek dikerjakan **individu** dan bertema bebas (*Game, Quiz Edukasi, atau Tools Harian*). Bagi siswa yang bingung, mereka boleh memakai 1 dari 4 *Starter Ide* di Tantangan Coding lalu memodifikasi tema/fiturnya.
2. **Mengisi Blueprint di Worksheet Bagian A (7 Menit):** Siswa wajib menuliskan judul, 3 langkah kerja, list/set, dan fungsi `def` sebelum menyentuh keyboard. Guru berkeliling mengaudit kelayakan ruang lingkup (pastikan tidak terlalu luas seperti *"bikin game RPG 100 monster"* dalam 40 menit!).
3. **Pitch 30 Detik Berpasangan (4 Menit):** Siswa menceritakan idenya ke teman sebangku dalam 30 detik; teman sebangku wajib memberi 1 saran fitur seru.

---

### Segmen B: Mini Workshop — Anatomi Proyek & Kamus Error (15–25' | 10 Menit) — *Slide 3–4*
- Tampilkan Slide 3 (urutan: Import → Data → `def` → Main Loop) dan Slide 4 (Kamus 4 Error Utama).
- Demonstrasikan singkat 1 contoh cara membaca nomor baris pada error di layar dan cara memakai `.strip().lower()`.

---

### Segmen C: Deep Build Sprint — Versi 1 / MVP (25–65' | 40 Menit) — *Slide 5*
- Siswa membangun MVP di Raspberry Pi Code Editor / Trinket.
- **Ritme Coaching Guru:**
  - **Menit 25–35:** Fokus bantu siswa yang masih *blank* memulai baris pertama (arahkan ke Starter Ide di [04-Tantangan-Coding.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-04/04-Tantangan-Coding.md)).
  - **Menit 35–55:** Bantu *debugging* dengan prinsip **"Tanya, Jangan Ketikkan"** (*"Error-nya di baris berapa? Apa tipe datanya di baris itu?"*).
  - **Menit 55–65:** Ingatkan siswa yang MVP-nya sudah jalan untuk mulai menguji input huruf besar/kecil dan menambahkan minimal 1 `def` + `list` sesuai target Hari 5.
  - **Menit 63:** Beri aba-aba keras agar semua siswa **Save & catat Link Proyek** di Worksheet Bagian C!

---

### Segmen D: Sesi Seru — "Bug Hunt & Playtesting Berpasangan" (65–83' | 18 Menit) — *Slide 6*
1. **Briefing QA Tester (2 Menit):** Siswa bertukar kursi dengan teman sebelah (atau pasangan silang).
2. **Sesi Uji Coba Putaran 1 & 2 (2 × 6 Menit = 12 Menit):**
   - Penguji menjalankan program teman, mengetes alur normal, lalu mengetes *input nakal* (spasi, huruf besar, pilihan di luar daftar).
   - Penguji mengisi **Kartu Bug Hunt (Worksheet Bagian B)** di lembar milik pembuat proyek.
3. **Tukar Balik & Diskusi Temuan (4 Menit):** Siswa kembali ke tempat duduk, membaca feedback teman, dan mengisi rencana perbaikan di **Worksheet Bagian C**.

---

### Segmen E: Penutup & Persiapan Hari 5 (83–90' | 7 Menit)
- Minta 2 siswa membacakan bug paling unik yang ditemukan saat *Bug Hunt*.
- Ingatkan agenda **Pertemuan 5 (Besok)**: Polish final (memenuhi semua 9 syarat PDF), rekam/latihan video demo 1–2 menit, dan **Mini Demo Day ala Coolest Projects Indonesia 2026**!

---

## 5. Solusi Referensi Lengkap Semua Starter Ide (`04-Tantangan-Coding.md`)
> Simpan kode referensi ini sebagai acuan guru saat membantu siswa yang memilih jalur *Starter Ide*.

### Referensi Starter Ide 1 — Rock, Paper, Scissors Deluxe (Game)
```python
import random

# Daftar pilihan yang tersedia
opsi = ["batu", "gunting", "kertas"]
pesan_kalah = [
    "Bot-nya lagi hoki nih!",
    "Waduh, hampir menang!",
    "Coba baca pikiran bot-nya lagi!"
]

# Fungsi menentukan hasil 1 ronde
def cek_hasil(pemain, bot):
    if pemain == bot:
        return "seri"
    elif (
        (pemain == "batu" and bot == "gunting")
        or (pemain == "gunting" and bot == "kertas")
        or (pemain == "kertas" and bot == "batu")
    ):
        return "menang"
    else:
        return "kalah"

skor_pemain = 0
skor_bot = 0

print("=== ROCK PAPER SCISSORS DELUXE (BEST OF 3) ===")

while skor_pemain < 3 and skor_bot < 3:
    pilihan_user = input("\nPilih (batu/gunting/kertas): ").strip().lower()

    # Validasi agar pilihan selain opsi tidak dihitung kalah
    if pilihan_user not in opsi:
        print("Pilihan tidak valid! Ketik batu, gunting, atau kertas.")
        continue

    pilihan_bot = random.choice(opsi)
    print(f"Bot memilih: {pilihan_bot}")

    hasil = cek_hasil(pilihan_user, pilihan_bot)
    if hasil == "menang":
        skor_pemain += 1
        print("Kamu MENANG ronde ini!")
    elif hasil == "kalah":
        skor_bot += 1
        print("Kamu KALAH!", random.choice(pesan_kalah))
    else:
        print("SERI! Poin tidak berubah.")

    print(f"Skor sementara -> Kamu {skor_pemain} : {skor_bot} Bot")

print("\n" + "=" * 35)
if skor_pemain == 3:
    print("SELAMAT! Kamu Juara Umum mengalahkan Bot!")
else:
    print("Bot menang kali ini. Ayo tanding ulang!")
```

---

### Referensi Starter Ide 2 — Password Generator Anti-Hacker (Tools Harian)
```python
import random

# Kumpulan karakter yang bisa dipilih
karakter = list("abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%&*")
riwayat_password = []

# Fungsi menghasilkan 1 password acak sepanjang N karakter
def buat_password(panjang):
    hasil = ""
    for i in range(panjang):
        hasil += random.choice(karakter)
    return hasil

print("=== PASSWORD GENERATOR ANTI-HACKER ===")

while True:
    teks_panjang = input("\nBerapa panjang password? (minimal 4): ").strip()
    if not teks_panjang.isdigit():
        print("Masukkan angka bulat ya!")
        continue

    panjang = int(teks_panjang)
    if panjang < 4:
        print("Terlalu pendek, minimal 4 karakter!")
        continue

    # Mengevaluasi tingkat keamanan password
    if panjang >= 12:
        kekuatan = "SANGAT KUAT (Anti-Hacker)"
    elif panjang >= 8:
        kekuatan = "AMAN (Standar)"
    else:
        kekuatan = "LEMAH (Sebaiknya >= 8)"

    pw_baru = buat_password(panjang)
    riwayat_password.append(pw_baru)

    print(f"Password Baru : {pw_baru}")
    print(f"Status        : {kekuatan}")

    lagi = input("Buat lagi? (ya/tidak): ").strip().lower()
    if lagi == "tidak":
        break

print("\nRiwayat password yang dibuat:", ", ".join(riwayat_password))
```
*(Catatan teknis guru: `list("abc...")` otomatis memecah string panjang menjadi list berisi masing-masing 1 karakter `['a', 'b', 'c', ...]` — trik rapi yang sangat berguna bila siswa bertanya!)*

---

### Referensi Starter Ide 3 — Kuis Bertingkat + Bonus Nyawa & Combo (Quiz Edukasi)
```python
# Daftar pertanyaan dan jawaban bertema umum & sains
soal_list = [
    "1. Bahasa pemrograman yang sedang kita pelajari? ",
    "2. Berapa hasil dari 2 ** 4? ",
    "3. Fungsi Python untuk menerima input dari user adalah? ",
    "4. Planet terbesar di tata surya adalah? "
]
kunci_list = ["python", "16", "input", "jupiter"]

# Fungsi untuk menjalankan kuis dan mengembalikan skor akhir
def jalankan_kuis(daftar_soal, daftar_kunci):
    skor = 0
    nyawa = 2
    combo = 0

    for i in range(len(daftar_soal)):
        if nyawa == 0:
            print("Nyawa habis! Kuis berhenti.")
            break

        jawab = input(daftar_soal[i]).strip().lower()
        if jawab == daftar_kunci[i]:
            combo += 1
            poin = 10 + (combo * 5)   # Bonus combo!
            skor += poin
            print(f"BENAR! Combo x{combo} (+{poin} poin)\n")
        else:
            combo = 0
            nyawa -= 1
            print(f"SALAH! Jawaban: {daftar_kunci[i]} | Sisa nyawa: {nyawa}\n")

    return skor

print("=== KUIS BERTINGKAT + COMBO ===")
skor_akhir = jalankan_kuis(soal_list, kunci_list)
print(f"Skor Akhirmu: {skor_akhir}")
```

---

### Referensi Starter Ide 4A — Secure Message (Encoder Rahasia)
```python
alfabet = list("abcdefghijklmnopqrstuvwxyz")

# Fungsi menggeser huruf maju sesuai angka kunci (Caesar Cipher sederhana)
def sandikan(pesan, geser):
    hasil = ""
    for huruf in pesan.lower():
        if huruf in alfabet:
            posisi_lama = alfabet.index(huruf)
            posisi_baru = (posisi_lama + geser) % 26
            hasil += alfabet[posisi_baru]
        else:
            hasil += huruf   # Spasi/tanda baca dibiarkan tetap
    return hasil

print("=== MESIN SANDI RAHASIA ===")
while True:
    teks = input("\nMasukkan pesan (atau ketik 'keluar'): ")
    if teks.strip().lower() == "keluar":
        break
    kunci_teks = input("Masukkan angka kunci (1-25): ").strip()
    if kunci_teks.isdigit():
        kunci = int(kunci_teks)
        print("Hasil sandi:", sandikan(teks, kunci))
    else:
        print("Kunci harus angka bulat!")
```

### Referensi Starter Ide 4B — Kalkulator Target Tabungan (Tools Harian)
```python
tips_hemat = [
    "Bawa botol minum sendiri dari rumah!",
    "Sisihkan uang jajan di awal minggu sebelum dipakai.",
    "Tahan belanja impulsif selama 24 jam."
]

# Fungsi menghitung berapa minggu sampai target tercapai
def hitung_minggu(target_harga, tabungan_mingguan):
    terkumpul = 0
    minggu = 0
    while terkumpul < target_harga:
        minggu += 1
        terkumpul += tabungan_mingguan
    return minggu

print("=== KALKULATOR TARGET TABUNGAN ===")
barang = input("Barang impianmu: ")
harga = int(input("Harganya berapa (Rp)? "))
nabung = int(input("Bisa nabung per minggu berapa (Rp)? "))

if nabung <= 0:
    print("Tabungan per minggu harus lebih dari Rp 0 agar target tercapai!")
else:
    lama_minggu = hitung_minggu(harga, nabung)
    print(f"\nUntuk membeli {barang}, kamu perlu menabung selama {lama_minggu} minggu!")
    print("Tips hemat untukmu:")
    for tip in tips_hemat:
        print("-", tip)
```

---

## 6. Troubleshooting Coaching Hari 4
- **Siswa macet karena ide terlalu ambisius (misal: *"Kak, gimana bikin grafik 2D di Trinket?"*):** Arahkan kembali ke lingkup *text-based console app* yang kuat di logika dan cerita; jelaskan bahwa di *Coolest Projects* pun proyek berbasis teks yang rapi, kreatif, dan jelas penyelesaian masalahnya sangat diapresiasi.
- **Lupa cara mengganti `\` pada kondisi multi-baris:** Ubah ke pembungkusan kurung `(...)` agar siswa tidak terkena error spasi di belakang `\`.
- **Link hilang saat pindah hari:** Pastikan guru mencatat/mengumpulkan tautan sementara di akhir Pertemuan 4 atau menyuruh siswa mengirim link ke chat/catatan pribadi mereka.
