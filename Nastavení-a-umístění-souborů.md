## Kde GeoKuk co má

Všechno, co si GeoKuk ukládá, je ve složce `data`:

- ve Windows (zip) vedle složky `program`, tedy třeba `C:\GeoKuk\data`,
- na Linuxu a macOS vedle `geokuk.jar`.

```
data
├── nastaveni.xml                 nastavení
├── mapy                          vlastní mapy, co mapa to soubor .mapa
├── mapy-priklady                 ukázky vlastních map (zip pro Windows)
├── cache                         dlaždice map, lze smazat
├── offline-mapy                  mapy .map pro podklad Offline mapa
├── gpx                           výchozí složka pro keše z GPX
├── cesty                         uložené cesty (GPX)
├── ikony                         vlastní ikony (moje) a od jiných (ostatni)
├── vylety                        lovim.ggt a tedne.ggt
├── render                        výstupy rendrování
└── log                           log a chybová hlášení
```

Jak do složky `ikony` připravit vlastní ikony, popisuje
[[Tvorba vlastních ikon|Tvorba-vlastních-ikon]].

Celou složku s programem můžete přesunout nebo zkopírovat i s daty,
třeba na jiný počítač nebo na flash disk. Zálohu uděláte zkopírováním
složky `data` (při vypnutém programu).

## Soubor > Umístění souborů

Okno **Umístění souborů** má šest záložek:

| Záložka | Co v ní je |
|---|---|
| **Keše** | složka s GPX a datová složka GeoGetu, viz [[Načtení keší|Načtení-keší]] |
| **GSAK** | datová složka GSAKu a jeho políčka, viz [[Načtení keší|Načtení-keší]] |
| **OpenSAK** | datová složka OpenSAKu, viz [[Načtení keší|Načtení-keší]] |
| **Mapy** | složka s offline mapami (soubory `.map` a stažená témata), viz [[Offline mapa|Mapové-podklady-a-cache#offline-mapa]] |
| **Rendr** | výstupní složky pro obrázky, KMZ a OziExplorer, viz [[Tisk a rendrování map|Tisk-a-rendrování-map]] |
| **Program** | jen pro čtení: složka s programem, data, cesty, ikony, výlety, cache a log |

![Umístění souborů, záložka Program](obrazky/nastaveni-program.png)

Pod každým polem je modře vidět, jakou složku program skutečně použije.
U složek GeoGetu, GSAKu a OpenSAKu zapíná načítání volba **Aktivní**. Cestu
můžete zadat celou (`D:\Kese`), nebo relativně, třeba `data\gpx`:
relativní cesta se počítá od složky GeoKuk (ve Windows ta, ve které
jsou složky `program` a `data`; na Linuxu a macOS složka
s `geokuk.jar`). Cesta uvnitř složky GeoKuk se v poli ukazuje jako
`${GeoKuk}/data/gpx` a při přesunu nebo přejmenování složky GeoKuk se
posune s ní; pod polem je pak „Relativně ke složce GeoKuk:“ a výsledná
cesta. Cesta mimo složku GeoKuk zůstává pevná. Změny platí po kliknutí
na **Uložit**; když složka
neexistuje, GeoKuk ji založí. Složky GeoGetu, GSAKu a OpenSAKu musí
existovat: se zaškrtnutým **Aktivní** Uložit ohlásí, že složka neexistuje
nebo není dostupná, a nic neuloží.

Složky pro cesty, ikony, výlety, cache a log nastavit nejde, jsou vždy
ve složce `data`.

## Další nastavení

Ostatní volby se ukládají samy, jakmile je změníte v menu: mapa,
filtr, popisky, kruhy, mřížky, sada ikon, online režim, dálkové
ovládání, testovací verze. Do souboru `nastaveni.xml` se zapíšou do
dvou sekund.

| Co | Kde |
|---|---|
| nick na geocaching.com | **Soubor > Nastavit nick...** |
| domácí souřadnice | **Soubor > Jsem doma...** |
| paměť programu (Windows) | **Soubor > Paměť programu...** |
| vzhled okna | menu **Skin** |

## Složka bez práva zápisu

Když je program ve složce, kam nesmí zapisovat (třeba `Program
Files`), GeoKuk to při startu ohlásí. Mapy a keše z GeoGetu a GSAKu
zobrazí, ale nastavení a stažené mapy neuloží; log je pak v dočasné
složce systému (`%TEMP%\GeoKuk\log`). Přesuňte celou složku s programem
na místo, kam smíte zapisovat, třeba do `C:\GeoKuk`.
