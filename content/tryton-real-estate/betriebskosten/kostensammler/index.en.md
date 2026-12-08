---
title: "7.2 Settlement Units"
description: "Settlement units (Kostensammler) in Tryton: costs per cost type and billing unit, allocation rule, vacancy, rental objects, measurements, cost distribution and errors with missing meter values."
weight: 20
---

{{% callout style="info" %}}
This page is not yet complete and will be extended.
{{% /callout %}}

Menu **Immobilien › Betriebskosten › Kostensammler** (settlement unit). A **settlement unit** collects the costs of one **cost type** (e.g. property tax, waste collection, caretaker) within a [7.1 Billing Unit]({{% relref "/tryton-real-estate/betriebskosten/abrechnungseinheit" %}}) and defines how they are allocated to the rental objects. The actual costs come from the confirmed assignments of the operating cost documents, see [7.3 Assigning Operating Costs]({{% relref "/tryton-real-estate/betriebskosten/zuordnen" %}}).

## List of Settlement Units

![Settlement units, list](ks-liste.png)

At the top choose **Gesellschaft** (company) and optionally **Wirtschaftseinheit** (property). The list shows per settlement unit the property, **Abrechnungseinheit** (billing unit), start date, name, state, **Kostenart** (cost type), **Umlageregel** (allocation rule) and **Bemessungstyp** (measurement type). Settlement units whose cost distribution has an **error** are highlighted in red (see [Errors in the Cost Distribution](#errors-in-the-cost-distribution)).

## Editing a Settlement Unit

The header shows **Aktiv**, **Reihenfolge** (sequence), **Name**, **Status** (as the billing unit) and **Unterstatus** (sub-state: state of the cost distribution). The cost distribution is created at the billing unit with **Kostenanteile berechnen** (calculate cost shares).

### Tab Detail

![Settlement unit, tab Detail](ks-detail.png)

| Field | Meaning |
|-------|---------|
| **Abrechnungseinheit**, **Startdatum**, **Endedatum**, **Kostenart** | assignment and period |
| **Umlageregel** (allocation rule) | how the costs are distributed, see table below |
| **Umlage bei Leerstand** (allocation during vacancy) | **Umlage auf Eigentümer** (by owner): vacancy shares are borne by the owner; **Keine Umlage (alle Kosten trägt der Mieter)** (all costs borne by the tenants): costs are only distributed to let objects |
| **Bemessungstyp** (measurement type) | for allocation by measurement, e.g. Wohn/Nutzfläche (living/usable area) |
| **Plankosten brutto/netto** | planned costs |
| **Ist-Kosten brutto/netto** | total of the confirmed assignments |
| **… aus Verweisen** (from references) | planned and actual costs of other settlement units that refer to this one with **Umlage über Kostensammler** and are distributed here |
| **Gesamtwert**, **Gesamtzeit (Tage)** | total of the measurement values and length of the period, denominator of the distribution |
| **Vorgänger** (predecessor) | settlement unit of the previous period |
| **Heizkostenabrechnung** (heating cost billing) | **Keine Anwendung** (not applicable), **Zentrale Heizungsanlage** (central heating) or **Zentrale Warmwasseranlage** (central hot water), split according to HeizkostenV |
| **BVED-Kostenartenschlüssel**, **BVED Brennstoffdaten (B-Satz)** | for the [7.10 External Billing (BVED)]({{% relref "/tryton-real-estate/betriebskosten/externe-abrechnung" %}}) |

Allocation rules:

| Umlageregel | Distribution |
|-------------|--------------|
| **Umlage nach Bemessung** (by measurement) | by a measurement type, e.g. living/usable area |
| **Umlage nach Verbrauch** (by consumption) | by meter readings or measured values |
| **Umlage per Mietobjekt** (per rental unit) | equal parts per rental object |
| **Umlage durch externe Abrechnung** (from external billing) | result of a metering service, e.g. heating costs |
| **Umlage über Kostensammler** (via settlement unit) | no distribution of its own; the costs go to the reference settlement unit and are distributed there |
| **keine Umlage** (no allocation) | the costs remain with the owner |

At the bottom the table **Kostenverteilung** (cost distribution) shows per rental object or contract and period the **Zeitanteil** (time share in days), **Anteil (Wert)** (value share), **Verbrauch (Anteil)** (consumption share), planned costs and current costs.

### Tab Mietobjekte (Rental Objects)

![Settlement unit, tab Mietobjekte](ks-mietobjekte.png)

**Reg-Ex Objekt** is a regular expression on the names of the rental objects, e.g. `Wohnung|Einzelhandel` for all flats and retail units. The table **Objekte** shows the rental objects found, below it the **Kostenverteilung** and the **Betriebskostenzuordnungen** (assignments) of this settlement unit.

### Tab Bemessungen (Measurements)

![Settlement unit, tab Bemessungen](ks-bemessungen.png)

The measurements of the rental objects (**von** (from), **Bemessungstyp**, **Wert** (value), **Symbol**) that go into the distribution; their total is the **Gesamtwert**. The measurements themselves are maintained at the rental objects, see [5.3 Rental Objects]({{% relref "/tryton-real-estate/stammdaten/mietobjekt" %}}).

The tab **CO2 Kosten** belongs to the split under CO2KostAufG, see [7.5 CO₂ Costs]({{% relref "/tryton-real-estate/betriebskosten/co2-kosten" %}}).

## Errors in the Cost Distribution

![Cost distribution with state error](ks-fehler.png)

If a line of the cost distribution cannot be calculated, it gets the state **Fehler** (error) with a **Fehlermeldung** (error message); the settlement unit is highlighted in red in the list. In the figure, with **Umlage nach Verbrauch** the meter value for the final consumption of a rental object at the end of the period is missing (“Messwert … nicht ermittelt”). Remedy: enter the meter reading, see [5.5 Meters and Meter Readings]({{% relref "/tryton-real-estate/stammdaten/zaehler" %}}), and **Kostenanteile berechnen** again at the billing unit. As long as a line is in error, the billing unit cannot be set to **fertig zur Abrechnung** (ready for billing).

States of the cost distribution (**Unterstatus**): **Vorbereitung** (preparation), **Ausgewählt** (selected), **geschätzte Aufteilung** (estimated value share), **Ist Aufteilung** (value share), **Keine Umlage** (no allocation) and **Fehler** (error).
