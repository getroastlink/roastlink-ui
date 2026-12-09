# RoastLink ONE API

Scope: wireless ONE running firmware **2.0.8** (installed by USB). Older units sold without wireless are not covered by the Wi-Fi or Bluetooth sections. ONE has one thermocouple input. Some
protocols return it twice for compatibility with two-probe clients; these are
not two independent measurements.

## USB serial

Open the ONE serial port at **9600 baud, 8N1**. Send commands in uppercase
and end them with a newline. Ignore informational lines starting with `#`
when parsing a reading.

| Command | Result |
| --- | --- |
| `READ` | TC4-compatible CSV. The third field is the probe temperature. |
| `GETUNITS` | Reports the current serial temperature unit. |
| `GETINFO` | Returns a JSON device-state snapshot, including firmware and probe health. |

A `READ` response has the form:

```text
0.00,0.00,392.40,0.00
```

The temperature follows the saved display/serial unit. Sending `UNITS;C`
or `UNITS;F` changes and saves that setting. Confirm the unit rather than
guessing from the number. Use the device-state probe-health fields when
you need to establish that a value is live.

Modbus RTU shares the same port (9600 8N1, device address 2). Holding-register
address 0 is signed Celsius × 10. Use one serial protocol at a time.

## Local Wi-Fi

On the same network, use the address shown by ONE. `roastlink.local` may also
work if the network resolves it. In direct access-point mode, join the
device’s Wi-Fi network and use `192.168.4.1`.

- **HTTP:** `GET /info.json` on port 80 returns device state. `bt` and `et`
  mirror one probe, in Fahrenheit regardless of display unit. Check
  `tcState`, `tcFault`, and `tcLastValidAgeMs` before treating the value as
  live; the device UI expects state `ok`, zero fault, and age under 2,000 ms.
- **WebSocket:** Connect to `ws://<device-ip>:81/` and send
  `{"id":1,"command":"getData"}`. Read the mirrored Fahrenheit values from
  `data.BT` and `data.ET`. An unavailable sample is returned as `-1.0` in
  both fields, with no separate validity flag. See the
  [WebSocket API](WEBSOCKET-API.md).

## Bluetooth

Enable **HiBean BLE** in ONE’s web settings and restart if the interface
indicates it is required. The adapter uses the Nordic UART-style service in
the [BLE Sensor API](BLE-XREAD-API.md). With `XREAD`, use the unit reported
in `U` and check the `OK` flags. `BT` and `ET` mirror the same probe.
`AT` is available when valid; the extra thermistor and humidity fields are
unavailable. BLE `READ` is a separate format from USB TC4 `READ`.

## Recordings

ONE records on the device and produces native `.alog` and Artisan-style
`.csv` files. The log page in ONE’s web interface provides the downloads.
