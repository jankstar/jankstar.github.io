---
title: "2 Kontoauszüge (IN)"
description: "Auszugsdateien (camt) in Tryton: abrufen, prüfen, zuordnen, importieren und archivieren; Status, Duplikate, automatischer Import, XSD-Abweichung und der importierte Kontoauszug."
weight: 20
---

Diese Seite richtet sich an die Anwender Kontoauszug (Gruppe **Kontoauszug**): Sie verfolgt eine Auszugsdatei von der Banking-Software bis zum festgeschriebenen Kontoauszug in Tryton.

## Der Weg einer Auszugsdatei

1. Die Bank sendet die Auszüge an die Banking-Software; diese exportiert sie als camt-Dateien in den Ordner `IN_CAMT`.
2. **Rechnungswesen › Banking › Auszugsdateien abrufen (IN)** – oder die geplante Aktion – findet die neuen Dateien und legt je Datei einen Eintrag in **Rechnungswesen › Banking › Auszugsdateien (IN)** an; die Einträge werden sofort geprüft und zugeordnet.
3. **Importieren** übergibt genau die Bytes der Datei an den Standard-Assistenten **Kontoauszug importieren**; die Auszüge entstehen als Entwurf im Kontoauszugsjournal des Bankkontos. Nach dem Import wird die Datei in den **Archivordner Kontoauszüge** verschoben.
4. Die Auszüge werden im Standard unter **Rechnungswesen › Auszüge › Auszüge** mit **Prüfen** und **Festschreiben** bearbeitet. Ist am Austauschverzeichnis **Kontoauszugsregeln anwenden** gesetzt, gleichen die Regeln des Moduls *Account Statement Rule* die Positionen direkt nach dem Import mit den offenen Posten ab.

Abgerufen wird für ein Austauschverzeichnis oder für alle: Feld **Austauschverzeichnis** leer lassen und **Abrufen** drücken.

## Die Liste

![Auszugsdateien (IN), Reiter Alle](auszugsdateien-liste.png)

Die Liste **Auszugsdateien (IN)** hat diese Reiter:

| Reiter | Einträge |
|--------|----------|
| **Offen** | **Neu** und **Geprüft** |
| **Bereit zum Import** | **Bereit zum Import** |
| **Zu prüfen** | **Ignoriert**, **Duplikat**, **Fehler**, **Verworfen** und **Geprüft** mit XSD-Abweichung; Zeilen mit Fehlern rot, die anderen gelb |
| **Importiert** | **Importiert** |
| **Archiviert** | **Archiviert** |
| **Alle** | alle Einträge |

Jeder Eintrag zeigt Datei, Austauschverzeichnis, Unternehmen, Konten, Anzahl der Auszüge und Umsätze, Status, letzte **Meldung**, Zeitpunkt von Erfassung und Import und gegebenenfalls die Markierung **XSD**. Das Formular zeigt die erzeugten Auszüge, die Dateidaten (SHA-256, Größe, Pfade), die Zeitpunkte und die Läufe. Der **Verarbeitungsstatus** zeigt, ob die Auszüge **Offen**, **Teilweise verbucht** (mindestens ein Auszug geprüft oder festgeschrieben) oder **Abgeschlossen** (alle festgeschrieben) sind; annullierte Auszüge zählen nicht.

Ein Benutzer sieht nur die Einträge seiner Unternehmen: vor der Zuordnung die Unternehmen des Austauschverzeichnisses, danach das gefundene Unternehmen.

## Status und Funktionen

![Status einer Auszugsdatei](statement_states.svg)

Die Status sind **Neu**, **Geprüft**, **Bereit zum Import**, **Importiert**, **Archiviert** und daneben **Ignoriert**, **Duplikat**, **Fehler** und **Verworfen**.

| Von | Funktion | Nach |
|-----|----------|------|
| – | **Auszugsdateien abrufen (IN)** | **Neu** (danach **Prüfen** und **Zuordnen** im selben Lauf) |
| Neu | **Prüfen** | **Geprüft**; **Ignoriert** (Format nicht aktiviert), **Duplikat**, **Fehler**; bleibt **Neu**, wenn die Datei noch nicht bereit ist |
| Geprüft | **Zuordnen** | **Bereit zum Import**; **Duplikat**, **Fehler** |
| Bereit zum Import | **Importieren** | **Importiert**; **Duplikat**, **Fehler** |
| Importiert | **Archivieren**, von Hand oder durch die geplante Aktion nach den Tagen bis zum Archivieren | **Archiviert** (nur der Status; die Datei liegt schon im Archivordner) |
| Ignoriert, Duplikat, Fehler, Verworfen | **Archivieren**, nur von Hand, mit Bestätigung | **Archiviert**; die Datei wird in den Archivordner (*Ignoriert*) oder den Fehlerordner (die anderen) verschoben |
| Geprüft, Bereit zum Import, Fehler | **Verwerfen**, mit Begründung | **Verworfen** |
| Fehler, Ignoriert, Verworfen | **Erneut verarbeiten**; bei *Verworfen* mit Begründung | **Neu**, nach einem Fehler beim Zuordnen **Geprüft**; danach erneut geprüft und zugeordnet |
| Geprüft mit XSD-Abweichung | **Erneut verarbeiten**, ohne Begründung | **Neu**; geprüft gegen den aktuellen XSD-Ordner, dann zugeordnet, wenn keine Abweichung bleibt |
| Neu, Geprüft, Bereit zum Import | **Weiter** | jeder Eintrag in einem Zug bis **Importiert** oder bis zum ersten Fehler bzw. „nicht bereit“ |
| Geprüft mit XSD-Abweichung | **Weiter trotz XSD-Abweichung**, mit Bestätigung | zugeordnet und importiert wie mit **Weiter** |

Die Buttons stehen im Formular und, für mehrere markierte Einträge, im Aktionsmenü der Liste; sind Einträge markiert, zeigt die Liste unten die passenden Buttons (im Bild **Archivieren**, **Verwerfen** und **Erneut verarbeiten** für einen Eintrag im Status Fehler). Ein **Duplikat** wird nie importiert und kann nicht erneut verarbeitet werden; es wird nur archiviert.

### Prüfen

Eine Datei ist bereit, wenn sie nicht leer ist, älter als das **Mindestalter** des Austauschverzeichnisses, zwischen zwei Messungen im Abstand von 2 Sekunden unverändert, nicht von einem anderen Programm geöffnet und wohlgeformtes XML. Eine nicht bereite Datei bleibt **Neu** mit dem Grund in **Meldung** („nicht bereit: …“); der nächste Lauf prüft sie erneut. Eine nicht wohlgeformte Datei wird nach einer Stunde zum Fehler. Das Format wird aus der Datei ermittelt (camt.052, camt.053 oder camt.054, jede Version); ein am Austauschverzeichnis nicht aktiviertes Format ergibt **Ignoriert**.

ZIP-Dateien werden nicht verarbeitet: Eine Datei, die ein ZIP-Archiv ist, wird ohne Öffnen zum **Fehler** „ZIP wird nicht unterstützt, bitte entpacken und die XML-Dateien einzeln ablegen“. Den Eintrag archivieren und die entpackten XML-Dateien in `IN_CAMT` legen.

### Zuordnen

Jeder Auszug der Datei wird über seine IBAN dem Kontoauszugsjournal eines Unternehmens des Austauschverzeichnisses zugeordnet. Alle Auszüge einer Datei müssen zu einem Unternehmen gehören, und zu den Bankkonten des Austauschverzeichnisses, falls es welche hat. Für jedes Konto wird ein Kontoauszugsjournal gebraucht; ohne eines wird der Eintrag zum **Fehler**.

### Duplikate

Eine Datei ist ein **Duplikat**,

- wenn eine Datei gleichen Inhalts (SHA-256) desselben Austauschverzeichnisses schon importiert wurde (auch wenn sie danach archiviert wurde) oder als früherer Eintrag noch in Arbeit ist; Dateien mit **Fehler**, **Verworfen**, **Ignoriert** oder **Duplikat** zählen nicht, so dass eine korrigierte Datei erneut geliefert werden kann;
- wenn für dieselbe IBAN schon ein Auszug mit Umsätzen importiert wurde (nicht annulliert), mit denselben am Austauschverzeichnis gewählten Merkmalen: **Auszugs-ID**, **Elektronische Auszugsnummer**, **Bis-Datum**. Auch Auszüge, die von Hand mit dem Standard-Assistenten importiert wurden, werden gefunden.

Fehlt in der Datei ein Merkmal, das am Austauschverzeichnis gewählt ist, ergibt das einen **Fehler**.

### Automatischer Import

Die geplante Aktion **Kontoauszüge aus der Banking-Software verarbeiten (camt)** ruft die Dateien ab, prüft und ordnet sie zu. Importiert wird nur, wenn das Austauschverzeichnis **Automatisch importieren** hat; sonst warten die Einträge in **Bereit zum Import**, und eine Benachrichtigung „zu importieren: N“ fordert zum Import von Hand auf. Importierte Einträge werden nach den **Tagen bis zum Archivieren** archiviert. Problemdateien werden nie automatisch archiviert.

### XSD-Abweichung

Hat die Administration XSD-Dateien bereitgestellt, prüft **Prüfen** die Datei auch gegen die Schemas ihres Namensraums. Die Spalte **XSD** zeigt **Nicht geprüft**, **Gültig** oder **Abweichung**; das Formular zeigt Schema und Meldungen in der Gruppe **XSD-Prüfung**. Die Meldungen der Schemaprüfung kommen aus der XML-Bibliothek und sind englisch.

Ein Eintrag mit Abweichung bleibt **Geprüft** und steht im Reiter **Zu prüfen**. Er wird weder automatisch zugeordnet noch importiert; **Zuordnen**, **Importieren** und **Weiter** sind ausgeblendet. Zu entscheiden ist:

- Die Datei ist in Ordnung: **Weiter trotz XSD-Abweichung**.
- Die XSD-Dateien waren falsch oder wurden ersetzt: **Erneut verarbeiten** prüft gegen den aktuellen XSD-Ordner.
- Die Datei ist falsch: **Verwerfen** und bei der Bank oder dem Support der Banking-Software eine korrekte Datei anfordern.

## Ordner

Eine Datei verlässt `IN_CAMT` nur nach erfolgreichem Import (in den Archivordner) oder durch **Archivieren** von Hand (Problemdateien). Tryton kopiert sie unter einem temporären Namen, prüft die Kopie und entfernt das Original nur, wenn es in der Zwischenzeit nicht geändert wurde; ein schon vorhandener Name im Zielordner erhält einen Zähler (`name_1.xml`). Dateien mit **Ignoriert**, **Duplikat**, **Fehler** oder **Verworfen** bleiben bis zum Archivieren in `IN_CAMT`; danach liegen sie im Fehlerordner.

## Der Kontoauszug

Die vom Modul erzeugten Auszüge sind normale Kontoauszüge des Standards im Status **Entwurf**. Der Reiter **Sonstiges** des Auszugs zeigt **Auszugsdatei**, **camt-Kontonummer**, **Elektronische Auszugsnummer**, **camt-Bis-Datum** und **camt-Nachrichten-ID**. Den Auszug prüfen, die von den Regeln nicht zugeordneten Positionen ergänzen und festschreiben. Die an die Banking-Software exportierten Zahlungen setzt der Standard beim Prüfen des Auszugs auf **Erfolgreich** oder **Fehlgeschlagen**, oder sie werden von Hand gesetzt (siehe [3 Zahlungen (OUT)]({{% relref "/tryton-banking-folder/zahlungen" %}})).
