# Modbus Changes between Control v149 and v151 (Venus D)

> 🇩🇪 Deutsche Version: [VNSD_Modbus_Aenderungen_v149_v151_de.md](VNSD_Modbus_Aenderungen_v149_v151_de.md)

**Status:** 2026-11-30. Static analysis of Control firmware v149 and v151. **v149 was not measured on a device.**

## 1. Result

- **Only one register changes in the read table: 32102.** All 246 entries otherwise keep their numbers, types, scales and
  counts (only the RAM source addresses moved).
- `FC03_Read_Handler`, `Read_Serializer`, `Modbus_Dispatcher`, `RS485_FC03_ReadWrite_Handler` and
  `RS485_Modbus_MapReadRegister` are **instruction-identical** in v149 and v151 (addresses masked).
- Of the four known defects, v151 **fixes one** (the effect of the 32103 crash); three remain.

## 2. Known defects

| Problem | v149 | v151 | Details |
|---|---|---|---|
| Reading 32103 alone → no reply, session dead | present in the code | **fixed**: exception 02 | [32103](VNSD_FW_Bug_32103_Single_Read_No_Response.md) |
| 32101 battery current: negative values wrong (unsigned scaling) | wrong | **still wrong** | [Read serializer](VNSD_FW_Bug_Read_Serializer_Sign_2026-08-22.md) |
| 44002 / 44003 read 0 after a restart | present in the code | **unchanged** | [44002/44003](VNSD_FW_Bug_44002_44003_Readback_After_Restart.md) |
| Exception reply declares one byte too many (MBAP length; client waits for its timeout) | present | **unchanged** | [MBAP length](VNSD_FW_Bug_Exception_Frame_MBAP_Length_2026-09-20.md) |

The cause of the 32103 crash (unaligned float access in `Read_Serializer`) is still in the code. v151 merely no longer reaches
it through 32103 because the table entry was changed.

## 3. Register changes

| Register | v149 | v151 |
|---|---|---|
| 32102 | `float32` over 32102 and 32103 | `int16` on 32102 only, same value as 30001 |
| 32103 | second word of the float | in no entry → exception 02 |
| 47001 (`0xB799`) | – | new write register, classified as functionless, do not write |
| 45030 (`0xAFE6`) | – | new write case, classified as functionless, do not write |
| 46500 block | EEPROM from `0x36BF` | EEPROM from `0x3700` (since v150), classified as functionless |
| Writing 44002 / 44003 | upper limit 2500 W | upper limit 2500 W |

> **Block reads:** every block that contains 32103 (for example 32102–32104 or 32100–32109) is rejected **as a whole with
> exception 02** by v151. v149 answers it.

Table comparison: [descriptor diff v149.2 → v150](VNSD_Descriptor_Table_Diff_v1492_vs_v150.md),
[descriptor diff v150 → v151](VNSD_Descriptor_Table_Diff_v150_vs_v151.md),
[Control diff v149 → v149.2](../Control_FW/VNSD_Control_Diff_v149_v1492.md).

## 4. Connection drops

| | v149 | v151 |
|---|---|---|
| TCP keepalive (idle time) | 10,000 ms, not applied to the Modbus socket | 60,000 ms, also on port 502 |
| Cloud unreachable | no automatic reset in the HTTP client task of the Ethernet path | **full restart** after about 4 h 25 min, repeating |

- **Cloud watchdog:** with the cloud blocked, v151 restarts regularly and drops all Modbus connections. The inverter output is
  off during the restart, also in EPS mode. Afterwards 44002/44003 read 0 again. A local endpoint that accepts the uploads keeps
  the backlog small and prevents the restart. v150 instead reset the network chip about every 30 minutes. Details:
  [cloud watchdog v150/v151](../Control_FW/VNSD_Control_Cloud_Blocked_Watchdog_v150_v151.md).
- **Drops during a register scan** (observed on v150): cause open, see
  [network dropouts](VNSD_Network_Dropouts_During_Register_Scan_2026-09-20.md). Whether the changed keepalive helps was not tested.

## 5. Evidence and limits

- The 32103 crash has been measured on v150 only. For v149 it follows from identical code, an identical table entry
  (`float32`) and the unaligned source address (`0x20014E90` + 2).
- The write path (`Write_Handler`) was not compared completely case by case; the rows above rest on the version diffs and the
  check of the 44002/44003 and 46500 branches.
- Venus A and E3 are not covered here.
