# RoastLink WebSocket API

Applies to production **ONE**, **TWO+**, **CORE**, and **CORE PRO** firmware, with legacy TWO noted where applicable. COREDEV is not covered.

Endpoint: `ws://<device-ip>:81/`  
Transport: UTF-8 text frames. Commands and data use JSON.

All temperatures are **degrees Fahrenheit**. Humidity is percent RH.

## Read temperatures

For ONE USB, HTTP, and Bluetooth, see the [ONE API guide](ONE-API.md).

Send:

```json
{"id":1,"command":"getData"}
```

Example reply with all optional readings available (TWO+ V4):

```json
{"id":1,"data":{"BT":401.7,"ET":425.2,"ET2":76.0,"ET3":78.0,"AT":77.0,"AH":42.0}}
```

| Field | Meaning |
| --- | --- |
| `BT` | Bean thermocouple temperature. |
| `ET` | Environment thermocouple temperature. |
| `ET2` | First optional extra temperature. |
| `ET3` | Second optional extra temperature. |
| `AT` | Ambient temperature; its source depends on the model. |
| `AH` | Ambient relative humidity; its source depends on the model. |

`BT` and `ET` are always returned. Other fields are omitted when unavailable. `id` is optional and echoed in the reply (`0` when omitted).

| Family | Extra temperature fields |
| --- | --- |
| ONE (USB release 2.0.8) | None. `BT` and `ET` both report the same probe. |
| TWO | `ET2` is the optional NTC/ADS1115 reading. |
| TWO+ / TWO+ V2 / TWO+ V3 | `ET2` is the switching-thermistor reading. |
| TWO+ V4 (2.0.8) | `ET2` and `ET3` are the BT and ET socket cold-junction temperatures, not extra probes. |
| CORE | `ET2` is the optional NTC/ADS1115 reading. |
| CORE V2 / CORE V3 | `ET2` and `ET3` are thermistor channels 1 and 2. |

On TWO+ V4, `AT` is the mean of the two socket temperatures when both are valid. `AH` is read independently from the built-in humidity sensor and can be present even when `AT` is absent.

Wireless ONE on 2.0.8 returns only the two mirrored Fahrenheit fields. For example:

```json
{"id":1,"data":{"BT":392.40,"ET":392.40}}
```

If the sample is unavailable, both fields are `-1.0`. Use the probe health
fields from ONE’s HTTP API if you need to distinguish that sentinel from a
temperature reading. The multi-probe and control examples below are not ONE
response schemas.

On the shared TWO+/CORE firmware, `getData` is for compatibility: `BT` and `ET` can mirror a reading, hold the last value, or return a fallback. A numeric value alone does not establish that a probe is live. Use the health frames below when available.

## Control

The command form is:

```json
{"command":"fan_pct","data":65}
```

| Commands | Data | Available on |
| --- | --- | --- |
| `fan` | level `0`-`10` | CORE family |
| `fan_pct` | percent `0`-`100` | CORE family |
| `fan_nudge` | signed percent change | CORE family |
| `heater` | level `0`-`10` | CORE family |
| `heater_pct` | percent `0`-`100` | CORE family |
| `heater_nudge` | signed percent change | CORE family |
| `cooldown` | none | CORE family: heater off, fan full |
| `off` | none | CORE family: heater and fan off |
| `pid_on`, `pid_off` | none | CORE family |
| `pid_sv` | target in degrees C | CORE family |
| `pid_tunings` | `{"kp":...,"ki":...,"kd":...,"pm":"M"}` | CORE family |
| `mirror_enabled` | `0` or `1` | Supported multi-probe firmware; not ONE |

Values may be sent directly as `data` or as `{"data":{"value":...}}`.

## Roast log events

```json
{"command":"start"}
{"command":"fcstart"}
{"command":"drop"}
```

Supported commands: `start`, `stop`, `charge`, `dryend`, `fcstart`, `fcend`, `scstart`, `scend`, and `drop`.

They update the device log after the client sends `hello_ui`, or when **Artisan Event Sync** is enabled in device settings.

## Optional UI stream

Send this plain-text frame once after connecting:

```text
hello_ui
```

Wireless ONE sends its own device-state JSON, not the shared stream shown here. On TWO+/CORE firmware, examples include:

```json
{"et":425.2,"bt":401.7,"et2":176.4,"et3":165.8,"at":77.0,"ah":42,"t":1234}
{"fan":5,"heater":4}
{"type":"start","elapsed":38}
{"type":"ev","t":42,"label":"First Crack Start"}
```

Telemetry uses lowercase temperature names. An unavailable reading may be omitted or sent as JSON `null`; on TWO+ V4 the `et`, `bt`, `et2`, `et3`, `at`, and `ah` keys can be present with `null` values. Sample `t` is device uptime in seconds. The control frame is sent after the handshake and whenever a control changes.

On firmware with MAX31856 recovery enabled, including TWO+ V4 on 2.0.8, the UI stream also sends thermocouple health frames:

```json
{"type":"sensorHealth","btValid":true,"etValid":true,"btState":"ok","etState":"ok","btFault":0,"etFault":0,"btLastValidAgeMs":0,"etLastValidAgeMs":0,"btRecoveries":0,"etRecoveries":0}
```

States are `ok`, `fault`, or `recovering`. Use `btValid` and `etValid` before treating a thermocouple reading as live. On TWO+ V4, the telemetry sample also has `btValid`, `etValid`, `btPhysicalValid`, and `etPhysicalValid`. Use the physical flags or the health frame when you need to distinguish a connected probe from a mirrored channel.

Clients that only use `getData` should not send `hello_ui`; they can ignore unsolicited keepalive frames.

## Keepalive

```text
ping
```

Response:

```text
pong
```
