GeoKuk se neinstaluje. Rozbalí se do složky (na Macu se přetáhne)
a spouští se z ní. Všechno, co si program ukládá (nastavení, mapy
stažené do cache, výlety, cesty, log), je ve složce `data` vedle něj.
Složku s programem jde přesunout nebo zkopírovat i s daty.

Program stáhnete na stránce
[Releases](https://github.com/geokuk-community/geokuk/releases).

## Windows

1. Stáhněte `GeoKuk-windows.zip`. Obsahuje i Javu, nic dalšího
   instalovat nemusíte.
2. Rozbalte ho třeba do `C:\`. Zip obsahuje složku `GeoKuk`, vznikne
   tedy `C:\GeoKuk`.
   - Nerozbalujte ho do `Program Files`, tam program nesmí zapisovat.
   - Nerozbalujte ho do složky, kterou synchronizuje OneDrive, Dropbox
     nebo Google Disk. Pozor, OneDrive často zálohuje i Plochu
     a Dokumenty.
3. Ve složce `GeoKuk` dvakrát klikněte na `GeoKuk-prvni-spusteni.cmd`.
   Windows se zeptají, jestli soubor od neznámého vydavatele spustit;
   zvolte **Spustit**. Dotazu se vyhnete, když před rozbalením ve
   vlastnostech staženého zipu zaškrtnete **Odblokovat**.
4. GeoKuk vedle vytvoří zástupce `GeoKuk.lnk`. Dál spouštějte jeho,
   klidně ho zkopírujte na plochu nebo připněte na hlavní panel. Do
   nabídky Start nebo na plochu ho přidá i **Soubor > Vytvořit
   zástupce...**.

![Složka GeoKuk po prvním spuštění](obrazky/instalace-slozka.png)

Když složku s programem přesunete, spusťte nejdřív znovu
`GeoKuk-prvni-spusteni.cmd`. Zástupce ve složce i jeho kopie na ploše
a v nabídce Start se opraví. Do té doby zástupce hlásí chybu „Unable to
access jarfile“.

## macOS

1. Stáhněte `GeoKuk-macos.dmg`. Funguje na Macích s Apple Silicon
   (M1 a novějších) i s procesorem Intel, potřeba je macOS 11 nebo
   novější. Java je přibalená, nic dalšího instalovat nemusíte.
2. Otevřete dmg a přetáhněte `GeoKuk.app`:
   - do složky **Aplikace**: data budou ve složce `GeoKuk` v domovské
     složce (`~/GeoKuk/data`),
   - nebo do vlastní složky, třeba `~/GeoKuk` (přenosná verze): data
     budou ve složce `data` vedle `GeoKuk.app` a celou složku jde
     přesunout i s daty, stejně jako ve Windows.
3. Spusťte `GeoKuk.app` z místa, kam jste ho přetáhli. Přímo z dmg se
   nespustí.

Složku s programem ani data nedávejte na iCloud Drive (ani do Plochy
a Dokumentů, když je iCloud synchronizuje), Dropbox, OneDrive nebo
Google Disk.

GeoKuk není podepsaný u Applu. Při prvním spuštění macOS ohlásí, že
aplikaci nelze ověřit. Zavřete hlášení, v **Nastavení systému >
Soukromí a zabezpečení** zvolte u GeoKuku **Přesto otevřít**
a potvrďte. Dál se GeoKuk spouští normálně. Na macOS 14 a starších
stačí na `GeoKuk.app` kliknout se stisknutou klávesou Control a zvolit
**Otevřít**.

Když aplikaci přesunete mezi složkou Aplikace a vlastní složkou, data
zůstanou na původním místě; přesuňte je ručně.

### Paměť programu

Ve Windows a v `GeoKuk.app` pro macOS zvolí GeoKuk paměť sám podle
počítače: polovinu paměti, nejméně 1 GB a nejvýš 3 GB, od 16 GB paměti
počítače 4 GB. Při velkém počtu keší ji můžete zvýšit v **Soubor >
Paměť programu...**; platí od příštího spuštění.

Při prvním ukončení po instalaci i po každé aktualizaci si GeoKuk
připraví soubor pro další starty, proto toto ukončení trvá déle.

## Linux

Potřebujete Javu 21 nebo novější.

1. Stáhněte `geokuk.jar` do vlastní složky, třeba `~/GeoKuk`.
2. Spusťte ho:

   ```
   java -jar geokuk.jar
   ```

Data se ukládají do složky `data` vedle `geokuk.jar`. Paměť zadáte
parametrem Javy, třeba `java -Xmx2g -jar geokuk.jar`. Položky
**Soubor > Paměť programu...** a **Soubor > Vytvořit zástupce...** jsou
v menu i tady, ale neaktivní. Stejně jde `geokuk.jar` spustit i na
macOS s vlastní Javou 21 nebo novější.

## Po prvním spuštění

Když jste dřív používali starší verzi GeoKuku, přečtěte si
[[Přechod ze starší verze|Přechod-ze-starší-verze]].

U nové instalace se otevře mapa zatím bez keší: offline mapa, když už
je ve složce offline map podrobná mapa, jinak **ČR ortofoto (ČÚZK)**.
Sám se otevře **Průvodce nastavením map…**, který vybere podklad
a vrstvy a stáhne, co chybí, viz
[[Offline mapy|Offline-mapy#průvodce-nastavením-map]].

GeoKuk při prvním spuštění sám hledá datové složky GeoGetu, GSAKu
a OpenSAKu a zapne v nich databázi, se kterou jste naposledy pracovali;
když ji nejde zjistit, zapne zdroj bez vybrané databáze.
Dál:

- zkontrolujte nebo nastavte zdroje keší, viz
  [[Načtení keší|Načtení-keší]],
- nastavte svůj nick z geocaching.com (**Soubor > Nastavit nick...**),
  aby GeoKuk poznal vaše vlastní keše,
- nastavte domácí souřadnice: klikněte na mapě na místo, kde bydlíte,
  a zvolte **Soubor > Jsem doma…**. Na domov pak skočíte přes
  **Jít > Přesunout domů** (Ctrl+D).

Okna, která GeoKuk při startu nabídne sám (nová verze, optimalizace
cache dlaždic, průvodce nastavením map, zástupce v nabídce Start), se
ukazují po jednom. Další se ukáže, až předchozí zavřete a není otevřené
jiné okno.

Když GeoKuk spustíte podruhé nad stejnou složkou, jen oznámí „GeoKuk už
běží. Přepněte se do jeho okna.“ a skončí.

## Upozornění při startu

- **Do složky … nelze zapisovat** – program je ve složce, kam nesmí
  zapisovat (třeba `Program Files`). Mapa se zobrazí, ale nastavení
  a stažené mapy se neuloží. Přesuňte celou složku s programem
  třeba do `C:\GeoKuk` (na Macu `~/GeoKuk`).
- **GeoKuk běží z místa, kam nejde zapisovat: přímo z dmg** (macOS),
  nebo ho macOS spustil z dočasné kopie, protože aplikace ještě nebyla
  přesunuta – GeoKuk se nespustí; přetáhněte `GeoKuk.app` do Aplikací
  nebo jiné složky a spusťte ho odtud.
- **GeoKuk je ve složce, kterou synchronizuje OneDrive** (stejně
  upozorní u Dropboxu, Google Disku a iCloudu) – synchronizace může poškodit soubory, které
  program právě používá. Ukončete GeoKuk a přesuňte složku mimo
  synchronizovanou složku.
- **Nová Java** – je k dispozici nový zip (na Macu dmg) s novější
  Javou. Program funguje dál, postup je v
  [[Aktualizace a testovací verze|Aktualizace-a-testovací-verze]].
