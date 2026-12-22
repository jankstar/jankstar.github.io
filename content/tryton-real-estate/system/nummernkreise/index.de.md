---
title: "2.4 Nummernkreise"
description: "Nummernkreise in Tryton: Nummernkreise des Immobilien-Moduls (Anpassungslauf, Modernisierung, Prüfvorgang) und strikte Nummernkreise für Buchhaltung und Rechnungen."
weight: 35
---

## Nummernkreise

Nummernkreise vergeben die Nummern für Belege, Vorgänge und Stammdaten aller Module.

![Verwaltung, Nummernkreise](nummernkreise.png)

Normale Nummernkreise stehen unter **Verwaltung › Nummernkreise › Nummernkreise**. Neben denen der Tryton-Module (Partei, Lieferungen, Einkauf, Verkauf, Zahlungslauf usw.) liefert das Immobilien-Modul eigene Nummernkreise aus und stellt sie ein:

| Nummernkreis | Präfix | Beispiel |
|--------------|--------|----------|
| Anpassungslauf | `AL-${year}-` | AL-2026-0001, siehe [6.7 Mietanpassungen]({{% relref "/tryton-real-estate/vertraege/mietanpassungen" %}}) |
| Modernisierung | `MOD-${year}-` | MOD-2026-0001, siehe [6.7.4 Modernisierung]({{% relref "/tryton-real-estate/vertraege/mietanpassungen/modernisierung" %}}) |
| Prüfvorgang | `PR-${year}-` | PR-2026-0001, siehe [8.2 Prüfungen durchführen]({{% relref "/tryton-real-estate/instandhaltung/pruefungen" %}}) |

`${year}` wird durch das aktuelle Jahr ersetzt, die laufende Nummer ist vierstellig mit Vornullen. Präfix und Länge lassen sich bei Bedarf anpassen.

## Strikte Nummernkreise

![Verwaltung, Strikte Nummernkreise](strikte-nummernkreise-2025.png)

Für die Buchhaltung werden **strikte Nummernkreise** benötigt: Sie vergeben fortlaufende Nummern ohne Lücken, wie es für Buchungssätze und Rechnungen vorgeschrieben ist. Sie stehen unter **Verwaltung › Nummernkreise › Strikte Nummernkreise**; normale Nummernkreise unter **Nummernkreise**, die Arten unter **Typen**.

Typisch ist je Geschäftsjahr ein strikter Nummernkreis für:

| Nummernkreis | Nummernkreistyp |
|--------------|-----------------|
| Buchungssatz | Buchungssatz |
| Lieferantenrechnung | Rechnung |
| Kundenrechnung | Rechnung |
| Lieferantenrechnung Storno | Rechnung |
| Kundenrechnung Storno | Rechnung |

Im Bild tragen die Namen das Geschäftsjahr und eine laufende Nummer (2025/1 … 2025/5, 2026/1 … 2026/5), alle mit Typ **Inkrementell**. Der Name muss den Namen des Geschäftsjahrs vollständig enthalten (z. B. „2025“, nicht „25“): Bei der **Jahresübernahme** kopiert Tryton die Nummernkreise und ersetzt im Namen den Namen des Vorjahrs durch den des Folgejahrs – aus „2025/1 - Buchungssatz“ wird so automatisch „2026/1 - Buchungssatz“. Das Präfix wird dabei nicht angepasst, siehe [4.5 Jahresabschluss]({{% relref "/tryton-real-estate/rechnungswesen/abschluss" %}}).

![Strikter Nummernkreis Buchungssatz](strikter-nummernkreis-2025.png)

Ein strikter Nummernkreis hat:

- **Name Nummernkreis** und **Nummernkreistyp** (z. B. Buchungssatz oder Rechnung), **Aktiv**. Der Name ist übersetzbar (Symbol rechts im Feld), siehe den Hinweis unten;
- **Unternehmen:** Jeder Nummernkreis wird einem Unternehmen (Gesellschaft) zugeordnet; bei mehreren Gesellschaften hat jede ihre eigenen Nummernkreise;
- **Präfix** und **Suffix**, z. B. Präfix 251 für Jahr 25, Nummernkreis 1;
- **Typ** (Inkrementell), **Feste Länge (Vornullen)**, **Schrittweite** und **Nächste Nummer**;
- **Vorschau** der nächsten Nummer aus Präfix und Nummer, im Bild 25101054 (Präfix 251, Nummer 1054 fünfstellig).

{{% callout style="warning" title="Name in allen Sprachen pflegen" %}}
Der **Name Nummernkreis** wird je Sprache gespeichert. Über das Übersetzungssymbol rechts im Feld öffnet sich die Liste der Sprachen; dort stehen nach der Einrichtung oft noch englische oder ältere Bezeichnungen ohne Geschäftsjahr. Die **Jahresübernahme** ersetzt das Geschäftsjahr in jeder Sprache einzeln. Deshalb muss der Name in **jeder** Sprache den Namen des Geschäftsjahrs vollständig enthalten, z. B. Deutsch „2025/1 - Buchungssatz“ und Englisch „2025/1 - Account Move“. Sonst erhält der Nummernkreis des Folgejahrs in dieser Sprache wieder den alten Namen.
{{% /callout %}}

Die strikten Nummernkreise für die Buchhaltung werden im Geschäftsjahr zugeordnet, siehe [2.5.1 Rechnungswesen]({{% relref "/tryton-real-estate/system/einstellungen/rechnungswesen" %}}).
