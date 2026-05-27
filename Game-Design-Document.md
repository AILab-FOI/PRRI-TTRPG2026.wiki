# TTRPG Game Assistant

**Datum izrade:** 23.03.2026. - 27.05.2026.

## Članovi
- Toni Babić
- Patrik Jambrović
- Ivan Nizek
- Sven Rešetar
- Luka Šegović
- David Trstenjak
- Luka Vidak

---

## 1. Sažetak

### 1.1. Koncept aplikacije
Asistent predstavlja sustav podrške za vođenje TTRPG (tabletop role-playing game) igara, namijenjen prvenstveno majstoru igre (Game Masteru). Cilj sustava je olakšati upravljanje igrom kroz integrirano grafičko sučelje koje omogućuje prikaz i kontrolu svih ključnih elemenata igre u stvarnom vremenu.

Sustav omogućuje vizualizaciju scena i prikaz likova (igrača, NPC-ova i protivnika) na jednom ili više zaslona, čime se poboljšava preglednost i imerzija tijekom igranja. Uz to, majstor igre može upravljati zvučnim efektima i pozadinskom glazbom kako bi dodatno obogatio atmosferu fantasy svijeta.

Posebna značajka sustava je integracija s velikim jezičnim modelom (LLM), koji pomaže u generiranju sadržaja poput imena likova, narativnih opisa, dijaloga te nasumičnih događaja i zadataka. Time se smanjuje priprema igre i omogućuje dinamičnije vođenje sesija.

Cjelokupni sustav dizajniran je u fantasy stilu te je kompatibilan s operacijskim sustavima poput Debiana, Ubuntua i Windowsa.


### 1.2. Jedinstvenost

Za razliku od postojećih digitalnih TTRPG alata koji su
prvenstveno usmjereni na online igranje i složeno upravljanje mehanikama, ovaj sustav fokusiran je na
podršku tradicionalnoj igri uživo za stolom, pri čemu majstor igre zadržava punu kreativnu kontrolu,
a tehnologija služi isključivo kao pomoćni alat.

Ključne značajke koje sustav čine jedinstvenim:

- **Integracija s LLM-om u stvarnom vremenu** — za razliku od konkurentskih alata koji nude unaprijed
  pripremljene tablice i generatore, sustav koristi veliki jezični model za dinamičko generiranje imena,
  opisa, dijaloga i nasumičnih događaja prilagođenih trenutnoj situaciji u igri.

- **AI generiranje vizualnog sadržaja** — majstor igre može u nekoliko koraka generirati slike likova i
  pozadinskih scena direktno unutar aplikacije, bez potrebe za vanjskim alatima ili ručnog pretraživanja
  assetova.

- **Jednostavnost i fokus na vođenje sesije** — sučelje je dizajnirano tako da majstor igre može svim
  ključnim funkcijama (vizualizacija, zvuk, generiranje sadržaja) pristupiti s minimalnim brojem koraka,
  bez potrebe za detaljnim prethodnim postavljanjem kampanje.

- **Kombinacija audio-vizualne atmosfere** — istovremena kontrola prikaza scena i zvučne kulise s jednog
  mjesta, čime se postiže imerzivno iskustvo bez potrebe za vanjskim alatima (kao što su zasebni music
  playeri ili prezentacijski programi).

- **Integrirani bacač kockica** — bacač kockica dostupan je direktno unutar aplikacije, čime se
  eliminira potreba za fizičkim kockicama ili zasebnim online alatima te se cijeli tok sesije zadržava
  na jednom mjestu.

- **Podrška za više zaslona** — odvojeni prikaz za majstora igre (s privatnim informacijama i
  kontrolama) i za igrače (s javnom scenom), što omogućuje prirodno korištenje za stolom uz dodatni
  TV ili monitor.

- **Fantasy estetika ugrađena u sučelje** — vizualni stil aplikacije sam po sebi pridonosi atmosferi
  igre, za razliku od generičkih produktivnih alata.

- **Sloboda od pravilnika i sustava igre** — sustav nije vezan uz konkretan RPG
  sustav (D&D, Pathfinder, itd.), već služi kao univerzalni alat primjenjiv na bilo koji TTRPG.


---

## Ciljna publika

**Primarna publika:**
Ovaj asistent namijenjen je prvenstveno majstorima igre (Game Masterima) koji vode TTRPG kampanje i žele unaprijediti organizaciju i prezentaciju svojih sesija. Posebno je koristan za one koji vode igre poput Dungeons & Dragons ili sličnih sustava, gdje je potrebno upravljati velikim brojem informacija, likova i događaja.

Sekundarna ciljana publika uključuje i same igrače, koji indirektno profitiraju kroz bogatije i imerzivnije iskustvo igre zahvaljujući vizualnim prikazima, zvučnim efektima i dinamički generiranom sadržaju.

Sustav je prilagođen kako početnicima koji tek ulaze u svijet TTRPG-a i trebaju pomoć u vođenju igre, tako i iskusnim majstorima igre koji žele ubrzati pripremu i povećati kvalitetu narativa i interakcije tijekom sesija.


---

## 2. Korištenje

### 2.1. Osnovne mehanike aplikacije

Aplikacija podržava Game Mastera u vođenju TTRPG sesije kroz pet osnovnih mehaničkih sustava.

#### 2.1.1. Upravljanje scenom

GM odabire aktivnu lokaciju iz popisa dostupnih pozadina. Promjena scene se prilikom spremanja reflektira na prikazu za igrače.

#### 2.1.2. Upravljanje likovima i NPC-ima

Likovi i NPC-i aktiviraju se ili deaktiviraju jednim klikom. Aktivni likovi automatski se raspoređuju na lijevu, desnu ili središnju poziciju prikaza s animacijom ulaska.

#### 2.1.3. Upravljanje zvukom

Glazba u pozadini odabire se iz popisa i reproducira se kontinuirano, mijenjajući se samo pri eksplicitnoj promjeni. Zvučni efekti odabiru se unaprijed i reproduciraju se po potrebi tijekom sesije.

#### 2.1.4. AI asistent

GM može postavljati pitanja AI asistentu koji odgovara u kontekstu odabranog stila igre. Razgovor se čuva između sesija i može se pregledavati ili brisati.

#### 2.1.5. Generiranje resursa

GM može generirati nove likove, NPC-e i pozadine unosom tekstualnog opisa. Generirani resursi automatski postaju dostupni u aplikaciji bez ponovnog pokretanja.

#### 2.1.6. Bacač kocki

Podržava sve standardne TTRPG kocke (d4 – d100). Prikazuje trenutni rezultat i kratku povijest bacanja.

#### 2.1.7. Stilovi igre

Odabrani stil igre utječe na ton i kontekst odgovora AI asistenta:

| Stil | Opis |
|---|---|
| High Fantasy | Drevna magija, junaci i epske potrage |
| Dark Fantasy | Mračni, moralno dvosmisleni svijet |
| Magitech | Spoj magije i tehnologije |
| Sword & Sorcery | Avantura i moćni čarobnjaci |

---

### 2.2. Sučelje i korisničko iskustvo

#### 2.2.1. Dvoekranski model

Aplikacija je osmišljena za rad na dva ekrana. GM koristi upravljačko sučelje, a igrači gledaju zasebni vizualni prikaz namijenjen projekciji ili drugom monitoru. Igrači nemaju interakcije s aplikacijom - prikaz je pasivan i kontrolira ga isključivo GM.

#### 2.2.2. Upravljačko sučelje

Sučelje je organizirano u zone: gornji dio u kojem se odabiru sve glavne značajke vezane uz sesija, a u donjem dijelu nalaze se akcijski gumbovi.

Pozadine i glazba odabiru se pomoću navigacije strelicama lijevo/desno. Likovi i NPC-i odabiru se klikom na stavku u popisu.

#### 2.2.3. Akcijski gumbovi

- **SAVE THIS SETUP** — sprema trenutne postavke i ažurira prikaz za igrače
- **PLAY** — otvara vizualni prikaz za igrače
- **ASK DM ASSISTANT** — otvara prozor AI asistenta
- **DICE ROLLER** — otvara bacač kocki

#### 2.2.4. Dijaloški prozori

Svaki pomoćni alat (AI asistent, kreiranje likova, bacač kocki) otvara se u zasebnom plutajućem prozoru i može biti otvoren paralelno s glavnim sučeljem.

#### 2.2.5. Vizualni prikaz za igrače

Prikazuje odabranu pozadinu, aktivne likove i reproducira zvuk. Ne sadrži nikakve upravljačke elemente - namijenjen je isključivo atmosferi i vizualnoj potpori sesije.

#### 2.2.6. Vizualni identitet

Sučelje koristi fantasy vizualni jezik: prilagođeni fontovi, tamna paleta boja s naglasnim tonovima i AI-generirane ilustracije.

---

## 3. Vizuali

### 3.1. Vizualni stil
Vizualni identitet aplikacije temelji se na tamnoj fantasy estetici inspiriranoj gotičkim i srednjovjekovnim motivima. Cilj je prenijeti atmosferu stolnih RPG igara direktno u sučelje, čineći samu aplikaciju dijelom iskustva, a ne pukim alatom.

#### 3.1.1. Paleta boja

| Uloga | Boja | Opis |
|---|---|---|
| **Primarna pozadina** | #1a1a1a - #2e2e2e | Tamno siva / ugljen crna |
| **Naglasna boja** | #8E0606 | Tamnocrvena (krv) |
| **Tekst-naslov** | #8E0606 | Crvena s obrubom |
| **Tekst-tijelo** | FFFFFF | bijela |
| **Dekoracija** | slika - #D4AF37 | prigušeno zlatno |
| **Interaktivni elementi** | #8E0606 | Crvena s obrubom |

Paleta je konzistentno mračna i prizemljena, tj. nema jarkih neonskih boja ni čistih bijelih površina. Svaki ekran održava isti emocionalni ton: opasnost, misterij, avantura.

#### 3.1.2. Tipografija

Korišten je "Small Caps" stil za naslove i oznake, što daje drevni, epigrafski dojam karakterističan za fantasy žanr. Primjeri fontova koji su korišteni ili su ekvivalentni korištenima:
- Naslovi i sekcije: Almendra SC
- Tijelo teksta i opcije: Baskervville SC
- Gumbi (Create, Custom, Save, Play): Baskervville SC

Tipografija je konzistentna kroz sve ekrane i doprinosi uranjanju u fantasy atmosferu.

#### 3.1.3. Teksture i pozadine

Sve pozadine su plošno crne ili tamne, ali s metalnom / kovanom teksturom (primjer: dijamantni pleh efekt na ekranu za kreiranje lika), ili maglovitim / dimnim efektima (primjer: zmajevi u magli na glavnom ekranu). Teksture se nikada ne koriste na interaktivnim elementima, zadržane su isključivo za dekorativne površine i pozadine.

#### 3.1.4. Dekorativni elementi i okviri

Okviri sučelja koriste gotičke ukrasne bordere, spiralne valovite motive u uglovima (osobito vidljivo na početnom ekranu i game setup ekranu). Ovi borderi su preuzeti s Pinteresta i prilagođeni u alatu Figma, integrirani kao slojevi iznad pozadinskih slika te konzistentni kroz sve ekrane.

Borderi vizualno odvajaju sučelje od pukog softvera i daju dojam fizičkog predmeta, knjige ili ploče.

#### 3.1.5. Interaktivni elementi

- Radio gumbi za odabir (Race, Class, Background) koriste zlatne kugle kao indikatore, a selektirano stanje prikazuje crvenu kuglu
- Tekstualni okviri (description polje) su gotovo prozirni s tamno sivim rubom, bez jarkih boja
- Akcijski gumbi (Create, Custom, Save, Play) imaju crvenu pozadinu s karakternim fontom i debelim obrubom

### 3.2. Dizajn likova

Likovi u aplikaciji nisu vizualno prikazani kao gotove ilustracije već kao odabiri kroz sučelje za kreiranje lika. Implementirana je i mogućnost samostalnog dodavanja vlastitih likova (kreriranih ili preuzetih). 

#### 3.2.1. Rasne kategorije**

Dostupne rase odražavaju standardni D&D fantasy stil i prikazane su kao odabiri: Human, Elf, Dwarf, Halfling, Tiefling, Gnome.

Svaka rasa implicitno nosi vizualni identitet koji se može prikazati kroz portrete generirane AI-jem ili ručno odabrane slike.

#### 3.2.2. Klasifikacija klasa

| Skupina | Klase | Vizualni karakter |
|---|---|---|
| **Martial** | Barbarian, Rogue, Monk | Tjelesni, ratnici, borci prsa o prsa |
| **Divine** | Cleric, Paladin, Druid | Sveto svjetlo, priroda, zaštita |
| **Arcane** | Wizard, Sorcerer, Warlock | Mistično, tamno, moćno |
| **Hybrid** | Bard, Ranger, Artificer | Kombinacija stilova |

Grupacija nije samo mehanička, svaka skupina sugerira vizualni stil koji se može koristiti pri generiranju portreta ili scene.

#### 3.2.3. Pozadina i povijest lika

Dostupnih 11 osobnosti (Acolyte, Criminal, Folk Hero, Noble, Sage, Soldier, Outlander, Charlatan, Entertainer, Artisan, Hermit) svaka nosi svoju vizualnu narativnu težinu. Također omogućeno korisniku odnosno GM da odabere te ubaci vlastitu osobnost po želji.

### 3.3. Dizajn okružja
Okružja u aplikaciji funkcioniraju na dva nivoa:
1. UI okružje – vizualni stil samog sučelja koji čini "okvir" iskustva
2. Narativno okružje – pozadinske scene i lokacije prikazane igračima

#### 3.3.1. Glavni ekran (Main Menu)

Pozadina glavnog ekrana je fotografski realistična ilustracija fantasy sela s dvorcem, noćnim nebom i vodopadom. Karakteristike:
- Mračna atmosfera, dominantno tamno plavo-sivo nebo
- Topla svjetlost iz prozora krčme / seoske kuće
- Borova šuma, planine, potok – klasičan fantasy krajolik
- Preuzeto s Pinteresta i obrađeno u Figmi te uz pomoć umjetne inteligencije (kontrast, zasićenost, tamni valovi na rubovima)

Na vrhu ovog okružja prikazuje se crveni scroll banner s opcijama izbornika, dizajniran kao svitak s metalnim spiralama. Ovo kombinira fizički predmet unutar vizualne scene.

#### 3.3.2. Ekran (Game setup)

Pozadina ovog ekrana koristi zmajeve u magli, odnosno sivu dimnu estetiku s dva zmaja prikazana u profilu. Stil je:
- Namjerno manje detaljan, gotovo kao tintana ilustracija
- Sivkasti tonovi bez jakih boja – naglasak je na sadržaju (Style, Background, Characters tekst)
- Gotički border u uglovima stapa se s ostatkom sučelja

Ova scena funkcionira kao neutralna platforma na koju se nadograđuje korisnički sadržaj.

Sva okružja prate ista vizualna pravila:
- Tamna paleta bez jakih osvjetljenja
- Organska tekstura (magla, dim, kamen, drvo) – ne digitalne, čiste površine
- Gotički border kao ujednačeni element na svim "full-screen" pogledima
- Crvena kao jedini naglasni element – gumbi, naslovi, interaktivni tekstualni elementi

#### 3.3.3. Alati i proces

Svi vizualni materijali okružja (pozadine, borderi, zmajevi) nastali su kroz sljedeći proces:
1. Pretraga i prikupljanje referenci – Pinterest kao izvоr inspiracije i assetova
2. Obrada u Figmi – prilagodba kontrasta, zasićenosti, boja i kompozicije
3. AI generiranje – određene scene generirane su AI alatima za vizualne koncepte koji nisu pronađeni kao gotovi assetovi
4. Kompozicija u Figmi – spajanje slojeva pozadine, bordera i UI elemenata u finalni dizajn


---

## 4. Zvuk i glazba
Audio komponenta sustava važna je za stvaranje boljeg doživljaja tijekom TTRPG sesija uživo. U aplikaciji je zvuk podijeljen na ugrađene ambijentalne i funkcionalne efekte, dok modularni sustav korisnicima omogućuje da sami prilagode audio okruženje prema potrebama svoje kampanje.

### 4.1. Zvučni efekti
U aplikaciji se koriste dvije vrste zvučnih efekata (SFX): funkcionalni, koji služe kao povratna informacija sučelja, i narativni, koji pojačavaju doživljaj igre. Sustav trenutno sadrži dva ključna ugrađena zvučna efekta:
- Efekt bacanja kockica - Pritiskom na tipku "Play" aktivira se zvučni efekt "klik_na_gumb_play.mp3". Ovaj zvuk simulira kotrljanje fizičkih kockica po stolu za koji smatramo da pomaže igračima da se užive i pripreme za igranje same igre uživo.

- Efekt interakcije sa sučeljem - Aktivira se prilikom klika na bilo koji gumb izuzev gumba "Play". Ovaj zvučni efekt pruža jasnu audio povratnu informaciju Dungeon Masteru da je akcija koju je napravio uspješno izvršena. 

Kako bi se omogućila maksimalna prilagodba atmosfere pojedinoj kampanji, aplikacija ne ograničava korisnika samo na ugrađene zvukove. Sustav koristi otovoreni princip modularnosti koji Dungeon Masteru omogućuje uvoz vlastitih audio zapisa (mp3, oog, wav) u određenu mapu unutar aplikacije, bez potrebe za složenim sučeljem za prijenos datoteka. Ti zvukovi se zatim automatski učitavaju unutar sučelja te se mogu reproducirati jednim klikom tijekom sesije.

### 4.2. Glazba
Asistent dolazi s dvije unaprijed ugrađene fantasy pozadinske skladbe koje se izmjenjuju i reproduciraju u petlji na početnom zaslonu, stvarajući avanturističku atmosferu inspiriranu D&D svijetom tijekom okupljanja igrača i pripreme za igru.

Kada sesija započne i majstor igre preuzme kontrolu nad pločom, glazba početnog zaslona automatski se zaustavlja kako bi se izbjeglo preklapanje zvukova te ostavio prostor za tišinu, ambijentalne efekte ili vanjske playliste koje grupa preferira.

Sustav glazbe osmišljen je tako da korisnicima pruži potpunu slobodu prilagodbe vlastitog iskustva igranja. Korisnici mogu jednostavno dodati vlastitu pozadinsku glazbu prijenosom željene audio datoteke unutar asistenta, čime svaki Dungeon Master može prilagoditi atmosferu svojih kampanja i avantura prema vlastitim željama te stvoriti još zanimljivije i imerzivnije iskustvo za igrače.

---

## 5. Tehnički opis

### 5.1. Stroj igre
**Ren'Py** (verzija 8.x) — open-source stroj igre za vizualne novele temeljen na Pythonu. Ren'Py koristi vlastiti skriptni jezik za scenarije i dijaloge, uz mogućnost Python koda za naprednu logiku, mini-igre i custom sustave. Idealan za vizualne novele, narativne igre i avanture tipa point-and-click.

### 5.2. Platforme
- **Windows** (7, 8, 10, 11) — 32-bit i 64-bit
- **Linux** — Ubuntu 20.04 LTS i noviji, Debian 11 i noviji, te ostale distribucije bazirane na njima
- Ren'Py automatski generira buildove za sve navedene platforme iz istog izvornog koda

### 5.2. Sustavski zahtjevi
| Komponenta | Windows | Linux (Debian/Ubuntu) |
|---|---|---|
| **OS** | Windows 10/11 (64-bit) | Ubuntu 20.04 / Debian 11 ili noviji (64-bit) |
| **Procesor** | Dual-core 1.8 GHz (Intel/AMD) | Dual-core 1.8 GHz (x86_64) |
| **RAM** | 4 GB | 4 GB |
| **Grafička kartica** | OpenGL 2.0 kompatibilna, 512 MB VRAM | OpenGL 2.0 kompatibilna, 512 MB VRAM |
| **Prostor na disku** | ~3 GB (uključuje Ren'Py 8.3.7 SDK i asset-e) | ~3 GB |
| **Rezolucija** | 1300×800 min | 1300×800 min |
| **Zvuk** | Bilo koja kartica kompatibilna s OS-om (potrebna za pygame) | ALSA/PulseAudio (potrebna za pygame) |
| **Python** | Python 3.10+ s paketima: `tkinter`, `pygame`, `Pillow`, `openai` | Python 3.10+ s paketima: `tkinter`, `pygame`, `Pillow`, `openai` |
| **Internet** | Potreban za AI funkcionalnosti (OpenAI API) | Potreban za AI funkcionalnosti (OpenAI API) |
| **Dodatno** | OpenAI API ključ | OpenAI API ključ; `libgl1`, `libopenal1`, `python3-tk` paketi |

---

## 6. Plan razvoja

### 6.1. Ključne točke
- Planiranje i istraživanje
- Usmjerenje dizajna
- Dizajniranje
- Razvoj prototipa
- Glavna implementacija
- Testiranje i ispravljanje grešaka
- Dokumentacija i priprema za objavu
- Završno testiranje
- Izrada prezentacije

### 6.2. Pregled proračuna
TODO

### 6.3. Analiza rizika

| Rizik | Vjerojatnost | Utjecaj | Mjere ublažavanja |
|------|------------|--------|------------------|
| Kašnjenje u razvoju | Srednja | Visok | Redoviti sastanci, praćenje gantograma |
| Tehnički problemi | Visoka | Srednji | Dokumentacija i planiranje alternativnih rješenja |
| Nedostatak resursa | Niska | Visok | Osiguranje potrebnih alata i materijala unaprijed |
| Nedostatak vremena zbog fakultetskih obaveza | Visoka | Visok | Planiranje unaprijed i podjela zadataka |
| Problemi s verzioniranjem koda | Srednja | Visok | Korištenje GitHub repozitorija i rada u granama |
| Problemi s grafikom ili assetima | Srednja | Srednji | Korištenje besplatnih asseta ili jednostavnog dizajna |
| Bugovi pred završetak projekta | Visoka | Srednji | Ostaviti dovoljno vremena za testiranje |

---

## 7. Marketing i monetizacija

### 7.1. Marketinška strategija
Za potrebe marketinga i promocije D&D DM asistenta izrađen je upečatljiv vizualni identitet koji uključuje moderno korisničko sučelje i promotivne materijale inspirirane fantasy atmosferom igre. Cilj je bio stvoriti prepoznatljiv izgled koji će odmah privući pažnju potencijalnih korisnika.

Promotivni materijali obuhvaćaju fotografije, bannere, ikone i logotipe koji se koriste prilikom dijeljenja projekta na društvenim mrežama i drugim platformama. Uz to, na YouTubeu je objavljen promotivni video koji prikazuje mogućnosti asistenta, način korištenja i primjenu tijekom vođenja D&D kampanja.

Sam asistent osmišljen je tako da kroz svoj vizualni stil i promotivne sadržaje korisnike zainteresira i usmjeri prema itch.io stranici na kojoj ga mogu preuzeti i saznati više o projektu.

### 7.2. Strategija monetizacije
Aplikacija će biti potpuno besplatna za korištenje kako bi bila dostupna što širem krugu korisnika, posebice zajednici TTRPG igrača i majstora igre. Cilj je potaknuti rast i prihvaćanje sustava bez financijskih prepreka.

Kao oblik podrške daljnjem razvoju, korisnicima će biti omogućeno dobrovoljno doniranje putem platformi kao što su PayPal i kriptovalute. Ovakav pristup omogućuje zajednici da podrži projekt prema vlastitim mogućnostima, bez obveznih troškova korištenja.

---

## 8. Dodaci

### 8.1. Reference
- Ren'Py Documentation - https://www.renpy.org/doc/html/
- OpenAI API Reference - https://platform.openai.com/docs
- Pygame Documentation - https://www.pygame.org/docs/

### 8.2. Izvori i licence
| Komponenta | Licenca |
|---|---|
| Ren'Py 8.x | MIT |
| Python 3.10+ | PSF |
| Pygame | LGPL |
| Pillow | HPND |
| Fontovi (Almendra SC, Baskervville SC) | SIL Open Font License (OFL) |

Vizualni i zvučni assetovi preuzeti su iz royalty-free izvora ili generirani putem AI alata.

### 8.3. Rječnik
| Pojam | Definicija |
|---|---|
| **TTRPG** | Tabletop Role-Playing Game - stolna igra uloga koja se igra uživo za stolom uz pomoć kockica, papira i mašte |
| **Game Master** | Voditelj igre koji upravlja svijetom, NPC-ima i pravilima |
| **Dungeon Master** | Specifičan naziv za GM-a u D&D sustavu |
| **NPC** | Non-Player Character - lik kojim upravlja GM, a ne igrač |
| **D&D** | Dungeons & Dragons - najpoznatiji TTRPG sustav |
| **LLM** | Large Language Model - veliki jezični model (npr. GPT) |
| **API** | Application Programming Interface - sučelje za komunikaciju između aplikacija |
| **SDK** | Software Development Kit - skup alata za razvoj softvera |
| **Asset** | Resurs (slika, zvuk, font) korišten u aplikaciji |
| **Campaign** | Dugotrajna TTRPG priča sastavljena od više sesija |
| **Session** | Pojedinačni susret igrača koji traje nekoliko sati |
| **Race (rasa)** | Vrsta lika u TTRPG-u (Human, Elf, Dwarf...) |
| **Class (klasa)** | Profesija ili uloga lika (Wizard, Rogue, Paladin...) |
| **Background** | Pozadina lika koja definira njegovu povijest i vještine |