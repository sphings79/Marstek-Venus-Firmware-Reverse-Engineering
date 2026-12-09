# Modbus-Änderungen zwischen Control v149 und v151 (Venus D)

> 🇬🇧 English version: [VNSD_Modbus_Changes_v149_v151.md](VNSD_Modbus_Changes_v149_v151.md)

**Stand:** 2026-11-30. Statische Analyse der Control-Firmware v149 und v151. **v149 wurde nicht am Gerät gemessen.**

## 1. Ergebnis

- In der Lesetabelle ändert sich **nur ein Register: 32102**. Alle 246 Einträge haben sonst dieselben Nummern, Typen, Skalen
  und Anzahlen (nur die RAM-Quelladressen sind verschoben).
- `FC03_Read_Handler`, `Read_Serializer`, `Modbus_Dispatcher`, `RS485_FC03_ReadWrite_Handler` und
  `RS485_Modbus_MapReadRegister` sind in v149 und v151 **instruktionsgleich** (Adressen ausgeblendet).
- Von den vier bekannten Fehlern ist in v151 **einer behoben** (Auswirkung des 32103-Absturzes), drei bestehen weiter.

## 2. Bekannte Fehler

| Problem | v149 | v151 | Details |
|---|---|---|---|
| 32103 einzeln lesen → keine Antwort, Session tot | im Code vorhanden | **behoben**: Exception 02 | [32103](VNSD_FW_Bug_32103_Einzellesezugriff_ohne_Antwort_de.md) |
| 32101 Batteriestrom: negative Werte falsch (vorzeichenlose Skalierung) | falsch | **unverändert falsch** | [Read-Serializer](VNSD_FW_Bug_Read_Serializer_Vorzeichen_2026-08-22_de.md) |
| 44002 / 44003 lesen nach einem Neustart 0 | im Code vorhanden | **unverändert** | [44002/44003](VNSD_FW_Bug_44002_44003_Ruecklesewert_nach_Neustart_de.md) |
| Exception-Antwort deklariert ein Byte zu viel (MBAP-Länge; Client wartet bis zum Timeout) | vorhanden | **unverändert** | [MBAP-Länge](VNSD_FW_Bug_Exception_Frame_MBAP_Length_2026-09-20_de.md) |

Die Ursache des 32103-Absturzes (nicht ausgerichteter Float-Zugriff im `Read_Serializer`) steckt weiter im Code. v151 erreicht
sie über 32103 nur nicht mehr, weil der Tabelleneintrag geändert wurde.

## 3. Register-Änderungen

| Register | v149 | v151 |
|---|---|---|
| 32102 | `float32` über 32102 und 32103 | `int16` nur auf 32102, gleicher Wert wie 30001 |
| 32103 | zweites Wort des Floats | in keinem Eintrag → Exception 02 |
| 47001 (`0xB799`) | – | neues Schreibregister, als funktionslos eingestuft, nicht beschreiben |
| 45030 (`0xAFE6`) | – | neuer Schreibfall, als funktionslos eingestuft, nicht beschreiben |
| 46500-Block | EEPROM ab `0x36BF` | EEPROM ab `0x3700` (seit v150), als funktionslos eingestuft |
| 44002 / 44003 schreiben | Obergrenze 2500 W | Obergrenze 2500 W |

> **Achtung bei Blockabfragen:** Jeder Block, der 32103 enthält (z. B. 32102–32104 oder 32100–32109), wird in v151
> **komplett mit Exception 02 abgelehnt**. Unter v149 wird er beantwortet.

Tabellenvergleich: [Descriptor-Diff v149.2 → v150](VNSD_Descriptor_Table_Diff_v1492_vs_v150_de.md),
[Descriptor-Diff v150 → v151](VNSD_Descriptor_Table_Diff_v150_vs_v151_de.md),
[Control-Diff v149 → v149.2](../Control_FW/VNSD_Control_Diff_v149_v1492_de.md).

## 4. Verbindungsabbrüche

| | v149 | v151 |
|---|---|---|
| TCP-Keepalive (Leerlaufzeit) | 10 000 ms, beim Modbus-Socket nicht angewendet | 60 000 ms, auch auf Port 502 |
| Cloud nicht erreichbar | kein automatischer Reset im HTTP-Client-Task des Ethernet-Wegs | **kompletter Neustart** nach ca. 4 h 25 min, wiederholt sich |

- **Cloud-Watchdog:** Bei blockierter Cloud startet v151 regelmäßig neu und trennt dabei alle Modbus-Verbindungen. Der
  Wechselrichterausgang ist während des Neustarts aus, auch im EPS-Betrieb. Danach lesen 44002/44003 wieder 0. Ein lokaler
  Endpoint, der die Uploads annimmt, hält den Rückstau klein und verhindert den Neustart. v150 setzte stattdessen etwa alle
  30 Minuten den Netzwerkchip zurück. Details: [Cloud-Watchdog v150/v151](../Control_FW/VNSD_Control_Cloud_Blocked_Watchdog_v150_v151_de.md).
- **Abbrüche während eines Registerscans** (unter v150 beobachtet): Ursache offen, siehe
  [Netzabrisse](VNSD_Netzabrisse_waehrend_Registerscan_2026-09-20_de.md). Ob das geänderte Keepalive hilft, ist nicht getestet.

## 5. Belege und Grenzen

- Den 32103-Absturz gibt es als Messung nur für v150. Für v149 folgt er aus identischem Code, identischem Tabelleneintrag
  (`float32`) und der nicht ausgerichteten Quelladresse (`0x20014E90` + 2).
- Der Schreibpfad (`Write_Handler`) wurde nicht vollständig Fall für Fall verglichen; die Zeilen oben stützen sich auf die
  Versions-Diffs und die Prüfung der Zweige 44002/44003 und 46500.
- Venus A und E3 wurden hier nicht betrachtet.
