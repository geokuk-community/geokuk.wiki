GeoKuk se neinstaluje. Rozbalí se do složky a spouští se z ní. Všechno,
co si program ukládá (nastavení, mapy stažené do cache, výlety, cesty,
log), je ve složce `data` vedle něj. Složku s programem jde přesunout
nebo zkopírovat i s daty.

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

### Paměť programu

Paměť zvolí GeoKuk sám podle počítače (polovina paměti, 1 až 3 GB).
Při velkém počtu keší ji můžete zvýšit v **Soubor > Paměť programu...**;
platí od příštího spuštění.

## Linux a macOS

Potřebujete Javu 8 nebo novější.

1. Stáhněte `geokuk.jar` do vlastní složky, třeba `~/GeoKuk`.
2. Spusťte ho:

   ```
   java -jar geokuk.jar
   ```

Data se ukládají do složky `data` vedle `geokuk.jar`. Paměť zadáte
parametrem Javy, třeba `java -Xmx2g -jar geokuk.jar`. Položky
**Soubor > Paměť programu...** a **Soubor > Vytvořit zástupce...** jsou
v menu i tady, ale neaktivní; fungují jen ve verzi pro Windows.

## Po prvním spuštění

Když jste dřív používali starší verzi GeoKuku, přečtěte si
[[Přechod ze starší verze|Přechod-ze-starší-verze]].

U nové instalace se otevře mapa (Turistická z Mapy.cz) zatím bez keší.
Dál:

- načtěte keše, viz [[Načtení keší|Načtení-keší]],
- nastavte svůj nick z geocaching.com (**Soubor > Nastavit nick...**),
  aby GeoKuk poznal vaše vlastní keše,
- nastavte domácí souřadnice: klikněte na mapě na místo, kde bydlíte,
  a zvolte **Soubor > Jsem doma...**. Na domov pak skočíte přes
  **Jít > Přesunout domů** (Ctrl+D).

Když GeoKuk spustíte podruhé nad stejnou složkou, jen oznámí „GeoKuk už
běží. Přepněte se do jeho okna.“ a skončí.

## Upozornění při startu

- **Do složky … nelze zapisovat** – program je ve složce, kam nesmí
  zapisovat (třeba `Program Files`). Mapa se zobrazí, ale nastavení
  a stažené mapy se neuloží. Přesuňte celou složku s programem
  třeba do `C:\GeoKuk`.
- **GeoKuk je ve složce, kterou synchronizuje OneDrive** (stejně
  upozorní u Dropboxu, Google Disku a iCloudu) – synchronizace může poškodit soubory, které
  program právě používá. Ukončete GeoKuk a přesuňte složku mimo
  synchronizovanou složku.
