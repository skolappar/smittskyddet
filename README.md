# Smittskyddet

Virus eller bakterie? Ett fall i taget – tryck på åtgärden som hjälper. Biologi åk 7–9.

![Smittskyddet](public/kort.png)

**Spela:** https://smittskyddet.skolappar.org · **På Skolappar:** [skolappar.org/app/smittskyddet](https://www.skolappar.org/app/smittskyddet) · öppen källkod (MIT)

## Om appen

Smittskyddet tränar skillnaden mellan virus och bakterier och varför den avgör vad som hjälper. Ett fall i taget visas som en ritad scen – en röd hals, ett ansikte med nysningar, ett sår med plåster, en tallrik, en hand eller en spruta – och frågan skrivs OCH läses upp. Under scenen ligger tre åtgärdskort och eleven trycker på det som hjälper.

Tre nivåer, fem fall i varje:
• Nivå 1 – tydliga fall: halsfluss och streptokocker (antibiotika), förkylning och influensa (vila och vätska), bakteriell öroninflammation, ett smutsigt sår.
• Nivå 2 – behandling och antibiotikaresistens: fullfölj hela kuren, vaccin mot mässling och HPV, hundbett, och varför antibiotika inte hjälper mot en förkylning.
• Nivå 3 – smittspridning: toalett före matlagning, feber och skola, hosta i handen, magsjuka, influensavaccin.

Rätt svar ger en stjärna och en förklaring som både skrivs och läses. Fel svar kostar ingen stjärna: först en riktad ledtråd (”Är det ett virus eller en bakterie?”), och efter två försök pulserar rätt kort och appen säger vad åtgärden heter och varför den hjälper (”Antibiotika hjälper här.”). Inget drag, ingen tid, inga liv.

Appen lär: virus och bakterier är olika slags smitta, antibiotika verkar bara på bakterier, resistens uppstår när kuren inte fullföljs eller används i onödan, och vaccin, handtvätt och att stanna hemma stoppar smittspridning. Allt ritas i kod, inga bildfiler, ingen reklam, inga länkar ut, inga uppgifter om barn. Källor: Folkhälsomyndigheten och 1177 Vårdguiden (allmänbildning, inte medicinsk rådgivning); kunskapskravet är citerat ordagrant ur Skolverket, Lgr22.

## Läroplanen

Smittskyddet följer Lgr22 och tränar det här centrala innehållet:

- **Biologi, åk 7–9 – Kropp och hälsa:** Virus, bakterier, infektioner, smittspridning och antibiotikaresistens. Hur infektionssjukdomar kan förebyggas och behandlas. (BI.7-9.2.2)

## Om Skolappar

Smittskyddet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Smittskyddet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
