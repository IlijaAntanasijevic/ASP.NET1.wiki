# Booking System

Booking sistem gde je moguce napraviti rezervaciju apartmana, kao i sve CRUD operacije nad apartmanom, rezervacijom i korisnikom.

## Sistem omogucava neautorizovanim korisnicima:

* Registraciju / Logovanje
* Prikaz detalja o korisniku/vlasniku
* Izlistavanje svih korisnika
* Dohvatanje podataka iz svih lookup tabela
* Dohvatanje i pretraga svih apartmana
* Dohvatanje informacija o jednom apartmanu

## Autorizovanim korisnicima omoguceno je:

* Izvrsiti rezervaciju apartmana uz validaciju svih podatak kao i proveru dostuponosti apartmana
* Izmena rezervacije sa proverama da li je moguce izmeniti
* Otkazivanje (brisanje) rezervacije 
* Pregled svih rezervacija za trenutno ulogovanog korisnika
* Pregled detaljnih informacija o rezervaciji
* Brisanje svog naloga
* Izmena podataka naloga
* Dodavanje novih apartmana 
* Brisanje apartmana (_nije uradjena provera da li apartman ima aktivne rezervacije, zaboravio sam 🤦‍♂️_ )
* Izmena apartmana
* Poseban usecase za izmenu slika apartmana



## Posebni administratori imaju mogucnost za: 

* Dohvatanje svih izvrsenih usecase-ova 
* Dohvatanje svih gresaka iz baze podataka
* Dodavanje podataka u lookup tabele


***

### Za bazu podataka u tabeli **Bookings** je napravljen trigger koji se nalazi u root-u projekta.
### Dijagram baze podataka se nalazi u root-u projekta

***







