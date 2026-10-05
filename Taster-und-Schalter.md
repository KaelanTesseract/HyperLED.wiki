# Taster und Schalter

Du kannst das Licht mit einem **Taster** oder **Kippschalter** schalten, zum Beispiel neben einer Tür. HyperLED hat dafür **zwei Eingänge**.

## Verdrahtung

Schließ jeden Taster oder Schalter zwischen dem Eingangspin und **GND** an. HyperLED schaltet den internen Pull-up-Widerstand des Pins ein, du brauchst also keine zusätzlichen Teile.

| Eingang | Voreingestellter Pin (ESP32-S3) |
|---|---|
| **Eingang 1** | **GPIO 39** |
| **Eingang 2** | **GPIO 40** |

```
ESP32 GPIO 39 ──[ Taster ]── GND
```

## Einschalten

Öffne **Geräte → LED-Hardware → Hardware-Eingänge** und schalte den Eingang ein, den du benutzt. Wähle seinen **Typ**:

![Hardware-Eingänge](images/de-led-hardware.png)

| Typ | Verhalten |
|---|---|
| **Taster (Halten zum Dimmen)** | Ein **kurzer Druck** (unter einer halben Sekunde) schaltet das Licht ein oder aus. **Gedrückt halten** dimmt: Die Helligkeit ändert sich weich nach oben oder unten, solange du hältst. Beim nächsten Halten geht es in die andere Richtung. |
| **Schalter (An / Aus)** | Jedes Mal, wenn der Schalter **umgelegt** wird (in beide Richtungen), schaltet das Licht ein oder aus. |

Speichere mit **LED-Konfiguration speichern**.

> Die Taster steuern das **erste Segment** (das erste in deiner Segmentliste). Für mehr nimm Home Assistant (siehe unten).

## In Home Assistant

Jeder eingeschaltete Taster erscheint in Home Assistant als **Ereignis** mit den Ereignisarten `kurz` (kurzer Druck), `lang` (Halten) und `umgelegt` (Schalter umgelegt). Du kannst sie für beliebige Automatisierungen nutzen, zum Beispiel um woanders eine Lampe umzuschalten. Am Controller tut der Taster weiterhin, was er getan hat. Siehe [Home Assistant und MQTT](Home-Assistant-und-MQTT).

## Nächster Schritt

[Home Assistant und MQTT](Home-Assistant-und-MQTT)
