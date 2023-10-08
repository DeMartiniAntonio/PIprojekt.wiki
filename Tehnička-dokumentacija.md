# 1. Specifikacija korisničkih zahtjeva
## 1.1 Namjena dokumenta
Ovaj dokument je namijenjen članovima projektnog tima koji su odgovorni za implementaciju i verifikaciju cjelokupnog sustava, te također i naručitelju same aplikacije. U ovom dokumentom će se razraditi svi bitni aspekti same aplikacije, funkcionalne i nefunkcionalne korisničke zahtjeve kako bi se olakšao pristup aplikaciji programerima, sustavskim analitičarima i ostalim stručnim osobama.
## 1.2 Korisnici aplikacije
*  **Administrator** – uloga u aplikaciji s najvećom ovlasti. Administrator provjerava valjanost podataka prilikom registracije organizacije i moderatora te odbija ili prihvaća njihov zahtjev za registracijom. Administrator isto tako provjerava valjanost podataka prijavljenog događaja od strane organizacije te odobrava ukoliko je prijava važeća i dodjeljuje moderatora tom događaju
*  **Moderator** – uloga u aplikaciji koja se dodjeljuje osobi koja je odgovorna za generiranje i praćenje turnira određenog događaja. Moderator je osoba zadužena za nazor dodijeljenog događaja.
*  **Organizacija** – organizacija ili organizator može biti bilo koji oblik sportske udruge, sportskog kluba ili bilo kakav  oblik organizacije zadužene za organiziranje sportskog događaja. Uloga organizacije je prijavljivanje sportskog događaja u aplikaciju, to jest, prijavljivanje turnira u određenom sportu za taj događaj 
*  **Registrirani korisnik** – uloga u aplikaciji u kojoj se korisnik može prijaviti se na turnir sa tim timom. Odobren mu je pregled svih turnira i pregled tih turnira kao i pregled statistika odigranog turnira.
*  **Neregistrirani korisnik** – osoba koja nije registrirana u sustav ima mogućnost samo pregleda turnira i registracije u sustav.
## 1.3 Funkcionalni zahtjevi


Oznaka | Naziv | Kratki opis 
------ | ----- | ----------- 
F01 | Početna stranica | Prikaz svih prijavljenih događaja i pretraživanje sportova, timova, igrača, događaja i organizacija.
F02 | Login i registracija | Registracija u aplikaciju kao neka organizacija koja organizira sportski događaj ili kao običan korisnik koji se može prijaviti za organizirani sportski događaj. Također, registracija kao moderator koji u suradnji sa organizatorima upravlja tijek događaja u aplikaciji. 
F03 | Pregled korisničkog računa | Svaki korisnik će imati pristup svom korisničkom računu na kojem će biti prikazane osnovne informacije. Moderator će uz to imati popis događaja koje je odradio ili događaje za koje je trenutno zadužen. Korisnik će imati uvid u prijavljene događaje, statistiku te timove kojim pripada. 
F04 | Kreiranje tima | Forma koju ispunjava korisnik koji kreira tim, kada se forma ispuni korisnik dobiva jedinstveni kod koji korisnik prosljeđuje drugim korisnicima koje korisnik želi u svom timu. 
F05 | Prijava sportskog događaja | Prijaviti sportski događaj mogu samo korisnici koji su prijavljeni kao sportska organizacija. Prijavu će izvršiti tako da popune obrazac za prijavu. Svaka prijava mora biti odobrena od strane administratora. 
F06 | Prijava za sportski događaj | Prijavu za sportski događaj mogu napraviti korisnici koji imaju osnovan tim. Prijavu će izvršiti tako da popune obrazac za prijavu 
F07 | Izvještaji | Izvještaj o odigranom turniru koji se odnosi na općenite informacije o turniru te ishod turnira. Izvještaj o timu koji sadrži općenite informacije o timu te isto tako i informacije o turnirima na kojima su sudjelovali 
F08 | Unos rezultata | Forma koju moderator koristi za vrijeme događaja, gdje upisuje rezultate te igrače koji su ostvarili pogodak.| Administrator ima prikaz generiranih zahtjeva za određeni događaj, koje on može odobriti ili odbiti, također dodjeljuje moderatora događaju. 
F10 | Generiranje događaja | Moderator na početku događaja odabire strukturu te generira raspored utakmica (po skupinama, eliminacijski turnir itd.) 
F11 | Pregled turnira | Forma koja će prikazivati turnire s mogućnošću filtriranja prošlih i onih koji će se tek održati. Turniri su sortirani po datumu s mogućnošću sortiranja po vrsti sporta. Također, postoji opcija da se klikom na nadolazeći događaj može prijaviti na navedeni turnir. Odabirom odigranog turnira se otvara izvještaj s podatcima navedenog turnira. 
F12 | Generiranje timova | Korisnik ukoliko nema prethodno dogovoren tim može odabrati opciju da se sam prijavi te će mu se, ukoliko se skupi dovoljno igrača za tim, dodijeliti tim, inače će dobiti povratnu poruku da se tim nije uspio sastaviti 

## 1.4 Nefunkcionalni zahtjevi
**Performanse**
* aplikacija more imati kratko vrijeme odaziva
* velika brzina procesuiranja podataka

**Sigurnost**
* Korištenje u aplikacije je zaštićen korisničkim imenom i lozinkom
* Mogućnosti korištenja su podijeljena po ulogama korisnika

**Dostupnost**
* Usluge koje aplikacija pruža moraju biti dostupne bez prekida, odnosno 0-24h, 7 dana u tjednu.
*Aplikacija mora biti dostupna na svim Windows platformama.

**Dizajn**
* Korisničko sučelje mora biti user-friendly kako bi korisnicima omogućili čim jednostavnije snalaženje.
* Unutar same aplikacije treba implementirati pomoć korisnicima koja se prikazuje u obliku dijaloškog okvira te daje dodatne upute o formi na kojoj se korisnik nalazi.

**Skalabilnost**
* Sustav mora zadovoljiti zahtjeve za performansama i u slučaju povećanja broja korisnika

# 2. Specifikacija dizajna proizvoda
## 2.1 Namjena aplikacije (Antonio De Martini)
Aplikacija koju izrađujemo služi za organizaciju sportskih događaja. Aplikacija služi za prijavu sportskih događaja, prijavu timova za sportski događaj te generiranje slijeda turnira. Cilj aplikacije je olakšavanje organizacije sportskog događaja, prijavljivanje timova od strane korisnika kojim će pristupiti određenom sportskom događaju i automatizaciji generiranja turnira i pohrani podataka koji su bitni za taj događaj. Svrha aplikacije je da organizator sportskog događaja može prijaviti događaj u nekoliko klikova, što znači da organizatoru olakšan proces organiziranja događaja. Korisnici aplikacije mogu brzo i jednostavno pregledati sve nadolazeće događaje na koje se mogu prijaviti ili pregledati detalje svih odigranih turnira. Korisniku se olakšava prijava tima za događaj kojem želi pristupiti, a to znači da na dan turnira igrači ne moraju dolaziti nekoliko sati prije samog turnira kako bi prijavili tim za taj turnir. Još jedan cilj aplikacije je olakšati i ubrzati proces generiranja turnira za moderatora. Moderatori pomoću aplikacije nisu prisiljeni dolaziti nekoliko sati prije turnira popisivati timove, zatim raspoređivati timove u grupe i raditi raspored utakmica iz razloga što aplikacija to radi za njih.

## 2.2 Namjena dokumenta (Antonio De Martini)
Namjena ovog dokumenta je detaljno razraditi svaku od funkcionalnosti koje su u tablici navedene i koje aplikacija u svom radu mora zadovoljiti. Ovim dokumentom obuhvatit će se svi aspekti i funkcionalnosti aplikacije koji će se detaljno razraditi.

## 2.3 Pohrana podataka aplikacije (Antonio De Martini)
Koristit će se relacijska baza podataka u koju će se pohranjivati svi podatci potrebni za rad aplikacije. Kroz detaljan opis funkcionalnosti će se objasniti koje su sve tablice potrebne i za što se te tablice koriste.

## 2.4 Arhitektura sustava (Antonio De Martini)
Arhitektura sustava je jednostavna. Korisnici putem računala koriste aplikaciju koja neprekidno komunicira s bazom podataka te u arhitekturi ne postoji ne postoji više elemenata osim prethodno navedenih. Arhitektura sustava ne ovisi o ulozi korisnika.

## 2.5 Korištenje aplikacije (Veronika Tvrdy)
Korištenje aplikacije prikazano je na dijagramu slučaja korištenja iz kojega je vidljivo kako registrirani korisnik i organizacija mogu pristupiti prijavi u aplikaciju nakon čega im se omogućuje kreiranje tima, pristup timu i prijava na turnir. Također mogu pristupiti opciji pomoć i pregledu korisničkog računa. Organizacija još dodatno može prijaviti događaj. Moderator ima sve mogućnosti koje su opisane za prijašnje dvije uloge te dodatno pregled izvještaja, pokretanje turnira i pregled događaja. Administrator kao najviša uloga u hijerarhiji uloga ima sve mogućnosti koje imaju niže razine koje se proširuju s mogućnošću dodjele moderatora događaju i pregledu zahtjeva za kreiranje događaja kojeg može odobriti ili odbiti. 

[![UCfinal](https://user-images.githubusercontent.com/93344998/177872126-0b94d3a1-ae1b-439e-b2f2-5aeb7240a3fc.png)](https://user-images.githubusercontent.com/93344998/177872126-0b94d3a1-ae1b-439e-b2f2-5aeb7240a3fc.png)

## 2.6 Model baze podataka (Veronika Tvrdy)
ERA model baze podataka izrađen je u alatu MySQL Workbench te sadrži jedanaest relacija i četiri slaba entiteta koja su kreirana kako bi se adekvatno realizirala veza više na više. 

[![ERA final](https://user-images.githubusercontent.com/93344998/177874538-c579174b-a2a0-4a98-84b7-c565252b225b.png)](https://user-images.githubusercontent.com/93344998/177874538-c579174b-a2a0-4a98-84b7-c565252b225b.png)

Prikazani ERA model bio nam je temelj za izradu fizičke baze podataka, Microsoft SQL Server Management Studio nakon izrađene baze omogućuje prikaz njezina dijagrama koji uključuje sve kreirane relacije i njihove veze.

[![Prikaz u bazi](https://user-images.githubusercontent.com/93344998/177874627-754a89a1-16eb-498b-8a08-0b5e7ef56439.jpg)](https://user-images.githubusercontent.com/93344998/177874627-754a89a1-16eb-498b-8a08-0b5e7ef56439.jpg)

## 2.7 Početna stranica (Niki Hercigonja)
### 2.7.1 Opis
Početna stranica prikazuje sve događaje koji su odobreni od strane administratora, tj. Koji su aktivni ili su se već odvili. Ti događaji se mogu filtrirati po vrsti sporta te  ovisno o tome da li je događaj u tijeku tj. Može li se još prijaviti na događaj, i da li je događaj prošao. Također imamo mogućnost pretraživanja igrača, timova i organizacija. Na vrhu imamo i menu traku, koja ovisi o kojem je korisniku riječ, tj. Koji je korisnik prijavljen. Ako je prijavljen samo običan korisnik onda on vidi dodatno „Kreiraj tim“, ako je prijavljen moderator on uz opciju registriranog korisnika također vidi i opciju „Dodijeljeni događaji“, ako je prijavljen administrator on uz opciju običnog korisnika također ima opciju „Odobri događaje“. Neregistrirani korisnik ima mogućnost pregleda događaja, igrača, timova i organizacija, ali ako želi osnovati tim te se prijaviti na određene događaje mora se prijaviti. Stoga dodatne opcije su mu „Prijava“ i „Registracija“.

### 2.7.2 Početna stranica opisana dijagramom klasa
Za početnu stranicu koristit ćemo klase navedene na sljedećem dijagramu. Podatke koje dohvaćamo iz baze podataka mogu vidjeti svi korisnici te ćemo koristiti sljedeće metode za dohvaćanje tih podataka: „DohvatiPopisIgraca()“, „DohvatiPopisTimova“, „DohvatiPopisOrganizacija“, „DohvatiPopisDogađaja“. Ova stranica ne zahtjeva nikakva kreiranja novih instanci ili slično, stoga nema potrebe previše govoriti o njoj. Najbolje ćemo opisati ovu funkcionalnost prikazom formi.

[![OpcijeAdminaDijagramKlasa](https://user-images.githubusercontent.com/72389825/167315004-c99522f9-cc8b-4de5-a9cd-aeda44f59a03.jpeg)](https://user-images.githubusercontent.com/72389825/167315004-c99522f9-cc8b-4de5-a9cd-aeda44f59a03.jpeg)


### 2.7.3 Model podataka
Model podataka početne stranice sadrži nekoliko osnovnih tablica podataka iz baze poput „Korisnik“ gdje su spremljeni svi podatci o korisnicima poput registriranog korisnika, moderatora te administratora. Korisnik organizacija ćemo spremati u posebnu tablicu zbog razloga što oni imaju drugačije osobne podatke te drugačiju ulogu u aplikaciji. Uloga organizacije je da kreira neki događaj, tj. kao što vidimo iz modela podataka organizacija može kreirati koliko god događaja dok događaj može imati samo jednog organizatora. Organizacija nema mogućnost prijave na događaj. Također posebno moramo istaknuti tablicu „clanovi_tima“, ovdje se spremaju svi članovi nekog tima. Što znači da korisnik zapravo može biti dio više timova.  

[![ModelPodatakaPocetna](https://user-images.githubusercontent.com/72389825/167315025-47b1bac0-e9d5-44a5-be34-2d04559e0e3b.png)](https://user-images.githubusercontent.com/72389825/167315025-47b1bac0-e9d5-44a5-be34-2d04559e0e3b.png)


### 2.7.4 Prikaz forme potrebne za realizaciju Početne stranice
Postoje 4 vrste početnih stranica, kao što je rečeno prije. Ovdje ćemo prikazati forme za „Neregistriranog korisnika“, „Registriranog korisnika“ , „Moderatora“ , „Administratora“ i „Organizacije“. Forme se razlikuju ovisno o ulozi korisnika te njihovim dodatnim funkcionalnostima.

[![PočetnaNeregistrirani](https://user-images.githubusercontent.com/72389825/167315056-c7fa0f61-5640-411e-b179-8645d2009f9f.PNG)](https://user-images.githubusercontent.com/72389825/167315056-c7fa0f61-5640-411e-b179-8645d2009f9f.PNG)


Ova forma iznad se otvara prilikom ulaska u aplikaciju. Korisnik ima mogućnost prijave ili registracije tako da odabere iz izbornika (na vrhu forme) opciju „Prijavi se“ ili „Registriraj se“.
Sljedeća forma koju ćemo prikazati je forma Registriranog korisnika.

[![PočetnaRegistrirani](https://user-images.githubusercontent.com/72389825/167315063-4aadf6cb-7f27-479f-a9ff-cf5e977e8f65.PNG)](https://user-images.githubusercontent.com/72389825/167315063-4aadf6cb-7f27-479f-a9ff-cf5e977e8f65.PNG)

Forma za registriranog korisnika nam daje dodatne mogućnosti u izborniku kao što je „Kreiraj tim“ i „Profil“. Opcija profil otvara nam formu u kojoj je prikazan korisnički račun te sve potrebne informacije te statistike.
Sljedeća forma je forma moderatora. Ova forma prikazuje dodatnu opciju u izborniku za pregled dodijeljenih događaja prijavljenom moderatoru, ta opcija se zove „Dodijeljeni događaji“. Također primjećujemo kako moderator također ima opciju „Kreiraj tim“.

[![PočetnaModerator](https://user-images.githubusercontent.com/72389825/167315069-0f2787c1-ca54-436f-a701-1b90bea9699c.PNG)](https://user-images.githubusercontent.com/72389825/167315069-0f2787c1-ca54-436f-a701-1b90bea9699c.PNG)


Forma administratora pod dodatne mogućnosti ima „Odobravanje događaja“. Također možemo primijetiti kako i administrator također ima mogućnost kreiranja tima

[![PočetnaAdministrator](https://user-images.githubusercontent.com/72389825/167315076-19de9fe7-59e9-44da-91f5-47f75facf372.PNG)](https://user-images.githubusercontent.com/72389825/167315076-19de9fe7-59e9-44da-91f5-47f75facf372.PNG)

Na kraju imamo i početnu stranicu za organizacije koja za dodatnu mogućnost ima „Prijavi sportski događaj“. Ta funkcionalnost omogućava kreiranje novog događaja, no taj događaj mora biti odobren od strane administratora.

[![PočetnaOrganizacija](https://user-images.githubusercontent.com/72389825/167315078-df731ee7-17b0-478d-9595-d0962a513fcf.PNG)](https://user-images.githubusercontent.com/72389825/167315078-df731ee7-17b0-478d-9595-d0962a513fcf.PNG)


## 2.8  Detaljna specifikacija Prijava i registracija (Antonio De Martini)
### 2.8.1 Detaljna specifikacija Registracija
U detaljnoj specifikaciji funkcionalnosti registracije će se obraditi slučajevi korištenja za svakog korisnika. Korisnici se dijele na običnog korisnika, organizaciju i moderatora. 
#### 2.8.1. Naziv
Registracija

#### 2.8.1.1 Opis
Slučaj korištenja aktiviraju neregistrirani korisnici. Korisnici se mogu registrirati u sustav kao običan korisnik, organizacija i moderator. Prilikom registracije korisnika kao običnog korisnika, aplikacija sama provjerava valjanost podataka te dodaje korisnika u sustav. S druge strane, prilikom registracije kao organizacije i moderatora, administrator aplikacije provjerava validnost unesenih podataka te nakon provjere šalje tim korisnicima obavijest o odobrenju zahtjeva za registraciju, to jest, ukoliko prijava nije važeća šalje obavijest kako registracija nije valjana.

#### 2.8.1.2 Scenarij Registracija
1. Korisnik odabire ulogu korisnika s kojom se želi registrirati u sustav
2. Korisnik pristupa formi za registraciju
3. Sustav otvara forumu za unos podataka
4. Korisnik popunjava dobivenu formu
5. Provjera podataka
6. Sustav dodaje korisnika u aplikaciju

Iznimke:

3.a Ukoliko korisnik unese nevaljane podatke sustav prikazuje poruku pogreške. 

3.b Ukoliko se lozinka i ponovljena lozinka ne poklapaju sustav prikazuje poruku pogreške.

#### 2.8.1.3 Funkcionalnost Registracija opisana dijagramom slučaja korištenja
Dijagram korištenja prikazuje kako neregistrirani korisnik dolazi u interakciju sa sustavom za registraciju. Neregistrirani korisnik može zatražiti registraciju kao obični korisnik, moderator ili organizacija, gdje podatke za običnog korisnika provjerava aplikacija, a za ostale ovlasti podatke provjerava administrator. 

[![RegistracijaUC](https://user-images.githubusercontent.com/101211307/177880772-53c5be90-faa5-403f-9ee5-fc4e19fc53c1.jpg)](https://user-images.githubusercontent.com/101211307/177880772-53c5be90-faa5-403f-9ee5-fc4e19fc53c1.jpg)


#### 2.8.1.4 Slučaj korištenja Registracija opisan dijagramom aktivnosti 
U dijagramu aktivnosti je prikazan tijek postupka registracije. Proces počinje kada se korisnik želi registrirati u sustav odabirom vrste registracije, to jest, ulogu koju neregistrirani korisnik želi posjedovati. Aplikacija korisnicima otvara potrebnu formu u koju unose podatke. Običnim korisnicima aplikacija provjerava podatke te vrača obavijest o prihvaćenoj prijavi ili odbijenoj prijavi. Registracija kao moderator ili organizacija se razlikuje jedino po tome što administrator aplikacije provjerava valjanost unesenih podataka iz razloga što je potrebno zapravo identificirati da je organizacija (sportska udruga, razni klubovi i sl.) zapravo postojeća po unesenim podatcima ili da je osoba koja se želi registrirati kao moderator događaja zapravo osoba kojoj se mogu dodijeliti moderatorske ovlasti.

[![registracija](https://user-images.githubusercontent.com/101211307/177880922-73ab6b9c-a8f2-4cb2-969a-b3349e5e7529.jpg)](https://user-images.githubusercontent.com/101211307/177880922-73ab6b9c-a8f2-4cb2-969a-b3349e5e7529.jpg)

#### 2.8.1.5 Slučaj korištenja Registracije opisan dijagramom klasa
Dijagram klasa prikazuje sve klase potrebne za ovu funkcionalnost. Kod registracije su potrebne klase u kojima se definiraju informacije o svakom korisniku. U bazi podataka su spremljeni prethodno registrirani korisnici. Podatci koju su uneseni u formi prijava i podatci o prethodno registriranim korisnicima se uspoređuju prilikom odlučivanja uvažavanja prijave. Kod registracije moderatora ili organizacije, podatci se šalju administratoru te administrator ima metodu gdje pregledava podatke prijave te odobrava/odbija prijavu. 

[![Registracija (1)](https://user-images.githubusercontent.com/101211307/177881310-6f64b902-92b6-4c33-a605-5baa9107c55b.jpg)](https://user-images.githubusercontent.com/101211307/177881310-6f64b902-92b6-4c33-a605-5baa9107c55b.jpg)


#### 2.8.1.6 Model podataka
Model podataka prikazan je jednim dijelom ERA dijagrama gdje je prikazana tablica korisnika i tablica uloge koja se dodjeljuje korisniku tokom registracije.

[![ERARegistracija](https://user-images.githubusercontent.com/101211307/167305360-2f708bb3-7d85-4ac1-bf6e-54341ea43696.png)](https://user-images.githubusercontent.com/101211307/167305360-2f708bb3-7d85-4ac1-bf6e-54341ea43696.png)

Druga tablica se koristi za registraciju organizacije.

[![earaOrganizacija](https://user-images.githubusercontent.com/101211307/177935698-3a942f37-4bea-4ccf-a024-746232478aa5.png)](https://user-images.githubusercontent.com/101211307/177935698-3a942f37-4bea-4ccf-a024-746232478aa5.png)


#### 2.8.1.7 Dodatni zahtjevi i poslovna pravila
* Registracija običnog korisnika je uspješna samo ako korisnik unese valjane podatke
* Registracija moderatora i organizacije je uspješna samo ako administrator odobri zahtijeva nakon provjere valjanosti podataka

#### 2.8.1.8 Preduvjeti
* Korisnik nije prijavljen u sustav.

#### 2.8.1.9 Regulirajuća stanja
Nakon registracije, korisnik je dodan u tablicu „Korisnik“ te se njegova uloga sprema u „Uloga“

#### 2.8.1.10 Poruke u aplikaciji
* Ukoliko se odbije registracija moderatora ili organizacije ispisuje se „Vaša prijava je odbijena!“
* Ukoliko se odobri registracija moderatora ili organizacije ispisuje se „Vaša prijava je odobrena!“
* Kod registracije običnog korisnika ukoliko podatci nisu valjani ispisuje se „Podatci nisu valjani!“
* Kod registracije običnog korisnika ukoliko podatci je prijava valjana ispisuje se „Uspješno ste se registrirali

#### 2.8.1.11 Forma za registraciju
Forma za registraciju običnog korisnika:


[![RegistracijaKorisnikaForm](https://user-images.githubusercontent.com/101211307/167305564-b3262916-77fd-476b-bda9-df64e154557a.png)](https://user-images.githubusercontent.com/101211307/167305564-b3262916-77fd-476b-bda9-df64e154557a.png)

Forma za registraciju organizacije:

[![RegistracijaOrganizacijeForma](https://user-images.githubusercontent.com/101211307/167305607-cc26b136-85d0-4b29-a06a-3ec0aa14c7fe.png)](https://user-images.githubusercontent.com/101211307/167305607-cc26b136-85d0-4b29-a06a-3ec0aa14c7fe.png)

Forma za registraciju moderatora:

[![RegistracijaModeratoraForm](https://user-images.githubusercontent.com/101211307/167305701-ac9f9350-8798-4fb6-9489-ffe956c25da5.png)](https://user-images.githubusercontent.com/101211307/167305701-ac9f9350-8798-4fb6-9489-ffe956c25da5.png)


### 2.8.2 Detaljna specifikacija Prijava
U detaljnoj specifikaciji funkcionalnosti prijave će se obraditi slučajevi korištenja prijavljivanja korisnika u sustav kako bi se mogli koristiti aplikacijom u skladu s registriranom ulogom korisnika.
#### 2.8.2.1 Naziv
Prijava

#### 2.8.2.2 Opis
Slučaj korištenja aktiviraju registrirani korisnici. Korisnici se prijavljuju u sustav sa svojim podatcima s kojima su se registrirali. Prijavljeni korisnici dobivaju sve mogućnosti u zavisnosti s korisničkom ulogom. 

#### 2.8.2.2 Scenarij Prijava
1. Korisnik pristupa formi za prijavu
2. Sustav otvara forumu za unos podataka
3. Korisnik popunjava dobivenu formu
4. Provjera podataka
5. Sustav otvara početnu formu

Iznimke:

3. Ukoliko korisnik unese nepostojeće ili ne podudarajuće podatke sustav prikazuje poruku pogreške. 

#### 2.8.2.3 Funkcionalnost Prijava opisana dijagramom slučaja korištenja
Dijagram korištenja prikazuje kako neregistrirani korisnik dolazi u interakciju sa sustavom za Prijavu. 

[![SlučajiKorištenjaPrijava](https://user-images.githubusercontent.com/101211307/167306436-757691fb-2454-4e43-8704-d5258a2028ca.jpg)](https://user-images.githubusercontent.com/101211307/167306436-757691fb-2454-4e43-8704-d5258a2028ca.jpg)

#### 2.8.2.4 Funkcionalnost Prijava prikazan dijagramom slijeda

[![DijagramSlijedaPrijave](https://user-images.githubusercontent.com/101211307/167306626-e4fe10cd-3548-4398-b876-e2b3399f459e.jpg)](https://user-images.githubusercontent.com/101211307/167306626-e4fe10cd-3548-4398-b876-e2b3399f459e.jpg)

#### 2.8.2.5 Model podataka
Model podataka prikazan je jednim dijelom ERA dijagrama gdje je prikazana tablica korisnika i tablica uloge koja se dodjeljuje korisniku tokom registracije.

[![ERARegistracija](https://user-images.githubusercontent.com/101211307/167305360-2f708bb3-7d85-4ac1-bf6e-54341ea43696.png)](https://user-images.githubusercontent.com/101211307/167305360-2f708bb3-7d85-4ac1-bf6e-54341ea43696.png)

Druga tablica se koristi za registraciju organizacije.

[![earaOrganizacija](https://user-images.githubusercontent.com/101211307/177935698-3a942f37-4bea-4ccf-a024-746232478aa5.png)](https://user-images.githubusercontent.com/101211307/177935698-3a942f37-4bea-4ccf-a024-746232478aa5.png)

#### 2.8.2.6 Dodatni zahtjevi i poslovna pravila
* Prijava je uspješna samo ako su podatci valjani

#### 2.8.2.7 Preduvjeti
* Korisnik nije prijavljen u sustav.

#### 2.8.2.8 Regulirajuća stanja
Nakon prijave korisniku se otvara početna forma

#### 2.8.2.9 Poruke u aplikaciji
* Ukoliko su podatci pogrešno uneseni, ispisuje se poruka "Neispravno uneseni podatci!"

#### 2.8.2.10 Forma za prijavu

Forma za prijavu:

[![PrijavaForm](https://user-images.githubusercontent.com/101211307/167307079-9359a751-54e4-4262-bf9b-7439dfbfd20a.png)](https://user-images.githubusercontent.com/101211307/167307079-9359a751-54e4-4262-bf9b-7439dfbfd20a.png)

#### 2.8.2.11 Testni podatci za prijavu

Korisnik: korisničko ime="korisnik", lozinka="korisnik"

Moderator: korisničko ime="moderator2", lozinka="moderator2"

Organizacija: korisničko ime="organizacija", lozinka="organizacija123"

Admin: korisničko ime="admin", lozinka="admin"

## 2.9 Pregled korisničkog računa (Ivana Užarević)
Slučaj korisnika koji omogućava pregledavanje korisničkog računa. Svaki korisnički račun je prilagođen s obzirom na ulogu koju korisnik ima.

### 2.9.1 Naziv
Pregled korisničkog računa

### 2.9.2 Opis
Slučaj korištenja koji korisniku omogućava da pregleda, uredi ili obriše svoj korisnički račun. S obzirom da su definirane 4 uloge oblik korisničkog računa se razlikuje u nekim dodatnim mogućnostima, no u većini su isti. 

### 2.9.3 Scenarij Pregled korisničkog računa

Korisnik, Moderator i Administrator
1)Pristupa formi korisničkog računa
2)a. Klikom na gumb za prijavu na događaj otvara se potrebna forma za prijavu
3)b. Klikom na gumb za prijavu u tim se otvara forma za prijavu u tim
4)c. Klikom na gumb za uređivanje se otvara forma za uređivanje korisničkog računa
5)a. Odabirom opcije za odustajanje se zatvara forma za uređivanje i povratak na prvotni korisnički račun
6)b. Unosom novih informacija korisnik mijenja postojeće podatke koje onda sprema te se zatvara forma za uređivanje
7)c. Odabirom opcije za brisanje korisničkog računa, korisnik briše svoj račun te će se pri sljedećoj prijavi u aplikaciju morati ponovo registrirati
Organizacija
1)Pristupa formi korisničkog računa
2)a. Odabire opciju za kreiranje novog događaja i otvara se forma za prijavu događaja
3)b. Odabirom opcije uređivanja otvara se forma za uređivanje korisničkog računa
4)a. Klikom na gumb Odustani se zatvara forma za uređivanje
5)b. Unosom novih podataka mijenjaju se postojeći i pri završetku promjena se spremaju
6)c. Klikom na gumb Obriši račun se briše korisnički račun

### 2.9.4 Funkcionalnost Pregled korisničkog računa opisana dijagramom slučaja korištenja
Registrirani korisnik može imati nekoliko uloga: korisnik, moderator, administrator ili organizacija. Sve uloge imaju mogućnost pregleda i uređivanja svojeg korisničkog računa.  pri pregledu korisnik, administrator i moderator se može prijaviti na događaj ili pristupiti nekom timu, dok organizacija može kreirati novi događaj jer postoje veze koje ih vode s korisničkog računa na odgovarajuće forme.
Dijagram s mogućnostima korisnika, administratora i moderatora:

[![use-case-pregled-k](https://user-images.githubusercontent.com/101212186/167317060-04404191-06ad-450a-ad4f-d659d8085c92.jpg)](https://user-images.githubusercontent.com/101212186/167317060-04404191-06ad-450a-ad4f-d659d8085c92.jpg)

Dijagram s prikazom mogućnosti organizacije:

[![use_case_pregled_o](https://user-images.githubusercontent.com/101212186/167317067-d1569424-93cd-4462-980c-787eb1b66dea.jpg)](https://user-images.githubusercontent.com/101212186/167317067-d1569424-93cd-4462-980c-787eb1b66dea.jpg)

### 2.9.5 Slučaj korištenja Pregled korisničkog računa opisan dijagramom klasa
Klase koje su potrebne za pregled korisničkog računa su prikazane na slikama zajedno sa svim potrebnim vezama.  Kod implementacije je potrebna klasa PregledKorisnicnogRacuna koja sadrži operacije PrijavaNaDogadaj() i PrijavaUTim() koje mogu koristiti uloge korisnika, moderatora i administratora.  Dijagram klasa za organizaciju je malo drugačiji jer na njemu klasa PregledKorisnickogRacuna sadrži operaciju KreirajDogadaj(). 
Dijagram klasa za organizaciju:

[![klase-organizator](https://user-images.githubusercontent.com/101212186/167317076-295d2565-831d-4af8-a231-5c4125691175.jpg)](https://user-images.githubusercontent.com/101212186/167317076-295d2565-831d-4af8-a231-5c4125691175.jpg)

Dijagram klasa za ostale uloge:

[![klase-korisnik](https://user-images.githubusercontent.com/101212186/167317084-e09379b6-5229-43e0-a095-331eb289412c.jpg)](https://user-images.githubusercontent.com/101212186/167317084-e09379b6-5229-43e0-a095-331eb289412c.jpg)


### 2.9.6 Slučaj korištenja Pregled korisničkog računa opisan dijagramom slijeda
Ova funkcionalnost započinje prijavom u aplikaciju i odlaskom na korisnički račun. Tamo je moguće odabrati više akcija. Jedna od njih je prijava u tim koja odvodi korisnika na formu za KreiranjeTima gdje odabire mogućnost koju želi. Druga mogućnost je brisanje korisničkog računa koja briše račun u bazi podataka. Korisnik može otvoriti formu za uređivanje korisničkog računa i mijenjati svoje osobne podatke ili pak prijaviti se na nadolazeći događaj pri čemu se otvara forma za prijavu. Organizacija može odabrati opciju za kreiranje novog događaja.
Dijagram za organizaciju:

[![slijeda-pregled-organizacija](https://user-images.githubusercontent.com/101212186/167317107-a688ead6-1623-42c3-898c-7916d916cfc4.jpg)](https://user-images.githubusercontent.com/101212186/167317107-a688ead6-1623-42c3-898c-7916d916cfc4.jpg)

Dijagram za ostale uloge:

[![slijed-pregled-korisnik](https://user-images.githubusercontent.com/101212186/167317115-5c5c573b-df54-4abd-8883-1a0e705dd9f2.jpg)](https://user-images.githubusercontent.com/101212186/167317115-5c5c573b-df54-4abd-8883-1a0e705dd9f2.jpg)

### 2.9.7 Slučaj korištenja Pregled korisničkog računa opisan dijagramom aktivnosti
Na prikazanim dijagramima se mogu vidjeti sve aktivnosti koje korisnik može obavljati na korisničkom računa u skladu sa svojom ulogom. Vidimo da je sustav u interakciji s bazom pri dohvaćanju ili brisanju podataka samog računa.
Dijagram aktivnosti za organizaciju:

[![aktivnost-pregled-o](https://user-images.githubusercontent.com/101212186/167317157-6eb23a3c-182b-4463-9cc2-4becd4e6f33a.jpg)](https://user-images.githubusercontent.com/101212186/167317157-6eb23a3c-182b-4463-9cc2-4becd4e6f33a.jpg)

Dijagram za ostale uloge:
[![aktivnost-pregled-korisnik](https://user-images.githubusercontent.com/101212186/167317166-eaa7a02f-739c-4707-8608-41c838269566.jpg)](https://user-images.githubusercontent.com/101212186/167317166-eaa7a02f-739c-4707-8608-41c838269566.jpg)


### 2.9.8 Model podataka
Model podataka koji se koristi omogućuje prikazivanje svih podataka o korisniku te njihovo mijenjane.  U slučaju organizacije daje mogućnost kreiranja novog događaja, a u slučaju korisnika prijavu na događaj i prijavu u tim.

[![era-pregled](https://user-images.githubusercontent.com/101212186/167317190-8b63f0d9-6a80-4dcf-bc67-227ac6822630.jpg)](https://user-images.githubusercontent.com/101212186/167317190-8b63f0d9-6a80-4dcf-bc67-227ac6822630.jpg)


### 2.9.9 Dodatni zahtjevi i poslovna pravila
•Korisniku se prikazuju svi njegovi podaci
•Korisnik ima uvid u svoju statistiku na odrađenim turnirima

### 2.9.10 Preduvjeti
•Korisnik mora biti registriran

### 2.9.11 Dodatni zahtjevi i poslovan pravila
•Povratna poruka o spremljenim promjenama
•Povratna poruka o obrisanom računu

### 2.9.12 Prikaz formi potrebnih za realizaciju scenarija Pregled korisničkog računa
Ovisno o ulozi koju korisnik imat forma ima više mogućih opcija. U slučaju da je korisnik organizacija njegov korisnički račun izgleda ovako:
[![korisnicki_racun_organizacija](https://user-images.githubusercontent.com/101212186/167317203-0755070d-f447-498f-a6a1-4b2e921a61a2.jpg)](https://user-images.githubusercontent.com/101212186/167317203-0755070d-f447-498f-a6a1-4b2e921a61a2.jpg)

a forma za uređivanje ovako:

[![uredivanje_racuna_organizacije](https://user-images.githubusercontent.com/101212186/167317219-d0b38a35-d636-459b-a049-325b9826826c.jpg)](https://user-images.githubusercontent.com/101212186/167317219-d0b38a35-d636-459b-a049-325b9826826c.jpg)

Forma korisničkog računa korisnika, moderatora i administratora izgleda ovako:
[![racun_obicnog_korisnika](https://user-images.githubusercontent.com/101212186/167317252-d2e01b59-5b61-4e21-9399-af1f206293c8.jpg)](https://user-images.githubusercontent.com/101212186/167317252-d2e01b59-5b61-4e21-9399-af1f206293c8.jpg)

[![uređivanje_racuna_korisnika](https://user-images.githubusercontent.com/101212186/167317288-52f28835-12c8-4026-9281-cbad8f2eef8f.jpg)](https://user-images.githubusercontent.com/101212186/167317288-52f28835-12c8-4026-9281-cbad8f2eef8f.jpg)


## 2.10 Detaljna specifikacija Kreiranje tima (Veronika Tvrdy)
Slučaj korištenja koji se odnosi na funkcionalnost kreiranja tima predstavlja preduvjet za prijavu na sportski događaj. Kreiranje tima obuhvaća stvaranje tima od strane korisnika koji automatski postaje njegovim članom te mu se prikazuje pristupni kod koji omogućava ostalim članovima da pristupe tome timu.     

### 2.10.1 Naziv
 Kreiranje timova 

### 2.10.2 Opis
Slučaj korištenja Kreiranje tima  odnosi se na preduvjet koji je potrebno izvršiti kao bi se korisniku omogućilo prijavljivanje na pojedino natjecanje odnosno turnir. Ova funkcionalnost obuhvaća kreiranje tima te dodavanje člana koji ga je kreirao te pristupanje ostalih članova tima.  Aktivnost je moguće aktivirati od strane registriranog korisnika, moderatora i administratora. Korisnik može iz padajućeg izbornika odabrati opciju kreiranja tima ili pristupa već postojećem timu. Prilikom odabira opcije kreiranja novog tima on automatski postaje članom tima te mu se dodjeljuje nasumično odabrani pristupni kod koji će omogućiti ostalim članovima tima da mu pristupe. Tek nakon pristupanja svih članova, tim se može prijaviti na turnir ukoliko je broj članova tima adekvatan sportu u kojemu se igra turnir. 
 
### 2.10.3 Scenarij Kreiranje tima
#### 2.10.3.1 Kreiranje tima
1)	Korisnik pristupa formi za kreiranje tima 
2)	Korisnik odabire opciju kreiraj tim iz padajućeg izbornika
3)	Korisnik odabire veličinu tima
4)	Korisnik unosi naziv tima 
5)	Korisnik klikne na gumb Kreiraj
6)	Korisniku se prikazuje pristupni kod
7)	Korisnik može kopirati kod pritiskom na gumb Kopiraj

Iznimke:
 
4.a) Ukoliko korisnik ne unese naziv tima ispisuje mu se poruka o obaveznom unosu toga polja
5.a) Ukoliko postoji tim s istim nazivom korisnika se obavještava da takav naziv već postoji te kreiranje tima nije moguće


#### 2.10.3.2 Pristup timu
1)	Korisnik pristupa formi za kreiranje tima 
2)	Korisnik odabire opciju pristupi timu iz padajućeg izbornika
3)	Korisnik upisuje pristupni kod   
4)	Korisnik klikne na gumb Pristupi
5)	Sustav dodaje korisnika u tim i o tome obavještava korisnika

Iznimke:

3.a)Ukoliko korisnik ne unese pristupni kod ispisuje mu se poruka upozorenja kako to polje mora biti popunjeno
3.b) Ako korisnik unese pristupni kod koji ne postoji ispisuje mu se poruka obavijesti te dodavanje u tim nije moguće 
4.a) Ukoliko je korisnik već pridružen timu prikazuje mu se poruka obavijesti te njegovo ponovno dodavanje u tim nije moguće 
4.b) Ukoliko bi korisnikov pristup timu premašio maksimalan dozvoljeni broj članova prikazuje mu se poruka obavijesti te njegovo dodavanje u tim nije moguće 


### 2.10.4 Funkcionalnost Kreiranje tima opisana dijagramom slučaja korištenja
Korisnik u interakciju s ovim slučajem korištenja ulazi kako je prikazano na slici ispod. Nakon uspješne prijave, neovisno je li korisnička uloga administrator, moderator ili registrirani korisnik, korisnik može odabrati opciju kreiranja tima ili pristupa timu. U oba slučaja sustav provjerava unesene podatke te ukoliko su valjani sustav kreira novi tim odnosno osvježava popis članova toga tima. 

[
![UML slučaja kreiranje tima](https://user-images.githubusercontent.com/93344998/177616844-3b1373f9-fe1d-40a2-9afc-aa9ec9c5a8ed.png)](https://user-images.githubusercontent.com/93344998/177616844-3b1373f9-fe1d-40a2-9afc-aa9ec9c5a8ed.png)


### 2.10.5 Slučaj korištenja Kreiranje tima opisan dijagramom slijeda 
#### 2.10.5.1 Odabir opcije Kreiraj tim
Sustav korisniku prilikom odabira opcije Kreiraj tim omogućava odabir veličine tima. Kada odabere veličinu te unese naziv sustav dohvaća nazive svih timova iz baze te ih uspoređuje s unesenim. Ukoliko se nazivi podudaraju nije moguće kreirati tim, u suprotnom se kreira objekt tim prilikom čega se generira pristupni kod u klasi GeneriranjePristupnogKoda te se ažurira popis članova tima. Nakon toga se kreirani tim sprema u bazu te korisnik dobiva povratnu informaciju o uspješnosti kreiranja i prikazuje mu se pristupni kod.  

[![UML slijeda kreiranje tima vol 1](https://user-images.githubusercontent.com/93344998/177614600-82964f13-9a15-4d0b-823d-377e421fd813.jpg)](https://user-images.githubusercontent.com/93344998/177614600-82964f13-9a15-4d0b-823d-377e421fd813.jpg)

#### 2.10.5.2 Odabir opcije Pristupi timu
Prilikom odabira opcije Pristupi timu korisniku sustav omogućava unos koda. Kada korisnik klikne na gumb Pristupi sustav dohvaća tim po kodu iz baze te vrši potrebne provjere. Ukoliko nema prepreka pri pristupu tima dodaje se član timu i spremaju se promjene u bazu. U konačnici korisnik dobiva povratnu informaciju o uspješnosti pristupa timu. 

[![UML slijeda za pristup timu  (1)](https://user-images.githubusercontent.com/93344998/177614733-fe7586b6-4908-4878-8e49-4adb1dbce880.png)](https://user-images.githubusercontent.com/93344998/177614733-fe7586b6-4908-4878-8e49-4adb1dbce880.png)

### 2.10.6 Slučaj korištenja Kreiranje tima opisan dijagramom aktivnosti 

#### 2.10.6.1. Odabir opcije Kreiraj tim
Dijagram aktivnosti prikazan na slici predstavlja tijek rada postupnih aktivnosti koje se izvode kada korisnik odabere opciju Kreiraj tim. Korisnik je u interakciji sa sustavom kada odabire veličinu tima i naziv. Sustav mora provesti aktivnosti validacije unesenih podataka te ukoliko su svi uvjeti zadovoljeni kreirati tim i prikazati korisniku pristupni kod. 

[![UML Aktivnosti za kreiranje tima vol1](https://user-images.githubusercontent.com/93344998/177614920-99688a2d-7ea7-49b9-ab95-7d8ca52c223c.png)](https://user-images.githubusercontent.com/93344998/177614920-99688a2d-7ea7-49b9-ab95-7d8ca52c223c.png)

#### 2.10.6.2 Odabir opcije Pristupi timu
Korisnici koji se žele učlaniti u tim upisuju pristupni kod nakon čega sustav preuzima veliku ulogu i izvršava aktivnosti provjere preduvjeta korisnika za pristup timu. Ukoliko nema prepreka sustav dodaje člana timu te se korisniku prikazuje poruka o potvrdi pristupa. 

[![UML aktivnosti pristup timu](https://user-images.githubusercontent.com/93344998/177615033-b5df2d6b-8876-45b4-b95a-aaddb99f37f9.png)](https://user-images.githubusercontent.com/93344998/177615033-b5df2d6b-8876-45b4-b95a-aaddb99f37f9.png)

### 2.10.7 Model podataka 
Model podataka za slučaj korištenja Kreiranje tima detaljnije će se objasniti korištenjem dijela ERA modela koji sadrži relacije i veze među relacijama koje su potrebne u ovoj funkcionalnosti. Veliku važnost ovdje imaju relacije korisnik i tim koje su međusobno povezane vezom više na više koja je u ERA modelu prikazana pomoću slabog entiteta clanovi_tima. U toj relaciji pohranjuju se podatci o idu korisnika i idu tima iz kojih će se moći dohvatiti podatak o članovima tima odnosno o tomu koji korisnik pripada kojemu timu.  

  
[![Model podataka kreiranje tima](https://user-images.githubusercontent.com/93344998/177615147-445276c5-a1e3-4ecf-97e1-1d057cffab59.jpg)](https://user-images.githubusercontent.com/93344998/177615147-445276c5-a1e3-4ecf-97e1-1d057cffab59.jpg)

### 2.10.8 Dodatni zahtjevi i poslovna pravila 
*	Korisniku se mora prikazati povratna informacija o uspješnosti kreiranja tima ili o uspješnosti pristupa timu

### 2.10.9	Preduvjeti
*	Preduvjet za Kreiranje tima je Registracija u aplikaciju jer korisnici koji nemaju kreiran korisnički račun nemaju mogućnost pristupa opciji kreiranja tima niti mogu pristupiti pojedinom timu

### 2.10.10	Rezultirajuća stanja 
*	Korisniku se prikazuju moguće veličine tima 
*	Člana koji kreira tim automatski se dodaje u isti 
*	Ukoliko korisnik kreira tim prikazuje mu se povratna informacija o uspješnosti kreiranja tima te mu se mora prikazati pristupni kod  
*	Ukoliko korisnik pristupa timu prikazuje mu se povratna informacija o uspješnosti pristupanja timu

### 2.10.11	Poruke u aplikaciji 
*	Ako korisnik pokuša kreirati tim, a nije unio naziv pojavljuje mu se poruka "Naziv tima mora biti unesen!"
*	Prilikom kreiranja tima ukoliko postoji tim s istim sustav prikazuje poruku "Tim s nazivom [naziv] već postoji!"
*	Ako korisnik pokuša pristupiti timu, a nije upisao pristupni kod prikazuje mu se poruka "Morate unijeti pristupni kod!"
*	Ako korisnik prilikom pristupa timu unese pristupni kod koji nije validan sustav prikazuje poruku "Tim s pristupnim kodom [kod] ne postoji!"
*	Ukoliko korisnik želi pristupiti timu koji je već popunjen sustav prikazuje poruku "Tim [naziv] već ima maksimalan broj članova!"
*	Ukoliko je korisnik već pridružen timu prikazuje mu se poruka obavijesti "Već ste član tima [naziv]"
*	U slučaju kada korisnik uspješno kreira tim sustav vraća poruku "Uspješno ste kreirali novi tim i postali njegovim članom!" te se prikazuje generirani pristupni kod 
*	Prilikom uspješnog pristupa timu sustav vraća poruku "Uspješno ste postali članom tima [naziv]"
 
### 2.10.12 Prikaz forme potrebne za realizaciju scenarija Kreiranje tima
Forma prilikom pokretanja ima onemogućenu grupu atributa s naslovima Kreiranje tima i Pristup timu te ovisno o korisnikovom odabiru opcije iz padajućeg izbornika pojedina skupina mu se omogućuje te korisnik može nastaviti s postupkom. Kada korisnik odabere opciju Kreiranja tima te mu se  nakon toga u padajućem izborniku pojavljuju vrijednosti koje predstavljaju veličinu tima koju korisnik može kreirati. 
Nakon dovršetka postupka kreiranja tima ili pristupa timu sustav korisnika obavještava o uspješnosti postupka prikazujući mu MessageBox  te mu se prikazuje pristupni kod koji može kopirati pritiskom na gumb Kopiraj.

[![Kreiraj tim 1](https://user-images.githubusercontent.com/93344998/177615788-b14d7a51-cc63-4807-a7d7-544a65732f26.jpg)](https://user-images.githubusercontent.com/93344998/177615788-b14d7a51-cc63-4807-a7d7-544a65732f26.jpg)

[![Kreiraj tim 2](https://user-images.githubusercontent.com/93344998/177615837-7065aee2-5270-4a26-bd09-468c5a037803.jpg)](https://user-images.githubusercontent.com/93344998/177615837-7065aee2-5270-4a26-bd09-468c5a037803.jpg)

[![Pristup timu](https://user-images.githubusercontent.com/93344998/177615900-b2bfbe01-aa9e-4bb7-bec5-65123747a50a.jpg)](https://user-images.githubusercontent.com/93344998/177615900-b2bfbe01-aa9e-4bb7-bec5-65123747a50a.jpg)

## 2.11 Prijava sportskog događaja (Ivana Užarević)
Slučaj korištenja koji se odnosi na funkcionalnost kreiranja događaja može napraviti samo organizacija koja je registrirana u aplikaciji. Kreiranje događaja i njegova prijava se sastoji od više dijelova, jedan od njih je i kreiranje zasebnih turnira za svaki događaj.

### 2.11.1 Naziv
Kreiranje događaja

### 2.11.2 Opis
Slučaj korištenja Kreiranje događaja odnosi se na kreiranje novog sportskog događaja. Ovu aktivnost može odraditi jedino korisnik koji je registriran kao organizacija. Prilikom kreiranja događaja korisnik unosi određene informacije i pri prijavi šalje događaj moderatoru na odobrenje. Bez odobrenja moderatora događaj neće biti vidljiv u aplikaciji. 

### 2.11.3 Scenarij Kreiranje događaja 
Kreiranje događaja
1)Korisnik pristupa formi za kreiranje događaja
2)Korisnik unosi naziv događaja i njegov opis
3)Korisnik odabire opciju Dodaj turnire
4)Korisnik unosi naziv turnira
5)Korisnik odabire kategoriju sporta za turnir 
6)Korisnik unosi maksimalan broj igrača za turnir
7)Korisnik unosi iznos kotizacije za turnir
8)Korisnik pri odabiru opcije Spremi se vraća na formu za događaj
9)Korisnik unosi datum i lokaciju održavanja sportskog događaja
10)Korisnik postavlja rok za prijave na događaj te klikom na gumb Prijavi događaj završava kreiranje 

### 2.11.4Funkcionalnost Kreiranje događaja opisana dijagramom slučaja korištenja
Korisnik u interakciju s ovim slučajem korištenja ulazi kako je prikazano na slici ispod. Pri samoj prijave u sustav provjeravaju se njegovi podaci. Nakon uspješne prijave korisnik odabire opciju kreiranja događaja i odrađuje sve potrebne radnje. Pri završetku prijave događaj se sprema i šalje moderatoru na pregled i odobravanje.

[![use_case_pregled_o](https://user-images.githubusercontent.com/101212186/167316710-6aa0e420-1cde-4101-b35e-58eca19e9796.jpg)](https://user-images.githubusercontent.com/101212186/167316710-6aa0e420-1cde-4101-b35e-58eca19e9796.jpg)



### 2.11.5 Slučaj korištenja Kreiranje događaja opisan dijagramom klasa
Klase koje će biti korištene prilikom implementacije funkcionalnosti su prikazane na slici ispod. Na formu PrijavaDogadaja se nadovezuje forma PrijavaTurnira koja će ispisivati kategorije sportova i moguće veličine tima korištenjem metode iz klase ListaSportova u kojoj se nalazi popis svih sportova koji su tipa Sport. U formi će se unositi svi traženi podaci i pri završetku unosa, a pritiskom na PrijaviDogadaj se prijava završava. Korištenjem repozitorija se novonastali događaj sprema u bazu podataka gdje čeka odobrenje moderatora.

[![klase-organizator](https://user-images.githubusercontent.com/101212186/167316738-70e220c6-3c54-4413-b9ea-ce87eeaa89c3.jpg)](https://user-images.githubusercontent.com/101212186/167316738-70e220c6-3c54-4413-b9ea-ce87eeaa89c3.jpg)



### 2.11.6 Slučaj korištenja Kreiranje događaja opisan dijagramom slijeda
Sustav korisniku prilikom odabira opcije Kreiraj događaj otvara formu za unos svih potrebnih informacija o događaju. Kad odabere opciju za dodavanje timova sustav mu otvara popis sportova za koji korisnik može kreirati turnir dohvaćajući ih iz liste sportova. Nakon toga korisnik odabire sport i sustav mu prikazuje moguće veličine timova. Nakon odabira sporta korisnik unosi ostale potrebne informacije za turnir i klikom na opciju spremi dodaje turnir na događaj. Tamo unosi informacije koje još nije unio i klikom na prijavu događaja završava unos i događaj se sprema u bazu gdje čeka odobrenje moderatora.

[![slijeda-prijava](https://user-images.githubusercontent.com/101212186/167316775-0359ded0-c804-4394-82e9-1df2702ccd4f.jpg)](https://user-images.githubusercontent.com/101212186/167316775-0359ded0-c804-4394-82e9-1df2702ccd4f.jpg)

### 2.11.7 Slučaj korištenja Kreiranje događaja opisan dijagramom aktivnosti
Dijagram aktivnosti prikazan na slici ispod predstavlja tijek rada postupnih aktivnosti koje se izvode kada korisnik odabere opciju Kreiraj događaj. Korisnik je u interakciji sa sustavom kada dodaje turnire za svoj događaj i kada odabire kategoriju sporta za turnir. 

[![dijagram_aktivnosti_prijava_dogadaja](https://user-images.githubusercontent.com/101212186/167316862-188d325c-9523-4ca9-aa96-55a4c1efbb98.jpg)](https://user-images.githubusercontent.com/101212186/167316862-188d325c-9523-4ca9-aa96-55a4c1efbb98.jpg)




### 2.11.8 Model podataka
Model podataka za slučaj korištenja Kreiranja događaja detaljnije će se objasniti korištenjem dijela ERA modela koji sadrži relacije i veze među relacijama koje su potrebne u ovoj funkcionalnosti. Važnost ovdje ima relacija turnir koji je s relacijama dogadaj i vezama jedan na više.

[![era-prijava](https://user-images.githubusercontent.com/101212186/167316898-a9f630ae-0f9d-40d0-b9d3-df3ca1ba9822.jpeg)](https://user-images.githubusercontent.com/101212186/167316898-a9f630ae-0f9d-40d0-b9d3-df3ca1ba9822.jpeg)


### 2.11.9 Slučaj korištenja Kreiranje događaja opisan dijagramom klasa
* Korisniku se mora prikazati povratna informacija o uspješnosti kreiranja događaja 
* Moguće kategorije sporta korisniku se prikazuju abecedno sortirane te mu se tek nakon odabira kategorije prikazuje minimalan broj igrača za taj sport

### 2.11.10 Preduvjeti
* Korisnik mora biti registriran kao organizacija da bi mogao kreirati događaj

### 2.11.11 Rezultirajuća stanja
* Korisniku se prikazuju moguće kategorije sporta za odabir
* Odabirom kategorije sporta u kojoj će se izvoditi turnir se prikazuje minimalan broj potrebnih igrača za tu kategoriju
### 2.11.12 Poruke u aplikaciji
* U slučaju kada organizacija uspješno kreira događaj sustav vraća poruku „Uspješno ste kreirali događaj. “ 
### 2.11.13 Prikaz forme potrebne za realizaciju scenarija Kreiranje događaja
Forma prilikom pokretanja prikazuje koje su sve informacije o događaju potrebne. Za dodavanje turnira korisnik odabire definiranu opciju za tu aktivnost te mu se klikom na gumb koji se nalazi na formu za kreiranje događaja  otvara nova forma za kreiranje turnira. Pri unosu informacija korisnik odabire kategoriju sporta iz ponuđenog padajućeg izbora. Nakon dovršetka postupka kreiranja događaja sustav korisniku šalje poruku o uspješnosti postupka i otvara se početna forma.

[![kreiranje_dogadaja](https://user-images.githubusercontent.com/101212186/167317011-4333bb86-fc9e-4d32-97d7-493e1230e05c.jpg)](https://user-images.githubusercontent.com/101212186/167317011-4333bb86-fc9e-4d32-97d7-493e1230e05c.jpg)

[![prijava_turnira](https://user-images.githubusercontent.com/101212186/167317028-94b2d359-65ae-4d2a-bc6c-b8c31b00d96b.jpg)](https://user-images.githubusercontent.com/101212186/167317028-94b2d359-65ae-4d2a-bc6c-b8c31b00d96b.jpg)

## 2.12 Detaljna specifikacija Prijava za sportski događaj (Veronika Tvrdy)

U ovom poglavlju detaljno će se razraditi funkcionalnost aplikacije Prijava za turnir  koja se odnosi na prijavu tima na turnir dok će samostalna prijava na turnir biti obrađena u sklopu funkcionalnosti Generiranje timova.

### 2.12.1 Naziv 
Prijava za turnir
 
### 2.12.2 Opis
Slučaj korištenja Prijava za turnir je logički slijedni nastavak aktivnosti Kreiranje tima.  Nakon što registrirani korisnik kreira vlastiti tim te se popune sva mjesta u timu moguće je prijaviti tim na sportski turnir. Proces prijave na događaj odnosi se na odabir naziva tima. Tim može prijaviti bilo koji član.  

### 2.12.3 Scenarij Prijava za turnir 
1)	Korisnik pristupa formi za prijavu na turnir
2)	Sustav prikazuje turnire kojima nije istekao rok prijave
3)	Korisnik odabire turnir i opciju Prijavi tim  
4)	Sustav otvara formu za prijavu tima
5)	Sustav prikazuje informacije o događaju na koji se korisnik prijavljuje 
6)	Korisnik odabire naziv svoga tima iz padajućeg izbornika 
7)	Korisnik klikne na gumb Prijavi tim
8)	Sustav obavještava korisnika o uspješnosti njegove prijave 
 
Iznimke: 

3.a) Ukoliko korisnik klikne gumb za prijavu, a nema turnira na koje se moguće prijaviti sustav ga o tomu obavještava
6.b) Ukoliko korisnik odabere tim kojemu on nije sustav mu vraća povratnu poruku da prijava nije uspješno izvršena
7.a) Ukoliko korisnik odabere tim koji je već prijavljen na turnir sustav ga o tomu obavještava i postupak prestaje  
7.b) Ukoliko korisnik odabere tim u kojemu je neki od članova već prijavljen samostalno sustav ga o tomu obavještava i postupak prestaje  
7.c) Ukoliko nisu svi članovi pristupili timu on se ne može prijaviti na turnir
7.d) Ukoliko korisnik odabere tim s neadekvatnim brojem članova sustav ga o tomu obavještava i postupak prestaje  

### 2.12.4 Funkcionalnost Prijava za turnir opisana dijagramom slučaja korištenja
Interakcija sustava i korisnika prikazana na slici ostvaruje se prijavom korisnika u sustav. Korisnik se može prijaviti kao administrator, moderator ili registrirani korisnik. Sve tri uloge imaju mogućnost prijave tima na turnir. Korisniku se prikazuju turniri na koje se moguće prijaviti te on može odabrati opciju prijave samostalno ili može prijaviti tim.  

[![UML slučaja prijava tima](https://user-images.githubusercontent.com/93344998/177618802-48e40d90-bd84-477d-bf99-9e29207d1085.png)](https://user-images.githubusercontent.com/93344998/177618802-48e40d90-bd84-477d-bf99-9e29207d1085.png)

### 2.12.5 Slučaj korištenja Prijava za turnir opisan dijagramom slijeda 
Dijagram slijeda opisuje koji je redoslijed aktivnosti koje se izvode kako bi se izvršila opisana funkcionalnost. Korisnik nakon odabira opcije prijave tima na turnir odabire na koji turnir se želi prijaviti te mu se otvara nova forma za prijavu. U toj formi odabire koji tim Nakon toga odabira se provjerava unos i ukoliko nema nepravilnosti tim se prijavljuje na turnir.  

[![UML slijeda prijava tima](https://user-images.githubusercontent.com/93344998/177619116-95a48871-358a-4362-955a-c9e8bebadaa6.png)](https://user-images.githubusercontent.com/93344998/177619116-95a48871-358a-4362-955a-c9e8bebadaa6.png)

### 2.12.6 Slučaj korištenja Prijava za turnir opisan dijagramom aktivnosti 
U dijagramu aktivnosti prikazanom na slici vidimo koje se sve akcije događaju tokom izvođenja ovog slučaja korištenja. Korisnik je u interakciji s aplikacijom te odabire turnir, i tim koji želi prijaviti na turnir. Aplikacija provjerava ispravnost unosa i vrši se prijava tima na događaj. 

[![UML aktivnosti prijavi tim ](https://user-images.githubusercontent.com/93344998/177619249-7648da48-01b4-494d-9434-ba724c935259.png)](https://user-images.githubusercontent.com/93344998/177619249-7648da48-01b4-494d-9434-ba724c935259.png)

### 2.12.7 Model podataka 
Model podataka potreban za realizaciju ove funkcionalnosti prikazan je jednim dijelom ERA dijagrama koji se sastoji od relacije korisnik iz koje su nam potrebni podatci o id-u i ulozi korisnika. Prijava tima na turnir upisuje se u relaciju prijava_za_turnir u kojoj će biti pohranjen podatak o tomu na koji turnir se prijavio koji tim. Relacija događaj potrebna je zbog informacija o turniru, maksimalnom broju članova i roka prijave, a zahvaljujući relaciji sport saznajemo minimalan broj članova u timu. 

[![Model podataka prijava na turnir](https://user-images.githubusercontent.com/93344998/177619477-8878d931-6c1e-407e-ab6e-011526b14c4b.jpg)](https://user-images.githubusercontent.com/93344998/177619477-8878d931-6c1e-407e-ab6e-011526b14c4b.jpg)

### 2.12.8 Dodatni zahtjevi i poslovna pravila 
*	Korisniku se moraju prikazivati turniri na koji se može prijaviti
*	Korisniku se moraju prikazati informacije o turniru za koji prijavljuje svoj tim 
*	Korisniku se prikazuju nazivi svih kreiranih timova gdje on može odabrati svoj tim 

### 2.12.9 Preduvjeti 
*	Korisnik mora biti registriran 

### 2.12.10 Rezultirajuća stanja 
*	Odabir tima
*	Prijava tima na turnir 
*	Sustav korisnika obavještava o uspješnoj prijavi 

### 2.12.11 Poruke u aplikaciji 
*	Kada se pokuša prijaviti tim kojemu nisu pristupili svi članovi prikazuje se poruka "Timu moraju pristupiti svi članovi kako bi se mogao prijaviti na turnir!"
*	Kada tim ima prevelik broj članova sustav prikazuje poruku "Tim koji želite prijaviti ima prevelik broj članova, maksimalan broj članova za ovaj turnir [max_clanova_tima}"
*	Kada tim ima premal broj članova "Tim koji želite prijaviti ima premalo članova, minimalan broj članova za ovu vrstu sporta iznosi [minClanova]"
*	Kada korisnik odabere tim kojemu on nije član sustav prikazuje poruku "Možete prijaviti samo tim u kojem ste vi član!"
*	Ako se neki član tima prijavio samostalno prikazuje se poruka "Tim nije moguće prijaviti na turnir jer su se neki od članova tima samostalno prijavili!"
*	Ako je tim već prijavljen na odabrani turnir "Tim [odabraniTim.naziv] je već prijavljen na turnir [odabraniTurnir.naziv]"
*	Kada korisnik unese ispravne podatke u obrazac sustav mu vraća poruku "Uspješno ste prijavili tim [odabraniTim.naziv] na turnir [odabraniTurnir.naziv]"
*       Ukoliko korisnik klikne na gumb Prijavi tim, a ne postoji turnir na koje se moguće prijaviti sustav vraća poruku "Ne postoje budući turniri na koje se moguće prijaviti!"

### 2.12.12 Prikaz formi potrebnih za realizaciju scenarija Prijava za turnir 
Forma koja se otvara prilikom odabira opcije prijava na turnir prikazuje popis svih turnira kojima je rok za prijavu još uvijek valjan. Odabirom turnira korisnik klikne na gumb Prijavi tim  nakon čega se otvara forma prikazana na drugoj slici. Ostali dijelovi ove forme vezani su za funkcionalnost Generiranje timova te će se taj dio dodatno objasniti u tom poglavlju.  

[![PrijavaNaTurnir](https://user-images.githubusercontent.com/93344998/177619913-63cc47da-856f-4a2a-8733-0ccccb157e62.jpg)](https://user-images.githubusercontent.com/93344998/177619913-63cc47da-856f-4a2a-8733-0ccccb157e62.jpg)

Forma prijava tima na turnir prikazuje detalje o turniru za koji se tim prijavljuje te padajući izbornik u kojemu korisnik može odabrati naziv svoga tima. 

[![PrijaviTimNaTurnir](https://user-images.githubusercontent.com/93344998/177620024-eb2944cd-66de-44ce-98de-4fb83378752e.jpg)](https://user-images.githubusercontent.com/93344998/177620024-eb2944cd-66de-44ce-98de-4fb83378752e.jpg)

## 2.13 Detaljna specifikacija Izrada izvještaja(Ivana Užarević)
### 2.13.1  Naslov
Izvještaji
### 2.13.2 Opis
Slučaj korištenja Izvještaji prikazuje podatke o odigranim turnirima i svim timovima. Izradu izvještaja pokreće samo administrator. Pri njegovoj izradi postoji i opcija da se izvještaj isprinta u PDF obliku.

### 2.13.3 Scenarij Izvještaji
1)	Administrator pokreće izradu izvještaja
2)	Sustav dohvaća sve podatke o turnirima
3)	Sustav dohvaća sve podatke o timovima
4)	Sustav prikazuje sve podatke u tablici
5)	Administrator bira opciju Preuzmi i pokreće ispis izvještaja

### 2.13.4 Funkcionalnost Izvještaji opisana dijagramom slučaja korištenja
Interakcija sustava i administratora prikazana je na slici ispod, a pokreće se administratorovom prijavom u sustav. Prilikom dohvaćanja potrebnih podataka sustav je u interakciji s bazom u kojoj su ti podaci pohranjeni.
[![use-case-izvjesce](https://user-images.githubusercontent.com/101212186/167317361-4b2ae00f-59d4-46a3-97db-2758a5a934fa.jpg)]


### 2.13.5 Funkcionalnost Izvještaji opisana dijagramom klasa
Klase koje su potrebne za ovu su forma IzvjestajOOdigranimTurnirima i forma IzvjestajOTimovima u kojim se prikazuju svi turniri i timovi dohvaćeni metodama Repozitorija DohvatiSveTurnire i DohvatiSveTimove. Nakon dohvaćanja svih podataka administrator može odabrati mogućnost da napravi ispis izvještaja u PDF formatu

[![dijagram_klasa-izvjestaj](https://user-images.githubusercontent.com/101212186/167317377-8af18b3a-24af-4f2e-8723-9d5f04be9fad.jpg)](https://user-images.githubusercontent.com/101212186/167317377-8af18b3a-24af-4f2e-8723-9d5f04be9fad.jpg)


### 2.13.6 Funkcionalnost Izvještaji opisana dijagramom slijeda 
Dijagram slijeda prikazuje kojim redoslijedom se izvode aktivnosti kada se izvodi ova funkcionalnost. Administrator bira koji izvještaj želi napravit i nakon što sustav dohvati sve podatke potrebne za taj izvještaj može ga ispisati ako to želi.

[![slijeda-izvjestaj](https://user-images.githubusercontent.com/101212186/167317400-7edd9965-67f9-4db1-be64-5f7e4e34574f.jpg)](https://user-images.githubusercontent.com/101212186/167317400-7edd9965-67f9-4db1-be64-5f7e4e34574f.jpg)

### 2.13.7 Funkcionalnost Izvještaji opisana dijagramom aktivnosti
Dijagram aktivnosti prikazuje sve akcije koje se odvijaju tijekom ove funkcionalnosti. Administrator je u interakciji s aplikacijom kada pokreće stvaranje izvještaja, a aplikacije je u interakciji s bazom iz koje dohvaća sve potrebne podatke za izradu.

[![aktivnost-izvjestaj](https://user-images.githubusercontent.com/101212186/167317418-62609dd3-9a0a-44ba-8bbd-a18f38715566.jpg)](https://user-images.githubusercontent.com/101212186/167317418-62609dd3-9a0a-44ba-8bbd-a18f38715566.jpg)

### 2.13.8 Model podataka
Model podataka potreban za realizaciju ove funkcionalnosti prikazan je dijelom ERA modela koji se sastoji od relacija turnir preko koje se dohvaćaju svi podaci o turnirima i relacije tim koja sadrži sve podatke o jednom timu. Relacije grupa, utakmica i utakmica_protivnici se nadovezuju na relaciju turnir i sadrže dodatne podatke o samom turniru. 

![era-izvjestaj](https://user-images.githubusercontent.com/101212186/167317436-45c984d4-1be8-49a0-bd11-cfe8e47cbb65.jpeg)

### 2.13.9 Prikaz formi potrebnih za realizaciju funkcionalnosti
Ovisno o izboru izvještaja, administrator može izabrati između izvještaja o turnirima ili o timovima, otvara se forma koja ispisuje sve podatke. Klikom na gumb Preuzmi nastaje PDF datoteka koja se može ispisati. 
![izvjestaj_o_timovima](https://user-images.githubusercontent.com/101212186/167317458-66e69de4-1661-485b-9af9-ee8ad449618c.jpg)

![izvjestaj_o_odigranim_turnirima](https://user-images.githubusercontent.com/101212186/167317475-9d8b9051-478d-4f04-998e-2ddc0d72b93a.jpg)


## 2.14 Unos rezultata (Niki Hercigonja)
U Ovom dijelu ćemo objasniti funkcionalnost unosa rezultata na nekoj utakmici.

### 2.14.1 Opis
Ova funkcionalnost se odnosi na praćenje statistike neke utakmice, tj. rezultat turnira. Također pratimo statistiku svakog igrača koji igra tu utakmicu. Kao što smo rekli postoje 3 sporta koja mogu koristiti ovu aplikaciju a to su košarka (5v5 ili 3v3), nogomet (5+1) ili rukomet. Kao što znamo U nogometu samo pratimo postignute pogotke i asistencije. Znamo da postoje razna isključenja ili prekršaji ali oni nemaju utjecaj na statistiku stoga njih nećemo pratiti. Za rukomet se odnosi isto kao i na nogomet, no košarka je sport u kojemu imamo dodatne statistike kao što je uhvaćen skok, također imamo opciju i zabijenog šuta koji vrijedi 2 poena ili trice koja vrijedi 3 poena. Stoga smo posebno napravili formu za košarku i nogomet i rukomet koje koriste istu formu.   

### 2.14.2 Scenarij Unos rezultata

*	Moderator pokreče utakmicu 
*	Kada utakmica krene moderator prati tijek utakmice
*	Ako je postignut bilo kakav učinak koji se prati onda moderator odmah ga zabilježaba
*	Utakmica završava
*	Podatci o ishodu se prijenose u turnir
*	Podatci o statistici igrača se spremaju u bazu

### 2.14.3 Slučaj korištenja Unos rezultata opisan dijagramom klasa
Klase koje su potrebne za ovu funkcionalnost su „Tim“ kako bi dohvatili timove koji igraju, „Korisnik“ za dohvaćanje korisnika te najbitnije „StatistikaIgraca“ kako bi mogli određenom igraču spremati statistiku. „Statistika igraca“ je apstraktna klasa koja se dijeli na dvije klase „StatistikaKošarka“ te „StatistikaNogometRukomet“ . U klasi „Repozitorij“ se nalaze metode koje spremaju statistiku o igraču te te rezultat utakmice.

[![DijagramKlasaUnosRezultata](https://user-images.githubusercontent.com/72389825/167315104-84139dbb-97a9-460a-a3fe-140854f89c4d.png)](https://user-images.githubusercontent.com/72389825/167315104-84139dbb-97a9-460a-a3fe-140854f89c4d.png)


### 2.14.4 Slučaj korištenja Unos rezultata opisan dijagramom slijeda
Ovaj dijagram prikazuje slijed korištenja unosa rezultata. Moderator pokreče turnir te u formi „OdabirFormataTurnira“ odabire format koji može biti „Knockout“ ili „GrupnaFaza“. Ovisno o odabiru se otvara drugačija forma. Ako je Knockout otvorit će se forma „TurnirKnockoutFormat“ koji prikazuje sljedecu utakmicu koje se mora odigrati te moderator klikom na tu opciju pokrece utakmicu. Kada utakmica završi vrača se RezultatUtakmice, gdje se spremio konačni ishod. Isto tako djeluje aplikacija i ako se odabere opcija „GrupnaFaza“. 

[![UnosRezultataDijagramSlijeda vpd](https://user-images.githubusercontent.com/72389825/167315174-55314dde-91e8-41e6-bc19-ff4876e41490.png)](https://user-images.githubusercontent.com/72389825/167315174-55314dde-91e8-41e6-bc19-ff4876e41490.png)


### 2.14.5 Slučaj korištenja Unos rezultata dijagramom aktivnosti
Unos rezultata smo opisali pomoću 2 dijagrama aktivnosti, posebno za košarku i posebno za nogomet i rukomet. Sljedeći dijagram opisuje unos rezultata košarkaške utakmice.

[![image](https://user-images.githubusercontent.com/72389825/189813329-acc5fa69-90d6-498c-b127-882fa010b6d1.png)](https://user-images.githubusercontent.com/72389825/189813329-acc5fa69-90d6-498c-b127-882fa010b6d1.png)


Sljedeći dijagram opisuje unos rezultata nogometne ili rukometne utakmice.

[![image](https://user-images.githubusercontent.com/72389825/189813181-1694f80c-71e1-478c-b4d1-41be03aa9b86.png)](https://user-images.githubusercontent.com/72389825/189813181-1694f80c-71e1-478c-b4d1-41be03aa9b86.png)


### 2.14.6 Model podataka
Model podataka za navedenu funkcionalnost koristi tablice prikazane na slici.  Tablica „clanovi_tima“ sprema sve članove tima, ali tablica „prijava_za_turnir“ sadrži sve odabrane članove tima, tj. članove koji igraju turnir u kojem se odigrava navedena utakmica. Tablica „raspored_utakmica“ sadržava sve utakmice na nekom turniru, te će se pomoću tih podataka slagati formati turnira.

[![ModelPodatakaUnosRezultata](https://user-images.githubusercontent.com/72389825/167315212-f6be0522-3403-4c66-9a40-0cda49c725c4.png)](https://user-images.githubusercontent.com/72389825/167315212-f6be0522-3403-4c66-9a40-0cda49c725c4.png)

### 2.14.7 Rezultirajuća stanja
*	Rezultat utakmice
*	Statistika igrača

### 2.15.8 Poruke u aplikaciji
*	Ako je moderator oduzeo poene igraču koji još nije upisan ispisuje se greška „Igrač 
        ne može imati negativan broj poena“. Isto tako se odnosi i na asistencije, skokove i 
        prekršaje

### 2.15.9 Prikaz formi potrebnih za realizaciju scenarija Unos rezultata 
Forma za unos rezultata kada je košarkaška utakmica se razlikuje od utakmice nogometa i rukometa.  Kod košarkaške utakmice forma sadrži i dodatne mogućnosti za unos statistike igrača (skok, asistencije, prekršaji) te ima i mogućnosti za pribrojavanje dva ili tri poena ako je ostvarena dvica ili trica. Nogometna i rukometna utakmica sadrži samo poene i asistencije. Obje forme imaju isti prikaz timova te rezultata utakmice. Također možemo primijetiti i opcije za oduzimanje bodova, to je postavljeno samo zbog razloga ako moderator pogriješi u unosu da može ispraviti unos.

[![UnosRezultataKošarka](https://user-images.githubusercontent.com/72389825/167315243-fa3a375c-00a2-4cad-ade5-102315eccd55.PNG)](https://user-images.githubusercontent.com/72389825/167315243-fa3a375c-00a2-4cad-ade5-102315eccd55.PNG)

[![UnosRezultataNogometRukomet](https://user-images.githubusercontent.com/72389825/167315327-08fcda88-d2de-4121-9a95-299b6edb4379.PNG)](https://user-images.githubusercontent.com/72389825/167315327-08fcda88-d2de-4121-9a95-299b6edb4379.PNG)



## 2.15 Odobravanje sportskog događaja i dodjeljivanje moderatora (Niki Hercigonja)
U Ovom poglavlju ćemo detaljno razraditi funkcionalnost odobravanja sportskog događaja koji je prijavljen od strane organizacije no nije još odobren od administratora. Isto tako ćemo dodijeliti moderatora tom događaju. 

### 2.15.1 Opis
Nakon što organizacija uspješno pošalje zahtjev za prijavom sportskog događaja, administrator mora prvo odobriti taj događaj te mu dodijeliti moderatore.   

### 2.15.2 Scenarij Odobravanje događaja i dodjeljivanje moderatora 
*	Administrator vidi popis svih događaja koji čekaju odobrenje
*	Administrator odabire jedan događaj
*	Klikom na „Pregled Događaja“ otvara formu gdje vidi informacije o događaju  
*	Administrator odlučuje hoće li prihvatiti ili ne
*	Ako administrator prihvati događaj otvara mu se forma za dodjeljivanje moderatora 
*	Sustav evidentira promjenu te sprema događaj u bazu te ga prikazuje svim korisnicima
*	Ako administrator odbije događaj, mijenja status događaja na „Odbijen“

### 2.15.3 Slučaj korištenja Odobravanje događaja i dodjeljivanje moderatora opisan dijagramom klasa
Bitne Klase potrebne za odvijanje ove funkcionalnosti su „Korisnik“ te „Događaj“. U Klasi repozitorij se nalaze metode potrebne za dohvaćanje svih moderatora prijavljenih u aplikaciji, kako bi se mogao dodijeliti moderator nekom događaju. 

[![PočetnaStranicaDijagramKlasa](https://user-images.githubusercontent.com/72389825/167314638-d6b97628-a9ae-4200-a4a6-d8c66b4bf974.jpeg)](https://user-images.githubusercontent.com/72389825/167314638-d6b97628-a9ae-4200-a4a6-d8c66b4bf974.jpeg)

### 2.15.4 Slučaj korištenja Odobravanje događaja i dodjeljivanje moderatora opisan dijagramom aktivnosti 
Sljedeći dijagram će malo bolje prikazati aktivnosti koje su potrebne za ovu funkcionalnost, također se može prepoznati i slijed događaja.

[![Untitled](https://user-images.githubusercontent.com/72389825/189819666-169b60a1-f159-4a4a-b557-53bcac34e5f0.png)](https://user-images.githubusercontent.com/72389825/189819666-169b60a1-f159-4a4a-b557-53bcac34e5f0.png)



### 2.15.5 Model podataka
Model podataka za navedenu funkcionalnost izgleda ovako. Tablica korisnik nam je uvijek potrebna da dohvatimo korisnike koji su nam potrebni, u ovom slučaju potreban nam je moderator. Također vidimo i tablice „organizacija“ i „događaj“ koje su spojene vezom koja govori da jedna organizacija može kreirati više događaja a događaj može imati samo jednog organizatora. Također vidimo i tablicu „turnir“ u kojoj se spremaju svi turniri navedenog događaja. Veza između događaja i turnira nam govori da jedan događaj može imati više turnira, no jedan turnir pripada samo jednom događaju. 

[![ModelPodatakaAdministratorOpcije](https://user-images.githubusercontent.com/72389825/167314783-e777b4b5-d778-415f-9e11-9fdae3d06e5c.png)](https://user-images.githubusercontent.com/72389825/167314783-e777b4b5-d778-415f-9e11-9fdae3d06e5c.png)


### 2.15.6 Dodatni zahtjevi i poslovna pravila
*	Administrator vidi samo događaje koji nisu odobreni
*	Administrator mora dodati moderatora tom događaju 
### 2.15.7 Rezultirajuća stanja
*	Događaj prihvaćen
*	Događaj odbijen
### 2.15.8 Poruke u aplikaciji
*	Ukoliko administrator ne dodijeli moderatora ispisuje se poruka „Morate dodijeliti moderatora“ 

### 2.15.9 Prikaz formi potrebnih za realizaciju scenarija Odobravanje događaja i dodjeljivanje moderatora
Forma koja se otvara prikazuje popis svih događaja koji nisu odobreni od strane administratora. Također prikazuje dugme „Pregled događaja“ koja otvara formu sa svim informacijama o događaju. Također vidimo i opcije „Prihvati“ i „Odbij“ koje kada selektiramo određeni događaj nam daju mogućnost da odbijemo ili prihvatimo odabrani događaj. 

[![AdministratorOdobriDogađaje](https://user-images.githubusercontent.com/72389825/167314811-c56045ef-984e-41c6-aa86-b1d5eb1834ee.PNG)](https://user-images.githubusercontent.com/72389825/167314811-c56045ef-984e-41c6-aa86-b1d5eb1834ee.PNG)


Ukoliko administrator prihvati događaj, tj. klikne na opciju „Prihvati“, tada mu se otvara nova forma sa opcijom gdje može pronaći moderatora te ga dodijeliti navedenom događaju.

[![AdminDodijeljivanjeModeratoraDogađaju](https://user-images.githubusercontent.com/72389825/167314832-f2f597b4-4652-47ee-bd80-0680b5c94545.PNG)](https://user-images.githubusercontent.com/72389825/167314832-f2f597b4-4652-47ee-bd80-0680b5c94545.PNG)



## 2.16 Generiranje događaja (Antonio De Martini)
U detaljnoj specifikaciji funkcionalnosti generiranja turnira će se obraditi slučajevi korištenja gdje moderator turnira odabire format turnira, određuje raspored grupa i raspored utakmica, a zatim aplikacija generira zadani format po zadanim postavkama.

### 2.16.1 Naziv
Generiranje turnira

### 2.16.2 Opis
Slučaj korištenja generiranja turnira pokreče moderator na dan turnira. Pokretanjem funkcionalnosti generiraj turnir, moderatoru se otvara forma u koju unosi format turnira(samo knockout faza ili grupna plus knockout) te ukoliko se moderator odluči za format grupne faze otključavaju mu se unosi koliko grupa da se generira te koliko timova iz svake grupe prolazi dalje. Ostatak posla odrađuje aplikacija kod raspoređivanja timova i generiranja rasporeda utakmica.

### 2.16.3 Scenarij Generiraj turnir
1. Moderator  određuje format turnira
   - Odabirom formata s grupnom fazom, moderator unosi broj grupa i koliko timova prolazi dalje
2. Aplikacija generira turnir

### 2.16.4 Slučaj korištenja Generiraj turnir opisan dijagramom aktivnosti 
U dijagramu aktivnosti je prikazan tijek generiranja turnira. Moderator na dan turnira generira turnir. Moderator odabire format turnira i ostale postavke. Nakon odabira postavki, klikom na „Generiraj turnir“, aplikacija povlači sve timove koji su se prethodno prijavili za taj turnir. Kada su svi timovi dohvaćeni iz baze, aplikacija raspoređuje timove u prethodno određen broj grupa ukoliko je odabran format s grupnom fazom. S obzirom na format turnira tako će se generirati format utakmica, u grupnoj fazi će se utakmice generirati po grupama, a za knockout fazu će slučajnim odabirom odabirati parovi, ali princip je isti za svaki format. Utakmice koje su slijedeće po rasporedu će biti prikazane na formi te će moderator moći pokrenuti tu utakmicu. Nakon odigrane utakmice će se detalji pohranjivati u bazu i tako sve do kraja turnira.



[![generirajTurnir](https://user-images.githubusercontent.com/101211307/177885085-fe5e1fbe-4425-4d4e-a1c9-f0f8d467519c.jpg)](https://user-images.githubusercontent.com/101211307/177885085-fe5e1fbe-4425-4d4e-a1c9-f0f8d467519c.jpg)


### 2.16.5 Slučaj korištenja Generiraj turnir opisan dijagramom slijeda 

Knockout faza se može izvršiti samostalno ili nakon grupne faze. Jedina razlika je što se provjerava dali su parovi prethodno generirani. Ako nisu onda se generiraju, ali ako jesu izvlače se svi parovi za tu knockout razinu(npr. svi parovi osmine finala) i prikazuju na formi. Zatim se utakmice redom odigravaju. Nakon odigranih svih utakmica za tu knockout razinu dohvaćaju se idući parovi. Proces se ponavlja sve dok se ne odigra finale turnira. Na slici je prikazan dijagram slijeda za turnir s knockout fazom: 

[![GeneriranjeKnockout](https://user-images.githubusercontent.com/101211307/177882828-53b647aa-5901-4e55-ad57-fc32701c6cea.jpg)](https://user-images.githubusercontent.com/101211307/177882828-53b647aa-5901-4e55-ad57-fc32701c6cea.jpg)


### 2.16.6 Forma
Kada moderator započne turnir, program otvara formu za odabir formata turnira: 

[![FormOdabirFormataTurnira](https://user-images.githubusercontent.com/101211307/167310745-a063872f-5117-463c-9d73-cfee4e9d5088.png)](https://user-images.githubusercontent.com/101211307/167310745-a063872f-5117-463c-9d73-cfee4e9d5088.png)

Nakon grupne faze ili odabirom direktnog eliminacijskog turnira otvara se slijedeća forma:

[![FormKnockoutFaza](https://user-images.githubusercontent.com/101211307/175871648-179c0ee3-bc33-40e0-a17d-a709ce58a178.png)](https://user-images.githubusercontent.com/101211307/167310791-64e86da5-1176-4339-814f-d907c67e77b3.png)

### 2.16.7 Tablice korištene za generiranje turnira

[![eraGenerirajKO](https://user-images.githubusercontent.com/101211307/177886956-06a686b2-67d5-40e7-b1d6-e1aaa4ea6eec.png)](https://user-images.githubusercontent.com/101211307/177886956-06a686b2-67d5-40e7-b1d6-e1aaa4ea6eec.png)

## 2.17 Detaljna specifikacija Pregled turnira	(Antonio De Martini)
U pregledu turnira svi korisnici mogu dobiti popis svih postojećih turnira. Dohvaćeni turnire se mogu sortirati po sportu (nogomet, rukomet i košarka) ili po vremenu kada je taj turnir održan. Isto tako se turniri mogu pretraživati po imenu.

### 2.17.1

 Naziv
Pregled turnira

### 2.17.2 Opis
U pregledu turnira svi korisnici mogu dobiti popis svih postojećih turnira. Dohvaćeni turnire se mogu sortirati po sportu (nogomet, rukomet i košarka) ili po vremenu kada je taj turnir održan. Isto tako se turniri mogu pretraživati po imenu.
Svrha ove funkcije je lako pronalaženje željenog turnira u kojem se može sudjelovati ili dohvatiti izvještaj odigranog turnira kako bi se vidjeli detalji tog turnira.

### 2.17.3 Scenarij pregleda turnira
1. Korisnik pristupa formi za pregled turnira
2. Korisnik unosi podatke po kojima želi da događaji budu sortirani ili pretražuje događaje po imenu
3. Sustav dohvaća događaje

Iznimke:
3. Ukoliko aplikacija ne pronađe ni jedan događaj po unesenim podatcima, aplikacija će poslati poruku kako nije našao ni jedan događaj

### 2.17.4 Slučaj korištenja Pregled turnira dijagramom slijeda
Korisnik unosi podatke s kojima želi sortirati događaje u bazi. Klikom na gumb Pretraži, aplikacija dohvaća sve turnire u toj kategoriji. Korisnik isto tako može odabrati turnir i pogledati detalje tog turnira. Ukoliko je turnir već odigran korisnik dobiva izvještaj o tom događaju, ali ako turnir nije odigran, korisniku se otvara forma sa detaljima tog turnira.
Klikom na gumb natrag, korisniku se otvara početna forma.

[![PregledTurnira (1)](https://user-images.githubusercontent.com/101211307/177883168-f1fce6b0-843f-4984-bec7-635037eddd56.jpg)](https://user-images.githubusercontent.com/101211307/177883168-f1fce6b0-843f-4984-bec7-635037eddd56.jpg)


### 2.17.5 Preduvjeti
 - Nema preduvjeta što znači da formu mogu koristiti čak i neregistrirani korisnici

### 2.17.6 Poruke u aplikaciji
 - Ukoliko nije pronađen niti jedan turnir aplikacija će ispisati poruku "Niti jedan turnir nije pronađen"

### 2.17.7 Forma za pregled turnira

[![FormaPregledTurnira](https://user-images.githubusercontent.com/101211307/167311816-7e9b85e7-354e-487a-8b06-bf1a2cd9abe5.png)](https://user-images.githubusercontent.com/101211307/167311816-7e9b85e7-354e-487a-8b06-bf1a2cd9abe5.png)

### 2.17.8 Tablice korištene za pregled turnira

[![eraPregledturnira](https://user-images.githubusercontent.com/101211307/177886856-62303fa5-d9d7-44d5-b2b4-6ce515cfb432.png)](https://user-images.githubusercontent.com/101211307/177886856-62303fa5-d9d7-44d5-b2b4-6ce515cfb432.png)

## 2.18 Detaljna specifikacija Generiranje timova (Veronika Tvrdy)	
U ovom dijelu dokumentacije fokus će biti detaljna razrada funkcionalnost aplikacije Generiranje timova koji se odnosi na korisnike koji žele sudjelovati u događaju ali nisu članovi niti jednog tima. Sustav u takvom slučaju generira timove ukoliko se skupi dovoljan broj igrača, u suprotnom korisnik dobiva obavijest kako generiranje tima nije moguće. 

### 2.18.1 Naziv
Generiranje timova

### 2.18.2 Opis
Slučaj korištenja Generiranje timova  opcija je koju korisnik može odabrati ukoliko nije na taj događaj prijavljen kao član nekog tima. Nakon što završe prijave za neki događaj sustav generira timove ukoliko se skupio broj igrača potreban za tim te sportske kategorije, u suprotnom sustav obavještava korisnika o nedostatku članova za formiranje tima.  

### 2.18.3 Scenarij Generiranja timova
1)	Korisnik pristupa formi za prijavu na turnir
2)	Sustav prikazuje turnire kojima nije istekao rok prijave
3)	Korisnik odabire turnir i opciju Prijavi se samostalno 
4)	Sustav otvara formu za samostalnu prijavu
5)	Sustav prikazuje informacije o događaju na koji se korisnik prijavljuje 
6)	Korisnik upisuje svoje ime i prezime i potvrđuje odabir 
7)	Sustav prikazuje poruku da je korisnik uspješno dodan u proces generiranja tima 
8)	Nakon završetka prijava korisnik može provjeriti uspješnosti generiranja 

Iznimke:

3.a)Ako korisnik klikne na gumb Prijavi se samostalno, a nema turnira za koje može prijaviti sustav mu vraća poruku
6.a)Ako je korisnik već prijavljen za događaj u sklopu nekog tima prijavljenog na turnir sustav mu vraća povratnu poruku i onemogućuje mu prijavu za generiranje tima 
6.b)Ukoliko je korisnik već prijavljen za opciju generiranja tima sustav ga o tomu obavještava i prekida postupak njegove ponovne prijave 
6.c) Ako uneseno ime i prezime nije isto imenu i prezimenu prijavljenog korisnika sustav ga obavještava kako se na turnir može prijaviti samo registrirani korisnik osobno 
8.a) Ako se nije skupio dovoljan broj osoba za tim sustav o tomu obavještava korisnika 
8.b)Ako korisnik klikne na gumb Provjeri svoj status, a nema turnira za koje može provjeriti svoj status sustav mu vraća poruku

### 2.18.4 Funkcionalnost Prijava za turnir opisana dijagramom slučaja korištenja
Korisnik koji je registrirani korisnik, moderator ili administrator u interakciju sa sustavom može ući prilikom pregleda detalja turnira gdje može odabrati opciju prijave tima na događaj ili samostalne prijave na događaj. Kada se korisnik sam prijavljuje na događaj sustav mu nakon isteka roka prijava omogućuje provjeru statusa odnosno povratnu informaciju jesu li se timovi uspjeli generirati ili ne.

[![UML slučaja generiranje timova](https://user-images.githubusercontent.com/93344998/177620634-a54b4671-7c56-4517-9609-88656188a533.png)](https://user-images.githubusercontent.com/93344998/177620634-a54b4671-7c56-4517-9609-88656188a533.png)

### 2.18.5 Slučaj korištenja Generiranje timova opisan dijagramom slijeda
Slijed kojim se izvršava ova funkcionalnost započinje odabirom turnira za prijavu i otvaranjem forme za samostalnu prijavu. Nakon uspješne samostalne prijave korisnik je dodan u listu za generiranje i mora čekati završetak prijava kako bi se timovi mogli generirati. Prilikom odabira koji će se turniri prikazati kod provjere statusa provjerava se i je li lista za generiranje prazna. U slučaju da nije, timovi se pokušaju generirati i na kraju postupka se lista očisti.  

[![UML slijeda generiranje tima](https://user-images.githubusercontent.com/93344998/177620782-ab7971bd-1970-4e23-89c5-5e8516ced2fc.png)](https://user-images.githubusercontent.com/93344998/177620782-ab7971bd-1970-4e23-89c5-5e8516ced2fc.png)

### 2.18.6 Slučaj korištenja Generiranje timova opisan dijagramom aktivnosti
Iz prikazanog dijagrama aktivnosti možemo vidjeti kako korisnik s početne pozicije može izvršiti aktivnost samostalne prijave prilikom koje će se dodati  u listu za generiranje timova ili može odabrati opciju provjere svoga statusa na turnirima koji će se tek održati ali je rok prijave na turnir već gotov. Sustav ga u tom slučaju obavještava je li postao dio nekoga tima ili je formiranje tim neuspješno završilo zbog nepopunjenog minimalnog broja članova u timu. 

[![UML aktivnosti generiranje timova](https://user-images.githubusercontent.com/93344998/177620879-3acf7043-4d65-4956-a3bf-1df76c33d3ee.png)](https://user-images.githubusercontent.com/93344998/177620879-3acf7043-4d65-4956-a3bf-1df76c33d3ee.png)

### 2.18.7 Model podataka
Model podataka koji se koristi prilikom izrade ove specifikacije je identičan modelu opisanom u detaljnoj specifikaciji funkcionalnosti Prijava na turnir jer je ova funkcionalnost proširenje prethodno navedene. Ovdje se u relaciju samostalna_prijava  pohranjuje id korisnika i id turnira na koji se korisnik samostalno prijavljuje. Kako se jedan korisnik može prijaviti na više turnira i na jedan turnir se može prijaviti više korisnika relacija samostalna_prijava  predstavlja slabi entitet koji omogućuje spavanje relacija korisnik i turnir.  

[![Model podataka prijava na turnir](https://user-images.githubusercontent.com/93344998/177620956-e4469a75-eb35-40d1-828e-c77e0417db05.jpg)](https://user-images.githubusercontent.com/93344998/177620956-e4469a75-eb35-40d1-828e-c77e0417db05.jpg)

### 2.18.8 Dodatni zahtjevi i poslovna pravila
*	Korisniku se moraju prikazati informacije o turniru za koji se želi prijaviti 
*	Korisnik se može dodati u proces generiranja tima samo ako nije već prijavljen za isti događaj u sklopu nekog drugog tima 
*	Korisnik može provjeriti rezultat generiranja nakon završenih prijava

### 2.18.9 Preduvjeti 
* Korisnik mora biti registriran 
* Korisnik ne smije biti prijavljen na odabrani događaj do trenutka aktivacije ove opcije 

### 2.18.10 Rezultirajuća stanja 
* Povratna poruka korisniku o uspješnosti generiranja
* U slučaju generiranja tima on se evidentira u bazi i automatski prijavljuje na odabrani događaj 

### 2.18.11 Poruke u aplikaciji
*	Ako je korisnik već prijavljen za događaj u sklopu nekog tima sustav mu vraća povratnu poruku "Već ste prijavljeni na ovaj turnir kao član tima [naziv]"
*	Ukoliko je korisnik već prijavljen za opciju generiranja tima sustav ga o tomu obavještava porukom "Već ste samostalno prijavljeni na ovaj turnir!"
*	Ako korisnik ne unese ime i prezime prilikom prijave "Ime i prezime moraju biti uneseni!"
*	Ako korisnik ne unese svoje ime i prezime "Ne možete prijavljivati druge osobe na turnir!"
*	Ako se nije skupio dovoljan broj osoba za kreiranje tima sustav vraća poruku "Rezultat za korisnika [korisnicko_ime]: Žao nam je ali niste prijavljeni na turnir!"
*	Kada korisnik potvrdi svoj odabir klikom na gumb Prijavi sustav mu vraća poruku "Uspješno ste se samostalno prijavili na turnir [naziv]"
*	Nakon uspješnog generiranja  sustav mu vraća poruku "Rezultat za korisnika [korisnicko_ime]: Prijavljeni ste na turnir kao član tima [tim.naziv]" 
*       Ukoliko korisnik klikne na gumb Prijavi se samostalno, a ne postoji turnir na koje se moguće prijaviti sustav vraća poruku "Ne postoje budući turniri na koje se moguće prijaviti!"
*       Ako korisnik pokuša provjeriti svoj status, a ne postoje turniri budući kojima je završen rok prijave prikazuje mu se poruka "Ne postoje budući turniri sa završenim rokom prijave!"

### 2.18.12	Prikaz formi potrebnih za realizaciju scenarija Generiranje timova 
Kod odabira opcije prijava na turnir otvara se forma koja prikazuje popis svih turnira kojima je rok za prijavu još nije istekao. Odabirom turnira korisnik klikne na gumb Prijavi se samostalno  nakon čega se otvara forma prikazana na drugoj slici. Ostali dijelovi ove forme vezani su za funkcionalnost Prijavi tim  te su opisani u pripadajućem poglavlju.

[![PrijavaNaTurnir](https://user-images.githubusercontent.com/93344998/177621403-33f5e9f7-2306-47d8-96e4-34e6de2e3c74.jpg)](https://user-images.githubusercontent.com/93344998/177621403-33f5e9f7-2306-47d8-96e4-34e6de2e3c74.jpg)

Forma za samostalnu prijavu prikazuje informacije o turniru na koji se korisnik prijavljuje, korisnik unosi ime i prezime te klikom na gumb Prijavi se dodaje na popis za generiranje tima. 

[![PrijaviSeSamostalno](https://user-images.githubusercontent.com/93344998/177621442-9de9b751-c4d0-4f8f-b900-5e0198e9db3c.jpg)](https://user-images.githubusercontent.com/93344998/177621442-9de9b751-c4d0-4f8f-b900-5e0198e9db3c.jpg)

