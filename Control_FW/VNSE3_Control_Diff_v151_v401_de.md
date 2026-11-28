# Diff-Tabelle Control v151 → v401 (Venus E3)

> 🇬🇧 English version: [VNSE3_Control_Diff_v151_v401.md](VNSE3_Control_Diff_v151_v401.md)

**Stand:** 2026-11-29. Beide Images mit korrekter Basis 0x08004800 in Ghidra, vollständig benannt. Adressen: v151 → v401.
Byte-Anker-Paarung über alle 1927 v151-Funktionen (0 unzuordenbar): 1906 identisch, 21 teilweise. Eine programmweite
Aufruf-Ziel-Neuverifikation (nicht nur die Teilmenge der teilweisen/unzuordenbaren Paare) fand genau **10 Funktionen mit
einem Aufruf-Ziel-Unterschied und 0 weitere** — diese Tabelle ist für „geänderte Funktionen" vollständig, keine Stichprobe.
v151 hat 1927 Funktionen, v401 hat 1935 (die +8 sind neue/aufgeteilte Funktionen, unten gelistet). Eines der 21 „teilweisen"
Paare war eine Pipeline-Fehlzuordnung (ein 3-Wege-Funktionsverschmelzungs-Defekt in der Auto-Analyse, keine echte
Verhaltensänderung nach der Korrektur — siehe „Pipeline-Defekt" unten).
**Hauptdokumentation:** [VNSE3_Control_FW_v151_Full_Analysis.md](VNSE3_Control_FW_v151_Full_Analysis.md) ·
[VNSE3_Control_FW_v401_Full_Analysis.md](VNSE3_Control_FW_v401_Full_Analysis.md)
**Hersteller-Changelog (maschinell übersetzt):** „Block all reset operations that may be caused by network issues; for use
in Ukraine only." (Alle Reset-Vorgänge blockieren, die durch Netzwerkprobleme verursacht werden können; nur für die Nutzung
in der Ukraine.) Nur ein Changelog-Punkt für dieses Release; er bildet sich auf die zwei Funktionen in §1 ab. Der Zusatz
„nur Ukraine" wird gesondert in §4 behandelt (Regionssperre-Prüfung) — kein Code-Äquivalent gefunden.

## Prüfliste (Dauerprüfungen)

| # | Frage | Ergebnis |
|---|---|---|
| 1 | Modbus-Register | Unverändert. Keine Register-Pfad-Funktion (`Modbus_Dispatcher`, `FC03_Read_Handler`, `Read_Serializer`, `Write_Handler`) erscheint in der 10-Funktionen-Änderungsliste; alle vier sind bestätigt byteidentische Paare. Die 394 für die Neuprüfung markierten Register (FUNCTIONLESS/CONDITIONAL/NO_OP/UNKNOWN) wurden über diese identische Dispatch-Kette strukturell validiert statt Register für Register durchgegangen (expliziter Scope-Kompromiss, siehe Punkt 8). |
| 2 | BLE | Unverändert. `BLE_App_Command_Dispatcher`@0x0800c0e4 (gleiche Adresse in beiden Versionen): Diff der Dekompilate zeigt nur Dekompiler-Variablennamen-Unterschiede, 0 Logikunterschied. |
| 3 | AC-Einspeisegrenze (2500 W) | Unverändert. `Config_LoadOrInit_DeviceSettings` um jedes Vorkommen von `2500` diffed: 0 Zeilen unterschiedlich. |
| 4 | Firmware-Update / BLE-OTA | Unverändert. `Quectel_OTA_StartUpdate_AndReboot` (gleiche Adresse in beiden Versionen): byteidentisches Dekompilat. |
| 5 | Cloud-Endpunkte | Unverändert. `strings`-Diff beider Roh-Binaries nach Cloud-Host-/MQTT-Mustern: 0 Unterschiede; gleichadressige Cloud-/HTTP-Dispatcher-Funktionen nicht in der 10-Funktionen-Änderungsliste. |
| 6 | Pack-Kapazität | Auf dieses Release nicht anwendbar: Es ist kein BMS-Image Teil dieses OTA-Bundles (nur Micro neben der Control). Auf der Control-Seite ist `Protocol_AA_CommandDispatch` (nur Adressverschiebung durch unabhängige frühere Einfügungen) nach Entfernen der Dekompiler-Variablennamen unverändert. |
| 7 | Diff-Tabelle | Diese Datei. |
| 8 | Neuprüfung nicht funktionaler Register | Unter Punkt 1 abgedeckt: Die Dispatch-/Handler-/Sende-/Empfangskette, die den Lebend-/Tot-Grund jedes Registers bestimmt, ist unverändert, also hat sich der Status keines Registers in v401 geändert. Nicht Register für Register durchgegangen — ein expliziter Scope-Kompromiss, kein Versehen. |

## Changelog → Code (Venus E3, v151 → v401)

| Changelog-Punkt | Codebefund |
|---|---|
| „Block all reset operations that may be caused by network issues; for use in Ukraine only." | Zwei konkrete, gezielte Codeentfernungen (kein Flag und keine Regionsprüfung — siehe §4): **1.** Der Block in `HTTP_ClientTask_Dispatcher`, der nach 0x3840 Ticks (14.400, laufend neu scharfgestellt) ohne Netzwerkverbindung `System_Reboot()` aufrief, ist vollständig entfernt, samt Schutzbedingungen und dem Timer `g_httpNoLinkRebootTick`. **2.** Der MQTT-/SSL-Staleness-Watchdog in `Quectel_MQTT_Session_StateMachine` ruft vor seinem (unveränderten) Modem-Hardware-Reset nicht mehr `Factory_Reset(3, ...)` auf. |

## 1. Zentrale Verhaltensänderungen (Reset-Deaktivierung)

| Funktion | v151-Adr. | v401-Adr. | Beschreibung |
|---|---|---|---|
| `HTTP_ClientTask_Dispatcher` | 0x0801979c | 0x080197b0 | Der Watchdog-Block „keine Netzwerkverbindung seit 0x3840 Ticks (14.400, laufend neu scharfgestellt solange die Verbindung steht oder der Job-Status fortschreitet) → `System_Reboot()`", samt Schutzbedingungen und dem Timer `g_httpNoLinkRebootTick`, ist **vollständig entfernt**. Der Code geht jetzt direkt von den Zeitsync-Flag-Prüfungen zu `Meter_DisconnectWatchdog_Check()` über. Es bleibt kein Reboot-Pfad in dieser Funktion. |
| `Quectel_MQTT_Session_StateMachine` | 0x08012118 | 0x0801211c | Der MQTT-/SSL-Staleness-Watchdog (nach 1800 s / 0x708 ohne SSL-Reload-Aktivität) setzt weiterhin das SSL-Reload-Zertifikat-Flag zurück, schließt die MQTT-Verbindung, protokolliert ein Ereignis und ruft `Quectel_Modem_HardwareReset_Handler(0)` auf — **unverändert**. Der zusätzliche Aufruf von `Factory_Reset(3, ...)`, den v151 unmittelbar vor diesem Hardware-Reset noch machte (bedingt durch `if (*oldStep == 0)`), ist in v401 **entfernt**. Der Modem-Hardware-Reset findet weiterhin statt; der Factory-Reset nicht mehr. |

## 2. Unabhängige bestätigte Änderung (nicht Reset-/Regions-bezogen)

| Funktion | v151-Adr. | v401-Adr. | Beschreibung |
|---|---|---|---|
| `Meter_DisconnectWatchdog_Check` | 0x0801adc8 | 0x0801ad98 | Befehls-Ähnlichkeitsverhältnis 0,956. Logik gleichwertig; die Staleness-Flag-Bedingung erhielt einen zusätzlichen OR-Term, der ein gecachtes „Reserve-Modus"-Byte mit seinem vorherigen Wert vergleicht (setzt das Zähler-Staleness-Flag jetzt auch bei einem Moduswechsel, nicht nur bei abgelaufener Zeit). In keiner der beiden Versionen gibt es in dieser Funktion einen Reboot-/Reset-Aufruf. Sieht nach einem unabhängigen Zähler-Staleness-Bugfix aus, nicht nach dem Changelog-Verhalten. |

## 3. Neue MQTT-JSON-RPC-Funktionalität (additiv, nutzer-/cloud-ausgelöst — unabhängig von der Watchdog-Entfernung)

| Funktion | v151-Adr. | v401-Adr. | Beschreibung |
|---|---|---|---|
| `MQTT_JSON_RPC_Dispatcher` | 0x0801e658 | 0x0801eaa8 | Neuer RPC-Fall `0x14`: Ein authentifizierter Cloud-/App-Client kann explizit `System_Reboot()` (Untertyp 1), `Inverter_Set_Flag_Reg_0x05(0)` (Untertyp 2) oder `Config_Apply_SingleReg('\x04')` (Untertyp 3) anfordern. Außerdem neu: Fall `0x13` (`MQTT_BuildSysInfoResponse`) und Fall `0x15` (`MQTT_BuildEnergyDataResponse`). Das ist ein expliziter, nutzer-/app-ausgelöster Befehl, kein automatischer Netzwerkausfall-Trigger, und nicht durch eine Regions-/Länderprüfung gesperrt. |
| `MQTT_BuildEnergyDataResponse` | — (neu) | 0x0801e00c | Neue Antwort-Baufunktion: Tages-/Monats-/Gesamt-Lade-/Entladeenergiefelder über den neuen Helfer `Cloud_Report_FillEnergyScaledFields`. Kein v151-Äquivalent. Während der Pipeline-Defekt-Untersuchung (§6) gefunden — die Adresse war zunächst fälschlich der unabhängigen, unveränderten `MQTT_BuildErrorResponse` zugeordnet. |
| `MQTT_BuildErrorInfoResponse` | — (neu) | 0x0801e170 | Neue Antwort-Baufunktion: EMS_ERR/BMS_ERR/INV_ERR/MPPT_ERR-Hex-String-Fehlercode-Objekt über den neuen Helfer `Cloud_Report_FillErrorCodesHex`, aufgerufen aus Dispatcher-Fall `0x12`. Kein v151-Äquivalent. Mittlere Sicherheit bei der genauen Feldsemantik, hohe Sicherheit bei der Rolle. |
| `MQTT_BuildErrorResponse` | 0x0801df50 | 0x0801e27c | Bestätigt byte-für-byte gleichwertige Logik zu v151 (gleiche 8-Parameter-Signatur, gleiches Tripel `cJSON_CreateInt("code",...)` / `cJSON_CreateString("message",...)` / `cJSON_CreateInt("data",...)`, gleicher Log-Tag `"Err data"`, gleiche Schutzabfrage `if (message != NULL)`). Nur die Adresse hat sich verschoben, weil v401 die beiden neuen Antwort-Baufunktionen oben und die neuen RPC-Fälle vor ihr in derselben Übersetzungseinheit eingefügt hat. Siehe §6 — diese Paarung war falsch, bis sie während dieser Analyse korrigiert wurde. |

## 4. Additive Telemetrie (neue/zusätzliche JSON-Felder auf bestehenden Antworten; keine Verhaltensänderung)

Alle folgenden wurden dekompiliert oder per Aufruf-Diff verglichen und zeigen nur zusätzliche Telemetrie-/Energiezähler-
JSON-Felder, oder (bei `CH395_Socket_HandleStatusEvents`) ein reines Anzeige-Flag ohne auslösenden Konsumenten. Keine
enthält einen Reboot-/Reset-/Regionssperre-Aufruf; nach diesen Schlüsselwörtern gegrept, keine Treffer.

| Funktion | Änderung |
|---|---|
| `MQTT_BuildBatteryDataResponse` | zusätzliche Batterie-Telemetriefelder |
| `MQTT_BuildEsModeDataResponse` | zusätzliche ES-Modus-Telemetriefelder |
| `MQTT_BuildEsDataResponse` | zusätzliche ES-Telemetriefelder |
| `Cloud_Report_FillBatteryData` | zusätzliche Batteriefelder |
| `Cloud_Report_FillOperatingMode` | zusätzliche Betriebsmodus-Felder |
| `Cloud_Report_FillGridData` | zusätzliche Netzfelder |
| `MQTT_ParseRpcParams` | triviale Änderung (unterstützt die neuen RPC-Fälle oben) |
| `CH395_Socket_HandleStatusEvents` | neuer Abschlussblock setzt/löscht `g_modbus_tcp_connected` (quervergewiesen zum neuen Debug-Befehl `ShellCmd_show_modbus_tcp_connected`) — nur Anzeige, nichts liest es, um eine Aktion auszulösen |
| `Grid_PowerSync_StateMachine` | additiv, kein Reboot-/Reset-/Regions-Schlüsselwort gefunden |
| `EventLog_Record_DisplayError` | additiv, kein Reboot-/Reset-/Regions-Schlüsselwort gefunden |
| `EventLog_DisplayError_LoadAndValidate` | additiv, kein Reboot-/Reset-/Regions-Schlüsselwort gefunden (erscheint auch in der programmweiten Aufruf-Ziel-Liste) |
| `ShellCmd_get_ver` | additiv, kein Reboot-/Reset-/Regions-Schlüsselwort gefunden |
| `MQTT_BuildSysInfoResponse` | neu (RPC-Fall `0x13`) |
| `Cloud_Report_FillEnergyScaledFields` | neuer Helfer, von `MQTT_BuildEnergyDataResponse` genutzt |
| `Cloud_Report_FillErrorCodesHex` | neuer Helfer, von `MQTT_BuildErrorInfoResponse` genutzt |
| `Schedule_FindActiveTimeWindow` | neue/umbenannte Funktion, bei dieser Analyse rollenbenannt |
| `Cloud_Report_FillSystemConfigFlags` | neue/umbenannte Funktion, bei dieser Analyse rollenbenannt |
| `ShellCmd_show_modbus_tcp_connected` | neuer Debug-Shell-Befehl, liest `g_modbus_tcp_connected` |

Sicherheitshinweis: Diese wurden durch Dekompilieren/Aufruf-Diff und Schlüsselwort-Grep nach Reboot-/Reset-/Regionsbegriffen
klassifiziert, nicht für jede einzeln zeilengenau erschöpfend geprüft.

## 5. Fehlalarme (Vergleichswerkzeug meldete einen Unterschied; bestätigt keine echte Änderung)

| Funktion | v151-Adr. | v401-Adr. | Warum gemeldet | Warum Fehlalarm |
|---|---|---|---|---|
| `Log_WarnCode0xE8` | 0x08034fa4 | 0x08035b34 | Befehls-Ähnlichkeitsverhältnis 0,92–0,97 | nur verschobener, aber textidentischer String-Pointer |
| `Quectel_HTTP_Config_SSLCtxId` | 0x080102bc | 0x080102bc | Befehls-Ähnlichkeitsverhältnis 0,92–0,97 | nur verschobener, aber textidentischer String-Pointer |
| `SMR_TIC_SelfUse_PowerController` | 0x08008520 | 0x08008520 | Befehls-Ähnlichkeitsverhältnis 0,92–0,97 | nur verschobener, aber textidentischer String-Pointer |
| `CAN_Update_Init` | 0x08029f9c | 0x0802aad8 | Befehls-Ähnlichkeitsverhältnis 0,92–0,97 | harmloser Codegen-Unterschied in einer sich gegenseitig ausschließenden if/elif/elif/else-String-Kopierkette — identisches Verhalten, ein Befehl mehr/weniger disassembliert |
| `BLE_App_Command_Dispatcher` | 0x0800c0e4 | 0x0800c0e4 | bei der Dauerprüfungs-Review aufgefallen | nur Dekompiler-Variablennamen-Unterschied zwischen zwei unabhängigen Dekompilierläufen — gleiche Adresse, gleicher Körper, kein Logikunterschied |
| `Protocol_AA_CommandDispatch` | 0x08031d04 | 0x08032894 | bei der Dauerprüfungs-Review aufgefallen | nur Adressverschiebung (unabhängiger, früher eingefügter Code); einziger Textunterschied nach Entfernen der Dekompiler-Hilfsvariablennamen ist `'\0'` statt `0` bei derselben Zuweisung — gleicher Wert, andere Literal-Darstellung |

## 6. Bei dieser Analyse gefundener und behobener Pipeline-Defekt (zur Vollständigkeit)

Das Quellpaar `MQTT_BuildErrorResponse`@0x0801df50 wurde vom Byte-Anker-Matcher zunächst einer Zieladresse zugeordnet, die
sich als echte, unabhängige neue Funktion herausstellte. Ursache: ein 3-Wege-Funktionsverschmelzungs-Defekt in Ghidras
Auto-Analyse — drei reale Funktionen waren zu einem Function-Objekt verschmolzen worden; der Matcher hat einfach das eine
gefundene Function-Objekt dem alten Namen zugeordnet. Behoben durch Aufteilen des verschmolzenen Körpers in die drei realen
Funktionen und korrektes Umbenennen jeder einzelnen (siehe §3). Das betrifft nur die Benennung, keinen Verhaltensbefund —
`MQTT_BuildErrorResponse` selbst (jetzt korrekt bei 0x0801e27c) ist bestätigt unverändert gegenüber v151.

## 7. Regions-/Länder-Sperre-Prüfung

Das Dekompilat jeder neu hinzugefügten/geänderten Funktion wurde auf eine Länder-/Regions-/Locale-Prüfung durchsucht
(String- oder numerischer Vergleich). **Nirgends gefunden.** Kein „Ukraine"-String, kein Locale-Byte, kein neues
Konfigurationsfeld, das einem Ländercode ähnelt. Schlussfolgerung: Es gibt keine Regionssperre im Firmware-Code dieses
Images. Der Changelog-Zusatz „nur für die Ukraine" ist eine Einschränkung auf Release-/Vertriebsebene, keine
Firmware-Logik — das Binary selbst fährt das Kein-Reboot-bei-Netzwerkausfall-Verhalten auf jedem Gerät, das mit ihm
geflasht wird, unabhängig von der Region.

## Nur in v401 (8 neue Funktionen)

`MQTT_BuildEnergyDataResponse` (0x0801e00c), `MQTT_BuildErrorInfoResponse` (0x0801e170), `MQTT_BuildSysInfoResponse`,
`Cloud_Report_FillEnergyScaledFields`, `Cloud_Report_FillErrorCodesHex`, `Schedule_FindActiveTimeWindow`,
`Cloud_Report_FillSystemConfigFlags`, `ShellCmd_show_modbus_tcp_connected`. v151 hat keine Funktion, die in v401 fehlt.

## Zählungsübersicht

- Zentrale Verhaltensänderungen (Reset-Deaktivierung): **2**
- Ukraine-regionsbezogen: **0** (es gibt überhaupt keine Regionsprüfung im Code)
- Neue additive Funktionen: **9** (die Änderung von `MQTT_JSON_RPC_Dispatcher` selbst plus 8 neue Funktionen)
- Additive-Telemetrie-Paare (bestehende Funktionen, nur zusätzliche Felder): **~15**
- Unabhängige bestätigte Änderung: **1** (`Meter_DisconnectWatchdog_Check`)
- Fehlalarme: **6**
- Gefundener und behobener Pipeline-Defekt (nur Benennung, keine Verhaltensänderung nach Korrektur): **1**

## Offene Punkte

- Genaue Feldsemantik der drei neuen Helferfunktionen aus §3/§4 ist mittlere Sicherheit; die allgemeine Rolle ist hohe Sicherheit.
- Die 394 für die Neuprüfung markierten Register wurden strukturell validiert (identische Dispatch-Kette), nicht einzeln durchgegangen — siehe Prüflisten-Punkt 8.
- Ob v401-Images anderer Gerätefamilien dieselben zwei Watchdog-Entfernungen tragen, wurde nicht geprüft — dieser Vergleich deckt nur das VNSE3-0-Control-Image ab.
- Der BMS-seitige Konsument dieses Releases existiert nicht in diesem OTA-Bundle (nur Micro neben der Control), daher sind Pack-Kapazität und BMS-seitiges Reset-Verhalten hier nicht im Geltungsbereich.
