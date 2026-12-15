# Redovisningsstöd – prestandabudget i CI

## Förbered innan redovisningen

- Öppna PR #1: https://github.com/Thebeatkicks/utpost-perf-henri/pull/1
- Öppna den ursprungliga röda körningen: https://github.com/Thebeatkicks/utpost-perf-henri/actions/runs/49635368034
- Välj Prestanda och fäll ut Budgeten. Visa expected och found för startsidans total-byte-weight.
- Ha docs/performance.md och perf-fore.json på main tillgängliga.
- Visa grönt Prestanda och Kvalitet för commit f382fcd: https://github.com/Thebeatkicks/utpost-perf-henri/actions/runs/49649495760/job/152918048713

## Kort presentation, cirka 90 sekunder

Jag började med att mäta originalappen i Docker Compose bakom nginx. Före-värdet sparades på main innan jag ändrade något. Startsidan vägde ungefär 5,5 MB.

Sedan lade jag till en budget för totalvikt, JavaScript, CLS och LCP och ett jobb som kör på varje PR. Här visar jag att mätningen lyckades men budgeten blev röd: gränsen var 300 000 byte och startsidan överförde 5 639 337 byte. Det bevisar att kontrollen kan underkänna en för tung sida.

Jag gjorde tre ändringar och mätte efter varje. Gzip minskade JavaScript från 210 till 80 kB på startsidan. Mindre och komprimerade JPEG-bilder minskade startsidans bildvikt från 5261 till 115 kB. Sedan lade jag till bildmått så att webbläsaren reserverar utrymme före laddning. Det minskade startsidans CLS från 0,13 till 0.

Startsidan väger nu cirka 230 kB. Den lokala budgetkontrollen är grön och tester, lint, typkontroll och formatkontroll passerar. Mätningen ger 437 poäng och grönt Prestanda i CI ger 100 bonuspoäng, totalt 537. Prestanda och Kvalitet är gröna för commit f382fcd. Säkerhet är fortfarande rött på ett kritiskt audit-fynd i MongoDB-drivrutinen, så jag påstår inte att hela CI är grön.

## Frågor att kunna svara på

**Vad är CLS?** Ett mått på oväntade layoutförskjutningar. Det har ingen tidsenhet. När en bild utan reserverat utrymme laddas kan den skjuta undan text. Width och height anger proportionerna, och height: auto behåller dem när bredden anpassas.

**Vad är LCP?** Tiden tills det största synliga innehållselementet visas. På min startsida identifierade Lighthouse hero-bilden start.webp som LCP-element.

**Varför error för vikt men warn för LCP?** Resursernas överförda storlekar är stabilare, medan tider påverkas mer av maskin, nätmodell och körning. Vi vill underkänna för tunga sidor utan att tillfälliga tidsvariationer ensamma stoppar arbetet.

**Varför är CLS error trots variation?** Layoutförskjutningar försämrar upplevelsen. Vi åtgärdar orsaken och försöker hamna tydligt under gränsen.

**Vad gör assert?** Läser befintliga Lighthouse-rapporter och jämför dem med gränserna. Det startar ingen ny mätning. Exitkod 1 betyder misslyckad kontroll; 0 betyder att kontrollen klarades.

**Varför mäta nginx och inte npm run dev?** Vi vill mäta det byggda produktionspaketet och serverns leverans, inklusive gzip. Utvecklingsservern skickar utvecklingsresurser och är inte samma miljö.

**Vad gör gzip?** Komprimerar textresurser under överföringen. Webbläsaren packar upp samma kod. JPEG-bilderna behövde en separat bildoptimering.

**Varför var det viktigt att först få rött?** För att bevisa att testet upptäcker ett budgetbrott, inte bara att ett jobb kan passera.

**Varför sparas rapporter med always()?** Rapporterna behövs även när budgeten underkänner körningen. De laddas upp som artefakt i stället för att committas.

**Varför tre körningar i CI?** Det ger flera observationer av varierande tider. Mätskriptets tabell sammanfattar med medianvärden; budgetsteget gör sin egen bedömning av rapporterna. Tabellens tid och assert-loggens found behöver därför inte vara identiska.

**Blockerar ett rött jobb alltid merge?** Nej. GitHub behöver branch protection eller en ruleset som kräver Prestanda. I labbrepot låter jag PR:en vara öppen enligt instruktionen.

**Varför gav CLS-fixen inga fler poäng?** Poängen räknar förbättring av JavaScript och totalvikt på tre sidor. CLS ingår i budgeten men inte i poängformeln. Grönt Prestanda i CI ger 100 bonuspoäng. Det är verifierat för f382fcd: totalt 537 utifrån den lokala mätningen.

## Var noga med dessa skillnader

- Lokal grön budget är inte samma sak som verifierat grön CI.
- Ett enstaka lägre LCP-värde bevisar inte exakt samma tidsförbättring vid varje laddning.
- Försöket vi lät vara: gzip-nivå 9 gav samma avrundade vikter och 437 poäng som nivå 6, så vi återställde nivå 6. Vi påstår inte att exakta byte var identiska eller att serverns CPU-kostnad mättes.
- Bildkvaliteten har granskats visuellt på startsidan och guidesidan och bedömts som bra; lägre byteantal var inte den enda kontrollen.
