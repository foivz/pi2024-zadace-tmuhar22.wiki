# Specifikacija softverskih zahtjeva za Sustav za praćenje narudžbi u studentskom restoranu<br />
<br />

####  Kolegij: Programsko inženjerstvo<br />Akademska godina: 2023/2024<br />Autor: Tin Muhar<br />Datum: Ožujak 2024. godine
<br />
<br />

 ## 1.Uvod
 ### 1.1.Svrha
Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za softver namijenjen praćenju preferencija studenata i njihovih povratnih informacija kako bi se kontinuirano poboljšala kvaliteta usluge i ponuda hrane. Ciljana skupina specifikacije zahtjeva su dizajneri, programeri, projekt menadžeri koji će izrađivati i implementirati sustav. Također, ovaj je dokument namijenjen i testerima koji će provjeriti ispravnost rješenja te sve zahtjeve koji trebaju biti ukomponirani u sustav. Ovaj će dokument biti koristan za studente i radnike u studentskom restoranu koji iz njega mogu detaljno razumijeti sve mogućnosti koje će sustav omogućavati i kako se pojedine funkcionalnosti koriste i koja su im ograničenja. 
### 1.2.Opseg
Kako bi se poboljšalo zadovoljstvo studenata obrocima koji se poslužuju u varaždinskom studentkom restoranu, Studentski centar Varaždin (SCVZ) želi uvesti novi informacijski sustav za potporu rada restorana. Trenutno u studentskom restoranu ne postoji način recenzije obroka i praćenja statusa narudžbe, što rezultira nezadovoljstvom studenata kvalitetom i ponudom hrane. Recenziranje obroka u studentskom restoranu bi omogućilo voditelju menze da prati ocjene menija i, po potrebi, izmjenjuje njegov sadržaj ili ga u potpunosti ukloni iz ponude. Trenutno stanje ne omogućava praćenje statusa narudžbe što dovodi do toga da studenti nemaju uvid o tome kada će njihova narudžba biti poslužena. Jedan od problema s kojim se studentski restoran susreće je stvaranje gužve tijekom kritičnih sati i dugo čekanje u redu za blagajnu. Studenti bi voljeli unaprijed vidjeli koji se meniji poslužuju tijekom tjedna.
S obzirom na opisane probleme i nedostatke studentkog restorana te očekivanja korisnika, predlaže se izrada novog softverskog rješenja nazvanog MeniKritik. MeniKritik je potpuno novo rješenje koje će rješiti opisane probleme. Softversko rješenje se dijeli na funkcionalnosti za studente koji za ulazak u aplikaciju koriste podatke s X-ice  ili studentki JMBAG i na funkcionalnosti za radnike u studentskom restoranu. Sva studentska prava će se provjeravati u skladu s Informacijskim sustavom studentskih prava (ISSP).  
### 1.3.Definicije, akronimi i skraćenice
* SCVZ – Studentski centar Varaždin je ustanova koja pruža različite usluge i pogodnosti studentima koji studiraju u Varaždinu i okolici.
* ISSP – Informacijski sustav studentskih prava je sustav koji pruža studentima jednostavan pristup informacijama i uslugama vezanim uz njihova studentska prava.
* X-ica – identifikacijski dokument kojim se dokazuje status studenta. Osim toga, služi za ostvarenje povoljnije cijene prehrane u studentskom restoranu (menzi) za redovite studente. Na x-ici je dostupna određena svota novaca koju uplaćuje Ministarstvo znanosti i obrazovanja svakih 2 tjedna.
* JMBAG – Jedinstveni Matični Broj Akademskog Građana jedinstveno određuje svaku osobu akademske zajednice. Sastoji se od 10 znamenki.
* POS – „Point of Sale“ je računalni sustav za gotovinsku i bezgotovinsku naplatu na prodajnim mjestima.
### 1.4.Reference
˝ISSP Srce.˝ ISSP,2024.  [Online]. Available: https://issp.srce.hr/

<br />

˝SCVZ - Studentski centar u Varaždinu˝ 2024.  [Online]. Available: https://www.scvz.unizg.hr/

<br />

˝General Data Protection Regulation Compliance˝, GDPR, 2024.  [Online]. Available: https://gdpr.eu/

<br />

˝Zakon o fiskalizaciji u prometu gotovinom˝, 2024.  [Online]. Available: https://www.zakon.hr/z/548/Zakon-o-fiskalizaciji-u-prometu-gotovinom

 ### 1.5.Struktura dokumenta
U **2. poglavlju** MeniKritik stavljamo u kontekst i odnos s drugim povezanim sustavima, opisujemo funkcije proizvoda, karakteristike korisnika koji će korstiti softversko rješenje i ograničenja koja mogu djelovati ograničavajuće na sam razvoj sustava.
 
<br />

U **3. poglavlju** definiramo funkcionalne zahtjeve za MeniKritik koje programeri i dizajneri trebaju uzeti u obzir tijekom osmišljavanja i implementacije softverskom rješenja.

<br />

U **4. poglavlju** definiramo nefunkcionalne zahtjeve za MeniKritik koji se odnose na izgled i upotrebljivost softvera. 

<br />

U **5. poglavlju** su prikazane skice koje olakšavaju vizualizaciju interakcije korisnika sa sustavom.

## 2. Općeniti opis
### 2.1.Perspektiva proizvoda
MeniKritik je zamišljen kao novi informacijski sustav za potporu rada restorana SCVZ-a i nije neovisan i samostalan sustav, već je dio većeg sustava koji obuhvaća različite procese u studentskom restoranu. Ovaj sustav integrira se s postojećim sustavima SCVZ-a kako bi pružio podršku u upravljanju narudžbama, recenzijama i poboljšanju ponude hrane. Softversko rješenje mora biti u mogućnosti integrirati se s bazom podataka SCVZ-a radi pohrane podataka o narudžbama i recenzijama, kao i s POS sustavom za evidenciju plaćanja. Softversko rješenje koristi operacijski sustav i nema potrebu izravno koristiti hardver ili komunikacijske tehnologije. MeniKritik bi trebao imati aplikaciju koju će koristiti krajnji korisnici na svojim mobilnim uređajima, stolnim računalima i tabletima. 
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
## 3. Funkcionalni zahtjevi
| Identifikator    | FZ-1 |
| -------- | ------- |
| Zahtjev  |  Sustav će omogućiti studentima prijavu u aplikaciju. |
| Obrazloženje |   MeniKritik treba omogućiti studentima ulazak u aplikaciju putem prijave koja se sastoji od JMBAG-a i lozinke.   |
| Način provjere    |   Unošenje ispravnog JMBAG-a i lozinke treba omogućiti korisniku ulazak u aplikaciju i daljnji rad u aplikaciji. Neispravno uneseni podatci trebaju javiti poruku greške i onemogućiti ulazak u aplikaciju. |
| Prioritet [1-5]    |  1   |
| Izvor/Porijeklo   | Voditelj menze   |

Skica zaslona za prijavu u aplikaciju
![Skica prijave u aplikaciju](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-03-24%20215459.png)

| Identifikator    | FZ-2 |
| -------- | ------- |
| Zahtjev  |Sustav će omogućiti studentima recenziranje obroka u aplikaciji.   |
| Obrazloženje |  Studenti imaju priliku recenzirati jelo koje su netom konzumirali. Studenti jednu narudžbu mogu recenzirati samo jednom. U sustavu se treba nalaziti narudžba vezana uz studenta i jelo koje je naručio kako bi mogao dati recenziju. Narudžba ne smije biti starija od 24 sata. Obroci bi se trebali ocjenjivati na skali od 1, koja označava najlošiju ocjenu, do 5 koja označava najbolju ocjenu. Ocjene se daju za okus, a potom i za količinu hrane. Na kraju treba postojati opcionalno polje koje korisniku omogućava davanje dodatnih komentara.  |
| Način provjere    | Kako bi se ova funkcionalnost ispitala moraju biti ispunjeni sljedeći uvjeti: Korisnik ne smije imati mogućnost recenziranja istog jela više puta, u sustavu se ne smiju moći recenzirati narudžbe koje su starije od 24 sata, ocjene moraju biti u rasponu od 1 do 5 i recenzija mora sadržavati 3 dijela, jedan za ocjenu okusa, jedan za ocjenu količine hrane i jedno opcionalno polje za dodatne komentare.   |
| Prioritet [1-5]    |  1   |
| Izvor/Porijeklo   | Voditelj menze   |

Skica zaslona za recenziju obroka
![Recenzija obroka](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-03-24%20210209.png)

| Identifikator    | FZ-3 |
| -------- | ------- |
| Zahtjev  | Sustav će omogućiti skupljanje poklon bodova koji se mogu pretvoriti u kupone.  |
| Obrazloženje |   Nakon stvaranja recenzije korisnicima se poklanjaju poklon bodovi koje se mogu pretvoriti u kupone. Kuponima će studenti moći platiti narudžbu. Studentu bi se trebao smanjiti saldo kupona prilikom evidentiranja narudžbe plaćene kuponima.   |
| Način provjere    |  Studentu bi se nakon recenzije trebali dodijeliti poklon bodovi koji se mogu pretvoriti u kupone ako je student sakupio dovoljno bodova. Treba biti omogućeno plaćanje narudžbi s kuponima. Nakon plaćanja kuponom, njegov se saldo treba smanjiti prilikom evidencije narudžbe.   |
| Prioritet [1-5]    |  2   |
| Izvor/Porijeklo   | Voditelj menze   |

| Identifikator    | FZ-4 |
| -------- | ------- |
| Zahtjev  | Sustav će omogućiti studentima stvaranje a la carte narudžbi kroz aplikaciju  |
| Obrazloženje |   Kako bi se smanjilo čekanje tijekom kritičnih sati u menzi, sustav bi trebao omogućiti stvaranje a la carte narudžbe kroz aplikaciju umjesto naručivanja na blagajni menze.   |
| Način provjere    |  Korisnicima bi u aplikaciji trebale biti vidljive sve moguće narudžbe koje su dostupne za taj dan. Nakon odabira narudžbe, ona se treba upisati u sustav i treba biti vidljiva radnicima u studentskom restoranu. Narudžbe koje su naručene na ovaj način trebaju se moći platiti kreditnim karticama i treba biti omogućeno korištenje kupona za plaćanje.   |
| Prioritet [1-5]    |  2   |
| Izvor/Porijeklo   | Voditelj menze   |

Skica zaslona za narudžbe a la carte
![Narudžbe a la carte](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-03-24%20211632.png)

| Identifikator    |FZ-5  |
| -------- | ------- |
| Zahtjev  | Sustav će omogućiti evidentiranje narudžbi napravljenih na blagajni.  |
| Obrazloženje |  Zaposlenici mogu evidentirati uobičajene narudžbe napravljene na blagajni, a pri tome mora se zabilježiti kojem studentu narudžba pripada prema identifikacijskom broju X-ice. Radi lakše evidencije, aplikacija će omogućiti samo upis narudžbe cijelog menija.    |
| Način provjere    |  Sustav mora omogućiti evidentiranje narudžbi koje su napravljene na blagajni na način da se uz svaku narudžbu mora upisati broj X-ice studenta koji je naručio jelo. Narudžba se treba spremiti u sustav i uz svaku narudžbu mora pisati broj X-ice kako bi se znalo koji je student naručio koje jelo.  |
| Prioritet [1-5]    |  1   |
| Izvor/Porijeklo   | Voditelj menze   |

| Identifikator    |FZ-6  |
| -------- | ------- |
| Zahtjev  | Sustav će omogućiti ispis podataka o brzini pripreme obroka.  |
| Obrazloženje |  Kako bi se zaposlenicima omogućio uvid u stanje, kroz modul za izvještavanje, sustav bi trebao omogućiti izvještavanje o brzini pripreme narudžbi. Podatci o brzini pripreme će se koristiti kao indikator da određena stavka iz popisa a-la-carte jela stvara gužvu te bi se trebala prilagoditi ili u potpunosti maknuti iz ponude.    |
| Način provjere    |   Sustav bi trebao bilježiti vremena kada je narudžba zadana, kada je krenula priprema jela, kada je priprema gotova i kada je narudžba poslužena. Razlika u vremenu kada je jelo posluženo i kada je narudžba zadana predstavlja vrijeme koje je bilo potrebno za isporuku narudžbe. |
| Prioritet [1-5]    |  4   |
| Izvor/Porijeklo   | Voditelj menze   |

| Identifikator    | FZ-7 |
| -------- | ------- |
| Zahtjev  |  Sustav će omogućiti zaposlenicima ručni unos menija za svaki dan u tjednu. |
| Obrazloženje |   Za svaki dan u tjednu radnici studentskog restorana unose tri menija, gdje svaki od njih mora imati po jednu od stavki iz svake od sljedećih kategorija: juha, glavno jelo, prilog, desert.   |
| Način provjere    |  Svaki dan mora imati unesena tri menija. Prilikom unosa stavki u meni, sva polja moraju biti unesena. Ako neka kategorija nema niti jednu stavku, sustav treba vratiti grešku.  |
| Prioritet [1-5]    |  2   |
| Izvor/Porijeklo   | Voditelj menze   |

Skica zaslona za definiranje menija
![Definiranje menija](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-03-24%20220418.png)

| Identifikator    | FZ-8 |
| -------- | ------- |
| Zahtjev  | Sustav će izraditi izvještaj koji će sadržavati podatke o najpopularnijim jelima za određeni dan/tjedan/mjesec.  |
| Obrazloženje |   Sustav bi trebao izrađivati izvještaje koji će prikazivati najpopularnija jela za određeni dan/tjedan/mjesec na način da iz sustava uzima podatke o jelima koja se najčešće naručuju.   |
| Način provjere    | U izvještaju se trebaju nalaziti sva jela poredana po učestalosti naručivanja. Izvještaj treba biti strukturiran tako da su na vrhu popisa jela koja se najčešće naručuju, a na dnu jela koja se najrjeđe naručuju. Na popisu se ne smije nalaziti jelo koje nije u katalogu svih dostupnih jela.   |
| Prioritet [1-5]    | 3    |
| Izvor/Porijeklo   | Voditelj menze   |

## 3.1.Dinamika realizacije zahtjeva (engl. Apportioning of requirements)
U inicijalnoj verziji softvera biti će realizirani zahtjevi sa najvećim prioritetom i dva zahtjeva s prioritetom 2. To uključuje:
* FZ-1 - Sustav će omogućiti studentima prijavu u aplikaciju.
* FZ-2 - Sustav će omogućiti studentima recenziranje obroka u aplikaciji.
* FZ-5 - Sustav će omogućiti evidentiranje narudžbi napravljenih na blagajni.
* FZ-7 - Sustav će omogućiti zaposlenicima ručni unos menija za svaki dan u tjednu.
* FZ-4 - Sustav će omogućiti studentima stvaranje a la carte narudžbi kroz aplikaciju.

<br />
 
U narednim verzijama planirana je realizacija ostalih zahtjeva:
* FZ-3 – Sustav će omogućiti skupljanje poklon bodova koji se mogu pretvoriti u kupone.
* FZ-6 – Sustav će omogućiti ispis podataka o brzini pripreme obroka
* FZ-8 – Sustav će izraditi izvještaj koji će sadržavati podatke o najpopularnijim jelima za određeni dan/tjedan/mjesec.

## 4. Nefunkcionalni zahtjevi
### 4.1. Izgled softvera
NFZ-1 -Sustav će imati prilagodljivo korisničko sučelje koje se prilagođava različitim veličinama ekrana i uređajima. Ovo uključuje osiguravanje da se sučelje pravilno prikazuje na računalima, tabletima i mobilnim uređajima te da se omogući optimalno korisničko iskustvo bez obzira na veličinu ekrana.
### 4.2. Upotrebljivost softvera
NFZ-2 - Softver treba sadržavati softverska pomagala za čitanje ekrana, prilagodbu veličine fontova i kontrasta radi olakšavanja korištenja osobama s oštećenjem vida.

## 5. Skice zaslona
Skica zaslona za prijavu u aplikaciju
![Skica prijave u aplikaciju](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-03-24%20215459.png)

Skica zaslona za recenziju obroka
![Recenzija obroka](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-03-24%20210209.png)

Skica zaslona za narudžbe a la carte
![Narudžbe a la carte](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-03-24%20211632.png)

Skica zaslona za praćenje statusa narudžbe
![Status narudžbe](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-03-24%20213450.png)

Skica zaslona za definiranje menija
![Definiranje menija](https://github.com/foivz/pi2024-zadace-tmuhar22/blob/master/Documentation/Snimka%20zaslona%202024-03-24%20220418.png)