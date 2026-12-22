---
title: "Tryton Banking Folder"
weight: 2
description: "Handbuch zum Tryton-Modul account_banking_folder: Kontoauszüge (camt) und SEPA-Zahlungsdateien (pain) über gemeinsame Ordner mit der Banking-Software austauschen."
---

Das Modul **account_banking_folder** tauscht Bankdateien zwischen Tryton und einer Banking-Software (z. B. SFirm oder StarMoney) über gemeinsame Ordner aus. Nur die Banking-Software hat die Verbindung zur Bank (EBICS) und die Bankschlüssel; Tryton spricht nie mit der Bank, es liest und schreibt nur Dateien:

- **IN** – Kontoauszüge (camt.053, optional camt.052 und camt.054), die die Banking-Software in den Auszugsordner `IN_CAMT` exportiert, werden abgeholt, geprüft und als Kontoauszüge in Tryton importiert.
- **OUT** – SEPA-Nachrichten von Tryton (pain.001 Überweisungen, pain.008 Lastschriften) werden in den Zahlungsordner `OUT_PAIN` exportiert; dort liest die Banking-Software sie ein, und sie werden in der Banking-Software autorisiert und gesendet.

IN und OUT sind wie die Ordnernamen aus Sicht von Tryton benannt. Die Banking-Software sieht es umgekehrt: Sie *exportiert* die Auszüge und *liest* die Zahlungsdateien ein.

## Was das Modul nicht macht

Das Modul transportiert nur Dateien. Es erzeugt oder ändert nie eine Bankdatei, weder einen Kontoauszug noch eine Zahlungsdatei:

- Kontoauszüge werden ausschließlich vom Standard-Assistenten **Kontoauszug importieren** gelesen; Prüfen und Festschreiben der Auszüge erfolgt im Standard.
- Zahlungsdateien sind die SEPA-Nachrichten des Standards im Format, das am Zahlungsjournal gewählt ist; die Datei in `OUT_PAIN` enthält genau die Bytes der Nachricht, das Modul wählt nur den Dateinamen.
- Den Abgleich der Auszugspositionen mit offenen Posten übernimmt das Standardmodul **Account Statement Rule** (Kontoauszugsregeln), wenn es aktiviert ist.

Das Modul richtet die Banking-Software nicht ein und empfängt keine Statusmeldungen der Bank (pain.002).

## Menü

<img src="/tryton-banking-folder/menue.png" alt="Menü Rechnungswesen mit Einstellungen › Banking und Banking" style="max-width:340px">

Das Modul ergänzt das Menü **Rechnungswesen** an zwei Stellen:

- **Rechnungswesen › Einstellungen › Banking › Austauschverzeichnisse** – die Einrichtung durch die Buchhaltungsadministration, siehe [1 Administration]({{% relref "/tryton-banking-folder/administration" %}}).
- **Rechnungswesen › Banking** (nach **Auszüge**) – die operativen Funktionen:

| Menüpunkt | Zweck |
|-----------|-------|
| **Banking-Austausch ausführen** | beide Richtungen von Hand verarbeiten, wie die geplanten Aktionen |
| **Auszugsdateien (IN)** | Liste der Auszugsdateien, siehe [2 Kontoauszüge (IN)]({{% relref "/tryton-banking-folder/kontoauszuege" %}}) |
| **Auszugsdateien abrufen (IN)** | neue Dateien aus `IN_CAMT` abrufen, prüfen und zuordnen |
| **Zahlungsdateien (OUT)** | Liste der Zahlungsdateien, siehe [3 Zahlungen (OUT)]({{% relref "/tryton-banking-folder/zahlungen" %}}) |
| **Zahlungsdateien bereitstellen (OUT)** | wartende SEPA-Nachrichten übernehmen und prüfen |
| **Banking-Läufe** | Protokoll aller Läufe mit offenen Fehlern |

## Aufbau des Handbuchs

Jede Seite richtet sich an eine Rolle:

| Seite | Für |
|-------|-----|
| [1 Administration]({{% relref "/tryton-banking-folder/administration" %}}) | Buchhaltungsadministration: Serveroptionen, Ordner, Austauschverzeichnisse, geplante Aktionen, Rechte |
| [2 Kontoauszüge (IN)]({{% relref "/tryton-banking-folder/kontoauszuege" %}}) | Anwender Kontoauszug: von der Auszugsdatei bis zum festgeschriebenen Auszug |
| [3 Zahlungen (OUT)]({{% relref "/tryton-banking-folder/zahlungen" %}}) | Anwender Zahlung: vom Zahlungslauf bis zur Datei, die die Banking-Software sendet |
| [4 Benachrichtigungen]({{% relref "/tryton-banking-folder/benachrichtigungen" %}}) | was eine Benachrichtigung bedeutet und was zu tun ist |
| [5 Fehlerbehebung]({{% relref "/tryton-banking-folder/fehlerbehebung" %}}) | typische Meldungen und ihre Lösung |
| [6 Konfiguration]({{% relref "/tryton-banking-folder/konfiguration" %}}) | technische Referenz der Serveroptionen und Funktionen |
| [7 Versionen]({{% relref "/tryton-banking-folder/versionen" %}}) | Änderungen der Versionen |

Das Modul gibt es für Tryton 8.0; es setzt die Standardmodule `account_statement_sepa` und `account_payment_sepa` voraus, `account_statement_rule` ist optional. Die Einrichtung von Hausbank, Zahlungsjournalen und Kontoauszugsjournalen im Standard beschreibt [4.2 Zahlungen]({{% relref "/tryton-real-estate/rechnungswesen/zahlungen" %}}) im Handbuch Tryton Real Estate.

{{% pages display="tree" %}}
