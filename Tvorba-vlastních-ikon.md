Ikonu každého waypointu GeoKuk skládá z obrázků podle jeho vlastností:
typu keše, vztahu (nalezená, vlastní), stavu, výletu a dalších. Obrázky
i pravidla, kdy se který použije, jsou obyčejné soubory. Vestavěnou sadu
**Standard** proto můžete doplnit nebo změnit a můžete si udělat
i vlastní sadu, bez zásahu do programu.

## Pojmy

| Pojem | Význam |
|---|---|
| **kešoid** | keš, waymark, Munzee, fotka, český geodetický bod nebo obecný waypoint; má jeden **hlavní** waypoint a může mít **vedlejší** (dodatečné waypointy keše, připojené body) |
| **gen** | jedna vlastnost waypointu, třeba vztah nebo velikost |
| **alela** | hodnota genu, třeba `fnd` (nalezené) u genu vztah; každý gen má výchozí alelu |
| **sada ikon** | složka se vším, co je potřeba ke kreslení ikon; vybírá se v menu **Ikony** |
| **sklo** | samostatně kreslená vrstva ikon všech waypointů; ikona se skládá z několika skel přes sebe |
| **vrstva** | podsložka skla; z každé vrstvy se pro waypoint vybere nejvýš jeden soubor |

## Kde ikony jsou

GeoKuk skládá sady ikon ze tří míst:

1. vestavěná sada uvnitř programu, k prohlédnutí na GitHubu ve složce
   [img/map/Standard](https://github.com/geokuk-community/geokuk/tree/main/src/main/resources/img/map/Standard),
2. `data\ikony\moje` – vaše vlastní ikony,
3. `data\ikony\ostatni` – ikony od jiných geokolegů.

Obě složky ve složce `data` založí GeoKuk sám při startu, viz
[[Nastavení a umístění souborů|Nastavení-a-umístění-souborů]]. Jinam je
přesunout nejde. Uvnitř musí mít stejnou strukturu jako program, tedy
začínat složkou `map`:

```
data\ikony\moje
└── map
    ├── Standard                  doplňky a změny vestavěné sady
    │   └── skloNormal
    │       └── 5typy
    │           └── Metro.png
    └── MojeSada                  vlastní sada, objeví se v menu Ikony
        ├── skla.txt
        ├── groups.properties
        ├── iconofsada.png
        ├── skloNormal
        │   ├── 2ctverce
        │   └── 5typy
        └── skloZvyrazneni
            └── 1zlutekruhy
```

Všechna tři místa se překrývají, jako byste přes sebe zkopírovali
složky: nejdřív vestavěnou sadu, přes ni `moje` a nakonec `ostatni`.
Soubor, který je ve stejné cestě na víc místech, se vezme z posledního,
takže `ostatni` má přednost před `moje` a obě před vestavěnou sadou. Nové
soubory se k vestavěným přidají.

Soubor nebo složku z vestavěné sady odeberete prázdným souborem se stejným
jménem a příponou `.remove` ve stejné cestě, třeba
`data\ikony\moje\map\Standard\skloNormal\7zesedeni.remove` vypne
zešednutí disablovaných a archivovaných keší.

## Sada ikon

Každá podsložka `map` je jedna sada. Jméno složky je jméno sady
v menu **Ikony**, kde se mezi sadami přepíná. Sada obsahuje:

- **`skla.txt`** (povinný) – seznam skel, viz dál. Když chybí, GeoKuk
  ohlásí, že sada „nebyla nalezena nebo je neúplná (chybí v ní soubor
  skla.txt)“, a použije sadu Standard.
- **složky skel** – každá obsahuje složky vrstev a v nich soubory ikon.
- **`groups.properties`** (nepovinný) – čitelné názvy skupin ikon pro
  okna **Výběr fenotypu** a **Ladění ikon**, třeba `gc!=Ke\u0161ky`.
  Soubor se čte jako properties Javy, česká písmena proto zapište
  kódem `\uXXXX`. Pozor: `groups.properties` ve složce `moje\map\Standard`
  nahradí vestavěný soubor celý, zkopírujte do něj i jeho původní řádky.
- **`iconofsada.png`** (nepovinný) – ikona sady v menu. Stačí, aby jméno
  začínalo `iconofsada.`, formát může být i jiný.

Nová sada ze složek na disku nic nedědí, musí obsahovat všechna skla
a vrstvy. Nejsnáz začnete kopií sady Standard z GitHubu, kterou
přejmenujete.

## Skla

Soubor `skla.txt` určuje, která skla se kreslí a v jakém pořadí, odspodu
nahoru. Každý řádek je jméno složky skla, tečka a způsob kreslení:

| Způsob | Co se na sklo kreslí |
|---|---|
| `VSE` | všechny waypointy ve výřezu |
| `MYS` | jen waypointy kešoidu, nad kterým je myš |

Sada Standard má:

```
skloNormal.VSE
skloZvyrazneni.MYS
skloNormal.MYS
```

Nejdřív se nakreslí ikony všech waypointů. Pak žluté kruhy pod kešoidem,
nad kterým je myš. Kruhy by ikony toho kešoidu zakryly, proto se jeho
ikony nakreslí ještě jednou navrch. Stejné sklo tak jde použít víckrát.

Text `skla.txt` může být v UTF-8 nebo v kódování Windows. Neznámý způsob
kreslení nebo řádek bez tečky načtení sady shodí, GeoKuk ohlásí chybu.

## Vrstvy

Složky vrstev se zpracují podle abecedy, proto je vhodné jejich jméno
začít číslicí. Standard má ve `skloNormal` vrstvy `1obrysy`,
`2ctverce`, `3obrysy`, `5typy` a `7zesedeni`, ve `skloZvyrazneni`
vrstvu `1zlutekruhy`.

Z každé vrstvy se pro waypoint vybere nejvýš jeden soubor, ten, který
waypointu nejlépe odpovídá (viz dál). Obrázky z vrstev se kreslí přes
sebe v pořadí vrstev. Tvary definované souborem `.properties` (čtverce,
kruhy) se kreslí pod obrázky, a mezi sebou obráceně: tvar z dřívější
vrstvy je nahoře.

Na jednom skle se nejdřív nakreslí celá ikona jednoho waypointu, pak
celá ikona dalšího. Ikona později kresleného waypointu tak může překrýt
sousední. Skla se naopak kreslí přes ikony všech waypointů.

**Kešoidy > Zvýraznění** kreslí barevný čtverec do vrstvy, jejíž jméno
končí na `ctverce`, ve sklech se způsobem `VSE`. Když taková vrstva
ve skle není, přidá se úplně dospod. Ve vlastní sadě proto vrstvu
čtverců pojmenujte třeba `2ctverce`.

## Název souboru ikony

Ve jméně souboru je zapsáno, pro které waypointy se použije:

```
[skupina!][symbol][_alela][_alela]…[_xN][_yN][_pN].přípona
```

| Část | Význam |
|---|---|
| `skupina!` | jen třídění v oknech **Výběr fenotypu** a **Ladění ikon**, třeba `gc!`, `wm!`, `cgp!`; malá písmena a číslice. Na výběr ikony nemá vliv. |
| `symbol` | typ waypointu: u keše typ keše (`Traditional Cache`), u dodatečného waypointu jeho typ (`Parking Area`), u waymarku kategorie (`Murals`), u obecného waypointu z GPX text v `<sym>`. Bez symbolu (jméno začíná `_`) platí soubor pro všechny typy. |
| `_alela` | waypoint musí mít všechny uvedené alely, viz tabulka níže |
| `_xN`, `_yN` | posun obrázku o N pixelů doprava a dolů (`_x-3` doleva, `_y-8` nahoru); bez nich je obrázek uprostřed na souřadnicích waypointu |
| `_pN` | priorita 0 až 9, výchozí 5 |
| přípona | malými písmeny: obrázek, nebo `properties` pro nakreslený tvar |

Znak, který nesmí být v názvu souboru, nahradí v symbolu `[lomitko]`
(`/`) nebo `[hvezdicka]` (`*`), třeba
`wm!Canoe[lomitko]Kayak Trips.gif`.

Příklady ze sady Standard:

| Soubor | Kdy se použije |
|---|---|
| `5typy\gc!Traditional Cache.gif` | tradiční keš |
| `5typy\gc!Unknown Cache_vylusteno.png` | vyluštěná mystery |
| `5typy\gcawp!Parking Area.jpg` | parkoviště |
| `5typy\_h_fnd_p6.png` | hlavní waypoint nalezeného kešoidu, s prioritou 6 přebije obrázek typu |
| `5typy\_gc_p4.png`, `5typy\_p3.png` | keš bez vlastního obrázku typu, jakýkoli waypoint bez jiného obrázku |
| `5typy\cgp!TrB_hnf.png` | trigonometrický bod, ke kterému už založil waymark někdo jiný |
| `2ctverce\_gc_dsbl_nomouse.properties` | šedý čtverec pod disablovanou keší |
| `7zesedeni\_arch.properties` | zešednutí archivovaných |

### Alely

Za podtržítky jsou alely. Pro vestavěné geny stačí krátké jméno:

| Gen | Alely (první je výchozí) |
|---|---|
| postavení | `h` hlavní waypoint, `v` vedlejší |
| druh kešoidu | `00` neznámý, `gc` keš, `wm` waymark, `mz` Munzee, `pic` fotka, `gb` český geodetický bod, `wp` obecný waypoint |
| vztah | `hnf` nehledané, `fnd` nalezené, `own` vlastní, `not` neexistující (geodetický bod bez waymarku), `cpt` captured a `dpl` deployed (Munzee) |
| stav | `actv` aktivní, `dsbl` disablovaná, `arch` archivovaná |
| velikost | `00000` neznámá, `nlist`, `micro`, `small`, `regul`, `large`, `hugex`, `virtu`, `other` |
| výlet | `nevime` nerozhodnuto, `lovime`, `ignoru` |
| cesty | `mimocesticu`, `nacestejsou` (waypoint je na cestě) |
| postavení k myši | `nomouse`, `mousean` (myš nad jiným waypointem kešoidu), `mouseon` (myš nad tímto waypointem) |
| vybranost | `noselect`, `selected` |
| vyluštěnost | `nevyluste`, `vylusteno` |
| zdroj | `pqimported`, `handedited` (ručně přidané) |

Jiné alely se zapisují celým jménem `gen-alela`:

- **terén a obtížnost:** `ter-ter10`, `ter-ter15` … `ter-ter50`
  a `dif-dif10` … `dif-dif50`, třeba `_dif-dif45` pro obtížnost 4,5.
- **vlastní geny z tagů GeoGetu:** tag kategorie `geokuk_<gen>`
  s hodnotou `<alela>` dá waypointu alelu `<gen>-<alela>`. Standard
  takto kreslí stav luštění mystery z tagu `geokuk_mysterstav`, třeba
  `gc!Unknown Cache_mysterstav-lusteni.png`.
- **turistické známky:** druh `druh-tz` (turistická známka) a `druh-tzp`
  (prodejní místo známek), vztah `vztah-byl` (byl jsem zde: známku
  nemáte, ale místo jste navštívili), třeba
  `_h_druh-tz_vztah-fnd_p7.png`. Krátká jména `tz`, `tzp` a `byl`
  nejdou.

Neznámé krátké jméno alely načtení sady shodí a GeoKuk ohlásí chybu.
Úplný seznam genů a alel ukáže **Ikony > Ladění ikon...** se
zaškrtnutým **Zobrazit vše**. Okno píše alely v pořadí
`alela:gen` (`fnd:vztah`), ve jméně souboru je pořadí opačné a
s pomlčkou (`vztah-fnd`).

### Který soubor se použije

Pro každý waypoint a každou vrstvu GeoKuk najde soubory, jejichž symbol
a všechny alely waypoint má, a vybere z nich:

1. soubor s nejvyšší prioritou (`_pN`),
2. při stejné prioritě ten konkrétnější, tedy s víc alelami, které
   zahrnují alely toho druhého.

Když nejde rozhodnout, použije jeden z nich a zapíše varování do logu.
Pak pomůže priorita. Zvýraznění z **Kešoidy > Zvýraznění** přebije
soubory s prioritou 5 a nižší.

## Obrázky

- Formáty PNG, GIF, JPG a BMP. Průhlednost mají PNG a GIF, JPG a BMP
  jsou vždy obdélník.
- Velikost není předepsaná, obrázek se kreslí tak velký, jaký je.
  Standard má ikony typů 16 × 16 pixelů, ikony waymarků a čtverce
  pod ikonou 24 × 24 a žluté kruhy pod myší 30 × 30.
- Velikost všech ikon na mapě jde změnit v **Soubor > Zobrazení
  programu...**, **Ikony keší**. Obrázky se pak zvětší nebo zmenší.
- Obrázek, který nejde přečíst, GeoKuk zapíše do přehledu problémů
  („Obrázek ikony nejde přečíst“) a místo něj nekreslí nic.

## Tvary v souboru properties

Soubor s příponou `.properties` místo obrázku popisuje, co se má
nakreslit. Každý řádek je `vlastnost=hodnota`:

| Vlastnost | Význam | Výchozí |
|---|---|---|
| `class` | co se kreslí, viz další tabulka (povinné) | |
| `width`, `height` | šířka a výška v pixelech | 32 |
| `fill` | barva výplně `R,G,B` nebo `R,G,B,A` (A je průhlednost, 0 průhledná, 255 plná), jedno číslo je odstín šedi | šedá |
| `lineWidth` | šířka obrysu, `0` bez obrysu | 1 |
| `draw` | barva obrysu | černá |
| `arcWidth`, `arcHeight` | zaoblení rohů u `RoundRectDrawer` | 10 |

| `class` | Co dělá |
|---|---|
| `cz.geokuk.api.mapicon.RoundRectDrawer` | obdélník se zaoblenými rohy |
| `cz.geokuk.api.mapicon.RectDrawer` | obdélník |
| `cz.geokuk.api.mapicon.OvalDrawer` | elipsa nebo kruh |
| `cz.geokuk.api.mapicon.GrayDrawer` | zešedí obrázek z nejbližší předchozí vrstvy s obrázkem |
| `cz.geokuk.api.mapicon.StdArchivDrawer` | zešedí obrázek z nejbližší předchozí vrstvy s obrázkem, zabarví ho do žluta a zprůhlední |

Tvary jsou vždy uprostřed, posun `_x` a `_y` se u nich neuplatní.
Nesmyslnou hodnotu GeoKuk zapíše do logu a použije výchozí, neznámá
`class` ale načtení sady shodí. Například žlutý poloprůhledný kruh pod myší ze sady Standard
(`skloZvyrazneni\1zlutekruhy\_mouseon_mousean.properties`):

```properties
class=cz.geokuk.api.mapicon.OvalDrawer
width=30
height=30
fill=255,255,0,128
lineWidth=0
```

## Vyzkoušení

- Změny v souborech se projeví po **Ikony > Přenačíst ikony**, nebo
  když přepnete sadu.
- **Ikony > Ladění ikon...** ukáže, jak se ikona skládá: vyberte
  alely a okno ukáže výslednou ikonu i obrázek každého skla zvlášť.
  Bez **Zobrazit vše** jsou v okně jen geny a alely, které sada
  používá.
- **Ikony > Výběr fenotypu...** (F6) určí, které alely se na ikonách
  projeví. Vypnutá alela se kreslí jako výchozí, třeba bez značky
  vyluštěnosti.
- Soubor, jehož jméno neodpovídá popsanému tvaru, GeoKuk vynechá
  a zapíše to do logu (`data\log`).

## Příklad: ikona pro zastávky z GPX

Máte GPX se zastávkami, každá je obyčejný waypoint s typem v `<sym>`:

```xml
<wpt lat="50.0833" lon="14.4167">
  <name>Můstek</name>
  <sym>Metro</sym>
</wpt>
```

GeoKuk takové body zobrazí jako obecné waypointy. Vlastní ikonu jim
dáte do sady Standard:

1. Nakreslete obrázek 16 × 16 pixelů s průhledným pozadím a uložte ho
   jako `data\ikony\moje\map\Standard\skloNormal\5typy\Metro.png`.
2. Zvolte **Ikony > Přenačíst ikony**.

Soubor nemá prioritu, takže s výchozí 5 přebije obecnou ikonu
`_p3.png`. Kdyby měl obrázek platit jen pro obecné waypointy a ne pro
jiné kešoidy se stejným symbolem, pojmenujte ho `Metro_wp.png`.
