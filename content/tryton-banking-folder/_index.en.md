---
title: "Tryton Banking Folder"
weight: 2
description: "Manual for the Tryton module account_banking_folder: exchanging bank statements (camt) and SEPA payment files (pain) with the banking software through shared folders."
---

The module **account_banking_folder** exchanges bank files between Tryton and a banking software (e.g. SFirm or StarMoney) through shared folders. Only the banking software has the connection to the bank (EBICS) and the bank keys; Tryton never talks to a bank, it only reads and writes files:

- **IN** – bank statements (camt.053, optionally camt.052 and camt.054) that the banking software exports into the statement folder `IN_CAMT` are fetched, checked and imported as statements of Tryton.
- **OUT** – SEPA messages of Tryton (pain.001 credit transfers, pain.008 direct debits) are exported into the payment folder `OUT_PAIN`, where the banking software reads them; they are authorized and sent there.

IN and OUT are seen from Tryton, like the names of the folders. The banking software speaks the other way round: it *exports* the statements and *reads* the payment files.

## What the Module Does Not Do

The module only transports files. It never creates or changes a bank file, neither a statement nor a payment file:

- statements are read only by the standard wizard **Import Statement** (Kontoauszug importieren); checking and posting the statements is done in the standard;
- payment files are the SEPA messages of the standard, in the format chosen on the payment journal; the file in `OUT_PAIN` holds exactly the bytes of the message, the module only chooses the file name;
- matching the statement lines with open items is done by the standard module **Account Statement Rule**, when it is activated.

The module does not set up the banking software and does not receive status reports of the bank (pain.002).

## Menu

<img src="/tryton-banking-folder/menue.png" alt="Menu Financial with Configuration › Banking and Banking" style="max-width:340px">

The module adds to the menu **Financial** (Rechnungswesen) at two places:

- **Financial › Configuration › Banking › Exchange Folders** – the setup by the accounting administration, see [1 Administration]({{% relref "/tryton-banking-folder/administration" %}}).
- **Financial › Banking** (after **Statements**) – the operative functions:

| Menu entry | Purpose |
|------------|---------|
| **Run Banking Exchange** (Banking-Austausch ausführen) | process both directions by hand, like the scheduled actions |
| **Statement Files (IN)** (Auszugsdateien (IN)) | list of the statement files, see [2 Statements (IN)]({{% relref "/tryton-banking-folder/kontoauszuege" %}}) |
| **Fetch Statement Files (IN)** (Auszugsdateien abrufen (IN)) | fetch, check and assign new files from `IN_CAMT` |
| **Payment Files (OUT)** (Zahlungsdateien (OUT)) | list of the payment files, see [3 Payments (OUT)]({{% relref "/tryton-banking-folder/zahlungen" %}}) |
| **Prepare Payment Files (OUT)** (Zahlungsdateien bereitstellen (OUT)) | take over and check the waiting SEPA messages |
| **Banking Runs** (Banking-Läufe) | log of all runs with open errors |

## Structure of the Manual

Each page addresses one role:

| Page | For |
|------|-----|
| [1 Administration]({{% relref "/tryton-banking-folder/administration" %}}) | accounting administration: server options, folders, exchange folders, scheduled actions, rights |
| [2 Statements (IN)]({{% relref "/tryton-banking-folder/kontoauszuege" %}}) | statement users: from the statement file to the posted statement |
| [3 Payments (OUT)]({{% relref "/tryton-banking-folder/zahlungen" %}}) | payment users: from the payment group to the file that the banking software sends |
| [4 Notifications]({{% relref "/tryton-banking-folder/benachrichtigungen" %}}) | what a notification means and what to do |
| [5 Troubleshooting]({{% relref "/tryton-banking-folder/fehlerbehebung" %}}) | typical messages and how to resolve them |
| [6 Configuration]({{% relref "/tryton-banking-folder/konfiguration" %}}) | technical reference of the server options and functions |
| [7 Releases]({{% relref "/tryton-banking-folder/versionen" %}}) | changes of the versions |

The module is available for Tryton 8.0; it requires the standard modules `account_statement_sepa` and `account_payment_sepa`, `account_statement_rule` is optional. Setting up the house bank, payment journals and statement journals in the standard is described in [4.2 Payments]({{% relref "/tryton-real-estate/rechnungswesen/zahlungen" %}}) of the Tryton Real Estate manual.

{{% pages display="tree" %}}
