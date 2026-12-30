---
date: 2026-12-24T09:00:00+07:00
title: "Writing subroutines"
group: "Perl"
sorts: 11
terms: "programing"
owner: Ainun Naila Nafhat 
description: "berisi perintah-perintah yang diberi nama agar bisa di panggil berkali kali"
---

## General
subroutines merupakan sebuah kumpulan perintah yang diberi nama agar bisa dipanggil berulang kali. subroutines dibuat dengan kata sub, sehingga kode yang sama tidak perlu ditulis berkali-kali.

## Attribute
Data yang dikirim ke subrutin disebut argumen dan ditampung dalam @_. Perintah shift mengambil argumen pertama, sedangkan return mengirim hasil kembali.

## Example

###  example 1
```
sub salam {
    print "Assalamualaikum\n";
}
salam();
```
###  example 2
```
sub sapa {
    my $nama = shift;
    print "Halo, $nama\n";
}
sapa("Ahmad");    # Halo, Ahmad
```
###  example 3

```
sub tampil {
    my ($judul, $nomor) = @_;
    print "$nomor - $judul\n";
}
tampil("Fikih", "297.3");    # 297.3 - Fikih
```
###  example 4
```
sub kuadrat {
    my $angka = shift;
    return $angka * $angka;
}
print kuadrat(8), "\n";    # 64
```
###  code snipet 5
```
sub catat {
    my $pesan = shift;
    open(my $log, ">>", "my.log") or die "Gagal: $!\n";
    print $log "$pesan\n";
    close $log;
}
catat("Buku ditambahkan");
```
## Security and Privacy
Periksa argumen sebelum digunakan. Jangan mencatat kata sandi atau data pribadi ke file log.

## Technical Summary
Tanpa return, subrotines mengembalikan nilai ekspresi terakhir yang dijalankan.

## Spesifications
tidak berlaku untuk pembahasan ini 

## Compability
|tidak ada untuk pembahasan ini|
|---|

## Reference
Robert, K. (n.d.). perlintro: A brief introduction and overview of Perl. Perldoc Browser. https://perldoc.perl.org/perlintro
