<div align="center">

# 🚀 NRC 2027 Rideshare Payload Telemetry Board

**4-layer telemetry and sensor board for UH Rocketry (NRC Team 1)**
Designed in **KiCad 10** · **Schematic Rev 5** · 110 × 47 mm

![KiCad](https://img.shields.io/badge/KiCad-10-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![Stackup](https://img.shields.io/badge/Stackup-JLC04161H--7628-EA580C?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Awaiting%20fabrication-D97706?style=for-the-badge)

<img src="images/prototype2_top.png" alt="3D render, top of board" width="800">

</div>

---

## 🧩 Subsystems

| Subsystem | Parts | Notes |
| :--- | :--- | :--- |
| 🧠 Compute | `U4` Teensy 4.0 | NXP i.MX RT1062, 600 MHz Cortex-M7 |
| ⚡ Power | `J2`, `U8` MIC5219-3.3YM5, `U9` TPS7A2018 | 1S LiPo `BAT_IN` → `3V3` → `1V8` |
| 🧭 Sensors | `U3` ICM-20948, `U1` BMP390L | 9-axis IMU (I²C `0x68`), barometer (I²C `0x77`) |
| 🔀 Level shifting | `U2` PCA9306, `R4`, `R10`–`R12`, `R16` | 3.3 V ↔ 1.8 V I²C |
| 💾 Storage | `U5` W25Q128JVSIQ | 16 MB NOR flash |
| 📶 LoRa | `U6` RFM95W-868S2, `J1` (SMA) | 868 MHz |
| 🛰️ GNSS | `U7` NEO-M8N, `J3` (U.FL) | Active antenna bias: `R15`, `L1`, `C12` |
| 🚨 Indicators | `LS1`, `Q3` 2N3904, `D1`; `GREEN_1`, `RED_1`, `Q1`, `Q2` | Recovery buzzer and status LEDs (firmware controlled) |
| 🔧 Test points | `TP1`–`TP11` | See below |

## 📌 Teensy pin map

| Function | Pin(s) |
| :--- | :--- |
| I²C `SDA` / `SCL` | 18 / 19 |
| SPI `MOSI` / `MISO` / `SCK` | 11 / 12 / 13 |
| Flash chip select | 23 |
| LoRa `NSS` / `RST` / `DIO0` | 10 / 16 / 20 |
| GPS serial (`Serial1` RX / TX) | 0 / 1 |
| Red / green LED | 21 / 22 |
| Buzzer (drive at 4 kHz) | 14 |

## 🔧 Test points

| TP | Net | TP | Net |
| :--- | :--- | :--- | :--- |
| 1 | I²C SCL (3.3 V) | 7 | GPS_TX |
| 2 | I²C SDA (3.3 V) | 8 | LORA_DIO0 |
| 3, 4 | GND | 9 | BAT_IN |
| 5 | BUZZ_CTRL | 10 | 3V3 |
| 6 | GPS_RX | 11 | 1V8 |

## ⚠️ Before powering the board

- **No reverse-polarity protection or fuse.** `J2` pin 1 is GND, pin 2 is battery +.
- Do not connect USB and the battery together unless the Teensy VIN–VUSB link is cut.
- Fit an antenna or 50 Ω load on `J1` before transmitting.
- Check local radio rules for frequency, power and duty cycle before flight.

## 📐 Net classes

| Net class | Track width | Clearance | Nets |
| :--- | :--- | :--- | :--- |
| `RF_50R` | 0.306 mm | 0.20 mm | `LORA_ANT`, `GPS_ANT` |
| `PWR` | 0.50 mm | 0.15 mm | `BAT_IN`, `3V3`, `1V8` |
| `PWR_LOCAL` | 0.30 mm | 0.15 mm | Local supply and buzzer drive nets |
| `GND` | 0.30 mm | 0.15 mm | `GND` |
| `SIG` | 0.20 mm | 0.15 mm | SPI, I²C, UART, GPIO |

Vias: 0.6 mm diameter, 0.3 mm drill.

## 📁 Repository layout

| Folder | Contents |
| :--- | :--- |
| `hardware/payload/` | KiCad project, schematic and PCB |
| `hardware/External Parts/` | Third-party footprints, symbols and 3D models |
| `hardware/Silkscreen.pretty/` | Silkscreen graphics |
| `schematics/` | [Latest schematic (Rev 5)](schematics/ridesharepayload_rev5.pdf) and earlier revisions |
| `fabrication/` | Gerber and drill files |
| `bom/` | Bill of materials |
| `CAD/` | CATIA parts and STEP model |
| `images/` | 3D renders |

## 🏭 Building one

1. Open `hardware/payload/NRC 1 - Rideshare Payload PCB.kicad_pro` in KiCad 10.
2. Zip the files in `fabrication/gerbers/` and `fabrication/drill/` together for the PCB order.
3. For assembly, use `bom/` plus a placement (CPL) file. The CPL is not in the repository yet, and part numbers need matching at the assembler.
4. `U1`, `U4` and `U6` were out of stock at JLCPCB in December 2026, so check stock or source them separately.

## 📄 Licence

[MIT](LICENSE) for this project's own work. Third-party parts and logos remain under their owners' terms; see [`hardware/External Parts/README.md`](hardware/External%20Parts/README.md).
