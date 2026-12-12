# Kalla kriget

Kalla kriget is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kallakriget.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kallakriget

> Kalla kriget 1945–1991: dra händelser i ordning, måla blockkartan, bygg orsak–följd-kedjor och granska propaganda som källa.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Kalla kriget 1945–1991: dra händelser i ordning, måla blockkartan, bygg orsak–följd-kedjor och granska propaganda som källa.

![Kalla kriget](https://www.skolappar.org/images/bc3549eb2eb109c8d80d12519242360f.png)

**Spela:** https://kallakriget.skolappar.org · **På Skolappar:** [skolappar.org/app/kallakriget](https://www.skolappar.org/app/kallakriget) · öppen källkod (MIT)

## Om appen

Fem stationer och ett slutprov om kalla kriget, från andra världskrigets slut till Sovjetunionens fall 1991. Eleven sorterar händelser på en tidslinje där åren kommer allt närmare varandra och målar Europa 1975 i Nato, Warszawapakten eller utanför. Eleven bygger också kedjor av orsak, händelse och följd och avgör vem som var först i rymdkapplöpningen. I stationen Källan tolkar eleven nyritade propagandaaffischer, broschyren Om kriget kommer och tal av Churchill, Kennedy och Reagan: vem gjorde källan, i vilket syfte, och vilken fråga kan den svara på? Efter varje fel visas en förklaring, och uppgifterna slumpas varje runda.

Lgr22: HI.7-9.3.2, HI.7-9.3.4. Gratis, utan konto och utan reklam.

## Läroplanen

Kalla kriget följer Lgr22 och tränar det här centrala innehållet:

- **Historia, åk 7–9 – Demokratisering och ökad globalisering, cirka 1900 till nutid:** Kalla krigets konflikter samt nya maktförhållanden och utmaningar i världen efter det kalla krigets slut. (HI.7-9.3.2)
- **Historia, åk 7–9 – Demokratisering och ökad globalisering, cirka 1900 till nutid:** Tolkning av historiska källor från tidsperioden och granskning utifrån källkritiska kriterier. Värdering av källornas relevans utifrån historiska frågor. (HI.7-9.3.4)

## Om Skolappar

Kalla kriget är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kalla kriget körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
python3 -m http.server 8080
```

## Stationerna

1. **Tidslinjen** – dra fyra händelser i rätt ordning (fem uppgifter; åren ligger närmare varandra för varje uppgift). 31 händelser i banken.
2. **Blockkartan** – en schematisk karta över Europa 1975: välj Nato, Warszawapakten eller utanför och måla åtta länder. 27 länder, var och ett med en förklaring.
3. **Orsak och följd** – bygg kedjan orsak → händelse → följd (sex kedjor av 18).
4. **Rymdkapplöpningen** – dra sex "första gången" till Sovjet eller USA (19 i banken).
5. **Källan** – nyritade affischer i samma stil som tidens propaganda, ett svenskt myndighetsomslag och tre översatta tal: tryck i bilden och tolka källan (sex uppgifter av 20).
6. **Slutprovet** – åtta blandade frågor av 27, med förklaring.

## Bilder

Alla bilder är ritade i koden (SVG). Affischerna är inga kopior av verkliga affischer.

## Speldata

`window.skolappar?.event(...)`: `round_start` och `level` (stationens nummer) när en runda börjar, `hint` efter
fel svar, `round_done` med procent, `sound_off`.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
