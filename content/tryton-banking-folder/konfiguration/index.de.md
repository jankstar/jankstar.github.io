---
title: "6 Konfiguration"
description: "Technische Referenz zu account_banking_folder: Serveroptionen roots, exchange und xsd_dir, Formate, Ordner, Läufe, Verarbeitung der Auszugs- und Zahlungsdateien, geplante Aktionen und Rechte."
weight: 60
---

Das Modul liest seine Einstellungen aus dem Abschnitt `[account_banking_folder]` der Konfigurationsdatei `trytond.conf` (siehe [2.1 Systemvoraussetzungen und Installation]({{% relref "/tryton-real-estate/system/voraussetzungen" %}})). Jeder Wert kann auch über eine Umgebungsvariable `TRYTOND_ACCOUNT_BANKING_FOLDER__<NAME>` (Großbuchstaben) gesetzt werden, z. B. `TRYTOND_ACCOUNT_BANKING_FOLDER__EXCHANGE`. Die Werte werden beim Start des Servers gelesen; nach einer Änderung den Server neu starten.

Diese Seite ist die technische Referenz. Die Arbeitsweise für die Rollen beschreiben [1 Administration]({{% relref "/tryton-banking-folder/administration" %}}), [2 Kontoauszüge (IN)]({{% relref "/tryton-banking-folder/kontoauszuege" %}}) und [3 Zahlungen (OUT)]({{% relref "/tryton-banking-folder/zahlungen" %}}).

```ini
[account_banking_folder]
# Wurzel der Austauschverzeichnisse, aus Sicht des Tryton-Servers
roots = /mnt/FiBu_Banking
# Dateiaustausch ein (Standard: aus)
exchange = True
# optional: Ordner mit XSD-Dateien für die Schemaprüfung (Standard: leer)
xsd_dir = /opt/tryton/xsd
```

Die Austauschverzeichnisse in der Datenbank (**Rechnungswesen › Einstellungen › Banking › Austauschverzeichnisse**) enthalten nur Ordner relativ zu dieser Wurzel, z. B. `Gesellschaft1/IN_CAMT`. Vor jedem Dateizugriff prüft der Server, dass die Wurzel konfiguriert, der Austausch eingeschaltet ist und der aufgelöste Ordner (einschließlich symbolischer Links) unterhalb der aufgelösten Wurzel liegt; sonst wird nichts gelesen oder geschrieben.

## roots

Die Wurzel der Austauschverzeichnisse als absoluter Pfad des Tryton-Servers: ein POSIX-Pfad (`/mnt/FiBu_Banking` für eine eingehängte Freigabe), ein Laufwerkspfad (`D:\FiBu_Banking`) oder ein UNC-Pfad (`\\Server\FiBu_Banking`). Unterstützt wird genau eine Wurzel. Ohne Wurzel oder mit mehreren Einträgen (durch Zeilenumbruch oder Komma getrennt) wird jeder Dateizugriff mit einer Meldung abgelehnt.

Standardwert: leer

## exchange

Schaltet den Dateiaustausch mit der Banking-Software ein (`True`) oder aus (`False`). Ist er aus oder fehlt die Wurzel, ist sie nicht absolut oder mehrfach angegeben, ist das Modul im **Anzeigemodus**: Keine Funktion läuft, keine Datei wird gelesen oder geschrieben, kein Lauf protokolliert. Die Buttons **Verzeichnisse prüfen** und die der Auszugsdateien sind ausgeblendet, das Austauschverzeichnis zeigt den Grund im Feld **Anzeigemodus**, und ein Aufruf über RPC oder Code wird mit einer Meldung abgelehnt; eine geplante Aktion endet sofort mit einer Zeile im Server-Log. Austauschverzeichnisse, Auszugs- und Zahlungslisten und Läufe bleiben sichtbar, die Austauschverzeichnisse änderbar.

Standardwert: `False`

{{% callout style="warning" %}}
`exchange` auf Test- und Entwicklungssystemen ausgeschaltet lassen, besonders auf einer Kopie der Produktivdatenbank. Sonst könnten zwei Datenbanken über dieselbe Freigabe dieselben Auszüge lesen und dieselben Zahlungen einreichen.
{{% /callout %}}

## Formate

Das Modul transportiert nur Dateien: Es erzeugt oder ändert nie camt- oder pain-Dateien, verschiebt oder schreibt sie Byte für Byte und wählt nur die Dateinamen. Zahlungsdateien erzeugt `account_payment_sepa` im Format, das am Zahlungsjournal gewählt ist (**Nachrichtenformat für Überweisungen** / **Nachrichtenformat für Lastschriften**); Kontoauszüge liest nur der Standard-Assistent **Kontoauszug importieren**. Das Modul ist formatneutral: Es prüft nur die Nachrichtenfamilie (pain.001 Überweisung, pain.008 Lastschrift; camt.052, camt.053, camt.054) in jeder Version, gegen ein Schema nur mit der Option `xsd_dir`. Welche Versionen Banking-Software und Bank annehmen, liegt beim Anwender; pain.001.001.09 und pain.008.001.08 bietet Tryton ab 8.2.

ZIP-Dateien werden nicht verarbeitet (wie im Standard, wegen ZIP-Bomben): Eine Auszugsdatei, die mit den Bytes `PK` beginnt, wird ohne Öffnen zum **Fehler** „ZIP wird nicht unterstützt …“; **Archivieren** von Hand verschiebt sie in den Fehlerordner.

## xsd_dir

Optionaler Ordner mit XSD-Dateien für eine Schemaprüfung der camt- und pain-Dateien, als absoluter Pfad des Tryton-Servers. Er wird nur gelesen und hat mit `roots` und den Austauschverzeichnissen nichts zu tun (er kann woanders liegen; die Banking-Software benutzt ihn nicht). Leer (Standard) heißt keine XSD-Prüfung.

Das Modul liest bei der ersten Prüfung eines Laufs alle `*.xsd` des Ordners (nicht rekursiv), übernimmt den `targetNamespace` jeder Datei (der Dateiname wird nur angezeigt) und lädt sie mit einem sicheren Parser: kein Netzwerk, keine Entitäten, keine DTD; `xs:include` und `xs:import` nur aus demselben Ordner. Eine nicht ladbare XSD wird je Lauf einmal als Warnung gemeldet und ignoriert. Ein fehlender oder nicht lesbarer Ordner ergibt eine Warnung im Lauf und im Server-Log und keine Prüfung.

Je Namensraum kann es mehrere Schemas geben, z. B. das ISO-Schema und die DK-Schemas `*_GBIC_4` und `*_GBIC_5`: Eine Datei ist gültig, wenn sie mindestens eines besteht. Welche Schemas zählen, bestimmt der Inhalt des Ordners.

**Prüfen** (Auszugsdateien) sowie **Prüfen** / **Zahlungsdateien bereitstellen (OUT)** (Zahlungsdateien) setzen dann die Markierung **XSD** am Eintrag:

- **Nicht geprüft**: kein Schema zum Namensraum der Datei (Hinweis im Lauf, keine Benachrichtigung) oder keine Option;
- **Gültig**: mit dem Namen des Schemas (Feld **XSD-Schema**);
- **Abweichung**: gegen keines der Schemas gültig; die ersten 5 Meldungen je Schema mit Zeilennummer in **XSD-Meldungen** (höchstens 2000 Zeichen) und bis zu 20 im Lauf; eine Warnung im Lauf und die Benachrichtigung „XSD-Abweichung: N“.

Eine Abweichung ist kein Status: Eine Auszugsdatei bleibt **Geprüft**, eine Zahlungsdatei **Bereit zum Export**, beide stehen im Reiter **Zu prüfen** (gelb). Automatisch geht nichts weiter (geplante Aktion, **Auszugsdateien abrufen (IN)**, **Banking-Austausch ausführen**, auch nicht mit **Automatisch importieren** oder **Automatisch exportieren**). Der Anwender entscheidet: **Weiter trotz XSD-Abweichung** (Auszugsdateien: zuordnen und importieren) oder **Exportieren trotz XSD-Abweichung** (Zahlungsdateien), jeweils mit Bestätigung, oder **Verwerfen**. Nach dem Ersetzen der XSD-Dateien prüft **Erneut verarbeiten** (auch aus **Geprüft** oder **Bereit zum Export** mit Abweichung, ohne Begründung) gegen den aktuellen Ordnerinhalt. Die Datei wird nie geändert.

**Verzeichnisse prüfen** meldet auch den XSD-Ordner: lesbar, Anzahl der Schemas, Namensräume und die nicht geladenen XSD-Dateien; es schreibt nichts.

## Ordner

Tryton legt nie einen Ordner an und löscht keinen. Die Administration legt alle Ordner eines Austauschverzeichnisses vorher an und trägt sie ein:

- die Ordner der Banking-Software: Kontoauszüge (`IN_CAMT`) und Zahlungen (`OUT_PAIN`);
- die Ordner nur für Tryton: Archivordner und Fehlerordner Kontoauszüge sowie Zwischenordner Zahlungen (auf derselben Freigabe wie `OUT_PAIN`).

Kein Ordner darf gleich einem anderen sein oder in einem anderen liegen, innerhalb eines Austauschverzeichnisses und über alle aktiven. Der Benutzer des Tryton-Servers braucht Lese- und Schreibrechte auf `IN_CAMT` und Schreibrechte auf die anderen Ordner. **Verzeichnisse prüfen** prüft das, ohne eine Datei zu schreiben.

## Läufe

Jeder Aufruf einer Funktion des Moduls mit Dateizugriff wird als Lauf unter **Rechnungswesen › Banking › Banking-Läufe** protokolliert: ein Lauf je Austauschverzeichnis und Richtung, mit Auslöser, Benutzer, Beginn und Ende, Ergebnis, Zählern und jedem Schritt als Textzeile. Dieselben Zeilen gehen ins Server-Log (Logger `trytond.modules.account_banking_folder`). Ein Lauf wird in eigenen Transaktionen festgeschrieben und bleibt erhalten, wenn die Arbeit zurückgenommen wird; er wird nie nachträglich geändert oder gelöscht, auch nicht von der Administration. Ein Lauf, der nach einem Serverabbruch auf **Läuft** stehen blieb, wird vom nächsten Lauf desselben Austauschverzeichnisses und derselben Richtung auf **Abgebrochen** gesetzt und als **Wiederanlauf** vermerkt. Import der Auszüge und Einreichen der Zahlungen tun das, nachdem sie die Sperre des Austauschverzeichnisses erhalten haben. **Verzeichnisse prüfen** nimmt keine Sperre; es beendet nur Prüfungen desselben Austauschverzeichnisses, die länger als 10 Minuten laufen, damit sich zwei gleichzeitige Prüfungen nicht gegenseitig abbrechen.

**Verzeichnisse prüfen** schreibt einen Lauf je markiertem Austauschverzeichnis mit einem Schritt je Ordner und zeigt das Ergebnis aller Austauschverzeichnisse in einem Dialog. Die Läufe eines Austauschverzeichnisses erreicht man auch über **Verknüpfen › Läufe** am Austauschverzeichnis.

Ein Lauf **Mit Fehlern** oder **Abgebrochen** steht im Reiter **Offene Fehler**, solange kein späterer abgeschlossener Lauf (**Erledigt**, **Mit Fehlern** oder **Abgebrochen**) desselben Austauschverzeichnisses (bzw. der Läufe ohne Austauschverzeichnis), derselben Richtung und Funktion existiert und niemand ihn quittiert hat. Ein späterer Lauf **Abgewiesen** oder **Läuft** entfernt ihn nicht. **Quittieren** (Button am Lauf, auch für mehrere markierte Läufe) fragt nach einer Bemerkung und speichert Datum, Benutzer und Bemerkung einmal; es ist nicht rückgängig zu machen und ändert weder Schritte noch Status noch Ergebnis. Die Buchhaltungsadministration quittiert alle Läufe, die Anwender Kontoauszug die Läufe der Auszüge (camt), die Anwender Zahlung die der Zahlungen (pain).

## Auszugsdateien

Jede Datei in `IN_CAMT` erhält einen Eintrag in **Rechnungswesen › Banking › Auszugsdateien (IN)** und durchläuft die Status **Neu**, **Geprüft**, **Bereit zum Import**, **Importiert** und **Archiviert**; daneben **Ignoriert** (Format nicht aktiviert), **Duplikat**, **Fehler** und **Verworfen** (Reiter **Zu prüfen**). Jeder Schritt ist eine Funktion der Liste, für einen oder mehrere markierte Einträge:

- **Auszugsdateien abrufen (IN)** (Menüpunkt **Rechnungswesen › Banking › Auszugsdateien abrufen (IN)**, auch Aktion der Liste; für ein oder alle Austauschverzeichnisse): sammelt die Dateien, die zum Dateimuster passen (nicht rekursiv, ohne versteckte Dateien), prüft und ordnet sie zu; importiert nicht.
- **Prüfen**: Die Datei ist bereit, wenn sie nicht leer, älter als das Mindestalter, zwischen zwei Messungen im Abstand von 2 Sekunden unverändert, exklusiv zu öffnen und wohlgeformtes XML ist; sonst bleibt sie **Neu** (eine nicht wohlgeformte Datei wird nach einer Stunde zum Fehler). Das Format ergibt sich aus dem Namensraum; ein am Austauschverzeichnis nicht aktiviertes Format ergibt **Ignoriert**. Gleicher SHA-256 wie eine importierte Datei des Austauschverzeichnisses (auch wenn später archiviert) oder wie eine frühere Datei in Arbeit ergibt **Duplikat**; Dateien mit **Fehler**, **Verworfen**, **Ignoriert** oder **Duplikat** zählen nicht.
- **Zuordnen**: Jeder Auszug wird über seine IBAN dem Kontoauszugsjournal eines Unternehmens des Austauschverzeichnisses zugeordnet; alle Auszüge einer Datei müssen zu einem Unternehmen gehören und zu den Bankkonten des Austauschverzeichnisses, falls es welche hat. Ein schon importierter Auszug (nicht annulliert) mit derselben IBAN und den gewählten Merkmalen (Auszugs-ID, elektronische Auszugsnummer, Bis-Datum) ergibt **Duplikat**; die Message-ID wird nicht verglichen.
- **Importieren**: liest die Datei einmal, vergleicht ihren SHA-256 mit dem geprüften, ordnet zu, prüft erneut auf Duplikate und importiert genau diese Bytes mit dem Standard-Assistenten **Kontoauszug importieren** für das Unternehmen; die Auszüge bleiben Entwurf. Nach dem Commit wird die Datei unter einem temporären Namen in den Archivordner kopiert, geprüft und umbenannt; das Original wird nur entfernt, wenn es unverändert ist.
- **Archivieren** (mit Bestätigung): Ein importierter Eintrag ändert nur seinen Status; eine Datei **Ignoriert** kommt in den Archivordner, **Duplikat**, **Fehler** und **Verworfen** in den Fehlerordner. Eine Datei wird nie überschrieben; ein vorhandener Name erhält einen Zähler (`name_1.xml`).
- **Verwerfen** (mit Begründung), **Erneut verarbeiten** (aus **Fehler**, **Ignoriert** und **Verworfen**; ab dem Schritt mit dem Fehler), **Weiter** (jeder Eintrag in einem Zug bis **Importiert** oder bis zum ersten Fehler).

Jede Funktion schreibt einen Lauf je Austauschverzeichnis unter einer Sperre des Austauschverzeichnisses: Ein zweiter Aufruf für dasselbe Austauschverzeichnis wird abgewiesen. Jeder Eintrag und Schritt läuft in einer eigenen Transaktion; der nächste Lauf erledigt zuerst eine durch Abbruch unvollendete Dateiverschiebung. Die Auszugsdateien sehen nur die Buchhaltungsadministration und die Anwender Kontoauszug.

## Geplante Aktion für die Auszugsdateien

Das Modul installiert die geplante Aktion **Kontoauszüge aus der Banking-Software verarbeiten (camt)** (**Verwaltung › Zeitplaner › Aktionen**, Methode `banking.statement.file|cron_process_camt`) **inaktiv**, ohne Unternehmen, mit einem Intervall von 15 Minuten; ein Update des Moduls behält ihre Einstellungen. Erst aktivieren, wenn die Austauschverzeichnisse eingerichtet und geprüft sind (**Verzeichnisse prüfen**) und `exchange` eingeschaltet ist.

Bei jedem Durchlauf verarbeitet sie jedes aktive Austauschverzeichnis mit **Kontoauszüge importieren**, einen Lauf je Austauschverzeichnis (Funktion **Auszugsdateien verarbeiten**) unter dessen Sperre:

- zuerst der Wiederanlauf: Läufe auf **Läuft** werden **Abgebrochen**, unvollendete Dateiverschiebungen werden abgeschlossen;
- **Auszugsdateien abrufen (IN)**: sammeln, prüfen und zuordnen;
- **Importieren** der Einträge **Bereit zum Import**, nur mit **Automatisch importieren** am Austauschverzeichnis;
- **Archivieren** der importierten Einträge nach **Tage bis zum Archivieren** (nur der Status; `0` archiviert im selben Lauf). Problemdateien werden nie automatisch archiviert.

Ein Fehler in einem Austauschverzeichnis oder Eintrag hält die anderen nicht auf. Ein Fehler einer aufgerufenen Standardfunktion (**Kontoauszug importieren**, **Kontoauszugsregeln anwenden**, **SEPA-Nachricht erledigen**) ergibt am Eintrag „Fehler im Tryton-Standard (…): …“, jeder andere Fehler „unerwarteter Fehler: …“ (siehe [5 Fehlerbehebung]({{% relref "/tryton-banking-folder/fehlerbehebung" %}})). Gibt es kein solches Austauschverzeichnis, schreibt die Aktion einen Lauf ohne Austauschverzeichnis. Auslöser ist **Cron automatisch** bzw. bei **Einmal ausführen** **Cron manuell**.

Die Aktion läuft je Durchlauf einmal, auch wenn Unternehmen gesetzt sind: Ein Austauschverzeichnis kann zu mehreren Unternehmen gehören, ein Aufruf je Unternehmen würde es mehrfach verarbeiten. Unternehmen an der Aktion wählen nur die Austauschverzeichnisse aus (die mit mindestens einem der Unternehmen); leer lassen für alle.

Hält ein anderer Lauf die Sperre, wird der Lauf **Abgewiesen**, ohne Benachrichtigung. Im Anzeigemodus endet die Aktion sofort ohne Lauf, Fehler und Benachrichtigung; das Log des ausführenden Prozesses (`trytond-cron`, bei **Einmal ausführen** `trytond`) zeigt eine Zeile `display mode, nothing processed` auf Stufe `INFO`. Ohne Logging-Konfiguration protokolliert Tryton nur Fehler: den Prozess mit `-vv` (oder `TRYTOND_LOGGING_LEVEL=20`) starten, um sie zu sehen.

**Benachrichtigungen:** Ein Benutzer abonniert sie in den Einstellungen (**Benachrichtigungen**, **Kontoauszüge aus der Banking-Software verarbeiten (camt)**). Bei neuen Dateien, automatisch importierten Dateien, Einträgen **Bereit zum Import** ohne automatischen Import, Duplikaten oder Fehlern erhalten die Abonnenten, die zu einem Unternehmen des Austauschverzeichnisses gehören, eine Benachrichtigung je Austauschverzeichnis mit Link auf die betroffenen Einträge; sonst keine. **Einmal ausführen** benachrichtigt stattdessen den startenden Benutzer. Einzelheiten siehe [4 Benachrichtigungen]({{% relref "/tryton-banking-folder/benachrichtigungen" %}}).

**Sprache der Läufe:** Schritte, Zusammenfassung und Meldungen werden als Text gespeichert. Der Zeitplaner läuft ohne Benutzersprache; ein Lauf der Aktion schreibt daher in der Sprache des Unternehmens des Austauschverzeichnisses (Feld **Sprache** der Partei des Unternehmens; das erste Unternehmen mit Sprache), sonst in der Standardsprache der Datenbank (`en`, sofern beim Anlegen der Datenbank nicht `[database] language` gesetzt war). Ein von Hand gestarteter Lauf (auch **Einmal ausführen**, **Banking-Austausch ausführen**) verwendet die Sprache des Benutzers; Benachrichtigungen die des Empfängers.

## Geplante Aktion für die Zahlungsdateien

Das Modul installiert die geplante Aktion **Zahlungen für die Banking-Software verarbeiten (pain)** (Methode `banking.payment.file|cron_process_pain`) **inaktiv**, ohne Unternehmen, mit einem Intervall von 15 Minuten – wie die Aktion für die Auszugsdateien (einmal je Durchlauf, Unternehmen wählen nur Austauschverzeichnisse, Anzeigemodus, abgewiesene Läufe ohne Benachrichtigung).

Bei jedem Durchlauf verarbeitet sie jedes aktive Austauschverzeichnis mit **Zahlungen exportieren**, einen Lauf je Austauschverzeichnis (Funktion **Zahlungsdateien verarbeiten**) unter dessen Sperre:

- zuerst der Wiederanlauf: Läufe auf **Läuft** werden **Abgebrochen**, eigene Dateien im Zwischenordner ohne festgeschriebenen Export werden entfernt, exportierte Dateien, die noch im Zwischenordner liegen, werden nach `OUT_PAIN` umbenannt (nie neu erzeugt);
- **Zahlungsdateien bereitstellen (OUT)**: wartende SEPA-Nachrichten sammeln und prüfen;
- **Exportieren** der Einträge **Bereit zum Export**, nur mit **Automatisch exportieren** am Austauschverzeichnis;
- **Abholung prüfen**, nur mit **Banking-Software löscht übernommene Dateien**: Ein Eintrag, dessen Datei nicht mehr in `OUT_PAIN` liegt, wird **Abgeholt**; liegt sie nach der **Frist für die Abholung (Tage)** noch dort, gibt es eine Warnung (**Nicht abgeholt**); die Datei wird nur angesehen, nie angefasst;
- **Archivieren** der Einträge **Abgeholt** nach **Tage bis zum Archivieren** (nur der Status). Problemeinträge werden nur von Hand archiviert.

Benachrichtigungen (Abonnement **Zahlungen für die Banking-Software verarbeiten (pain)**), je Ereignis einmal wie bei den Auszugsdateien: bei neuen Einträgen, bei nach `OUT_PAIN` exportierten Dateien (immer, weil der Anwender sie mit der Banking-Software übermittelt), bei Einträgen **Bereit zum Export** ohne automatischen Export, bei Duplikaten, Fehlern oder nicht abgeholten Dateien; sonst keine.

## Banking-Austausch ausführen

Der Menüpunkt **Rechnungswesen › Banking › Banking-Austausch ausführen** macht von Hand genau das, was beide geplanten Aktionen tun, für die Austauschverzeichnisse der Unternehmen des Benutzers: Auszugsdateien wie **Kontoauszüge aus der Banking-Software verarbeiten (camt)** (Import nur mit **Automatisch importieren**) und Zahlungsdateien wie **Zahlungen für die Banking-Software verarbeiten (pain)** (Export nur mit **Automatisch exportieren**), ein Lauf je Austauschverzeichnis und Richtung mit eigener Sperre. Eine Richtung läuft nur für Benutzer, die sie bedienen dürfen: Auszugsdateien für Buchhaltungsadministration und Kontoauszug, Zahlungsdateien für Buchhaltungsadministration und Zahlung. Der Benutzer wird wie bei den geplanten Aktionen benachrichtigt und zusätzlich bei abgewiesenen Läufen.

## Rechte

Das Modul hat keine eigenen Gruppen; es verwendet die des Standards:

- **Buchhaltung Administration**: alles; die einzige Gruppe, die Austauschverzeichnisse pflegt (**Rechnungswesen › Einstellungen › Banking**), prüft, archiviert und reaktiviert;
- **Kontoauszug**: liest Austauschverzeichnisse und Läufe, bedient die Auszugsdateien (**Auszugsdateien (IN)**, **Auszugsdateien abrufen (IN)**) und quittiert die Läufe der Auszüge;
- **Zahlung**: liest Austauschverzeichnisse und Läufe, bedient die Zahlungsdateien (**Zahlungsdateien (OUT)**, **Zahlungsdateien bereitstellen (OUT)**) und quittiert die Läufe der Zahlungen.

Anwender Kontoauszug sehen die Zahlungsdateien nicht, Anwender Zahlung nicht die Auszugsdateien (weder Liste noch Menüpunkt noch Reiter am Lauf). **Rechnungswesen** allein gewährt nichts vom Modul. Niemand, auch nicht die Administration, löscht ein Austauschverzeichnis, einen Lauf oder eine Auszugs- oder Zahlungsdatei. Das Menü **Rechnungswesen** des Standards sehen nur die Gruppen **Rechnungswesen** und **Buchhaltung Administration**: Anwender Kontoauszug und Zahlung brauchen zusätzlich **Rechnungswesen** oder einen anderen Weg ins Menü.
