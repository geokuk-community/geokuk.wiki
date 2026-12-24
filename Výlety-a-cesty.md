GeoKuk má dva nástroje pro plánování:

- **výlet** – u keší si označíte, které chcete lovit a které
  ignorovat,
- **cesty** – čáry na mapě (trasa, kudy půjdete), s délkou; ukládají
  se do GPX.

## Výlet: lovím, ignoruji

Vyberte keš na mapě a zvolte:

| Položka (menu Výlety) | Klávesa | Co dělá |
|---|---|---|
| Lovím | + | keš chcete lovit; na mapě dostane zelený čtverec |
| Ignoruj | - | keš nechcete; na mapě dostane černý čtverec |
| Nevím | * | zruší označení |

Totéž jde z kontextového menu keše nebo tlačítky v detailu keše.

Výběr **Zobrazit:** na nástrojové liště pak určuje, co se zobrazí:
**Všechny**, **Bez vynechaných** (skryje ignorované, výchozí) nebo
**Jen lovené**. Počet lovených a ignorovaných keší ukazuje stavový
řádek za **Výlet:**.

- **Zoom výlet** – nastaví mapu tak, aby byly vidět všechny lovené keše,
- **Výlet do Geogetu** – předá všechny lovené keše spuštěnému GeoGetu
  přes schránku (do schránky postupně vkládá adresy jejich listingů);
  ve schránce nakonec zůstane adresa poslední keše,
- **Žádné nelovím** / **Žádné neignoruji** – po potvrzení zruší
  označení u všech keší.

Aktivní výlet se ukládá sám do `data\vylety\lovim.ggt` a `tedne.ggt`
(seznamy kódů keší).

### Pojmenované výlety

Výletů můžete mít víc, třeba jeden na každou oblast. Ve stavovém řádku
je za **Výlet:** jméno aktivního výletu. Najetím myší na něj (nebo
kliknutím) se otevře seznam výletů s počtem lovených a vynechaných
keší:

- **Nový výlet…** založí prázdný výlet a přepne na něj; jméno
  potvrdíte tlačítkem **Založit**,
- **Aktivovat** přepne na jiný výlet; značky Lovím a Ignoruj na mapě
  i filtr **Zobrazit:** se pak řídí jím,
- **Přejmenovat** změní jméno (nejvýš 60 znaků, dva výlety nesmějí mít
  stejné jméno),
- **Smazat** výlet po potvrzení smaže; když mažete aktivní výlet,
  aktivním se stane **Výchozí**. Výlet Výchozí smazat nejde.

![Seznam výletů](obrazky/vylety-seznam.png)

Aktivní výlet je vždy v souborech `lovim.ggt` a `tedne.ggt`, takže je
GeoGet i jiné programy najdou tam, kde dosud. Ostatní výlety jsou ve
složce `data\vylety\ulozene`, seznam výletů v souboru
`data\vylety\vylety.txt`.

## Cesty

![Cesta na mapě](obrazky/cesty-na-mape.png)

Cesty jsou azurové, vybraná cesta má tmavý lem. Úseky se kreslí podle
toho, jak vedou:

| Úsek | Čára | Do délky cesty |
|---|---|---|
| po cestě (po cestách a pěšinách z offline mapy) | plná | počítá se |
| rovně (přímou čarou mezi body) | čárkovaná | počítá se |
| vzdušný (přeskok, třeba přejezd autem) | tečkovaná | nepočítá se |

### Nakreslení cesty

1. Podržte **Ctrl**. Od posledního bodu vybrané cesty (nebo od kříže)
   se za myší táhne čára a bublina ukazuje délku.
2. **Ctrl + kliknutí** přidá bod. Bod se přichytí na keš nebo na konec
   jiné cesty, když je poblíž.
3. Pusťte Ctrl. Další Ctrl + kliknutí pokračuje ve stejné cestě.
4. Novou cestu začnete tak, že pravým tlačítkem zrušíte výběr cesty
   a znovu přidáváte s Ctrl.

Klávesou **Insert** (**Cesty > Přidat do cesty**) přidáte vybranou keš
nebo místo na nejvhodnější místo vybrané cesty; když žádná cesta není
vybraná, použije se nejbližší, a když žádná není, založí se. **Delete** (**Odebrat z cesty**) bod odebere.

Insert vloží bod do nejbližšího úseku cesty. Když se cesta kříží nebo vede kousek vedle sebe, přidejte bod raději **Ctrl + kliknutím** – to ho připojí vždy za poslední bod.

### Úseky po cestách

Úsek cesty může vést po cestách a pěšinách z offline mapy, takže je to
pěší trasa, kterou GeoKuk najde i bez internetu. Stačí mít v počítači
offline mapu místa (viz [[Offline mapy|Offline-mapy]]); podkladem může
být jakákoli mapa.

- Jak povedou **nové** úseky, volíte v panelu cesty u **Nové úseky:**
  (**po cestě**, nebo **rovně**). Výchozí je po cestě. Kde offline mapa
  není, povede nový úsek rovně.
- U jednoho úseku to změníte pravým tlačítkem nad úsekem: **Vést úsek
  … po cestě**, **Vést úsek … rovně**, nebo **Přepni úsek … na
  vzdušný** (u vzdušného úseku **Přepni úsek … na úsek po cestě**,
  popřípadě **na rovný**).
- Trasu po cestách nenajde, když místo není na offline mapě, když tudy
  na mapě nevede cesta, nebo když je úsek delší než 30 km. Takový úsek
  se kreslí rovně a panel cesty ho počítá jako „Úseky bez trasy po
  cestách“; důvod řekne bublina.
- **Cesty > Přepočítat úseky po cestě** (v závorce počet takových
  úseků) nebo tlačítko **Přepočítat** v panelu cesty zkusí trasu
  najít znovu, třeba po stažení offline mapy.

### Panel cesty

Vpravo nahoře v mapě je panel s údaji o vybrané cestě: jméno, délka
(z toho po cestách), počet bodů a keší, počet vzdušných úseků (do délky
se nepočítají) a úseků bez trasy po cestách, a přepínač **Nové úseky:**.
Ve výchozím stavu je panel zapnutý; skryjete ho křížkem **×** v panelu
nebo v **Cesty > Panel cesty**, kde ho zase zapnete.

![Panel cesty](obrazky/cesty-panel.png)

### Úpravy myší

- tažením bodu ho přesunete; když ho přetáhnete zpátky na spojnici
  sousedních bodů, zmizí,
- tažením za úsek mezi body vložíte nový bod,
- přetažením konce cesty na konec jiné cesty se cesty spojí,
- najetím myší na cestu se ukáže vzdálenost od začátku a do konce.

Pravým tlačítkem nad cestou se otevře menu s dalšími úpravami: způsob
vedení úseku (viz výše), **Rozdělit cestu**, **Uříznout cestu**,
**Obrátit cestu**, **Uzavřít cestu** (spojí konec se začátkem),
**Smazat cestu**, **Připojit vybranou cestu** a další.

### Pohyb po cestě

| Položka (menu Jít) | Klávesa |
|---|---|
| Na začátek cesty | Home |
| Na konec cesty | End |
| Na další bod vpřed | Alt+→ |
| Na další bod vzad | Alt+← |

### Uložení a otevření

Cesty se ukládají do GPX, výchozí složka je `data\cesty`. V menu
**Cesty**:

| Položka | Co dělá |
|---|---|
| Otevřít cesty (gpx) | otevře soubor a nahradí jím všechny cesty na mapě |
| Importovat cesty (gpx, ggt) | přidá cesty ze souboru GPX; ze souboru GGT (seznam keší) udělá cestu přes jejich hlavní waypointy |
| Uložit cesty (gpx) | Ctrl+S |
| Uložit cesty (gpx) jako... / Uložit kopii cest (gpx)... | uloží do jiného souboru |
| Zavři cesty (gpx) | odstraní cesty z mapy a zavře soubor |
| Exportovat cesty do GGT... | uloží seznam keší na cestách pro GeoGet |
| Poslat kešoidy na cestách do Geogetu | předá keše na cestách GeoGetu přes schránku |

Dialogy **Otevřít** a **Importovat** začínají ve složce naposledy
otevřeného souboru cest a žádný soubor nepředvybírají. Otevřít ukazuje
soubory GPX, Importovat soubory GPX i GGT. Když soubor neexistuje nebo
nejde načíst, GeoKuk to ohlásí i s cestou k souboru a otevřené cesty
zůstanou.

Když jste otevřeli GPX z jiného programu, **Uložit cesty** nabídne
právě tento soubor; přepsání potvrdíte.

Když jsou otevřené nějaké cesty, ukazuje stavový řádek jméno otevřeného
souboru, `*` když jsou v něm neuložené změny, a počet bodů a cest. Když cesty
s neuloženými změnami zavíráte nebo ukončujete GeoKuk, program se
zeptá v okně **Uložení změn v cestách** (**Uložit změny**, **Zahodit
změny**, **Zrušit**). Vzdušné úseky se
v GPX uloží jako přerušení trasy (nový `trkseg`). Úsek po cestě se
uloží se všemi body trasy, takže ho jiné programy i GPS ukážou tak, jak
vede po cestách; GeoKuk po otevření souboru pozná, které body jsou body
cesty.
