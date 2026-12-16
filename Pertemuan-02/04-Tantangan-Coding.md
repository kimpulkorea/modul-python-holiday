# Tantangan Coding — Pertemuan 2
**Editor:** `https://editor.raspberrypi.org/en/projects/blank-python-starter` (atau Trinket Python 3)

---

## Level 1 — Warm-Up: Pengelola Playlist / Makanan Favorit
**Misi:**
1. Buat sebuah `list` berisi **3 lagu atau makanan favoritmu**.
2. Minta pengguna menambahkan **1 item baru** lewat `input()`, lalu masukkan ke list dengan `.append()`.
3. Tampilkan **item pertama** (`[0]`), **item terakhir** (`[-1]`), dan **jumlah total item** menggunakan `len()`.
4. Gabungkan seluruh isi list menjadi 1 baris teks keren dengan `" -> ".join(...)`.

---

## Level 2 — Core Challenge: Pilih Salah Satu Proyek Mini!

### Pilihan A: Random Squad / Tugas Picker
**Misi:**
1. Tambahkan `import random` di baris paling atas.
2. Buat fungsi `def pilih_ketua(daftar):` yang mengembalikan (`return`) 1 nama secara acak menggunakan `random.choice(daftar)`.
3. Minta pengguna mengetik daftar nama teman yang dipisahkan koma (misal: `Raka,Sinta,Bima,Dina`), lalu pecah menjadi list dengan `.split(",")`.
4. Panggil fungsimu untuk menentukan **Ketua Tim** dan tulis minimal **2 `# komentar`** penjelas!

### Pilihan B: Encoder Pesan Rahasia Sederhana
**Misi:**
1. Buat fungsi `def rahasiakan(pesan):` yang mengubah teks menjadi list kata dengan `.split(" ")`, membalik urutan kata atau membalik hurufnya (`[::-1]`), lalu menggabungkannya kembali dengan `"#".join(...)` dan me-`return` hasilnya.
2. Minta 1 kalimat rahasia dari pengguna lewat `input()`, lalu tampilkan hasil enkripsinya!

---

## Level 3 — Boss Challenge: Pembersih Daftar Tamu Anti-Kembar
**Misi:**
1. Buat fungsi `def bersihkan_daftar(teks_nama):` yang menerima input daftar nama dipisah koma (misal `"Ani,Budi,Ani,Cici,Budi"`).
2. Di dalam fungsi, pecah dengan `.split(",")`, lalu ubah ke **`set()`** agar nama yang kembar otomatis hilang!
3. Kembalikan (`return`) jumlah tamu yang unik dan daftar namanya.
4. Uji apakah benar `"Ani,Budi,Ani,Cici,Budi"` menghasilkan **3 orang unik**!
