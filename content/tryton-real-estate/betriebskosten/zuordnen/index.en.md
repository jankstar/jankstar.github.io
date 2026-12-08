---
title: "7.3 Assigning Operating Costs"
description: "Assigning operating cost documents in Tryton: states Open, Proposed and Confirmed, reset and effect on actual costs, settlement and year-end closing."
weight: 30
---

{{% callout style="info" %}}
This page is not yet complete and will be extended.
{{% /callout %}}

Menu **Betriebskosten › Betriebskosten zuordnen** (assign operating costs). Every posted invoice on an operating-cost account creates an **operating cost document**. Its assignment lines assign the amount to a settlement unit (Kostensammler), a contract or the owner. Only the confirmed assignment turns it into actual costs of the [7.2 Settlement Units]({{% relref "/tryton-real-estate/betriebskosten/kostensammler" %}}).

## List of Documents

![Assigning operating costs, list](bkz-liste.png)

At the top choose **Gesellschaft** (company) and optionally **Konto** (account), **Wirtschaftseinheit** (property), **Lieferant** (supplier), **Von Datum** and **Enddatum** (from/to date); **Ohne Wirtschaftseinheit** (without property) shows documents whose posting has no property. The tabs **Offen**, **Vorgeschlagen**, **Bestätigt** and **Alle** (all) filter by state, for open and proposed with the number of documents.

Documents arise when posting. For postings created before the operating-cost accounts were set up, **Betriebskostenbelege aktualisieren** (update operating cost documents, below the menu entry) creates the missing documents.

## Assigning a Document

![Operating cost document with assignment in state proposed](bkz-beleg.png)

The header shows the data of the posting: **Wirtschaftseinheit**, **Kontiertes Objekt** (booked object), **Vertrag** (contract), **Datum**, **Konto**, **Lieferant**, **Rechnung** (invoice), **Beschreibung** (description) and the amounts **Gebucht** (booked: net plus non-deductible input tax, as posted on the account), **Netto** and **Brutto**; at the top right the **Status**.

In the table **Zuordnung** (assignment) the amount is spread over one or more lines:

| Column | Meaning |
|--------|---------|
| **Ziel** (target) | **Kostensammler** (settlement unit), **Vertrag + Kostensammler** (contract + settlement unit) or **Wirtschaftseinheit (Eigentümer)** (property, owner) for costs that remain with the owner. |
| **Kostensammler** / **Vertrag** | depending on the target |
| **Prozent**, **Netto**, **Brutto** | share of the line in the document |
| **Leistungszeitraum** | service period of the costs |

Below, **Zugeordnet netto/brutto** (assigned) and **Offen netto/brutto** (open) show whether the lines cover the amount completely; **Bestätigt von/am** (confirmed by/on) are filled on confirmation.

The buttons:

- **Vorschlagen** (propose): creates the lines anew. If the account belongs to exactly one cost type with exactly one matching settlement unit, the document goes there at 100 % (when posted to a rental object with contract, to this contract). Otherwise the assignment of the last confirmed document of the same property is taken over, alternatively that of another property.
- **Nach Leistungszeitraum aufteilen** (split by service period): splits the document by a service period onto the settlement units of the affected settlement periods, e.g. an insurance across the year end.
- **Aus Historie übernehmen** (take over from history): takes over the assignment of an earlier document. The list **Frühere Zuordnungen** (earlier assignments) below shows the confirmed documents with the same account and supplier – first of the own, then of other properties – with their assignment.
- **Bestätigen** (confirm): see state **Bestätigt** below.

## States of a Document

An operating cost document has exactly three states:

| State | Arises | Meaning |
|-------|--------|---------|
| **Offen** (open) | when the invoice is posted | The document has no assignment yet, or the assignment lines do not exactly add up to the amount (net and gross). |
| **Vorgeschlagen** (proposed) | automatically, as soon as the lines add up exactly to the amount of the document | Regardless of whether the lines were created via **Vorschlagen** (propose), **Aus Historie übernehmen** (take over from history), **Nach Leistungszeitraum aufteilen** (split by service period) or by hand. If a line is changed so that the sum no longer matches, the document falls back to **Offen**. |
| **Bestätigt** (confirmed) | with the button **Bestätigen** (confirm) | Beforehand it is checked again whether the sum is correct and every line is complete (e.g. settlement unit or contract set). **Bestätigt am/von** (confirmed on/by) are stored; the lines can no longer be changed. |

## Reset

**Zurücksetzen** (reset) brings a confirmed document back to **Vorgeschlagen**. This is only possible as long as the billing unit is not yet **fertig zur Abrechnung** (ready for billing) or **abgerechnet** (billed), see [7.1 Billing Units]({{% relref "/tryton-real-estate/betriebskosten/abrechnungseinheit" %}}).

## Effect

- Only **confirmed** assignments go into the actual costs of the settlement units and thus into the settlement, see [7.6 Performing the Operating Cost Settlement]({{% relref "/tryton-real-estate/betriebskosten/abrechnung" %}}).
- The state **fertig zur Abrechnung** (ready for billing) requires that all documents with lines on this billing unit are confirmed.
- In the [7.7 Operating Cost Reconciliation]({{% relref "/tryton-real-estate/betriebskosten/abstimmung" %}}) open and proposed documents appear as “not or not confirmed assigned”.
- In the process **Jahresabschluss** (year-end closing) the step **Betriebskostenbelege des Jahres bestätigen** (confirm the operating cost documents of the year) is only done when all documents of the fiscal year are confirmed, see [4.5 Year-End Closing]({{% relref "/tryton-real-estate/rechnungswesen/abschluss" %}}).
