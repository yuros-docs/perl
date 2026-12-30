---
date: 2026-12-24T09:00:00+07:00
title: "Using Perls Modules"
group: "Perl"
sorts: 13
terms: "programing"
owner: Ainun Naila Nafhat 
description: "modul kumpulan kode yang di gunakan saat belajar bahasa peel"
---

## General
Modul adalah kumpulan kode siap pakai, sehingga kita tidak perlu membuat semuanya dari awal bnaget. Sebagian modul sudah disertakan pada saat Perl sudah dipasang, sedangkan lainnya bisa diunduh dari CPAN, pusat penyimpanan modul Perl.

## Attribute
Modul bisa dipanggil dengan menggunakan kode use.

## Example

###  example 1
```
use List::Util qw(sum);
print sum(3, 5, 2), "\n";    # 10
```
###  example 2
```
use List::Util qw(max);
print max(2019, 2024, 2021), "\n";    # 2024
```
###  example 3
```
use Data::Dumper;
print Dumper({ judul => "Fikih" });
```
###  example 4
```
use JSON::PP qw(decode_json);
my $data = decode_json('{"judul":"Fikih"}');
print "$data->{judul}\n";    # Fikih
```
###  example 5
```
package Perpustakaan;
sub salam {
    print "Selamat datang\n";
}
1;
```
## Security and Privacy
Pasang modul hanya dari sumber tepercaya dan perbarui secara berkala. Hati-hati saat menampilkan data dengan Data::Dumper, karena informasi sensitif bisa ikut terlihat.

## Technical Summary
Contain of information about tecnical things


## Spesifications
tidak berlaku untuk pembahasan ini

## Compability
|Berlaku pada Perl 5. Sebagian modul CPAN memerlukan versi tertentu atau kompiler C|
|---|


## Reference
Robert, K. (n.d.). perlintro: A brief introduction and overview of Perl. Perldoc Browser. https://perldoc.perl.org/perlintro
