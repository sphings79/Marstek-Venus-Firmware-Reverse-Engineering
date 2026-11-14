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
| U48 | NSI1050D | Novosense isolated CAN transceiver (next to J14) |
| U56 | SGM809-RXN3L/TR | reset supervisor (next to the supercap) |
| – | 5.5 V / 0.47 F | supercap (backup) |

Notes:
- U53 = N32G457 matches the firmware-based identification, see `../MCU_Identifikation/Control_MCU_Identification.md`.
- Part functions in the last column are derived from the part numbers, not from the board traces.

## LED panel connector

Pinout as stated by the owner (not verified against the board):

| Pin | Signal |
|---|---|
| 1 | 5V |
| 2 | SCL |
| 3 | SDA |
| 4 | GND |

Pin order is as listed by the owner, pin 1 = 5V.
