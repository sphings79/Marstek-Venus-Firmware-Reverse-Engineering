# Zugriffsmatrix: Modbus, Cloud, MQTT, BLE, lokale API (Venus D, Control v151)

> 🇬🇧 English version: [VNSD_Value_Access_Matrix_v151.md](VNSD_Value_Access_Matrix_v151.md)

**Stand:** 2026-11-29. Statische Analyse von Control v151 (Dekompilat und Assembler-Listing). **Nicht am Gerät getestet.**
Per Skript aus einer gepflegten Tabelle erzeugt.

## 1. Ergebnis

- **Fast nichts ist BLE-exklusiv.** Praktisch jede BLE-Einstellung hat ein MQTT-Kommando. Ohne MQTT- bzw. Modbus-Gegenstück:
  WLAN-Zugangsdaten schreiben geht per BLE (`0x05`) oder Modbus (41500/41600), aber nicht per MQTT; VID/XID schreiben (`0x50`)
  und der BLE-OTA-Weg (`0x52`) gehen nur per BLE.
- **Die echte Lücke liegt zwischen Modbus und allem anderen.** Die Zeilen mit — in der Modbus-Spalte (Abschnitt 3) sind nicht
  per Modbus lesbar.
- Die lokale UDP-JSON-RPC-API schließt einen Teil der Lücke ohne Cloud (Zählerphasen, DoD schreiben, Zeitslots, Passive- und
  UPS-Modus). Netzbezug/-einspeisung liefert sie **nicht**: `total_grid_input_energy` / `total_grid_output_energy` sind die
  AC-Lade-/Entladezähler (wie Modbus 33000/33002), `total_load_energy` ist fest 0.

## 2. Lesehilfe

| Spalte | Bedeutung |
|---|---|
| Modbus | Register; — = kein Register zeigt auf die Variable. `34x00` = Pack x, Register 34000 + 100 × (x − 1) |
| Upload | Schlüssel des HTTP-Cloud-Uploads ([Schlüsseltabelle](VNSD_Cloud_Upload_Schluesseltabelle_v151_de.md)) |
| MQTT | Dezimale `cd`-Nummer des Kommandos, das den Wert liefert (`1: soh` = Schlüssel `soh` im Statusreport `cd=1`); `write n` = Kommando `cd=n` |
| BLE | Kommando-ID (hex). `03@n` = Byte-Offset n in den 167 Antwortbytes von `0x03`; `write xx` = Kommando, das den Wert setzt |
| Lokale API | UDP-JSON-RPC-Methode und Feld (Kurznamen: `ES` = `ES.GetStatus`, `ES mode` = `ES.GetMode`, `EM`, `Bat`, `PV`, `Wifi`, `BLE`, `Device`, `Marstek`) |

Methode: Die Modbus-Spalte wurde über die Variablenadresse gegen die Spalte `source_ptr_v151` der Register-Map abgeglichen und von
Hand geprüft (benachbarte Byte-Variablen erzeugen Fehltreffer). Cloud- und MQTT-Quellen stammen aus den Formatstrings und ihren
Argumenten; beim Statusreport `cd=1` wurden die Argumentplätze aus dem Assembler-Listing gelesen.

### Fallen im Statusreport `cd=1`

Die Schlüsselnamen beschreiben den Inhalt nicht: `inc_d` / `inc_m` enthalten das MQTT-Session-Flag und den Init-Status des
Ethernet-MQTT, `prc_c` / `prc_d` das Flag „Zählerdaten aktuell“ und den Zählertyp, `tra_a` / `tra_i` / `tra_o` die
Ethernet-Chipversion, das Flag der lokalen UDP-API und die letzte UDP-Empfangslänge. `inc_a`, `grd_y` und `vp` sind fest 0.

Mehrere Ghidra-Variablennamen führen in die Irre und stehen nur zum Wiederfinden da: `g_mpptActiveChannel` ist die Phasenposition
der Batterie, `g_ctMeterType` das Profil der Regelgeschwindigkeit, `g_modelCodeOverride` der UDP-Port des Zählers,
`g_capacityFactorPercent` der Regelanteil, `g_mpptIncomeValue*` Werte aus der Zählerantwort (der Parser `MPPT_ParseATResponse` wird
von `Meter_ParseUDPMeterInfo` aufgerufen), `g_workMode` die Geräteleistungsklasse.

## 3. Nicht per Modbus lesbar

Alle Zeilen aus Abschnitt 4 mit leerer Modbus-Spalte:

- **Batterie (Systemebene):** Gespeicherte Energie (SoC × Energie, berechnet); BMS-Entladetiefe; BMS-Schlaf-Flag; BMS-Ladeflag; BMS-Zwangsladeflag; Pack-Fehler-/Warnwörter (Systemebene).
- **Batteriepacks:** State of Health, Pack 1; Index der höchsten/niedrigsten Zelle; Fünfter NTC-Wert je Pack; Zweites MOS-Statusbyte; Lade-/Entladeleistung Pack 1.
- **Energiezähler:** Netzbezug: Tag/Monat/gesamt; Netzeinspeisung: Tag/Monat/gesamt; PV-Ertrag heute/Monat; Vier Zählerwerte des Meters (Ghidra-Name MpptIncomeValue*, Bedeutung ungeprüft).
- **AC, Netz, Temperaturen, Zustand:** Leistungsflusszustand; Ladeflag / Backup-Funktion / Netzfreigabe (Wechselrichter); Min./max. Leistungsgrenze des Wechselrichters; Flag „Sollwert begrenzt“; Leistungsvorgabe an den Wechselrichter; Fehler-Bitmaske Control; Warn-Bitmaske Control; Fehlerprotokoll; Ereignisprotokoll.
- **PV / MPPT:** MPPT-Zustand, PV-Fehler/-Zustand, Leistungsvorgabe, PE-Spannung; MPPT-Temperatur; MPPT-Sendewerte Spannung/Leistung.
- **Zähler (CT):** Zählerleistung je Phase und gesamt (Regeleingang); Zähler-Datenblock; Zählertyp; Zählerdaten gültig; Zählerdaten aktuell; Zähler-IP (ermittelt); Zähler-Seriennummer (gespeichert).
- **Einstellungen und Rücklesen:** UPS-Untermodus; Zeitslots 7–10; Geräteklasse 800/2200/2500; EPS-Reserve gerade aktiv; Entladegrenze (DoD 30–88 %); Peak Shaving Zustand/Leistung; Self-Control-Offset; Überschusseinspeisung (an / aktiv); Automatischer Moduswechsel; Phasenposition der Batterie (Parser-Schlüssel rechrg_seq); Zähler-Summenmodus (Parser-Schlüssel dchrg); Regelgeschwindigkeit 0–2 (Parser-Schlüssel ctrl_rate); UDP-Port des Zählers (Parser-Schlüssel shelly_port); Regelanteil 30–100 % (Parser-Schlüssel ctrl_ratio); Status Netzsynchronisation/Phasenerkennung; Parallelbetrieb; Generator-Flag (ohne Wirkung); LED; BLE-Advertising; Lokale API an/aus, Port; Cloud-Servertyp 0–4; Zähler-IP (Vorgabe, ohne Wirkung); Geräteuhr.
- **Netzwerk, Identität, Versionen, Diagnose:** BSSID des Access Points; Subnetzmaske / DNS; Ethernet-Link aktiv; Cloud-Geräte-ID; VID / XID / GID; Version des TLS-Zertifikats; Zustand Economy-Task; Sendezähler; Weiterer VNS-Zustand (18 Felder).

## 4. Vollständige Matrix

### 4.1 Batterie (Systemebene)

| Wert | Modbus | Upload | MQTT | BLE | Lokale API | Variable |
|---|---|---|---|---|---|---|
| Batteriespannung | 32100 | bv | 42 BMS(0): vol | 14 | — | `g_pgn1801InfoBatVolt` |
| Batteriestrom | 32101 | bi | 42 BMS(0): cur | 14 | — | `g_pgn1801InfoBatCurr` |
| Batterieleistung (berechnet U × I) | ≈ 30001 | pb | 1: bp | 03@140 | — | `g_pgn1801InfoBatVolt, g_pgn1801InfoBatCurr` |
| Ladestand | 32104 | sc | 1: cel_c; 42: soc | 03@11, 14 | Bat/ES/ES mode/Marstek: soc | `g_pgn1801InfoBatSoc` |
| Batterietemperatur | 32108, 35010 | — | — | 14 | Bat.GetStatus | `g_pgn1801InfoBatTemp` |
| Pack-Energie (Kapazität) | 32105 | — | 42: eng | 14, 03 | ES/Bat/Marstek: bat_cap | `g_pgn1802InfoBatEnergy` |
| Gespeicherte Energie (SoC × Energie, berechnet) | — | bp | 1: cel_p | 03@9, 14 | Bat.GetStatus | `berechnet` |
| Pack-Anzahl / Online-Maske | 32109, 32110 | sk | 1: pack; 42: num, mask | 03@119–120, 42 | — | `g_pgn1802InfoBatTotalNb, …OnlineMask` |
| Aktives Pack | 32111 | sk | 1: pack; 42: wok/idx | 03@121, 42 | — | `g_pgn1802InfoWorkBatIdx` |
| BMS-Entladetiefe | — | — | 42: dod | — | — | `g_pgn1802InfoDischrgDod` |
| BMS-Schlaf-Flag | — | — | 42: key; 14: b_slf | 14 | — | `g_pgn1802InfoKeySleepy` |
| Ladespannungsgrenze | 35110 | — | 42: c_vol; 14: b_chv | 14 | — | `g_pgn1803InfoChrgVolt` |
| Lade-/Entladestromgrenze | 32106, 32107 | ci, ri | 42: c_cur, d_cur | 14 | — | `g_pgn1803InfoChrgCurr, …DischrgCurr` |
| BMS-Ladeflag | — | — | 42: flag; 14: b_chf | 14 | Bat.GetStatus: charg_flag | `g_pgn1803InfoChrgFlag` |
| BMS-Zwangsladeflag | — | sk | 1: pack; 42: force | 03@132 | — | `g_pgn1803InfoForceChrg` |
| Pack-Fehler-/Warnwörter (Systemebene) | — | — | 42: err1, err2; 14: b_err, b_war | 14 | — | `g_pgn1804InfoBatErr1/2, …Warn1` |
| BMS-Sperrflag | 32112 | im | 1: lk; 42: lck | — | — | `g_pgn1804InfoLockFlag` |
| BMS-Werkstest-Flag | 30109, 32113 | — | 42: fat | — | — | `g_pgn1804InfoFactoryTest` |
| BMS-Selbsttest | 30214 | — | 14: self_check | 14 | — | `g_pgn1007InfoSelfCheck` |

### 4.2 Batteriepacks

| Wert | Modbus | Upload | MQTT | BLE | Lokale API | Variable |
|---|---|---|---|---|---|---|
| State of Health, Pack 1 | — | soh | 1: soh; 14: b_soh | 14 | — | `g_bmsPack0Soh` |
| SoC je Pack | 34x02 | — | 42: socN | 42 | — | `g_bmsPackNSoc` |
| Spannung, Strom, Grenzen je Pack | 34x00, 34x01 (Grenzen: —) | — | 42 BMS(n): vol, cur, c_vol, c_cur, d_cur | — | — | `Pack-Datensätze` |
| Zyklen je Pack | 34x03 | — | — | 14 (Pack 1) | — | `Pack-Datensätze` |
| Zellspannungen je Pack | 34x18–34x33 | — | 42 BMS(n): b_vol | 14 (Pack 1) | — | `Pack-Zellfelder` |
| Höchste/niedrigste Zellspannung | 34x05, 34x06 | vc | 42: max_v, min_v | — | — | `g_bmsCellStatN…Voltage` |
| Index der höchsten/niedrigsten Zelle | — (berechenbar) | vc | — | — | — | `g_bmsCellStatN…CellIdx` |
| NTC-Temperaturen 1–4 | 34x13–34x16 | tc | 42: temp | 14 | — | `g_bmsPackNNtcTemp1..4` |
| Fünfter NTC-Wert je Pack | — | — | 42: tempN | 42 | — | `g_bmsPackNNtcTemp5` |
| MOS-Statusbyte | 34x04 | — | 42: mos; 14: mos | 14 | — | `g_bmsPackNMosFlag` |
| Zweites MOS-Statusbyte | — | — | 42: stateN | 42 | — | `g_bmsPackNMosFlag2` |
| Fehler-/Warnwörter je Pack | 34x07–34x09 | eb, sk | 1: eb (Pack 1) | — | — | `g_bmsPackNErr1/2` |
| BMS-Version je Pack | 34x10 | sk | 41: bms_ver | — | — | `g_bmsPackNBmsVer` |
| Lade-/Entladeleistung Pack 1 | — | bt_p | — | — | — | `g_bmsPack0ChargePower, …DischargePower` |

### 4.3 Energiezähler

| Wert | Modbus | Upload | MQTT | BLE | Lokale API | Variable |
|---|---|---|---|---|---|---|
| AC-Ladeenergie gesamt/Monat/Tag | 33000, 33008, 33004 | to, em, ed | 1: tot_i, ele_m, ele_d | 03@41, @18, @14 | ES: total_grid_input_energy (nur gesamt) | `g_total/month/dayChargeEnergyWh` |
| AC-Entladeenergie gesamt/Monat/Tag | 33002, 33010, 33006 | td, gm, gd | 1: tot_o, grd_m, grd_d | 03@45, @26, @22 | ES: total_grid_output_energy (nur gesamt) | `g_total/month/dayDischargeEnergyWh` |
| Netzbezug: Tag/Monat/gesamt | — | bkd | — | — | — | `g_energyCat3…Wh` |
| Netzeinspeisung: Tag/Monat/gesamt | — | bke | — | — | — | `g_energyCat4…Wh` |
| PV-Ertrag heute/Monat | — | pv | 1: pv; 45: capd, capm | 03@124, @128 | — | `g_mpptPvDayCap10Wh, …MonCap10Wh` |
| PV-Ertrag Jahr | 37021/37022 (ungeprüft) | — | 45: capy | — | ES: total_pv_energy | `g_mpptPvYearCap10Wh` |
| Vier Zählerwerte des Meters (Ghidra-Name MpptIncomeValue*, Bedeutung ungeprüft) | — | ce | — | — | EM/ES mode: input_energy (A1+A2), output_energy (B1+B2) | `g_mpptIncomeValueA1/A2/B1/B2` |

### 4.4 AC, Netz, Temperaturen, Zustand

| Wert | Modbus | Upload | MQTT | BLE | Lokale API | Variable |
|---|---|---|---|---|---|---|
| AC-Leistung netzseitig | 30006, 32202, 37004 | go | 1: grd_o; 19: get_power | 03@2, 1A | ES/ES mode: ongrid_power | `g_gridSamplePowerW` |
| Off-Grid-Leistung | 30007, 32302 | gp | 1: grd_f, gp (negiert) | 03@0 | ES: offgrid_power | `g_offGridSamplePowerW` |
| Netzspannung/-frequenz | 32200, 32204 | gv, gf | 65: g_vol, g_grp; 6: grd_v, grd_f | 0D | — | `g_gridVoltage_0p1V, g_gridFrequency_0p1Hz` |
| Off-Grid-Spannung | 32300 | — | 65: g_fvol | — | — | `g_offGridVoltage_0p1V` |
| Batterieseitige Spannung/Leistung des Wechselrichters | 30000, 30001 | — | 65: g_bvol, g_bpw | — | — | `g_batSampleVoltage_0p1V, g_batSamplePowerW` |
| Innen-/Kühlkörpertemperatur | 35000, 35001 | t1, t2 | 6: temp_1, temp_2 | 0D | — | `g_envTemp_0p1C, g_radiatorTemp_0p1C` |
| Wechselrichterzustand | 35100 | gt | 1: grd_t; 65: g_st | 03@4 | — | `g_invState` |
| Leistungsflusszustand | — | bs | 1: cel_s | 03@8 | Marstek: bat_state | `BatteryParams_PowerFlowState_Get()` |
| Ladeflag / Backup-Funktion / Netzfreigabe (Wechselrichter) | — | — | 65: g_flag, g_bau, g_per | — | — | `g_chargeFlag, g_backupFunctionEnable, g_gridPermit` |
| Min./max. Leistungsgrenze des Wechselrichters | — | — | 65: g_minpw, g_maxpw | — | — | `g_minPowerLimit, g_maxPowerLimit` |
| Flag „Sollwert begrenzt“ | — | — | 1: lf | 03@161 | — | `g_invPowerSetpointClampedFlag` |
| Leistungsvorgabe an den Wechselrichter | — | pw, im | 50: vns pow | — | — | `g_canInvPowerCmdW` |
| Fehlerwörter Wechselrichter | 36100–36103 | e1 | 1: ei; 65: g_err1, g_err2 | — | — | `g_errorCode1, g_errorCode2` |
| Warnwort Wechselrichter | 36000 (am D immer 0) | — | 65: g_war | — | — | `g_warnCode` |
| Fehler-Bitmaske Control | — | ea | 1: err_t | 03@153 | — | `g_errCodeBitmask` |
| Warn-Bitmaske Control | — | et | 1: err_a | 03@157 | — | `g_warnCodeBitmask` |
| Fehlerprotokoll | — | — | 13 | 13 | — | `g_displayErrorLog` |
| Ereignisprotokoll | — | — | 21 | 1C | — | `g_systemEventLog` |

### 4.5 PV / MPPT

| Wert | Modbus | Upload | MQTT | BLE | Lokale API | Variable |
|---|---|---|---|---|---|---|
| PV-Spannung/-Strom/-Leistung, Eingänge 1–4 | 30020–30027, 30037–30040 | pv | 1: pv1–pv4 (nur Leistung); 45 | 03@107–118 (Leistung, vorhanden) | PV.GetStatus | `g_mpptPv1..4Vol/Cur/Pow` |
| MPPT Batterieseite Spannung/Strom, Basisspannung | 30028, 30029, 30036 | — | 45: batv, batc, basev | — | — | `g_mpptBatVol, g_mpptBatCur, g_mpptBaseVol` |
| MPPT-Zustand, PV-Fehler/-Zustand, Leistungsvorgabe, PE-Spannung | — | — | 45: state, pve, pvs, pow, pev | — | — | `g_mpptState, g_mpptPvErr, g_mpptPvState, g_mpptCmdPower, g_mpptPeVol` |
| MPPT-Fehler/-Warnung | 37023, 37024 | me, ma | 1: em; 45: err | — | — | `g_mpptError, g_mpptWarning` |
| MPPT-Temperatur | — | — | 45: war oder temp (Reihenfolge ungeprüft) | — | — | `g_mpptTemp` |
| MPPT-Sendewerte Spannung/Leistung | — | im | 50: mppt vol, pow | — | — | `g_mpptVoltage_0p1V, g_mpptPowerW` |

### 4.6 Zähler (CT)

| Wert | Modbus | Upload | MQTT | BLE | Lokale API | Variable |
|---|---|---|---|---|---|---|
| Zählerleistung je Phase und gesamt (Regeleingang) | — | cp | 19: get_power | 1A | EM/ES mode: a_power, b_power, c_power, total_power | `g_ctPowerCh1..3, g_ctPowerNow` |
| Zähler-Datenblock | — | — | 19 meter_data | — | — | `g_meterPowerL1W..L3W, g_meterTotalPowerW` |
| Zählertyp | — | ty, cy | 1: ct_t, prc_d; write 18 meter= | 03@76; write 18 | — | `g_meterSourceType` |
| Zählerdaten gültig | — | ct | 1: gct_s | 03@7 | EM: ct_state | `g_meterDataValidFlag` |
| Zählerdaten aktuell | — | mt | 1: prc_c; 19: err_flag | — | — | `g_meterDataFreshFlag` |
| Zähler-IP (ermittelt) | — | — | 26: ct_connect_ip | 5B | — | `g_meterResolvedIpStr` |
| Zähler-Seriennummer (gespeichert) | — | — | — | 5B | — | `g_deviceSerialNumber` |

### 4.7 Einstellungen und Rücklesen

| Wert | Modbus | Upload | MQTT | BLE | Lokale API | Variable |
|---|---|---|---|---|---|---|
| Arbeitsmodus | 43000 (manuell/auto/AI) | wm | 1: wor_m; write 2 | 03@38; write 09 | ES.GetMode / ES.SetMode | `g_userWorkMode` |
| UPS-Untermodus | — | — | — | — | ES mode: mode=UPS; write ES.SetMode | `g_workModeUpsSubFlag` |
| Zeitslots 1–6 | 43100–43129 | — | 1: tim_0–tim_5; write 3 | 0A; write 09 | write ES.SetMode | `g_touSlot0..5` |
| Zeitslots 7–10 | — | — | 1: tim_6–tim_9; write 3 | 0A; write 09 | write ES.SetMode | `g_touSlot6..8, g_aiSchedule9` |
| Max. Lade-/Entladeleistung | 44002, 44003 | mc, md | 1: mcp_w, mdp_w; write 16, 17 | 03@72, @74; write 16, 17 | — | `g_maxChargePowerW, g_maxDischargePowerW` |
| Geräteklasse 800/2200/2500 | — | sv | 1: set_v; write 15 | 03@71; write 15 | write Set.Ver | `g_workMode` |
| EPS/Backup an/aus | 41200 (invertiert) | bu | 1: bac_u; write 11 | 03@49; write 0F | write ES.SetMode (UPS) | `g_epsReserveEnable` |
| EPS-Reserve gerade aktiv | — | — | 1: df | — | — | `g_epsReserveActiveFlag` |
| Entladegrenze (DoD 30–88 %) | — | ds | 1: dod; write 56 | 03@149; write 54 | write DOD.SET | `g_dischargeCutoffSocRaw` |
| Peak Shaving Zustand/Leistung | — | p_sta, p_pow | 1: peak_status, peak_power; write 63 | 03@164–165; write 29 | — | `g_powerClampConfig` |
| Self-Control-Offset | — | — | 1: bl_p; write 57 | 03@150; write 55 | — | `g_ctPowerOffsetW` |
| Überschusseinspeisung (an / aktiv) | — | fu | 1: fu; write 43 | 03@133–134; write 41 | — | `g_surplusFeedInEnable, …Enabled` |
| Automatischer Moduswechsel | — | — | 1: cts_m; write 8 | 03@39; write 0E | — | `g_workModeAutoChangeEnable` |
| Phasenposition der Batterie (Parser-Schlüssel rechrg_seq) | — | ph | 1: phase_t; write 18 rechrg_seq= | 03@77; write 1E | — | `g_mpptActiveChannel` |
| Zähler-Summenmodus (Parser-Schlüssel dchrg) | — | — | 1: dchrg_t; write 18 dchrg= | 03@78; write 19 | — | `g_mpptSumChannelsEnable` |
| Regelgeschwindigkeit 0–2 (Parser-Schlüssel ctrl_rate) | — | — | 1: ctrl_r; write 18 ctrl_rate= | 03@95; write 22 | — | `g_ctMeterType` |
| UDP-Port des Zählers (Parser-Schlüssel shelly_port) | — | — | 1: shelly_p; write 18 shelly_port= | 03@98–99; write 25 | — | `g_modelCodeOverride` |
| Regelanteil 30–100 % (Parser-Schlüssel ctrl_ratio) | — | — | 1: c_ratio; write 18 ctrl_ratio= | 03@100; write 26 | — | `g_capacityFactorPercent` |
| Status Netzsynchronisation/Phasenerkennung | — | — | 1: seq_s; start 18 seq_check | 03@94; start 1D | — | `g_gridSyncStatusCode` |
| Parallelbetrieb | — | — | 1: par; write 23 | 03@96; write 20 | — | `g_parallelMachineMode` |
| Generator-Flag (ohne Wirkung) | — | — | 1: gen; write 25 | 03@97; write 23 | — | `g_generatorEnable` |
| LED | — | — | 1: led; write 59 | 03@152; write 59 | write Led.Ctrl | `g_selLedEnable` |
| BLE-Advertising | — | bl | 1: bl; write 55 | 03@148; write 53 | write Ble.Adv | `g_bleSdvEnable` |
| Lokale API an/aus, Port | — | ap | 1: api, port; write 30 | 03@101, @105; write 28 | — | `g_localApiEnable, g_localApiPort` |
| Cloud-Servertyp 0–4 | — | — | 1: htt_p; write 12 | 03@62; write 02 | — | `g_httpCloudServerType` |
| Zähler-IP (Vorgabe, ohne Wirkung) | — | — | write 24 | 21 | — | `g_meterIpAddrStr` |
| Geräteuhr | — | dt | 4 (lesen / schreiben) | write 0B | — | `RTC` |
| Modbus-Slave-Adresse | 41100, 37000 | — | 6: 485_a | 0D | — | `g_modbusAddr` |

### 4.8 Netzwerk, Identität, Versionen, Diagnose

| Wert | Modbus | Upload | MQTT | BLE | Lokale API | Variable |
|---|---|---|---|---|---|---|
| WLAN-SSID (verbunden) | 41500 ist die gespeicherte SSID, bedingt | — | 1: wifi_n | 08 | Wifi: ssid; Device: wifi_name | `g_wifiConnectedSsid` |
| WLAN-Zugangsdaten setzen | 41500, 41600 (schreiben) | — | — | write 05 | — | `g_wifiSsid, g_wifiPassword` |
| BSSID des Access Points | — | — | — | — | Wifi/Device: wifi_mac | `g_wifiConnectedBssid` |
| WLAN-Signalstärke | 30303 | ws | 1: wif_s | 03@61 | Wifi: rssi | `g_wifiRssi` |
| IP / Gateway | 30400, 30402 | ip | 26: dev_net_info | 24, 5B | Wifi: sta_ip, sta_gate | `g_localIpAddr_*, g_gatewayAddr_*` |
| Subnetzmaske / DNS | — | — | 26: dev_net_info | 24 | Wifi: sta_mask, sta_dns | `g_subnetMask_*, g_dns1Addr_*` |
| Ethernet-Link aktiv | — | nt | 1: net | 03@102 | — | `g_ethLinkActive` |
| BLE-Verbindungszustand | 30301 | bt | 1: ble | — | BLE.GetStatus: state | `g_bleConnState` |
| BLE-MAC / Gerätekennung | 30304–30309 | sn | — | 04 | Device/BLE: ble_mac | `g_bleMacDeviceIdStr` |
| Cloud-Geräte-ID | — | di | — | 04 | — | `g_deviceUniqueIdStr` |
| Gerätetyp (Text/Code) | 31000 (Modelltext) | — | 1: dev_n | 04, 03@12 | Device: device, ver | `g_deviceTypeStr, g_deviceTypeCode` |
| VID / XID / GID | — | — | 31, 64 | 51; write 50 | — | `g_mqttVidStr, XID-Konfiguration` |
| Versionen EMS/BMS/MPPT/Funkmodul | 30200–30205, 30350 | dn, bm, iv, mv | 1: bms_v, inv_v, mppt; 10; 41 | 04, 11, 03 | Device: ver | `Versionsvariablen` |
| Version des TLS-Zertifikats | — | — | 6: ssl | — | — | `g_tlsCertVersion` |
| Zustand Cloud-/MQTT-Verbindung | 30302 (nur verbunden) | mq, ms | 1: id, inc_d, inc_m | 03@51, @135–139 | — | `Verbindungsflags` |
| Diagnose lokale API/UDP, Ethernet-Chipversion | 45605 (Chipversion) | up, im | 1: udp, tra_a, tra_i, tra_o | — | — | `g_apiConnState, g_localApiUdpEnable, g_ch395UdpLastRecvLen, CH395CMDGetVer()` |
| Zustand Economy-Task | — | as | 1: as | — | — | `g_httpEconomyTaskState` |
| Sendezähler | — | im | 50: time | — | — | `g_invSetpointSendCount, g_mpptSendCount` |
| VNS-Arbeitsmodus | 30010 | — | 66 debug=2: wm | — | — | `g_vnsInvWorkMode` |
| Weiterer VNS-Zustand (18 Felder) | — | — | 66 debug=2: sl_f … a_set | — | — | `g_vnsInv*` |

## 5. Offen

- `hd` im Upload: Quelle nicht gefunden.
- Bedeutung und Einheit der vier Zählerwerte (`ce`).
- Reihenfolge von `war` / `temp` in `cd=45` gegenüber den Variablennamen.
- BLE-Byte-Offsets nur für `0x03`; andere Antworten sind nur mit der Kommando-ID genannt.
- Reine Quittungen (`ret=`) und die OTA-Statusstrings sind nicht aufgeführt.
- Control 147–150 sowie Venus A / E3 wurden nicht geprüft.
