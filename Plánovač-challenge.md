Plánovač challenge ukáže, co vám v challenge ještě chybí, a na mapě
najde nenalezené keše, které chybějící část doplní (**kandidáty**). Umí
dva typy challenge:

- **360°** – kolem středu (třeba domova) je 360 sektorů po jednom
  stupni a v každém máte mít nalezenou keš,
- **Matice D/T** – všech 81 kombinací obtížnosti a terénu (1 až 5 po
  půlkách) má mít nález, případně víckrát.

Zapnutá je vždy jen jedna challenge. Když zapnete jinou, dosavadní se
vypne.

![Lišta plánovače a sektory na mapě](obrazky/planovac-lista-360.png)

## Zapnutí

Plánovač je lišta **vlevo nahoře na mapě**. Zapnete ho kliknutím na
úchyt (terčík ◎) nebo v menu **Kešoidy > Plánovač challenge > Zapnout
plánovač**. Vypnutý plánovač nechá na mapě jen úchyt. Při prvním
spuštění je vedle úchytu jednou vidět rada „◀ Plánovač challenge:
ukáže, co vám v challenge chybí“, křížkem ji zavřete.

Na liště jsou zleva:

| Prvek | Co dělá |
|---|---|
| úchyt ◎ | zapne a vypne plánovač |
| **360° ▾** (**D/T ▾**) | výběr challenge; bez vybrané challenge **Vybrat ▾**. V nabídce jsou challenge a **Nastavení plánovače…** |
| **chybí 193 ▾** | odznak s počtem chybějících sektorů nebo políček; klik otevře popup s podrobnostmi |
| **◀ ▶** | předchozí a další chybějící sektor nebo políčko, které má kandidáty (**Shift+←** a **Shift+→**) |
| **Jen kandidáti** (F4) | na mapě nechá jen kandidáty; ve stavovém řádku je pak štítek **Plánovač: jen kandidáti** |
| **Sektory** | jen u 360°: kreslí prstenec sektorů, klín vybraného sektoru a čáru ke kandidátovi |
| **Štítky** | štítky u kandidátů, u keší vybraného sektoru nebo políčka a u středu |
| **143° ✕**, **D3/T4 ✕** | vybraný sektor nebo políčko; klik nebo Esc výběr zruší |

Když je lišta úzká, schovají se popisky tlačítek a nakonec i přepínače;
Jen kandidáti, Sektory a Štítky jsou pak v nabídce výběru challenge.

Všechny příkazy jsou i v menu **Kešoidy > Plánovač challenge**:
**Zapnout plánovač**, **Nastavení plánovače…**, **Další sektor**
a **Předchozí sektor** (u D/T **Další políčko** a **Předchozí
políčko**), **Jen kandidáti**, **Sektory na mapě**, **Štítky na mapě**
a **Skok na kandidáta na sever** (na východ, na jih, na západ).

## Pohyb mezi chybějícími sektory a políčky

- **◀ ▶** (Shift+← a Shift+→) vyberou předchozí nebo další chybějící
  sektor (po kružnici od severu po směru hodin) nebo políčko (po
  řádcích matice), které má kandidáty. Mapa se přitom neposune.
  Bublina tlačítka říká, kam se výběr posune, třeba „Další políčko:
  D3/T4 · 12 kandidátů, nejbližší 2,1 km od středu mapy · mapa se
  neposune“. Když další cíl není, tlačítko zešedne.
- **Ctrl+Shift+šipka** skočí na nejbližšího kandidáta ve směru šipky
  (od vybraného kandidáta, jinak od středu mapy), vystředí na něj mapu
  a u 360° vybere i jeho sektor. Když tím směrem žádný kandidát není,
  dole nad měřítkem se na chvíli ukáže zpráva „Plánovač – žádný
  kandidát na sever“.

## Co je na mapě

U challenge 360°:

- **prstenec sektorů** kolem středu: splněné sektory tenkou zelenou
  čarou, chybějící silnou červenou, nejisté šedou čárkovanou,
- **klín** vybraného sektoru a čára k vybranému kandidátovi,
- **značka a štítek středu**. Kružnice prstence má pevný poloměr
  v metrech: uvnitř leží nejbližší kandidáti všech chybějících sektorů
  (aspoň 1 km, bez kandidátů 5 km). Její poloměr je i ve štítku středu
  a v popupu.
- Když je střed mimo zobrazenou mapu, ukazuje na něj u okraje mapy
  **šipka** se vzdáleností. Kliknutím na ni se mapa na střed přesune.

U obou typů:

- **kandidáti** mají štítek vlevo od ikony keše (u 360° číslo sektoru,
  u D/T políčko). Štítků je nejvýš 200, nejbližších ke středu mapy;
  když jich je ve výřezu víc, popup napíše „Štítky na mapě: 200
  nejbližších z …“.
- **Kliknutím na keš** plánovač ukáže její sektor nebo políčko D/T
  a keše vybraného sektoru nebo políčka zvýrazní na mapě štítkem
  s výplní. U 360° je sektor keše i v [[detailu keše|Detail-keše]]
  (řádek „Sektor 213°“).
- Keš, která leží do 0,05° od hranice sektoru, má před číslem sektoru
  znak **≈** (třeba „≈41°“), protože není jisté, do kterého sektoru
  patří. Stejně je to v detailu keše.

## Popup plánovače

Klik na odznak **chybí … ▾** otevře popup. Zavřete ho klávesou Esc,
kliknutím mimo nebo znovu na odznak.

U 360° je v popupu název challenge, pravidla (Project-GC nebo
Stator), střed, souhrn („Splněno 167 z 360 (46 %), chybí 193“)
a seznam chybějících sektorů s kandidáty od severu po směru hodin,
u každého počet kandidátů a vzdálenost nejbližšího od středu. Klik na
řádek vybere sektor a zvýrazní jeho keše, druhý klik výběr zruší;
mapa se neposune. Sektory bez kandidátů jsou shrnuté v řádku „+ 12
sektorů bez kandidátů“.

![Popup plánovače 360°](obrazky/planovac-popup-360.png)

U matice D/T je v popupu klikací matice obtížnost × terén:

- **✓** políčko je splněné, **–** chybí a nemá kandidáty, **číslo**
  je počet kandidátů („0↗“ znamená, že kandidáti jsou jen mimo
  zobrazený výřez).
- Klik na políčko s kandidáty ho vybere a zvýrazní jeho keše na mapě;
  ostatní kandidáti zůstávají. Vybrané políčko je v liště jako
  **D3/T4 ✕**. S **Jen kandidáti** (F4) jsou na mapě všichni kandidáti.
- Řádek **Každé políčko splnit: ◀ 1× ▶** nastaví, kolikrát se má každé
  políčko splnit (1 až 9). Políčko pak ukazuje nálezy z cíle, třeba
  „1/3“, tečka v rohu znamená, že má kandidáty, a odznak na liště
  počítá chybějící nálezy.
- Kandidáty D/T plánovač počítá kolem středu mapy. Když zobrazená mapa
  sahá dál, ukáže se na mapě i v popupu dovětek, třeba „Kandidáti spočítáni
  do 25 km od středu mapy – posunutím mapy se dopočítají další“.

![Popup plánovače s maticí D/T](obrazky/planovac-popup-dt.png)

## Nastavení plánovače

Okno **Nastavení plánovače challenge** otevřete z nabídky výběru
challenge na liště (**Nastavení plánovače…**) nebo z menu **Kešoidy >
Plánovač challenge > Nastavení plánovače…**. Vlevo je seznam challenge,
vpravo nastavení vybrané. Tlačítko **Nápověda** otevře tuto stránku.

![Nastavení plánovače challenge](obrazky/planovac-nastaveni.png)

V seznamu má zapnutá challenge značku ●, ostatní ○; kliknutím na
značku (nebo zaškrtnutím **Aktivní challenge**) challenge zapnete
a dosavadní se vypne.

Program má tyto šablony:

| Šablona | Co počítá |
|---|---|
| **360° od domova** | 360° kolem domova, pravidla Project-GC, bez omezení oblasti |
| **GC4PCQB – Challenge - 360 degrees of the Czech Republic** | 360° kolem výchozího bodu keše GC4PCQB, jen keše v České republice |
| **GC56R49 – Challenge - 360 Degrees of Prague** | 360° kolem výchozího bodu keše GC56R49, jen keše v Praze a okresech Praha-východ a Praha-západ |
| **Matice D/T** | matice obtížnost × terén |

Šablonu nejde změnit („Definici šablony nelze měnit, pro úpravu
vytvořte kopii.“), jen u Matice D/T jde nastavit **Kolikrát splnit**.
Vlastní challenge vytvoříte tlačítkem **Vytvořit kopii…** ze šablony
nebo z jiné vlastní challenge, upravíte ji a kliknete na **Uložit
změny**. **Smazat** vlastní challenge smaže.

Nastavení challenge 360°:

- **Název**,
- **Pravidla** – **Project-GC** (bez Lab keší a Locationless, jen
  nálezy zalogované na geocaching.com) nebo **Stator** (přesnější
  výpočet, včetně Lab keší, bez Locationless),
- **Střed** – **Domov**, **Souřadnice** (jedno pole, formát je šedým
  textem přímo v poli, třeba `N50°03.253 E14°23.399`) nebo **Keš
  (kód)** – výchozí bod keše, třeba `GC4PCQB`; keš musí být načtená.
  Kliknutím do pole Souřadnice nebo Keš (kód) se vybere příslušná
  volba. Domov nastavíte kliknutím na mapu a **Soubor > Jsem doma…**,
- **Oblast** – **Bez omezení**, **Česká republika** nebo **Praha
  a okolí**,
- **Nálezy** – **Ze zapnutých zdrojů** nebo **Ze všech zdrojů**; volba
  se ukládá, ale výpočet zatím neovlivní.

U matice D/T se nastavuje jen název, nálezy a **Kolikrát splnit** (1 až
9). Kolikrát splnit platí hned, bez Uložit změny.

Když challenge nejde spočítat, popup řekne proč, třeba že keš středu
není v načtených datech nebo že není nastavený domov, a co s tím.
