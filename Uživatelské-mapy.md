Kromě vestavěných map můžete do GeoKuku přidat vlastní mapové
podklady z libovolného serveru s dlaždicemi, jejichž adresa obsahuje
měřítko a číslo dlaždice (`{z}`, `{x}`, `{y}` v libovolném pořadí,
třeba `…/{z}/{x}/{y}.png` jako OpenStreetMap nebo `…/{z}-{x}-{y}`). Objeví se v menu **Mapy** ve skupině
„Uživatelské mapy“.

Hodí se to třeba pro mapu, ke které máte vlastní klíč, nebo když
poskytovatel vestavěné mapy změní adresu a nová verze GeoKuku ještě
nevyšla.

## Postup

1. Mapy patří do složky `mapy` ve složce `data` (ve Windows vedle
   složky `program`, na Linuxu a macOS vedle `geokuk.jar`). GeoKuk ji
   založí při startu.
2. Každou mapu uložte do samostatného textového souboru s příponou
   `.mapa` v kódování UTF-8, třeba `data\mapy\cyklo.mapa`. Ve Windows
   zapněte zobrazení přípon, ať soubor není `cyklo.mapa.txt`. Takový
   soubor GeoKuk nenačte a při startu ohlásí „cyklo.mapa.txt: soubor má
   příponu .txt, přejmenujte ho na cyklo.mapa“.
   - Ve Windows jsou ukázky ve složce `data\mapy-priklady`: zkopírujte
     soubor mapy, kterou chcete, do `data\mapy`.
   - Jinak si ukázky stáhněte z
     [priklady/mapy](https://github.com/geokuk-community/geokuk/tree/main/priklady/mapy).
   Ukázky obsahují i vestavěné mapy zapsané jako uživatelské, s názvem
   „(vlastní)“. Na začátku každé ukázky je popis vlastností.
3. Restartujte GeoKuk. Mapy se čtou jen při startu.

Když je v některém souboru chyba, GeoKuk při startu ukáže okno
„GeoKuk: Chyba“ s textem „Chyby v uživatelských mapách ve složce …:“,
pod ním chyby po souborech a řádek „Nezobrazí se:“ se soubory, ze kterých
se mapa nenačetla. Mapa s neznámou vlastností se zobrazí, jen se chyba
ohlásí. Ostatní mapy fungují dál.

## Příklad

Soubor `data/mapy/cyklo.mapa`:

```properties
nazev=Cyklomapa Thunderforest
url=https://tile.thunderforest.com/cycle/{z}/{x}/{y}.png?apikey=VAS_KLIC
max=22
atribuce=Maps © Thunderforest, Data © OpenStreetMap contributors
```

Název souboru bez přípony je označení mapy (tady `cyklo`): písmena bez
diakritiky, číslice a pomlčky, na začátku ne pomlčka; velikost písmen
se nerozlišuje. Dvě uživatelské mapy se stejným názvem v menu nebo stejnou
klávesovou zkratkou se nezobrazí ani jedna a GeoKuk to ohlásí při
startu.

## Vlastnosti

| Vlastnost | Význam |
|---|---|
| `nazev` | název v menu (povinné) |
| `url` | adresa dlaždice, `{z}` měřítko, `{x}` a `{y}` číslo dlaždice; musí začínat `http://` nebo `https://` (povinné) |
| `popis` | bublinová nápověda v menu |
| `min` | nejmenší měřítko, výchozí 0 |
| `max` | největší měřítko, nejvýš 22, výchozí 18 |
| `maxauto` | největší měřítko při automatickém přibližování, výchozí stejné jako `max` |
| `klavesa` | podtržené písmeno v menu |
| `zkratka` | klávesová zkratka (např. `u`, `U` pro Shift+U, `F5`, `ctrl U`); nesmí kolidovat s vestavěnými mapami ani zkratkami programu |
| `atribuce` | text vpravo dole v mapě (autor mapy) |
| `hromadne` | `ano`, pokud mapu jde stahovat hromadně do cache (**Mapy > Postahovat dlaždice...**), výchozí `ne`; u map ze serverů OpenStreetMap (`tile.openstreetmap.org`), Mapy.cz a Mapy.com (`mapy.cz`, `mapy.com`) a Waymarked Trails (`tile.waymarkedtrails.org`), včetně jejich subdomén, hromadné stahování nejde ani s `ano` |
| `hlavicka.<jméno>` | hlavička požadavku (např. `Referer`); `{verze}` se nahradí verzí GeoKuku |

Adresa smí obsahovat jen `{z}`, `{x}` a `{y}`. Když poskytovatel uvádí
střídání serverů (`{s}`), napište místo něj jeden server, třeba `a`.

Vlastnosti se píšou bez označení mapy (`nazev=…`, ne `cyklo.nazev=…`).

## Přechod ze starší verze

Soubor `data/uzivatelske-mapy.properties` ze starší verze GeoKuk
nenačítá. Dokud v něm nějaká mapa je, při startu připomene, ať mapy
přesunete do složky `data/mapy`:

- každou mapu do vlastního souboru pojmenovaného podle dosavadního
  označení, třeba řádky `cyklo.…` do `cyklo.mapa`; tak zůstanou uložené
  dlaždice v cache i vybraná mapa,
- vlastnosti pište bez označení: `url=…` místo `cyklo.url=…`,
- potom starý soubor smažte.

Dodržujte podmínky poskytovatele mapy: uveďte atribuci a `hromadne=ano`
nastavte jen u mapy, jejíž podmínky hromadné stahování dovolují.
