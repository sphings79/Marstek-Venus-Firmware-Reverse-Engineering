# Venus A – Internal CAN bus: field observation

> 🇩🇪 Deutsche Version: [VNSA_CAN_Bus_Feldbeobachtung_de.md](VNSA_CAN_Bus_Feldbeobachtung_de.md)

**Status 2026-11-23.** Passive observation of the internal CAN bus on one Venus A main unit (the contributor's own device).
It adds measured values to the static analyses, e.g. [VNSA_Micro_FW_v1211_Full_Analysis.md](../VNS_Micro_Inverter/VNSA_Micro_FW_v1211_Full_Analysis.md) §4.1
and [VNSA_BMS_FW_v1105_Full_Analysis.md](../BMS/VNSA_BMS_FW_v1105_Full_Analysis.md). Only summary values are given here, no frame contents.

## Setup

- **Tap:** RXD of U62 (pin 3), the logic side of the CAN isolator of the Control MCU (3.3 V, GND of the control board).
  U62, not U48, is that isolator: see [VNSA_Control_Board_Connectors.md](../Hardware_Recherche/Marstek%20Venus%20A/VNSA_Control_Board_Connectors.md).
- **Receiver:** a CAN controller in listen-only mode, connected through a series resistor. It does not transmit (no ACK, no error frames).
- **Firmware on the unit:** Control 148, Micro 119, BMS 109.
- **Runs:** two windows of 15 s on 2026-11-23: (a) first check after fitting the tap, (b) at the installation site, outdoors at night,
  grid and PV connected, no Ethernet.

## Results

| Value | Run a | Run b |
|---|---|---|
| Bit rate | 500 kbit/s | 500 kbit/s |
| Bus errors | none, receiver stayed error-active | none |
| Frame rate | about 65 frames/s | about 67 frames/s |
| Distinct extended (29-bit) identifiers within 15 s | 42 | 43 |

- `0x1801FFAA`, the master heartbeat to the packs in the BMS analyses, appears **every 500 ms**. The static analyses describe it as periodic; this gives the period on a running unit.
- The BMS frame family `0x18nnAA01` (PF frames in the BMS analyses) is present.

## Fit with the static analyses

- 500 kbit/s and 29-bit identifiers match the Venus A Micro 1211 analysis (§4.1).
- Control 148 is not among the analysed Venus A versions; the observation shows the same bus parameters for it.

## Limits

- One unit, two short windows. Operating states were not varied; charging and discharging over a longer time have not been recorded yet.
- Rates and counts are rounded.
- Payloads are not evaluated in this note.
