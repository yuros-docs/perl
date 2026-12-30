---
date: 2026-12-24T09:00:00+07:00
title: "OO Prel"
group: "Perl"
sorts: 12
terms: "scripting language"
owner: Ainun Naila Nafhat 
description: "cara menulis program dengan menyatuka data perintah"
---

## General
Object Oriented merupakan cara untuk menulis program dengan menyatukan data dan perintah pengolahnya dalam satu objek. Di Perl, jenis objek (class) dibuat dengan package, sedangkan perintah milik objek (method) dipanggil dengan tanda ->.

## Attribute
Objek Perl adalah reference (rujukan ke data) yang ditandai dengan bless agar dikenali sebagai anggota suatu class.

## Example

###  example 1
```
use Time::Piece;
my $sekarang = localtime;
print $sekarang->year, "\n";
```
###  example 2
```
use Time::Piece;
my $sekarang = localtime;
print $sekarang->dmy, "\n";
```
###  example 3
```
use JSON::PP;
my $json = JSON::PP->new;
print $json->encode({ judul => "Fikih" }), "\n";
```
###  example  4
```
package Buku {
    sub new {
        my ($class, $judul) = @_;
        return bless { judul => $judul }, $class;
    }
    sub judul {
        my $self = shift;
        return $self->{judul};
    }
}
my $buku = Buku->new("Tafsir");
print $buku->judul, "\n";    # Tafsir
```
###  example 5
```
for my $item (Buku->new("Fikih"), Buku->new("Hadis")) {
    print $item->judul, "\n";
}
```

## Security and Privacy
tidak tersedia untuk pembahasan ini
## Technical Summary
Bagi pemula, OO paling sering digunakan saat memakai modul buatan orang lain
## Spesifications
tidak berlaku pada pembahasan ini 
## Compability
|tidak ada pada pembahasan ini|
|---|
## Reference
Robert, K. (n.d.). perlintro: A brief introduction and overview of Perl. Perldoc Browser. https://perldoc.perl.org/perlintro
