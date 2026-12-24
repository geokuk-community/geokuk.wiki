GeoKuk keše sám nestahuje. Čte je ze souborů, které máte z GeoGetu,
GSAKu, OpenSAKu, z geocaching.com (Pocket Query) nebo z jiného programu.
Odkud je čte, nastavíte v **Soubor > Umístění souborů...** na záložce
**Zdroje keší**. Každý zdroj (GPX, GeoGet, GSAK, OpenSAK) v ní má svůj
rámeček a v nadpisu klávesovou zkratku, kterou ho zapnete a vypnete.

![Umístění souborů, záložka Zdroje keší](obrazky/nacteni-umisteni-zdroje.png)

## Soubory GPX

Výchozí složka je `data\gpx` vedle programu (na Linuxu a macOS
`data/gpx`). Stačí do ní nakopírovat soubory a GeoKuk je do 10
sekund sám načte. Čte i podsložky.

GeoKuk čte:
- **GPX** (`.gpx`) – keše s dodatečnými waypointy, i rozšíření GeoGetu
  (hodnocení, BestOf, známka, nadmořská výška); trasy (track, route)
  ze souborů v této složce se nezobrazí – cesty otevřete v **Cesty >
  Otevřít cesty (gpx)** nebo **Importovat cesty (gpx, ggt)**, viz
  [[Výlety a cesty|Výlety-a-cesty]],
- **zip** s GPX uvnitř (třeba Pocket Query z geocaching.com), i když má
  jména souborů ve starším kódování Windows,
- **fotky** (`.jpg`, `.tif`, `.raw`) se souřadnicemi v EXIF – zobrazí
  se jako waypointy „Fotka“; fotky se stejným jménem v různých složkách
  nebo zipech se načtou všechny,
- **export sbírky turistických známek** (`.csv`, `.txt`), viz
  [[Turistické známky|Turistické-známky]].

Soubory `.geokuk` (vlastní formát starých verzí GeoKuku) GeoKuk
nenačítá. Keše z nich načtěte znovu z GPX nebo z databáze.

Kromě keší umí zobrazit i Munzee, Waymarky,
[[české geodetické body|České-geodetické-body]] a obecné waypointy.

Jinou složku nastavíte v **Soubor > Umístění souborů...**, záložka
**Zdroje keší**, rámeček **GPX (Ctrl+1)**, pole „Složka s keškami (GPX)
získanými z Geogetu nebo jiného programu.“: napište cestu, nebo ji
vyberte tlačítkem **...**, a klikněte na **Uložit**.

## Datové složky nalezené při prvním spuštění

Při prvním spuštění GeoKuk sám hledá datové složky GeoGetu, GSAKu
a OpenSAKu v obvyklých umístěních. Disky neprochází, čte jen soubory
nastavení těch programů:

- **GeoGet** (Windows): datovou složku podle `geogetboot.ini` ve složce
  GeoGetu (`C:\GeoGet` nebo `Program Files`), jinak `%APPDATA%\GeoGet`
  nebo podsložku `data` ve složce GeoGetu,
- **GSAK** (Windows): `%APPDATA%\gsak\data`,
- **OpenSAK**: složku podle nastavení OpenSAKu, jinak výchozí složku
  (viz [OpenSAK](#opensak)).

Nalezený zdroj GeoKuk zapne, ale jen s databází, se kterou ten program
pracoval naposledy. Když ji nejde zjistit, nezapne žádnou. Zdroj má
zaškrtnuté **Nové databáze načíst až po vybrání**, takže ostatní
databáze se nenačtou, dokud je nevyberete v **Přehledu zdrojů** (viz
níže). Tak se ani při velkém počtu databází nenačte všechno naráz.

Složky, které už máte v nastavení (třeba převzaté ze starší verze), GeoKuk
nehledá a nemění. Co našel, zkontrolujete v **Soubor > Umístění
souborů...**.

## GeoGet

GeoKuk umí číst keše přímo z databáze GeoGetu, bez exportu do GPX:

1. Otevřete **Soubor > Umístění souborů...**, záložku **Zdroje keší**,
   rámeček **GeoGet (Ctrl+2)**.
2. U „Datová složka GeoGetu.“ zaškrtněte **Aktivní**.
3. Zkontrolujte cestu (ve Windows výchozí `C:\geoget\data`, jinde
   `~/.wine/drive_c/geoget/data`) a klikněte na **Uložit**.

GeoKuk načte všechny databáze (`.db3`) přímo v této složce, podsložky
neprochází a zálohy GeoGetu (`jméno.RRRRMMDD.db3`) vynechá. Databáze
otevírá jen pro čtení, nic v nich nemění. Hodnocení, známka, BestOf,
favority a vlastní hodnoty se přenesou ke keším. Nadmořská výška se
z databáze načte, až keš otevřete v detailu, hint, až v detailu
kliknete na **Hint**.

## GSAK

1. Otevřete **Soubor > Umístění souborů...**, záložku **Zdroje keší**,
   rámeček **GSAK (Ctrl+3)**.
2. U „Datová složka GSAK.“ zaškrtněte **Aktivní**.
3. Zkontrolujte cestu (výchozí `%APPDATA%\gsak\data`) a klikněte na
   **Uložit**.

GeoKuk načte soubor `sqlite.db3` z každé databáze GSAKu (podsložky
datové složky).

Pole **Čas nálezu** určuje políčko GSAKu (výchozí `UserData`), ve
kterém máte čas nálezu ve tvaru `HH:MM`; GeoKuk ho přidá k datu
nálezu.

## OpenSAK

GeoKuk umí číst keše i z databází OpenSAKu:

1. Otevřete **Soubor > Umístění souborů...**, záložku **Zdroje keší**,
   rámeček **OpenSAK (Ctrl+4)**.
2. U „Datová složka OpenSAKu.“ zaškrtněte **Aktivní**.
3. Zkontrolujte cestu a klikněte na **Uložit**.

Výchozí složka je ve Windows `Documents\opensak`, když existuje, jinak
`%APPDATA%\opensak`, na macOS `~/Library/Application Support/opensak`,
na Linuxu `~/.local/share/opensak`. GeoKuk načte každou databázi `.db`
v této složce.

## Nové databáze načíst až po vybrání

GeoGet, GSAK i OpenSAK mají v **Umístění souborů** volbu **Nové
databáze načíst až po vybrání**. Hodí se, když máte databází hodně
a chcete zobrazit jen některé. Databáze, kterou GeoKuk ještě neviděl,
se pak nenačte, dokud ji nevyberete v tabulce zdrojů: najeďte myší na
**Zdroje:** ve stavovém řádku, nebo otevřete **Soubor > Přehled
zdrojů...** (sloupec **Načíst**). Platí to pro:

- všechny databáze, když zdroj zapínáte (**Aktivní**) nebo měníte cestu
  k jeho datové složce; volbu můžete zaškrtnout ve stejném uložení,
- databázi, která v tom programu později přibude.

Databáze z této složky, které už se načítaly, zůstanou načtené;
nechtěné vypněte v **Přehledu zdrojů**. Bez této volby GeoKuk načte
všechny databáze kromě těch, které vypnete v **Přehledu zdrojů**.

Když zdroj s touto volbou nemá vybranou žádnou databázi, zkratka ani
klik na jeho zaškrtávátko ho nezapne se všemi databázemi. GeoKuk místo
toho ukáže zprávu, třeba „Zdroj keší GSAK – žádná databáze není vybraná,
vyberte ji v Soubor > Přehled zdrojů“.

## Kdy se keše načtou

- při startu programu,
- sami, když se soubory ve složkách změní – třeba po exportu z GeoGetu
  nebo po přepsání souboru GPX. GeoKuk složky kontroluje každých 10
  sekund, když jeho okno není aktivní, jednou za minutu. Soubor, který se
  právě kopíruje nebo ho drží jiný program, se načte, až je volný,
- po uložení změněné složky v **Umístění souborů**,
- po změně nicku nebo výběru zdrojů ve stavovém řádku nebo v
  **Přehledu zdrojů**.

### Změna databáze za běhu

Když GeoGet, GSAK nebo OpenSAK změní databázi, kterou GeoKuk zobrazuje,
GeoKuk ji nenačte hned. Počká, až do ní ten program přestane zapisovat:

- databázi načte 30 sekund po posledním zápisu, každý další zápis
  čekání posune,
- když zápisy trvají déle než minutu (třeba aktualizace keší po
  dávkách), čeká po posledním zápisu 75 sekund,
- dokud má jiný program zápis rozepsaný, nepočítá čas a čeká na konec
  zápisu.

Po čekání GeoKuk změněnou databázi přečte a porovná s minulým načtením.
Znovu načte keše, jen když se opravdu změnily (třeba GeoGet databázi jen
otevřel a nic nezměnil). Do té doby zůstanou na mapě dříve načtené keše.

Čekající změnu ukazuje stavový řádek hodinami u typu zdroje; kliknutím
na ně se změna načte hned. V **Přehledu zdrojů** je u databáze stav
změny a nad tabulkou odkaz **Načíst hned**, viz níže.

## Zdroje ve stavovém řádku

Vpravo ve stavovém řádku je blok **Zdroje:** s jedním přepínačem pro
každý typ zdroje zapnutý v **Umístění souborů** (GPX, GeoGet, GSAK,
OpenSAK). Každý přepínač je zaškrtávátko, název typu a ikona stavu:

- zaškrtávátko má tři stavy: zaškrtnuté (načítají se všechny položky),
  částečně zaškrtnuté (některé položky typu jsou vypnuté) a prázdné
  (typ je vypnutý); klikem typ vypnete, nebo zapnete s dřívějším
  výběrem položek,
- název vypnutého typu je šedý,
- ikona stavu ukazuje, že je typ načtený, že se načítá, že databázi
  drží zamčenou jiný program, chybu, nebo hodiny, když čeká změna
  databáze; bublina po najetí myší na ikonu ukáže stav, datovou složku
  typu a u zámku a chyby i důvod,
- klik na ikonu chyby ukáže, proč se soubory nenačetly; klik na hodiny
  načte čekající změnu hned,
- když je problém s datovou složkou typu (neexistuje, není dostupná,
  není čitelná nebo v ní nejsou databáze), ukazuje ikona chybu a bublina
  radí „Zkontrolujte složku v Soubor > Umístění souborů.“; řádek typu
  v tabulce má ve sloupci Stav text problému.

V okně užším než 900 pixelů názvy typů odpadnou, zůstane zaškrtávátko
a ikona stavu; položky typu se pak ukážou najetím na ikonu a v tabulce
chybí sloupec Velikost.

Ctrl+klik (na macOS ⌘+klik) na zaškrtávátko načítá jen tento typ
a ostatní typy vypne.

Najetí myší na **Zdroje:** ukáže tabulku všech zdrojů, najetí na název
typu jen jeho položky. Tabulka se zavře, když myš opustí blok i tabulku,
nebo klávesou Esc.

Při načítání ukazuje stavový řádek průběh s typem zdroje a cestou v jeho
datové složce, třeba `GSAK\Default\sqlite.db3`; plná cesta je v bublině.
Soubory se zapínají a vypínají i během načítání. Přepnutí načte znovu
jen změněné zdroje a ty, které se s nimi překrývají (stejné keše ve více
zdrojích).

### Zapnutí a vypnutí zdroje z klávesnice

Typy zdrojů zapnete a vypnete i klávesami **Ctrl+1** (GPX), **Ctrl+2**
(GeoGet), **Ctrl+3** (GSAK) a **Ctrl+4** (OpenSAK), také s číslicemi na
číselné klávesnici. Stejné položky jsou v menu **Kešoidy > Zdroje
keší**. Zkratka funguje jako klik na zaškrtávátko typu a uprostřed dole
nad měřítkem se na chvíli ukáže zpráva, třeba „Zdroj keší GeoGet –
Vypnuto“.

Zdroj, který nemá žádné načtené soubory, má v menu vypnutou položku.
Zkratka u něj jen ukáže zprávu: u zdroje vypnutého v **Umístění
souborů** „… – vypnutý, zapnete ho v Soubor > Umístění souborů“, jinak
„… – nemá načtené soubory“.

## Přehled zdrojů

**Soubor > Přehled zdrojů...** ukáže stejnou tabulku jako najetí na
**Zdroje:** ve stavovém řádku, jde ji otevřít i během načítání. Pod
tabulkou je čas nejnovějších dat. Nad ní jsou odkazy **Vše zapnout**,
**Vše vypnout** a, když čeká změna databáze, **Načíst hned**.

| Sloupec | Význam |
|---|---|
| Načíst | zrušením zaškrtnutí soubor (nebo celý typ) přestanete načítat |
| Zdroj | typ zdroje se zkratkou (tučně), za ním šedě jeho datová složka, pod ním jeho soubory a databáze; plná cesta je v bublině |
| Velikost | velikost na disku (v úzkém okně chybí) |
| WP | počet použitých waypointů; použilo-li se méně než je v souboru, je ve tvaru `1 234 z 1 500  ≠` |
| Stav | stav souboru nebo databáze, viz níže |

Ve sloupci **Stav** může být:

| Stav | Význam |
|---|---|
| Načteno | soubor je načtený |
| Načítá se 45 % | soubor se právě čte |
| Čeká na načtení | soubor se bude číst v běžícím načítání |
| Vypnuto | soubor se nenačítá |
| Zamčeno | databázi drží zamčenou jiný program, načte se, až ji uvolní |
| Chyba čtení | soubor se nepřečetl celý (červeně), viz níže |
| Detekována změna | do databáze právě zapisuje jiný program |
| Kontrola změny za 0:30 | databáze se změnila, za uvedenou dobu se zkontroluje |
| Kontrola změny | databáze se právě porovnává s minulým načtením |

U řádku typu může být místo stavu problém se složkou, třeba „Složka
není dostupná.“ nebo „Ve složce nejsou databáze .db3.“

Soubor, který nejde přečíst celý (vadný GPX, poškozená databáze), má
červený stav **Chyba čtení**. Klik na jeho řádek ukáže okno s důvodem;
text v něm jde označit a zkopírovat. Co se ze souboru přečíst dalo,
zůstane načtené, a soubor se zkusí načíst znovu, až se změní.

Šedá složka za názvem typu je zkrácená do šířky sloupce, celá je
v bublině. Klik na ni otevře složku ve správci souborů.

Klik do sloupce **Načíst** u souboru nebo databáze vypnutého typu
zapne typ jen s touto položkou. Ctrl+klik (na macOS ⌘+klik) do sloupce
**Načíst** u položky načítá z jejího typu jen ji, u typu jen tento typ
(ostatní typy se vypnou). Pravé tlačítko na řádku
otevře nabídku: u typu **Načítat jen …**, **Načítat všechny položky …**,
**Nenačítat …**, **Otevřít složku**, **Kopírovat cestu ke složce**
a **Umístění souborů...**, u položky **Načítat jen tuto**, **Načítat
všechny v typu …** a **Nenačítat tuto**.

Řádky typů jsou podbarvené šedě výrazněji, jejich soubory střídavě.
Vypnuté řádky jsou šedé. Když je stejná keš ve více zdrojích, ukáže se
ze zdroje s nejnovějšími daty a v druhém zdroji se neukazuje; číslo ve
sloupci **WP** je pak zvýrazněné barvou a bublina říká, kolik keší se neukazuje,
protože jsou ve více zdrojích. Za nalezenou se keš počítá, když ji jako
nalezenou má kterýkoli zdroj.

![Přehled zdrojů](obrazky/nacteni-prehled-zdroju.png)

## Moje keše

Aby GeoKuk poznal keše, které jste založili, zadejte v **Soubor >
Nastavit nick...** svůj nick z geocaching.com (případně i číselné Id).
Vlastní keše se pak na mapě odliší a jde je filtrovat. Nalezené keše
GeoKuk pozná z GPX nebo z databáze GeoGetu, GSAKu či OpenSAKu.

## Když se keše nenačtou

Co se při načítání nepovedlo, ukazuje **Přehled zdrojů** ve sloupci
**Stav** a ikona typu ve stavovém řádku, třeba:

- „Ve složce nejsou databáze .db3.“ nebo „Složka není dostupná.“ u typu
  – zkontrolujte složku v **Soubor > Umístění souborů...**,
- **Zamčeno** – databázi drží jiný program, keše se načtou, až ji
  uvolní,
- **Chyba čtení** – klik na řádek ukáže důvod, třeba:
  - „Databáze … má nedokončený zápis z GeoGetu nebo GSAKu.“ nebo „…je
    poškozená“ – otevřete ji v GeoGetu nebo GSAKu, případně spusťte
    údržbu databáze,
  - „Databáze GSAKu … obsahuje nestandardní řazení“ – stačí ji v GSAKu
    na chvíli vybrat jako aktivní.

Další rady jsou v [[Časté potíže|Časté-potíže]].
