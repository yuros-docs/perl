---
date: 2026-12-24T09:00:00+07:00
title: "boolean logic"
group: "Perl"
sorts: 2
terms: "scripting language"
owner: Ainun Naila Nafhat 
description: "code code pada pembahasan ini diguunkan untuk menjalankan sistem dengan syarat"
---

## General
Boolean logic merupakan  cara untuk  menentukan apakah suatu kondisi benar atau salah. Code && dan and mensyaratkan semua kondisi benar, lalu code || dan or cukup salah satunya saja, sedangkan untuk code ! dan not kondisi salah. Di Perl, angka 0, teks "0", teks kosong, dan undef dianggap salah.

## Attribute
- && dan and = semua syarat harus ada, benar
- || dan or = salah satu syarat harus ada, benar
- ! dan not = semua syarat gak terpenuhi, benar
## Example


###  example 1
 ```    
     my $lapar = 1;
     my $ada_nasi = 1;
     print "Makan\n" if $lapar && $ada_nasi;
```
###  example 2
```
     my $teh = 0;
     my $kopi = 1;
     print "Bisa minum\n" if $teh || $kopi;
```
###  example 3
   ```
     my $hujan = 0;
     print "Ayo pergi\n" if !$hujan;
```
###  example 4
```    
     my $buku = 1;
     my $pena = 1;
     print "Siap belajar\n" if $buku and $pena;
```
###  example 5
```
     my $libur = 0;
     print "Masuk sekolah\n" if not $libur;
```
## Security and Privacy
Kesalahan urutan saat memeriksa hak untuk akses bisa meloloskan pengguna yang tidak berhak. Gunakan tanda kurung agar kondisinya jelas.

## Technical Summary
ini hanya dapat digunakan untuk memeriksa syarat kedua jika diperlukan

## Spesifications
Berlaku pada Perl 5.

## Compability
|tidak tersedia untuk pembahasan ini|
|---|

## Reference
Robert, K. (n.d.). perlintro: A brief introduction and overview of Perl. Perldoc Browser. https://perldoc.perl.org/perlintro
