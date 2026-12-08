---
title: "3 Zahlungen (OUT)"
description: "Zahlungsdateien (pain) in Tryton: bereitstellen, prüfen, exportieren, Abholung prüfen oder bestätigen und archivieren; Format, Dateiname, Duplikate, Dateien in OUT_PAIN und XSD-Abweichung."
weight: 30
---

Diese Seite richtet sich an die Anwender Zahlung (Gruppe **Zahlung**): Sie verfolgt eine Zahlung vom Zahlungslauf in Tryton bis zur Datei, die die Banking-Software an die Bank sendet.

## Der Weg einer Zahlungsdatei

1. Die Zahlungen werden im Standard unter **Rechnungswesen › Zahlungen › Zahlungsläufe** bearbeitet: **Zahlungen ausführen** erzeugt den Zahlungslauf und seine ausgehende SEPA-Nachricht im Status **Wartend**, im Format des Zahlungsjournals.
2. **Rechnungswesen › Banking › Zahlungsdateien bereitstellen (OUT)** – oder die geplante Aktion – übernimmt die wartenden Nachrichten und legt je Nachricht einen Eintrag in **Rechnungswesen › Banking › Zahlungsdateien (OUT)** an; die Einträge werden sofort geprüft.
3. **Exportieren** schreibt genau die Bytes der SEPA-Nachricht als Datei in den **Zwischenordner Zahlungen (Staging)**, setzt die SEPA-Nachricht auf **Erledigt** und benennt die Datei nach dem Commit in den Ordner `OUT_PAIN` um. Es erscheint die Benachrichtigung „exportiert: N – bitte in der Banking-Software autorisieren und senden“.
4. In der Banking-Software erscheint die Datei als neuer Auftrag, sobald sie `OUT_PAIN` durchsucht; dort autorisieren und senden.
5. Hat die Banking-Software die Datei übernommen, wird der Eintrag **Abgeholt** (**Abholung prüfen** oder **Übernahme bestätigen**) und später archiviert.
6. Die Zahlungen bleiben **In Ausführung**, bis der Kontoauszug kommt; der Standard setzt sie beim Prüfen des Auszugs auf **Erfolgreich** oder **Fehlgeschlagen**, oder sie werden von Hand gesetzt.

Übernommen werden nur SEPA-Nachrichten eines Zahlungslaufs, die ab **Export ab** des Austauschverzeichnisses erstellt wurden, von einem Unternehmen mit zuständigem Austauschverzeichnis. Bereitgestellt wird für ein Austauschverzeichnis oder für alle: Feld **Austauschverzeichnis** leer lassen und **Bereitstellen** drücken.

## Format der Zahlungsdatei

Das Modul erzeugt die Zahlungsdatei nicht und ändert sie nicht. Die Version von pain.001 (Überweisung) oder pain.008 (Lastschrift) wird am Zahlungsjournal gewählt, **Rechnungswesen › Einstellungen › Zahlungen › Zahlungsjournale**, Felder **Nachrichtenformat für Überweisungen** und **Nachrichtenformat für Lastschriften**. Tryton 8.0 bietet pain.001.001.03, pain.001.001.05, pain.001.003.03, pain.008.001.02, pain.008.001.04 und pain.008.003.02; pain.001.001.09 und pain.008.001.08 kommen mit Tryton 8.2.

{{% callout style="warning" %}}
Eine Version wählen, die Banking-Software und Bank annehmen. Das Modul prüft nur, dass eine Überweisung eine pain.001 und eine Lastschrift eine pain.008 ist, nicht die Version.
{{% /callout %}}

Der Dateiname besteht aus `CCT` (Überweisung) oder `CDD` (Lastschrift), der IBAN des Zahlungsjournals, Datum und Uhrzeit des Exports und einer Nummer, z. B. `CCT_DE21123456780000012345_20261207_093000_01.xml`.

## Die Liste

![Zahlungsdateien (OUT), Reiter Exportiert](zahlungsdateien-liste.png)

Im Bild sind eine Überweisung (pain.001) und eine Lastschrift (pain.008) exportiert; für den markierten Eintrag bietet die Liste **Übernahme bestätigen** an, weil das Austauschverzeichnis nicht **Banking-Software löscht übernommene Dateien** hat.

Die Liste **Zahlungsdateien (OUT)** hat diese Reiter:

| Reiter | Einträge |
|--------|----------|
| **Offen** | **Neu** |
| **Bereit zum Export** | **Bereit zum Export** |
| **Zu prüfen** | **Fehler**, **Duplikat**, **Verworfen**, nicht abgeholte Dateien und **Bereit zum Export** mit XSD-Abweichung; Zeilen mit Fehlern rot, die anderen gelb |
| **Exportiert** | **Exportiert** und **Abgeholt** |
| **Archiviert** | **Archiviert** |
| **Alle** | alle Einträge |

Der gespeicherte Filter **Nicht abgeholt** zeigt die exportierten Dateien, die die Banking-Software nicht innerhalb der Frist des Austauschverzeichnisses übernommen hat. Jeder Eintrag zeigt Zahlungslauf, Art, Familie, Zahlungsjournal, IBAN, Anzahl der Zahlungen, Summe, Status, Dateiname, Exportzeitpunkt und letzte **Meldung**; das Formular verknüpft SEPA-Nachricht und Zahlungslauf und zeigt die Läufe.

Die SEPA-Nachricht zeigt **Banking-Status**, **Banking-Dateiname** und **Exportiert am**; der Zahlungslauf zeigt **Banking-Status**, nach dem Export „Exportiert:“ mit Dateiname, Datum und Uhrzeit.

Ein Benutzer sieht nur die Einträge seiner Unternehmen.

## Status und Funktionen

![Status einer Zahlungsdatei](payment_states.svg)

Die Status sind **Neu**, **Bereit zum Export**, **Exportiert**, **Abgeholt**, **Archiviert** und daneben **Fehler**, **Duplikat** und **Verworfen**.

| Von | Funktion | Nach |
|-----|----------|------|
| – | **Zahlungsdateien bereitstellen (OUT)** | **Neu** (danach **Prüfen** im selben Lauf) |
| Neu | **Prüfen** | **Bereit zum Export**; **Duplikat**, **Fehler** |
| Bereit zum Export | **Exportieren**, mit Bestätigung; auch als Aktion der Liste | **Exportiert**; **Duplikat**, **Fehler** |
| Exportiert | (Umbenennen nach `OUT_PAIN` fehlgeschlagen: Datei im Zwischenordner fehlt oder ist geändert) | **Fehler**; es wird nichts erneut exportiert |
| Exportiert | **Abholung prüfen**, nur mit **Banking-Software löscht übernommene Dateien** | **Abgeholt**, wenn die Datei nicht mehr in `OUT_PAIN` liegt; nach der Frist des Austauschverzeichnisses wird der Eintrag als **Nicht abgeholt** markiert und bleibt **Exportiert** |
| Exportiert | **Übernahme bestätigen**, nur ohne **Banking-Software löscht übernommene Dateien**, mit Bestätigung | **Abgeholt** |
| Abgeholt | **Archivieren**, von Hand mit Bestätigung oder durch die geplante Aktion nach den Tagen bis zum Archivieren | **Archiviert** (nur der Status) |
| Fehler, Duplikat, Verworfen | **Archivieren**, nur von Hand, mit Bestätigung | **Archiviert** |
| Neu, Bereit zum Export, Fehler | **Verwerfen**, mit Begründung | **Verworfen**; die SEPA-Nachricht wird nicht geändert |
| Fehler, Verworfen | **Erneut verarbeiten**; bei *Verworfen* mit Begründung | **Neu**, sofort erneut geprüft |
| Bereit zum Export mit XSD-Abweichung | **Erneut verarbeiten**, ohne Begründung | **Neu**, erneut geprüft gegen den aktuellen XSD-Ordner |
| Bereit zum Export mit XSD-Abweichung | **Exportieren trotz XSD-Abweichung**, mit Bestätigung | **Exportiert**; die Datei ist weiterhin genau die SEPA-Nachricht |

Die Buttons stehen im Formular und, für mehrere markierte Einträge, im Aktionsmenü der Liste. Für Zahlungen gibt es keinen Archivordner: Die SEPA-Nachricht behält Dateiname, Zeitpunkt und Prüfsumme.

### Prüfen

**Prüfen** stellt fest, dass die SEPA-Nachricht noch wartet, wohlgeformtes XML mit dem Wurzelelement `Document` ist, ihre Familie zur Art des Zahlungslaufs passt (pain.001 für Überweisungen, pain.008 für Lastschriften), welches Austauschverzeichnis zuständig ist und dass der Zahlungslauf nur eine wartende Nachricht hat. Gespeichert werden die Prüfsumme der Nachricht und ihre Kennungen (Message-ID, Payment-Information-IDs, End-to-End-IDs). Hat ein Zahlungslauf mehrere wartende Nachrichten, werden alle seine Einträge zum **Fehler**: die falschen Nachrichten im Standard annullieren und erneut verarbeiten.

### Duplikate

Eine Zahlungsdatei ist ein **Duplikat** und wird nie exportiert, wenn

- die SEPA-Nachricht schon exportiert wurde;
- ein anderer Eintrag desselben Zahlungslaufs exportiert wurde;
- eine Zahlung der Nachricht in einer anderen Nachricht exportiert wurde;
- eine Datei mit derselben Prüfsumme exportiert wurde;
- die Message-ID, eine Payment-Information-ID oder eine End-to-End-ID schon exportiert wurde.

Lieber eine fehlende als eine doppelte Zahlung: Ein Duplikat wird nur von Hand archiviert.

### Exportieren

**Exportieren** prüft die Nachricht erneut: noch wartend, dieselbe Prüfsumme wie beim Prüfen, weiterhin dasselbe zuständige Austauschverzeichnis, kein Duplikat. Eine seit dem Prüfen geänderte Nachricht wird zum **Fehler** („Nachricht seit der Prüfung geändert“): den Eintrag erneut verarbeiten. Je Austauschverzeichnis läuft nur ein Export gleichzeitig; ein zweiter wird abgewiesen. Stoppt der Server nach dem Commit, aber vor dem Umbenennen, benennt der nächste Lauf die Datei aus dem Zwischenordner nach `OUT_PAIN` um; neu erzeugt wird sie nie. Liegt in `OUT_PAIN` schon eine Datei gleichen Namens, erhält der Eintrag die nächste freie Nummer; die andere Datei bleibt unberührt.

Die geplante Aktion **Zahlungen für die Banking-Software verarbeiten (pain)** exportiert nur, wenn das Austauschverzeichnis **Automatisch exportieren** hat; sonst warten die Einträge in **Bereit zum Export**, und eine Benachrichtigung „zu exportieren: N“ fordert zum Export von Hand auf.

### Von Hand erledigt

Setzt ein Benutzer eine wartende SEPA-Nachricht im Standard auf **Erledigt** (Button **Durchführen**), bevor sie an die Banking-Software exportiert wurde, warnt Tryton: „Die SEPA-Nachrichten … sind noch nicht an die Banking-Software exportiert. Nach „Erledigt“ werden sie nicht mehr exportiert.“ Nach der Bestätigung wird der offene Eintrag zum **Fehler** „von Hand erledigt, nicht exportiert“; das Modul exportiert diese Nachricht nicht mehr. **Durchführen** im Standard nur verwenden, wenn die Zahlungen auf anderem Weg zur Bank gelangen.

Eine SEPA-Nachricht, die im Standard auf **Entwurf** zurückgesetzt und geändert wurde, wird erst nach erneuter Prüfung exportiert.

### Abholung

Mit **Banking-Software löscht übernommene Dateien** am Austauschverzeichnis erkennt **Abholung prüfen** (von Hand oder durch die geplante Aktion) die Abholung daran, dass die Datei nicht mehr in `OUT_PAIN` liegt. Liegt sie nach der **Frist für die Abholung (Tage)** noch dort, wird der Eintrag als **Nicht abgeholt** markiert: Er bleibt **Exportiert** und steht im Reiter **Zu prüfen**; in der Banking-Software nachsehen, warum die Datei nicht übernommen wurde. Ohne diese Einstellung die Übernahme von Hand mit **Übernahme bestätigen** bestätigen, nachdem die Datei in der Banking-Software übernommen wurde.

### Dateien in OUT_PAIN

Nach dem Export fasst Tryton die Datei in `OUT_PAIN` nicht mehr an. **Abholung prüfen**, **Übernahme bestätigen** und **Archivieren** ändern nur den Status des Eintrags; die Datei wird weder verschoben noch gelöscht. *Archiviert* bedeutet „Eintrag abgeschlossen“, nicht „Datei in einen Archivordner verschoben“ – anders als bei Auszugsdateien, die in den Archivordner verschoben werden.

`OUT_PAIN` räumt die Banking-Software auf (Löschen der Dateien nach dem Einlesen, falls sie das anbietet) oder die Administration.

Die Status hängen von der Einstellung **Banking-Software löscht übernommene Dateien** des Austauschverzeichnisses ab:

| Einstellung | Status des Eintrags |
|-------------|---------------------|
| ein | **Exportiert**; die Banking-Software löscht die Datei, **Abholung prüfen** bemerkt es: **Abgeholt**; danach **Archiviert** |
| aus | **Exportiert**; **Übernahme bestätigen** von Hand: **Abgeholt**; danach **Archiviert**. Eine anderswo gelöschte Datei wird nicht bemerkt: Der Eintrag bleibt **Exportiert**, bis die Übernahme bestätigt ist |

Warum das Modul die Datei in Ruhe lässt:

- Eine Zahlung wird höchstens einmal gesendet: Tryton erzeugt, verschiebt oder löscht eine exportierte Datei nie, kann sie also weder zweimal senden noch wegnehmen, während die Banking-Software sie liest.
- `OUT_PAIN` gehört der Banking-Software, die den Ordner überwacht.
- Den Nachweis in Tryton bildet die SEPA-Nachricht mit Dateiname, Exportzeitpunkt und Prüfsumme (**Banking-Dateiname**, **Exportiert am**, **Banking-SHA-256**), keine Kopie der Datei.

### XSD-Abweichung

Hat die Administration XSD-Dateien bereitgestellt, prüft **Prüfen** die Nachricht auch gegen die Schemas ihres Namensraums; die Spalte **XSD** zeigt **Nicht geprüft**, **Gültig** oder **Abweichung**, das Formular Schema und Meldungen in der Gruppe **XSD-Prüfung**. Eine pain.001.001.03 wird nur geprüft, wenn der Ordner ein Schema dieser Version enthält.

Ein Eintrag mit Abweichung bleibt **Bereit zum Export** und steht im Reiter **Zu prüfen**; **Exportieren** ist ausgeblendet, und die geplante Aktion exportiert ihn nicht, auch nicht mit **Automatisch exportieren**. Zu entscheiden ist:

- Die Datei ist in Ordnung: **Exportieren trotz XSD-Abweichung**.
- Die XSD-Dateien wurden ersetzt: **Erneut verarbeiten**.
- Die Zahlungen sind falsch: **Verwerfen**, im Standard korrigieren und einen neuen Zahlungslauf ausführen.

## Banking-Software

Die Banking-Software liest die Datei aus `OUT_PAIN`, wenn sie diesen Ordner durchsucht; jede Datei wird ein neuer Auftrag, der in der Banking-Software autorisiert und gesendet wird. Tryton sendet nichts an die Bank. Die Einrichtung von Hausbank und Zahlungsjournalen im Standard beschreibt [4.2 Zahlungen]({{% relref "/tryton-real-estate/rechnungswesen/zahlungen" %}}) im Handbuch Tryton Real Estate.
