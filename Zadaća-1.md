# Specifikacija softverskih zahtjeva<br />za<br /> Sustav za praćenje narudžbi u studentskom restoranu
## 1.Uvod
### 1.1.Svrha
Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za softver namijenjen praćenju preferencija studenata i njihovih povratnih informacija kako bi se kontinuirano poboljšala kvaliteta usluge i ponuda hrane. Ciljana skupina specifikacije zahtjeva su dizajneri, programeri, projekt menadžeri koji će izrađivati i implementirati sustav. Također, ovaj je dokument namijenjen i testerima koji će provjeriti ispravnost rješenja te sve zahtjeve koji trebaju biti ukomponirane u sustav. Ovaj će dokument biti koristan za studente i radnike u studentskom restoranu koji iz njega mogu detaljno razumijeti sve mogućnosti koje će sustav omogućavati i kako se pojedine funkcionalnosti koriste i koja su im ograničenja. 
### 1.2.Opseg
Kako bi se poboljšalo zadovoljstvo studenata obrocima koji se poslužuju u varaždinskom studentkom restoranu, Studentski centar Varaždin (SCVZ) želi uvesti novi informacijski sustav za potporu rada restorana. Trenutno u studentskom restoranu ne postoji način recenzije obroka i praćenja statusa narudžbe, što rezultira nezadovoljstvom studenata kvalitetom i ponudom hrane. Recenziranje obroka u studentskom restoranu bi omogućilo voditelju menze da prati ocjene menija i, po potrebi, izmjenjuje njegov sadržaj ili ga u potpunosti ukloni iz ponude. Trenutno stanje ne omogućava praćenje statusa narudžbe što dovodi do toga da studenti nemaju uvid o tome kada će njihova narudžba biti poslužena. Jedan od problema s kojim se studentski restoran susreće je stvaranje gužve tijekom kritičnih sati i dugo čekanje u redu za blagajnu. Studenti bi voljeli unaprijed vidjeli koji se meniji poslužuju tijekom tjedna.
S obzirom na opisane probleme i nedostatke studentkog restorana te očekivanja korisnika, predlaže se izrada novog softverskog rješenja nazvanog MeniKritik. MeniKritik je potpuno novo rješenje koje će rješiti opisane probleme. Softversko rješenje je usmjereno isključivo studentima jer se za ulazak u aplikaciju koriste podatci s X-ice  ili studentki JMBAG. Osobe koje nemaju jedan od tih podataka ne mogu pristupiti aplikaciji. Također, sva studentska prava će se provjeravati u skladu s Informacijskim sustavom studentskih prava (ISSP).  
### 1.3.Definicije, akronimi i skraćenice
* SCVZ – Studentski centar Varaždin je ustanova koja pruža različite usluge i pogodnosti studentima koji studiraju u Varaždinu i okolici.
* ISSP – Informacijski sustav studentskih prava je sustav koji pruža studentima jednostavan pristup informacijama i uslugama vezanim uz njihova studentska prava.
* X-ica – identifikacijski dokument kojim se dokazuje status studenta. Osim toga, služi za ostvarenje povoljnije cijene prehrane u studentskom restoranu (menzi) za redovite studente. Na x-ici je dostupna određena svota novaca koju uplaćuje Ministarstvo znanosti i obrazovanja svakih 2 tjedna.
* JMBAG – Jedinstveni Matični Broj Akademskog Građana jedinstveno određuje svaku osobu akademske zajednice. Sastoji se od 10 znamenki.
* POS – „Point of Sale“ je računalni sustav za gotovinsku i bezgotovinsku naplatu na prodajnim mjestima.
### 1.4.Reference
˝ISSP Srce.˝ ISSP,2024.  [Online]. Available: https://issp.srce.hr/
### 1.5.Struktura dokumenta
U 2. poglavlju MeniKritik stavljamo u kontekst i odnos s drugim povezanim sustavima, opisujemo funkcije proizvoda, karakteristike korisnika koji će korstiti softversko rješenje i ograničenja koja mogu djelovati ograničavajuće na sam razvoj sustava. <br />
U 3. poglavlju definiramo funkcionalne zahtjeve za MeniKritik koje programeri i dizajneri trebaju uzeti u obzir tijekom osmišljavanja i implementacije softverskom rješenja.<br />
U 4. poglavlju definiramo nefunkcionalne zahtjeve za MeniKritik koji se odnose na izgled, upotrebljivost, performanse i sigurnost softvera. <br />
U 5. poglavlju su prikazane skice koje olakšavaju vizualizaciju interakcije korisnika sa sustavom.

## Općeniti opis
### 2.1.Perspektiva proizvoda
MeniKritik je zamišljen kao novi informacijski sustav za potporu rada restorana SCVZ-a i nije neovisan i samostalan sustav, već je dio većeg sustava koji obuhvaća različite procese u studentskom restoranu. Ovaj sustav integrira se s postojećim sustavima SCVZ-a kako bi pružio podršku u upravljanju narudžbama, recenzijama i poboljšanju ponude hrane. Softversko rješenje mora biti u mogućnosti integrirati se s bazom podataka SCVZ-a radi pohrane podataka o narudžbama i recenzijama, kao i s POS sustavom za evidenciju plaćanja. Sučelje koje koristi bazu podataka SCVZ-a omogućuje pristup podatcima o korisnicima, jelima i transakcijama. Sučelje s POS sustavom omogućuje slanje narudžbi i evidentiranje plaćanja. Softversko rješenje koristi operacijski sustav i nema potrebu izravno koristiti hardver ili komunikacijske tehnologije. MeniKritik bi trebao imati aplikaciju koju će koristiti krajnji korisnici na svojim mobilnim uređajima. 
### 2.2.Funkcije proizvoda 
Korisnici softverskog rješenja MeniKritik očekuju od softvera sljedeće mogućnosti:
* Recenziranje obroka
* Nagrade za recenziranje
* Naručivanje à la carte
* Praćenje statusa narudžbe
* Evidencija narudžbi
* Izvještaji o obrocima
### 2.3.Karakteristike korisnika
Korisnici koji će koristiti softversko rješenje MeniKritik su studenti koji posjećuju studentski restoran u Varaždinu, zaposlenici koji rade u studentskom restoranu i voditelj menze. Studenti koji će koristiti softverko rješenje imaju visoku razinu računalne i tehničke pismenosti te iskustvo s korištenjem sličnih sustava. Radnici u studentskom restoranu imaju zadovoljavajuću razinu računalne i tehničke pismenosti. Očekuje se da studenti i radnici u studentskom restoranu koriste softversko rješenje na svakodnevnoj bazi. Voditelj menze je korisnik koji također ima visoku razinu računalne i tehničke pismenosti, ali ne treba biti upoznat sa svim detaljima softverskog rješenja već treba biti upoznat s recenziranjem i ocjenjivanjem menija u restoranu kako bi mogao izmjenjivati i/ili ukloniti menije iz ponude.
### 2.4.Ograničenja
Ograničenja koja mogu djelovati ograničavajuće na razvoj softverskog rješenja uključuju: 
1. Zakonske i korporativne propise i regulative 
* GDPR odredbe - Softversko rješenje mora poštovati propise o zaštiti privatnosti podataka studenata prilikom pohrane i obrade osobnih podataka. 
* Fiskalizacija - Sustav mora biti usklađen s propisima o fiskalizaciji u smislu evidentiranja i prijavljivanja transakcija.

2. Hardverska ograničenja 
* Mobilni uređaji – Pošto se aplikacija za krajnje korisnike treba nalaziti na mobilnim uređajima, treba uzeti u obzir ograničenja baterije, memorije i procesorske moći uređaja, ali zato što sustav MeniKritik nije predviđen da bude izrazito zahtjevan, ovo ograničenje nije značajno.

3. Prilagodba drugim sustavima
* Integracija s postojećim sustavima - Moguće je da postojeći sustavi SCVZ-a imaju zastarjele tehnologije ili arhitekture koje mogu otežati ili zahtijevati prilagodbu softverskom rješenju.

4. Sigurnosna kritičnost aplikacije
* Osjetljivi podaci - Aplikacija mora biti dizajnirana s visokim standardima sigurnosti kako bi zaštitila osjetljive podatke studenata, poput osobnih podataka i financijskih informacija.
### 2.5.Pretpostavke i ovisnosti
Tijekom izrade softverskog rješenja ne očekuju se značajne promjene koje bi utjecale na izradu sustava. U budućnosti su moguće promjene zakonske regulative koje bi zahtjevale prilagodbu softverskog rješenja u smislu zaštite privatnosti podataka ili tehnološke promjene izlaska novog operacijskog sustava koja bi zahtjevala prilagodbu sučelja. 
### 2.6.Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.
## Funkcionalni zahtjevi
| Identifikator    |  |
| -------- | ------- |
| Zahtjev  |   |
| Obrazloženje |      |
| Način provjere    |    |
| Prioritet [1-5]    |     |
| Izvor/Porijeklo   | Voditelj menze   |

| Identifikator    |  |
| -------- | ------- |
| Zahtjev  |   |
| Obrazloženje |      |
| Način provjere    |    |
| Prioritet [1-5]    |     |
| Izvor/Porijeklo   | Voditelj menze   |

| Identifikator    |  |
| -------- | ------- |
| Zahtjev  |   |
| Obrazloženje |      |
| Način provjere    |    |
| Prioritet [1-5]    |     |
| Izvor/Porijeklo   | Voditelj menze   |

| Identifikator    |  |
| -------- | ------- |
| Zahtjev  |   |
| Obrazloženje |      |
| Način provjere    |    |
| Prioritet [1-5]    |     |
| Izvor/Porijeklo   | Voditelj menze   |

| Identifikator    |  |
| -------- | ------- |
| Zahtjev  |   |
| Obrazloženje |      |
| Način provjere    |    |
| Prioritet [1-5]    |     |
| Izvor/Porijeklo   | Voditelj menze   |

| Identifikator    |  |
| -------- | ------- |
| Zahtjev  |   |
| Obrazloženje |      |
| Način provjere    |    |
| Prioritet [1-5]    |     |
| Izvor/Porijeklo   | Voditelj menze   |

| Identifikator    |  |
| -------- | ------- |
| Zahtjev  |   |
| Obrazloženje |      |
| Način provjere    |    |
| Prioritet [1-5]    |     |
| Izvor/Porijeklo   | Voditelj menze   |

| Identifikator    |  |
| -------- | ------- |
| Zahtjev  |   |
| Obrazloženje |      |
| Način provjere    |    |
| Prioritet [1-5]    |     |
| Izvor/Porijeklo   | Voditelj menze   |






