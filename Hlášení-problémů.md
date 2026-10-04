## Přehled problémů

Když se při práci něco nepovede (soubor s kešemi nejde přečíst,
databáze je zamčená, dlaždice se nedá uložit …), otevře GeoKuk okno
**Přehled problémů**. Každý řádek popisuje, co program dělal a proč to
selhalo.

![Přehled problémů](obrazky/problemy-prehled.png)

- vyberte řádek a tlačítkem **Zobraz …** vlevo dole otevřete podrobný
  výpis chyby (když je uložený),
- **Vymaž vše** smaže seznam,
- **Zavřít** okno skryje.

Zavřené okno znovu otevřete v **Nápověda > Přehled problémů...**; samo
se ukáže při dalším problému. Poslední chyby jsou i v **Nápověda >
Informace pro hlášení chyby...**.

## Nahlášení chyby nebo nápadu

Chyby a nápady se hlásí na GitHubu, v sekci
[Issues](https://github.com/geokuk-community/geokuk/issues). Potřebujete
účet na GitHubu (zdarma).

1. Zvolte **Nápověda > Zadat problém...**.
2. Ukáže se okno **Informace pro hlášení chyby** s údaji o programu
   (verze, systém, paměť, umístění složek, poslední chyby a události,
   konec logu). Projděte je; domovská složka je v nich zkrácená na `~`.
3. Klikněte na **Nahlásit na GitHubu**. V prohlížeči se otevře nové
   issue s předvyplněnými informacemi. Do adresy se vejde jen zhruba
   6 000 znaků, delší informace se zkrátí; celé je zkopírujete
   tlačítkem **Kopírovat do schránky**.
4. Pod „Co se stalo a jak to zopakovat:“ popište, co jste dělali, co
   jste čekali a co se stalo místo toho, a issue odešlete.

![Informace pro hlášení chyby](obrazky/problemy-informace.png)

Tlačítkem **Kopírovat do schránky** si informace zkopírujete, třeba
když chcete chybu popsat jinde (na fóru, e-mailem). Stejné okno otevře
i **Nápověda > Informace pro hlášení chyby...** a u testovacích verzí
kliknutí na číslo verze vpravo v řádku menu.

Před odesláním zkontrolujte, že v textu není nic, co nechcete
zveřejnit: issue na GitHubu je veřejné.

## Log

Podrobný záznam běhu je v souboru `data\log\geokuk.log`, výpisy chyb ve
složce `data\log\chyby`. Přesné cesty ukazuje okno **Informace pro
hlášení chyby** (řádky „Log“ a „Výpisy chyb“).

## Bezpečnostní chyby

Zranitelnost nehlaste veřejně, postup je v
[SECURITY.md](https://github.com/geokuk-community/geokuk/blob/main/SECURITY.md).
