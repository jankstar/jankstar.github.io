---
title: "7.7 Operating Cost Reconciliation"
description: "Operating cost reconciliation in Tryton: check per property and settlement period, tabs settlement units, settlement and account check, notes, report and evidence for the year-end closing."
weight: 70
---

{{% callout style="info" %}}
This page is not yet complete and will be extended.
{{% /callout %}}

Menu **Betriebskosten › Betriebskostenabstimmung** (operating cost reconciliation). The reconciliation checks per **Wirtschaftseinheit** (property) and **settlement period** whether the posted operating costs are completely assigned, distributed, settled and reclassified. A settlement period comprises all billing units of the property with the same start, e.g. “Kalte Betriebskosten” and “Heizkosten” from 01.01.2025.

![Operating cost reconciliation, list](bka-einstieg.png)

The reconciliation is a check, not a posting: it changes no data but records a checked state.

## Purpose and Timing

**When:**

- **After every settlement** of a billing unit, as a check of settlement invoices and reclassifications.
- **At the year-end closing** for every property whose billing units end in the fiscal year.
- If needed **before the settlement**, to see open documents and missing distributions early.

**What for:**

1. **Evidence for the year-end closing:** the printout shows which state was computed when, by whom and with which result. If overridden, it also shows which notes were open (e.g. heating costs not yet settled).
2. **Auditors and tax advisers:** auditors, tax advisers or tax inspectors want to see that the operating-cost accounts balance at the property. This is shown by the **Kontenprobe** (account check) and the remaining **input tax**.
3. **Owners:** when managing for third parties, the report explains which costs were allocated and which remain with the owner (vacancy, not allocable, without allocation).
4. **Filing:** the reconciliation is overwritten with every calculation; the printout records the state at the time of the settlement or the year-end closing.

Tenants do not receive the reconciliation; for them the operating cost statement per contract remains.

## Prerequisites

- The user belongs to the group **Abrechnung** (settlement) or **Administration**. Only these groups may create and calculate reconciliations; all others can only view them, see [2.3 Users, Login and Permissions]({{% relref "/tryton-real-estate/system/benutzer" %}}).
- Every cost type has its operating-cost account (per company). Only postings on these accounts become operating cost documents.
- The billing units of the period exist and have calculated their cost shares (state at least **Aufgeteilt**, distributed), see [7.1 Billing Units]({{% relref "/tryton-real-estate/betriebskosten/abrechnungseinheit" %}}).
- The operating cost documents of the period are assigned and **confirmed**; only confirmed assignments count, see [7.3 Assigning Operating Costs]({{% relref "/tryton-real-estate/betriebskosten/zuordnen" %}}).

## Procedure

1. **Check the documents:** in **Betriebskosten › Betriebskosten zuordnen** the tabs **Offen** (open) and **Vorgeschlagen** (proposed) show the number of documents. Filter on property and period and confirm all documents. If an invoice concerns two settlement years, use **Nach Leistungszeitraum aufteilen** (split by service period).
2. **Create the reconciliation:** open **Betriebskosten › Betriebskostenabstimmung**, create a new record and choose the **Wirtschaftseinheit**. The **Beginn** (start) is preset with the start of the latest billing unit; change it to the desired period if needed, e.g. 01.01.2025. Save. There is only one reconciliation per property and start; if it exists, open it and calculate it again.
3. **Calculate:** the button **Berechnen** (calculate) reads documents, assignments, cost shares, settlement results, invoices and reclassifications and stores the result with **Berechnet am/von** (computed at/by). Only then do the tabs **Kostensammler**, **Abrechnung**, **Kontenprobe** and **Protokoll** hold values; before that all amounts and the **Prüfstatus** (check status) are empty. If there is no billing unit with exactly this start, the calculation stops with a message.
4. **Read check status and log:** at the top is the **Prüfstatus** **In Ordnung** (OK) or **Hinweise** (notes). The tab **Protokoll** (log) lists every note; what to do is described under [Notes and What to Do](#notes-and-what-to-do).
5. **Check the three tabs:** settlement units, settlement and account check. Open lines with state **Hinweis** by double-click: the line form shows the documents, assignments, cost shares, settlement results and moves behind the figure in separate tabs.
6. **Fix the causes and recalculate:** correct the cause in the respective process (assignment, cost shares, settlement, posting) and **Berechnen** again, until only deliberately accepted notes remain.
7. **Print and file,** see [Printing and Filing the Report](#printing-and-filing-the-report).
8. **Year-end closing:** if all reconciliations of the fiscal year are **In Ordnung**, the process step completes itself, otherwise it is done by hand, see [Reconciliation in the Year-End Closing](#reconciliation-in-the-year-end-closing).

Further ways to the reconciliation:

- In a property or billing unit via **Verknüpfen › Betriebskostenabstimmung** (relate). The list shows only the existing reconciliations of this property or billing unit; new ones can be created there as well.
- In the process **Jahresabschluss** (year-end closing) at the step **Betriebskosten abstimmen** with **Aktion ausführen** (run action). This opens the same list.

{{% callout style="warning" title="The Reconciliation Is a Snapshot" %}}
If something changes after the calculation – an assignment, cost shares, a settlement or a cancellation – the reconciliation stays unchanged. Only the recalculated state counts for report and year-end closing.
{{% /callout %}}

## Tab Kostensammler (Settlement Units)

![Operating cost reconciliation, tab Kostensammler](bka-kostensammler.png)

One line per settlement unit of the billing units, amounts gross. The basis are the confirmed assignment lines, not whole documents: a split document counts in each period only with its part.

| Column | Meaning | Target |
|--------|---------|--------|
| **Zugeordnet** (assigned) | Confirmed assignments to this settlement unit (gross; **Zugeordnet netto** can be shown). | equals the invoices |
| **Davon direkt** (thereof direct) | Assigned to a contract or posted directly to a rental object; these costs go to contract or rental object without distribution. | – |
| **Weitergereicht** (passed on) | Allocation via another settlement unit: negative at the passing one, positive at the receiving one. | sum 0 |
| **Verteilt an Mieter** (distributed to tenants) | Cost shares with contract (without flat rate). | – |
| **Leerstand / Pauschale** (vacancy / flat rate) | Cost shares without contract or with flat-rate contract; the owner bears these costs. | – |
| **Davon Vorsteuer Gewerbe** (thereof input tax commercial) | For commercial units with option rate 100 % cost shares are distributed net; this column converts them to gross. | – |
| **Nicht verteilt** (not distributed) | Assigned + passed on − direct − tenants − vacancy − input tax commercial. | 0 (rounding up to 1 cent per cost share) |
| **Aus anderen Zeiträumen** (from other periods) | Part of the assignments whose document is dated outside the period. | information |

Below are four summary lines:

- **Eigentümer, nicht umlagefähig** (owner, not allocable): assignments with target property, e.g. the maintenance part of a caretaker invoice.
- **In andere Zeiträume** (to other periods): parts of documents of this period assigned to settlement units of other years.
- **Nicht oder nicht bestätigt zugeordnet** (not or not confirmed assigned): open and proposed documents of the property in the period. Target: 0.
- **Betriebskostenbuchungen ohne Wirtschaftseinheit** (operating-cost postings without property): concerns the whole company, not only this property. Target: 0.

## Tab Abrechnung (Settlement)

One total line per billing unit, below it one line per settlement result (contract or vacancy, rental object, period).

| Column | Meaning |
|--------|---------|
| **Kosten Ergebnis** (result costs) | Actual costs of the settlement result including direct costs. |
| **Abgerechnet** (settled) | Actual-cost lines of the posted settlement invoices to the tenant; for vacancy and flat rate there is no invoice. |
| **Umbuchung erwartet** (reclassification expected) | Amount the cost reclassification must post from the property to the rental object (only for a settled billing unit). |
| **Umgebucht** (reclassified) | Actually posted debit cost lines of the reclassification at the rental object. |
| **Differenz** (difference) | For tenants: result costs − settled; for all: expected − posted reclassification. Target: 0. |

A billing unit that is not yet settled appears with a note; before the settlement this is normal.

## Tab Kontenprobe (Account Check)

The account check calculates in posted amounts, i.e. as the costs stand on the accounts: net plus non-deductible input tax. It explains why costs remain at the property after the settlement:

**Gebucht an der Wirtschaftseinheit** (posted at the property) − **Umgebucht** (reclassified) = **Rest an der Wirtschaftseinheit** (remainder at the property)

The remainder must be explained by the **Erwarteter Rest** (expected remainder):

| Item | |
|------|---|
| Owner, not allocable | + |
| Not distributed | + |
| Not yet reclassified (billing units not yet settled) | + |
| To other periods | + |
| From other periods | − |
| Not assigned | + |
| **= Expected remainder** | |

- **Differenz** (difference) is the rounding remainder of the option rate: the original invoices were posted with the mixed rate at the invoice date, the reclassification with the rate at the settlement date. A few cents are normal and only information.
- **Vorsteuer an der Wirtschaftseinheit** (input tax at the property) is the input tax deducted on the documents less the input tax relieved by the reclassification. It belongs to the costs remaining at the property and is only information.

Before the settlement the remainder typically consists of **not yet reclassified** and **not distributed** (e.g. heating costs without metering-service import); the difference is 0.00.

## Notes and What to Do

![Operating cost reconciliation, tab Protokoll](bka-protokoll.png)

In the figure the settlement is still open: the heating costs are not distributed without metering-service import, both billing units are not yet settled.

Notes block nothing; they show where the reconciliation does not balance.

| Note in the log | Cause | What to do |
|-----------------|-------|------------|
| “… document(s) of the period not or not confirmed assigned” | Open or proposed documents of the property in the period. | Assign and confirm in **Betriebskosten zuordnen**. |
| “Settlement unit … not distributed” | Cost shares missing or outdated; with metering-service billing the import is missing. | Recalculate cost or value shares at the billing unit; import the metering-service results. |
| “The billing unit … is not yet settled” | The settlement is still pending. | Settle. If the settlement only follows in the next year, accept and override in the year-end closing. |
| “Billing unit …: difference between settlement results and settlement invoices or cost reclassifications” | Settlement invoice in draft or cancelled, reclassification missing. | Open the line with the note, check invoice or move; if necessary cancel and redo the settlement. |
| “… operating-cost posting(s) of the period without property” | Posting on an operating-cost account without property (a warning appeared when posting). | Cancel the posting and post again with property. |

Settlement units with the allocation rule **keine Umlage** (no allocation) create no note: their costs deliberately remain with the owner.

## Special Cases

**Service period across the year end:** an insurance from 01.10.2025 to 30.09.2026 is posted on 01.10.2025 with € 1,200.00. With **Nach Leistungszeitraum aufteilen** about € 302 go to the settlement unit 2025 and about € 898 to the settlement unit 2026. In the reconciliation 2025 the € 898 appear under **In andere Zeiträume** and remain at the property until the settlement 2026; in the reconciliation 2026 they appear under **Aus anderen Zeiträumen**. Both account checks balance. The deferral at 31.12. is posted in the year-end closing, see [4.5 Year-End Closing]({{% relref "/tryton-real-estate/rechnungswesen/abschluss" %}}).

**Heating costs via a metering service:** with external billing the imported settlement results count as distribution. As long as there is no import, the heating costs appear under **Nicht verteilt**, see [7.10 External Billing (BVED)]({{% relref "/tryton-real-estate/betriebskosten/externe-abrechnung" %}}).

**Costs posted directly to a rental object** appear under **Davon direkt**, are not reclassified and do not count towards **Gebucht an der Wirtschaftseinheit**.

## Printing and Filing the Report

1. Open the reconciliation or mark several in the list.
2. Choose **Drucken › Betriebskostenabstimmung (de)** (print).
3. The report (A4 landscape) contains per reconciliation: header with property, period, billing units, computed at/by and check status; table of settlement units with total; settlement and reclassification per result; account check; log. Several reconciliations each start on a new page.

   ![Report operating cost reconciliation, first page](bka-bericht.png)

4. File the PDF with the year-end closing documents of the property. For overridden notes, briefly record why they were accepted.

## Reconciliation in the Year-End Closing

In the process **Jahresabschluss** (year-end closing) on the fiscal year the step is called **Betriebskosten abstimmen**; **Aktion ausführen** opens the list of reconciliations, see [4.5 Year-End Closing]({{% relref "/tryton-real-estate/rechnungswesen/abschluss" %}}).

| Situation | Behaviour |
|-----------|-----------|
| For every property with billing units ending in the fiscal year there is a calculated reconciliation with check status **In Ordnung**. | The step is done automatically (daily run or **Prüfen** (check) on the process). |
| A reconciliation is missing or has **Hinweise**, e.g. because the operating cost settlement is only created in the following year. | Set the step **done** by hand: a warning appears that the done condition of the step is not met and asks whether to do it anyway. After confirming, the step is done and the **Ergebnis** (result) says that it was done by hand although the done condition was not met. On cancel it stays open. |

When overriding, add the reason in the field **Ergebnis**, e.g. “Settlement 2025 in June 2026”.
