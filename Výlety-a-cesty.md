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

Filtr **Výlet:** na nástrojové liště pak vybírá, co se zobrazí:
**Všechny**, **Bez vynechaných** (skryje ignorované, výchozí) nebo
**Jen lovené**. Počet lovených a ignorovaných keší ukazuje stavový
řádek za **Výlet:**.

- **Zoom výlet** – nastaví mapu tak, aby byly vidět všechny lovené keše,
- **Výlet do Geogetu** – předá všechny lovené keše spuštěnému GeoGetu
  přes schránku (do schránky postupně vkládá adresy jejich listingů);
  ve schránce nakonec zůstane adresa poslední keše,
- **Žádné nelovím** / **Žádné neignoruji** – po potvrzení zruší
  označení u všech keší.

Výlet se ukládá sám do `data\vylety\lovim.ggt` a `tedne.ggt` (seznamy
kódů keší).

## Cesty

![Cesta na mapě](obrazky/cesty-na-mape.png)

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

### Úpravy myší

- tažením bodu ho přesunete; když ho přetáhnete zpátky na spojnici
  sousedních bodů, zmizí,
- tažením za úsek mezi body vložíte nový bod,
- přetažením konce cesty na konec jiné cesty se cesty spojí,
- najetím myší na cestu se ukáže vzdálenost od začátku a do konce.

Pravým tlačítkem nad cestou se otevře menu s dalšími úpravami: přepnout
úsek na **vzdušný** (kreslí se čárkovaně a nepočítá se do délky,
třeba přejezd autem) nebo běžný, **Rozdělit cestu**, **Uříznout
cestu**, **Obrátit cestu**, **Uzavřít cestu** (spojí konec se
začátkem), **Smazat cestu**, **Připojit vybranou cestu** a další.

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

Když jsou otevřené nějaké cesty, ukazuje stavový řádek jméno otevřeného
souboru, `*` když jsou v něm neuložené změny, a počet bodů a cest. Když cesty
s neuloženými změnami zavíráte nebo ukončujete GeoKuk, program se
zeptá v okně **Uložení změn v cestách** (**Uložit změny**, **Zahodit
změny**, **Zrušit**). Vzdušné úseky se
v GPX uloží jako přerušení trasy (nový `trkseg`).
