---
date: "2026-12-27T19:00:00+10:00"
title: "Conditional and looping constructs - if"
group: "Perl"
sorts: 8
terms: "perl, conditional, if statement"
owner: "istighfarini"
description: "Penjelasan mengenai penggunaan if, elsif, else, dan unless untuk menjalankan perintah berdasarkan kondisi."
---

## General
if merupakan struktur kondisi dalam Perl yang digunakan untuk menjalankan pernyataan berdasarkan suatu kondisi. Apabila kondisi yang ditentukan terpenuhi, pernyataan di dalam blok if akan dijalankan.
Perl menyediakan bentuk lanjutan dari kondisi tersebut melalui elsif dan else. elsif digunakan untuk memeriksa kondisi lain apabila kondisi sebelumnya tidak terpenuhi. Sementara itu, else digunakan sebagai bagian alternatif ketika kondisi sebelumnya tidak terpenuhi.
Selain if, Perl memiliki bentuk kondisi negatif yang disebut unless. Bentuk ini digunakan sebagai cara yang lebih mudah dibaca untuk menuliskan kondisi negatif dibandingkan dengan if (!condition).

## Attribute
- Digunakan untuk membuat keputusan berdasarkan kondisi.
- Menggunakan kata kunci if.
- elsif digunakan untuk memeriksa kondisi tambahan.
- else digunakan sebagai pilihan alternatif.
- unless merupakan bentuk negatif dari if.
- Tanda kurung kurawal diperlukan untuk blok kondisi.
- Mendukung bentuk post-condition.
  
## Example
###  code snipet 1 (kondisi if)
  if ( condition ) {
    ...
}

###  code snipet 2 (kondisi elsif)
if ( condition ) {
    ...
} elsif ( other condition ) {
    ...
}

###  code snipet 3 (kondisi else)
if ( condition ) {
    ...
} elsif ( other condition ) {
    ...
} else {
    ...
}

###  code snipet 4 (penggunaan unless)
unless ( condition ) {
    ...
}

###  code snipet 5 (bentuk post condition)
print "Yow!" if $zippy;
  
## Security and Privacy
Dokumentasi sumber tidak membahas keamanan dan privasi secara khusus pada struktur if.
  
## Technical Summary
if digunakan untuk menjalankan pernyataan berdasarkan kondisi. Perl menyediakan elsif, else, dan unless sebagai bentuk tambahan dalam pengambilan keputusan.

## Spesifications
- Kata kunci utama: if.
- Kondisi tambahan: elsif.
- Kondisi alternatif: else.
- Bentuk negatif: unless.
- Bentuk satu baris: post-condition.
- Blok kondisi menggunakan {}.

## Compability
Dokumentasi sumber tidak memberikan informasi khusus mengenai kompatibilitas versi Perl pada materi ini.

## Reference
Perl Documentation. (n.d.). perlintro – A brief introduction and overview of Perl. https://perldoc.perl.org/perlintro
