# Tourne Control 3.6.2

**Aktuelle Veröffentlichung ohne BETA-Kennzeichnung** · ESPHome-Dashboard für das GUITION-4848S040 (ESP32-S3, 480 × 480 Pixel)

[**Einrichtungsassistent**](https://huehnerfluesterer.github.io/tourne-control/einrichten.html) · [**Bilder und Funktionen**](https://huehnerfluesterer.github.io/tourne-control/demo.html) · [**Installationsanleitung (PDF)**](docs/ANLEITUNG.pdf) · [**Anleitung als Markdown**](docs/ANLEITUNG.md)

> **Status:** Dies ist die regulär benannte Version **3.6.2**. Die YAML wurde auf Struktur, Abhängigkeiten und Bilddateien geprüft. Eine vollständige ESPHome-Kompilierung und ein systematischer Praxistest aller 16 Gerätevarianten sind noch **nicht** nachgewiesen. Die Versionsbezeichnung ist keine Zertifizierung der Hardwarekompatibilität.

## Das Display

![Tourne Control – echtes Foto der Startseite](assets/fotos/display-startseite-v3-6.jpg)

*Echtes Displayfoto mit der vorherigen Klima-Fußleiste (V3.6). In V3.6.2 sind Innen und Außen als zwei gleich große Kacheln in das 2×3-Raster integriert.*

| Aktuelle Startseite | Hauptmenü |
|:--:|:--:|
| ![Sechs Kacheln, Softwarevorschau](assets/vorschau/startseite-6-kacheln.png) | ![Vier-Punkte-Menü, Softwarevorschau](assets/vorschau/hamburger-4-punkte.png) |

*Softwarevorschauen zeigen die aktuelle Gestaltung. Keine Fotos von exakt dieser Release-Firmware.*

Die Startseite zeigt **sechs gleich breite Kacheln**: Wasser, Batterie, Solar, Ladegerät, Innenklima und Außentemperatur. Das **Hamburger-Menü gibt es nur auf der Startseite** und enthält genau vier Punkte: Verbrauch, Meldungen, Klimasensoren und Einstellungen. Auf Unterseiten führt links oben ein Zurück-Pfeil zur übergeordneten Seite. Es gibt dort keine untere Menü- oder Klimaleiste.

## Funktionen mit Displayfotos

### 💧 Frischwasser – SuperSense SSBT

![Echtes Frischwasser-Display](assets/fotos/display-frischwasser-v3-5.jpg)

*Echtes Foto einer älteren Firmware mit der früheren unteren Menüleiste. Die aktuelle V3.6.2 hat keine untere Menüleiste auf Unterseiten.*

Der SuperSense liefert Wasserstand und einen aus der eingestellten Tankgröße abgeleiteten Literwert. Die Tankfüllung wird **von unten nach oben** innerhalb der Tankkontur angezeigt. Weitere Felder: Tankgröße, errechnete Restreichweite, Wassertemperatur (`-- °C`, nicht angeschlossen) und Verbrauchsmenge. **Der SuperSense-Autostart nutzt die getestete GATT-Startsequenz `0E 01 02 03 04 05 06`.** Die Kalibrierung mit Referenzwert 2500 stammt aus einem Kanister-Test; **vor dem Einsatz am realen Wohnmobiltank prüfen und neu kalibrieren**.

Der Wasserverbrauch wird aus der Füllstandsentnahme über 15-Minuten-Zeitfenster geschätzt. Erst nach ausreichender Historie ist eine 24-Stunden-Aussage sinnvoll. Nach Neustarts oder längeren Messausfällen beginnt die Historie neu.

### 🔋 Batterie – Victron SmartShunt

![Echtes Batterie-Display](assets/fotos/display-batterie-aelter.jpg)

*Früheres echtes Displayfoto. In 3.6.2 sind die Messwerte in den neueren abgerundeten Info-Kacheln angeordnet.*

Anzeige von Ladezustand (%) sowie Spannung (V), Strom (A) und verbrauchter Kapazität (Ah). Die Ah-Angabe stammt vom **SmartShunt-Zähler seit dessen Synchronisation/Vollladung**, nicht automatisch aus den letzten 24 Stunden. Der Batteriefluss in der Verbrauchsübersicht wird aus Batteriespannung × Strom berechnet und zeigt die **Nettoleistung an der Batterie**, nicht den gesamten Verbrauch aller 12-V-Geräte.

### ☀️ Solar – Victron SmartSolar MPPT

![Echtes Solar-Display](assets/fotos/display-solar-aelter.jpg)

*Früheres echtes Displayfoto; das aktuelle Design verwendet zusätzlich große Symbole und Kacheln.*

Anzeige von PV-Leistung (W), Ladestrom (A), Batteriespannung (V), Tagesertrag (kWh) und Ladestatus. Der Tagesertrag wird direkt aus dem vom MPPT bereitgestellten `YIELD_TODAY`-Wert gelesen.

### 🔌 Ladegerät – Victron Blue Smart IP22

![Echtes Ladegeräte-Display](assets/fotos/display-ladegeraet-aelter.jpg)

*Früheres echtes Displayfoto; in der aktuellen Ansicht werden die Informationen in Kacheln dargestellt.*

Anzeige von DC-Ladeleistung (W), Batteriespannung (V), Ladestrom (A) und Ladestatus. Je nach Ladegerät und BLE-Protokoll kann die Kompatibilität abweichen; vorgesehen ist der im Projekt verwendete Victron-BLE-Datentyp.

### 🌡️ Klima – Shelly BLU H&T

**Innen:** Temperatur (°C) und Luftfeuchtigkeit (%). **Außen:** Temperatur (°C). Die Startkacheln stehen immer auf der Startseite. Ein noch nicht zugeordneter Sensor zeigt `--`; es werden keine Beispielwerte im laufenden Display vorgetäuscht.

Über **Hamburger → Klimasensoren → Bluetooth-Gerät auswählen** lassen sich ein Shelly für innen und ein weiterer für außen zuordnen. Das System verarbeitet derzeit **unverschlüsselte BTHome-v2-BLE-Werbesignale**. Bei aktivierter Verschlüsselung ist diese direkte Auswertung noch nicht implementiert. Die Zuordnung wird auf dem Gerät gespeichert.

### 📊 Verbrauch

![Softwarevorschau der Verbrauchsseite](assets/vorschau/verbrauch.png)

*Softwarevorschau mit Beispielzahlen; nicht die echten Messwerte deines Displays.*

Fünf Felder: Batteriefluss (W), Wasserverbrauch (L), Solar-Tagesertrag (kWh), entnommene Ah und geschätzte Wasserreichweite (Tage). Die Wasserverbrauchshistorie wird derzeit nur im RAM gespeichert. Reichweitenwerte sind Schätzungen.

### 🔔 Meldungen

![Softwarevorschau der Meldungsseite](assets/vorschau/meldungen.png)

*Softwarevorschau mit fiktiven Warnungen; die reale Anzeige entsteht aus den Sensorwerten.*

Aktive Wasser- und Batteriewarnungen verwenden die unter **Einstellungen → Warnschwellen** gesetzten Grenzwerte. Hinzu kommen nach vorherigem Empfang erkannte Datenstörungen von SuperSense und SmartShunt sowie Ladegerät-Ereignisse. Ein Verlauf bewahrt maximal 20 Ereignisse im RAM; nach Neustart wird er geleert. Bei Entwarnung wird die aktive Meldung ausgeblendet und die Zustandsänderung protokolliert. Es wird **kein roter Punkt mehr am Hamburger-Menü** angezeigt.

### 📶 Bluetooth-Umgebung und Diagnosen

Tippen auf das Bluetooth-Symbol der Startseite öffnet eine BLE-Umgebungsliste. Sie zeigt Gerätenamen (sofern ausgesendet), MAC-Adresse und RSSI-Empfangsstärke. Es können bis zu 30 erkannte BLE-Geräte verwaltet werden; die Liste zeigt sechs Einträge pro Seite. **Klassische Bluetooth-Geräte ohne BLE-Werbesignale erscheinen nicht.**

Die Einstellungen führen zu Tankgröße, SuperSense-Diagnose, Victron-Geräten und Warnschwellen. Die Day/Night-Tasten ändern die Displayhelligkeit.

![Echtes Foto der Einstellungen](assets/fotos/display-einstellungen-aelter.jpg)

*Früheres reales Displayfoto. Die aktuellen Unterseiten benutzen nur den Zurück-Pfeil und keine Fußnavigation.*

## Installation: in drei Schritten

1. [**Einrichtungsassistent auf GitHub Pages öffnen**](https://huehnerfluesterer.github.io/tourne-control/einrichten.html). Vorhandene Geräte auswählen, **Bluetooth-MAC** und bei Victron die **32-stelligen BLE-Schlüssel** eingeben; optional Startkachel-Namen ändern. Der Generator unterstützt 16 Kombinationen aus SuperSense, SmartShunt, SmartSolar und IP22, einschließlich der Shelly-/BLE-Basis ohne diese vier Geräte.
2. ZIP lokal herunterladen, **entpacken** und `camper-control.yaml`, `secrets.yaml` sowie alle PNG-Dateien zusammen in den ESPHome-Konfigurationsordner kopieren. Für die manuelle Einrichtung unter [`firmware/`](firmware/) liegt die unveränderte Vollkonfiguration, und [`secrets.example.yaml`](firmware/secrets.example.yaml) ist **nur ein Beispiel**.
3. ESPHome-Konfiguration prüfen und die Firmware per **USB** auf das GUITION-4848S040 installieren. Nach dem Start die Bluetooth-Werte, Tankgröße, Kalibrierung und gegebenenfalls Shelly-Zuordnung kontrollieren.

Details mit Fehlersuche: [**Installationsanleitung**](docs/ANLEITUNG.md) oder [**PDF**](docs/ANLEITUNG.pdf).

**Sicherheits- und Datenschutz-Hinweis:** `secrets.yaml` enthält persönliche Geräteadressen und Victron-Schlüssel. **Niemals nach GitHub hochladen**, auch nicht in Screenshots oder Logdateien. In `.gitignore` ist die Datei ausgeschlossen. Im Browser werden die eingegebenen Geheimnisse nur lokal zur Download-Datei verarbeitet. Die ESPHome-Installation per USB ist in dieser Konfiguration vorgesehen (kein konfiguriertes WLAN/API/OTA).

## Repository-Aufbau

```text
.
├── README.md
├── einrichten.html           # Offlinefähiger Generator, 16 Kombinationen
├── index.html               # GitHub-Pages-Startseite
├── demo.html                # Bebilderte Funktionsübersicht
├── firmware/
│   ├── camper-control.yaml  # Vollausstattung, aktuelle Version 3.6.2
│   ├── secrets.example.yaml # Platzhalter, niemals echte Schlüssel hochladen
│   └── *.png                # PNGs, direkt neben der YAML erforderlich
├── assets/
│   ├── fotos/               # Echte, teilweise ältere Displayfotos
│   └── vorschau/            # Als Vorschau gekennzeichnete Illustrationen
├── docs/
│   ├── ANLEITUNG.md
│   └── ANLEITUNG.pdf
├── CHANGELOG.md
└── .gitignore
```

## Technischer Status und Grenzen

- ESPHome-Basis: ESP32-S3 (ESP-IDF), LVGL, BLE-Tracker und SuperSense-BLE-Client.
- Victron via externem ESPHome-Komponent: [`Fabian-Schmidt/esphome-victron_ble`](https://github.com/Fabian-Schmidt/esphome-victron_ble). Der erste Build benötigt dafür und für Schriftarten eine Internetverbindung auf dem Build-Rechner.
- Die **aktuelle Versionsbezeichnung** enthält kein „BETA“. Trotzdem ist der vollständige Firmware-Build noch nicht unabhängig verifiziert; die Sensor-Kalibrierung und BTHome-Auswertung müssen mit echter Hardware geprüft werden.
- Nicht ausgewählte Messgeräte bleiben als leere `--`-Kacheln sichtbar. Das verhindert unnötige Änderungen am festen Layout und an den Messwert-IDs.
- **Keine Cloud** für die Anzeigen vorgesehen, kein vorkonfiguriertes WLAN.

## Version

**Tourne Control 3.6.2** · 3. Dezember 2026 · [Änderungsübersicht](CHANGELOG.md)
