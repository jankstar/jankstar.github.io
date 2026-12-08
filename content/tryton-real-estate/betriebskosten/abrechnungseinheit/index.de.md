---
title: "7.1 Abrechnungseinheiten"
description: "Abrechnungseinheiten in Tryton: Betriebskosten- und Heizkostenabrechnung je Wirtschaftseinheit und Zeitraum, Liste, Status von Entwurf bis abgerechnet."
weight: 10
---

{{% callout style="info" %}}
Diese Seite ist noch nicht vollständig und wird ergänzt.
{{% /callout %}}

Menü **Immobilien › Betriebskosten › Abrechnungseinheit**. Eine **Abrechnungseinheit** fasst die Betriebskosten einer Wirtschaftseinheit für einen Abrechnungszeitraum zusammen, z. B. „Kalte Betriebskosten“ und „Heizkosten“ je Kalenderjahr. Sie enthält die [7.2 Kostensammler]({{% relref "/tryton-real-estate/betriebskosten/kostensammler" %}}), verteilt deren Kosten auf die Mietobjekte und Verträge und ist die Grundlage der [7.6 Betriebskostenabrechnung]({{% relref "/tryton-real-estate/betriebskosten/abrechnung" %}}).

## Liste der Abrechnungseinheiten

![Abrechnungseinheiten, Liste](ae-liste.png)

Oben werden **Gesellschaft** und optional **Wirtschaftseinheit** gewählt. Die Reiter **In Arbeit** (alle noch nicht abgerechneten), **Abgerechnet** und **Alle** filtern nach Status. Die Liste zeigt je Abrechnungseinheit Wirtschaftseinheit, **Startdatum**, **Name**, **Summe Plankosten** und **Status**.

Grün hinterlegt sind die Abrechnungseinheiten, die als nächste abzurechnen sind: Status **Aufgeteilt** oder **fertig zur Abrechnung** mit dem frühesten noch nicht abgerechneten Startdatum der Wirtschaftseinheit.

Ist für die Wirtschaftseinheit **gemeinsame Abrechnung** gesetzt, werden alle Abrechnungseinheiten mit demselben Startdatum zusammen an der Wirtschaftseinheit abgerechnet, siehe [5.1 Wirtschaftseinheit – Reiter Abrechnungseinheiten]({{% relref "/tryton-real-estate/stammdaten/wirtschaftseinheit" %}}).

## Status

| Status | Bedeutung |
|--------|-----------|
| **Entwurf** | Die Abrechnungseinheit wird angelegt und mit Kostensammlern und Nutzungsarten eingerichtet. |
| **freigegeben** | Die Einrichtung ist abgeschlossen; Voraussetzung sind mindestens ein Kostensammler und die Nutzungsarten. |
| **Selektiert** | Mit **Auswählen** sind für die Kostensammler die abzurechnenden Mietobjekte und Verträge ausgewählt. |
| **Aufgeteilt** | Mit **Kostenanteile berechnen** sind die Kostenanteile berechnet; danach erzeugt **Abrechnungsergebnis berechnen** die Abrechnungsergebnisse; Voraussetzung u. a. für die [7.7 Betriebskostenabstimmung]({{% relref "/tryton-real-estate/betriebskosten/abstimmung" %}}). |
| **fertig zur Abrechnung** | Mit **Fertig zur Abrechnung** geprüft: alle Rechnungen festgeschrieben, alle Belege mit Zeilen auf diese Abrechnungseinheit bestätigt (siehe [7.3 Betriebskosten zuordnen]({{% relref "/tryton-real-estate/betriebskosten/zuordnen" %}})), Abrechnungsergebnisse vorhanden und ihre Summe gleich der Summe der Kostenanteile. |
| **abgerechnet** | Die Abrechnung ist erstellt. |

## Abrechnungseinheit bearbeiten

Im Kopf stehen **Startdatum**, **Aktiv**, **Beschreibung** und **Status** sowie die Summen der Abrechnungseinheit:

| Feld | Bedeutung |
|------|-----------|
| **Summe Plankosten** | Plankosten aller Kostensammler |
| **Summe Ist-Kosten** | Ist-Kosten aus den bestätigten Zuordnungen = Ist-Kosten Eigentümer + Ist-Kosten verteilt |
| **Summe Ist-Kosten Eigentümer** | Anteil, den der Eigentümer trägt (Leerstand, Pauschale) |
| **Summe Ist-Kosten verteilt** | Anteil, der auf die Mieter verteilt ist |
| **Summe Vorauszahlungen** | Vorauszahlungen der Mieter im Abrechnungszeitraum |
| **Summe Forderung/Gutschrift** | Ist-Kosten verteilt − Vorauszahlungen; negativ bedeutet Guthaben der Mieter |

Unten stehen die Buttons für die Arbeitsschritte in dieser Reihenfolge: **Auswählen**, **Kostenanteile berechnen**, **Abrechnungsergebnis berechnen** und **Fertig zur Abrechnung**, siehe [Status](#status).

### Reiter Kostensammler

![Abrechnungseinheit, Reiter Kostensammler](ae-kostensammler.png)

Die Kostensammler der Abrechnungseinheit mit **Startdatum**, **Reihenfolge**, **Kostenart**, **Plankosten brutto**, **Ist-Kosten brutto**, **Status**, **Umlageregel**, **Bemessungstyp** und **Einheit**, siehe [7.2 Kostensammler]({{% relref "/tryton-real-estate/betriebskosten/kostensammler" %}}).

### Reiter Betriebskostenzuordnungen

![Abrechnungseinheit, Reiter Betriebskostenzuordnungen](ae-zuordnungen.png)

Alle Zuordnungszeilen der Betriebskostenbelege auf die Kostensammler dieser Abrechnungseinheit mit **Belegdatum**, **Beleg**, **Lieferant**, **Belegstatus**, **Ziel**, **Kostensammler** und **Vertrag**, siehe [7.3 Betriebskosten zuordnen]({{% relref "/tryton-real-estate/betriebskosten/zuordnen" %}}). Nur bestätigte Zeilen gehen in die Ist-Kosten ein.

### Reiter Kostenanteile

![Abrechnungseinheit, Reiter Kostenanteile](ae-kostenanteile.png)

Die mit **Kostenanteile berechnen** ermittelten Anteile je Kostensammler, Mietobjekt bzw. Vertrag und Zeitraum mit **Zeitanteil** (Tage), **Anteil (Wert)**, **Verbrauch (Anteil)**, **Plankosten** und **aktuelle Kosten**, siehe [7.4 Kostenanteile und Umlageschlüssel]({{% relref "/tryton-real-estate/betriebskosten/kostenanteile" %}}).

### Reiter Vorauszahlungen

![Abrechnungseinheit, Reiter Vorauszahlungen](ae-vorauszahlungen.png)

Die Finanzstromzeilen der Verträge mit den Konditionstypen der Abrechnungseinheit (Reiter **Detail**) im Abrechnungszeitraum, mit **Belegdatum**, **Vertrag**, **Status**, **Wert**, **Steuer** und **gesamt**.

### Reiter Abrechnungsergebnis

![Abrechnungseinheit, Reiter Abrechnungsergebnis](ae-ergebnis.png)

Je Vertrag oder Leerstand, Mietobjekt und Zeitraum ein Ergebnis mit **Plankosten**, **Ist-Kosten**, **Vorauszahlungen** und **Forderung/Gutschrift**; es entsteht mit **Abrechnungsergebnis berechnen** und ist die Grundlage der [7.6 Betriebskostenabrechnung]({{% relref "/tryton-real-estate/betriebskosten/abrechnung" %}}).

Die Reiter **Mietobjekte**, **Buchungen** und **Aufgaben und Prozesse** zeigen die einbezogenen Mietobjekte, die Buchungen der Abrechnung und die zugehörigen Aufgaben.

### Reiter Detail

![Abrechnungseinheit, Reiter Detail](ae-detail.png)

| Feld | Bedeutung |
|------|-----------|
| **Gesellschaft**, **Wirtschaftseinheit**, **Endedatum** | Zuordnung und Ende des Abrechnungszeitraums |
| **Berechnungsmethode** | **Leistungsprinzip** (Betriebskostenabrechnung nach BetrKV) oder **Abflussprinzip** |
| **Abrechnungsart** | **Soll-Abrechnung**: alle nicht stornierten Rechnungszeilen, auch noch offene; **Ist-Abrechnung**: nur bezahlte Rechnungszeilen, z. B. für die WEG-Jahresabrechnung |
| **externe Abrechnung** | Die Verteilung kommt von einem Messdienst, siehe [7.10 Externe Abrechnung (BVED)]({{% relref "/tryton-real-estate/betriebskosten/externe-abrechnung" %}}) |
| **ID Abrechnungslauf**, **Vorgänger** | Bezug zum Abrechnungslauf und zur Abrechnungseinheit des Vorzeitraums |
| **Konditionstyp** | Konditionstypen der Verträge, deren Finanzstrom als Vorauszahlung gilt, z. B. „Betriebskosten VZ (monatlich)“ |
