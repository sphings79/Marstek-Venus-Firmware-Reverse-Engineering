# Venus E Mini (VNSEMINI-0) Control v309 — offline endpoint readiness

> 🇩🇪 Deutsche Version: [VNSEMINI_Offline_Endpoint_Bereitschaft_de.md](VNSEMINI_Offline_Endpoint_Bereitschaft_de.md)

Static analysis of Control v309 (see [VNSEMINI_Control_FW_v309_Full_Analysis.md](VNSEMINI_Control_FW_v309_Full_Analysis.md)). No live capture, no hardware test.

## Verdict

**Not ready.** The current offline endpoint targets the Venus D/E3 Control v150/v151 upload watchdog. The Mini differs in three ways.

| Topic | Venus D/E3 (endpoint today) | Venus E Mini v309 | Status |
|---|---|---|---|
| Upload path | `POST /data-upload/v1/venus/<id>` (endpoint regex `^/data-upload/v1/venus/`) | `POST https://api-<region>.marstekcloud.com/data-upload/v1/venus-e-mini/<id>` | confirmed (string); the endpoint would **not** match it |
| Time poll | `GET /getDateInfo` on `eu.hamedata.com`, answered by the endpoint | no `getDateInfo` string in the image; the only `hamedata.com` URL is a module sub-image download (`getSubOta`) | confirmed (string search) |
| Watchdog that resets the network chip when uploads fail | present in v150/v151 | **not found**: no AT reset command (`AT+QRST` etc.) in the image, no Ethernet chip | confirmed (strings); a GPIO-based module reset was not searched, so unknown |
| Response expected after upload | body contains `"code":0` | not located; a JSON parser reads `code` and `dtime` (`dtime` format `Y-M-DTh:m:s`) in `FUN_08025a6c`, but it is not proven to be the upload reply | unknown |
| TLS | device does not verify the server certificate | module is configured with `AT+QSSLCFG="verify",0,2` and loads CA, user certificate and user key; whether the HTTPS upload uses that context is not proven | unknown |

## Consequences

- Without a watchdog there is probably no 30-minute dropout to prevent on the Mini; this is **not proven** (see above).
- To support the Mini the endpoint would need at least: the `venus-e-mini` path, a verified reply format, and a check of the TLS context. Do not add the path before a reply format is confirmed on a real device, because a wrong reply could change device behaviour.
- The RS-485 Modbus RTU slave and the UDP Local API do not depend on the cloud.

## Open points

1. Locate the upload reply check (follow `AT+QHTTPPOST` → `+QHTTPPOST:` URC → body handling).
2. Capture one real upload on a Mini (DNS rewrite to a logging listener) to see TLS behaviour and reply handling.
3. Search for a GPIO reset of the FC41D module.
