---
name: fin3000-integrationen
description: "Erkläre die Fin3000 REST-API und Webhooks für CRM, Shop und eigene Programme. Prüfe die Verfügbarkeit automatischer Rechnungsstellung mit eigener Nummer und E-Mail-Versand, von Gutschriften, Stornos und Produktpflege. Hilf bei API-Schlüsseln, OAuth, Ereignisauswahl, Teilzahlungen, Zustellprotokoll, Testereignissen und REST-Beispielen nach der öffentlichen OpenAPI-Spezifikation."
---

# REST-API und Webhooks verbinden

Kläre zuerst, welches Ergebnis das Zielsystem braucht. Für eine einmalige
Auskunft im Chat reicht meist MCP. Für regelmäßige Abfragen aus einem
Programm eignet sich REST. Wenn das Programm auf eine Änderung reagieren
soll, nutze einen Webhook und lies bei Bedarf den aktuellen Stand per REST.
Alle REST-Pfade unten beziehen sich auf
`https://api.fin3000.com/api/v1/integrations/`.

## Eine Bestellung automatisch abrechnen

Prüfe zuerst in der [öffentlichen OpenAPI-Beschreibung](https://api.fin3000.com/api/v1/integrations/schema/)
die verfügbaren POST-Pfade und mit `GET connection/` die Freigaben der
Verbindung. Die folgenden Schritte setzen den jeweiligen Serverstand voraus.
Fehlt der Pfad für Finalisierung oder Versand, führe für diesen Schritt in
die App. Versuche keinen Aufruf eines fehlenden Pfads. Fehlt nur die
Freigabe, erkläre, welcher Schritt sie benötigt. Stelle vor dem Anlegen des
Entwurfs sicher, dass der gewünschte Ablauf möglich ist.

Sind alle drei Schritte verfügbar, kann das Programm eine reguläre
Ausgangsrechnung vom Entwurf bis zum Versand verarbeiten.
Der Kontoinhaber wählt beim API-Schlüssel die benötigten Schreibrechte für
Verkaufsbelege (`sales_documents`), Finalisierung (`invoice_finalize`) und
Versand (`invoice_send`). Bei OAuth braucht der Entwurf beide Schreibbereiche
`master_data` und `documents_payments`. Für die weiteren Schritte die beiden
Einzelrechte prüfen. Bei einem reinen Entwurfsauftrag
nach Schritt 1 aufhören.

1. `POST operations/create-invoice-draft/` mit `customerId`, `businessUnitId`,
   `documentDate` und `items` aufrufen. Bei begrenzter Firmenfreigabe einen
   bestehenden Kunden und freie Positionen mit `title` und `unitPrice` wählen.
   Die zurückgegebene `documentId` bei der Bestellung als `{id}` speichern.
2. `POST invoices/{id}/finalize/` mit `{}` übernimmt die geplante Nummer oder
   vergibt sie automatisch. Eine eigene Nummer bei Schritt 1 oder 2 als Text
   übergeben, etwa `{"orderNumber":"000145"}`. Schritt 2 hat Vorrang. Dort
   bedeutet `{"orderNumber":""}` automatische Vergabe. Ein Entwurf reserviert
   keine Nummer. Bei `409 number_taken` den Entwurf behalten, die Nummer
   abstimmen und mit neuer Eingabe und neuer UUID finalisieren. Die endgültige
   `orderNumber` speichern.
3. `POST invoices/{id}/send/` mit `{}` verwendet die Firmenvorlage und die
   primäre E-Mail-Adresse des Kunden. Die Antwort enthält die `emailLogId`.
   `accepted` bedeutet Annahme durch den Mailserver. Das Ereignis
   `invoice.finalized` allein belegt keinen Versand.

Für jeden Schritt einen eigenen `Idempotency-Key` (UUID) bei der Bestellung
speichern. Nach einem Timeout denselben Aufruf mit demselben Schlüssel
wiederholen. Bei `202` die Wartezeit aus `Retry-After` einhalten. Bei
`outcome_unknown` zuerst den Versand prüfen. Bei `rejected` die Ursache
beheben und nur den Versand bewusst mit neuem Schlüssel wiederholen. Die
ausgestellte Rechnung bleibt bestehen.

## Gutschrift, Storno und Entwurfspflege

Auch hier zuerst Pfad und Freigabe prüfen. Jeder Schritt hat ein eigenes
Recht und einen eigenen `Idempotency-Key`.

- **Gutschrift:** `POST operations/create-credit-note-draft/` mit
  `customerId` und `items` (positive Beträge). Für eine Gutschrift zu einer
  ausgegebenen Rechnung `sourceDocumentId` mit `relation=followup`.
  `dryRun=true` liefert eine Vorschau; für das echte Schreiben einen neuen
  Schlüssel verwenden. Danach `POST credit-notes/{id}/finalize/` und bei
  Bedarf `POST credit-notes/{id}/send/`. Eine Gutschrift kann mit der
  Rechnung verrechnet werden. Sie storniert sie nicht und überweist kein Geld.
- **Vollständiges Storno:** `POST invoices/{id}/void/` mit der ID der
  ausgegebenen Rechnung erzeugt und stellt den exakten Gegenbeleg aus. Es
  wird nichts erstattet. Zuerst mit `{"previewOnly":true}` `offsetCreditNotes`
  und `offsetWarning` prüfen. Bereits verrechnete Gutschriften würden den
  Saldo sonst doppelt mindern. Mit Journal jede Verrechnung zuerst über
  `workflows/reverse-sales-payment/` zurücknehmen und dann die Gutschrift
  mit `credit-notes/{id}/void/` stornieren. Ohne Journal nimmt das
  Gutschrift-Storno die Verrechnung selbst zurück. Die Rechnung zuletzt
  mit `{}` stornieren. Den Gegenbeleg versendet
  `POST cancellations/{id}/send/`. Gibt es schon einen Stornoentwurf, in
  Fin3000 prüfen.
- **Entwurf ändern oder löschen:** `PATCH sales-documents/{id}/draft/` bzw.
  `DELETE sales-documents/{id}/draft/` mit `modifiedAt` aus dem letzten
  Lesen. Bei `409` neu lesen. Beim Ändern der Positionen jede bestehende
  Positions-ID einmal zurückgeben oder in `removeItemIds` nennen.
- **Produkte:** `POST operations/save-product/` legt mit `changes.title` ein
  Produkt an oder ändert es mit `productId`. Nicht gesendete Felder bleiben
  unverändert.

## Wann soll das CRM eine Rechnung als bezahlt markieren?

| Was braucht das CRM? | Ereignis | Was bedeutet das? |
|---|---|---|
| Endgültige Rechnungsnummer | `invoice.finalized` | Die Rechnung wurde finalisiert |
| Jede eingegangene Zahlung | `invoice.payment_received` | Auch Teilzahlungen. Den Betrag aus `data.payment.amount` übernehmen |
| Nur den vollständigen Ausgleich | `invoice.paid` | Der offene Betrag ist auf null gefallen. Auch eine Verrechnung kann dazu führen |
| Änderungen etwa durch Skonto oder Gutschrift | `invoice.balance_changed` | Der Saldo hat sich geändert. Grund und Restbetrag prüfen |

Beispiel mit 119,00 € Rechnungsbetrag und zwei Zahlungen zu je 59,50 €.
Nach der ersten Zahlung meldet Fin3000 `invoice.payment_received` mit
`data.object.amountRemaining` von 59,50 €. Nach der zweiten folgen ein
weiterer Zahlungseingang und `invoice.paid`. Wer beide abonniert, darf
für die letzte Zahlung nur einmal 59,50 € verbuchen. Für eine reine
Statusanzeige den aktuellen Rechnungsstand synchronisieren. Auch
`invoice.balance_changed` und `invoice.voided` berücksichtigen, wenn sich
der Status nach einem Ausgleich erneut ändern kann.

**Weitere Beispiele.** Bei einem CRM-Abgleich für neu angelegte oder
geänderte Geschäftspartner `client.created` und `client.updated` auswählen.
Mit `GET clients/{id}/` die freigegebenen Stammdaten nachlesen. Für den Shop
bei `product.updated` den aktuellen Artikel über `GET products/{id}/` abrufen.
Eine neue Bankbewegung (`bank_transaction.created`) belegt für sich noch
keine Zahlung auf eine bestimmte Rechnung.

## Einrichten und testen

1. Der Kontoinhaber aktiviert unter [Funktionen](https://app.fin3000.com/features)
   „Webhooks & API“. Unter [Webhooks](https://app.fin3000.com/webhooks)
   „Endpoint hinzufügen“ wählen, die benötigten Ereignisse markieren und
   mit „Weiter“ Name, HTTPS-URL und Geschäftsbereiche festlegen. Speichern
   aktiviert die Zustellung an das angegebene Ziel.
2. Im Empfänger `Fin3000-Signature` am unveränderten Request-Body nach der
   [Webhook-Anleitung](https://fin3000.com/dev/webhooks/) prüfen. Die
   Ereignis-ID `id` dauerhaft gegen doppelte Verarbeitung sichern. Nach
   gesicherter Annahme mit 2xx antworten. Die Rechnungs-ID
   `data.object.id` kann bei mehreren Ereignissen dieselbe sein.
3. „Testereignis senden“ wählen und mit Beispieldaten testen. Im Protokoll
   „Zugestellt“ und beim Empfänger die Verarbeitung prüfen. `test=true`
   darf keine echten CRM-Änderungen auslösen. Das Beispielereignis
   `invoice.payment_received` enthält eine vollständige Zahlung. Den
   Teilzahlungsfall zusätzlich im CRM mit fiktiven Daten prüfen, etwa
   59,50 € Zahlung und 59,50 € Rest. Bei Fehlern die Antwort ansehen.
   Test manuell mit „Erneut senden“ wiederholen. Echte Zustellungen können
   automatisch wiederholt werden.
4. Bei einem echten Rechnungsereignis mit Leserecht für die betroffene
   Firma `GET invoices/{id}/` mit `data.object.id` abrufen. Den aktuellen
   Status übernehmen. Eine verspätete Zustellung darf keinen neueren
   Rechnungsstand überschreiben.

## Wie liest mein Programm die BWA mit Vorjahr?

- Für das eigene Programm unter [API-Schlüssel](https://app.fin3000.com/webhooks/api-keys)
  „Schlüssel anlegen“ wählen. Person, Leserechte, Geschäftsbereiche und
  Laufzeit passend zum Auftrag festlegen. Für externe Apps die Freigabe
  über OAuth erklären. Verbindungen unter [Verbundene Apps](https://app.fin3000.com/webhooks/apps)
  prüfen oder widerrufen. Schlüssel und Signatur-Secrets bleiben beim
  Nutzer und in seinem Programm. Nie im Chat anfordern oder ausgeben.
- Mit `GET connection/` die Freigabe prüfen. `GET operations/` liefert den
  Katalog. Methoden und Felder mit `GET schema/` oder der
  [API-Referenz](https://fin3000.com/dev/api-reference/) abgleichen.
- Für `get-report` braucht die Verbindung Lesezugriff auf Berichte und
  alle Geschäftsbereiche. `allBusinessUnitsRequired` im Katalog beachten.
  Die gewünschte Firma im JSON auswählen. Eine Eingrenzung per
  `X-Business-Unit` ist für diese Operation unzulässig. Bei fehlender
  Freigabe die Grenze erklären. Keine zusätzlichen Rechte auf Verdacht
  anfordern.
- Für die BWA September 2026 samt September 2025 und den kumulierten
  Werten `POST operations/get-report/` mit diesem JSON verwenden.
  Bei mehreren Firmen die gewählte `businessUnitId` ergänzen.

```json
{"reportType":"bwa_comparison","year":2026,"month":9}
```

Im Chat lautet der Aufruf `get_report` mit `report_type` und ggf.
`business_unit_id`. Für Reverse Charge und OSS an die App oder an die
MCP-Verbindung des Kontoinhabers verweisen. Die beiden Steuerberichte
lassen sich darüber prüfen und auf Auftrag speichern. Für die REST-Anbindung
nur öffentlich dokumentierte und für die Verbindung verfügbare Operationen nennen.
Für schreibende Vorgänge die Vorgaben zum `Idempotency-Key` der jeweiligen
Operation beachten. Bei einer Wiederholung desselben Auftrags dieselbe
Kennung und Eingabe verwenden.

## Was kann der Assistent übernehmen?

Gib den passenden Ereignisnamen, ein Beispiel mit fiktiven Daten und den
Prüfschritt im Zielsystem an. Das Fin3000-MCP richtet keine API-Schlüssel
oder Endpoints ein und sendet keine Testereignisse. Eine Anleitung belegt
keine Zustellung. Zum Nachlesen dienen die [Einrichtung in der App](https://fin3000.com/hilfe/api-und-webhooks-einrichten/)
und die [REST-Dokumentation](https://fin3000.com/dev/rest-api/).
