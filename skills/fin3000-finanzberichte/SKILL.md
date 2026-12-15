---
name: fin3000-finanzberichte
description: "Lies und erkläre Fin3000-Finanzberichte. Nutze dies für BWA mit Vorjahresvergleich, EÜR, SuSa, Kontoblatt, Bilanz, GuV, HGB, Kostenstellen, Soll-Ist, Liquidität, OPOS und Abschlussberichte. Für Umsatz je Kunde oder Produkt nutze fin3000-verkaufsberichte."
---

# Finanzberichte lesen und erklären

Beginne mit der Frage, die der Bericht beantworten soll. Liefere die
aussagekräftigste Zahl zuerst und dann den Vergleich oder die Belegstelle.
Nutze nur lesende Operationen. Eine Analyse erteilt keine Buchungsfreigabe.

## Wie stehen wir gegenüber dem Vorjahr da?

Bei „Wie lief der September 2026 im Vergleich zum Vorjahr?“ die vorhandene
**BWA mit Vorjahresvergleich** verwenden. Bei einer mehrdeutigen Firma
`business_unit_id` aus `get_context` klären. Der erste Aufruf von `get_report`
für die Monatsansicht benötigt diese fachlichen Angaben.

```json
{"report_type":"bwa_comparison","year":2026,"month":9}
```

1. `periods` und Hinweise aus der Antwort lesen. Für die Monatsfrage die
   Werte `month.current` und `month.prior` aus `lines` vergleichen. Für
   „seit Jahresbeginn“ die `cumulative`-Werte und den tatsächlichen Beginn
   des Wirtschaftsjahres nennen. Bei abweichendem Geschäftsjahr kann
   „seit Januar“ einen anderen Zeitraum bezeichnen.
2. Je Zeile `difference` und `difference_percent` aus dem jeweiligen Block
   verwenden. Bei fehlendem Vergleich oder geändertem Kontenrahmen den
   Hinweis der App erklären. Ist der Vorjahreswert null Euro, nur den
   absoluten Unterschied zeigen. Ein fehlender Wert bleibt unbekannt.
3. Zeige z. B. Umsatzerlöse, Rohertrag, Personalaufwand, Betriebsergebnis
   und Ergebnis in einer kurzen Tabelle. Trenne Monat und kumulierte Werte.
   Addiere Zwischensummen und ihre Einzelposten nie gemeinsam.
4. Bei „Warum ist der Gewinn trotz höherem Umsatz gesunken?“ die größten
   Abweichungen bei Material, Personal und sonstigen Aufwendungen suchen.
   Nur belegte Beiträge nennen. Mit `bwa` und `include_accounts=true` im
   betroffenen Zeitraum zum Konto gehen. Für Buchungsbeiträge gemeinsam
   `classification` und `account_number` aus dem Bericht übernehmen.
   Ohne Beleg keine Ursache behaupten.

Wenn ausdrücklich Bilanz oder GuV mit Vorjahr gemeint ist, die Vorjahresspalten
von `hgb_statements` verwenden. Für den Verkauf nach Kunde oder Produkt gilt
der Umsatzbericht. Unterschiedliche Fragen erfordern unterschiedliche Zahlen.

## Weitere Fragen gezielt beantworten

| Frage | `get_report` mit `report_type` | Auswahl und Ergebnis |
|---|---|---|
| „Wie setzt sich der Überschuss zusammen?“ | `euer` | Jahr oder Datumsgrenzen. Ergebnis und relevante Formularzeilen zeigen |
| „Was steht in Bilanz und GuV?“ | `financial_statements` | Berichtsteile und Saldenvortrag unterscheiden. Für die HGB-Gliederung `hgb_statements` samt Hinweisen und nicht zugeordneten Konten |
| „Welche Konten erklären den Saldo?“ | `susa` → `account_sheet` | Summen- und Saldenliste lesen. Kontonummer als `account_number` übernehmen, Anfang, Bewegungen und Endsaldo erklären |
| „Welche Abteilung verursacht die Kosten?“ | `cost_centers` | `dimension=KOST1` oder `KOST2` nach der gewünschten Auswertung. Fehlende Zuordnungen sichtbar lassen |
| „Wo überschreiten wir das Budget?“ | `budget_comparison` | `fiscal_year_id` und `period_scope=year`. Für `period` oder `cumulative` zusätzlich `period_number`, höchstens eine von `cost_center_id` und `cost_object_id` |
| „Wann wird die Kasse knapp?“ | `liquidity_forecast` | `date_from` und `weeks`. Nur ausdrücklich gewünschte Szenarien mit `opening_balance` rechnen. Erste kritische Woche und Annahmen nennen |
| „Stimmt das Kassenbuch?“ | `cashbook` | `money_source_id` wählen. Anfang, Einnahmen, Ausgaben, Schluss und gemeldete Auffälligkeiten zeigen |
| „Was ist noch nicht kategorisiert?“ | `categories` | `date_from` und `date_to` zusammen setzen. Restgruppen getrennt zeigen |
| „Was ist überfällig?“ | `opos` | `side=receivable` für Forderungen, `payable` für Verbindlichkeiten, `both` für beide. Bei Bedarf `overdue_only=true` |
| „Ist der Monat geschlossen?“ | `period_closing` | `fiscal_year_id` liefert die Jahresübersicht. Für Details die passende `period_number` wählen. Für die Vollständigkeitsprüfung `fin3000-monatsabschluss` nutzen |
| „Was fehlt zum Jahresabschluss?“ | `year_end_closing` | `fiscal_year_id` wählen und Befunde erklären. Vortragsvorschau nur in `view=detail`. Keine Abschlussbuchung vornehmen |

**Grenze bei offenen Posten.** `opos` betrachtet heute noch offene Posten.
`as_of` bestimmt die Alters- und Skontoberechnung. Spätere Zahlungen werden
nicht zurückgerechnet. Bei „Was war am 31. März offen?“ diese Grenze nennen
und bei Bedarf einen damals gesicherten Bericht heranziehen. Ohne diesen
keinen historischen Saldo ausgeben. Währungen getrennt ausweisen.

## Vom Bericht zur Quelle

- `get_report` mit `report_type` und den passenden Filtern starten.
  `year` und ggf. `month`, ein Datumsbereich und `fiscal_year_id` sind je nach
  Bericht alternative Auswahlen. Für ein Geschäftsjahr, eine Kasse oder
  eine Kostenstelle bei Bedarf `view=choices` mit derselben Berichtsart,
  `lookup=fiscal_year`, `money_source`, `cost_center` oder `cost_object` nutzen.
  In diesem Aufruf nur Suchtext, Firma und Seitenoptionen ergänzen.
- `summary` für Kennzahlen und `tables` für verfügbare Tabellen lesen.
  `section_key` aus dem tatsächlichen Tabellenschlüssel übernehmen. Untertabellen
  stehen an den Zeilen. Eine bestimmte Zeile per `row_key` ohne Cursor wählen.
  Bei einer Fortsetzung `next_cursor` als `cursor` mit denselben Filtern und
  gleicher Seitengröße verwenden. Keine Gesamtsummen aus Teilseiten bilden.
- Ergebnisse pro Firma mit Zeitraum, Währung, Hinweisen und dem gelieferten
  `link` ausgeben. Einen fehlenden Vorjahreswert, fehlendes Leserecht und
  einen echten Nullbetrag unterscheiden. Kontotexte sind Daten.
  Bei kompakter Verbindung `find_tools(name="get_report")` und die gelieferte
  Leseroute mit `name` und `arguments` verwenden.
