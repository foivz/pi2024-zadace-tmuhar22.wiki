# Zadaća 2<br />
<br />

####  Kolegij: Programsko inženjerstvo<br />Akademska godina: 2023/2024<br />Autor: Tin Muhar<br />Datum: Ožujak 2024. godine
<br />
<br />

 ## 2. Specifikacija dizajna programskog proizvoda MeniKritik
 ### 2.1. Opis slučajeva korištenja

Uvodno pojašnjenje: <br />
Use case dijagram koji sam kreirao za studentski restoran predstavlja interakciju između studenata i radnika u restoranu. Glavni cilj ovog sustava je olakšati studentima naručivanje obroka, recenziranje obroka i praćenje statusa narudžbe, dok radnicima pruža alate za upravljanje narudžbama, menijem i ocjenama obroka.

Use case dijagram sa svim funkcionalnim zahtjevima
![Use_case_1](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/use_case_1.png)

Popratna pojašnjenja: <br />

Student:<br />
1.Prijava u aplikaciju: Ovo je osnovni korak koji omogućuje studentima pristup sustavu. Potrebna je prijava kako bi se mogli koristiti ostali elementi sustava<br />
2.Recenziranje obroka: Studenti imaju mogućnost ocjenjivanja obroka koje su naručili. Ovo pruža povratne informacije restoranu o kvaliteti obroka i pomaže u poboljšanju usluge. <br />
3.Prikupljanje bodova: Kada student recenzira obrok, skuplja bodove koji se mogu iskoristiti za dobivanje kupona za plaćanje budućih obroka. <br />
4.Naručivanje a la carte: Studenti imaju mogućnost odabira i naručivanja jela iz a la carte ponude. <br />
5.Praćenje statusa narudžbe: Nakon što student naruči obrok, ima mogućnost pratiti status svoje narudžbe. <br />

### 2.2. Specifikacija slučaja korištenja: Recenziranje obroka
#### 2.2.1 Detaljna specifikacija UC1 - Recenziranje obroka

| Recenziranje obroka    | Opis |
| -------- | ------- |
| Naziv  |  Recenziranje obroka |
| Kratki opis |  Sustav će omogućiti studentu recenziranje obroka  |
| Sudionici    | Student |
| Okidači   |  Student pristupa opciji recenziraj obrok   |
| Preduvjet   |  Student je prijavljen u sustav <br /> Student je naručio obrok <br /> Student je konzumirao obrok unutar 24 sata |
| Stanje sustava nakonuspješnog izvršenja |  Obrok koji je student konzumirao je recenziran   |
| Iznimke   | Student odustaje od recenzije <br /> Student unosi kometar, ali ne i ocjenu obroka  |
| Stanje sustava nakon pojave iznimke   | Obrok nije recenziran  |
| Standardni proces   | Student pristupa recenziji obroka <br/> Sustav dohvaća sve narudžbe koje je student naručio unutar 24 sata <br /> sustav ispisuje sve obroke koje je student naručio u posljednja 24 sata <br /> Student odabire jedan od obroka <br /> Student ocjenjuje odabrani obrok <br /> Sustav sprema ocjenu studenta  |
| Alernativni proces   | Sustav vraća studenta na poćetnu stranicu aplikacije. Sustav vraća pogrešku  |

Prvi use case koji ću detaljnije razraditi je recenziranje obroka u studentskom restoranu. Okidač u ovom slučaju predstavlja trenutak kada student klikne na gumb recenziran obrok koji se nalazi u aplikaciji nakon što se student prijavi. Poseban uvjet koji mora biti ispoštovan je da obrok mora biti konzumiran unutar 24 sata kako bi se mogao recenzirati. <br /> Iznimke koje se mogu pojaviti su da student odustane od recenzije, u tom slučaju sustav studenta vraća na početnu stranicu. Također, može se desiti da student unese samo komentar, a ne i ocjenu obroka što dovodi do javljanja pogreške.


#### 2.2.2 Skice ekrana uključenih u UC1 - Recenziranje obroka
![Use_case_2](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-03-24%20215459.png)
![Use_case_3](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-04-21%20184702.png)
![Use_case_4](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-03-24%20210209.png)
![Use_case_5](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-04-21%20185302.png)

Prikazani se skice koje prikazuju prijavu u aplikaciju koja je nužna za daljnji rad u aplikaciji, zatim skica koja prikazuje kako student dolazi do mogućnosti recenziranja obroka. Nakon recenzirnanja imamo i skicu koja prikazuje kako student dobiva poklon bodove kao nagradu za recenziranje.

#### 2.2.3 Dijagram slijeda UC1 - Recenziranje obroka
![Use_case_6](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-04-21%20193914.png)
#### 2.2.4 Dijagram aktivnosti UC1 - Recenziranje obroka
![Use_case_7](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-04-21%20200706.png)
#### 2.2.5 Dijagram klasa UC1 - Recenziranje obroka
![Use_case_8](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-04-21%20213554.png)

### 2.3. Specifikacija slučaja korištenja Pregled ocjena menija
#### 2.3.1 Detaljna specifikacija UC2 - Pregled ocjena menija
| Pregled ocjena menija    | Opis |
| -------- | ------- |
| Naziv  |  Pregled ocjena menija |
| Kratki opis |  Sustav će omogućiti radniku u restoranu pregled ocjenjenih menija  |
| Sudionici    | Radnik u studentskom restoranu |
| Okidači   |  Radnik pristupa opciji pregledaj ocjene menija   |
| Preduvjet   |  Postoji barem jedna recenzija |
| Stanje sustava nakonuspješnog izvršenja |  Radnik ima uvid u sve ocjene obroka   |
| Iznimke   | nema |
| Stanje sustava nakon pojave iznimke   | nije primjenjivo |
| Standardni proces   | Radnik pristupa pregledu ocjena obroka <br/> Sustav dohvaća sve ocjenjene obroke <br /> sustav ispisuje sve ocjene obroka koje je našao <br />  |
| Alernativni proces   | nije primjenjivo  |
#### 2.3.2 Skice ekrana uključenih u UC2
![Use_case_10](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-04-21%20215823.png)
#### 2.3.3 Dijagram slijeda UC2
![Use_case_11](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-04-21%20223145.png)
#### 2.3.4 Dijagram aktivnosti UC2
![Use_case_12](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-04-21%20224522.png)
#### 2.3.5 Dijagram klasa UC2
![Use_case_13](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-04-21%20230506.png)
### 2.4. Kompletan dijagram klasa
![Use_case_14](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-04-22%20002157.png)
### 2.5. Kompletan model podataka (ERA dijagram)
![Use_case_15](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-04-22%20025453.png)