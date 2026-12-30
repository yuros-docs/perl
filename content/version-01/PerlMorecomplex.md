---
date: 2026-12-24T09:00:00+07:00
title: "More complex regular expressions"
group: "Perl"
sorts: 8
terms: "scripting language"
owner: Ainun Naila Nafhat 
description: "digunakan pada pola yang tidak hanya berupa karakter"
---

## General
Pola tidak harus berupa teks tetap. Metakarakter mewakili jenis karakter, misalnya digit, spasi, atau huruf. Kelas karakter memilih satu dari sekumpulan karakter. Quantifier mengatur jumlah pengulangan, sedangkan ^ dan $ membatasi posisi. Gabungan keduanya dapat memeriksa bentuk seluruh string.

## Attribute
s/foo/bar/ mengganti kecocokan pertama, dan tambahan g mengganti semuanya. \d+ mencocokkan digit, \s+$ mencocokkan spasi di akhir, dan foreach memproses setiap elemen array.

## Example

###  Example 1
```
print "Ada empat digit\n" if "tahun 2026" =~ /\d{4}/;
```
###  Example 2
```
print "Ada vokal\n" if "buku" =~ /[aeiou]/;
```
###  Example 3
```
print "Cocok\n" if "abc123" =~ /^(abc|xyz)/;
```
###  Example 4
```
print "Sesuai\n" if "rak 12" =~ /^\w+\s\d+$/;
```
###  Example 5
```
print "Kosong\n" if "" =~ /^$/;
```
## Security and Privacy

tidak tersedia untuk pembahasan ini 

## Technical Summary
Metakarakter harfiah diberi garis miring terbalik.

## Spesifications

tidak berlaku untuk pembahasan ini 

## Compability
|Ini dipakai pada string,file, danmasukan pengguna|
|---|

## Reference
Robert, K. (n.d.). perlintro: A brief introduction and overview of Perl. Perldoc Browser. https://perldoc.perl.org/perlintro
