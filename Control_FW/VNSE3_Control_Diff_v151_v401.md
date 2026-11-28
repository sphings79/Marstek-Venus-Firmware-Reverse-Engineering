# Diff Table Control v151 → v401 (Venus E3)

> 🇩🇪 Deutsche Version: [VNSE3_Control_Diff_v151_v401_de.md](VNSE3_Control_Diff_v151_v401_de.md)

**As of:** 2026-11-29. Both images with the correct base 0x08004800 in Ghidra, fully named. Addresses: v151 → v401.
Byte-anchor pairing over all 1927 v151 functions (0 unmapped): 1906 identical, 21 partial. A whole-program call-target
re-verification (not just the partial/unmapped subset) found exactly **10 functions with any call-target difference and 0
elsewhere** — this table is complete for "changed functions", not a sample. v151 has 1927 functions, v401 has 1935
(the +8 are new/split functions, listed below). One of the 21 "partial" pairs was a pipeline mis-pairing (a 3-way
function-merge defect in auto-analysis, not a real behavior change once corrected — see "Pipeline defect" below).
**Main documentation:** [VNSE3_Control_FW_v151_Full_Analysis.md](VNSE3_Control_FW_v151_Full_Analysis.md) ·
[VNSE3_Control_FW_v401_Full_Analysis.md](VNSE3_Control_FW_v401_Full_Analysis.md)
**Vendor changelog (machine-translated):** "Block all reset operations that may be caused by network issues; for use in
Ukraine only." Only one changelog item for this release; it maps onto the two functions in §1 below. The "Ukraine only"
wording is addressed separately in §4 (region-gate check) — no code equivalent was found.

## Verification checklist (standing checks)

| # | Question | Result |
|---|---|---|
| 1 | Modbus registers | Unchanged. No register-path function (`Modbus_Dispatcher`, `FC03_Read_Handler`, `Read_Serializer`, `Write_Handler`) appears in the 10-function changed list; all four are confirmed byte-identical pairs. 394 registers flagged FUNCTIONLESS/CONDITIONAL/NO_OP/UNKNOWN for recheck were validated structurally via this identical dispatch chain rather than walked register-by-register (explicit scope compromise, see item 8). |
| 2 | BLE | Unchanged. `BLE_App_Command_Dispatcher`@0x0800c0e4 (same address in both versions): diff of the decompiles shows only decompiler variable-naming differences, 0 logic difference. |
| 3 | AC feed-in limit (2500 W) | Unchanged. `Config_LoadOrInit_DeviceSettings` diffed around every `2500` occurrence: 0 lines differ. |
| 4 | Firmware update / BLE-OTA | Unchanged. `Quectel_OTA_StartUpdate_AndReboot` (same address in both versions): byte-for-byte identical decompile. |
| 5 | Cloud endpoints | Unchanged. `strings` diff of both raw binaries for cloud-host/MQTT patterns: 0 differences; same-address cloud/HTTP dispatcher functions not in the 10-function changed list. |
| 6 | Pack capacity | Not applicable to this release: no BMS image is part of this OTA bundle (Micro-only alongside Control). On the Control side, `Protocol_AA_CommandDispatch` (address shifted only due to unrelated earlier insertions) is unchanged after stripping decompiler variable names. |
| 7 | Diff table | This file. |
| 8 | Recheck of non-functional registers | Covered under item 1: the dispatch/handler/sender/receiver chain that determines every register's dead/alive reason is unchanged, so no register's status changed in v401. Not walked register-by-register — an explicit scope compromise, not an oversight. |

## Changelog → Code (Venus E3, v151 → v401)

| Changelog item | Code finding |
|---|---|
| "Block all reset operations that may be caused by network issues; for use in Ukraine only." | Two concrete, targeted code removals (not a flag or region check — see §4): **1.** `HTTP_ClientTask_Dispatcher`'s block that called `System_Reboot()` after 0x3840 ticks (14,400, continuously re-armed) with no network link is deleted entirely, guard conditions and the `g_httpNoLinkRebootTick` timer included. **2.** `Quectel_MQTT_Session_StateMachine`'s MQTT/SSL staleness watchdog no longer calls `Factory_Reset(3, ...)` before its (unchanged) modem hardware reset. |

## 1. Core behavioral changes (reset-disable)

| Function | v151 addr | v401 addr | Description |
|---|---|---|---|
| `HTTP_ClientTask_Dispatcher` | 0x0801979c | 0x080197b0 | The "no network link for 0x3840 ticks (14,400, continuously re-armed while link is up or job state is progressing) → `System_Reboot()`" watchdog block, including its guard conditions and the `g_httpNoLinkRebootTick` timer, is **deleted entirely**. Code now goes straight from the time-sync-flag checks to `Meter_DisconnectWatchdog_Check()`. No reboot path remains in this function. |
| `Quectel_MQTT_Session_StateMachine` | 0x08012118 | 0x0801211c | MQTT/SSL staleness watchdog (after 1800 s / 0x708 of no SSL-reload activity) still resets the SSL-reload-cert flag, closes the MQTT connection, logs an event, and calls `Quectel_Modem_HardwareReset_Handler(0)` — **unchanged**. The additional `Factory_Reset(3, ...)` call v151 made right before that hardware reset (gated by `if (*oldStep == 0)`) is **removed** in v401. Modem hardware reset still happens; factory reset no longer does. |

## 2. Unrelated confirmed change (not reset/region related)

| Function | v151 addr | v401 addr | Description |
|---|---|---|---|
| `Meter_DisconnectWatchdog_Check` | 0x0801adc8 | 0x0801ad98 | Instruction-similarity ratio 0.956. Logic equivalent; the staleness-flag condition gained an extra OR-term comparing a cached "reserve mode" byte against its previous value (sets the meter-stale flag also on a mode change, not only on elapsed time). No reboot/reset call in this function in either version. Looks like an unrelated meter-staleness bugfix, not part of the changelog's behavior. |

## 3. New MQTT JSON-RPC functionality (additive, user/cloud-triggered — unrelated to the watchdog removal)

| Function | v151 addr | v401 addr | Description |
|---|---|---|---|
| `MQTT_JSON_RPC_Dispatcher` | 0x0801e658 | 0x0801eaa8 | New RPC case `0x14`: an authenticated cloud/app client can explicitly request `System_Reboot()` (sub-type 1), `Inverter_Set_Flag_Reg_0x05(0)` (sub-type 2), or `Config_Apply_SingleReg('\x04')` (sub-type 3). Also new case `0x13` (`MQTT_BuildSysInfoResponse`) and case `0x15` (`MQTT_BuildEnergyDataResponse`). This is an explicit, user/app-initiated command, not an automatic network-failure trigger, and is not gated by any region/country check. |
| `MQTT_BuildEnergyDataResponse` | — (new) | 0x0801e00c | New response builder: day/month/total charge+discharge energy fields, via new helper `Cloud_Report_FillEnergyScaledFields`. No v151 equivalent. Found during the pipeline-defect investigation (§6) — the address was initially mis-paired to the unrelated, unchanged `MQTT_BuildErrorResponse`. |
| `MQTT_BuildErrorInfoResponse` | — (new) | 0x0801e170 | New response builder: EMS_ERR/BMS_ERR/INV_ERR/MPPT_ERR hex-string error-code object, via new helper `Cloud_Report_FillErrorCodesHex`, called from dispatcher case `0x12`. No v151 equivalent. Medium confidence on exact field semantics, high confidence on role. |
| `MQTT_BuildErrorResponse` | 0x0801df50 | 0x0801e27c | Confirmed byte-for-byte equivalent logic to v151 (same 8-parameter signature, same `cJSON_CreateInt("code",...)` / `cJSON_CreateString("message",...)` / `cJSON_CreateInt("data",...)` triple, same `"Err data"` log tag, same `if (message != NULL)` guard). It only moved address because v401 inserted the two new response builders above and the new RPC cases ahead of it in the same compilation unit. See §6 — this pairing was wrong until corrected during this analysis. |

## 4. Additive telemetry (new/extra JSON fields on existing responses; no behavior change)

All of the following were decompiled or call-diffed and found to only gain extra telemetry/energy-counter JSON fields, or
(for `CH395_Socket_HandleStatusEvents`) a visibility-only status flag with no consumer-side trigger. None contain a
reboot/reset/region-gate call; grepped for those keywords with no hits.

| Function | Change |
|---|---|
| `MQTT_BuildBatteryDataResponse` | extra battery telemetry fields |
| `MQTT_BuildEsModeDataResponse` | extra ES-mode telemetry fields |
| `MQTT_BuildEsDataResponse` | extra ES telemetry fields |
| `Cloud_Report_FillBatteryData` | extra battery fields |
| `Cloud_Report_FillOperatingMode` | extra operating-mode fields |
| `Cloud_Report_FillGridData` | extra grid fields |
| `MQTT_ParseRpcParams` | trivial change (supports the new RPC cases above) |
| `CH395_Socket_HandleStatusEvents` | new trailing block sets/clears `g_modbus_tcp_connected` (cross-referenced against the new `ShellCmd_show_modbus_tcp_connected` debug command) — visibility only, nothing reads it to trigger an action |
| `Grid_PowerSync_StateMachine` | additive, no reboot/reset/region keyword found |
| `EventLog_Record_DisplayError` | additive, no reboot/reset/region keyword found |
| `EventLog_DisplayError_LoadAndValidate` | additive, no reboot/reset/region keyword found (also appears in the whole-program call-target list) |
| `ShellCmd_get_ver` | additive, no reboot/reset/region keyword found |
| `MQTT_BuildSysInfoResponse` | new (RPC case `0x13`) |
| `Cloud_Report_FillEnergyScaledFields` | new helper, used by `MQTT_BuildEnergyDataResponse` |
| `Cloud_Report_FillErrorCodesHex` | new helper, used by `MQTT_BuildErrorInfoResponse` |
| `Schedule_FindActiveTimeWindow` | new/renamed function, role-named during this analysis |
| `Cloud_Report_FillSystemConfigFlags` | new/renamed function, role-named during this analysis |
| `ShellCmd_show_modbus_tcp_connected` | new debug shell command, reads `g_modbus_tcp_connected` |

Confidence note: these were classified by decompiling/call-diffing and keyword-grepping for reboot/reset/region terms, not
line-by-line exhaustively for every one.

## 5. False positives (comparison tooling flagged a difference; confirmed no real change)

| Function | v151 addr | v401 addr | Why it was flagged | Why it's a false positive |
|---|---|---|---|---|
| `Log_WarnCode0xE8` | 0x08034fa4 | 0x08035b34 | instruction-similarity ratio 0.92–0.97 | relocated-but-textually-identical string pointer only |
| `Quectel_HTTP_Config_SSLCtxId` | 0x080102bc | 0x080102bc | instruction-similarity ratio 0.92–0.97 | relocated-but-textually-identical string pointer only |
| `SMR_TIC_SelfUse_PowerController` | 0x08008520 | 0x08008520 | instruction-similarity ratio 0.92–0.97 | relocated-but-textually-identical string pointer only |
| `CAN_Update_Init` | 0x08029f9c | 0x0802aad8 | instruction-similarity ratio 0.92–0.97 | harmless codegen difference in a mutually-exclusive if/elif/elif/else string-copy chain — identical behavior, one extra/fewer call-looking instruction disassembled |
| `BLE_App_Command_Dispatcher` | 0x0800c0e4 | 0x0800c0e4 | caught during the standing-checklist review | decompiler-variable-naming difference only between two independent decompilation runs — same address, same body, no logic diff |
| `Protocol_AA_CommandDispatch` | 0x08031d04 | 0x08032894 | caught during the standing-checklist review | address shift only (unrelated code inserted earlier in the compilation unit); sole textual diff after stripping decompiler temp-variable names is `'\0'` vs `0` for the same assignment — same value, different literal rendering |

## 6. Pipeline defect found and fixed during this analysis (recorded for completeness)

Pair source `MQTT_BuildErrorResponse`@0x0801df50 was initially mis-paired by the byte-anchor matcher to a target address that
turned out to be a genuinely new, unrelated function. Root cause: a 3-way function-merge defect in Ghidra's auto-analysis —
three real functions had been merged into one Function object; the matcher simply paired the one Function object it found
by the old name. Fixed by splitting the merged body into the three real functions and renaming each correctly (see §3). This
affects naming only, not the behavioral finding — `MQTT_BuildErrorResponse` itself (now correctly at 0x0801e27c) is confirmed
unchanged from v151.

## 7. Region/country-gate check

Every newly-added/changed function's decompilation was searched for a country/region/locale check (string or numeric
compare). **None found anywhere.** No "Ukraine" string, no locale byte, no new config field resembling a country code.
Conclusion: there is no in-firmware region lock in this image. The "for use in Ukraine only" changelog wording is a
release/distribution-level restriction, not firmware logic — the binary itself runs the no-reboot-on-network-loss behavior
on any device flashed with it, regardless of region.

## Only in v401 (8 new functions)

`MQTT_BuildEnergyDataResponse` (0x0801e00c), `MQTT_BuildErrorInfoResponse` (0x0801e170), `MQTT_BuildSysInfoResponse`,
`Cloud_Report_FillEnergyScaledFields`, `Cloud_Report_FillErrorCodesHex`, `Schedule_FindActiveTimeWindow`,
`Cloud_Report_FillSystemConfigFlags`, `ShellCmd_show_modbus_tcp_connected`. v151 has no function that is missing in v401.

## Counts summary

- Core behavioral changes (reset-disable): **2**
- Ukraine-region-related: **0** (no in-code region check exists at all)
- New additive functions: **9** (the `MQTT_JSON_RPC_Dispatcher` change itself plus 8 new functions)
- Additive-telemetry pairs (existing functions, extra fields only): **~15**
- Unrelated confirmed change: **1** (`Meter_DisconnectWatchdog_Check`)
- False positives: **6**
- Pipeline defect found and fixed (naming only, no behavior change once corrected): **1**

## Open items

- Exact field semantics of the three new helper functions in §3/§4 are medium confidence; general role is high confidence.
- The 394 registers flagged for recheck were validated structurally (identical dispatch chain), not walked one by one — see checklist item 8.
- Whether other device families' v401-line images carry the same two watchdog removals was not checked — this comparison covers the VNSE3-0 Control image only.
- The BMS-side consumer of this release does not exist in this OTA bundle (Micro-only alongside Control), so pack-capacity and BMS-side reset behavior are out of scope here.
