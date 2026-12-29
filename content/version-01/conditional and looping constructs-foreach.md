---
date: "2026-12-27T19:00:00+10:00"
title: "Conditional and looping constructs - foreach"
group: "Perl"
sorts: 11
terms: "perl, looping, foreach"
owner: "istighfarini"
description: "Penjelasan mengenai penggunaan foreach untuk membaca dan mengakses setiap elemen dalam daftar."
---

## General
foreach merupakan struktur perulangan dalam Perl yang digunakan untuk membaca atau memproses elemen-elemen dalam suatu daftar. foreach lebih mudah digunakan untuk membaca daftar nilai dibandingkan dengan perulangan for bergaya bahasa C.
Dalam penggunaannya, foreach dapat dituliskan dengan nama array yang akan dibaca. Setiap elemen dalam daftar dapat diakses menggunakan variabel bawaan $_. Variabel tersebut digunakan secara otomatis apabila nama variabel khusus tidak ditentukan.
Perl juga memungkinkan penggunaan foreach dalam bentuk post-condition, yaitu pernyataan dituliskan terlebih dahulu dan kata kunci foreach beserta daftar nilainya dituliskan setelahnya.
Selain menggunakan variabel bawaan $_, pengguna dapat membuat variabel sendiri menggunakan my. Dokumentasi memberikan contoh penggunaan foreach untuk membaca kunci hash dengan bantuan fungsi keys.

## Attribute
- Digunakan untuk membaca daftar nilai.
- Menggunakan kata kunci foreach.
- Dapat digunakan untuk membaca elemen array.
- Dapat menggunakan variabel bawaan $_.
- Dapat menggunakan variabel sendiri dengan my.
- Mendukung bentuk post-condition.
- Dapat digunakan bersama fungsi keys untuk membaca kunci hash.
- foreach merupakan sinonim dari for.
  
## Example
###  code snipet 1 (foreach pada array)
  foreach (@array) {
    print "This element is $_\n";
}

###  code snipet 2 (foreach dalam bentuk post condition)
print $list[$_] foreach 0 .. $max;

###  code snipet 3 (foreach menggunakan variabel sendiri)
foreach my $key (keys %hash) {
    print "The value of $key is $hash{$key}\n";
}

###  code snipet 4 (pengembangan foreach dengan daftar array)
my @animals = ("cat", "rabbit", "goldfish");

foreach (@animals) {
    print $_;
}

###  code snipet 5 

## Security and Privacy
Dokumentasi sumber tidak membahas keamanan dan privasi secara khusus pada materi foreach.

## Technical Summary
foreach merupakan struktur perulangan untuk membaca elemen dalam daftar. Struktur ini dapat menggunakan variabel bawaan $_ atau variabel sendiri yang dideklarasikan menggunakan my.

## Spesifications
- Dapat membaca elemen array.
- Variabel bawaan: $_.
- Variabel sendiri dapat dibuat menggunakan my.
- Dapat digunakan bersama keys.
- Merupakan sinonim dari for.

## Compability
Dokumentasi sumber tidak memberikan informasi khusus mengenai kompatibilitas versi Perl pada materi ini.

## Reference
Perl Documentation. (n.d.). perlintro – A brief introduction and overview of Perl. https://perldoc.perl.org/perlintro
