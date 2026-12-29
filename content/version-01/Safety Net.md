---
date: 2026-12-27
title: Safety Net
group: Perl
sorts: 3
terms: "programing"
owner: Ardita Indah Pramesti
description: "content description"
---

## General
Perl merupakan bahasa pemrograman yang cukup fleksibel dan dapat mentoleransi beberapa kesalahan dalam penulisan kode. Namun, agar program lebih aman dan mudah diperiksa, disarankan untuk menambahkan baris berikut: 
> #!/usr/bin/perl  
> use strict;  
> use warnings;  

Dua baris tambahan `use strict;` dan `use warnings;` digunakan untuk membantu Perl mendeteksi kesalahan umum dalam kode. Keduanya memiliki fungsi yang berbeda sehingga disarankan untuk digunakan bersama. 

Pada Perl versi 5.35 atau lebih baru, kedua fitur tersebut dapat diaktifkan sekaligus menggunakan `use v5.35;`.
> #!/usr/bin/perl  
> use v5.35;  

Selain mengaktifkan `strict` dan `warnings`, deklarasi tersebut juga mengaktifkan fitur baru dalam Perl. 

## Attribute


## Example


###  code snipet 1 - Menggunakan `use strict` dan `use warnings`
Code: 
> use strict;  
> use warnings;  
>  
> my $name = "Ren";  
> 
> print "$name\n";  

Output:
> Ren

###  code snipet 2 - Menggunakan Variabel yang Sudah Dideklarasikan
Code: 
> use strict;  
> use warnings;  
> 
> my $age = 20;  
> 
> print "Age: $age\n";  

Output:
> Age: 20


###  code snipet 3 - Menghindari Variabel yang Belum Dideklarasikan
Code:   
> use strict;  
> use warnings;  
> 
> my $number = 10;  
> 
> print "$number\n";  

Output: 
> 10


###  code snipet 4 - Menggunakan Operasi Matematika
Code: 
> use strict;  
> use warnings;  
> 
> my $a = 15;  
> my $b = 5;  
> my $result = $a / $b;  
> 
> print "Result: $result\n";  

Output:
> Result: 3

###  code snipet 5 - Menggunakan Kondisi dengan Variabel
Code: 
> use strict;
> use warnings;
> 
> my $score = 90;
> 
> if ($score >= 75) {
>     print "Passed\n";
> }

Output: 
> Passed

## Security and Privacy



## Technical Summary



## Spesifications



## Compability



## Reference

- Robert, K. (2026). perlintro—A brief introduction and overview of Perl. The Perl 5 Porters. https://perldoc.perl.org/perlintro
