# Venus A – Control board connectors and MCU pin map

> 🇩🇪 Deutsche Version: [VNSA_Control_Board_Connectors_de.md](VNSA_Control_Board_Connectors_de.md)

Observed on one Venus A main unit (the contributor's own device) with the control board exposed locally, 2026-11-18 to 2026-11-23.
Part markings: [VNSA_Control_Board_Parts.md](VNSA_Control_Board_Parts.md). U53 is an N32G457QEL7 in LQFP128: pin 1 top left,
counted counter-clockwise, 32 pins per side.

| Status | Meaning |
|---|---|
| **measured** | continuity or voltage measured on this unit |
| **seen** | followed on this unit by eye or as a continuous trace under the microscope |
| **photo** | from microscope photos of this unit; assignment by counting pins or by the order in a trace bundle (likely) |
| **firmware** | from static analysis of the vendor Control firmware A 151 (cross-checked against A 148); the trace on the board was not followed |
| **datasheet** | pin of a part according to its datasheet; the connection was not followed |
| **list** | from the part list or a public photo of a V2.0 board, not seen on this unit |
| **open** | unknown |

"No trace" means that no trace leaves the pad on the top side in the photos. A trace that runs under the package to a via cannot be seen from above.

## Connectors

| Ref | Silkscreen | Signal | Net / MCU pin | Status |
|---|---|---|---|---|
| J14 | `GND/Button_S/CAN_L/CAN_H` | CAN_H, CAN_L, GND | bus side of a CAN isolator, separate ground | list; position seen |
| | | Button_S | not traced | open |
| J15 | `GND/CLK/DIO/3.3V` | CLK | PA14 / SWCLK, pin 97 | seen |
| | | DIO | PA13 / SWDIO, pin 94 | seen |
| | | 3.3V (square pad), GND | 3V3, GND | photo |
| J16 | `GND/RX/TX/3.3V`, direction as seen from the MCU | RX | PA10 / USART1 RX, pin 91 | seen |
| | | TX | PA9 / USART1 TX, pin 90 | photo |
| | | 3.3V, GND | 3V3, GND | measured |
| J18 | `GND/RX/TX`, direction as seen from the module | RX | PE2 / UART6 TX, pin 1 (MCU → FC41D) | measured¹ |
| | | TX | PE3 / UART6 RX, pin 2 (FC41D → MCU) | measured¹ |
| | | GND | GND | silkscreen |
| J19 | `GND/W RX/W TX` | W RX, W TX | to pins at one corner of the FC41D through an unpopulated bridge resistor, i.e. not connected as delivered | seen |
| J20 | 2 × 5 | LAN | via U64 to the RJ45 socket | list |
| LED panel | `5V/SCL/SDA/GND` | SCL, SDA | PC0 (pin 21), PC1 (pin 22) | firmware |
| | | 5V | 5 V | verified in use |
| | | GND | GND | photo |

¹ Function and direction of the link are certain: the MCU sends on PE2 and receives on PE3 (firmware, and confirmed by passively listening on both lines at 115200 baud without framing errors).
The pad assignment comes from a continuity test (pad RX to pin 1, pad TX to pin 2); a later check of the wiring left a possible swap of the two pads open, so re-check it before relying on it.

Notes:

- **J16** is the TTL side of USART1, the UART of the RS485 interface (115200 8N1, no driver-enable pin in the firmware, see
  [VNSA_Control_FW_v151_Full_Analysis.md](../../Control_FW/VNSA_Control_FW_v151_Full_Analysis.md) §5.3). The RS485 transceiver has not been identified;
  its receiver output presumably sits on PA10 as well. Do not drive J16 RX.
- **J18** is the AT link between U53 and the FC41D (UART6, 115200 baud).
- **J14** sits on the bus side of a CAN isolator. Its GND is therefore not the GND of the control board (expected from the isolator, not measured);
  a CAN adapter at J14 belongs on J14 GND. Which isolator J14 is wired to (U62, U48 or both) has not been traced.
  The CAN isolator of U53 is U62, not U48 (see the parts list). Bus observation at U62: [VNSA_CAN_Bus_Field_Observation.md](../../CAN_Bus/VNSA_CAN_Bus_Field_Observation.md).

## MCU pins (U53)

Functions from the firmware unless stated otherwise.

| Pin | Port | Function | Connected to | Status |
|---|---|---|---|---|
| 1 | PE2 | UART6 TX, 115200 | FC41D RX, J18 | measured |
| 2 | PE3 | UART6 RX, pull-up | FC41D TX, J18 | measured |
| 3, 4 | PE4, PE5 | supply and reset of the FC41D: both low for 1000 ms at start, then PE5 and after it PE4 high | FC41D or a switching transistor; which pin does what is open | firmware |
| 6 | VBAT | backup domain | supercap | list |
| 8, 9 | PC14, PC15 | LSE, not used by the firmware | Y2 (candidate part with metal lid) | photo |
| 18, 19 | OSC_IN, OSC_OUT | HSE 8 MHz | Y3 | seen |
| 21 | PC0 | LED bus clock, push-pull | LED panel SCL | firmware |
| 22 | PC1 | LED bus data, open-drain, ACK read back | LED panel SDA | firmware |
| 32 | PA3 | 1 Hz square wave (vendor firmware) | R567 (1 kΩ) → D131 (LED footprint) | photo |
| 35 | PA4 | QSPI NSS | U55 pin 1 CS# | firmware, datasheet |
| 36 | PA5 | QSPI SCK | U55 pin 6 CLK | firmware, datasheet |
| 37 | PA6 | QSPI IO0 | U55 pin 5 DI/IO0 | firmware, datasheet |
| 38 | PA7 | QSPI IO1 | U55 pin 2 DO/IO1 | firmware, datasheet |
| 39 | PC4 | QSPI IO2, output high when idle | U55 pin 3 WP#/IO2 | firmware, datasheet |
| 40 | PC5 | QSPI IO3, output high when idle | U55 pin 7 HOLD#/IO3 | firmware, datasheet |
| 60 | PE15 | output latch written (Modbus 45026), never configured as output | no trace | photo |
| 61 | PB10 | output latch written (Modbus 45025), never configured as output | trace present, target open | photo |
| 65 | PB12 | SPI2 CS of the CH395 | U63 SCS | firmware |
| 66 | PB13 | SPI2 SCK | U63 SCK | firmware |
| 67 | PB14 | SPI2 MISO | U63 SDO | firmware |
| 68 | PB15 | SPI2 MOSI | U63 SDI | firmware |
| 69 | PD8 | CH395 INT#, input | U63 INT# | firmware |
| 70 | PD9 | CH395 reset, active low | U63 RSTI | firmware |
| 90 | PA9 | USART1 TX (RS485), 115200 8N1 | J16 TX, RS485 transceiver | photo |
| 91 | PA10 | USART1 RX | J16 RX, RS485 transceiver | seen (J16) |
| 92 | PA11 | CAN1 RX, pull-up | U62 pin 3 RXD | firmware, datasheet; CAN traffic present at U62 pin 3 |
| 93 | PA12 | CAN1 TX | U62 pin 6 TXD | firmware, datasheet |
| 94 | PA13 | SWDIO | J15 DIO | seen |
| 97 | PA14 | SWCLK | J15 CLK | seen |
| 123 | PB8 | I2C1 SCL (remapped) | U54 pin 6 SCL | firmware, datasheet |
| 124 | PB9 | I2C1 SDA (remapped) | U54 pin 5 SDA | firmware, datasheet |
| 125 | PE0 | open-drain, low before I²C access; presumably EEPROM write protect | U54 pin 7 WP | firmware |
| 126 | PE1 | not used by the firmware | trace present, target open | photo |

## Supply and ground

| Net | Known | Status |
|---|---|---|
| 3V3 | output of U51; pin 3.3V of J15 and J16; U62 pin 1 | measured (J16, U62), seen (U51) |
| 5 V | pin 5V of the LED panel connector | verified in use; origin open |
| Input of U51 | – | open |
| GND (control board) | J15, J16, J18; U62 pin 2 | measured (U62), photo |
| GND (CAN bus side) | J14 | separate from the control board GND (expected), not measured |

## Further observations

- **XFMC.** At every start the vendor firmware switches 30 pins to the external memory controller (8-bit data bus); the controller itself is
  described in the MCU identification (`../MCU_Identifikation/`). On this board PD4 (NOE, pin 106), PG4 and PG5 (pins 112/113) show no trace, while PD0, PD1, PD5 and PD7 do.
  The parts list names no memory chip. A parallel memory on this bus therefore looks unlikely on this board (photo only, see the limit above).
- **PB10 and PE15.** This matches `NO_OP` for registers 45025/45026 in
  [VNSA_Register_Reference.md](../../Modbus_RS485_TCP/VNSA_Register_Reference.md): the pins are written but never switched to output.
  On the board PB10 has a trace, PE15 has none.

## Open points

1. Board revision of this unit (the silkscreen is under the potting).
2. RS485 transceiver: type, direction control, termination.
3. PE4/PE5: which pin switches the FC41D supply and which one the reset.
4. J14: path of `Button_S`, which CAN isolator J14 is wired to, ground isolation by measurement.
5. Targets of PB10 and PE1; where the XFMC traces on PD0, PD1, PD5 and PD7 lead.
6. U54 on the bottom side and the I²C pull-ups.
7. Origin of the 5 V and the input of U51.
