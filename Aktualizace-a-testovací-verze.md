## Jak GeoKuk hledá novou verzi

Při každém spuštění se GeoKuk podívá na
[Releases](https://github.com/geokuk-community/geokuk/releases), jestli
nevyšla nová verze. Ručně to zjistíte v **Nápověda > Zkontrolovat
aktualizace...**. Obojí funguje jen v režimu online (**Mapy > Online**);
v režimu offline je položka neaktivní.

Když je nová verze, ukáže okno **Nová verze programu**:

![Nová verze programu](obrazky/aktualizace-nova-verze.png)

- **Zobrazit web** – otevře stránku projektu,
- **Stáhnout novou verzi** – stáhne a nainstaluje ji (viz níže),
- **Připomenout za týden** – nabídku této verze odloží o 7 dní. Stejně
  funguje zavření okna. Novější verzi GeoKuk nabídne hned. Ruční
  kontrola odklad nerespektuje.

## Windows (zip s přibalenou Javou)

Po **Stáhnout novou verzi** se nová verze stáhne a GeoKuk se zeptá:
„Verze … je stažená a nainstaluje se při příštím spuštění. Restartovat
GeoKuk teď?“

- **Restartovat** – GeoKuk se uloží a ukončí jako při **Soubor >
  Konec** a hned se spustí v nové verzi,
- **Později** – nová verze se nainstaluje při příštím spuštění.

Javu aktualizuje jen nový zip. Když je k dispozici zip s novější
Javou, GeoKuk na to jednou upozorní (okno **Nová Java**). Program
funguje dál; pro novou Javu stáhněte nový `GeoKuk-windows.zip`,
**ukončete GeoKuk** (Soubor > Konec) a zip rozbalte tam, kam ten první
(třeba do `C:\`), přes stávající složku `GeoKuk`; přepsání souborů
potvrďte. Data a nastavení zůstanou. Když nová verze potřebuje novější Javu, než je přibalená, GeoKuk ji
nenainstaluje, oznámí to a napíše, odkud nový zip stáhnout.

## Linux a macOS

Po **Stáhnout novou verzi** GeoKuk nahradí `geokuk.jar` (předchozí
zůstane jako `geokuk.jar.bak`) a ohlásí „Verze … je stažená.
Nainstaluje se, až GeoKuk ukončíte a spustíte znovu.“ Soubor programu
se musí jmenovat přesně `geokuk.jar`.

Kde se nová verze nainstalovat nedá, otevře **Stáhnout novou verzi**
stránku verze v prohlížeči a stáhnete ji ručně.

Každý stažený soubor se ověřuje kontrolním součtem, poškozené stažení
se nenainstaluje.

## Testovací verze (beta)

Před vydáním vycházejí testovací verze (třeba `6.2.0-beta.12`).
Zapnete je v **Nápověda > Nabízet testovací verze (beta)**; GeoKuk
hned zkontroluje aktualizace a dál nabízí i testovací verze (jen
v režimu online). Dokud je volba zapnutá (nebo běží
testovací verze), je vpravo v řádku menu oranžově číslo verze;
kliknutím na něj otevřete **Informace pro hlášení chyby**.

Návrat ke stabilní verzi: volbu vypněte. GeoKuk hned zkontroluje
aktualizace a když běží testovací verze, nabídne v okně **Přechod na
stabilní verzi** tlačítko
**Přejít na stabilní verzi** (nebo **Zůstat u testovací verze**).

Testovací verze mohou obsahovat chyby. Když na nějakou narazíte,
nahlaste ji, viz [[Hlášení problémů|Hlášení-problémů]].
