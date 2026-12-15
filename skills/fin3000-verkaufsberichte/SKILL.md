---
name: fin3000-verkaufsberichte
description: "Analysiere den Fin3000-Umsatzbericht nach Kunden, Produkten, Belegen und Zeiträumen. Nutze ihn für Top-Kunden, Absatz, Skonto, Umsatztrends und Vorjahresvergleiche im Verkauf. Die BWA mit Vorjahr gehört zu fin3000-finanzberichte."
---

# Verkaufsumsatz untersuchen

Verwende den lesenden Verkaufsbericht für „Was haben wir verkauft?“.
Bei „Was kam auf dem Konto an?“ geht es um Zahlungsbewegungen. Für
das gebuchte Ergebnis, die BWA und den Vergleich der Betriebskosten
`fin3000-finanzberichte` verwenden. Keine Buchung oder Mail auslösen.

## Vom Umsatz zur einzelnen Rechnung

1. Firma und Zeitraum aus der Frage übernehmen. Bei mehreren Firmen
   `business_unit_id` anhand von `get_context` klären. Für die Frage nach
   einem Kunden mit `search_clients(kind=customer)` die passende `client_id`
   ermitteln. Namen mit mehreren Treffern auflösen.
2. „Wie oft haben wir Produkt X verkauft?“ Zuerst mit `get_report` und
   `report_type=sales_revenue`, `view=choices`, `lookup=product` und `query`
   im Produktkatalog suchen. Den gewählten Treffer als `product_id` für
   die Auswertung übernehmen. Fehlender Zugriff, unbekannter Name und
   ein vorhandenes Produkt ohne Verkäufe sind unterschiedliche Ergebnisse.
3. `get_report` mit `report_type=sales_revenue`, der gewählten Firma und
   den angefragten Filtern aufrufen. Bei einer kompakten Verbindung über
   `find_tools(name="get_report")` die Leseroute ermitteln und `name` sowie
   `arguments` übergeben. Für „alle Jahre“ `period_mode=all` ohne Datum wählen.
4. Aus `summary` Nettoerlös, Beleganzahl und bei Bedarf den Durchschnitt
   je Beleg entnehmen. `tables` zeigt, welche Aufschlüsselungen verfügbar
   sind. Dieselbe Auswahl mit einem zurückgegebenen `section_key` nachladen.

| Frage | Tabelle und Auswertung |
|---|---|
| „Wie lief das letzte Quartal Monat für Monat?“ | `periods` mit `group_by=month`. Weitere Auflösungen sind `day`, `quarter` und `year` |
| „Wer sind unsere Top-Kunden?“ | `clients` für die gelieferte Rangliste. Die angezeigte Anzahl mit `clientGroupCount` vergleichen |
| „Welches Produkt verkauft sich am besten?“ | `products` oder `productGroups`. Bei Bedarf klären, ob Menge oder Nettoerlös gemeint ist. Mengen nach Einheit trennen |
| „Welche Rechnung erklärt den Ausschlag?“ | `documents` mit `document_ordering=-revenue` für die höchsten Erlöse oder `-date` für die neuesten Belege. Bei Bedarf `get_sales_document` mit bestätigter Beleg-ID lesen |

Für „Zeig mir den Umsatz im dritten Quartal 2026 nach Monaten“ passt
dieser fachliche Teil des Aufrufs. Einen verlangten Kunden oder ein Produkt
als Filter ergänzen.

```json
{"report_type":"sales_revenue","date_from":"2026-07-01","date_to":"2026-09-30","group_by":"month"}
```

## Vergleichen und erklären

- „Wie viel mehr haben wir an diesen Kunden verkauft als im Vorjahr?“
  Für die beiden vergleichbaren Zeiträume denselben Kunden-, Produkt- und
  Firmenfilter nutzen. Ein angebrochenes Quartal nur mit dem entsprechenden
  Vorjahresabschnitt vergleichen, sofern kein anderer Vergleich verlangt ist.
  Zeitraum und Basis jeweils offenlegen. Differenz aus den gelieferten
  Netto-Gesamterlösen bilden. Bei null oder fehlender Vergleichsbasis
  keine prozentuale Veränderung erfinden.
- Die Rangliste liefert je höchstens zehn Kunden- und Produktgruppen.
  `clientGroupCount` und `productGroupCount` zählen alle Treffer. Auch
  eine größere Seite der Belegliste erweitert diese Ranglisten nicht.
  Für einen Kunden außerhalb der Top Ten gezielt mit `client_id` filtern.
  Für die vollständige Belegliste `next_cursor` als `cursor` mit identischen
  Argumenten und derselben Seitengröße weiterreichen.
- Weichen die Summen ab, zuerst Filter, Gruppenanzahl und Vollständigkeit
  prüfen. Produktzeilen stehen vor Skonto. Die Erlöse je Kunde und Beleg
  enthalten den Abzug bereits. Den Skontobetrag aus `totals.cashDiscountNet`
  einmal zur Überleitung zeigen. Ein Verkaufsbeleg beweist keinen
  Zahlungseingang.
- Mit einer kurzen Antwort beginnen. Beispielsweise den Nettoerlös, die
  Veränderung und den Kunden mit dem größten belegten Beitrag nennen.
  Dann Zeitraum, Währung und den tatsächlichen Berichtslink ergänzen.
  Hinweise zu fehlenden Daten und eingeschränkter Sicht weitergeben.
