---
title: "5 Fehlerbehebung"
description: "Typische Meldungen von account_banking_folder und ihre Lösung: Anzeigemodus, Ordner, Austauschverzeichnisse, Läufe, Auszugs- und Zahlungsdateien, Fehler im Tryton-Standard und XSD-Ordner."
weight: 50
---

Das Modul schreibt den Grund eines Problems in das Feld **Meldung** der Auszugs- oder Zahlungsdatei und in die Schritte des Laufs (**Rechnungswesen › Banking › Banking-Läufe**). Unten stehen die deutschen Meldungen; „…“ steht für eingesetzte Werte. Eine Meldung, die mit „Fehler im Tryton-Standard“ beginnt, stammt aus einer Funktion des Tryton-Standards, die das Modul aufgerufen hat, siehe [Fehler im Tryton-Standard](#fehler-im-tryton-standard). Eine Meldung, die mit „unerwarteter Fehler:“ beginnt, ist ein Fehler des Moduls selbst; sie mit dem Server-Log melden.

## Austausch ausgeschaltet oder Wurzel ungültig

**„Der Dateiaustausch mit der Banking-Software ist auf diesem Server ausgeschaltet (Option „exchange“ im Abschnitt [account_banking_folder]); es wird keine Datei gelesen oder geschrieben.“**
: Der Server ist im Anzeigemodus, wie auf Testsystemen gewollt. Auf dem Produktivsystem setzt die Serveradministration `exchange = True` und startet den Server neu.

**„Die Wurzel der Austauschverzeichnisse ist nicht konfiguriert …“, „Die Serverkonfiguration nennt … Wurzeln der Austauschverzeichnisse; unterstützt wird nur eine Wurzel.“, „Die Wurzel „…“ der Austauschverzeichnisse ist kein absoluter Pfad.“**
: Die Option `roots` fehlt, ist mehrfach angegeben oder relativ. Die Serveradministration korrigiert sie (siehe [6 Konfiguration]({{% relref "/tryton-banking-folder/konfiguration" %}})).

Die geplanten Aktionen tun im Anzeigemodus nichts und schreiben keinen Lauf; nur das Server-Log zeigt eine Zeile.

## Ordner

**Verzeichnisse prüfen** zeigt eine Zeile je Ordner:

**„nicht vorhanden (Tryton legt keine Ordner an)“**
: Ordner auf der Freigabe anlegen oder den Pfad im Austauschverzeichnis korrigieren.

**„kein Recht zum Schreiben“, „kein Recht zum Lesen und Schreiben“, „ist kein Ordner“**
: Dem Benutzer des Tryton-Servers die Rechte auf den Ordner geben oder den Pfad korrigieren.

**„nicht auf derselben Freigabe wie …“**
: Der Zwischenordner Zahlungen muss auf derselben Freigabe liegen wie `OUT_PAIN`; dorthin verlegen.

**„liegt außerhalb der Wurzel der Austauschverzeichnisse“**
: Der Ordner oder ein symbolischer Link in seinem Pfad führt aus der Wurzel heraus. Einen Ordner unterhalb der Wurzel verwenden.

### Beim Speichern eines Austauschverzeichnisses

**„… ist gleich dem Ordner „…“ (…) oder mit ihm verschachtelt.“**
: Jeder Ordner jedes aktiven Austauschverzeichnisses muss eigenständig sein.

**„Das Unternehmen „…“ hat bereits das aktive Austauschverzeichnis „…“ ohne Bankkonten; „…“ braucht Bankkonten.“**
: In einem der beiden Austauschverzeichnisse Bankkonten eintragen oder eines archivieren.

**„Das Bankkonto „…“ des Austauschverzeichnisses „…“ steht bereits im aktiven Austauschverzeichnis „…“.“**
: Ein Bankkonto gehört zu genau einem aktiven Austauschverzeichnis.

**„Sie können das Austauschverzeichnis „…“ nicht ändern, weil Sie nicht allen seinen Unternehmen angehören.“**
: Einen Benutzer mit allen Unternehmen des Austauschverzeichnisses bitten.

## Läufe

**Abgewiesen – „Ein anderer Lauf verarbeitet gerade die Auszugsdateien des Austauschverzeichnisses „…“.“ (bzw. die Zahlungsdateien)**
: Ein Lauf desselben Austauschverzeichnisses und derselben Richtung arbeitete gerade, z. B. die geplante Aktion. Es wurde nichts verarbeitet; später neu starten.

**Abgebrochen – „Lauf durch einen unerwarteten Fehler abgebrochen: …“**
: Der Lauf hat angehalten; schon fertige Einträge behalten ihren Status. Der nächste Lauf erledigt, was übrig blieb (**Wiederanlauf**). Den Fehler lesen, die Ursache beheben, dann die Funktion neu starten.

**Reiter Offene Fehler**
: Ein Lauf mit Fehlern bleibt dort, bis ein späterer Lauf desselben Austauschverzeichnisses, derselben Richtung und Funktion abgeschlossen ist oder bis er quittiert wird (**Quittieren** mit Bemerkung).

## Auszugsdateien

**„nicht bereit: Datei ist jünger als das Mindestalter“, „nicht bereit: Datei ändert sich noch“, „nicht bereit: Datei ist von einem anderen Programm geöffnet“, „nicht bereit: Datei ist leer“**
: Die Banking-Software schreibt die Datei noch. Nichts zu tun; der nächste Lauf prüft erneut.

**„nicht bereit: nicht wohlgeformt und jünger als eine Stunde“; später „Das Dokument „…“ ist kein wohlgeformtes XML: …“**
: Die Datei ist defekt oder unvollständig. Von der Banking-Software erneut exportieren lassen; die defekte Datei **archivieren** (sie kommt in den Fehlerordner).

**„Das Dokument „…“ ist kein camt.052, camt.053 oder camt.054 (Namensraum „…“).“**
: Die Datei ist kein Kontoauszug. Dateimuster des Austauschverzeichnisses und Export der Banking-Software prüfen.

**„Format camt.052 am Austauschverzeichnis nicht aktiviert“ (Status Ignoriert)**
: Das Format ist am Austauschverzeichnis ausgeschaltet. Einschalten und **Erneut verarbeiten**, oder die Datei **archivieren**.

**„ZIP wird nicht unterstützt, bitte entpacken und die XML-Dateien einzeln ablegen“**
: Die ZIP-Datei **archivieren**, entpacken und die XML-Dateien in `IN_CAMT` legen.

**„Kein Unternehmen des Austauschverzeichnisses hat ein Kontoauszugsjournal für das Konto ….“**
: Das Kontoauszugsjournal mit diesem Bankkonto anlegen (**Rechnungswesen › Einstellungen › Auszüge › Kontoauszugsjournale**) oder das Unternehmen dem Austauschverzeichnis hinzufügen; dann **Erneut verarbeiten**.

**„Mehrere Unternehmen haben ein Kontoauszugsjournal für das Konto …: …“, „Die Kontoauszüge der Datei gehören zu mehreren Unternehmen: …“**
: Eine Datei muss zu einem Unternehmen gehören; Kontoauszugsjournale oder Austauschverzeichnisse korrigieren.

**„Das Konto … ist kein Bankkonto des Austauschverzeichnisses „…“.“**
: Das Austauschverzeichnis ist auf Bankkonten beschränkt; das Konto ergänzen oder das richtige Austauschverzeichnis verwenden.

**„Das Merkmal „…“ der Duplikatprüfung fehlt im Kontoauszug „…“ des Kontos ….“**
: Die Datei hat keine Auszugs-ID, elektronische Auszugsnummer oder kein Bis-Datum, obwohl das Merkmal am Austauschverzeichnis gewählt ist. Andere Merkmale wählen und **Erneut verarbeiten**.

**„gleiche Datei (SHA-256) wie Auszugsdatei „…“ …“, „Kontoauszug bereits importiert: …“ (Status Duplikat)**
: Die Datei oder ihr Auszug ist schon in Tryton. Prüfen, dass kein Auszug fehlt, dann **archivieren**.

**„Die Datei wurde nach dem Prüfen geändert: …“, „Datei nicht mehr vorhanden: …“**
: Die Datei in `IN_CAMT` wurde nach dem Prüfen geändert oder entfernt. **Erneut verarbeiten**; ist sie weg, den Eintrag **archivieren**.

**„XSD-Abweichung: nicht weiterverarbeitet; von Hand mit „Weiter trotz XSD-Abweichung“ fortsetzen“**
: Siehe *XSD-Abweichung* in [2 Kontoauszüge (IN)]({{% relref "/tryton-banking-folder/kontoauszuege" %}}).

## Zahlungsdateien

**„für das Bankkonto des Zahlungsjournals ist kein aktives Austauschverzeichnis mit Zahlungsexport zuständig“**
: Kein aktives Austauschverzeichnis mit **Zahlungen exportieren** enthält Unternehmen und Bankkonto des Zahlungsjournals. Austauschverzeichnis korrigieren, dann **Erneut verarbeiten**.

**„Familie pain.008 passt nicht zur Art „Überweisung“ des Zahlungslaufs“**
: Das Zahlungsjournal verwendet ein falsches Format. Format am Zahlungsjournal korrigieren und die Zahlungen erneut ausführen.

**„mehrere Nachrichten zum Zahlungslauf: „…“ hat … wartende Nachrichten“**
: Die Nachrichten, die nicht gesendet werden sollen, annullieren, dann **Erneut verarbeiten**.

**„Nachricht nicht mehr wartend (Status …)“**
: Die SEPA-Nachricht wurde im Standard auf Entwurf, Annulliert oder Erledigt gesetzt. Nach einer Korrektur wieder auf Wartend setzen und **Erneut verarbeiten**.

**„Nachricht seit der Prüfung geändert“**
: Die SEPA-Nachricht wurde im Standard geändert. **Erneut verarbeiten** prüft sie neu.

**„von Hand erledigt, nicht exportiert“**
: Die SEPA-Nachricht wurde vor dem Export im Standard auf Erledigt gesetzt. Das Modul exportiert sie nicht mehr.

**„…: die Datei fehlt im Zwischenordner (Staging); nichts exportiert“, „…: die Datei im Zwischenordner (Staging) weicht von der Nachricht ab; nichts exportiert“**
: Der Export wurde festgeschrieben, aber die Datei im Zwischenordner fehlt oder ist geändert und wird daher nicht nach `OUT_PAIN` umbenannt. Das Modul erzeugt sie nie neu: Bei der Bank prüfen, ob die Zahlungen gesendet wurden, dann von Hand entscheiden.

**Exportierte Dateien bleiben in `OUT_PAIN`**
: So gewollt: Nach dem Export verschiebt oder löscht Tryton die Datei nie, auch nicht mit **Abholung prüfen**, **Übernahme bestätigen** oder **Archivieren**; diese ändern nur den Status des Eintrags. Die Banking-Software die Dateien nach dem Einlesen löschen lassen oder den Ordner durch die Administration aufräumen (siehe *Dateien in OUT_PAIN* in [3 Zahlungen (OUT)]({{% relref "/tryton-banking-folder/zahlungen" %}})).

**„…: im Zahlungsordner liegt bereits eine Datei dieses Namens; neuer Name …“**
: Nur ein Hinweis: Der Export hat die nächste Nummer erhalten.

**„nach … Tagen nicht abgeholt“**
: Die Datei liegt noch in `OUT_PAIN`. In der Banking-Software prüfen, ob der Ordner durchsucht wird.

**„Das Austauschverzeichnis „…“ hat kein „Export ab“; keine Nachricht bereitgestellt.“**
: Am Austauschverzeichnis **Export ab** eintragen.

**Duplikate („die Nachricht wurde bereits als … exportiert“, „der Zahlungslauf wurde bereits in … exportiert“, „die Ende-zu-Ende-Referenzen … wurden bereits in … exportiert“, …)**
: Diese Zahlungen wurden schon exportiert; es wird nichts doppelt exportiert. Zahlungslauf prüfen, dann den Eintrag **archivieren**.

**„XSD-Abweichung: nicht exportiert; von Hand mit „Exportieren trotz XSD-Abweichung“ exportieren“**
: Siehe *XSD-Abweichung* in [3 Zahlungen (OUT)]({{% relref "/tryton-banking-folder/zahlungen" %}}).

## Fehler im Tryton-Standard

Das Modul ruft drei Funktionen des Tryton-Standards auf:

- **Kontoauszug importieren** – der Standard-Assistent, der die camt-Datei liest und die Auszüge anlegt;
- **Kontoauszugsregeln anwenden** – die Regeln des Moduls *Account Statement Rule* nach dem Import;
- **SEPA-Nachricht erledigen** – setzt die SEPA-Nachricht beim Export auf Erledigt.

Lehnt eine solche Funktion ab oder schlägt sie fehl, wird der Eintrag zum **Fehler** mit „Fehler im Tryton-Standard (…): …“. Der Schritt wird vollständig zurückgenommen: Es entsteht kein Auszug, die camt-Datei bleibt in `IN_CAMT`; es kommt keine Zahlungsdatei nach `OUT_PAIN`, die Datei im Zwischenordner wird entfernt und die SEPA-Nachricht bleibt Wartend. Der Lauf zeigt den Schritt als Fehler, die Benachrichtigung zählt ihn unter „Fehler: N“.

Die Meldung ist der Text des Standards in der Sprache des Benutzers. Scheitert der Standard mit einem Programmierfehler, wird die Fehlerart angehängt (z. B. „KeyError: …“), und das Server-Log enthält den Traceback; diesen an die Betreuung der Tryton-Installation melden.

Beispiel: **„Fehler im Tryton-Standard (Kontoauszug importieren): …“ – für das Feld „Endsaldo“ ist ein Wert erforderlich**
: Das Kontoauszugsjournal prüft nach **Saldo**, die camt-Datei enthält aber keinen Saldo (`Bal`, Anfangssaldo `OPBD` und Endsaldo `CLBD`) zum Auszug. Entweder die Banking-Software die Auszüge mit Salden exportieren lassen oder die Prüfung des Kontoauszugsjournals ändern (**Rechnungswesen › Einstellungen › Auszüge › Kontoauszugsjournale**, Feld **Validierungstyp**, z. B. **Betrag** oder **Anzahl der Positionen**); dann den Eintrag **Erneut verarbeiten** und erneut importieren.

## XSD-Ordner

**„Der XSD-Ordner „…“ (Option xsd_dir) ist nicht verwendbar (…); keine XSD-Prüfung.“**
: Der Ordner der Option `xsd_dir` fehlt, ist kein Ordner, nicht lesbar oder kein absoluter Pfad. Die Dateien werden ohne XSD-Prüfung verarbeitet; die Serveradministration korrigiert die Option.

**„XSD „…“ nicht geladen und ignoriert: …“**
: Die XSD-Datei ist ungültig, hat eine DOCTYPE-Angabe oder bindet eine Datei ein, die nicht im selben Ordner liegt. Die eingebundenen Dateien in denselben Ordner legen oder die Datei entfernen.

**„ohne XSD-Prüfung (kein Schema zum Namensraum „…“)“**
: Nur ein Hinweis: Für diese Version gibt es keine XSD-Datei.
