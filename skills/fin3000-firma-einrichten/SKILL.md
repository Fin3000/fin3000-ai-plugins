---
name: fin3000-firma-einrichten
description: "Hilf bei Firmendaten, Zahlungsziel, Rechnungsdesign, Logo, E-Mail-Layout, Absender, Antwortadresse und Belegpostfach in Fin3000. Erstelle auf Wunsch Betreff und HTML-Vorlage für den E-Mail-Designer. Für den Versand eines Belegs nutze fin3000-rechnungen."
---

# Firma einrichten

Bei „Wie ändere ich das Layout?“ zuerst das Ziel klären, falls es aus dem
Auftrag nicht hervorgeht. Ein PDF, die begleitende E-Mail und der Absender
haben getrennte Einstellungen. Für eine Anleitung oder einen Textentwurf
genügt der passende Abschnitt. Dazu weder Firmendaten abrufen noch etwas speichern.

## E-Mail-Layout gestalten

„Meine Angebote sollen auf Englisch mit Logo und kurzem Gruß verschickt werden.“
Biete direkt einen Entwurf an und verlinke die
[E-Mail-Vorlagen für Angebote](https://app.fin3000.com/company-settings/email-templates?tab=offer&language=en).
Für Rechnungen geht es [hier zum Designer](https://app.fin3000.com/company-settings/email-templates?tab=invoice).
MCP kann die Vorlage weder auslesen noch speichern. Führe den Nutzer durch die App.

1. Unter **Firmeneinstellungen → E-Mail-Vorlagen** die gewünschte Firma oder
   den gemeinsamen Standard, dann Belegart und Sprache (Deutsch/Englisch)
   wählen. Für Erinnerungen und Mahnungen die passende Stufe wählen.
   Zeigt die App eine geerbte Vorlage, legt Speichern für diese Auswahl eine
   eigene an. Sie hat für dieselbe Belegart und Sprache Vorrang vor dem
   gemeinsamen Standard. Bei mehreren Firmen je Firma Vorschau und Logo
   kontrollieren. „Vorlage entfernen (erbt wieder)“ stellt die Vererbung her.
2. Betreff separat eintragen. Im Editor Text und Platzhalter einsetzen oder
   **Vorlage per KI erstellen → Prompt kopieren** wählen. Übernimm aus dem
   Designer die erlaubten Elemente, Attribute und Platzhalter für genau diese
   Belegart. Bei einem kopierten HTML-Auftrag nur das einsetzbare Fragment
   ohne Markdown liefern. In den HTML-Tab einfügen.
3. Übersetze nur den Text. Platzhalter wie `{customerName}`, `{orderNumber}`
   und `{companyName}` exakt erhalten. Inline-Stile und einfache Tabellen für
   das Layout verwenden. Externe Bilder, Skripte und eigene Platzhalter weglassen.
   Für ein Logo `{logo}` einsetzen. Fehlt das Bild, über den Designer bei der
   richtigen Firma hochladen. **Logo veröffentlichen** macht es firmenweit
   ohne Anmeldung abrufbar. Die Entscheidung trifft der Inhaber in der App.
4. In der Vorschau mit Musterdaten Betreff, Namen, Belegnummer und Logo prüfen.
   **Test-E-Mail senden** schickt den Entwurf an die eigene Anmeldeadresse.
   **Speichern** übernimmt die Vorlage für die gewählte Kombination.
   Keine Kundenmail für einen Test auslösen.

Zum Beispiel passt zum Betreff `Your quotation {orderNumber}` dieser Inhalt.

```html
<p>{logo}</p>
<p>Hello {customerName},</p>
<p>Please find our quotation {orderNumber} attached. If you have any questions, just reply to this email.</p>
<p>Kind regards,<br>{companyName}</p>
```

„Nur diesmal anders formulieren“ betrifft einen einzelnen Versand.
`send_document` kann den Betreff überschreiben. Ein eigenes `message` ersetzt
bei diesem Versand die HTML-Vorlage durch Text. Für das gespeicherte Layout
`message` weglassen. Erst bei einem ausdrücklichen Versandauftrag zu
`fin3000-rechnungen` oder für eine Datei zu `fin3000-belege` wechseln.

## Bestehende Einstellungen einordnen

- Bei „Was fehlt noch?“ mit `get_company_setup` beginnen. Die einzige aktive
  Firma wird automatisch gewählt. Bei `selection_required` die gemeinte Firma
  aus den gelieferten Firmen klären und mit `business_unit_id` erneut lesen.
  `get_context` liefert bei Bedarf Verbindungsrechte. Nur der Kontoinhaber
  kann die Einrichtungswerkzeuge verwenden.
- `current_setup` enthält Werte, `field_metadata` deren Herkunft. Trenne
  bestätigte Werte, Annahmen aus der Anmeldung und offene Angaben. Nutze
  `sections`, `scope`, `remaining_steps` und die gelieferten App-Links.
  Bei einer Einzeländerung nur dafür fehlende Angaben erfragen.
- Firmendaten, Adresse, Kontakt und Rechnungskonto nach dem gelieferten
  `options.setup_schema` bearbeiten. `payment_account` ist die Bankverbindung
  auf Rechnungen. Bankanbindung, SMTP und Abo richtet der Inhaber in der
  App ein. Keine Zugangsdaten oder Steuerkennungen erfragen.
- Das ELSTER-Zertifikat lädt der Inhaber in der App hoch und hinterlegt dort
  die PIN. Jede Firma braucht eine eigene Freigabe für das Zertifikat und
  kann einen eigenen Standard wählen. Mit `check_elster_certificates` für
  die gewählte `business_unit_id` nachsehen. Für Freigabe, Entzug oder
  Standardwechsel mit Vorschau und ausdrücklicher Zustimmung den Ablauf in
  `fin3000-steuererklaerungen` nutzen.
- Steuerliche Entscheidungen wie `vat_regime` nie ableiten. Bei ausdrücklich
  gewählter Soll- oder Istversteuerung das Wirksamkeitsdatum
  `vat_calculation_method_effective_from` beachten. Für Steuerfragen den
  Ablauf in `fin3000-steuererklaerungen` verwenden.

## Absender und Belegpostfach unterscheiden

- „Antworten sollen an die Buchhaltung gehen“ betrifft `sending.reply_to_email`.
  „Als Absender soll unser Teamname erscheinen“ betrifft `sending.from_name`.
  `contact.email` ist die Kontaktadresse. Die technische Absenderadresse steht
  in `options.sending.from_address`. Sie lässt sich hier nicht frei setzen.
  Prüfe `route_source_business_unit_id` und `reply_to_source_business_unit_id`
  in `options.sending`. Bei Vererbung die betroffene Quellfirma und die Folgen
  nennen. Nur mit entsprechendem Auftrag bei dieser Firma ändern.
- `receiving` steuert den Eingang von Belegen, die erlaubten Absender
  (`allowed_senders`) und eine optionale feste `business_unit_id`. Ohne feste
  Firma kann das Postfach trotzdem aktiv sein.
- Die Postfachadresse ändert ausschließlich `rename_receiving_address`. Alte
  und neue Adresse, Reservierung und Aufräumarbeiten in der eigenen Vorschau
  zeigen. Erst nach Freigabe mit demselben Token bestätigen. Bereits empfangene
  Belege bleiben erhalten. Einen noch laufenden Wechsel als solchen melden.

## Rechnungsmuster und Vorgaben

- „Zeig mir eine Rechnung mit 14 Tagen Zahlungsziel“ lässt sich allein mit
  `preview_invoice_layout` und `setup={"invoicing":{"default_payment_due_days":14}}`
  für die ausgewählte Firma beantworten. Das MUSTER vergibt keine Nummer,
  speichert nichts und verschickt keine Mail. Ohne Änderungen die gespeicherte
  Gestaltung anzeigen. Wenn das PDF nicht darstellbar ist, `text_preview` zeigen.
- Für Format (PDF, ZUGFeRD, XRechnung), Nummerierung oder Skonto die passenden
  `invoicing`-Felder prüfen. Zahlungsziel, Format und Skonto gelten für alle
  Firmen des Kontos. Wenn der Auftrag nur eine Firma nennt, die Wirkung
  auf alle Firmen erklären und vor dem Speichern die Zustimmung zur
  kontoweiten Änderung abwarten. Für einzelne Kunden die Kundenvorgaben prüfen.
  XRechnung muss zuerst in den Firmeneinstellungen aktiviert sein.
  Geerbte Nummerierung lässt sich nur an der übergeordneten Firma ändern.
  Für die Gestaltung `design.preset` aus `options.presets` und nur gewünschte
  `overrides` nutzen. Logo und Briefpapier über vorhandene `logo_file_id` und
  `letterhead_file_id` auswählen. Neue Dateien in der App hochladen.
  Ein Logo auf dem PDF erteilt keine öffentliche Freigabe für E-Mails.

## Gezielte Änderung speichern

1. `configure_company_setup` erhält die gewählte `business_unit_id` und nur
   die gewünschten `setup`-Felder. Weglassen erhält den Wert. `null` löscht
   nur dafür zugelassene Werte. Keine Beispieldaten speichern.
2. Bei „erst zeigen“ oder unklarem Schreibauftrag keine direkte Änderung
   auslösen. Für eine Änderungsvorschau `execution_mode=manual` setzen.
   Im erlaubten Direktmodus (`permissions.confirm_writes=false`) kann ein
   ausdrücklicher Auftrag mit stabiler `request_id` (UUID) sofort speichern.
3. Bei einer Vorschau alle Änderungen, betroffene Firmen und Auswirkungen
   zeigen. Erst nach ausdrücklichem Ja denselben Aufruf mit derselben ID und
   dem `confirmation_token` wiederholen. Geänderte Angaben brauchen eine neue
   Vorschau. Bei `setup_changed` aktuellen Stand neu lesen.
4. Nach Antwortverlust oder `setup_busy` die ursprüngliche Anfrage mit derselben
   ID bzw. demselben Token wiederaufnehmen. Bei `state=committed` mit `warnings`
   ist die Änderung gespeichert. Die fehlgeschlagene Folgeaktion nennen und
   nichts doppelt ausführen. Abschließend mit `get_company_setup` die
   gewünschten Felder und verbleibenden Schritte prüfen.
5. Fehlen Werkzeug oder Recht, die Verfügbarkeit mit `get_capabilities`
   klären und den passenden App-Link anbieten. Bei abgelaufener Anmeldung
   neu verbinden lassen. `feature_inactive` kann nur den betroffenen Bereich
   wie Verkauf oder Belegpostfach meinen.
