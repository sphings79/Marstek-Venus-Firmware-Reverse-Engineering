# Control FW v158 (Venus E v1/v2, HMG-50) — BLE-Analyse

> 🇬🇧 English version: [HMG50_Control_FW_v158_Full_Analysis.md](HMG50_Control_FW_v158_Full_Analysis.md)

**Stand:** 2026-11-13. Nur statische Analyse — **kein Live-Mitschnitt, kein Hardwaretest.** Schwerpunkt: BLE-Protokoll, Geräteerkennung, Update-Pfad, Hardware-Umfang. Keine vollständige Funktion-für-Funktion-Analyse (838 Funktionen, nur Schlüsselfunktionen benannt).
**Binary:** `158_control_HMG-50_ac_app_0158_0228_2_102913.bin` (243.712 Byte, SHA-256 `1b20c4a224d3311030912c06d9f95c7026c7a475967476be87908b6154fc6682`, Build-String „Feb 28 2026 10:25:57“, Softwareversion 158 = `0x9E`; Archiv `Marstek FW Archiv/firmwares/HMG-50/Control/158/`)
**Verglichen:** Control 153, 155, 156, 158.1 (gleiches Archiv; BLE-Befehlssatz, RuntimeInfo-Builder).
**Ghidra:** `/HMG50/Control/<Archivdateiname>` (Projekt `Marstek_Venus`), Raw Binary, `ARM:LE:32:Cortex`, Basis `0x08000000`.
**Dekompilat:** `Dekompilate/HMG50_Control_v158/` (und `v153`, `v155`, `v156`, `v1581`; nur lokal, nicht im Repo).

Statusbegriffe: **bestätigt** = direkt im Code belegt · **vermutet** = plausibel (z. B. gleicher Offset wie bei VNSA/VNSD/VNSE3, Quelle nicht einzeln aufgelöst) · **unbekannt** = nicht ermittelt. Adressen gelten für v158, sofern nicht anders genannt.

---

## 1. Zusammenfassung

1. Venus E v1/v2 = Gerätetyp **`HMG-50`**, BLE-Name **`MST_ACCP_xxxx`**. Es ist eine **ältere Firmware-Linie** als VNSA/VNSD/VNSE3 (kein `VNS…`-String im Image).
2. **Transport und Framing sind identisch**: GATT `ff00` / `ff01` / `ff02`, Frame `73 | LEN | 23 | CMD | payload | XOR` (siehe [VNSD_BLE_Command_Map_v150_de.md](../BLE/VNSD_BLE_Command_Map_v150_de.md)).
3. **Kein BLE-OTA der Control-Firmware** (kein `0x52` / `0x3A` im Dispatcher). `0x10` und `0x1B` stoßen nur ein Update des **FC41D-Funkmoduls** an.
4. **RuntimeInfo (Cmd 0x03) hat 111 Byte** (v156 / v158 / v158.1; 109 bei v155, 104 bei v153). Felder bis Byte 93 liegen dort, wo die anderen Modelle sie haben; dahinter weicht das Layout ab (§5).
5. **Fehlende Befehle**: Peak Shaving (`0x29`), Self-Control-Offset (`0x55`), Surplus Feed-in (`0x41`), Batteriemodule (`0x42`). **Kein MPPT/PV**, ein Pack.
6. **Venus E v1 und v2 lassen sich anhand der Firmware nicht unterscheiden** (§8).

## 2. Identifikation

| Befund | Fundstelle | Status |
|---|---|---|
| BLE-Name per `AT+QBLENAME=MST_ACCP_%c%c%c%c` gesetzt; die 4 Zeichen sind Byte 8–11 des 12-stelligen MAC-Strings bei `0x20003b42` | `0x08006ed0` (`BLE_Set_AdvName_MST_ACCP`), Format-String `0x08006f2f`, Namensprüfung `MST_ACCP_` bei `0x08006fc8` | bestätigt |
| Der MAC-String entsteht aus der Modul-Antwort `+QBLEADDR:aa:bb:cc:dd:ee:ff` (ohne Doppelpunkte) | `0x08006820` (`BLE_Init_State_Machine`) | bestätigt |
| ⇒ Namenssuffix = letzte 4 Hex-Zeichen der BLE-MAC (Groß-/Kleinschreibung wie vom Modul geliefert: nicht geprüft) | — | bestätigt (Herleitung) |
| `MST_ACCP_` in allen untersuchten Versionen (153: Dateioffsets `0x6000` / `0x608c`; 158: `0x6f3c` / `0x6fcc`) | Byte-Suche | bestätigt |
| Device-Info-Antwort (Cmd 0x04): `type=%s,id=%s,mac=%s,dev_ver=%d,bms_ver=%d,fc_ver=%s` — **kein** `inv_ver`, **kein** `mppt_v` | Format-String `0x08005487`, Dispatcher case 4 | bestätigt |
| `type` ∈ {`HMG-50`, `HMG-25`, `HMG-1`}, **aus der BMS-Kapazität abgeleitet** (u16 bei `0x10007294+10`): 3001…5999 → `HMG-50`, 1…2999 → `HMG-25`, sonst `HMG-1`; abgelegt im EEPROM `0x3000` (8 Byte) | `0x08012c7c` (`Dev_DeriveType_From_BmsCapacity`), Log-Strings „Dev type [5.0] / [2.5] / [AC]“ | bestätigt (Logik); Einheit der Kapazität (vermutlich Wh) vermutet |
| `HMG-25` ↔ „VenusC“, `HMG-50` ↔ „VenusE“, `HMG-1` ↔ „Venus“ (Cloud-/Info-Strings) | `0x080113d0`, `0x0801cc64` | bestätigt |
| `dev_ver` = u16 bei `0x20002cd8+0x2a` (= 158); `fc_ver` = 13-Byte-String bei `0x200032a9` (Funkmodul-Firmware) | Dispatcher case 4, `0x08007230` | bestätigt |
| `bms_ver` liest **dasselbe Byte wie der SoC** (`0x10007294+6`) | Dispatcher case 4 vs. `0x08012584` / `0x0801ce44` | **Widerspruch, ungeklärt** — per Live-Mitschnitt prüfen |
| Standardwerte nach einer EEPROM-Initialisierung: Softwareversion 158, Local API **aus**, Port **30000**, WLAN-Defaults `SM471` / `Hame147258` (Hersteller-Defaults) | `0x08003f34` (`Eeprom_Config_Init`) | bestätigt |

## 3. Update-Pfad

| Befund | Fundstelle | Status |
|---|---|---|
| Der BLE-Dispatcher hat **kein** `0x52` / `0x3A` (v156: `case 0x52: break;`) ⇒ kein BLE-OTA der Control-Firmware | `0x08004fcc` (`BLE_Cmd_Dispatch`) | bestätigt |
| `Cmd 0x10` (Magic `0A 0B 0C` + 0/1) → `0x08007690` (`FC41D_Ota_Start`) → `AT+QWLANOTA=http://192.168.137.1/FC41D_OTA.rbl` = Update des **FC41D-Moduls** von einem lokalen Hotspot. `Cmd 0x1B` (Sub `0xAA` / `0x0A`) = URL-/Port-basiertes FC41D-OTA | `0x08007690`, `0x08007710` | bestätigt |
| Die `0x3A / 0x50 / 0x51 / 0x52`-Frames in `0x0800cd58` sind die **Master-Seite des BMS-Updates** (Control → BMS über CAN / RS-485; „Start to upgrade BMS with CAN/485“) — kein BLE-Empfänger | `0x0800cd58` (`Bms_Upgrade_Master_Rx`), `0x0800d1a8`, Strings `0x080218f4` / `0x08021918` | bestätigt (Rolle); Transportdetails unbekannt |
| Wie sich die Control-Firmware selbst aktualisiert (Cloud/HTTP + Bootloader?) | — | **unbekannt** |
| Das Control-Image enthält **keinen** `VNSA`- / `VNSD`- / `VNSE`-Tag. Brauchbare Marker: `MST_ACCP` und die Familientabelle `HMG-25` / `HMG-50` / `HMG-1` (158: `0x11424` / `0x11434` / `0x1143c`), dahinter `HME-4` / `HME-3`. Die drei `HMG-…`-Tags stehen **zusammen** in einem Image und trennen HMG-50 daher nicht von HMG-25 / HMG-1. | Byte-Suche über 153 / 158 / 158.1 | bestätigt |
| Kein VNSA- / VNSD- / VNSE3-Image im Archiv enthält `MST_ACCP` | Byte-Suche | bestätigt |
| BMS-Images HMG-50 / HMG-1 (215 / 216) haben **keinen** Text-Tag, nur den Trailer `FF FF 33 33` (wie jedes BMS-Image); Control-Images enden mit `FF FF FF FF` | Byte-Suche | bestätigt |

## 4. BLE-Protokoll

**Frame** (`0x08006a80`, Prüfsumme `0x08006a64`): `73 | Payloadlänge+5 | 23 | CMD | Payload | XOR(alle vorherigen Bytes)`. Beim Empfang gilt `param[2] == '#'` und `XOR(param[0..LEN-2]) == param[LEN-1]`, sonst „Data crc err“. Identisch zu VNSA/VNSD/VNSE3. — bestätigt
**Notify-Pfad:** `AT+QBLEGATTSNTFY=ff02,<len>` + Rohdaten (`0x08006fd8`); `ff00`, `ff01`, `ff02`, `ff06` als Strings bei `0x08006a44…`. — bestätigt

**Befehlssatz (v158, Dispatcher `0x08004fcc`):**

| Cmd | Funktion | Details / Grenzen | Status |
|---|---|---|---|
| 0x02 | Server-Typ | 0..2, EEPROM `0x441` | bestätigt |
| 0x03 | **RuntimeInfo** | 111 Byte, siehe §5 | bestätigt |
| 0x04 | Device-Info | Textliste, siehe §2 | bestätigt |
| 0x05 | Info-Block | 0x20 Byte | bestätigt (existiert) |
| 0x06 | Werksreset | Wert **1** (`0x08007644`: überschreibt EEPROM-Bereiche `0x3530`, `0x35b4` u. a.) und **2**; Wert 3 wird nur gespiegelt | bestätigt; genauer Umfang je Modus nicht vollständig ausgewertet |
| 0x08 | WLAN-Name lesen | | bestätigt |
| 0x09 | Arbeitsmodus | `0` (Auto / Eigenverbrauch), `1` (Manuell + Slot), `5` (Economy, in der Hersteller-App „AI“); Slot 0..9 | bestätigt |
| 0x0A | Zeitplan lesen | 10 Slots × 8 Byte (§6) | bestätigt |
| 0x0B | Zeit setzen | Jahr u16 (−2000), Monat, Tag, Std, Min, Sek | bestätigt |
| 0x0C / 0x0D | Develop-Mode | Magic `0A 0B 0C` | bestätigt |
| 0x0E | Work-Mode-Auto-Wechsel | cfg[0x70] | bestätigt |
| 0x0F | **EPS / Backup** | 0/1, Antwort = cfg[0] | bestätigt (Wirkung läuft über ein `0x1000xxxx`-Veneer, §9) |
| 0x10 | FC41D-OTA | Magic + 0/1 | bestätigt |
| 0x11 / 0x12 / 0x13 / 0x14 | Modulversion / EEPROM-Clear (Magic) / Fehlerinfo (0x118 Byte) / BMS-Info (0x50 Byte) | | bestätigt |
| 0x15 | **Leistungsklasse** | nur **800** (`0x320`) und **2500** (`0x9c4`); Klassen-Byte `0x1000713f`: 1 = 800 W, 0 = 2500 W, 2 = gesperrt (Anfrage wird abgelehnt) | bestätigt |
| 0x16 | max. Ladeleistung | u16 ≤ 2500 (`< 0x9c5`), EEPROM `0x202` | bestätigt |
| 0x17 | max. Entladeleistung | u16 ≤ 2500; bei Klasse 800 nur ≤ 800; EEPROM `0x204` | bestätigt |
| 0x18 | CT-Typ | Wert `< 12` (0..11) → cfg[0x72]; Werte **2** und **7** setzen zusätzlich Flags | bestätigt (Grenze); **Zuordnung Wert → Zähler unbekannt** |
| 0x19 | CT-Modus | 0/1 → cfg[0x71] | bestätigt |
| 0x1A | CT-Messwerte | 18 Byte = 4 × i32 + u16 | bestätigt |
| 0x1D | Phasen-Autoerkennung | Antwort 1 | bestätigt |
| 0x1B 0x1C 0x1E 0x1F 0x20 0x21 0x22 0x23 0x24 0x25 0x26 0x27 | URL/OTA, Event-Log, Config-Bytes, Info active upgrade, Parallelbetrieb, Zähler-IP, Config, Generator, VID, Power-Batch | | bestätigt (existieren) |
| 0x28 | **Local API + Port** | u8 enable + u16 Port (LE); cfg[0x7c], cfg[0x7d..7e] | bestätigt |
| 0x50 / 0x51 | VID, GID, XID schreiben / lesen | | bestätigt (existieren) |
| 0x53 | BLE-Advertising | `0x0A` dauerhaft (EEPROM `0x36bd`), `0x0B` nur laufend | bestätigt (ab v156) |
| 0x54 | **Entladetiefe** | Wert **0** oder **30…90**, gespeichert als `100 − DoD`; 0 → 88 % | bestätigt (ab v156) |
| 0x59 | **LED** | u8 → Byte `0x100070a1`, Antwort spiegelt | bestätigt (ab v158) |
| **fehlt** | 0x29 Peak Shaving, 0x41 Surplus Feed-in, 0x42 Batteriemodule, 0x43, 0x52 / 0x3A OTA, 0x55 Self-Control-Offset, 0x5A / 0x5B | kein Zweig im Dispatcher (die Labels `case 0x29…0x4f` in v155 / v156 sind leere Sprungtabellen-Einträge) | bestätigt |

## 5. RuntimeInfo (Cmd 0x03), Control 158 — Byte-Layout

Quelle: Builder `0x08007230` (`BLE_Build_RuntimeInfo_HMG`) zusammen mit `0x08012584` (`State_Update_RuntimeStruct`), das die Zustandsstruktur `T = 0x200035ef` füllt. Ausgabepuffer `0x20003a83`, Länge **0x6F = 111**. `p` = Payload-Offset (Frame-Byte − 4). `cfg` = Konfigurationsstruktur bei `0x20002d07`.

| p | Typ | Quelle (RAM) | Bedeutung | Status |
|---|---|---|---|---|
| 0 | u16 (aus Float per `VectorFloatToUnsigned`) | Float `0x200024e8` | Backup- / Off-Grid-Last (`offgrid_power`) | bestätigt (Quelle = Local-API `offgrid_power`); **Vorzeichen unklar** (Unsigned-Konvertierung) |
| 2 | i16 | Float `0x20002510` oder `0x200024e8` (abhängig von Flag `0x2000023b` und cfg[0]) | AC-Leistung (`ongrid_power`) | bestätigt (Quelle); Bedeutung vermutet |
| 4 | u8 | `0x100070d5` | Inverter- / Betriebszustand | Wertetabelle **unbekannt** |
| 5 | u8 | `0x200007f2` | WLAN-verbunden-Flag | bestätigt (dieselbe Variable wie `connect_flag` bei Cmd 0x08) |
| 6 | u8 | Konstante 1 | — | bestätigt |
| 7 | u8 | `0x200014aa` | CT verbunden (`ct_state`) | bestätigt |
| 9 | i16 | `SoC × Kapazität / 1000` | Restenergie | bestätigt (Formel); Einheit vermutet (×10 Wh) |
| 11 | u8 | BMS-Struktur `0x10007294`+6 | SoC | bestätigt |
| 12 | u16 | `0x20002cd8+0x2a` | Control- / EMS-Version (158) | bestätigt |
| 14 / 18 / 22 / 26 | u32 | `S2[0x1c]/10`, `S2[0x10]`, `S2[0x20]/10`, `S2[0x14]/10` (`S2 = 0x20002de7`) | Energie heute rein / Monat rein / heute raus / Monat raus | vermutet (gleiches Muster wie VNSD, einschließlich unskaliertem Monat-rein) |
| 30 | i32 | `S2[0xc]/100000` | unbekannt | unbekannt |
| 38 | u8 | cfg[1] | Arbeitsmodus (0 / 1 / 5; 3 nur lokal) | bestätigt (Cmd 0x09 schreibt cfg[1]) |
| 39 | u8 | cfg[0x70] | Auto-Wechsel-Flag (Cmd 0x0E) | bestätigt |
| 41 / 45 | u32 | `S2[4]/10`, `S2[8]/10` | Gesamt rein / Gesamt raus | vermutet |
| 49 | u16 | cfg[0] | **Backup / EPS an** | bestätigt (Cmd 0x0F) |
| 51, 53, 57, 61, 62, 63, 67 | gemischt | cfg[0x66], cfg[0x68], cfg[0x6c], `T`-Felder, `S2`-Felder | unbekannt | unbekannt |
| 71 | u8 | `0x1000713f` | **Leistungsklasse-Flag** (0 = 2500 W, 1 = 800 W, 2 = gesperrt) | bestätigt |
| 72 / 74 | u16 | Floats `0x2000029c` / `0x20000298` | Lade- / Entladeleistungs-Limit (wirksamer Wert, nicht der cfg-Wert) | **vermutet**; weicht von VNSE3 ab (dort Config-Wert) |
| 76 | u8 | `0x200014a8` | CT-Typ | vermutet |
| 77 | u8 | `0x100070d4` | Phase | vermutet |
| 78 | u8 | cfg[0x71] | **CT-Modus** | bestätigt (Cmd 0x19) |
| 79 | u16 | BMS-Struktur +0xc | BMS-Version | vermutet |
| 81 | 13 Byte ASCII | `0x200032a9` | Funkmodul-Firmware (`fc_ver`) | bestätigt |
| 96 / 97 | u8 | cfg[0x74] / cfg[0x76] | Parallelbetrieb „ready“ / Generator-Flag | bestätigt |
| **101** | u8 | cfg[0x7c] | **Local API an** | bestätigt |
| **102** | u16 LE | cfg[0x7d] | **Local-API-Port** (andere Modelle: Byte 105) | bestätigt |
| 109 | u8 | `0x20003d51` (= BLE-Advertising-Flag, Cmd 0x53) | **Bluetooth an** | bestätigt |
| 110 | u8 | `100 − cfg2[1]` | **Entladetiefe** | bestätigt |
| übrige (8, 94, 95, 98–100, 104–108) | u8 | verschiedene | unbekannt (VID-/GID-Statusflags u. Ä.) | unbekannt |

**Nicht im RuntimeInfo:** Batterieleistung, Netzleistung, Self-Control-Offset, LED-Status, MPPT, Surplus-Flag.

## 6. Arbeitsmodus-Zeitplan (Cmd 0x09 / 0x0A)

Set (`0x09`, Modus 1): Payload `[1][Slot][startH][startM][endH][endM][Tage][Leistung lo][Leistung hi][aktiv]`. Get (`0x0A`, `0x08007184`): 10 Slots × 8 Byte `[startH][startM][endH][endM][Tage][Leistung lo][Leistung hi][aktiv]`. Gleiches Layout wie bei VNSA/VNSD. — bestätigt (Struktur); Vorzeichenkonvention der Leistung (negativ = Laden, −1 = Eigenverbrauch) in dieser Firmware **nicht geprüft**.
Arbeitsmodi in der Firmware: `0` Auto, `1` Manuell, `3` Passive (nur Local API / MQTT), `5` AI / Economy (Strings „Auto / Manual / AI / Passive“ in `0x0801ce44`).

## 7. Hardware-Umfang

| Thema | Ergebnis | Status |
|---|---|---|
| MPPT / PV | kein `mppt`-String, kein PV-Block im RuntimeInfo, Device-Info ohne `mppt_v` ⇒ **AC-gekoppelt, keine PV-Eingänge**. (Die Local-API-Felder `pv_power` / `total_pv_energy` werden aus dem CT-Array `0x20002c6c` gefüllt — ein Namensrelikt, kein PV-Pfad.) | bestätigt (Abwesenheit); Relikt vermutet |
| Anzahl Packs | ein BMS-Datenblock (Cmd 0x14), kein Pack-/Modul-Report, kein Cmd 0x42 ⇒ **ein Pack** (Kapazitätsklasse über `HMG-25` / `HMG-50`); keine `pack_id`-Schleife wie im BMS von VNSA / VNSD | bestätigt (kein Multi-Pack-Pfad); Bedeutung der 0x50 Byte unbekannt |
| Ländergrenzen | `grid_stand` (Netzstandard) wird **nur über MQTT** gesetzt (`case 0x20` in `0x0800d8f8`, EEPROM `0x206`), nicht per BLE | bestätigt |

## 8. Venus E v1 vs. v2

Aus der Control-Firmware nicht unterscheidbar:
- Beide melden `type=HMG-50` (abgeleitet aus der BMS-Kapazität, nicht aus einer Hardware-Revision).
- „hardware“ in der Shell-Versionsausgabe (`0x0802c954`) ist das Leistungsklasse-Flag `0x1000713f` (0 / 1 / 2), keine v1/v2-Kennung.
- `hard_v` (MQTT-Info `cd=%d,hard_v=%d,boot_v=%d`) liest ein u16 aus `0x08001000` im Image; die Bytes dort (`02 05 0d e0`) sehen wie Code aus — **nicht interpretierbar**.
- Das Archiv führt „HMG-50“ gemeinsam als „Venus E Gen 1/2“; es gibt keine getrennten Images, und die Release-Notes unterscheiden sie nicht.

## 9. Offene Punkte

- **Aufrufe nach `0x1000xxxx`:** Veneers ab `0x08001328` (`movw / movt r12 … bx r12`) springen z. B. nach `0x10000c44`, `0x10006ea8`, `0x10006f04`, `0x10006f40`. Laut Scatter-Tabelle (`0x08033a10…`) ist `0x10000000…0x10007218` RAM (CCM), teils aus Flash **hinter dem Image-Ende** initialisiert (`0x0803db54` > `0x0803b800`). Wohin diese Aufrufe tatsächlich laufen, ist **ungeklärt**. Betroffen: EPS-Umschaltung (Cmd 0x0F → `0x10006ea8`), Parallelbetrieb (`0x0800133c`), Werksreset-Pfade (`0x10000c44`). Dass der Dispatcher die Config-Bytes setzt, ist bestätigt, der Effekt dahinter nicht.
- Der Reset-Vektor `0x08002ab1` zeigt mitten in eine Funktion (`AT+QIRD=…`); das Image-Layout (Header / Bootloader-Offset) ist nicht vollständig verstanden.
- CT-Typ-Werte 0..11 → welcher Zähler? Nicht aufgelöst (die Funktion mit `choose_meter` / `g_ct_type` bei `0x080037fc` liegt in Code, den Ghidra nicht angelegt hat).
- Bedeutung der BMS-Info (Cmd 0x14, 0x50 Byte), der `bms_ver`-Widerspruch (§2), Quellen von p72 / p74.
- Vorzeichen von p0 (Backup-Last) und des Batterieflusses ohne Live-Daten nicht bestätigbar.
- Fehlerinfo (0x13), Event-Log (0x1C), Parallelbetrieb (0x20), Generator (0x23): nur Existenz geprüft.
- Nicht ausgewertet: BMS-Firmware (nur Tags / Trailer), HMG-25- / HMG-1-Control (nicht im Archiv).
- Ghidra erkennt in diesem Image nur einen Teil des Codes (Code liegt hinter eingebetteten Literal-Pools). Der BLE-Dispatcher bei `0x08004fcc` war undefinierte Bytes und musste von Hand angelegt werden; weiterer versteckter Code ist möglich.

## 10. Pflichtprüfungen für eine neue Firmware

| Prüfung | Ergebnis |
|---|---|
| Modbus-Register | **nicht analysiert**; ein Task `vtask_modbus` und „modbus“-Strings existieren (vermutlich die RS-485-Zählerverbindung: `CT_Com_Send`, `CT_Loop_Read`); keine Registertabelle gesucht |
| BLE | §4 / §5 |
| Einspeiselimit | **nicht analysiert**; String `anti-feed` bei `0x0802c360`; Lade- / Entladelimits und Leistungsklasse: §4 |
| Update-Pfad | §3 |
| Cloud-Endpunkte | MQTT-Topics `marstek_energy/<…>/device/<id>/ctrl`, `marstek_energy/<…>/App/<id>/ctrl`, `marstek/<…>/server/<id>/ctrl`, `marstek/<…>/device/<id>/debug/ctrl`; HTTP `…hamedata.com/ems/api/v1/getDevicesApply`, `…/ems/api/v2/setAcCoupleReporting`, `…/external-services/api/v1/schedulings/policies`; FC41D-Modul-OTA `http://www.hamedata.com/app/download/neng/HM_HIE_FC41D_remote_ota.rbl` |
| Pack-Kapazität | ein Pack, keine `pack_id`-Schleife (§7); der Gerätetyp leitet sich aus der BMS-Kapazität ab (§2) |
| Erneute Prüfung nicht funktionaler Register | nicht anwendbar (für dieses Gerät gibt es noch keine Register-Map) |

## 11. Versionsvergleich Control 153 → 158.1

| Version | Changelog-Datum | RuntimeInfo-Länge | BLE-Befehle | Anmerkung |
|---|---|---|---|---|
| 153 | 2025-08-25 | **104 Byte** (0x68) | 0x02…0x28 | kein 0x53 / 0x54 / 0x59; Builder anders aufgebaut, nicht feldweise verglichen |
| 155 | 2025-10-27 | **109 Byte** (0x6D) | 0x02…0x28 | kein 0x53 / 0x54 / 0x59 |
| 156 | 2026-07-31 | **111 Byte** (0x6F) | + 0x53, 0x54 | 53 Stores, **identisch zu 158** |
| 158 | 2026-10-27 (Build 2026-02-28) | **111 Byte** | + 0x59 (LED) | Referenz |
| 158.1 (Beta) | — | **111 Byte** | wie 158 | Stores identisch zu 158 |

Folgen: Bluetooth-Schalter und DoD-Befehl gibt es ab v156, den LED-Befehl ab v158. Für 153 / 155 ist die Layout-Aussage nur für p0…p78 vermutet.

## 12. Abnehmer

Die Weboberfläche `marstek-ble-control` (v1.3.17) nutzt diese Analyse für ihre Venus-E-v1/v2-Ansicht; sie wurde **nicht an echter Hardware getestet**. Offene Fragen, die ein Live-Mitschnitt (Cmd 03 / 04 / 0A / 14 / 1A) klären würde: Vorzeichen und Einheiten von p0 / p2 / p72 / p74, der `bms_ver`-Widerspruch, die Wirkung von EPS und Arbeitsmodus 5.
