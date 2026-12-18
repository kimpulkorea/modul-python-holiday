# Pertemuan 6 — Modul Guru Lengkap: Final Project Mandiri (7 Langkah ala Raspberry Pi + Video Demo & Showcase)

- **Durasi:** 90 Menit (Tatap Muka / Offline — Mandiri 1 Hari)
- **Target Siswa:** Kelas 3 SMP
- **Platform Utama:** Raspberry Pi Code Editor (`https://editor.raspberrypi.org/en/projects/blank-python-starter`) / Trinket Python 3
- **Pendekatan Pedagogis:** *Guided Incremental Build from Scratch* (ala Raspberry Pi Projects) — dalam **1 sesi 90 menit hari ini**, siswa membangun **Final Project** 100% dari halaman kosong mengikuti **7 Langkah terstruktur** yang dilengkapi alasan **"Kenapa memakai sintaks ini?"**, aturan **Anti-Melenceng**, **Tes Run** tiap langkah, hingga **Video Demo 1–2 Menit** dan **Mini Showcase**.
- **Cakupan Materi PDF:** *Final Project* (seluruh 10 Final Project Requirements: `input()`, variabel, `list`/`set`, `def`, `if/elif/else`, `for`/`while`, poin/level/pesan seru, bebas error, `# comments`, video demo 1–2 menit) + orientasi **Coolest Projects Indonesia 2026**.

---

## 1. Tujuan Pembelajaran
Di akhir sesi 90 menit, siswa mampu:
1. Mengunci ruang lingkup ide proyek (*Jangkar 1 Kalimat*) agar tetap kreatif namun tidak melenceng dari tujuan utama.
2. Membangun Final Project individu dari nol dalam 1 sesi melalui **7 Langkah arsitektur Python** (Identitas & Variabel → `list`/`set` → `def` → `for`/`while` → `if/elif/else` → Layar Penutup → Anti-Crash & Komentar `#`).
3. Memahami **alasan teknis** di balik pemilihan sintaks pada setiap langkah (*why* di balik `list` vs variabel berulang, `def` di atas loop, `while` vs `for`, indentasi, dan kode di luar loop).
4. Memvalidasi proyek terhadap **10 Syarat Wajib PDF**, merekam/melatih **Video Demo 1–2 menit**, dan mendemokannya di **Mini Showcase**.

---

## 2. Dokumentasi Teknis Guru (Referensi Lengkap per Langkah & Standar Audit)

### 2.1 Langkah 0 — Jangkar Proyek (Anti-Melenceng)
- **Mengapa Langkah 0 krusial di sesi 90 menit:** Siswa kelas 3 SMP sering terkena *scope creep* (menambah fitur baru terus-menerus sebelum inti program selesai).
- **Aturan Coaching Guru:** Pastikan siswa menuliskan **1 Kalimat Tujuan Proyek** di [03-Worksheet-Siswa.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-06/03-Worksheet-Siswa.md) dan di komentar paling atas editor (`# Tujuan: ...`). Jika siswa ingin menambah fitur tambahan di tengah jalan, arahkan untuk menyelesaikan dulu sampai **Langkah 6** baru menambah bonus!
- **Catatan Opsi Upgrade:** Jika ada siswa yang secara khusus memilih meng-upgrade mini-game sebelumnya (sesuai opsi di PDF), mereka tetap wajib menuliskan Jangkar Tujuan baru dan mengaudit kodenya melewati Langkah 1–7 agar seluruh 10 syarat PDF terpenuhi.

---

### 2.2 Langkah 1 — Panggung Awal & Variabel Status (`print`, `input`, Variabel)
- **Alasan Sintaks:**
  - `print("=" * 42)` membuat tampilan awal rapi secara visual di terminal teks.
  - `input(...).strip()` langsung membersihkan spasi tidak sengaja dari pengguna.
  - Variabel status (`skor = 0`, `nyawa = 3`, `saldo = 0`) menyimpan *state* yang akan berubah di Langkah 5.
- **Batas Aman:** Maksimal **2–3 variabel status** di awal.

---

### 2.3 Langkah 2 — Gudang Data (`list` atau `set`)
- **Alasan Sintaks:**
  - **`list` (`[...]`)** menggantikan banyak variabel terpisah (`soal1, soal2, ...`) sehingga bisa diakses dengan indeks `list[i]`, diulang dengan `for`, atau dipilih acak dengan `random.choice()`.
  - **`set` (`set()`)** dipilih khusus jika program butuh koleksi **anti-duplikat** (misal menyimpan kunci atau tebakan yang sudah dipakai).
  - **`import random`** wajib ditaruh di **baris ke-1 paling atas**.
- **Error Khas Langkah 2:**
  - Lupa tanda koma antar elemen list (`["a" "b"]` → di Python dua string berdekatan otomatis menempel jadi `["ab"]` tanpa error!). Tes `print(len(daftar))` di langkah ini langsung membongkar kesalahan tersebut.
  - Menulis `{}` untuk `set` kosong (itu membuat `dict`, wajib `set()`).

---

### 2.4 Langkah 3 — Mesin Logika (`def` Function + `return`)
- **Alasan Sintaks:**
  - **Mengapa `def` ditulis di atas loop?** Karena Python mengeksekusi file dari atas ke bawah; fungsi harus didaftarkan lebih dulu sebelum dipanggil di Langkah 5.
  - **Mengapa `return`, bukan `print`?** Agar hasil perhitungan dapat ditangkap ke variabel (`hasil = proses_aksi(...)`) lalu dipakai cabang `if/elif/else` untuk mengubah `skor` atau `nyawa`.
- **Inspirasi Fungsi Sesuai Jalur Siswa:**
  - *Game:* `def hitung_damage(min_d, max_d):` atau `def cek_menang(pemain, bot):`.
  - *Quiz:* `def cek_jawaban(jawab, kunci):` yang mengembalikan `True`/`False`.
  - *Tools/Simulasi:* `def hitung_persen(saldo, target):` atau `def cek_kejadian():`.
- **Error Khas Langkah 3 (`UnboundLocalError`):**
  - Siswa sering mencoba menulis `skor += 10` *di dalam* fungsi `def` padahal `skor` dibuat di luar fungsi. Solusi paling bersih: **jangan ubah variabel luar di dalam `def`**, cukup `return 10` (atau `return True`) lalu ubah `skor += ...` di dalam loop Langkah 5!

---

### 2.5 Langkah 4 — Mesin Pengulang (`for` atau `while` Loop)
- **Alasan Pemilihan Loop:**
  - **`for i in range(len(daftar)):`** → dipakai jika jumlah putaran pasti (misal menanyakan semua soal di `list`).
  - **`while kondisi:`** → dipakai jika berhenti bergantung kondisi dinamis (`while nyawa > 0:` atau menu berulang sampai user mengetik `"keluar"`).
- **Error Khas Langkah 4 (*Infinite Loop*):**
  - Siswa lupa memasang pengubah kondisi atau `if aksi == "keluar": break`. Ajarkan menulis syarat keluar sejak baris pertama loop!

---

### 2.6 Langkah 5 — Otak Keputusan di Dalam Loop (`if / elif / else` + Ubah Variabel)
- **Alasan Sintaks & Indentasi:**
  - Blok `if/elif/else` **wajib menjorok 1 `Tab` (4 spasi)** ke dalam loop agar dievaluasi ulang pada setiap putaran.
  - Menggunakan `if / elif / else` memastikan hanya **1 cabang** yang dijalankan per putaran.
  - Di sinilah fungsi `def` dari Langkah 3 dipanggil dan variabel status (`skor += ...`, `nyawa -= 1`) diperbarui.
- **Error Khas Langkah 5:**
  - Baris `if` sejajar kiri dengan `while` (tidak menjorok) sehingga tidak ikut berulang.
  - Salah menulis `if aksi == "ya" or "y":` (selalu `True`) — harus `if aksi == "ya" or aksi == "y":`.

---

### 2.7 Langkah 6 — Layar Penutup & Fitur Seru (Di Luar Loop)
- **Alasan Sintaks & Indentasi:**
  - Menulis kode **sejajar margin kiri (0 spasi)** di bawah loop membuat kode baru dijalankan **setelah loop berhenti** — tempat ideal untuk rekap skor akhir, `if/elif/else` penentu Rank (`S / A / B`), atau `max(riwayat)`.
- **Pencegahan Error:** Jika memakai `max(riwayat)`, pastikan `len(riwayat) > 0` agar tidak `ValueError` pada list kosong.

---

### 2.8 Langkah 7 — Anti-Crash Input, Komentar `#`, & Audit 10 Syarat PDF
| No | Syarat (Sesuai PDF) | Kriteria Lolos Audit (Sah) | Jebakan yang Harus Dicek Guru |
| :---: | :--- | :--- | :--- |
| **1** | `input()` | Dipakai bertanya & jawabannya memengaruhi alur program. | Ada `input()` tapi nilainya tidak dipakai. |
| **2** | Variabel | Menyimpan & berubah nilainya (`skor += ...`, `nyawa -= 1`). | Variabel statis tidak pernah berubah. |
| **3** | `list` atau `set` | Menyimpan ≥ 2 item dan aktif diakses/diacak/diulang. | List dibuat di atas tapi tidak pernah dipakai. |
| **4** | Fungsi `def` | Didefinisikan **DAN dipanggil** (`nama_fungsi(...)`). | Membuat `def` tapi lupa memanggilnya. |
| **5** | `if, elif, else` | Percabangan lengkap di dalam loop atau penutup. | Hanya pakai `if` tunggal. |
| **6** | Loop (`for`/`while`) | Mengulang aksi nyata dan bisa berhenti normal. | *Infinite loop* tanpa `break`/pengubah kondisi. |
| **7** | Poin / level / pesan seru | Skor, nyawa, level, atau umpan balik kreatif. | Output terlalu datar tanpa feedback. |
| **8** | Bebas error | Tahan spasi/kapital (`.strip().lower()`) & angka (`.isdigit()`). | Crash `ValueError` saat input huruf ke `int()`. |
| **9** | Komentar `#` | Menjelaskan tujuan proyek, `def`, loop, dan penutup. | Tidak ada komentar `#` sama sekali. |
| **10** | Video demo 1–2 menit | Menunjukkan program berjalan + suara penjelasan pembuat. | Hanya merekam layar diam tanpa penjelasan. |

---

### 2.9 Panduan Teknis Video Demo (1–2 Menit) & Cadangan Darurat Guru
- **Struktur Video Demo 1–2 Menit (Total ~90 detik):**
  1. **00:00–00:20 (Hook & Ide):** Nama, judul proyek, dan 1 kalimat tujuan proyek (dari Langkah 0!).
  2. **00:20–01:10 (Live Demo):** Tekan **Run**, mainkan/gunakan proyek dari awal sampai layar penutup Langkah 6 muncul.
  3. **01:10–01:40 (Behind the Code):** Tunjuk 1 fungsi `def` atau `loop`/`list` di editor dan jelaskan cara kerjanya + 1 bug yang berhasil diperbaiki.
- **Alat Rekam di Kelas Offline:**
  - *HP berpasangan* (teman merekam layar laptop & suara pembuat proyek) atau *Screen Recorder Laptop* (`Win + G` di Windows). Jika kelas melarang HP, lakukan **Latihan Pitch 90 Detik** berpasangan di kelas lalu rekam video di rumah.
- **Cadangan Darurat Guru (`starter-projects/`):**
  - Di folder [starter-projects](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-06/starter-projects) tersimpan 3 file starter (`starter_01_monster_battle.py`, `starter_02_escape_room.py`, `starter_03_simulasi_tabungan.py`) **khusus sebagai jaring pengaman guru** — tidak dibagikan ke seluruh kelas, hanya diberikan apabila ada siswa yang hingga menit ke-35 benar-benar tertinggal dan tidak sanggup menyusun kerangka awal dari nol.

---

## 3. Persiapan Guru Sebelum Kelas
1. Siapkan tempat pengumpulan **Link Proyek & Video Demo** (Google Form / Padlet / Google Classroom).
2. Cetak [03-Worksheet-Siswa.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-06/03-Worksheet-Siswa.md) dan siapkan [04-Tantangan-Coding.md](file:///C:/Users/LENOVO/.gemini/antigravity/scratch/modul-python-holiday-smp3/Pertemuan-06/04-Tantangan-Coding.md) untuk diikuti siswa langkah demi langkah.
3. Siapkan *Holiday Program Certificate* dan apresiasi kecil untuk sesi Showcase.

---

## 4. Alur Mengajar Lengkap (90 Menit — Mandiri dalam 1 Hari!)

| Waktu | Durasi | Segmen & Slide | Aktivitas Kelas (2 Arah) |
| :--- | :---: | :--- | :--- |
| **00–05'** | 5' | Pembukaan (*Slide 1–2*) | Pengenalan misi hari ini: membangun **Final Project dari nol** memakai **7 Langkah ala Raspberry Pi** + 10 Syarat PDF. |
| **05–10'** | 5' | Langkah 0: Jangkar Proyek (*Slide 3*) | Siswa menulis **1 Kalimat Tujuan** di Worksheet & komentar baris atas. Guru cek cepat agar ide realistis dan tidak melenceng. |
| **10–14'** | 4' | Peta Arsitektur (*Slide 4*) | Guru menjelaskan urutan kode atas-ke-bawah (Data → `def` → Loop + `if` → Penutup) dan aturan **Tes Run tiap langkah**. |
| **14–66'** | 52' | **Guided Build 7 Langkah** (*Slide 5*) | Siswa membangun mandiri di `blank-python-starter` / Trinket:<br>• `14–22'`: Langkah 1 & 2 (`print`/`input`/variabel + `list`/`set` → Tes `len()`)<br>• `22–31'`: Langkah 3 (`def` + `return` → Tes panggil 1x)<br>• `31–48'`: Langkah 4 & 5 (`for`/`while` + `if/elif/else` → Tes menang/salah)<br>• `48–56'`: Langkah 6 (Layar Penutup & Predikat di luar loop)<br>• `56–66'`: Langkah 7 (`.strip().lower()`, `.isdigit()`, `# comments`, & **Save Link!**) |
| **66–76'** | 10' | **Video Demo / Latihan Pitch** (*Slide 6*) | Isi naskah singkat di Worksheet Bagian B, lalu berpasangan merekam video demo 1–2 menit (atau latihan pitch 90 detik). |
| **76–86'** | 10' | **Mini Showcase & Uji Teman** (*Slide 7*) | Tukar uji coba dengan teman sebangku + 3–4 relawan demo cepat di proyektor (2 menit/orang), sambil mengisi **Kartu Apresiasi** di Worksheet. |
| **86–90'** | 4' | Closing & Coolest Projects | Pastikan seluruh **Link Proyek** terkumpul, bagikan sertifikat, dan jelaskan peluang showcase **Coolest Projects Indonesia 2026**! |

---

## 5. Rubrik Penilaian & Troubleshooting Cepat

### Rubrik Penilaian Ringkas
- **Tuntas / Siap Showcase (3):** Memenuhi seluruh **9 syarat kode PDF** + video demo 1–2 menit jelas; input tahan `.strip().lower()` / `.isdigit()`; kode orisinal sesuai Jangkar Langkah 0.
- **Berkembang (2):** Memenuhi 6–8 syarat kode; program utama berjalan lancar meski belum semua error input ditangani.
- **Perlu Bimbingan (1):** Memenuhi ≤ 5 syarat atau masih mengalami error saat demo.

### Troubleshooting Kilat Selama Kelas
- **`UnboundLocalError` di dalam `def`:** Jangan ubah variabel luar di dalam `def`; gunakan `return` dan ubah variabel di dalam loop.
- **`NameError` memanggil fungsi:** Pindahkan blok `def` ke atas sebelum Loop utama.
- **`len(list)` kurang dari jumlah kata:** Ada tanda koma `,` yang terlewat di antara 2 string di dalam list.
- **Layar penutup muncul terus tiap putaran:** Baris penutup masih menjorok 1 `Tab` di dalam loop; sejajarkan kembali ke margin kiri.
- **Kode tiba-tiba rusak di Langkah 7:** Tekan `Ctrl + Z` (*Undo*) beberapa kali sampai kembali ke kondisi stabil Langkah 6, lalu perbaiki satu baris demi satu baris.
