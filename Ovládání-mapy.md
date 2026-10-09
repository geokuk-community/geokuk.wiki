![Hlavní okno s popisem částí](obrazky/mapa-popis-okna.png)

Hlavní okno má nahoře menu a nástrojovou lištu, uprostřed mapu a dole
stavový řádek. Vlevo dole je malá letecká mapa okolí vybraného místa,
vpravo dole detail vybrané keše (viz [[Detail keše|Detail-keše]]).

## Posun a přiblížení

| Co chcete | Myš | Klávesnice |
|---|---|---|
| posunout mapu | táhnout myší | šipky (kousek), Ctrl+šipky (o půl obrazovky) |
| přiblížit / oddálit | kolečko myši (kolem místa pod myší) | PageUp / PageDown |
| přiblížit vybraný obdélník | Shift + táhnout myší | – |
| celá Česká republika | – | **Mapy > Na mapu Česka** |
| všechny zobrazené keše | – | **Mapy > Zobrazit všechny keše** |
| celá obrazovka | – | F11 (**Soubor > Celá obrazovka**) |

Číslo za **Z=** ve stavovém řádku je měřítko mapy: čím větší, tím víc
přiblížená.

## Vybrané místo (záměrný kříž)

Kliknutím na mapu vyberete místo, označí ho červený kříž s kroužky.
Na vybrané místo se vztahuje řada příkazů: detail keše, vzdálenost
a azimut, přidání do cesty, **Soubor > Jsem doma...**, kopírování
souřadnic.

- **kliknutí** na mapu – vybere místo,
- **dvojklik** na mapu – vybere místo a posune ho doprostřed mapy,
- **kliknutí na keš** – vybere keš (kříž skočí na ni) a vpravo dole se
  ukáže její detail; na oddálené mapě (měřítko pod 8) keš přímo
  vybrat nejde, přibližte mapu,
- **dvojklik na keš** – otevře listing keše v prohlížeči, **trojklik**
  jeho tiskovou podobu,
- **pravé tlačítko** kdekoli mimo keš – zruší výběr místa.

Malá mapa vlevo dole ukazuje leteckou mapu okolí vybraného místa.
Kliknutím do ní kříž posunete, kolečkem myši nad ní měníte její
velikost.

## Kontextové menu

Pravým tlačítkem nad keší nebo nad křížem se otevře menu s příkazy pro
dané místo.

**Nad keší** mimo jiné: **Zoom keš**, **Centruj**, **Zobrazení na
webu**, **Tisk na webu**, **Url do Geogetu**, **Listing do Geogetu**,
**Přidat do cesty**, **Lovím / Ignoruj / Nevím** (viz
[[Výlety a cesty|Výlety-a-cesty]]), podmenu **Zhasni** (skryje všechny
keše se stejnou vlastností, třeba stejného typu) a na konci seznam
waypointů keše.

**Nad křížem** (myš musí být u kříže): **Vystředit na kříž**,
**Přiblížit**, **Odstranit kříž**, **Přidat do cesty**,
**Na OpenStreetMap...** (otevře místo v prohlížeči), **Souřadnice do
clipboardu**, **Otevřít StreetView**.

![Kontextové menu nad keší](obrazky/mapa-kontextove-menu.png)

## Menu Jít

| Položka | Zkratka | Co dělá |
|---|---|---|
| Zadat souřadnice... | Ctrl+L | přesune mapu na zadané souřadnice, viz [[Hledání|Hledání]] |
| Přesunout domů | Ctrl+D | přesune mapu na domácí souřadnice |
| Keš... | Ctrl+F | hledání keše podle názvu, viz [[Hledání|Hledání]] |
| Adresa... | Ctrl+M | hledání adresy, viz [[Hledání|Hledání]] |
| Na pozici | – | posune mapu na vybrané místo |
| Na střed | – | posune kříž doprostřed mapy |
| Na začátek / konec cesty | Home / End | viz [[Výlety a cesty|Výlety-a-cesty]] |
| Na další bod vpřed / vzad | Alt+→ / Alt+← | po bodech vybrané cesty |
| Souřadnice do clipboardu | Ctrl+C | zkopíruje souřadnice kříže, třeba `N50°05.123 E14°25.456`; když je kurzor v textovém poli (dialog, pole stavového řádku), Ctrl+C kopíruje vybraný text |

Domácí souřadnice nastavíte tak, že kliknete na mapě na místo, kde
bydlíte, a zvolíte **Soubor > Jsem doma...**. Než je nastavíte, je domov
uprostřed České republiky.

Když máte GeoGet a jeho soubor `geohome.ini` s referenčními body, jsou
tyto body v menu Jít (za položkou Souřadnice do clipboardu) se
zkratkami Alt+1, Alt+2 …

## Stavový řádek

![Stavový řádek](obrazky/mapa-stavovy-radek.png)

| Pole | Co ukazuje |
|---|---|
| **Myš:** | souřadnice místa pod myší |
| **Z=** | měřítko mapy |
| **Pozice:** | souřadnice vybraného místa (kříže), `–` když žádné není |
| **Od pozice:** | vzdálenost a azimut od kříže k myši (jen když je kříž) |
| **Vše:** | počet waypointů / počet keší celkem |
| **Filtr:** | totéž po použití filtru; další dvě čísla jsou waypointy ve výřezu mapy bez filtru a s filtrem |
| **Výlet:** | počet lovených / ignorovaných keší |
| soubor s cestami | jen když jsou nějaké cesty: jméno souboru (`*`, když je potřeba uložit) a počet waypointů / počet cest |
| **Zdroje:** | pro každý typ zdroje keší (GPX, GeoGet, GSAK, OpenSAK) zaškrtávátko, název a ikona stavu; najetím myší se ukáže tabulka zdrojů, viz [[Načtení keší|Načtení-keší]] |

Text v polích jde označit a zkopírovat.

## Mřížky a měřítko

V menu **Mřížky** zapnete souřadnicovou mřížku (DD°, DD°MM.MMM,
DD°MM'SS nebo UTM) a měřítko dole uprostřed mapy. **Zhasni mřížky**
vypne všechny mřížky, měřítko nechá.
