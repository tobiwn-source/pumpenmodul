# Pumpenmodul

Bedienseite für das Pumpenmodul v2: Einlernen der Dosierpumpe, Kalibrieren mit der Spritze,
Hubprofil (Geräusch), Diagnose und Firmware-Update. Die Seite läuft in Chrome und verbindet sich
über Bluetooth oder ein USB-C-Kabel mit dem Modul.

| Datei | Inhalt |
|---|---|
| `index.html` | die Bedienseite (eine Datei, ohne weitere Abhängigkeiten) |
| `firmware.bin` | aktuelle Firmware, wird von der Seite beim Update geladen |
| `firmware.json` | Version, Größe und Prüfsumme der Firmware |

Neue Firmware veröffentlichen: `firmware.bin` und `firmware.json` hier ersetzen.

Für den Notfall: Unter „Diagnose → Einstellungen sichern“ lassen sich eingelernte Pumpe,
Kalibrierung und Hubprofil als Datei speichern und auf ein Ersatzmodul übertragen.
Ab Firmware v2-2026-12-01 hält das Modul seine Einstellungen außerdem doppelt
(USERROW und EEPROM) und läuft mit der Sicherungskopie weiter, wenn eine Kopie beschädigt ist.

Als Webseite erreichbar ist das Repo erst, wenn es öffentlich ist und unter
Settings → Pages der Branch `main` gewählt wurde. Adresse dann:
https://tobiwn-source.github.io/pumpenmodul/
