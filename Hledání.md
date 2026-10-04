## Hledání keše

**Jít > Keš...** (Ctrl+F) otevře okno **Najdi keš**. Pište do pole
**Hledat:** část názvu nebo kódu keše (na velikosti písmen a diakritice
nezáleží); seznam se průběžně zužuje a je seřazený podle vzdálenosti
od vybraného místa.

- **Jen v zobrazených keších** – hledá jen mezi kešemi, které propustí
  filtr,
- **Regulární výraz** – text se bere jako regulární výraz,
- **Centruj** – přesune mapu na keš vybranou v seznamu.

![Najdi keš](obrazky/hledani-kes.png)

## Hledání adresy

**Jít > Adresa...** (Ctrl+M) otevře okno **Najdi místo dle adresy**.
Napište adresu nebo název místa a stiskněte Enter nebo **Hledat**.
Výsledky jsou seřazené podle vzdálenosti od vybraného místa (nebo
středu mapy), u každého je přesnost, vzdálenost a směr. Vyberte řádek a klikněte na **Centruj**.

Když do pole napíšete souřadnice v desetinných stupních
(`50.087,14.421`), najde adresu tohoto místa.

Hledání používá službu Nominatim nad daty OpenStreetMap, takže potřebuje
internet. V režimu offline okno napíše „Hledání adres potřebuje
připojení k internetu, zapněte Mapy > Online.“, při chybě sítě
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

**Centruj** (nebo Enter) přesune na souřadnice kříž i mapu.

![Zadání souřadnic](obrazky/hledani-souradnice.png)

## Domov

**Jít > Přesunout domů** (Ctrl+D) přesune mapu na domácí souřadnice.
Nastavíte je kliknutím na mapu a **Soubor > Jsem doma...**.
