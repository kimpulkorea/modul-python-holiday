# Pertemuan 5 — Modul Guru Lengkap: Final Polish, Video Pitch & Coolest Projects Demo Day

- **Durasi:** 90 Menit (Tatap Muka / Offline)
- **Target Siswa:** Kelas 3 SMP
- **Platform Utama:** Raspberry Pi Code Editor / Trinket Python 3
- **Cakupan Materi PDF:** *Final Project* (menyempurnakan proyek, bebas error, memenuhi 9 syarat teknis, `# comments`, merekam video demo 1–2 menit) + orientasi showcase **Coolest Projects Indonesia 2026**.

---

## 1. Tujuan Pembelajaran
Di akhir sesi 90 menit, siswa mampu:
1. Mengaudit kode sendiri terhadap **9 Checklist Wajib Final Project** dan melakukan *refactoring* ringan agar seluruh syarat terpenuhi secara natural.
2. Meningkatkan pengalaman pengguna (*text UX polish*) dan ketahanan input (`.strip().lower()`, penanganan opsi tidak valid).
3. Menjelaskan cara kerja proyek serta salah satu bagian kodenya dalam format **video demo / pitch 1–2 menit**.
4. Mempresentasikan karya di **Mini Demo Day** dan memberikan apresiasi objektif kepada rekan sekelas.

---

## 2. Dokumentasi Teknis Guru (Referensi Audit, Refactoring & Demo Day)

### 2.1 Bedah Teknis 9 Syarat Wajib Final Project (Standar Audit Guru)
Saat berkeliling di sesi *Final Polish*, gunakan standar verifikasi ini agar siswa tidak hanya "asal menaruh sintaks" tanpa fungsi nyata:

| No | Syarat (Sesuai PDF) | Lolos Audit (Sah) | Jebakan / Belum Sah (Perlu Diperbaiki) |
| :---: | :--- | :--- | :--- |
| **1** | `input()` untuk bertanya/menerima jawaban | Program berhenti meminta masukan user dan memakai jawabannya. | Ada `input()` tapi hasilnya tidak disimpan/tidak dipakai sama sekali. |
| **2** | Variabel untuk menyimpan & mengubah nilai | Variabel dipakai menyimpan data dan nilainya berubah (misal `skor += 10`, `nyawa -= 1`). | Variabel ditulis di atas tapi tidak pernah dipakai atau berubah. |
| **3** | Minimal 1 `list` atau `set` | Menyimpan ≥ 2 item yang diakses/diulang/diacak (misal `soal`, `riwayat_skor`, `pesan_menang`). | Membuat `x = ["tes"]` di baris atas tapi tidak pernah dipakai di program. |
| **4** | Membuat & memanggil minimal 1 `def` | Ada `def nama_fungsi(...):` **DAN dipanggil** di program utama. | Siswa menulis `def menu():` tapi lupa memanggil `menu()`! |
| **5** | `if`, `elif`, `else` untuk keputusan | Minimal memuat percabangan lengkap (paling baik ada `if`, `elif`, `else`) yang memengaruhi alur/hasil. | Hanya memakai `if` tanpa `elif`/`else` sama sekali padahal ada ≥ 3 kondisi. |
| **6** | Minimal 1 loop (`for` atau `while`) | Loop benar-benar mengulang aksi (ronde game, daftar soal, atau menu utama) dan bisa berhenti normal. | `while True:` tanpa `break` (*infinite loop*) atau `for i in range(1):` (cuma muter 1 kali). |
| **7** | Elemen seru (skor, level, nyawa, pesan unik) | Ada umpan balik kreatif, sistem poin, nyawa, atau tampilan pembatas rapi. | Output datar satu baris tanpa konteks atau umpan balik. |
| **8** | Bebas error saat dijalankan | Berjalan mulus dari awal sampai selesai untuk skenario normal maupun input spasi/huruf kapital. | Crash `NameError`/`TypeError`/`ValueError` saat ditekan opsi standar atau saat mengulang ronde. |
| **9** | Komentar `#` penjelas kode | Komentar menjelaskan **tujuan bagian kode** (header proyek, di atas `def`, dan di logika utama). | Komentar hanya berupa `# kode` atau tidak ada `#` sama sekali. |

---

### 2.2 Cookbook *Refactoring* Cepat (Jika Proyek Siswa Belum Memenuhi Syarat)
Jika di menit ke-10 ada siswa yang programnya sudah jalan tetapi masih kurang salah satu komponen wajib, gunakan resep cepat di bawah ini tanpa membongkar ulang seluruh programnya:

1. **Belum ada fungsi `def`?**
   - Bungkus bagian pembuka/instruksi atau bagian penentuan predikat akhir ke dalam `def`:
     ```python
     # Fungsi menampilkan judul dan aturan main
     def tampilkan_aturan():
         print("=" * 40)
         print("   SELAMAT DATANG DI GAME TEBAK KATA   ")
         print("   Tebak kata sebelum nyawa habis!    ")
         print("=" * 40)

     tampilkan_aturan()   # WAJIB dipanggil!
     ```
   - Atau bungkus perhitungan peringkat akhir:
     ```python
     # Fungsi menentukan predikat berdasarkan skor akhir
     def cek_rank(nilai):
         if nilai >= 80:
             return "S (Master)"
         elif nilai >= 50:
             return "A (Hebat)"
         else:
             return "B (Terus Berlatih)"
     ```

2. **Belum ada `list` atau `set`?**
   - **Cara 1 (Paling mudah & seru):** Buat `list` berisi variasi pesan pujian/ejekan ramah lalu pilih dengan `random.choice()`:
     ```python
     import random
     pesan_benar = ["Jenius!", "Tepat sasaran!", "Mantap jiwa!"]
     print(random.choice(pesan_benar))
     ```
   - **Cara 2 (Riwayat):** Simpan semua skor/hasil tiap ronde ke `riwayat = []` dengan `riwayat.append(skor)`, lalu cetak di akhir program.

3. **Belum ada `elif` (baru `if` dan `else`)?**
   - Tambahkan penilaian bertingkat di akhir program (misal kategori skor: Tinggi / Sedang / Perlu Latihan) menggunakan `if`, `elif`, `else`.

---

### 2.3 Contoh Transformasi *Before vs After Polish* (Acuan Guru)
Tunjukkan perbedaan kualitas UX di layar jika siswa merasa programnya "sudah selesai" padahal tampilannya masih mentah:

**Before Polish (Mentah):**
```python
skor = 0
j = input("Ibukota Jepang? ")
if j == "Tokyo":
    skor = skor + 10
print(skor)
```
**After Polish (Siap Showcase):**
```python
# ==========================================
# PROYEK: KUIS PETUALANGAN ASIA
# PEMBUAT: Raka (Kelas 9A)
# ==========================================
import random

# Daftar pujian acak saat jawaban benar
pujian = ["Keren parah!", "Otak encer!", "Lanjut ke level berikutnya!"]

# Fungsi untuk menyapa pemain dan menampilkan aturan
def pembukaan(nama_pemain):
    print("=" * 42)
    print(f"  HALO {nama_pemain.upper()}, SELAMAT DATANG!  ")
    print("  Jawab kuis dengan tepat untuk raih Rank S")
    print("=" * 42)

nama = input("Masukkan namamu: ").strip()
pembukaan(nama)

soal = ["Ibukota Jepang?", "Gunung tertinggi di dunia?", "2 + 2 * 3 = ?"]
kunci = ["tokyo", "everest", "8"]
skor = 0

# Loop utama menjalankan seluruh soal
for i in range(len(soal)):
    jawab = input(f"\nSoal {i + 1}: {soal[i]} ").strip().lower()
    if jawab == kunci[i]:
        skor += 10
        print("BENAR!", random.choice(pujian))
    else:
        print(f"Kurang tepat! Jawabannya adalah {kunci[i].title()}.")

# Penentuan rank akhir menggunakan if/elif/else
print("\n" + "=" * 42)
print(f"Skor Akhir {nama}: {skor} / 30")
if skor == 30:
    print("Predikat: RANK S (Juara Sejati!)")
elif skor >= 20:
    print("Predikat: RANK A (Hampir Sempurna!)")
else:
    print("Predikat: RANK B (Ayo Coba Lagi!)")
```

---

### 2.4 Panduan Teknis Perekaman Video Demo (1–2 Menit)
Syarat akhir dari PDF adalah **rekaman video singkat 1–2 menit** yang memperlihatkan proyek berjalan dan penjelasan pembuatnya:
- **Opsi Alat Rekam di Laptop (Offline/Gratis):**
  - **Windows 10/11:** Tekan `Win + G` (Xbox Game Bar → Record) atau gunakan `Win + Alt + R` (catatan: Game Bar biasanya merekam 1 jendela aplikasi aktif).
  - **Chromebook / Web:** Screen recorder bawaan (`Ctrl + Shift + Show Windows`) atau ekstensi perekam layar.
  - **HP Teman Sebangku (Paling Praktis di Kelas Offline):** Teman merekam layar laptop pembuat proyek sementara pembuat proyek berbicara menjelaskan (format *over-the-shoulder* yang jelas suara & layarnya).
- **Jika Kelas Melarang HP / Tidak Ada Mikrofon:** Laksanakan **Latihan Pitch Lisan Berpasangan** di menit 36–52 menggunakan naskah **Worksheet Bagian B**, lalu beri tugas rumah merekam video 1–2 menit menggunakan HP di rumah dan mengunggahnya bersama Link Proyek.

---

## 3. Persiapan Guru Sebelum Kelas
1. Siapkan tempat pengumpulan **Link Proyek** (Google Form / Padlet / dokumen bersama / chat grup kelas).
2. Cetak [03-Worksheet-Siswa.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-05/03-Worksheet-Siswa.md) dan siapkan [04-Tantangan-Coding.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-05/04-Tantangan-Coding.md).
3. Siapkan *Holiday Program Certificate* (atau daftar nama peserta untuk sertifikat) serta hadiah kecil/stiker untuk kategori apresiasi Demo Day.

---

## 4. Alur Mengajar Lengkap & Panduan Slide-by-Slide (90 Menit)

### Segmen A: Pembukaan — Audit Checklist & Formula Pitch (00–08' | 8 Menit) — *Slide 1–2 & 4*
1. **Audit Mandiri (4 Menit):** Bagikan Worksheet Hari 5. Minta siswa membuka proyek Hari 4 mereka lalu mencentang **Bagian A (9 Checklist Wajib)**. Yang belum lengkap dilingkari sebagai target utama 28 menit ke depan.
2. **Demo Pitch 45 Detik oleh Guru (4 Menit):** Guru mencontohkan langsung cara presentasi 3 bagian dari Slide 4 (*Ide 20" → Demo Live 50" → Behind the Code 30"*) agar siswa punya gambaran jelas dan tidak kaku.

---

### Segmen B: Final Polish & Error-Free Sprint (08–36' | 28 Menit) — *Slide 3*
- Siswa mengikuti panduan [04-Tantangan-Coding.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-05/04-Tantangan-Coding.md):
  - **Tahap 1:** Menambal syarat teknis yang kurang (gunakan Cookbook Refactoring di Bagian 2.2 modul ini).
  - **Tahap 2:** Memoles UX teks (`.strip().lower()`, garis pembatas, pesan `else:` ramah, ringkasan akhir).
- **Quick Audit Guru:** Guru berkeliling memeriksa langsung program setiap siswa (minimal memastikan tombol **Run** berjalan tanpa error dan semua 9 checklist terpenuhi).

---

### Segmen C: Video Demo (1–2 Menit) / Latihan Pitch & Kumpul Link (36–52' | 16 Menit) — *Slide 4*
1. **Menit 36–40:** Siswa mengisi kerangka naskah **Worksheet Bagian B**.
2. **Menit 40–50:** Siswa berpasangan untuk saling merekam video demo 1–2 menit (atau latihan pitch 90 detik bergantian jika tanpa kamera di kelas).
3. **Menit 50–52 (WAJIB):** Seluruh siswa menekan **Save** di editor dan menyetorkan **Link Proyek** ke tempat pengumpulan yang disiapkan guru, sekaligus menuliskannya di bagian atas Worksheet.

---

### Segmen D: COOLEST PROJECTS MINI DEMO DAY! (52–82' | 30 Menit) — *Slide 5*
Pilih format berdasarkan jumlah siswa di kelas:
- **Skenario 1 — Kelas Kecil (≤ 12 Siswa): Format Panggung Utama**
  - Setiap siswa tampil ~2 menit di proyektor (1,5 menit demo + 30 detik 1 pertanyaan dari teman/guru).
  - Penonton mengisi **Kartu Voting Apresiasi (Worksheet Bagian C)**.
- **Skenario 2 — Kelas Besar (> 12 Siswa): Format Gallery Walk / Expo 2 Gelombang**
  - **Gelombang 1 (12 Menit):** Siswa bernomor ganjil berdiri di laptopnya sebagai *Presenter* (mendemokan berulang ke teman yang mampir); siswa genap berkeliling mencoba minimal 3 proyek & mengisi kartu voting.
  - **Gelombang 2 (12 Menit):** Tukar peran! Siswa genap menjadi *Presenter*; siswa ganjil berkeliling.
  - **Finalist Spotlight (6 Menit):** 2–3 proyek dengan suara voting terbanyak ditampilkan di layar proyektor utama!

---

### Segmen E: Apresiasi, Sertifikat & Langkah Lanjut Coolest Projects (82–90' | 8 Menit) — *Slide 6*
1. **Pengumuman Kategori Apresiasi (4 Menit):**
   - Bacakan pemenang berdasarkan voting siswa + observasi guru (*Most Creative Idea, Cleanest Code & UX, Best Pitch, Best Bug Fixer*). Pastikan suasana merayakan pencapaian semua siswa.
2. **Sertifikat & Pintu Menuju Coolest Projects Indonesia 2026 (4 Menit):**
   - Sampaikan bahwa karya hari ini dapat terus dikembangkan (menambah fitur, level, atau memindahkannya ke Python lokal / Pygame / Web) untuk diikutsertakan dalam showcase **Coolest Projects Indonesia 2026**.
   - Bagikan *Holiday Program Certificate* dan foto kelas bersama!

---

## 5. Rubrik Penilaian Akhir Guru

| Kriteria | Perlu Bimbingan (1) | Berkembang (2) | Tuntas / Siap Showcase (3) |
| :--- | :--- | :--- | :--- |
| **Kelengkapan 9 Syarat PDF** | Memenuhi ≤ 5 syarat; masih ada error saat dijalankan. | Memenuhi 6–8 syarat; berjalan untuk skenario utama. | Memenuhi seluruh **9 syarat teknis** (`input`, variabel, `list`/`set`, `def`, `if/elif/else`, loop, fitur seru, bebas error, `# comments`). |
| **Kualitas UX & Ketahanan Input** | Tidak ada instruksi; langsung crash jika huruf kapital/spasi salah. | Ada instruksi dasar; sebagian input sudah ditangani. | Instruksi jelas, tampilan rapi, memakai `.strip().lower()` / validasi angka. |
| **Komunikasi (Pitch & Video 1–2 Menit)** | Membaca teks kaku tanpa mendemokan kode/program. | Mendemokan program dengan lancar, namun belum menjelaskan bagian kode. | Menjelaskan ide, mendemokan program live, dan menjelaskan minimal 1 fungsi/logika kode dengan percaya diri. |

---

## 6. FAQ Hari Terakhir
- **T: Bagaimana jika ada siswa yang kodenya tiba-tiba tidak bisa di-Run di menit ke-50 padahal tadi jalan?**
  - **J:** Biasanya karena baru menambahkan `#` atau mengedit baris di menit akhir lalu lupa menutup kurung/kutip. Cek perubahan terakhirnya atau tekan `Ctrl + Z` (*Undo*) beberapa kali sampai kembali ke kondisi stabil sebelum demo!
- **T: Apa syarat jika siswa ingin lanjut ke Coolest Projects Indonesia 2026?**
  - **J:** Siswa menyimpan **Link Proyek**, **Video Demo 1–2 menit**, dan deskripsi singkat proyeknya (yang sudah mereka latih di Worksheet Bagian B hari ini!) sebagai modal pendaftaran dan *showcase*.
