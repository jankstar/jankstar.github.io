---
title: "7.3 Betriebskosten zuordnen"
description: "Betriebskostenbelege in Tryton zuordnen: Status Offen, Vorgeschlagen und Bestätigt, Zurücksetzen und Wirkung auf Ist-Kosten, Abrechnung und Jahresabschluss."
weight: 30
---

{{% callout style="info" %}}
Diese Seite ist noch nicht vollständig und wird ergänzt.
{{% /callout %}}

Menü **Betriebskosten › Betriebskosten zuordnen**. Jede gebuchte Rechnung auf ein Betriebskostenkonto erzeugt einen **Betriebskostenbeleg**. Über seine Zuordnungszeilen wird der Betrag einem Kostensammler, einem Vertrag oder dem Eigentümer zugeordnet. Erst die bestätigte Zuordnung macht daraus Ist-Kosten der [7.2 Kostensammler]({{% relref "/tryton-real-estate/betriebskosten/kostensammler" %}}).

## Liste der Belege

![Betriebskosten zuordnen, Liste](bkz-liste.png)

Oben werden **Gesellschaft** und optional **Konto**, **Wirtschaftseinheit**, **Lieferant**, **Von Datum** und **Enddatum** gewählt; **Ohne Wirtschaftseinheit** zeigt Belege, deren Buchung keine Wirtschaftseinheit hat. Die Reiter **Offen**, **Vorgeschlagen**, **Bestätigt** und **Alle** filtern nach Status, bei Offen und Vorgeschlagen mit der Anzahl der Belege.

Belege entstehen beim Buchen. Für Buchungen, die vor dem Einrichten der Betriebskostenkonten entstanden sind, legt **Betriebskostenbelege aktualisieren** (unter dem Menüpunkt) die fehlenden Belege an.

## Beleg zuordnen

![Betriebskostenbeleg mit Zuordnung im Status Vorgeschlagen](bkz-beleg.png)

Im Kopf stehen die Angaben aus der Buchung: **Wirtschaftseinheit**, **Kontiertes Objekt**, **Vertrag**, **Datum**, **Konto**, **Lieferant**, **Rechnung**, **Beschreibung** und die Beträge **Gebucht** (netto plus nicht abziehbare Vorsteuer, so wie auf dem Konto gebucht), **Netto** und **Brutto**; rechts oben der **Status**.

In der Tabelle **Zuordnung** wird der Betrag auf eine oder mehrere Zeilen verteilt:

| Spalte | Bedeutung |
|--------|-----------|
| **Ziel** | **Kostensammler**, **Vertrag + Kostensammler** oder **Wirtschaftseinheit (Eigentümer)** für Kosten, die beim Eigentümer bleiben. |
| **Kostensammler** / **Vertrag** | je nach Ziel |
| **Prozent**, **Netto**, **Brutto** | Anteil der Zeile am Beleg |
| **Leistungszeitraum** | Zeitraum, für den die Kosten anfallen |

Darunter zeigen **Zugeordnet netto/brutto** und **Offen netto/brutto**, ob die Zeilen den Betrag vollständig abdecken; **Bestätigt von** und **Bestätigt am** werden beim Bestätigen gefüllt.

Die Buttons:

- **Vorschlagen:** erzeugt die Zeilen neu. Gehört das Konto zu genau einer Kostenart mit genau einem passenden Kostensammler, geht der Beleg zu 100 % dorthin (bei Buchung auf ein Mietobjekt mit Vertrag an diesen Vertrag). Sonst wird die Zuordnung des letzten bestätigten Belegs derselben Wirtschaftseinheit übernommen, ersatzweise die einer anderen Wirtschaftseinheit.
- **Nach Leistungszeitraum aufteilen:** teilt den Beleg nach einem Leistungszeitraum auf die Kostensammler der betroffenen Abrechnungszeiträume auf, z. B. eine Versicherung über den Jahreswechsel.
- **Aus Historie übernehmen:** übernimmt die Zuordnung eines früheren Belegs. Die Liste **Frühere Zuordnungen** unten zeigt die bestätigten Belege mit demselben Konto und Lieferanten – zuerst der eigenen, dann anderer Wirtschaftseinheiten – mit ihrer Zuordnung.
- **Bestätigen:** siehe Status **Bestätigt** unten.

## Status eines Belegs

Ein Betriebskostenbeleg hat genau drei Status:

| Status | Entsteht | Bedeutung |
|--------|----------|-----------|
| **Offen** | beim Buchen der Rechnung | Der Beleg hat noch keine Zuordnung, oder die Zuordnungszeilen ergeben nicht genau den Betrag (netto und brutto). |
| **Vorgeschlagen** | automatisch, sobald die Zeilen zusammen genau den Betrag des Belegs ergeben | Unabhängig davon, ob die Zeilen über **Vorschlagen**, **Aus Historie übernehmen**, **Nach Leistungszeitraum aufteilen** oder von Hand entstanden sind. Wird eine Zeile so geändert, dass die Summe nicht mehr passt, fällt der Beleg auf **Offen** zurück. |
| **Bestätigt** | mit dem Button **Bestätigen** | Vorher wird noch einmal geprüft, ob die Summe stimmt und jede Zeile vollständig ist (z. B. Kostensammler bzw. Vertrag gesetzt). **Bestätigt am** und **Bestätigt von** werden gespeichert; die Zeilen sind danach nicht mehr änderbar. |

## Zurücksetzen

**Zurücksetzen** bringt einen bestätigten Beleg wieder auf **Vorgeschlagen**. Das geht nur, solange die Abrechnungseinheit noch nicht **fertig zur Abrechnung** oder **abgerechnet** ist, siehe [7.1 Abrechnungseinheiten]({{% relref "/tryton-real-estate/betriebskosten/abrechnungseinheit" %}}).

## Wirkung

- Nur **bestätigte** Zuordnungen gehen in die Ist-Kosten der Kostensammler und damit in die Abrechnung, siehe [7.6 Betriebskostenabrechnung durchführen]({{% relref "/tryton-real-estate/betriebskosten/abrechnung" %}}).
- Der Status **fertig zur Abrechnung** verlangt, dass alle Belege mit Zeilen auf diese Abrechnungseinheit bestätigt sind.
- In der [7.7 Betriebskostenabstimmung]({{% relref "/tryton-real-estate/betriebskosten/abstimmung" %}}) erscheinen offene und vorgeschlagene Belege als „nicht oder nicht bestätigt zugeordnet“.
- Im Prozess **Jahresabschluss** ist der Schritt **Betriebskostenbelege des Jahres bestätigen** erst erledigt, wenn alle Belege des Geschäftsjahrs bestätigt sind, siehe [4.5 Jahresabschluss]({{% relref "/tryton-real-estate/rechnungswesen/abschluss" %}}).
