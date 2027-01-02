# Changelog

All notable changes to the Fin3000 AI plugin packages are documented here.

## [Unreleased]

## [1.10.0] - 2027-01-02

Skills auf den Stand von Fin3000 v0.79.0 gebracht.

- Der Steuer-Skill ordnet bei der Umsatzsteuer-Jahreserklärung ab 2026 Umsätze mit Differenzbesteuerung oder Reiseleistungen auf gemeinsamen Konten nach Auskunft des Nutzers zu (`collective_margin_scheme`).
- EÜR, Umsatzsteuer-Jahreserklärung, Körperschaftsteuer und die Feststellung einer freiberuflichen GbR für 2026 lassen sich vorbereiten und prüfen. Der Skill erklärt, dass der Versand dafür noch nicht freigegeben ist.
- Für die persönliche Einkommensteuer 2025 laden die Skills zuerst die Anleitung `recovery`, in der der Server seine Regeln seit v0.79.0 führt.
- Voranmeldung, Zusammenfassende Meldung und Dauerfristverlängerung laufen im neuen Jahr weiter. Der Skill nennt die Sperre für noch laufende Zeiträume und fragt bei Bedarf nach dem früheren Beginn der Soll- oder Istversteuerung.
- Plugin, Katalog und Anleitung verwenden die aktuellen Markentexte von Fin3000.com.

## [1.9.0] - 2027-01-01

- Das Beispiel zur Einkommensteuer nennt den Link aus der Vorschau, damit die Anleitung keinen ungültigen Dateiverweis enthält.

- Die Anleitung für den ersten Einkommensteuerfall berücksichtigt bestätigte Profilangaben, Kinderanteile und die Grenzen der Eingabe im Chat.

- Die Anleitung beschreibt auch die direkte Eingabe von Tätigkeit und Gewinn ohne EÜR.
- Die Anleitung zur Einkommensteuer 2025 nutzt die gebündelte Vorbelegung, die lesende Quittung und die gesonderte lokale Prüfung.

## [1.7.0] - 2026-12-31

Skills auf den Stand von Fin3000 v0.78.0 gebracht.

- Der Assistent bereitet auf Wunsch die persönliche Einkommensteuererklärung 2025 des Kontoinhabers vor, übernimmt geprüfte EÜR-Gewinne und stößt die lokale Prüfung an. Persönliche Angaben und die Übermittlung bleiben in der App (Fin3000 v0.78.0).
- Vor der Abgabe prüft der Assistent das ELSTER-Zertifikat für alle beteiligten Firmen und nennt Ablaufdatum und Versandhindernisse.
- Je Firma lässt sich eine Freigabe erteilen oder entziehen und ein Standardzertifikat wählen. Jede Änderung erfordert eine Vorschau und ausdrückliche Zustimmung. Den Versand übernimmt der Nutzer in der App.
- Der Assistent bereitet auf Wunsch die EÜR mit Anlagenverzeichnis vor.
- Für EÜR und Umsatzsteuer-Jahreserklärung zeigt er offene Punkte und auf Wunsch den geprüften PDF-Entwurf.
- In der Anlagenverwaltung lassen sich Elektrofahrzeuge und Plug-in-Hybride kennzeichnen.
- Ein Link öffnet bis zu 50 ausgewählte Zahlungen direkt in der Transaktionsliste.
- Einstieg und Rechnungsanleitung erklären die separate Freigabe zum Ausstellen und Stornieren von Rechnungen. Die README verlinkt fünf weitere Integrationen.
- Anzeigename, Beschreibung und Anleitung verwenden den Markennamen Fin3000.com.
- Plugin und Katalog erklären auf Deutsch, wie Unternehmen jeder Größe in Deutschland Rechnungen und Buchhaltung erledigen.
- Die Beschreibung im ChatGPT-Verzeichnis zeigt, wie der Assistent Belege zuordnet, nach DATEV bucht und die Umsatzsteuer-Voranmeldung für ELSTER vorbereitet. Die MCP-Verbindung bleibt unverändert.

## [1.6.1] - 2026-12-23

Skills auf den Stand von Fin3000 v0.72.0 gebracht.

### Changed

- Der Einstieg lädt bekannte Prüfhilfen gezielt über `module_ids` (bis zu drei Kennungen, Fin3000 v0.71.0). Ältere Server nehmen die Kennungen weiter über `module`.
- Der Rechnungs-Skill erklärt, dass bestehende Angebote und Lieferscheine in der App bearbeitet werden. `relation=version` gilt nur noch für eine neu nummerierte Kopie (Fin3000 v0.72.0).

## [1.6.0] - 2026-12-22

- Der Einstieg und fünf Fachskills verweisen auf 148 einzeln abrufbare MCP-Prüfhilfen. Die Anleitungen zeigen, wie sich Gewinne, Zahlungsflüsse und fehlende Belege erklären lassen. Für die Steuerberatung werden Differenzen mit Quellen und offenen Fragen aufbereitet. Zwei Originalhinweise mit Lizenznachweis sind als Vertiefung enthalten.

## [1.5.0] - 2026-12-21

Skills auf den Stand von Fin3000 v0.69.3 gebracht.

### Added

- Drei neue Skills erklären Finanzberichte mit Vorjahresvergleich, Verkaufsanalysen und die Anbindung über REST-API und Webhooks. Die neun bisherigen Skills zeigen, wie man E-Mail-Vorlagen gestaltet, Verkaufsbelege aus vorhandenen Dokumenten erstellt und zwischen Prüfung, Vorschau und Ausführung unterscheidet. Die UStVA-Anleitung erklärt den Gesamtlauf und seine Fortsetzung. Vor der automatischen Abrechnung einer Bestellung prüft der Integrations-Skill die verfügbaren REST-Aufrufe und Freigaben.
- Der Steuer-Skill erklärt Reverse Charge, UStVA und ZM sowie die OSS-Quartalsprüfung. Er trennt Lesen, ausdrückliches Speichern und Abgabe.
- Der Rechnungs-Skill legt Produkte und Dienstleistungen an, ändert sie und deaktiviert oder reaktiviert sie (`save_product`, Fin3000 v0.66.0).
- Der Integrations-Skill erklärt REST-Gutschriften, das vollständige Rechnungsstorno mit Prüfung verrechneter Gutschriften (`previewOnly`, `offsetCreditNotes`), das Ändern und Löschen von Entwürfen sowie die Produktpflege per REST (Fin3000 v0.66.0/v0.67.0).
- Der Vervollständigungs-Skill erklärt den Status weiterer IBANs über einen bestehenden Bankzugang (`additional_account`, Freigabe nur in der App; Fin3000 v0.68.0) und das Kontingent manueller Bankabrufe je Bankzugang: 2 Abrufe in 24 Stunden bis 3 Konten, +2 je weiterem Konto, mit `quota_unit` und `quota_basis` im Status (Fin3000 v0.69.3).
- Der Vervollständigungs-Skill beschreibt das Entbuchen und Stornieren einzelner Journalpositionen in freien Buchungen (Fin3000 v0.65.0).

### Changed

- Der Rechnungs-Skill erklärt OSS-Erlöskonten in `get_context`: `tax_rate: null` mit `tax_rate_basis: "destination_country"`, der Satz des Bestimmungslands steht je Position in der Vorschau (Fin3000 v0.69.1).
- Der Steuer-Skill nennt die EÜR-Jahreszuordnung wiederkehrender Zahlungen rund um den Jahreswechsel und die Übernahme der Konten unter „Sonstiges“ (Fin3000 v0.69.0).

## [1.4.0] - 2026-12-10

### Added

- Der Vervollständigungs-Skill startet für „Mach meine Buchhaltung“ den Serverlauf (`complete_bookkeeping`) und beantwortet dessen Entscheidungsblätter (`submit_bookkeeping_decisions`), bis der Lauf abgeschlossen ist (Fin3000 v0.60.0).

## [1.3.0] - 2026-12-06

### Added

- Der Vervollständigungs-Skill bestätigt auf ausdrücklichen Auftrag den Prüfstatus gebuchter Journalzeilen (`confirm_journal_entries`), ohne Konten oder Beträge zu ändern.

- Der Beleg-Skill zeigt die Verknüpfungen eines Datensatzes und legt Verknüpfungen auf Wunsch an oder löst sie (`manage_record_link`).

- Der Buchhaltungs-Skill verwendet die Ergebnisse des gewählten Buchhaltungs- oder Verkaufsberichts und kann die zugehörigen Detailzeilen erklären.

- Der Buchhaltungsassistent findet privat markierte Umsätze und kann sie auf ausdrücklichen Auftrag wieder als betrieblich kennzeichnen.

- Der Beleg-Skill unterstützt das Löschen einer eindeutig ausgewählten Eingangsrechnung per MCP.

- Die Beleg- und Rechnungsskills unterstützen den Versand ausgegebener Belege und gespeicherter Dateien.

## [1.2.5] - 2026-11-24

### Changed

- Directory policy: removed the `$schema` key from the Claude manifest (not a plugins-reference field) and the icon file name from the README layout table. Version 1.2.5.

## [1.2.4] - 2026-11-24

### Removed

- OpenAI/Codex metadata (`.codex-plugin/` and `skills/*/agents/openai.yaml`). The Anthropic plugin directory treats the whole repository as the Claude plugin and flagged the OpenAI manifest, which referenced an image path outside the plugin. The OpenAI metadata now lives in the Fin3000 backend repository next to the package builder; the skills are unchanged. Version 1.2.4.

## [1.2.3] - 2026-11-24

### Changed

- README describes the write behaviour accurately: Claude books in the areas the user allowed and shows a preview whenever the user asks for one (direct execution since backend 0.51.x), instead of promising a preview for every change. Version 1.2.3 for both packages.

## [1.2.2] - 2026-11-24

### Changed

- Directory policy: removed the claim about where bookkeeping data is stored from the README and the OpenAI listing, and removed the build-script file names and commands from `README.md` and `CONTRIBUTING.md`. Version 1.2.2 for both packages.

## [1.2.1] - 2026-11-23

### Removed

- Package builder, its tests, `AGENTS.md` and the SVG icon. The Anthropic plugin directory refuses repositories of unverified organizations that contain scripts, agent instruction files or SVG images. The builder moved to the Fin3000 backend repository; the contributor rules are now in `CONTRIBUTING.md`. Version 1.2.1 for both packages.

## [1.2.0] - 2026-11-23

Skills an die MCP-Werkzeuge von Backend v0.51.0 angepasst. Lohnbuchhaltung ist
nicht enthalten.

### Hinzugefügt

- `fin3000-steuererklaerungen` („Abgaben ans Finanzamt vorbereiten“) for both hosts: plain-language guide for users without a tax adviser – which filing applies to which company and when (UStVA, Dauerfristverlängerung/Sondervorauszahlung, ZM, annual VAT, EÜR, Gewerbesteuer, Feststellung, E-Bilanz, Kleinunternehmer), required master data, the VAT workflow with `get_vat_filing_context`, `prepare_vat_filing`, `validate_vat_filing` and `get_vat_return_status`, the app-only annual filings with their five guided steps, and a year-end checklist. Thresholds only as implemented in Fin3000; no deadlines; submission stays in the app. `fin3000-einstieg` routes to it.
- `fin3000-buchhaltung-vervollstaendigen`: Buchungen korrigieren (`correct_bookings`), offene Zuordnungen entfernen (`unbook_bookings`), stornieren per Gegenbuchung (`reverse_bookings`, Alias `cancel_bookings`), neuen Buchungsvorgang anlegen (`create_booking`), Entwurfslink (`prepare_accounting_review`, `prepare_booking_review`), Steuer-/Kontenregel (`resolve_booking_policy`), private Umsätze (`mark_transactions_private`), Einzelkontierung (`categorize_transaction`), Freigabe widerrufen (`revoke_bookkeeping_authorization`) sowie Anlagen und AfA (`list_fixed_assets`, `save_fixed_asset`) – jeweils mit dem Bestätigungs-, `proposal_id`-/`request_id`- und Wiederaufnahmeweg des Werkzeugs. Gebuchtes wird nur per Korrektur oder Storno berichtigt, nie gelöscht.
- `fin3000-einstieg`: Verbindungsmodus (`permissions.confirm_writes=false` mit stabiler `request_id`), Arbeitsmappen über Chats hinweg (`list_workbooks`, `get_workbook`, `save_workbook`, `delete_workbook`) und `get_product_feedback`.
- `fin3000-belege`: Anhänge und interne Kommentare (`list_record_attachments`, `add_comment`).
- `fin3000-buchhaltung`: lesend `resolve_booking_policy`, `list_fixed_assets`, `list_record_attachments`.
- `fin3000-rechnungen`: `get_margin_acquisition` für gespeicherte §25a-Ankäufe.

### Geändert

- `fin3000-steuererklaerungen` gegen Backend v0.51.0 abgeglichen: `configure_vat_filing` für reine Einrichtung, `get_vat_return_status` mit `check_readiness`, historische Übernahmen, jede Umsatzsteuer-Schreibaktion einzeln bestätigt; Fristen zeigt die App (nicht selbst ausrechnen); Körperschaft- und Gewerbesteuer von GmbH/UG (2025) und die eigene Einkommensteuererklärung nur in der App.
- `fin3000-monatsabschluss` verweist für die Umsatzsteuer-Voranmeldung auf `fin3000-steuererklaerungen`.
- Wiederaufnahme nach Antwortverlust: erst Status lesen, bei `unknown` nichts neu senden, `busy` höchstens zweimal nach 2 Sekunden (`fin3000-einstieg`, `fin3000-buchhaltung-vervollstaendigen`, `fin3000-steuererklaerungen`). `fin3000-rechnungen` liest bestehende Kunden mit `get_client`; `fin3000-belege` verknüpft Dateien ohne Rechnungsdaten direkt.
- Version 1.2.0 für beide Pakete.

## [1.1.1]

### Changed

- Claude listing (`.claude-plugin/plugin.json`, `marketplace.json`) is German first with the full English text after „· English:“, as required by the Anthropic directory review. The OpenAI/Codex manifest stays German; its long description now matches the German control promise.
- Control promise discloses delegated mode: a saved business-partner default or a granted authorization lets Fin3000 book matching items without asking again; grants can be viewed and withdrawn, defaults changed or removed in the client record.
- Skills `fin3000-einstieg`, `fin3000-kunden` and `fin3000-buchhaltung-vervollstaendigen` tell the assistant to disclose this standing authority before a default or grant is saved.
- Skill `fin3000-kunden`: the business customer's VAT ID (`vat_id`) is passed only as the user states it or as printed on a provided document, never asked for unprompted; the customer's tax number is not requested or passed in chat but maintained in the customer record (matches backend 0.41.3).
- Version 1.1.1 for both packages.

### Fixed

- OpenAI portal limits: subtitle at most 30 characters („KI-Buchhaltung: du gibst frei“), at most three default prompts, app icon `assets/icon.png` (the 512px Fin3000 icon) as `composerIcon` and `logo`; the builder enforces them.

- The OpenAI package declares the published MCP endpoint `https://api.fin3000.com/mcp` via `mcpServers: ./.mcp.json` (Codex format). App references (`apps`/`.app.json`) are not accepted for submission.

### Changed

- The OpenAI/Codex manifest name is the existing OpenAI portal app ID (`app-6a992ccc86a881918e84f1ec15f558cf`); the portal rejects packages whose name differs from the published app. The Claude manifest keeps `fin3000`.

## [1.1.0] - 2026-10-30

Version jumps to 1.1.0 so the package number is unambiguously above the
1.0.0 shown in the ChatGPT plugin listing.

### Added

- `fin3000-einstieg` („Mit Fin3000 arbeiten“): orientation via `get_context` and `get_capabilities`, which skill fits which task, preview/confirmation rules, limits, feature activation and product feedback.
- `fin3000-firma-einrichten` („Firma einrichten“): owner-only company setup with `get_company_setup`, MUSTER invoice preview, two-step `configure_company_setup` and `rename_receiving_address`; tax choices only from the user.
- `fin3000-belege` („Belege und Eingangsrechnungen“): inventory before upload, native upload/status flow, correcting and confirming incoming invoices, linking one receipt File to one transaction.
- `fin3000-kunden` („Kunden und Lieferanten“): search, read, create and patch partners with preview/confirmation; booking default only with explicit consent.

### Changed

- `fin3000-rechnungen` is presented as „Rechnung schreiben“ and points customer-only work to `fin3000-kunden`; offers, finalization and sending stay in the app.

## [0.3.0] - 2026-10-29

Release only after the backend with §25a without a saved purchase is deployed
(older servers reject `MARGIN_25A` without `margin_acquisition_id`).

### Changed

- §25a ohne Ankauf und ohne Einkaufspreis: `tax_scheme=MARGIN_25A` mit dem Endpreis genügt; Einkaufspreis (`unit_purchase_price`), Art, Herkunft und gespeicherter Ankauf sind optional, ein Einkaufspreis wird nur übergeben, wenn Nutzer oder Beleg ihn nennen. Two documented ways (position fields or saved purchase), advisories relayed as hints, DATEV IST export limitation kept.
- `feature_inactive` is distinguished by `details.feature` (`margin_taxation` = Differenzbesteuerung, otherwise the AI assistant).
- Shared bookkeeping instructions inventory existing invoices and published files, distinguish mailbox configuration from firm assignment, and recover native document requests by their original IDs.
- Preserve source accounting commands, explicit EUR tax evidence, unknown account policy and human clarification tasks throughout completion.


## [0.2.1] - 2026-10-24

### Changed

- Sales copy in manifests, marketplace, README and skill metadata: „Claude macht deine Buchhaltung – du gibst nur frei“, target group now Selbstständige, Freelancer, GbR, UG und GmbH; keywords `ug` and `gmbh` added.

## [0.2.0] - 2026-10-23

### Added

- Shared fourth workflow for delegated bookkeeping completion, including durable authority/recovery, native source intake and source-verified task upkeep.
- Anthropic directory fields in the Claude manifest: 512px PNG icon, documentation, support and terms URLs, license.
- German quick start for claude.ai, Claude Code and Codex, including update and uninstall steps.
- Every skill names what to do when the connection, a tool, the feature or a permission is missing.

### Changed

- German marketplace description, tags and keywords that start with the search term „Buchhaltung“.
- `fin3000-buchhaltung` and `fin3000-monatsabschluss` call only read-only tools (`readOnlyHint=true`) instead of excluding three named write tools, and point to the writing skills for changes.
- `fin3000-monatsabschluss` builds its checklist on the native `get_bookkeeping_status`/`check_bookkeeping` and is labelled „nur prüfen“.
- `fin3000-rechnungen` saves a new customer and the invoice draft after one preview and one approval (`new_customer`), matching the server contract.

## [0.1.0] - 2026-09-30

### Added

- A square Fin3000 icon and the public privacy-policy URL required for a
  complete Anthropic Plugin Directory listing.
- An Apache 2.0 license in the plugin root and both generated source archives
  so Anthropic's directory policy check can verify the distribution license.
- A public Claude Code marketplace catalog with copy-paste installation from
  `Fin3000/fin3000-ai-plugins`.
- A shared, host-neutral set of three Fin3000 accounting skills for
  OpenAI/Codex and Claude Code.
- Separate platform manifests and a secret-free Claude remote-MCP
  configuration for `https://api.fin3000.com/mcp`.
- A deterministic builder and contract tests for the OpenAI and Claude source
  archives.
