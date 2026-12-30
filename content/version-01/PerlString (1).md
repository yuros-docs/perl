---
date: 2026-12-24T09:00:00+07:00
title: "String"
group: "Perl"
sorts: 1
terms: "scripting language"
owner: Ainun Naila Nafhat 
description: "string digunakan variabel teks"
---

## General
Pada bahasa perl tidak punya tipe variabel khusus untuk angka dan teks, jadi operatornya yang memberi tahu Perl cara membandingkan. Sebagai angka, 99 lebih kecil dari 100. Sebagai teks, 100 lebih dulu daripada 99 karena karakter pertamanya, karena 1 lebih kecil daripada 9.

## Attribute
eq (sama), ne (tidak sama), lt (lebih kecil), gt (lebih besar), le (lebih kecil atau sama), dan ge (lebih besar atau sama). Angka memakai simbol seperti ==, !=, <, dan >.

## Example

###  example 1
```
my $sandi = "rahasia";
if ($sandi eq "rahasia") {
    print "Akses diterima\n";
}
```
###  example 2
```
my $pengguna = "tamu";
if ($pengguna ne "admin") {
    print "Anda bukan admin\n";
}
```
###  example 3
```
if ("apel" lt "jeruk") {
    print "apel lebih dulu\n";
}
```
###  example 4
```
if ("zaitun" gt "kurma") {
    print "zaitun belakangan\n";
}
```
###  example 5
```
my $nilai = "B";
if ($nilai le "C") {
    print "Lulus\n";
}
```
## Security and Privacy
tidak ada

## Technical Summary
ini gunakan untuk variabel teks, tidsk untuk digunakan untuk angka


## Spesifications
tidak berlaku

## Compability
|Perl 5|
|---|


## Reference
Robert, K. (n.d.). perlintro: A brief introduction and overview of Perl. Perldoc Browser. https://perldoc.perl.org/perlintro
