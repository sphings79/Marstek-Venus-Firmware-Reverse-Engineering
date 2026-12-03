# Venus A – Control board part markings

> 🇩🇪 Deutsche Version: [VNSA_Control_Board_Parts_de.md](VNSA_Control_Board_Parts_de.md)

Chip markings read from the opened main unit (control board) of a Venus A by a forum user (2026-11-14). Reference designators as on the PCB.

| Ref | Marking | Part / function |
|---|---|---|
| U53 | N32G457QEL7 | Nations N32G457 (Cortex-M4F), main processor (Control MCU) |
| U55 | ZB25VQ32DIJG | Zbit 32 Mbit SPI NOR flash (SOIC-8) |
| U54 | GT24C1024-2GLI-TR | GTT 1 Mbit I²C EEPROM (SOIC-8, bottom side) |
| Y2 | 32.768 kHz | RTC crystal (at U53) |
| Y3 | 8 MHz | main crystal (at U53) |
| U63 | CH395 | WCH Ethernet controller |
| Y4 | 25 MHz | Ethernet crystal (at U63) |
| U64 | FAHX16127SCG | LAN transformer (next to J20) |
| U48 | NSI1050D | Novosense isolated CAN transceiver (next to J14); not on the CAN lines of U53, see U62 [below](#second-unit-own-observations-2026-11) |
| U56 | SGM809-RXN3L/TR | reset supervisor (next to the supercap) |
| – | 5.5 V / 0.47 F | supercap (backup) |

Notes:
- U53 = N32G457 matches the firmware-based identification, see `../MCU_Identifikation/Control_MCU_Identification.md`.
- Part functions in the last column are derived from the part numbers, not from the board traces.

## Second unit: own observations (2026-11)

Read and measured on a second Venus A main unit (the contributor's own device, control board exposed locally, 2026-11-18 to 2026-11-23).
The board revision of this unit could not be read; around U53 the layout matches the board of the list above.
Connectors and the MCU pins behind them: [VNSA_Control_Board_Connectors.md](VNSA_Control_Board_Connectors.md).

Status: **measured** = continuity or voltage measured on this unit; **seen** = read or followed on this unit.

| Ref | Marking | Part / function | Status |
|---|---|---|---|
| U53 | `N32G457` / `QEL7` | N32G457QEL7 in LQFP128 (32 pins per side), as above | seen |
| U55 | `25VQ32DT JG` | Zbit ZB25VQ32D, SOP-8 150 mil. There is a gap between `T` and `JG`, no `I`. In the Zbit ordering scheme `T` is the 150 mil SOP-8 package, so `ZB25VQ32DIJG` above may be a misreading. | seen |
| U62 | `NSi1050D` | **CAN isolator of the Control MCU.** SOW-16, close to the FC41D module (U61), rotated by 180° against U48. Pin 1 (VDD1) is on 3V3 and pin 2 (GND1) on GND of the control board. The CAN traffic of U53 is present at pin 3 (RXD, 3.3 V logic). | measured |
| U48 | `NSi1050D` | Same type, but **no connection** to 3V3, 5 V or GND of the control board. It sits behind a wide white separation line in the silkscreen; its logic side presumably belongs to another part of the unit (power section, not checked). Do not connect anything to U48: its pins may be at another, possibly mains-referenced potential. | measured (continuity) |
| U61 | – | Quectel FC41D (Wi-Fi/BLE), antenna on a coax cable to the outside of the case | seen |
| U51 | `1117B` / `33` | 3.3 V linear regulator of the 1117 family (SOT-223), source of the 3V3 rail; input not traced | seen |
| Y3 | `SCTF` / `8.000` | 8 MHz crystal on U53 pins 18/19 | seen |

Not checked on this unit: U54 (bottom side), the markings of U63 (under potting) and U56 (not legible); Y2 is only a candidate part at the edge of the photos. The supercap shows `5.5V0.4…`, consistent with the list above.

## LED panel connector

Pinout as stated by the owner (not verified against the board):

| Pin | Signal |
|---|---|
| 1 | 5V |
| 2 | SCL |
| 3 | SDA |
| 4 | GND |

Pin order is as listed by the owner, pin 1 = 5V.

Second unit (see above):

- The silkscreen at the connector reads `5V`, `SCL`, `SDA` and `GND` (seen). Which leg carries which signal was not checked.
- The 5V pin carries 5 V (verified in use on this unit).
- SCL goes to PC0 (pin 21) and SDA to PC1 (pin 22) of U53 (from the firmware; the traces were not followed to the connector).
- The firmware drives a bit-banged two-wire bus: START, STOP and ACK as in I²C, PC0 push-pull, PC1 open-drain with the ACK read back.
  Each write has two bytes, command and data. Command `0x48` sets display on and brightness, `0x68`, `0x6A`, `0x6C` and `0x6E` set one digit each.
  This is the command set of the TM1650 and compatible LED drivers. The driver chip on the panel has not been seen.
