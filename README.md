# Fin3000.com für Claude

**Fin3000.com – die AI-First-Buchhaltungslösung aus Deutschland.**

**Buchhaltung selber machen lassen.**

Für Selbstständige und Unternehmen jeder Größe.

Verbinde Claude Code per MCP mit Fin3000.com und gib deinem KI-Agenten einen Auftrag.

> Mach meine Buchhaltung für November. Zeig mir, welche Belege noch fehlen.

Dein KI-Agent ordnet Belege zu, gleicht Zahlungen ab und bucht nach DATEV
mit dem Kontenrahmen SKR03 oder SKR04. Er kann Rechnungen schreiben und
deine Umsatzsteuer-Voranmeldung für den ELSTER-Versand vorbereiten.
Du legst fest, was er tun darf. Die Meldung sendest du selbst in Fin3000.com ab.

Frage Claude nach offenen Posten oder vergleiche deine BWA mit dem Vorjahr.
Du kannst vor Änderungen eine Vorschau verlangen. Für den E-Mail-Versand
ausgestellter Rechnungen brauchst du eine eigene Freigabe. Überweisungen
löst du selbst aus. Die Daten deiner Firmen bleiben getrennt.

## Schnellstart

**Voraussetzungen:** ein Konto bei Fin3000.com, du bist dort Admin, und der
KI-Assistent ist unter Einstellungen → Funktionen eingeschaltet
(<https://app.fin3000.com/features>).

**claude.ai und Claude Desktop (Connector):** Einstellungen → Connectors →
benutzerdefinierten Connector hinzufügen → URL `https://api.fin3000.com/mcp`
→ Verbinden. Fin3000.com öffnet die Anmeldung und die Freigabe.

**Claude Code (dieses Plugin):**

```bash
claude plugin marketplace add Fin3000/fin3000-ai-plugins
claude plugin install fin3000@fin3000-plugins
```

Danach `/reload-plugins`. Beim ersten Aufruf von Fin3000.com öffnet sich die
Anmeldung; erscheint sie nicht, `/mcp` → `fin3000` → Authenticate.

**Erste Frage:** „Welche Kundenrechnungen sind überfällig?“ Claude antwortet
mit Kunde, Betrag, Fälligkeit und einem Link zu deinen Daten in Fin3000.com.

## Die zwölf Skills

| Skill | Beispielauftrag |
|---|---|
| `fin3000-einstieg` | „Was darfst du hier ändern? Zeig mir den Link zu meinen offenen Rechnungen.“ |
| `fin3000-firma-einrichten` | „Gestalte eine englische Angebotsmail mit Logo. Wie lege ich sie als Vorlage an?“ |
| `fin3000-kunden` | „Zeige mir die hinterlegte Adresse und das Zahlungsziel dieses Kunden.“ |
| `fin3000-rechnungen` | „Mach aus dem Angebot eine Auftragsbestätigung und zeig sie mir zuerst.“ |
| `fin3000-belege` | „Welche Rechnung gehört zu dieser Abbuchung?“ |
| `fin3000-buchhaltung` | „Vergleiche den Verkaufsumsatz mit der BWA.“ |
| `fin3000-finanzberichte` | „Wie hat sich das Betriebsergebnis im September gegenüber dem Vorjahr verändert?“ |
| `fin3000-verkaufsberichte` | „Welche Kunden haben im letzten Quartal am meisten zum Umsatz beigetragen?“ |
| `fin3000-integrationen` | „Wie erfährt mein CRM von Teilzahlungen und wie rufe ich die Rechnung per REST ab?“ |
| `fin3000-monatsabschluss` | „Was fehlt zum Monatsende? Bitte nur prüfen.“ |
| `fin3000-buchhaltung-vervollstaendigen` | „Erledige die Buchhaltung für November und zeige mir die offenen Punkte.“ |
| `fin3000-steuererklaerungen` | „Mach meine Einkommensteuer 2025.“ Oder „Bereite die UStVA für September vor.“ |

**Freigabe und Versand.** Fragen nach Zahlen und die Monatsprüfung bleiben
lesend. Freigegebene Aktionen können im Direktmodus sofort speichern oder
versenden. Bitte vor der Aktion um eine Vorschau, wenn du erst prüfen möchtest.
Mit der gesonderten Freigabe für Ausstellung und Storno kannst du Claude
ausdrücklich beauftragen, einen Rechnungsentwurf auszustellen oder eine
geeignete Rechnung vollständig zu stornieren. Ein Storno erstattet kein Geld.
Für den Versand eines ausgegebenen
Belegs brauchst du einen eigenen Auftrag und die Versandfreigabe. Die
Steuermeldung übermittelst du selbst in der App oder im zuständigen Portal.

**E-Mail-Layout.** Lass dir Betreff und HTML entwerfen. Öffne in der App
[E-Mail-Vorlagen](https://app.fin3000.com/company-settings/email-templates),
wähle Firma, Belegart und Sprache, füge den Inhalt im HTML-Tab ein und prüfe
die Vorschau. Die Testmail geht an dich. Speichere die Vorlage in der App.

## Weitere Integrationen

[Cursor](https://github.com/Fin3000/fin3000-cursor) · [Google Antigravity](https://github.com/Fin3000/fin3000-antigravity) · [Gemini CLI](https://github.com/Fin3000/fin3000-gemini) · [VS Code und Copilot](https://github.com/Fin3000/fin3000-vscode) · [n8n und Make](https://github.com/Fin3000/fin3000-automation)

## Aktualisieren

Fremde Marketplaces aktualisieren sich nicht von selbst:

```bash
claude plugin marketplace update fin3000-plugins
claude plugin update fin3000@fin3000-plugins
```

Danach `/reload-plugins`. Die Verbindung zu Fin3000.com bleibt erhalten.

## Entfernen

```bash
claude plugin uninstall fin3000@fin3000-plugins
```

Trenne die Verbindung zusätzlich in Fin3000.com unter Sicherheit
(<https://app.fin3000.com/security>), damit kein Zugriff bestehen bleibt.

## Zahlen und Belege prüfen

Du kannst in eigenen Worten fragen, etwa „Reicht der Kartenbon als Nachweis?“.
Der Assistent lädt über den MCP-Server von Fin3000.com die passende von 148
Prüfhilfen. 63 betreffen Belege, Berichte, Zahlungen und Umsatzsteuer.
67 helfen dir, eine Frage mit Belegen für die Beratung vorzubereiten.
18 helfen bei Lohnfragen anhand anonymisierter Angaben.

Für direkte MCP-Aufrufe liefert `get_context(module="?")` die Bereiche,
`get_context(module="Kartenbon")` sucht nach einem Thema und
`get_context(module="F042")` öffnet die konkrete Anleitung. Die Antwort
steht in `notes`. Eine ältere Verbindung ohne `module` bietet weiterhin
die bisherigen Arbeitsabläufe. Die Prüfhilfen ändern keine Daten.

„Welche Lieferantenrechnungen fehlen im Mai, auch bei bereits gebuchten
Zahlungen?“ oder „Warum hat sich mein Gewinn gegenüber dem Vorjahr
verändert?“ Die Anleitung hilft, Fundstellen und offene Fragen zu trennen.
Bitte gib Firma und Zeitraum an, wenn mehr als eine Auswahl infrage kommt.

Die Finanzberichte und die Belegprüfung verweisen zur Vertiefung auf zwei
[Originalauszüge](skills/fin3000-finanzberichte/references/steuerpruefung/originale.md).
Dort findest du auch die Herkunft und die Lizenzhinweise. Die Verbindung
lädt dafür keine Inhalte von GitHub nach.

## Hilfe

- Anleitung: <https://fin3000.com/hilfe/ki-assistent-mit-mcp-verbinden/>
- Kontakt: <https://fin3000.com/kontakt/>
- Datenschutz: <https://fin3000.com/datenschutz/>

---

## Hinweise zur Pflege

Das Plugin umfasst zwölf Anleitungen. Es verbindet sich über OAuth mit
`https://api.fin3000.com/mcp`. Der Server liegt im Backend von Fin3000.com unter
`src/mcp_server`.

### Verzeichnisstruktur

```text
.claude-plugin/plugin.json         Plugin-Manifest und Angaben für das Verzeichnis
.claude-plugin/marketplace.json    Katalog für Claude Code
.mcp.json                          Verbindung mit dem MCP-Server
skills/*/SKILL.md                  Anleitungen für die einzelnen Aufgaben
skills/fin3000-finanzberichte/references/steuerpruefung/  Auszüge und Quellen
```

### Paket erstellen und prüfen

Dieses Repository enthält Anleitungen, Lizenzen, Metadaten und Symbole.
Die Werkzeuge für Paketbau, Prüfung und Einreichung liegen im Backend von Fin3000.com.
