---
date: "2026-12-27T19:00:00+10:00"
title: "Conditional and looping constructs"
group: "Perl"
sorts: 7
terms: "perl, conditional, looping constructs"
owner: "istighfarini"
description: "Penjelasan mengenai struktur kondisi dan perulangan yang digunakan dalam pemrograman Perl."
---

## General
Perl menyediakan berbagai bentuk struktur kondisi dan perulangan yang digunakan untuk mengatur jalannya program. Struktur kondisi digunakan untuk menentukan tindakan berdasarkan suatu kondisi, sedangkan struktur perulangan digunakan untuk menjalankan pernyataan secara berulang. Kondisi dalam Perl dapat berupa ekspresi Perl apa pun. Dalam penggunaannya, kondisi sering berkaitan dengan operator perbandingan dan logika. Operator tersebut membantu menentukan apakah suatu kondisi terpenuhi atau tidak.
Perl memiliki beberapa bentuk struktur kondisi dan perulangan, yaitu if, unless, while, until, for, dan foreach. Struktur if digunakan untuk menjalankan pernyataan berdasarkan kondisi. unless merupakan bentuk negatif dari if. Sementara itu, while dan until digunakan untuk melakukan perulangan berdasarkan kondisi. Perl juga menyediakan perulangan for yang memiliki bentuk seperti pada bahasa C.
  
## Attribute
- Digunakan untuk mengatur jalannya program.
- Kondisi dapat berupa ekspresi Perl.
- Berkaitan dengan operator perbandingan dan logika.
- if dan unless digunakan untuk kondisi.
- while dan until digunakan untuk perulangan.
- for menggunakan bentuk perulangan seperti bahasa C.
- foreach digunakan untuk membaca daftar nilai.
  
## Example

###  code snipet 1 (struktur if)
if ( condition ) {
    ...
}

###  code snipet 2 (struktur unless)
unless ( condition ) {
    ...
}

###  code snipet 3 (struktur while)
while ( condition ) {
    ...
}

###  code snipet 4 (struktur until)
until ( condition ) {
    ...
}

###  code snipet 5 (struktur foreach)
foreach (@array) {
    print "This element is $_\n";
}

## Security and Privacy
Dokumentasi sumber tidak membahas keamanan dan privasi secara khusus pada struktur kondisi dan perulangan.

## Technical Summary
Conditional and looping constructs merupakan struktur yang mengatur jalannya program berdasarkan kondisi atau perulangan. Perl menyediakan beberapa bentuk, seperti if, unless, while, until, for, dan foreach.

## Spesifications
- Kondisi dapat berupa ekspresi Perl.
- Struktur kondisi: if dan unless.
- Struktur perulangan: while, until, for, dan foreach.
- Operator perbandingan dan logika dapat digunakan dalam kondisi.
- foreach merupakan sinonim dari for.

## Compability
Dokumentasi sumber tidak memberikan informasi khusus mengenai kompatibilitas versi Perl pada materi ini.

## Reference
Perl Documentation. (n.d.). perlintro – A brief introduction and overview of Perl. https://perldoc.perl.org/perlintro
