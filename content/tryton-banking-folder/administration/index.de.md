---
title: "1 Administration"
description: "Einrichtung von account_banking_folder: Serveroptionen, Ordner, Austauschverzeichnisse, Verzeichnisse prüfen, geplante Aktionen, Sprache der Läufe, Rechte, Banking-Läufe und XSD-Prüfung."
weight: 10
---

Diese Seite richtet sich an die Buchhaltungsadministration: Sie richtet den Austausch mit der Banking-Software einmal ein und überwacht ihn danach. Die technischen Einzelheiten der Serveroptionen stehen in [6 Konfiguration]({{% relref "/tryton-banking-folder/konfiguration" %}}).

## Überblick

![Ordner eines Austauschverzeichnisses](folders.svg)

| Ordner | Geschrieben von | Gelesen oder verschoben von | Inhalt |
|--------|-----------------|-----------------------------|--------|
| Eingang Kontoauszüge (`IN_CAMT`) | Banking-Software (Export der Auszüge) | Tryton (**Auszugsdateien abrufen (IN)**, **Importieren**) | camt.053, optional camt.052 und camt.054 |
| Archivordner Kontoauszüge | Tryton | – | importierte und ignorierte Auszugsdateien |
| Fehlerordner Kontoauszüge | Tryton (nur bei **Archivieren** von Hand) | Anwender Kontoauszug | Duplikate, fehlerhafte und verworfene Dateien |
| Zwischenordner Zahlungen (Staging) | Tryton (**Exportieren**) | Tryton (Umbenennen nach `OUT_PAIN` nach dem Commit) | Zahlungsdateien vor der Übergabe |
| Ausgang Zahlungen (`OUT_PAIN`) | Tryton (nur durch Umbenennen aus dem Zwischenordner) | Banking-Software (Durchsuchen des Ordners); die Datei bleibt liegen oder die Banking-Software löscht sie | pain.001, pain.008 |

Die Banking-Software sieht nur `IN_CAMT` und `OUT_PAIN`; die drei anderen Ordner gehören Tryton. Tryton überschreibt oder löscht in diesen Ordnern nie eine Datei – außer der eigenen Datei im Zwischenordner nach einem fehlgeschlagenen Export und dem Original in `IN_CAMT` nach einer geprüften Kopie ins Archiv. Liegt eine Zahlungsdatei in `OUT_PAIN`, fasst Tryton sie nicht mehr an.

## Serverkonfiguration

Die Serveradministration setzt drei Optionen im Abschnitt `[account_banking_folder]` der `trytond.conf`:

- `roots` – der Wurzelordner der gemeinsamen Ordner aus Sicht des Tryton-Servers, z. B. `/mnt/FiBu_Banking`; alle Ordner der Austauschverzeichnisse sind relativ dazu.
- `exchange` – der Dateiaustausch ein oder aus; auf Testsystemen und auf Kopien der Produktivdatenbank ausgeschaltet lassen.
- `xsd_dir` – optional ein Ordner mit XSD-Dateien für eine Schemaprüfung, siehe [XSD-Prüfung](#xsd-prüfung).

Ohne gültigen Wurzelordner oder mit `exchange` aus ist das Modul im **Anzeigemodus**: Keine Funktion läuft, keine Datei wird gelesen oder geschrieben, kein Lauf wird protokolliert. Die Austauschverzeichnisse zeigen den Grund im Feld **Anzeigemodus** und bleiben änderbar. Nach einer Änderung der Optionen den Server neu starten.

## Ordner

Tryton legt nie einen Ordner an und löscht nie einen. Alle Ordner eines Austauschverzeichnisses werden vorher auf der Freigabe unterhalb des Wurzelordners angelegt:

- für Kontoauszüge: **Eingang Kontoauszüge** (`IN_CAMT`), **Archivordner Kontoauszüge** und **Fehlerordner Kontoauszüge**;
- für Zahlungen: **Ausgang Zahlungen** (`OUT_PAIN`) und **Zwischenordner Zahlungen (Staging)** auf derselben Freigabe wie `OUT_PAIN` (Umbenennen funktioniert nur innerhalb einer Freigabe).

Kein Ordner darf gleich einem anderen sein oder in einem anderen liegen – innerhalb eines Austauschverzeichnisses und über alle aktiven Austauschverzeichnisse. Der Benutzer, unter dem der Tryton-Server läuft, braucht Lese- und Schreibrechte auf `IN_CAMT` und Schreibrechte auf die anderen Ordner.

## Austauschverzeichnisse

Ein Austauschverzeichnis ist ein Satz Ordner für ein oder mehrere Unternehmen. Es wird gepflegt unter **Rechnungswesen › Einstellungen › Banking › Austauschverzeichnisse**.

![Austauschverzeichnis, Reiter Kontoauszüge (camt)](austauschverzeichnis-camt.png)

| Bereich | Inhalt |
|---------|--------|
| Kopf | **Name**; **Unternehmen**, für die das Austauschverzeichnis arbeitet; optional **Bankkonten**, um es auf einzelne Bankkonten dieser Unternehmen zu beschränken; **Wurzel** und **Dateiaustausch** des Servers zur Information |
| Reiter **Kontoauszüge (camt)** | **Kontoauszüge importieren** schaltet die Richtung ein; die Ordner; das **Dateimuster** (z. B. `*.xml`, mehrere durch Leerzeichen getrennt); die zu verarbeitenden Formate **Kontoauszug (camt.053)**, **Vormerkposten (camt.052)** und **Sammlerauflösung (camt.054)**; das **Mindestalter** einer Datei in Sekunden; **Automatisch importieren**; **Tage bis zum Archivieren**; **Kontoauszugsregeln anwenden**; die Merkmale der Duplikatprüfung (**Auszugs-ID**, **Elektronische Auszugsnummer**, **Bis-Datum**, mindestens eines) |
| Reiter **Zahlungen (pain)** | **Zahlungen exportieren** schaltet die Richtung ein; **Ausgang Zahlungen** und **Zwischenordner Zahlungen (Staging)**; **Export ab**: nur SEPA-Nachrichten, die ab diesem Zeitpunkt erstellt wurden; **Automatisch exportieren**; **Banking-Software löscht übernommene Dateien**; **Frist für die Abholung (Tage)** und **Tage bis zum Archivieren** |
| Reiter **Archiv** | Datum, Benutzer und Grund der Archivierung |

![Austauschverzeichnis, Reiter Zahlungen (pain)](austauschverzeichnis-pain.png)

Das Feld **Frist für die Abholung (Tage)** erscheint erst, wenn **Banking-Software löscht übernommene Dateien** gesetzt ist; im Bild ist es deshalb ausgeblendet.

**Banking-Software löscht übernommene Dateien** nur setzen, wenn die Banking-Software die Dateien in `OUT_PAIN` nach dem Einlesen wirklich löscht; dann erkennt **Abholung prüfen** die Abholung an der fehlenden Datei. Sonst ausgeschaltet lassen: Die Anwender Zahlung bestätigen die Übernahme von Hand, und `OUT_PAIN` wächst weiter, weil Tryton exportierte Dateien nie löscht; aufgeräumt wird dann von der Administration (siehe *Dateien in OUT_PAIN* in [3 Zahlungen]({{% relref "/tryton-banking-folder/zahlungen" %}})).

Die fünf Ordnerfelder haben eine Eingabehilfe: Beim Tippen schlägt der Client die vorhandenen Unterordner unterhalb der Wurzel vor, Ebene für Ebene (z. B. listet `company1/` die Ordner in `company1`). Vorgeschlagen werden nur Ordner, keine Dateien und keine versteckten Ordner (Name beginnt mit `.`), höchstens 50 und nur unterhalb der Wurzel; ein symbolischer Link, der aus der Wurzel herausführt, wird nicht vorgeschlagen. Die Eingabehilfe liest nur und legt nichts an; sie braucht eingeschalteten Dateiaustausch, eine gültige Wurzel und das Recht, Austauschverzeichnisse zu ändern. Ordner, die schon ein anderes Austauschverzeichnis benutzt, werden ebenfalls vorgeschlagen; beim Speichern wird das gemeldet.

Mindestens eine Richtung muss eingeschaltet sein. Beim Speichern gilt:

- Ein Unternehmen hat höchstens ein aktives Austauschverzeichnis ohne Bankkonten.
- Ein Bankkonto steht in höchstens einem aktiven Austauschverzeichnis und muss zu einem seiner Unternehmen gehören.
- Nur ein Benutzer, der zu allen Unternehmen des Austauschverzeichnisses gehört, kann es ändern.

Zuständig für eine Zahlung ist das aktive Austauschverzeichnis mit **Zahlungen exportieren** und dem Unternehmen der SEPA-Nachricht, das das Bankkonto des Zahlungsjournals enthält; sonst das des Unternehmens ohne Bankkonten. Kontoauszüge werden über ihre IBAN dem Kontoauszugsjournal eines Unternehmens des Austauschverzeichnisses zugeordnet.

Beispiel: Die Unternehmen *Unternehmen 1* und *Unternehmen 2* teilen sich ein Austauschverzeichnis ohne Bankkonten mit den Ordnern `company1/IN_CAMT`, `company1/IN_ARCHIVE`, `company1/IN_ERROR`, `company1/OUT_PAIN` und `company1/OUT_STAGING` unterhalb der Wurzel.

### Verzeichnisse prüfen

Der Button **Verzeichnisse prüfen** prüft für die markierten Austauschverzeichnisse, ob jeder Ordner existiert, ein Ordner ist, die nötigen Rechte hat und unterhalb der Wurzel liegt, und ob der Zwischenordner auf derselben Freigabe wie `OUT_PAIN` liegt. Er legt nichts an, schreibt, liest und löscht nichts und schaut nicht in die Ordner hinein. Das Ergebnis erscheint in einem Dialog, ein Absatz je Austauschverzeichnis und am Ende der Absatz *XSD-Prüfung*; jedes Austauschverzeichnis erhält einen Lauf. Nach jeder Änderung der Ordner und vor dem Aktivieren der geplanten Aktionen ausführen.

![Ergebnis von Verzeichnisse prüfen](verzeichnisse-pruefen.png)

Der Dialog listet jeden Ordner mit seinem Befund („bereit“) und verweist auf den Lauf; darunter steht unter **XSD-Prüfung** der XSD-Ordner mit der Anzahl der Schemas und ihren Namensräumen. Die Tabelle **Läufe** zeigt den geschriebenen Lauf mit Richtung **Verzeichnisse** und Auslöser **Schaltfläche**.

### Archivieren, reaktivieren, kopieren

Austauschverzeichnisse werden nie gelöscht. **Archivieren** fragt nach einem Grund und einer Bestätigung; ein archiviertes Austauschverzeichnis wird nicht verarbeitet, seine Ordner sind für ein anderes frei. **Reaktivieren** prüft die Regeln erneut und macht es wieder aktiv. Eine Kopie wird archiviert angelegt (Grund „Kopie von …“): Ordner anpassen und reaktivieren. Der Verlauf aller Änderungen bleibt erhalten.

## Geplante Aktionen

Das Modul installiert unter **Verwaltung › Zeitplaner › Aktionen** zwei geplante Aktionen, **inaktiv**, alle 15 Minuten, ohne Unternehmen:

- **Kontoauszüge aus der Banking-Software verarbeiten (camt)**: ruft die Auszugsdateien ab, prüft und ordnet sie zu, importiert sie, wenn das Austauschverzeichnis **Automatisch importieren** hat, und archiviert importierte Einträge nach den **Tagen bis zum Archivieren**.
- **Zahlungen für die Banking-Software verarbeiten (pain)**: stellt die Zahlungsdateien bereit und prüft sie, exportiert sie, wenn das Austauschverzeichnis **Automatisch exportieren** hat, prüft die Abholung, wenn **Banking-Software löscht übernommene Dateien** gesetzt ist, und archiviert abgeholte Einträge nach den **Tagen bis zum Archivieren**.

Erst aktivieren, wenn die Austauschverzeichnisse geprüft sind und `exchange` eingeschaltet ist. Unternehmen an einer geplanten Aktion wählen nur die Austauschverzeichnisse aus; leer lassen, um alle zu verarbeiten. Ein Update des Moduls behält die Einstellungen der geplanten Aktionen.

Der Menüpunkt **Rechnungswesen › Banking › Banking-Austausch ausführen** macht von Hand, was beide geplanten Aktionen tun – für die Austauschverzeichnisse der Unternehmen des Benutzers und nur für die Richtungen, die der Benutzer bedienen darf.

![Banking-Austausch ausführen](banking-austausch.png)

Der Dialog beschreibt beide Richtungen; **Ausführen** startet sie, das Ergebnis steht danach in den Banking-Läufen und den Benachrichtigungen.

Benachrichtigungen der geplanten Aktionen erhalten die Benutzer, die sie abonniert haben: Jeder Benutzer wählt sie in den Einstellungen im Feld **Benachrichtigungen** und erhält sie nur für Austauschverzeichnisse seiner Unternehmen, siehe [4 Benachrichtigungen]({{% relref "/tryton-banking-folder/benachrichtigungen" %}}).

## Sprache der Läufe

Läufe und die Meldungen der Einträge werden als Text gespeichert. Ein Lauf einer geplanten Aktion schreibt in der Sprache des Unternehmens des Austauschverzeichnisses, also im Feld **Sprache** der Partei des Unternehmens; ohne sie in der Standardsprache der Datenbank. Für deutsche Läufe an der Partei des Unternehmens *Deutsch* eintragen. Ein von Hand gestarteter Lauf verwendet die Sprache des Benutzers; Benachrichtigungen die Sprache des jeweiligen Empfängers.

## Rechte

Das Modul hat keine eigenen Gruppen; es verwendet die des Standards (siehe [2.3 Benutzer, Anmeldung und Berechtigungen]({{% relref "/tryton-real-estate/system/benutzer" %}})):

| Gruppe | Zugriff |
|--------|---------|
| **Buchhaltung Administration** | alles: Austauschverzeichnisse, **Verzeichnisse prüfen**, **Archivieren**, **Reaktivieren**, Auszugs- und Zahlungsdateien, Läufe, **Quittieren** aller Läufe |
| **Kontoauszug** | Auszugsdateien und ihre Funktionen, **Auszugsdateien abrufen (IN)**, Läufe, **Quittieren** der Auszugsläufe; liest die Austauschverzeichnisse |
| **Zahlung** | Zahlungsdateien und ihre Funktionen, **Zahlungsdateien bereitstellen (OUT)**, Läufe, **Quittieren** der Zahlungsläufe; liest die Austauschverzeichnisse |
| **Rechnungswesen** allein | nichts vom Modul |

Anwender Kontoauszug sehen die Zahlungsdateien nicht, Anwender Zahlung nicht die Auszugsdateien. Das Menü **Rechnungswesen** des Standards sehen nur die Gruppen **Rechnungswesen** und **Buchhaltung Administration**: Anwender Kontoauszug und Zahlung brauchen daher zusätzlich die Gruppe **Rechnungswesen**, sonst sehen sie **Rechnungswesen › Banking** nicht. Benutzer sehen nur die Einträge und Läufe ihrer Unternehmen. Niemand, auch nicht die Administration, löscht ein Austauschverzeichnis, einen Lauf oder eine Auszugs- oder Zahlungsdatei.

## Läufe und offene Fehler

Jede Funktion schreibt einen Lauf unter **Rechnungswesen › Banking › Banking-Läufe**: einen Lauf je Austauschverzeichnis und Richtung, mit Auslöser, Benutzer, Beginn, Ende, Ergebnis, Zählern und jedem Schritt. Die Status eines Laufs sind **Läuft**, **Erledigt**, **Mit Fehlern**, **Abgewiesen** (ein anderer Lauf desselben Austauschverzeichnisses und derselben Richtung arbeitete gerade) und **Abgebrochen**. Läufe werden nachträglich nie geändert und nie gelöscht.

![Banking-Läufe, Liste](banking-laeufe.png)

Die Liste hat die Reiter **Kontoauszüge (camt)**, **Zahlungen (pain)**, **Verzeichnisse** (Läufe von **Verzeichnisse prüfen**), **Offene Fehler** mit der Anzahl und **Alle**. Läufe *Mit Fehlern* sind rot hinterlegt. Die Spalte **Ergebnis** zählt die Einträge des Laufs, z. B. „4 erfasst, 2 erledigt, 0 nicht bereit, 1 mit Warnung, 1 mit Fehler“; der **Auslöser** zeigt, ob der Lauf von der geplanten Aktion (**Cron automatisch**), aus der **Liste** oder über einen anderen Weg gestartet wurde.

Der Reiter **Offene Fehler** listet die Läufe *Mit Fehlern* oder *Abgebrochen*, die niemand quittiert hat und auf die kein späterer abgeschlossener Lauf desselben Austauschverzeichnisses, derselben Richtung und Funktion folgt. Die Schritte ansehen, die Ursache beheben (siehe [5 Fehlerbehebung]({{% relref "/tryton-banking-folder/fehlerbehebung" %}})) und entweder den nächsten Lauf fehlerfrei durchlaufen lassen oder mit **Quittieren** und einer Bemerkung bestätigen. Quittieren speichert nur Datum, Benutzer und Bemerkung; es ändert weder den Lauf noch eine Auszugs- oder Zahlungsdatei.

## XSD-Prüfung

Optional prüft das Modul Auszugs- und Zahlungsdateien gegen XSD-Dateien (ISO 20022 oder die Schemas der Deutschen Kreditwirtschaft, z. B. `*_GBIC_5`), die die Serveradministration in den Ordner der Option `xsd_dir` legt. Der Ordner hat mit den Austauschverzeichnissen nichts zu tun und kann woanders liegen; die Banking-Software benutzt ihn nicht. Die Prüfung liest nur.

Eine Datei ohne Schema für ihren Namensraum ist **Nicht geprüft**; eine Datei, die keines der Schemas ihres Namensraums besteht, erhält die Markierung **Abweichung** und wird angehalten, bis ein Benutzer entscheidet, siehe [2 Kontoauszüge (IN)]({{% relref "/tryton-banking-folder/kontoauszuege" %}}) und [3 Zahlungen (OUT)]({{% relref "/tryton-banking-folder/zahlungen" %}}). In den Ordner gehören die Schemas der Versionen, die wirklich verwendet werden: Die Zahlungsjournale von Tryton 8.0 erzeugen pain.001.001.03, pain.001.001.05, pain.001.003.03, pain.008.001.02, pain.008.001.04 oder pain.008.003.02. **Verzeichnisse prüfen** zeigt die Anzahl der Schemas und die gefundenen Namensräume.

## Banking-Software

Die Banking-Software wird auf ihrer Seite eingerichtet; hier stehen nur allgemeine Hinweise:

- **Kontoauszüge:** Die Banking-Software soll die Auszüge nach dem Abholen unverschlüsselt in den Ordner exportieren, der für Tryton `IN_CAMT` ist. Speichert sie Vormerkposten als camt.052, am Austauschverzeichnis **Vormerkposten (camt.052)** einschalten.
- **Zahlungen:** Die Banking-Software soll `OUT_PAIN` durchsuchen. Sie macht aus jeder Datei einen neuen Auftrag, der dort autorisiert und gesendet wird; Tryton sendet nichts an die Bank.
- Löscht die Banking-Software die übernommenen Dateien, am Austauschverzeichnis **Banking-Software löscht übernommene Dateien** setzen; sonst bestätigen die Anwender Zahlung die Übernahme von Hand.
