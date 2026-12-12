# Sifferfolken

Egyptiernas streck, hälben och repspiral och mayafolkets prickar och staplar. Bygg talet och se hur tio ett-tecken blir ett tio-tecken. Matte åk 1–3.

![Sifferfolken](public/kort.png)

**Spela:** https://sifferfolken.skolappar.org · **På Skolappar:** [skolappar.org/app/sifferfolken](https://www.skolappar.org/app/sifferfolken) · öppen källkod (MIT)

## Om appen

Sifferfolken låter barnet bygga tal med två riktiga historiska talsystem. Först Egypten: ett streck betyder 1, ett hälben 10 och en repspiral 100, och tecknen läggs ihop – precis som egyptierna gjorde. Sedan Maya: en prick betyder 1 och en stapel 5.

Barnet trycker på ett tecken och det hamnar på brädan; ”Ångra” tar bort det sista. Brädan räknar om värdet vid varje tryck (”Du har 12”), och när tio ett-tecken har lagts till växlar appen dem automatiskt till ett tio-tecken – samma regel som när vi växlar tio ental till ett tiotal. Fem prickar blir en stapel.

Tre nivåer: Egypten 1–9, Egypten 10–199 (med hundratecknet) och Maya 1–19. Talet skrivs som siffra och läses upp på svenska, så inget måste läsas för att spela. Efter varje nivå visas en kort rad om folket och tecknen, och till slut jämförs de gamla systemen med våra siffror, som inte byter tecken utan byter plats.

Appen innehåller inga konton, ingen reklam, inga länkar ut och inga personuppgifter. Fakta: egyptiska hieroglyfer för 1, 10 och 100 och mayafolkets prick och stapel. Källa: Nationellt centrum för matematikutbildning (NCM), Nämnaren 2011:2 och 2010.

## Läroplanen

Sifferfolken följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Taluppfattning och tals användning:** Symboler för tal och symbolernas utveckling i några olika kulturer genom historien. (MA.1-3.1.3)

## Om Skolappar

Sifferfolken är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Sifferfolken körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
