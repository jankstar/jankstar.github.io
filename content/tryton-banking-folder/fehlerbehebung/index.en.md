---
title: "5 Troubleshooting"
description: "Typical messages of account_banking_folder and how to resolve them: display mode, folders, exchange folders, runs, statement and payment files, errors of the Tryton standard and XSD folder."
weight: 50
---

The module writes the reason of a problem into the field **Message** of the statement or payment file and into the steps of the run (**Financial › Banking › Banking Runs**). The texts below are the English messages; “…” stands for values filled in. A message that starts with “Error in the Tryton standard” comes from a function of the Tryton standard that the module called, see [Errors of the Tryton Standard](#errors-of-the-tryton-standard). A message that starts with “unexpected error:” is an error of the module itself; report it with the server log.

## Exchange Switched Off or Root Invalid

**“The file exchange with the banking software is switched off on this server (option “exchange” in the section [account_banking_folder]); no file is read or written.”**
: The server is in display mode, as intended on test systems. On the production system the server administrator sets `exchange = True` and restarts the server.

**“The root of the exchange folders is not configured …”, “… lists … roots …; only one root is supported.”, “The root “…” of the exchange folders is not an absolute path.”**
: The option `roots` is missing, given several times or relative. The server administrator corrects it (see [6 Configuration]({{% relref "/tryton-banking-folder/konfiguration" %}})).

The scheduled actions do nothing in display mode and write no run; only the server log shows a line.

## Folders

**Check Folders** shows one line per folder:

**“does not exist (Tryton creates no folders)”**
: Create the folder on the share, or correct the path in the exchange folder.

**“no access to write”, “no access to read and write”, “is not a folder”**
: Give the user of the Tryton server the rights on the folder, or correct the path.

**“not on the same share as the …”**
: The payment staging folder must be on the same share as `OUT_PAIN`; move it there.

**“lies outside the root of the exchange folders”**
: The folder, or a symbolic link in its path, leads out of the root. Use a folder below the root.

### When Saving an Exchange Folder

**“… is the same as or nested with the folder …”**
: Every folder of every active exchange folder must be separate.

**“The company “…” already has the active exchange folder “…” without bank accounts; “…” needs bank accounts.”**
: Enter bank accounts in one of the two exchange folders, or archive one.

**“The bank account “…” … is already in the active exchange folder “…”.”**
: A bank account belongs to one active exchange folder only.

**“You cannot change the exchange folder “…” because you do not have access to all its companies.”**
: Ask a user with all companies of the exchange folder.

## Runs

**Refused – “Another run is processing the statement files of the exchange folder “…”.” (or payment files)**
: A run of the same exchange folder and direction was working, e.g. the scheduled action. Nothing was processed; start again later.

**Aborted – “Run aborted by an unexpected error: …”**
: The run stopped; entries already finished keep their state. The next run completes what was left (**Recovery**). Read the error, resolve the cause, then start the function again.

**Tab Open Errors**
: A run with errors stays there until a later run of the same exchange folder, direction and function finishes, or until it is acknowledged (**Acknowledge**, with a note).

## Statement Files

**“not ready: the file is younger than the minimum age”, “not ready: the file is still changing”, “not ready: the file is opened by another program”, “not ready: the file is empty”**
: The banking software is still writing the file. Nothing to do; the next run checks again.

**“not ready: not well-formed and younger than one hour”; later “The document “…” is not well-formed XML: …”**
: The file is broken or incomplete. Let the banking software export it again; **Archive** the broken one (it goes to the error folder).

**“The document “…” is no camt.052, camt.053 or camt.054 (namespace “…”).”**
: The file is no bank statement. Check the file pattern of the exchange folder and the export of the banking software.

**“format camt.052 not activated at the exchange folder” (state Ignored)**
: The format is switched off at the exchange folder. Switch it on and **Reprocess**, or **Archive** the file.

**“ZIP is not supported, please unpack it and put the XML files one by one”**
: **Archive** the ZIP file, unpack it and put the XML files into `IN_CAMT`.

**“No company of the exchange folder has a statement journal for the account ….”**
: Create the statement journal with this bank account (**Financial › Configuration › Statements › Statement Journals**), or add the company to the exchange folder; then **Reprocess**.

**“Several companies have a statement journal for the account …: …”, “The statements of the file belong to several companies: …”**
: A file must belong to one company; correct the statement journals or the exchange folders.

**“The account … is not a bank account of the exchange folder “…”.”**
: The exchange folder is limited to bank accounts; add the account or use the right exchange folder.

**“The feature “…” of the duplicate check is missing in the statement …”**
: The file has no statement ID, electronic sequence number or to date, although the feature is chosen at the exchange folder. Choose other features at the exchange folder and **Reprocess**.

**“same file (SHA-256) as the statement file …”, “statement already imported: …” (state Duplicate)**
: The file or its statement is already in Tryton. Check that no statement is missing, then **Archive**.

**“The file was changed after the check: …”, “File no longer present: …”**
: The file in `IN_CAMT` was changed or removed after the check. **Reprocess**; when it is gone, **Archive** the entry.

**“XSD deviation: not processed further; continue by hand with “Continue despite XSD Deviation””**
: See *XSD Deviation* in [2 Statements (IN)]({{% relref "/tryton-banking-folder/kontoauszuege" %}}).

## Payment Files

**“no active exchange folder exporting payments is responsible for the bank account of the payment journal”**
: No active exchange folder with **Export Payments** holds the company and the bank account of the payment journal. Correct the exchange folder, then **Reprocess**.

**“the family pain.008 does not fit the kind “Credit Transfer” of the payment group”**
: The payment journal uses a wrong format. Correct the format of the payment journal, process the payments again.

**“the payment group “…” has … waiting messages”**
: Cancel the messages that are not to be sent, then **Reprocess**.

**“the message is no longer waiting (state …)”**
: The SEPA message was set to Draft, Cancelled or Done in the standard. After a correction set it to Waiting again and **Reprocess**.

**“the message has changed since the check”**
: The SEPA message was changed in the standard. **Reprocess** checks it again.

**“done by hand, not exported”**
: The SEPA message was set to Done in the standard before the export. The module does not export it any more.

**“…: the file is missing in the staging folder; nothing exported”, “…: the file in the staging folder differs from the message; nothing exported”**
: The export was committed, but the file in the staging folder is gone or changed, so it is not renamed into `OUT_PAIN`. The module never creates it again: check with the bank whether the payments were sent, then decide by hand.

**Exported files stay in `OUT_PAIN`**
: This is intended: after the export Tryton never moves or deletes the file, also not with **Check Pickup**, **Confirm Pickup** or **Archive**; these change only the state of the entry. Let the banking software delete the files after reading them, or clean up the folder in the administration (see *Files in OUT_PAIN* in [3 Payments (OUT)]({{% relref "/tryton-banking-folder/zahlungen" %}})).

**“…: a file of this name is already in the payment folder; new name …”**
: Only a warning: the export got the next number.

**“not picked up after … days”**
: The file is still in `OUT_PAIN`. Check in the banking software that the folder is scanned.

**“The exchange folder “…” has no “Export Since”; no message prepared.”**
: Enter **Export Since** at the exchange folder.

**Duplicates (“the message has already been exported as …”, “the payment group has already been exported in …”, “the end to end IDs … have already been exported in …”, …)**
: These payments were already exported; nothing is exported twice. Check the payment group, then **Archive** the entry.

**“XSD deviation: not exported; export by hand with “Export despite XSD Deviation””**
: See *XSD Deviation* in [3 Payments (OUT)]({{% relref "/tryton-banking-folder/zahlungen" %}}).

## Errors of the Tryton Standard

The module calls three functions of the Tryton standard:

- **Import Statement** – the standard wizard that reads the camt file and creates the statements;
- **Apply Statement Rules** – the rules of the module *Account Statement Rule* after the import;
- **Do SEPA Message** – sets the SEPA message to Done when it is exported.

When such a function refuses or fails, the entry becomes **Error** with “Error in the Tryton standard (…): …”. The step is rolled back completely: no statement is created, the camt file stays in `IN_CAMT`; no payment file is put into `OUT_PAIN`, the file in the staging folder is removed and the SEPA message stays Waiting. The run shows the step as an error and the notification counts it as “errors: N”.

The message is the text of the standard, in the language of the user. When the standard fails with a programming error, the kind of the error is added (e.g. “KeyError: …”) and the server log holds the traceback; report it to the maintainer of the Tryton installation.

Example: **“Error in the Tryton standard (Import Statement): A value is required for field “End Balance” …”**
: The statement journal validates by **Balance**, but the camt file has no balance (`Bal`, opening `OPBD` and closing `CLBD`) for the statement. Either let the banking software export the statements with balances, or change the validation of the statement journal (**Financial › Configuration › Statements › Statement Journals**, field **Validation Type**, e.g. **Amount** or **Number of Lines**); then **Reprocess** the entry and import it again.

## XSD Folder

**“The XSD folder “…” (option xsd_dir) cannot be used (…); no XSD check.”**
: The folder of the option `xsd_dir` is missing, no folder, not readable or not an absolute path. The files are processed without XSD check; the server administrator corrects the option.

**“XSD “…” not loaded and ignored: …”**
: The XSD file is not valid, has a DOCTYPE, or includes a file that is not in the same folder. Put the included files into the same folder or remove the file.

**“without XSD check (no schema for the namespace “…”)”**
: Only an information: there is no XSD file for this version.
