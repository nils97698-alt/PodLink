# Datenschutz – PodLink

**PodLink sammelt keine persönlichen Daten und sendet nichts ins Internet.** Die App baut keine Internetverbindung auf,
hat kein Konto, keine Werbung und keine Statistik. Alles bleibt auf deinem PC.

## Welche Daten PodLink verarbeitet

| Daten | Wozu | Wo |
|---|---|---|
| Bluetooth-Funksignale von Kopfhörern in der Nähe (Modell, Akkustand, Ladezustand, Ohr-Sensor, Signalstärke) | Akku-Anzeige, Ohrerkennung, nur deine eigenen Kopfhörer erkennen | nur im Arbeitsspeicher |
| Name und Modell deiner gekoppelten Kopfhörer (aus Windows) | Name in der Anzeige | nur im Arbeitsspeicher |
| Einstellungen (z. B. Autostart, Design, Sprache, eigene Gerätenamen) | deine Einstellungen merken | `%LOCALAPPDATA%\PodLink\settings.json` |
| Akku-Verlauf deiner Geräte (Akkustand und Uhrzeit, höchstens 10 Tage) | Grafik unter „Batterie“ | `%LOCALAPPDATA%\PodLink\battery-history.json` |
| Protokoll mit technischen Ereignissen | Fehlersuche | `%LOCALAPPDATA%\PodLink\Logs` (höchstens etwa 2 MB) |

## Weitergabe

PodLink gibt keine Daten an Dritte weiter.

## Berechtigungen

- **Bluetooth:** um die Funksignale der Kopfhörer zu empfangen und sie zu verbinden.
- **Autostart:** damit PodLink beim Anmelden im Hintergrund startet (abschaltbar).
- **Medien-Steuerung:** um bei der Ohrerkennung Musik zu pausieren und fortzusetzen.

## Löschen

Beim Deinstallieren werden Einstellungen, Akku-Verlauf und Protokoll gelöscht. Von Hand: den Ordner
`%LOCALAPPDATA%\PodLink` löschen.

---

**English:** PodLink collects no personal data and never connects to the internet. Bluetooth signals of nearby
headphones are processed in memory only. Settings, a battery history (up to 10 days) and a small technical log are
stored locally in `%LOCALAPPDATA%\PodLink`. Nothing is shared with anyone. Uninstalling removes everything.
