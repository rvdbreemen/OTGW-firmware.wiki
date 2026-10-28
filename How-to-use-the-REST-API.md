*Nederlands: [[De REST API gebruiken|NL-Hoe-de-REST-API-te-gebruiken]]*

# Use the REST API

🔵 **Developer**

The firmware has a REST API. You can use it from scripts, Node-RED, Telegraf and other tools. It speaks plain HTTP and JSON.

The current API is **`/api/v2`**. The older `/api/v0` and `/api/v1` were removed in firmware 1.2.0. They answer with HTTP status 410 and the message `API version removed; use /api/v2`.

In the examples below, replace `otgw.local` with the hostname or IP address of your gateway.

## Check that it works

```
curl http://otgw.local/api/v2/health
curl http://otgw.local/api/v2/device/info
```

- `health` tells you if the firmware is healthy.
- `device/info` shows the firmware version, uptime and other device data.

## Read OpenTherm values

All values, in the same format as otmonitor:

```
curl http://otgw.local/api/v2/otgw/otmonitor
```

The same data is also available as `/api/v2/otgw/telegraf`. Use that name when you send the data to Telegraf.

One OpenTherm message, by its message ID (here ID 25, the boiler water temperature):

```
curl http://otgw.local/api/v2/otgw/messages/25
```

`/api/v2/otgw/id/25` does the same.

## Send a command to the gateway

Send a gateway command as JSON. This example sets the room setpoint override to 21.5 degrees:

```
curl -X POST -H "Content-Type: application/json" -d '{"command":"TT=21.5"}' http://otgw.local/api/v2/otgw/commands
```

- The format of a command is two letters, an equals sign and a value, like `TT=21.5`.
- The firmware puts the command in a queue. It answers `202` with `{"status":"queued"}`. That means "accepted", not "the boiler did it".
- You get `400` when the format is wrong, and `503` when the gateway has no PIC chip.
- All commands are listed on Schelte Bron's site: https://otgw.tclcode.com/firmware.html

More ways to send commands: [[Send commands to the OTGW|How-to-send-commands-to-the-OTGW-with-MQTT-or-REST-or-Net2Ser]].

## Other useful endpoints

| Endpoint | What it does |
|---|---|
| `GET /api/v2/sensors` | Dallas temperature sensors |
| `GET /api/v2/settings` | Read the settings |
| `POST /api/v2/mqtt/republish` | Publish all MQTT values again (`503` when MQTT is not connected) |
| `POST /api/v2/otgw/discovery` | Send the Home Assistant discovery messages again |
| `GET /api/v2/pic/settings` | Settings of the PIC chip |
| `GET /api/v2/debug` | Debug information |

Example:

```
curl -X POST http://otgw.local/api/v2/mqtt/republish
```

The full list of endpoints, with request bodies and answers, is in the reference: https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/api/README.md

## Password

You can protect the admin functions with a password. Set it in the settings as **Protected Endpoints Password**.

- The user name is always `admin`.
- With a password set, you need it for every `POST` and `PUT`, and also for `GET /api/v2/settings` and `GET /api/v2/debug`.
- Without a password, no login is needed.

```
curl -u admin:yourpassword http://otgw.local/api/v2/settings
```

The API never shows the passwords in the settings. It shows a placeholder instead.

## Limits

- Some read calls have a rate limit. `otmonitor` and `telegraf` share one budget of one request per 1.5 seconds. Two quick requests in a row are allowed. `device/time` allows one request per 4 seconds.
- An open web UI tab uses the same `otmonitor` budget. With two or more tabs open, expect refusals.
- Over the limit, you get status `429` and a `Retry-After` header. Wait that long and try again.
- The ESP8266 has little memory. When it is almost out of memory, the API answers `500` (some calls `503`). Do not poll faster than you need.

## More

- [[Debug the OTGW firmware|How-to-debug-the-OTGW-firmware]]
- MQTT topics: https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/api/MQTT.md
