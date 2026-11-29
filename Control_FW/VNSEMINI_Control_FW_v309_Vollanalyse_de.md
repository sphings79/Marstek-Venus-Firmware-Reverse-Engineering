# Control FW v309 (Venus E Mini, VNSEMINI-0) — Vollanalyse

> 🇬🇧 English version: [VNSEMINI_Control_FW_v309_Full_Analysis.md](VNSEMINI_Control_FW_v309_Full_Analysis.md)

**Stand:** 2026-11-24. Nur statische Analyse — **kein Live-Mitschnitt, kein Hardwaretest.** Schwerpunkt: BLE-Protokoll, Modbus, Local API, Cloud, Update-Pfade. Keine vollständige Funktion-für-Funktion-Analyse (949 Funktionen, 186 benannt). Statusbegriffe: **confirmed** = direkt im Code gezeigt (Adresse angegeben) · **assumed** = plausibel, nicht bewiesen · **unknown** = nicht ermittelt.
**Binary:** `VNSEMINI-0_PMU_V135_186556_42_FF_152925.bin` (186.588 Byte im Archiv = 32-Byte-ASCII-Namenskopf + 186.556 Byte Image), Softwareversion 309 (`0x135`), Build-String „Nov  2 2026 18:13:13“, Gerätetyp-String `VNSEMINI-0`, BLE-Namenspräfix `MARS_VNSEM`. Archiv: `Marstek FW Archiv/firmwares/VNSEMINI-0/Control/309/`.
**Ghidra:** headless Scratch-Projekt `MINI_309` (nicht das gemeinsame Projekt), Raw-Binary, `ARM:LE:32:Cortex`, Basis `0x08008000`. Dekompilat: `Dekompilate/VNSEMINI_Control_309/` (nur lokal / privates Repo).
**BLE-Details:** [VNSEMINI_BLE_Command_Map_v309_de.md](../BLE/VNSEMINI_BLE_Command_Map_v309_de.md).

---

## 1. Urteile

| Frage | Antwort |
|---|---|
| Modbus-Implementierung vorhanden? | **Ja — ein Modbus-RTU-Slave am externen RS-485-Port** (Task `ext rs485`, UART7 `0x40015400`, 115.200 Baud; Framing 8N1 assumed). Funktionscodes `0x03` (Lesen) und `0x10` (Mehrfach-Schreiben) plus Herstellercodes `0x46` / `0x47` (zweite Registertabelle). Standard-Slave-Adresse 1. confirmed (§3) |
| Modbus TCP? Modbus über BLE? | **Nein / nicht gefunden.** Es gibt keinen lauschenden TCP-Socket (nur UDP-Dienste über `AT+QIOPEN … "UDP SERVICE"`), und der BLE-Dispatcher hat keinen Modbus-Pfad. Der String „modbus“ kommt nicht vor. confirmed (Fehlen per Suche) |
| Modbus-Master für einen Zähler? | **Kein Modbus-Master gefunden.** Zähler werden über WLAN gelesen (UDP / HTTP, §4.4). Die Tick-Funktion von `ext rs485` hat zwei Modi (`0x08029fbc`, `0x0802044c`), die nicht weiter analysiert wurden. |
| Registertabelle vorhanden? Gleich wie D/E3? | **Ja, 1.331 Einträge in 16 Adressfenstern** (plus eine zweite Tabelle mit 29 Einträgen für `0x46/0x47`). **Nicht gleich wie D/E3: nur teilweise Verwandtschaft.** Gleiches Implementierungsmuster (Deskriptortabelle, Big-Endian-Register, Fenster `30000…`, `42000…`, `43000…`, `44000…`, `50000…`), aber nur **51 von 1.331** Adressen stimmen mit der D-Map (584 Adressen) überein, die Typkodierung unterscheidet sich (hier Bytegrößen, in D Codes `0x01/0x02/0x12`), und die Inhalte weichen ab. Eine direkte Wiederverwendung der D/E3-Registerkarte ist **nicht** möglich. |
| BLE | Gleiche GATT- / Framing-Familie, **anderer Befehlssatz und Namenspräfix `MARS_VNSEM_`**. `marstek-ble-control` / `marstek-ble-bridge` brauchen ein neues Profil. Siehe BLE-Map. |
| Local API | UDP-JSON-RPC, **Standardport 30000**, 12 Methoden (§4.1). Gleiche Methodennamen wie die öffentliche Marstek Open API. |
| Update-Pfade | **BLE-OTA der Control-Firmware: ja. Modbus-(RS-485-)OTA: ja (`0x47`, 1-KiB-Chunks). FC41D-Modul-OTA: ja (BLE `0x17`, HTTP).** Signaturprüfung: unknown (Bootloader nicht im Image). |

## 2. Plattform, Speicherkarte, Tasks

| Punkt | Befund | Status |
|---|---|---|
| Kern / OS | Cortex-M (Thumb-2), **uC/OS-III** (Task-Namen `uC/OS-III Idle/Tick/Timer/Stat/ISR Queue Task`, `OS Tmr Mutex`) | confirmed |
| MCU-Familie | Peripherie-Karte (UARTs bei `0x40004400/4C00/5000/15400`, 96-Bit-UID bei `0x1FFFF7F0`, Ersatz `0x1FFFF270`) passt zur N32G45x-Familie der übrigen Marstek-Control-Images | assumed |
| Flash | Image `0x08008000 … 0x080358BC` (186.556 Byte); Vektortabelle bei `0x08008000` (Start-SP `0x20020660`, Reset `0x080081AC`); die Anwendung beginnt bei `0x08008000`, darunter liegt also ein Bootloader | confirmed (Vektoren); Bootloader-Inhalt unknown |
| RAM-Init | das Image der initialisierten Daten ist **Keil-armlink-RLE-komprimiert**: Scatter-Eintrag `{src 0x08033AAC, dst 0x20000000, len 0x2F78, fn 0x080093F6}`; `0x080093F6` ist der Dekompressor. Registertabellen, Defaultwerte und Strings im RAM lassen sich erst nach dem Entpacken lesen (`Scripts/VNSEMINI/ramimg.py`) | confirmed |
| Externer Flash | OTA-Staging bei `0x150000` (Control), `0x1D0000`, `0x250000`; Marker bei `0x1C0000` | confirmed |
| Code-Layout | Ghidra übersieht Code hinter Inline-Literal-Pools: 20 BLE-Case-Rümpfe, 50 Handler der Nachrichtentabelle, die 12 Local-API-Methoden und mehrere Task-Einstiege wurden von Hand angelegt | confirmed |

**Tasks** (Aufrufe von `FUN_0800c924`; Priorität = uC/OS-III-Priorität): `App Task Start` 3, `task bms` 4, `task key thread` 5, `task pv uart` rx 6 / main 7, `task inv uart` rx 8 / main 9, `task debug uart` rx 10 / main 11, `task wifi uart` rx 12 / main 13, `task ext rs485` rx 14 / main 15, `task led thread` 16. confirmed.

**UARTs** (initialisiert von `FUN_08020d2c`): `0x40004400` 115.200 Baud = FC41D-WLAN/BLE-Modul (String `wifi_data_init` neben seiner Init `0x0802f17c`); `0x40015400` 115.200 = externes RS-485 (seine Sendehilfe `FUN_08023a48` wird vom Task `ext rs485` aufgerufen und steuert GPIO `0x40010C00`); `0x40005000` 115.200 und `0x40004C00` **19.200** Baud für die PV-, Wechselrichter-, BMS- / Debug-Strecken — die Zuordnung dieser beiden zu Tasks wurde **nicht** aufgelöst. confirmed (Baudkonstanten), Zuordnung unknown.

**Kurznotizen zu Protokollen:** Die Wechselrichter-UART nutzt Frames `AA 81 80 <len u16> <type> <payload> <CRC16>` (`FUN_080265b4`, Handlertabelle mit 23 Einträgen bei `0x0802F840`; ein ASCII-`ENDOK` quittiert eine Firmwareübertragung an den Wechselrichter) — confirmed; die Protokolle von BMS- und PV-Task wurden nicht dekodiert; die Debug-UART hat nur ein `rx`/`main`-Paar.

## 3. Modbus-RTU-Slave am externen RS-485-Port

| Befund | Wo | Status |
|---|---|---|
| Task `ext rs485` angelegt von `ExtRs485_Task_Create` `0x0802d9e4`; Haupttask `Task_ExtRs485` `0x0802d958`: Nachricht 1 = Tick (`FUN_08023894`), 2 = empfangene Daten (`FUN_08023884` → `Modbus_Rtu_Slave_Rx`), 3 = Senden (`FUN_08023a48`, DMA) | `0x0802d958` | confirmed |
| `Modbus_Rtu_Slave_Rx` `0x08028160`: Byte 0 muss der Slave-Adresse `*0x2000000C` entsprechen (Standard **1**, persistent, änderbar durch Schreiben von Register 7209); keine Broadcast-Behandlung; Funktionscode in Byte 1; CRC16 über alles außer den letzten zwei Bytes muss `byte[n-2] + 256*byte[n-1]` entsprechen | `0x08028160` | confirmed |
| CRC: **tabellengetriebene Modbus-CRC16** (Startwert `0xFFFF`, zwei 256-Byte-Tabellen bei `0x0802F598` / `0x0802F698`); eine Konstante `0xA001` gibt es im Image nicht | `Modbus_Crc16` `0x08021074` | confirmed |
| Funktion `0x03` Holding-Register lesen; die Startadresse muss in einem der 16 Fenster liegen und zu einem Eintrag passen, sonst Exception 2; nicht abgebildete Register innerhalb einer Anfrage lesen sich als `FFFF` | `Modbus_FC03_ReadHolding` `0x080284b8` | confirmed |
| Funktion `0x10` mehrere Register schreiben: Bytezahl muss 2 × Anzahl entsprechen; Einträge mit Zugriffsbyte 0 verweigern das Schreiben; **Nebenwirkungen je Registeradresse** (unten) | `Modbus_FC10_WriteMultiple` `0x080289ac` | confirmed |
| Funktionen `0x46` (Lesen) und `0x47` (Mehrfach-Schreiben) nutzen eine **zweite Tabelle** (`0x20002C58`, Fenster 40000…41999, 29 Einträge, 12-Byte-Einträge) | `0x08028748`, `0x08028ec0` | confirmed |
| Exception-Antwort `Adresse, Funktion|0x80, Code`, Codes 1 (ungültige Funktion), 2 (ungültige Adresse), 3 (CRC- / Datenfehler) | `Modbus_Exception_Reply` `0x08028490` | confirmed |
| Funktion `0x06` / `0x04` / `0x05`: nicht implementiert (Exception 1) | `0x08028160` | confirmed |
| Ein Frame `01 02 03` setzt die Slave-Adresse auf 1 zurück und antwortet `ok` | `0x08028160` | confirmed |
| Derselbe RS-485-Port versteht zwei weitere Framings, eingeleitet durch die Strings `MSTTPMIAP` / `MSTTPSIAP` (Handler `FUN_0802de5c`, `FUN_0802d6d8`; „TP“ Master / Slave); nicht analysiert | `0x08028160` | confirmed (existiert) / unknown (Inhalt) |

**Registerfenster** (Tabelle `0x20002B98`, 12-Byte-Deskriptoren `{Start u16, Ende u16, Eintragszeiger, Anzahl}`; Eintrag `{Adresse u16, Zugriff u8, Größe u8, RAM-Zeiger}`; Größen 2 = u16, 4 = u32, 6/10/12/14/16/20/24/130/200 = Rohkopien). Werte gehen Big-Endian über die Leitung. Vollständiger Dump: `Rohdaten/VNSEMINI/modbus_table.txt` (privat).

| Fenster | Adressen | Einträge | Inhalt (aus dem Layout; Einzelregister wurden nicht aufgelöst) |
|---|---|---|---|
| 0 | 0 – 999 | 22 | u16-Werte und Rohblöcke zu 20 / 10 / 24 Byte (assumed Kennungs-Strings) |
| 1 | 1000 – 2999 | 200 | u16-Einstellungen / Messwertspiegel (`cfgB`) |
| 2 | 3000 – 3499 | 17 | – |
| 3 | 4000 – 4499 | 31 | – |
| 4 | 5000 – 7399 | 109 | Einstellungen; Register mit Nebenwirkung ab 5000 siehe unten |
| 5 – 9 | 7400 – 15000 | 52 / 15 / 180 / 13 / 104 | Zeitplan-Slots, Einstellungen |
| 10 | 20000 – 29999 | 34 | 6- und 20-Byte-Blöcke |
| 11 | **30000 – 31599** | 154 | **u16-/u32-Paare** (`30000` u16, `30001` u32, `30003` u16, …) — Telemetrie; Layout weicht von der D-Map ab |
| 12 | **42000 – 45499** | 117 | **Steuerblock** (`42000 … 42021`, `42200`, `42400`, `42600`, `42800`, `43000`, `43200`, `43500`, `44000 …`) |
| 13 | 45500 – 49999 | 55 | Einträge mit **RAM-Zeiger 0** (Platzhalter; `45000 …` und `45200 …`) |
| 14 | 50000 – 50999 | 199 | u32-Tabelle (`50000 + 2k`), nicht aufgelöst |
| 15 | 51000 – 51999 | 29 | – |

**Register mit Nebenwirkung** (ein mit Funktion `0x10` geschriebenes u16 / u32 löst eine Aktion aus, Adressvergleiche in `0x080289ac`): 7005 = RTC aus der Struktur bei `G_20014670` setzen; 7209 = Slave-Adresse speichern; 7610 / 7611 / 7701 / 7702 = Zähler- / LED- / Einstellungsbytes persistieren; 14041 = Zeitplan speichern; **51105 = `Settings_Reset_To_Default`**; 6622, 8600, 30412, 30820, 50400, 51100, 51301 = weitere Speicher-/Übernahme-Hooks. In Tabelle 2 (Funktion `0x47`): **40003 = OTA-Sitzung zurücksetzen**, **41038 = OTA-Aktivierung starten**. Jedes Schreiben in die Fenster ab 5000 ist als gefährlich zu behandeln, bis die einzelnen Register aufgelöst sind. confirmed (Adressen), Wirkungen teilweise unknown.

**Modbus-OTA** (Funktionen `0x46/0x47`, Tabelle 2): Die Register `40000 … 41999` stellen den OTA-Statusblock und einen **1.026-Byte-Puffer bei 40010** bereit (2 Byte Chunk-Index + 1.024 Datenbytes; Handler `FUN_0802e960`, 0x400-Byte-Chunks mit CRC16-Prüfung in den externen Flash) sowie das Aktivierungsregister 41038 (`FUN_0802e88c` → `Ota_Mark_Control_Update` für Image-Typ 0). Es wird derselbe gemeinsame OTA-Zustand (`0x20014920`) wie bei der BLE-OTA genutzt. confirmed.

**Vergleich mit D/E3** (`VNSD_Register_Map_Final_generated.csv`): 51 gemeinsame Adressen (30000, 30001, 30003, 30004, …, 42000, 42010, 42011, 42020, 42021, 43000, 44003, 45000), nur 10 mit gleichem Größencode; D hat 533 Adressen, die hier nicht existieren (zum Beispiel den Block `30300…30403` für WLAN / BLE / LAN und die Batterieregister ab `32100`). Urteil: **teilweise Verwandtschaft, nicht dieselbe Karte.** Für die Modbus-Suite braucht `VNSEMINI` eine eigene Registerdatei.

## 4. Local API, Zähler, Cloud

### 4.1 Local API (UDP-JSON-RPC)

- Transport: FC41D `AT+QIOPEN=3,"UDP SERVICE","<ip>",<port2>,<port1>,1` (`Msg_80_LocalApi_UdpOpen` `0x08015ee4`); Ports aus `G_200115E4+2` / `+4`, **Standard 30000** (`Settings_Load_From_Eeprom` `0x0802ed48`), aktiviert durch BLE `0x2D` / Cloud `cd=65`. Das Enable-Byte ist `G_200115E4[0]`. confirmed.
- Ein zweiter UDP-Dienst auf **Port 60606** (Socket 2, `Msg_7A_PeerUdp_Open` `0x08015bd8`) tauscht `VE_MINI|<id>|…`-Textframes mit Prüfsumme aus (`Msg_7B_PeerUdp_SendAnnounce` `0x08015c50`, Parser `FUN_0801e518`) — Peer-Ankündigung / Mehrgeräte-Abstimmung; nicht analysiert. confirmed (existiert), unknown (Inhalt).
- Anfrage: `{"id":N,"method":"…","params":{…}}`; der Dispatcher `LocalApi_Dispatch` `0x0801b3e8` sucht die Methode in einer Tabelle mit 12 Einträgen bei `0x08030224`. Parameterschlüssel, die der Parser erkennt (`0x08029824`): `power, time_num, start_time, end_time, week_set, enable, manual_set, cd_time, state, value, ble_mac, version`. Fehler: JSON-RPC-artig, Texte `Parse error`, `Invalid Request`, `Method not found`, `Invalid params`, `Internal error`. confirmed.
- Antwort-Hülle: `{"id":N,"src":"VNSEM-0-<Geräte-ID>","result":{…}}` (`src` = `"%s-%s"`).

| Methode | Parameter | Ergebnisfelder | Status |
|---|---|---|---|
| `Marstek.GetDevice` | – (`ble_mac`) | `device`, `ver` (309), `ble_mac`, `wifi_mac`, `wifi_name`, `ip` | confirmed |
| `Wifi.GetStatus` | – | `wifi_mac`, `ssid`, `rssi`, `sta_ip`, `sta_gate`, `sta_mask`, `sta_dns` | confirmed |
| `BLE.GetStatus` | – | `state` (`connect`/`disconnect`), `ble_mac` | confirmed |
| `Bat.GetStatus` | – | `soc`, `charg_flag`, `dischrg_flag`, `bat_temp`, `bat_capacity`, `rated_capacity` | confirmed |
| `ES.GetStatus` | – | `bat_soc`, `bat_cap`, `pv_power`, `ongrid_power`, `offgrid_power`, `total_pv_energy`, `total_grid_output_energy`, `total_grid_input_energy`, `total_load_energy` | confirmed (`pv_power` und `total_pv_energy` sind konstant 0: bei diesem Modell kein PV-Eingang, assumed) |
| `ES.GetMode` | – | `mode`, `ongrid_power`, `offgrid_power`, `bat_soc`, `ct_state`, `a_power`, `b_power`, `c_power`, `total_power`, `input_energy`, `output_energy` | confirmed |
| `ES.SetMode` | `config.mode` = `Auto` / `AI` / `Manual` / `UPS`; Manual nimmt `time_num`, `start_time` (`HH:MM`), `end_time`, `week_set`, `power`, `enable`; `enable` 1 wählt den Modus, andere Werte fallen auf Manual mit gelöschtem Slot 0 zurück | `set_result` (true / false) | confirmed |
| `EM.GetStatus` | – | `ct_state`, `a_power`, `b_power`, `c_power`, `total_power`, `input_energy`, `output_energy` | confirmed |
| `DOD.SET` | `value` 30 … 90 | `set_result` | confirmed |
| `Ble.Adv` | `enable` 0 / 1 | `set_result` (speichert 2 / 1 in `cfgA+0x19e`) | confirmed |
| `Led.Ctrl` | `state` 0 / 1 | `set_result` (speichert 1 / 0 im LED-Byte) | confirmed; Polarität assumed |
| `Set.Ver` | `value` 800 oder 1500 | `set_result` | confirmed (Netzlade-Leistungsklasse) |

Es gibt **keinen** Aufruf für Lade-/Entlade-Leistungs-Sollwerte, den Modus „Passive“ oder ein Zwangsladen: Die einzigen schreibbaren Leistungswerte sind die Manual-Slots (`power`) und die 800- / 1500-W-Klasse.

### 4.2 WLAN-/BLE-Modul

FC41D-`AT+Q…`-Befehlssatz; Startstrings `AT+QBLEINIT=2`, `AT+QBLEGATTSSRV=FF00`, `AT+QBLEADVPARAM=150,150`, `AT+QICFG="udp/broadcast",1`, `AT+QSTAAPINFODEF=hellow,12345678` (Hersteller-Default-Hotspot), Standard-Stationszugang `SM471` / `Hame147258` in `FUN_08016524`. URC-Tabelle mit 27 Einträgen bei `0x0802FE74` (z. B. `+QVERSION:`, `+QBLEADDR:`, `+QBLESTAT:`, `+QSTASTAT:`, `+QIRD:`, `+QMTRECV:`, `+QHTTPURC:`). Es gibt **keine URC für empfangene BLE-Daten**: Die angepasste Firmware des Moduls reicht BLE-Schreibzugriffe als Rohbytes weiter, die mit `0x73` beginnen. confirmed.

### 4.3 Cloud

- **MQTT** über den `AT+QMT…`-Stack des Moduls (`AT+QMTCFG="version",0,3`, TLS mit `AT+QSSLCERT` CA / User-Cert / User-Key; die fünf Zertifikats-/Schlüsselblöcke liegen als Base64-Strings im Flash und wurden hier **nicht** dekodiert oder wiedergegeben). Client-ID `mst_<Geräte-ID>`. Topics: `marstek_energy/VNSEMINI-0/App/<Geräte-ID>/ctrl` (Subscribe sowie retained-Publish von Berichten) und `marstek_energy/VNSEMINI-0/device/<Geräte-ID>/ctrl` (Befehlsquittungen). Broker-Host / -Port stammen aus einer Laufzeitstruktur (`G_2001055C+0xc` / `+0x16`); der Standardwert wurde nicht aufgelöst (unknown). confirmed (Topics), unknown (Broker).
- **HTTPS** (`AT+QHTTP…`): `POST https://api-<Region>.marstekcloud.com/data-upload/v1/venus-e-mini/<Geräte-ID>` (JSON, `Content-Type: application/json`); `GET https://api-<Region>.marstekcloud.com/external-services/api/v1/schedulings/policies?devid=<Geräte-ID>` (Zeitplan-Vorgaben); `http://us.hamedata.com/ems/api/v2/getSubOta?uuid=1&m=13&type=HMC-1&length=512&offset=%d` (Modul- / Teil-Image-Download mit `Range`-Header; `type=HMC-1` ist ein Vorlagenwert). confirmed.
- **Berichts-String** (`0x08032BC8`): `gp, lp, ls, eg, ig, gs, cv, cm, ct, m1…m6 (mpN, msN, stN, etN, reN je Slot), soc, be, dpt, do, gn, ar, aw, apt, e1…e7, dgb, dgs, dgp, dbc, dbd, tgb, tgs, tgp, tbc, tbd, pmu, inv, dcdc, wif_s, mq_s, wifi_a, ct_type, dev_sta, bbs, leds, gps, inv_p, ct_ph, ser, rechg_type, time, ups_p, lapi_en, self_port, rem_port, pv_eg, ogpc, bat_s, cell1_t, cell2_t`; Zählerteil `power_a, power_b, power_c, power_s, d_p, ct_ph, ct_type, ct_st, ct_mac`; Flottenteil `gn_pwr1…15, gf_pwr1…15, bat_pwr1…15, bat_soc1…15, dev_sta1…15`. Die Schlüssel `lapi_en`, `self_port`, `rem_port` entsprechen BLE `0x2D`. confirmed (Schlüsselnamen); Werte nicht zugeordnet.

**Cloud-Befehlstabelle `cd=NN`** (per MQTT empfangen; `Mqtt_Qmtrecv_Handler` `0x08015478`, allgemeiner Handler `Cloud_Cd_Command_Handler` `0x08021ee4`; Werte sind komma- / doppelpunktgetrennte Zahlen; die Antwort ist `cdNN=ok` oder `cd=NN,ret=…` im `device/…/ctrl`-Topic). Befehle werden ignoriert, solange das Statusbyte `0x2000E8D8+4` 3 oder 4 ist (assumed: Update läuft).

| cd | Bedeutung | BLE-Entsprechung |
|---|---|---|
| 01, 03, 19, 59 | von trivialen Quittierern bearbeitet (`Cloud_Cd_Ack` 0 / 2 / 5 / 0x18) — vermutlich Berichts-Auslöser | – |
| 02 | Betriebsmodus (0 Auto, 1 UPS, 2 Manual, 3 AI) | `0x02` |
| 05 | Einstellungen zurücksetzen (`Settings_Reset_To_Default`) | `0x06` |
| 18 | CT-Typ + CT-MAC (`ct_t=%d,mac=%12s`) | `0x18` |
| 32, 35 | Ablage in `G_2001A100+0x1a` / `+0x1c` | – (Bedeutung unknown) |
| 33 | Zeit setzen (7 Werte) | `0x46` |
| 38 | `G_2001A100+0x1e` | `0x38` |
| 44 | Entladetiefe | `0x44` |
| 45 | `G_20014670+0x5c` = Wert × 10 | – (Bedeutung unknown) |
| 47 … 52 | Zeitplan-Slot 1 … 6 | `0xA0 … 0xA5` |
| 53 | alle sechs Zeitplan-Slots in einem Befehl (49 Werte) | – |
| 54 | drei Werte `cfgB+0x10a / 0x10c / 0x10e` | `0x35` |
| 55 | BLE-Advertising | `0x26` |
| 56 | LED | `0x27` |
| 57 | Netzlade-Klasse 800 / 1500 W | `0x28` |
| 58 | `G_20018EA8[0x3e]` | `0x20` |
| 60 / 61 | `cfgA+0x1a2` / `+0x1a3` | `0x2A` / `0x2B` |
| 62 | UDP-Port-Override des Zählers | `0x25` |
| 63 | `G_20018EA8[0x3d]` | `0x19` |
| 64 | `cfgA+0x1ac` | `0x2C` |
| 65 | Local API Enable + Ports | `0x2D` |
| 66 | Zähler-IP (`cd=66,meter_ip=…`) | `0x21` |
| A0 / A1 / A2 / A3 | Steuerung des Zeitplan-Vorgaben-Downloads (`cnt=`, `num=` + `type1`-Datensätze zu 0x120 Byte, Commit-Flag) | – |

### 4.4 Unterstützte Zähler (CT)

Der CT-Typ ist das erste Byte von `G_20018EA8` (gesetzt durch BLE `0x18` / Cloud `cd=18`) und wählt sowohl den Anfrage-Builder (`Meter_Build_Request` `0x08015064`) als auch den Parser (`Meter_Qird_Dispatch` `0x08014e3c`). confirmed (Struktur); die Markenzuordnung stammt aus den Endpunkt- / Feldstrings und der Release Note („Add EcoTracker P1 and HomeWizard P1 electricity meters“) → **assumed**.

| Typ | Transport / Endpunkt | Geparste Felder | Wahrscheinlicher Zähler |
|---|---|---|---|
| 1 | UDP-Port 1010, `{"id":0,"method":"EM.GetStatus","params":{"id":0}}` | `a_act_power`, `b_act_power`, `c_act_power`, `total_act_power` | Shelly (dreiphasiges „EM“-RPC) |
| 2 | HTTP `http://<ip>/api/v1/data` | `active_power_w`, `active_power_l1_w … l3_w` | HomeWizard P1 |
| 3, 4, 8, 9, 10, 11 | UDP-Port 12345 Anfrage / Antwort (Frame `01 02 …`, `\|`-getrennte Felder, Prüfsumme), Namen `HME-4`(3), `HME-3`(4), `SMR-0`(8), `SMR-1`(9), `SMR-2`(10), `TPM2-0`(11); Cloud-Teilprotokoll-String `VNSEM-0\|…` | Leistung je Phase, Energie, CT-MAC | Marstek-eigene CTs (assumed) |
| 5, 6 | UDP-Port 2222 / 2223 (`0x8AE` / `0x8AF`), `{"id":0,"method":"EM1.GetStatus",…}` | einphasige Leistung | Shelly-einphasiges „EM1“-RPC (assumed) |
| 7 | HTTP `http://<ip>/v1/json` | `power`, `powerPhase1 … 3` | EcoTracker |

Die Zähler-IP wird über BLE `0x21` / Cloud `cd=66` gesetzt; der UDP-Port lässt sich mit BLE `0x25` überschreiben (Markerbyte `0xAA`).

## 5. Update-Pfade

| Pfad | Mechanismus | Status |
|---|---|---|
| BLE-OTA der Control-Firmware | Frames `73 00 LL CMD 10 …`, Opcodes `0x23 0x3A 0x50 0x51 0x52 0x53 0x54`; 0x100-Byte-Chunks in den externen Flash `0x150000`, CRC16 je Chunk; Image-Typen 0 (Control), 1, 2 (andere Controller) | confirmed |
| RS-485-OTA | Modbus-Funktion `0x47`, Register 40010 (1.024-Byte-Chunks), Aktivierung über Register 41038 | confirmed |
| FC41D-Modul-OTA | BLE `0x17` → `AT+QWLANOTA=<url>` (Default `http://192.168.137.1/FC41D_OTA.rbl`, das Hotspot-Gateway des Moduls) | confirmed |
| Cloud- / HTTP-Selbstupdate | nicht als eigene Funktion gefunden; die Release-Metadaten führen ein Control-Paket mit `is_http: Y`, was einen cloudgesteuerten Pfad über denselben OTA-Zustand nahelegt, **nicht verifiziert** | unknown |
| Signatur / Verschlüsselung des Images | nicht sichtbar (das Staging schreibt die empfangenen Bytes unverändert; Prüfung = CRC16 je Chunk und ein 32-Bit-Prüfwort) | assumed fehlend im Control; der Bootloader ist nicht im Image |

Sicherheitsrelevante Beobachtungen (aus dem Code, nicht getestet): Die Antwort auf BLE-Cmd `0x05` liefert das WLAN-Passwort im Klartext; die OTA-Frames und die Modbus-OTA-Register tragen keine im Control-Image erkennbare Authentifizierung; `0x05`, `0x06`, `0x17`, `0x2D` und die OTA-Familie brauchen im Dispatcher keinen Pairing-Schritt.

## 6. Unterschiede zu den anderen Control-Images

| Thema | D / E3 | HMG-50 | VNSEMINI v309 |
|---|---|---|---|
| RTOS / Modul | uC/OS-III, FC41D | gleich | gleich |
| BLE-Name | `MST_VNSD_` | `MST_ACCP_` | `MARS_VNSEM_` |
| Modbus | Registerkarte (siehe die D/E3-Modbus-Dokumente) | nur Strings | **RTU-Slave am RS-485, eigene Registerkarte** |
| Local-API-Port | Standard 30000, BLE-Schalter `0x28` | gleich | **Standard 30000, BLE-Schalter `0x2D`** |
| PV / MPPT | PV-Eingänge | keine | keine sichtbar (`pv_power` = 0) |
| Batterie | Mehr-Pack-BMS | ein Pack | ein BMS-Block (`0x14`); Pack-Anzahl unknown |
| BLE-OTA | `0x52` | keine | **eigene Frame-Familie** |

## 7. Release Notes (Archiv-Metadaten)

1. Zuverlässigkeit der Local API im LAN; 2. Nullpunkt-Stromkalibrierung (nutzbar mit DC- / Wechselrichter-Version V269 oder V513); 3. ergänzt die Zähler **EcoTracker P1** und **HomeWizard P1**; 4. ergänzt eine **Starklade-Regel** (Netz online und SoC unter 5 % → in jedem Modus bis 10 % laden); 5. Werksreset durch 10 Sekunden langes Drücken der Taste. Punkt 4 und 5 wurden in diesem Durchgang **nicht** gefunden (ein `task key thread` mit Priorität 5 existiert; die Regel läge in der Betriebsmodus-Logik) → unknown. Zugehöriges Wechselrichter-Image im Archiv: Version 270 (`VNSEMINI-0_INV_V10E…`).

## 8. Offene Punkte

- Starklade-Regel (< 5 % → 10 %) und 10-Sekunden-Tasten-Reset: nicht gefunden.
- Registerbedeutungen in den Modbus-Fenstern (1.331 Einträge); Semantik des Zugriffsbytes (0 / 1 / 2); die vollständige Nebenwirkungsliste von Funktion `0x10`.
- Broker-Default, Zertifikatsbehandlung, ob die Cloud eine Control-OTA auslösen kann.
- Welche UART BMS-, PV- und Wechselrichter-Strecke trägt; BMS- und PV-Protokolle.
- Quellen der in der BLE-Map als unknown markierten RuntimeInfo-Felder; die Strukturfelder von `cfgA/cfgB`.
- Der Bootloader (unterhalb `0x08008000`) liegt nicht vor: Image-Prüfung, Rollback und genaue Flag-Behandlung nach `Ota_Mark_Control_Update`.
- Verhalten auf der Leitung (MTU, Notification-Größe, Modbus-Timing) lässt sich nur mit Hardware bestätigen.

## 9. Standardprüfungen (neue Firmware)

| Prüfung | Ergebnis |
|---|---|
| Modbus-Register | vorhanden, eigene Karte (§3) |
| BLE | siehe BLE-Map |
| Einspeiselimit | kein Befehl für ein Einspeise-/Exportlimit gefunden; die einzige Leistungsklassen-Steuerung ist das 800- / 1500-W-Netzladen (`0x28`, `Set.Ver`) — das Einspeiselimit der D (2500 W) wurde hier **nicht** analysiert |
| Update-Pfad | §5 |
| Cloud-Endpunkte | §4.3 |
| Pack-Kapazität | keine Pack-Schleife im Control-Image; Batteriedaten kommen als ein Block (`0x14`); BMS-Image nicht analysiert |
| Erneute Prüfung nicht funktionaler Register | nicht anwendbar (für dieses Gerät noch keine klassifizierte Registerkarte) |
