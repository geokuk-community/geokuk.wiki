## Hledání keše

**Jít > Keš...** (Ctrl+F) otevře okno **Najdi keš**. Pište do pole
**Hledat:** část názvu nebo kódu keše (na velikosti písmen a diakritice
nezáleží); seznam se průběžně zužuje a je seřazený podle vzdálenosti
od vybraného místa.

Do pole můžete vložit i **odkaz** na kešoid nebo jeho **kód**:

- odkazy na coord.info, geocaching.com (stránka keše, tisková verze,
  logy, galerie, mapa), Opencaching a Waymarking,
- kódy jako `GC1A2B3`, `WM1ABC`, `OC12345`, `OP…`, `OZ…` a další
  kódy Opencachingu, `MU…`, i zastávku Adventure Labu ve tvaru
  `GC5PGVC-3` (když zastávka v datech není, najde se Adventure Lab
  `GC5PGVC`).

Když kešoid s takovým kódem v načtených datech je, seznam ukáže jen
ho. Jinak se hledá zadaný text jako obvykle.

- **Jen v zobrazených keších** – hledá jen mezi kešemi, které propustí
  filtr,
- **Regulární výraz** – text se bere jako regulární výraz (odkaz ani kód
  se pak zvlášť nerozpoznává),
- **Centruj** – přesune mapu na keš vybranou v seznamu a vybere ji, i když
  je ve stejném místě jiný kešoid.

Okno má výchozí velikost 950×700 bodů (na malé obrazovce nejvýš 90 %
plochy) a jde zvětšit i zmenšit.

![Najdi keš](obrazky/hledani-kes.png)

## Přejít na kešoid ze schránky

Volba **Kešoidy > Přejít na kešoid ze schránky** (výchozí vypnutá) hlídá
schránku: když do ní zkopírujete kód kešoidu nebo odkaz s kódem (třeba
v prohlížeči nebo v GeoGetu) a GeoKuk přitom není aktivní okno, mapa se
vycentruje na kešoid a otevře se jeho detail. Okno GeoKuku se do
popředí nepřenáší. Kód, který v načtených datech není, program tiše
přejde.

Schránku program čte jen při zapnuté volbě a její obsah neukládá na
disk; do logu se může dostat jen rozpoznaný kód kešoidu.

## Hledání adresy

**Jít > Adresa...** (Ctrl+M) otevře okno **Najdi místo dle adresy**.
Napište adresu nebo název místa a stiskněte Enter nebo **Hledat**.
Výsledky jsou seřazené podle vzdálenosti od vybraného místa (nebo
středu mapy), u každého je přesnost, vzdálenost a směr. Místo bez
platné polohy se v seznamu neukáže. Vyberte řádek a klikněte na
**Centruj**.

Když do pole napíšete souřadnice v desetinných stupních
(`50.087,14.421`), najde adresu tohoto místa.

Hledání používá službu Nominatim nad daty OpenStreetMap, takže potřebuje
internet. V režimu offline je **Jít > Adresa...** zakázané; v už
otevřeném okně se objeví „Hledání adres potřebuje připojení
k internetu, zapněte Mapy > Online.“. Při chybě sítě okno napíše
„Hledání se nepodařilo: …“.

![Najdi místo dle adresy](obrazky/hledani-adresa.png)

## Zadání souřadnic

**Jít > Zadat souřadnice...** (Ctrl+L) otevře okno **Zadání
souřadnic**. Pole je předvyplněné souřadnicemi vybraného místa
(nebo středu mapy).

Souřadnice jde zadat v různých tvarech, třeba:

```
N 50°05.123 E 14°25.456
50 05.123 14 25.456
50.08538 14.42427
N50°5'7.4" E14°25'27.4"
```

Šířku i délku zadáváte jako jedno až tři čísla (stupně, minuty,
vteřiny) oddělená mezerou nebo značkami ° ' ". Desetinná čárka i tečka
jsou v pořádku, písmena N a E můžete vynechat; pro jižní šířku napište
S, pro západní délku W. Pod polem se průběžně ukazuje, jak program
souřadnice přečetl (červeně „Špatný formát“, když jim nerozumí),
a jejich podoba v UTM.

**Centruj** (nebo Enter) přesune na souřadnice kříž i mapu. Dokud
souřadnice nejsou platné, je **Centruj** zakázané a Enter mapou
nepohne.

![Zadání souřadnic](obrazky/hledani-souradnice.png)

## Domov

**Jít > Přesunout domů** (Ctrl+D) přesune mapu na domácí souřadnice.
Nastavíte je kliknutím na mapu a **Soubor > Jsem doma…**.
