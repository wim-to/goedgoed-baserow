# Dagelijks gebruik

Het team werkt vooral in de applicatie **Budgettracker**. De database is voor beheer en uitzonderingen, het dashboard **Overzicht Goed Goed** om de cijfers te volgen.

## Applicatie: pagina's

| Pagina | Wat je er doet |
|---|---|
| Start | Budgetten die bijna op of overschreden zijn, en tijd die nog gekoppeld moet worden |
| Budgetten | Alle actieve budgetten met stand en signaal; nieuw budget aanmaken |
| Budget (via "Open") | Orders, tijd, onkosten en projecten van één budget; project koppelen |
| Tijd registreren | Tijd ingeven, met urenpakket óf order |
| Te koppelen | Registraties met een fout of ontbrekende koppeling |
| Registratie corrigeren | Tijd overzetten naar een ander pakket of een andere order |
| Order registreren | Order op een budget, eventueel vanuit de prijslijst; marge per order |
| Facturatie | Wat te factureren is per klant, per budget en per lijn; factuur aanmaken; GrandTotal-nummer invullen |
| Deals / Deal | Deals opvolgen; bij Gewonnen ontstaat automatisch een budget of order |

## Werkwijze

**Nieuwe aanvraag**
1. Deals → Nieuwe deal (fase Aanvraag).
2. Offerte verstuurd: open de deal, zet de fase op Offerte.
3. Gewonnen: open de deal, kies **Omzetten naar** en vul aan:
   - Nieuw urenpakket: uren en uurtarief.
   - Nieuw geldbudget: geschatte waarde = bedrag.
   - Order op bestaand budget: kies het budget; geschatte waarde = prijs.
4. Zet de fase op Gewonnen. Binnen enkele ogenblikken staat het budget of de order klaar en is het aan de deal gekoppeld. Lukt dat niet, dan staat de deal bij "Gewonnen maar nog niet omgezet".
5. Bij een vaste prijs: vink in de database **Vaste prijs** aan op het nieuwe geldbudget en registreer één order voor het volle bedrag.

**Nieuw project in ClickUp**
1. Maak het project aan in de tabel Projecten (later automatisch). Vul de ClickUp-lijst-ID in.
2. Koppel het via de budgetpagina aan het budget waarop het loopt (wordt het standaardbudget).

**Tijd**
- Registreer tijd met het urenpakket (rechtstreeks) of met de order. Interne tijd: op een intern project, beide leeg.
- Kijk wekelijks naar **Te koppelen**. Daar staat alles wat fout of onvolledig is.

**Pakket op, werk loopt verder**
1. Budgetten → Nieuw budget, met **Volgt op budget** = het oude pakket.
2. Open op het oude pakket de registraties die over moeten → Overzetten / corrigeren → kies het nieuwe pakket.
3. Koppel het project aan het nieuwe pakket.

**Facturatie (bv. maandelijks)**
1. Facturatie: bekijk wat te factureren is per klant.
2. Maak de factuur in GrandTotal.
3. Facturatie → Factuur aanmaken: kies klant en de lijnen die op de GrandTotal-factuur staan. Die lijnen krijgen meteen de status Gefactureerd.
4. Vul het GrandTotal-nummer in (meteen of later).
5. Controleer dat het totaal in de tracker gelijk is aan GrandTotal (excl. btw).

## Database: handige weergaven

- Budgetten → *Actieve budgetten* (gesorteerd op % verbruikt).
- Tijdsregistraties → *Deze maand*.
- Orders → *Marge per order* (laagste effectieve uurtarief eerst).
- Deals → *Pijplijn* (bord per fase).
- Projecten → *Lopende projecten*.

## Dashboard

Totaal te factureren, gefactureerd, budgetten bijna op of overschreden, uren deze maand (urenpakket, orders, intern), tijd te koppelen, orders en onkosten te controleren, open deals en hun waarde, deals per fase, te factureren per budget.
