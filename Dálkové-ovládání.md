Dálkové ovládání dovolí jiným programům na stejném počítači ovládat
GeoKuk: posunout mapu, přepnout mapu, otevřít kešoid, přenést okno
do popředí, znovu načíst keše a zjistit stav. Je určené pro autory doplňků a skriptů; běžný uživatel
ho nepotřebuje.

## Zapnutí

Zaškrtněte **Soubor > Dálkové ovládání**. Volba se pamatuje, při
dalším spuštění se ovládání zapne samo. GeoKuk pak přijímá požadavky
HTTP na adrese `http://127.0.0.1:48321/` jen z tohoto počítače.

Port jde zvolit parametrem při spuštění, třeba
`java -jar geokuk.jar --ovladani=50000` (parametr `--ovladani` bez
čísla použije port 48321). Ovládání zapnuté parametrem platí jen pro
dané spuštění: položka v menu je zaškrtnutá, ale do nastavení se volba
neuloží.

Když je port obsazený jiným programem, GeoKuk to ohlásí: „Dálkové
ovládání nejde spustit. Port 48321 už používá jiný program. …“

## Příkazy

```
GET  http://127.0.0.1:48321/stav
POST http://127.0.0.1:48321/pozice?lat=50.08&lon=14.42&meritko=15
POST http://127.0.0.1:48321/kes?kod=GC12345
POST http://127.0.0.1:48321/popredi
POST http://127.0.0.1:48321/podklad?jmeno=TURIST_M
POST http://127.0.0.1:48321/prenacti
```

| Příkaz | Co dělá |
|---|---|
| `GET /stav` | vrátí verzi, střed mapy (`lat`, `lon`), měřítko, mapu a počet waypointů |
| `POST /pozice` | přesune mapu na `lat`, `lon` (desetinné stupně), volitelně `meritko` |
| `POST /kes` | vystředí mapu na načtený kešoid a otevře jeho detail, i když ho skrývá filtr; `kod` může být kód (`GC12345`, `WM1A2B`, `OC1A2B` …), odkaz (`https://coord.info/GC12345`) nebo text s kódem. Okno GeoKuku se přitom přenese do popředí, `&focus=ne` to vypne |
| `POST /popredi` | přenese okno GeoKuku do popředí a vyžádá mu focus; Windows programu na pozadí focus dát nemusí, okno pak jen bliká na hlavním panelu |
| `POST /podklad` | přepne mapu, `jmeno` je vnitřní název, např. `BASE_M` (Základní), `TURIST_M` (Turistická), `OPHOTO_M` (Letecká), `WTURIST_WINTER_M` (Turistická zimní), `OPEN_STREET` (OpenStreetMap); uživatelská mapa `user-<označení>` |
| `POST /prenacti` | znovu načte keše ze všech zdrojů |

Odpověď je v JSON. Při chybě má HTTP kód 4xx (při vnitřní chybě
programu 500) a text chyby v poli
`chyba`, třeba `keš GC12345 není načtená`.

Příklad v příkazovém řádku (curl je ve Windows 10 a novějších;
v PowerShellu pište `curl.exe`):

```
curl -X POST "http://127.0.0.1:48321/kes?kod=GC12345"
curl -X POST "http://127.0.0.1:48321/kes?kod=https://coord.info/GC12345&focus=ne"
```

## Bezpečnost

GeoKuk naslouchá jen na adrese `127.0.0.1`, z jiných počítačů se
k němu nikdo nepřipojí. Požadavky z webových stránek (s hlavičkou
`Origin` nebo s jinou hlavičkou `Host` než `127.0.0.1` a `localhost`)
program odmítá, takže ho nemůže ovládat žádná stránka otevřená
v prohlížeči.

Dálkové ovládání nemá žádné heslo ani jiné ověření: příkazy může poslat
každý program spuštěný na tomto počítači. Zapínejte ho jen tehdy, když
ho opravdu používáte.
