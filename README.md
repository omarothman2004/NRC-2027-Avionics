<div align="center">

# 🚀 NRC 2027 Payload Avionics Board 

**4-layer, customised telemetry and sensor board for UH Rocketry (NRC Team 1)**  
Designed in **KiCad 10** · **Rev 4** (`2026-11-08`)

<p>
  <a href="https://www.ukseds.org/"><img src="docs/assets/ukseds-logo.png" alt="UKSEDS" height="44"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/omarothman2004/NRC-2027-Avionics"><img src="docs/assets/uhrk-logo.png" alt="UH Rocketry" height="44"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.kicad.org/"><img src="docs/assets/kicad-logo.png" alt="KiCad" height="44"></a>
</p>

![KiCad](https://img.shields.io/badge/KiCad-10.0.7-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![Stackup](https://img.shields.io/badge/Stackup-JLC04161H--7628-EA580C?style=for-the-badge)
![Revision](https://img.shields.io/badge/Revision-Rev%204-7C3AED?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Routing%20%26%20Sync-D97706?style=for-the-badge)

</div>

---

## 🧩 Subsystem Overview

| Subsystem | Key Parts | Notes & Rails |
| :--- | :--- | :--- |
| 🧠 **Compute** | `U1` PJRC Teensy 4.0 | NXP i.MX RT1062 (600 MHz Cortex-M7) |
| ⚡ **Power & Rails** | `J1`, `U5` (`MIC5219-3.3YM5`), `U8` (`TPS7A2018PDBVR`) | `BAT_IN` → `3V3_OUT` → `1V8` LDO for `U2` `VDDIO` / I²C domain |
| 🔀 **Level Shifting** | `U9` (`PCA9306`), `R13`–`R15` | Bridges 3.3 V and 1.8 V I²C buses (verify CSV export includes `U9` & `R13`–`R15`) |
| 📡 **Sensors & Flash** | `U2` (`ICM-20948`), `U3` (`BMP390L`), `U7` (`W25Q128JVSIQ`) | 9-axis IMU, barometer, 128 Mbit NOR flash |
| 📶 **RF & GNSS** | `U4` (`RFM95W-868S2`), `U6` (`NEO-M8N`), `J2`, `J3`, `L1` | 868 MHz LoRa (`SMA`), GNSS (`U.FL`, `27 nH` match) |
| 🚨 **Indicators & TP** | `Q1` (`2N3904`), `LS1`, `Q2`/`Q3` (`2N7002`), `TP1`–`TP10` | Buzzer, `RED_1` / `GREEN_2` status LEDs, debug test points |

---

## 📐 Impedance & Net Classes (`JLC04161H-7628`)

| Net Class | Target Width | Clearance / Guidance | Nets |
| :--- | :--- | :--- | :--- |
| 🔵 **50 Ω RF** | `0.306 mm` | `0.20 mm` GND clearance, unbroken reference | `ANT`, `RF_IN` |
| 🟠 **Power Trunks** | `0.50–0.80 mm` | Wide plane tie-ins | Main `BAT_IN`, `3V3`, `1V8` trunks |
| 🟡 **High-Current Branches** | `0.40 mm` | Short local runs | `U5` / `U8` regulator branches |
| 🟢 **Standard Digital / I²C** | `0.20–0.25 mm` | Standard DRC spacing | SPI, I²C (`SDA`/`SCL`), GPIO |

---

## 📋 Current Status & Audit Notes

- 🟢 **Staged:** Rev 4 schematic (`ridesharepayload_rev4.pdf`) and 59-line BOM (`NRC - Rideshare Payload PCB.csv`) in `hardware/payload-helios/`.
- 🟡 **Pending:** Final `F8` BOM re-export (`U9`, `R13`–`R15`), cluster routing/zone refill (`B`), and zero-error ERC/DRC sign-off.
- 🔵 **Naming Check:** Confirm `U5` spelling (`MIC5219-3.3YM5` in CSV vs. `MIC5219-3.3YMS` on title block) and verify no `J1_3V7LIPO` duplicate remains.
