---
title: "7 Releases"
description: "Release notes of the Tryton module account_banking_folder."
weight: 70
---

## 8.0.0

First version, for Tryton 8.0.

- Exchange folders with folders relative to one root of the server, for one or more companies, optionally limited to bank accounts; **Check Folders**; archive, reactivate and copy instead of delete.
- Statement files (IN): fetch, check, assign, import with the standard wizard **Import Statement**, archive; duplicate check by content and by statement features; verified move into the archive or error folder.
- Payment files (OUT): prepare and check the waiting SEPA messages, export exactly their bytes through a staging folder into `OUT_PAIN`, check or confirm the pickup, archive; never exported twice.
- Scheduled actions **Process Statements from the Banking Software (camt)** and **Process Payments for the Banking Software (pain)** (installed inactive), the menu entry **Run Banking Exchange**, notifications of the events.
- Run log **Banking Runs** with open errors and acknowledgment.
- Optional XSD check against the files of the option `xsd_dir`; ZIP files are not processed.
- German translation.
