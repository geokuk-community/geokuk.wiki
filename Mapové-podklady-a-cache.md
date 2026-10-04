## Výběr mapy

Mapu vyberete v menu **Mapy** nebo klávesou:

| Mapa | Klávesa | Poskytovatel |
|---|---|---|
| Základní | Z | Mapy.cz |
| Turistická | T | Mapy.cz |
| Letecká | F | Mapy.cz |
| Turistická zimní | W | Mapy.cz |
| Letecká 2015, 2012, 2006, 2003 | – | Mapy.cz (starší letecké snímky) |
| Zeměpisná | G | Mapy.cz |
| Dopravní | – | Mapy.cz |
| Historická | H | Mapy.cz (mapa z let 1836–52) |
| OpenStreetMap | O | OpenStreetMap |
| Slovensko turistická | – | Freemap Slovakia |
| Slovensko ortofoto | – | Freemap Slovakia |

Výchozí je Turistická. Autory mapy (atribuci) ukazuje text vpravo dole
v mapě. Vlastní mapy z jiných zdrojů přidáte podle
[[Uživatelské mapy|Uživatelské-mapy]].

## Cache map na disku

Stažené dlaždice map si GeoKuk ukládá do složky `data\cache`, takže se
podruhé nestahují. Ukládání vypnete v **Mapy > Ukládat mapy**. Složku
`cache` můžete smazat (při vypnutém programu), dlaždice se pak stáhnou
znovu.

## Bez internetu (offline)

**Mapy > Online** přepíná mezi stahováním map z internetu a prací jen
s mapami z cache. V režimu offline se zobrazí jen dlaždice, které už
jsou v cache; nefunguje hledání adresy, kontrola aktualizací ani
hromadné stahování.

## Hromadné stažení map na výlet

Před cestou do míst bez signálu si můžete mapu stáhnout do cache:

1. Zkontrolujte, že je zapnuté **Mapy > Ukládat mapy** – jinak se
   stažené dlaždice neuloží.
2. Zvolte mapu (třeba Turistickou) a přibližte ji na největší měřítko,
   které budete potřebovat.
3. Otevřete **Mapy > Postahovat dlaždice...**. Mapa a největší měřítko
   se převezmou v tu chvíli.
4. V hlavním okně nastavte výřez, který chcete stáhnout.
5. Klikněte na **Stáhnout N dlaždic do cache**. Stáhnou se dlaždice
   výřezu od nejmenšího měřítka mapy až po zvolené. Najednou jde
   stáhnout nejvýš 100 000 dlaždic.

Dialog se zavře, otevře se okno **Servis** a průběh ukazuje samostatné
okno, stahování v něm zastavíte tlačítkem **Zastavit stahování**. Dlaždice, které se nestáhly, doplníte, když
stahování spustíte znovu pro stejný výřez.

![Hromadné stažení dlaždic](obrazky/mapy-postahovat.png)

Hromadně jde stahovat mapy Mapy.cz a Freemap Slovakia. Mapu
OpenStreetMap hromadně stahovat nejde (podmínky jejích serverů to
zakazují), uživatelské mapy jen ty, které to mají povolené.

## Dlaždice se nenačetla

Když se dlaždici nepodaří stáhnout, je na jejím místě text
„Dlaždici se nepodařilo načíst:“ s důvodem (třeba „bez připojení
k serveru mapy“ nebo „server mapy vrátil chybu 403“) a „Zkusí se
znovu.“ GeoKuk to zkusí sám znovu za chvíli (nejdřív za 15 sekund,
pak za delší dobu). Když chyba trvá u celé mapy, viz
[[Časté potíže|Časté-potíže]].
