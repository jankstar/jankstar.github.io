---
title: "4.5 Jahresabschluss"
description: "Jahresabschluss in Tryton für die Immobilienverwaltung: Folgejahr anlegen, Abschlussbuchungen für Betriebskosten, Erfolgskonten abschließen, Perioden und Geschäftsjahr schließen."
weight: 50
---

{{% callout style="info" %}}
Diese Seite ist noch nicht vollständig und wird ergänzt.
{{% /callout %}}

Diese Seite beschreibt den Jahresabschluss als Liste in der Reihenfolge der Arbeitsschritte. Als Beispiel dient das Abschlussjahr 2025 mit dem Folgejahr 2026. Die Konten stammen aus dem **Kontenrahmen der Wohnungswirtschaft (WoWi)**.

Das Modul unterstützt den Jahresabschluss mit dem Prozess **Jahresabschluss**, gestartet am Geschäftsjahr unter Rechnungswesen › Einstellungen › Geschäftsjahre, Aktion **Prozess starten**. Seine Schritte entsprechen weitgehend dieser Liste; viele erkennt das Modul selbst als erledigt, siehe [10.2 Prozesse]({{% relref "/tryton-real-estate/aufgaben-prozesse/prozesse" %}}).

## 1. Folgejahr anlegen

**Funktion:** Rechnungswesen › Einstellungen › Geschäftsjahre › **Jahresübernahme**, siehe [2.5.1 Rechnungswesen – Geschäftsjahr]({{% relref "/tryton-real-estate/system/einstellungen/rechnungswesen" %}}).

- **Erfassen:** Vorjahr 2025, Name „2026“, 01.01.–31.12.2026, Häkchen **Nummernkreise zurücksetzen**.
- **Was geschieht:** Tryton legt das Geschäftsjahr mit 12 Perioden an. Dazu kommen Kopien der Nummernkreise für Buchungssätze und Rechnungen, die wieder bei 1 beginnen.
- **Achten auf:**
  - Im Namen der Kopien wird der Name des Vorjahrs durch den des Folgejahrs ersetzt, z. B. „2025/1 - Buchungssatz“ → „2026/1 - Buchungssatz“. Das funktioniert nur, wenn der Name den Namen des Geschäftsjahrs vollständig enthält. Das Präfix wird übernommen und ist von Hand anzupassen, z. B. „251“ → „261“, siehe [2.4 Nummernkreise]({{% relref "/tryton-real-estate/system/nummernkreise" %}}).
  - Das Folgejahr wird ohnehin vor dem Abschluss gebraucht: für die Januarmieten, für die Betriebskostenabrechnung des Abschlussjahrs (sie wird erst im Folgejahr gebucht) und als Stichtag für Auswertungen.

## 2. Alle Vorgänge des Abschlussjahrs buchen

- Periodische Buchung der Verträge bis 31.12.2025 (Verträge › period. Buchung Verträge).
- Lieferantenrechnungen: alle festschreiben; Rechnungen im Entwurf festschreiben oder löschen.
- Zahlungen und Kontoauszüge bis 31.12.2025 buchen, siehe [4.2 Zahlungen]({{% relref "/tryton-real-estate/rechnungswesen/zahlungen" %}}).
- Abschreibungen (falls Anlagen geführt werden): Anlagen › Abschreibungsbuchungssätze erstellen mit Datum 31.12.2025.
- Buchungen im Entwurf festschreiben oder löschen. Sonst lässt sich die Periode nicht schließen.

## 3. Offene Posten abstimmen

- Rechnungswesen › Abschlussarbeiten › **Konten abstimmen**: Zahlungen und Rechnungen je Partei ausgleichen.
- Auswertungen › **Fälligkeitsliste**: offene Forderungen und Verbindlichkeiten zum 31.12.2025 prüfen. Daraus ergeben sich Mietrückstände und mögliche Wertberichtigungen.

## 4. Immobilienspezifische Abschlussbuchungen

Vorher die Betriebskostenbelege des Jahres bestätigen, siehe [7.3 Betriebskosten zuordnen]({{% relref "/tryton-real-estate/betriebskosten/zuordnen" %}}), und die Betriebskostenabstimmung je Wirtschaftseinheit berechnen, siehe [7.7 Betriebskostenabstimmung]({{% relref "/tryton-real-estate/betriebskosten/abstimmung" %}}).

Die folgenden Buchungen erzeugt das Modul nicht automatisch. Sie werden unter Rechnungswesen › Erfassung › **Buchungen erfassen** mit Datum 31.12.2025 erfasst.

- **Noch nicht abgerechnete Betriebskosten:** Die Abrechnung folgt erst im Folgejahr (Frist 12 Monate, § 556 Abs. 3 BGB). Die umlagefähigen Kosten des Abschlussjahrs aus den Konten 8000, 8002 und 8910 werden deshalb aktiviert. Den Betrag liefern die Ist-Kosten der Kostensammler; nur der umlagefähige Teil wird genommen.

  | Soll | Haben |
  |------|-------|
  | 1500 Noch nicht abgerechnete Betriebskosten | 6460 Bestandserhöhungen bei noch nicht abgerechneten Betriebskosten |

- **Vorauszahlungen der Mieter:** Sie stehen bereits auf 4310 Anzahlungen auf unfertige Leistungen, weil die Konditionsarten 2000, 3000 und 9000 dorthin buchen. Hier ist nur eine Abstimmung nötig. Bei der Abrechnung im Folgejahr wird 1500 über 6480 Bestandsverminderungen aufgelöst und mit 4310 verrechnet.
- **Kautionen:** 4391 Mietkautionen mit den Kautions- bzw. Treuhandkonten abstimmen.
- **Weitere:** Wertberichtigungen auf zweifelhafte Mietforderungen, Rückstellungen (z. B. Abschluss- und Prüfungskosten), Rechnungsabgrenzungen für Kosten, die im Voraus für das Folgejahr bezahlt wurden.
- **Umsatzsteuer:** Voranmeldung Dezember und Werte für die Jahreserklärung über Auswertungen › **Steuerkennziffern** (Zeitraum 2025).

## 5. Kontrollauswertungen

- Auswertungen › **Kontenblätter** (Saldenliste) für 01.01.–31.12.2025.
- Auswertungen › **Gewinn- und Verlustrechnung** (GuV) für 2025.
- Auswertungen › **Bilanz** zum 31.12.2025; das Datum steht anfangs auf heute.
- **Achten auf:** Aktiva − Passiva ergibt das Jahresergebnis der GuV. Bis Schritt 7 ist das bei Tryton normal.

## 6. Abschluss vorbereiten

Für die Abschlussbuchung in Schritt 7 werden ein Journal und eine Berichtigungsperiode gebraucht.

### Journal „Jahresabschluss“

Rechnungswesen › Einstellungen › Journale › **Journale**, neuer Datensatz:

| Feld | Wert |
|------|------|
| Name | Jahresabschluss |
| Code | z. B. JA |
| Typ | Saldenvortrag |

Mehr ist nicht nötig. Die Buchungsnummer kommt aus dem Nummernkreis des Geschäftsjahrs. Das Journal wird jedes Jahr wiederverwendet.

### Berichtigungsperiode

Rechnungswesen › Einstellungen › **Geschäftsjahre**, Geschäftsjahr 2025 öffnen, Reiter **Perioden**, neue Zeile:

| Feld | Wert |
|------|------|
| Name | Abschluss 2025 |
| Beginn / Ende | jeweils 31.12.2025 |
| Typ | Berichtigung |
| Nummernkreis | leer lassen – dann gilt der des Geschäftsjahrs |

Die Berichtigungsperiode darf sich mit der Periode Dezember überschneiden; das ist bei diesem Typ erlaubt. Normale Buchungen landen weiter im Dezember. Nur die Abschlussbuchung aus Schritt 7 geht in die Berichtigungsperiode und kann dort ausgewählt werden.

## 7. Erfolgskonten abschließen

**Funktion:** Rechnungswesen › Abschlussarbeiten › **Erfolgskonten abschließen**

| Feld | Wert |
|------|------|
| Geschäftsjahr | 2025 |
| Journal | Jahresabschluss (Saldenvortrag) |
| Periode | Abschluss 2025 (Berichtigung) |
| Haben- und Sollkonto | 3410 Jahresüberschuss/Jahresfehlbetrag |

- **Was geschieht:** Tryton erzeugt einen Buchungssatz, der alle Ertrags- und Aufwandskonten (Klassen 6–9) auf null stellt und das Ergebnis auf 3410 bucht. Diesen Buchungssatz anschließend **festschreiben**.
- **Danach:** Die Bilanz zum 31.12.2025 ist ausgeglichen, die GuV-Konten stehen auf null.

{{% callout style="warning" %}}
Erst ausführen, wenn alle Buchungen des Abschlussjahrs aus den Schritten 2 und 4 erfasst sind. Spätere Korrekturen erfordern einen neuen Lauf.
{{% /callout %}}

## 8. Buchungszeiträume abschließen

**Funktion:** Rechnungswesen › Abschlussarbeiten › **Buchungszeiträume abschließen**, Januar bis Dezember 2025 und die Berichtigungsperiode.

- **Was geschieht:** In geschlossenen Perioden kann nicht mehr gebucht werden.
- **Achten auf:** In der Periode dürfen keine Buchungen im Entwurf stehen. Eine geschlossene Periode lässt sich wieder öffnen, solange das Geschäftsjahr offen ist.

## 9. Geschäftsjahr abschließen

**Funktion:** Rechnungswesen › Abschlussarbeiten › **Geschäftsjahre abschließen**, Geschäftsjahr 2025.

- **Was geschieht:**
  - Alle Perioden werden geschlossen.
  - Tryton speichert die Endsalden aller Bilanzkonten als Vortrag. Diese Vorträge sind automatisch die Anfangsbestände des Folgejahrs; eine Eröffnungsbuchung ist nicht nötig.
- **Achten auf:** Tryton bricht ab, wenn ein Erfolgskonto noch einen Saldo hat. Dann zuerst Schritt 7 ausführen. Frühere Geschäftsjahre müssen geschlossen sein.

## 10. Nach dem Abschluss (Folgejahr)

- **Ergebnisverwendung** nach Beschluss als Buchung im Folgejahr:

  | Soll | Haben |
  |------|-------|
  | 3410 Jahresüberschuss/Jahresfehlbetrag | 3400 Gewinnvortrag/Verlustvortrag bzw. 3340 Andere Gewinnrücklagen |

  Bei einem Jahresfehlbetrag umgekehrt.
- **Betriebskostenabrechnung** des Abschlussjahrs: Abrechnung erstellen, Abrechnungsrechnungen an die Mieter, 1500/6480 und 4310 auflösen.
- **Kontrolle:** Bilanz zum 01.01.2026 mit den Endwerten zum 31.12.2025 vergleichen, dafür die Bilanz mit Vergleich verwenden.
- **Zurücknehmen:** Falls nötig, mit Geschäftsjahre › 2025 › **Wiedereröffnen**, solange das Folgejahr noch offen ist. Die Vorträge werden dabei gelöscht und beim erneuten Abschluss neu gebildet.
