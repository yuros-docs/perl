---
date: 2026-12-24T09:00:00+07:00
title: "Parentheses for capturing"
group: "Perl"
sorts: 9
terms: "scripting language"
owner: Ainun Naila Nafhat 
description: "selain mengelompokkan pola, di gunakan juga untuk menyimpan teks yang cocok"
---

## General
ini selain mengelompokkan pola tanda kurungnya juga digunakan unruk menyimpan teks yang cocok. Kelompok pertama masuk ke $1, kedua ke $2, dan seterusnya.
Cara ini berguna untuk memecah teks berpola seperti tanggal atau pasangan label dan nilai.

## Attribute
( ) menangkap teks ke $1, $2, dan $3 secara berurutan. [^@]+ mencocokkan karakter selain @, .+ karakter apa pun, (\d{4}) empat digit, serta (\w+) dan (\d+) menangkap kata atau angka.

## Example

###  Example 1
```
print "$1 di $2\n" if 'admin@example.com' =~ /([^@]+)@(.+)/;
```
###  Example 2
```
print "$3/$2/$1\n" if "2026-12-29" =~ /(\d{4})-(\d{2})-(\d{2})/;
```
###  Example 3
```
print "$1 = $2\n" if "Judul: Nahwu" =~ /(\w+):\s(.+)/;
```
###  Example 4
```
print "$1\n" if "belajar Perl" =~ /^(\w+)/;
```
###  Example 5
```
print "$1\n" if "rak 12" =~ /(\d+)$/;
```
## Security and Privacy
Penangkapan dapat memisahkan data pribadi, misalnya nama pengguna surel.

## Technical Summary
Gunakan $1 hanya setelah pencocokan berhasil.

## Spesifications
tidak berlaku untuk pembahasan ini

## Compability
|Hasil tangkapan dapat disimpan ke variabel ataupun file |
|---|

## Reference
Robert, K. (n.d.). perlintro: A brief introduction and overview of Perl. Perldoc Browser. https://perldoc.perl.org/perlintro
