## Domen
Aplikacija omogucava korisnicima da pretrazuju albume, lajkuju albume i vrse kupovinu albuma.

## Funkcionalnosti
* Dodeljivanje JWT tokena u skladu sa tim koji korisnik se ulogovao, koji definiše njegov identitet(username) i privilegije
* Anonimni korisnik moze da se registruje, vrsi pretragu albuma, pesama, zanrova i autora.
* Korisnik sa username: adminuser ima pristup svim privilegijama osim registracije, lajkovanja i kreiranja porudzbine (unos, brisanje i izmena albuma,pesama,zanrova, autora; dodavanje privilegija korisnicima i izmena privilegija; pretraga logova;)
* Ostali korisnici mogu da vrse pretragu albuma, pesama, zanrova i autora; lajkuju albume i kreiraju porudzbine.
* UseCaseLog (beleženje pristupa korisnika, sa mogućnošću pretraživanja)