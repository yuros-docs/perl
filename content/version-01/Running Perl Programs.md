---
date: 2026-12-27
title: Running Perl Programs
group: Perl
sorts: 2
terms: "programing"
owner: Ardita Indah Pramesti
description: Membahas cara menjalankan program Perl melalui command line atau terminal pada berbagai sistem operasi. 
---

## General
Program Perl dapat dijalankan melalui command line atau terminal dengan perintah:
> perl progname.pl

Tambahkan baris berikut pada bagian atas file program:
> #!/usr/bin/env perl

Baris tersebubt disebut *shebang,* yang menunjukkan program Perl yang digunakan unttuk menjalankan script. Pada sistem Unix, file juga perlu diberikan izin eksekusi menggunakan perintah:
> chmod 755 script.pl

Setelahnya, program dijalankan secara langsung dengan mengetikkan: 
> ./script.pl

Untuk sistem operasi lain seperti Windows, cara menjalankannya daapt disesuaikan dengan petunjuk pada dokumentasi Perl. 

## Attribute


## Example


###  code snipet 1 - Menjalankan Program Perl Melalui Terminal
Code: 
> use strict;  
> use warnings;
> 
> print "Hello, Perl!\n";

Perintah: 
> perl hello.p1

Output:
> Hello, Perl!

###  code snipet 2 - Menjalankan Program dengan Variabel
Code: 
> use strict;  
> use warnings;  
> 
> my $name = "Ren";  
> 
> print "Hello, $name!\n";  

Perintah: 
> perl name.pl

Output:
> Hello, Ren!


###  code snipet 3 - Menjalanksn Program dengan Operasi Matematika
Code: 
> use strict;  
> use warnings;  
>   
> my $a = 10;  
> my $b = 5;  
> 
> print "Result: ", $a + $b, "\n";  

Perintah:
> perl calculate.pl

Output:
> Result: 15


###  code snipet 4 - Menjalankan Program dengan Kondisi
Code: 
> use strict;  
> use warnings;  
> 
> my $score = 85;  
> 
> if ($score >= 75) {  
>     print "You passed!\n";  
> } else {  
>     print "You failed!\n";  
> }   

Perintah:
> perl check.pl

Output:
> You passed!

###  code snipet 5 - Menjalankan Program dengan Perulangan
Code: 
> use strict;  
> use warnings;  
> 
> for my $number (1..5) {  
>     print "$number\n";  
> }   

Perintah:
> perl loop.pl

Output:
> 1  
> 2  
> 3  
> 4  
> 5  

## Security and Privacy



## Technical Summary



## Spesifications



## Compability



## Reference

- Robert, K. (2026). perlintro—A brief introduction and overview of Perl. The Perl 5 Porters. https://perldoc.perl.org/perlintro
