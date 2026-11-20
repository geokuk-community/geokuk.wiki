GeoKuk keše sám nestahuje. Čte je ze souborů, které máte z GeoGetu,
GSAKu, z geocaching.com (Pocket Query) nebo z jiného programu. Odkud
je čte, nastavíte v **Soubor > Umístění souborů...**, záložky **Keše**,
**GSAK** a **OpenSAK**.

![Umístění souborů, záložka Keše](obrazky/nacteni-umisteni-kese.png)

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
- **zip** s GPX uvnitř (třeba Pocket Query z geocaching.com),
- **fotky** (`.jpg`, `.tif`, `.raw`) se souřadnicemi v EXIF – zobrazí
  se jako waypointy „Fotka“,
- starší soubory `.geokuk` (export starších verzí GeoKuku; nová verze
  je jen čte).

Kromě keší umí zobrazit i Munzee, Waymarky,
[[české geodetické body|České-geodetické-body]] a obecné waypointy.

Jinou složku nastavíte v **Soubor > Umístění souborů...**, záložka
**Keše**, pole „Složka s keškami (GPX) získanými z Geogetu nebo jiného
programu.“: napište cestu, nebo ji vyberte tlačítkem **...**,
a klikněte na **Uložit**.

## GeoGet

GeoKuk umí číst keše přímo z databáze GeoGetu, bez exportu do GPX:

1. Otevřete **Soubor > Umístění souborů...**, záložku **Keše**.
2. U „Datová složka GeoGetu.“ zaškrtněte **Aktivní**.
3. Zkontrolujte cestu (výchozí `C:\geoget\data`) a klikněte na
   **Uložit**.

GeoKuk načte všechny databáze (`.db3`) přímo v této složce, podsložky
neprochází. Databáze otevírá jen pro čtení, nic v nich nemění.
Hodnocení, známka, BestOf, favority, nadmořská výška a vlastní hodnoty
se přenesou ke keším. Hint se z databáze načte, až v detailu keše
kliknete na **Hint**.

## GSAK

1. Otevřete **Soubor > Umístění souborů...**, záložku **GSAK**.
2. U „Datová složka GSAK.“ zaškrtněte **Aktivní**.
3. Zkontrolujte cestu (výchozí `%APPDATA%\gsak\data`) a klikněte na
   **Uložit**.

GeoKuk načte soubor `sqlite.db3` z každé databáze GSAKu (podsložky
datové složky). Když máte databází hodně a chcete zobrazit jen
některé, zaškrtněte **Načítat až po vybrání** a klikněte na **Uložit**.
Databáze, kterou GeoKuk ještě neviděl, se pak nenačte, dokud ji
nevyberete v **Přehledu zdrojů** (viz níže, sloupec **Načíst**). Platí
to pro:

- všechny databáze, když GSAK zapínáte (**Aktivní**) nebo měníte cestu
  k datové složce; volbu můžete zaškrtnout ve stejném uložení,
- databázi, která později přibude v GSAKu.

Databáze z této složky, které už se načítaly, zůstanou načtené;
nechtěné vypněte v **Přehledu zdrojů**. Bez této volby GeoKuk načte
všechny databáze kromě těch, které vypnete v **Přehledu zdrojů**.

Pole **Čas nálezu** určuje políčko GSAKu (výchozí `UserData`), ve
kterém máte čas nálezu ve tvaru `HH:MM`; GeoKuk ho přidá k datu
nálezu.

![Umístění souborů, záložka GSAK](obrazky/nacteni-umisteni-gsak.png)

## OpenSAK

GeoKuk umí číst keše i z databází OpenSAKu:

1. Otevřete **Soubor > Umístění souborů...**, záložku **OpenSAK**.
2. U „Datová složka OpenSAKu.“ zaškrtněte **Aktivní**.
3. Zkontrolujte cestu a klikněte na **Uložit**.

Výchozí složka je ve Windows `Documents\opensak`, když existuje, jinak
`%APPDATA%\opensak`, na macOS `~/Library/Application Support/opensak`,
na Linuxu `~/.local/share/opensak`. GeoKuk načte každou databázi `.db`
v této složce. Se zaškrtnutým **Načítat až po vybrání** se nová databáze
načte, až ji zapnete ve stavovém řádku nebo v **Přehledu zdrojů**.

## Kdy se keše načtou

- při startu programu,
- sami, když se soubory ve složkách změní (GeoKuk je kontroluje každých
  10 sekund) – třeba po exportu z GeoGetu nebo importu v GSAKu,
- po uložení změněné složky v **Umístění souborů**,
- po změně nicku nebo výběru zdrojů ve stavovém řádku nebo v
  **Přehledu zdrojů**.

Když GeoGet nebo GSAK do databáze právě zapisuje, zůstanou na mapě
dříve načtené keše a nové se načtou, až zápis skončí.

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
  drží zamčenou jiný program, nebo chybu; u zamčeného zdroje a chyby je
  důvod v bublině po najetí myší na ikonu,
- když je problém s datovou složkou typu (neexistuje, není dostupná,
  není čitelná nebo je prázdná), ukazuje ikona chybu a bublina radí
  „Zkontrolujte složku v Soubor > Umístění souborů.“; řádek typu v
  tabulce má ve sloupci Stav text problému.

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

## Přehled zdrojů

**Soubor > Přehled zdrojů...** ukáže stejnou tabulku jako najetí na
**Zdroje:** ve stavovém řádku, jde ji otevřít i během načítání. Pod
tabulkou je čas nejnovějších dat. Nad ní jsou odkazy **Vše zapnout** a
**Vše vypnout**.

| Sloupec | Význam |
|---|---|
| Načíst | zrušením zaškrtnutí soubor (nebo celý typ) přestanete načítat |
| Zdroj | typ zdroje (tučně) a pod ním jeho soubory a databáze; plná cesta je v bublině |
| Velikost | velikost na disku (v úzkém okně chybí) |
| WP | počet použitých waypointů; použilo-li se méně než je v souboru, je ve tvaru `1 234 z 1 500  ≠` |
| Stav | načteno, načítá se (s procenty), čeká na načtení, zamčeno jiným programem, chyba čtení, vypnuto |

Klik do sloupce **Načíst** u souboru nebo databáze vypnutého typu
zapne typ jen s touto položkou. Ctrl+klik (na macOS ⌘+klik) do sloupce
**Načíst** u položky načítá z jejího typu jen ji, u typu jen tento typ
(ostatní typy se vypnou). Pravé tlačítko na řádku
otevře nabídku: u typu **Načítat jen …**, **Načítat všechny položky …**
a **Nenačítat …**, u položky **Načítat jen tuto**, **Načítat všechny
v typu …** a **Nenačítat tuto**.

Řádky typů jsou podbarvené šedě výrazněji, jejich soubory střídavě.
Vypnuté řádky jsou šedé. Když je stejná keš ve více zdrojích, ukáže se
ze zdroje s nejnovějšími daty a v druhém zdroji se neukazuje; číslo ve
sloupci **WP** je pak zvýrazněné barvou a bublina říká, kolik keší se neukazuje,
protože jsou ve více zdrojích.

![Přehled zdrojů](obrazky/nacteni-prehled-zdroju.png)

## Moje keše

Aby GeoKuk poznal keše, které jste založili, zadejte v **Soubor >
Nastavit nick...** svůj nick z geocaching.com (případně i číselné Id).
Vlastní keše se pak na mapě odliší a jde je filtrovat. Nalezené keše
GeoKuk pozná z GPX nebo z databáze GeoGetu či GSAKu.

## Když se keše nenačtou

Problémy při načítání GeoKuk ukáže v okně **Přehled problémů**, třeba:

- „V datové složce GeoGetu … nejsou žádné databáze (.db3).“ –
  zkontrolujte složku v **Soubor > Umístění souborů...**,
- „Databáze … je zamčená, GeoGet nebo GSAK do ní právě zapisuje.“ –
  keše se načtou, až zápis skončí,
- „Databáze … má nedokončený zápis z GeoGetu nebo GSAKu.“ nebo „…je
  poškozená“ – otevřete ji v GeoGetu nebo GSAKu, případně spusťte
  údržbu databáze,
- „Databáze GSAKu … obsahuje nestandardní řazení“ – stačí ji v GSAKu
  na chvíli vybrat jako aktivní.

Další rady jsou v [[Časté potíže|Časté-potíže]].
