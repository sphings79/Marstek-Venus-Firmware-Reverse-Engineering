# Control-FW v401 (Venus E3) — Vollanalyse (Port aus v151)

> 🇬🇧 English version: [VNSE3_Control_FW_v401_Full_Analysis.md](VNSE3_Control_FW_v401_Full_Analysis.md)

**Stand:** abgeschlossen 2026-11-29. Das Image wurde durch Portierung der fertigen v151-Analyse untersucht und der Port gegen den v401-Code verifiziert; alle 7 Prüf-Gates bestehen (siehe §3). v401 ist **funktional fast identisch zu v151** — eine gezielte Verhaltensänderung plus einige additive Cloud-/RPC-Funktionen.
**Binary:** `401_control_VNSE3-0_ems_app_0401_1109_175500.bin` (Archiv `Marstek FW Archiv/firmwares/VNSE3-0/Control/401/`)
**Hersteller-Changelog (maschinell übersetzt):** „Block all reset operations that may be caused by network issues; for use in Ukraine only.“ (Alle Reset-Vorgänge blockieren, die durch Netzwerkprobleme verursacht werden können; nur für die Nutzung in der Ukraine.)
**Portquelle:** Venus E3 Control v151, siehe [VNSE3_Control_FW_v151_Full_Analysis.md](VNSE3_Control_FW_v151_Full_Analysis.md). Alles, was v401 mit v151 teilt (Verhältnis zur Venus D, RAM-Layout, Modbus-/BLE-/MQTT-/Cloud-Basis, Pack-Behandlung, EEPROM-Karte, Sicherheitshinweise), ist dort dokumentiert und wird hier **nicht wiederholt**.
**Unterschiede v151 → v401:** [VNSE3_Control_Diff_v151_v401_de.md](VNSE3_Control_Diff_v151_v401_de.md) — das Hauptergebnis dieser Analyse, mit vollständigem Funktionsbefund.
**Ghidra:** `/VNSE3/Control/Control_401_VNSE3-0_ems_app_0401_1109_175500` (Projekt `Marstek_Venus`)
**Dekompilat:** privater Arbeitsexport (nicht Teil dieses Repos): 1935 Funktionen, 0 Dekompilierfehler, plus ein 7-teiliges Flash-Listing und `globals_and_registers.txt` (2605 benannte RAM-/Peripherie-Symbole), gleicher Aufbau wie bei v151.

---

## 0. Zusammenfassung

- **Kernbefund — das Changelog-Verhalten ist bestätigt, und es ist eine echte Codeentfernung, kein Flag und keine Regionsprüfung.** Zwei Watchdog-Pfade, die das Gerät nach anhaltenden Netzwerkproblemen neu starten oder auf Werkseinstellungen zurücksetzen konnten, wurden verändert:
  1. `HTTP_ClientTask_Dispatcher` — der Block, der nach **0x3840 Ticks (14.400, laufend neu scharfgestellt) ohne Netzwerkverbindung** `System_Reboot()` aufgerufen hat, ist **vollständig entfernt**, samt Schutzbedingungen und dem Timer `g_httpNoLinkRebootTick`. Der Code geht jetzt direkt von den Zeitsync-Prüfungen zu `Meter_DisconnectWatchdog_Check()` über — es bleibt kein Reboot-Pfad in dieser Funktion.
  2. `Quectel_MQTT_Session_StateMachine` — der MQTT-/SSL-Staleness-Watchdog (1800 s / 0x708 ohne SSL-Reload-Aktivität) schließt weiterhin die MQTT-Verbindung und setzt das Modem zurück (`Quectel_Modem_HardwareReset_Handler(0)`, unverändert), aber der zusätzliche Aufruf von **`Factory_Reset(3, ...)`**, den v151 unmittelbar vor diesem Reset noch machte, ist **entfernt**.
- **Es gibt nirgends eine Regions-/Länder-Sperre im Firmware-Code.** Das Dekompilat jeder neuen/geänderten Funktion wurde auf eine Länder-/Regions-/Locale-Prüfung durchsucht; keine gefunden. Das „nur für die Ukraine" im Changelog ist eine Einschränkung auf Release-/Vertriebsebene, keine Firmware-Logik — jedes Gerät, das mit diesem Image geflasht wird, erhält das Kein-Reboot-Verhalten, unabhängig von der Region.
- **Ein neuer, unabhängiger, nutzer-/cloud-ausgelöster Befehl kam ebenfalls hinzu**: MQTT-JSON-RPC-Fall `0x14` lässt einen authentifizierten Client explizit `System_Reboot()`, einen Schreibvorgang auf ein Wechselrichter-Flag-Register oder eine Konfigurationsanwendung anfordern. Das ist ein expliziter Fernbefehl, kein automatischer Netzwerkausfall-Trigger, und ebenfalls nicht regionsgebunden.
- **Alles andere ist additive Telemetrie oder ein Fehlalarm des Vergleichswerkzeugs** — neue/zusätzliche JSON-Felder auf bestehenden Cloud-/MQTT-Antworten, sowie mehrere Funktionen, die nur die Adresse gewechselt haben, weil neuer Code vor ihnen in derselben Übersetzungseinheit eingefügt wurde. Die vollständige Funktionsaufschlüsselung, einschließlich des einen Pipeline-Defekts, der bei dieser Untersuchung gefunden und behoben wurde (eine 3-Wege-Funktionsverschmelzung, die zunächst `MQTT_BuildErrorResponse` falsch zuordnete), steht im Diff-Dokument.
- **Dauerprüfungen (Modbus-Register, BLE, AC-Einspeisegrenze 2500 W, BLE-OTA, Cloud-Endpunkte, Pack-Kapazität, Neuprüfung nicht funktionaler Register): unverändert**, siehe den Prüflisten-Abschnitt des Diff-Dokuments für die Belege je Punkt.

## 1. Binary-Fingerabdruck

| | E3 401 | E3 151 (Referenz) |
|---|---|---|
| Größe | 382.976 B (0x5D800) | 378.880 B (0x5C800) |
| SHA-256 | `22028cf0548780441495e4f891152ea20313f8f782c4dbd4c61d482a24669445` | `a2f566ebdf3f94a5b2b171e071bd65237d0cd0ae68035dab5fc34734cf250148` |
| Linkadresse | **0x08004800** (gleiche Basis wie v151) | 0x08004800–0x08060FFF |
| MCU / Toolchain | Nations **N32G45x** (Cortex-M4F), Keil ARMCC | gleich |
| Versionswort @ 0x08010000 | 0x191 (401 dezimal) | 0x97 (151) |
| Gerätefamilie | VNSE3-0 (Venus E 3.0) | gleich |
| Funktionen in Ghidra | 1935 | 1927 |
| Gebündeltes OTA-Release | Micro v119 (unverändert, separat analysiert), kein BMS in diesem Bundle | — |

Basisnachweis wie bei v151: Die Vektortabelle löst genauso bei 0x08004800 auf; Scatter-Tabelle, String- und Funktionspointer lösen
auf dieser Basis auf. Byte-Anker-Vergleich gegen v151 (maskierte Pointer/BL-Offsets): 255 gematchte Blöcke, 95,94 % der Ziel-Bytes
gematcht — passt zur Changelog-Beschreibung einer kleinen, gezielten Änderung statt eines Neubaus.

## 2. Was sich zu v151 unterscheidet

Vollständige Details mit Adressen, Dekompilat-Belegen und Klassifikation: [VNSE3_Control_Diff_v151_v401_de.md](VNSE3_Control_Diff_v151_v401_de.md).

- **2 zentrale Verhaltensänderungen** (die oben beschriebenen Reboot-/Reset-Watchdog-Entfernungen).
- **1 unabhängige bestätigte Änderung** (`Meter_DisconnectWatchdog_Check` erhält eine zusätzliche Staleness-Bedingung auf ein „Reserve-Modus"-Byte; in beiden Versionen kein Reboot-/Reset-Aufruf in dieser Funktion).
- **9 neue additive Funktionen** (neue MQTT-JSON-RPC-Fälle samt Antwort-Baufunktionen/Helfern, ein neuer Debug-Shell-Befehl).
- **~15 additive Telemetrie-Paare** (bestehende Funktionen, nur zusätzliche JSON-/Energiezähler-Felder).
- **6 Fehlalarme** (Artefakte des Vergleichswerkzeugs: verschobene, aber identische String-Pointer, Dekompiler-Variablennamen-Unterschiede, oder Adressverschiebungen ohne Logikänderung).
- **1 bei dieser Analyse gefundener und behobener Pipeline-Defekt** (kein Firmware-Verhalten — siehe §3).
- Von den 1935 Zielfunktionen sind genau 8 mehr als die 1927 von v151, vollständig durch die oben genannten neuen/aufgeteilten Funktionen erklärt.

## 3. Bearbeitungsstand in Ghidra

- Import über Headless-Analyse, Port aus v151 über Byte-Anker-Paarung: alle 1927 Quellfunktionen gepaart (0 unzuordenbar), 1906 identisch, 21 teilweise. Mechanischer Port (Layout/Segmente/Signaturen/Referenzen/RAM-Namenssync) angewendet, danach P0b-Strukturbereinigung (Sprungtabellen, Disassemblierungslücken, Verbindung verwaister Befehle), Gate-4-RAM-Global-Benennung (933 → 0) und programmweite Aufruf-Ziel-Neuverifikation (P3, alle 1927 Paare — nicht nur die Teilmenge der teilweisen/unzuordenbaren Paare).
- **Gefundener und behobener Pipeline-Defekt**: Der Byte-Anker-Matcher hatte `MQTT_BuildErrorResponse`@0x0801df50 (v151) einer Zieladresse zugeordnet, die Ghidras Auto-Analyse aus **drei** getrennten Funktionen zu einer verschmolzen hatte. Das Aufteilen des verschmolzenen Funktionskörpers (`CreateFunctionCmd` an den beiden internen Einsprungpunkten) stellte die drei realen Funktionen wieder her: die reale, unveränderte `MQTT_BuildErrorResponse` (jetzt bei 0x0801e27c, bestätigt byte-für-byte äquivalent zu v151 — sie hat sich nur verschoben, weil neuer Code vor ihr eingefügt wurde), und zwei echte, nur in v401 vorhandene Funktionen (`MQTT_BuildEnergyDataResponse`, `MQTT_BuildErrorInfoResponse`). Nachvollziehbarer Korrekturdatensatz zusammen mit den Paarungsdaten aufbewahrt. Das betraf nur die Benennung, keinen Verhaltensbefund.
- Alle 7 Prüf-Gates bestehen oder sind für diese Gerätefamilie nicht anwendbar (Gate 6, die Task-Tabellen-Prüfung, braucht ein Symbol, das diese D/E3-Familie nicht hat — wie schon bei der v151-Basis). Gate 1 (undefinierte Bytes / verwaiste Befehle): 0 verwaiste Läufe; 5.149 B über 54 Läufe wurden einzeln inspiziert und als echte Nicht-Code-Daten klassifiziert (Strings, Literalpool-Pointer, zwei strukturierte Deskriptor-/Datensatztabellen, Compiler-Alignment-Füllung), statt sie als falschen Code zu erzwingen — nach der für diesen Durchlauf festgelegten Gate-1-Definition als bestanden gewertet, auch wenn nicht buchstäblich null wie bei der v151-Basis (als möglicher künftiger Feinschliff-Punkt vermerkt, hier nicht erforderlich).
- Export: 1935 dekompilierte Funktionen, 0 Fehler, 7-teiliges Flash-Listing, `globals_and_registers.txt` (2605 Symbole).

## 4. Dauerprüfungen

Alles unverändert gegenüber v151 außer dem oben genannten Kernbefund: Modbus-Register (struktureller Nachweis über die programmweite identische Aufruf-Ziel-Kette der Dispatcher-/Handler-/Sende-/Empfangsfunktionen, die den Zustand jedes Registers bestimmen — nicht Register für Register durchgegangen), BLE (`BLE_App_Command_Dispatcher`, nur Dekompiler-Namens-Unterschied), AC-Einspeisegrenze (2500 W, byteidentisch), BLE-OTA-Pfad (byteidentisches `Quectel_OTA_StartUpdate_AndReboot`), Cloud-Endpunkte/Domains (`strings`-Diff beider Binaries: 0 Unterschiede), Pack-Kapazität (kein BMS in diesem OTA-Bundle, daher gilt die BMS-seitige Grenze hier nicht; die eigene Pack-Dispatch-Logik der Control unverändert). Belege je Punkt und der eine explizite Scope-Kompromiss (Register-Neuprüfung strukturell, nicht einzeln durchgegangen): [VNSE3_Control_Diff_v151_v401_de.md](VNSE3_Control_Diff_v151_v401_de.md), „Prüfliste".

## 5. Offene Punkte und Grenzen

- Genaue Feldsemantik der drei neuen Helfer (`Cloud_Report_FillEnergyScaledFields`, `Cloud_Report_FillErrorCodesHex`, `Schedule_FindActiveTimeWindow`, `Cloud_Report_FillSystemConfigFlags`) ist mittlere Sicherheit bei der genauen Bedeutung, hohe Sicherheit bei der allgemeinen Rolle.
- Die 394 für die Neuprüfung markierten Modbus-Register (FUNCTIONLESS/CONDITIONAL/NO_OP/UNKNOWN) wurden strukturell validiert (identische Dispatch-/Handler-Kette im gesamten Programm) statt einzeln durchgegangen; eine unentdeckte Änderung an einem einzelnen Register wird für unplausibel gehalten, aber nicht einzeln ausgeschlossen.
- Die 5.149 B Flash-Bytes von Gate 1 sind durch Inspektion als echte Daten klassifiziert, aber nicht in der Ghidra-Datenbank typisiert (weiterhin als `Undefined` angezeigt), anders als der buchstäbliche Nullzustand von v151 — ein möglicher künftiger Feinschliff-Punkt, hier nicht versucht, um keine falschen Struktur-Layouts für zwei Datensatztabellen zu raten.
- Ob andere offizielle v401-Images (anderer Gerätefamilien) dieselben zwei Watchdog-Entfernungen tragen, wurde nicht geprüft — diese Analyse deckt nur das VNSE3-0-Control-Image ab.
- Nicht Teil dieses Dokuments: Vergleich von v401 mit einer älteren Version als v151 (siehe die v151-Analyse und ihre eigene Diff-Kette für diese Historie).
