---
date: "2026-12-27T19:00:00+10:00"
title: "Conditional and looping constructs - while"
group: "Perl"
sorts: 9
terms: "perl, looping, while"
owner: "istighfarini"
description: "Penjelasan mengenai perulangan menggunakan while dan until berdasarkan kondisi tertentu."
---

## General
while merupakan struktur perulangan dalam Perl yang digunakan untuk menjalankan suatu kelompok pernyataan selama kondisi yang ditentukan terpenuhi. Kondisi dituliskan di dalam tanda kurung, sedangkan pernyataan yang akan diulang ditempatkan di dalam tanda kurung kurawal.
Perl juga menyediakan bentuk negatif dari while, yaitu until. Bentuk tersebut digunakan untuk menjalankan perulangan dengan kondisi yang berlawanan. Selain itu, Perl memungkinkan penggunaan while dalam bentuk post-condition, yaitu kondisi dituliskan setelah pernyataan yang akan dijalankan.
  
## Attribute
- Merupakan struktur perulangan.
- Menggunakan kata kunci while.
- Kondisi dituliskan di dalam tanda kurung.
- Pernyataan perulangan ditempatkan di dalam {}.
- Memiliki bentuk negatif, yaitu until.
- Mendukung bentuk post-condition.
- Perulangan dapat berlangsung terus-menerus apabila kondisinya selalu terpenuhi.
  
## Example
###  code snipet 1 (bentuk dasar while)
while ( condition ) {
    ...
}

###  code snipet 2 (bentuk until)
until ( condition ) {
    ...
}

###  code snipet 3 (while dalam bentuk post condition)
print "LA LA LA\n" while 1;

###  code snipet 4 (penggunaan while)
  my $condition = 1;

while ($condition) {
    print "Perl\n";
    $condition = 0;
}

###  code snipet 5 (penggunaan until)
my $condition = 0;

until ($condition) {
    print "Perl\n";
    $condition = 1;
}

## Security and Privacy
Dokumentasi sumber tidak membahas keamanan dan privasi secara khusus pada materi while.

## Technical Summary
while merupakan struktur perulangan yang menjalankan pernyataan berdasarkan kondisi. Perl juga menyediakan until sebagai bentuk negatif dan mendukung penulisan kondisi setelah pernyataan melalui post-condition.

## Spesifications

- Kata kunci: while.
- Bentuk negatif: until.
- Kondisi dituliskan dalam tanda kurung ().
- Blok perulangan menggunakan {}.
- Post-condition dapat ditulis setelah pernyataan.

## Compability
Dokumentasi sumber tidak memberikan informasi khusus mengenai kompatibilitas versi Perl pada materi ini.

## Reference
Perl Documentation. (n.d.). perlintro – A brief introduction and overview of Perl. https://perldoc.perl.org/perlintro
