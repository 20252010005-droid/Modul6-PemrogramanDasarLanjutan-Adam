# Modul 6 - Pemrograman Dasar Lanjutan

Kumpulan contoh program Python untuk mempelajari cara menyusun program dengan
pendekatan prosedural, fungsi, dan pemrograman berorientasi objek (OOP).
Contohnya menggunakan dua topik sederhana: menghitung luas segitiga dan
menghitung gaji karyawan.

## Isi folder

| File | Materi |
| --- | --- |
| [Prosedural.py](Prosedural.py) | Membuat fungsi yang meminta alas dan tinggi, menghitung luas, lalu menampilkan hasilnya. |
| [Fungsional.py](Fungsional.py) | Memisahkan proses input dan perhitungan; fungsi perhitungan menerima parameter dan mengembalikan hasil. |
| [OOP.py](OOP.py) | Membuat class `Segitiga` yang menyimpan ukuran dan menyediakan metode untuk menghitung luas. |
| [ProgramManajemenKaryawan.py](ProgramManajemenKaryawan.py) | Membuat objek karyawan dan menghitung gaji dengan bonus berdasarkan performa. |

## Konsep yang dipelajari

- **Variabel** menyimpan nilai, misalnya `alas`, `tinggi`, `nama`, dan `gaji`.
- **Fungsi** mengelompokkan instruksi agar bisa dipanggil saat diperlukan.
- **Parameter** adalah nilai yang diterima fungsi. Contohnya, `hitung_luas(alas, tinggi)`.
- **`return`** mengirimkan hasil dari fungsi agar dapat dipakai oleh bagian program lain.
- **`input()`** membaca masukan pengguna sebagai teks. `float()` atau `int()` mengubah teks tersebut menjadi angka.
- **Class** adalah cetak biru untuk membuat objek. **Objek** menyimpan data dan dapat menggunakan metode yang didefinisikan oleh class.
- **Atribut instance** menyimpan data milik masing-masing objek, sedangkan **atribut kelas** adalah data bersama yang didefinisikan pada class.
- **Kondisi `if`** memilih tindakan berdasarkan nilai benar (`True`) atau salah (`False`).

## Menjalankan program

Pastikan Python 3 sudah terpasang. Buka terminal, masuk ke folder project ini,
lalu jalankan salah satu file, misalnya:

```bash
python OOP.py
```

Jika perintah `python` tidak tersedia di Windows, coba:

```powershell
py OOP.py
```

Contoh yang meminta data akan menunggu masukan Anda di terminal. Jalankan file
lain dengan mengganti `OOP.py` menjadi nama file yang ingin dipelajari.

## Penjelasan tiap contoh

### `Prosedural.py`

Fungsi `hitung_luas()` meminta alas dan tinggi, mengubahnya menjadi `float`,
menghitung luas segitiga dengan rumus `0.5 * alas * tinggi`, lalu langsung
menampilkan hasilnya. Fungsi dipanggil dua kali, sehingga program meminta dua
pasang nilai.

### `Fungsional.py`

Fungsi `input_alas_dan_tinggi()` meminta dua ukuran dan mengembalikannya sebagai
sepasang nilai. Fungsi `hitung_luas(alas, tinggi)` menerima ukuran tersebut
sebagai parameter dan mengembalikan hasil dengan `return`. Karena hasil
dikembalikan, hasilnya bisa ditampilkan atau digunakan lagi.

Program lebih dulu menghitung luas untuk nilai tetap `5` dan `10` (hasilnya
`25.0`), lalu meminta nilai dari pengguna dan menghitungnya lagi.

### `OOP.py`

Class `Segitiga` memiliki atribut `alas` dan `tinggi`. Metode `get_luas()`
menggunakan atribut objek tersebut untuk menghitung luas. Program membuat dua
objek dengan ukuran berbeda, lalu memanggil metode masing-masing.

### `ProgramManajemenKaryawan.py`

Class `Karyawan` menyimpan nama, jabatan, dan gaji setiap karyawan. Atribut
kelas `bonus_tahunan` menetapkan bonus yang sama untuk semua karyawan. Metode
`total_gaji(performa_baik)` menambahkan bonus jika performa baik, dan jika
tidak, mengembalikan gaji pokok saja. Program membuat dua karyawan dan meminta
status performa masing-masing.

## Catatan masukan

- Alas dan tinggi harus dimasukkan sebagai angka, misalnya `5` atau `2.5`.
- Gaji pada contoh karyawan harus berupa bilangan bulat karena dibaca dengan
  `int()`, misalnya `5000000`.
- Jawaban performa yang dikenali sebagai baik adalah `yes` (huruf besar/kecil
  tidak berpengaruh). Jawaban lain dianggap bukan `yes`.

## Ide latihan

1. Ubah program prosedural agar fungsi mengembalikan luas menggunakan `return`.
2. Tambahkan metode pada class `Segitiga` untuk menampilkan ukuran dan luasnya.
3. Ubah nilai bonus tahunan, lalu amati perubahan total gaji.
4. Tambahkan karyawan ketiga dengan memanggil `buat_karyawan()` lagi.
