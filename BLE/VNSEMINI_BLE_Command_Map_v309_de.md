# BLE-Befehlsübersicht — Marstek Venus E Mini (VNSEMINI-0, Control-FW v309)

> 🇬🇧 English version: [VNSEMINI_BLE_Command_Map_v309.md](VNSEMINI_BLE_Command_Map_v309.md)

**Stand:** 2026-11-24. Nur statische Analyse des Control-Images (`VNSEMINI-0_PMU_V135_186556_42_FF_152925.bin`, Version 309 = `0x135`, Build-String „Nov  2 2026 18:13:13“). **Kein Live-Mitschnitt, kein Hardwaretest.** Begriffe: **confirmed** = im Code gesehen (Adresse angegeben), **assumed** = plausibel, nicht bewiesen, **unknown** = nicht ermittelt.
Kontext und die Ergebnisse zu Modbus / Local API / Cloud: [VNSEMINI_Control_FW_v309_Vollanalyse_de.md](../Control_FW/VNSEMINI_Control_FW_v309_Vollanalyse_de.md). Referenz für die Venus D: [VNSD_BLE_Command_Map_v150_de.md](VNSD_BLE_Command_Map_v150_de.md).

## 1. Zusammenfassung

1. **Transport und äußerer Rahmen gehören zur selben Familie** wie Venus D/E3 und HMG-50: GATT-Service `FF00` mit den Characteristics `FF01` (Schreiben), `FF02` (Notify), `FF06`; Frame `73 | LEN | 23 | CMD | Payload | XOR`, XOR über alle vorherigen Bytes. Antworten gehen über `AT+QBLEGATTSNTFY=ff02,<len>,<hex>`. confirmed (`AT+QBLEGATTSSRV=FF00`, `AT+QBLEGATTSCHAR=FF01/FF02/FF06` bei `0x08030b38…0x08030ca0`; Builder bei `0x0801130c…0x08014278`).
2. **Der Befehlssatz ist nicht der der Venus D.** Mehrere Opcodes tragen dieselbe Nummer mit anderer Bedeutung (z. B. `0x02`, `0x05`, `0x09`, `0x0B`, `0x19`, `0x28`); die D-Opcodes `0x15/0x16/0x17` (Leistung), `0x29` (Peak Shaving), `0x41/0x42`, `0x53/0x54/0x55/0x59` gibt es nicht. Details in §8.
3. **Der BLE-Name beginnt mit `MARS_VNSEM_`**, nicht mit `MST_…` (`MARS_VNSEM` wird von `Device_Info_Init` @`0x0802b8d0` nach `0x20003456` kopiert und von `Ble_Set_AdvName` @`0x08014278` verwendet: `AT+QBLENAME=%s_%s` mit den letzten 4 Hex-Zeichen der BLE-MAC). confirmed.
4. **BLE-OTA der Control-Firmware existiert** (eigene Frame-Familie mit 16-Bit-Länge, Opcodes `0x23 0x3A 0x50…0x54`, §6) und kann auch zwei weitere Controller versorgen (Typ 1 und 2). Das FC41D-Modul lässt sich zusätzlich mit Cmd `0x17` (`AT+QWLANOTA`) aktualisieren. confirmed.
5. **Cmd `0x05` setzt die WLAN-Zugangsdaten, und seine Antwort liefert das gespeicherte WLAN-Passwort im Klartext** (Setter schreibt den Passwortteil nach `cfgA+0x24`, der Antwort-Builder `BleResp_05` gibt den String bei `0x2000E6CC` = `cfgA+0x24` aus). confirmed per Adressrechnung; nicht auf der Luftschnittstelle gesehen.
6. **Urteil:** Die bestehenden Implementierungen `marstek-ble-control` / `marstek-ble-bridge` **können dieses Gerät nicht unverändert ansprechen** (Gerätefilter, Opcode-Bedeutung, RuntimeInfo-Layout, OTA-Frame). Wiederverwendbar: GATT-UUIDs, Framing/XOR, Zusammensetzen von Notifications. §9.

## 2. Ablauf einer Anfrage

| Schritt | Funktion | Adresse | Status |
|---|---|---|---|
| Der FC41D-UART-Frame kommt als Rohbytes an; eine Zeile, die mit `0x73` ('s') beginnt, ist ein BLE-Frame | `Wifi_Uart_Rx_Parse` | `0x0802ec84` | confirmed |
| Ist `byte[3] < 0x23` **oder** `byte[4] != 0x10`: normaler Befehl | `BLE_Cmd_Dispatch` | `0x08017100` | confirmed |
| sonst (`byte[3] >= 0x23` **und** `byte[4] == 0x10`): OTA-Frame | `BLE_Ota_Dispatch` | `0x080178e4` | confirmed |
| Prüfung normaler Frames: XOR über `byte[0 .. LEN-2]` gleich `byte[LEN-1]`; `byte[2] == 0x23`; ignoriert, solange das Statusbyte `0x2000E8D8+4` 3 oder 4 ist (Bedeutung unbekannt) | `BLE_Cmd_Dispatch` | `0x08017100` | confirmed |
| Handler antworten nicht direkt: Sie speichern einen Wert und rufen `Msg_Post(id, 1, 0x19)`; `Msg_Table_Dispatch` sucht die ID in einer Tabelle mit 117 Einträgen (12-Byte-Einträge `{id, Handler, arg}` bei `0x0802F8F8`) | `Msg_Post` `0x08016494`, `Msg_Table_Dispatch` `0x080164c4` | confirmed |
| Jeder Antwort-Handler baut die Payload als **Hex-String** mit `Sprintf`, wandelt sie in Bytes, bildet das XOR und sendet `AT+QBLEGATTSNTFY=ff02,…` | z. B. `BleResp_03_RuntimeInfo` `0x08012fbc` | confirmed |

Zur Zahlenkodierung: Mehrbyte-Werte in Antworten laufen vor `%04x` / `%08x` durch Byte-Swap-Hilfen (`Bswap16` `0x0802d06c`, `Bswap32` `0x0802d07c`), erscheinen also **Little-Endian** auf der Leitung. Ein Wert ohne Swap wäre Big-Endian (z. B. die Anfrage von Cmd `0x25`). Anfrage-Payloads werden als Rohbytes gelesen; u16-Felder in Anfragen sind Little-Endian, sofern nicht anders angegeben.

**Parser-Lücke im Dispatcher.** Die Sprungtabelle von `BLE_Cmd_Dispatch` (`tbb` bei `0x08017148`, Bytes bei `0x0801714c`) liegt mitten in Literaldaten; Ghidra konnte sie nicht auflösen. Die 20 Case-Rümpfe wurden als Funktionen `BLE_Case_xx` (`0x080171d6…0x08017730`) neu angelegt — siehe Index der Dekompilate.

## 3. Befehlstabelle (Anfragen)

`cfgA` = RAM-Struktur bei `0x2000E6A8`, `cfgB` = `0x2000B7A0`, `slots` = `0x2001478C` (Zeitplan), `G_` = absolute RAM-Adresse. „Antwort“ = Antwort-Builder / dessen Antwort-Opcode.

| CMD | Funktion | Anfrage-Payload (ab Byte 4) | Antwort | Status |
|---|---|---|---|---|
| 0x01 | No-op | – | keine | confirmed (Sprung ans Ende) |
| 0x02 | **Betriebsmodus setzen** | u8: 0 Auto, 1 UPS, 2 Manual, 3 AI (keine Bereichsprüfung) → `G_20002CC8` | `0x02`: 1 Byte `mode & 0x0F` (`0x08013404`) | confirmed (dieselbe Variable setzt `ES.SetMode`, liest `ES.GetMode`, Cloud `cd=02`) |
| 0x03 | **RuntimeInfo** (Zustand) | – | `0x03`: 120 Byte Payload, §5.1 (`0x08012fbc`) | confirmed |
| 0x04 | Geräteinfo | – | `0x04`: ASCII `type=VNSEMINI-0,id=<24 Hex-Zeichen>,mac=<12 Hex-Zeichen>` (`0x080117f8`); `id` = 96-Bit-Chip-UID als Hex (`FUN_0800ac28` liest `0x1FFFF7F0`, Ersatz `0x1FFFF270`), `mac` = BLE-MAC aus `+QBLEADDR` | confirmed. **Keine Versionsfelder** (anders als D) |
| 0x05 | **WLAN-Zugangsdaten setzen** | ASCII `SSID` + Trenner `<.,.>` + `Passwort`; ohne Trenner: nur SSID, Passwort wird gelöscht; setzt Reconnect-Flag `cfgA+0x16e`, sendet `AT+QSTAAPINFODEF=<ssid>,<pwd>` (Msg 0x40) | `0x05`: ASCII-String bei `0x2000E6CC` = `cfgA+0x24` = **das gespeicherte Passwort** (`0x08014008`) | confirmed (Setter `BLE_Case_05` @`0x08017206`) |
| 0x06 | Einstellungen auf Default | – (keine Magic Number) | `0x06`: `01` (`0x08011974`) | confirmed (`Settings_Reset_To_Default` `0x08023b78`: löscht Zeitplan-Slots, Netzlade-Klasse 800 W, LED 0, Local API aus + Ports 30000, Adv-Status 0, `cfgA+0x1ac`=800) |
| 0x07 | Statistik lesen | – | `0x07`: 16 × u32 aus einer Tabelle (`0x08012168`) | confirmed (Layout); Bedeutung unknown |
| 0x08 | WLAN-Name lesen | – (nur beantwortet, wenn `cfgA+0x160==1` und `cfgA+0xb6!=0`) | `0x08`: ASCII-SSID bei `0x2000E73A` (`0x080140c8`) | confirmed |
| 0x09 | Parametersatz lesen | – | `0x09`: 7 Byte = `u8 cfgB+0x10a`, `u8 G_2001A100+0x1e`, `u16 0`, `u8 cfgB+0x10c`, `u16 cfgB+0x10e` (`0x080136a0`) — Rücklesen der Cmds `0x35` und `0x38` | confirmed (Layout); Bedeutung unknown |
| 0x0A | **Zeitplan lesen** (6 Slots) | – | `0x0A`: 55 Byte, §5.3 (`0x08012874`) | confirmed |
| 0x0B | Zähler lesen | – | `0x0B`: 36 Byte = 9 × u32: `cfgB+0x04, +0x08, … +0x1c` (7 Werte), `u16 bei G_2001B6A8+0x168` erweitert, `FUN_0802060c()` (`0x08011a04`) | confirmed (Layout); Bedeutung unknown |
| 0x0E | Byte `G_20018EA8[0x3f]` setzen | u8 | `0x0E`: dieses Byte (`0x0801130c`) | confirmed (Layout); Bedeutung unknown |
| 0x14 | Batterieinfo lesen | – | `0x14`: 44 Byte, §5.2 (`0x08011490`) | confirmed (Layout) |
| 0x17 | **FC41D-Modul-OTA** | u8 Typ: `0xAA` = URL-String folgt; `0xA0` = URL-String + 1 abschließendes Port-Byte | keine direkte; sendet `AT+QWLANOTA=<url>[<port>]` (Msg 0x32); ohne URL gilt der Default `http://192.168.137.1/FC41D_OTA.rbl` (nur wenn `cfgA+0x160==1`) | confirmed (`BLE_Case_17` @`0x080175ba`, `Fc41d_Ota_Start_At` `0x08011b94`) |
| 0x18 | **Zähler-/CT-Typ + CT-MAC setzen** | u8 Typ (→ `G_20018EA8[0]`), dann 12 ASCII-Hex-Zeichen (CT-MAC); persistent (`FUN_0802bc5e`) | `0x18`: `01` (`0x080135b8`) | confirmed (Cloud `cd=18,ct_t=%d,mac=%12s`) |
| 0x19 | Byte `G_20018EA8[0x3d]` setzen | u8 (Cloud `cd=63`) | `0x19`: `01` (`0x08013ad0`) | confirmed (Speichern); Bedeutung assumed „Zähler-Phase / Modus“ |
| 0x1A | CT-Messwerte lesen | – | `0x1A`: 19 Byte (setzt eine 12-Hex-Zeichen-CT-ID voraus), §5.4 (`0x08011684`) | confirmed (Layout) |
| 0x1B | u16 `slots+4` setzen | u16 | `0x1B`: `01` (`0x080127e0`) | confirmed (Speichern); Bedeutung unknown |
| 0x20 | Byte `G_20018EA8[0x3e]` setzen (+ löscht `[0xb3]`, setzt CT-Zähler zurück) | u8 (Cloud `cd=58`) | `0x20`: Byte `[0x3e]` (`0x08014188`) | confirmed (Speichern); Bedeutung unknown |
| 0x21 | **Zähler-IP setzen** | u8 Untertyp `0x0A` + IP-String (gespeichert bei `G_20018EA8+0x40`); anderer Untertyp löscht ihn | `0x21`: `0x08013948` (ASCII aus `G_20018EE8`) | confirmed (Cloud `cd=66,meter_ip=…`) |
| 0x24 | lesen (CT-/Zählertext) | – | `0x24`: `0x08011c60`, Daten bei `G_20018F07` | confirmed (existiert); Bedeutung unknown |
| 0x25 | UDP-Port-Override des Zählers setzen | u16 **Big-Endian** → `G_20018EA8+0xb0`, Marker `0xAA` bei `+0xb2`; persistent | `0x25`: `%02x` des u16 (`0x08013d98`; ein Wert > 0xFF ergibt > 2 Hex-Stellen — Builder-Eigenart) | confirmed (`Meter_Udp_Port` @`0x0801a5a8` nutzt ihn) |
| 0x26 | **BLE-Advertising** | u8: 1 = an, 2 = aus (`Ble.Adv` bildet enable 1→1, 0→2 ab); `cfgA+0x19e`, persistent | `0x26`: `01` (`0x08013524`) | confirmed |
| 0x27 | **LED** | u8 → `*G_20002E9A` (persistent). `Led.Ctrl` state 1 speichert 0, state 0 speichert 1 | `0x27`: `01` (`0x080137c8`) | confirmed (Speichern); Polarität assumed (0 = LED an) |
| 0x28 | **Netzlade-Leistungsklasse** | `byte4` → `cfgB+0x140` (1 = **1500 W**), `byte5` → `cfgB+0x180` (1 = **800 W**) | `0x28`: `01` (`0x08013a3c`) | confirmed (`Set.Ver` 800 → 0,1; 1500 → 1,0; Release Note „Netzlade-Leistungslimit 800 W/1500 W“) |
| 0x29 | Statusblock lesen | – | `0x29`: 45 × u16 = 90 Byte (`0x08011d40`) | confirmed (Layout); Quellen nicht aufgelöst |
| 0x2A | u8 `cfgA+0x1a2` setzen | u8 (Cloud `cd=60`); persistent | `0x2A`: Wert (`0x08013ca8`) | confirmed (Speichern); Bedeutung unknown |
| 0x2B | u8 `cfgA+0x1a3` setzen | u8 (Cloud `cd=61`) | `0x2B`: Wert (`0x08013bb8`) | confirmed (Speichern); Bedeutung unknown |
| 0x2C | u16 `cfgA+0x1ac` setzen | u16 LE (Cloud `cd=64`); Default 800 bei 0; persistent | `0x2C`: Wert (`0x08013e88`) | confirmed (Speichern); Bedeutung unknown |
| 0x2D | **Local API / UDP-Dienst** | u8 enable (→ `G_200115E4[0]`), u16 LE Port (`+2`), u16 LE zweiter Port (`+4`); persistent; Defaults 30000 / 30000 | `0x2D`: `%02x` von Byte 0 (`0x0801385c`) | confirmed (Cloud `cd=65`; der Local-API-Socket nutzt `+2`/`+4`) |
| 0x35 | 3 Werte setzen | u8 → `cfgB+0x10a`, u8 → `cfgB+0x10c`, i16 LE → `cfgB+0x10e` (Cloud `cd=54`) | `0x35`: `01` (`0x08011278`) | confirmed (Speichern); Bedeutung unknown |
| 0x38 | u8 `G_2001A100+0x1e` setzen | u8 (Cloud `cd=38`) | `0x38`: `01` (`0x08012330`) | confirmed (Speichern); Bedeutung unknown |
| 0x44 | **Entladetiefe (DoD)** | u8 → `G_2001A100+0x10` (**keine Bereichsprüfung über BLE**; `DOD.SET` akzeptiert 30…90) | `0x44`: `01` (`0x080118e0`) | confirmed |
| 0x45 | u16 `G_2001A100+0x18` setzen | u16 LE | `0x45`: `01` (`0x080113fc`) | confirmed (Speichern); Bedeutung unknown |
| 0x46 | **Zeit setzen** | 6 Byte: Jahr−2000, Monat, Tag, Stunde, Minute, Sekunde (Cloud `cd=33` nutzt dieselben sechs Werte) → `FUN_0802ba34` (RTC) | `0x46`: `01` (`0x08013f78`) | confirmed; Feldreihenfolge assumed |
| 0xA0 … 0xA5 | **Zeitplan-Slot 1 … 6** | 9 Byte: u8 enable, u16 LE Leistung, u8 `X`, u8 Start-Stunde, u8 Start-Minute, u8 End-Stunde, u8 End-Minute, u8 Wochentags-Bitmaske (§5.3) | `0xA0 … 0xA5`: `01` (`0x08012468 … 0x0801274c`) | confirmed (Layout aus `BLE_Cmd_Dispatch` und Cloud `cd=47…52`; `ES.SetMode` Manual schreibt dieselben Felder) |
| 0xAF | u8 `cfgA+0x1b0` setzen | u8 | keine (eine separate Antwort `0xAF` liest `cfgA+0x1b4`) | confirmed (Speichern); Bedeutung unknown |

Werte mit „Bedeutung unknown“ werden gespeichert und zurückgemeldet; ihre Verbraucher wurden nicht verfolgt.

## 4. Befehle, die hier fehlen (in der Venus-D-Map vorhanden)

`0x15 / 0x16 / 0x17` Leistungsklasse / max. Laden / max. Entladen, `0x1D` Phasenerkennung, `0x28` als Local-API-Schalter (hier: Netzlade-Klasse), `0x29` Peak Shaving, `0x41` Überschusseinspeisung, `0x42` Batteriemodule, `0x52` OTA (hier anderer Frame), `0x53` BLE-Advertising (hier `0x26`), `0x54` DoD (hier `0x44`), `0x55` Self-Control-Offset, `0x59` LED (hier `0x27`), `0x0B` Zeit setzen (hier `0x46`), `0x10 / 0x12 / 0x11` Entwicklermodus / EEPROM-Löschen / Modemversion. Gegenprobe im Dispatcher: Opcodes, die nicht in §3 stehen, laufen in den Default-Zweig (keine Antwort). confirmed.

## 5. Antwort-Layouts

Alle Offsets sind Payload-Offsets (Frame-Byte − 4).

### 5.1 RuntimeInfo (Cmd 0x03), 120 Byte

Builder `BleResp_03_RuntimeInfo` @`0x08012fbc`, Formatstring `0x080330c4`. u16/u32-Felder sind Little-Endian (vor dem Ausgeben byte-vertauscht). `cfgA` = `0x2000E6A8`, `cfgB` = `0x2000B7A0`. Viele Felder haben eine gesicherte Quelle, aber keine gesicherte Bedeutung; die Quellen stehen dabei, damit ein Live-Mitschnitt sie klären kann.

| # | Payload-Offset | Groesse | Quelle (RAM) | Bedeutung | Status |
|---|---|---|---|---|---|
| 1 | 0 | 2 | cfgB+0x56 (u16) | unbekannt (anderswo mit 4000 / 800 verglichen) | unknown |
| 2 | 2 | 2 | cfgB+0x58 (u16) | unbekannt (siehe oben) | unknown |
| 3 | 4 | 2 | cfgB+0x92 (u16) | unbekannt | unknown |
| 4 | 6 | 2 | cfgB+0x22 (u16) | unbekannt | unknown |
| 5 | 8 | 2 | cfgB+0x24 (u16) | unbekannt | unknown |
| 6 | 10 | 2 | G_2001A074+0x56 (u16) | Batterietemperatur (Bat.GetStatus teilt durch 10) | confirmed source / assumed unit |
| 7 | 12 | 2 | G_2001A074+0x58 (u16) | unbekannt (Nachbar der Batterietemperatur) | unknown |
| 8 | 14 | 4 | G_2001DD8C+0x24 (u32) | Batteriekapazitaet (Bat.GetStatus bat_capacity) | confirmed source |
| 9 | 18 | 2 | cfgA+0x1ae / 10 (u16) | Ladezustand in 0,1-%-Schritten (Local API teilt cfgA+0x1ae durch 100 fuer Prozent) | confirmed source / assumed unit |
| 10 | 20 | 4 | cfgB+0x72 (u32) | Off-Grid-Leistung (ES.GetStatus offgrid_power) | confirmed source |
| 11 | 24 | 1 | work-mode var 0x20002CC8 (u8) | Betriebsmodus: 0 Auto, 1 UPS, 2 Manual, 3 AI | confirmed |
| 12 | 25 | 1 | cfgA+0x168 (u8) | CT-/Zaehler-Status (EM.GetStatus ct_state) | confirmed source |
| 13 | 26 | 2 | FUN_08020b78() (u16) | Version eines anderen Controllers (nicht aufgeloest) | unknown |
| 14 | 28 | 2 | FUN_08022994() (u16) | Version eines anderen Controllers (nicht aufgeloest) | unknown |
| 15 | 30 | 2 | FUN_08026414() (u16) | Version eines anderen Controllers (nicht aufgeloest) | unknown |
| 16 | 32 | 1 | G_20014670+0x1a (u16, shown as %02x) | Flag, abgeleitet aus cfgB+0x6e >= 0x6a5 | unknown |
| 17 | 33 | 1 | cfgB[0] (u8) | unbekannt | unknown |
| 18 | 34 | 4 | cfgB+0x5c (s16 -> u32) | Netzleistung (ES.GetStatus ongrid_power; Vorzeichen nicht geprueft) | confirmed source |
| 19 | 38 | 1 | func_0x080227dc(cfgB+0x92) (u8) | unbekannt | unknown |
| 20 | 39 | 1 | cfgA+0x160 (u8) | FC41D-/WLAN-Statusflag (Cmd 0x08 und OTA pruefen es) | assumed |
| 21 | 40 | 1 | cfgB+0x4b6 (u8) | unbekannt | unknown |
| 22 | 41 | 1 | cfgA+0x161 (u8) | unbekannt (neben dem WLAN-Flag; evtl. MQTT-Status) | unknown |
| 23 | 42 | 1 | G_2001A100+0x10 (u8) | Entladetiefe (Ziel von DOD.SET / Cmd 0x44) | confirmed |
| 24 | 43 | 4 | cfgB+0x72 (u32, again) | Off-Grid-Leistung (zweite Kopie) | confirmed source |
| 25 | 47 | 2 | G_2001A074+0x3e (u16) | unbekannt | unknown |
| 26 | 49 | 1 | G_20002DB4+2 (u8) | unbekannt | unknown |
| 27 | 50 | 4 | constant 0 (u32) | reserviert | confirmed |
| 28 | 54 | 1 | abs(G_20019824+0x85) (u8) | WLAN-RSSI-Betrag (Wifi.GetStatus rssi) | confirmed source |
| 29 | 55 | 4 | G_2001470C+0x28 (u32) | Zaehler Nr. 1 von 7 (energieartige Summen, nicht aufgeloest) | unknown |
| 30 | 59 | 4 | G_2001470C+0x2c (u32) | Zaehler Nr. 2 | unknown |
| 31 | 63 | 4 | G_2001470C+0x30 (u32) | Zaehler Nr. 3 | unknown |
| 32 | 67 | 4 | G_2001470C+0x34 (u32) | Zaehler Nr. 4 | unknown |
| 33 | 71 | 4 | G_2001470C+0x38 (u32) | Zaehler Nr. 5 | unknown |
| 34 | 75 | 4 | G_2001470C+0x3c (u32) | Zaehler Nr. 6 | unknown |
| 35 | 79 | 4 | G_2001470C+0x40 (u32) | Zaehler Nr. 7 | unknown |
| 36 | 83 | 4 | G_2001B6A8+0x168 (u32) | unbekannt | unknown |
| 37 | 87 | 4 | FUN_0802060c() (u32) | unbekannt (auch in Cmd 0x14 und 0x0B) | unknown |
| 38 | 91 | 2 | cfgB+0x20 (u16) | Softwareversion eines anderen Controllers (Cmd 0x53 liefert dieselben drei Versionen); angenommen Micro / Wechselrichter | assumed |
| 39 | 93 | 2 | constant 0x0135 (u16) | Control-Firmware-Version 309 (auch G_2001470C+0x18) | confirmed |
| 40 | 95 | 2 | G_2001B6A8+0x16c (u16) | Softwareversion eines weiteren Controllers (dritter Wert von Cmd 0x53); angenommen BMS | assumed |
| 41 | 97 | 1 | G_20018EA8[0] (u8) | Zaehler-/CT-Typ (Selektor im Zaehler-Request-Builder) | confirmed |
| 42 | 98 | 1 | cfgB+0x4e (u8) | unbekannt | unknown |
| 43 | 99 | 1 | cfgA+0x19e (u8) | BLE-Advertising-Status (Cmd 0x26, Ble.Adv) | confirmed |
| 44 | 100 | 1 | G_20010600+2 (u8) | unbekannt (Byte 2 des Settings-Blocks) | unknown |
| 45 | 101 | 1 | cfgB+0x140 (u8) | 1 = 1500-W-Netzladeklasse gewaehlt (Set.Ver 1500) | confirmed |
| 46 | 102 | 1 | G_20018EA8+0xb3 (u8) | Zaehler-Untertyp / Phasenbyte (Cmd 0x1A, Cloud ct_ph) | assumed |
| 47 | 103 | 1 | cfgA+0x1a2 (u8) | unbekannt (gesetzt durch Cmd 0x2a / Cloud cd=60) | unknown |
| 48 | 104 | 2 | G_20014670+0xa (u16) | unbekannt | unknown |
| 49 | 106 | 1 | G_20014670[8] (u8) | unbekannt | unknown |
| 50 | 107 | 1 | G_20014670[6] (u8) | unbekannt | unknown |
| 51 | 108 | 1 | G_20014670[4] (u8) | unbekannt | unknown |
| 52 | 109 | 1 | G_20014670[2] (u8) | unbekannt | unknown |
| 53 | 110 | 1 | G_20014670[0] (u8) | unbekannt | unknown |
| 54 | 111 | 1 | G_20018EA8+0x3d (u8) | gesetzt durch Cmd 0x19 / Cloud cd=63 (Zaehler-Phasen-/Modusselektor) | assumed |
| 55 | 112 | 2 | cfgA+0x1ac (u16) | gesetzt durch Cmd 0x2c / Cloud cd=64, Default 800 (leistungsartiges Limit) | unknown semantics |
| 56 | 114 | 1 | G_200115E4[0] (u8) | Local API aktiv (Cmd 0x2d) | confirmed |
| 57 | 115 | 2 | G_200115E4+2 (u16) | Local-API-UDP-Port (Default 30000) | confirmed |
| 58 | 117 | 2 | G_200115E4+4 (u16) | zweiter Portwert (Default 30000) | confirmed |
| 59 | 119 | 1 | cfgB+0x180 (u8) | 1 = 800-W-Netzladeklasse gewaehlt (Set.Ver 800) | confirmed |

Payload-Laenge: 120 Bytes (Laengenbyte im Frame = 125).


Hinweise: Feld 16 ist ein u16, das mit `%02x` ausgegeben wird (ein Wert über 0xFF würde das Layout verschieben; die Quelle ist ein 0/1-Flag). Der Decompiler hat in dieser Funktion einige Argumente verloren; die Reihenfolge oben wurde aus der Befehlsfolge rekonstruiert und gegen den Formatstring geprüft (59 Umwandlungen, 59 Argumente).

### 5.2 Batterieinfo (Cmd 0x14), 44 Byte

Builder `BleResp_14_BatteryInfo` @`0x08011490`, Format `0x080333c4`: `u32 0, u32 0, u32 0, u16 SoC (cfgA+0x1ae/10), u16 G_2001DE10+0x18/10, u16 G_2001DD8C+0x20, u32 *G_2001D5C0, u32 G_2001D5C0+8, u16 Batterietemperatur (G_2001A074+0x56), u8 Flags (Bit7 = FUN_0800ace0(1), Bit6 = FUN_0800ace0(2)), u8 0, u16 G_2001DD8C+0x24, u32 FUN_0802060c(), u16 G_2001DE48+0x1c, u16 +0x1e, u16 +0x14, u16 +0x16`. Layout confirmed, Bedeutung unknown außer SoC / Temperatur / Kapazität (dieselben Quellen wie `Bat.GetStatus` der Local API). Die beiden Flag-Bits sind vermutlich Lade-/Entlade-Freigabe (die Local API meldet `charg_flag` / `dischrg_flag` aus zwei Bytes bei `0x2001DE94`) — nicht bewiesen, dass es dieselben Bits sind.

### 5.3 Zeitplan (Cmd 0x0A lesen, 0xA0…0xA5 schreiben)

Lese-Antwort (55 Byte, `BleResp_0A_ScheduleSlots6` @`0x08012874`, Format `0x08032ffc`):

```
u8 Betriebsmodus (G_20002CC8)
für Slot 1..6 (je 9 Byte):
   u8  enable          (slots+0xb0+2*(n-1))
   u8  X               (slots+0x08+2*(n-1); Bedeutung unbekannt)
   u16 Leistung (LE)   (slots+0xa4+2*(n-1); Vorzeichenkonvention nicht geprüft)
   u8  Start-Stunde    (slots+0x18+12*(n-1))
   u8  Start-Minute    (slots+0x16+12*(n-1))
   u8  End-Stunde      (slots+0x60+12*(n-1))
   u8  End-Minute      (slots+0x5e+12*(n-1))
   u8  Wochentags-Bitmaske (slots+0xbe+2*(n-1))
```
(Die Antwort verschränkt: `enable_k, X_k, power_k, sh_k, sm_k, eh_k, em_k, week_k`; die Feldreihenfolge wurde dem Formatstring entnommen.) Die Schreibbefehle `0xA0 … 0xA5` nehmen dieselben acht Werte in der Reihenfolge `enable, power(2), X, sh, sm, eh, em, week` (confirmed in `BLE_Cmd_Dispatch`; Cloud `cd=47…52` und `cd=53` (alle sechs in einem Befehl) nutzen dieselben Felder). `ES.SetMode` (Manual) schreibt `power`, `enable`, `week_set`, Start-/Endzeit in dieselben Slot-Arrays.

### 5.4 CT-Messwerte (Cmd 0x1A), 19 Byte

`BleResp_1A_CtReadings` @`0x08011684`: `u16 a_power (G_2000E860+0x2a), u16 b_power (+0x2c), u16 c_power (+0x2e), u16 total_power (+0x30), u16 cfgB+0x92, u8 G_20018EA8[0xb3], u8 Zählertyp G_20018EA8[0], u8 ct_state (cfgA+0x168), 6 Byte aus dem 12-Hex-Zeichen-CT-ID-String (G_2000E860+7)`. Dieselben vier Leistungswerte, die die Local API in `EM.GetStatus` meldet (`a_power … total_power`). Vorzeichen nicht geprüft (die Local API gibt sie als vorzeichenbehaftete 16-Bit-Werte aus).

### 5.5 Weitere Lese-Antworten

| Antwort | Layout | Status |
|---|---|---|
| `0x07` (`0x08012168`) | 16 × u32 = 64 Byte aus der Struktur bei `0x2000BD2C` (Offsets `+0x0c … +0x4c`, vier verschränkte Reihen zu je 4 Werten im Abstand `0x0c`) | confirmed Layout, Bedeutung unknown |
| `0x0B` (`0x08011a04`) | 9 × u32 (Format `%08x ×9`), siehe Tabelle in §3 | confirmed Layout, Bedeutung unknown |
| `0x53` (`0x08012d08`) | OTA-Familie: 3 × u16 LE Softwareversionen `G_2001470C+0x18` (Control, 0x135), `cfgB+0x20`, `G_2001B6A8+0x16c` — dasselbe Tripel wie RuntimeInfo-Felder 38–40 | confirmed Layout; Zuordnung der beiden anderen Versionen assumed |
| `0x29` (`0x08011d40`) | 45 × u16 = 90 Byte (Format `0x0803330c`, Quellen nicht aufgelöst) | confirmed Layout, Bedeutung unknown |

## 6. BLE-OTA (Existenz confirmed)

Frame-Familie (`BLE_Ota_Dispatch` @`0x080178e4`): `73 | LENhi | LENlo | CMD | 0x10 | … | XOR` (16-Bit-Big-Endian-Gesamtlänge in Byte 1–2, XOR über alle Bytes außer dem letzten). Zur Weiche aus §2: Ein normaler Frame mit `byte[3] >= 0x23` und `byte[4] == 0x10` landet hier.

| CMD | Anfrage | Aktion | Antwort | Status |
|---|---|---|---|---|
| 0x23 | `…10` | Probe | `73 00 08 23 00 01 AA F3` (fest) | confirmed |
| 0x3A | u16 LE `[5..6]`, u8 Typ `[7]` | Übertragungsparameter (`*0x20014920`) und Image-**Typ** setzen (0, 1, 2 gültig, `FUN_08020e44`) | `73 00 0C 3A 00 00 00 00 00 <ok> AA <chk>` | confirmed |
| 0x50 | u32 LE `[5..8]`, u32 LE `[9..12]` | Größe / Prüfwort speichern (`G_20018A80[2..3]`, `*0x20002C98`) | `73 00 0E 50 00 <8 Byte Echo> <chk>` | confirmed; Bedeutung der beiden Wörter assumed (Größe, CRC) |
| 0x51 | u32 LE `[5..8]` Chunk-Nummer, Daten ab `[9]` | `Ota_Write_Chunk` @`0x080208d4`: 0x100-Byte-Chunks in den externen Flash schreiben, zurücklesen, CRC16 prüfen | `73 00 0A 51 00 <u32 LE Chunk> <chk>` | confirmed |
| 0x52 | – | wenn das gespeicherte Prüfwort dem laufenden Wert entspricht: `Ota_Activate_By_Type` @`0x0802082c` | `73 00 07 52 00 <Ergebnis> <chk>` | confirmed |
| 0x53 | – | die drei Softwareversionen lesen (§5.5) | `73 00 0C 53 00 <3 × u16 LE> <chk>` | confirmed |
| 0x54 | – | den Fortschrittsblock je Typ zurücksetzen (`Ota_Progress_Reset` @`0x08020e7c`), dann melden | `73 00 12 54 00 <12 Byte> <chk>` | confirmed (Inhalt der 12 Byte: je Typ ein Statusbyte, ein zweites Byte und ein u16-Echo) |

Image-Typen: **0 = dieses Control-Image** — `Ota_Mark_Control_Update` @`0x0802a448` schreibt den Marker „Require to update firmware“ und die Größe in den externen Flash (`0x1C0000`, `0x150000`; Strings `Firmware size:`, `Update firmware OK`); Staging-Bereich `0x150000`. Typ 1 und 2 legen bei `0x1D0000` / `0x250000` ab und übergeben das Image über `Ota_Start_Type1/2` (`0x08026e88`, `0x08022f8c`) an andere Controller. Welche (assumed: Wechselrichter / BMS), wurde nicht ermittelt. Ob der Bootloader eine Signatur prüft, ist **unknown** (der Bootloader ist nicht Teil dieses Images).

## 7. Local-API-Schalter über BLE

Cmd `0x2D` (§3) aktiviert den UDP-JSON-RPC-Dienst und setzt seine Ports (Default 30000). Die Methoden stehen in der Vollanalyse.

## 8. Vergleich mit den Maps D / E3 / HMG-50

| Thema | Venus D v150 | HMG-50 v158 | VNSEMINI v309 |
|---|---|---|---|
| GATT / Frame / XOR | `FF00/FF01/FF02`, `73 LEN 23 CMD … XOR` | gleich | **gleich** |
| BLE-Name | `MST_VNSD_xxxx` | `MST_ACCP_xxxx` | **`MARS_VNSEM_xxxx`** |
| `0x02` | Servertyp | Servertyp | **Betriebsmodus** |
| `0x03` | RuntimeInfo (≈ 110 B) | 111 B | **120 B, anderes Layout** |
| `0x04` | Geräteinfo inkl. Versionen | ohne inv / mppt | **nur `type,id,mac`** |
| `0x05` | Info-Block | Info-Block | **WLAN-Zugangsdaten setzen** |
| `0x09` | Modus / Slots setzen | Modus / Slots | **Parametersatz lesen** (Modus ist `0x02`; Slots sind `0xA0…0xA5`) |
| `0x0A` | Set-Info lesen | Zeitplan 10 × 8 B | **Zeitplan, 6 Slots × 9 B + Modus** |
| `0x0B` | Zeit setzen | Zeit setzen | **Zähler lesen** (Zeit ist `0x46`) |
| `0x14` | BMS-Daten | BMS-Daten | **44-Byte-Batterieinfo** |
| `0x15 / 0x16 / 0x17` | Leistungsklasse / max. Laden / max. Entladen | vorhanden | **fehlen** (`0x17` = FC41D-OTA) |
| `0x18` | CT-Typ | CT-Typ | **CT-Typ + MAC** |
| `0x19` | CT-Modus | CT-Modus | **Byte `[0x3d]` (assumed Phase)** |
| `0x1A` | CT-Messwerte (18 B) | 18 B | **19 B** |
| `0x21` | Zähler-IP (`0x0A` setzen, `0x0B` lesen) | vorhanden | **`0x0A` setzen** |
| `0x28` | Local API Enable + Port | gleich | **Netzlade-Klasse 800 / 1500 W** (Local API = `0x2D`) |
| `0x29` | Peak Shaving | fehlt | **Statusblock (lesen)** |
| `0x53 / 0x54 / 0x59` | BLE-Adv / DoD / LED | ab v156 / v158 | **`0x26 / 0x44 / 0x27`** |
| `0x55` Self-Control-Offset | vorhanden | fehlt | **fehlt** |
| OTA | `73 LEN 23 52 …` | nur Modul-OTA | **eigene Frames mit 16-Bit-Länge `73 00 LL CMD 10 …`**, echte Control-OTA |
| Modbus | Registerkarte über RS-485 | nur Strings | **RTU-Slave am externen RS-485-Port** (Vollanalyse) |

## 9. Urteil für `marstek-ble-control` / `marstek-ble-bridge`

**Nicht unverändert nutzbar.** Nötige Änderungen (unter der Annahme, dass die Implementierung am D-Layout hängt):

1. Geräteerkennung: Namenspräfix `MARS_VNSEM_` und neuer Modelleintrag `VNSEMINI-0` ergänzen.
2. Beibehalten: GATT-UUIDs, Frame-Bau, XOR, Zusammensetzen der Notifications (Antworten sind Einzelframes mit ≤ 125 Byte; MTU-Aushandlung prüfen — `+QBLEMTU` ist eine URC, die die Firmware nicht behandelt).
3. Neues Profil: Opcodes `0x02` (Modus), `0x03` (120-Byte-Layout, §5.1), `0x04` (nur `type,id,mac` parsen), `0x0A` / `0xA0…0xA5` (Zeitplan), `0x14`, `0x1A`, `0x26 / 0x27 / 0x28 / 0x2D / 0x44 / 0x46`, `0x18` / `0x21` / `0x25` (Zähler).
4. Keine D-Opcodes blind senden: `0x05`, `0x06`, `0x17`, `0x2D` und die OTA-Familie ändern Einstellungen oder flashen ein Modul / die Firmware.
5. Telemetriefelder mit heute gesicherter Bedeutung: Betriebsmodus, SoC, Batteriekapazität, Batterietemperatur (Einheit assumed), Netz-/Off-Grid-Leistung, CT-Typ / -Status, DoD, BLE-Advertising-Status, Netzlade-Klasse, Local-API-Status / -Port, Firmware-Version, WLAN-RSSI. Alles andere braucht einen Live-Mitschnitt.

## 10. Offene Punkte

- Bedeutung der meisten „setzen und zurückmelden“-Bytes (`0x0E`, `0x19`, `0x1B`, `0x20`, `0x2A`, `0x2B`, `0x2C`, `0x35`, `0x38`, `0x45`, `0xAF`) — Verbraucher nicht verfolgt.
- Quellen der 45 Wörter in Antwort `0x29`, der 16 Wörter in `0x07` und der Zähler in `0x0B`.
- Vorzeichen / Einheit der Leistungsfelder; Polarität des LED-Werts; Feldreihenfolge von `0x46` (assumed Standard).
- Welche Controller die OTA-Typen 1 und 2 ansprechen; Signaturprüfung im Bootloader.
- MTU: Der 125-Byte-RuntimeInfo-Frame braucht eine ausgehandelte MTU von ≥ 128, sonst kürzt das Modul die Notification (unknown).
