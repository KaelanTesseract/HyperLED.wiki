# Was du brauchst

Für den ersten Aufbau mit einem LED-Streifen brauchst du nur wenig. Diese Seite listet die Teile auf, erklärt die Auswahl und zeigt, wie du das Netzteil berechnest.

## Die Einkaufsliste

| Teil | Worauf du achten solltest | Wozu |
|---|---|---|
| **Controller-Board** | Ein **ESP32-S3** mit mindestens **4 MB Flash**. HyperLED wird auf dem *Waveshare ESP32-S3-Zero* entwickelt und getestet (4 MB Flash, 2 MB PSRAM). | Das ist das „Gehirn“. Es führt HyperLED und die Weboberfläche aus. |
| **LED-Streifen** | **WS2812B**, 5 V, einzeln ansteuerbar („NeoPixel“). Auch gut: WS2813, WS2815 (12 V). | Das Licht. Andere Typen gehen auch, siehe unten. |
| **Netzteil** | Passende Spannung für deinen Streifen (5 V bei WS2812B) und **genug Strom** (siehe unten). | Die LEDs brauchen viel mehr Strom, als der ESP32 liefern kann. |
| **USB-Kabel** | Ein Datenkabel (nicht „nur laden“), passend zu deinem Board. | Um die Firmware einmal aufzuspielen. |
| **Widerstand** | Etwa 330 Ω (220 bis 470 Ω sind in Ordnung). | Schützt den Datenpin. |
| **Kondensator** | 1000 µF, mindestens 6,3 V (gern 10 V oder 16 V). Auf die Polung achten. | Fängt den Stromstoß beim Einschalten ab. |
| **Kabel** | Dick genug für den Strom (die 5-V- und GND-Leitungen tragen den LED-Strom). | |
| *(optional)* **Pegelwandler** | 74AHCT125, von 3,3 V auf 5 V. | Nur wenn der Streifen flackert, siehe [Verkabelung und Strom](Verkabelung-und-Strom). |

Außerdem brauchst du für die Erstinstallation einen **Computer** (Windows, macOS oder Linux) und ein **WLAN mit 2,4 GHz**. Danach reicht für alles ein Handy.

> **Tipp:** Kauf lieber einen Streifen mit ein paar LEDs mehr, als du glaubst zu brauchen. In HyperLED kannst du jederzeit eine kleinere LED-Anzahl einstellen.

## Welcher ESP32?

HyperLED ist für den **ESP32-S3** gebaut und nur darauf getestet. Andere ESP32-Chips könnten theoretisch laufen, brauchen aber Änderungen im Code. Mehr dazu steht in [Hardware Setup](https://github.com/KaelanTesseract/HyperLED/blob/main/docs/de/03_Hardware_Setup.md) im Repository. Die Anforderungen in Kürze:

- WLAN (2,4 GHz) und ESP-NOW
- mindestens 4 MB Flash (zwei Update-Plätze plus Dateisystem)
- genug RAM für Webserver, Verschlüsselung und Funk gleichzeitig
- für HUB75-Panels: ein Chip, den die Panel-Bibliothek unterstützt

## Welche LEDs?

HyperLED unterstützt viele Typen. Die **WS281x-Familie** (WS2812B, WS2813, WS2815) ist auf echter Hardware getestet und die beste Wahl zum Einstieg. Weitere Typen unterstützt der Code, sie sind aber noch nicht auf Hardware getestet: SK6812 (auch RGBW), APA102/SK9822, WS2801, LPD8806, LPD6803, P9813, TM1814, TM1914, WS2805, SM16825 und mehr, dazu einfache **An/Aus**-Kanäle und **PWM** (1 bis 5 analoge Kanäle, zum Beispiel einfarbige oder Farbtemperatur-Streifen).

LED-**Panels** (HUB75, zum Beispiel 64 × 64) werden mit einer festen Pinbelegung angeschlossen, die dir die Weboberfläche zeigt; siehe [Panels und Elemente](Panels-und-Elemente) und [Mehrere Geräte](Mehrere-Geraete) (ein Panel kann auf einem eigenen Board laufen, einem Slave).

## Das Netzteil berechnen

Eine einzelne WS2812B-LED kann bei vollem Weiß (Rot, Grün und Blau auf voller Helligkeit) etwa **60 mA** ziehen. Also:

> **Strom in Ampere = Anzahl der LEDs × 0,06**

| LEDs | Schlimmster Fall (alles weiß, volle Helligkeit) |
|---|---|
| 30 | 1,8 A |
| 60 | 3,6 A |
| 144 | 8,6 A |
| 300 | 18 A |

Du wirst selten alle LEDs auf vollem Weiß betreiben, und HyperLED hat einen **Helligkeitsbegrenzer**, der den Strom unter der Grenze hält, die du einstellst (siehe [Erstes Licht](Erstes-Licht)). Trotzdem solltest du ein Netzteil wählen, das **mindestens so stark wie deine Grenze** ist, dicke Leitungen nehmen und lange Streifen von beiden Enden einspeisen.

HyperLED rechnet auch selbst mit: Unter *Geräte → LED-Hardware → Stromversorgung* zeigt es das empfohlene Netzteil für die eingegebene LED-Anzahl.

> **Wichtig:** Der ESP32 darf die LEDs **nicht** mit Strom versorgen. Nimm ein richtiges Netzteil für den Streifen und verbinde nur die Datenleitung und eine gemeinsame Masse mit dem ESP32. Wie das geht: [Verkabelung und Strom](Verkabelung-und-Strom).

## Nächster Schritt

[Verkabelung und Strom](Verkabelung-und-Strom)
