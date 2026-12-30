---
date: 2026-12-24T09:00:00+07:00
title: "Simple Matching"
group: "Perl"
sorts: 6
terms: "scripting language"
owner: Ainun Naila Nafhat 
description: "digunakan untuk oencocokan apakah teks tersebut memkai pola"
---

## General
digunakan untuk pencocokan sederhana memeriksa apakah suatu teks memuat pola, di posisi mana pun. Hasilnya benar atau salah, sehingga wajar dipakai dalam kondisi. jika variabel tidak disebut, pola diterapkan pada $_, misalnya di dalam foreach. Posisi pola dapat dibatasi ke awal atau akhir string.

## Attribute
/foo/ adalah pola, dan =~ menentukan variabel yang diperiksa. foreach mengulang setiap elemen melalui $_. ^ dan $ menandai awal dan akhir string, sedangkan unless berjalan jika kondisi salah.

## Example

###  Example 1
```
my $x = "foo bar";
print "Ada foo\n" if $x =~ /foo/;
```
###  Example 2
```
foreach ("camel", "owl") {
    print "$_\n" if /am/;
}
```
###  Example 3
```
my $x = "foo bar";
print "Diawali foo\n" if $x =~ /^foo/;
```
###  Example 4
```
my $x = "foo bar";
print "Diakhiri bar\n" if $x =~ /bar$/;
```
###  Example 5
```
my $x = "foo bar";
print "Tidak ada llama\n" unless $x =~ /llama/;
```
## Security and Privacy

Tidak tersedia untuk pembahasan ini

## Technical Summary
Hasil pencocokan bernilai benar atau salah.

## Spesifications
Tidak berlaku

## Compability
|Dipakai dengan kondisi, perulangan, dan pembacaan file|
|---|

## Reference
Robert, K. (n.d.). perlintro: A brief introduction and overview of Perl. Perldoc Browser. https://perldoc.perl.org/perlintro
