---
date: "2026-12-27T19:00:00+10:00"
title: "Builtin operators and functions"
group: "Perl"
sorts: 12
terms: "perl, builtin functions, operators"
owner: "istighfarini"
description: "Penjelasan mengenai fungsi bawaan dan operator yang tersedia dalam bahasa pemrograman Perl."
---

## General
Perl menyediakan berbagai fungsi bawaan (builtin functions) yang dapat digunakan untuk membantu menjalankan perintah dalam program. Beberapa fungsi yang telah diperkenalkan dalam dokumentasi sebelumnya adalah print, sort, dan reverse.
daftar fungsi bawaan Perl tersedia pada bagian awal dokumentasi perlfunc. Untuk mengetahui penjelasan suatu fungsi secara lebih terperinci, pengguna dapat menggunakan perintah perldoc -f yang diikuti nama fungsi yang ingin dicari.
Selain fungsi bawaan, Perl juga memiliki operator yang digunakan untuk melakukan berbagai operasi. Dokumentasi menyebutkan bahwa pembahasan lengkap mengenai operator terdapat dalam dokumentasi perlop. Beberapa operator yang diperkenalkan dalam materi ini meliputi operator aritmetika dan operator perbandingan numerik.
Operator aritmetika digunakan untuk melakukan operasi hitung, sedangkan operator perbandingan numerik digunakan untuk membandingkan dua nilai angka. Kedua kelompok operator tersebut menjadi bagian dari operator yang umum digunakan dalam Perl.

## Attribute
- Perl memiliki berbagai fungsi bawaan.
- Fungsi yang disebutkan meliputi print, sort, dan reverse.
- Daftar fungsi dapat ditemukan dalam dokumentasi perlfunc.
- perldoc -f digunakan untuk mencari penjelasan fungsi.
- Operator Perl dijelaskan lebih lengkap dalam perlop.
- Operator yang diperkenalkan mencakup aritmetika dan perbandingan numerik.

## Example
###  code snipet 1 (fungsi print)
print "Hello, world";

###  code snipet 2 (fungsi sort)
my @sorted = sort @animals;

###  code snipet 3 (fungsi reserve)
my @backwards = reverse @numbers;

###  code snipet 4 (mencari dokumentasi fungsi)
perldoc -f print

###  code snipet 5 (penggunaan fungsi bawaan)
my @animals = ("cat", "dog", "rabbit");
my @sorted = sort @animals;

print @sorted;

## Security and Privacy
Dokumentasi sumber tidak membahas keamanan dan privasi secara khusus pada materi fungsi bawaan dan operator.

## Technical Summary
Perl menyediakan fungsi bawaan dan operator untuk membantu menjalankan berbagai operasi dalam program. Fungsi yang diperkenalkan meliputi print, sort, dan reverse, sedangkan penjelasan lengkap mengenai fungsi dan operator tersedia dalam dokumentasi Perl lainnya.

## Spesifications
- Fungsi bawaan: print, sort, dan reverse.
- Dokumentasi fungsi: perlfunc.
- Perintah pencarian fungsi: perldoc -f functionname.
- Dokumentasi operator: perlop.
- Kelompok operator yang diperkenalkan: aritmetika dan perbandingan numerik.

## Compability
Dokumentasi sumber tidak memberikan informasi khusus mengenai kompatibilitas versi Perl pada materi ini.

## Reference
Perl Documentation. (n.d.). perlintro – A brief introduction and overview of Perl. https://perldoc.perl.org/perlintro
