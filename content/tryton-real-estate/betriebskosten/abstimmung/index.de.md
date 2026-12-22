---
title: "7.7 Betriebskostenabstimmung"
description: "Betriebskostenabstimmung in Tryton: Prüfung je Wirtschaftseinheit und Abrechnungszeitraum, Reiter Kostensammler, Abrechnung und Kontenprobe, Hinweise, Bericht und Nachweis zum Jahresabschluss."
weight: 70
---

{{% callout style="info" %}}
Diese Seite ist noch nicht vollständig und wird ergänzt.
{{% /callout %}}

Menü **Betriebskosten › Betriebskostenabstimmung**. Die Betriebskostenabstimmung prüft je **Wirtschaftseinheit** und **Abrechnungszeitraum**, ob die gebuchten Betriebskosten vollständig zugeordnet, verteilt, abgerechnet und umgebucht sind. Ein Abrechnungszeitraum umfasst alle Abrechnungseinheiten der Wirtschaftseinheit mit demselben Beginn, z. B. „Kalte Betriebskosten“ und „Heizkosten“ ab 01.01.2025.

![Betriebskostenabstimmung, Liste](bka-einstieg.png)

Die Abstimmung ist eine Kontrolle, keine Buchung: Sie verändert keine Daten, sondern hält einen geprüften Stand fest.

## Zweck und Zeitpunkte

**Wann:**

- **Nach jeder Abrechnung** einer Abrechnungseinheit, als Kontrolle von Abrechnungsrechnungen und Umbuchungen.
- **Zum Jahresabschluss** für jede Wirtschaftseinheit, deren Abrechnungseinheiten im Geschäftsjahr enden.
- Bei Bedarf **vor der Abrechnung**, um offene Belege und fehlende Verteilungen früh zu sehen.

**Wofür:**

1. **Nachweis zum Jahresabschluss:** Der Ausdruck belegt, welcher Stand wann von wem mit welchem Ergebnis berechnet wurde. Bei Übersteuerung zeigt er auch, welche Hinweise offen waren (z. B. Heizkosten noch nicht abgerechnet).
2. **Prüfer und Steuerberater:** Wirtschaftsprüfer, Steuerberater oder Betriebsprüfung wollen sehen, dass die Betriebskostenkonten an der Wirtschaftseinheit aufgehen. Das zeigen die **Kontenprobe** und die verbleibende **Vorsteuer**.
3. **Eigentümer:** Bei der Verwaltung für Dritte erklärt der Bericht, welche Kosten umgelegt wurden und welche beim Eigentümer bleiben (Leerstand, nicht umlagefähig, ohne Umlage).
4. **Ablage:** Die Abstimmung wird bei jedem Berechnen überschrieben; der Ausdruck hält den Stand zum Zeitpunkt der Abrechnung bzw. des Jahresabschlusses fest.

Die Mieter erhalten die Abstimmung nicht; für sie bleibt die Betriebskostenabrechnung je Vertrag.

## Voraussetzungen

- Der Benutzer gehört zur Gruppe **Abrechnung** oder **Administration**. Nur diese Gruppen dürfen Abstimmungen anlegen und berechnen; alle anderen sehen sie nur, siehe [2.3 Benutzer, Anmeldung und Berechtigungen]({{% relref "/tryton-real-estate/system/benutzer" %}}).
- An jeder Kostenart ist das Betriebskostenkonto gepflegt (je Unternehmen). Nur Buchungen auf diesen Konten werden zu Betriebskostenbelegen.
- Die Abrechnungseinheiten des Zeitraums sind angelegt und haben ihre Kostenanteile berechnet (Status mindestens **Aufgeteilt**), siehe [7.1 Abrechnungseinheiten]({{% relref "/tryton-real-estate/betriebskosten/abrechnungseinheit" %}}).
- Die Betriebskostenbelege des Zeitraums sind zugeordnet und **bestätigt**; nur bestätigte Zuordnungen zählen, siehe [7.3 Betriebskosten zuordnen]({{% relref "/tryton-real-estate/betriebskosten/zuordnen" %}}).

## Ablauf

1. **Belege prüfen:** In **Betriebskosten › Betriebskosten zuordnen** zeigen die Reiter **Offen** und **Vorgeschlagen** die Anzahl der Belege. Auf Wirtschaftseinheit und Zeitraum filtern und alle Belege bestätigen. Betrifft eine Rechnung zwei Abrechnungsjahre, **Nach Leistungszeitraum aufteilen** verwenden.
2. **Abstimmung anlegen:** **Betriebskosten › Betriebskostenabstimmung** öffnen, einen neuen Datensatz anlegen und die **Wirtschaftseinheit** wählen. Der **Beginn** wird mit dem Beginn der neuesten Abrechnungseinheit vorbelegt; bei Bedarf auf den gewünschten Zeitraum ändern, z. B. 01.01.2025. Speichern. Je Wirtschaftseinheit und Beginn gibt es nur eine Abstimmung; gibt es sie schon, wird die vorhandene geöffnet und neu berechnet.
3. **Berechnen:** Der Button **Berechnen** liest Belege, Zuordnungen, Kostenanteile, Abrechnungsergebnisse, Rechnungen und Umbuchungen und speichert das Ergebnis mit **Berechnet am** und **Berechnet von**. Erst danach stehen Werte in den Reitern **Kostensammler**, **Abrechnung**, **Kontenprobe** und **Protokoll**; vorher sind alle Beträge und der **Prüfstatus** leer. Fehlt eine Abrechnungseinheit mit genau diesem Beginn, bricht die Berechnung mit einer Meldung ab.
4. **Prüfstatus und Protokoll lesen:** Oben steht der **Prüfstatus** **In Ordnung** oder **Hinweise**. Der Reiter **Protokoll** nennt jeden Hinweis einzeln; was zu tun ist, steht unter [Hinweise und was zu tun ist](#hinweise-und-was-zu-tun-ist).
5. **Die drei Reiter prüfen:** Kostensammler, Abrechnung und Kontenprobe. Zeilen mit Status **Hinweis** per Doppelklick öffnen: Das Zeilenformular zeigt in eigenen Reitern die Belege, Zuordnungen, Kostenanteile, Abrechnungsergebnisse und Buchungen hinter der Zahl.
6. **Ursachen beheben und neu berechnen:** Die Ursache im jeweiligen Vorgang korrigieren (Zuordnung, Kostenanteile, Abrechnung, Buchung) und erneut **Berechnen**, bis nur noch bewusst akzeptierte Hinweise übrig sind.
7. **Drucken und ablegen,** siehe [Bericht drucken und ablegen](#bericht-drucken-und-ablegen).
8. **Jahresabschluss:** Sind alle Abstimmungen des Geschäftsjahrs **In Ordnung**, erledigt sich der Prozess-Schritt selbst, sonst wird er von Hand erledigt, siehe [Abstimmung im Jahresabschluss](#abstimmung-im-jahresabschluss).

Weitere Wege zur Abstimmung:

- In einer Wirtschaftseinheit oder Abrechnungseinheit über **Verknüpfen › Betriebskostenabstimmung**. Die Liste zeigt nur die vorhandenen Abstimmungen dieser Wirtschaftseinheit bzw. Abrechnungseinheit; neu anlegen geht auch dort.
- Im Prozess **Jahresabschluss** beim Schritt **Betriebskosten abstimmen** mit **Aktion ausführen**. Das öffnet dieselbe Liste.

{{% callout style="warning" title="Die Abstimmung ist ein Stand" %}}
Ändert sich nach dem Berechnen etwas – eine Zuordnung, Kostenanteile, eine Abrechnung oder ein Storno –, bleibt die Abstimmung unverändert. Erst der neu berechnete Stand gilt für Bericht und Jahresabschluss.
{{% /callout %}}

## Reiter Kostensammler

![Betriebskostenabstimmung, Reiter Kostensammler](bka-kostensammler.png)

Eine Zeile je Kostensammler der Abrechnungseinheiten, Beträge brutto. Grundlage sind die bestätigten Zuordnungszeilen, nicht ganze Belege: Ein aufgeteilter Beleg zählt in jedem Zeitraum nur mit seinem Teil.

| Spalte | Bedeutung | Soll |
|--------|-----------|------|
| **Zugeordnet** | Bestätigte Zuordnungen auf diesen Kostensammler (brutto; **Zugeordnet netto** ist einblendbar). | entspricht den Rechnungen |
| **Davon direkt** | Einem Vertrag zugeordnet oder direkt auf ein Mietobjekt gebucht; diese Kosten gehen ohne Verteilung an Vertrag bzw. Mietobjekt. | – |
| **Weitergereicht** | Umlage über einen anderen Kostensammler: am abgebenden negativ, am empfangenden positiv. | Summe 0 |
| **Verteilt an Mieter** | Kostenanteile mit Vertrag (ohne Pauschale). | – |
| **Leerstand / Pauschale** | Kostenanteile ohne Vertrag oder mit Pauschalvertrag; diese Kosten trägt der Eigentümer. | – |
| **Davon Vorsteuer Gewerbe** | Bei Gewerbe mit Optionssatz 100 % werden Kostenanteile netto verteilt; diese Spalte rechnet sie auf brutto um. | – |
| **Nicht verteilt** | Zugeordnet + weitergereicht − direkt − Mieter − Leerstand − Vorsteuer Gewerbe. | 0 (Rundung bis 1 Cent je Kostenanteil) |
| **Aus anderen Zeiträumen** | Teil der Zuordnungen, deren Beleg außerhalb des Zeitraums datiert ist. | Information |

Darunter stehen vier Sammelzeilen:

- **Eigentümer, nicht umlagefähig:** Zuordnungen mit Ziel Wirtschaftseinheit, z. B. der Instandhaltungsanteil einer Hausmeisterrechnung.
- **In andere Zeiträume:** Teile von Belegen dieses Zeitraums, die Kostensammlern anderer Jahre zugeordnet sind.
- **Nicht oder nicht bestätigt zugeordnet:** offene und vorgeschlagene Belege der Wirtschaftseinheit im Zeitraum. Soll: 0.
- **Betriebskostenbuchungen ohne Wirtschaftseinheit:** betrifft das ganze Unternehmen, nicht nur diese Wirtschaftseinheit. Soll: 0.

## Reiter Abrechnung

Je Abrechnungseinheit eine Summenzeile, darunter je Abrechnungsergebnis (Vertrag oder Leerstand, Mietobjekt, Zeitraum) eine Zeile.

| Spalte | Bedeutung |
|--------|-----------|
| **Kosten Ergebnis** | Ist-Kosten des Abrechnungsergebnisses einschließlich direkter Kosten. |
| **Abgerechnet** | Ist-Kosten-Zeilen der gebuchten Abrechnungsrechnungen an den Mieter; bei Leerstand und Pauschale gibt es keine Rechnung. |
| **Umbuchung erwartet** | Betrag, den die Kostenumbuchung von der Wirtschaftseinheit auf das Mietobjekt buchen muss (nur bei abgerechneter Abrechnungseinheit). |
| **Umgebucht** | Tatsächlich gebuchte Soll-Kostenzeilen der Umbuchung am Mietobjekt. |
| **Differenz** | Bei Mietern: Kosten Ergebnis − abgerechnet; bei allen: erwartete − gebuchte Umbuchung. Soll: 0. |

Eine Abrechnungseinheit, die noch nicht abgerechnet ist, erscheint mit Hinweis; vor der Abrechnung ist das normal.

## Reiter Kontenprobe

Die Kontenprobe rechnet in gebuchten Beträgen, also so, wie die Kosten auf den Konten stehen: netto plus nicht abziehbare Vorsteuer. Sie erklärt, warum nach der Abrechnung noch Kosten an der Wirtschaftseinheit stehen:

**Gebucht an der Wirtschaftseinheit** − **Umgebucht** = **Rest an der Wirtschaftseinheit**

Der Rest muss durch den **Erwarteten Rest** erklärt sein:

| Position | |
|----------|---|
| Eigentümer, nicht umlagefähig | + |
| Nicht verteilt | + |
| Noch nicht umgebucht (Abrechnungseinheiten noch nicht abgerechnet) | + |
| In andere Zeiträume | + |
| Aus anderen Zeiträumen | − |
| Nicht zugeordnet | + |
| **= Erwarteter Rest** | |

- **Differenz** ist der Rundungsrest des Optionssatzes: Die Originalrechnungen wurden mit dem Mischsatz zum Rechnungsdatum gebucht, die Umbuchung mit dem Satz zum Abrechnungsdatum. Wenige Cent sind normal und nur Information.
- **Vorsteuer an der Wirtschaftseinheit** ist die gezogene Vorsteuer der Belege abzüglich der mit der Umbuchung entlasteten Vorsteuer. Sie gehört zu den Kosten, die an der Wirtschaftseinheit bleiben, und ist nur Information.

Vor der Abrechnung besteht der Rest typischerweise aus **Noch nicht umgebucht** und **Nicht verteilt** (z. B. Heizkosten ohne Messdienst-Import), die Differenz ist 0,00.

## Hinweise und was zu tun ist

![Betriebskostenabstimmung, Reiter Protokoll](bka-protokoll.png)

Im Bild ist die Abrechnung noch offen: Die Heizkosten sind ohne Messdienst-Import nicht verteilt, beide Abrechnungseinheiten sind noch nicht abgerechnet.

Hinweise sperren nichts; sie zeigen, wo die Abstimmung nicht aufgeht.

| Hinweis im Protokoll | Ursache | Was tun |
|----------------------|---------|---------|
| „… Beleg(e) des Zeitraums nicht oder nicht bestätigt zugeordnet“ | Offene oder vorgeschlagene Belege der Wirtschaftseinheit im Zeitraum. | In **Betriebskosten zuordnen** zuordnen und bestätigen. |
| „Kostensammler … nicht verteilt“ | Kostenanteile fehlen oder sind veraltet; bei Messdienst-Abrechnung fehlt der Import. | An der Abrechnungseinheit Kostenanteile bzw. Wertanteile neu berechnen; Messdienst-Ergebnisse importieren. |
| „Die Abrechnungseinheit … ist noch nicht abgerechnet“ | Die Abrechnung steht noch aus. | Abrechnen. Liegt die Abrechnung erst im Folgejahr, akzeptieren und im Jahresabschluss übersteuern. |
| „Abrechnungseinheit …: Differenz zwischen Abrechnungsergebnissen und Abrechnungsrechnungen bzw. Kostenumbuchungen“ | Abrechnungsrechnung im Entwurf oder storniert, Umbuchung fehlt. | Zeile mit Hinweis öffnen, Rechnung bzw. Buchung prüfen; ggf. Abrechnung stornieren und neu abrechnen. |
| „… Betriebskostenbuchung(en) des Zeitraums ohne Wirtschaftseinheit“ | Buchung auf einem Betriebskostenkonto ohne Wirtschaftseinheit (beim Buchen kam eine Warnung). | Buchung stornieren und mit Wirtschaftseinheit neu buchen. |

Kostensammler mit der Umlageregel **keine Umlage** erzeugen keinen Hinweis: Ihre Kosten bleiben bewusst beim Eigentümer.

## Sonderfälle

**Leistungszeitraum über den Jahreswechsel:** Eine Versicherung vom 01.10.2025 bis 30.09.2026 wird am 01.10.2025 mit 1.200,00 € gebucht. Mit **Nach Leistungszeitraum aufteilen** gehen rund 302 € an den Kostensammler 2025 und rund 898 € an den Kostensammler 2026. In der Abstimmung 2025 stehen die 898 € unter **In andere Zeiträume** und bleiben bis zur Abrechnung 2026 an der Wirtschaftseinheit; in der Abstimmung 2026 erscheinen sie unter **Aus anderen Zeiträumen**. Beide Kontenproben gehen auf. Die Abgrenzung zum 31.12. wird im Jahresabschluss gebucht, siehe [4.5 Jahresabschluss]({{% relref "/tryton-real-estate/rechnungswesen/abschluss" %}}).

**Heizkosten über einen Messdienst:** Bei externer Abrechnung gelten die importierten Abrechnungsergebnisse als Verteilung. Solange kein Import vorliegt, stehen die Heizkosten unter **Nicht verteilt**, siehe [7.10 Externe Abrechnung (BVED)]({{% relref "/tryton-real-estate/betriebskosten/externe-abrechnung" %}}).

**Direkt auf ein Mietobjekt gebuchte Kosten** erscheinen unter **Davon direkt**, werden nicht umgebucht und zählen nicht zu **Gebucht an der Wirtschaftseinheit**.

## Bericht drucken und ablegen

1. Die Abstimmung öffnen oder mehrere in der Liste markieren.
2. **Drucken › Betriebskostenabstimmung (de)** wählen.
3. Der Bericht (A4 quer) enthält je Abstimmung: Kopf mit Wirtschaftseinheit, Zeitraum, Abrechnungseinheiten, berechnet am/von und Prüfstatus; Tabelle Kostensammler mit Summe; Abrechnung und Umbuchung je Ergebnis; Kontenprobe; Protokoll. Mehrere Abstimmungen beginnen jeweils auf einer neuen Seite.

   ![Bericht Betriebskostenabstimmung, erste Seite](bka-bericht.png)

4. Das PDF zu den Jahresabschlussunterlagen der Wirtschaftseinheit legen. Bei übersteuerten Hinweisen kurz vermerken, warum sie akzeptiert wurden.

## Abstimmung im Jahresabschluss

Im Prozess **Jahresabschluss** am Geschäftsjahr heißt der Schritt **Betriebskosten abstimmen**; **Aktion ausführen** öffnet die Liste der Abstimmungen, siehe [4.5 Jahresabschluss]({{% relref "/tryton-real-estate/rechnungswesen/abschluss" %}}).

| Situation | Verhalten |
|-----------|-----------|
| Für jede Wirtschaftseinheit mit Abrechnungseinheiten, die im Geschäftsjahr enden, gibt es eine berechnete Abstimmung mit Prüfstatus **In Ordnung**. | Der Schritt wird automatisch erledigt (täglicher Lauf oder **Prüfen** am Prozess). |
| Eine Abstimmung fehlt oder hat **Hinweise**, z. B. weil die Betriebskostenabrechnung erst im Folgejahr erstellt wird. | Den Schritt von Hand **erledigen**: Es erscheint die Warnung „Die Erledigt-Bedingung des Schritts ist nicht erfüllt … Den Schritt trotzdem erledigen?“. Nach dem Bestätigen ist der Schritt erledigt, im **Ergebnis** steht „Von Hand erledigt, obwohl die Erledigt-Bedingung nicht erfüllt war.“ Bei Abbrechen bleibt er offen. |

Beim Übersteuern im Feld **Ergebnis** den Grund ergänzen, z. B. „Abrechnung 2025 erfolgt im Juni 2026“.
