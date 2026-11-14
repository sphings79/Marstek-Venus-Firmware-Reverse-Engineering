# Venus A – Bauteil-Aufdrucke der Control-Platine

> 🇬🇧 English version: [VNSA_Control_Board_Parts.md](VNSA_Control_Board_Parts.md)

Chip-Aufdrucke vom geöffneten Hauptgerät (Control-Platine) eines Venus A, abgelesen von einem Forum-Nutzer (2026-11-14). Bauteilbezeichnungen wie auf der Platine.

| Ref | Aufdruck | Bauteil / Funktion |
|---|---|---|
| U53 | N32G457QEL7 | Nations N32G457 (Cortex-M4F), Hauptprozessor (Control-MCU) |
| U55 | ZB25VQ32DIJG | Zbit 32-Mbit-SPI-NOR-Flash (SOIC-8) |
| U54 | GT24C1024-2GLI-TR | GTT 1-Mbit-I²C-EEPROM (SOIC-8, Unterseite) |
| Y2 | 32,768 kHz | RTC-Quarz (an U53) |
| Y3 | 8 MHz | Haupt-Quarz (an U53) |
| U63 | CH395 | WCH-Ethernet-Controller |
| Y4 | 25 MHz | Ethernet-Quarz (an U63) |
| U64 | FAHX16127SCG | LAN-Trafo (neben J20) |
| U48 | NSI1050D | Novosense isolierter CAN-Transceiver (neben J14) |
| U56 | SGM809-RXN3L/TR | Reset-Supervisor (neben dem Supercap) |
| – | 5,5 V / 0,47 F | Supercap (Pufferung) |

Hinweise:
- U53 = N32G457 passt zur firmwarebasierten Identifikation, siehe `../MCU_Identifikation/Control_MCU_Identifikation_de.md`.
- Die Funktionen in der letzten Spalte sind aus den Typbezeichnungen abgeleitet, nicht aus den Leiterbahnen.

## LED-Panel-Stecker

Pinbelegung laut Angabe des Eigners (nicht an der Platine verifiziert):

| Pin | Signal |
|---|---|
| 1 | 5V |
| 2 | SCL |
| 3 | SDA |
| 4 | GND |

Die Pin-Reihenfolge entspricht der Angabe des Eigners, Pin 1 = 5V.
