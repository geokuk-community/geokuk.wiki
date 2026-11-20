### Mapa se nezobrazuje, na dlaždicích je „Dlaždici se nepodařilo načíst“

- Zkontrolujte připojení k internetu a že je zapnuté **Mapy > Online**.
- „bez připojení k serveru mapy“ nebo „server mapy neodpovídá“: problém
  se sítí nebo s firewallem; GeoKuk to sám zkouší znovu. Když jde
  internet jen přes proxy, viz [[HTTP proxy|HTTP-proxy]].
- „server mapy vrátil chybu …“ u všech dlaždic jedné mapy: poskytovatel
  mohl změnit adresu. Zkuste jinou mapu a podívejte se, jestli nevyšla
  nová verze GeoKuku (**Nápověda > Zkontrolovat aktualizace...**). Do té
  doby si můžete mapu zadat sami, viz
  [[Uživatelské mapy|Uživatelské-mapy]] (příklady pro vestavěné mapy
  jsou v ukázkách).
- Bez internetu se zobrazí jen mapy, které už jsou v cache, viz
  [[Mapové podklady a cache|Mapové-podklady-a-cache]].

### Nevidím nalezené (nebo disablované) keše

Výchozí filtr skrývá nalezené, disablované a archivované keše. Zapněte
je v **Kešoidy > Filtr...** (F2) nebo ikonami na nástrojové liště, viz
[[Filtry a zobrazení keší|Filtry-a-zobrazení-keší]].

### Nevidím žádné keše

Postupně zkontrolujte:

1. Stavový řádek, pole **Vše:** – když je tam `0/0`, nic se nenačetlo.
   Zkontrolujte složku v **Soubor > Umístění souborů...**. Databáze
   GeoGetu a GSAKu se čtou, jen když je u nich zaškrtnuté **Aktivní**
   (ve výchozím nastavení není), viz [[Načtení keší|Načtení-keší]].
2. **Soubor > Přehled zdrojů...** – není u souboru zrušené **Načíst**?
3. Pole **Filtr:** – když je číslo mnohem menší než u **Vše:**, keše
   skrývá filtr. **Kešoidy > Implicitní výběr** (Alt+F2) ho vrátí do
   výchozího stavu; zkontrolujte i **Výlet:**, **Hodnocení:**,
   **BestOf:** a **Favorit:** na nástrojové liště.
4. Je zaškrtnuté **Kešoidy > Zobrazovat kešoidy**?
5. Keše mohou být mimo výřez: **Mapy > Zobrazit všechny keše**.

### Načtení keší je pomalé nebo programu dochází paměť

Při velkém počtu keší zvyšte paměť: ve Windows **Soubor > Paměť
programu...** (platí od příštího spuštění, GeoKuk nabídne restart), na Linuxu a macOS parametr
Javy, třeba `java -Xmx2g -jar geokuk.jar`. Když paměť dojde úplně,
GeoKuk napíše „Programu došla paměť, GeoKuk se ukončí.“ s radou, jak
paměť zvýšit.

### Program je pomalý nebo mapa a menu sekají (Windows)

Hlavně na noteboocích se zvětšením obrazovky (třeba 125 %) pomůže
**Soubor > Zobrazení programu...**: vypněte **Zvětšovat podle Windows**
(písmo a mapa budou menší, ale ostré), nebo **Hardwarové vykreslování
(Direct3D)**. Změna platí od příštího spuštění, GeoKuk nabídne restart.

**Soubor > Zobrazení programu...** má ještě rámeček **Mapa** (platí hned,
na Linuxu a macOS je to jediný obsah okna): u offline mapy zvolte
**Rychlejší**, když kreslí pomalu (menší dlaždice zvětší systém), nebo
zmenšete písmo a ikony na mapě (80 až 150 %). Viz
[[Offline mapa|Mapové-podklady-a-cache#offline-mapa]].

### Okno GeoKuku má na hlavním panelu druhou ikonu

Když jste GeoKuk připnuli na hlavní panel ve verzi starší než 6.3.0,
okno se s touto ikonou nespojí. Starou ikonu odepněte a připněte znovu
zástupce `GeoKuk.lnk` ze složky programu nebo GeoKuk z nabídky Start
(pravé tlačítko > **Připnout na hlavní panel**).

### Zástupce hlásí „Unable to access jarfile“

Složka s programem se přesunula. Spusťte ve složce znovu
`GeoKuk-prvni-spusteni.cmd`, zástupci se opraví.

### „GeoKuk už běží. Přepněte se do jeho okna.“

GeoKuk nad stejnou složkou `data` už běží, třeba schovaný za jiným
oknem nebo na hlavním panelu. Dvě kopie nad stejnými daty by si
přepisovaly nastavení a výlety.

### Hledání adresy nic nenajde

Hledání potřebuje internet a režim **Mapy > Online**. V režimu offline
okno napíše „Hledání adres potřebuje připojení k internetu, zapněte
Mapy > Online.“, při chybě sítě „Hledání se nepodařilo: …“.

### Místo ikon jsou tečky

Na oddálené mapě (měřítko 12 a menší) a při více waypointech ve výřezu, než
je limit ikon (výchozí 90 000), se keše kreslí jako tečky. Přibližte mapu,
zvyšte limit v **Kešoidy > Limity kreslení...**, nebo zvolte **Kešoidy > Vždy
ikony**.

### Jak GeoKuk přenést na jiný počítač

Zkopírujte celou složku s programem (ve Windows třeba `C:\GeoKuk`)
i se složkou `data`. Ve Windows pak na novém počítači spusťte
`GeoKuk-prvni-spusteni.cmd`.

### Program hlásí, že do složky nelze zapisovat, nebo že je v synchronizované složce

Přesuňte celou složku s programem jinam, třeba do `C:\GeoKuk`, viz
[[Instalace a první spuštění|Instalace-a-první-spuštění]].

### Uživatelská mapa není v menu Mapy

- Soubor mapy musí být přímo ve složce `data\mapy` a mít příponu
  `.mapa`. Mapy se čtou jen při startu, po změně GeoKuk restartujte.
- Chyby v souborech map GeoKuk ukáže při startu v okně „Chyby
  v uživatelských mapách ve složce …“, třeba „cyklo.mapa.txt: soubor má
  příponu .txt, přejmenujte ho na cyklo.mapa“. Ve Windows zapněte
  zobrazení přípon souborů.
- Starý soubor `uzivatelske-mapy.properties` se nenačítá, viz
  [[Uživatelské mapy|Uživatelské-mapy]].

### Nic z toho nepomohlo

Nahlaste problém přes **Nápověda > Zadat problém...**, viz
[[Hlášení problémů|Hlášení-problémů]].
