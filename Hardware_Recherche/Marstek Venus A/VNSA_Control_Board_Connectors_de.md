# Venus A – Stecker der Control-Platine und MCU-Pinbelegung

> 🇬🇧 English version: [VNSA_Control_Board_Connectors.md](VNSA_Control_Board_Connectors.md)

Beobachtet an einem Venus-A-Hauptgerät (eigenes Gerät des Einsenders), Control-Platine lokal freigelegt, 2026-11-18 bis 2026-11-23.
Bauteil-Aufdrucke: [VNSA_Control_Board_Parts_de.md](VNSA_Control_Board_Parts_de.md). U53 ist ein N32G457QEL7 im LQFP128: Pin 1 oben links,
Zählung gegen den Uhrzeigersinn, 32 Pins je Seite.

| Status | Bedeutung |
|---|---|
| **gemessen** | Durchgang oder Spannung an diesem Gerät gemessen |
| **gesehen** | an diesem Gerät mit bloßem Auge oder als durchgehende Bahn im Mikroskop verfolgt |
| **Foto** | aus Mikroskopfotos dieses Geräts; Zuordnung über Abzählen der Pins oder die Reihenfolge im Bahnbündel (wahrscheinlich) |
| **Firmware** | aus der statischen Analyse der Hersteller-Control-Firmware A 151 (gegengeprüft an A 148); die Bahn auf der Platine ist nicht verfolgt |
| **Datenblatt** | Anschluss eines Bausteins laut Datenblatt; die Verbindung ist nicht verfolgt |
| **Liste** | aus der Bauteilliste oder einem öffentlichen Foto einer V2.0-Platine, an diesem Gerät nicht gesehen |
| **offen** | unbekannt |

„Keine Bahn“ heißt: Auf den Fotos führt oben keine Bahn vom Pad weg. Eine Bahn, die unter dem Gehäuse zu einer Durchkontaktierung läuft, ist von oben nicht zu sehen.

## Stecker

| Ref | Bestückungsdruck | Signal | Netz / MCU-Pin | Status |
|---|---|---|---|---|
| J14 | `GND/Button_S/CAN_L/CAN_H` | CAN_H, CAN_L, GND | Busseite eines CAN-Isolators, eigene Masse | Liste; Lage gesehen |
| | | Button_S | nicht verfolgt | offen |
| J15 | `GND/CLK/DIO/3.3V` | CLK | PA14 / SWCLK, Pin 97 | gesehen |
| | | DIO | PA13 / SWDIO, Pin 94 | gesehen |
| | | 3.3V (quadratisches Pad), GND | 3V3, GND | Foto |
| J16 | `GND/RX/TX/3.3V`, Richtung aus Sicht der MCU | RX | PA10 / USART1 RX, Pin 91 | gesehen |
| | | TX | PA9 / USART1 TX, Pin 90 | Foto |
| | | 3.3V, GND | 3V3, GND | gemessen |
| J18 | `GND/RX/TX`, Richtung aus Sicht des Moduls | RX | PE2 / UART6 TX, Pin 1 (MCU → FC41D) | gemessen¹ |
| | | TX | PE3 / UART6 RX, Pin 2 (FC41D → MCU) | gemessen¹ |
| | | GND | GND | Bestückungsdruck |
| J19 | `GND/W RX/W TX` | W RX, W TX | zu Pins an einer Ecke des FC41D über einen nicht bestückten Brückenwiderstand, im Auslieferungszustand also nicht verbunden | gesehen |
| J20 | 2 × 5 | LAN | über U64 zur RJ45-Buchse | Liste |
| LED-Panel | `5V/SCL/SDA/GND` | SCL, SDA | PC0 (Pin 21), PC1 (Pin 22) | Firmware |
| | | 5V | 5 V | im Gebrauch bestätigt |
| | | GND | GND | Foto |

¹ Funktion und Richtung der Strecke sind sicher: Die MCU sendet auf PE2 und empfängt auf PE3 (Firmware, und bestätigt durch passives Mithören auf beiden Leitungen bei 115200 Baud ohne Rahmenfehler).
Die Zuordnung zu den Pads stammt aus einer Durchgangsmessung (Pad RX an Pin 1, Pad TX an Pin 2); eine spätere Prüfung der Verdrahtung ließ eine Vertauschung der beiden Pads offen. Vor Gebrauch nachmessen.

Hinweise:

- **J16** ist die TTL-Seite von USART1, dem UART der RS485-Schnittstelle (115200 8N1, kein Driver-Enable-Pin in der Firmware, siehe
  [VNSA_Control_FW_v151_Vollanalyse_de.md](../../Control_FW/VNSA_Control_FW_v151_Vollanalyse_de.md) §5.3). Der RS485-Transceiver ist nicht identifiziert;
  sein Empfängerausgang hängt vermutlich ebenfalls an PA10. J16 RX nicht treiben.
- **J18** ist die AT-Strecke zwischen U53 und dem FC41D (UART6, 115200 Baud).
- **J14** liegt auf der Busseite eines CAN-Isolators. Sein GND ist deshalb nicht das GND der Control-Platine (vom Isolator her zu erwarten, nicht gemessen);
  ein CAN-Adapter an J14 gehört an J14 GND. An welchen Isolator J14 angeschlossen ist (U62, U48 oder beide), ist nicht verfolgt.
  Der CAN-Isolator von U53 ist U62, nicht U48 (siehe Bauteilliste). Busbeobachtung an U62: [VNSA_CAN_Bus_Feldbeobachtung_de.md](../../CAN_Bus/VNSA_CAN_Bus_Feldbeobachtung_de.md).

## MCU-Pins (U53)

Funktionen aus der Firmware, sofern nicht anders angegeben.

| Pin | Port | Funktion | Verbunden mit | Status |
|---|---|---|---|---|
| 1 | PE2 | UART6 TX, 115200 | FC41D RX, J18 | gemessen |
| 2 | PE3 | UART6 RX, Pull-up | FC41D TX, J18 | gemessen |
| 3, 4 | PE4, PE5 | Versorgung und Reset des FC41D: beim Start beide 1000 ms low, dann erst PE5 und danach PE4 high | FC41D oder ein Schalttransistor; welcher Pin was tut, ist offen | Firmware |
| 6 | VBAT | Backup-Domäne | Supercap | Liste |
| 8, 9 | PC14, PC15 | LSE, von der Firmware nicht genutzt | Y2 (Kandidat mit Metalldeckel) | Foto |
| 18, 19 | OSC_IN, OSC_OUT | HSE 8 MHz | Y3 | gesehen |
| 21 | PC0 | LED-Bus Takt, Gegentakt | LED-Panel SCL | Firmware |
| 22 | PC1 | LED-Bus Daten, Open-Drain, ACK wird zurückgelesen | LED-Panel SDA | Firmware |
| 32 | PA3 | 1-Hz-Rechteck (Hersteller-Firmware) | R567 (1 kΩ) → D131 (LED-Bauform) | Foto |
| 35 | PA4 | QSPI NSS | U55 Pin 1 CS# | Firmware, Datenblatt |
| 36 | PA5 | QSPI SCK | U55 Pin 6 CLK | Firmware, Datenblatt |
| 37 | PA6 | QSPI IO0 | U55 Pin 5 DI/IO0 | Firmware, Datenblatt |
| 38 | PA7 | QSPI IO1 | U55 Pin 2 DO/IO1 | Firmware, Datenblatt |
| 39 | PC4 | QSPI IO2, in Ruhe Ausgang high | U55 Pin 3 WP#/IO2 | Firmware, Datenblatt |
| 40 | PC5 | QSPI IO3, in Ruhe Ausgang high | U55 Pin 7 HOLD#/IO3 | Firmware, Datenblatt |
| 60 | PE15 | Ausgangsregister beschrieben (Modbus 45026), nie als Ausgang konfiguriert | keine Bahn | Foto |
| 61 | PB10 | Ausgangsregister beschrieben (Modbus 45025), nie als Ausgang konfiguriert | Bahn vorhanden, Ziel offen | Foto |
| 65 | PB12 | SPI2 CS des CH395 | U63 SCS | Firmware |
| 66 | PB13 | SPI2 SCK | U63 SCK | Firmware |
| 67 | PB14 | SPI2 MISO | U63 SDO | Firmware |
| 68 | PB15 | SPI2 MOSI | U63 SDI | Firmware |
| 69 | PD8 | CH395 INT#, Eingang | U63 INT# | Firmware |
| 70 | PD9 | CH395 Reset, aktiv low | U63 RSTI | Firmware |
| 90 | PA9 | USART1 TX (RS485), 115200 8N1 | J16 TX, RS485-Transceiver | Foto |
| 91 | PA10 | USART1 RX | J16 RX, RS485-Transceiver | gesehen (J16) |
| 92 | PA11 | CAN1 RX, Pull-up | U62 Pin 3 RXD | Firmware, Datenblatt; CAN-Verkehr liegt an U62 Pin 3 an |
| 93 | PA12 | CAN1 TX | U62 Pin 6 TXD | Firmware, Datenblatt |
| 94 | PA13 | SWDIO | J15 DIO | gesehen |
| 97 | PA14 | SWCLK | J15 CLK | gesehen |
| 123 | PB8 | I2C1 SCL (Remap) | U54 Pin 6 SCL | Firmware, Datenblatt |
| 124 | PB9 | I2C1 SDA (Remap) | U54 Pin 5 SDA | Firmware, Datenblatt |
| 125 | PE0 | Open-Drain, low vor I²C-Zugriffen; vermutlich Schreibschutz des EEPROM | U54 Pin 7 WP | Firmware |
| 126 | PE1 | von der Firmware nicht genutzt | Bahn vorhanden, Ziel offen | Foto |

## Versorgung und Masse

| Netz | Bekannt | Status |
|---|---|---|
| 3V3 | Ausgang U51; Pin 3.3V von J15 und J16; U62 Pin 1 | gemessen (J16, U62), gesehen (U51) |
| 5 V | Pin 5V des LED-Panel-Steckers | im Gebrauch bestätigt; Herkunft offen |
| Eingang U51 | – | offen |
| GND (Control-Platine) | J15, J16, J18; U62 Pin 2 | gemessen (U62), Foto |
| GND (CAN-Busseite) | J14 | getrennt vom GND der Control-Platine (erwartet), nicht gemessen |

## Weitere Beobachtungen

- **XFMC.** Die Hersteller-Firmware schaltet bei jedem Start 30 Pins auf den externen Speicher-Controller (8-Bit-Datenbus); den Controller selbst
  beschreibt die MCU-Identifikation (`../MCU_Identifikation/`). Auf dieser Platine zeigen PD4 (NOE, Pin 106), PG4 und PG5 (Pin 112/113) keine Bahn,
  PD0, PD1, PD5 und PD7 dagegen schon. Die Bauteilliste nennt keinen Speicherbaustein. Ein Parallelspeicher an diesem Bus ist auf dieser Platine
  deshalb unwahrscheinlich (nur Foto, siehe die Grenze oben).
- **PB10 und PE15.** Das passt zu `NO_OP` für die Register 45025/45026 in
  [VNSA_Register_Referenz_de.md](../../Modbus_RS485_TCP/VNSA_Register_Referenz_de.md): Die Pins werden beschrieben, aber nie auf Ausgang geschaltet.
  Auf der Platine hat PB10 eine Bahn, PE15 keine.

## Offene Punkte

1. Platinenrevision dieses Geräts (der Aufdruck liegt unter dem Verguss).
2. RS485-Transceiver: Typ, Richtungsumschaltung, Abschluss.
3. PE4/PE5: welcher Pin die Versorgung des FC41D schaltet und welcher den Reset.
4. J14: Weg von `Button_S`, an welchem CAN-Isolator J14 hängt, Massetrennung per Messung.
5. Ziele von PB10 und PE1; wohin die XFMC-Bahnen an PD0, PD1, PD5 und PD7 führen.
6. U54 auf der Unterseite und die I²C-Pull-ups.
7. Herkunft der 5 V und der Eingang von U51.
