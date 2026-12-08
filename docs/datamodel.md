# Datamodel en berekeningen

Database **Budgettracker Goed Goed**. Velden in *cursief* zijn formules: die rekent Baserow zelf uit, je vult ze nooit in.

## Tabellen

| Tabel | Wat | Belangrijkste koppelingen |
|---|---|---|
| Bedrijven | Klanten | Personen, Budgetten, Projecten, Facturen, Deals |
| Personen | Contactpersonen | Bedrijf |
| Medewerkers | Team dat tijd registreert | Tijdsregistraties |
| Deals | Pijplijn aanvraag → offerte → gewonnen/verloren | Bedrijf, Contactpersoon, Bestaand budget, Resulterend budget, Resulterende order |
| Budgetten | Gewonnen afspraken: urenpakket of geldbudget | Klant, Vorig budget, Projecten, Orders, Tijdsregistraties, Onkosten |
| Orders | Goedgekeurde opdrachten binnen één budget | Budget, Project, Prijslijstitem, Factuur |
| Prijslijst | Stukprijzen met geraamde uren | Orders |
| Projecten | Spiegel van ClickUp-lijsten | Klant, Standaardbudget |
| Tijdsregistraties | Gewerkte tijd | Medewerker, Project, Urenpakket **of** Order, Factuur |
| Onkosten | Licenties, onderaannemers, … aan kostprijs | Budget, Project, Factuur |
| Facturen | Spiegel van facturen in GrandTotal | Klant, Tijdsregistraties, Orders, Onkosten |

## Budgetten

- **Type**: Urenpakket (uren × uurtarief) of Geldbudget (bedrag).
- **Vaste prijs**: aanvinken bij een geldbudget met één order voor het volle bedrag. *Soort budget* toont dan "Vaste prijs".
- **Vorig budget**: pakket 2 verwijst naar pakket 1.
- **Startverbruik**: verbruik van vóór de tracker (bv. bij de Toggl-import), in de eenheid van het budget.
- *Totaal* = uren (urenpakket) of bedrag (geldbudget).
- *Verbruikt* = startverbruik + verbruik van tijdsregistraties + orders + onkosten.
- *Resterend*, *% verbruikt*, *Stand* (bv. "38 / 40 u").
- *Signaal*: OK, Bijna op (vanaf 80%), Op (precies 100%), Overschreden (> 100%).
- *Te factureren* en *Gefactureerd*: som van de lijnen op dit budget.
- *Controle*: geen klant, urenpakket zonder uren of tarief, geldbudget zonder bedrag, vaste prijs die geen geldbudget is.

## Wat gaat er van een budget af?

| Bron | Urenpakket | Geldbudget |
|---|---|---|
| Tijdsregistratie rechtstreeks op pakket | de duur (niet bij "Niet aanrekenen") | kan niet (foutmelding) |
| Tijdsregistratie op een order | niets: de order telt | niets: de order telt |
| Order | vaste uren | prijs |
| Onkost (factureerbaar) | kostprijs ÷ uurtarief | kostprijs |
| Geannuleerde order of niet-factureerbare onkost | niets | niets |

## Orders

- **Prijs**, **Raming uren**, **Vaste uren**: leeg laten = overnemen uit het prijslijstitem × aantal.
- *Uren van pakket* = vaste uren (of de raming als vaste uren leeg is).
- *Orderwaarde* = prijs (geldbudget) of uren van pakket × uurtarief (urenpakket).
- *Bestede uren*, *Uren onder raming*, *Effectief uurtarief* (orderwaarde ÷ bestede uren).
- Tijd op een order wordt nooit apart gefactureerd; alleen de order zelf.

## Tijdsregistraties

- Wie betaalt: **Urenpakket** of **Order**, nooit allebei. Beide leeg = interne tijd (alleen geldig op een project met **Intern** aangevinkt).
- **Niet aanrekenen**: alleen op een urenpakket; gaat niet van het pakket af en wordt niet gefactureerd.
- **Herkomst** (Handmatig, ClickUp, Import), **ClickUp-ID**, **ClickUp-taak-ID** voor de latere koppeling.
- *Soort*: Urenpakket, Niet aangerekend, Order, Intern of Te koppelen.
- *Controle* meldt: zowel pakket als order, meerdere pakketten of orders, budget dat geen urenpakket is, geen duur, geen project, klantwerk zonder pakket of order, pakket of order van een andere klant dan het project, "niet aanrekenen" zonder pakket, op meer dan één factuur, op een factuur maar niet factureerbaar.

## Facturatie

Elke tijdsregistratie, order en onkost heeft:

- *Factuurbedrag*: wat er gefactureerd wordt (0 als niet factureerbaar).
- *Factuurstatus*: Niet factureerbaar / Te factureren / Gefactureerd. Gefactureerd = gekoppeld aan een factuur.
- *Te factureren bedrag* en *Gefactureerd bedrag*, voor de totalen per budget en klant.

Een factuur toont het *Totaal* van alle gekoppelde lijnen en het **GrandTotal-nummer**.
