---
title: "4.5 Year-End Closing"
description: "Year-end closing in Tryton for property management: create the next year, closing entries for operating costs, balance the income accounts, close periods and fiscal year."
weight: 50
---

{{% callout style="info" %}}
This page is not yet complete and will be extended.
{{% /callout %}}

This page describes the year-end closing as a list in the order of the work steps. The example is the closing year 2025 with the following year 2026. The accounts come from the **Kontenrahmen der Wohnungswirtschaft (WoWi)**.

The module supports the year-end closing with the process **Jahresabschluss** (year-end closing), started on the fiscal year under Rechnungswesen › Einstellungen › Geschäftsjahre, action **Prozess starten** (start process). Its steps largely correspond to this list; the module recognises many of them as done by itself, see [10.2 Processes]({{% relref "/tryton-real-estate/aufgaben-prozesse/prozesse" %}}).

## 1. Create the Following Year

**Function:** Rechnungswesen › Einstellungen › Geschäftsjahre › **Jahresübernahme** (renew fiscal year), see [2.5.1 Accounting – Fiscal Year]({{% relref "/tryton-real-estate/system/einstellungen/rechnungswesen" %}}).

- **Enter:** previous year 2025, name “2026”, 01.01.–31.12.2026, tick **Nummernkreise zurücksetzen** (reset sequences).
- **What happens:** Tryton creates the fiscal year with 12 periods, plus copies of the sequences for moves and invoices, starting again at 1.
- **Watch out:**
  - In the name of the copies the name of the previous year is replaced by that of the following year, e.g. “2025/1 - Buchungssatz” → “2026/1 - Buchungssatz”. This only works if the name contains the full name of the fiscal year. The prefix is kept and must be adapted by hand, e.g. “251” → “261”, see [2.4 Sequences]({{% relref "/tryton-real-estate/system/nummernkreise" %}}).
  - The following year is needed before the closing anyway: for the January rents, for the operating-cost statement of the closing year (it is only posted in the following year) and as key date for reports.

## 2. Post All Transactions of the Closing Year

- Periodic posting of the contracts up to 31.12.2025 (Verträge › period. Buchung Verträge).
- Supplier invoices: post all; post or delete invoices in draft.
- Post payments and bank statements up to 31.12.2025, see [4.2 Payments]({{% relref "/tryton-real-estate/rechnungswesen/zahlungen" %}}).
- Depreciation (if assets are kept): Anlagen › Abschreibungsbuchungssätze erstellen with date 31.12.2025.
- Post or delete moves in draft. Otherwise the period cannot be closed.

## 3. Reconcile Open Items

- Rechnungswesen › Abschlussarbeiten › **Konten abstimmen** (reconcile accounts): reconcile payments and invoices per party.
- Auswertungen › **Fälligkeitsliste** (aged balance): check open receivables and payables at 31.12.2025. This shows rent arrears and possible value adjustments.

## 4. Real-Estate Closing Entries

Beforehand, confirm the operating cost documents of the year, see [7.3 Assigning Operating Costs]({{% relref "/tryton-real-estate/betriebskosten/zuordnen" %}}), and calculate the operating cost reconciliation per property, see [7.7 Operating Cost Reconciliation]({{% relref "/tryton-real-estate/betriebskosten/abstimmung" %}}).

The module does not create the following entries automatically. They are entered under Rechnungswesen › Erfassung › **Buchungen erfassen** with date 31.12.2025.

- **Operating costs not yet settled:** the statement only follows in the next year (deadline 12 months, § 556 (3) BGB). The allocable costs of the closing year from accounts 8000, 8002 and 8910 are therefore capitalised. The amount comes from the actual costs of the cost collectors; only the allocable part is taken.

  | Debit | Credit |
  |-------|--------|
  | 1500 Noch nicht abgerechnete Betriebskosten | 6460 Bestandserhöhungen bei noch nicht abgerechneten Betriebskosten |

- **Tenants' advance payments:** they are already on 4310 Anzahlungen auf unfertige Leistungen, because the condition types 2000, 3000 and 9000 post there. Only a reconciliation is needed. With the statement in the following year, 1500 is released via 6480 Bestandsverminderungen and offset against 4310.
- **Deposits:** reconcile 4391 Mietkautionen with the deposit or trust accounts.
- **Further:** value adjustments on doubtful rent receivables, provisions (e.g. closing and audit costs), deferrals for costs paid in advance for the following year.
- **VAT:** advance return for December and figures for the annual return via Auswertungen › **Steuerkennziffern** (tax codes, period 2025).

## 5. Control Reports

- Auswertungen › **Kontenblätter** (trial balance) for 01.01.–31.12.2025.
- Auswertungen › **Gewinn- und Verlustrechnung** (income statement) for 2025.
- Auswertungen › **Bilanz** (balance sheet) at 31.12.2025; the date is initially today.
- **Watch out:** assets − liabilities equals the result of the income statement. Up to step 7 this is normal in Tryton.

## 6. Prepare the Closing

Step 7 needs a journal and an adjustment period.

### Journal “Jahresabschluss”

Rechnungswesen › Einstellungen › Journale › **Journale**, new record:

| Field | Value |
|-------|-------|
| Name | Jahresabschluss |
| Code | e.g. JA |
| Type | Saldenvortrag (situation) |

Nothing else is needed. The move number comes from the sequence of the fiscal year. The journal is reused every year.

### Adjustment Period

Rechnungswesen › Einstellungen › **Geschäftsjahre**, open fiscal year 2025, tab **Perioden**, new line:

| Field | Value |
|-------|-------|
| Name | Abschluss 2025 |
| Start / End | both 31.12.2025 |
| Type | Berichtigung (adjustment) |
| Sequence | leave empty – the one of the fiscal year applies |

The adjustment period may overlap with the December period; this is allowed for this type. Normal moves still go to December. Only the closing move from step 7 goes to the adjustment period and can be selected there.

## 7. Balance the Income Accounts

**Function:** Rechnungswesen › Abschlussarbeiten › **Erfolgskonten abschließen** (balance non-deferral accounts)

| Field | Value |
|-------|-------|
| Fiscal year | 2025 |
| Journal | Jahresabschluss (Saldenvortrag) |
| Period | Abschluss 2025 (Berichtigung) |
| Credit and debit account | 3410 Jahresüberschuss/Jahresfehlbetrag |

- **What happens:** Tryton creates a move that sets all revenue and expense accounts (classes 6–9) to zero and posts the result to 3410. Then **post** this move.
- **Afterwards:** the balance sheet at 31.12.2025 is balanced and the income accounts are zero.

{{% callout style="warning" %}}
Only run it when all moves of the closing year from steps 2 and 4 are entered. Later corrections require a new run.
{{% /callout %}}

## 8. Close the Periods

**Function:** Rechnungswesen › Abschlussarbeiten › **Buchungszeiträume abschließen** (close periods), January to December 2025 and the adjustment period.

- **What happens:** no more moves can be posted in closed periods.
- **Watch out:** there must be no moves in draft in the period. A closed period can be reopened as long as the fiscal year is open.

## 9. Close the Fiscal Year

**Function:** Rechnungswesen › Abschlussarbeiten › **Geschäftsjahre abschließen** (close fiscal years), fiscal year 2025.

- **What happens:**
  - All periods are closed.
  - Tryton stores the closing balances of all balance-sheet accounts as deferrals. These are automatically the opening balances of the following year; no opening entry is needed.
- **Watch out:** Tryton stops if an income account still has a balance. Then run step 7 first. Earlier fiscal years must be closed.

## 10. After the Closing (Following Year)

- **Appropriation of the result** after resolution, as a move in the following year:

  | Debit | Credit |
  |-------|--------|
  | 3410 Jahresüberschuss/Jahresfehlbetrag | 3400 Gewinnvortrag/Verlustvortrag or 3340 Andere Gewinnrücklagen |

  For a net loss the other way round.
- **Operating-cost statement** of the closing year: create the statement, statement invoices to the tenants, release 1500/6480 and 4310.
- **Check:** compare the balance sheet at 01.01.2026 with the closing values at 31.12.2025, using the balance sheet with comparison.
- **Undo:** if needed, with Geschäftsjahre › 2025 › **Wiedereröffnen** (reopen), as long as the following year is still open. The deferrals are deleted and rebuilt on the next closing.
