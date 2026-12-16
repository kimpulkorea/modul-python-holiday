# Panduan Polishing & Tantangan Terakhir — Pertemuan 5
**Misi Utama:** Mengubah Draft Hari 4 menjadi **Final Project Siap Showcase** yang bersih, tahan banting, dan memenuhi 100% syarat!

---

## Tahap 1 — Tambal Syarat yang Masih Kurang
Cek kembali kodemu:
- **Belum pakai `list`?**  
  Tambahkan `list` untuk menyimpan riwayat skor (`riwayat = []`), daftar hadiah/pesan acak (`pesan_menang = ["Keren!", "Luar biasa!", "GG!"]`), atau daftar soal!
- **Belum pakai `def`?**  
  Bungkus bagian tampilan judul (`def tampilkan_menu():`) atau bagian perhitungan skor (`def hitung_nilai(...):`) ke dalam fungsi `def`!
- **Belum ada `# comments`?**  
  Tambahkan komentar minimal di:
  1. Bagian atas file (judul proyek & nama pembuat)
  2. Di atas setiap fungsi `def`
  3. Di bagian logika `if/while` yang penting

---

## Tahap 2 — Polish Pengalaman Pengguna (UX Upgrade!)
Pilih minimal **2 peningkatan** ini agar programmu terasa jauh lebih seru saat dicoba teman dan juri:

1. **Header & Garis Pembatas Rapi:**
   ```python
   print("=" * 40)
   print("   SELAMAT DATANG DI PETUALANGAN PYTHON   ")
   print("=" * 40)
   ```
2. **Anti-Kesalahan Spasi & Huruf Kapital:**
   Tambahkan `.strip().lower()` pada setiap input teks pilihan:
   ```python
   pilihan = input("Pilih (batu/gunting/kertas): ").strip().lower()
   ```
3. **Penanganan Pilihan Tidak Dikenal:**
   Di blok `else:` terakhir pada menu/pilihan, tampilkan pesan ramah seperti:
   ```python
   else:
       print("Ups, pilihan tidak dikenal! Coba ketik ulang ya.")
   ```
4. **Ringkasan Akhir Program (Summary):**
   Sebelum program berakhir, tampilkan rekap hasil pengguna (total skor, jumlah ronde dimainkan, atau rank akhir yang diraih!).

---

## Tahap 3 — Misi Video Demo (1–2 Menit)
Sesuai syarat proyek akhir, siapkan video singkat (1–2 menit) yang memperlihatkan:
1. **Wajah/suaramu** memperkenalkan nama & judul proyek.
2. **Layar editor** saat program di-**Run** dan dimainkan/digunakan dari awal sampai akhir.
3. **Penjelasan singkat 1 bagian kode** (tunjuk fungsi `def` atau `loop` yang kamu buat) dan simpan link proyekmu bersama video tersebut!
