*Nederlands: [[Gebruik met OTmonitor|NL-Hoe-te-gebruiken-met-OTmonitor]]*

# Use with OTmonitor

🟡 **Tinkerer**

OTmonitor is the desktop program by Schelte Bron (the author of the OTGW PIC firmware). It shows the OpenTherm traffic and lets you send commands. You can connect it to the OTGW over your network. Program and manual: https://otgw.tclcode.com/otmonitor.html

## Before you start: switch the port on

The network port for OTmonitor is **off by default**.

1. Open the OTGW web UI and go to **Settings**.
2. Tick **Legacy: enable otmonitor TCP port 25238**.
3. Click **Save** at the bottom and wait for "Saving changes... SUCCESS".

## Connect

1. Download and start OTmonitor.
2. Press `F5` (menu: Options > Settings) and click **Connection**.
3. Choose the **TCP** connection.
4. Enter `otgw.local` or the IP address of your OTGW. If `otgw.local` does not work on Windows, use the IP address.
5. Enter remote port `25238`.
6. Click **Connect**.

If it works, you see the OpenTherm messages in OTmonitor.

## Good to know

- **Two clients at once.** The port accepts 2 connections (since version 1.7.6). For example OTmonitor and Domoticz together. Both receive everything. They take turns to send. While one is sending, a command from the other may wait up to 0.1 second. Then it is sent in full.
- **Port 23 is not this port.** Port 23 is telnet for debug output.
- **Summary mode (`PS=1`).** Some programs send `PS=1`. The OTGW then sends summary lines instead of raw messages. The firmware understands this and still publishes the values to MQTT. See [[Use with Home Assistant, Homey, Domoticz and others|How-to-use-it-with-Home-Assistant,-Homey-or-Domoticz-or-others]].
- **Home Assistant.** The built-in "OpenTherm Gateway" integration uses this same port. Do not combine it with MQTT.

## Updating the PIC firmware with OTmonitor

OTmonitor can update the PIC firmware, but it is **discouraged over WiFi**. If the WiFi connection drops in the middle of the update, the update can fail.

The safe way is the OTGW web UI itself: go to **Advanced > PIC firmware**. See [[PIC firmware|PIC-firmware]].

If you still use OTmonitor:
- Use a stable WiFi connection, or
- connect over USB, with the Wemos removed from the OTGW board.
