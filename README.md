# Návrh rozvaděče pro rodinný dům 4+kk

Ročníkový projekt, školní rok 2026/2027, 1. pololetí

**Autor:** Daniel Poláček ([polignads](https://github.com/polignads))  
**Členové týmu:** projekt zpracovávám sám, s návrhem i dokumentací mi pomáhá AI asistent Claude, hlavně kvůli rychlosti a usnadnění práce ([kde přesně](#12-moje-práce-poděkování-a-použité-nástroje))  
**Zadání předmětu:** [ZADANI.md](ZADANI.md)

> [!WARNING]
> **Rozpracovaný návrh.** Návrh ještě není hotový ani celý zkontrolovaný. Musíme ještě ověřit jeho správnost a počítáme s dalšími změnami. Můžou v něm být další chyby, ke kterým jsme se zatím nedostali nebo které vznikly při opravování těch předchozích. Není to podklad pro skutečnou montáž.

## Obsah

1. [Cíl projektu](#1-cíl-projektu)
2. [Zadání a bonusové úkoly](#2-zadání-a-bonusové-úkoly)
3. [Popis domu](#3-popis-domu)
4. [Současný stav](#4-současný-stav)
5. [Schéma rozvaděče](#5-schéma-rozvaděče)
6. [Seznam okruhů](#6-seznam-okruhů)
7. [Ostatní přístroje](#7-ostatní-přístroje)
8. [Výpočty](#8-výpočty)
9. [Zdůvodnění vybraných řešení](#9-zdůvodnění-vybraných-řešení)
10. [Chyby a změny během návrhu](#10-chyby-a-změny-během-návrhu)
11. [Další postup](#11-další-postup)
12. [Moje práce, poděkování a použité nástroje](#12-moje-práce-poděkování-a-použité-nástroje)
13. [Citace](#13-citace)

## 1. Cíl projektu

Cílem je navrhnout hlavní domovní rozvaděč (RH) pro přízemní rodinný dům 4+kk a zpracovat ho v programu Schrack Design. Projekt vychází z bonusového úkolu Schrack Technik pro studenty, ročník 2027 [12].

Hotový návrh má obsahovat:

- seznam okruhů s jištěním, chrániči, kabely a rozdělením do fází,
- výpočty, které jištění a průřezy kabelů ověřují,
- konkrétní přístroje Schrack s objednacími čísly,
- jednopólové a třípólové schéma, čelní pohled a kontrolu oteplení ze Schrack Designu,
- zdůvodnění zapojení,
- finální dokumentaci v PDF.

Jde o návrh na papíře a v programu, rozvaděč se v rámci projektu nestaví.

## 2. Zadání a bonusové úkoly

Úkolem je navrhnout střídavý rozvaděč pro rodinný dům 4+kk a odevzdat k němu dokumentaci ze Schrack Designu v PDF [12]. Celkem jde získat 14 bodů, z toho 7 za povinné části a 7 za bonusy.

### Povinné části

| Část | Body | Stav |
| --- | ---: | --- |
| Úvodní stránka | 1 | zbývá, Schrack Design |
| Poznámka s popisem projektu | 1 | zbývá, podklady jsou v této dokumentaci |
| Pozice s poznámkami | 1 | zbývá, Schrack Design |
| Čelní pohled | 1 | zbývá, Schrack Design |
| Jednopólové nebo třípólové schéma | 1 | zatím jen přehledové, finální bude ze Schrack Designu |
| Protokol o výpočtu oteplení | 1 | zbývá, Schrack Design |
| Popis vývodů včetně kabelů | 1 | rozpracováno v [seznamu okruhů](#6-seznam-okruhů) |

### Bonusové úkoly

Všechny bonusy jsou v návrhu rozpracované a po několika úpravách. Ještě je potřeba zkontrolovat jejich správnost a zakreslit je do finálního schématu.

| Bonus | Body | Jak je řešený |
| --- | ---: | --- |
| Zásuvkové obvody | 1 | FA6–FA13, FA17–FA21: B16, CYKY-J 3×2,5, chránič 30 mA, velké spotřebiče mají vlastní okruh |
| Světelné obvody | 1 | FA1–FA5: 5 okruhů, B10, CYKY-J 3×1,5, každý má vlastní jističochránič |
| Tepelné čerpadlo | 1 | FA25–FA27: venkovní jednotka, hydrobox a záložní těleso zvlášť, společný chránič RCD4 |
| Bojler na HDO | 1 | FA22: signál HDO spíná stykač KM1, bojler topí jen v nízkém tarifu |
| Čerpadlo v nádrži na dešťovou vodu s hlídáním hladiny | 2 | FA23, FA24: hladinové relé KF1 ovládá stykač KM2, přepínač RUČ–0–AUT, signálky chodu a poruchy, ochrana před chodem nasucho |
| Vlastní rozšíření nad rámec zadání | 1 | viz níže |

Jako **vlastní rozšíření** jsou v návrhu navíc:

- podružné rozvaděče dílny RD1 (FA34), pergoly RP1 (FA35) a bazénu RB1 (FA36),
- klimatizace (FA29) a rekuperace (FA30),
- venkovní žaluzie na KNX s meteostanicí (FA31–FA33),
- odlehčovací relé KF2, které při přetížení postupně odpíná zátěž.

## 3. Popis domu

| Část | Popis |
| --- | --- |
| Dům | přízemní zděná novostavba 4+kk, cca 120 m² |
| Síť | TN-C-S, 3×400/230 V, sazba D57d s HDO |
| Hlavní jistič | 3×50 A, char. B, v elektroměrovém rozvaděči (ER) na hranici pozemku |
| Umístění RH | technická místnost, nástěnný na omítku |
| Vytápění | tepelné čerpadlo Daikin Altherma 3 R 6 kW, podlahové topení |
| Teplá voda | samostatný bojler 200 l, 2 kW, spínaný přes HDO |
| Chlazení | multisplit Daikin 4MXM68A9, 4 vnitřní jednotky |
| Větrání | rekuperace Zehnder ComfoAir Q350 |
| Stínění | 7 motorů Somfy J4 WT, ovládání KNX a meteostanice |
| Venku | terasa, čerpadlo dešťové vody, dílna, pergola a bazén, každé s vlastním podružným rozvaděčem |

## 4. Současný stav

```mermaid
flowchart LR
    A[Popis domu<br/>a spotřebičů] --> B[Rozdělení<br/>na okruhy]
    B --> C[Jističe, chrániče,<br/>kabely, fáze]
    C --> D[Výpočty]
    D --> K[Ověření správnosti<br/>a další změny]
    K -. opravy .-> C
    D --> E[Převod přístrojů<br/>na označení Schrack]
    K --> F
    E --> F[Schrack Design:<br/>schémata, skříň,<br/>oteplení]
    F --> G[Celková kontrola<br/>a finální PDF]
    G --> H[Video pro<br/>2. pololetí]
    classDef verze fill:#dbe8f6,stroke:#1f5f99,color:#12293f
    classDef dalsi fill:#fde9c8,stroke:#c77b12,color:#4a2d04
    classDef pozdeji fill:#eceff1,stroke:#78858f,color:#26323a
    class A,B,C,D,K verze
    class E dalsi
    class F,G,H pozdeji
```

Modře je část, na které se pracuje: prošla už několika úpravami, ale ještě se kontroluje a mění. Oranžově je další krok a šedě to, co zbývá.

**Návrh už prošel několika verzemi, pořád je ale rozpracovaný a žádná jeho část zatím není konečná.** Co se během nich měnilo, je v kapitole [Chyby a změny během návrhu](#10-chyby-a-změny-během-návrhu). Ještě musíme zajistit, aby byl správně. Okruhy, přístroje, kabely i výpočty se ještě můžou změnit, hlavně po kontrole správnosti a po převodu na přístroje Schrack.

| Část | Stav |
| --- | --- |
| Popis domu a výběr hlavních spotřebičů | po několika úpravách, čeká na další kontrolu |
| Rozdělení na okruhy, 36 jištěných vývodů FA1–FA36 | po několika úpravách, čeká na další kontrolu |
| Návrh jističů, chráničů a kabelů | po několika úpravách, zatím obecné označení přístrojů |
| Rozdělení do fází a výpočet hlavního jističe | po několika úpravách, čeká na další kontrolu |
| Bonusové úkoly | rozpracované, čekají na kontrolu a zakreslení |
| Podrobný výpočet trouby, indukce, klimatizace a rekuperace | po několika úpravách, čeká na další kontrolu |
| Převod na přístroje Schrack | **další krok** |
| Schémata, skříň a oteplení ve Schrack Designu | zbývá |
| Ověření správnosti a opravy | průběžně, celková kontrola zbývá |
| Finální dokumentace v PDF | zbývá |

## 5. Schéma rozvaděče

Schéma níže je zatím jen **přehledové a jednopólové**: jedna čára znamená celé vedení, tedy všechny fáze, N i PE dohromady. Je z něj vidět, co je za čím zapojené, ale ne jednotlivé vodiče. Finální schéma bude **třípólové** ze Schrack Designu a budou v něm zvlášť nakreslené L1, L2, L3, N a PE i ovládací obvody.

![Jednopólové přehledové schéma rozvaděče RH](obrazky/schema-prehled.png)

*Obr. 1: Zjednodušené jednopólové přehledové schéma, vlastní zpracování. [Verze v SVG](obrazky/schema-prehled.svg) jde zvětšit bez ztráty kvality.*

Přívod z ER jde kabelem CYKY-J 5×16 na hlavní vypínač Q1. Hned za ním je přepěťová ochrana FV1 a pak se rozvaděč dělí na čtyři části:

- **Jističochrániče** pro světla, lednici, klimatizaci a rekuperaci. Každý okruh má vlastní chránič, takže porucha na jednom nevypne ostatní.
- **RCD1–RCD3** pro pokoje, kuchyň, koupelnu a technickou místnost.
- **RCD4** zvlášť pro tepelné čerpadlo.
- **Vývody pro podružné rozvaděče** dílny (RD1), pergoly (RP1) a bazénu (RB1). V hlavním rozvaděči mají jen jistič, chrániče jsou až v nich.

## 6. Seznam okruhů

Všechny chrániče mají 30 mA a typ A. „Vlastní“ znamená jističochránič.

### Světla

| Ozn. | Okruh | Jistič | Fáze | Chránič | Kabel |
| --- | --- | --- | --- | --- | --- |
| FA1 | Zádveří, chodba, WC | 1P+N B10 | L1 | vlastní | CYKY-J 3×1,5 |
| FA2 | Obývák a kuchyňský kout | 1P+N B10 | L2 | vlastní | CYKY-J 3×1,5 |
| FA3 | Ložnice, pokoj 1, pokoj 2 | 1P+N B10 | L3 | vlastní | CYKY-J 3×1,5 |
| FA4 | Koupelna, technická místnost | 1P+N B10 | L1 | vlastní | CYKY-J 3×1,5 |
| FA5 | Venkovní osvětlení | 1P+N B10 | L2 | vlastní | CYKY-J 3×1,5 |

### Zásuvky v pokojích a kuchyň

| Ozn. | Okruh | Jistič | Fáze | Chránič | Kabel |
| --- | --- | --- | --- | --- | --- |
| FA6 | Zásuvky obývák | 1P B16 | L3 | RCD1 | CYKY-J 3×2,5 |
| FA7 | Zásuvky ložnice | 1P B16 | L1 | RCD1 | CYKY-J 3×2,5 |
| FA8 | Zásuvky pokoj 1 | 1P B16 | L2 | RCD1 | CYKY-J 3×2,5 |
| FA9 | Zásuvky pokoj 2 | 1P B16 | L3 | RCD1 | CYKY-J 3×2,5 |
| FA10 | Zásuvky chodba, zádveří | 1P B16 | L1 | RCD1 | CYKY-J 3×2,5 |
| FA11 | Kuchyňská linka 1 | 1P B16 | L2 | RCD2 | CYKY-J 3×2,5 |
| FA12 | Kuchyňská linka 2 | 1P B16 | L3 | RCD2 | CYKY-J 3×2,5 |
| FA13 | Myčka | 1P B16 | L1 | RCD2 | CYKY-J 3×2,5 |
| FA14 | Lednice | 1P+N B16, provedení G | L2 | vlastní | CYKY-J 3×2,5 |
| FA15 | Trouba | 1P B16 | L3 | RCD2 | CYKY-J 3×2,5 |
| FA16 | Indukční deska | 3P B20 | L1–L3 | RCD2 | CYKY-J 5×4 |

### Koupelna, technická místnost a venek

| Ozn. | Okruh | Jistič | Fáze | Chránič | Kabel |
| --- | --- | --- | --- | --- | --- |
| FA17 | Zásuvky koupelna | 1P B16 | L1 | RCD3 | CYKY-J 3×2,5 |
| FA18 | Pračka | 1P B16 | L2 | RCD3 | CYKY-J 3×2,5 |
| FA19 | Sušička | 1P B16 | L3 | RCD3 | CYKY-J 3×2,5 |
| FA20 | Zásuvky technická místnost | 1P B16 | L1 | RCD3 | CYKY-J 3×2,5 |
| FA21 | Zásuvky terasa | 1P B16 | L2 | RCD3 | CYKY-J 3×2,5 |
| FA22 | Bojler, přes stykač KM1 | 1P B16 | L3 | RCD3 | CYKY-J 3×2,5 |
| FA23 | Čerpadlo dešťové vody, přes KM2 | 1P C10 | L2 | RCD3 | CYKY-J 3×2,5 |
| FA24 | Hlídání hladiny | 1P B6 | L2 | RCD3 | JYTY 4×1 k sondám |
| FA28 | Router, datový rozvaděč | 1P B10 | L3 | RCD3 | CYKY-J 3×2,5 |

### Technologie, dílna a podružné rozvaděče

| Ozn. | Okruh | Jistič | Fáze | Chránič | Kabel |
| --- | --- | --- | --- | --- | --- |
| FA25 | Tepelné čerpadlo, venkovní jednotka | 1P C16 | L1 | RCD4 | CYKY-J 3×2,5 |
| FA26 | Tepelné čerpadlo, hydrobox | 1P B10 | L2 | RCD4 | CYKY-J 3×1,5 |
| FA27 | Záložní topné těleso, přes KM3 | 4P C20 | L1–L3 | RCD4 | CYKY-J 5×2,5 |
| FA29 | Klimatizace | 1P+N B20 | L1 | vlastní | CYKY-J 3×4 |
| FA30 | Rekuperace | 1P+N B16 | L2 | vlastní | CYKY-J 3×2,5 |
| FA31 | Žaluzie 1 (obývák, kuchyň) | 1P B10 | L2 | RCD1 | CYKY-J 3×1,5 |
| FA32 | Žaluzie 2 (pokoje, koupelna) | 1P B10 | L3 | RCD1 | CYKY-J 3×1,5 |
| FA33 | Zdroj KNX a meteostanice | 1P B6 | L3 | RCD1 | CYKY-J 3×1,5 |
| FA34 | Rozvaděč dílny RD1 | 4P C16 | L1–L3 | v RD1 | CYKY-J 5×2,5 |
| FA35 | Rozvaděč pergoly RP1 | 3P C25 | L1–L3 | v RP1 | CYKY-J 5×6 |
| FA36 | Rozvaděč bazénu RB1 | 3P C32 | L1–L3 | v RB1 | CYKY-J 5×10 |

## 7. Ostatní přístroje

| Ozn. | Přístroj | Parametry | Funkce |
| --- | --- | --- | --- |
| Q1 | Hlavní vypínač | 3P 63 A | odpojení celého rozvaděče |
| FV1 | Svodič přepětí | T1+T2, 3+NPE | ochrana proti přepětí |
| RCD1–RCD3 | Proudové chrániče | 4P 63 A / 30 mA, typ A | pokoje, kuchyň, koupelna a technická místnost |
| RCD4 | Proudový chránič | 4P 40 A / 30 mA, typ A | tepelné čerpadlo |
| KM1, KM2 | Instalační stykače | 25 A, 2 NO | bojler na HDO, čerpadlo dešťové vody |
| KM3 | Instalační stykač | 25 A, 4 NO | záložní topné těleso, blokace HDO |
| KA1 | Pomocné relé | cívka 230 V | předání signálu HDO |
| KF1 | Hladinové relé | 3 sondy | ochrana čerpadla před chodem nasucho |
| KF2 | Odlehčovací relé | 3 fáze, jištění 1P B6 | při přetížení postupně odpíná topné těleso, bojler a bazénové tepelné čerpadlo |
| SA1, HL1, HL2 | Přepínač a signálky | RUČ–0–AUT, 230 V | ovládání a stav čerpadla |
| – | Žaluziové aktory KNX, 4 ks | 2 kanály, 6 A, 4 moduly | ovládání 7 motorů |

## 8. Výpočty

### Jištění vybraných okruhů

Kontroluje se jištění proti přetížení (I<sub>b</sub> ≤ I<sub>n</sub> ≤ I<sub>z</sub>′), úbytek napětí do 3 % a impedance poruchové smyčky.

| Veličina | FA15 trouba | FA16 indukce | FA29 klimatizace | FA30 rekuperace |
| --- | ---: | ---: | ---: | ---: |
| Výpočtový proud I<sub>b</sub> [A] | 15,2 | 16,0 | 19,8 | 10,0 |
| Jistič I<sub>n</sub> [A] | 16 | 20 | 20 | 16 |
| Průřez S [mm²] | 2,5 | 4 | 4 | 2,5 |
| Dovolený proud I<sub>z</sub> [A] | 27 | 32 | 36 | 27 |
| Po korekci na seskupení (×0,7) I<sub>z</sub>′ [A] | 18,9 | 22,4 | 25,2 | 18,9 |
| Délka vedení [m] | 12 | 12 | 15 | 15 |
| Úbytek napětí [%] | 1,43 | 0,94 | 1,45 | 1,17 |
| Impedance smyčky Z<sub>s</sub> [Ω] | 0,76 | 0,66 | 0,70 | 0,82 |
| Nejvyšší dovolená Z<sub>s</sub> [Ω] | 2,88 | 2,30 | 2,30 | 2,88 |
| **Výsledek** | **vyhovuje** | **vyhovuje** | **vyhovuje** | **vyhovuje** |

Příklad pro troubu:

```math
I_b = \frac{P}{U_0} = \frac{3500}{230} = 15{,}22\ \mathrm{A}
```

```math
\Delta U = \frac{2 \cdot \rho \cdot L \cdot I_b}{S} = \frac{2 \cdot 0{,}0225 \cdot 12 \cdot 15{,}22}{2{,}5} = 3{,}29\ \mathrm{V} \approx 1{,}43\ \%
```

Délky vedení a impedance sítě před rozvaděčem (0,5 Ω) jsou předpoklad. Skutečnou impedanci by ověřilo měření při výchozí revizi.

### Hlavní jistič

Výpočtový proud vychází ze součtu příkonů vynásobených soudobostí, pro běžnou domácnost se počítá 11 kW podle ČSN 33 2130 ed. 4 [8].

| | Zima | Léto |
| --- | ---: | ---: |
| Výpočtový příkon P<sub>p</sub> [kW] | 24,4 | 26,5 |
| Výpočtový proud I<sub>p</sub> při cos φ = 0,9 [A] | 39,1 | 42,5 |
| Nejzatíženější fáze při cos φ = 1 [A] | 41,1 | 40,8 |
| Nejzatíženější fáze při cos φ = 0,9 [A] | 45,7 | 45,3 |
| Po odlehčení KF2 při cos φ = 1 / 0,9 [A] | 36,8 / 40,9 | 38,5 / 42,8 |
| Rezerva proti 50 A v horším případě, bez odlehčení | 9 % | 9 % |

![Graf zatížení fází](obrazky/zatizeni-fazi.png)

*Obr. 2: Zatížení fází v zimě a v létě bez odlehčovacího relé při cos φ = 1, vlastní zpracování.*

Skutečný účiník bude někde mezi oběma hodnotami, protože topné spotřebiče mají cos φ blízko 1 a motory nižší. Jistič 3×50 A vyhovuje v obou případech i bez odlehčovacího relé. Jistič 3×40 A by při cos φ = 0,9 nestačil ani s ním, proto zůstává 50 A.

## 9. Zdůvodnění vybraných řešení

**Tepelné čerpadlo (FA25).** Venkovní jednotka ERGA06EAV3A spadá v návodu výrobce do sloupce ERGA04~08E▲V3A▼, kde ▲ zastupuje písmeno. Výrobce pro ni uvádí proud 15,9 A, pojistku 16 A, kabel aspoň 3×2,5 mm² a chránič 30 mA bez zpoždění [1]. Doporučených 16 A potvrzuje i produktová tabulka [2]. Proto je navržený jistič C16, kabel CYKY-J 3×2,5 a samostatný chránič RCD4. Charakteristika C je kvůli rozběhu.

![Tabulka z návodu Daikin](obrazky/daikin-erga-jisteni.png)

*Obr. 3: Požadavky na připojení venkovní jednotky. Převzato z [1], s. 10.*

**Chrániče 63 A místo 40 A.** Na nejzatíženější fázi je za RCD1 a RCD3 součet jističů 48 A a za RCD2 52 A. Hlavní jistič 50 A by 40A chránič před přetížením neochránil, proto mají RCD1–RCD3 63 A.

**Lednice (FA14).** Má vlastní jističochránič v provedení G se zpožděním 10 ms [3]. Nevypne ji porucha na jiném okruhu a lépe odolá krátkým rušivým impulzům.

**Indukční deska (FA16).** Deska bere až 16 A na fázi, takže B16 by byl zatížený na 100 %. B20 s kabelem 5×4 nechává rezervu.

**Klimatizace (FA29).** Výrobce doporučuje jistič 20 A [4] a v elektrických datech uvádí nejvýše 19,81 A [5]. Je na L1 spolu s tepelným čerpadlem, protože čerpadlo slouží jen k topení a v létě neběží.

**Rekuperace (FA30).** Výrobce uvádí nejvýše 1850 W a 10 A včetně předehřevu [9]. Jistič B16 a kabel 3×2,5 jsou náš návrh.

**HDO.** Podle podmínek ČEZ Distribuce nemusí být pohon kompresoru tepelného čerpadla blokovaný [6]. HDO proto blokuje jen bojler a záložní topné těleso.

**Dílna, pergola a bazén (FA34–FA36).** V hlavním rozvaděči mají jen samostatný jistič bez chrániče. Chrániče 30 mA budou až v podružných rozvaděčích RD1, RP1 a RB1, protože pro zásuvky jsou povinné [14]. Porucha v dílně nebo u bazénu tak vypne chránič na místě a ne v domě a dva stejné chrániče za sebou by navíc nebyly selektivní. Přívod k podružnému rozvaděči chrání při poruše jistič, v síti TN se pro rozvodné obvody dovoluje odpojení do 5 s [15].

Aby jistič při poruše vypnul okamžitě (10 · I<sub>n</sub> u charakteristiky C), nesmí být impedance smyčky na konci přívodu větší než:

| Vývod | Jistič | Kabel | Nejvyšší Z<sub>s</sub> [Ω] | Přibližná nejvyšší délka přívodu [m] |
| --- | --- | --- | ---: | ---: |
| FA34 dílna | C16 | 5×2,5 | 1,44 | 43 |
| FA35 pergola | C25 | 5×6 | 0,92 | 47 |
| FA36 bazén | C32 | 5×10 | 0,72 | 41 |

Délky platí pro předpokládanou impedanci před rozvaděčem 0,5 Ω.

**Žaluzie (FA31, FA32).** Směry nahoru a dolů nesmí být sepnuté současně, mezi nimi musí být pauza aspoň 500 ms a spínat se smí jen mechanickým kontaktem, ne triakem [7]. Proto jsou použité reléové žaluziové aktory [10].

## 10. Chyby a změny během návrhu

Návrh se postupně měnil, protože jsme při kontrole nacházeli chyby nebo přidávali další spotřebiče.

| Na co jsme narazili | Jak jsme to vyřešili |
| --- | --- |
| **Hlavní jistič byl malý.** V jedné z prvních verzí byl 3×40 A, což po přidání dalších spotřebičů nestačí s rozumnou rezervou. | Zvětšený na 3×50 A. Odlehčovací relé KF2 zůstalo jako pojistka. |
| **Přívod a hlavní vypínač se několikrát měnily.** V jedné verzi byl vypínač 80 A, v další přívod jen 5×10. | Po přepočtu je přívod CYKY-J 5×16 a vypínač 63 A. |
| **Příkon domu se původně počítal po skupinách okruhů.** | Výpočet jsme předělali podle ČSN 33 2130 ed. 4: 11 kW na běžnou domácnost a k tomu velké spotřebiče zvlášť pro zimu a léto. |
| **Chrániče 40 A by za hlavním jističem 50 A nestačily**, jistič by je před přetížením neochránil. | RCD1–RCD3 mají 63 A. |
| **Indukční deska měla jistič 16 A**, který by jel na 100 %. | Jistič B20 a kabel 5×4. |
| **Lednici by mohla vypnout porucha na jiném okruhu.** | Dostala vlastní jističochránič v provedení G. |
| **Přesný typ tepelného čerpadla v tabulce návodu není.** Výrobce píše místo části označení zástupné znaky ▲ a ▼. | Správný sloupec jsme určili podle označení a ověřili v produktové tabulce výrobce. |
| **Nebylo jasné, co znamená MCA 15,9 A** u tepelného čerpadla. | MCA je minimální proudová zatížitelnost, na kterou se dimenzuje přívod. Stejnou hodnotu uvádí výrobce jako nejvyšší provozní proud při topení [13]. Jmenovitý příkon je jen 1,24 kW, tedy asi 5,4 A. Jištění 16 A platí. |
| **Co všechno má HDO u tepelného čerpadla blokovat.** Pohon kompresoru blokovaný být nemusí [6]. | HDO blokuje jen bojler a záložní topné těleso. |
| **Dílna měla chránič už v hlavním rozvaděči.** Porucha v dílně by vypínala chránič v domě. | V hlavním rozvaděči zůstal jen jistič FA34 a chránič se přesunul do rozvaděče dílny RD1. Stejně to mají pergola a bazén. |
| **Při přidávání a mazání okruhů se posouvalo číslování.** | Okruhy jsou přečíslované na souvislou řadu FA1–FA36. |
| **Zatížení fází se počítalo jen s cos φ = 1**, i když celkový proud s 0,9. | Doplněný je i horší případ. Jistič 50 A vyhovuje, ale rezerva je menší, asi 9 %. |
| **Kabel záložního tělesa FA27 nevychází** při společném uložení s dalšími kabely. Našli jsme to až při psaní této dokumentace. | Zatím otevřené, viz [další postup](#11-další-postup). |

Návrh ještě není celý zkontrolovaný, takže tenhle seznam nemusí být konečný.

## 11. Další postup

**Dalším krokem je převedení modulových přístrojů do označení Schrack.** Každý jistič, chránič, jističochránič, stykač a svodič, který je teď popsaný obecně (například „1P B16“), dostane konkrétní typ a objednací číslo z katalogu Schrack Technik.

**Potom bude návrh pokračovat v programu Schrack Design**, který podle příručky umí návrh čelního pohledu, jednopólové i třípólové schéma, kontrolu oteplení a export kusovníku [11]:

1. vložení přístrojů Schrack do projektu,
2. rozmístění na DIN lišty a volba skříně podle počtu modulů a s rezervou,
3. jednopólové a třípólové schéma včetně ovládání HDO, čerpadla a odlehčovacího relé,
4. kontrola oteplení rozvaděče,
5. export kusovníku a výkresů,
6. celková kontrola návrhu a oprava nalezených chyb,
7. závěrečné zdůvodnění zapojení,
8. **převedení hotové dokumentace do finálního PDF**, ve kterém se bonusový úkol odevzdává,
9. video pro 2. pololetí.

Při převodu je potřeba ještě dořešit:

- **FA27:** při stejné korekci na seskupení jako u ostatních okruhů (×0,7) vychází kabelu 5×2,5 dovolený proud jen 16,8 A, což je méně než jistič 20 A. Buď se trasa povede samostatně, nebo se průřez zvětší na 5×4 (22,4 A).
- Jestli má Schrack jističochrániče ve zpožděném provedení pro FA14 a v provedení odolném proti rušení od invertoru pro FA29.
- Podrobný výpočet zatím mají jen FA15, FA16, FA29 a FA30, ostatní okruhy ještě zbývá spočítat.
- **Ovládání HDO:** podle ČEZ Distribuce musí být cívky stykačů na stejné fázi, jištěné a napájené z místa před proudovým chráničem [6]. V návrhu ještě není rozkreslené, odkud se cívky KM1 a KM3 napájejí.
- **Podružné rozvaděče RD1, RP1 a RB1:** navrhnout jejich zapojení včetně chráničů 30 mA a určit skutečné délky přívodů. U dílny jistič C16 v hlavním rozvaděči nebude selektivní s jističi 16 A v RD1, takže je potřeba rozhodnout, jestli přívod nezesílit.
- Konkrétní typ zdroje KNX.

## 12. Moje práce, poděkování a použité nástroje

### Co jsem dělal já

- **Nápady a zapojení.** Vymyslel jsem, co v domě bude a jak to má být zapojené. Vycházel jsem z vlastních znalostí a z praxe.
- **Celé rozšíření nad rámec zadání.** Moje jsou pergola, bazén, dílna, klimatizace, rekuperace, žaluzie na KNX i odlehčovací relé.
- **Zadávání práce.** Určoval jsem postup a Claudovi jsem dával konkrétní úkoly, co má zpracovat, dohledat nebo předělat.
- **Kontrola.** Průběžně jsem procházel výpočty, zapojení, zvolené přístroje, kabely i dokumentaci.
- **Hledání a opravování chyb.** Přicházel jsem na chyby a Clauda opravoval. Například chránič pro dílnu byl původně v hlavním rozvaděči. Rozhodl jsem, že tam bude jen samostatný jistič a chránič až v rozvaděči dílny, stejně jako u bazénu. Další změny jsou v kapitole [Chyby a změny během návrhu](#10-chyby-a-změny-během-návrhu).
- **Konečná rozhodnutí.** Co v návrhu zůstane a co se změní, rozhoduju já.

**V další části budu pracovat už úplně sám.** Ve Schrack Designu nakreslím schémata, rozmístím přístroje, vyberu skříň a zkontroluju oteplení.

### S čím mi pomáhal Claude

S projektem mi pomáhá **Claude (Anthropic)**, AI asistent. Používám ho hlavně kvůli rychlosti a usnadnění práce, aby za mě udělal zdlouhavé části, jako je vypisování názvů, parametrů a tabulek. Podle mých zadání pomáhal s tímhle:

- rozdělení domu na okruhy a návrh jističů, chráničů a kabelů,
- vyhledání návodů a technických dat výrobců,
- výpočty jištění, úbytků napětí, zatížení fází a hlavního jističe,
- hledání chyb a úpravy návrhu,
- vedení tabulky s okruhy, přístroji a zdroji,
- nakreslení přehledového schématu a grafu,
- sepsání této dokumentace.

### Další nástroje

- **Schrack Design** (Schrack Technik): program pro další část návrhu.
- **GitHub**: verzování dokumentace.

## 13. Citace

[1] DAIKIN EUROPE N.V. *Instalační návod: Daikin Altherma 3 R, ERGA04~08E*. Online. 4P629079-1F. 2026-05. Dostupné z: [daikin.eu](https://www.daikin.eu/content/dam/document-library/installation-manuals/heat/air-to-water-heat-pump-low-temperature/erga-ev/ERGA-EV(H).ERGA-EVH7.ERGA04-08EVA_Installation%20manual_4PCS629079-1F_Czech.pdf). [cit. 2026-12-17].

[2] DAIKIN EUROPE N.V. *ERGA04-08EVA: product table*. Online. Dostupné z: https://www.daikin.eu/en_us/products/product.table.html/erga04-08eva.html. [cit. 2026-12-17].

[3] BREZOVSKÝ, Petr a SUCHOMEL, Zdeněk. *Bezpečné elektroinstalace rodinných domů*. Online. OEZ s.r.o. Dostupné z: [oez.cz](https://www.oez.cz/files/editor_source/PDF-ke-stazeni/Aktuality-clanky/Bezpe%C4%8Dn%C3%A9%20elektroinstalace%20rodinn%C3%BDch%20dom%C5%AF.pdf). [cit. 2026-12-17].

[4] DAIKIN EUROPE N.V. *Installer reference guide: R32 Split series 2MXM-A, 3MXM-A, 4MXM-A, 5MXM-A*. Online. 4P600463-5F. 2022-05. Dostupné z: [daikin.cz](https://www.daikin.cz/content/dam/document-library/Installer-reference-guide/ac/split/2MXM68A_3MXM-A_4MXM-A_5MXM-A_Installer%20reference%20guide_4PEN600463-5F_English.pdf). [cit. 2026-12-17].

[5] DAIKIN EUROPE N.V. *Electrical data 2MXM68A, 3MXM-A, 4MXM-A, 5MXM-A*. Online. 3D129421F. Dostupné z: [daikin.es](https://www.daikin.es/content/dam/MDM/TechnicalDrawings/Split/2-5MXM-A/EN/2MXM68A_3MXM-A_4MXM-A_5MXM-A_eldata_3D129421F_EN.pdf). [cit. 2026-12-17].

[6] ČEZ DISTRIBUCE, A.S. *Připojovací podmínky nn: VP_B, Doplňující technické informace ke schématům zapojení*. Online. Platnost od 2025-02-01. Dostupné z: https://www.cezdistribuce.cz/file/edee/distribuce/ppnn/vp_b.pdf. [cit. 2026-12-17].

[7] SOMFY. *J4 WT Protect: zkrácený návod k instalaci*. Online. Ref. 5133947A. Dostupné z: [isotra.cz](https://www.isotra.cz/s-doc/3/1007093/639089206577633333/SOMFY-J4-WT-Protect-motor-zkraceny.pdf). [cit. 2026-12-17].

[8] *ČSN 33 2130 ed. 4: Elektrické instalace nízkého napětí – Vnitřní elektrické rozvody*. 2024-12. Informace o normě online, TZB-info. Dostupné z: https://www.tzb-info.cz/normy/csn-33-2130-ed-4-2024-12. [cit. 2026-12-17].

[9] ZEHNDER. *ComfoAir Q: Installer manual*. Online. Dostupné z: [cdn.shopify.com](https://cdn.shopify.com/s/files/1/0061/1945/6856/files/comfoair_q_installer_manual.pdf). [cit. 2026-12-17].

[10] ABB. *Člen akční žaluziový, 2násobný, řadový*. Online. 2CDG110129R0011. Dostupné z: [nizke-napeti.cz.abb.com](https://nizke-napeti.cz.abb.com/clen-akcni-zaluziovy-radovy-18057/clen-akcni-zaluziovy-2nasobny-radovy-2cdg110129r0011?mime=pdf). [cit. 2026-12-17].

[11] SCHRACK TECHNIK. *Návod se zaměřením na Schrack Design*. Online. 2026. Dostupné z: https://www.schrack.cz/fileadmin/f/cz/Bilder/SCHRACK_DESIGN/prirucka_SD_06_26__1_.pdf. [cit. 2026-12-17].

[12] SCHRACK TECHNIK. *Bonusový úkol 2027: zadání*. Online. Dostupné z: https://www.schrack.cz/fileadmin/f/cz/SCHRACK_BU_ZADANI_2027.pdf. [cit. 2026-12-17].

[13] DAIKIN EUROPE N.V. *Daikin Altherma low temperature split ERGA04-08EVA: Technical Data*. Online. EEDEN23. Dostupné z: [oceanairuk.com](https://www.oceanairuk.com/cdn/shop/files/ERGA04-08EVA_Data_Book_EEDEN23_English_ERGA06EVA.pdf). [cit. 2026-12-17].

[14] SCHNEIDER ELECTRIC. *Proudové chrániče*. Online. 2021-06-16. Dostupné z: [se.com](https://www.se.com/cz/cs/about-us/newsroom/news/press-releases/proudov%C3%A9-chr%C3%A1ni%C4%8De-634975ff7bb43f4a620b1a47). [cit. 2026-12-17].

[15] ZÁPADOČESKÁ UNIVERZITA V PLZNI, FAKULTA ELEKTROTECHNICKÁ. *Sítě nn v rozvodech nn*. Online. Studijní podklady. Dostupné z: [pir.fel.zcu.cz](https://pir.fel.zcu.cz/PIR%20podklady%20pro%20kombinovan%e9%20studium/site01.doc). [cit. 2026-12-17].

### Doporučená literatura

- ČSN 33 2000-4-41 ed. 3: Ochrana před úrazem elektrickým proudem.
- ČSN 33 2000-4-43 ed. 2: Ochrana před nadproudy.
- ČSN 33 2000-5-52 ed. 2: Výběr a stavba elektrických zařízení – Elektrická vedení.
- ČSN 33 2000-7-701: Prostory s vanou nebo sprchou (od června 2025 platí ed. 3, souběžně ed. 2).
- ČSN 33 2000-7-702: Plavecké bazény a fontány.
