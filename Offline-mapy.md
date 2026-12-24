Podklad **Mapy > Offline mapa** (klávesa **V**) kreslí vektorovou mapu
přímo v počítači ze souborů `.map` (formát mapsforge), bez internetu.
Mapy zemí a k nim turistické trasy, vrstevnice a stínování terénu
stáhnete v programu ve **Správci offline map**; nejsnáz poprvé
**Průvodcem nastavením map**. Data jsou z OpenStreetMap,
© přispěvatelé OpenStreetMap, licence
[ODbL](https://www.openstreetmap.org/copyright); atribuci GeoKuk kreslí
v rohu mapy.

Ostatní mapové podklady, cache a práce bez internetu jsou na stránce
[[Mapové podklady a cache|Mapové-podklady-a-cache]].

## Průvodce nastavením map

**Soubor > Průvodce nastavením map…** vás provede ve čtyřech krocích
(**Země**, **Podklad**, **Vrstvy**, **Hotovo**):

1. **Kde budete mapy používat?** Vyberte zemi; **Vybrat víc zemí** dovolí
   vybrat jich víc, pole **Hledat zemi nebo region** najde i region.
2. **Jaká mapa má být základem?** Offline mapa **GeoKuk** (u ní je
   velikost ke stažení), nebo online mapa (třeba ČÚZK topo a ČÚZK
   ortofoto u Česka, OpenStreetMap).
3. **Co ještě přidat do mapy?** Trasy, Vrstevnice a Stínování terénu.
   Vrstevnice a stínování jdou jen s offline mapou.
4. **Hotovo:** souhrn, co se stáhne, kolik to zabere a kolik je volného
   místa na disku, a na jakou mapu se přepne. **Stáhnout a přepnout**
   stáhne, co chybí, a přepne mapu; **Přepnout bez stahování** jen
   přepne (u offline mapy, která ještě není stažená, nejde). Když už
   máte vše stažené, je tu jen **Přepnout**.

Průvodce se při první instalaci otevře sám, jednou. Když má stáhnout
víc než 5 map nebo víc než 10 GB, zeptá se ještě „Opravdu stáhnout …?“.
Stahování běží na pozadí, průběh ukazuje blok **Mapy** ve stavovém
řádku.

![Průvodce nastavením map](obrazky/mapy-pruvodce.png)

## Správce offline map

Správce otevřete v **Mapy > Správce offline map…**, nebo najeďte myší
na blok **Mapy** vpravo dole ve stavovém řádku (otevře se i kliknutím).
Ikona bloku ukazuje stav map, při stahování blok ukazuje procenta
(třeba „Mapy 42 %“).

![Správce offline map](obrazky/mapy-spravce.png)

Nahoře jsou odkazy **Stáhnout vrstvy ke všem staženým mapám** (s
velikostí; stáhne chybějící trasy, vrstevnice a stínování, mapy samotné
ne) a **Otevřít složku map**. Pod nimi jsou tři oddíly:

- **Stažené mapy** – mapy ve složce offline map, i ty stažené odjinud.
  Nadpis oddílu ho sbalí a rozbalí. Regiony stažené země jsou pod ní.
- **Pro toto místo** – mapy, které pokrývají střed zobrazené mapy.
- **Mapy ke stažení** – země a regiony Evropy, Kanárské ostrovy
  a Egypt; země, které mají regiony, se rozbalí šipkou. Mapy mimo Evropu
  jsou pod nadpisem **Mimo Evropu**. Když je map hodně, je nad seznamem
  pole **Hledat zemi nebo region…**.

Najetím myší na řádek se v mapě zvýrazní obrys mapy. Zaškrtávátko
**Ukázat obrysy map** dole kreslí obrysy všech stažených map.

### Stažení mapy a vrstev

Každý řádek má dvě tlačítka s velikostí ke stažení:

- **Stáhnout mapu (606 MB)** – jen mapu,
- **Stáhnout mapu a vrstvy (977 MB)** – mapu, trasy, vrstevnice
  a stínování terénu naráz; když už mapu máte, jmenuje se **Stáhnout
  vrstvy**.

Hotovou část ukazuje šedý text „✔ Mapa stažená“ nebo „✔ Mapa i vrstvy
stažené“. U mapy, pro kterou vrstvy nejsou, je „Vrstvy zatím nejsou“.

Vrstvy jsou i ve sloupcích **T** (trasy), **V** (vrstevnice) a **S**
(stínování terénu): **↓** stáhne jednu vrstvu, ikona ukazuje staženou
vrstvu, novější verzi nebo chybu, **—** znamená, že pro mapu vrstva
není. Bublina řekne podrobnosti (velikost, datum dat). Staženou vrstvu
smažete pravým tlačítkem na její značce (**Smazat trasy**, **Smazat
vrstevnice**, **Smazat stínování terénu**); program ukáže soubory, které
smaže.

Pravým tlačítkem na názvu země otevřete **Vybrat části…**: zaškrtnete,
co se má k zemi stáhnout (Mapa, Trasy, Vrstevnice, Stínování terénu),
a souhrn ukáže počet souborů, velikost a volné místo na disku.

![Vybrat části](obrazky/mapy-vybrat-casti.png)

Pravidla stahování:

- Najednou se stahuje jen jedna mapa; ostatní tlačítka jsou do konce
  stahování šedá a bublina řekne proč.
- Mapu, která se nevejde na disk, stáhnout nejde; bublina tlačítka
  napíše, kolik místa je volné a kolik je potřeba.
- Při stahování je u řádku procento a odhad zbývajícího času. Stahování
  zrušíte odkazem **Zrušit**.
- Přerušené stahování program sám až třikrát zkusí znovu a naváže, kde
  skončilo. Rozpracovanou mapu dokončí tlačítko **Dokončit stažení**,
  nepovedenou **Zkusit znovu**.
- Když dávka (mapa a vrstvy, průvodce) skončí s chybou, ostatní soubory
  se dostahují a nahoře ve správci je souhrn („Staženo …, nepodařilo
  se …“) s odkazy **Zkusit znovu** a **Zavřít**.

Mapy se ukládají do složky offline map, vrstvy do její podsložky
`layers`.

### Aktualizace

Odkaz **Zkontrolovat aktualizace** vedle nadpisu **Stažené mapy** zjistí
na serveru, jestli jsou pro stažené mapy novější data; výsledek je pod
nadpisem („Vše aktuální“, nebo počet map s novějšími daty). Novější
verzi stáhne tlačítko **Aktualizovat mapu**, popřípadě **Aktualizovat
mapu a vrstvy**; novější vrstvu ikona v jejím sloupci.

### Země celá i po regionech

Když máte zemi staženou celou i po regionech, správce to ukáže červeně
(„…: máte staženou celou zemi i regiony (…). Stačí jedno.“) a nabídne
**Smazat regiony**, nebo **Smazat celou zemi**.

Mapu, kterou už nechcete, smažte ze složky map (odkaz **Otevřít složku
map**).

### Přepínače dole

- **Přes mapu:** **Turistické a cyklotrasy** – totéž co v menu Mapy,
  viz [[Mapové podklady a cache|Mapové-podklady-a-cache#přes-mapu-trasy-a-stínovaný-reliéf]].
- **Stínování terénu** – stínování offline mapy ze stažené vrstvy;
  přepínač je tu, jen když je vrstva stažená. Ve výchozím stavu je
  zapnuté.
- **Ukázat obrysy map**.

Vpravo jsou odkazy na **Mapy z jiných webů** (osm.paws.cz,
OpenAndroMaps) a pod seznamem zdroj map (mapsforge, licence ODbL,
© přispěvatelé OpenStreetMap).

## Když pro zobrazené místo chybí mapa

Když je podkladem offline mapa a pro střed zobrazené mapy nemáte
podrobnou mapu, ukáže se v mapě „Pro toto místo nemáte offline mapu.“
a pod tím mapa, která místo pokrývá, s odkazy **Stáhnout mapu (…)**
a **Stáhnout mapu a vrstvy (…)**. U regionu země, ze které nemáte nic
staženého, je nabídnutá i celá země.
Když jsou v záběru i sousední mapy, jsou pod nadpisem „V záběru je i:“
(nejvýš dvě).

![Nabídka stažení mapy](obrazky/mapy-rada-stazeni.png)

## Mapy z jiných webů

Soubory `.map` můžete stáhnout i sami, například z
[osm.paws.cz](https://osm.paws.cz/) (česká a slovenská mapa
s turistickým značením) nebo z [OpenAndroMaps](https://www.openandromaps.org/).

Soubory `.map` dejte do složky `data\offline-mapy` (GeoKuk ji při startu
založí). Jinou složku nastavíte v **Soubor > Umístění souborů...** na
záložce **Mapy**. Více map ve složce, třeba Česko a Slovensko, se kreslí
naráz. Mapu zkopírovanou do složky za běhu GeoKuk sám načte, až se
dokopíruje; dokud se kopíruje, kreslí se ostatní mapy.

Vykreslené dlaždice se ukládají do cache map (`data\cache`), viz
[[Cache map na disku|Mapové-podklady-a-cache#cache-map-na-disku]].

## Téma (vzhled mapy)

Vzhled mapy volíte v **Mapy > Téma offline mapy**. Vestavěná témata:

- **GeoKuk** (výchozí) – přehledné téma pro turistiku; kreslí
  i stažené vrstvy tras,
- **GeoKuk – detail** – totéž a ve větších měřítkách další body pro
  orientaci (třeba posedy, krmelce, ohniště, bunkry); ikony jsou
  z projektu Osmic (CC0),
- **Mapsforge (původní)**, **Osmarender**, **Cyklo (Biker)**
  a **Motorkářské (Motorider)**.

Jiné téma (soubor `.zip` nebo `.xml`, například paws z osm.paws.cz)
stáhněte a dejte do složky offline map neupravené, se souborem licence
od jeho autora; nabídne se pak v témže podmenu pod vestavěnými. Položka
**Jiný soubor…** otevře výběr souboru kdekoli na disku. Některá témata
mají nekomerční licenci (například CC BY-NC-SA) a smějí se používat jen
v souladu s ní; GeoKuk je s programem nedodává. Téma, které se
nepodařilo načíst, je v atribuci mapy označené „(nenačteno)“.

### Vrstvy tématu

U tématu s vrstvami (například paws, Biker, Motorider) zvolíte
v **Mapy > Téma offline mapy > Vrstvy tématu** styl a zapnete nebo
vypnete jednotlivé vrstvy. Ve výchozím stavu jsou zapnuté vrstvy, které
zvolil autor tématu; vrátí je **Obnovit výchozí vrstvy**. Volba se
pamatuje pro každé téma zvlášť. U tématu paws je v menu i **Legenda
tématu…**. Téma bez vrstev má položku šedou.

### Téma do mobilu

Vydání obsahuje téma GeoKuk a GeoKuk – detail i pro aplikace s mapami ve
formátu mapsforge (například c:geo nebo aDrake):

- `GeoKuk-tema.zip` k mapám GeoKuku (mapa a vrstvy ze Správce offline
  map),
- `GeoKuk-tema-PAWS.zip` k mapám s turistickými a cyklotrasami
  v tagech `osmc_*` (například mapy z osm.paws.cz).

Stáhnete je na stránce
[Releases](https://github.com/geokuk-community/geokuk/releases).

## Velikost a ostrost

V **Soubor > Zobrazení programu...**, rámeček **Mapa (platí hned)**,
volíte u offline mapy **Ostrá**, nebo **Rychlejší**. Rychlejší kreslí
dlaždice v menším rozlišení a systém je zvětší; hodí se pro pomalejší
počítač, když Windows zvětšují obrazovku nad 100 %. Tamtéž nastavíte
velikost popisků, symbolů a čar offline mapy (**Mapa (offline):**, 80
až 200 %) a velikost ikon keší (**Ikony keší:**, 1× až 5×). Změna platí
hned.

## Přehledová mapa

Program má v sobě přehledovou mapu světa `prehled-svet-ne.map`
(pevnina, moře, státní hranice a české názvy států; Made with Natural
Earth, volné dílo). Offline mapa tak ukáže
celý svět i bez stažených map, ale jen do zhruba 10. měřítka, na
podrobnějších měřítkách už jen jednobarevná plocha; podrobnosti dodá až
stažená mapa.

Ve Windows (zip) a v `GeoKuk.app` pro macOS ji GeoKuk při startu sám
přidá do výchozí složky `data/offline-mapy` a s novou verzí programu ji
aktualizuje. Při spuštění samotného `geokuk.jar` (Linux) a ve vlastní
složce offline map ji nemáte; soubor můžete zkopírovat ze zipu. Smazat
ji můžete, GeoKuk ji znovu nepřidá.

## Když mapa nejde

Pokud ve složce není žádný soubor `.map`, ukáže se na dlaždici
„Offline mapa: ve složce nejsou soubory .map“ a „Složka: Soubor >
Umístění souborů“. Jediná poškozená mapa se ohlásí jménem souboru
(například „cr.map nejde otevřít“). Je-li poškozená mapa vedle dobré,
kreslí se ta dobrá. Mapu, kterou chvíli nešlo číst, program za půl
minuty zkusí znovu.
