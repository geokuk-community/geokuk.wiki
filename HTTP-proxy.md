Ve firmě nebo ve škole často nejde na internet přímo, jen přes HTTP
proxy. GeoKuk nemá vlastní nastavení proxy. Mapy, offline mapy, hledání
adres i kontrolu aktualizací stahuje přes Javu, a ta proxy použije podle
svých parametrů.
Stejně stahuje i seznam
[[turistických známek|Turistické-známky]].

## Windows (zip s programem)

GeoKuk spuštěný zástupcem `GeoKuk.lnk` nebo souborem
`GeoKuk-prvni-spusteni.cmd` používá **proxy nastavenou ve Windows**
(Nastavení > Síť a internet > Proxy). Pokud v ní je proxy zadaná ručně
(adresa a port), nemusíte v GeoKuku nic dělat.

Když mapa přesto nejde (třeba se ve Windows proxy nastavuje
automaticky skriptem), zadejte proxy GeoKuku sami. Parametry Javy
dopsané do zástupce nepomohou: zástupce spouští jen spouštěč
`program\start.jar` a ten pak spustí GeoKuk s vlastními parametry.
Proxy proto zadejte proměnnou prostředí `JAVA_TOOL_OPTIONS`, kterou
Java čte při každém spuštění a kterou od spouštěče převezme i GeoKuk:

1. Ve složce GeoKuk (vedle `GeoKuk-prvni-spusteni.cmd`) vytvořte
   v Poznámkovém bloku soubor `GeoKuk-proxy.cmd`:

   ```bat
   @echo off
   set JAVA_TOOL_OPTIONS=-Dhttp.proxyHost=proxy.firma.cz -Dhttp.proxyPort=8080 -Dhttps.proxyHost=proxy.firma.cz -Dhttps.proxyPort=8080
   start "" "%~dp0program\runtime\bin\javaw.exe" -XX:-UsePerfData -jar "%~dp0program\start.jar" %*
   ```

2. Místo `proxy.firma.cz` a `8080` napište adresu a port proxy. Zjistíte
   je od správce sítě nebo v nastavení proxy ve Windows.
3. GeoKuk spouštějte tímto souborem. Restart po aktualizaci proxy
   zachová.

Proměnnou jde nastavit i natrvalo pro celý účet příkazem `setx
JAVA_TOOL_OPTIONS "..."`, pak ji ale dostanou všechny programy v Javě.

## Linux a macOS

Parametry dejte přímo do příkazu, kterým GeoKuk spouštíte:

```sh
java -Dhttp.proxyHost=proxy.firma.cz -Dhttp.proxyPort=8080 -Dhttps.proxyHost=proxy.firma.cz -Dhttps.proxyPort=8080 -jar geokuk.jar
```

Místo adresy jde zkusit `-Djava.net.useSystemProxies=true`, Java pak
převezme proxy ze systému. Jestli ji najde, záleží na systému a na
prostředí plochy.

## Na co nezapomenout

- Zadejte proxy pro `http` i `https`. Většina map, hledání adres
  i aktualizace jdou přes HTTPS a s nastavením jen pro `http` by
  nefungovaly.
- Adresy, na které se má chodit napřímo, dejte do
  `-Dhttp.nonProxyHosts="localhost|*.firma.cz"` (platí pro http i https).
- Jméno a heslo k proxy GeoKuk zadat neumí.
- Zda proxy funguje, poznáte podle mapy: v režimu **Mapy > Online** se
  mají načítat dlaždice. Hlášení na dlaždicích popisuje
  [[Časté potíže|Časté-potíže]].
