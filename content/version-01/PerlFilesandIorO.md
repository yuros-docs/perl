---
date: 2026-12-24T09:00:00+07:00
title: "Files and I/O"
group: "Perl"
sorts: 4
terms: "scripting language"
owner: Ainun Naila Nafhat 
description: "pembahasan ini digunakan jika ingin membaca dan menulis file melalui filehandle"
---

## General
Program jni digunakan untuk membaca dan menulis file melalui filehandle. Alurnya adalah membuka file dengan open, membaca atau menulis, lalu menutupnya dengan close. Mode < untuk membaca, > untuk menulis ulang, dan >> untuk menambah di akhir.
Pembukaan file dapat saja mengalami gagal sehingga perlu diikuti or die agar program berhenti dengan pesan yang jelas. Untuk file besar, membaca baris demi baris lebih hemat memori.

## Attribute
open membuka file dalam mode > (tulis), >> (tambah), atau < (baca). or die menghentikan program jika gagal, dan $! memuat pesan galatnya. print $out menulis ke filehandle, while (<$in>) membaca per baris ke $_, <$all> membaca isi file, close menutupnya, dan STDERR menerima keluaran galat.

## Example

###  Example 1
```
open(my $out, ">", "catatan.txt") or die "Gagal: $!";
print $out "satu\ndua\n";
close $out;
```
###  Example 2
```
open(my $log, ">>", "catatan.txt") or die "Gagal: $!";
print $log "tiga\n";
close $log;
```
###  Example 3
```
open(my $in, "<", "catatan.txt") or die "Gagal: $!";
while (<$in>) {
    print "Baris: $_";
}
close $in;
```
###  Example 4
```
open(my $in, "<", "catatan.txt") or die "Gagal: $!";
my @baris = <$in>;
print @baris;
close $in;
```
###  Example 5
```
print STDERR "Ini pesan peringatan.\n";
```
## Security and Privacy
Mode > menimpa isi file. Periksa nama file dari pengguna dan batasi akses ke file berisi data pribadi.

## Technical Summary
Selalu periksa keberhasilan open

## Spesifications
tidak berlaku pada pembahasan ini

## Compability
|Bekerja dengan file teks, STDIN, STDOUT, STDERR|
|---|

## Reference
Robert, K. (n.d.). perlintro: A brief introduction and overview of Perl. Perldoc Browser. https://perldoc.perl.org/perlintro
