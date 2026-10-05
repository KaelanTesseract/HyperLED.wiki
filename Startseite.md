# HyperLED-Wiki

🇬🇧 [**English**](Home) · 🇩🇪 **Deutsch**

![Weboberfläche von HyperLED](images/de-light.png)

**HyperLED** macht aus einem kleinen ESP32-S3-Board eine smarte Steuerung für adressierbare LED-Streifen und LED-Panels. Bedient wird sie von jedem Handy, Tablet oder Computer im Heimnetz: **keine Cloud, kein Konto, keine App nötig**. HyperLED hat rund 30 Effekte, Szenen, Zeitpläne, Uhr und Wetter für LED-Panels, Home-Assistant-Anbindung und ein Plugin-System.

Dieses Wiki führt dich durch alles, was du brauchst, vom Einkauf der Teile bis zur Smart-Home-Automatisierung. Es beschreibt die **Version 0.3.000**.

## Wo fange ich an?

| Ich möchte … | Lies |
|---|---|
| wissen, was ich kaufen muss | [Was du brauchst](Was-du-brauchst) |
| die LEDs sicher anschließen | [Verkabelung und Strom](Verkabelung-und-Strom) |
| HyperLED auf den ESP32 bringen | [Firmware installieren](Firmware-installieren) |
| die ersten LEDs zum Leuchten bringen | [Erstes Licht](Erstes-Licht) |
| die Weboberfläche verstehen | [Rundgang durch die Weboberfläche](Weboberflaeche-Rundgang) |

## Alles andere

- **Im Alltag:** [Effekte, Farben und Segmente](Effekte-Farben-Segmente) · [Szenen, Playlists und Zeitpläne](Szenen-Playlists-Zeitplaene) · [Panels und Elemente (Uhr, Text, Wetter)](Panels-und-Elemente)
- **Größer werden:** [Mehrere Geräte (Master und Slaves)](Mehrere-Geraete) · [Taster und Schalter](Taster-und-Schalter) · [Home Assistant und MQTT](Home-Assistant-und-MQTT) · [Plugins](Plugins-nutzen)
- **Pflege:** [Updates, Sicherung und Zurücksetzen](Updates-Sicherung-Reset) · [Probleme und Lösungen](Problemloesung)
- **Für Entwickler:** [Für Entwickler](Fuer-Entwickler)

## Was steckt drin?

- **Effekte:** Regenbogen, Feuer, Plasma, Lauflicht, Konfetti, Matrix-Regen und viele mehr, mit Geschwindigkeit, Intensität und Paletten.
- **Segmente:** Ein Streifen wird in Zonen geteilt, die jeweils einen eigenen Effekt und eine eigene Farbe haben.
- **Szenen:** Eine Lichtstimmung speichern, mehrere hintereinander abspielen oder nach Zeitplan einschalten.
- **Panels:** HUB75-Panels und LED-Matrizen zeigen Uhr, Datum, Text, Lauftext, Wetter und Bilder.
- **Mehrere Geräte:** Weitere ESP32-Boards per Kabel oder Funk (ESP-NOW) verbinden und alles an einer Stelle steuern.
- **Smart Home:** MQTT mit automatischer Erkennung in Home Assistant.
- **Plugins:** Kleine Dateien, die einen Wert aus dem Netzwerk lesen (zum Beispiel den Fortschritt eines 3D-Druckers) und als Licht zeigen.
- **Sichere Stromversorgung:** Ein automatischer Helligkeitsbegrenzer schützt dein Netzteil.

## Gut zu wissen

- HyperLED ist **frei und Open Source** ([EUPL-1.2](https://github.com/KaelanTesseract/HyperLED/blob/main/LICENSE)). Quellcode: [github.com/KaelanTesseract/HyperLED](https://github.com/KaelanTesseract/HyperLED).
- Einen Fehler gefunden oder eine Idee? Eröffne ein [Issue](https://github.com/KaelanTesseract/HyperLED/issues).
- Die Bilder in diesem Wiki zeigen die Weboberfläche auf Deutsch. Sie spricht auch Englisch und Russisch (*Einstellungen → System → Sprache*).
