Když kliknutím na mapě vyberete keš (nebo jiný waypoint), ukáže se
vpravo dole v mapě její detail. Zmizí, když výběr zrušíte (pravé
tlačítko na prázdné mapě) nebo vyberete místo bez keše.

![Detail keše](obrazky/detail-kese.png)

Detail obsahuje:

- **název** keše; přeškrtnutý, když keš není aktivní (disablovaná
  tmavě šedě, archivovaná červeně),
- ikonu druhu a ikonu vztahu (nalezená, vlastní),
- vzdálenost a směr od domova (domov nastavíte v **Soubor > Jsem
  doma...**),
- nadmořskou výšku, je-li v datech,
- kód keše (červeně), typ, datum založení a autora,
- tři tlačítka pro výlet: lovím, ignoruji, nevím (viz
  [[Výlety a cesty|Výlety-a-cesty]]),
- tlačítko, které otevře listing keše v prohlížeči.

U keší navíc:

- velikost, **D:** obtížnost a **T:** terén (hvězdičky),
- datum a čas nálezu (zeleně), když jste keš našli,
- **Hodnocení:** hodnocení na geocaching.cz v procentech / počet
  hodnocení, **moje:** vaše známka, **BestOf:** počet BestOf; `?`
  znamená, že hodnota v datech není (u novějších keší se tyto údaje
  nevyplňují),
- počet favoritů (hvězdička s číslem),
- tlačítko **Hint**.

Kód keše a datum nálezu mají odstín upravený podle vzhledu programu,
aby byly čitelné na světlém i tmavém pozadí.

U českého geodetického bodu ukazuje souřadnice S-JTSK (**y =**,
**x =**). Detail [[turistické známky|Turistické-známky]] ukazuje stav
ve sbírce, zemi, popis a odkazy, detail prodejního místa jeho web
a souhrn prodávaných známek.

## Sektor plánovače challenge

Když je zapnutý [[plánovač challenge|Plánovač-challenge]] se
zobrazenou challenge 360°, má detail keše řádek se sektorem, ve kterém
keš leží, třeba „Sektor 213°“. U keše, která leží do 0,05° od hranice
sektoru, je před číslem znak ≈ („Sektor ≈213°“), protože není jisté,
do kterého sektoru patří.

## Souvisí

Když má kešoid související kešoidy, je v detailu oddíl **Souvisí**:
u prodejního místa turistických známek známky, které prodává (nadpis
**Prodává**), u známky prodejní místa (**Prodává se v**). Nadpis
skupiny má počet. Každý řádek má ikonu, kód a název, u známky i stav
ve sbírce. Kešoid skrytý filtrem je šedý s poznámkou „(skryté
filtrem)“. Kliknutím na řádek se mapa přesune na související kešoid
a ukáže se jeho detail. Bez souvislostí oddíl v detailu není.

Stejné kešoidy nabízí v nabídce pravého tlačítka podmenu **Přejít
na**, viz [[Turistické známky|Turistické-známky]].

## Hint

Tlačítko **Hint** ukáže rozkódovaný hint v samostatném okně. U keší
z databáze GeoGetu, GSAKu nebo OpenSAKu se hint přečte z databáze až teď, takže
databáze musí být dostupná. Když keš hint nemá, okno napíše „Keš nemá
hint.“ a tlačítko zešedne.

## Listing a GeoGet

- **dvojklik na keš** na mapě otevře listing v prohlížeči,
- **Kešoidy > Url do Geogetu** (F7) vloží do schránky adresu listingu;
  spuštěný GeoGet si ji ze schránky převezme,
- **Kešoidy > Listing do Geogetu** (F3) vloží adresu tiskové podoby
  listingu, když ji keš má (jinak stejnou adresu jako F7).

Další příkazy pro keš jsou v kontextovém menu (pravé tlačítko na keši),
viz [[Ovládání mapy|Ovládání-mapy]].
