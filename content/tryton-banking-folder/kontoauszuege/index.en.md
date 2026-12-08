---
title: "2 Statements (IN)"
description: "Statement files (camt) in Tryton: fetch, check, assign, import and archive; states, duplicates, automatic import, XSD deviation and the imported statement."
weight: 20
---

This page is for the statement users (group **Statement**): it follows a statement file from the banking software up to the posted statement in Tryton.

## The Way of a Statement File

1. The bank sends the statements to the banking software; the banking software exports them as camt files into the statement folder `IN_CAMT`.
2. **Financial › Banking › Fetch Statement Files (IN)**, or the scheduled action, finds the new files and creates one entry per file in **Financial › Banking › Statement Files (IN)**; it checks and assigns them at once.
3. **Import** gives exactly the bytes of the file to the standard wizard **Import Statement**; the statements are created as drafts in the statement journal of the bank account. After the import the file is moved into the statement archive folder.
4. The statements are checked and posted in the standard, **Financial › Statements › Statements**, with **Validate** and **Post**. With **Apply Statement Rules** set at the exchange folder, the rules of the module *Account Statement Rule* match the lines with open items right after the import.

The fetch is done for one exchange folder or for all: leave the field **Exchange Folder** empty and press **Fetch**.

## The List

![Statement Files (IN), tab All](auszugsdateien-liste.png)

The list **Statement Files (IN)** has these tabs:

| Tab | Entries |
|-----|---------|
| **Open** | **New** and **Checked** |
| **Ready to Import** | **Ready to Import** |
| **To Review** | **Ignored**, **Duplicate**, **Error**, **Discarded** and **Checked** with an XSD deviation; rows with errors are red, the others yellow |
| **Imported** | **Imported** |
| **Archived** | **Archived** |
| **All** | all entries |

Each entry shows the file, the exchange folder, the company, the accounts, the number of statements and entries, the state, the last **Message**, the time collected and imported, optionally the **XSD** mark. The form shows the statements created, the file data (SHA-256, size, paths), the dates and the runs. The **Processing State** tells whether its statements are **Open**, **Partially Posted** (at least one statement is validated or posted) or **Completed** (all posted); cancelled statements do not count.

A user sees only the entries of their companies: before the assignment the companies of the exchange folder, afterwards the company found.

## States and Functions

![States of a statement file](statement_states.svg)

The states are **New**, **Checked**, **Ready to Import**, **Imported**, **Archived** and besides **Ignored**, **Duplicate**, **Error** and **Discarded**.

| From | Function | To |
|------|----------|----|
| – | **Fetch Statement Files (IN)** | **New** (then **Check** and **Assign** in the same run) |
| New | **Check** | **Checked**; **Ignored** (format not activated), **Duplicate**, **Error**; stays **New** when the file is not ready yet |
| Checked | **Assign** | **Ready to Import**; **Duplicate**, **Error** |
| Ready to Import | **Import** | **Imported**; **Duplicate**, **Error** |
| Imported | **Archive**, by hand or by the scheduled action after the days until archiving | **Archived** (only the state; the file is already in the archive folder) |
| Ignored, Duplicate, Error, Discarded | **Archive**, by hand only, with confirmation | **Archived**; the file is moved into the archive folder (*Ignored*) or the error folder (the others) |
| Checked, Ready to Import, Error | **Discard**, with a reason | **Discarded** |
| Error, Ignored, Discarded | **Reprocess**; a reason is needed for *Discarded* | **New**, after an error in *Assign* **Checked**; then checked and assigned again |
| Checked with an XSD deviation | **Reprocess**, without reason | **New**; checked against the current XSD folder, then assigned when no deviation remains |
| New, Checked, Ready to Import | **Continue** | each entry in one go up to **Imported** or the first error or “not ready” |
| Checked with an XSD deviation | **Continue despite XSD Deviation**, with confirmation | assigned and imported like **Continue** |

The buttons are in the form and, for several selected entries, in the action menu of the list; when entries are selected, the list shows the matching buttons at the bottom (in the figure **Archive**, **Discard** and **Reprocess** for an entry in the state Error). A **Duplicate** is never imported and cannot be reprocessed; it is only archived.

### Check

A file is ready when it is not empty, older than the **Minimum Age** of the exchange folder, unchanged between two measurements 2 seconds apart, not opened by another program and well-formed XML. A file that is not ready stays **New** with the reason in **Message** (“not ready: …”); the next run checks it again. A file that is not well-formed is an error after one hour. The format is taken from the file (camt.052, camt.053 or camt.054, any version); a format not activated at the exchange folder gives **Ignored**.

ZIP files are not processed: a file that is a ZIP archive becomes **Error** “ZIP is not supported, please unpack it and put the XML files one by one” without being opened. Archive it and put the unpacked XML files into `IN_CAMT`.

### Assign

Each statement of the file is assigned by its IBAN to the statement journal of a company of the exchange folder. All statements of a file must belong to one company, and to the bank accounts of the exchange folder if it has any. A statement journal is needed for every account; without one the entry is an **Error**.

### Duplicates

A file is a **Duplicate**

- when a file with the same content (SHA-256) of the same exchange folder was imported already (also when it was archived afterwards) or is still in work as an earlier entry; files with **Error**, **Discarded**, **Ignored** or **Duplicate** do not count, so a corrected file can be delivered again;
- when a statement with entries was already imported for the same IBAN (not cancelled), with the same features chosen at the exchange folder: **Statement ID**, **Electronic Sequence Number**, **To Date**. Statements imported by hand with the standard wizard are found as well.

A feature that is chosen at the exchange folder but missing in the file gives an **Error**.

### Automatic Import

The scheduled action **Process Statements from the Banking Software (camt)** fetches, checks and assigns the files. It imports them only when the exchange folder has **Import Automatically**; otherwise the entries wait in **Ready to Import** and a notification “to import: N” asks to import them by hand. Imported entries are archived after the **Days until Archiving**. Problem files are never archived automatically.

### XSD Deviation

When the administrator has provided XSD files, **Check** also checks the file against the schemas of its namespace. The column **XSD** shows **Not Checked**, **Valid** or **Deviation**; the form shows the schema and the messages in the group **XSD Check**. The messages of the schema check come from the XML library and are in English.

An entry with a deviation stays **Checked** and is listed in **To Review**. It is neither assigned nor imported automatically; **Assign**, **Import** and **Continue** are hidden. Decide:

- the file is acceptable: **Continue despite XSD Deviation**;
- the XSD files were wrong or have been replaced: **Reprocess** checks the file against the current XSD folder;
- the file is wrong: **Discard** and ask the bank or the banking software support for a correct file.

## Folders

A file leaves `IN_CAMT` only after a successful import (into the archive folder) or by **Archive** by hand (problem files). Tryton copies it under a temporary name, verifies the copy and removes the original only when it was not changed in between; an existing name in the target folder gets a counter (`name_1.xml`). Files with **Ignored**, **Duplicate**, **Error** or **Discarded** stay in `IN_CAMT` until they are archived; afterwards they are in the statement error folder.

## The Statement

The statements created by the module are ordinary statements of the standard, in the state **Draft**. The tab **Other Info** of the statement shows the **Statement File**, the **camt Account Number**, the **Electronic Sequence Number**, the **camt To Date** and the **camt Message ID**. Check the statement, complete the lines that the rules did not match, and post it. The payments exported to the banking software are set to **Succeeded** or **Failed** by the standard when the statement is validated, or by hand (see [3 Payments (OUT)]({{% relref "/tryton-banking-folder/zahlungen" %}})).
