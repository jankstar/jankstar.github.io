---
title: "7.1 Billing Units"
description: "Billing units in Tryton: operating and heating cost settlement per property and period, list, states from draft to billed."
weight: 10
---

{{% callout style="info" %}}
This page is not yet complete and will be extended.
{{% /callout %}}

Menu **Immobilien › Betriebskosten › Abrechnungseinheit** (billing unit). A **billing unit** combines the operating costs of a property for one settlement period, e.g. “Kalte Betriebskosten” (cold operating costs) and “Heizkosten” (heating costs) per calendar year. It contains the [7.2 Settlement Units]({{% relref "/tryton-real-estate/betriebskosten/kostensammler" %}}), distributes their costs to the rental objects and contracts and is the basis of the [7.6 Operating Cost Settlement]({{% relref "/tryton-real-estate/betriebskosten/abrechnung" %}}).

## List of Billing Units

![Billing units, list](ae-liste.png)

At the top choose **Gesellschaft** (company) and optionally **Wirtschaftseinheit** (property). The tabs **In Arbeit** (in progress: all not yet billed), **Abgerechnet** (billed) and **Alle** (all) filter by state. The list shows per billing unit the property, **Startdatum** (start date), **Name**, **Summe Plankosten** (total planned costs) and **Status**.

Highlighted in green are the billing units to be billed next: state **Aufgeteilt** or **fertig zur Abrechnung** with the earliest not yet billed start date of the property.

If **gemeinsame Abrechnung** (collective billing) is set for the property, all billing units with the same start date are billed together at the property, see [5.1 Property – Tab Billing Units]({{% relref "/tryton-real-estate/stammdaten/wirtschaftseinheit" %}}).

## States

| State | Meaning |
|-------|---------|
| **Entwurf** (draft) | The billing unit is created and set up with settlement units and types of use. |
| **freigegeben** (approved) | The setup is complete; at least one settlement unit and the types of use are required. |
| **Selektiert** (selected) | With **Auswählen** (select) the rental objects and contracts to be settled are selected for the settlement units. |
| **Aufgeteilt** (distributed) | With **Kostenanteile berechnen** (calculate cost shares) the cost shares are calculated; then **Abrechnungsergebnis berechnen** (calculate settlement result) creates the settlement results; among other things a prerequisite for the [7.7 Operating Cost Reconciliation]({{% relref "/tryton-real-estate/betriebskosten/abstimmung" %}}). |
| **fertig zur Abrechnung** (ready for billing) | Checked with **Fertig zur Abrechnung**: all invoices posted, all documents with lines on this billing unit confirmed (see [7.3 Assigning Operating Costs]({{% relref "/tryton-real-estate/betriebskosten/zuordnen" %}})), settlement results exist and their sum equals the sum of the cost shares. |
| **abgerechnet** (billed) | The settlement has been created. |

## Editing a Billing Unit

The header shows **Startdatum** (start date), **Aktiv** (active), **Beschreibung** (description) and **Status** as well as the totals of the billing unit:

| Field | Meaning |
|-------|---------|
| **Summe Plankosten** | planned costs of all settlement units |
| **Summe Ist-Kosten** | actual costs from the confirmed assignments = actual costs owner + actual costs distributed |
| **Summe Ist-Kosten Eigentümer** | part borne by the owner (vacancy, flat rate) |
| **Summe Ist-Kosten verteilt** | part distributed to the tenants |
| **Summe Vorauszahlungen** | tenants' advance payments in the settlement period |
| **Summe Forderung/Gutschrift** | actual costs distributed − advance payments; negative means a credit for the tenants |

At the bottom are the buttons for the work steps in this order: **Auswählen**, **Kostenanteile berechnen**, **Abrechnungsergebnis berechnen** and **Fertig zur Abrechnung**, see [States](#states).

### Tab Kostensammler (Settlement Units)

![Billing unit, tab Kostensammler](ae-kostensammler.png)

The settlement units of the billing unit with start date, sequence, **Kostenart** (cost type), planned and actual costs gross, state, **Umlageregel** (allocation rule), **Bemessungstyp** (measurement type) and unit, see [7.2 Settlement Units]({{% relref "/tryton-real-estate/betriebskosten/kostensammler" %}}).

### Tab Betriebskostenzuordnungen (Assignments)

![Billing unit, tab Betriebskostenzuordnungen](ae-zuordnungen.png)

All assignment lines of the operating cost documents to the settlement units of this billing unit with document date, document, supplier, document state, target, settlement unit and contract, see [7.3 Assigning Operating Costs]({{% relref "/tryton-real-estate/betriebskosten/zuordnen" %}}). Only confirmed lines count as actual costs.

### Tab Kostenanteile (Cost Shares)

![Billing unit, tab Kostenanteile](ae-kostenanteile.png)

The shares calculated with **Kostenanteile berechnen** per settlement unit, rental object or contract and period with **Zeitanteil** (time share in days), **Anteil (Wert)** (value share), **Verbrauch (Anteil)** (consumption share), planned costs and current costs, see [7.4 Cost Shares and Allocation Keys]({{% relref "/tryton-real-estate/betriebskosten/kostenanteile" %}}).

### Tab Vorauszahlungen (Advance Payments)

![Billing unit, tab Vorauszahlungen](ae-vorauszahlungen.png)

The cash-flow lines of the contracts with the condition types of the billing unit (tab **Detail**) in the settlement period, with document date, contract, state, value, tax and total.

### Tab Abrechnungsergebnis (Settlement Result)

![Billing unit, tab Abrechnungsergebnis](ae-ergebnis.png)

One result per contract or vacancy, rental object and period with planned costs, actual costs, advance payments and **Forderung/Gutschrift** (receivable/credit); it is created with **Abrechnungsergebnis berechnen** and is the basis of the [7.6 Operating Cost Settlement]({{% relref "/tryton-real-estate/betriebskosten/abrechnung" %}}).

The tabs **Mietobjekte** (rental objects), **Buchungen** (moves) and **Aufgaben und Prozesse** (tasks and processes) show the rental objects included, the moves of the settlement and the related tasks.

### Tab Detail

![Billing unit, tab Detail](ae-detail.png)

| Field | Meaning |
|-------|---------|
| **Gesellschaft**, **Wirtschaftseinheit**, **Endedatum** | company, property and end of the settlement period |
| **Berechnungsmethode** (calculation method) | **Leistungsprinzip** (accrual basis, operating cost settlement under BetrKV) or **Abflussprinzip** (cash basis) |
| **Abrechnungsart** (billing type) | **Soll-Abrechnung** (planned billing): all non-cancelled invoice lines, including open ones; **Ist-Abrechnung** (actual billing): only paid invoice lines, e.g. for the WEG annual statement |
| **externe Abrechnung** (external billing) | the distribution comes from a metering service, see [7.10 External Billing (BVED)]({{% relref "/tryton-real-estate/betriebskosten/externe-abrechnung" %}}) |
| **ID Abrechnungslauf**, **Vorgänger** (predecessor) | reference to the billing run and to the billing unit of the previous period |
| **Konditionstyp** (condition type) | condition types of the contracts whose cash flow counts as advance payment, e.g. “Betriebskosten VZ (monatlich)” |
