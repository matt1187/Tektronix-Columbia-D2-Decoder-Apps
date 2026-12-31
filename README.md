# D2MENU — Serial Decoder Menu for Tektronix TDS Oscilloscopes
<img width="716" height="588" alt="744_i2c" src="https://github.com/user-attachments/assets/1938e17d-9006-4cd0-984c-5d5b413fd3be" />

<img width="640" height="480" alt="d2ichex" src="https://github.com/user-attachments/assets/111e1e59-43c7-4ad7-8b57-d43b907761c9" />

On-instrument serial-protocol decoding for classic Tektronix TDS500 / TDS600 /
TDS700 digital oscilloscopes. D2MENU adds a menu on the bezel (screen) keys and
decodes **UART, I²C, SPI, CAN and SSI** directly on the scope — no PC required.

One unified decoder set runs across four firmware generations; the instrument
is detected automatically at start. Only Menu is seperated by generation..

---






## Supported instruments


Pick the disk folder by **firmware version** (read it on the scope, e.g. via
`*IDN?` or the Status / Version menu).

| Folder   | Firmware                                   | CPU       | Status on hardware |
|----------|--------------------------------------------|-----------|--------------------|
| `DISK38` | 1.x (e.g. TDS744/TDS744A)       | 68020     | ✅ confirmed  (TDS744)    |
| `DISK38` | 3.8.x (e.g. TDS544A/TDS540A/TDS524A)       | 68020     | ✅ confirmed  (TDS544A)    |
| `DISK41` | 4.x e  (e.g TDS540B, TDS744A)                | 68020     | ⚠️ untested (emulator only) |
| `DISK51` | 5.1.1e (e.g TDS540C, TDS784C)                | 68EC040   | ⚠️ untested (emulator only) |
| `DISK52` | 5.2e and newer (TDS540D, TDS784D, TDS654C(fw5.1e)) | 68EC040   | ✅ confirmed (TDS784D, TDS654C       |


**Confirmed on real hardware:** TDS544A (3.4e & 3.8.4e ), TDS540C (5.2e), TDS744 (1.0e)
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

## TDS600-series — please note

- For decoding, these are **third choice**: decoding is slower and the signal is
  occasionally not recognized. Use **single trigger** (one finished acquisition)
  for best results.

---

## ⚠️ On-screen display

For speed, the decoders write their text **directly into the text/graphics
memory**. This makes the output fast and flicker-free, but it is an *invasive*
access: in rare cases the graticule or the screen image may be briefly
disturbed. This is **not a fault** and not permanent — it clears on the next
screen redraw (switch menus, re-trigger, or toggle the display). Stored settings
and measurement data are never affected.

---

---

## Status

- ✅ Working on hardware: TDS544A, TDS540C, TDS784D, TDS654C, TDS744
- ⚠️ Not yet verified on hardware: 4.1e (`DISK41`) and 5.1.1e (`DISK51`)
- The decoders' on-screen text is in English.

---

*Hobby / reverse-engineering project for classic Tektronix TDS instruments.*
