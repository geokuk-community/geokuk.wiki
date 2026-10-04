GeoKuk keše sám nestahuje. Čte je ze souborů, které máte z GeoGetu,
GSAKu, z geocaching.com (Pocket Query) nebo z jiného programu. Odkud
je čte, nastavíte v **Soubor > Umístění souborů...**, záložky **Keše**
a **GSAK**.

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

Kromě keší umí zobrazit i Munzee, Waymarky, české geodetické body
a obecné waypointy.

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

## Kdy se keše načtou

- při startu programu,
- sami, když se soubory ve složkách změní (GeoKuk je kontroluje každých
  10 sekund) – třeba po exportu z GeoGetu nebo importu v GSAKu,
- po uložení změněné složky v **Umístění souborů**,
- po změně nicku nebo výběru zdrojů v **Přehledu zdrojů**.

Když GeoGet nebo GSAK do databáze právě zapisuje, zůstanou na mapě
dříve načtené keše a nové se načtou, až zápis skončí.

## Přehled zdrojů

**Soubor > Přehled zdrojů...** (nebo kliknutí na **zdroje** vpravo
ve stavovém řádku) ukáže, ze kterých souborů se keše načetly:

| Sloupec | Význam |
|---|---|
| Zdroj | soubor nebo složka |
| Načíst | zrušením zaškrtnutí soubor (nebo celou složku) přestanete načítat |
| WP braných | waypointy, které se opravdu použily |
| WP celkem | všechny waypointy v souboru |

Když je stejný waypoint ve více souborech, použije se jen jednou;
proto může být „WP braných“ menší než „WP celkem“.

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
