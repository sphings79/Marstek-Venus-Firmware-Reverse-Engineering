# Control FW v401 (Venus E3) — Full Analysis (port from v151)

> 🇩🇪 Deutsche Version: [VNSE3_Control_FW_v401_Vollanalyse_de.md](VNSE3_Control_FW_v401_Vollanalyse_de.md)

**Status:** completed 2026-11-29. The image was analysed by porting the finished v151 analysis and verifying the port against the v401 code; all 7 verification gates pass (see §3). v401 is **functionally almost identical to v151** — one targeted behavioral change plus a handful of additive cloud/RPC features.
**Binary:** `401_control_VNSE3-0_ems_app_0401_1109_175500.bin` (archive `Marstek FW Archiv/firmwares/VNSE3-0/Control/401/`)
**Vendor changelog (machine-translated):** "Block all reset operations that may be caused by network issues; for use in Ukraine only."
**Port source:** Venus E3 Control v151, see [VNSE3_Control_FW_v151_Full_Analysis.md](VNSE3_Control_FW_v151_Full_Analysis.md). Everything v401 shares with v151 (relationship to Venus D, RAM layout, Modbus, BLE/MQTT/cloud baseline, pack handling, EEPROM map, security notes) is documented there and is **not repeated** here.
**Differences v151 → v401:** [VNSE3_Control_Diff_v151_v401.md](VNSE3_Control_Diff_v151_v401.md) — the main deliverable of this analysis, with full function-level evidence.
**Ghidra:** `/VNSE3/Control/Control_401_VNSE3-0_ems_app_0401_1109_175500` (project `Marstek_Venus`)
**Decompilation:** private working export (not part of this repository): 1935 functions, 0 decompilation failures, plus a 7-chunk flash listing and `globals_and_registers.txt` (2605 named RAM/peripheral symbols), same layout style as for v151.

---

## 0. Summary

- **Core finding — the changelog's behavior is confirmed, and it is a real code removal, not a flag or region check.** Two watchdog paths that could reboot or factory-reset the device after sustained network problems have been edited:
  1. `HTTP_ClientTask_Dispatcher` — the block that called `System_Reboot()` after the HTTP/cloud client had seen **no network link for 0x3840 ticks (14,400, continuously re-armed)** is **deleted entirely**, guard conditions and its `g_httpNoLinkRebootTick` timer included. Execution now goes straight from the time-sync checks to `Meter_DisconnectWatchdog_Check()` — no reboot path remains in this function.
  2. `Quectel_MQTT_Session_StateMachine` — the MQTT/SSL staleness watchdog (1800 s / 0x708 of no SSL-reload activity) still closes the MQTT connection and resets the modem (`Quectel_Modem_HardwareReset_Handler(0)`, unchanged), but the extra **`Factory_Reset(3, ...)`** call v151 made right before that reset is **removed**.
- **No in-firmware region/country gate exists anywhere.** Every new/changed function's decompilation was searched for a country/region/locale check; none was found. The changelog's "for use in Ukraine only" is a release/distribution-level restriction, not firmware logic — any device flashed with this image gets the no-reboot behavior, regardless of region.
- **A new, unrelated, user/cloud-triggered command was also added**: MQTT JSON-RPC case `0x14` lets an authenticated client explicitly request `System_Reboot()`, an inverter flag-register write, or a config apply. This is an explicit remote command, not an automatic network-failure trigger, and is not gated by region either.
- **Everything else is additive telemetry or false positives of the comparison tooling** — new/extra JSON fields on existing cloud/MQTT responses, and several functions that only shifted address because the new code was inserted ahead of them in the same compilation unit. Full function-level breakdown, including the one pipeline defect found and fixed while investigating this (a 3-way function-merge that initially mis-paired `MQTT_BuildErrorResponse`), is in the diff document.
- **Standing FW-diff checklist (Modbus registers, BLE, AC feed-in limit 2500 W, BLE-OTA, cloud endpoints, pack capacity, non-functional-register recheck): unchanged**, see the diff document's checklist section for the per-item evidence.

## 1. Binary fingerprint

| | E3 401 | E3 151 (reference) |
|---|---|---|
| Size | 382,976 B (0x5D800) | 378,880 B (0x5C800) |
| SHA-256 | `22028cf0548780441495e4f891152ea20313f8f782c4dbd4c61d482a24669445` | `a2f566ebdf3f94a5b2b171e071bd65237d0cd0ae68035dab5fc34734cf250148` |
| Link address | **0x08004800** (same base as v151) | 0x08004800–0x08060FFF |
| MCU / toolchain | Nations **N32G45x** (Cortex-M4F), Keil ARMCC | same |
| Version word @ 0x08010000 | 0x191 (401 decimal) | 0x97 (151) |
| Device family | VNSE3-0 (Venus E 3.0) | same |
| Functions in Ghidra | 1935 | 1927 |
| Bundled OTA release | Micro v119 (unchanged, analysed separately), no BMS in this bundle | — |

Base proof as for v151: the vector table resolves at 0x08004800 the same way; scatter table, string and function pointers resolve
at this base. Byte-anchor comparison against v151 (masking pointers/BL offsets): 255 matched blocks, 95.94 % of target bytes matched —
consistent with the changelog describing a small, targeted change rather than a rebuild.

## 2. What differs from v151

Full detail with addresses, decompiled evidence and classification: [VNSE3_Control_Diff_v151_v401.md](VNSE3_Control_Diff_v151_v401.md).

- **2 core behavioral changes** (the reset/reboot watchdog removals described above).
- **1 unrelated confirmed change** (`Meter_DisconnectWatchdog_Check` gains an extra staleness condition on a "reserve mode" byte; no reboot/reset call in this function in either version).
- **9 new additive functions** (new MQTT JSON-RPC cases and their response builders/helpers, a new debug shell command).
- **~15 additive-telemetry pairs** (existing functions, extra JSON/energy-counter fields only).
- **6 false positives** (comparison-tooling artifacts: relocated-but-identical string pointers, decompiler variable-naming differences, or address shifts with no logic change).
- **1 pipeline defect found and fixed during this analysis** (not a firmware behavior — see §3).
- Of the 1935 target functions, exactly 8 more than v151's 1927, fully accounted for by the new/split functions above.

## 3. Processing status in Ghidra

- Import via headless analysis, port from v151 via byte-anchor pairing: 1927 source functions all paired (0 unmapped), 1906 identical, 21 partial. Mechanical port (layout/segments/signatures/refs/RAM-name-sync) applied, then P0b structural cleanup (switch tables, disassembly gaps, orphan attachment), gate-4 RAM-global naming (933 → 0), and whole-program call-target re-verification (P3, all 1927 pairs — not just the partial/unmapped subset).
- **Pipeline defect found and fixed**: the byte-anchor matcher had paired `MQTT_BuildErrorResponse`@0x0801df50 (v151) to a target address that Ghidra's auto-analysis had merged from **three** separate functions into one. Splitting the merged body (`CreateFunctionCmd` at the two internal entry points) recovered the three real functions: the real, unchanged `MQTT_BuildErrorResponse` (now at 0x0801e27c, confirmed byte-for-byte equivalent to v151 — it only moved because new code was inserted ahead of it), and two genuinely new v401-only functions (`MQTT_BuildEnergyDataResponse`, `MQTT_BuildErrorInfoResponse`). Traceable correction record kept alongside the pairing data. This affected naming only, not any behavioral finding.
- All 7 verification gates pass or are not applicable to this device family (gate 6, task-table check, needs a symbol this D/E3 family does not have — same as the v151 baseline). Gate 1 (undefined bytes / orphan instructions): 0 orphan runs; 5,149 B across 54 runs were individually inspected and classified as genuine non-code data (strings, literal-pool pointers, two structured descriptor/record tables, compiler alignment padding) rather than forced into fake code — treated as a pass under this tick's explicit gate-1 definition, though not literally zero the way the v151 baseline is (flagged as a possible future polish item, not required here).
- Export: 1935 decompiled functions, 0 failures, 7-chunk flash listing, `globals_and_registers.txt` (2605 symbols).

## 4. Standing checks

All unchanged against v151 except the core finding above: Modbus registers (structural proof via the whole-program identical call-target chain for the dispatcher/handler/sender/receiver functions that determine every register's status — not walked register-by-register), BLE (`BLE_App_Command_Dispatcher`, decompiler-naming-only diff), AC feed-in limit (2500 W, byte-identical), BLE-OTA path (byte-identical `Quectel_OTA_StartUpdate_AndReboot`), cloud endpoints/domains (`strings`-diff of both binaries: 0 differences), pack capacity (no BMS in this OTA bundle, so the BMS-side bound does not apply; the Control's own pack-dispatch logic unchanged). Per-item evidence and the one explicit scope compromise (register recheck done structurally, not entry-by-entry): [VNSE3_Control_Diff_v151_v401.md](VNSE3_Control_Diff_v151_v401.md), "Verification checklist".

## 5. Open points and limits

- Exact field semantics of the three new helpers (`Cloud_Report_FillEnergyScaledFields`, `Cloud_Report_FillErrorCodesHex`, `Schedule_FindActiveTimeWindow`, `Cloud_Report_FillSystemConfigFlags`) are medium confidence on precise meaning, high confidence on general role.
- The 394 Modbus registers flagged FUNCTIONLESS/CONDITIONAL/NO_OP/UNKNOWN for recheck were validated structurally (identical dispatch/handler chain across the whole program) rather than walked one by one; an undetected per-register change is considered implausible but not individually excluded.
- Gate 1's 5,149 B of flash bytes are classified as genuine data by inspection but not type-applied in the Ghidra database (still shown as `Undefined`), unlike v151's literal-zero state — a possible future polish item, not attempted here to avoid guessing exact struct layouts for two record tables.
- Whether other official v401-line images (other device families) carry the same two watchdog removals was not checked — this analysis covers the VNSE3-0 Control image only.
- Not part of this document: comparison of v401 with anything earlier than v151 (see the v151 analysis and its own diff chain for that history).
