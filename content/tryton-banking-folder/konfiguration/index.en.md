---
title: "6 Configuration"
description: "Technical reference of account_banking_folder: server options roots, exchange and xsd_dir, formats, folders, runs, processing of statement and payment files, scheduled actions and rights."
weight: 60
---

The module reads its settings from the section `[account_banking_folder]` of the configuration file `trytond.conf` (see [2.1 System Requirements and Installation]({{% relref "/tryton-real-estate/system/voraussetzungen" %}})). Every value can also be given by an environment variable `TRYTOND_ACCOUNT_BANKING_FOLDER__<NAME>` (upper case), e.g. `TRYTOND_ACCOUNT_BANKING_FOLDER__EXCHANGE`. The values are read when the server starts; restart the server after a change.

This page is the technical reference. The way of working for the roles is described in [1 Administration]({{% relref "/tryton-banking-folder/administration" %}}), [2 Statements (IN)]({{% relref "/tryton-banking-folder/kontoauszuege" %}}) and [3 Payments (OUT)]({{% relref "/tryton-banking-folder/zahlungen" %}}).

```ini
[account_banking_folder]
# root of the exchange folders, seen from the Tryton server
roots = /mnt/FiBu_Banking
# file exchange on (default: off)
exchange = True
# optional: folder of XSD files for the schema check (default: empty)
xsd_dir = /opt/tryton/xsd
```

The exchange folders in the database (**Financial › Configuration › Banking › Exchange Folders**) hold only folders relative to this root, e.g. `Company1/IN_CAMT`. Before every access to a file, the server checks that the root is configured, that the exchange is on and that the resolved folder (symbolic links included) lies below the resolved root; otherwise nothing is read or written.

## roots

The root of the exchange folders as an absolute path of the Tryton server: a POSIX path (`/mnt/FiBu_Banking` for a mounted share), a drive path (`D:\FiBu_Banking`) or a UNC path (`\\Server\FiBu_Banking`). Exactly one root is supported. Without root, or with more than one entry (separated by new lines or commas), every access to a file is refused with a message.

Default value: empty

## exchange

Switches the file exchange with the banking software on (`True`) or off (`False`). When it is off, or when the root is missing, not absolute or given more than once, the module is in **display mode**: no function runs, no file is read or written and no run is recorded. The buttons **Check Folders** and those of the statement files are hidden, the exchange folder shows the reason in the field **Display Mode**, and a call through RPC or code is refused with a message; a scheduled action ends at once with a line in the server log. The exchange folders, the statement and payment lists and the runs stay visible, and the exchange folders can be changed.

Default value: `False`

{{% callout style="warning" %}}
Keep `exchange` off on test and development systems, in particular on a copy of the production database. Otherwise two databases could read the same statements and submit the same payments through the same share.
{{% /callout %}}

## Formats

The module only transports files: it never creates or changes camt or pain files and moves or writes them byte for byte; it only chooses file names. Payment files are created by `account_payment_sepa` in the flavor chosen on the payment journal (**Payable Flavor** / **Receivable Flavor**); bank statements are read only by the standard wizard **Import Statement**. The module is format neutral: it checks only the message family (pain.001 credit transfer, pain.008 direct debit; camt.052, camt.053, camt.054) of any version, against a schema only with the option `xsd_dir`. Which versions the banking software and the bank accept is up to the user; pain.001.001.09 and pain.008.001.08 are provided by Tryton 8.2 and later.

ZIP files are not processed (as in the standard, because of ZIP bombs): a statement file that begins with the bytes `PK` becomes **Error** “ZIP is not supported …” without being opened; **Archive** by hand moves it into the error folder.

## xsd_dir

Optional folder with XSD files for a schema check of camt and pain files, as an absolute path of the Tryton server. It is only read and has nothing to do with `roots` and the exchange folders (it may lie elsewhere; the banking software does not use it). Empty (the default) means no XSD check.

The module reads all `*.xsd` of the folder (not recursive) at the first check of a run, takes the `targetNamespace` of each file (the file name is only shown) and loads it with a safe parser: no network, no entities, no DTD; `xs:include` and `xs:import` only from the same folder. An XSD that cannot be loaded is reported once per run as a warning and ignored. A folder that is missing or not readable gives a warning in the run and in the server log, and no check.

There may be several schemas per namespace, e.g. the ISO schema and the DK schemas `*_GBIC_4` and `*_GBIC_5`: a file is valid when it passes at least one of them. Which schemas count is decided by the content of the folder.

**Check** (statement files) and **Check** / **Prepare Payment Files (OUT)** (payment files) then set the mark **XSD** at the entry:

- **Not Checked**: no schema for the namespace of the file (a note in the run, no notification) or no option;
- **Valid**: with the name of the schema (field **XSD Schema**);
- **Deviation**: valid against none of the schemas; the first 5 messages per schema with their line in **XSD Messages** (at most 2000 characters) and up to 20 in the run; a warning in the run and the notification “XSD deviation: N”.

A deviation is not a state: a statement file stays **Checked**, a payment file **Ready to Export**, both are listed in the tab **To Review** (yellow). Nothing goes on automatically (scheduled action, **Fetch Statement Files (IN)**, **Run Banking Exchange**, also with **Import Automatically** or **Export Automatically**). The user decides: **Continue despite XSD Deviation** (statement files: assign and import) or **Export despite XSD Deviation** (payment files), each with a confirmation, or **Discard**. After the XSD files have been replaced, **Reprocess** (also from **Checked** or **Ready to Export** with a deviation, without reason) checks against the current content of the folder. The file is never changed.

**Check Folders** also reports the XSD folder: readable, number of schemas, namespaces and the XSD files not loaded; it writes nothing.

## Folders

Tryton never creates or deletes a folder. The administrator creates all folders of an exchange folder beforehand and enters them in the exchange folder:

- the folders of the banking software: statements (`IN_CAMT`) and payments (`OUT_PAIN`);
- the folders of Tryton only: statement archive, statement errors and payment staging (on the same share as `OUT_PAIN`).

No folder may be the same as another or lie inside another, within one exchange folder and over all active exchange folders. The user of the Tryton server needs the right to read and write `IN_CAMT` and to write the other folders. **Check Folders** checks these points without writing a file.

## Runs

Every call of a function of the module with access to the files is recorded as a run in **Financial › Banking › Banking Runs**: one run per exchange folder and direction, with trigger, user, start and end, result, counters and every step as a line of text. The same lines go to the server log (logger `trytond.modules.account_banking_folder`). A run is committed in transactions of its own and stays when the work is rolled back; it is never changed afterwards and never deleted, also not by the administrator. A run left **Running** by a server abort is set to **Aborted** by the next run of the same exchange folder and direction, which notes it as **Recovery**. The import of statements and the submission of payments do this after they got the lock of the exchange folder. **Check Folders** takes no lock; it completes only checks of the same exchange folder that have been running for more than 10 minutes, so that two checks at the same time do not abort each other.

**Check Folders** writes one run per selected exchange folder with one step per folder and shows the result of all exchange folders in a dialog. The runs of an exchange folder are also reached with **Relate › Runs** at the exchange folder.

A run **With Errors** or **Aborted** is listed in the tab **Open Errors** as long as no later finished run (**Done**, **With Errors** or **Aborted**) of the same exchange folder (or of the runs without exchange folder), direction and function exists and nobody has acknowledged it. A later **Refused** or **Running** run does not remove it from the tab. **Acknowledge** (button at the run, also for several selected runs) asks for a note and records date, user and note once; it cannot be undone and changes neither the steps nor the state nor the result. The accounting administration acknowledges all runs, the statement users the runs of the statements (camt), the payment users the runs of the payments (pain).

## Statement Files

Every file in `IN_CAMT` gets an entry in **Financial › Banking › Statement Files (IN)** and goes through the states **New**, **Checked**, **Ready to Import**, **Imported** and **Archived**; besides **Ignored** (format not activated), **Duplicate**, **Error** and **Discarded** (tab **To Review**). Each step is a function of the list, for one or several selected entries:

- **Fetch Statement Files (IN)** (menu entry **Financial › Banking › Fetch Statement Files (IN)**, also an action of the list; for one or all exchange folders): collects the files matching the file pattern (not recursive, without hidden files), then checks and assigns them; it does not import.
- **Check**: the file is ready when it is not empty, older than the minimum age, unchanged between two measurements 2 seconds apart, can be opened exclusively and is well-formed XML; otherwise it stays **New** (a file that is not well-formed becomes an error after one hour). The format comes from the namespace; a format not activated at the exchange folder gives **Ignored**. The same SHA-256 as a file of the exchange folder that was imported (also when archived afterwards) or as an earlier file still in work gives **Duplicate**; files with **Error**, **Discarded**, **Ignored** or **Duplicate** do not count.
- **Assign**: each statement is assigned by its IBAN to the statement journal of a company of the exchange folder; all statements of a file must belong to one company, and to the bank accounts of the exchange folder if it has any. A statement already imported (not cancelled) with the same IBAN and the features chosen (statement ID, electronic sequence number, to date) gives **Duplicate**; the message ID is not compared.
- **Import**: reads the file once, compares its SHA-256 with the checked one, assigns and checks for duplicates again and imports exactly these bytes with the standard wizard **Import Statement** for the company; the statements stay in draft. After the commit the file is copied under a temporary name into the statement archive folder, checked and renamed; the original is removed only when it is unchanged.
- **Archive** (with confirmation): an imported entry changes only its state; a file **Ignored** goes to the archive folder, **Duplicate**, **Error** and **Discarded** to the error folder. A file is never overwritten; an existing name gets a counter (`name_1.xml`).
- **Discard** (with reason), **Reprocess** (from **Error**, **Ignored** and **Discarded**; again from the step with the error), **Continue** (each entry in one go up to **Imported** or the first error).

Each function writes one run per exchange folder under a lock of the exchange folder: a second call for the same exchange folder is refused. Every entry and step runs in a transaction of its own; the next run first completes a file move left unfinished by an abort. The statement files are visible to the accounting administration and the statement users only.

## Scheduled Action for the Statement Files

The module installs the scheduled action **Process Statements from the Banking Software (camt)** (**Administration › Scheduler › Actions**, method `banking.statement.file|cron_process_camt`) **inactive**, without companies and with an interval of 15 minutes; an update of the module keeps its settings. Activate it only after the exchange folders have been set up and checked (**Check Folders**) and `exchange` is on.

At each tick it processes every active exchange folder with **Import Statements**, one run per exchange folder (function **Process Statement Files**) under the lock of the exchange folder:

- first the restart: runs left **Running** become **Aborted**, file moves left unfinished are completed;
- **Fetch Statement Files (IN)**: collect, check and assign;
- **Import** of the entries **Ready to Import**, only when **Import Automatically** is set at the exchange folder;
- **Archive** of the imported entries after **Days until Archiving** (only the state; `0` archives them in the same run). Problem files are never archived automatically.

An error in one exchange folder or one entry does not stop the others. An error of a standard function called by the module (**Import Statement**, **Apply Statement Rules**, **Do SEPA Message**) gives the entry the message “Error in the Tryton standard (…): …”, any other error “unexpected error: …” (see [5 Troubleshooting]({{% relref "/tryton-banking-folder/fehlerbehebung" %}})). Without any such exchange folder the action writes one run without exchange folder. The trigger of the run is **Cron, started automatically** for the scheduler and **Cron, started manually** for **Run Once**.

The action runs once per tick, also when companies are set at it: an exchange folder may belong to several companies, so a call per company would process it several times. Companies at the action only select the exchange folders (those with at least one of the companies); leave them empty to process all.

When another run holds the lock of an exchange folder, the run is **Refused** without notification. In display mode the action ends at once without run, error and notification; the log of the process that runs it (`trytond-cron`, for **Run Once** `trytond`) shows one line `display mode, nothing processed` at level `INFO`. Without a logging configuration Tryton logs only errors: start the process with `-vv` (or `TRYTOND_LOGGING_LEVEL=20`) to see it.

**Notifications:** a user subscribes in the preferences (**Notifications**, **Process Statements from the Banking Software (camt)**). On new files, files imported automatically, entries **Ready to Import** without automatic import, duplicates or errors, the subscribers who belong to a company of the exchange folder get one notification per exchange folder with a link to the entries concerned; otherwise none. **Run Once** notifies the user who started it instead. Details in [4 Notifications]({{% relref "/tryton-banking-folder/benachrichtigungen" %}}).

**Language of the runs:** steps, summary and messages are stored as text. The scheduler runs without a user language, so a run of the action writes in the language of the company of the exchange folder (field **Language** of the company's party; the first company with a language); without one in the default language of the database (`en` unless `[database] language` was set when the database was created). A run started by hand (also **Run Once**, **Run Banking Exchange**) uses the language of the user; notifications the language of each recipient.

## Scheduled Action for the Payment Files

The module installs the scheduled action **Process Payments for the Banking Software (pain)** (method `banking.payment.file|cron_process_pain`) **inactive**, without companies and with an interval of 15 minutes, like the action for the statement files (once per tick, companies only select the exchange folders, display mode, refused runs without notification).

At each tick it processes every active exchange folder with **Export Payments**, one run per exchange folder (function **Process Payment Files**) under its lock:

- first the restart: runs left **Running** become **Aborted**, own staging files without committed export are removed, exported files still in the staging folder are renamed into `OUT_PAIN` (never created again);
- **Prepare Payment Files (OUT)**: collect the waiting SEPA messages and check them;
- **Export** of the entries **Ready to Export**, only when **Export Automatically** is set at the exchange folder;
- **Check Pickup**, only when **Banking Software Deletes Picked up Files** is set: an entry whose file is no longer in `OUT_PAIN` becomes **Picked up**; a file still there after **Days until Pickup Warning** gives one warning (**Not Picked up**); the file is only looked at, never touched;
- **Archive** of the entries **Picked up** after **Days until Archiving** (only the state). Problem entries are archived only by hand.

Notifications (subscription **Process Payments for the Banking Software (pain)**), once per event as for the statement files: on new entries, on files exported into `OUT_PAIN` (always, because the user transfers them with the banking software), on entries **Ready to Export** without automatic export, on duplicates, errors or files not picked up; otherwise none.

## Run Banking Exchange

The menu entry **Financial › Banking › Run Banking Exchange** does by hand exactly what both scheduled actions do, for the exchange folders of the user's companies: statement files like **Process Statements from the Banking Software (camt)** (import only with **Import Automatically**) and payment files like **Process Payments for the Banking Software (pain)** (export only with **Export Automatically**), one run per exchange folder and direction with its own lock. A direction runs only for users allowed to operate it: statement files for accounting administration and statement, payment files for accounting administration and payment. The user is notified as described for the scheduled actions and also on refused runs.

## Rights

The module has no groups of its own; it uses those of the standard:

- **Accounting Administration**: everything; the only group that maintains the exchange folders (**Financial › Configuration › Banking**), checks, archives and reactivates them;
- **Statement**: reads the exchange folders and the runs, operates the statement files (**Statement Files (IN)**, **Fetch Statement Files (IN)**) and acknowledges the runs of the statements;
- **Payment**: reads the exchange folders and the runs, operates the payment files (**Payment Files (OUT)**, **Prepare Payment Files (OUT)**) and acknowledges the runs of the payments.

Statement users do not see the payment files, payment users not the statement files (neither the list, nor the menu entry, nor the tab of the run). **Accounting** alone grants nothing of the module. Nobody, also not the administrator, deletes an exchange folder, a run or a statement or payment file. The menu **Financial** of the standard is shown only to the groups **Accounting** and **Accounting Administration**: give statement and payment users also **Accounting** or another way into the menu.
