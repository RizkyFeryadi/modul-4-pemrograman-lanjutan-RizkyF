# Modul 4 - Modul dan Pustaka Python

Halo! Repository ini berisi contoh dan latihan Python dari Modul 4 praktikum Pemrograman Dasar Lanjutan. Materi utamanya adalah cara menggunakan modul dan paket agar kita bisa memakai kembali kode yang sudah tersedia.

## Materi yang dipelajari

- Mengenal beberapa tipe data dasar Python.
- Mengimpor modul bawaan, seperti `math` dan `datetime`.
- Menggunakan alias, yaitu nama singkat untuk modul.
- Membuat dan menggunakan modul serta paket sendiri.
- Menginstal dan memakai paket tambahan dengan `pip`.
- Mengirim HTTP request sederhana menggunakan paket `requests`.

## Daftar file

| File | Isi |
| --- | --- |
| `ContohTipeData.py` | Contoh tipe data `int`, `float`, `str`, dan `bool`. |
| `AliasingModul.py` | Contoh memberi nama singkat `m` untuk modul `matematika`. |
| `matematika.py` | Modul buatan sendiri yang berisi fungsi tambah, kurang, kali, dan bagi. |
| `main.py` | Program kalkulator sederhana yang menggunakan fungsi dari `matematika.py`. |
| `ImportModul_BuiltIn.py` | Contoh memakai modul bawaan `math` untuk menghitung akar kuadrat. |
| `ImportModul_math.py` | Contoh beberapa fungsi dari modul `math`, seperti akar kuadrat, pangkat, sinus, kosinus, dan logaritma. |
| `PaketModulBawaan.py` | Contoh menggunakan modul bawaan `math` dan `datetime` dalam satu program. |
| `LatihanImportMath.py` | Latihan menghitung akar kuadrat, sinus, dan faktorial dengan `math`. |
| `LatihanImportDateTime.py` | Latihan membaca tanggal/waktu dan menghitung selisih hari. |
| `expl.py` | Contoh menghitung akar kuadrat dengan metode Newton-Raphson. |
| `InstalPaketPIP.py` | Contoh memakai paket tambahan `requests` untuk mengirim request ke API GitHub. |
| `TestRequest.py` | Contoh mengirim HTTP request ke situs web dan membaca hasilnya. |
| `my_package/` | Paket Python buatan sendiri, berisi fungsi sapaan di `modul1.py`. |
| `main_package.py` | Contoh mengimpor dan menjalankan fungsi dari `my_package`. |

## Yang perlu disiapkan

- Python 3 sudah terpasang.
- Koneksi internet diperlukan untuk menjalankan contoh yang mengirim request ke situs web.
- Paket `requests` diperlukan untuk `InstalPaketPIP.py` dan `TestRequest.py`.

Instal paket `requests` dari terminal:

```bash
python -m pip install requests
```

Jika perintah `python` tidak dikenali di Windows, coba gunakan `py`:

```bash
py -m pip install requests
```

## Cara menjalankan

Buka terminal di folder project, lalu jalankan salah satu file. Contohnya:

```bash
python AliasingModul.py
```

Atau di Windows:

```bash
py AliasingModul.py
```

File latihan dijalankan satu per satu, misalnya `python main.py` atau `python LatihanImportMath.py`. Beberapa program akan meminta kita memasukkan angka atau tanggal melalui terminal.

## Istilah penting

- **Modul**: file Python yang dapat digunakan dari file Python lain.
- **Paket**: folder yang mengelompokkan beberapa modul Python.
- **`import`**: perintah untuk menggunakan modul atau paket.
- **Alias**: nama panggilan untuk modul, misalnya `import matematika as m`.
- **`pip`**: alat untuk memasang paket Python tambahan.

Repository ini adalah bahan belajar. Cobalah jalankan setiap file, ubah inputnya, dan amati hasilnya agar konsepnya lebih mudah dipahami.
