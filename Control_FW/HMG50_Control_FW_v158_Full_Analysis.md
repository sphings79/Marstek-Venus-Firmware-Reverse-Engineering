# Control FW v158 (Venus E v1/v2, HMG-50) — BLE Analysis

> 🇩🇪 Deutsche Version: [HMG50_Control_FW_v158_Vollanalyse_de.md](HMG50_Control_FW_v158_Vollanalyse_de.md)

**Status:** 2026-11-13. Static analysis only — **no live capture, no hardware test.** Focus: BLE protocol, device identification, update path, hardware scope. Not a full function-by-function analysis (838 functions, only key functions named).
**Binary:** `158_control_HMG-50_ac_app_0158_0228_2_102913.bin` (243,712 bytes, SHA-256 `1b20c4a224d3311030912c06d9f95c7026c7a475967476be87908b6154fc6682`, build string "Feb 28 2026 10:25:57", software version 158 = `0x9E`; archive `Marstek FW Archiv/firmwares/HMG-50/Control/158/`)
**Compared:** Control 153, 155, 156, 158.1 (same archive; BLE command set, RuntimeInfo builder).
**Ghidra:** `/HMG50/Control/<archive file name>` (project `Marstek_Venus`), raw binary, `ARM:LE:32:Cortex`, base `0x08000000`.
**Decompilation:** `Dekompilate/HMG50_Control_v158/` (and `v153`, `v155`, `v156`, `v1581`; local only, not in the repo).

Status terms: **confirmed** = shown directly in code · **assumed** = plausible (e.g. same offset as on VNSA/VNSD/VNSE3, source not resolved individually) · **unknown** = not determined. Addresses are for v158 unless stated.

---

## 1. Summary

1. Venus E v1/v2 = device type **`HMG-50`**, BLE name **`MST_ACCP_xxxx`**. It is an **older firmware line** than VNSA/VNSD/VNSE3 (no `VNS…` string in the image).
2. **Transport and framing are identical**: GATT `ff00` / `ff01` / `ff02`, frame `73 | LEN | 23 | CMD | payload | XOR` (see [VNSD_BLE_Command_Map_v150.md](../BLE/VNSD_BLE_Command_Map_v150.md)).
3. **No BLE OTA of the Control firmware** (no `0x52` / `0x3A` in the dispatcher). `0x10` and `0x1B` only start an update of the **FC41D radio module**.
4. **RuntimeInfo (cmd 0x03) is 111 bytes** (v156 / v158 / v158.1; 109 on v155, 104 on v153). Fields up to byte 93 sit where the other models have them; behind that the layout differs (§5).
5. **Missing commands**: peak shaving (`0x29`), self-control offset (`0x55`), surplus feed-in (`0x41`), battery modules (`0x42`). **No MPPT/PV**, one pack.
6. **Venus E v1 and v2 cannot be told apart** from the firmware (§8).

## 2. Identification

| Finding | Where | Status |
|---|---|---|
| BLE name set with `AT+QBLENAME=MST_ACCP_%c%c%c%c`; the 4 characters are bytes 8–11 of the 12-character MAC string at `0x20003b42` | `0x08006ed0` (`BLE_Set_AdvName_MST_ACCP`), format string `0x08006f2f`, name check `MST_ACCP_` at `0x08006fc8` | confirmed |
| The MAC string is built from the module's `+QBLEADDR:aa:bb:cc:dd:ee:ff` reply (colons removed) | `0x08006820` (`BLE_Init_State_Machine`) | confirmed |
| ⇒ name suffix = last 4 hex characters of the BLE MAC (letter case as the module reports it: not checked) | — | confirmed (derivation) |
| `MST_ACCP_` in every version examined (153: file offsets `0x6000` / `0x608c`; 158: `0x6f3c` / `0x6fcc`) | byte search | confirmed |
| Device-info reply (cmd 0x04): `type=%s,id=%s,mac=%s,dev_ver=%d,bms_ver=%d,fc_ver=%s` — **no** `inv_ver`, **no** `mppt_v` | format string `0x08005487`, dispatcher case 4 | confirmed |
| `type` ∈ {`HMG-50`, `HMG-25`, `HMG-1`}, **derived from the BMS capacity** (u16 at `0x10007294+10`): 3001…5999 → `HMG-50`, 1…2999 → `HMG-25`, otherwise `HMG-1`; stored in EEPROM `0x3000` (8 bytes) | `0x08012c7c` (`Dev_DeriveType_From_BmsCapacity`), log strings "Dev type [5.0] / [2.5] / [AC]" | confirmed (logic); unit of the capacity (probably Wh) assumed |
| `HMG-25` ↔ "VenusC", `HMG-50` ↔ "VenusE", `HMG-1` ↔ "Venus" (cloud/info strings) | `0x080113d0`, `0x0801cc64` | confirmed |
| `dev_ver` = u16 at `0x20002cd8+0x2a` (= 158); `fc_ver` = 13-byte string at `0x200032a9` (radio module firmware) | dispatcher case 4, `0x08007230` | confirmed |
| `bms_ver` reads the **same byte as the SoC** (`0x10007294+6`) | dispatcher case 4 vs. `0x08012584` / `0x0801ce44` | **contradiction, unresolved** — check with a live capture |
| Default settings after an EEPROM init: software version 158, local API **off**, port **30000**, Wi-Fi defaults `SM471` / `Hame147258` (vendor defaults) | `0x08003f34` (`Eeprom_Config_Init`) | confirmed |

## 3. Update path

| Finding | Where | Status |
|---|---|---|
| The BLE dispatcher has **no** `0x52` / `0x3A` (v156: `case 0x52: break;`) ⇒ no BLE OTA of the Control firmware | `0x08004fcc` (`BLE_Cmd_Dispatch`) | confirmed |
| `cmd 0x10` (magic `0A 0B 0C` + 0/1) → `0x08007690` (`FC41D_Ota_Start`) → `AT+QWLANOTA=http://192.168.137.1/FC41D_OTA.rbl` = update of the **FC41D module** from a local hotspot. `cmd 0x1B` (sub `0xAA` / `0x0A`) = URL/port based FC41D OTA | `0x08007690`, `0x08007710` | confirmed |
| The `0x3A / 0x50 / 0x51 / 0x52` frames in `0x0800cd58` are the **master side of the BMS update** (Control → BMS over CAN / RS-485; "Start to upgrade BMS with CAN/485") — not a BLE receiver | `0x0800cd58` (`Bms_Upgrade_Master_Rx`), `0x0800d1a8`, strings `0x080218f4` / `0x08021918` | confirmed (role); transport details unknown |
| How the Control firmware updates itself (cloud/HTTP + bootloader?) | — | **unknown** |
| The Control image contains **no** `VNSA` / `VNSD` / `VNSE` tag. Usable markers: `MST_ACCP` and the family table `HMG-25` / `HMG-50` / `HMG-1` (158: `0x11424` / `0x11434` / `0x1143c`), plus `HME-4` / `HME-3` further back. The three `HMG-…` tags sit **together** in one image, so they do not separate HMG-50 from HMG-25 / HMG-1. | byte search over 153 / 158 / 158.1 | confirmed |
| No VNSA / VNSD / VNSE3 image in the archive contains `MST_ACCP` | byte search | confirmed |
| BMS images HMG-50 / HMG-1 (215 / 216) carry **no** text tag, only the trailer `FF FF 33 33` (like every BMS image); Control images end in `FF FF FF FF` | byte search | confirmed |

## 4. BLE protocol

**Frame** (`0x08006a80`, checksum `0x08006a64`): `73 | payloadLen+5 | 23 | CMD | payload | XOR(all preceding bytes)`. On receive `param[2] == '#'` and `XOR(param[0..LEN-2]) == param[LEN-1]`, otherwise "Data crc err". Identical to VNSA/VNSD/VNSE3. — confirmed
**Notify path:** `AT+QBLEGATTSNTFY=ff02,<len>` + raw data (`0x08006fd8`); `ff00`, `ff01`, `ff02`, `ff06` strings at `0x08006a44…`. — confirmed

**Command set (v158, dispatcher `0x08004fcc`):**

| Cmd | Function | Details / limits | Status |
|---|---|---|---|
| 0x02 | server type | 0..2, EEPROM `0x441` | confirmed |
| 0x03 | **RuntimeInfo** | 111 bytes, see §5 | confirmed |
| 0x04 | device info | text list, see §2 | confirmed |
| 0x05 | info block | 0x20 bytes | confirmed (exists) |
| 0x06 | factory reset | value **1** (`0x08007644`: overwrites EEPROM areas `0x3530`, `0x35b4` and more) and **2**; value 3 is only echoed | confirmed; exact scope per mode not fully evaluated |
| 0x08 | read Wi-Fi name | | confirmed |
| 0x09 | work mode | `0` (auto / self-consumption), `1` (manual + slot), `5` (economy, "AI" in the vendor app); slot 0..9 | confirmed |
| 0x0A | read schedule | 10 slots × 8 bytes (§6) | confirmed |
| 0x0B | set time | year u16 (−2000), month, day, hour, min, sec | confirmed |
| 0x0C / 0x0D | develop mode | magic `0A 0B 0C` | confirmed |
| 0x0E | work-mode auto change | cfg[0x70] | confirmed |
| 0x0F | **EPS / backup** | 0/1, reply = cfg[0] | confirmed (effect goes through a `0x1000xxxx` veneer, §9) |
| 0x10 | FC41D OTA | magic + 0/1 | confirmed |
| 0x11 / 0x12 / 0x13 / 0x14 | module version / EEPROM clear (magic) / error info (0x118 bytes) / BMS info (0x50 bytes) | | confirmed |
| 0x15 | **power class** | only **800** (`0x320`) and **2500** (`0x9c4`); class byte `0x1000713f`: 1 = 800 W, 0 = 2500 W, 2 = locked (request rejected) | confirmed |
| 0x16 | max charge power | u16 ≤ 2500 (`< 0x9c5`), EEPROM `0x202` | confirmed |
| 0x17 | max discharge power | u16 ≤ 2500; ≤ 800 with the 800 W class; EEPROM `0x204` | confirmed |
| 0x18 | CT type | value `< 12` (0..11) → cfg[0x72]; values **2** and **7** also set flags | confirmed (limit); **value → meter mapping unknown** |
| 0x19 | CT mode | 0/1 → cfg[0x71] | confirmed |
| 0x1A | CT readings | 18 bytes = 4 × i32 + u16 | confirmed |
| 0x1D | phase auto-detection | reply 1 | confirmed |
| 0x1B 0x1C 0x1E 0x1F 0x20 0x21 0x22 0x23 0x24 0x25 0x26 0x27 | URL/OTA, event log, config bytes, info active upgrade, parallel operation, meter IP, config, generator, VID, power batch | | confirmed (exist) |
| 0x28 | **local API + port** | u8 enable + u16 port (LE); cfg[0x7c], cfg[0x7d..7e] | confirmed |
| 0x50 / 0x51 | write / read VID, GID, XID | | confirmed (exist) |
| 0x53 | BLE advertising | `0x0A` persistent (EEPROM `0x36bd`), `0x0B` runtime only | confirmed (from v156) |
| 0x54 | **depth of discharge** | value **0** or **30…90**, stored as `100 − DoD`; 0 → 88 % | confirmed (from v156) |
| 0x59 | **LED** | u8 → byte `0x100070a1`, reply echoes | confirmed (from v158) |
| **absent** | 0x29 peak shaving, 0x41 surplus feed-in, 0x42 battery modules, 0x43, 0x52 / 0x3A OTA, 0x55 self-control offset, 0x5A / 0x5B | no branch in the dispatcher (the `case 0x29…0x4f` labels in v155 / v156 are empty jump-table entries) | confirmed |

## 5. RuntimeInfo (cmd 0x03), Control 158 — byte layout

Source: builder `0x08007230` (`BLE_Build_RuntimeInfo_HMG`) together with `0x08012584` (`State_Update_RuntimeStruct`), which fills the state structure `T = 0x200035ef`. Output buffer `0x20003a83`, length **0x6F = 111**. `p` = payload offset (frame byte − 4). `cfg` = configuration structure at `0x20002d07`.

| p | Type | Source (RAM) | Meaning | Status |
|---|---|---|---|---|
| 0 | u16 (from a float via `VectorFloatToUnsigned`) | float `0x200024e8` | backup / off-grid load (`offgrid_power`) | confirmed (source = local-API `offgrid_power`); **sign unclear** (unsigned conversion) |
| 2 | i16 | float `0x20002510` or `0x200024e8` (depends on flag `0x2000023b` and cfg[0]) | AC power (`ongrid_power`) | confirmed (source); meaning assumed |
| 4 | u8 | `0x100070d5` | inverter / operating state | value table **unknown** |
| 5 | u8 | `0x200007f2` | Wi-Fi connected flag | confirmed (same variable as `connect_flag` in cmd 0x08) |
| 6 | u8 | constant 1 | — | confirmed |
| 7 | u8 | `0x200014aa` | CT connected (`ct_state`) | confirmed |
| 9 | i16 | `SoC × capacity / 1000` | remaining energy | confirmed (formula); unit assumed (×10 Wh) |
| 11 | u8 | BMS structure `0x10007294`+6 | SoC | confirmed |
| 12 | u16 | `0x20002cd8+0x2a` | control / EMS version (158) | confirmed |
| 14 / 18 / 22 / 26 | u32 | `S2[0x1c]/10`, `S2[0x10]`, `S2[0x20]/10`, `S2[0x14]/10` (`S2 = 0x20002de7`) | energy today in / month in / today out / month out | assumed (same pattern as VNSD, including the unscaled month-in) |
| 30 | i32 | `S2[0xc]/100000` | unknown | unknown |
| 38 | u8 | cfg[1] | work mode (0 / 1 / 5; 3 local only) | confirmed (cmd 0x09 writes cfg[1]) |
| 39 | u8 | cfg[0x70] | auto-change flag (cmd 0x0E) | confirmed |
| 41 / 45 | u32 | `S2[4]/10`, `S2[8]/10` | total in / total out | assumed |
| 49 | u16 | cfg[0] | **backup / EPS on** | confirmed (cmd 0x0F) |
| 51, 53, 57, 61, 62, 63, 67 | mixed | cfg[0x66], cfg[0x68], cfg[0x6c], `T` fields, `S2` fields | unknown | unknown |
| 71 | u8 | `0x1000713f` | **power-class flag** (0 = 2500 W, 1 = 800 W, 2 = locked) | confirmed |
| 72 / 74 | u16 | floats `0x2000029c` / `0x20000298` | charge / discharge power limit (effective value, not the cfg value) | **assumed**; differs from VNSE3 (config value) |
| 76 | u8 | `0x200014a8` | CT type | assumed |
| 77 | u8 | `0x100070d4` | phase | assumed |
| 78 | u8 | cfg[0x71] | **CT mode** | confirmed (cmd 0x19) |
| 79 | u16 | BMS structure +0xc | BMS version | assumed |
| 81 | 13-byte ASCII | `0x200032a9` | radio module firmware (`fc_ver`) | confirmed |
| 96 / 97 | u8 | cfg[0x74] / cfg[0x76] | parallel "ready" / generator flag | confirmed |
| **101** | u8 | cfg[0x7c] | **local API on** | confirmed |
| **102** | u16 LE | cfg[0x7d] | **local API port** (other models: byte 105) | confirmed |
| 109 | u8 | `0x20003d51` (= BLE advertising flag, cmd 0x53) | **Bluetooth on** | confirmed |
| 110 | u8 | `100 − cfg2[1]` | **depth of discharge** | confirmed |
| other (8, 94, 95, 98–100, 104–108) | u8 | various | unknown (VID/GID status flags and the like) | unknown |

**Not in the RuntimeInfo:** battery power, grid power, self-control offset, LED state, MPPT, surplus flag.

## 6. Work-mode schedule (cmd 0x09 / 0x0A)

Set (`0x09`, mode 1): payload `[1][slot][startH][startM][endH][endM][days][power lo][power hi][enabled]`. Get (`0x0A`, `0x08007184`): 10 slots × 8 bytes `[startH][startM][endH][endM][days][power lo][power hi][enabled]`. Same layout as VNSA/VNSD. — confirmed (structure); sign convention of the power value (negative = charge, −1 = self-consumption) **not checked** in this firmware.
Work modes in the firmware: `0` Auto, `1` Manual, `3` Passive (local API / MQTT only), `5` AI / economy (strings "Auto / Manual / AI / Passive" in `0x0801ce44`).

## 7. Hardware scope

| Topic | Result | Status |
|---|---|---|
| MPPT / PV | no `mppt` string, no PV block in RuntimeInfo, device info without `mppt_v` ⇒ **AC coupled, no PV inputs**. (The local-API fields `pv_power` / `total_pv_energy` are filled from the CT array `0x20002c6c` — a naming leftover, no PV path.) | confirmed (absence); leftover assumed |
| Number of packs | one BMS data block (cmd 0x14), no pack/module report, no cmd 0x42 ⇒ **one pack** (capacity class via `HMG-25` / `HMG-50`); no `pack_id` loop as in the BMS of VNSA / VNSD | confirmed (no multi-pack path); meaning of the 0x50 bytes unknown |
| Country limits | `grid_stand` (grid standard) is set **only over MQTT** (`case 0x20` in `0x0800d8f8`, EEPROM `0x206`), not over BLE | confirmed |

## 8. Venus E v1 vs. v2

Not distinguishable from the Control firmware:
- Both report `type=HMG-50` (derived from the BMS capacity, not from a hardware revision).
- "hardware" in the shell version output (`0x0802c954`) is the power-class flag `0x1000713f` (0 / 1 / 2), not a v1/v2 marker.
- `hard_v` (MQTT info `cd=%d,hard_v=%d,boot_v=%d`) reads a u16 from `0x08001000` inside the image; the bytes there (`02 05 0d e0`) look like code — **not interpretable**.
- The archive lists "HMG-50" as "Venus E Gen 1/2" together; there are no separate images, and the release notes do not distinguish them.

## 9. Open points

- **Calls into `0x1000xxxx`:** veneers from `0x08001328` (`movw / movt r12 … bx r12`) jump to e.g. `0x10000c44`, `0x10006ea8`, `0x10006f04`, `0x10006f40`. According to the scatter table (`0x08033a10…`) `0x10000000…0x10007218` is RAM (CCM), partly initialised from flash **beyond the end of the image** (`0x0803db54` > `0x0803b800`). Where these calls actually go is **unresolved**. Affected: EPS switching (cmd 0x0F → `0x10006ea8`), parallel operation (`0x0800133c`), factory-reset paths (`0x10000c44`). Setting the configuration bytes in the dispatcher is confirmed, the effect behind it is not.
- The reset vector `0x08002ab1` points into the middle of a function (`AT+QIRD=…`); the image layout (header / bootloader offset) is not fully understood.
- CT type values 0..11 → which meter? Not resolved (the function with `choose_meter` / `g_ct_type` at `0x080037fc` lies in code Ghidra did not create).
- Meaning of the BMS info (cmd 0x14, 0x50 bytes), the `bms_ver` contradiction (§2), sources of p72 / p74.
- Sign of p0 (backup load) and of the battery flow cannot be confirmed without live data.
- Error info (0x13), event log (0x1C), parallel operation (0x20), generator (0x23): existence only.
- Not evaluated: BMS firmware (tags / trailer only), HMG-25 / HMG-1 Control (not in the archive).
- Ghidra recognises only part of the code in this image (code sits behind inline literal pools). The BLE dispatcher at `0x08004fcc` was undefined bytes and had to be created by hand; more hidden code is possible.

## 10. Standing checks for a new firmware

| Check | Result |
|---|---|
| Modbus registers | **not analysed**; a `vtask_modbus` task and "modbus" strings exist (probably the RS-485 meter link: `CT_Com_Send`, `CT_Loop_Read`); no register table looked for |
| BLE | §4 / §5 |
| Feed-in limit | **not analysed**; string `anti-feed` at `0x0802c360`; charge / discharge limits and power class: §4 |
| Update path | §3 |
| Cloud endpoints | MQTT topics `marstek_energy/<…>/device/<id>/ctrl`, `marstek_energy/<…>/App/<id>/ctrl`, `marstek/<…>/server/<id>/ctrl`, `marstek/<…>/device/<id>/debug/ctrl`; HTTP `…hamedata.com/ems/api/v1/getDevicesApply`, `…/ems/api/v2/setAcCoupleReporting`, `…/external-services/api/v1/schedulings/policies`; FC41D module OTA `http://www.hamedata.com/app/download/neng/HM_HIE_FC41D_remote_ota.rbl` |
| Pack capacity | one pack, no `pack_id` loop (§7); the device type derives from the BMS capacity (§2) |
| Re-check of non-functional registers | not applicable (no register map for this device yet) |

## 11. Version comparison Control 153 → 158.1

| Version | Changelog date | RuntimeInfo length | BLE commands | Note |
|---|---|---|---|---|
| 153 | 2025-08-25 | **104 bytes** (0x68) | 0x02…0x28 | no 0x53 / 0x54 / 0x59; builder structured differently, not compared field by field |
| 155 | 2025-10-27 | **109 bytes** (0x6D) | 0x02…0x28 | no 0x53 / 0x54 / 0x59 |
| 156 | 2026-07-31 | **111 bytes** (0x6F) | + 0x53, 0x54 | 53 stores, **identical to 158** |
| 158 | 2026-10-27 (build 2026-02-28) | **111 bytes** | + 0x59 (LED) | reference |
| 158.1 (beta) | — | **111 bytes** | as 158 | stores identical to 158 |

Consequences: the Bluetooth switch and the DoD command exist from v156, the LED command from v158. For 153 / 155 the layout statement is only assumed for p0…p78.

## 12. Consumer

The web interface `marstek-ble-control` (v1.3.17) uses this analysis for its Venus E v1/v2 view; it was **not tested on real hardware**. Open questions that a live capture (cmd 03 / 04 / 0A / 14 / 1A) would settle: signs and units of p0 / p2 / p72 / p74, the `bms_ver` contradiction, the effect of EPS and work mode 5.
