# MD_Libs

#Archived
## Build und Grundgerüst

#Version
- 0.1.0

#Date
- 11.11.2026

#Info
Beide Apps bauen mit esbuild, MD_Libs existiert als Paket. Noch kein Code ausgelagert.

### MD_Libs

- [x] ~Repo anlegen => `@zang3th/md-libs`~
- [x] ~Initialisieren => README.md, AGENTS.md~
- [x] ~Harness: Lint, Typen, `node:test`, Coverage, CI auf drei Plattformen~
- [x] ~`harness/build` (App bündeln, Module für Unit-Tests bündeln)~

### MD_Calendar

- [x] ~ES-Module + esbuild, `npm run build` / `verify`~
- [x] ~SortableJS + dayjs über npm, `vendor/` bereinigen~
- [x] ~Hinweis bei fehlendem Build, Architektur-Checker auf `import`-Pfade~
- [x] ~Architecture, D8 + README aktualisieren~

### MD_Manager

- [x] ~ES-Module + esbuild, `npm run build` / `verify`~
- [x] ~SortableJS über npm~
- [x] ~Gemerkte Dateien bleiben erhalten, E2E + Baselines unverändert grün~
- [x] ~README aktualisieren~

#Archived
## Applikationskern

#Version
- 0.2.0

#Date
- 11.11.2026

#Info
Logik ohne DOM: Undo, Speichern, Dateizugriff, Suche, Daten.

### Undo und Speichern

- [x] ~`core/history` + `core/controls`~
- [x] ~`platform/storage` mit Vertragssuite + Fakes~
- [x] ~`platform/handles` + `platform/startup`~
- [x] ~`platform/session` (Speichern, externe Änderungen, Konflikte)~

### Suche und Daten

- [x] ~`core/search` + `core/inline` mit Differenztest gegen MD_Manager~
- [x] ~`core/dates`~
- [x] ~`core/text` + `core/markdown`, Calendar-Parser umstellen (Golden Files bitgleich)~

### Integration

- [x] ~MD_Calendar umstellen + doppelte Tests entfernen~
- [x] ~MD_Manager umstellen, E2E + Baselines unverändert grün~

#Archived
## UI und Harness

#Version
- 0.3.0

#Date
- 11.11.2026

#Info
DOM-Bausteine mit puren Kernen und der gemeinsame Test-Harness.

### UI

- [x] ~`ui/notifications` + `ui/tooltips`~
- [x] ~`platform/audio` (Arpeggio + Sweep-Duo als Presets)~
- [x] ~`ui/keymap` (Kürzel als Daten) + `ui/dom`~
- [x] ~`ui/sortable`~
- [x] ~`ui/popover` (Platzierung schwebender Elemente)~

### Harness

- [x] ~Architektur-Checker, Icon-Test + ESLint-Config auslagern~

### Integration

- [x] ~MD_Calendar umstellen, CSS an die gemeinsame Struktur anpassen~
- [x] ~MD_Manager umstellen, E2E + Baselines unverändert grün~

### Release

- [x] ~Zeilenbilanz messen~
- [x] ~Docs + README aller drei Repos aktualisieren~

## Einheitliche Schnittstellen

#Version
- 0.4.0

#Date
- 11.11.2026 - 12.11.2026

### Schnittstellen

- [x] ~Alles mit Zustand über `create(options)` => `search.create`, `audio.create`, `sortable.create`~
- [x] ~Werkzeuge der App im Options-Objekt => `build({ esbuild, root })`, `createChecker({ ts, root })`, `storageContract({ name, setup })`~
- [x] ~`startup.missingApis({ window, apis })`: Funktionen ausdrücklich als `name()` statt Namensraten~
- [x] ~Klänge raus aus MD_Libs, die Apps definieren ihre eigenen~

### Module

- [x] ~`core/controls` => `history.controls`~
- [x] ~`core/text` + `core/inline` => `core/markdown`~
- [x] ~`ui/dom` intern, `search.prepare`/`score`, `storage.stampOf` + `sortable.defaults` nicht mehr öffentlich~
- [x] ~Harness: sieben Einstiegspunkte => `build`, `testing`, `checks`~

### Verschiedenes

- [x] ~`ui/popover` schließen: Klick außerhalb, Escape, `aria-expanded`~
- [x] ~`platform/session` prüft selbst auf externe Änderungen (Intervall, Fokus, Sichtbarkeit) und liest die Dateien beim Öffnen~
- [x] ~`platform/session` warnt vor dem Verlassen, in MD_Manager nur per Option~
- [x] ~`core/markdown`: Prüfung auf ungültige Zeichen aus MD_Manager übernehmen~
- [x] ~Gemeinsame jsconfig-Basis für beide Apps~
- [x] ~`core/dates`: Zeiträume (Anfang + nächster Zeitraum für Tag, Woche, Monat, Quartal, Jahr mit Schrittweite) aus dem Archiv von MD_Manager~
- [x] ~MD_Manager: eigenes `escapeHtml` in `ui/search.js` durch `markdown.escapeHtml` ersetzen~
- [x] ~Typprüfung eines `checkJs`-Konsumenten (Plan 5.1.9)~
- [x] ~Plan: `maxNodeModuleJsDepth` korrigieren, leeren Abschnitt 4 entfernen~

### Integration

- [x] ~MD_Calendar + MD_Manager umstellen~
- [x] ~README, Plan + AGENTS aktualisieren~
- [x] ~Weitere Punkte in MD_Calendar + MD_Manager umstellen, E2E + Baselines unverändert grün~

#Pinned
## App-Integration

#Version
- 0.5.0

#Date
- 12.11.2026 - 30.11.2026

### Allgemeines

- [x] ~AGENTS: Zweck von MD_Libs auf künftige Apps erweitert~
- [x] ~README + Deklarationen aktualisieren~

### Bugs und Verbesserungen

- [x] ~Generierte Deklarationen in `types/` ergänzen + Konsumentenprüfung gegen installierte Kopie~
- [x] ~Tests: Tagesschlüssel über den ganzen Bereich 0100–9999, Jahre unter 1000 vierstellig~
- [x] ~Tests: begrenzte Suche liefert den Anfang der vollen Rangfolge, auch bei Gleichständen und nach Narrowing~
- [x] ~Tests: Architektur-Checker prüft Dateien in Unterordnern, Kommentare und Strings sind kein Code~
- [x] ~Verwaiste Handles nach Browser-Update (Brave 1.100): Berechtigungsabfrage bricht nach 5 s mit `TimeoutError` ab statt ewig zu hängen~
- [x] ~`handles`: Vergleich vom neuen Handle aus, nicht vergleichbare Einträge gelten als verschieden~
- [x] ~`markdown.links`: keine Links in E-Mail-Adressen~
- [x] ~`markdown`: ein Muster für Markdown-Links in `links` + `inline`~
- [x] ~`ui/linkfield`: kein erzwungenes Layout pro Tastendruck~

### Module

- [x] ~`core/json` (versionierte JSON-Dokumente, stabile Schlüsselreihenfolge)~
- [x] ~`platform/jsonFile` (Read-Modify-Write eines JSON-Dokuments im Adapter) + `platform/device` (ID des Browserprofils)~
- [x] ~`ui/recent` (zuletzt geöffnet für die Startseite) + `ui/segmented` (Auswahl + Indikator)~
- [x] ~`markdown.links` (Links im Fließtext)~
- [x] ~`ui/linkfield` (Links in Textfeldern markieren)~
- [x] ~`ui/linkfield`: klickbare Ansicht aus dem Eintragsdialog von MD_Calendar~
- [x] ~Backdrop-Klicks zentral auslagern~

### Schnittstellen

- [x] ~`storage.probe` (`granted`, `denied`, `missing`) + `storage.fingerprint` (SHA-256)~
- [x] ~`startup.reloadFlag` (Startseite statt letztem Dokument nach einem Reload)~
- [x] ~`notifications.text` als Template-Tag, Zeilenumbrüche + hervorgehobene Werte auch im Titel~
- [x] ~`build({ define })` für Konstanten wie `APP_VERSION`~
- [x] ~`history.create({ fingerprint })`: Rückkehr zu einem früheren Zustand verwirft die Schritte dazwischen (ab- und wieder anhaken, verschieben und zurück) + `history.fingerprint(texts)` (cyrb53)~
- [x] ~`coalesce`-Schlüssel an Aktionen: direkt aufeinanderfolgende werden ein Schritt, außer dazwischen wurde gespeichert~
- [x] ~`notifications`: `tone` (`warning`, `success`) für Buttons~
- [x] ~`storage.ensurePermission` + `storage.probe` brauchen `window` (Timer), fragen immer zuerst, Option `query` entfällt~
- [x] ~`session`: `saved` übergibt die geschriebenen Texte~

## Weiterentwicklung

#Version
- 0.6.0

#Date
- TBD

### Allgemeines

### Bugs und Verbesserungen