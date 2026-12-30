---
date: 2026-12-24T09:00:00+07:00
title: "Simple Substitution"
group: "Perl"
sorts: 7
terms: "scripting language"
owner: Ainun Naila Nafhat 
description: "content description"
---

## General
Substitusion mengganti bagian teks yang cocok dengan teks lain dan mengubah variabel aslinya. Bagian pertama adalah pola yang dicari, dan bagian kedua adalah penggantinya. ini hanya kecocokan pertama yang diganti. 

## Attribute
s/foo/bar/ mengganti kecocokan pertama, dan g mengganti semua. \d+ mencocokkan digit, \s+$ spasi di akhir, dan foreach memproses setiap elemen.

## Example

Conain of example of code

###  Example 1
my $x = "foo foo";
$x =~ s/foo/bar/;
print "$x\n";

###  Example 2
my $x = "foo foo";
$x =~ s/foo/bar/g;
print "$x\n";

###  Example 3
my $x = "rak 123";
$x =~ s/\d+//;
print "$x\n";

###  Example 4
my $x = "kitab   ";
$x =~ s/\s+$//;
print "[$x]\n";

###  Example 5
my @kata = ("foo", "food");
foreach (@kata) {
    s/foo/bar/;
}
print "@kata\n";

## Security and Privacy
Ini dapat menyamarkan data pribadi, tetapi hasilnya perlu diperiksa.

## Technical Summary
Tanpa g, hanya kemunculan pertama yang diganti.

## Spesifications

Contain of information about technology spesification

## Compability
Dapat digabung dengan pengolahan file.

## Reference
Robert, K. (n.d.). perlintro: A brief introduction and overview of Perl. Perldoc Browser. https://perldoc.perl.org/perlintro
