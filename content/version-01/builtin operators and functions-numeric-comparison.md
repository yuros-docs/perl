---
date: "2026-12-27T19:00:00+10:00"
title: "Builtin operators and functions - Numeric comparison"
group: "Perl"
sorts: 14
terms: "perl, builtin operators and functions, numeric comparison"
owner: "istighfarini"
description: "Penjelasan mengenai operator perbandingan numerik dalam Perl untuk membandingkan dua nilai angka."
---

## General
Numeric comparison merupakan kelompok operator dalam Perl yang digunakan untuk membandingkan nilai numerik. Operator ini membantu menentukan hubungan antara dua nilai angka, seperti apakah kedua nilai sama, berbeda, lebih kecil, atau lebih besar. Operator == digunakan untuk memeriksa kesamaan nilai, sedangkan != digunakan untuk memeriksa apakah dua nilai berbeda.
Operator < digunakan untuk menunjukkan bahwa suatu nilai lebih kecil daripada nilai lainnya. Operator > digunakan untuk menunjukkan bahwa suatu nilai lebih besar. Sementara itu, operator <= dan >= digunakan untuk membandingkan nilai yang lebih kecil atau sama dengan, serta lebih besar atau sama dengan.
Operator perbandingan numerik merupakan salah satu kelompok operator yang umum digunakan dalam Perl. Operator ini dapat digunakan dalam ekspresi kondisi, seperti pada struktur if dan perulangan.

## Attribute
- Digunakan untuk membandingkan nilai numerik.
- Termasuk dalam kelompok operator Perl.
- == digunakan untuk kesamaan.
- != digunakan untuk ketidaksamaan.
- < digunakan untuk membandingkan nilai lebih kecil.
- > digunakan untuk membandingkan nilai lebih besar.
- <= digunakan untuk nilai lebih kecil atau sama dengan.
- >= digunakan untuk nilai lebih besar atau sama dengan.
- Dapat digunakan dalam ekspresi kondisi.

## Example
###  code snipet 1 (operator sama dengan)
==

###  code snipet 2 (operator tidak sama dengan)
!=

###  code snipet 3 (operator lebih kecil dan lebih besar)
<
>

###  code snipet 4 (Operator lebih kecil atau sama dengan dan lebih besar atau sama dengan)
<=
>=

###  code snipet 5 (penggunaan operator perbandingan)
my $answer = 42;

if ($answer == 42) {
    print "Yow!";
}

## Security and Privacy
Dokumentasi sumber tidak membahas keamanan dan privasi secara khusus pada materi perbandingan numerik.

## Technical Summary
Numeric comparison merupakan kelompok operator yang digunakan untuk membandingkan nilai numerik. Perl menyediakan enam operator utama, yaitu ==, !=, <, >, <=, dan >=.

## Spesifications
- == : Sama dengan
- != : Tidak sama dengan
- < : Lebih kecil dari
- > : Lebih besar dari
- <= : Lebih kecil atau sama dengan
- >= : Lebih besar atau sama dengan

## Compability
Dokumentasi sumber tidak memberikan informasi khusus mengenai kompatibilitas versi Perl pada materi ini.

## Reference
Perl Documentation. (n.d.). perlintro – A brief introduction and overview of Perl. https://perldoc.perl.org/perlintro
