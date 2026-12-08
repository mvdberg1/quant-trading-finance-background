# Chapter 1 — Introduction

**Studieboek:** John C. Hull, *Options, Futures, and Other Derivatives*, 8e editie (Engels).  
**Doel:** financiële achtergrond voor quantitative trading en sollicitatiegesprekken.  
**Laatste update:** 8 december 2026.  
**Status:** introductie en §1.1 behandeld. Eigen Nederlandstalige studieaantekeningen, geen letterlijke samenvatting van de boekpagina’s. Alle prijzen zijn fictief; berekeningen zijn exclusief transactiekosten, dividend en financieringskosten.

## Inhoud en voortgang

- [x] [Introduction — Derivatives](#introduction--derivatives)
- [x] [1.1 Exchange-traded markets](#11-exchange-traded-markets)
- [ ] 1.2 Over-the-counter markets
- [ ] 1.3 Forward contracts
- [ ] 1.4 Futures contracts
- [ ] 1.5 Options
- [ ] 1.6 Types of traders
- [ ] 1.7 Hedgers
- [ ] 1.8 Speculators
- [ ] 1.9 Arbitrageurs
- [ ] 1.10 Dangers
- [ ] Aanvullend: Market making
- [ ] Oefenopgaven en interviewvragen

**Interactief:** [Calloptie en orderboek](interactive.html). Open het HTML-bestand lokaal in je browser of via GitHub Pages; de gewone GitHub-bestandsweergave voert geen JavaScript uit.

## Introduction — Derivatives

Een **derivative (derivaat)** is een financieel instrument waarvan de waarde afhangt van een onderliggende waarde of variabele (*underlying asset/variable*). Je hoeft het onderliggende bezit niet zelf te bezitten om via een derivaat blootstelling aan de prijsbeweging te krijgen.

| Onderliggende waarde | Voorbeeld |
|---|---|
| Equity | ASML-aandeel |
| Stock index | AEX |
| Commodity | Olie, goud |
| Currency | EUR/USD |
| Interest rate | Euribor |
| Cryptocurrency | Bitcoin |

Belangrijke derivaten: forwards, futures, options en swaps. Drie belangrijke toepassingen zijn **hedging** (risico beperken), **speculation** (profiteren van verwachte marktbewegingen) en **arbitrage** (in de theoretische betekenis winst uit prijsinconsistenties zonder netto risico en zonder positieve netto initiële investering).

### Voorbeeld: aandeel versus calloptie

ASML kost fictief €700. Een Europese calloptie met looptijd drie maanden, strike €750 en premie €20 geeft het recht, maar niet de verplichting, bij expiratie één aandeel te kopen voor €750. Het voorbeeld is per aandeel; echte optiecontracten kunnen een grotere multiplier hebben.

Notatie: $S_0$ = huidige aandelenprijs, $S_T$ = aandelenprijs bij expiratie, $K$ = strike, $c$ = betaalde premie.

$$
\begin{aligned}
\text{Payoff}_{\text{call}} &= \max(S_T-K,0) \\
\Pi_{\text{call}} &= \max(S_T-K,0)-c \\
\Pi_{\text{stock}} &= S_T-S_0 \\
S_{\text{break-even}} &= K+c=770
\end{aligned}
$$

| Kenmerk | Long stock | Long call |
|---|---:|---:|
| Initiële investering | €700 | €20 |
| Maximaal verlies | €700 | €20 |
| Maximale winst | Theoretisch onbeperkt | Theoretisch onbeperkt |
| Expiratie | Geen | 3 maanden |
| Break-even | €700 | €770 |

### Strike versus break-even

Bij expiratie is uitoefenen rationeel wanneer $S_T>K$ (zonder kosten). Netto winst ontstaat pas wanneer $S_T>K+c$. Bij gelijkheid met de strike is uitoefenen financieel indifferent; bij €770 is de netto winst nul. De betaalde premie is bij de uitoefenbeslissing een *sunk cost*.

| $S_T$ | Payoff call | Profit call |
|---:|---:|---:|
| €700 | €0 | −€20 |
| €750 | €0 | −€20 |
| €760 | €10 | −€10 |
| €770 | €20 | €0 |
| €800 | €50 | +€30 |

Bij €760 is uitoefenen beter dan laten verlopen: je recupereert €10 van de premie, ondanks netto verlies.

### Leverage (hefboomwerking)

Bij een eindkoers van €800:

$$
\begin{aligned}
R_{\text{stock}} &= \frac{800-700}{700}=14.29\% \\
R_{\text{call}} &= \frac{\max(800-750,0)-20}{20}=150\%
\end{aligned}
$$

De call vereist minder kapitaal en beperkt het absolute verlies per aandeel, maar kan procentueel veel volatieler zijn. Je kunt de volledige premie verliezen, zelfs als het aandeel stijgt. Bijvoorbeeld bij €740 stijgt het aandeel, maar expireert de call waardeloos.

Nadelen van de gekochte call: expiratie (de voorspelling moet tijdig uitkomen), premie, mogelijk totaalverlies en *time decay* (de optiewaarde daalt doorgaans als de tijd verstrijkt, ceteris paribus). Een optie kan ook vóór expiratie worden verkocht als er een markt voor is. Theta wordt later behandeld.

### Interviewformuleringen (Engels)

**What is a derivative?** A derivative is a financial instrument whose value depends on an underlying asset or variable, such as a stock, an exchange rate or an interest rate. Derivatives can be used to hedge risk, speculate on price movements or exploit arbitrage opportunities.

**Why buy a call instead of the stock?** A call requires less initial capital and limits the maximum loss to the premium. It provides leverage, but it expires, and the buyer can lose the entire premium even if the underlying stock increases in value.

## 1.1 Exchange-traded markets

Een **exchange (beurs)** is een georganiseerde marktplaats waar financiële instrumenten volgens vastgestelde regels worden verhandeld.

| Exchange | Voorbeelden van producten |
|---|---|
| Euronext Amsterdam | Aandelen, opties |
| CME | Futures, opties op futures |
| Cboe Options Exchange | Opties |
| Eurex | Futures, opties |
| Nasdaq | Onder andere aandelen |

### Standardization

Beursverhandelde derivaten hebben gestandaardiseerde contractvoorwaarden: underlying asset, contract size, expiration date, beschikbare strike prices (opties) en settlement (afwikkeling). Daardoor hoeven traders deze voorwaarden niet per transactie te onderhandelen; zij handelen vooral in prijs en hoeveelheid.

### Electronic trading en order book

Historisch: *open-outcry system*, handel op de beursvloer met stem en gebaren. Tegenwoordig vindt veel handel elektronisch plaats. Een *order book* verzamelt openstaande koop- en verkooporders.

| Ask (verkoopprijs) | Aantal |
|---:|---:|
| €100,04 | 400 |
| €100,03 | 250 |
| €100,02 | 150 |
| €100,01 | 100 |

| Bid (koopprijs) | Aantal |
|---:|---:|
| €100,00 | 200 |
| €99,99 | 300 |
| €99,98 | 350 |
| €99,97 | 400 |

- **Bid:** prijs die een koper wil betalen.
- **Ask (offer):** prijs die een verkoper wil ontvangen.
- **Best bid:** hoogste bid.
- **Best ask:** laagste ask.
- **Bid-ask spread:** best ask minus best bid.
- **Mid-price:** gemiddelde van best bid en best ask (niet noodzakelijk een uitvoerbare transactieprijs).

$$
\begin{aligned}
\text{Spread} &= 100.01-100.00=0.01 \\
\text{Mid-price} &= \frac{100.00+100.01}{2}=100.005
\end{aligned}
$$

Een market maker kan verdienen door tegen de bid te kopen en tegen de ask te verkopen, mits beide transacties voor dezelfde hoeveelheid plaatsvinden en er geen extra verliezen of kosten zijn. De markt kan intussen bewegen; één uitgevoerde order garandeert geen spreadwinst.

### Clearing house en counterparty risk

Bij centraal geclearde derivaten wordt een clearing house (CCP, *central counterparty*) koper tegenover iedere verkoper en verkoper tegenover iedere koper. Onderstaand schema is conceptueel; traders kunnen via clearing members toegang hebben.

```mermaid
flowchart LR
    A[Trader A: koper] <--> C[Clearing house / CCP]
    C <--> B[Trader B: verkoper]
```

**Counterparty risk:** risico dat de tegenpartij haar verplichtingen niet nakomt. Centrale clearing beperkt dit risico, maar elimineert het niet volledig. De clearing house gebruikt onder meer *margin* (onderpand) om risico te beheersen. Margin en futuresafwikkeling volgen in hoofdstuk 2.

### Prioriteit voor quantitative trading

| Prioriteit | Begrippen |
|---|---|
| Zeer hoog | Order book, bid, ask, spread, mid-price |
| Hoog | Exchange, standardization, electronic trading, clearing house, counterparty risk |
| Laag | Historische details van open-outcry |

Orderboek en mid-price zijn aanvullende tradinggerichte uitleg, niet noodzakelijk afzonderlijke onderwerpen in Hull §1.1.

**Kern:** een beurs organiseert handel in gestandaardiseerde contracten; elektronische systemen brengen orders samen; clearing helpt het tegenpartijrisico te beheersen.

## 1.2 Over-the-counter markets

_Nog te behandelen._

## 1.3 Forward contracts

_Nog te behandelen._

## 1.4 Futures contracts

_Nog te behandelen._

## 1.5 Options

_Nog te behandelen; zie introductie voor het eerste callvoorbeeld._

## 1.6 Types of traders

_Nog te behandelen._

## 1.7 Hedgers

_Nog te behandelen._

## 1.8 Speculators

_Nog te behandelen._

## 1.9 Arbitrageurs

_Nog te behandelen._

## 1.10 Dangers

_Nog te behandelen._

## Aanvullend — Market making

_Nog verder uit te werken; eerste kennismaking in §1.1._

## Oefenopgaven en interviewvragen

_Bewust uitgesteld tot de theorie van hoofdstuk 1 volledig is behandeld._
