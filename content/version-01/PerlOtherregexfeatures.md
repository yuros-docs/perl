---
date: 2026-12-24T09:00:00+07:00
title: "Other regexp features"
group: "Perl"
sorts: 10
terms: "scripting language"
owner: Ainun Naila Nafhat 
description: "fitur lanjutan regex yang dimilki bahasa perl"
---

## General
Bahasa perl memiliki fitur regex lanjutan, di antaranya ada backreference dan lookahead. sedangkan perlintro hanya memperkenalkan namanya dan mengarahkan pembaca ke perlrequick, perlretut, dan perlre.

## Attribute
u? membuat huruf u opsional, \. berarti titik harfiah, dan (\d\s){3} mengulang kelompok tiga kali. \w{3,} meminta minimal tiga karakter kata, dan \S+ mencocokkan karakter bukan spasi.

## Example

###  Example 1
```
print "Cocok\n" if "color" =~ /colou?r/;
```
###  Example 2
```
print "Ada titik\n" if "versi 5.44" =~ /\d\.\d/;
```
###  Example 3
```
print "Berulang\n" if "1 2 3 " =~ /(\d\s){3}/;
```
###  Example 4
```
print "Cukup\n" if "buku" =~ /^\w{3,}$/;
```
###  Example 5
```
print "$1\n" if "  kitab kuning" =~ /(\S+)/;
```
## Security and Privacy
Pola rumit perlu diuji agar tidak meloloskan yang salah

## Technical Summary
Backreference dan lookahead dapat dipelajari di rujukan lanjutan

## Spesifications

tidak berlaku untuk pembahasan ini 

## Compability
|Bagian dari regex Perl untuk pengolahan teks|
|---|

## Reference
Robert, K. (n.d.). perlintro: A brief introduction and overview of Perl. Perldoc Browser. https://perldoc.perl.org/perlintro
