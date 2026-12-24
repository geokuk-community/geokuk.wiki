**Soubor > Tisknout/Rendrovat...** (Ctrl+P, nebo tlačítko s tiskárnou
na nástrojové liště) otevře okno **Tisknout/Rendrovat**. Uloží nebo
vytiskne mapu i s kešemi, cestami a mřížkami tak, jak jsou zobrazené
v hlavním okně, včetně vrstev **Turistické a cyklotrasy**
a **ČÚZK – Stínovaný reliéf** z menu Mapy a stínování terénu offline
mapy.

![Tisknout/Rendrovat](obrazky/rendr-dialog.png)

## Postup

1. V hlavním okně nastavte výřez mapy, mapový podklad, filtr keší
   a mřížky. Okno rendrování může zůstat otevřené, výřez se v něm
   průběžně mění. Vyrendruje se výřez kolem středu mapy (o něco menší
   než okno).
2. V oddílu **Co rendrovat** zvolte výstup:
   - **Tisk** – přímý tisk na tiskárnu (testovací funkce),
   - **Obrázek mapy** – pro tisk nebo prohlížení,
   - **OziExplorer** – obrázek a kalibrační soubor `.map`,
   - **KMZ** – soubor pro Google Earth nebo GPS Garmin Oregon.
3. V oddílu **Měřítko** nastavte **Měřítko:** – v jakém přiblížení
   mapy se má výřez vykreslit. Čím větší číslo, tím podrobnější a větší
   obrázek; tlačítko **Nastavit na měřítko: N** převezme měřítko
   hlavního okna. **Srovnat do severu** otočí obrázek tak, aby sever byl
   nahoře.
4. U obrázku zvolte **Typ obrázku** (BMP, JPG, PNG). Pro Garmin je
   nutný JPG.
5. Zkontrolujte **Výstupní složku** (změníte tlačítkem **Změň...**)
   a **Výstupní soubor**. GeoKuk navrhne název podle souřadnic, a když
   je připojení k internetu, i podle názvu místa.
6. Klikněte na **Rendrovat** (u tisku **Tisknout**). Tlačítko ukazuje
   velikost obrázku v pixelech a odhad paměti; když je obrázek příliš
   velký, zmenšete měřítko nebo výřez.

Velmi velký výstup (od 100 Mpx, třeba výřez obrazovky v mnohem
podrobnějším měřítku) má na tlačítku červený dovětek „velmi velký
výstup“. Před spuštěním se GeoKuk zeptá v okně **Velmi velký výstup**,
kolik pixelů výsledek bude mít, a nabídne **Rendrovat**, **Nastavit
měřítko mapy N** (převezme měřítko hlavního okna) nebo **Zrušit**.

Hotový soubor GeoKuk ohlásí hláškou „Byl vytvořen soubor …“. Výchozí
složky jsou `data\render\obrazky`, `data\render\kmz` a
`data\render\ozi`; jiné nastavíte v **Soubor > Umístění souborů...**,
záložka **Rendr**.

## Papírové měřítko

**Papírové měřítko:** (třeba 1 : 25 000) určuje, jak velký bude obrázek
na papíře. Vedle se ukazuje rozměr v milimetrech a rozlišení (DPI),
které z toho vychází.

## KMZ pro Garmin

Pro KMZ se obrázek rozdělí na dlaždice; jejich největší velikost
nastavíte v polích **Dlaždice X:** a **Dlaždice Y:** (výchozí 800 ×
800 pixelů). Dále jde zadat **Název:**, **Popis:** a **Pořadí
vykreslení:** (když máte v přístroji víc map přes sebe).

## Když dojde paměť

Při velkém obrázku může programu dojít paměť; GeoKuk pak napíše „Na
rendrování nestačí paměť. Zmenšete obrázek. …“. Zmenšete měřítko nebo
výřez, případně zvyšte paměť programu (ve Windows **Soubor > Paměť
programu**).
