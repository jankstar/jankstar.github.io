---
title: "3 Payments (OUT)"
description: "Payment files (pain) in Tryton: prepare, check, export, check or confirm the pickup and archive; format, file name, duplicates, files in OUT_PAIN and XSD deviation."
weight: 30
---

This page is for the payment users (group **Payment**): it follows a payment from the payment group in Tryton to the file that the banking software sends to the bank.

## The Way of a Payment File

1. The payments are processed in the standard, **Financial › Payments › Payment Groups**: **Process Payments** creates the payment group and its outgoing SEPA message in the state **Waiting**, in the format chosen on the payment journal.
2. **Financial › Banking › Prepare Payment Files (OUT)**, or the scheduled action, takes the waiting messages and creates one entry per message in **Financial › Banking › Payment Files (OUT)**; it checks them at once.
3. **Export** writes exactly the bytes of the SEPA message as a file into the payment staging folder, sets the SEPA message to **Done** and, after the commit, renames the file into `OUT_PAIN`. You get the notification “exported: N – please authorize and send them in the banking software”.
4. In the banking software the file appears as a new order when it scans `OUT_PAIN`; authorize and send it there.
5. When the banking software has taken the file, the entry becomes **Picked up** (**Check Pickup** or **Confirm Pickup**) and is archived later.
6. The payments stay **Processing** until the bank statement arrives; the standard sets them to **Succeeded** or **Failed** when the statement is validated, or by hand.

Only SEPA messages of a payment group are taken, created from the **Export Since** of the exchange folder on, of a company with a responsible exchange folder. Prepare for one exchange folder or for all: leave the field **Exchange Folder** empty and press **Prepare**.

## Format of the Payment File

The module does not create the payment file and does not change it. The version of pain.001 (credit transfer) or pain.008 (direct debit) is chosen on the payment journal, **Financial › Configuration › Payments › Payment Journals**, fields **Payable Flavor** and **Receivable Flavor**. Tryton 8.0 offers pain.001.001.03, pain.001.001.05, pain.001.003.03, pain.008.001.02, pain.008.001.04 and pain.008.003.02; pain.001.001.09 and pain.008.001.08 come with Tryton 8.2.

{{% callout style="warning" %}}
Choose a version that the banking software and the bank accept. The module checks only that a credit transfer is a pain.001 and a direct debit a pain.008, not the version.
{{% /callout %}}

The file name is `CCT` (credit transfer) or `CDD` (direct debit), the IBAN of the payment journal, date and time of the export and a number, e.g. `CCT_DE21123456780000012345_20261207_093000_01.xml`.

## The List

![Payment Files (OUT), tab Exported](zahlungsdateien-liste.png)

In the figure a credit transfer (pain.001) and a direct debit (pain.008) have been exported; for the selected entry the list offers **Confirm Pickup** (Übernahme bestätigen), because the exchange folder does not have **Banking Software Deletes Picked up Files**.

The list **Payment Files (OUT)** has these tabs:

| Tab | Entries |
|-----|---------|
| **Open** | **New** |
| **Ready to Export** | **Ready to Export** |
| **To Review** | **Error**, **Duplicate**, **Discarded**, files not picked up and **Ready to Export** with an XSD deviation; rows with errors are red, the others yellow |
| **Exported** | **Exported** and **Picked up** |
| **Archived** | **Archived** |
| **All** | all entries |

The saved filter **Not Picked up** shows the exported files that the banking software has not taken within the days of the exchange folder. Each entry shows the payment group, the kind, the family, the payment journal, the IBAN, the number of payments, the total, the state, the file name, the time exported and the last **Message**; the form links the SEPA message and the payment group and shows the runs.

The SEPA message shows **Banking Status**, **Banking File Name** and **Exported at**; the payment group shows **Banking Status**, after the export “Exported:” with file name, date and time.

A user sees only the entries of their companies.

## States and Functions

![States of a payment file](payment_states.svg)

The states are **New**, **Ready to Export**, **Exported**, **Picked up**, **Archived** and besides **Error**, **Duplicate** and **Discarded**.

| From | Function | To |
|------|----------|----|
| – | **Prepare Payment Files (OUT)** | **New** (then **Check** in the same run) |
| New | **Check** | **Ready to Export**; **Duplicate**, **Error** |
| Ready to Export | **Export**, with confirmation; also an action of the list | **Exported**; **Duplicate**, **Error** |
| Exported | (rename into `OUT_PAIN` failed: the file in the staging folder is missing or changed) | **Error**; nothing is exported again |
| Exported | **Check Pickup**, only with **Banking Software Deletes Picked up Files** | **Picked up** when the file is no longer in `OUT_PAIN`; after the days of the exchange folder the entry is marked **Not Picked up** and stays **Exported** |
| Exported | **Confirm Pickup**, only without **Banking Software Deletes Picked up Files**, with confirmation | **Picked up** |
| Picked up | **Archive**, by hand with confirmation or by the scheduled action after the days until archiving | **Archived** (only the state) |
| Error, Duplicate, Discarded | **Archive**, by hand only, with confirmation | **Archived** |
| New, Ready to Export, Error | **Discard**, with a reason | **Discarded**; the SEPA message is not changed |
| Error, Discarded | **Reprocess**; a reason is needed for *Discarded* | **New**, checked again at once |
| Ready to Export with an XSD deviation | **Reprocess**, without reason | **New**, checked again against the current XSD folder |
| Ready to Export with an XSD deviation | **Export despite XSD Deviation**, with confirmation | **Exported**; the file is still exactly the SEPA message |

The buttons are in the form and, for several selected entries, in the action menu of the list. There is no archive folder for payments: the SEPA message keeps the file name, the time and the checksum.

### Check

**Check** verifies that the SEPA message is still waiting, is well-formed XML with the root `Document`, that its family fits the kind of the payment group (pain.001 for credit transfers, pain.008 for direct debits), which exchange folder is responsible, and that the payment group has only one waiting message. It stores the checksum of the message and its identifications (message ID, payment information IDs, end to end IDs). When a payment group has several waiting messages, all its entries become **Error**: cancel the wrong messages in the standard and reprocess.

### Duplicates

A payment file is a **Duplicate**, and is never exported, when

- the SEPA message was exported already;
- another entry of the same payment group was exported;
- a payment of the message was exported in another message;
- a file with the same checksum was exported;
- the message ID, a payment information ID or an end to end ID was exported already.

Rather a missing than a duplicate payment: a duplicate is only archived by hand.

### Export

**Export** checks the message again: still waiting, the same checksum as at the check, still the responsible exchange folder, no duplicate. A message changed since the check is an **Error** (“the message has changed since the check”): reprocess the entry. Only one export runs per exchange folder at a time; a second one is refused. If the server stops after the commit but before the rename, the next run renames the file from the staging folder into `OUT_PAIN`; it never creates it again. If a file of the same name already lies in `OUT_PAIN`, the entry gets the next free number; the other file is not touched.

The scheduled action **Process Payments for the Banking Software (pain)** exports only when the exchange folder has **Export Automatically**; otherwise the entries wait in **Ready to Export** and a notification “to export: N” asks to export them by hand.

### Done by Hand

If a user sets a waiting SEPA message to **Done** in the standard (button **Do**) before it was exported to the banking software, Tryton warns: “The SEPA messages … have not been exported to the banking software yet. After Done they are no longer exported.” After the confirmation the open entry becomes **Error** “done by hand, not exported”; the module does not export this message any more. Use **Do** in the standard only when the payments reach the bank in another way.

A SEPA message that was set back to **Draft** and changed in the standard is exported only after it was checked again.

### Pickup

With **Banking Software Deletes Picked up Files** at the exchange folder, **Check Pickup** (by hand or by the scheduled action) recognizes the pickup when the file is no longer in `OUT_PAIN`. If it is still there after the **Days until Pickup Warning**, the entry is marked **Not Picked up**: it stays **Exported** and is listed in **To Review**; look in the banking software why the file was not taken. Without this setting, confirm the pickup by hand with **Confirm Pickup** after the file was taken in the banking software.

### Files in OUT_PAIN

After the export, Tryton never touches the file in `OUT_PAIN` again. **Check Pickup**, **Confirm Pickup** and **Archive** change only the state of the entry; the file is neither moved nor deleted. *Archived* means “entry closed”, not “file moved to an archive folder” – unlike statement files, which are moved into the statement archive folder.

Cleaning up `OUT_PAIN` is up to the banking software (deleting the files after reading them, if it offers that) or to the administration.

The states depend on the setting **Banking Software Deletes Picked up Files** of the exchange folder:

| Setting | States of the entry |
|---------|---------------------|
| on | **Exported**; the banking software deletes the file and **Check Pickup** notices it: **Picked up**; then **Archived** |
| off | **Exported**; **Confirm Pickup** by hand: **Picked up**; then **Archived**. A file deleted elsewhere is not noticed: the entry stays **Exported** until the pickup is confirmed |

Why the module leaves the file alone:

- a payment is sent at most once: Tryton never creates, moves or deletes an exported file, so it can neither send it twice nor take it away while the banking software reads it;
- `OUT_PAIN` belongs to the banking software, which watches it;
- the record in Tryton is the SEPA message with the file name, the time of the export and the checksum (**Banking File Name**, **Exported at**, **Banking SHA-256**), not a copy of the file.

### XSD Deviation

When the administrator has provided XSD files, **Check** also checks the message against the schemas of its namespace; the column **XSD** shows **Not Checked**, **Valid** or **Deviation**, the form the schema and the messages in the group **XSD Check**. A pain.001.001.03 is checked only when the folder holds a schema of this version.

An entry with a deviation stays **Ready to Export** and is listed in **To Review**; **Export** is hidden and the scheduled action does not export it, also not with **Export Automatically**. Decide:

- the file is acceptable: **Export despite XSD Deviation**;
- the XSD files have been replaced: **Reprocess**;
- the payments are wrong: **Discard**, correct them in the standard and process a new payment group.

## Banking Software

The banking software reads the file from `OUT_PAIN` when it scans this folder; each file becomes a new order that must be authorized and sent in the banking software. Tryton sends nothing to the bank. Setting up the house bank and payment journals in the standard is described in [4.2 Payments]({{% relref "/tryton-real-estate/rechnungswesen/zahlungen" %}}) of the Tryton Real Estate manual.
