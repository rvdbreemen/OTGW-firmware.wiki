*Nederlands: [[Gebruik met Home Assistant, Homey, Domoticz en anderen|NL-Hoe-het-te-gebruiken-met-Home-Assistant,-Homey-of-Domoticz-of-anderen]]*

# Use with Home Assistant, Homey, Domoticz and others

🟡 **Tinkerer**

This page shows how to connect the OTGW firmware to your home automation system. Home Assistant is explained step by step. Short sections cover Homey, Domoticz, openHAB and Node-RED.

## Pick a way to connect

| Way | Use it for | Notes |
|---|---|---|
| **MQTT** (recommended) | Home Assistant, Homey, openHAB, Node-RED, Domoticz | Needs an MQTT broker. Values, discovery and set commands all work. |
| **Port 25238** (serial over the network) | The Home Assistant "OpenTherm Gateway" integration, OTmonitor, the classic Domoticz plugin | **Off by default.** See below. |
| **REST API** | Your own scripts | See [[Use the REST API|How-to-use-the-REST-API]]. |

*MQTT broker: the server that passes messages between devices. Mosquitto is a common one.*

**Never use both in Home Assistant.** Choose either the built-in "OpenTherm Gateway" integration (port 25238) or MQTT. If you use both, you get double entities with the same name, and it is unclear which one is right.

### Port 25238 is off by default

1. Open the web UI and go to **Settings**.
2. Tick **Legacy: enable otmonitor TCP port 25238**.
3. Click **Save** at the bottom and wait for "Saving changes... SUCCESS".

The port accepts 2 clients at the same time (since version 1.7.6). For OTmonitor see [[Use with OTmonitor|How-to-use-with-OTmonitor]].

For the Home Assistant "OpenTherm Gateway" integration, enter `socket://<ip-of-your-OTGW>:25238` as the device. Port 23 is the debug port, not this one.

## Home Assistant with MQTT, step by step

### 1. Set up the broker

1. Install an MQTT broker. In Home Assistant you can use the **Mosquitto broker** add-on.
2. Create a user with a password for the OTGW. Use a broker that requires a user name and password.
3. Add the **MQTT** integration in Home Assistant (Settings > Devices & services) and enter the address of the broker.

### 2. Set up the OTGW

1. Open the OTGW web UI (`http://otgw.local` or its IP address) and go to **Settings**.
2. Tick **MQTT Enabled**. A fresh install has MQTT switched off.
3. Fill in these fields:

| Field | What to enter |
|---|---|
| MQTT Broker Host/IP | The address of your broker |
| MQTT Broker Port | `1883` (default) |
| MQTT User | The user you made for the OTGW |
| MQTT Password | Its password |
| MQTT Base Topic | Leave as `OTGW` (the default) |
| MQTT Auto-Discovery Prefix | `homeassistant` (must be the same as in Home Assistant) |

4. Do not change **MQTT Unique ID**, unless you know why you need to. The default is `otgw-` followed by the MAC address.
5. Click **Save** at the bottom and wait for "Saving changes... SUCCESS".

### 3. Check that it works

After a short time the OTGW appears in Home Assistant as a device. It has sensors, binary sensors, climate entities and some controls. You do not have to restart anything.

To look at the raw topics, connect [MQTT Explorer](http://mqtt-explorer.com) to your broker. You see every message there, and it is the quickest way to find out what is wrong.

## Why is an entity missing, unavailable or double?

### Missing

The firmware makes an entity only when it has seen that value on the OpenTherm bus (just-in-time discovery). Common values (temperatures, setpoints) appear within seconds. Rare values can take minutes. If your boiler never sends a value, the entity never appears. This is normal.

To announce everything again:
- Telnet to port 23 and press `F`, or
- run `curl -X POST http://otgw.local/api/v2/discovery/republish` (once per minute at most). If you set a **Protected Endpoints Password**, add `-u admin:<password>`.

### Unavailable

Availability follows the MQTT connection of the OTGW, not the boiler. The firmware sets a "last will" message (`offline`) on the topic `<base topic>/value/<node-id>`. The broker sends it when the OTGW loses its connection. Check WiFi, broker address, user and password.

### Stale or double entities

This happens after an upgrade from an old version, or after you change the Unique ID. Clean up like this:

1. In Home Assistant, delete the old OTGW device and its entities.
2. Remove the old retained `homeassistant/.../config` topics from the broker (MQTT Explorer can do this).
3. Restart Home Assistant.
4. Reboot the OTGW.

More detail: [stale topics cleanup guide](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/guides/MQTT_STALE_TOPICS_CLEANUP.md) (Dutch: [NL](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/guides/MQTT_STALE_TOPICS_CLEANUP_NL.md)).

### Do I need "MQTT Raw OpenTherm Messages"?

No. Leave **MQTT Raw OpenTherm Messages** off. It floods the broker and Home Assistant does not use it.

## Topic structure

The default base topic is `OTGW`. The node id is `otgw-<MAC>`: the MAC address as 12 capital hex characters, for example `otgw-AABBCCDDEEFF`.

| Topic | Meaning |
|---|---|
| `OTGW/value/otgw-AABBCCDDEEFF/<name>` | A value from the gateway. Values are published without the "retain" flag. |
| `OTGW/value/otgw-AABBCCDDEEFF` | `online` / `offline` (the availability topic) |
| `OTGW/set/otgw-AABBCCDDEEFF/<command>` | Send a command. See [[Use the MQTT set commands|Using-the-MQTT-set-commands]]. |
| `OTGW/value/otgw-AABBCCDDEEFF/otmessage` | Raw OpenTherm frames, only when **MQTT Raw OpenTherm Messages** is on |

Values are sent when they change, plus a heartbeat every 60 seconds (settings **MQTT Publish On-Change** and **MQTT Interval**). The full topic list is in the [MQTT reference](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/api/MQTT.md).

## Other systems

### Homey

Use the app **OpenTherm Gateway MQTT** by gruijter: https://homey.app/en-us/app/com.gruijter.otgw/OpenTherm-Gateway-MQTT/ . It reads the MQTT topics of this firmware.

### Domoticz

Three ways:

- **MQTT with the auto discovery built into Domoticz** (recommended). In Domoticz add the hardware **MQTT Auto Discovery Client Gateway with LAN interface**. Fill in your broker and set the **Auto Discovery Prefix** to `homeassistant`, the same as in the OTGW. Then enable the OTGW devices under **Setup > Devices**. Step by step: the [Domoticz guide](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/guides/DOMOTICZ.md) in the repository.
- **MQTT plugin** by proditaki: https://github.com/proditaki/OTGW-Domoticz-MQTT-Client . This older plugin was last updated in January 2022. Its hardware type is **OTGW MqttClient**. It has fields for the broker, the OTGW Server address, the discovery topic (`homeassistant`) and the OTGW topic (`OTGW`).
- **Classic plugin over port 25238.** Enable the port first (see above). This plugin sends `PS=1` (summary mode), which stops the raw OpenTherm messages. The firmware reads the summary lines and still publishes them to MQTT. When raw messages come back, the firmware notices that summary mode is off again.

### openHAB

openHAB reads the Home Assistant discovery messages, so the OTGW appears without extra firmware settings. See the [openHAB guide](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/guides/OPENHAB.md).

### Node-RED and others

Subscribe to `OTGW/value/#` and publish commands to `OTGW/set/<node-id>/...` with any MQTT node. Test a command by hand first (MQTT Explorer), then automate it.
