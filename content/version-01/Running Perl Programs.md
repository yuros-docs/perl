---
date: 2026-12-30T13:41:40+07:00.
title: Running Perl Programs
group: Perl
sorts: 2
terms: "programing"
owner: Ardita Indah Pramesti
description: "Membahas cara menjalankan program Perl melalui command line atau terminal pada berbagai sistem operasi."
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
| Attribute	| Description |
| --- | --- |
| Perl Interpreter |	Program yang digunakan untuk menjalankan script Perl |
| Command Line |	Antarmuka untuk menjalankan perintah melalui teks |
| Terminal |	Aplikasi untuk mengakses command line |
| Shebang |	Baris pertama script yang menunjukkan interpreter |
| perl |	Perintah untuk menjalankan file Perl |
| chmod 755 |	Memberikan izin akses dan eksekusi pada file |
| ./script.pl |	Menjalankan script secara langsung pada sistem Unix |
| .pl |	Ekstensi file yang umum digunakan untuk program Perl |

## Example


###  code snipet 1 - Menjalankan Program Perl Melalui Terminal
Code: 
```
> use strict;  
> use warnings;
> 
> print "Hello, Perl!\n";

Perintah: 
> perl hello.p1
```
Output:
> Hello, Perl!

###  code snipet 2 - Menjalankan Program dengan Variabel
Code: 
```
> use strict;  
> use warnings;  
> 
> my $name = "Ren";  
> 
> print "Hello, $name!\n";  

Perintah: 
> perl name.pl
```
Output:
> Hello, Ren!


###  code snipet 3 - Menjalanksn Program dengan Operasi Matematika
Code: 
```
> use strict;  
> use warnings;  
>   
> my $a = 10;  
> my $b = 5;  
> 
> print "Result: ", $a + $b, "\n";  

Perintah:
> perl calculate.pl
```
Output:
> Result: 15


###  code snipet 4 - Menjalankan Program dengan Kondisi
Code: 
```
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
```
Output:
> You passed!

###  code snipet 5 - Menjalankan Program dengan Perulangan
Code: 
```
> use strict;  
> use warnings;  
> 
> for my $number (1..5) {  
>     print "$number\n";  
> }   

Perintah:
> perl loop.pl
```
Output:
> 1  
> 2  
> 3  
> 4  
> 5  

## Security and Privacy
Penggunaan `use strict` dan `use warnings` membantu mendeteksi kesalahan dalam program. Selain itu, pemberian izin melalui `chmod 755` mengatur hak akses file agar script dapat dijalankan sesuai ozon yang diberikan.


## Technical Summary
Program Perl dapat dijalankan melalui command line atau terminal menggunakan perintah `perl nama_file.p1`. Pada sistem Unix, script juga dapat dijalankan secara langsung dengan menambahkan *shebang* dan memberikan izin eksekusi menggunakan `chmod`. Program Perl dapat berisi berbagai instruksi, seperti variabel, operasi matematika, kondisi, dan perulangan.


## Spesifications
- Bahasa pemrograman: Perl
- Ekstensi file: `.p`
- Interpreter: Perl
- Perintah eksekusi: `perl nama_file.p1`
- Shebang: `#!/usr/bin/env perl`
- Izin eksekusi: `chmod 755 script.pl`
- Eksekusi langsung: `./script.pl`
- Sistem operasi: Unix, Linux, macOS, dan Windows


## Compability
| Aspect | Description | 
| --- | --- |
| Operating System | Progrgam Perl dapat dijalankan pada Windows, macOS, dan Linux selama interpreter Perl telah tersedia  |
| Unix System | Penggunaan *shebang* dan perintah `chmod` umumnya berlaku pada sistem berbaasis Unix |
| Windows | Ekskusi program menggunakan cara yang disesuaikan dengan lingkungan Windows |


## Reference

- Robert, K. (2026). perlintro—A brief introduction and overview of Perl. The Perl 5 Porters. https://perldoc.perl.org/perlintro
