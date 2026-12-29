---
date: "2026-12-27T19:00:00+10:00"
title: "Variable scoping"
group: "Perl"
sorts: 6
terms: "perl, variables, variable scoping"
owner: "istighfarini"
description: "Penjelasan mengenai ruang lingkup variabel dan penggunaan keyword my untuk membuat variabel dengan cakupan tertentu."
---

## General
Variable scoping merupakan aturan yang menentukan bagian program tempat suatu variabel dapat digunakan. Dalam Perl, kata kunci my digunakan untuk membuat variabel dengan ruang lingkup leksikal (lexical scope). Penggunaan my tidak selalu diwajibkan dalam setiap penulisan variabel. Namun, apabila variabel dibuat tanpa menggunakan my, variabel tersebut dapat menjadi variabel global yang berlaku di seluruh program.
Variabel yang dideklarasikan menggunakan my memiliki ruang lingkup sesuai blok tempat variabel tersebut dibuat. Blok merupakan kumpulan pernyataan yang dibatasi oleh tanda kurung kurawal. Dengan demikian, variabel yang dibuat di dalam suatu blok hanya berlaku pada ruang lingkup tersebut. Dokumentasi juga menjelaskan penggunaan my bersama use strict;. Kombinasi keduanya membantu interpreter menemukan kesalahan pemrograman tertentu.
Sebagai contoh, penggunaan variabel yang sudah berada di luar ruang lingkupnya dapat menyebabkan kesalahan saat proses kompilasi.
  
## Attribute
- Mengatur ruang lingkup penggunaan variabel.
- Menggunakan kata kunci my.
- my membuat variabel dengan ruang lingkup leksikal.
- Ruang lingkup variabel mengikuti blok tempat variabel dibuat.
- Blok ditandai dengan tanda kurung kurawal.
- Variabel tanpa my dapat menjadi variabel global.
- use strict; membantu menemukan kesalahan tertentu.
  
## Example
### code snipet 1 (deklarasi menggunakan my)
my $var = "value";

### code snipet 2 (variabel tanpa my)
$var = "value";

### code snipet 3 (variabel didalam blok)
my $x = "foo";
my $some_condition = 1;

if ($some_condition) {
    my $y = "bar";
    print $x;
    print $y;
} 

### code snipet 4 (variabel setelah blok)
my $x = "foo";

if (1) {
    my $y = "bar";
    print $y;
}

print $x; 

### code snipet 5 (menggunakan use strict;)
use strict;

my $var = "value";
print $var;

## Security and Privacy
Dokumentasi sumber tidak membahas keamanan dan privasi secara khusus pada materi ruang lingkup variabel.

## Technical Summary
Variable scoping menentukan tempat suatu variabel dapat digunakan. Perl menggunakan my untuk membuat variabel dengan ruang lingkup leksikal dan menjelaskan penggunaan use strict; untuk membantu menemukan kesalahan tertentu.

## Spesifications
- Deklarasi variabel leksikal: my.
- Ruang lingkup: blok tempat variabel dideklarasikan.
- Penanda blok: {}.
- Variabel tanpa my dapat menjadi variabel global.
- use strict; membantu mendeteksi kesalahan tertentu.

## Compability
Dokumentasi sumber tidak memberikan informasi khusus mengenai kompatibilitas versi Perl pada materi ini.
  
## Reference
Perl Documentation. (n.d.). perlintro – A brief introduction and overview of Perl. https://perldoc.perl.org/perlintro
