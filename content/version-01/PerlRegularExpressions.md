---
date: 2026-12-24T09:00:00+07:00
title: "Regular Expressions"
group: "Perl"
sorts: 5
terms: "scripting language"
owner: Ainun Naila Nafhat 
description: "pola yang tiga fungsi utamanya mencari, mengganti atau mengambil bagian teks"
---

## General
Regular expression merupakan pola yang digunakan untuk mencari, mengganti, atau mengambil bagian teks. Pola ditulis di antara garis miring dan diterapkan pada variabel dengan =~.

## Attribute
=~ mengikat variabel ke pola seperti /camel/. ^ menandai awal string, (owl|llama) memberi pilihan, s/dan/dengan/ mengganti teks, \w+ mencocokkan karakter kata, dan $1 menyimpan tangkapan pertama.

## Example

###  Example 1
```
my $t = "camel dan llama";
print "Ada camel\n" if $t =~ /camel/;
```  

###  Example 2
```
my $t = "camel dan llama";
print "Diawali camel\n" if $t =~ /^camel/;
```
###  Example 3
```
my $t = "camel dan llama";
print "Ada hewan\n" if $t =~ /(owl|llama)/;
```
###  Example 4
```
my $t = "camel dan llama";
$t =~ s/dan/dengan/;
print "$t\n";
```
###  Example 5
```
my $t = "camel dan llama";
print "$1\n" if $t =~ /^(\w+)/;
```
## Security and Privacy
Regex dapat mengekstrak data pribadi dari teks

## Technical Summary
kode utamanya //, s///, dan =~.

## Spesifications

Contain of information about technology spesification

## Compability
Diterapkan pada string, baris file, dan masukan pengguna.

## Reference
Robert, K. (n.d.). perlintro: A brief introduction and overview of Perl. Perldoc Browser. https://perldoc.perl.org/perlintro
