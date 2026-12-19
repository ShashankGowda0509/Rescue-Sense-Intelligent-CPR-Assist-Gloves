# CPR Force Monitor

Real-time CPR compression force feedback on the **Strike FI (ESP32-S3)** board. A force-sensitive resistor (FSR) is sampled continuously, the reading is classified into one of four force regions, and the result is shown as plain-language guidance on an I²C OLED and as a colour on an RGB LED. No buttons, no menus: press, and the device responds.

> **Not a medical device.** This is an educational prototype. It has not been validated against a calibrated load cell, and it must not be used to guide or assess real resuscitation. See [Limitations](#limitations-and-honest-assessment).

---

## Table of contents

1. [What it does](#what-it-does)
2. [Feedback at a glance](#feedback-at-a-glance)
3. [Hardware](#hardware)
4. [Wiring](#wiring)
5. [How the sensing works](#how-the-sensing-works)
6. [Firmware architecture](#firmware-architecture)
7. [OLED interface](#oled-interface)
8. [Calibration (do this first)](#calibration-do-this-first)
9. [Build and upload](#build-and-upload)
10. [Serial output format](#serial-output-format)
11. [Configuration reference](#configuration-reference)
12. [Troubleshooting](#troubleshooting)
13. [Limitations and honest assessment](#limitations-and-honest-assessment)
14. [Future work](#future-work)

---

## What it does

* Reads a two-wire FSR through a resistor divider on an ADC pin, continuously.
* Smooths the reading and classifies it into **no force, low force, target force, excessive force**.
* Shows a large two-line instruction and a live force gauge on a 128x64 OLED.
* Lights exactly one LED colour at a time (blue, green, or red).
* Streams raw and smoothed ADC values over serial at 115200 baud so you can calibrate thresholds from real measurements instead of guessing.
* Keeps all thresholds as named constants at the top of the sketch, so recalibrating never means hunting through logic.

## Feedback at a glance

| Region | Condition (smoothed ADC) | OLED text | LED |
|---|---|---|---|
| No force | `< NO_FORCE_THRESHOLD` | NO FORCE / APPLIED | Blue |
| Low force | `NO_FORCE_THRESHOLD` to `< LOW_FORCE_THRESHOLD` | APPLY / MORE FORCE | Blue |
| Target force | `LOW_FORCE_THRESHOLD` to `<= TARGET_FORCE_MAX` | KEEP SAME / FORCE - GOOD | Green |
| Excessive force | `> TARGET_FORCE_MAX` | APPLY LESS / FORCE | Red |

The four messages are condensed forms of the intended guidance: "No force is being applied", "Apply more force", "Keep applying same amount of force", "Apply less force". They are shortened so they fit large, readable text on a 128x64 display.

Only one LED colour is active at any time.

## Hardware

| Part | Notes |
|---|---|
| Strike FI board (ESP32-S3) | Main controller |
| 2-wire FSR | Force sensing element |
| 10 kΩ resistor | Pull-down for the FSR divider |
| SSD1306 OLED, 128x64, I²C | Default address `0x3C` |
| 4-pin **common-anode** RGB LED | Common pin to 3.3 V |
| 3x current-limiting resistors | One per colour channel (see [Wiring](#wiring)) |
| Breadboard and jumper wires | |

## Wiring

### Pin map

| Function | Board pin | Connects to |
|---|---|---|
| LED red | IO0 | Red cathode via resistor |
| LED green | IO1 | Green cathode via resistor |
| LED blue | IO2 | Blue cathode via resistor |
| LED common | 3.3 V | Common anode |
| OLED SCL | IO6 | OLED SCL |
| OLED SDA | IO7 | OLED SDA |
| OLED VCC / GND | 3.3 V / GND | OLED power |
| FSR analog node | IO46 | FSR terminal B and one end of the 10 kΩ resistor |
| FSR supply | 3.3 V | FSR terminal A |
| Pull-down | GND | Other end of the 10 kΩ resistor |

### Circuit schematic

The three sub-circuits (FSR divider, OLED, RGB LED) drawn separately, with the LED logic noted at the bottom.

![Circuit schematic: FSR voltage divider, SSD1306 OLED and common-anode RGB LED](images/circuit-schematic.png)

### Pictorial wiring (ESP32-S3-DevKitC-1 example)

The same circuit drawn on an ESP32-S3 DevKitC-1 so you can follow it on a breadboard.

![Pictorial wiring of the FSR, OLED and RGB LED on an ESP32-S3 DevKitC-1](images/wiring-pictorial.png)

Two things to note when comparing the diagrams with the rest of this README:

* **FSR pin.** The schematic uses IO46, as in the original spec. The pictorial diagram shows the FSR sense node on **GPIO4**, because GPIO46 has no ADC on the ESP32-S3. The firmware defaults to `PIN_FSR 46`; if you wire it as in the pictorial diagram, change it to `PIN_FSR 4`. Confirm which pin your Strike FI board actually exposes as an ADC input.
* **LED resistors.** The pictorial diagram shows 220 Ω on each channel as an example. Blue and green LEDs may look dim at 3.3 V, so see [LED resistor values](#led-resistor-values) for lower starting values.

### Schematic (ASCII quick reference)

```
            3.3V
              |
              |---------------------+-------------------+
              |                     |                   |
           [ FSR ]            LED common anode       OLED VCC
              |                  (A)                    |
              +---------> IO46      |                   |
              |                 R   G   B            SDA -> IO7
          [ 10 kΩ ]             |   |   |            SCL -> IO6
              |              [Rr][Rg][Rb]            GND -> GND
             GND                |   |   |
                               IO0 IO1 IO2
```

### Common-anode logic (important)

The LED anode is tied to 3.3 V, so each colour **sinks** current through its GPIO. The logic is inverted compared with a common-cathode LED:

| GPIO level | LED channel |
|---|---|
| `LOW` | **ON** |
| `HIGH` | OFF |

The firmware hides this behind two macros (`LED_ON`, `LED_OFF`). If you ever switch to a common-cathode LED, swap those two definitions and move the common pin to GND; nothing else changes.

### LED resistor values

Blue and green LEDs have a forward voltage around 3.0 to 3.2 V, which leaves very little headroom on a 3.3 V supply, so they can look dim with large resistors. Start around **100 Ω on blue and green and 150 to 220 Ω on red**, then adjust for brightness. Keep each channel well under the GPIO current limit.

## How the sensing works

An FSR is a variable resistor: its resistance drops as force increases. Wired as a divider with a 10 kΩ pull-down, the voltage at IO46 is:

```
Vout = 3.3 V x 10 kΩ / (R_FSR + 10 kΩ)
```

The ESP32-S3 ADC reads this as a 12-bit value (0 to 4095).

Illustrative values (typical FSR behaviour, **not measured on your sensor**):

| Situation | Approx. R_FSR | Approx. Vout | Approx. ADC |
|---|---|---|---|
| Nothing pressing | > 1 MΩ | ~0.03 V | ~40 |
| Light touch | ~100 kΩ | ~0.30 V | ~370 |
| Moderate press | ~10 kΩ | ~1.65 V | ~2050 |
| Hard press | ~1 kΩ | ~3.0 V | ~3700 |

The response is non-linear and varies between sensors, which is exactly why the firmware thresholds must come from your own measurements.

## Firmware architecture

```mermaid
flowchart LR
    A[analogRead IO46] --> B[8-sample moving average]
    B --> C[classifyForce]
    C --> D{same class for<br/>3 consecutive reads?}
    D -- no --> A
    D -- yes --> E[commit new state]
    E --> F[setLedColor]
    E --> G[drawOled every 100 ms]
    B --> H[Serial print every 200 ms]
```

Key design points:

* **Non-blocking loop.** OLED redraw (100 ms) and serial logging (200 ms) are throttled with `millis()`, so sensing is never stalled by display updates.
* **Smoothing.** An 8-sample moving average removes ADC jitter. The classifier works on the smoothed value; the raw value is still logged.
* **Debounce.** A new classification must repeat `STABLE_READS_REQUIRED` times before the state changes, which stops flicker when the reading sits on a threshold edge.
* **Single source of truth.** The LED and OLED both derive from one `currentState` variable, so they can never disagree.

### State machine

```
NO_FORCE  <-->  LOW_FORCE  <-->  TARGET_FORCE  <-->  EXCESS_FORCE
 (blue)          (blue)            (green)             (red)
```

Any state can move to any other if the reading changes fast enough; transitions are decided purely by the smoothed ADC value.

## OLED interface

The 128x64 layout is built for glancing at it mid-compression:

```
+----------------------------------+
| CPR FORCE MONITOR                |  <- header (size 1)
|----------------------------------|
| APPLY                            |  <- line 1 (size 2)
| MORE FORCE                       |  <- line 2 (size 2)
|                                  |
| [██████░░░|░░░░░░░|░░░░░░]       |  <- force gauge with target ticks
+----------------------------------+
```

* **Header** identifies the device.
* **Two large lines** carry the instruction. Raw ADC is deliberately not shown here.
* **Gauge bar** fills in proportion to force. Two small tick marks above the bar show where the target zone starts and ends, so you can see not just the instruction but how close you are to the band.

The display refreshes about ten times per second. If your OLED is at `0x3D` instead of `0x3C`, change `OLED_ADDRESS`.

## Calibration (do this first)

The default thresholds are **placeholders**. An FSR does not report force in newtons; it reports a resistance that must be mapped to your specific mechanical setup.

1. Upload the sketch and open the Serial Monitor at **115200 baud**.
2. Record the steady ADC value with **no force**.
3. Record the ADC value with **light force** (fingertip).
4. Record the ADC value at your **intended CPR compression force**, applied through your real compression mechanism.
5. Record the ADC value with **clearly excessive force**.
6. Enter the numbers in the sketch and re-upload.

Fill in this table as you go:

| Measurement | Your ADC reading | Goes into |
|---|---|---|
| No force | | sets `NO_FORCE_THRESHOLD` slightly above this |
| Light force | | sets `LOW_FORCE_THRESHOLD` slightly above this |
| Target force (low edge) | | `LOW_FORCE_THRESHOLD` / `TARGET_FORCE_MIN` |
| Target force (high edge) | | `TARGET_FORCE_MAX` |
| Excessive force | | confirms `TARGET_FORCE_MAX` sits below this |

Take several readings per row and use the spread, not a single number. Leave margin between neighbouring thresholds so noise cannot push the reading across a boundary.

## Build and upload

**Libraries** (Arduino Library Manager):

* Adafruit GFX Library
* Adafruit SSD1306
* Adafruit BusIO (installed automatically as a dependency)

**Arduino IDE settings:**

* Board: an ESP32-S3 variant matching your Strike FI (for example *ESP32S3 Dev Module*)
* Serial baud: 115200
* If the Serial Monitor stays blank on boards using native USB, enable *USB CDC On Boot*

**Folder layout** (Arduino requires the folder to match the sketch name):

```
cpr_force_monitor/
├── cpr_force_monitor.ino
├── README.md
└── images/
    ├── circuit-schematic.png
    └── wiring-pictorial.png
```

Open the `.ino`, select the board and port, then upload.

## Serial output format

CSV, one line every 200 ms, ready to paste into a spreadsheet or plot with the Arduino Serial Plotter:

```
raw_adc,smoothed_adc,state
38,41,NO_FORCE
412,398,LOW_FORCE
1530,1498,TARGET_FORCE
2890,2815,EXCESS_FORCE
```

## Configuration reference

All defined near the top of the sketch.

| Constant | Default | Meaning |
|---|---|---|
| `NO_FORCE_THRESHOLD` | 200 | Below this is "no force" |
| `LOW_FORCE_THRESHOLD` | 900 | Below this (but above no force) is "apply more force"; also the lower edge of the target band |
| `TARGET_FORCE_MIN` | 900 | Lower edge of the target band as drawn on the gauge |
| `TARGET_FORCE_MAX` | 2200 | Upper edge of the target band; anything above is excessive |
| `SMOOTHING_SAMPLES` | 8 | Moving-average window |
| `STABLE_READS_REQUIRED` | 3 | Consecutive matching reads before a state change |
| `OLED_REFRESH_MS` | 100 | Display redraw interval |
| `SERIAL_PRINT_MS` | 200 | Calibration log interval |
| `OLED_ADDRESS` | `0x3C` | I²C address of the display |

> `TARGET_FORCE_MIN` is currently used only to draw the gauge tick; classification uses `LOW_FORCE_THRESHOLD` as the lower edge of the target band. Keep the two values equal.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `analogRead` always returns 0 or garbage on IO46 | On a bare ESP32-S3, GPIO46 is an input-only strapping pin and is **not** an ADC channel. Check how the Strike FI board maps its "IO46" label. If it is the raw GPIO, move the FSR node to an ADC1-capable pin (GPIO1 to GPIO10) and change `PIN_FSR`. |
| OLED stays blank, serial prints "SSD1306 allocation failed" | Check SDA/SCL (IO7/IO6), 3.3 V and GND, and try address `0x3D`. |
| Wrong LED colour or inverted behaviour | Confirm the LED is common anode and the common pin is on 3.3 V. If it is actually common cathode, swap `LED_ON`/`LED_OFF` and wire the common pin to GND. |
| LED very dim (especially blue/green) | Resistors too large for a 3.3 V supply; use roughly 100 Ω. |
| State flickers near a boundary | Widen the gap between thresholds, raise `STABLE_READS_REQUIRED`, or add a short delay in `loop()`. |
| Reading drifts or creeps under constant load | Normal FSR behaviour (see limitations). Calibrate using readings taken a second or two after loading. |
| Board will not enter boot mode with LED connected | IO0 is a boot-mode strapping pin. Disconnect the red channel while uploading, or use a different pin. |

## Limitations and honest assessment

* **Not calibrated force.** The FSR gives a relative, non-linear signal. Without a reference load cell, the numbers are repeatable but not traceable to newtons.
* **Range mismatch.** Small FSRs are typically rated for a few to tens of newtons, while real chest compressions involve forces in the hundreds of newtons. Making this useful means a mechanical force-spreading or lever arrangement, or a larger-range sensor, tested against a reference.
* **Force is not depth.** CPR quality is judged on depth and rate as well as force. This prototype measures force only.
* **FSR drift and hysteresis.** Readings creep under sustained load and differ between loading and unloading. Expect run-to-run variation.
* **Loop-based timing.** `loop()` free-runs, so the 8-sample average and 3-read debounce span only a few milliseconds. That is fine for removing ADC noise but is not a time-based filter.
* **Thresholds are placeholders** until you complete calibration.
* **No rate feedback.** Compressions per minute are not measured.

## Future work

* Compression **rate** detection (peak counting) with on-screen feedback for the recommended cadence.
* Depth estimation using an accelerometer or IMU.
* Calibrate against a reference load cell and store a force-to-ADC curve instead of raw thresholds.
* Hysteresis between thresholds to prevent boundary chatter.
* Optional buzzer or haptic feedback.
* On-device calibration mode with a stored threshold in non-volatile memory.

## License

Add the licence of your choice (MIT is a common default for hobby and educational hardware projects).
