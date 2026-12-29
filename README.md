# D2MENU — Serial Decoder Menu for Tektronix TDS Oscilloscopes

On-instrument serial-protocol decoding for classic Tektronix TDS500 / TDS600 /
TDS700 digital oscilloscopes. D2MENU adds a menu on the bezel (screen) keys and
decodes **UART, I²C, SPI, CAN and SSI** directly on the scope — no PC required.

One unified decoder set runs across three firmware generations; the instrument
is detected automatically at start.

---

## Supported instruments

Pick the disk folder by **firmware version** (read it on the scope, e.g. via
`*IDN?` or the Status / Version menu).

| Folder   | Firmware                                   | CPU       | Status on hardware |
|----------|--------------------------------------------|-----------|--------------------|
| `DISK38` | 3.8.x (e.g. TDS544A)                        | 68020     | ✅ confirmed       |
| `DISK41` | 4.1e                                         | 68020     | ⚠️ untested (emulator only) |
| `DISK51` | 5.1.1e                                        | 68EC040   | ⚠️ untested (emulator only) |
| `DISK52` | 5.2e and newer (5.2e, 5.3e, 6.6e, 7.4e, 8.0e) | 68EC040   | ✅ confirmed       |

**Confirmed on real hardware:** TDS544A (3.8.x), TDS540C (5.2e),
TDS784D (6.6e), TDS654C (5.1e, UART so far).

---

## Decoders

| Protocol | Capabilities |
|----------|--------------|
| **UART** | Baud rate (up to 115200), 7/8 data bits, parity, stop bits, duplex; baud shown in the header |
| **I²C**  | Free SDA/SCL channel assignment |
| **SPI**  | Free pin assignment; CS mode (decode on CS, or ignore CS and decode continuously); MOSI/MISO selectable |
| **CAN**  | Frame decoding |
| **SSI**  | Synchronous serial / encoder: Data± and Clock± pins, format Gray / binary / BCD, selectable word length |

---

## Repository layout

```
DISK38/   firmware 3.8.x   — NIGSTB38.O + NIGPIB38.O + decoders + D2MENU.O + STARTUP.BAT
DISK41/   firmware 4.1e    — NIGSTB38.O + NIGPIB41.O + decoders + D2MENU.O + STARTUP.BAT
DISK51/   firmware 5.1.1e  — NIGSTB51.O + NIGPIB41.O + decoders + D2MENU.O + STARTUP.BAT
DISK52/   firmware 5.2e+   — NIGPIB.O (stock) + decoders + D2MENU.O + D2MENU.APP + STARTUP.BAT
```

Decoder objects (`D2UART.O`, `D2I2C.O`, `D2SPI.O`, `D2CAN.O`, `D2SSI.O`) and the
menu (`D2MENU.O`) are identical across all generations — only the GPIB parser
client differs per firmware.

---

## Installation & use

1. Copy **all files from the matching folder** into the root of a blank,
   formatted floppy disk.
2. Insert the disk and power on the scope — D2MENU starts automatically
   (`STARTUP.BAT`).
3. **Leave the menu:** press any other menu key — the decoder keeps running in
   the background.
4. **Return to the menu:** `SHIFT` + `MEASURE` (the **APPLICATION** key).

---

## TDS600 / TDS654C — please note

- For decoding, these are **third choice**: decoding is slower and the signal is
  occasionally not recognized. Use **single trigger** (one finished acquisition)
  for best results.
- **Do not** copy `STARTUP.BAT` onto a floppy for a TDS600 / TDS654C. Start
  D2MENU manually from the Application menu instead — an autostart can disturb
  the calibration constants (SPC).

---

## ⚠️ On-screen display

For speed, the decoders write their text **directly into the text/graphics
memory**. This makes the output fast and flicker-free, but it is an *invasive*
access: in rare cases the graticule or the screen image may be briefly
disturbed. This is **not a fault** and not permanent — it clears on the next
screen redraw (switch menus, re-trigger, or toggle the display). Stored settings
and measurement data are never affected.

---

## How it works

Rather than writing a new GPIB parser client, D2MENU reuses Tektronix's own
`NIGPIB.O` and adapts it per firmware generation, minimally invasively:

- **5.2e and newer:** the stock `NIGPIB.O` is used unchanged; the application
  layer (`D2MENU.APP`) already provides the parser and event queues it expects.
- **Older firmware (3.8.x / 4.1e / 5.1.1e):** those symbols don't exist, so a
  small stub object (`NIGSTBxx.O`) supplies the handful of missing symbols, and
  a patched parser client (`NIGPIB38.O` / `NIGPIB41.O`) carries the parser-struct
  field offsets that match that firmware.

The menu reads key events through the mechanism available on each generation
(event queues on 6.x+, `*ESR?;:ALLEV?` polling on 5.x and older). Model
detection and acquisition-memory access are handled automatically.

---

## Status

- ✅ Working on hardware: TDS544A, TDS540C, TDS784D, TDS654C (UART)
- ⚠️ Not yet verified on hardware: 4.1e (`DISK41`) and 5.1.1e (`DISK51`)
- The decoders' on-screen text is in English.

---

*Hobby / reverse-engineering project for classic Tektronix TDS instruments.*
