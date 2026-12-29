---
date: "2026-12-27T19:00:00+10:00"
title: "Perl variable types"
group: "Perl"
sorts: 2
terms: "perl, variables, variable types"
owner: "istighfarini"
description: "Penjelasan mengenai jenis variabel dalam Perl dan penggunaan simbol khusus atau sigil."
---

## General
Variabel dalam Perl merupakan tempat untuk menyimpan nilai yang digunakan dalam program. Setiap variabel Perl diawali dengan karakter khusus yang disebut sigil. Sigil menunjukkan jenis variabel yang sedang digunakan. Perl memiliki tiga jenis variabel utama, yaitu scalar, array, dan hash. Scalar digunakan untuk menyimpan satu nilai, array digunakan untuk menyimpan sekumpulan nilai yang tersusun dalam daftar, sedangkan hash digunakan untuk menyimpan pasangan kunci dan nilai (key/value pairs).
Setiap jenis variabel memiliki simbol yang berbeda. Scalar menggunakan tanda dolar ($), array menggunakan tanda at (@), dan hash menggunakan tanda persen (%). Perbedaan simbol tersebut membantu Perl mengenali jenis data yang sedang diakses. Selain ketiga jenis variabel tersebut, Perl juga memiliki referensi yang memungkinkan suatu variabel merujuk pada jenis data lainnya. Referensi merupakan nilai scalar yang dapat digunakan untuk membangun struktur data yang lebih kompleks, seperti daftar di dalam daftar atau hash di dalam hash.

## Attribute
- Variabel Perl diawali dengan sigil.
- $ digunakan untuk scalar.
- @ digunakan untuk array.
- % digunakan untuk hash.
- Scalar menyimpan satu nilai.
- Array menyimpan daftar nilai.
- Hash menyimpan pasangan kunci dan nilai.
- Referensi dapat digunakan untuk membangun struktur data yang lebih kompleks.

## Example
###  code snipet 1 (variabel scalar)
my $animal = "camel";

###  code snipet 2 (variabel array)
my @animals = ("camel", "llama", "owl");

###  code snipet 3 (variabel hash)
my %fruit_color = ("apple", "red", "banana", "yellow");

###  code snipet 4 (penggunaan tiga variabel)
my $name = "rudi";
my @animals = ("fish", "cat", "bird");
my %fruit_color = ("strawberry", "red");

###  code snipet 5 (penggunaan referensi untuk menyimpan struktur hash)
my $variables = {
    scalar => {
        description => "single item",
        sigil => '$',
    },
};

## Security and Privacy
Dokumentasi sumber tidak membahas keamanan dan privasi sebagai topik khusus pada jenis variabel.

## Technical Summary
Perl memiliki tiga jenis variabel utama, yaitu scalar, array, dan hash. Jenis variabel ditentukan melalui sigil yang digunakan pada nama variabel.

## Spesifications
Scalar ($): satu nilai.
Array (@): daftar nilai berurutan.
Hash (%): pasangan kunci–nilai.

## Compability
Dokumentasi sumber tidak memberikan informasi khusus mengenai kompatibilitas versi Perl pada materi ini.

## Reference
Perl Documentation. (n.d.). perlintro – A brief introduction and overview of Perl. https://perldoc.perl.org/perlintro
