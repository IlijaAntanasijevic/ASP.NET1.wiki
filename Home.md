# Booking System

Booking sistem gde je moguce napraviti rezervaciju apartmana, kao i sve CRUD operacije nad apartmanom, rezervacijom i korisnikom.

## Sistem omogucava neautorizovanim korisnicima:

* Registraciju / Logovanje
* Detalji o korisniku/vlasniku
* Izlistavanje svih korisnika
* Dohvatanje podataka iz svih lookup tabela
* Dohvatanje i pretragu svih apartmana
* Dohvatanje informacije o jednom apartmanu

## Autorizovanim korisnicima omoguceno je:

* Izvrsiti rezervaciju apartmana uz validaciju svih podatak kao i proveru dostuponosti apartmana
* Izmena rezervacije sa proveravama da li je moguce izmeniti
* Otkazivanje (brisanje) rezervacije 
* Pregled svih rezervacija za trenutno ulogovanog korisnika
* Pregled detaljnih informacija o rezervaciji
* Brisanje svog naloga
* Izmena podataka naloga
* Dodavanje novih apartmana 
* Brisanje apartmana (_nije uradjena provera da li apartman ima aktivne rezervacija, zaboravio sam 🤦‍♂️_ )
* Izmena apartmana



## Posebni administratori imaju mogucnost za: 

*dohvatanje svih izvrsenih usecase-ova 
*dohvatanje svih gresaka iz baze podataka


### Za bazu podataka u tabeli **Bookings** je napravljen trigger koji se nalazi u root-u projekta.



