# MiniStore
## Informacije o projektu

MiniStore je projekt koji će vlasnicima trgovina mješovite robe omogućiti upravljanje zalihama robe, izdavanje računa kupcima i kreiranje popratne dokumentacije za poslovne procese.

## Članovi tima:
* Bruno Bašić
* Marijan Kovač
* Tea Kovačević

Mentor: Izv. prof. dr. sc. Zlatko Stapić

***
# Opis aplikacijske domene
S obzirom da je aplikacija namijenjena različitim kupcima (trgovinama mješovite robe), njeni će korisnici (vlasnici svake pojedine trgovine) imati mogućnost prilagodbe sučelja i ostalih komponenti (dizajn računa, logotipa i slično) svojim potrebama. Aplikacija je zamišljena na način da ima tri korisničke uloge: _superuser_, administrator i zaposlenik. _Superuser_ može dodavati nove lokacije i kreirati administratorske profile za vlasnika (voditelja) svake pojedine poslovnice. Svakodnevni korisnici apliakcije su zaposlenici (trgovci) koji mogu upravljati artiklima, zaprimati, ali i naručivati artikle od dobavljača. Osim toga aplikacija izdaje račune, ima opciju provođenja inventure, statistiku prodaje, upravljanje satnicom te izradu povratnice. Smatramo kako je aplikacija drugačija jer omogužujemo prilagodbu logotipa, računa i sučelja po svakoj poslovnici te _multi-tenant_ sustav koji nam omogućava da jedinstvena instanca softvera služi različitim kupcima našeg rješenja. Domena aplikacije obuhvaća nekoliko funkcionalnosti koje želimo istaknuti: 

1. Upravljanje artiklima
2. Naručivanje artikala
3. Inventura
4. Statistika prodaje

### Upravljanje artiklima

Korisnik može dodavati novi artikl ili postojećim artiklima povećavati odnosno smanjivati količinu. Ova funkcionalnost koristi QR ili BAR kod koji sadrži osnovne podatke o artiklu (npr. ID i cijena) za dodavanje novih artikala u sustav.

### Naručivanje artikala

Korisnik može izraditi narudžbenicu u PDF formatu za one artikle za koje smatra da će ih u skorijoj budućnosti biti potrebno više na skladištu. 

### Inventura

Funkcionalnost koja omogućuje usklađivanje stvarnog stanja u trgovini sa knjigovodstvenim stanjem, odnosno omogućuje da korisnik utvrdi je li ostvaren manjak ili višak proizvoda u trgovini. 

### Statistika prodaje

Analitički prikaz podataka o prodanim proizvodima u određenom vremenskom razdoblju s ciljem utvrđivanja stanja poslovanja.

***
## Tehnologije i oprema
* C# (.NET, WPF)
* MS SQL
* MS SQL Server Management Studio - za pristup i manipulaciju bazom podataka.
* VisualParadigm
* GithubDesktop