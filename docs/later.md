# Latere koppelingen

Niet gebouwd, wel voorbereid. ID's van tabellen en velden staan in [ids.json](ids.json).

## ClickUp → tijdsregistraties

Voorbereid:
- Tijdsregistraties: **ClickUp-ID** (unieke ID van de ClickUp-registratie), **ClickUp-taak**, **ClickUp-taak-ID**, **Herkomst** (Handmatig / ClickUp / Import).
- Projecten: **ClickUp-lijst-ID**, **Standaardbudget**.
- Medewerkers: **ClickUp-user-ID**.

Werking:
1. ClickUp-webhook (taskTimeTrackedUpdated) → een Baserow-automatisatie met HTTP-trigger, of een kleine tussenservice.
2. Zoek het project op ClickUp-lijst-ID en de medewerker op ClickUp-user-ID.
3. Bestaat de ClickUp-ID al: bijwerken. Anders: nieuwe rij met Herkomst = ClickUp.
4. Urenpakket = het standaardbudget van het project, **alleen als dat een urenpakket is**. Is het standaardbudget een geldbudget, dan hoort de tijd bij een order: laat leeg. De registratie verschijnt dan vanzelf bij "Te koppelen".
5. Geen standaardbudget → leeg laten → "Te koppelen".

Let op: Baserow dwingt geen unieke waarde af. De tussenstap moet eerst zoeken op ClickUp-ID.

## ClickUp-lijsten → projecten

Nieuwe lijst (webhook listCreated) → rij in Projecten met Naam, ClickUp-lijst-ID en Klant (via **ClickUp-folder-ID** in Bedrijven).

## Deals en HubSpot

Deals hebben **ClickUp-ID** en **HubSpot-ID**; Bedrijven en Personen hebben **HubSpot-ID**. Synchroniseren op die ID's. De omzetting bij Gewonnen werkt dan ongewijzigd.

## GrandTotal / Peppol

Export van een factuur: alle lijnen met Factuur = X (Tijdsregistraties, Orders, Onkosten) met omschrijving, aantal (uren) en bedrag. Het nummer uit GrandTotal komt terug in **GrandTotal-nummer** en de status gaat naar In GrandTotal.

## Toggl: eenmalige import

- Budgetten: **Toggl-ID** en **Startverbruik** (het verbruik van vóór de tracker, in uren of euro).
- Medewerkers: **Toggl-ID**.
- Kies per lopend pakket: alleen het verbruik als Startverbruik importeren (eenvoudig, aangeraden), of de registraties zelf met Herkomst = Import. Doe niet allebei, anders telt het verbruik dubbel.
