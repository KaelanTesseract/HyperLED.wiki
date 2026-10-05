# What you need

For a first setup with one LED strip you need very little. This page lists the parts, explains how to choose them, and how to work out the power supply.

## The shopping list

| Part | What to look for | Why |
|---|---|---|
| **Controller board** | An **ESP32-S3** with at least **4 MB flash**. HyperLED is developed and tested on the *Waveshare ESP32-S3-Zero* (4 MB flash, 2 MB PSRAM). | This is the "brain". It runs HyperLED and its web interface. |
| **LED strip** | **WS2812B**, 5 V, individually addressable ("NeoPixel"). Also fine: WS2813, WS2815 (12 V). | The lights. Other types work too, see below. |
| **Power supply** | The right voltage for your strip (5 V for WS2812B) and **enough current** (see below). | The LEDs need far more power than the ESP32 can give. |
| **USB cable** | A data cable (not "charge only"), matching your board. | To flash the firmware once. |
| **Resistor** | About 330 Ω (anything from 220 to 470 Ω is fine). | Protects the data pin. |
| **Capacitor** | 1000 µF, at least 6.3 V (use 10 V or 16 V if you like). Mind the polarity. | Absorbs the current spike when the strip switches on. |
| **Wires** | Thick enough for the current (the 5 V and GND wires carry the LED current). | |
| *(optional)* **Level shifter** | 74AHCT125, from 3.3 V to 5 V. | Only if the strip flickers; see [Wiring and power](Wiring-and-Power). |

You also need a **computer** (Windows, macOS or Linux) for the first installation, and a **2.4 GHz Wi-Fi** network. After that, a phone is enough for everything.

> **Tip:** Buy a strip with a few more LEDs than you think you need - you can always set a lower LED count in HyperLED.

## Which ESP32?

HyperLED is built for the **ESP32-S3** and only tested on it. Other ESP32 chips could work in theory, but need changes in the code. If you want to know more, read [Hardware setup](https://github.com/KaelanTesseract/HyperLED/blob/main/docs/en/03_Hardware_Setup.md) in the repository. The requirements in short:

- Wi-Fi (2.4 GHz) and ESP-NOW
- at least 4 MB flash (two update slots plus a file system)
- enough RAM for the web server, encryption and radio at the same time
- for HUB75 panels: a chip that the panel library supports

## Which LEDs?

HyperLED supports many types. The **WS281x family** (WS2812B, WS2813, WS2815) is tested on real hardware and the best choice to start. Further types are supported by the code but not yet tested on hardware: SK6812 (also RGBW), APA102/SK9822, WS2801, LPD8806, LPD6803, P9813, TM1814, TM1914, WS2805, SM16825 and more, plus simple **on/off** and **PWM** (1 to 5 analog channels, for example single-colour or colour-temperature strips).

LED **panels** (HUB75, for example 64 × 64) are connected with a fixed pinout that the web interface shows you; see [Panels and elements](Panels-and-Elements) and [Several devices](Several-Devices) (a panel can run on a board of its own, a Slave).

## Working out the power supply

A single WS2812B LED can draw about **60 mA** when it is fully white (red, green and blue at full brightness). So:

> **Current in amps = number of LEDs × 0.06**

| LEDs | Worst case (all white, full brightness) |
|---|---|
| 30 | 1.8 A |
| 60 | 3.6 A |
| 144 | 8.6 A |
| 300 | 18 A |

You will rarely run all LEDs at full white, and HyperLED has a **brightness limiter** that keeps the current under the limit you set (see [First light](First-Light)). Still, choose a supply that is **at least as strong as your limit**, and use thick wires and feed long strips from both ends.

HyperLED also works it out for you: under *Devices → LED hardware → Power supply* it shows the recommended supply for the number of LEDs you entered.

> **Important:** The ESP32 must **not** power the LEDs. Use a proper power supply for the strip and connect only the data line and a common ground to the ESP32. How: [Wiring and power](Wiring-and-Power).

## Next step

[Wiring and power](Wiring-and-Power)
