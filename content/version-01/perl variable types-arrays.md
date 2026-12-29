---
date: "2026-12-27T19:00:00+10:00"
title: "Perl variable types - Arrays"
group: "Perl"
sorts: 4
terms: "perl, variables, arrays"
owner: "istighfarini"
description: "Penjelasan mengenai array sebagai variabel yang menyimpan kumpulan nilai dan cara mengakses elemennya."
---

## General
Array merupakan jenis variabel Perl yang digunakan untuk menyimpan sekumpulan nilai dalam bentuk daftar. Array menggunakan tanda @ sebagai sigil. Setiap nilai yang terdapat di dalam array merupakan scalar, sehingga satu elemen array diakses menggunakan tanda $. Array menggunakan sistem indeks yang dimulai dari angka nol. Artinya, elemen pertama berada pada indeks 0, elemen kedua pada indeks 1, dan seterusnya. Untuk mengambil satu elemen, digunakan nama array yang diikuti indeks di dalam tanda kurung siku.
Perl menyediakan variabel khusus $#array untuk mengetahui indeks elemen terakhir dalam array. Apabila ingin mengetahui jumlah elemen, nama array dapat digunakan dalam konteks scalar. Perl juga memungkinkan pengambilan beberapa elemen sekaligus melalui array slice. Penggunaan @ pada array slice menunjukkan bahwa hasil yang diambil terdiri dari beberapa nilai. Array dapat diolah menggunakan fungsi sort untuk mengurutkan nilai dan reverse untuk membalik urutannya. Selain itu, Perl memiliki array khusus, yaitu @ARGV yang menyimpan argumen baris perintah untuk skrip dan @_ yang menyimpan argumen yang diberikan kepada subrutin.

## Attribute
- Array menyimpan kumpulan nilai dalam bentuk daftar.
- Menggunakan sigil @.
- Indeks dimulai dari angka nol.
- Elemen tunggal diakses menggunakan $.
- Elemen terakhir dapat diketahui melalui $#array.
- Beberapa elemen dapat diambil menggunakan array slice.
- sort digunakan untuk mengurutkan daftar.
- reverse digunakan untuk membalik urutan daftar.
- @ARGV dan @_ merupakan array khusus.

## Example
###  code snipet 1 (membuat array)
my @animals = ("rabbit", "turtle", "cat");

###  code snipet 2 (mengakses elemen array)
print $animals[0];
print $animals[1];

###  code snipet 3 (mengakses elemen terakhir)
print $mixed[$#mixed];

###  code snipet 4 (mengambil beberapa elemen)
@animals[0,1];
@animals[0..2];

###  code snipet 5 (mengurutkan dan membalikkan array)
my @sorted = sort @animals;
my @backwards = reverse @numbers;

## Security and Privacy
Dokumentasi sumber tidak membahas keamanan dan privasi secara khusus pada materi array.

## Technical Summary
Array merupakan variabel untuk menyimpan daftar nilai. Array menggunakan @, memiliki indeks yang dimulai dari nol, serta mendukung pengambilan satu atau beberapa elemen. Daftar array juga dapat diolah menggunakan sort dan reverse.

## Spesifications
- Sigil array: @.
- Sigil untuk mengakses satu elemen: $.
- Indeks pertama: 0.
- Indeks terakhir: $#array.
- Array slice digunakan untuk mengambil beberapa elemen.
- Array khusus: @ARGV dan @_.

## Compability
Dokumentasi sumber tidak memberikan informasi khusus mengenai kompatibilitas versi Perl pada materi ini.

## Reference
Perl Documentation. (n.d.). perlintro – A brief introduction and overview of Perl. https://perldoc.perl.org/perlintro
