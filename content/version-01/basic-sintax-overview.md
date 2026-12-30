---
date: "2026-12-27T19:00:00+10:00"
title: "Basic syntax overview"
group: "Perl"
sorts: 1
terms: "scripting languange"
owner: istighfarini
description: "Penjelasan mengenai dasar sintaks Perl, termasuk penulisan pernyataan, komentar, penggunaan spasi, tanda kutip, dan fungsi."
---

## General
Sintaks dasar Perl merupakan aturan penulisan yang digunakan ketika membuat program. Program Perl terdiri dari satu atau lebih pernyataan yang ditulis secara langsung di dalam skrip. Perl tidak mengharuskan program memiliki fungsi utama seperti main() pada beberapa bahasa pemrograman lainnya. Setiap pernyataan dalam Perl diakhiri dengan tanda titik koma (;), tanda ini digunakan untuk menunjukkan bahwa suatu pernyataan telah selesai. Selain itu, Perl menggunakan tanda pagar (#) untuk membuat komentar. Komentar dimulai dari tanda tersebut dan berlaku sampai akhir baris. Penggunaan spasi atau baris kosong pada umumnya tidak memengaruhi jalannya program. Namun, aturan tersebut berbeda ketika spasi atau pergantian baris berada di dalam teks yang diapit tanda kutip karena bagian tersebut akan dianggap sebagai isi teks.
Perl dapat menggunakan tanda kutip tunggal maupun ganda untuk menuliskan teks. Perbedaannya adalah tanda kutip ganda dapat melakukan interpolasi variabel dan karakter khusus, seperti \n untuk membuat baris baru. Sementara itu, tanda kutip tunggal menampilkan isi teks secara literal. Angka juga dapat ditulis secara langsung tanpa tanda kutip. Dalam penulisan fungsi, tanda kurung dapat digunakan atau tidak digunakan sesuai kebutuhan. Tanda kurung hanya diperlukan pada keadaan tertentu untuk memperjelas urutan pengolahan.

## Attribute
- Satu atau lebih statement tanpa function `main()`.
- Pemisah akhir statement: `;`.
- Comment: `#` sampai akhir baris.
- Whitespace diabaikan di luar quoted strings.
- Double quotes meng-interpolate variable dan `\n`; single quotes literal.
- Parentheses pada arguments milik functions opsional.

## Example
###  code snipet 1 (pernyataan perl diakhiri dengan titik koma)
 ```
 print "Hello, world";
```
###  code snipet 2 (Komentar diawali dengan simbol pagar (#) dan berlanjut hingga akhir baris)
# This is a comment

###  code snipet 3 (Spasi kosong tidak relevan)
```
print
    "Hello, world"
    ;
```
###  code snipet 4 (Tanda kutip ganda atau tanda kutip tunggal dapat digunakan di sekitar string literal)
```
print "Hello, world";
print 'Hello, world'; 
```
###  code snipet 5 (Angka tidak perlu diberi tanda kutip)
```
print 42;
```
## Security and Privacy
```
Dokumentasi sumber tidak membahas keamanan dan privasi sebagai pembahasan khusus pada materi sintaks dasar.
```
## Technical Summary
Sintaks dasar Perl mengatur penulisan pernyataan, komentar, teks, angka, spasi, dan penggunaan tanda kurung. Aturan tersebut menjadi dasar dalam menyusun program Perl.

## Spesifications
- Setiap pernyataan diakhiri dengan ;.
- Komentar diawali dengan #.
- Tanda kutip tunggal dan ganda dapat digunakan untuk teks.
- Interpolasi variabel dan karakter khusus berlaku pada tanda kutip ganda.
- Angka tidak memerlukan tanda kutip.

## Compability
Dokumentasi sumber tidak memberikan informasi khusus mengenai kompatibilitas versi Perl pada materi ini.

## Reference
Perl Documentation. (n.d.). perlintro – A brief introduction and overview of Perl. https://perldoc.perl.org/perlintro
