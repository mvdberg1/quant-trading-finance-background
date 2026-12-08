# Day 01 — Market Making Fundamentals

**Quantitative Trader Training | Onderdeel 2: Handmatig simulated trading**  
8 december 2026 · Zes begeleide tradingrondes

Doel: marktmechanismen begrijpen, quotes bepalen, risico beheersen en handelsbeslissingen uitleggen tijdens een sollicitatiegesprek. Alle voorbeelden zijn fictief; transactiekosten, financiering en uitvoeringsfricties worden tenzij anders aangegeven genegeerd.

## 1. Market making

Een market maker biedt koop- en verkoopprijzen aan en verschaft daarmee liquiditeit: andere marktpartijen kunnen gemakkelijker handelen zonder grote prijsimpact. De market maker probeert onder meer te verdienen aan het verschil tussen aankoop- en verkoopprijzen, maar loopt risico zolang posities openstaan.

| Term | Betekenis |
|---|---|
| Bid | Prijs waarvoor de market maker wil kopen |
| Ask (offer) | Prijs waarvoor de market maker wil verkopen |
| Best bid | Hoogste beschikbare koopprijs |
| Best ask | Laagste beschikbare verkoopprijs |
| Spread | Verschil tussen ask en bid |
| Mid-price | Gemiddelde van bid en ask |
| Quote | Afgegeven prijs en hoeveelheid |
| Fill | Uitvoering van een order, geheel of gedeeltelijk |
| Inventory | Netto aangehouden positie |
| Liquidity | Gemak waarmee gehandeld kan worden zonder grote prijsimpact |


```math
\begin{aligned}
\text{Spread} &= P_{\text{ask}}-P_{\text{bid}} \\
\text{Mid-price} &= \frac{P_{\text{ask}}+P_{\text{bid}}}{2}
\end{aligned}
```


Bij bid €99,50 en ask €100,50 is de spread €1 en de mid-price €100. Als beide orders voor 10 aandelen volledig worden uitgevoerd:


```math
\begin{aligned}
\text{Gross PnL} &= 10(100.50-99.50) \\
&= 10\text{ euro}.
\end{aligned}
```


Een positieve spread garandeert geen winst: mogelijk wordt slechts één kant uitgevoerd, verandert de waarde of zijn de kosten hoger dan de marge.

### Concurrentie en spread

Bij een beste concurrerende bid van €99 en ask van €101 zijn €99,50 / €100,50 competitieve quotes. Ook €99,01 / €100,99 zijn competitief (bij een tick size van €0,01) en leveren een grotere potentiële marge op.

- Tight spread: doorgaans hogere uitvoeringskans, kleinere marge per afgeronde handelscyclus.
- Wide spread: doorgaans lagere uitvoeringskans, grotere marge per afgeronde handelscyclus.
- Bij gelijke prijzen spelen onder meer wachtrijpositie en beursregels een rol.

## 2. Fair value en verwachtingswaarde

Fair value is een schatting van de theoretische waarde op basis van beschikbare informatie. Het is geen gegarandeerde uitvoeringsprijs en hoeft niet gelijk te zijn aan de mid-price of laatst verhandelde prijs. Bij aandelen en opties kan de schatting uit marktdata of prijsmodellen komen.

In een eenvoudig spel met risiconeutraliteit en onmiddellijke uitbetaling:


```math
\begin{aligned}
V_{\text{fair}} &= \mathbb E[X] \\
&= \sum_i p_i x_i.
\end{aligned}
```


Voor een eerlijke dobbelsteen met uitbetaling tien keer het aantal ogen is de fair value €35. Koop voor €33: verwachte winst €2, geen gegarandeerde winst.

Voor een enkel instrument met uitbetaling $X$:


```math
\begin{aligned}
\mathbb E[\text{PnL}_{\text{buy}}] &= \mathbb E[X]-P_{\text{buy}} \\
\mathbb E[\text{PnL}_{\text{sell}}] &= P_{\text{sell}}-\mathbb E[X].
\end{aligned}
```


## 3. Long, short en P&L

| Positie | Inventory | Prijs stijgt | Prijs daalt |
|---|---:|---|---|
| Long | Positief | Winst | Verlies |
| Short | Negatief | Verlies | Winst |
| Flat | Nul | Geen direct positieresultaat | Geen direct positieresultaat |

Short selling: aandelen lenen en verkopen, later terugkopen en teruggeven. In werkelijkheid gelden onder meer leenvoorwaarden, kosten en marginvereisten; het verlies kan zeer groot zijn.

### Ongerealiseerde P&L (mark-to-market)

Voor één open positie met uniforme instapprijs, waarbij $Q$ de getekende hoeveelheid is en $V$ de gekozen waarderingsprijs:


```math
\boxed{\text{Unrealized PnL}=Q(V-P_0)}
```


In onze simulatie gebruiken we fair value als waarderingsprijs; in de praktijk kan de gekozen mark afwijken van de direct uitvoerbare prijs.

**Long:** 10 aandelen gekocht voor €99,50; fair value daalt naar €95.


```math
\begin{aligned}
\text{PnL} &= 10(95-99.50) \\
&=-45\text{ euro}.
\end{aligned}
```


**Short:** 10 aandelen verkocht voor €95,50.


```math
\begin{aligned}
\text{PnL}_{V=90} &= -10(90-95.50)=+55 \\
\text{PnL}_{V=100} &= -10(100-95.50)=-45.
\end{aligned}
```


### Gerealiseerde en totale P&L

Gerealiseerde P&L ontstaat wanneer een positie wordt gesloten. Ongerealiseerde P&L verandert zolang de positie openstaat.


```math
\begin{aligned}
\text{Total PnL} &= \text{Realized PnL}+\text{Unrealized PnL} \\
\text{Equity} &= C+QV \\
\text{Total PnL} &= C+QV-C_0
\end{aligned}
```


Hier is $C$ de cashpositie en $C_0$ het startkapitaal (startpositie nul, geen externe geldstromen). Een aankoop vermindert cash en verhoogt inventory; een verkoop doet het omgekeerde.

## 4. Inventory risk en inventory skew

Inventory risk is het risico op waardeveranderingen van een open positie. Een market maker wil doorgaans ongewenste directionele blootstelling beperken, niet noodzakelijk op elk moment exact flat staan.

| Inventory | Gewenste richting | Bid | Ask |
|---|---|---|---|
| Long | Meer verkopen, minder kopen | Verlagen | Verlagen |
| Flat | Beide kanten faciliteren | Rond fair value | Rond fair value |
| Short | Meer kopen, minder verkopen | Verhogen | Verhogen |

Voorbeeld long: fair value €100, quotes €99,50 / €100,50 worden €99,25 / €100,25. De spread blijft €1, maar de mid-price daalt naar €99,75. De bid is nog steeds competitief als de concurrent €99 biedt; extra aankopen blijven dus mogelijk.

Een sterkere skew bij fair value €95 en concurrentie €94 / €96 is bijvoorbeeld €93,75 / €95,25. Je bent minder aantrekkelijk voor verkopers en aantrekkelijker voor kopers.

Voorbeeld short: bij fair value €95 en concurrentie €94 / €96 zijn €94,50 / €96,50 mogelijke quotes. Je stimuleert aankopen en ontmoedigt verkopen.

Er bestaat geen universeel optimale quote: die hangt af van onder meer uitvoeringskansen, volatiliteit, informatie, inventorylimieten en kosten. Ook quote sizes aanpassen of een order intrekken kan risico beperken.

## 5. Nieuwe informatie en gedragsvalkuilen

Bij negatief nieuws kan fair value van €100 naar €95 dalen. Trek verouderde quotes in of pas ze aan. Een oude bid van €99,50 kan nieuwe verliesgevende aankopen veroorzaken. Bij positief nieuws kan juist een verouderde ask te laag zijn.

- Information updating: waardering aanpassen aan nieuwe informatie.
- Adverse selection: het risico dat tegenpartijen juist handelen wanneer jouw quotes ongunstig zijn voor jou, bijvoorbeeld doordat zij beter geïnformeerd zijn.
- Anchoring bias: te sterk vasthouden aan een historische prijs of eerdere schatting.
- Disposition effect: neiging om verliesgevende posities te lang vast te houden en winstgevende posities te vroeg te sluiten.

De oorspronkelijke aankoopprijs is relevant voor de boekhouding, maar op zichzelf geen reden om te wachten op herstel. Vraag: zou ik deze positie vandaag opnieuw innemen tegen de huidige uitvoerbare prijs? Vergelijk de verwachte opbrengst en het risico van aanhouden met sluiten. Een ask plaatsen is niet hetzelfde als direct verkopen; directe verkoop vindt doorgaans plaats tegen een beschikbare bid.

## 6. Conditional expected value — twee dobbelstenen

Twee onafhankelijke, eerlijke zeszijdige dobbelstenen bepalen een uitbetaling:


```math
X=10(D_1+D_2).
```


Vooraf:


```math
\begin{aligned}
\mathbb E[X] &= 10(\mathbb E[D_1]+\mathbb E[D_2]) \\
&=10(3.5+3.5)=70.
\end{aligned}
```


Concurrentie €65 / €75; eigen quotes €65,50 / €74,50 zijn competitief. Een aankoop voor €68 (een afzonderlijk voorbeeld) geeft een verwachte winst van €2.

Na observatie van $D_1=6$ zijn de mogelijke uitbetalingen €70, €80, €90, €100, €110 en €120, elk met kans 1/6. Dus:


```math
\begin{aligned}
\Pr(X>70\mid D_1=6)&=\frac56 \\
\mathbb E[X\mid D_1=6]&=10(6+3.5) \\
&=95.
\end{aligned}
```


De nieuwe fair value is €95. Trek de oude quotes onmiddellijk in of pas beide aan. Bij een longpositie van één instrument zijn bijvoorbeeld €90 / €98 mogelijke quotes, met mid-price €94. Dit is een illustratie, geen bewezen optimale keuze; actuele concurrentie is onbekend.

## 7. Samenvatting van de zes tradingrondes

| Ronde | Situatie | Belangrijk resultaat |
|---|---|---|
| 1 | Eerste quotes op aandeel XYZ | €99,50 / €100,50; spread €1 |
| 2 | Koop 10 @ €99,50 | Inventory +10; unrealized P&L +€5 bij fair value €100 |
| 3 | Verkoop 10 @ €100,25 | Realized P&L +€7,50; inventory 0 |
| 4 | Koop opnieuw 10 @ €99,50; fair value daalt naar €95 | Unrealized P&L −€45; totaal −€37,50. Verkoop @ €95,50 geeft totaal gerealiseerd −€32,50 |
| 5 | Short 10 @ €95,50 | Bij fair value €90: +€55 unrealized; bij €100: −€45 unrealized |
| 6 | Nieuw instrument: twee dobbelstenen | Fair value €70, na eerste worp 6: €95 |

Ronde 6 is een afzonderlijk spel. De shortpositie uit ronde 5 is niet als uitgevoerd gesloten geregistreerd.

## 8. Persoonlijke verbeterpunten

- [ ] Bij shortposities het negatieve teken van inventory correct verwerken.
- [ ] Bij long inventory de bid verlagen om extra aankopen te ontmoedigen.
- [ ] Bij short inventory de bid verhogen en ask verhogen om terugkoop te stimuleren.
- [ ] Bij nieuwe informatie de conditionele verwachtingswaarde uitrekenen, niet alleen de richting of kans op stijging bepalen.
- [ ] Niet automatisch wachten tot de oorspronkelijke aankoopprijs terugkomt.
- [ ] Onderscheid maken tussen fair value, uitvoerbare handelsprijs en mid-price.
- [ ] Een positieve spread niet verwarren met gegarandeerde winst.

## 9. Interview preparation (English)

**What does a market maker do?** A market maker provides liquidity by quoting bid and ask prices. They aim to earn the spread while managing inventory risk, adverse selection and execution costs.

**How do you manage a long inventory?** I skew my quotes down to encourage clients to buy from me and discourage additional purchases, while considering execution probabilities and current fair value.

**What happens when new information arrives?** I update my fair value estimate and cancel or revise stale quotes. I then adjust my pricing and size based on inventory and risk.

**Why is a positive spread not guaranteed profit?** Both sides may not execute, the instrument's value may change between trades, and costs may exceed the spread.

## 10. Checklist before each trade

1. What is my current fair value and how uncertain is it?
2. What is my inventory and risk exposure?
3. Do I want to encourage buying or selling?
4. How do my quotes compare with the market?
5. What is the expected profit, accounting for risk and costs?
6. Has any new information made my quotes stale?

---

Next step: onderdeel 3 — zelfstandig simulated trading, met focus op fair value, inventory management en quote updates.
