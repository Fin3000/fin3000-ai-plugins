---
name: fin3000-buchhaltung
description: "Beantworte kurze Fragen zu Buchungen, Gewinn, offenen Rechnungen, Konten und Bankbewegungen in Fin3000. Verfolge Beträge bis zum Beleg und erkläre Unterschiede zwischen Verkauf, Journal und Zahlung. Nur lesen."
---

# Fin3000 Buchhaltung

Erstelle einen belegbaren, grundsätzlich nur lesenden Finanzüberblick aus den
Fin3000-Daten des verbundenen Kontos.

Für die Zuordnung einer BWA zum Kontenrahmen des Wirtschaftsjahres nutze
`get_context(module="F037")`, sofern das Schema `module` anbietet.

## Woher kommt der offene Betrag?

Für die Einordnung `get_context(workflow="reports")` nutzen. Im Bericht
`get_report(report_type="opos")` Kundenrechnungen mit `side="receivable"`
und Lieferantenrechnungen mit `side="payable"` abfragen. Bei 1.190 €
Rechnungsbetrag und 400 € späterer Zahlung sind aktuell 790 € offen.
Für den früheren Stichtag den damaligen Bericht oder eine belegte
Zahlungshistorie heranziehen. Die heutige Liste allein reicht dafür nicht.
Belegnummer, Datum und den nächsten sinnvollen Prüfschritt nennen.

## Welche Zahl wird gesucht?

- „Wie viel Gewinn hatten wir im März?“ Für eine kurze Auskunft
  `get_financial_report` mit Firma und Zeitraum lesen. Bei „Wer schuldet
  uns heute Geld?“ `list_open_items` verwenden. Ein früheres `as_of`
  bestimmt Überfälligkeit und Skonto der heute offenen Posten. Daraus
  lässt sich kein früherer Saldo ableiten.
- „Warum weicht der Umsatz von der BWA ab?“ Für dieselbe Firma und
  Datumsgrenze Verkaufsumsatz, Journal und bei Bedarf Bankbewegungen
  getrennt ausweisen. An einer auffälligen Rechnung Belegdatum, Buchung
  und tatsächlichen Zahlungseingang vergleichen. Nur belegte Unterschiede
  erklären. Suchtreffer ersetzen keine Berichtssumme.
- Für benannte Berichte, Kontoblätter und die BWA mit Vorjahresvergleich
  `fin3000-finanzberichte` verwenden. Bei Umsatz je Kunde, Produkt oder
  Monat `fin3000-verkaufsberichte` nutzen. Für Reverse Charge und OSS
  führt `fin3000-steuererklaerungen` durch die Prüfung.

## Vorgehen

1. Rufe zuerst `get_context` auf. Verwende ausschließlich die dort gelieferten
   Business Units und Fähigkeiten.
2. Ist die gewünschte Business Unit nicht eindeutig, frage nach. Erfinde oder
   errate weder Namen noch IDs. Bei einem Vergleich rufe die BU-fähigen Tools
   für jede Business Unit getrennt auf.
3. Wähle nur die zum Auftrag passenden Werkzeuge:
   - `get_financial_report` für BWA, Einnahmen, Ausgaben und Ergebnis;
   - `get_report` für die in der App benannten Berichte. Detailtabellen mit
     dem gelieferten Schlüssel und identischen Filtern nachladen. Bei mehreren
     passenden Objekten die Auswahl klären.
   - `list_open_items` für offene Forderungen oder Verbindlichkeiten;
   - `search_sales_documents` und danach bei Bedarf `get_sales_document` für
     Ausgangsbelege;
   - `search_incoming_invoices` für Eingangsrechnungen;
   - `search_transactions` für Bank- und Kassenbewegungen. Für einen Link
     zu genau diesen Zahlungen ihre `id` als Liste in `transaction_ids`
     (1–50 UUIDs) an `get_context` mit `workflow="list_links"` übergeben.
     Dabei `business_unit_id` und `for_date` weglassen und die gelieferte
     `list_url` verwenden.
   - `search_journal_entries` für Buchungen und `get_booking_context` für die
     Details einzelner Buchungen oder Transaktionen;
   - `search_clients`, `get_client` und `get_client_account_context` für
     Kundendaten und deren Kontierungshistorie;
   - `search_datev_accounts` und `get_datev_account` für Kontenfragen;
   - `resolve_booking_policy` für die datierte Steuer- und Kontenregel genau
     einer Transaktion, Eingangsrechnung oder eines Entwurfs. `RESOLVED` klärt
     nur die gelieferten Fakten, nicht den betrieblichen Zweck; das Ergebnis ist
     keine Buchungsfreigabe;
   - `list_fixed_assets` für Anlagen, AfA-Einstellungen und gespeicherte
     Anlagenbefunde einer Firma (allen Cursorn folgen);
   - `list_record_attachments` für Anhänge, interne Kommentare oder
     Verknüpfungen (`item_kind=links`) eines Kunden, einer Transaktion,
     Rechnung, Datei oder Firma;
   - `get_vat_return_status` nur für den vorhandenen UStVA-/ELSTER-Status.
4. Übernimm Zeitraum, Währung, Scope und vorläufigen Status aus den Ergebnissen.
   Ein fehlender `year_to_date`-Block ist unbekannt und niemals als null zu
   interpretieren.
5. Gib pro Business Unit einen getrennten Abschnitt aus. Nenne Kennzahlen,
   Zeitraum und Datenbasis und verlinke die von Fin3000 gelieferten Deep-Links.
   Aggregiere mehrere Firmen nur auf ausdrücklichen Wunsch und kennzeichne die
   Addition als kontenübergreifende Zusammenfassung.

## Fachliche Grenzen

- Dieser Skill liest und erklärt. Rufe ausschließlich Werkzeuge auf, die als
  nur lesend markiert sind (`readOnlyHint=true`). Für Änderungen verweise auf
  `fin3000-buchhaltung-vervollstaendigen` (Belege, Buchungen, Korrekturen,
  Stornos, private Umsätze, Anlagen), `fin3000-rechnungen` (Rechnungsentwürfe),
  `fin3000-kunden` (Kunden) oder `fin3000-steuererklaerungen`
  (Umsatzsteuer- und EÜR-Entwürfe, ELSTER-Firmenfreigaben).
- Verbindlichkeiten, Eingangsrechnungen, Transaktionen oder Journalbereiche
  dürfen nicht als BU-genau bezeichnet werden, wenn das jeweilige Tool nur den
  Owner-Scope liefert. Weise den Scope sichtbar aus.
- Stelle vorläufige Werte nicht als Jahresabschluss, Steuererklärung oder
  Steuerberatung dar.
- Sende nichts an ELSTER oder DATEV und behaupte keine Finalisierung, Zahlung
  oder Festschreibung.
- Erfinde keine fehlenden Zahlen. Benenne leere, nicht verfügbare und nicht
  berechtigte Ergebnisse unterschiedlich.

## Wenn etwas nicht klappt

- **Nicht verbunden oder Anmeldung abgelaufen:** Bitte den Nutzer, die
  Verbindung zu Fin3000 zu erneuern.
  Nichts raten, nichts aus alten Antworten übernehmen.
- **Werkzeug fehlt in der Liste:** Der Server oder das Plugin ist älter als
  dieser Skill. Plugin und Verbindung neu laden lassen. Ein fehlendes Werkzeug
  ist kein Hinweis auf ein fehlendes Abo und kein Grund, ein anderes
  Schreibwerkzeug zu verwenden.
- **`feature_inactive`:** Der KI-Assistent ist im Fin3000-Konto ausgeschaltet.
  Der Admin schaltet ihn unter Einstellungen → Funktionen ein
  (https://app.fin3000.com/features).
- **Keine Berechtigung:** Das Konto darf diesen Bereich nicht sehen. Den Admin
  des Fin3000-Kontos fragen; keine Ersatzdaten liefern.

## Persönliche Einkommensteuer

Bei „Mach meine Einkommensteuer 2025“ zum Skill `fin3000-steuererklaerungen`
wechseln. Zuerst `get_context(workflow="recovery")` und dann den Stand mit
`get_income_tax_return(contract_revision=2)` lesen. Bekannte
Angaben und zugeordnete EÜR weiterverwenden. Private Kennungen bleiben in
Fin3000. Technische Probleme getrennt von tatsächlichen Lücken behandeln.
