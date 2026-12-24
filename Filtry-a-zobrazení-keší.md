## Filtr

**Kešoidy > Filtr...** (F2, nebo druhé tlačítko na nástrojové liště,
hned za okem) otevře okno **Výběr filtru**. Zrušením zaškrtnutí skryjete keše
a waypointy s danou vlastností: druh kešoidu, typ keše, druh
dodatečného waypointu, vztah (nehledané, nalezené, vlastní, byl jsem
zde), stav (aktivní, disablovaná, archivovaný), velikost, vyluštěnost,
terén a obtížnost. U každé položky je počet načtených waypointů.
Zobrazí se jen vlastnosti, které se v načtených datech vyskytují.

![Výběr filtru](obrazky/filtr-dialog.png)

**Výchozí filtr skrývá nalezené, disablované a archivované keše
a prodejní místa turistických známek.** Chcete-li je vidět, zaškrtněte
je ve filtru.

Část vlastností (vztah, stav, druh kešoidu, vyluštěnost, typ keše
a druh dodatečného waypointu; ne velikost, terén a obtížnost) jde
rychle přepínat ikonami vpravo na nástrojové liště: každá ikona zapíná
a vypíná jednu vlastnost, bublinová nápověda ukáže kterou, třeba
„Vztah: **Nalezené** (123)“. Ikony jsou ve skupinách oddělených
čárou: vztah, stav (**Disablovaná**, **Archivovaný**), druh kešoidu,
vyluštěnost (**Není vyluštěno**), typy keší a druhy dodatečných
waypointů. Stavy a vyluštěnost mají vlastní ikony: disablovaná je šedá
keš pod červenou značkou zákazu, archivovaný vybledlá keš s červenou
značkou v rohu, nevyluštěná dílek skládačky. Stejné ikony jsou ve
Výběru filtru, ve **Výběru fenotypu** (F6), v **Ladění ikon**
a v nabídce **Zhasni**.

![Ikony filtru na nástrojové liště](obrazky/filtr-lista.png)

**Kešoidy > Implicitní výběr** (Alt+F2) vrátí celý filtr do výchozího
stavu.

Další filtry na nástrojové liště:

| Ovládací prvek | Co dělá |
|---|---|
| **Favorit:** | jen keše s počtem favoritů aspoň zadaným; keše bez údaje o favoritech nastavený práh skryje |
| **Zobrazit:** | **Všechny**, **Bez vynechaných** (skryje ignorované, výchozí), **Jen lovené**, viz [[Výlety a cesty|Výlety-a-cesty]] |

Favority se zobrazí jen tehdy, když je načtená data obsahují (z GeoGetu,
GSAKu nebo GPX). Filtr podle hodnocení na geocaching.cz a BestOf
GeoKuk nemá; tyto hodnoty jsou jen v [[detailu keše|Detail-keše]].

Kontextové menu keše (pravé tlačítko) má podmenu **Zhasni**, které
skryje všechny waypointy se stejnou vlastností jako vybraná keš.

### Skrytí všech kešoidů (F5)

**Kešoidy > Zobrazovat kešoidy** (F5, nebo první tlačítko na liště, s okem
GeoKuku) skryje všechny kešoidy najednou, i s kruhy a popisky; další F5
je zase ukáže. Když jsou kešoidy skryté:

- oko na tlačítku v liště je zesvětlené a přeškrtnuté červenou čarou,
- počty kešoidů ve stavovém řádku jsou na jantarovém podkladu; klik na
  ně kešoidy zobrazí,
- ve **Výběru filtru** je nahoře upozornění „Kešoidy jsou skryté (F5) –
  filtr se teď na mapě neuplatní.“ s tlačítkem **Zobrazit kešoidy**.

### Waypointy u nalezených a vyluštěných keší

V menu **Kešoidy** jsou dvě volby, obě zapnuté:

- **Jen final u nalezených** – u nalezených a vlastních keší ukáže jen
  hlavní waypoint.
- **Jen něco u NEnalezených** – u nenalezených keší (kromě tradičních),
  které mají zadaný final, skryje úvodní souřadnice, parkoviště
  a podobné pomocné waypointy; final, otázky a stage multin zůstanou.

## Zvýraznění

**Kešoidy > Zvýraznění** dá pod ikonu vybraných keší barevný čtverec,
aby je bylo na mapě dobře vidět. Předvolby:

- **Bez zvýraznění**,
- **Terén 4,5 a 5** (výchozí) – aktivní keše s terénem 4,5 žlutě
  a s terénem 5 oranžově,
- **Obtížnost 4,5 a 5** – totéž podle obtížnosti.

**Upravit zvýraznění…** otevře okno **Zvýraznění keší**. Pravidlo je
barva čtverce a vlastnosti, které keš musí mít všechny (třeba druh,
stav a terén); když keš vyhovuje víc pravidlům, platí první. Pravidla
spravujete tlačítky **Přidat…**, **Upravit…**, **Odebrat**, **Nahoru**
a **Dolů**, **Použít** je
uplatní a **Uložit jako předvolbu…** je uloží pod vlastním názvem;
uložené předvolby jsou pak v menu pod vestavěnými.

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
které nejsou keše, šedé. Dodatečné waypointy se jako tečky nekreslí. Nalezené jsou menší, vlastní mají tmavý obrys,
neaktivní a archivované jsou světlejší.

Když je ve výřezu víc waypointů než limit ikon (výchozí 90 000), kreslí se
tečky. Nad limitem teček (výchozí 300 000) se keše nekreslí vůbec a stavový
řádek ukáže „Max. 300 000 teček“ – přibližte mapu nebo zužte filtr. V režimu
**Vždy ikony** se nad limitem ikon objeví „Max. 90 000 bodů“. Oba limity
nastavíte v **Kešoidy > Limity kreslení...**: nižší limit ikon zrychlí posun
mapy, vyšší limit teček potřebuje víc paměti.

![Tečky na oddálené mapě](obrazky/zobrazeni-tecky.png)

**Kešoidy > Zobrazovat kešoidy** (F5) skryje všechny keše najednou,
viz [Skrytí všech kešoidů](#skrytí-všech-kešoidů-f5).

Ikony keší na mapě jde zvětšit v **Soubor > Zobrazení programu...**,
viz [[Časté potíže|Časté-potíže#program-je-pomalý-nebo-mapa-a-menu-sekají-windows]].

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

| Položka v menu Kešoidy | Zkratka | Co ukáže |
|---|---|---|
| **Obsazenost 161 m** | F9 | kruhy o poloměru 161 m kolem finálů, stage a tradičních keší (i skrytých filtrem, ne archivovaných) – místa, kde nemůže vzniknout nová keš; posuvníky vpravo u mapy nastaví jejich šeď a průhlednost |
| **Zvýrazňovací kruhy** | F8 | barevné kruhy kolem každého zobrazeného waypointu, aby byly keše vidět i na pestré mapě |
| **Kruhy 100 m** | Alt+F8 | kruhy v metrech: zvýrazňovací kruhy s pevným poloměrem na zemi (výchozí 100 m); položka se jmenuje podle poloměru, třeba **Kruhy 1 km** nebo **Kruhy 161 m**. Zapne i zvýrazňovací kruhy |
| **Nastavení kruhů...** | Ctrl+F8 | velikost, průhlednost a barva zvýrazňovacích kruhů |

V okně **Nastavení kruhů** zvolíte **Velikost kruhu:** **v pixelech**
(na obrazovce stejně velký kruh při každém přiblížení, 0 až 100 px)
nebo **v metrech** (skutečná velikost na zemi, od 1 m do 50 km, třeba
`161`, `333 m` nebo `1,5 km`; volba v metrech je totéž jako Alt+F8).
Posuvník **Průhlednost kruhů** nastaví průhlednost od 0 % (plně
krycí) do 100 %. Změna velikosti nebo barvy kruhy nevypne.

**Obsazenost 161 m** je na nové instalaci vypnutá. Kreslí se jako jedna
plocha jedné barvy, takže se překryvy neztmavují, a jen při dostatečném
přiblížení. Když je ve výřezu víc než 20 000 keší, nekreslí se.
Posuvníky Obsazenosti jsou tenké, najetím myší ukážou popisky
a aktuální hodnotu.

Kruhy se nekreslí, když by na mapě byly příliš malé (poloměr pod 3 px)
nebo by jich bylo moc a slily by se. Když je některá vrstva kruhů
zapnutá a přesto není vidět, je ve stavovém řádku štítek **Kruhy
skryté**; bublina u něj řekne u každé vrstvy důvod a co udělat (třeba
přiblížit mapu). Když se kruhy v metrech kreslí jen u části keší
(nejbližších ke středu výřezu), je tam štítek **Kruhy omezené**, při
obojím **Kruhy skryté a omezené**.

Po zkratkách F8, Alt+F8 a F9 (a také F5) se uprostřed dole nad měřítkem
na chvíli ukáže zpráva s názvem a stavem, třeba „Kruhy v metrech –
Zapnuto, 100 m“; když se zapnuté kruhy nekreslí, je v ní i důvod.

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
