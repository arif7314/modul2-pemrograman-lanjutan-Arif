# Modul 2: Manipulasi String dengan Python

Selamat datang! Folder ini berisi contoh dan latihan dari Modul 2 praktikum
Pemrograman Dasar Lanjutan. Materi utamanya adalah **string**, yaitu data yang
digunakan untuk menyimpan teks di Python.

## Tujuan belajar

Setelah mempelajari contoh-contoh di folder ini, kamu diharapkan dapat:

- membuat dan menampilkan string;
- menggabungkan, mengulang, dan mengambil sebagian teks;
- memeriksa isi, panjang, awalan, dan akhiran string;
- mengubah huruf besar/kecil, mencari, menghitung, serta mengganti teks;
- memecah kalimat menjadi kata dan menggabungkannya kembali;
- menyisipkan nilai variabel ke dalam teks menggunakan format string.

## Persiapan

1. Pasang Python 3 di komputer.
2. Buka folder project ini di Visual Studio Code atau terminal.
3. Jalankan salah satu file Python, misalnya:

   ```bash
   python String.py
   ```

   Jika perintah `python` tidak dikenali di Windows, coba:

   ```bash
   py String.py
   ```

File latihan dan aplikasi meminta masukan melalui terminal. Jalankan dari
terminal agar kamu bisa mengetik jawabannya.

## Isi folder

### Contoh dasar dan rangkuman

- `String.py`: contoh string sederhana.
- `ManipulasiString.py`: rangkuman berbagai operasi dan metode string.
- `StringEscape.py`: karakter khusus seperti baris baru (`\n`) dan tab (`\t`).
- `StringIn.py`: memeriksa apakah teks mengandung karakter atau kata tertentu.
- `StringSlicing.py`: mengambil bagian tertentu dari string.
- `StringLEN.py`: menghitung jumlah karakter dengan `len()`.

### Menggabungkan dan memformat teks

- `StringCombine.py` dan `StringPerkalian.py`: menyambung dan mengulang string.
- `StringF-Strings.py`, `StringFormat.py`, dan
  `StringFormatSpecifiers.py`: beberapa cara memasukkan nilai variabel ke teks.
- `StringSplitJoin.py`: memecah kalimat dengan `split()` dan menyatukannya
  kembali dengan `join()`.

### Metode string lainnya

- `StringStartswith.py` dan `StringEndswith.py`: memeriksa awal dan akhir teks.
- `StringUpperCase.py`, `StringLowerCase.py`, dan `StringReverseCase.py`:
  mengubah kapitalisasi huruf.
- `StringFind.py`, `StringCount.py`, dan `StringReplace.py`: mencari,
  menghitung, dan mengganti teks.
- `StringStrip.py`: menghapus spasi di awal atau akhir teks.

### Latihan dan contoh aplikasi

- `Latihan1.py` sampai `Latihan6.py`: latihan menggunakan input dan operasi
  string.
- `RegisterApps.py`: contoh sederhana yang menggabungkan beberapa materi,
  seperti membersihkan input, memeriksa panjang teks, dan memakai f-string.

## Konsep penting

String dapat ditulis dengan tanda kutip tunggal atau ganda:

```python
nama = "Python"
pesan = 'Halo!'
```

Indeks karakter dimulai dari `0`. Pada slicing `teks[awal:akhir]`, karakter
pada posisi `akhir` **tidak ikut diambil**:

```python
teks = "Python"
print(teks[0:3])  # Pyt
```

Contoh metode yang sering digunakan:

```python
kalimat = "Belajar Python"
print("Python" in kalimat)             # True
print(kalimat.lower())                 # belajar python
print(kalimat.replace("Python", "teks"))  # Belajar teks
```

Metode seperti `lower()` dan `replace()` menghasilkan string baru; nilai string
asal tidak berubah dengan sendirinya.

## Urutan belajar

1. Mulai dari `String.py` dan `ManipulasiString.py`.
2. Coba contoh operasi satu per satu, seperti `StringSlicing.py`,
   `StringIn.py`, dan `StringSplitJoin.py`.
3. Jalankan `Latihan1.py` sampai `Latihan6.py`, lalu ubah input untuk melihat
   hasil yang berbeda.
4. Pelajari `RegisterApps.py` untuk melihat beberapa konsep dipakai bersama.

## Catatan

`RegisterApps.py` hanya contoh latihan. Program tersebut tidak benar-benar
menyimpan password dengan aman. Jangan masukkan password sungguhan saat
mencobanya.
