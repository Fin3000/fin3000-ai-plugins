---
name: fin3000-monatsabschluss
description: "Prüfe in Fin3000, ob ein Monat vollständig gebucht ist. Zeige fehlende Belege, offene Posten, Periodenstatus, UStVA-Stand und vorläufige BWA als Checkliste. Nur lesen. Für die Erledigung nutze fin3000-buchhaltung-vervollstaendigen."
---

# Fin3000 Monatsabschluss vorbereiten (nur prüfen)

Erstelle eine lesende, nachvollziehbare Checkliste zur Vorbereitung eines
Monatsabschlusses. Der Skill schließt keine Periode und nimmt keine
Steuerübermittlung vor.

Für die Abgrenzung von Lücken im Kontoauszug und offenen Buchungen nutze
`get_context(module="F028")`, sofern das Schema `module` anbietet.

## Welche Belege fehlen trotz Buchung?

Bei Bedarf `get_context(workflow="bookkeeping")` lesen. Zeige je Konto den
letzten abgedeckten Tag und getrennt davon offene Einzelnachweise. Endet
der Kartenimport am 26. Mai, bleiben 27.–31. Mai ungeprüft. Ein bereits
gebuchter Einkauf über 119 € kann trotzdem eine Händlerrechnung erfordern.
Auch Zahlungen mit Anhang einbeziehen. Ein Kartenbon allein belegt die
Lieferung nicht. Ist die Zuordnung unklar, die Zahlung einzeln über
`get_booking_context(transaction_ids=[Zahlungs-ID])` lesen. Die ID mit
`selected_targets` abgleichen und den Anhang in `accounting_documents`
prüfen. Bei fehlendem Zugriff gezielt nach der Rechnung fragen.
Bei einer belegten Umbuchung keine zweite Rechnung anfordern. Bei
`cashbook` Anfang plus Eingänge minus Ausgänge mit Schlussbestand und
dem zugehörigen Kontenblatt abstimmen. Die Antwort mit der Differenz aus
Kassenbuchsaldo minus Kontosaldo beginnen. Liegt sie über oder unter null,
den höheren Bestand und den Unterschied nennen. Die datierten Einträge
in Kassenbuch und Kontenblatt vergleichen und die Ursache mit beiden
Fundstellen belegen. Die Klärung bleibt beim Nutzer.

## Was bedeutet „fertig“?

- „Ist der März vollständig?“ verlangt die Prüfung unten. „Ist der März
  schon geschlossen?“ verlangt den vorhandenen Periodenstatus. Für Letzteres
  das Geschäftsjahr über `get_report(report_type=period_closing, view=choices, lookup=fiscal_year)`
  ermitteln. Dann `report_type=period_closing` mit `fiscal_year_id` und
  passender `period_number` lesen. Bei abweichendem Geschäftsjahr die
  Periode anhand der tatsächlichen Daten zuordnen.
- „Mach die Buchhaltung für März“ ist ein Ausführungsauftrag für
  `fin3000-buchhaltung-vervollstaendigen`. Eine Prüfung startet weder diesen
  Lauf noch einen Kontoabruf oder die Festschreibung.

## Vorgehen

1. Rufe `get_context` auf. Ermittle den gewünschten Monat und, soweit für das
   jeweilige Werkzeug unterstützt, die Business Unit. Frage nach, wenn Monat
   oder Firma mehrdeutig ist.
2. Verwende für Monatswerte den ersten bis letzten Kalendertag. Weise
   offene Posten als aktuellen Bestand aus. `as_of` im OPOS-Bericht
   beeinflusst Überfälligkeit und Skonto. Später bezahlte Rechnungen
   fehlen darin. Für einen damaligen Saldo einen zum Monatsende gesicherten
   Bericht heranziehen, falls vorhanden.
3. Prüfe nur die für den Auftrag verfügbaren Bereiche:
   - `get_bookkeeping_status` und danach `check_bookkeeping` für dieselbe Firma
     und denselben Zeitraum. Das ist die native Prüfung derselben Befunde, die
     `fin3000-buchhaltung-vervollstaendigen` abarbeitet; folge jedem Cursor und
     starte bei `check_stale` neu. Null offene Zeilen sind kein Beleg für
     Vollständigkeit, solange Abdeckungsgrenzen gemeldet werden;
   - `search_incoming_invoices`, `search_transactions` und
     `search_journal_entries` nur, um einzelne Befunde zu belegen;
   - `list_open_items` für offene Forderungen und, ohne falschen BU-Bezug,
     Verbindlichkeiten;
   - `get_vat_return_status` für den vorhandenen kontoweiten UStVA-Status.
     Bei Quartalsmeldungen den tatsächlichen Meldezeitraum nennen. Eine
     fehlende Monatsmeldung allein beweist keine Lücke. Für die Frage nach
     einem laufenden UStVA-Auftrag `get_ustva_completion_status` mit
     `job_id` lesen. Ein laufender Auftrag ist keine Abgabe.
   - `get_financial_report` für die vorläufige BWA der eindeutig gewählten
     Business Unit. Für den Vergleich mit dem Vorjahr die BWA mit
     `report_type=bwa_comparison` wie in `fin3000-finanzberichte` lesen.
4. Folge Cursorn nur so weit, wie es für eine vollständige Aussage nötig ist.
   Wenn die Ergebnismenge nicht vollständig gelesen wurde, nenne die
   verbleibende Pagination statt Vollständigkeit zu behaupten.
5. Gib das Ergebnis als Checkliste mit `Erledigt`, `Prüfen` und
   `Nicht beurteilbar` aus. Nenne je Punkt Datenzeitraum, angewandten Scope,
   Anzahl oder relevante Beträge sowie die gelieferten Fin3000-Links.
6. Schließe mit einer priorisierten Liste offener Arbeiten und kennzeichne die
   BWA als vorläufig. Beispielsweise können alle Zahlungen zugeordnet sein,
   obwohl ein Lieferantenbeleg fehlt. Nenne in diesem Fall den betroffenen
   Umsatz mit Betrag, Datum und Link und halte die Belegprüfung offen.

## Grenzen

- Dieser Workflow ist vollständig lesend. Rufe ausschließlich Werkzeuge mit
  `readOnlyHint=true` auf. Will der Nutzer die gefundenen Punkte erledigen,
  wechsle ausdrücklich zu `fin3000-buchhaltung-vervollstaendigen`.
- Wo ein Werkzeug keinen Firmenfilter bietet, beschreibe das Ergebnis als
  kontoweit und ordne es keiner Firma erfunden zu.
- `unbooked` ist der MCP-Wert; verwende nicht den REST-Begriff
  `needs_booking`.
- Ein Statusabruf übermittelt keine UStVA. Behaupte niemals ELSTER-/DATEV-
  Versand, Festschreibung, Periodenabschluss oder steuerliche Prüfung.
- Will der Nutzer die Umsatzsteuer-Voranmeldung vorbereiten oder lokal prüfen
  lassen, wechsle zu `fin3000-steuererklaerungen`.
- Fehlende Daten sind kein Beleg dafür, dass der Sachverhalt erledigt ist.

## Wenn etwas nicht klappt

- **Nicht verbunden oder Anmeldung abgelaufen:** Bitte den Nutzer, Fin3000 im
  Host neu zu verbinden (in Claude „Verbinden“ bzw. `/mcp` → Authenticate).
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
