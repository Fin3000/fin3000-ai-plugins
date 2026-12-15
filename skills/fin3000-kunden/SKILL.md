---
name: fin3000-kunden
description: "Suche und zähle Kunden oder Lieferanten in Fin3000. Prüfe Kontaktdaten und bisherige Kontierung, lege Partner an oder ändere Adresse, E-Mail, Zahlungsziel und Rechnungsformat. Für Kunde plus Rechnung nutze fin3000-rechnungen."
---

# Kunden und Lieferanten

## Finden und nachschlagen

1. „Wie viele Kunden haben wir?“ mit `search_clients(kind=customer)` und
   `count_total` beantworten. Die Gesamtzahl umfasst auch inaktive Kunden.
   Die Länge einer Seite ist keine Gesamtzahl. Für Lieferanten
   `kind=supplier` verwenden, bei beiden Rollen `both`.
2. Nach Name, Firma, Kunden- oder Lieferantennummer suchen. Gleichnamige
   Partner anhand von Nummer oder Anschrift unterscheiden. `get_client`
   liefert Adressen, E-Mails, Telefonnummern und deren IDs. Inaktive Partner
   für die Detailabfrage nur bei Bedarf mit `include_inactive` einbeziehen.
3. Für „Wie buchen wir diesen Lieferanten normalerweise?“
   `get_client_account_context` mit Firma und Partner nutzen. Standardkonto,
   eigene bestätigte Buchungen und Belege getrennt nennen. Daraus keine
   Steuerentscheidung für den nächsten Vorgang ableiten.

## Änderungen sicher ausführen

`create_client` und `update_client` können mit stabiler `request_id` (UUID)
im freigegebenen Direktmodus sofort speichern. Für einen bloßen Vergleich
oder eine angeforderte Vorschau `execution_mode=manual` setzen. Liefert der
Aufruf eine Vorschau, die Änderungen und Auswirkungen auf offene Entwürfe
zeigen. Nach ausdrücklichem Ja identisch mit `confirmation_token` wiederholen.
Bei Antwortverlust dieselbe ID und Eingabe weiterverwenden. Bei geänderten
Werten eine neue Vorschau einholen. Danach Partner und Link nennen.

## Neu anlegen

1. Vorher mit `search_clients` prüfen, ob es den Partner schon gibt. Eine
   Dublette nur auf ausdrücklichen Wunsch (`allow_duplicate`).
2. Soll gleich eine Rechnung entstehen, `create_invoice_draft` mit
   `new_customer` und vollständiger `billing_address` nutzen. Der gemeinsame
   Auftrag spart eine zweite Anlage.
3. Sonst `create_client` mit Rechnungsadresse und den genannten Stammdaten
   verwenden. Allein für die Partneranlage keine Firmenauswahl verlangen.
4. Nur übergeben, was der Nutzer oder ein Beleg nennt. Keine USt-IdNr.,
   Leitweg-ID oder Zahlungsziele erfinden. Die USt-IdNr. eines Firmenkunden
   (`vat_id`) nur so übernehmen, wie der Nutzer sie nennt oder wie sie auf
   einem bereitgestellten Beleg steht, nie ungefragt danach fragen. Die
   Steuernummer des Kunden nicht im Chat erfragen oder übergeben: Sie pflegt
   der Nutzer im Kundenstammsatz der App.
5. Ein Standard-Buchungskonto (`default_book_account_id`) ist mehr als ein
   Vorschlag: Gespeichert erlaubt es Fin3000 – auch der automatischen Buchung
   nach dem Bankabruf –, passende Umsätze dieses Partners ohne erneute
   Rückfrage zu buchen, Eingangsrechnungen zu bestätigen und Zahlungen
   abzugleichen, über alle Firmen hinweg. Vor der Entscheidung die Wirkung erläutern
   und mit `execution_mode=manual` eine Vorschau zeigen. Es
   braucht `confirm_booking_default=true` sowie eine ausdrückliche Zustimmung;
   ändern oder entfernen lässt es sich in der Kundenansicht. Erlös- und
   Steuerkonten gehören an Rechnungspositionen, nicht hierher.

## Genau die gewünschte Angabe ändern

„Schick Rechnungen an eine andere Adresse“ kann einen einzelnen Versand
oder eine dauerhafte Änderung meinen. Für den einmaligen Versand `to_email`
im Versandauftrag nutzen und die Stammdaten belassen. Für eine dauerhafte
Änderung erst den betroffenen Eintrag in `get_client` bestimmen.

- `update_client` erhält `client_id` und nur die geänderten Felder in `changes`.
  Bei einer vorhandenen E-Mail unter `changes.email` die `email_id` und die
  neue `email` übergeben. Für Telefon `phone_id` und `number`, für eine
  Rechnungsanschrift `billing_address.address_id` und die geänderten Teile
  verwenden. Weitere Kontakte und Bankdaten bleiben erhalten.
- „Ab jetzt 14 Tage Zahlungsziel für diesen Kunden“ betrifft
  `changes.payment_due_days`. Für das gewünschte Rechnungsformat
  `preferred_invoice_format` prüfen. Globale Vorgaben bleiben unverändert.
- Mit einer neuen Rechnung `customer_changes` in `create_invoice_draft` nutzen.
  Für einen internen Vermerk `add_comment` mit eindeutigem Ziel und dem
  beauftragten Wortlaut verwenden. `list_record_attachments` mit
  `item_kind=comments` liest die vorhandenen Vermerke.

## Grenzen

- Keine Partner löschen oder zusammenführen; das geschieht in der Fin3000-App.
- Eine gespeicherte Debitorennummer steuert derzeit keine Buchungskonten.
- Bei `busy` kurz warten und denselben Aufruf höchstens zweimal wiederholen;
  bei unklarem Ausgang nur mit derselben ID und ggf. demselben Token, bei `preview_changed` neue
  Vorschau und neue Bestätigung.

## Wenn etwas nicht klappt

- **Nicht verbunden oder Anmeldung abgelaufen:** Bitte den Nutzer, Fin3000 im
  Host neu zu verbinden. Nichts raten, nichts aus alten Antworten übernehmen.
- **Werkzeug fehlt in der Liste:** Rolle oder Zugriffsstufe erlauben es nicht,
  oder Server bzw. Plugin sind älter als dieser Skill. Kein anderes
  Schreibwerkzeug als Ersatz verwenden.
- **`feature_inactive`:** Der KI-Assistent ist ausgeschaltet; der Admin schaltet
  ihn unter Einstellungen → Funktionen ein (https://app.fin3000.com/features).
- **Keine Berechtigung:** Den Admin des Fin3000-Kontos fragen; keine
  Ersatzdaten liefern.
