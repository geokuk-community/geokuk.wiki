## Filtr

**Kešoidy > Filtr...** (F2, nebo první tlačítko na nástrojové liště)
otevře okno **Výběr filtru**. Zrušením zaškrtnutí skryjete keše
a waypointy s danou vlastností: typ keše, druh dodatečného waypointu,
vztah (nehledané, nalezené, vlastní), stav (aktivní, disablovaná,
archivovaná), velikost, vyluštěnost, terén a obtížnost. U každé
položky je počet načtených waypointů. Zobrazí se jen vlastnosti, které
se v načtených datech vyskytují.

![Výběr filtru](obrazky/filtr-dialog.png)

**Výchozí filtr skrývá nalezené, disablované a archivované keše.**
Chcete-li je vidět, zaškrtněte je ve filtru.

Část vlastností (vztah, stav, druh, vyluštěnost, typ keše a druh
dodatečného waypointu; ne velikost, terén a obtížnost) jde rychle
přepínat ikonami vpravo na nástrojové liště: každá ikona zapíná
a vypíná jednu vlastnost, bublinová nápověda ukáže kterou, třeba
„Vztah: **Nalezené** (123)“.

**Kešoidy > Implicitní výběr** (Alt+F2) vrátí celý filtr do výchozího
stavu.

Další filtry na nástrojové liště:

| Ovládací prvek | Co dělá |
|---|---|
| **Hodnocení:** | zobrazí jen keše s hodnocením na geocaching.cz aspoň zadaným |
| **BestOf:** | jen keše s počtem BestOf aspoň zadaným |
| **Favorit:** | jen keše s počtem favoritů aspoň zadaným |
| **Výlet:** | **Všechny**, **Bez vynechaných** (skryje ignorované, výchozí), **Jen lovené**, viz [[Výlety a cesty|Výlety-a-cesty]] |

Hodnocení, BestOf a favority se zobrazí jen tehdy, když je načtená data
obsahují (hodnocení a BestOf z databáze nebo GPX GeoGetu, favority
z GeoGetu, GSAKu nebo GPX). Keše bez hodnoty tyto filtry neskrývají.

Kontextové menu keše (pravé tlačítko) má podmenu **Zhasni**, které
skryje všechny waypointy se stejnou vlastností jako vybraná keš.

### Waypointy u nalezených a vyluštěných keší

V menu **Kešoidy** jsou dvě volby, obě zapnuté:

- **Jen final u nalezených** – u nalezených a vlastních keší ukáže jen
  hlavní waypoint.
- **Jen něco u NEnalezených** – u nenalezených keší (kromě tradičních),
  které mají zadaný final, skryje úvodní souřadnice, parkoviště
  a podobné pomocné waypointy; final, otázky a stage multin zůstanou.

## Ikony, nebo tečky

Na oddálené mapě by se ikony slily, proto jsou keše zobrazené jako
barevné tečky. V menu **Kešoidy**:

- **Tečky při oddálení** (výchozí) – do měřítka 12 tečky, při větším
  přiblížení ikony,
- **Vždy ikony**,
- **Vždy tečky**.

Barvy teček: tradiční zelené, multi žluté, mystery, letterbox
a wherigo tmavě modré, virtuální, webcam a earthcache bílé, eventy
červené, Lab keše světle tyrkysové, ostatní typy keší modré a objekty,
které nejsou keše, šedé. Dodatečné waypointy mají barvu podle svého druhu (většinou
modré, stage multin žluté). Nalezené jsou menší, vlastní mají tmavý obrys,
neaktivní a archivované jsou světlejší.

Když je ve výřezu víc waypointů než limit ikon (výchozí 90 000), kreslí se
tečky. Nad limitem teček (výchozí 300 000) se keše nekreslí vůbec a stavový
řádek ukáže „Limit 300 000 teček“ – přibližte mapu nebo zužte filtr. V režimu
**Vždy ikony** se nad limitem ikon objeví „Limit 90 000 waypointů“. Oba limity
nastavíte v **Kešoidy > Limity kreslení...**: nižší limit ikon zrychlí posun
mapy, vyšší limit teček potřebuje víc paměti.

![Tečky na oddálené mapě](obrazky/zobrazeni-tecky.png)

**Kešoidy > Zobrazovat kešoidy** skryje všechny keše najednou.

## Popisky

**Kešoidy > Popisky na mapě** (F12) zobrazí u keší popisky. V **Nastavení
popisků...** (Ctrl+F12) nastavíte písmo, barvu, posun a obsah popisku
pro každý druh waypointu. Obsah se skládá ze zástupných textů, třeba
`{nazev}`, `{wpt}` (kód), `{autor}`, `{zalozeno}`, u keší i `{typ1}`,
`{velikost}`, `{obtiznost}`, `{teren}` a `{info}`; seznam dostupných
je v okně u každého druhu.

Bez popisků ukáže jméno keše bublina, když na mapě (od měřítka 8)
najedete myší na keš.

## Kruhy

| Položka | Zkratka | Co ukáže |
|---|---|---|
| Obsazenost 161 m | F9 | kruhy o poloměru 161 m kolem finálů, stage a tradičních keší – místa, kde nemůže vzniknout nová keš; posuvníky vpravo u mapy nastaví jejich šeď a průhlednost |
| Zvýrazňovací kruhy | F8 | barevné kruhy zvolené velikosti kolem každého zobrazeného waypointu, aby byly keše vidět i na pestré mapě |
| Jednotkové kruhy | Alt+F8 | zvýrazňovací kruhy o velikosti 10 m, 100 m, 1 km … podle měřítka |
| Nastavení kruhů... | Ctrl+F8 | barva a velikost zvýrazňovacích kruhů |

Kruhy se nekreslí, když by na mapě byly příliš malé nebo by se slily.

## Sady ikon

V menu **Ikony** vyberete sadu ikon. Vlastní sada patří do složky
`data\ikony\moje\map\<název sady>`, sady od jiných do
`data\ikony\ostatni\map\<název sady>`. Sada má stejnou strukturu
jako vestavěná sada
[Standard](https://github.com/geokuk-community/geokuk/tree/main/src/main/resources/img/map/Standard)
a musí obsahovat soubor `skla.txt`. Po nakopírování zvolte **Ikony >
Přenačíst ikony**. **Výběr fenotypu...**
(F6) určí, které doplňkové značky se na ikonách kreslí (třeba
vyluštěnost nebo terén); na filtr nemá vliv. Podrobně viz
[[Tvorba vlastních ikon|Tvorba-vlastních-ikon]].
