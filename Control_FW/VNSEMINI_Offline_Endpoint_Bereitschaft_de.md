# Venus E Mini (VNSEMINI-0) Control v309 — Bereitschaft des Offline-Endpoints

> 🇬🇧 English version: [VNSEMINI_Offline_Endpoint_Readiness.md](VNSEMINI_Offline_Endpoint_Readiness.md)

Statische Analyse von Control v309 (siehe [VNSEMINI_Control_FW_v309_Vollanalyse_de.md](VNSEMINI_Control_FW_v309_Vollanalyse_de.md)). Kein Live-Mitschnitt, kein Hardwaretest.

## Urteil

**Nicht startklar.** Der aktuelle Offline-Endpoint zielt auf den Upload-Watchdog der Venus D/E3 Control v150/v151. Die Mini weicht in drei Punkten ab.

| Thema | Venus D/E3 (Endpoint heute) | Venus E Mini v309 | Status |
|---|---|---|---|
| Upload-Pfad | `POST /data-upload/v1/venus/<id>` (Endpoint-Regex `^/data-upload/v1/venus/`) | `POST https://api-<region>.marstekcloud.com/data-upload/v1/venus-e-mini/<id>` | bestätigt (String); der Endpoint würde ihn **nicht** erkennen |
| Zeitabfrage | `GET /getDateInfo` bei `eu.hamedata.com`, vom Endpoint beantwortet | kein `getDateInfo`-String im Image; die einzige `hamedata.com`-URL ist ein Modul-Teilimage-Download (`getSubOta`) | bestätigt (Stringsuche) |
| Watchdog, der den Netzwerkchip bei fehlgeschlagenem Upload zurücksetzt | in v150/v151 vorhanden | **nicht gefunden**: kein AT-Reset-Befehl (`AT+QRST` o. Ä.) im Image, kein Ethernet-Chip | bestätigt (Strings); ein GPIO-Reset des Moduls wurde nicht gesucht, also unbekannt |
| Erwartete Antwort nach Upload | Body enthält `"code":0` | nicht lokalisiert; ein JSON-Parser liest `code` und `dtime` (`dtime`-Format `Y-M-DTh:m:s`) in `FUN_08025a6c`, ob das die Upload-Antwort ist, ist nicht bewiesen | unbekannt |
| TLS | Gerät prüft das Server-Zertifikat nicht | Modul mit `AT+QSSLCFG="verify",0,2` konfiguriert, lädt CA, User-Zertifikat und User-Key; ob der HTTPS-Upload diesen Kontext nutzt, ist nicht bewiesen | unbekannt |

## Folgerungen

- Ohne Watchdog gibt es bei der Mini vermutlich keinen 30-Minuten-Abbruch zu verhindern; das ist **nicht bewiesen** (siehe oben).
- Für die Mini bräuchte der Endpoint mindestens: den Pfad `venus-e-mini`, ein verifiziertes Antwortformat und eine Prüfung des TLS-Kontexts. Den Pfad nicht ergänzen, bevor das Antwortformat an einem echten Gerät bestätigt ist, weil eine falsche Antwort das Geräteverhalten ändern könnte.
- Der RS-485-Modbus-RTU-Slave und die UDP-Local-API hängen nicht von der Cloud ab.

## Offene Punkte

1. Prüfung der Upload-Antwort lokalisieren (`AT+QHTTPPOST` → URC `+QHTTPPOST:` → Body-Auswertung).
2. Einen echten Upload an einer Mini mitschneiden (DNS-Umleitung auf einen Logging-Listener): TLS-Verhalten und Antwortverarbeitung.
3. Nach einem GPIO-Reset des FC41D-Moduls suchen.
