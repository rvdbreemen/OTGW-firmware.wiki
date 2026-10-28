*Nederlands: [[De instellingen van de OTGW-firmware|NL-Configureren-van-de-OTGW-firmware-instellingen]]*

# Configure the OTGW firmware settings

🟢 **New user** 🟡 **Tinkerer**

This page explains every setting you can change in the web UI. The OTGW works with the defaults. Most people only need the MQTT part.

## How to change settings

1. Open the web page of your OTGW (see [[Connect the OTGW to your WiFi|Configure-WiFi-settings-using-the-Web-UI]]).
2. Click **Settings** at the top right.
3. Change a field. A **Save** button appears at the bottom.
4. Click **Save**. The page shows "Saving changes... SUCCESS".

Notes:

- The Settings page is one long list. This page groups the settings by topic to make them easier to find.
- Settings are stored in the file `settings.ini` on the device. A software upgrade over WiFi keeps them (see [[Upgrade to a new release over WiFi|Upgrade-to-new-release-using-Over-The-Air-flashing]]).
- A USB flash with the full erase (first install) resets all settings to the defaults.
- Some changes need a restart: the hostname, a fixed IP address, and a sensor, counter or output. For these, a restart is needed when you switch them on or off, or change their pin. Use **Advanced** > **File system contents** > **ReBoot**.

## Network

| Label | Default | What it does |
| --- | --- | --- |
| **Hostname** | `OTGW` | The name of the device on your network. The web page is then `http://<hostname>.local`. Use letters, numbers and dashes. Needs a restart. |
| **Wi-Fi Network (SSID)** | | The network you are connected to. You cannot type here. The **Reset WiFi** button erases the saved WiFi login (see the WiFi page). |
| **IP Configuration** | DHCP | Untick **Use DHCP (automatic IP)** to set **IP Address**, **Subnet Mask**, **Gateway** and **DNS Server 1/2**. Needs a restart. |
| **Protected Endpoints Password** | empty | A password for the admin pages: settings, file system, reboot and firmware update. The user name is `admin`. Empty means no password. |
| **Legacy: enable otmonitor TCP port 25238** | off | Opens TCP port 25238. Turn it on if you use OTmonitor, the Home Assistant "OpenTherm Gateway" integration or Domoticz over the network. Up to two programs can connect at once. |
| **Scheduled Nightly Restart** | off | Restarts the device once a day. Needs the time (NTP). |
| **Nightly Restart Hour (0-23)** | 4 | The hour of that restart. |

## MQTT and Home Assistant

MQTT is how the OTGW sends its values to Home Assistant and other systems. You need an MQTT broker (for example Mosquitto). The broker is the server that passes messages between devices.

**A fresh install starts with MQTT switched off.** Tick **MQTT Enabled** first, or nothing is published.

| Label | Default | What it does |
| --- | --- | --- |
| **MQTT Enabled** | off on a fresh install | Turns MQTT on or off. |
| **MQTT Broker Host/IP** | `homeassistant.local` | Name or IP address of your broker. |
| **MQTT Broker Port** | 1883 | The broker port. Change it only if your broker uses another one. |
| **MQTT User** | empty | User name for the broker. Leave it empty if your broker does not need a login. |
| **MQTT Password** | empty | Password for the broker. It is never shown again after saving. |
| **MQTT Base Topic** | `OTGW` | The start of every topic. Give each OTGW its own base topic if you run more than one. |
| **MQTT Auto-Discovery Prefix** | `homeassistant` | The prefix Home Assistant listens to for new devices. Change it only if you changed this in Home Assistant. |
| **MQTT Unique ID** | `otgw-<MAC>` | The identity of this device in Home Assistant. Do not change it. |
| **MQTT Publish On-Change** | on | Publishes a value when it changes, and repeats it from time to time. |
| **MQTT Interval** | 60 | Seconds between those repeats. If you untick **MQTT Publish On-Change**, this field is hidden and set to `0`: every message is then published (older behaviour). |
| **MQTT Separate Sources** | off | Publishes thermostat and boiler values on separate topics. |
| **MQTT Raw OpenTherm Messages** | off | Publishes every raw OpenTherm message. This floods the broker. You normally do not need it. |

More about MQTT and Home Assistant: [[Home Assistant, Homey, Domoticz and others|How-to-use-it-with-Home-Assistant,-Homey-or-Domoticz-or-others]].

## Time

| Label | Default | What it does |
| --- | --- | --- |
| **NTP Enabled** | on | Gets the time from a time server. The nightly restart needs it. |
| **NTP Timezone** | `Europe/Amsterdam` | Your time zone as a name, for example `Europe/London`. |
| **NTP Hostname** | `pool.ntp.org` | The time server. The default is usually fine. |
| **Send Time to Thermostat** | off | Sends the time to the thermostat through the OTGW. |

## Boot command

| Label | Default | What it does |
| --- | --- | --- |
| **Run Boot Command** | off | Sends the commands below to the OTGW after every start. |
| **Boot Command** | `GW=1` on a fresh install | One or more commands, separated by `;`. Each one looks like `XX=value`, for example `GW=1`. Maximum 128 characters. |

Good to know:

- A fresh install already has `GW=1` (gateway mode) in this field. But it is only sent when **Run Boot Command** is ticked.
- Do **not** put `AA=` in it. The PIC stores that command itself, so you only need to send it once. Schelte Bron (author of the PIC firmware) advises never to put an `AA` command in the boot command.
- The boot command is skipped if there is no PIC or the PIC runs diagnose firmware.
- Commands are explained on the [[commands page|How-to-send-commands-to-the-OTGW-with-MQTT-or-REST-or-Net2Ser]].

## Sensors and outputs

Switching one of these on or off, or changing a pin or trigger bit, needs a restart. Interval changes work right away. Wiring and use: [[DS18B20 sensors|Using-DS18B20-sensor-with-ESP-firmware]].

| Label | Default | What it does |
| --- | --- | --- |
| **GPIO Sensors Enabled** | off | Turns on DS18B20 temperature sensors on a free pin. |
| **GPIO Sensor Pin (SD3 = GPIO10 => 10)** | 10 | The GPIO number of that pin. |
| **GPIO Publish Interval (sec)** | 20 | How often sensor values are sent. |
| **GPIO Sensors Legacy Format** | off | The old message format. Leave it off. |
| **S0 Counter Enabled** | off | Counts pulses from an energy meter (S0 output). |
| **S0 Counter Pin (D6 = GPIO12 => 12)** | 12 | The GPIO number of the input pin. |
| **S0 Counter Interval (sec)** | 60 | How often the count is sent. |
| **S0 Counter Debounce Time (ms)** | 80 | Ignores a pulse that comes sooner than this after the previous one. |
| **S0 Pulses per kWh** | 1000 | The pulse rate of your meter. |
| **GPIO Output Trigger Enabled** | off | Switches a pin on or off with an OpenTherm status flag (for example "central heating on"). |
| **GPIO Output Pin** | 16 | The GPIO number of the output pin. |
| **GPIO Trigger Bit (0-15)** | 0 | Which status flag switches the pin. |
| **PIC Temperature Sensor** | off | Reads a temperature sensor connected to the PIC every 3 minutes and publishes it. New in 1.7.7. |

## Other

| Label | Default | What it does |
| --- | --- | --- |
| **Heartbeat LED** | on | Lets the blue LED blink. Turn it off if the light bothers you. See [[the blue LEDs|The-meaning-of-the-blue-LEDs]]. |
| **Dark Theme** | off | Dark colours for the web page. The button at the top also switches it. |

There is also an **Advanced** > **Webhook** page. It calls a web address when a boiler status flag changes. Most people never need it.

## Good to know

- Passwords are never shown again after you save. The field shows a placeholder.
- `settings.ini` is a plain text file. You can download it from **Advanced** > **File system contents**.
- Something does not work after changing a setting? Check the spelling, save, and restart the device.
