---
date: "2026-12-27T19:00:00+10:00"
title: "Conditional and looping constructs - for"
group: "Perl"
sorts: 10
terms: "perl, looping, for loop"
owner: "istighfarini"
description: "Penjelasan mengenai penggunaan perulangan for untuk menjalankan perintah secara berulang."
---

## General
for merupakan salah satu struktur perulangan dalam Perl, bentuk penulisan for pada Perl sama seperti bentuk perulangan for pada bahasa C.
Perulangan ini menggunakan tiga bagian utama, yaitu bagian inisialisasi, kondisi, dan perubahan nilai. Ketiga bagian tersebut dituliskan di dalam tanda kurung setelah kata kunci for dan dipisahkan menggunakan titik koma.
Bagian inisialisasi digunakan untuk menentukan nilai awal. Bagian kondisi digunakan untuk menentukan apakah perulangan masih dijalankan, sedangkan bagian perubahan nilai digunakan untuk mengubah nilai pada setiap pengulangan.

## Attribute
- Merupakan struktur perulangan.
- Menggunakan kata kunci for.
- Bentuknya menyerupai perulangan for pada bahasa C.
- Memiliki bagian inisialisasi.
- Memiliki bagian kondisi.
- Memiliki bagian perubahan nilai.
- Menggunakan titik koma untuk memisahkan tiga bagian tersebut.
- Dokumentasi menyebutkan bahwa foreach lebih mudah digunakan untuk membaca daftar nilai.

## Example
###  code snipet 1 (bentuk dasar for)
for ($i = 0; $i <= $max; $i++) {
    ...
}

###  code snipet 2 (bagian inisialisasi)
for ($i = 1; $i <= $max; $i++) {
    ...
}

###  code snipet 3 

###  code snipet 4

###  code snipet 5

## Security and Privacy
Dokumentasi sumber tidak membahas keamanan dan privasi secara khusus pada materi for.

## Technical Summary
for merupakan struktur perulangan yang memiliki bagian inisialisasi, kondisi, dan perubahan nilai. Bentuknya menyerupai perulangan for pada bahasa C.

## Spesifications
- Kata kunci: for.
- Inisialisasi, kondisi, dan perubahan nilai ditulis dalam ().
- Ketiga bagian dipisahkan menggunakan ;.
- Blok perulangan menggunakan {}.
- foreach dijelaskan sebagai bentuk yang lebih mudah untuk membaca daftar nilai.

## Compability
Dokumentasi sumber tidak memberikan informasi khusus mengenai kompatibilitas versi Perl pada materi ini.

## Reference
Perl Documentation. (n.d.). perlintro – A brief introduction and overview of Perl. https://perldoc.perl.org/perlintro
