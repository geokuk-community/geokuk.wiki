## Kde GeoKuk co má

Všechno, co si GeoKuk ukládá, je ve složce `data`:

- ve Windows (zip) vedle složky `program`, tedy třeba `C:\GeoKuk\data`,
- na macOS vedle `GeoKuk.app`, u aplikace ve složce Aplikace
  v `~/GeoKuk/data`,
- na Linuxu vedle `geokuk.jar`.

```
data
├── nastaveni.xml                 nastavení
├── mapy                          vlastní mapy, co mapa to soubor .mapa
├── mapy-priklady                 ukázky vlastních map
├── cache                         dlaždice map, lze smazat
├── offline-mapy                  mapy .map pro podklad Offline mapa
├── gpx                           výchozí složka pro keše z GPX
├── cesty                         uložené cesty (GPX)
├── ikony                         vlastní ikony (moje) a od jiných (ostatni)
├── vylety                        lovim.ggt, tedne.ggt a pojmenované výlety
├── znamky                        stažený seznam turistických známek
├── render                        výstupy rendrování
└── log                           log a chybová hlášení
```

Složka `znamky` vznikne, až když turistické známky používáte, viz
[[Turistické známky|Turistické-známky]]. Jak do složky `ikony`
připravit vlastní ikony, popisuje
[[Tvorba vlastních ikon|Tvorba-vlastních-ikon]].

Celou složku s programem můžete přesunout nebo zkopírovat i s daty,
třeba na jiný počítač nebo na flash disk. Zálohu uděláte zkopírováním
složky `data` (při vypnutém programu).

## Soubor > Umístění souborů

Okno **Umístění souborů** má čtyři záložky:

| Záložka | Co v ní je |
|---|---|
| **Zdroje keší** | po rámečku pro každý zdroj s jeho zkratkou: **GPX (Ctrl+1)** se složkou s GPX, **GeoGet (Ctrl+2)**, **GSAK (Ctrl+3)** a **OpenSAK (Ctrl+4)** s datovou složkou a volbou **Nové databáze načíst až po vybrání**, u GSAKu i pole **Čas nálezu**; viz [[Načtení keší|Načtení-keší]] |
| **Mapy** | složka s offline mapami (soubory `.map` a stažená témata), viz [[Offline mapy|Offline-mapy]] |
| **Rendr** | výstupní složky pro obrázky, KMZ a OziExplorer, viz [[Tisk a rendrování map|Tisk-a-rendrování-map]] |
| **Program** | jen pro čtení: složka s programem, data, cesty, ikony, výlety, cache a log |

![Umístění souborů, záložka Program](obrazky/nastaveni-program.png)

Pod každým polem je modře vidět, jakou složku program skutečně použije.
U složek GeoGetu, GSAKu a OpenSAKu zapíná načítání volba **Aktivní**. Cestu
můžete zadat celou (`D:\Kese`), nebo relativně, třeba `data\gpx`:
relativní cesta se počítá od složky GeoKuk (ve Windows ta, ve které
jsou složky `program` a `data`; na Linuxu složka s `geokuk.jar`). Cesta
uvnitř složky GeoKuk se v poli ukazuje jako
`${GeoKuk}/data/gpx` a při přesunu nebo přejmenování složky GeoKuk se
posune s ní; pod polem je pak „Relativně ke složce GeoKuk:“ a výsledná
cesta. Cesta mimo složku GeoKuk zůstává pevná. Změny platí po kliknutí
na **Uložit**; když složka
neexistuje, GeoKuk ji založí. Složky GeoGetu, GSAKu a OpenSAKu musí
existovat: se zaškrtnutým **Aktivní** Uložit ohlásí, že složka neexistuje
nebo není dostupná, a nic neuloží.

Při prvním spuštění GeoKuk datové složky GeoGetu, GSAKu a OpenSAKu
hledá sám, viz
[[Načtení keší|Načtení-keší#datové-složky-nalezené-při-prvním-spuštění]].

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
| domácí souřadnice | **Soubor > Jsem doma…** |
| paměť programu (Windows, macOS) | **Soubor > Paměť programu...** |
| velikost ikon keší, písma a symbolů offline mapy, zvětšení okna | **Soubor > Zobrazení programu...**, viz [[Časté potíže|Časté-potíže#program-je-pomalý-nebo-mapa-a-menu-sekají-windows]] |
| vzhled okna | menu **Skin** |

## Složka bez práva zápisu

Když je program ve složce, kam nesmí zapisovat (třeba `Program
Files`), GeoKuk to při startu ohlásí. Mapy a keše z GeoGetu a GSAKu
zobrazí, ale nastavení a stažené mapy neuloží; log je pak ve složce
`.geokuk\log` v domovské složce uživatele (`%USERPROFILE%\.geokuk\log`). Přesuňte celou složku s programem
na místo, kam smíte zapisovat, třeba do `C:\GeoKuk`.
