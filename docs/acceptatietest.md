# Acceptatietest

Uitgevoerd op 8 december 2026. Alle testgegevens beginnen met **TEST** en zijn niet verwijderd.

## Opzet

- Klant: TEST Klant X.
- TEST Klant X – Urenpakket 1: 40 u à € 80.
- TEST Klant X – Geldbudget: € 10.000.
- Orders: TEST Brochure € 3.000, raming 30 u (TEST Project B – Brochure); TEST Website € 6.000; TEST Flyer op urenpakket 1, 6 vaste uren via prijslijstitem TEST Flyer A5.
- Onkost: TEST Licentie € 120, factureerbaar, op het geldbudget.
- Tijd: 12 u, 20 u en 5 u op TEST Project A rechtstreeks op urenpakket 1; 18 u op de brochure; 4 u op de flyer; 2 u op TEST Intern Goed Goed.

## Resultaat, deel 1

| Controle | Verwacht | Gemeten | |
|---|---|---|---|
| Urenpakket 1 verbruikt | 43 u | 43,00 u | ✅ |
| Urenpakket 1 resterend | −3 u | −3,00 u | ✅ |
| Urenpakket 1 signaal | overschreden | Overschreden (107,5%) | ✅ |
| Urenpakket 1 te factureren | € 3.440 | € 3.440,00 | ✅ |
| Geldbudget verbruikt | € 9.120 | € 9.120,00 | ✅ |
| Geldbudget resterend | € 880 | € 880,00 | ✅ |
| Geldbudget signaal | bijna op | Bijna op (91,2%) | ✅ |
| Brochure besteed | 18 u | 18,00 u | ✅ |
| Brochure onder raming | 12 u | 12,00 u | ✅ |
| Brochure per uur | € 166,67 | € 166,67 | ✅ |
| Interne tijd | niet factureerbaar, geen fout | Niet factureerbaar, Controle leeg | ✅ |

## Resultaat, deel 2

TEST Klant X – Urenpakket 2 (40 u à € 80, volgt op pakket 1) aangemaakt; registratie van 5 u overgezet.

| Controle | Verwacht | Gemeten | |
|---|---|---|---|
| Pakket 1 verbruikt | 38 u | 38,00 u | ✅ |
| Pakket 1 resterend | 2 u | 2,00 u | ✅ |
| Pakket 1 signaal | bijna op | Bijna op (95%) | ✅ |
| Pakket 2 verbruikt | 5 u | 5,00 u | ✅ |

TEST Factuur 1 met de registratie van 12 u en de brochure:

| Controle | Verwacht | Gemeten | |
|---|---|---|---|
| Factuurtotaal | € 3.960 | € 3.960,00 | ✅ |
| 12 u en brochure | gefactureerd | Gefactureerd | ✅ |
| 18 u op de brochure | niet factureerbaar | Niet factureerbaar | ✅ |

## Extra controles

**Foutmeldingen.** Tijdelijke registraties (daarna verwijderd) gaven de verwachte melding:

| Situatie | Controle | Soort |
|---|---|---|
| Zowel pakket als order | Zowel urenpakket als order ingevuld | Te koppelen |
| Klantproject zonder pakket of order | Klantwerk zonder urenpakket of order | Te koppelen |
| Geldbudget als urenpakket gekozen | Gekoppeld budget is geen urenpakket | Te koppelen |
| Niet aanrekenen op pakket | (geen fout), niet van pakket, niet factureerbaar | Niet aangerekend |

**Automatisatie deal → budget/order.**
- TEST Deal – affiche (order op bestaand budget, € 1.500): order aangemaakt en aan de deal gekoppeld. Daarna weer verwijderd en de deal terug op Offerte gezet, omdat de extra order de cijfers van de acceptatietest zou veranderen.
- TEST Deal – automatisatietest urenpakket (20 u à € 85): budget aangemaakt en gekoppeld. Staat er nog als bewijs.

**Dashboard** (op het moment van de test): totaal te factureren € 8.600, gefactureerd € 3.960, 2 budgetten bijna op, uren deze maand: 37 u urenpakket, 22 u orders, 2 u intern; 0 registraties te koppelen; 2 open deals (€ 5.500).
