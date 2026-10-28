*Nederlands: [[De MQTT set-commando's gebruiken|NL-De-MQTT-set-commandos-gebruiken]]*

# Use the MQTT set commands

🟡 **Tinkerer**

You can control the OTGW by publishing a message to an MQTT "set" topic. The firmware turns the message into a command for the PIC (the chip that talks OpenTherm). This page lists all named commands.

## The topic

```
<base topic>/set/<node-id>/<command name>
```

- The base topic is **MQTT Base Topic** in Settings. Default: `OTGW`.
- The node id is **MQTT Unique ID**. Default: `otgw-` plus the MAC address in 12 capital hex characters.

Example: set the room setpoint to 21.5 degrees.

- topic: `OTGW/set/otgw-AABBCCDDEEFF/setpoint`
- payload: `21.5`

The firmware sends `TT=21.5` to the PIC.

Good to know:
- The command name is not case sensitive. You can also use the 2-letter PIC code as the name: `OTGW/set/otgw-AABBCCDDEEFF/TT` does the same as `.../setpoint`.
- Commands are ignored when no PIC is found. A payload of 128 bytes or more is refused.
- The messages go into the command queue. [[Send commands to the OTGW|How-to-send-commands-to-the-OTGW-with-MQTT-or-REST-or-Net2Ser]] explains how the queue and the retries work. It also has tips for commands that seem to do nothing.

## All named commands

| Command name | PIC command | Payload |
|---|---|---|
| `command` | (the payload as is) | A full command, for example `TT=21.5` |
| `setpoint` | `TT` | Temperature, temporary room setpoint override |
| `constant` | `TC` | Temperature, constant room setpoint override |
| `outside` | `OT` | Outside temperature, for example `7.3` |
| `hotwater` | `HW` | `0` off, `1` on, `P` push (heat the tank once), any other single character: thermostat decides |
| `gatewaymode` | `GW` | `1` gateway mode, `0` monitor mode |
| `setback` | `SB` | Setback temperature |
| `maxchsetpt` | `SH` | Maximum central heating setpoint, `0` gives control back |
| `maxdhwsetpt` | `SW` | Hot water setpoint, `0` gives control back |
| `maxmodulation` | `MM` | `0` to `100` (percent) |
| `ctrlsetpt` | `CS` | Control setpoint (boiler water temperature), `0` gives control back |
| `ctrlsetpt2` | `C2` | Control setpoint for the second heating circuit |
| `chenable` | `CH` | `1` on, `0` off. Only has effect while `ctrlsetpt` is not 0. Otherwise the thermostat decides. |
| `chenable2` | `H2` | `1` on, `0` off. Only has effect while `ctrlsetpt2` is not 0. Otherwise the thermostat decides. |
| `ventsetpt` | `VS` | Ventilation setpoint, `0` to `100` (percent) |
| `temperaturesensor` | `TS` | `O` outside, `R` return water |
| `addalternative` | `AA` | A Data-ID (1 to 255) |
| `delalternative` | `DA` | A Data-ID (1 to 255) |
| `unknownid` | `UI` | A Data-ID |
| `knownid` | `KI` | A Data-ID |
| `priomsg` | `PM` | A Data-ID |
| `setresponse` | `SR` | `<Data-ID>:<data>`, for example `18:1,205` |
| `clearrespons` | `CR` | A Data-ID (the name has no final `e`) |
| `resetcounter` | `RS` | A counter name, for example `HBS` |
| `ignoretransitations` | `IT` | `1` or `0` (the name is spelled like this in the code) |
| `overridehb` | `OH` | `1` or `0` |
| `forcethermostat` | `FT` | A model letter |
| `voltageref` | `VR` | A level, one digit |
| `debugptr` | `DP` | A register address in hex |
| `gpioa` | `GA` | A function number |
| `gpiob` | `GB` | A function number |
| `leda` to `ledf` | `LA` to `LF` | A function letter |
| `setclock` | `SC` | Time and day, in the PIC format `HH:MM/D` (D = 1 Monday to 7 Sunday), for example `9:00/1` |
| `resetgateway` | (hardware reset of the PIC) | `1` |

Notes:
- **`resetgateway`**: the payload must be exactly `1`. Any other payload is ignored. You can use it once every 5 seconds at most.
- **`temperaturesensor`, `addalternative` and the other less common ones**: only use them when you know what they do. Read Schelte Bron's command reference first.
- Temperatures use a dot, for example `20.5`.

## Generic command topic

The `command` topic accepts any PIC command as the payload:

- topic: `OTGW/set/otgw-AABBCCDDEEFF/command`
- payload: `TT=21.5`

This is the way to send a command that has no named topic.

## What do the commands mean?

Schelte Bron wrote the OTGW PIC firmware. His page explains every command, its limits and examples: https://otgw.tclcode.com/firmware.html#configuration
