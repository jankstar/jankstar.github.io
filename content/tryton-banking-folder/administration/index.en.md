---
title: "1 Administration"
description: "Setting up account_banking_folder: server options, folders, exchange folders, Check Folders, scheduled actions, language of the runs, rights, banking runs and XSD check."
weight: 10
---

This page is for the accounting administration: it sets up the exchange with the banking software once and watches it afterwards. The technical details of the server options are in [6 Configuration]({{% relref "/tryton-banking-folder/konfiguration" %}}).

## Overview

![Folders of an exchange folder](folders.svg)

| Folder | Written by | Read or moved by | Content |
|--------|------------|------------------|---------|
| Statement Folder (`IN_CAMT`) | banking software (export of the statements) | Tryton (**Fetch Statement Files (IN)**, **Import**) | camt.053, optionally camt.052 and camt.054 |
| Statement Archive Folder | Tryton | – | imported and ignored statement files |
| Statement Error Folder | Tryton (only with **Archive** by hand) | the statement users | duplicates, files with errors, discarded files |
| Payment Staging Folder | Tryton (**Export**) | Tryton (rename into `OUT_PAIN` after the commit) | payment files before they are handed over |
| Payment Folder (`OUT_PAIN`) | Tryton (only by renaming from the staging folder) | banking software (scan of the folder); the file stays or the banking software deletes it | pain.001, pain.008 |

The banking software sees only `IN_CAMT` and `OUT_PAIN`; the other three folders belong to Tryton. Tryton never overwrites or deletes a file in these folders, except its own file in the staging folder after a failed export and the original in `IN_CAMT` after a verified copy into the archive. Once a payment file is in `OUT_PAIN`, Tryton does not touch it any more.

## Server Configuration

The server administrator sets three options in the section `[account_banking_folder]` of `trytond.conf`:

- `roots` – the root of the shared folders as seen from the Tryton server, e.g. `/mnt/FiBu_Banking`; all folders of the exchange folders are relative to it;
- `exchange` – the file exchange on or off; keep it off on test systems and on copies of the production database;
- `xsd_dir` – optional folder with XSD files for a schema check, see [XSD Check](#xsd-check).

Without a valid root, or with `exchange` off, the module is in **display mode**: no function runs, no file is read or written and no run is recorded. The exchange folders show the reason in the field **Display Mode** (Anzeigemodus) and stay editable. Restart the server after a change of the options.

## Folders

Tryton never creates or deletes a folder. Create all folders of an exchange folder beforehand on the share, below the root:

- for statements: the statement folder (`IN_CAMT`), the statement archive folder and the statement error folder;
- for payments: the payment folder (`OUT_PAIN`) and the payment staging folder on the same share as `OUT_PAIN` (a rename works only within one share).

No folder may be the same as another or lie inside another, within one exchange folder and over all active exchange folders. The user of the Tryton server needs the right to read and write `IN_CAMT` and to write the other folders.

## Exchange Folders

An exchange folder is a set of folders for one or more companies. It is maintained in **Financial › Configuration › Banking › Exchange Folders** (Rechnungswesen › Einstellungen › Banking › Austauschverzeichnisse).

![Exchange folder, tab Kontoauszüge (camt)](austauschverzeichnis-camt.png)

| Area | Content |
|------|---------|
| Header | **Name**; **Companies** for which the exchange folder works; optionally **Bank Accounts** to limit it to some bank accounts of these companies; the **Root** and the **File Exchange** of the server as information |
| Tab **Statements (camt)** | **Import Statements** switches the direction on; the folders; the **File Pattern** (e.g. `*.xml`, several separated by spaces); the formats to process **Statement (camt.053)**, **Intraday (camt.052)** and **Debit/Credit Notification (camt.054)**; the **Minimum Age** of a file in seconds; **Import Automatically**; **Days until Archiving**; **Apply Statement Rules**; the features of the duplicate check (**Statement ID**, **Electronic Sequence Number**, **To Date**, at least one) |
| Tab **Payments (pain)** | **Export Payments** switches the direction on; the payment folder and the **Payment Staging Folder**; **Export Since**: only SEPA messages created from this time on are taken; **Export Automatically**; **Banking Software Deletes Picked up Files**; **Days until Pickup Warning** and **Days until Archiving** |
| Tab **Archive** | date, user and reason of the archiving |

![Exchange folder, tab Zahlungen (pain)](austauschverzeichnis-pain.png)

The field **Days until Pickup Warning** appears only when **Banking Software Deletes Picked up Files** is set; in the figure it is therefore hidden.

Set **Banking Software Deletes Picked up Files** only when the banking software really deletes the files in `OUT_PAIN` after reading them; then **Check Pickup** recognizes the pickup by the missing file. Otherwise leave it off: the payment users confirm the pickup by hand, and `OUT_PAIN` keeps growing, because Tryton never deletes an exported file; the administration cleans it up (see *Files in OUT_PAIN* in [3 Payments]({{% relref "/tryton-banking-folder/zahlungen" %}})).

The five folder fields offer a value help: while typing, the client suggests the existing subfolders below the root, one level at a time (e.g. `company1/` lists the folders in `company1`). Only folders are suggested, no files and no hidden folders (name beginning with `.`), at most 50, and only below the root; a symbolic link that leads out of the root is not suggested. The value help only reads and creates nothing; it needs the file exchange on, a valid root and the right to change exchange folders. Folders already used by another exchange folder are suggested as well; saving reports them.

At least one direction must be switched on. The rules when saving:

- a company has at most one active exchange folder without bank accounts;
- a bank account is in at most one active exchange folder, and it must belong to one of the companies;
- only a user who belongs to all companies of the exchange folder can change it.

The exchange folder responsible for a payment is the active one with **Export Payments** and the company of the SEPA message that holds the bank account of the payment journal; otherwise the one of the company without bank accounts. Statements are assigned by their IBAN to the statement journal of a company of the exchange folder.

Example: the companies *Company 1* and *Company 2* share one exchange folder without bank accounts, with the folders `company1/IN_CAMT`, `company1/IN_ARCHIVE`, `company1/IN_ERROR`, `company1/OUT_PAIN` and `company1/OUT_STAGING` below the root.

### Check Folders

The button **Check Folders** (Verzeichnisse prüfen) checks for the selected exchange folders whether each folder exists, is a folder, has the rights needed and lies below the root, and whether the staging folder is on the same share as `OUT_PAIN`. It creates, writes, reads and deletes nothing and does not look into the folders. The result is shown in a dialog, one paragraph per exchange folder and at the end the paragraph *XSD check*; each exchange folder gets a run. Use it after every change of the folders and before activating the scheduled actions.

![Result of Check Folders](verzeichnisse-pruefen.png)

The dialog lists each folder with its result (“ready”) and refers to the run; below, **XSD check** shows the XSD folder with the number of schemas and their namespaces. The table **Runs** shows the run written, with direction **Folders** and trigger **Button**.

### Archive, Reactivate, Copy

Exchange folders are never deleted. **Archive** asks for a reason and a confirmation; an archived exchange folder is not processed and its folders are free for another one. **Reactivate** checks the rules again and makes it active. A copy is created archived (reason “Copy of …”): adapt its folders and reactivate it. The history of all changes is kept.

## Scheduled Actions

The module installs two scheduled actions in **Administration › Scheduler › Actions**, **inactive**, every 15 minutes, without companies:

- **Process Statements from the Banking Software (camt)**: fetches, checks and assigns the statement files, imports them when the exchange folder has **Import Automatically**, archives imported entries after the days until archiving;
- **Process Payments for the Banking Software (pain)**: prepares and checks the payment files, exports them when the exchange folder has **Export Automatically**, checks the pickup when **Banking Software Deletes Picked up Files** is set, archives picked up entries after the days until archiving.

Activate them after the exchange folders have been checked and `exchange` is on. Companies set at a scheduled action only select the exchange folders; leave them empty to process all. An update of the module keeps the settings of the scheduled actions.

The menu entry **Financial › Banking › Run Banking Exchange** does by hand what both scheduled actions do, for the exchange folders of the user's companies and only for the directions the user may operate.

![Run Banking Exchange](banking-austausch.png)

The dialog describes both directions; **Ausführen** (run) starts them, the result is then shown in the banking runs and the notifications.

Notifications of the scheduled actions go to the users who subscribed: each user chooses them in the preferences, field **Notifications**, and gets them only for exchange folders of their companies, see [4 Notifications]({{% relref "/tryton-banking-folder/benachrichtigungen" %}}).

## Language of the Runs

Runs and the messages of the entries are stored as text. A run of a scheduled action writes in the language of the company of the exchange folder, i.e. the field **Language** of the company's party; without it in the default language of the database. Set *German* at the party of the company to get German runs. A run started by hand uses the language of the user; notifications use the language of each recipient.

## Rights

The module has no groups of its own; it uses those of the standard (see [2.3 Users, Login and Permissions]({{% relref "/tryton-real-estate/system/benutzer" %}})):

| Group | Access |
|-------|--------|
| **Accounting Administration** | everything: exchange folders, **Check Folders**, **Archive**, **Reactivate**, statement and payment files, runs, **Acknowledge** of all runs |
| **Statement** | statement files and their functions, **Fetch Statement Files (IN)**, runs, **Acknowledge** of the statement runs; reads the exchange folders |
| **Payment** | payment files and their functions, **Prepare Payment Files (OUT)**, runs, **Acknowledge** of the payment runs; reads the exchange folders |
| **Accounting** alone | nothing of the module |

Statement users do not see the payment files and payment users do not see the statement files. The menu **Financial** of the standard is shown only to the groups **Accounting** and **Accounting Administration**: give statement and payment users the group **Accounting** as well, otherwise they do not see **Financial › Banking**. Users see the entries and runs of their companies only. Nobody, also not the administrator, deletes an exchange folder, a run or a statement or payment file.

## Runs and Open Errors

Every function writes a run in **Financial › Banking › Banking Runs**: one run per exchange folder and direction, with trigger, user, start, end, result, counters and every step. The states of a run are **Running**, **Done**, **With Errors**, **Refused** (another run of the same exchange folder and direction was working) and **Aborted**. Runs are never changed afterwards and never deleted.

![Banking runs, list](banking-laeufe.png)

The list has the tabs **Kontoauszüge (camt)** (statements), **Zahlungen (pain)** (payments), **Verzeichnisse** (folders: runs of **Check Folders**), **Offene Fehler** (open errors) with their number and **Alle** (all). Runs *With Errors* are highlighted in red. The column **Ergebnis** (result) counts the entries of the run, e.g. “4 collected, 2 done, 0 not ready, 1 with warning, 1 with error”; the **Auslöser** (trigger) shows whether the run was started by the scheduled action (**Cron automatisch**), from the **list** or in another way.

The tab **Open Errors** lists the runs *With Errors* or *Aborted* that nobody has acknowledged and that are not followed by a later finished run of the same exchange folder, direction and function. Look at the steps, resolve the cause (see [5 Troubleshooting]({{% relref "/tryton-banking-folder/fehlerbehebung" %}})) and either let the next run finish without error or press **Acknowledge** with a note. Acknowledging records only date, user and note; it changes neither the run nor a statement or payment file.

## XSD Check

Optionally the module checks statement and payment files against XSD files (ISO 20022 or the schemas of the German banking industry, e.g. `*_GBIC_5`) that the server administrator puts into the folder of the option `xsd_dir`. The folder has nothing to do with the exchange folders and may lie elsewhere; the banking software does not use it. The check only reads.

A file without a schema for its namespace is **Not Checked**; a file that passes none of the schemas of its namespace gets the mark **Deviation** and is held until a user decides, see [2 Statements (IN)]({{% relref "/tryton-banking-folder/kontoauszuege" %}}) and [3 Payments (OUT)]({{% relref "/tryton-banking-folder/zahlungen" %}}). Put into the folder the schemas of the versions that are really used: the payment journals of Tryton 8.0 create pain.001.001.03, pain.001.001.05, pain.001.003.03, pain.008.001.02, pain.008.001.04 or pain.008.003.02. **Check Folders** shows the number of schemas and the namespaces found.

## Banking Software

The banking software is set up on its own side; here are only general hints:

- **Statements:** let the banking software export the statements after fetching them unencrypted into the folder that is `IN_CAMT` for Tryton. If it stores intraday statements as camt.052, switch on **Intraday (camt.052)** at the exchange folder.
- **Payments:** let the banking software scan `OUT_PAIN`. It turns each file into a new order that must be authorized and sent there; Tryton sends nothing to the bank.
- If the banking software deletes the picked up files, set **Banking Software Deletes Picked up Files** at the exchange folder; otherwise the payment users confirm the pickup by hand.
