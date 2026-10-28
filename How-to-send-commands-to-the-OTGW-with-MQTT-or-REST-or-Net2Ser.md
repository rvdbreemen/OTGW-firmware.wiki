*Nederlands: [[Commando's sturen naar de OTGW|NL-Commandos-sturen-naar-de-OTGW]]*

# Send commands to the OTGW

🟡 **Tinkerer**

A command is a short text for the PIC, like `TT=20.5`. The format is always two letters, `=`, and a value. This page shows the ways to send one, and why some commands seem to be ignored.

## Ways to send a command

| Way | How | Good for |
|---|---|---|
| **Web UI** | Command bar on the **OpenTherm Monitor** panel (Log tab, above the log) | Quick tests |
| **MQTT** | Publish to `OTGW/set/<node-id>/command` or a named topic | Home automation. See [[Use the MQTT set commands|Using-the-MQTT-set-commands]]. |
| **REST API** | `POST /api/v2/otgw/commands` | Scripts |
| **Port 25238** | Type the command in a raw TCP connection | OTmonitor and other serial tools |

The telnet port (23) is for debug output and one-key debug actions. It does not send commands to the PIC.

### Web UI

1. Open the web UI and look at the **OpenTherm Monitor** panel, tab **Log**. The command box sits above the log.
2. Type a command in the box, for example `TT=20.5`.
3. Click **Send**. You see "Queued: ..." when the firmware accepted it.

The command bar is only visible when a PIC is found.

### MQTT

- topic: `OTGW/set/otgw-AABBCCDDEEFF/command`
- payload: `TT=20.5`

Replace `OTGW` with your **MQTT Base Topic** and the node id with your **MQTT Unique ID**.

### REST API

```
curl -X POST -H "Content-Type: application/json" -d '{"command":"TT=20.5"}' http://otgw.local/api/v2/otgw/commands
```

The answer is `202` with `{"status":"queued"}`. You get `503` when no PIC is found. The old `/api/v0` and `/api/v1` addresses are gone since version 1.2.0 and answer `410`. More in [[Use the REST API|How-to-use-the-REST-API]].

### Port 25238

1. Tick **Legacy: enable otmonitor TCP port 25238** in Settings. The port is off by default.
2. Open a raw TCP connection to `<ip>:25238`.
3. Send the command and end it with a carriage return (`\r`).

The port takes 2 clients at once (since version 1.7.6). A command on this port goes straight to the PIC, not through the firmware queue. Is a command with the same two letters still waiting in the queue? Then the firmware removes it from the queue.

## What happens after you send

For the web UI, MQTT and REST, the firmware puts the command in a queue. Then it waits for the PIC to confirm it. If there is no confirmation, it sends the command again after 5 seconds. It tries at most 5 times. Then it drops the command.

The PIC answers with a short reply (for example `TT: 20.50`). You see it in the log of the OpenTherm Monitor panel. Error replies are `NG` (no good), `SE` (syntax error), `BV` (bad value) and `OR` (out of range).

## The OTGW must be in gateway mode

Commands that change messages only work in gateway mode (`GW=1`). In monitor mode (`GW=0`) the OTGW passes everything through unchanged. You can set `GW=1` as a boot command: in Settings tick **Run Boot Command** and put `GW=1` in **Boot Command**.

## The most used commands

Always read Schelte Bron's command reference too: https://otgw.tclcode.com/firmware.html#configuration

### TT and TC: change the room setpoint

- `TT=20.5` changes the setpoint until the next change in the thermostat program.
- `TC=20.5` keeps the setpoint until you cancel it.
- `TT=0` or `TC=0` cancels the override.
- Allowed values: 0.0 to 30.0.

**If nothing happens:**
1. The thermostat must allow remote control. Some thermostats have a setting for it. On a Remeha iSense you turn on external control in the installer menu.
2. Give it time, about a minute or more. The OTGW changes the setpoint message (MsgID 9) that the thermostat asks for. That only happens when the thermostat asks. How often it asks differs per thermostat. Schelte saw an older iSense ask once every 40 seconds and a newer one every 8 seconds.
3. Do not send the command every few seconds.
4. Some thermostats never accept it, because they never ask for MsgID 9. Schelte reports this for the Siemens QAA73. In one user's log a Honeywell Round Modulation did not ask for it either.

### CS: control the boiler water temperature

- `CS=45.8` sets the water temperature that goes to the boiler. `CS=0` gives control back to the thermostat.
- A value of 8 or higher **must be repeated at least every minute**, as long as you want it. If you stop, the OTGW gives control back after 1 to 2 minutes.
- Note: the PIC uses the same 1-minute timer for the clock. When **Send Time to Thermostat** is on in Settings (it is off by default), the firmware sends an `SC` command every minute. According to Schelte that also keeps the `CS` value active.
- To stop heating: set a low `CS` and send `CH=0`.
- Careful: this can disturb the control of your thermostat.

### MM: limit the modulation

- `MM=50` limits the maximum modulation to 50%. Values from 0 to 100.
- A non-numeric value, like `MM=T`, clears the limit.
- Modulation is relative. 0% is the lowest power, not "off".

### SH and SW: maximum heating and hot water setpoint

- `SH=60` sets the maximum central heating setpoint. `SH=0` gives control back.
- `SW=55` sets the hot water setpoint. `SW=0` gives control back.
- Only works with boilers that support it.

### HW: hot water

- `HW=1` keeps the water warm, `HW=0` does not. `HW=P` heats the tank once (only on the 16F1847 PIC, experimental).
- Any other single letter, like `HW=T`, gives control back to the thermostat.
- Only has effect when the boiler is set up to let the room unit decide about this.

### OT: outside temperature

- `OT=7.3` sends the outside temperature to the thermostat. Allowed: -40.0 to +64.0.
- A non-numeric value, like `OT=-`, clears it.
- The OTGW gives this value to the thermostat only when the thermostat asks for the outside temperature (MsgID 27). If your thermostat never asks, nothing happens.

## Test first

Try a command by hand in the web UI. See that the PIC answers. Then automate it.
