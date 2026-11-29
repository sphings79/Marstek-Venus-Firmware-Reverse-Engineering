# Control FW v309 (Venus E Mini, VNSEMINI-0) — Full Analysis

> 🇩🇪 Deutsche Version: [VNSEMINI_Control_FW_v309_Vollanalyse_de.md](VNSEMINI_Control_FW_v309_Vollanalyse_de.md)

**Status:** 2026-11-24. Static analysis only — **no live capture, no hardware test.** Focus: BLE protocol, Modbus, Local API, cloud, update paths. Not a function-by-function analysis (949 functions, 186 named). Status terms: **confirmed** = shown directly in code (address given) · **assumed** = plausible, not proven · **unknown** = not determined.
**Binary:** `VNSEMINI-0_PMU_V135_186556_42_FF_152925.bin` (186,588 bytes in the archive = 32-byte ASCII name header + 186,556 bytes image), software version 309 (`0x135`), build string "Nov  2 2026 18:13:13", device type string `VNSEMINI-0`, BLE name prefix `MARS_VNSEM`. Archive: `Marstek FW Archiv/firmwares/VNSEMINI-0/Control/309/`.
**Ghidra:** headless scratch project `MINI_309` (not the shared project), raw binary, `ARM:LE:32:Cortex`, base `0x08008000`. Decompilation: `Dekompilate/VNSEMINI_Control_309/` (local / private repo only).
**BLE details:** [VNSEMINI_BLE_Command_Map_v309.md](../BLE/VNSEMINI_BLE_Command_Map_v309.md).

---

## 1. Verdicts

| Question | Answer |
|---|---|
| Modbus implementation present? | **Yes — a Modbus RTU slave on the external RS-485 port** (task `ext rs485`, UART7 `0x40015400`, 115,200 baud; framing 8N1 assumed). Function codes `0x03` (read) and `0x10` (write multiple) plus vendor codes `0x46` / `0x47` (second register table). Default slave address 1. confirmed (§3) |
| Modbus TCP? Modbus over BLE? | **No / not found.** There is no listening TCP socket (only UDP services through `AT+QIOPEN … "UDP SERVICE"`) and the BLE dispatcher has no Modbus path. The string "modbus" does not occur. confirmed (absence by search) |
| Modbus master for a meter? | **No Modbus master found.** Meters are read over Wi-Fi (UDP / HTTP, §4.4). The `ext rs485` tick function has two modes (`ExtRs485_Tick_Mode0` `0x08029fbc`, `ExtRs485_Tick_Mode123` `0x0802044c`, selected by `G_20014E3E[0]`) that were not analysed further. |
| Register table present? Same as D/E3? | **Yes, 1,331 entries in 16 address windows** (plus a second table with 29 entries for `0x46/0x47`). **Not the same as D/E3: partial lineage only.** Same implementation pattern (descriptor table, big-endian registers, windows `30000…`, `42000…`, `43000…`, `44000…`, `50000…`), but only **51 of 1,331** addresses coincide with the D map (584 addresses), type encoding differs (byte sizes here, `0x01/0x02/0x12` codes in D), and the contents differ. A direct reuse of the D/E3 register map is **not** possible. |
| BLE | Same GATT / framing family, **different command set and name prefix `MARS_VNSEM_`**. Existing `marstek-ble-control` / `marstek-ble-bridge` need a new profile. See the BLE map. |
| Local API | UDP JSON-RPC, **default port 30000**, 12 methods (§4.1). Same method names as the public Marstek Open API. |
| Update paths | **BLE OTA of the Control firmware: yes. Modbus (RS-485) OTA: yes (`0x47`, 1 KiB chunks). FC41D module OTA: yes (BLE `0x17`, HTTP).** Signature checking: unknown (bootloader not in the image). |

## 2. Platform, memory map, tasks

| Item | Finding | Status |
|---|---|---|
| Core / OS | Cortex-M (Thumb-2), **uC/OS-III** (task names `uC/OS-III Idle/Tick/Timer/Stat/ISR Queue Task`, `OS Tmr Mutex`) | confirmed |
| MCU family | peripheral map (UARTs at `0x40004400/4C00/5000/15400`, 96-bit UID at `0x1FFFF7F0`, fallback `0x1FFFF270`) matches the N32G45x family used by the other Marstek Control images | assumed |
| Flash | image `0x08008000 … 0x080358BC` (186,556 bytes); vector table at `0x08008000` (initial SP `0x20020660`, reset `0x080081AC`); the application starts at `0x08008000`, so a bootloader sits below it | confirmed (vectors); bootloader content unknown |
| RAM init | the initialised-data image is **Keil armlink RLE-compressed**: scatter entry `{src 0x08033AAC, dst 0x20000000, len 0x2F78, fn 0x080093F6}`; `0x080093F6` is the decompressor. Register tables, default values and strings in RAM can only be read after decompression (`Scripts/VNSEMINI/ramimg.py`) | confirmed |
| External flash | OTA staging at `0x150000` (Control), `0x1D0000`, `0x250000`; marker at `0x1C0000` | confirmed |
| Code layout | Ghidra misses code that sits behind inline literal pools: 20 BLE case bodies, 50 message-table handlers, the 12 Local-API methods and several task entries were created by hand | confirmed |

**Tasks** (`FUN_0800c924` calls; priority = uC/OS-III priority): `App Task Start` 3, `task bms` 4, `task key thread` 5, `task pv uart` rx 6 / main 7, `task inv uart` rx 8 / main 9, `task debug uart` rx 10 / main 11, `task wifi uart` rx 12 / main 13, `task ext rs485` rx 14 / main 15, `task led thread` 16. confirmed.

**UARTs** (initialised by `FUN_08020d2c`): `0x40004400` 115,200 baud = FC41D Wi-Fi/BLE module (string `wifi_data_init` next to its init `0x0802f17c`); `0x40015400` 115,200 = external RS-485 (its transmit helper `FUN_08023a48` is called from the `ext rs485` task and drives GPIO `0x40010C00`); `0x40005000` 115,200 and `0x40004C00` **19,200** baud for the PV, inverter, BMS / debug links — the assignment of these two to tasks was **not** resolved. confirmed (baud constants), assignment unknown.

**Brief protocol notes:** the inverter UART link uses frames `AA 81 80 <len u16> <type> <payload> <CRC16>` (`FUN_080265b4`, 23-entry handler table at `0x0802F840`; an ASCII `ENDOK` acknowledges a firmware transfer to the inverter) — confirmed; the BMS and PV task protocols were not decoded; the debug UART only has an `rx` / `main` pair.

## 3. Modbus RTU slave on the external RS-485 port

| Finding | Where | Status |
|---|---|---|
| Task `ext rs485` created by `ExtRs485_Task_Create` `0x0802d9e4`; main task `Task_ExtRs485` `0x0802d958`: message 1 = tick (`FUN_08023894`), 2 = received data (`FUN_08023884` → `Modbus_Rtu_Slave_Rx`), 3 = transmit (`FUN_08023a48`, DMA) | `0x0802d958` | confirmed |
| `Modbus_Rtu_Slave_Rx` `0x08028160`: byte 0 must equal the slave address `*0x2000000C` (default **1**, persisted, changed by writing register 7209); no broadcast handling; function code at byte 1; CRC16 over all but the last two bytes must equal `byte[n-2] + 256*byte[n-1]` | `0x08028160` | confirmed |
| CRC: **table-driven Modbus CRC16** (initial `0xFFFF`, two 256-byte tables at `0x0802F598` / `0x0802F698`); no `0xA001` constant exists in the image | `Modbus_Crc16` `0x08021074` | confirmed |
| Function `0x03` read holding registers; the starting address must lie in one of 16 windows and match an entry, otherwise exception 2; unmapped registers inside a request read as `FFFF` | `Modbus_FC03_ReadHolding` `0x080284b8` | confirmed |
| Function `0x10` write multiple registers: byte count must equal 2 × quantity; entries with access byte 0 refuse the write; **side effects by register address** (below) | `Modbus_FC10_WriteMultiple` `0x080289ac` | confirmed |
| Functions `0x46` (read) and `0x47` (write multiple) use a **second table** (`0x20002C58`, windows 40000…41999, 29 entries, 12-byte entries) | `0x08028748`, `0x08028ec0` | confirmed |
| Exception reply `address, function|0x80, code`, codes 1 (illegal function), 2 (illegal address), 3 (CRC / data error) | `Modbus_Exception_Reply` `0x08028490` | confirmed |
| Function `0x06` / `0x04` / `0x05`: not implemented (exception 1) | `0x08028160` | confirmed |
| A frame `01 02 03` resets the slave address to 1 and answers `ok` | `0x08028160` | confirmed |
| The same RS-485 port also understands two other framings introduced by the strings `MSTTPMIAP` / `MSTTPSIAP` (handlers `FUN_0802de5c`, `FUN_0802d6d8`; "TP" master / slave); not analysed | `0x08028160` | confirmed (exists) / unknown (content) |

**Register windows** (table `0x20002B98`, 12-byte descriptors `{start u16, end u16, entries ptr, count}`; entry `{address u16, access u8, size u8, RAM pointer}`; sizes 2 = u16, 4 = u32, 6/10/12/14/16/20/24/130/200 = raw copies). Values are transmitted big-endian. Full dump: `Rohdaten/VNSEMINI/modbus_table.txt` (private).

| Window | Addresses | Entries | Content (from the layout; meanings of single registers were not resolved) |
|---|---|---|---|
| 0 | 0 – 999 | 22 | u16 values and raw blocks of 20 / 10 / 24 bytes (assumed identification strings) |
| 1 | 1000 – 2999 | 200 | u16 settings / measurement mirror (`cfgB`) |
| 2 | 3000 – 3499 | 17 | – |
| 3 | 4000 – 4499 | 31 | – |
| 4 | 5000 – 7399 | 109 | settings; side-effect registers 5000+ below |
| 5 – 9 | 7400 – 15000 | 52 / 15 / 180 / 13 / 104 | schedule slots, settings |
| 10 | 20000 – 29999 | 34 | 6- and 20-byte blocks |
| 11 | **30000 – 31599** | 154 | **u16 / u32 pairs** (`30000` u16, `30001` u32, `30003` u16, …) — telemetry; layout differs from the D map |
| 12 | **42000 – 45499** | 117 | **control block** (`42000 … 42021`, `42200`, `42400`, `42600`, `42800`, `43000`, `43200`, `43500`, `44000 …`) |
| 13 | 45500 – 49999 | 55 | entries with **RAM pointer 0** (placeholders; `45000 …` and `45200 …`) |
| 14 | 50000 – 50999 | 199 | u32 table (`50000 + 2k`), unresolved |
| 15 | 51000 – 51999 | 29 | – |

**Registers with side effects** (a u16 / u32 written with function `0x10` triggers an action, address tests in `0x080289ac`): 7005 = set RTC from the struct at `G_20014670`; 7209 = save slave address; 7610 / 7611 / 7701 / 7702 = persist meter / LED / settings bytes; 14041 = save schedule; **51105 = `Settings_Reset_To_Default`**; 6622, 8600, 30412, 30820, 50400, 51100, 51301 = further save / apply hooks. In table 2 (function `0x47`): **40003 = reset OTA session**, **41038 = start OTA activation**. Treat every write to the 5000+ windows as dangerous until the individual registers are resolved. confirmed (addresses), effects partly unknown.

**Modbus OTA** (functions `0x46/0x47`, table 2): registers `40000 … 41999` expose the OTA state block and a **1,026-byte buffer at 40010** (2-byte chunk index + 1,024 data bytes; handler `FUN_0802e960`, 0x400-byte chunks written to the external flash with CRC16 check) and the activation register 41038 (`FUN_0802e88c` → `Ota_Mark_Control_Update` for image type 0). The same shared OTA state (`0x20014920`) as the BLE OTA is used. confirmed.

**Comparison with D/E3** (`VNSD_Register_Map_Final_generated.csv`): 51 addresses in common (30000, 30001, 30003, 30004, …, 42000, 42010, 42011, 42020, 42021, 43000, 44003, 45000), only 10 with the same size code; D has 533 addresses that do not exist here (for example the `30300…30403` block for Wi-Fi / BLE / LAN and `32100…` battery registers). Verdict: **partial lineage, not the same map.** A Modbus Suite integration needs its own register file for `VNSEMINI`.

## 4. Local API, meters, cloud

### 4.1 Local API (UDP JSON-RPC)

- Transport: FC41D `AT+QIOPEN=3,"UDP SERVICE","<ip>",<port2>,<port1>,1` (`Msg_80_LocalApi_UdpOpen` `0x08015ee4`); ports from `G_200115E4+2` / `+4`, **default 30000** (`Settings_Load_From_Eeprom` `0x0802ed48`), enabled by BLE `0x2D` / cloud `cd=65`. The enable byte is `G_200115E4[0]`. confirmed.
- A second UDP service on **port 60606** (socket 2, `Msg_7A_PeerUdp_Open` `0x08015bd8`) exchanges `VE_MINI|<id>|…` text frames with a checksum (`Msg_7B_PeerUdp_SendAnnounce` `0x08015c50`, parser `FUN_0801e518`) — peer announcement / multi-unit coordination; not analysed. confirmed (exists), unknown (content).
- Request: `{"id":N,"method":"…","params":{…}}`; the dispatcher `LocalApi_Dispatch` `0x0801b3e8` looks the method up in a 12-entry table at `0x08030224`. Parameter keys recognised by the parser (`0x08029824`): `power, time_num, start_time, end_time, week_set, enable, manual_set, cd_time, state, value, ble_mac, version`. Errors: JSON-RPC style, texts `Parse error`, `Invalid Request`, `Method not found`, `Invalid params`, `Internal error`. confirmed.
- Reply envelope: `{"id":N,"src":"VNSEM-0-<device id>","result":{…}}` (`src` = `"%s-%s"`).

| Method | Params | Result fields | Status |
|---|---|---|---|
| `Marstek.GetDevice` | – (`ble_mac`) | `device`, `ver` (309), `ble_mac`, `wifi_mac`, `wifi_name`, `ip` | confirmed |
| `Wifi.GetStatus` | – | `wifi_mac`, `ssid`, `rssi`, `sta_ip`, `sta_gate`, `sta_mask`, `sta_dns` | confirmed |
| `BLE.GetStatus` | – | `state` (`connect`/`disconnect`), `ble_mac` | confirmed |
| `Bat.GetStatus` | – | `soc`, `charg_flag`, `dischrg_flag`, `bat_temp`, `bat_capacity`, `rated_capacity` | confirmed |
| `ES.GetStatus` | – | `bat_soc`, `bat_cap`, `pv_power`, `ongrid_power`, `offgrid_power`, `total_pv_energy`, `total_grid_output_energy`, `total_grid_input_energy`, `total_load_energy` | confirmed (`pv_power` and `total_pv_energy` are constant 0: no PV input on this model, assumed) |
| `ES.GetMode` | – | `mode`, `ongrid_power`, `offgrid_power`, `bat_soc`, `ct_state`, `a_power`, `b_power`, `c_power`, `total_power`, `input_energy`, `output_energy` | confirmed |
| `ES.SetMode` | `config.mode` = `Auto` / `AI` / `Manual` / `UPS`; Manual takes `time_num`, `start_time` (`HH:MM`), `end_time`, `week_set`, `power`, `enable`; `enable` 1 selects the mode, other values fall back to Manual with slot 0 cleared | `set_result` (true / false) | confirmed |
| `EM.GetStatus` | – | `ct_state`, `a_power`, `b_power`, `c_power`, `total_power`, `input_energy`, `output_energy` | confirmed |
| `DOD.SET` | `value` 30 … 90 | `set_result` | confirmed |
| `Ble.Adv` | `enable` 0 / 1 | `set_result` (stores 2 / 1 in `cfgA+0x19e`) | confirmed |
| `Led.Ctrl` | `state` 0 / 1 | `set_result` (stores 1 / 0 in the LED byte) | confirmed; polarity assumed |
| `Set.Ver` | `value` 800 or 1500 | `set_result` | confirmed (grid-charge power class) |

There is **no** call for charge / discharge power setpoints, work-mode "Passive" or a force-charge command: the only writable power values are the Manual-mode slots (`power`) and the 800 / 1500 W class.

### 4.2 Wi-Fi / BLE module

FC41D `AT+Q…` command set; startup strings `AT+QBLEINIT=2`, `AT+QBLEGATTSSRV=FF00`, `AT+QBLEADVPARAM=150,150`, `AT+QICFG="udp/broadcast",1`, `AT+QSTAAPINFODEF=hellow,12345678` (vendor default hotspot), default station credentials `SM471` / `Hame147258` in `FUN_08016524`. URC table of 27 entries at `0x0802FE74` (e.g. `+QVERSION:`, `+QBLEADDR:`, `+QBLESTAT:`, `+QSTASTAT:`, `+QIRD:`, `+QMTRECV:`, `+QHTTPURC:`). There is **no URC for received BLE data**: the module's custom firmware forwards BLE writes as raw bytes starting with `0x73`. confirmed.

### 4.3 Cloud

- **MQTT** over the module's `AT+QMT…` stack (`AT+QMTCFG="version",0,3`, TLS with `AT+QSSLCERT` CA / user cert / user key; the five certificate / key blobs sit as base64 strings in flash and were **not** decoded or reproduced here). Client id `mst_<device id>`. Topics: `marstek_energy/VNSEMINI-0/App/<device id>/ctrl` (subscribe, and retained publish of reports) and `marstek_energy/VNSEMINI-0/device/<device id>/ctrl` (command acknowledgements). Broker host / port come from a runtime structure (`G_2001055C+0xc` / `+0x16`); the default value was not resolved (unknown). confirmed (topics), unknown (broker).
- **HTTPS** (`AT+QHTTP…`): `POST https://api-<region>.marstekcloud.com/data-upload/v1/venus-e-mini/<device id>` (JSON, `Content-Type: application/json`); `GET https://api-<region>.marstekcloud.com/external-services/api/v1/schedulings/policies?devid=<device id>` (scheduling policies); `http://us.hamedata.com/ems/api/v2/getSubOta?uuid=1&m=13&type=HMC-1&length=512&offset=%d` (module / sub-image download with `Range` header; the `type=HMC-1` is a template value). confirmed.
- **Report string** (`0x08032BC8`): `gp, lp, ls, eg, ig, gs, cv, cm, ct, m1…m6 (mpN, msN, stN, etN, reN per slot), soc, be, dpt, do, gn, ar, aw, apt, e1…e7, dgb, dgs, dgp, dbc, dbd, tgb, tgs, tgp, tbc, tbd, pmu, inv, dcdc, wif_s, mq_s, wifi_a, ct_type, dev_sta, bbs, leds, gps, inv_p, ct_ph, ser, rechg_type, time, ups_p, lapi_en, self_port, rem_port, pv_eg, ogpc, bat_s, cell1_t, cell2_t`; meter part `power_a, power_b, power_c, power_s, d_p, ct_ph, ct_type, ct_st, ct_mac`; fleet part `gn_pwr1…15, gf_pwr1…15, bat_pwr1…15, bat_soc1…15, dev_sta1…15`. The `lapi_en`, `self_port`, `rem_port` keys correspond to BLE `0x2D`. confirmed (key names); values not mapped.

**Cloud command table `cd=NN`** (received over MQTT; `Mqtt_Qmtrecv_Handler` `0x08015478`, general handler `Cloud_Cd_Command_Handler` `0x08021ee4`; values are comma / colon separated numbers; the reply is `cdNN=ok` or `cd=NN,ret=…` published to the `device/…/ctrl` topic). Commands are ignored while the state byte `0x2000E8D8+4` is 3 or 4 (assumed: update in progress).

| cd | Meaning | BLE equivalent |
|---|---|---|
| 01, 03, 19, 59 | handled by trivial acknowledgers (`Cloud_Cd_Ack` 0 / 2 / 5 / 0x18) — presumably report triggers | – |
| 02 | work mode (0 Auto, 1 UPS, 2 Manual, 3 AI) | `0x02` |
| 05 | settings reset (`Settings_Reset_To_Default`) | `0x06` |
| 18 | CT type + CT MAC (`ct_t=%d,mac=%12s`) | `0x18` |
| 32, 35 | stores into `G_2001A100+0x1a` / `+0x1c` | – (meaning unknown) |
| 33 | set time (7 values) | `0x46` |
| 38 | `G_2001A100+0x1e` | `0x38` |
| 44 | depth of discharge | `0x44` |
| 45 | `G_20014670+0x5c` = value × 10 | – (meaning unknown) |
| 47 … 52 | schedule slot 1 … 6 | `0xA0 … 0xA5` |
| 53 | all six schedule slots in one command (49 values) | – |
| 54 | three values `cfgB+0x10a / 0x10c / 0x10e` | `0x35` |
| 55 | BLE advertising | `0x26` |
| 56 | LED | `0x27` |
| 57 | grid-charge class 800 / 1500 W | `0x28` |
| 58 | `G_20018EA8[0x3e]` | `0x20` |
| 60 / 61 | `cfgA+0x1a2` / `+0x1a3` | `0x2A` / `0x2B` |
| 62 | meter UDP port override | `0x25` |
| 63 | `G_20018EA8[0x3d]` | `0x19` |
| 64 | `cfgA+0x1ac` | `0x2C` |
| 65 | Local API enable + ports | `0x2D` |
| 66 | meter IP (`cd=66,meter_ip=…`) | `0x21` |
| A0 / A1 / A2 / A3 | scheduling-policy download control (`cnt=`, `num=` + `type1` records of 0x120 bytes, commit flag) | – |

### 4.4 Meters (CT) supported

The CT type is the first byte of `G_20018EA8` (set by BLE `0x18` / cloud `cd=18`) and selects both the request builder (`Meter_Build_Request` `0x08015064`) and the parser (`Meter_Qird_Dispatch` `0x08014e3c`). confirmed (structure); the brand mapping is from the endpoint / field strings and the release note ("Add EcoTracker P1 and HomeWizard P1 electricity meters") → **assumed**.

| Type | Transport / endpoint | Fields parsed | Likely meter |
|---|---|---|---|
| 1 | UDP port 1010, `{"id":0,"method":"EM.GetStatus","params":{"id":0}}` | `a_act_power`, `b_act_power`, `c_act_power`, `total_act_power` | Shelly (three-phase "EM" RPC) |
| 2 | HTTP `http://<ip>/api/v1/data` | `active_power_w`, `active_power_l1_w … l3_w` | HomeWizard P1 |
| 3, 4, 8, 9, 10, 11 | UDP port 12345 request / reply (frame `01 02 …`, `\|`-separated fields, checksum), names `HME-4`(3), `HME-3`(4), `SMR-0`(8), `SMR-1`(9), `SMR-2`(10), `TPM2-0`(11); cloud sub-protocol string `VNSEM-0\|…` | per-phase power, energy, CT MAC | Marstek's own CTs (assumed) |
| 5, 6 | UDP port 2222 / 2223 (`0x8AE` / `0x8AF`), `{"id":0,"method":"EM1.GetStatus",…}` | single-phase power | Shelly single-phase "EM1" RPC (assumed) |
| 7 | HTTP `http://<ip>/v1/json` | `power`, `powerPhase1 … 3` | EcoTracker |

The meter IP is set through BLE `0x21` / cloud `cd=66`; the UDP port can be overridden with BLE `0x25` (marker byte `0xAA`).

## 5. Update paths

| Path | Mechanism | Status |
|---|---|---|
| BLE OTA of the Control firmware | frames `73 00 LL CMD 10 …`, opcodes `0x23 0x3A 0x50 0x51 0x52 0x53 0x54`; 0x100-byte chunks to external flash `0x150000`, CRC16 per chunk; image types 0 (Control), 1, 2 (other controllers) | confirmed |
| RS-485 OTA | Modbus function `0x47`, register 40010 (1,024-byte chunks), activation by register 41038 | confirmed |
| FC41D module OTA | BLE `0x17` → `AT+QWLANOTA=<url>` (default `http://192.168.137.1/FC41D_OTA.rbl`, the module's hotspot gateway) | confirmed |
| Cloud / HTTP self-update | not found as a separate function; the release metadata lists an `is_http: Y` Control package, which suggests a cloud-triggered path through the same OTA state, **not verified** | unknown |
| Signature / encryption of the image | not visible (staging writes the received bytes unchanged; check = CRC16 per chunk and one 32-bit check word) | assumed absent in the Control; the bootloader is not in the image |

Security-relevant observations (from code, not tested): the BLE command `0x05` reply returns the Wi-Fi password in clear text; the OTA frames and the Modbus OTA registers carry no authentication that could be seen in the Control image; `0x05`, `0x06`, `0x17`, `0x2D` and the OTA family need no pairing step in the dispatcher.

## 6. Differences to the other Control images

| Topic | D / E3 | HMG-50 | VNSEMINI v309 |
|---|---|---|---|
| RTOS / module | uC/OS-III, FC41D | same | same |
| BLE name | `MST_VNSD_` | `MST_ACCP_` | `MARS_VNSEM_` |
| Modbus | register map (see the D/E3 Modbus documents) | strings only | **RTU slave on RS-485, own register map** |
| Local API port | 30000 default, BLE switch `0x28` | same | **30000 default, BLE switch `0x2D`** |
| PV / MPPT | PV inputs | none | none visible (`pv_power` = 0) |
| Battery | multi-pack BMS | one pack | one BMS block (`0x14`); pack count unknown |
| BLE OTA | `0x52` | none | **own frame family** |

## 7. Release notes (archive metadata)

1. Local API reliability in the LAN; 2. zero-point current calibration (use with DC / inverter version V269 or V513); 3. adds **EcoTracker P1** and **HomeWizard P1** meters; 4. adds a **strong-charge rule** (grid online and SoC below 5 % → charge to 10 % in any mode); 5. factory reset by a 10-second long press. Item 4 and 5 were **not** located in this pass (key task `task key thread` exists at priority 5; the rule would sit in the work-mode logic) → unknown. Companion inverter image in the archive: version 270 (`VNSEMINI-0_INV_V10E…`).

## 8. Open points

- Strong-charge rule (< 5 % → 10 %) and 10-second key reset: not located.
- Register meanings in the Modbus windows (1,331 entries); access-byte semantics (0 / 1 / 2); the full side-effect list of function `0x10`.
- Broker default, certificate handling, whether the cloud can trigger a Control OTA.
- Which UART carries the BMS, PV and inverter links; BMS and PV protocols.
- Sources of RuntimeInfo fields marked unknown in the BLE map; the `cfgA/cfgB` structure fields.
- Bootloader (below `0x08008000`) not available: image verification, rollback and the exact flag handling after `Ota_Mark_Control_Update`.
- Behaviour on the wire (MTU, notification size, Modbus timing) can only be confirmed with hardware.

## 9. Standing checks (new firmware)

| Check | Result |
|---|---|
| Modbus registers | present, own map (§3) |
| BLE | see the BLE map |
| Feed-in limit | no feed-in / export limit command found; the only power-class control is 800 / 1500 W grid charging (`0x28`, `Set.Ver`) — the feed-in limit of D (2500 W) was **not** analysed here |
| Update path | §5 |
| Cloud endpoints | §4.3 |
| Pack capacity | no pack-loop logic in the Control image; battery data comes as one block (`0x14`); BMS image not analysed |
| Re-check of non-functional registers | not applicable (no classified register map for this device yet) |
