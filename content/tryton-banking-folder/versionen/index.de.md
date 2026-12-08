---
title: "7 Versionen"
description: "Versionshinweise zum Tryton-Modul account_banking_folder."
weight: 70
---

## 8.0.0

Erste Version, für Tryton 8.0.

- Austauschverzeichnisse mit Ordnern relativ zu einer Wurzel des Servers, für ein oder mehrere Unternehmen, optional auf Bankkonten beschränkt; **Verzeichnisse prüfen**; Archivieren, Reaktivieren und Kopieren statt Löschen.
- Auszugsdateien (IN): abrufen, prüfen, zuordnen, mit dem Standard-Assistenten **Kontoauszug importieren** importieren, archivieren; Duplikatprüfung nach Inhalt und nach Auszugsmerkmalen; geprüftes Verschieben in den Archiv- oder Fehlerordner.
- Zahlungsdateien (OUT): wartende SEPA-Nachrichten bereitstellen und prüfen, genau ihre Bytes über einen Zwischenordner nach `OUT_PAIN` exportieren, Abholung prüfen oder bestätigen, archivieren; nie doppelt exportiert.
- Geplante Aktionen **Kontoauszüge aus der Banking-Software verarbeiten (camt)** und **Zahlungen für die Banking-Software verarbeiten (pain)** (inaktiv installiert), der Menüpunkt **Banking-Austausch ausführen**, Benachrichtigungen zu den Ereignissen.
- Protokoll **Banking-Läufe** mit offenen Fehlern und Quittieren.
- Optionale XSD-Prüfung gegen die Dateien der Option `xsd_dir`; ZIP-Dateien werden nicht verarbeitet.
- Deutsche Übersetzung.
