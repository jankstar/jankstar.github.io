---
title: "7.2 Kostensammler"
description: "Kostensammler in Tryton: Kosten je Kostenart und Abrechnungseinheit, Umlageregel, Leerstand, Mietobjekte, Bemessungen, Kostenverteilung und Fehler bei fehlenden Messwerten."
weight: 20
---

{{% callout style="info" %}}
Diese Seite ist noch nicht vollständig und wird ergänzt.
{{% /callout %}}

Menü **Immobilien › Betriebskosten › Kostensammler**. Ein **Kostensammler** sammelt die Kosten einer **Kostenart** (z. B. Grundsteuer, Müllabfuhr, Hausmeister) innerhalb einer [7.1 Abrechnungseinheit]({{% relref "/tryton-real-estate/betriebskosten/abrechnungseinheit" %}}) und legt fest, wie sie auf die Mietobjekte umgelegt werden. Die Ist-Kosten kommen aus den bestätigten Zuordnungen der Betriebskostenbelege, siehe [7.3 Betriebskosten zuordnen]({{% relref "/tryton-real-estate/betriebskosten/zuordnen" %}}).

## Liste der Kostensammler

![Kostensammler, Liste](ks-liste.png)

Oben werden **Gesellschaft** und optional **Wirtschaftseinheit** gewählt. Die Liste zeigt je Kostensammler Wirtschaftseinheit, **Abrechnungseinheit**, **Startdatum**, **Name**, **Status**, **Kostenart**, **Umlageregel** und **Bemessungstyp**. Rot hinterlegt sind Kostensammler, bei denen die Kostenverteilung einen **Fehler** hat (siehe [Fehler in der Kostenverteilung](#fehler-in-der-kostenverteilung)).

## Kostensammler bearbeiten

Im Kopf stehen **Aktiv**, **Reihenfolge**, **Name**, **Status** (wie die Abrechnungseinheit) und **Unterstatus** (Stand der Kostenverteilung). Die Kostenverteilung wird an der Abrechnungseinheit mit **Kostenanteile berechnen** erzeugt.

### Reiter Detail

![Kostensammler, Reiter Detail](ks-detail.png)

| Feld | Bedeutung |
|------|-----------|
| **Abrechnungseinheit**, **Startdatum**, **Endedatum**, **Kostenart** | Zuordnung und Zeitraum |
| **Umlageregel** | wie die Kosten verteilt werden, siehe Tabelle unten |
| **Umlage bei Leerstand** | **Umlage auf Eigentümer**: Leerstandsanteile trägt der Eigentümer; **Keine Umlage (alle Kosten trägt der Mieter)**: die Kosten werden nur auf vermietete Objekte verteilt |
| **Bemessungstyp** | bei Umlage nach Bemessung, z. B. Wohn/Nutzfläche |
| **Plankosten brutto/netto** | geplante Kosten |
| **Ist-Kosten brutto/netto** | Summe der bestätigten Zuordnungen |
| **… aus Verweisen** | Plan- und Ist-Kosten anderer Kostensammler, die mit **Umlage über Kostensammler** auf diesen verweisen und hier mit verteilt werden |
| **Gesamtwert**, **Gesamtzeit (Tage)** | Summe der Bemessungswerte und Länge des Zeitraums, Nenner der Verteilung |
| **Vorgänger** | Kostensammler des Vorzeitraums |
| **Heizkostenabrechnung** | **Keine Anwendung**, **Zentrale Heizungsanlage** oder **Zentrale Warmwasseranlage** (Aufteilung nach HeizkostenV) |
| **BVED-Kostenartenschlüssel**, **BVED Brennstoffdaten (B-Satz)** | für die [7.10 Externe Abrechnung (BVED)]({{% relref "/tryton-real-estate/betriebskosten/externe-abrechnung" %}}) |

Umlageregeln:

| Umlageregel | Verteilung |
|-------------|------------|
| **Umlage nach Bemessung** | nach einem Bemessungstyp, z. B. Wohn/Nutzfläche |
| **Umlage nach Verbrauch** | nach Zählerständen bzw. Messwerten |
| **Umlage per Mietobjekt** | zu gleichen Teilen je Mietobjekt |
| **Umlage durch externe Abrechnung** | Ergebnis eines Messdienstes, z. B. Heizkosten |
| **Umlage über Kostensammler** | keine eigene Verteilung; die Kosten gehen an den Referenz-Kostensammler und werden dort mit verteilt |
| **keine Umlage** | die Kosten bleiben beim Eigentümer |

Unten zeigt die Tabelle **Kostenverteilung** je Mietobjekt bzw. Vertrag und Zeitraum den **Zeitanteil** (Tage), **Anteil (Wert)**, **Verbrauch (Anteil)**, **Plankosten** und **aktuelle Kosten**.

### Reiter Mietobjekte

![Kostensammler, Reiter Mietobjekte](ks-mietobjekte.png)

**Reg-Ex Objekt** ist ein regulärer Ausdruck auf den Namen der Mietobjekte, z. B. `Wohnung|Einzelhandel` für alle Wohnungen und Einzelhandelsflächen. Die Tabelle **Objekte** zeigt die damit gefundenen Mietobjekte, darunter die **Kostenverteilung** und die **Betriebskostenzuordnungen** dieses Kostensammlers.

### Reiter Bemessungen

![Kostensammler, Reiter Bemessungen](ks-bemessungen.png)

Die Bemessungen der Mietobjekte (**von**, **Bemessungstyp**, **Wert**, **Symbol**), die in die Verteilung eingehen; ihre Summe ist der **Gesamtwert**. Die Bemessungen selbst werden an den Mietobjekten gepflegt, siehe [5.3 Mietobjekte]({{% relref "/tryton-real-estate/stammdaten/mietobjekt" %}}).

Der Reiter **CO2 Kosten** gehört zur Aufteilung nach CO2KostAufG, siehe [7.5 CO₂-Kosten]({{% relref "/tryton-real-estate/betriebskosten/co2-kosten" %}}).

## Fehler in der Kostenverteilung

![Kostenverteilung mit Status Fehler](ks-fehler.png)

Kann eine Zeile der Kostenverteilung nicht berechnet werden, erhält sie den Status **Fehler** mit einer **Fehlermeldung**; der Kostensammler wird in der Liste rot hinterlegt. Im Bild fehlt bei **Umlage nach Verbrauch** der Messwert für den Endverbrauch eines Mietobjekts zum Ende des Zeitraums („Messwert … nicht ermittelt“). Abhilfe: den Zählerstand erfassen, siehe [5.5 Zähler und Messbelege]({{% relref "/tryton-real-estate/stammdaten/zaehler" %}}), und an der Abrechnungseinheit erneut **Kostenanteile berechnen**. Solange eine Zeile fehlerhaft ist, lässt sich die Abrechnungseinheit nicht auf **fertig zur Abrechnung** setzen.

Status der Kostenverteilung (**Unterstatus**): **Vorbereitung**, **Ausgewählt**, **geschätzte Aufteilung**, **Ist Aufteilung**, **Keine Umlage** und **Fehler**.
