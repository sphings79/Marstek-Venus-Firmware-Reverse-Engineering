# Venus A – Interner CAN-Bus: Feldbeobachtung

> 🇬🇧 English version: [VNSA_CAN_Bus_Field_Observation.md](VNSA_CAN_Bus_Field_Observation.md)

**Stand 2026-11-23.** Passive Beobachtung des internen CAN-Busses an einem Venus-A-Hauptgerät (eigenes Gerät des Einsenders).
Sie ergänzt die statischen Analysen, etwa [VNSA_Micro_FW_v1211_Vollanalyse_de.md](../VNS_Micro_Inverter/VNSA_Micro_FW_v1211_Vollanalyse_de.md) §4.1
und [VNSA_BMS_FW_v1105_Vollanalyse_de.md](../BMS/VNSA_BMS_FW_v1105_Vollanalyse_de.md), um Messwerte. Hier stehen nur zusammengefasste Werte, keine Rahmeninhalte.

## Aufbau

- **Abgriff:** RXD von U62 (Pin 3), die Logikseite des CAN-Isolators der Control-MCU (3,3 V, GND der Control-Platine).
  Dieser Isolator ist U62, nicht U48: siehe [VNSA_Control_Board_Connectors_de.md](../Hardware_Recherche/Marstek%20Venus%20A/VNSA_Control_Board_Connectors_de.md).
- **Empfänger:** ein CAN-Controller im Listen-only-Modus, angeschlossen über einen Reihenwiderstand. Er sendet nichts (kein ACK, keine Fehlerrahmen).
- **Firmware am Gerät:** Control 148, Micro 119, BMS 109.
- **Läufe:** zwei Fenster von je 15 s am 2026-11-23: (a) erste Prüfung nach dem Anbringen des Abgriffs, (b) am Aufstellort, draußen, nachts,
  Netz und PV angeschlossen, ohne Ethernet.

## Ergebnisse

| Wert | Lauf a | Lauf b |
|---|---|---|
| Bitrate | 500 kbit/s | 500 kbit/s |
| Busfehler | keine, Empfänger blieb error-active | keine |
| Rahmenrate | etwa 65 Rahmen/s | etwa 67 Rahmen/s |
| Verschiedene erweiterte Kennungen (29 Bit) in 15 s | 42 | 43 |

- `0x1801FFAA`, in den BMS-Analysen der Master-Heartbeat an die Packs, kommt **alle 500 ms**. Die statischen Analysen nennen ihn periodisch; hier steht die Periode am laufenden Gerät.
- Die BMS-Rahmenfamilie `0x18nnAA01` (PF-Rahmen in den BMS-Analysen) ist vorhanden.

## Abgleich mit den statischen Analysen

- 500 kbit/s und 29-Bit-Kennungen passen zur Analyse des Venus-A-Micro 1211 (§4.1).
- Control 148 gehört nicht zu den analysierten Venus-A-Versionen; die Beobachtung zeigt für sie dieselben Busparameter.

## Grenzen

- Ein Gerät, zwei kurze Fenster. Betriebszustände wurden nicht variiert; Laden und Entladen über längere Zeit sind noch nicht aufgezeichnet.
- Raten und Anzahlen sind gerundet.
- Nutzdaten werden in dieser Notiz nicht ausgewertet.
