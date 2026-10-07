# Wiring and power

Good wiring decides whether your LEDs run smoothly or flicker. It is not hard: **three connections** are enough.

> ⚠️ **Never power the LEDs from the ESP32.** The board cannot supply that much current and can be damaged. The strip gets its own power supply. The ESP32 only sends the **data** signal, and shares **ground** with the power supply.

## The basic wiring

![Wiring diagram](images/en-wiring.png)

| From | To | Wire |
|---|---|---|
| Power supply **+5 V** | strip **+5 V** | thick |
| Power supply **GND** | strip **GND** | thick |
| Power supply **GND** | ESP32 **GND** | thin (this is the "common ground") |
| ESP32 **GPIO 4** | strip **DIN** (data in), through a **330 Ω resistor** close to the strip. **With a level shifter** (see below): GPIO 4 → shifter input **A**, shifter output **Y** → resistor → **DIN** | thin |
| *(optional)* Level shifter **74AHCT125** | **VCC** to +5 V, **GND** to GND, **OE** to GND (enables the channel); unused inputs to GND | thin |
| Capacitor **1000 µF** | across the strip's **+5 V and GND**, close to the strip's start | mind the polarity: the stripe on the capacitor marks the **minus** side |

The ESP32 itself is powered separately, for example by USB from a charger or from your computer.

Things to check:

- **Data direction:** LED strips have an arrow. Connect the ESP32 to the end that says **DIN** (or DI), not DOUT.
- **Short data wire:** keep it short, ideally under 30 cm. Longer wires pick up interference.
- **12 V strips** (WS2815 and similar) need a 12 V supply. Do not mix voltages: the ESP32 only shares the ground with them.
- **Backup data line (BIN)** on WS2813/WS2815: it does **not** need an ESP32 pin. Connect it to GND, or together with the data wire.

## Why the resistor, capacitor and level shifter?

1. **Resistor (about 330 Ω)** in the data line, close to the first LED of the strip, calms the signal and protects the first LED from voltage spikes.
2. **Capacitor (1000 µF)** across the power input buffers the current spike when the strip switches on.
3. **Level shifter (74AHCT125)**: the ESP32 sends data at **3.3 V**, while WS2812B strips officially expect **5 V**. It often works without a level shifter. If your LEDs **flicker or show random pixels**, a level shifter fixes it in most cases.

   The 74AHCT125 is a small chip with four independent channels; you only use **one**. It is powered with the strip's **5 V**, so it turns the ESP32's 3.3 V signal into a clean 5 V signal. In the diagram: pin 1 (**OE**) to GND, pin 2 (**A**) from GPIO 4, pin 3 (**Y**) to the resistor and on to **DIN**, pin 7 to GND, pin 14 to +5 V; tie the inputs of the three unused channels (pins 5, 9, 12) to GND. Make sure it is the **AHCT** type (a plain 74HC125 does not reach 5 V levels from 3.3 V reliably). Ready-made one-channel or four-channel level shifter boards work as well.

## Strip power: feed long strips from several points

Over a long strip the voltage drops, and the far end looks reddish or dim. For long strips, connect the power supply **at both ends** (or every 2 to 3 metres) with thick wires. Always keep the grounds connected.

## Default pins

You can change these in the web interface.

| Function | Default pin (ESP32-S3) |
|---|---|
| **LED data** | **GPIO 4** (you can pick another one in *Devices → LED hardware*) |
| **Input 1** (push button) | **GPIO 39** (switches to GND; switched on in the web interface) |
| **Input 2** (switch) | **GPIO 40** (switches to GND; switched on in the web interface) |

HUB75 panels use a fixed pinout with 14 signals. The web interface shows it as soon as you select the LED type **HUB75** (under *Devices → Connected devices* for a Slave).

## Protect against overload: the brightness limiter

HyperLED can limit the total current for you (*Automatic Brightness Limiter*, see [First light](First-Light)). Tell it how much current your power supply can deliver, and it lowers the brightness before the supply is overloaded. This also protects thin wires.

## Next step

[Install the firmware](Install-the-Firmware)
