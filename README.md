# HA-Blueprints

Sammlung eigener [Home Assistant](https://www.home-assistant.io/) Blueprints für Automationen.

## Enthaltene Blueprints

### Bewegungsmelder mit Ambientelicht

**Datei:** [`bewegungsmelder_ambientelicht.yaml`](bewegungsmelder_ambientelicht.yaml)

Steuert Ambientelichter anhand eines Bewegungsmelders und bietet optional:

- Hauptlichter
- einen Helligkeitssensor und eine Helligkeitsschwelle
- automatische Nachlaufzeit
- RGB-Farbe oder Farbtemperatur
- Helligkeit nach Uhrzeit
- sanfte Ein- und Ausblendübergänge
- regelmäßiges Nachregeln eingeschalteter Ambientelichter

Die Ambientelichter werden bei erkannter Bewegung eingeschaltet oder wieder eingeschaltet, wenn ein Hauptlicht ausgeschaltet wird. Nach Ablauf der Nachlaufzeit werden sie wieder ausgeschaltet.

Weitere Informationen finden sich direkt in den Eingaben und Beschreibungen des Blueprints.

### Thermostat – externer Temperatursensor & Fenster

**Datei:** [`thermostat_externer_sensor_fenster.yaml`](thermostat_externer_sensor_fenster.yaml)

Synchronisiert regelmäßig die Temperatur eines externen Sensors mit einem Thermostat und steuert das Thermostat in Abhängigkeit von geöffneten Fenstern.

Funktionen:

- externe Temperatur in ein Number-Entity schreiben
- optionales „Externer Sensor aktiv“-Flag setzen
- Unterstützung für Umrechnungsfaktoren
- regelmäßig oder bei Änderungen aktualisieren
- Thermostat verzögert ausschalten, wenn ein Fenster geöffnet wird
- Thermostat verzögert wieder einschalten, sobald alle Fenster geschlossen sind
- frei wählbarer Modus beim Wiedereinschalten

## Installation

1. Repository in Home Assistant als Blueprint-Repository hinzufügen:

   **Einstellungen → Automatisierungen & Szenen → Blueprints → Blueprint importieren**

2. Alternativ eine der YAML-Dateien manuell in den Ordner `/config/blueprints/automation/` kopieren.

3. Anschließend in Home Assistant eine neue Automatisierung auf Basis des gewünschten Blueprints erstellen.

## Verwendung

Der jeweilige Blueprint führt durch die verfügbaren Eingaben. Je nach Auswahl werden zusätzliche Optionen eingeblendet.

Vor der Verwendung sollten die ausgewählten Entitäten in Home Assistant existieren und verfügbar sein.

## Hinweise

- Die Blueprints sind auf die eigene Nutzung ausgelegt und können je nach Gerät, Integration und Thermostat-Unterstützung angepasst werden.
- Änderungen an den YAML-Dateien werden erst nach einem Neustart oder erneuten Laden der Automatisierungsdateien in vollem Umfang aktiv.
- `version`-, `source_url`- oder `author`-Informationen können bei Bedarf direkt in den Blueprints ergänzt werden.

## Lizenz

Dieses Projekt ist unter der [MIT-Lizenz](LICENSE) lizenziert.
