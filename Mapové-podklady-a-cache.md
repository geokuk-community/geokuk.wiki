## Výběr mapy

Mapu vyberete v menu **Mapy** nebo klávesou:

| Mapa | Klávesa | Poskytovatel |
|---|---|---|
| Základní | Z | Mapy.cz |
| Turistická | T | Mapy.cz |
| Letecká | F | Mapy.cz |
| Turistická zimní | W | Mapy.cz |
| Letecká 2015, 2012, 2006, 2003 | – | Mapy.cz (starší letecké snímky) |
| Zeměpisná | G | Mapy.cz |
| Dopravní | – | Mapy.cz |
| Historická | H | Mapy.cz (mapa z let 1836–52) |
| OpenStreetMap | O | OpenStreetMap |
| Slovensko turistická | – | Freemap Slovakia |
| Slovensko ortofoto | – | Freemap Slovakia |
| ČR ortofoto (ČÚZK) | – | ČÚZK |
| ČR Základní topografická mapa (ČÚZK) | – | ČÚZK |
| SR ortofoto (ZBGIS) | – | GKÚ Bratislava |
| Offline mapa | V | soubory .map v počítači, viz [[Offline mapa|Mapové-podklady-a-cache#offline-mapa]] |

Výchozí je Turistická. Autory mapy (atribuci) ukazuje text vpravo dole
v mapě. Vlastní mapy z jiných zdrojů přidáte podle
[[Uživatelské mapy|Uživatelské-mapy]].

### Mapy ČR a SR z otevřených dat

- **ČR ortofoto (ČÚZK)** a **ČR Základní topografická mapa (ČÚZK)**
  jsou otevřená data Zeměměřického úřadu (ČÚZK). Ortofoto má měřítka
  6 až 20, Základní topografická mapa 6 až 19.
- **SR ortofoto (ZBGIS)** je ortofoto Slovenska z ZBGIS (GKÚ Bratislava),
  měřítka 7 až 19.

Mimo území České republiky, respektive Slovenska zůstane mapa prázdná.

Poskytovatelé map, jejich licence a atribuce jsou v souboru
`licence\MAPOVE-PODKLADY.txt` (v zipu pro Windows ve složce `licence`);
stejný text ukáže **Nápověda > O programu**, tlačítko **Licence a použité
knihovny**.

## Offline mapa

Podklad **Mapy > Offline mapa** (klávesa **V**) kreslí vektorovou mapu
přímo v počítači ze souborů `.map` (formát mapsforge), bez internetu.

### Kde vzít mapy

Soubory `.map` si stáhněte sami, například z
[osm.paws.cz](https://osm.paws.cz/) (česká a slovenská mapa s turistickým
značením) nebo z [OpenAndroMaps](https://www.openandromaps.org/). Data
jsou z OpenStreetMap, © přispěvatelé OpenStreetMap, licence
[ODbL](https://www.openstreetmap.org/copyright); atribuci GeoKuk kreslí
v rohu mapy.

### Kam je dát

Soubory `.map` dejte do složky `data\offline-mapy` (GeoKuk ji při startu
založí). Jinou složku nastavíte v **Soubor > Umístění souborů** na
záložce **Mapy**. Více map ve složce, třeba Česko a Slovensko, se kreslí
naráz. Mapu zkopírovanou do složky za běhu GeoKuk sám načte; dokud se
kopíruje, kreslí se ostatní mapy.

Vykreslené dlaždice se ukládají do cache map (`data\cache`).

### Téma (vzhled mapy)

Vzhled mapy volíte v **Mapy > Téma offline mapy**. Vestavěná témata jsou
Výchozí, Osmarender, Cyklo (Biker) a Motorkářské (Motorider). Jiné téma
(soubor `.zip` nebo `.xml`, například paws z osm.paws.cz) stáhněte
a dejte do složky offline map neupravené, se souborem licence od jeho
autora; nabídne se pak v témže podmenu pod vestavěnými. Položka **Jiný
soubor…** otevře výběr souboru kdekoli na disku. Některá témata mají
nekomerční licenci (například CC BY-NC-SA) a smějí se používat jen
v souladu s ní; GeoKuk je s programem nedodává.

### Ostrá a Rychlejší

V **Soubor > Zobrazení programu...**, rámeček **Mapa**, volíte u offline
mapy **Ostrá**, nebo **Rychlejší**. Rychlejší kreslí dlaždice v menším
rozlišení a systém je zvětší; hodí se pro pomalejší počítač, když
Windows zvětšují obrazovku nad 100 %. Velikost písma a ikon na mapě
nastavíte tamtéž (80 až 150 %). Změna platí hned.

### Přehledová mapa

Zip s programem obsahuje v `data\offline-mapy` přehledovou mapu světa
`prehled-svet-ne.map` (pevnina, moře, státní hranice a české názvy
států; Made with Natural Earth, volné dílo). Offline mapa tak ukáže
celý svět i bez stažených map, ale jen do zhruba 10. měřítka, na
podrobnějších měřítkách už jen jednobarevná plocha; podrobnosti dodá až
mapa `.map` z internetu.

Přehledová mapa je jen v zipu pro Windows a jen ve výchozí složce
`data\offline-mapy`. Na Linuxu a macOS (samotný `geokuk.jar`) ani
s vlastní složkou offline map ji nemáte; soubor můžete zkopírovat ze
zipu. Smazat ji můžete, GeoKuk ji znovu nepřidá.

### Když mapa nejde

Pokud ve složce není žádný soubor `.map`, ukáže se na dlaždici
„Offline mapa: ve složce nejsou soubory .map“ a „Složka: Soubor >
Umístění souborů“. Jediná poškozená mapa se ohlásí jménem souboru
(například „cr.map nejde otevřít“). Je-li poškozená mapa vedle dobré,
kreslí se ta dobrá.

## Cache map na disku

Stažené dlaždice map si GeoKuk ukládá do složky `data\cache`, takže se
podruhé nestahují. Ukládání vypnete v **Mapy > Ukládat mapy**. Složku
`cache` můžete smazat (při vypnutém programu), dlaždice se pak stáhnou
znovu.

## Bez internetu (offline)

**Mapy > Online** přepíná mezi stahováním map z internetu a prací jen
s mapami z cache. V režimu offline se zobrazí jen dlaždice, které už
jsou v cache; nefunguje hledání adresy, kontrola aktualizací ani
hromadné stahování.

Offline mapa (viz [[výše|Mapové-podklady-a-cache#offline-mapa]]) internet nepotřebuje.

## Hromadné stažení map na výlet

Před cestou do míst bez signálu si můžete mapu stáhnout do cache:

1. Zkontrolujte, že je zapnuté **Mapy > Ukládat mapy** – jinak se
   stažené dlaždice neuloží.
2. Zvolte mapu (třeba Turistickou) a přibližte ji na největší měřítko,
   které budete potřebovat.
3. Otevřete **Mapy > Postahovat dlaždice...**. Mapa a největší měřítko
   se převezmou v tu chvíli.
4. V hlavním okně nastavte výřez, který chcete stáhnout.
5. Klikněte na **Stáhnout N dlaždic do cache**. Stáhnou se dlaždice
   výřezu od nejmenšího měřítka mapy až po zvolené. Najednou jde
   stáhnout nejvýš 100 000 dlaždic.

Dialog se zavře, otevře se okno **Servis** a průběh ukazuje samostatné
okno, stahování v něm zastavíte tlačítkem **Zastavit stahování**. Dlaždice, které se nestáhly, doplníte, když
stahování spustíte znovu pro stejný výřez.

![Hromadné stažení dlaždic](obrazky/mapy-postahovat.png)

Hromadně jde stahovat vestavěné mapy Freemap Slovakia (Slovensko
turistická a Slovensko ortofoto). U ostatních vestavěných map (Mapy.cz,
OpenStreetMap, ČR ortofoto a ČR Základní topografická mapa z ČÚZK, SR
ortofoto ze ZBGIS) je tlačítko stahování v dialogu neaktivní a má text
„Mapu … nelze stahovat hromadně“. Totéž tlačítko hlásí „Nejdřív zapněte
Mapy > Ukládat mapy“, když je ukládání map vypnuté. Zobrazené dlaždice se do cache ukládají dál.
Uživatelské mapy jde stahovat hromadně jen s `hromadne=ano`, viz
[[Uživatelské mapy|Uživatelské-mapy]].

## Dlaždice se nenačetla

Když se dlaždici nepodaří stáhnout, je na jejím místě text
„Dlaždici se nepodařilo načíst:“ s důvodem (třeba „bez připojení
k serveru mapy“ nebo „server mapy vrátil chybu 403“) a „Zkusí se
znovu.“ GeoKuk to zkusí sám znovu za chvíli (nejdřív za 15 sekund,
pak za delší dobu). Když chyba trvá u celé mapy, viz
[[Časté potíže|Časté-potíže]].
