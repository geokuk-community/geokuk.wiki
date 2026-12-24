GeoKuk 6 je přenosný: všechno si ukládá do složky `data` vedle
programu. Verze 5 a starší měly data ve složce `geokuk` v domovské
složce uživatele (ve Windows `%USERPROFILE%\geokuk`, na Linuxu a macOS
`~/geokuk`) a nastavení v registru Windows (na Linuxu a macOS
v nastavení Javy).

## Co se převezme samo

Nastavení (vzhled, okno, mapa, filtry, nick …) se při prvním spuštění
nové verze převezme samo. Z umístění složek a souborů se převezme jen:

- **datová složka GeoGetu a GSAKu** i se zaškrtnutím **Aktivní**. Složka,
  která neexistuje nebo je prázdná, se nepřevezme a GeoKuk datovou
  složku hledá sám jako při nové instalaci, viz
  [[Načtení keší|Načtení-keší#datové-složky-nalezené-při-prvním-spuštění]],
- **výlety** `lovim.ggt` a `tedne.ggt`: zkopírují se do `data\vylety`.
  Soubor, který tam už je, se nepřepíše. Výlety na síťové cestě
  (`\\server\…`) je potřeba zkopírovat ručně. Původní soubory zůstanou,
  může je dál používat starší verze nebo GeoGet.

Ostatní složky se nepřebírají:

- keše se čtou ze složky `data\gpx`,
- výstupy rendrování jdou do `data\render`.

Proto po přechodu může být mapa zatím bez keší.

Vybraná mapa OpenStreetMap, ortofoto ČÚZK nebo topografická mapa ČÚZK
z verze 5.2 zůstane vybraná. Mapa, kterou nová verze nemá, se nahradí
výchozí mapou.

Když se nastavení starší verze nepodaří převzít, GeoKuk ohlásí
„Nastavení starší verze se nepodařilo převzít, program začíná
s výchozím nastavením. Podrobnosti jsou v logu.“ a začne s výchozím
nastavením.

## Co je potřeba zkopírovat

Ostatní data ze staré složky `geokuk` nová verze nečte a nechá je beze
změny. Co chcete dál používat, zkopírujte do složky `data` vedle
programu. Tabulka uvádí výchozí složky starší verze; kdo měl některou
složku nastavenou jinde, kopíruje odtamtud.

| Co | Odkud (stará složka `geokuk`) | Kam (složka `data`) |
|---|---|---|
| keše z GPX | přímo ze složky `geokuk` (výchozí složka starší verze) | `data\gpx`, nebo jejich složku nastavte v **Soubor > Umístění souborů...** |
| cesty | `cesty` | `data\cesty` |
| vlastní ikony | `imagesMy` | `data\ikony\moje` |
| ikony od jiných | `images3rdParty` | `data\ikony\ostatni` |
| dlaždice map (jen z verze 5.1 a starší) | `prchave\kachle` | `data\cache` |

Z verze 5.2.0 dlaždice nekopírujte: pod stejným názvem mapy jsou v ní
jiné dlaždice a v mapě by se smíchaly. Dlaždice se znovu stáhnou podle
potřeby.

Na Linuxu a macOS jsou oddělovače `/` místo `\`. Keše GeoKuk načte sám
do 10 sekund, ikony po novém spuštění. Cesty otevřete
v **Cesty > Otevřít cesty (gpx)**.

Soubory `.geokuk` (export starých verzí GeoKuku) nová verze nenačítá.
Keše z nich načtěte znovu z GPX nebo z databáze GeoGetu.

## Přechod z verze 6.4 na 6.5

- **Java 21:** GeoKuk 6.5 potřebuje Javu 21 nebo novější. Zip pro
  Windows a dmg pro macOS ji mají přibalenou. Kdo spouští `geokuk.jar`
  se starší vlastní Javou (Linux, macOS), musí nejdřív nainstalovat
  Javu 21; aktualizace z programu se do té doby nenainstaluje a GeoKuk
  to ohlásí.
- **macOS:** místo `geokuk.jar` s vlastní Javou můžete přejít na
  `GeoKuk-macos.dmg` s přibalenou Javou, viz
  [[Instalace a první spuštění|Instalace-a-první-spuštění#macos]].
  Data přeneste zkopírováním složky `data` na nové místo (při
  ukončeném programu).
- **Soubory `.geokuk`** se už nenačítají, viz výše.
- **První načtení keší:** po aktualizaci dostanou zdroje keší při
  prvním načtení čas podle souboru. Keš, která je ve více zdrojích, se
  proto může jednou ukázat z jiného zdroje než dřív.
- **Offline mapy** se po aktualizaci v cache jednou vykreslí znovu.
- **Uživatelská mapa se zkratkou F5** (nebo jinou zkratkou programu) se
  nenačte, F5 teď skrývá a ukazuje kešoidy. GeoKuk při startu napíše, kdo
  zkratku používá; zkratku v souboru mapy změňte nebo smažte, viz
  [[Uživatelské mapy|Uživatelské-mapy]].
- **Filtry Hodnocení a BestOf** na liště nástrojů nejsou. Práh uložený
  starší verzí se už neuplatní, viz
  [[Filtry a zobrazení keší|Filtry-a-zobrazení-keší]].

## Aktualizace z verze 6.0.0 ve Windows

Verze 6.0.0 se na novou verzi aktualizuje sama, ale jen samotný
program ve stávající složce, bez přibalené Javy. Další aktualizace pak
už sama nenainstaluje. Pro automatické aktualizace a přibalenou Javu
stáhněte `GeoKuk-windows.zip`, rozbalte ho podle
[[Instalace a první spuštění|Instalace-a-první-spuštění]] a data
přeneste podle tabulky výše.
