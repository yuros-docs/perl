---
date: "2026-12-27T19:00:00+10:00"
title: "Perl variable types - Hashes"
group: "Perl"
sorts: 5
terms: "perl, variables, hashes"
owner: "istighfarini"
description: "Penjelasan mengenai hash sebagai variabel yang menyimpan pasangan key dan value dalam Perl."
---

## General
Hash merupakan jenis variabel dalam Perl yang digunakan untuk menyimpan kumpulan pasangan kunci dan nilai (key/value pairs). Hash menggunakan tanda persen (%) sebagai sigil. Setiap pasangan terdiri dari sebuah kunci yang digunakan untuk mengenali nilai tertentu.
Hash dapat ditulis menggunakan daftar pasangan nilai. Perl juga menyediakan operator => agar penulisan pasangan kunci dan nilai menjadi lebih mudah dibaca. Untuk mengambil satu nilai dari hash, digunakan tanda $ diikuti nama hash dan kunci yang ditulis di dalam tanda kurung kurawal.
Apabila ingin mengambil beberapa nilai sekaligus, Perl menyediakan penggunaan hash slice. Sama seperti array slice, penggunaan @ menunjukkan bahwa hasil yang diambil terdiri dari beberapa nilai. Perl memiliki fungsi keys() dan values() untuk memperoleh daftar kunci dan daftar nilai dari sebuah hash. Hash tidak memiliki urutan internal tertentu. Namun, kunci hash dapat diurutkan dan digunakan dalam perulangan.
Selain hash biasa, Perl juga memiliki hash khusus. Salah satu contohnya adalah %ENV yang berisi variabel lingkungan (environment variables).

## Attribute
- Hash menyimpan pasangan kunci dan nilai.
- Menggunakan sigil %.
- Pasangan dapat ditulis menggunakan operator =>.
- Satu nilai hash diakses menggunakan $.
- Tanda kurung kurawal {} digunakan untuk mengakses elemen hash.
- Hash slice digunakan untuk mengambil beberapa nilai.
- keys() digunakan untuk memperoleh daftar kunci.
- values() digunakan untuk memperoleh daftar nilai.
- %ENV merupakan hash khusus.
- Hash tidak memiliki urutan internal tertentu.

## Example

###  code snipet 1 (membuat hash)
my %fruit_color = ("strawberry", "red", "pineapple", "yellow");

###  code snipet 2 (menggunakan operator =>)
my %fruit_color = (
    strawberry  => "red",
    pineapple => "yellow",
    lime   => "green",
);

###  code snipet 3 (mengakses nilai hash)
$fruit_color{"strawberry"};

###  code snipet 4 (menggunakan hash slice)
my @non_red = @fruit_color{"pineapple", "lime"};
print $non_red[0], "\n";
print $non_red[1], "\n";

###  code snipet 5 (mengambil daftar kunci dan nilai)
my @fruits = keys %fruit_color;
my @colors = values %fruit_color;

## Security and Privacy
Dokumentasi sumber tidak membahas keamanan dan privasi secara khusus pada materi hash.

## Technical Summary
Hash merupakan variabel yang menyimpan pasangan kunci dan nilai. Hash menggunakan %, dapat diakses melalui kunci, serta mendukung pengambilan daftar kunci dan nilai menggunakan keys() dan values().

## Spesifications
- igil hash: %.
- Akses satu nilai: $hash{"key"}.
- Akses beberapa nilai: hash slice dengan @.
- Operator pasangan: =>.
- Fungsi kunci: keys().
- Fungsi nilai: values().
- Hash khusus yang disebutkan: %ENV.

## Compability
Dokumentasi sumber tidak memberikan informasi khusus mengenai kompatibilitas versi Perl pada materi ini.

## Reference
Perl Documentation. (n.d.). perlintro – A brief introduction and overview of Perl. https://perldoc.perl.org/perlintro
