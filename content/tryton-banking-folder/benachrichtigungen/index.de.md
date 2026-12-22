---
title: "4 Benachrichtigungen"
description: "Benachrichtigungen von account_banking_folder: wer sie erhält, was die Texte zu Auszugs- und Zahlungsdateien bedeuten und was zu tun ist."
weight: 40
---

Das Modul benachrichtigt, wenn etwas geschehen ist oder wenn ein Benutzer handeln muss. Ohne ein solches Ereignis gibt es keine Benachrichtigung; der Nachweis ist immer der Lauf unter **Rechnungswesen › Banking › Banking-Läufe**.

## Wer sie erhält

- **Geplante Aktionen:** die Benutzer, die **Kontoauszüge aus der Banking-Software verarbeiten (camt)** oder **Zahlungen für die Banking-Software verarbeiten (pain)** in ihren Einstellungen abonniert haben (Feld **Benachrichtigungen**) und zu einem Unternehmen des Austauschverzeichnisses gehören.
- **Einmal ausführen** einer geplanten Aktion, **Banking-Austausch ausführen** und die Funktionen der Listen: der Benutzer, der sie gestartet hat.
- **Verzeichnisse prüfen** zeigt sein Ergebnis in einem Dialog, nicht als Benachrichtigung.

Der Titel ist **Auszugsdateien (IN)** oder **Zahlungsdateien (OUT)**. Der Text nennt das Austauschverzeichnis (bei den geplanten Aktionen) und zählt die Ereignisse, z. B.:

```text
Verzeichnis 1: neu: 2, importiert: 2 – bitte Kontoauszug prüfen und buchen
```

![Benachrichtigungen im Benutzermenü, links das Menü Rechnungswesen › Banking](benachrichtigungen.png)

Die Benachrichtigungen erscheinen im Benutzermenü oben rechts, mit Info- oder Warnsymbol; ein Klick öffnet die verlinkten Einträge.

Es erscheinen nur Zähler ungleich 0. Eine Benachrichtigung verlinkt die betroffenen Einträge in der Reihenfolge Fehler, Handlungsbedarf (einschließlich XSD-Abweichungen), neu, importiert bzw. exportiert. Sie ist in der Sprache des Empfängers geschrieben.

Jedes Ereignis wird einmal gemeldet, in dem Lauf, in dem ein Eintrag seinen Status erreicht: Ein Eintrag, der in **Bereit zum Import** oder **Bereit zum Export** bleibt, wird beim nächsten Durchlauf nicht erneut gemeldet. Ein Eintrag, der im selben Lauf neu ist und importiert bzw. exportiert wird, gilt nicht als Handlungsbedarf.

## Was sie bedeuten

### Auszugsdateien (IN)

| Text | Symbol | Bedeutung | Was tun |
|------|--------|-----------|---------|
| neu: N | Info | N Auszugsdateien wurden aus `IN_CAMT` abgerufen | nichts; sie werden weiterverarbeitet |
| importiert: N – bitte Kontoauszug prüfen und buchen | Info | N Dateien wurden importiert; ihre Auszüge sind Entwürfe | Auszüge unter **Rechnungswesen › Auszüge › Auszüge** prüfen und festschreiben |
| zu importieren: N | Warnung | N Dateien sind **Bereit zum Import**; das Austauschverzeichnis importiert nicht automatisch | in **Auszugsdateien (IN)**, Reiter **Bereit zum Import**, importieren |
| XSD-Abweichung: N | Warnung | N Dateien sind **Geprüft**, bestehen aber keine XSD-Datei ihres Namensraums | **XSD-Meldungen** ansehen; **Weiter trotz XSD-Abweichung**, **Erneut verarbeiten** nach Ersetzen der XSD-Dateien oder **Verwerfen** |
| Duplikate: N | Warnung | N Dateien wurden schon importiert (gleicher Inhalt oder gleicher Auszug) | prüfen, dass nichts fehlt; Duplikate **archivieren** |
| Fehler: N | Warnung | N Dateien haben einen Fehler, oder ein Austauschverzeichnis konnte nicht verarbeitet werden | **Meldung** des Eintrags und Schritte des Laufs lesen, Ursache beheben (siehe [5 Fehlerbehebung]({{% relref "/tryton-banking-folder/fehlerbehebung" %}})), **Erneut verarbeiten** |
| abgewiesen: N | Warnung | nur von Hand: ein anderer Lauf verarbeitete dasselbe Austauschverzeichnis | den anderen Lauf abwarten, dann neu starten |

### Zahlungsdateien (OUT)

| Text | Symbol | Bedeutung | Was tun |
|------|--------|-----------|---------|
| neu: N | Info | N wartende SEPA-Nachrichten wurden bereitgestellt | nichts; sie werden weiterverarbeitet |
| exportiert: N – bitte in der Banking-Software autorisieren und senden | Info | N Dateien liegen in `OUT_PAIN`; immer gemeldet, weil die Banking-Software für jede eine Autorisierung braucht | die Aufträge in der Banking-Software autorisieren und senden |
| zu exportieren: N | Warnung | N Dateien sind **Bereit zum Export**; das Austauschverzeichnis exportiert nicht automatisch | in **Zahlungsdateien (OUT)**, Reiter **Bereit zum Export**, exportieren |
| nicht abgeholt: N | Warnung | N exportierte Dateien liegen nach der Frist für die Abholung noch in `OUT_PAIN` | in der Banking-Software nachsehen, ob der Ordner durchsucht wird |
| XSD-Abweichung: N | Warnung | N Dateien sind **Bereit zum Export**, bestehen aber keine XSD-Datei ihres Namensraums | **XSD-Meldungen** ansehen; **Exportieren trotz XSD-Abweichung**, **Erneut verarbeiten** nach Ersetzen der XSD-Dateien oder **Verwerfen** |
| Duplikate: N | Warnung | N SEPA-Nachrichten oder Zahlungen wurden schon exportiert | Zahlungslauf prüfen; Duplikate **archivieren** |
| Fehler: N | Warnung | N Dateien haben einen Fehler, oder ein Austauschverzeichnis konnte nicht verarbeitet werden | **Meldung** und Schritte des Laufs lesen (siehe [5 Fehlerbehebung]({{% relref "/tryton-banking-folder/fehlerbehebung" %}})) |
| abgewiesen: N | Warnung | nur von Hand: ein anderer Lauf verarbeitete dasselbe Austauschverzeichnis | den anderen Lauf abwarten, dann neu starten |

Das Symbol ist eine Warnung, sobald ein Teil Handlungsbedarf meldet, sonst eine Information. Eine Datei **Geprüft** oder **Bereit zum Export** ohne Schema für ihren Namensraum ist **Nicht geprüft**; das steht im Lauf, wird aber nicht gemeldet.
