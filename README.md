NRC 2027 Payload Avionics

A 4-layer, customised telemetry and sensor payload board for **UH Rocketry (NRC Team 1)**, designed in **KiCad 10** (`Rev 4`, `2026-11-08`).

## Subsystem Overview
- **Compute:** PJRC Teensy 4.0 (`U1`, i.MX RT1062)
- **Power & Rails:** `J1` Phoenix terminal (`BAT_IN`) → `U5` (`MIC5219-3.3YM5` / `3V3_OUT`) → `U8` (`TPS7A2018PDBVR` `1V8` LDO for `U2` `VDDIO` / I²C domain)
- **Level Shifting:** `U9` (`PCA9306`) bridging 3.3 V and 1.8 V I²C domains (verify CSV export includes `U9` and `R13`–`R15`)
- **Sensors & Storage:** `U2` (`ICM-20948` 9-axis IMU), `U3` (`BMP390L` barometer), `U7` (`W25Q128JVSIQ` 128 Mbit NOR flash)
- **RF & Timing:** `U4` (`RFM95W-868S2` LoRa on `J2` SMA), `U6` (`NEO-M8N` GNSS on `J3` U.FL with `L1` 27 nH)
- **Indicators:** `Q1` (`2N3904`) + `LS1` (`PKM13EPYH4000-A0`) buzzer, `Q2`/`Q3` (`2N7002`) NMOS status LEDs (`RED_1`, `GREEN_2`), and `TP1`–`TP10` test points

## Impedance & Net Classes (`JLC04161H-7628`)
- **50 Ω RF (`ANT`, `RF_IN`):** `0.306 mm` width, `0.20 mm` ground clearance
- **Power Trunks:** `0.50–0.80 mm`
- **High-Current Branches:** `0.40 mm`
- **Standard Digital / I²C:** `0.20–0.25 mm`

## Current Status
- Rev 4 schematic and 59-line CSV BOM staged in `hardware/payload-helios/`.
- Pending final `F8` BOM re-export (`U9`, `R13`–`R15`), cluster routing/zone refill, and zero-error ERC/DRC sign-off.
