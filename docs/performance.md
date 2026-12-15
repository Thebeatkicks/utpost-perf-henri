# Prestanda – M10

## Metod

Mätningarna kördes mot produktionsbygget i Docker Compose, bakom nginx på http://localhost:3001. Lokalt användes en Lighthouse-körning per sida. CI kör tre gånger per sida. Lighthouse simulerar en mobil med långsamt nät och CPU; tiderna är modellvärden och varierar.

Före-värdet sparades med `node scripts/perf.mjs --fore`, samma skript som `npm run perf`, och committades på main i `0a7f1d2` innan optimeringarna. Därefter användes `node scripts/perf.mjs` efter ombyggnad av klienten. Före-värdet, mätskriptet och budgetgränserna har behållits.

## Före

| Sida | LCP | CLS | JavaScript | Bilder | Totalt |
|---|---|---|---|---|---|
| Startsidan | 18,9 s | 0,13 | 210 kB | 5261 kB | 5507 kB |
| En guide | 8 s | 0 | 208 kB | 1099 kB | 1319 kB |
| En tur | 3,6 s | 0,02 | 334 kB | 0 kB | 348 kB |

Startsիդans LCP-element identifierades i Lighthouse-rapporten som hero-bilden `/bilder/start.webp`. Den har redan mått och `fetchpriority="high"`.

## Optimeringarna

Alla ändringar hör till [PR #1](https://github.com/Thebeatkicks/utpost-perf-henri/pull/1).

| Ändring | Observation och åtgärd | Uppmätt effekt | Total poäng efter ändringen |
|---|---|---|---|
| Gzip, commit `f77ef47` | nginx saknade gzip-inställningar för textresurser. Aktiverade komprimering för bland annat JavaScript och CSS. | Startsidan: JavaScript 210 → 80 kB. Turen: 334 → 121 kB. | 262 |
| Guidebilder, commit `4dd011b` | Sex JPEG-bilder var 2400 × 1600 och ungefär 1 MB vardera. Minskade till 1200 × 800 och JPEG-kvalitet 75 med Sharp. | Startsidan: bilder 5261 → 115 kB, totalvikt 5377 → 230 kB jämfört med efter gzip. | 437 |
| Reserverat bildutrymme | Lighthouse pekade ut en kortbild utan mått som orsak till layoutförskjutning. Lade till width/height och height: auto på startsidans kortbilder och guidebilden. | Startsidan: CLS 0,13 → 0. Senaste guiden: 0 → 0; samma risk åtgärdades där förebyggande. | 437 |

CLS-fixen förbättrade stabiliteten utan fler poäng: poängen räknar bara procentuell förbättring av JavaScript och totalvikt. Bildmotiven, filnamnen och innehållet behölls. Bildkvaliteten har även granskats manuellt på startsidan och guidesidan och bedömts som bra.

## Efter

Senaste lokala mätningen efter CLS-ändringen:

| Sida | LCP | CLS | JavaScript | Bilder | Totalt |
|---|---|---|---|---|---|
| Startsidan | 2,2 s (−88 %) | 0 | 80 kB (−62 %) | 115 kB (−98 %) | 230 kB (−96 %) |
| En guide | 2,1 s (−74 %) | 0 | 80 kB (−62 %) | 23 kB (−98 %) | 113 kB (−91 %) |
| En tur | 2,4 s (−33 %) | 0,02 | 121 kB (−64 %) | 0 kB | 132 kB (−62 %) |

Förbättring mot perf-fore.json: 437 poäng. LCP-värdena är enskilda mätningar; procenten är inte en garanti om samma tidsvinst vid varje laddning.

Budgetkontrollen gav exitkod 0 lokalt. Alla 23 tester, lint och typkontroll gick igenom. Prettier rapporterade först ett formateringsfel i HomeView.vue; efter automatisk formatering passerade även formatkontrollen.

Prestanda och Kvalitet är verifierat gröna för commit `f382fcd` i [CI-körningen](https://github.com/Thebeatkicks/utpost-perf-henri/actions/runs/49649495760). Med 100 bonuspoäng för grönt Prestanda blir resultatet 537 poäng utifrån den lokala mätningen. Även Bygg, Integration och Image passerade. Hela CI är däremot röd: Säkerhet misslyckades i npm audit på ett kritiskt fynd i MongoDB-drivrutinen. Trivy och ZAP kördes inte eftersom audit-steget stoppade jobbet. Säkerhetsfyndet återstår att hantera separat.

## Budgeten

| Kontroll | Gräns | Nivå | Motivering |
|---|---|---|---|
| Total överförd vikt | 300 000 byte per sida | error | Stora resurser ska underkänna kontrollen. |
| JavaScript över nätet | 150 000 byte per sida | error | Begränsar mängden JavaScript som besökaren hämtar. |
| CLS | 0,1 | error | Begränsar oväntade förflyttningar av innehåll. |
| LCP | 2 500 ms | warn | Laddningstiden är viktig men påverkas av körmiljön. |

`assert` mäter inte på nytt. Det läser rapporterna i `.lighthouseci/` och jämför med budgeten. `error` ger en felkod om gränsen bryts; `warn` ger endast en varning. Vikterna var betydligt stabilare än tiderna, men totalvikten kan också skilja något när exempelvis seedade data skiljer sig mellan miljöerna.

[Röd körning som bevisar att budgeten fungerar](https://github.com/Thebeatkicks/utpost-perf-henri/actions/runs/49635368034), från commit `c32766e`:

```text
total-byte-weight
expected: <=300000
found: 5639337
Assertion failed. Exiting with status code 1.
```

Startsidan överförde 5 639 337 byte, över gränsen 300 000. Mätningen slutfördes, budgetsteget misslyckades och rapporterna sparades ändå med `if: always()`.

Jobbet körs vid PR och push till main. Det bygger appen i Compose för att mäta de byggda filerna och hur nginx levererar dem. Utvecklingsservern levererar andra resurser och representerar inte samma produktionsbygge. I labbrepot hålls PR:en öppen; ett rött jobb blockerar merge tekniskt först när motsvarande check krävs av branch protection eller en ruleset.

## Det vi lät vara

Gzip gav ingen minskning av bildvikten: startsidans bilder låg kvar på 5261 kB efter den ändringen. Därför bearbetades JPEG-filerna separat. Gzip behölls eftersom JavaScript minskade tydligt.

Turens CLS ligger runt 0,02, under gränsen 0,1. Rapporten pekade på förflyttning av logglistan. Höjdprofilen och loggarna behölls, och vi prioriterade först den layoutförskjutning som bröt budgeten.

Vi testade även gzip_comp_level 9 i stället för 6, byggde om klienten och mätte. Nivå 9 verifierades i den körande containerns nginx-konfiguration. Resultatet var fortfarande 437 poäng. Avrundad JavaScriptvikt var 80/80/121 kB och totalvikt 230/113/132 kB för startsida/guide/tur, samma som vid nivå 6. Turens LCP gick från 2,4 till 2,5 s i den enskilda mätningen; det räcker inte för att dra slutsatsen att nivå 9 orsakar en försämring. Ingen vinst syntes i de avrundade vikterna eller poängen. Vi återställde därför nivå 6. Vi har inte visat att antalet byte är exakt identiskt och har inte mätt serverns CPU-kostnad.

## Budget för teamets Utpost

Teamets app behöver en egen mätning efter optimering. Som startpunkt för en app med samma uppmätta vikt skulle jag föreslå 300 000 byte totalt och 150 000 byte JavaScript per sida: det ger viss marginal över cirka 236 000 respektive 124 000 byte, utan att tillåta en ny megabytebild. Behåll CLS 0,1 som error och LCP 2 500 ms som warn. Labbens budget ändras inte för att nå grönt.
