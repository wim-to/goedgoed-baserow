# Afwijkingen van de briefing, keuzes en beperkingen

## Keuzes waar de briefing open liet

- **Niet aanrekenen** gaat ook niet van het urenpakket af (niet alleen niet gefactureerd). Een gebaar naar de klant hoort het pakket niet op te souperen. Moet het wel van het pakket af, dan is dat één formule aanpassen (*Verbruik budget* in Tijdsregistraties).
- **Niet-factureerbare onkosten** gaan niet van het budget af; het zijn kosten voor Goed Goed.
- **Onkosten in uren**: je vult altijd de kostprijs in. Op een urenpakket rekent de tracker die om naar uren (kostprijs ÷ uurtarief) en factureert hij de kostprijs. Zo blijft "aan kostprijs doorgerekend" ook bij uren gegarandeerd.
- **Orders zijn te factureren zodra ze goedgekeurd zijn.** Wil je pas na oplevering factureren, factureer ze dan gewoon later; de status blijft "Te factureren" tot ze op een factuur staan. Een geannuleerde order of een order met "Niet factureren" telt niet mee.
- **Signaal "Op"** bij precies 100%, naast OK, Bijna op en Overschreden.
- **Interne tijd** herkent de tracker aan het project (vinkje **Intern**). Tijd zonder pakket of order op een klantproject is een fout.
- **Projecten** hebben één *Standaardbudget*. Van budget wisselen = het standaardbudget aanpassen; bestaande registraties houden hun eigen koppeling.
- **Facturatie** volgt het bedrag vóór btw.

## Beperkingen van Baserow (en de oplossing)

- **Eén koppeling afdwingen kan niet.** Baserow laat altijd meerdere gekoppelde rijen toe. De *Controle*-velden melden meer dan één budget, order of factuur.
- **Filters op berekende velden in tabelweergaven** kon ik niet aanmaken via de koppeling die ik gebruik. Die lijsten (te koppelen, te factureren, bijna op, open deals) staan daarom gefilterd in de applicatie en het dashboard. In de database kun je ze zelf met twee klikken toevoegen (Filter → bv. Controle → is niet leeg).
- **Een registratie of order die al gefactureerd is, kan nog worden aangepast.** Baserow kan rijen niet vergrendelen. Zet gefactureerde lijnen niet meer over; de *Controle* meldt wel als iets niet-factureerbaars op een factuur staat.
- **Factuurtotalen zijn live.** Wijzig je achteraf een uurtarief of prijs, dan verandert het totaal van oude facturen mee. GrandTotal blijft de bron voor het definitieve bedrag.
- **De applicatie is niet gepubliceerd.** Teamleden openen ze vanuit Baserow (applicatie Budgettracker → Voorbeeld). Publiceren op een eigen adres vraagt een domein en best een login (gebruikersbron op Medewerkers). Dat heb ik niet gedaan, omdat de app financiële gegevens toont.
- **Kanban met Signaal** of kleuren per rij kon niet (formulevelden, en rijkleuren vragen een premium-licentie).
- **"Opvolger"** is niet zichtbaar op het oude budget: Baserow maakt bij een koppeling naar dezelfde tabel geen omgekeerd veld. Op het nieuwe budget zie je wel *Vorig budget*.

## Wat ik zelf heb beslist zonder te vragen

- De automatisatie **Gewonnen deal omzetten** heb ik gepubliceerd (live gezet), omdat de briefing een werkend geheel vroeg en ze alleen in deze database schrijft. Uitzetten kan in Baserow → Budgettracker automatisaties → Pauzeren.
- Er staan twee gepauzeerde workflows **TEST diagnose (mag weg)** en **TEST diagnose 2 (mag weg)** in dezelfde automatisatie. Die heb ik gebruikt om een fout op te sporen; ik kan workflows niet verwijderen, dus verwijder ze zelf.
- Medewerkers, echte klanten en de echte prijslijst heb ik niet ingevuld.
