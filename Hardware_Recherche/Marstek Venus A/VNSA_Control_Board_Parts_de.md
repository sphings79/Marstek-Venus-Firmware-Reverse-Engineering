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
| U48 | NSI1050D | Novosense isolierter CAN-Transceiver (neben J14); nicht an den CAN-Leitungen von U53, siehe U62 [unten](#zweites-gerät-eigene-beobachtungen-2026-11) |
| U56 | SGM809-RXN3L/TR | Reset-Supervisor (neben dem Supercap) |
| – | 5,5 V / 0,47 F | Supercap (Pufferung) |

Hinweise:
- U53 = N32G457 passt zur firmwarebasierten Identifikation, siehe `../MCU_Identifikation/Control_MCU_Identifikation_de.md`.
- Die Funktionen in der letzten Spalte sind aus den Typbezeichnungen abgeleitet, nicht aus den Leiterbahnen.

## Zweites Gerät: eigene Beobachtungen (2026-11)

Abgelesen und gemessen an einem zweiten Venus-A-Hauptgerät (eigenes Gerät des Einsenders, Control-Platine lokal freigelegt, 2026-11-18 bis 2026-11-23).
Die Platinenrevision dieses Geräts war nicht lesbar; um U53 gleicht das Layout der Platine aus der Liste oben.
Stecker und die MCU-Pins dahinter: [VNSA_Control_Board_Connectors_de.md](VNSA_Control_Board_Connectors_de.md).

Status: **gemessen** = Durchgang oder Spannung an diesem Gerät gemessen; **gesehen** = an diesem Gerät abgelesen oder verfolgt.

| Ref | Aufdruck | Bauteil / Funktion | Status |
|---|---|---|---|
| U53 | `N32G457` / `QEL7` | N32G457QEL7 im LQFP128 (32 Pins je Seite), wie oben | gesehen |
| U55 | `25VQ32DT JG` | Zbit ZB25VQ32D, SOP-8 150 mil. Zwischen `T` und `JG` steht eine Lücke, kein `I`. Im Bestellschema von Zbit steht `T` für das SOP-8-Gehäuse mit 150 mil; `ZB25VQ32DIJG` oben ist daher vermutlich ein Lesefehler. | gesehen |
| U62 | `NSi1050D` | **CAN-Isolator der Control-MCU.** SOW-16, in der Nähe des FC41D-Moduls (U61), um 180° gegen U48 gedreht. Pin 1 (VDD1) liegt an 3V3, Pin 2 (GND1) an GND der Control-Platine. An Pin 3 (RXD, 3,3-V-Logik) liegt der CAN-Verkehr von U53 an. | gemessen |
| U48 | `NSi1050D` | Gleicher Typ, aber **keine Verbindung** zu 3V3, 5 V oder GND der Control-Platine. Er sitzt hinter einer breiten weißen Trennlinie im Bestückungsdruck; seine Logikseite gehört vermutlich zu einem anderen Teil des Geräts (Leistungsteil, nicht geprüft). An U48 nichts anschließen: Seine Pins können auf einem anderen, möglicherweise netzbezogenen Potenzial liegen. | gemessen (Durchgang) |
| U61 | – | Quectel FC41D (WLAN/BLE), Antenne über ein Koaxkabel nach außen am Gehäuse | gesehen |
| U51 | `1117B` / `33` | 3,3-V-Linearregler der 1117-Familie (SOT-223), Quelle der 3V3-Schiene; Eingang nicht verfolgt | gesehen |
| Y3 | `SCTF` / `8.000` | 8-MHz-Quarz an U53 Pin 18/19 | gesehen |

An diesem Gerät nicht geprüft: U54 (Unterseite), die Aufdrucke von U63 (unter Verguss) und U56 (nicht lesbar); Y2 ist nur ein Kandidat am Bildrand. Der Supercap zeigt `5.5V0.4…`, passend zur Liste oben.

## LED-Panel-Stecker

Pinbelegung laut Angabe des Eigners (nicht an der Platine verifiziert):

| Pin | Signal |
|---|---|
| 1 | 5V |
| 2 | SCL |
| 3 | SDA |
| 4 | GND |

Die Pin-Reihenfolge entspricht der Angabe des Eigners, Pin 1 = 5V.

Zweites Gerät (siehe oben):

- Der Bestückungsdruck am Stecker lautet `5V`, `SCL`, `SDA` und `GND` (gesehen). Welches Beinchen welches Signal führt, ist nicht geprüft.
- Am Pin 5V liegen 5 V an (an diesem Gerät im Gebrauch bestätigt).
- SCL führt zu PC0 (Pin 21), SDA zu PC1 (Pin 22) von U53 (aus der Firmware; die Bahnen sind nicht bis zum Stecker verfolgt).
- Die Firmware bedient einen bit-gebangten Zweidrahtbus: START, STOP und ACK wie bei I²C, PC0 Gegentakt, PC1 Open-Drain mit Rücklesen des ACK.
  Jeder Schreibvorgang hat zwei Bytes, Befehl und Daten. Befehl `0x48` schaltet die Anzeige ein und setzt die Helligkeit, `0x68`, `0x6A`, `0x6C` und `0x6E` setzen je eine Stelle.
  Das ist der Befehlssatz des TM1650 und kompatibler LED-Treiber. Der Treiberbaustein auf dem Panel selbst ist nicht abgelesen.
