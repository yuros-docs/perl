---
date: "2026-12-27T19:00:00+10:00"
title: "Perl variable types - Scalars"
group: "Perl"
sorts: 3
terms: "perl, variables, scalars"
owner: "istighfarini"
description: "Penjelasan mengenai scalar sebagai variabel yang menyimpan satu nilai berupa teks maupun angka."
---

## General
Scalar merupakan salah satu jenis variabel dalam Perl yang digunakan untuk menyimpan satu nilai. Variabel scalar menggunakan tanda dolar ($) sebagai sigil. Nilai yang disimpan dalam scalar dapat berupa teks (string), bilangan bulat (integer), maupun bilangan desimal (floating point).
Perl dapat melakukan konversi antara nilai-nilai tersebut secara otomatis sesuai kebutuhan program. Variabel scalar pertama kali digunakan dengan mendeklarasikannya menggunakan kata kunci my. Penggunaan my merupakan salah satu persyaratan ketika program menggunakan use strict;.
Nilai scalar dapat digunakan dalam pernyataan print untuk menampilkan isi variabel. Variabel juga dapat dimasukkan ke dalam teks yang menggunakan tanda kutip ganda sehingga nilainya ditampilkan melalui proses interpolasi.
Perl juga memiliki beberapa scalar khusus yang menggunakan nama pendek, seperti tanda baca atau angka. Salah satu scalar khusus yang perlu diketahui adalah $_. Variabel ini disebut sebagai default variable karena digunakan sebagai argumen bawaan oleh sejumlah fungsi dan dapat diatur secara otomatis oleh konstruksi perulangan tertentu.

## Attribute
- Scalar menyimpan satu nilai.
- Menggunakan sigil $.
- Nilainya dapat berupa string, integer, atau floating point.
- Menggunakan my untuk deklarasi pertama.
- Nilai scalar dapat ditampilkan menggunakan print.
- Dapat digunakan dalam interpolasi teks.
- $_ merupakan salah satu scalar khusus.

## Example
###  code snipet 1 (scalar berisi teks)
my $animal = "cat";

###  code snipet 2 (scalar berisi angka)
my $answer = 30;

###  code snipet 3 (menampilkan isi scalar)
print $animal;

###  code snipet 4 (interpolasi scalar)
print "The animal is $animal\n";

###  code snipet 5 

## Security and Privacy
Dokumentasi sumber tidak membahas keamanan dan privasi secara khusus pada materi scalar.

## Technical Summary
Scalar merupakan variabel yang menyimpan satu nilai. Scalar menggunakan tanda $, dapat berisi teks atau angka, dan dapat digunakan dalam pernyataan untuk menampilkan maupun mengolah nilai.

## Spesifications
- Sigil: $.
- Deklarasi pertama menggunakan my.
- Tipe nilai: string, integer, dan floating point.
- Scalar khusus yang diperkenalkan: $_.
- Nilai scalar dapat digunakan dalam print.

## Compability
Dokumentasi sumber tidak memberikan informasi khusus mengenai kompatibilitas versi Perl pada materi ini.

## Reference
Perl Documentation. (n.d.). perlintro – A brief introduction and overview of Perl. https://perldoc.perl.org/perlintro
