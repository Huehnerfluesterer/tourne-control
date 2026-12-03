# Tourne Control 3.6.2 auf GitHub veröffentlichen

Die Dateien dieses ZIP sind bereits so organisiert, dass GitHub Pages sie direkt bereitstellen kann.

## Bestehendes Repository aktualisieren

1. Öffne dein Repository `https://github.com/Huehnerfluesterer/tourne-control`.
2. Sichere gegebenenfalls den bisherigen Stand über einen Git-Commit oder ein ZIP.
3. Ersetze den alten GitHub-Website- und Firmware-Inhalt durch **den gesamten Inhalt dieses Release-ZIP**. Die Ordnerstruktur muss erhalten bleiben: `index.html`, `einrichten.html`, `demo.html`, `README.md`, `firmware/`, `assets/`, `docs/` usw. gehören in die Wurzel des Repositorys.
4. Alte Dateien aus früheren Betaversionen, deren Bezeichnungen sich auf eine alte Firmware beziehen, möglichst entfernen oder in ein Archivverzeichnis verschieben. Nicht versehentlich als aktuell verlinken.
5. Unter **Settings → Pages** prüfen, dass GitHub Pages aus Branch `main`, Ordner `/(root)` veröffentlicht.
6. Nach der Veröffentlichung diese Links kontrollieren:
   - `https://huehnerfluesterer.github.io/tourne-control/`
   - `https://huehnerfluesterer.github.io/tourne-control/einrichten.html`
   - `https://huehnerfluesterer.github.io/tourne-control/demo.html`
   - `https://huehnerfluesterer.github.io/tourne-control/docs/ANLEITUNG.pdf`
7. Zur Kontrolle im Einrichtungsassistenten eine **Testkonfiguration ohne reale Schlüssel** herunterladen und prüfen, ob 37 PNG-Dateien und die YAML enthalten sind.

## Sicherheit

**Niemals** eine echte `secrets.yaml` auf GitHub hochladen. Im Release liegt ausschließlich `firmware/secrets.example.yaml` mit Platzhalterwerten. Auch selbst erzeugte ZIP-Pakete können vertrauliche Bluetooth-Schlüssel enthalten und dürfen nicht öffentlich hochgeladen werden.

## Status der aktuellen Version

Es handelt sich um die offizielle Bezeichnung **3.6.2**, ohne Beta-Kennzeichnung. Die ESPHome-Konfiguration ist syntaktisch und hinsichtlich IDs, Varianten und Grafiken geprüft; ein vollständiger ESPHome-Build und ein umfassender Test aller Geräteauswahlen auf Hardware stehen noch aus. Bitte die Betriebsfähigkeit nicht ohne eigenen Test als bestätigt darstellen.
