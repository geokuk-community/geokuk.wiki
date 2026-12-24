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
| DE topografická mapa (BKG) | – | Bundesamt für Kartographie und Geodäsie |
| AT mapa (basemap.at) | – | basemap.at |
| CH topografická mapa (swisstopo) | – | swisstopo |
| Offline mapa | V | mapy v počítači, viz [[Offline mapy|Offline-mapy]] |

Nová instalace začíná offline mapou, když je ve složce offline map
podrobná mapa, jinak mapou ČR ortofoto (ČÚZK); při první instalaci se
otevře i [[Průvodce nastavením map|Offline-mapy#průvodce-nastavením-map]].
Program si pak pamatuje naposledy vybranou mapu.

Autory mapy (atribuci) ukazuje řádek vpravo dole v mapě. Co se do
řádku nevejde, je za ikonou **ⓘ**; kliknutím na ni se otevře okno
**Atribuce mapy** s plným zněním. Vlastní mapy z jiných zdrojů přidáte
podle [[Uživatelské mapy|Uživatelské-mapy]].

### Mapy z otevřených dat

- **ČR ortofoto (ČÚZK)** a **ČR Základní topografická mapa (ČÚZK)**
  jsou otevřená data Zeměměřického úřadu (ČÚZK). Ortofoto má měřítka
  6 až 20, Základní topografická mapa 6 až 19.
- **SR ortofoto (ZBGIS)** je ortofoto Slovenska z ZBGIS (GKÚ Bratislava),
  měřítka 7 až 19.
- **DE topografická mapa (BKG)** je mapa Německa TopPlusOpen, měřítka
  0 až 18.
- **AT mapa (basemap.at)** je základní mapa Rakouska, měřítka 6 až 19.
- **CH topografická mapa (swisstopo)** je národní mapa Švýcarska,
  měřítka 6 až 18.

Mimo území dané země zůstane mapa prázdná.

Poskytovatelé map, jejich licence a atribuce jsou v souboru
`licence\MAPOVE-PODKLADY.txt` (v zipu pro Windows ve složce `licence`);
stejný text ukáže **Nápověda > O programu**, tlačítko **Licence a použité
knihovny**.

## Přes mapu: trasy a stínovaný reliéf

V menu **Mapy** pod nadpisem **Přes mapu** jsou dvě vrstvy, které se
kreslí přes jakoukoli mapu a vyjdou i v **Tisknout/Rendrovat...**:

- **Turistické a cyklotrasy** – kreslí se ze stažené vrstvy tras (viz
  [[Offline mapy|Offline-mapy#stažení-mapy-a-vrstev]]) nebo z offline map
  z osm.paws.cz ve složce offline map. U offline mapy s tématem paws je
  položka šedá, trasy kreslí téma samo.
- **ČÚZK – Stínovaný reliéf** – jemné stínování terénu České republiky
  z výškového modelu ČÚZK. Jen s připojením k internetu a od
  podrobnějšího měřítka (12 a víc).

## Offline mapa

Podklad **Mapy > Offline mapa** (klávesa **V**) kreslí mapu přímo
v počítači ze souborů `.map`, bez internetu. Mapy zemí, trasy,
vrstevnice a stínování terénu stáhnete v **Mapy > Správce offline
map…**, vzhled mapy zvolíte v **Mapy > Téma offline mapy**. Všechno
o offline mapách je na stránce [[Offline mapy|Offline-mapy]].

## Cache map na disku

Stažené dlaždice map si GeoKuk ukládá do složky `data\cache`, takže se
podruhé nestahují. Ukládání vypnete v **Mapy > Ukládat mapy**. Složku
`cache` můžete smazat (při vypnutém programu), dlaždice se pak stáhnou
znovu.

Do cache se ukládají i dlaždice vykreslené z offline map. Když se
s programem chvíli nepracuje, předkreslí do cache offline mapy pro
oddálená měřítka a okolí zobrazeného místa; jakmile s programem
pracujete, počká. Když nová verze programu kreslí offline mapy jinak,
vykreslí se po aktualizaci dlaždice offline map v cache jednou znovu.
Po změně jedné offline mapy nebo vrstvy se
znovu vykreslí jen dlaždice v oblasti kolem ní.

### Optimalizace cache dlaždic

**Soubor > Optimalizace cache dlaždic…** zmenší soubor s uloženými
dlaždicemi a odstraní dlaždice vykreslené starší verzí mapy nebo tématu;
dlaždice jiných témat a vrstev zůstávají. Okno nejdřív ukáže velikost
cache, kolik zabírají staré dlaždice, velikost po optimalizaci, volné
místo na disku a odhad, jak dlouho to potrvá.

Když je to potřeba, program optimalizaci nabídne sám při startu.
V nabídce zvolíte **Optimalizovat**, nebo **Spustit bez optimalizace**;
když nezvolíte nic, okno se za 30 sekund zavře samo (odpočet se
zastaví, když okno čtete) a program to připomene později.

![Optimalizace cache dlaždic](obrazky/mapy-optimalizace.png)

## Bez internetu (offline)

**Mapy > Online** přepíná mezi stahováním map z internetu a prací jen
s mapami z cache. V režimu offline se zobrazí jen dlaždice, které už
jsou v cache; nefunguje hledání adresy, kontrola aktualizací ani
hromadné stahování.

Offline mapa (viz [[Offline mapy|Offline-mapy]]) internet nepotřebuje.

## Hromadné stažení map na výlet

Před cestou do míst bez signálu si můžete mapu stáhnout do cache:

1. Zkontrolujte, že je zapnuté **Mapy > Ukládat mapy** – jinak se
   stažené dlaždice neuloží.
2. Zvolte mapu a přibližte ji na největší měřítko, které budete
   potřebovat.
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
turistická a Slovensko ortofoto) a AT mapa (basemap.at). U ostatních
vestavěných map (Mapy.cz, OpenStreetMap, ČR ortofoto a ČR Základní
topografická mapa z ČÚZK, SR ortofoto ze ZBGIS, DE topografická mapa
a CH topografická mapa) je tlačítko stahování v dialogu neaktivní a má
text „Mapu … nelze stahovat hromadně“. Totéž tlačítko hlásí „Nejdřív zapněte
Mapy > Ukládat mapy“, když je ukládání map vypnuté. Zobrazené dlaždice se do cache ukládají dál.
Uživatelské mapy jde stahovat hromadně jen s `hromadne=ano`, viz
[[Uživatelské mapy|Uživatelské-mapy]].

Offline mapu tímto dialogem stahovat nemusíte, kreslí se v počítači;
mapy zemí na cestu stáhnete ve
[[Správci offline map|Offline-mapy#správce-offline-map]].

## Dlaždice se nenačetla

Dokud se dlaždice načítá, je na jejím místě náhled z jiného měřítka
a vpravo nahoře v mapě se točí malé kolečko.

Když se dlaždici nepodaří stáhnout, je na jejím místě text
„Dlaždici se nepodařilo načíst:“ s důvodem (třeba „bez připojení
k serveru mapy“ nebo „server mapy vrátil chybu 403“) a „Zkusí se
znovu.“ GeoKuk to zkusí sám znovu za chvíli (nejdřív za 15 sekund,
pak za delší dobu). Když chyba trvá u celé mapy, viz
[[Časté potíže|Časté-potíže]].
