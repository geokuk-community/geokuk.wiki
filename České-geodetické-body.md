[Czech Geodetic Points](https://geocaching.cz/wiki/Czech_Geodetic_Points)
(České geodetické body) je kategorie waymarků: hledají se v ní
trigonometrické, tíhové a jiné geodetické body. GeoKuk zobrazí
geodetické body na mapě a spáruje je s waymarky této kategorie, takže
je vidět, které body už waymark mají a které na založení teprve čekají.

## Data geodetických bodů

Seznamy bodů z databáze ČÚZK (DATAZ) jako GPX připravuje web
Archaikum.cz na stránce
[Waymarking: Czech Geodetic Points (soubory ke stažení)](https://archaikum.cz/gc/wm_czech_geodetic_points_soubory.php).
Pro GeoKuk se hodí zip pro GSAK (`DATAZ_<rok>_<měsíc>.zip`). Druhy bodů
jsou v něm odlišené typem keše:

| Soubor | Body |
|---|---|
| `DATAZ.gpx` | trigonometrické a zhušťovací body i s přidruženými body, stanice CZEPOS |
| `DATAZ_BTP.gpx` | body základního tíhového pole |
| `DATAZ_ZGS.gpx` | body základní geodynamické sítě |
| `DATAZ_nivelace_ZNB.gpx` | základní nivelační body |
| `DATAZ_nivelace.gpx` | všechny nivelační body |

Body jsou pseudo-keše s autorem `DATAZ`. GeoKuk je pozná podle autora
nebo podle předpony v kódu (`TrB_`, `ZhB_`, `BTP_`, `ZGS_`)
a zobrazí je jako geodetické body, ne jako keše.

## Postup

1. Stáhněte zip a rozbalte z něj soubory, které chcete. Bodů je přes
   sto tisíc jen v `DATAZ.gpx`, `DATAZ_nivelace.gpx` je dalších přes
   sto tisíc, proto nenahrávejte zbytečně všechno.
2. Soubory uložte do složky s keškami, třeba do podsložky
   `data\gpx\cgp`, viz [[Načtení keší|Načtení-keší]]. GeoKuk čte
   i zip, ale pak načte všechny GPX v něm.
3. Načtěte i waymarky kategorie **Czech Geodetic Points**, ať už jako
   GPX ve stejné složce, nebo z databáze GeoGetu.
4. V **Soubor > Nastavit nick...** zadejte svůj nick, ať GeoKuk pozná
   vaše waymarky.

Pro velký počet bodů může být potřeba víc paměti, viz
[[Časté potíže|Časté-potíže]].

## Jak se body zobrazí

Druh bodu určuje ikona a symbol v bublině:

| Symbol | Bod | Typ pseudo-keše |
|---|---|---|
| `TrB` | trigonometrický bod (`TrB (ETRS)` s přesnými souřadnicemi ETRS-89) | Traditional |
| `TrB-p` | přidružený bod trigonometrického bodu | Letterbox Hybrid |
| `ZhB` | zhušťovací bod | Multi-cache |
| `ZhB-p` | přidružený bod zhušťovacího bodu | Unknown |
| `BTP` | bod tíhového pole | Earthcache |
| `ZGS` | bod základní geodynamické sítě | Wherigo |
| `ZNB` | základní nivelační bod | Mega-Event |
| `ZVBP` | bod základního výškového pole | Event |
| `PVBP` | bod podrobného výškového pole | Cache In Trash Out |

Přidružené body se připojí jako vedlejší waypointy k hlavnímu bodu se
stejným číslem před tečkou (`0115-10.2` k `0115-10`). Když hlavní bod
načtený není, zobrazí se samostatně. Stanice CZEPOS GeoKuk mezi geodetické body nezařadí a zobrazí je jako
obecné waypointy.

Waymark kategorie Czech Geodetic Points, v jehož názvu je číslo bodu
(třeba `2106-17`), GeoKuk připojí k bodu se stejným číslem: bod převezme
název, autora, datum a odkaz waymarku a waymark se zvlášť nezobrazí.
Waymark, ke kterému se bod nenajde, zůstane obyčejným waymarkem.
Páruje se waymark nalezený i nenalezený, načtený z GPX nebo z databáze
GeoGetu či OpenSAKu.

Vztah bodu:

| Vztah ve filtru | Význam |
|---|---|
| **Neexistující** | bod nemá waymark, dá se založit |
| **Nehledané** | waymark založil někdo jiný |
| **Moje vlastní** | waymark jste založili vy (podle nicku) |

Podle vztahu a druhu (**Český geodetický bod**) jde body filtrovat, viz
[[Filtry a zobrazení keší|Filtry-a-zobrazení-keší]]. Detail bodu
ukazuje souřadnice S-JTSK, pokud jsou v datech
([[Detail keše|Detail-keše]]). Dvojklik na bod otevře místopis bodu
na serveru ČÚZK, po spárování s waymarkem stránku waymarku.

Soubor `dataz_wm_cgp_*.zip` se seznamem bodů s waymarkem (pro tagy GSAKu
a GeoGetu) GeoKuk nepotřebuje, waymarky páruje sám.
