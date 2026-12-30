---
date: 2026-12-30T13:31:30+07:00.
title: Safety Net
group: Perl
sorts: 3
terms: "programing"
owner: Ardita Indah Pramesti
description: "Penjelasan mengenai penggunaan `strict` dan `warnings` untuk membantu mendeteksi kesalahan serta meningkatkan ketelitian penulisan program Perl."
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
| Attribute |	Description |
| use strict |	Membatasi penggunaan sintaks tertentu agar penulisan kode lebih teratur dan mengurangi kesalahan |
| use warnings |	Menampilkan peringatan ketika ditemukan potensi kesalahan dalam program |
| use v5.35 |	Mengaktifkan fitur Perl versi 5.35 sekaligus mengaktifkan strict dan warnings |
| Shebang	| Menunjukkan interpreter yang digunakan untuk menjalankan program Perl |
| my |	Mendeklarasikan variabel dengan cakupan lokal |
| Error Detection |	Membantu menemukan kesalahan dalam penulisan kode |

## Example


###  code snipet 1 - Menggunakan `use strict` dan `use warnings`
Code: 
```
> use strict;  
> use warnings;  
>  
> my $name = "Ren";  
> 
> print "$name\n";  
```
Output:
> Ren

###  code snipet 2 - Menggunakan Variabel yang Sudah Dideklarasikan
Code: 
```
> use strict;  
> use warnings;  
> 
> my $age = 20;  
> 
> print "Age: $age\n";  
```
Output:
> Age: 20


###  code snipet 3 - Menghindari Variabel yang Belum Dideklarasikan
Code:   
```
> use strict;  
> use warnings;  
> 
> my $number = 10;  
> 
> print "$number\n";  
```
Output: 
> 10


###  code snipet 4 - Menggunakan Operasi Matematika
Code: 
```
> use strict;  
> use warnings;  
> 
> my $a = 15;  
> my $b = 5;  
> my $result = $a / $b;  
> 
> print "Result: $result\n";  
```
Output:
> Result: 3

###  code snipet 5 - Menggunakan Kondisi dengan Variabel
Code: 
```
> use strict;
> use warnings;
> 
> my $score = 90;
> 
> if ($score >= 75) {
>     print "Passed\n";
> }
```
Output: 
> Passed

## Security and Privacy
Penggunaan `use strict` dan `use warnings` membantu meningkatkan ketelitian kode dengan mendeteksi kesalahan dan memberikan peringatan. Namun, keduanya bukan fitur keamanan yang secara langsung melindungi program dari serangan atau kebocoran data. 


## Technical Summary
`use strict` dan `use warnings` merupakan fitur Perl yang membantu mengurangi kesalahan dalam penulisan program. `strict` membatasi penggunaan sintaks tertentu, sedangkan `warnings` memberikan peringatan ketika ditemukan potensi masalah. Keduanya dapat digunakan bersama atau diaktifkan melalui `use v5.35` pada versi Perl yang mendukungnya.


## Spesifications
- Bahasa pemrograman:	Perl
- Error checking:	`use strict`
- Warning system:	`use warnings`
- Deklarasi variabel:	`my`
- Versi Perl:	5.35 atau lebih baru untuk `use v5.35`
- Interpreter:	Perl
- Shebang:	`#!/usr/bin/perl`


## Compability
| Aspect | Description | 
| --- | --- |
| Versi Perl | `use strict` dan `use warnings` dapat digunakan pada berbagai versi Perl 5 |
| Versi Perl | `use v5.35` memerlukan Perl versi 5.35 atau lebih baru |
| Sistem Operasi | Program dapat dijalankan pada sistem operasi yang mendukung interpreter Perl |


## Reference

- Robert, K. (2026). perlintro—A brief introduction and overview of Perl. The Perl 5 Porters. https://perldoc.perl.org/perlintro
