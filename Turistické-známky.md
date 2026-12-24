GeoKuk umí na mapě ukázat [turistické známky](https://turisticke-znamky.cz)
a jejich prodejní místa, s vyznačením, které známky máte ve sbírce
a kde jste byli.

![Turistické známky na mapě](obrazky/znamky-mapa.png)

## Co je potřeba

1. Na webu turisticke-znamky.cz si stáhněte export své sbírky jako
   **CSV** nebo **TXT**.
2. Soubor uložte do složky s kešemi (výchozí `data\gpx` vedle programu,
   na Linuxu a macOS `data/gpx`), viz [[Načtení keší|Načtení-keší]].
   GeoKuk export pozná podle záhlaví (sloupce „Číslo“ a „Mám ve
   sbírce“), jiné soubory CSV a TXT ve složce nečte. Export uvnitř
   zipu nenačte.
3. Seznam všech známek a jejich prodejních míst si GeoKuk stáhne sám
   z turisticke-znamky.cz do složky `data\znamky`. Stahuje ho jen tehdy,
   když najde export sbírky a je v režimu **Mapy > Online**, a pak
   nejvýš jednou za den. Bez internetu použije naposledy stažený
   seznam. Když export sbírky ve složce déle než 30 dní není, stažený
   seznam smaže.

Po prvním stažení se známky načtou samy, stejně jako nové soubory
s kešemi. Přes proxy stahuje GeoKuk seznam stejně jako mapy, viz
[[HTTP proxy|HTTP-proxy]].

## Známky na mapě

Na mapě jsou všechny známky ze seznamu. Stav ve sbírce ukazuje ikona
a detail:

| Stav | Význam | Vztah ve filtru |
|---|---|---|
| **Mám** (**Mám 2 podoby**) | známku máte ve sbírce | **Nalezené** |
| **Byl jsem zde** | známku nemáte, ale místo jste navštívili | **Byl jsem zde** |
| **Nemám** | známku nemáte | **Nehledané** |

Výchozí filtr skrývá nalezené, takže známky, které máte, uvidíte až po
zaškrtnutí **Nalezené** ve filtru nebo na liště, viz
[[Filtry a zobrazení keší|Filtry-a-zobrazení-keší]]. Druh kešoidu je
**Turistická známka**, na oddálené mapě jsou známky šedé tečky.

## Prodejní místa

Prodejní místa jsou na mapě jako samostatné body (druh **Prodejní místo
známek**). Na začátku jsou zhasnutá; zapnete je ikonou prodejního
místa na liště nástrojů nebo ve **Výběru filtru** (F2). Místo, kde
prodávají jen známky, které už máte, má vztah **Nalezené**.

Detail prodejního místa ukazuje odkaz na jeho web a souhrn, třeba
„Prodává 3 známky (nemám 2)“. Které známky to jsou, je v oddílu
**Souvisí**.

## Souvislosti mezi známkami a místy

- **Detail** známky má oddíl **Souvisí** s nadpisem **Prodává se v**,
  detail prodejního místa oddíl **Prodává**. U každého řádku je ikona,
  kód a název, u známky i stav ve sbírce; kešoid skrytý filtrem je šedý
  s poznámkou „(skryté filtrem)“. Kliknutím na řádek se mapa přesune na
  související místo nebo známku. Detail známky navíc vypisuje
  **Prodejní místa mimo mapu:** – místa, která na mapě nejsou (třeba
  nemají souřadnice), nejvýš tři, s odkazem na web. Upozornění z webu,
  třeba že je prodej pozastaven, je v detailu nad tímto seznamem.
- **Nabídka pravého tlačítka** nad známkou nebo prodejním místem má
  podmenu **Přejít na** se souvisejícími místy nebo známkami; výběr
  přesune mapu na ně. Dlouhý seznam je zkrácený, celý je v detailu.
- **Při najetí myší** na známku se zakroužkují místa, kde se prodává,
  a na prodejním místě známky, které prodává. Místo nebo známka skrytá
  filtrem má prázdný čárkovaný kroužek.

![Detail známky s oddílem Souvisí](obrazky/detail-znamky.png)

Detail známky dál ukazuje zemi, popis (celý v bublině) a odkazy
**Web**, **Wikipedie** a **Facebook**. Tlačítko pro otevření listingu
otevře stránku známky na turisticke-znamky.cz.
