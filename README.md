# Modul 4 - Pemrograman Dasar Lanjutan

Kumpulan program praktikum Python untuk mempelajari modul, paket, tipe data,
fungsi matematika, tanggal dan waktu, serta penggunaan paket eksternal.

## Tujuan Pembelajaran

- Mengenal tipe data dasar Python.
- Mengimpor dan menggunakan modul dari pustaka standar Python.
- Membuat fungsi dan modul sendiri, lalu menggunakannya dari file lain.
- Memahami paket Python sederhana.
- Menerima input pengguna dan menangani kesalahan input.
- Mengirim HTTP request sederhana menggunakan paket `requests`.

## Daftar Program

| File | Materi |
| --- | --- |
| `ContohTipeData.py` | Contoh tipe data integer, float, string, dan boolean. |
| `matematika.py` | Fungsi penjumlahan, pengurangan, perkalian, dan pembagian. |
| `main.py` | Kalkulator interaktif yang menggunakan fungsi dari `matematika.py`. |
| `AliasingModul.py` | Mengimpor modul lokal dengan nama alias. |
| `ImportModul_math.py` | Contoh penggunaan akar kuadrat dari modul `math`. |
| `ImportModul_BuiltIn.py` | Contoh beberapa fungsi dan konstanta modul `math`. |
| `PaketModulBawaan.py` | Contoh penggunaan modul `math` dan `datetime`. |
| `LatihanImportMath.py` | Latihan akar kuadrat, sinus, dan faktorial. |
| `LatihanImportDateTime.py` | Menampilkan tanggal dan menghitung selisih hari. |
| `expl.py` | Contoh menghitung akar kuadrat dengan metode Newton–Raphson. |
| `my_package/` | Paket lokal yang berisi `modul1.py` dan `__init__.py`. |
| `main_package.py` | Mengimpor dan menjalankan fungsi dari `my_package`. |
| `InstalPaketPIP.py` | Contoh HTTP request ke GitHub API menggunakan `requests`. |
| `TestRequest.py` | Contoh HTTP request ke situs web menggunakan `requests`. |

## Persyaratan

- Python 3.
- Koneksi internet untuk menjalankan contoh HTTP request.
- Paket `requests` untuk `InstalPaketPIP.py` dan `TestRequest.py`.

Pasang `requests` dari terminal jika belum tersedia:

```bash
python -m pip install requests
```

`InstalPaketPIP.py` adalah contoh penggunaan paket `requests`; file tersebut
tidak memasang paket secara otomatis.

## Menjalankan Program

Buka terminal pada folder project, lalu jalankan file yang ingin dipelajari.
Contoh:

```bash
python main.py
```

Contoh lain:

```bash
python main_package.py
python LatihanImportMath.py
python LatihanImportDateTime.py
```

Program kalkulator dan latihan meminta input melalui terminal. Program
request memerlukan koneksi internet. Jalankan file secara terpisah agar mudah
memahami hasil setiap contoh.

## Catatan Belajar

- `import` digunakan untuk memakai modul. Contohnya, `import math` lalu
  `math.sqrt(16)` memanggil fungsi akar kuadrat.
- `def` membuat fungsi. Parameter menerima nilai, sedangkan `return`
  mengirimkan hasil kembali kepada pemanggil.
- `input()` menghasilkan teks. Gunakan `int()` atau `float()` jika nilai
  tersebut perlu diproses sebagai angka.
- `try` dan `except` dapat menangani kesalahan tertentu, seperti input yang
  bukan angka.
- Fungsi trigonometri pada `math` menggunakan radian. `math.radians()` dapat
  mengubah sudut dari derajat ke radian.
- `datetime` menyediakan tipe dan fungsi untuk tanggal serta waktu.
- Beberapa input tidak valid untuk operasi tertentu, misalnya bilangan negatif
  untuk akar kuadrat real atau faktorial negatif.

## Struktur Folder

```text
.
├── AliasingModul.py
├── ContohTipeData.py
├── ImportModul_BuiltIn.py
├── ImportModul_math.py
├── InstalPaketPIP.py
├── LatihanImportDateTime.py
├── LatihanImportMath.py
├── PaketModulBawaan.py
├── TestRequest.py
├── expl.py
├── main.py
├── main_package.py
├── matematika.py
└── my_package/
    ├── __init__.py
    └── modul1.py
```
