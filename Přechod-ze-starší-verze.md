Verze 6.2.0 je přenosná: všechno si ukládá do složky `data` vedle
programu. Starší verze měly data ve složce `geokuk` v domovské složce
uživatele (ve Windows `%USERPROFILE%\geokuk`, na Linuxu a macOS
`~/geokuk`) a nastavení v registru Windows (na Linuxu a macOS
v nastavení Javy).

## Co se převezme samo

Nastavení (vzhled, okno, mapa, filtry, nick …) se při prvním spuštění
nové verze převezme samo, **kromě umístění složek**:

- keše se čtou ze složky `data\gpx`,
- výstupy rendrování jdou do `data\render`,
- načítání z GeoGetu a GSAKu je vypnuté a jejich složky mají výchozí
  hodnoty (`C:\geoget\data`, `%APPDATA%\gsak\data`). V **Soubor >
  Umístění souborů...** zkontrolujte cestu, zaškrtněte **Aktivní**
  a klikněte na **Uložit**, viz [[Načtení keší|Načtení-keší]].

Proto po přechodu může být mapa zatím bez keší.

## Co je potřeba zkopírovat

Data ze staré složky `geokuk` nová verze nečte a nechá je beze změny.
Co chcete dál používat, zkopírujte do složky `data` vedle programu.
Tabulka uvádí výchozí složky starší verze; kdo měl některou složku
nastavenou jinde, kopíruje odtamtud.

| Co | Odkud (stará složka `geokuk`) | Kam (složka `data`) |
|---|---|---|
| keše z GPX | přímo ze složky `geokuk` (výchozí složka starší verze) | `data\gpx`, nebo jejich složku nastavte v **Soubor > Umístění souborů...** |
| výlety | `lovim.ggt` a `tedne.ggt` | `data\vylety` |
| cesty | `cesty` | `data\cesty` |
| vlastní ikony | `imagesMy` | `data\ikony\moje` |
| ikony od jiných | `images3rdParty` | `data\ikony\ostatni` |
| dlaždice map | `prchave\kachle` | `data\cache` |

Na Linuxu a macOS jsou oddělovače `/` místo `\`. Keše GeoKuk načte sám
do 10 sekund, výlety a ikony po novém spuštění. Cesty otevřete
v **Cesty > Otevřít cesty (gpx)**.

## Aktualizace z verze 6.0.0 ve Windows

Verze 6.0.0 se na novou verzi aktualizuje sama, ale jen samotný
program ve stávající složce, bez přibalené Javy. Další aktualizace pak
už sama nenainstaluje. Pro automatické aktualizace a přibalenou Javu
stáhněte `GeoKuk-windows.zip`, rozbalte ho podle
[[Instalace a první spuštění|Instalace-a-první-spuštění]] a data
přeneste podle tabulky výše.
