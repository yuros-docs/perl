---
date: 2026-12-28
title:  What is Perl?
group: Perl
sorts: 1
terms: "programing"
owner: Ardita Indah Pramesti
description: Pengenalan bahasa pemrograman Perl, karakteristik, kegunaan, dan contoh penerapannya.
---

## General
Perl adalah bahasa pemrograman serbaguna yang awalnya dikembangkan untuk manipulasi teks dan kini digunakan untuk berbagai tugas termasuk administrasi sistem, pengembangan web, pemrograman jaringan, pengembangan GUI, dan lainnya.   

Bahasanya dimaksudkan untuk menjadi praktis (mudah digunakan, efisien, lengkap) daripada indah (kecil, elegan, minimalis). Fitur utamanya adalah mudah digunakan, mendukung pemrograman prosedural dan berorientasi objek (OO), memiliki dukungan bawaan yang kuat untuk pemrosesan teks, dan memiliki salah satu koleksi modul pihak ketiga paling mengesankan di dunia. 

Dengan kemampuan tersebut, Perl dapat digunakan untuk membuat berbagai jenis program, mulai dari pengolahan teks sederhana hingga aplikasi yang lebih kompleks. 

## Attribute
| Attribute |	Description |
| --- | --- |
| Bahasa Pemrograman |	Perl |
| Text Processing |	Mengolah dan memanipulasi teks |
| Procedural Programming |	Menjalankan program berdasarkan prosedur atau langkah-langkah tertentu |
| Object-Oriented Programming |	Mengembangkan program menggunakan konsep objek dan kelas |
| Modules |	Komponen tambahan untuk memperluas kemampuan Perl |
| print |	Menampilkan teks atau hasil program |
| use strict |	Membantu mencegah kesalahan penggunaan variabel dan sintaks |
| use warnings	| Menampilkan peringatan ketika ditemukan potensi kesalahan |

## Example


###  code snipet 1 - Menampilkan Teks
Code: 
> use strict;  
> use warnings;
>
> print "Hello, Ren!\n";

Output: 
> Hello, Ren!

###  code snipet 2 - Menggabungkan Teks
Code: 
> use strict;  
> use warnings;
>
> my $first = "Hello";  
> my $second = "World";  
> 
> print $first . " " . $second . "\n";

Output: 
> Hello World

###  code snipet 3 - Mengubah Huruf Menjadi Kapital
Code: 
> use strict;  
> use warnings;  
> 
> my $name = "perl programming";
>
> print uc($name), :\n";

Output: 
> PERL PROGRAMMING

###  code snipet 4 - Menghitung Jumlah Karakter
Code: 
> use strict;  
> use warnings;
>
> my $text = "Learn Perl";
>
> print length($text), "\n";

Output:
> 10

###  code snipet 5 - Mengganti Kata dalam Teks
Code: 
> use strict;  
> use warnings;
>
> my $sentence = "I like Java";
>
> $sentence =~ s/Java/Perl/;
>
> print "$sentence\n";

Output: 
> I like Perl


## Security and Privacy
Perl menyediakan `use strict` dan `use warnings` untuk membantu menemukan kesalahan dalam program. Keduanya membantu meningkatkan ketelitian penulisan kode, tetapi tidak secara langsung menjamin keamanan program.


## Technical Summary
Perl merupakan bahasa pemrograman serbaguna yang memiliki kemampuan utama dalam pengolahan teks. Perl mendukung pemrograman prosedural dan berorientasi objek serta menyediakan berbagai fungsi bawaan dan modul tambahan untuk mengembangkan program. 


## Spesifications
- Bahasa pemrograman: Perl
- Paradigma pemrograman: Prosedural dan berorientasi objek
- Pengolahan teks: Manipulasi string dan pola teks
- Variabel: `$` untuk scalar
- Penggabungan string: Operator `.`
- Fungsi teks: `uc()`, `length()`
- Substitusi teks: Operator `s///`
- Output: `print`
- Pemeriksaan kode: `use strict` dan `use warnings`


## Compability
Perl dapat digunakan pad berbagai sistem operasi, termasuk Windows, macOS, dan Linux. Bahasa ini dapat dijalanlkan melalui interpreter Perl yang tersedia pada sistem tersebut. 


## Reference

- Robert, K. (2026). perlintro—A brief introduction and overview of Perl. The Perl 5 Porters. https://perldoc.perl.org/perlintro
