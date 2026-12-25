# Changelog

Alle nennenswerten Änderungen an diesem Projekt werden in dieser Datei
dokumentiert.

Das Format basiert auf [Keep a Changelog](https://keepachangelog.com/de/1.1.0/),
die Versionierung folgt [Semantic Versioning](https://semver.org/lang/de/).

## [Unveröffentlicht]

### Geändert

- Impressum (online seit 2026-12-25, Version bleibt 1.3.0): vollständige Anschrift statt „auf Anfrage“, wie es die AGB des Hosters (Stand 25.08.2026) für jede veröffentlichte Website verlangen. Kontakt-E-Mail jetzt bei Proton (nicht beim Hoster).
- Datenschutz: Anschrift beim Verantwortlichen, Serverstandort Deutschland beim Hosting, E-Mail-Postfach bei Proton AG (Schweiz) beim Kontakt.

### Intern

- Hinweise für Mitwirkende (`CLAUDE.md`, CHANGELOG) allgemein formuliert, ohne lokale Pfade, Hoster-Namen und eigene Werkzeuge.
- Testskripte nennen in Meldungen und Kommentaren keinen lokalen Pfad mehr, sondern verweisen auf einen Container mit den Testwerkzeugen und die README.

## [1.3.0] – 2026-10-19

### Hinzugefügt

- Herz-Knopf „Projekte unterstützen“ oben in der Kopfzeile, führt zu
  <https://schmaralde.de/spenden/>.
- Link „Weitere Projekte“ zur Projektübersicht <https://schmaralde.de/> unten in
  der Seitenleiste.

### Geändert

- Die Seite liegt jetzt unter <https://cheatsheets.schmaralde.de/>. Impressum &
  Datenschutz nennen die neue Adresse.

### Behoben

- Ein kaputter Anker in der Adresse (z. B. `?s=apt#%`) löst keinen Skriptfehler mehr aus; die Seite springt dann
  einfach nicht.
- Nach einer Aktualisierung zeigte der Browser oft noch die alte Version, bis die
  Seite neu geladen wurde (teils nur mit STRG+F5). Die neue `.htaccess` lässt den
  Browser jede Datei kurz beim Server prüfen (`Cache-Control: no-cache`).

### Intern

- Browsertest `tests/browser.mjs` (läuft mit `tests/run.sh`): präparierte `?s=`- und `#`-Parameter, Suche mit
  Sonderzeichen; kein eingeschleuster Code, keine Anfragen an fremde Server.
- Browsertest gibt geprüfte Werte maskiert aus: Das Nullbyte aus dem `?s=%00`-Fall landete roh in der Ausgabe, und
  `grep` hielt sie für binär.
- Automatische Prüfung (Syntax, JSON, lokale Links) in einem Container.

## [1.2.0] – 2026-10-14

### Hinzugefügt

- Seite „Impressum & Datenschutz“ (`impressum.html`), verlinkt unten in der
  Seitenleiste.

## [1.1.0] – 2026-10-05

### Hinzugefügt

- Eigenes SVG-Iconset unter `assets/icons/`: Favicon (passt sich dem hellen
  bzw. dunklen Systemschema an) und maskierbares App-Icon, dazu PNG-Varianten
  für `apple-touch-icon` und das Manifest.
- Web-App-Manifest (`manifest.webmanifest`) und Logo in der Navigationsleiste.

### Behoben

- Filter innerhalb eines Cheatsheets blendete in der mobilen Kartenansicht
  keine Zeilen aus (nur der Zähler änderte sich).

## [1.0.1] – 2026-10-05

### Hinzugefügt

- Versionsnummer in der Navigationsleiste neben dem Theme-Umschalter.

## [1.0.0] – 2026-10-04

Erste öffentliche Version auf GitHub.

### Hinzugefügt

- Startseite mit Übersicht aller Kategorien und Cheatsheets; einzelne
  Cheatsheets über `?s=<id>` mit Sprungmarken zu den Abschnitten.
- Suche in der Seitenleiste, Filter innerhalb eines Cheatsheets (Taste `/`),
  Kopier-Knopf für jeden Befehl.
- Hell-/Dunkel-Modus (folgt dem System, umschaltbar, gespeichert) ohne
  Aufflackern beim Laden.
- Barrierefreiheit: Tastaturbedienung, sichtbarer Fokus, Sprunglink,
  ARIA-Labels, `prefers-reduced-motion`, mobile Kartenansicht, Druck-Layout.
- Strikte Content-Security-Policy und Allowlist-Bereinigung der nachgeladenen
  Cheatsheet-Inhalte.
- Neue Cheatsheets: Chocolatey, DNF, GPG, jq, keytool, kubectl,
  Linux-Grundlagen, Markdown, MySQL, Netzwerk, Nmap, OpenSSL, PostgreSQL,
  SQLite, tmux, winget.
- Lizenz GPLv3, Anleitung für Beitragende (`CONTRIBUTING.md`) und dieses
  Changelog.

### Geändert

- Alle Cheatsheets auf ein einheitliches HTML-Muster umgestellt (Abschnitte
  mit zweispaltigen Tabellen) und zentral in `cheatsheets/config.json`
  registriert.
- Code aufgeteilt in `assets/style.css`, `assets/theme.js` und `assets/app.js`
  (ersetzt `cheatsheet-manager.js`).

[Unveröffentlicht]: https://github.com/listiges-kaenguru/cheatsheets/compare/v1.3.0...HEAD
[1.3.0]: https://github.com/listiges-kaenguru/cheatsheets/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/listiges-kaenguru/cheatsheets/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/listiges-kaenguru/cheatsheets/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/listiges-kaenguru/cheatsheets/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/listiges-kaenguru/cheatsheets/releases/tag/v1.0.0
