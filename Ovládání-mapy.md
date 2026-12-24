![Hlavní okno s popisem částí](obrazky/mapa-popis-okna.png)

Hlavní okno má nahoře menu a nástrojovou lištu, uprostřed mapu a dole
stavový řádek. Vlevo dole je malá letecká mapa okolí vybraného místa,
vpravo dole detail vybrané keše (viz [[Detail keše|Detail-keše]]).
Uprostřed dole je měřítková lišta, vpravo dole v mapě autoři mapy
(atribuce), vpravo nahoře panel vybrané cesty (viz
[[Výlety a cesty|Výlety-a-cesty#panel-cesty]]).
Atribuce je jeden zkrácený řádek s ikonou ⓘ, klik na ⓘ otevře plné znění
s odkazem na autorská práva OpenStreetMap. Když je vybraná keš, zakryje
atribuci její detail; po kliknutí mimo keš se atribuce zase ukáže.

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

Dokud se dlaždice mapy načítají, točí se vpravo nahoře v mapě malé
kolečko a na místě chybějící dlaždice je náhled z jiného měřítka. Při
prvním načítání mapy po spuštění je mapa bílá (u tmavého vzhledu
tmavá) se slabým logem GeoKuku;
keše, popisky, kruhy a cesty se začnou kreslit, až je načteno aspoň
40 % dlaždic výřezu.

## Vybrané místo (záměrný kříž)

Kliknutím na mapu vyberete místo, označí ho červený kříž s kroužky.
Na vybrané místo se vztahuje řada příkazů: detail keše, vzdálenost
a azimut, přidání do cesty, **Soubor > Jsem doma…**, kopírování
souřadnic.

- **kliknutí** na mapu – vybere místo,
- **dvojklik** na mapu – vybere místo a posune ho doprostřed mapy,
- **kliknutí na keš** – vybere keš (kříž skočí na ni) a vpravo dole se
  ukáže její detail; na oddálené mapě (měřítko pod 8) keš přímo
  vybrat nejde, přibližte mapu,
- **dvojklik na keš** – otevře listing keše v prohlížeči, **trojklik**
  jeho tiskovou podobu,
- **pravé tlačítko** mimo keš – zruší výběr místa a otevře kontextové
  menu (viz níže).

Malá mapa vlevo dole ukazuje leteckou mapu okolí vybraného místa.
Kliknutím do ní kříž posunete, kolečkem myši nad ní měníte její
velikost.

## Kontextové menu

Pravým tlačítkem kdekoli v mapě se otevře menu s příkazy pro dané místo.

**Kdekoli v mapě:** **Otevřít v Mapy.com** (turistická mapa se značkou
v místě), **Otevřít v Google Mapách** a podmenu **Další mapy**
s položkami **OpenStreetMap** a **ČÚZK Geoprohlížeč** (jen v České
republice a jejím okolí). Místo se otevře v prohlížeči tam, kde je
kurzor; když je myš u kříže, v místě kříže.

**Nad keší** navíc mimo jiné: **Zoom keš**, **Centruj**, **Zobrazení na
webu**, **Tisk na webu**, **Url do Geogetu**, **Listing do Geogetu**,
**Přidat do cesty**, **Lovím / Ignoruj / Nevím** (viz
[[Výlety a cesty|Výlety-a-cesty]]), podmenu **Zhasni** (skryje všechny
keše se stejnou vlastností, třeba stejného typu) a na konci seznam
waypointů keše.

**Nad křížem** (myš musí být u kříže) navíc: **Vystředit na kříž**,
**Přiblížit**, **Odstranit kříž**, **Přidat do cesty**, **Souřadnice do
clipboardu** a v podmenu **Další mapy** i **Otevřít StreetView**.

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
bydlíte, a zvolíte **Soubor > Jsem doma…**. Než je nastavíte, je domov
uprostřed České republiky.

Když máte GeoGet a jeho soubor `geohome.ini` s referenčními body, jsou
tyto body v menu Jít (za položkou Souřadnice do clipboardu) se
zkratkami Alt+1, Alt+2 …

## Krátké zprávy po zkratkách

Po klávesových zkratkách **F4**, **F5**, **F8**, **Alt+F8**, **F9**
a **Ctrl+1** až **Ctrl+4** se uprostřed dole nad měřítkem na chvíli
ukáže krátká zpráva s názvem akce a stavem, třeba „Zdroj keší GeoGet –
Vypnuto“ nebo „Kruhy v metrech – Zapnuto, 100 m“. Když se zapnuté kruhy
nekreslí, je ve zprávě i důvod. Zpráva sama zmizí a myš ani klávesy
nezachytává.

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
| soubor s cestami | jen když jsou nějaké cesty: jméno souboru (`*`, když je potřeba uložit) a počet waypointů / počet cest |
| **Výlet:** | jméno aktivního výletu a počet lovených / ignorovaných keší; najetím myší se otevře seznam výletů, viz [[Výlety a cesty|Výlety-a-cesty#pojmenované-výlety]] |
| **Zdroje:** | pro každý typ zdroje keší (GPX, GeoGet, GSAK, OpenSAK) zaškrtávátko, název a ikona stavu; najetím myší se ukáže tabulka zdrojů, viz [[Načtení keší|Načtení-keší]] |
| **Mapy** | ikona stavu offline map, při stahování procenta; najetím myší se otevře Správce offline map, viz [[Offline mapy|Offline-mapy#správce-offline-map]] |
| **Kruhy skryté**, **Kruhy omezené** | jen když zapnuté kruhy nejsou vidět, nebo se kreslí jen částečně; bublina řekne proč a co udělat, viz [[Filtry a zobrazení keší|Filtry-a-zobrazení-keší#kruhy]] |

Když se řádek do šířky okna nevejde (úzké okno, zvětšení obrazovky na
125 % nebo 150 %), zdroje se zúží na zaškrtávátka, „Od pozice:“ se
zkrátí na „Od:“, zmizí počty ve výřezu a nakonec i celkové počty.

Když jsou kešoidy skryté (**F5**), mají počty za **Vše:** a **Filtr:**
jantarový podklad; kliknutím na ně se kešoidy zase zobrazí.

Text v polích jde označit a zkopírovat.

## Mřížky a měřítko

V menu **Mřížky** zapnete souřadnicovou mřížku (DD°, DD°MM.MMM,
DD°MM'SS nebo UTM) a položkou **Zobrazit měřítko** měřítkovou lištu
uprostřed dole v mapě. Lišta má aspoň 4 dílky a na konci délku
s jednotkou. **Zhasni mřížky** vypne všechny mřížky, měřítko nechá.
