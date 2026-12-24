## Jak GeoKuk hledá novou verzi

Chvíli po spuštění (asi za 45 sekund) se GeoKuk podívá na
[Releases](https://github.com/geokuk-community/geokuk/releases), jestli
nevyšla nová verze. Když program běží dlouho, hledá ji znovu, nejvýš
jednou denně; po probuzení počítače nejpozději do hodiny. Ručně to
zjistíte v **Nápověda > Zkontrolovat aktualizace...**. Obojí funguje
jen v režimu online (**Mapy > Online**); v režimu offline je položka
neaktivní.

Když je nová verze, ukáže okno **Nová verze programu**:

![Nová verze programu](obrazky/aktualizace-nova-verze.png)

- odkaz **Co je nového ve verzi …** – ukáže, co přinesly verze od té,
  kterou používáte; okno nové verze zůstane otevřené,
- **Aktualizovat** – stáhne a nainstaluje ji (viz níže),
- **Zobrazit na webu** – otevře stránku projektu,
- **Připomenout za týden** – nabídku této verze odloží o 7 dní. Stejně
  funguje zavření okna. Novější verzi GeoKuk nabídne hned. Ruční
  kontrola odklad nerespektuje.

Při automatické kontrole se okno neukáže přes jiné otevřené okno; když
GeoKuk při startu nabízí víc věcí (třeba i optimalizaci cache dlaždic),
ukazuje je po jednom. Po ruční kontrole se okno ukáže hned.

Co přinesly jednotlivé verze, ukáže kdykoli **Nápověda > Co je
nového**.

## Ověření stažené verze

Vydání GeoKuku jsou podepsaná. Po **Aktualizovat** GeoKuk nejdřív
ověří podpis vydání a pak u každého staženého souboru kontrolní součet.
Novou verzi nainstaluje, až když jsou všechny soubory stažené
a ověřené. Když se podpis nebo součet ověřit nepodaří, nenainstaluje
nic, ohlásí „Novou verzi se nepodařilo stáhnout: …“ a napíše, odkud ji
stáhnout ručně.

## Windows a macOS (s přibalenou Javou)

Po **Aktualizovat** se nová verze stáhne a GeoKuk se zeptá:
„Verze … je stažená a nainstaluje se při příštím spuštění. Restartovat
GeoKuk teď?“

- **Restartovat** – GeoKuk se uloží a ukončí jako při **Soubor >
  Konec** a hned se spustí v nové verzi,
- **Později** – nová verze se nainstaluje při příštím spuštění.

Na Macu se GeoKuk aktualizuje sám, jen když smí do `GeoKuk.app`
zapisovat. Jinak (třeba aplikace ve složce Aplikace u uživatele bez práv
správce) otevře **Aktualizovat** stránku verze v prohlížeči a novou
verzi stáhnete ručně.

Javu aktualizuje jen nový zip, na Macu nový dmg. Když je k dispozici
balík s novější Javou, GeoKuk na to jednou upozorní (okno **Nová
Java**). Program funguje dál a aktualizuje se i se stávající Javou.
Pro novou Javu:

- **Windows:** stáhněte nový `GeoKuk-windows.zip`, **ukončete GeoKuk**
  (Soubor > Konec) a zip rozbalte tam, kam ten první (třeba do `C:\`),
  přes stávající složku `GeoKuk`; přepsání souborů potvrďte,
- **macOS:** stáhněte nový `GeoKuk-macos.dmg`, ukončete GeoKuk
  a `GeoKuk.app` z něj přetáhněte přes stávající aplikaci.

Data a nastavení zůstanou. Když nová verze potřebuje novější Javu, než
je přibalená, GeoKuk ji nenainstaluje, oznámí to a napíše, odkud nový
balík stáhnout.

## Linux

Po **Aktualizovat** GeoKuk nahradí soubor programu, ze kterého běží
(předchozí zůstane vedle s příponou `.bak`), a ohlásí „Verze … je
stažená. Nainstaluje se, až GeoKuk ukončíte a spustíte znovu.“

Když nová verze potřebuje novější Javu, než ve které GeoKuk běží
(GeoKuk 6.5 potřebuje Javu 21), nenainstaluje se a GeoKuk napíše,
jakou Javu nainstalovat.

Kde se nová verze nainstalovat nedá, otevře **Aktualizovat**
stránku verze v prohlížeči a stáhnete ji ručně.

## Testovací verze (beta)

Před vydáním vycházejí testovací verze (třeba `6.5.0-beta.12`).
Zapnete je v **Nápověda > Nabízet testovací verze (beta)**; GeoKuk
hned zkontroluje aktualizace a dál nabízí i testovací verze (jen
v režimu online). Dokud je volba zapnutá (nebo běží
testovací verze), je vpravo v řádku menu oranžově číslo verze;
kliknutím na něj otevřete **Informace pro hlášení chyby**.

Když používáte testovací verzi novější, než je poslední vydaná verze,
ruční kontrola to napíše: „Používaná verze programu GeoKuk … je novější
než poslední vydaná verze …“.

Návrat ke stabilní verzi: volbu vypněte. GeoKuk hned zkontroluje
aktualizace a když běží testovací verze, nabídne v okně **Přechod na
stabilní verzi** tlačítko
**Přejít na stabilní verzi** (nebo **Zůstat u testovací verze**).

Testovací verze mohou obsahovat chyby. Když na nějakou narazíte,
nahlaste ji, viz [[Hlášení problémů|Hlášení-problémů]].
