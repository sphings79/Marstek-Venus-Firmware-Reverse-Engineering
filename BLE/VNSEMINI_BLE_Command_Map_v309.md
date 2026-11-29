# BLE Command Map — Marstek Venus E Mini (VNSEMINI-0, Control FW v309)

> 🇩🇪 Deutsche Version: [VNSEMINI_BLE_Command_Map_v309_de.md](VNSEMINI_BLE_Command_Map_v309_de.md)

**Status:** 2026-11-24. Static analysis of the Control image only (`VNSEMINI-0_PMU_V135_186556_42_FF_152925.bin`, version 309 = `0x135`, build string "Nov  2 2026 18:13:13"). **No live capture, no hardware test.** Terms: **confirmed** = seen in code (address given), **assumed** = plausible but not proven, **unknown** = not determined.
Context and the Modbus / Local API / cloud findings: [VNSEMINI_Control_FW_v309_Full_Analysis.md](../Control_FW/VNSEMINI_Control_FW_v309_Full_Analysis.md). Reference map for the Venus D: [VNSD_BLE_Command_Map_v150.md](VNSD_BLE_Command_Map_v150.md).

## 1. Summary

1. **Transport and outer framing are the same family** as Venus D/E3 and HMG-50: GATT service `FF00` with characteristics `FF01` (write), `FF02` (notify), `FF06`; frame `73 | LEN | 23 | CMD | payload | XOR`, XOR over all preceding bytes. Notifications are sent with `AT+QBLEGATTSNTFY=ff02,<len>,<hex>`. confirmed (`AT+QBLEGATTSSRV=FF00`, `AT+QBLEGATTSCHAR=FF01/FF02/FF06` at `0x08030b38…0x08030ca0`; builders at `0x0801130c…0x08014278`).
2. **The command set is not the Venus D set.** Several opcodes carry the same number but a different meaning (e.g. `0x02`, `0x05`, `0x09`, `0x0B`, `0x19`, `0x28`); the D opcodes `0x15/0x16/0x17` (power), `0x29` (peak shaving), `0x41/0x42`, `0x53/0x54/0x55/0x59` do not exist. Details in §8.
3. **The BLE name prefix is `MARS_VNSEM_`**, not `MST_…` (`MARS_VNSEM` copied to `0x20003456` by `Device_Info_Init` @`0x0802b8d0`, used by `Ble_Set_AdvName` @`0x08014278`: `AT+QBLENAME=%s_%s` with the last 4 hex characters of the BLE MAC). confirmed.
4. **BLE OTA of the Control firmware exists** (separate 16-bit-length frame family, opcodes `0x23 0x3A 0x50…0x54`, §6) and can also feed two other controllers (types 1 and 2). The FC41D module can additionally be updated with cmd `0x17` (`AT+QWLANOTA`). confirmed.
5. **Cmd `0x05` sets the Wi-Fi credentials and its reply returns the stored Wi-Fi password in clear text** (setter writes the password part to `cfgA+0x24`, reply builder `BleResp_05` prints the string at `0x2000E6CC` = `cfgA+0x24`). confirmed by address arithmetic; not seen on air.
6. **Verdict:** the existing `marstek-ble-control` / `marstek-ble-bridge` code **cannot talk to this device unchanged** (device filter, opcode semantics, RuntimeInfo layout, OTA frame). What can be reused: GATT UUIDs, framing/XOR, notification reassembly. §9.

## 2. How a request is processed

| Step | Function | Address | Status |
|---|---|---|---|
| FC41D UART frame arrives as raw bytes; a line starting with `0x73` ('s') is a BLE frame | `Wifi_Uart_Rx_Parse` | `0x0802ec84` | confirmed |
| If `byte[3] < 0x23` **or** `byte[4] != 0x10`: normal command | `BLE_Cmd_Dispatch` | `0x08017100` | confirmed |
| otherwise (`byte[3] >= 0x23` **and** `byte[4] == 0x10`): OTA frame | `BLE_Ota_Dispatch` | `0x080178e4` | confirmed |
| Normal frame check: XOR of `byte[0 .. LEN-2]` equals `byte[LEN-1]`; `byte[2] == 0x23`; ignored while the state byte `0x2000E8D8+4` is 3 or 4 (meaning of that byte unknown) | `BLE_Cmd_Dispatch` | `0x08017100` | confirmed |
| Handlers do not answer directly: they store a value and call `Msg_Post(id, 1, 0x19)`; `Msg_Table_Dispatch` looks the id up in a 117-entry table (12-byte entries `{id, handler, arg}` at `0x0802F8F8`) | `Msg_Post` `0x08016494`, `Msg_Table_Dispatch` `0x080164c4` | confirmed |
| Each reply handler builds the payload as a **hex string** with `Sprintf`, converts it to bytes, XORs it and sends `AT+QBLEGATTSNTFY=ff02,…` | e.g. `BleResp_03_RuntimeInfo` `0x08012fbc` | confirmed |

Notes on number encoding: multi-byte values in replies are written through byte-swap helpers (`Bswap16` `0x0802d06c`, `Bswap32` `0x0802d07c`) before `%04x` / `%08x`, i.e. they appear **little-endian** on the wire. A value printed without a swap would be big-endian (e.g. the request of cmd `0x25`). Request payloads are read as raw bytes; u16 request fields are little-endian except where stated.

**Parser gap in the dispatcher.** The jump table of `BLE_Cmd_Dispatch` (`tbb` at `0x08017148`, bytes at `0x0801714c`) sits inside literal data; Ghidra could not recover it. The 20 case bodies were recreated as functions `BLE_Case_xx` (`0x080171d6…0x08017730`) — listed in the index of the decompilation.

## 3. Command table (requests)

`cfgA` = RAM struct at `0x2000E6A8`, `cfgB` = `0x2000B7A0`, `slots` = `0x2001478C` (schedule), `G_` = absolute RAM address. "Reply" = reply builder / its reply opcode.

| CMD | Function | Request payload (from byte 4) | Reply | Status |
|---|---|---|---|---|
| 0x01 | no-op | – | none | confirmed (branch to end) |
| 0x02 | **set work mode** | u8: 0 Auto, 1 UPS, 2 Manual, 3 AI (no range check) → `G_20002CC8` | `0x02`: 1 byte `mode & 0x0F` (`0x08013404`) | confirmed (same variable is set by `ES.SetMode`, read by `ES.GetMode`, cloud `cd=02`) |
| 0x03 | **RuntimeInfo** (state) | – | `0x03`: 120-byte payload, §5.1 (`0x08012fbc`) | confirmed |
| 0x04 | device info | – | `0x04`: ASCII `type=VNSEMINI-0,id=<24 hex chars>,mac=<12 hex chars>` (`0x080117f8`); `id` = 96-bit chip UID as hex (`FUN_0800ac28` reads `0x1FFFF7F0`, fallback `0x1FFFF270`), `mac` = BLE MAC from `+QBLEADDR` | confirmed. **No version fields** (unlike D) |
| 0x05 | **set Wi-Fi credentials** | ASCII `SSID` + separator `<.,.>` + `password`; without separator: SSID only, password cleared; sets reconnect flag `cfgA+0x16e`, posts `AT+QSTAAPINFODEF=<ssid>,<pwd>` (msg 0x40) | `0x05`: raw ASCII string at `0x2000E6CC` = `cfgA+0x24` = **the stored password** (`0x08014008`) | confirmed (setter `BLE_Case_05` @`0x08017206`) |
| 0x06 | reset settings to defaults | – (no magic number) | `0x06`: `01` (`0x08011974`) | confirmed (`Settings_Reset_To_Default` `0x08023b78`: clears schedule slots, grid-charge class 800 W, LED 0, local API off + ports 30000, adv state 0, `cfgA+0x1ac`=800) |
| 0x07 | read statistics | – | `0x07`: 16 × u32 from a table (`0x08012168`) | confirmed (layout); meaning unknown |
| 0x08 | read Wi-Fi name | – (only answered when `cfgA+0x160==1` and `cfgA+0xb6!=0`) | `0x08`: raw ASCII SSID at `0x2000E73A` (`0x080140c8`) | confirmed |
| 0x09 | read parameter set | – | `0x09`: 7 bytes = `u8 cfgB+0x10a`, `u8 G_2001A100+0x1e`, `u16 0`, `u8 cfgB+0x10c`, `u16 cfgB+0x10e` (`0x080136a0`) — read-back of cmds `0x35` and `0x38` | confirmed (layout); meaning unknown |
| 0x0A | **read schedule** (6 slots) | – | `0x0A`: 55 bytes, §5.3 (`0x08012874`) | confirmed |
| 0x0B | read counters | – | `0x0B`: 36 bytes = 9 × u32: `cfgB+0x04, +0x08, … +0x1c` (7 values), `u16 at G_2001B6A8+0x168` widened, `FUN_0802060c()` (`0x08011a04`) | confirmed (layout); meaning unknown |
| 0x0E | set byte `G_20018EA8[0x3f]` | u8 | `0x0E`: that byte (`0x0801130c`) | confirmed (layout); meaning unknown |
| 0x14 | read battery info | – | `0x14`: 44 bytes, §5.2 (`0x08011490`) | confirmed (layout) |
| 0x17 | **FC41D module OTA** | u8 type: `0xAA` = URL string follows; `0xA0` = URL string + 1 trailing port byte | none directly; posts `AT+QWLANOTA=<url>[<port>]` (msg 0x32); without URL the default `http://192.168.137.1/FC41D_OTA.rbl` is used (only when `cfgA+0x160==1`) | confirmed (`BLE_Case_17` @`0x080175ba`, `Fc41d_Ota_Start_At` `0x08011b94`) |
| 0x18 | **set meter / CT type + CT MAC** | u8 type (→ `G_20018EA8[0]`), then 12 ASCII hex chars (CT MAC); persisted (`FUN_0802bc5e`) | `0x18`: `01` (`0x080135b8`) | confirmed (cloud `cd=18,ct_t=%d,mac=%12s`) |
| 0x19 | set byte `G_20018EA8[0x3d]` | u8 (cloud `cd=63`) | `0x19`: `01` (`0x08013ad0`) | confirmed (store); meaning assumed "meter phase / mode" |
| 0x1A | read CT readings | – | `0x1A`: 19 bytes (assumes a 12-hex-char CT id), §5.4 (`0x08011684`) | confirmed (layout) |
| 0x1B | set u16 `slots+4` | u16 | `0x1B`: `01` (`0x080127e0`) | confirmed (store); meaning unknown |
| 0x20 | set byte `G_20018EA8[0x3e]` (+ clears `[0xb3]`, resets ct counters) | u8 (cloud `cd=58`) | `0x20`: byte `[0x3e]` (`0x08014188`) | confirmed (store); meaning unknown |
| 0x21 | **set meter IP** | u8 subtype `0x0A` + IP string (stored at `G_20018EA8+0x40`); other subtype clears it | `0x21`: `0x08013948` (ASCII from `G_20018EE8`) | confirmed (cloud `cd=66,meter_ip=…`) |
| 0x24 | read (CT/meter text) | – | `0x24`: `0x08011c60`, data at `G_20018F07` | confirmed (exists); meaning unknown |
| 0x25 | set meter UDP port override | u16 **big-endian** → `G_20018EA8+0xb0`, marker `0xAA` at `+0xb2`; persisted | `0x25`: `%02x` of the u16 (`0x08013d98`; a value > 0xFF prints > 2 hex digits — builder quirk) | confirmed (`Meter_Udp_Port` @`0x0801a5a8` uses it) |
| 0x26 | **BLE advertising** | u8: 1 = on, 2 = off (`Ble.Adv` maps enable 1→1, 0→2); `cfgA+0x19e`, persisted | `0x26`: `01` (`0x08013524`) | confirmed |
| 0x27 | **LED** | u8 → `*G_20002E9A` (persisted). `Led.Ctrl` state 1 stores 0 and state 0 stores 1 | `0x27`: `01` (`0x080137c8`) | confirmed (store); polarity assumed (0 = LED on) |
| 0x28 | **grid-charge power class** | `byte4` → `cfgB+0x140` (1 = **1500 W**), `byte5` → `cfgB+0x180` (1 = **800 W**) | `0x28`: `01` (`0x08013a3c`) | confirmed (`Set.Ver` 800 → 0,1; 1500 → 1,0; release note "grid charging power limit 800 W/1500 W") |
| 0x29 | read status block | – | `0x29`: 45 × u16 = 90 bytes (`0x08011d40`) | confirmed (layout); sources not resolved |
| 0x2A | set u8 `cfgA+0x1a2` | u8 (cloud `cd=60`); persisted | `0x2A`: value (`0x08013ca8`) | confirmed (store); meaning unknown |
| 0x2B | set u8 `cfgA+0x1a3` | u8 (cloud `cd=61`) | `0x2B`: value (`0x08013bb8`) | confirmed (store); meaning unknown |
| 0x2C | set u16 `cfgA+0x1ac` | u16 LE (cloud `cd=64`); default 800 when 0; persisted | `0x2C`: value (`0x08013e88`) | confirmed (store); meaning unknown |
| 0x2D | **Local API / UDP service** | u8 enable (→ `G_200115E4[0]`), u16 LE port (`+2`), u16 LE second port (`+4`); persisted; defaults 30000 / 30000 | `0x2D`: `%02x` of byte 0 (`0x0801385c`) | confirmed (cloud `cd=65`; the Local-API socket uses `+2`/`+4`) |
| 0x35 | set 3 values | u8 → `cfgB+0x10a`, u8 → `cfgB+0x10c`, i16 LE → `cfgB+0x10e` (cloud `cd=54`) | `0x35`: `01` (`0x08011278`) | confirmed (store); meaning unknown |
| 0x38 | set u8 `G_2001A100+0x1e` | u8 (cloud `cd=38`) | `0x38`: `01` (`0x08012330`) | confirmed (store); meaning unknown |
| 0x44 | **depth of discharge** | u8 → `G_2001A100+0x10` (**no range check in BLE**; `DOD.SET` accepts 30…90) | `0x44`: `01` (`0x080118e0`) | confirmed |
| 0x45 | set u16 `G_2001A100+0x18` | u16 LE | `0x45`: `01` (`0x080113fc`) | confirmed (store); meaning unknown |
| 0x46 | **set time** | 6 bytes: year−2000, month, day, hour, minute, second (cloud `cd=33` uses the same six values) → `FUN_0802ba34` (RTC) | `0x46`: `01` (`0x08013f78`) | confirmed; field order assumed |
| 0xA0 … 0xA5 | **schedule slot 1 … 6** | 9 bytes: u8 enable, u16 LE power, u8 `X`, u8 start hour, u8 start minute, u8 end hour, u8 end minute, u8 week bitmask (§5.3) | `0xA0 … 0xA5`: `01` (`0x08012468 … 0x0801274c`) | confirmed (layout from `BLE_Cmd_Dispatch` and cloud `cd=47…52`; `ES.SetMode` Manual writes the same fields) |
| 0xAF | set u8 `cfgA+0x1b0` | u8 | none (a separate reply `0xAF` reads `cfgA+0x1b4`) | confirmed (store); meaning unknown |

Values documented as "meaning unknown" are stored and echoed; their consumers were not traced.

## 4. Commands that do not exist here (present in the Venus D map)

`0x15 / 0x16 / 0x17` power class / max charge / max discharge, `0x1D` phase detection, `0x28` as local API switch (here: grid-charge class), `0x29` peak shaving, `0x41` surplus feed-in, `0x42` battery modules, `0x52` OTA (here: different frame), `0x53` BLE advertising (here `0x26`), `0x54` DoD (here `0x44`), `0x55` self-control offset, `0x59` LED (here `0x27`), `0x0B` set time (here `0x46`), `0x10 / 0x12 / 0x11` develop mode / EEPROM clear / modem version. A cross-check was made against the dispatcher: opcodes not listed in §3 fall to the default branch (no reply). confirmed.

## 5. Reply layouts

All offsets are payload offsets (frame byte − 4).

### 5.1 RuntimeInfo (cmd 0x03), 120 bytes

Builder `BleResp_03_RuntimeInfo` @`0x08012fbc`, format string `0x080330c4`. u16/u32 fields are little-endian (byte-swapped before printing). `cfgA` = `0x2000E6A8`, `cfgB` = `0x2000B7A0`. Many fields have a confirmed source but no confirmed meaning; sources are given so a live capture can settle them.

| # | Payload offset | Size | Source (RAM) | Meaning | Status |
|---|---|---|---|---|---|
| 1 | 0 | 2 | cfgB+0x56 (u16) | unknown (compared with 4000 / 800 elsewhere) | unknown |
| 2 | 2 | 2 | cfgB+0x58 (u16) | unknown (see above) | unknown |
| 3 | 4 | 2 | cfgB+0x92 (u16) | unknown | unknown |
| 4 | 6 | 2 | cfgB+0x22 (u16) | unknown | unknown |
| 5 | 8 | 2 | cfgB+0x24 (u16) | unknown | unknown |
| 6 | 10 | 2 | G_2001A074+0x56 (u16) | battery temperature (Bat.GetStatus divides by 10) | confirmed source / assumed unit |
| 7 | 12 | 2 | G_2001A074+0x58 (u16) | unknown (neighbour of battery temperature) | unknown |
| 8 | 14 | 4 | G_2001DD8C+0x24 (u32) | battery capacity (Bat.GetStatus bat_capacity) | confirmed source |
| 9 | 18 | 2 | cfgA+0x1ae / 10 (u16) | state of charge, 0.1 % steps (Local API divides cfgA+0x1ae by 100 for percent) | confirmed source / assumed unit |
| 10 | 20 | 4 | cfgB+0x72 (u32) | off-grid power (ES.GetStatus offgrid_power) | confirmed source |
| 11 | 24 | 1 | work-mode var 0x20002CC8 (u8) | work mode: 0 Auto, 1 UPS, 2 Manual, 3 AI | confirmed |
| 12 | 25 | 1 | cfgA+0x168 (u8) | CT / meter state (EM.GetStatus ct_state) | confirmed source |
| 13 | 26 | 2 | FUN_08020b78() (u16) | version of another controller (unresolved) | unknown |
| 14 | 28 | 2 | FUN_08022994() (u16) | version of another controller (unresolved) | unknown |
| 15 | 30 | 2 | FUN_08026414() (u16) | version of another controller (unresolved) | unknown |
| 16 | 32 | 1 | G_20014670+0x1a (u16, shown as %02x) | flag derived from cfgB+0x6e >= 0x6a5 | unknown |
| 17 | 33 | 1 | cfgB[0] (u8) | unknown | unknown |
| 18 | 34 | 4 | cfgB+0x5c (s16 -> u32) | on-grid power (ES.GetStatus ongrid_power; sign convention not verified) | confirmed source |
| 19 | 38 | 1 | func_0x080227dc(cfgB+0x92) (u8) | unknown | unknown |
| 20 | 39 | 1 | cfgA+0x160 (u8) | FC41D/Wi-Fi state flag (cmd 0x08 and OTA test it) | assumed |
| 21 | 40 | 1 | cfgB+0x4b6 (u8) | unknown | unknown |
| 22 | 41 | 1 | cfgA+0x161 (u8) | unknown (next to the Wi-Fi flag; maybe MQTT state) | unknown |
| 23 | 42 | 1 | G_2001A100+0x10 (u8) | depth of discharge (DOD.SET / cmd 0x44 target) | confirmed |
| 24 | 43 | 4 | cfgB+0x72 (u32, again) | off-grid power (second copy) | confirmed source |
| 25 | 47 | 2 | G_2001A074+0x3e (u16) | unknown | unknown |
| 26 | 49 | 1 | G_20002DB4+2 (u8) | unknown | unknown |
| 27 | 50 | 4 | constant 0 (u32) | reserved | confirmed |
| 28 | 54 | 1 | abs(G_20019824+0x85) (u8) | Wi-Fi RSSI magnitude (Wifi.GetStatus rssi) | confirmed source |
| 29 | 55 | 4 | G_2001470C+0x28 (u32) | counter #1 of 7 (energy-like totals, unresolved) | unknown |
| 30 | 59 | 4 | G_2001470C+0x2c (u32) | counter #2 | unknown |
| 31 | 63 | 4 | G_2001470C+0x30 (u32) | counter #3 | unknown |
| 32 | 67 | 4 | G_2001470C+0x34 (u32) | counter #4 | unknown |
| 33 | 71 | 4 | G_2001470C+0x38 (u32) | counter #5 | unknown |
| 34 | 75 | 4 | G_2001470C+0x3c (u32) | counter #6 | unknown |
| 35 | 79 | 4 | G_2001470C+0x40 (u32) | counter #7 | unknown |
| 36 | 83 | 4 | G_2001B6A8+0x168 (u32) | unknown | unknown |
| 37 | 87 | 4 | FUN_0802060c() (u32) | unknown (also in cmd 0x14 and 0x0B) | unknown |
| 38 | 91 | 2 | cfgB+0x20 (u16) | software version of another controller (cmd 0x53 returns the same three versions); assumed Micro / inverter | assumed |
| 39 | 93 | 2 | constant 0x0135 (u16) | Control firmware version 309 (also G_2001470C+0x18) | confirmed |
| 40 | 95 | 2 | G_2001B6A8+0x16c (u16) | software version of a further controller (third value of cmd 0x53); assumed BMS | assumed |
| 41 | 97 | 1 | G_20018EA8[0] (u8) | meter / CT type (selector in the meter request builder) | confirmed |
| 42 | 98 | 1 | cfgB+0x4e (u8) | unknown | unknown |
| 43 | 99 | 1 | cfgA+0x19e (u8) | BLE advertising state (cmd 0x26, Ble.Adv) | confirmed |
| 44 | 100 | 1 | G_20010600+2 (u8) | unknown (byte 2 of the settings block, near LED / 0x2a) | unknown |
| 45 | 101 | 1 | cfgB+0x140 (u8) | 1 = 1500 W grid-charge class selected (Set.Ver 1500) | confirmed |
| 46 | 102 | 1 | G_20018EA8+0xb3 (u8) | meter sub-type / phase byte (cmd 0x1A, cloud ct_ph) | assumed |
| 47 | 103 | 1 | cfgA+0x1a2 (u8) | unknown (set by cmd 0x2a / cloud cd=60) | unknown |
| 48 | 104 | 2 | G_20014670+0xa (u16) | unknown | unknown |
| 49 | 106 | 1 | G_20014670[8] (u8) | unknown | unknown |
| 50 | 107 | 1 | G_20014670[6] (u8) | unknown | unknown |
| 51 | 108 | 1 | G_20014670[4] (u8) | unknown | unknown |
| 52 | 109 | 1 | G_20014670[2] (u8) | unknown | unknown |
| 53 | 110 | 1 | G_20014670[0] (u8) | unknown | unknown |
| 54 | 111 | 1 | G_20018EA8+0x3d (u8) | set by cmd 0x19 / cloud cd=63 (meter phase / mode selector) | assumed |
| 55 | 112 | 2 | cfgA+0x1ac (u16) | set by cmd 0x2c / cloud cd=64, default 800 (power-like limit) | unknown semantics |
| 56 | 114 | 1 | G_200115E4[0] (u8) | Local API enabled (cmd 0x2d) | confirmed |
| 57 | 115 | 2 | G_200115E4+2 (u16) | Local API UDP port (default 30000) | confirmed |
| 58 | 117 | 2 | G_200115E4+4 (u16) | second port value (default 30000) | confirmed |
| 59 | 119 | 1 | cfgB+0x180 (u8) | 1 = 800 W grid-charge class selected (Set.Ver 800) | confirmed |

Payload length: 120 bytes (frame length byte = 125).


Caveats: field 16 is a u16 printed with `%02x` (a value above 0xFF would shift the layout; the source is a 0/1 flag). The decompiler lost some arguments in this function; the order above was rebuilt from the instruction sequence and cross-checked against the format string (59 conversions, 59 arguments).

### 5.2 Battery info (cmd 0x14), 44 bytes

Builder `BleResp_14_BatteryInfo` @`0x08011490`, format `0x080333c4`: `u32 0, u32 0, u32 0, u16 SoC (cfgA+0x1ae/10), u16 G_2001DE10+0x18/10, u16 G_2001DD8C+0x20, u32 *G_2001D5C0, u32 G_2001D5C0+8, u16 battery temperature (G_2001A074+0x56), u8 flags (bit7 = FUN_0800ace0(1), bit6 = FUN_0800ace0(2)), u8 0, u16 G_2001DD8C+0x24, u32 FUN_0802060c(), u16 G_2001DE48+0x1c, u16 +0x1e, u16 +0x14, u16 +0x16`. Layout confirmed, meanings unknown except SoC / temperature / capacity (same sources as the Local API `Bat.GetStatus`). The two flag bits are assumed to be charge / discharge permission (the Local API reports `charg_flag` / `dischrg_flag` from two bytes at `0x2001DE94`) — not proven that they are the same bits.

### 5.3 Schedule (cmd 0x0A read, 0xA0…0xA5 write)

Read reply (55 bytes, `BleResp_0A_ScheduleSlots6` @`0x08012874`, format `0x08032ffc`):

```
u8 work mode (G_20002CC8)
for slot 1..6 (9 bytes each):
   u8  enable          (slots+0xb0+2*(n-1))
   u8  X               (slots+0x08+2*(n-1); meaning unknown)
   u16 power (LE)      (slots+0xa4+2*(n-1); sign convention not verified)
   u8  start hour      (slots+0x18+12*(n-1))
   u8  start minute    (slots+0x16+12*(n-1))
   u8  end hour        (slots+0x60+12*(n-1))
   u8  end minute      (slots+0x5e+12*(n-1))
   u8  week bitmask    (slots+0xbe+2*(n-1))
```
(The reply interleaves: `enable_k, X_k, power_k, sh_k, sm_k, eh_k, em_k, week_k`; the field order was read from the format string.) The write commands `0xA0 … 0xA5` take the same eight values in the order `enable, power(2), X, sh, sm, eh, em, week` (confirmed in `BLE_Cmd_Dispatch`; cloud `cd=47…52` and `cd=53` (all six in one command) use the same fields). `ES.SetMode` (Manual) writes `power`, `enable`, `week_set`, start / end time into the same slot arrays.

### 5.4 CT readings (cmd 0x1A), 19 bytes

`BleResp_1A_CtReadings` @`0x08011684`: `u16 a_power (G_2000E860+0x2a), u16 b_power (+0x2c), u16 c_power (+0x2e), u16 total_power (+0x30), u16 cfgB+0x92, u8 G_20018EA8[0xb3], u8 meter type G_20018EA8[0], u8 ct_state (cfgA+0x168), 6 bytes from the 12-hex-char CT id string (G_2000E860+7)`. Same four power values the Local API reports in `EM.GetStatus` (`a_power … total_power`). Signedness not verified (the Local API prints them as signed 16-bit).

### 5.5 Other read replies

| Reply | Layout | Status |
|---|---|---|
| `0x07` (`0x08012168`) | 16 × u32 = 64 bytes from the struct at `0x2000BD2C` (offsets `+0x0c … +0x4c`, four interleaved series of 4 values spaced `0x0c` apart) | confirmed layout, unknown meaning |
| `0x0B` (`0x08011a04`) | 9 × u32 (format `%08x ×9`), see the table in §3 | confirmed layout, unknown meaning |
| `0x53` (`0x08012d08`) | OTA family: 3 × u16 LE software versions `G_2001470C+0x18` (control, 0x135), `cfgB+0x20`, `G_2001B6A8+0x16c` — same triple as RuntimeInfo fields 38–40 | confirmed layout; assignment of the two other versions assumed |
| `0x29` (`0x08011d40`) | 45 × u16 = 90 bytes (format `0x0803330c`, sources unresolved) | confirmed layout, unknown meaning |

## 6. BLE OTA (confirmed to exist)

Frame family (`BLE_Ota_Dispatch` @`0x080178e4`): `73 | LENhi | LENlo | CMD | 0x10 | … | XOR` (16-bit big-endian total length in bytes 1–2, XOR over all bytes but the last). Note the router condition in §2: a normal frame whose `byte[3] >= 0x23` and `byte[4] == 0x10` is routed here.

| CMD | Request | Action | Reply | Status |
|---|---|---|---|---|
| 0x23 | `…10` | probe | `73 00 08 23 00 01 AA F3` (fixed) | confirmed |
| 0x3A | u16 LE `[5..6]`, u8 type `[7]` | set transfer parameter (`*0x20014920`) and image **type** (0, 1, 2 valid, `FUN_08020e44`) | `73 00 0C 3A 00 00 00 00 00 <ok> AA <chk>` | confirmed |
| 0x50 | u32 LE `[5..8]`, u32 LE `[9..12]` | store size / check word (`G_20018A80[2..3]`, `*0x20002C98`) | `73 00 0E 50 00 <8 bytes echo> <chk>` | confirmed; meaning of the two words assumed (size, CRC) |
| 0x51 | u32 LE `[5..8]` chunk number, data from `[9]` | `Ota_Write_Chunk` @`0x080208d4`: 0x100-byte chunks written to external flash, read back and CRC16-checked | `73 00 0A 51 00 <u32 LE chunk> <chk>` | confirmed |
| 0x52 | – | if the stored check word equals the running value: `Ota_Activate_By_Type` @`0x0802082c` | `73 00 07 52 00 <result> <chk>` | confirmed |
| 0x53 | – | read the three software versions (§5.5) | `73 00 0C 53 00 <3 × u16 LE> <chk>` | confirmed |
| 0x54 | – | reset the per-type progress block (`Ota_Progress_Reset` @`0x08020e7c`), then report it | `73 00 12 54 00 <12 bytes> <chk>` | confirmed (content of the 12 bytes: per type a status byte, a second byte and a u16 echo) |

Image types: **0 = this Control image** — `Ota_Mark_Control_Update` @`0x0802a448` writes the marker string "Require to update firmware" and the size to external flash (`0x1C0000`, `0x150000`; strings `Firmware size:`, `Update firmware OK`); staging area `0x150000`. Types 1 and 2 stage at `0x1D0000` / `0x250000` and hand the image to other controllers via `Ota_Start_Type1/2` (`0x08026e88`, `0x08022f8c`). Which controllers (assumed: inverter / BMS) was not determined. Whether the bootloader verifies a signature is **unknown** (the bootloader is not part of this image).

## 7. Local API switch over BLE

Cmd `0x2D` (§3) enables the UDP JSON-RPC service and sets its ports (default 30000). See the full analysis for the methods.

## 8. Comparison with the D / E3 / HMG-50 maps

| Topic | Venus D v150 | HMG-50 v158 | VNSEMINI v309 |
|---|---|---|---|
| GATT / frame / XOR | `FF00/FF01/FF02`, `73 LEN 23 CMD … XOR` | same | **same** |
| BLE name | `MST_VNSD_xxxx` | `MST_ACCP_xxxx` | **`MARS_VNSEM_xxxx`** |
| `0x02` | server type | server type | **work mode** |
| `0x03` | RuntimeInfo (≈ 110 B) | 111 B | **120 B, different layout** |
| `0x04` | device info incl. versions | no inv / mppt | **only `type,id,mac`** |
| `0x05` | info block | info block | **set Wi-Fi credentials** |
| `0x09` | set work mode / slots | work mode / slots | **read parameter set** (mode is `0x02`; slots are `0xA0…0xA5`) |
| `0x0A` | read set info | schedule 10 × 8 B | **schedule, 6 slots × 9 B + mode** |
| `0x0B` | set time | set time | **read counters** (time is `0x46`) |
| `0x14` | BMS data | BMS data | **44-byte battery info** |
| `0x15 / 0x16 / 0x17` | power class / max charge / max discharge | present | **absent** (`0x17` = FC41D OTA) |
| `0x18` | CT type | CT type | **CT type + MAC** |
| `0x19` | CT mode | CT mode | **byte `[0x3d]` (assumed phase)** |
| `0x1A` | CT readings (18 B) | 18 B | **19 B** |
| `0x21` | meter IP (`0x0A` set, `0x0B` read) | exists | **`0x0A` set** |
| `0x28` | local API enable + port | same | **grid-charge class 800 / 1500 W** (local API = `0x2D`) |
| `0x29` | peak shaving | absent | **status block (read)** |
| `0x53 / 0x54 / 0x59` | BLE adv / DoD / LED | from v156 / v158 | **`0x26 / 0x44 / 0x27`** |
| `0x55` self-control offset | present | absent | **absent** |
| OTA | `73 LEN 23 52 …` | module OTA only | **own 16-bit-length frames `73 00 LL CMD 10 …`**, real Control OTA |
| Modbus | register map over RS-485 | strings only | **RTU slave on the external RS-485 port** (full analysis) |

## 9. Verdict for `marstek-ble-control` / `marstek-ble-bridge`

**Not usable unchanged.** Required changes (assuming the implementation keys on the D layout):

1. Device discovery: add the name prefix `MARS_VNSEM_` and a new model entry `VNSEMINI-0`.
2. Keep: GATT UUIDs, frame builder, XOR, notification reassembly (replies are single frames of ≤ 125 bytes; verify MTU negotiation — `+QBLEMTU` is a URC the firmware does not handle).
3. New profile: opcodes `0x02` (mode), `0x03` (120-byte layout, §5.1), `0x04` (parse `type,id,mac` only), `0x0A` / `0xA0…0xA5` (schedule), `0x14`, `0x1A`, `0x26 / 0x27 / 0x28 / 0x2D / 0x44 / 0x46`, `0x18` / `0x21` / `0x25` (meter).
4. Do not send D opcodes blindly: `0x05`, `0x06`, `0x17`, `0x2D` and the OTA family change settings or flash a module / the firmware.
5. Telemetry fields that carry confirmed meaning today: work mode, SoC, battery capacity, battery temperature (unit assumed), on-grid / off-grid power, CT type / state, DoD, BLE advertising state, grid-charge class, Local-API state / port, firmware version, Wi-Fi RSSI. Everything else needs a live capture.

## 10. Open points

- Meaning of most "set and echo" bytes (`0x0E`, `0x19`, `0x1B`, `0x20`, `0x2A`, `0x2B`, `0x2C`, `0x35`, `0x38`, `0x45`, `0xAF`) — consumers not traced.
- Sources of the 45 words in reply `0x29`, of the 16 words in `0x07` and the counters in `0x0B`.
- Sign / unit of the power fields; polarity of the LED value; field order of `0x46` (assumed standard).
- Which controllers OTA types 1 and 2 address; signature check in the bootloader.
- MTU: the 125-byte RuntimeInfo frame needs a negotiated MTU of ≥ 128 or the notification is truncated by the module (unknown).
