*Nederlands: [[Debuggen en hulp vragen|NL-Hoe-de-OTGW-firmware-te-debuggen]]*

# How to debug and ask for help

🟡 **Tinkerer** (the self-check is also fine for 🟢 new users)

A description alone is rarely enough to find a problem. A **log** is. This page shows what to capture, how, and where to send it.

> **No capture, no analysis.** A reported problem is only taken into analysis when it comes with a capture in which the problem actually happened: the OpenTherm traffic and the firmware log. A screenshot or a short description is not enough. The [capture scripts](#capture-scripts-all-in-one) below make that capture in one go.

This page covers both firmware lines. Where they differ, it says **1.x** (ESP8266, Wemos D1 mini or NodeMCU) or **2.x** (ESP32-S3, for example the LOLIN S3 Mini).

## What to capture

- Capture at least **30 minutes**, or until the problem happens.
- Start capturing *before* you trigger the problem. Then the log shows what led to it.
- Zip the files if they are large.
- Write down your **firmware version** (shown in the web UI header), your **PIC firmware version** and what you expected to happen.

Two logs help most:

1. The **firmware log** on telnet port 23: what the ESP does (WiFi, MQTT, commands).
2. The **OpenTherm log**: the messages between thermostat and boiler.

## Quick self-check

Many problems are found here, before you need any log.

1. **Power.** A weak or long USB cable and a poor power adapter are a common cause of resets. Use a good 5 V adapter of 2 A and a short cable. When the PIC restarts, the OpenTherm Monitor shows a line like `OTGW PIC restarted [6.8]`. Send `PR=Q` to ask for the reason of the last reset. The answer `B` (brown-out) means the supply voltage dropped.
2. **Read the letters in the OpenTherm log.** The log uses these letters:
   - `T` is a message from the thermostat.
   - `B` is a message from the boiler.
   - `R` is a request the gateway sent to the boiler.
   - `A` is the answer the gateway sent to the thermostat.

   If you see `T` but never `B`, the boiler does not answer. See [Schelte's firmware page](https://otgw.tclcode.com/firmware.html) for the full list.
3. **Errors.** These lines mean the gateway could not read a message:
   - `Error 01`: the signal changes too fast (off by default).
   - `Error 02`: wrong stop bit.
   - `Error 03`: a bit did not arrive when expected.
   - `Error 04`: parity error.

   One now and then is harmless. Many in a row can mean a problem with the reference voltage (`VR` command, see the [firmware page](https://otgw.tclcode.com/firmware.html)). They can also mean that the signal of the thermostat or boiler is not clean.
4. **Diagnose firmware.** If the errors stay, flash the diagnose firmware and run test 5 (voltages) and test 2 or 3 (bit timing). See [[PIC firmware: what it is and how to update it|PIC-firmware]] and [Schelte's diagnose page](https://otgw.tclcode.com/diagnose.html). Flash `gateway.hex` back afterwards.
5. **Gateway or monitor mode.** `GW=1` is gateway mode (can change messages). `GW=0` is monitor mode (only passes messages on). If everything works in monitor mode but not in gateway mode, that is useful information. Mention it when you ask for help.

## Telnet log (firmware log)

The firmware prints debug information on **TCP port 23**. Connect with any telnet client.

**Windows:**

- **PuTTY** ([putty.org](https://www.putty.org/)): connection type *Telnet* or *Raw*, host `otgw.local` (or the IP address), port `23`. To save the log: *Session > Logging > All session output*, choose a file, then connect.
- Windows 10/11 telnet client: turn on *Telnet Client* under *Turn Windows features on or off*, then run `telnet otgw.local 23`.

**Mac / Linux:**

- `nc otgw.local 23 | tee otgw-debug.log` (or `telnet otgw.local 23`).

When you connect, the firmware prints a banner with version, uptime, WiFi, memory, PIC and MQTT status. Keep it in your log.

### Keys in the telnet session

You type single keys. They are case sensitive. Press `h` for the help menu. Some keys switch a debug output on or off, so pressing the same key again turns it off.

| Key | What it does |
|---|---|
| `h` | Help menu |
| `D` | Dump of build, runtime, settings and state. Passwords show as `***`, but your WiFi name, IP address, MQTT broker and MQTT user are in it. |
| `1` | Toggle debug of OpenTherm message parsing |
| `2` | Toggle debug of the REST API |
| `3` | Toggle debug of MQTT |
| `5` | Toggle debug of the sensors |
| `a` | Send `PR=A` and refresh the PIC version |
| `F` | Send MQTT discovery for all values again |
| `q` | Read the settings again |
| `r` | Reconnect WiFi and MQTT if they are down |
| `R` | Reboot the ESP |

There is no `z` key in firmware 1.x. The table shows the 1.x keys; on 2.x press `h` for the current list.

## OpenTherm Monitor panel (web UI)

The main page of the web UI has an **OpenTherm Monitor** panel with the live OpenTherm messages.

1. Open the web UI on a laptop or desktop.
2. Find the **OpenTherm Monitor** panel and select the first tab (the live log).
3. Leave it open while the problem happens.
4. Click **Download** to save the log.

## Capture scripts (all in one)

The capture scripts collect the telnet log, the OpenTherm messages, MQTT messages, a browser log, the stored crash information and a REST snapshot in one go. Start the script *before* the problem happens and let it run until it has happened. Which scripts you use depends on your firmware line.

### Firmware 2.x (ESP32-S3)

The scripts are **inside the flash zip** of every 2.x release (`OTGW-firmware-esp32-combo-...-flash.zip`, see the [releases page](https://github.com/rvdbreemen/OTGW-firmware/releases)). Unzip the whole zip; the scripts need `otgw_capture.py` and the `vendor` folder next to them. They find or fetch Python themselves.

| Script | For | Use |
|---|---|---|
| `capture-mqtt-debug.bat` | Windows | Double-click for interactive questions, or run `capture-mqtt-debug.bat --device <gateway-ip> --broker <broker-ip>`. |
| `capture-mqtt-debug.sh` | Linux, macOS | `bash capture-mqtt-debug.sh --device <gateway-ip> --broker <broker-ip>` (`capture-mqtt-debug-macos.sh` does the same). |

- Without `--device` the script lists the gateways it finds on your network to pick from.
- Press `Q` (or Ctrl+C) to stop. `--duration <seconds>` stops by itself; `--long-run` is for captures of many hours.
- When it stops, it writes an **upload zip** (`...-upload.zip`) next to the run folder. Post that zip.
- `--help` shows all options. The PowerShell-style names of 1.x (`-DeviceHost`, `-BrokerHost`) work too.

### Firmware 1.x (ESP8266)

The scripts are separate files of every 1.x release (see the [latest release](https://github.com/rvdbreemen/OTGW-firmware/releases/latest)). They write **one transcript file**.

| Script | For | Use |
|---|---|---|
| `capture-mqtt-debug.bat` | Windows | Double-click for interactive questions, or run `capture-mqtt-debug.bat -DeviceHost <ESP-ip> -BrokerHost <broker-ip>`. Use `--help` for all options (duration, topic, user, password). |
| `capture-otgw.sh` | Linux, macOS, WSL | `bash capture-otgw.sh --device-host <ESP-ip> --broker-host <broker-ip>` (needs `bash` and `curl`; `mosquitto_sub` for the MQTT part). |
| `capture-usb-serial.bat` | Windows | Logs the ESP serial port over USB, to catch a full crash message (stack trace). It finds the COM port itself. Stop with `Q`. |

Check the capture before you share it. It contains your WiFi name, MQTT user name and broker address.

## Check MQTT

Is a value missing, or is a Home Assistant entity not updating? Look at what the firmware publishes.

- [MQTT Explorer](http://mqtt-explorer.com/): connect to your broker with the same login as the firmware. Look under your top topic (default `OTGW/`).
- Command line: `mosquitto_sub -h <broker> -u <user> -P <password> -t "OTGW/#" -v`

No data? Check broker address, port and login in the OTGW settings. A fresh install has MQTT turned off: tick "MQTT Enabled".

## OTmonitor via port 25238

You can also watch the gateway with Schelte's OTmonitor. First turn on the port in Settings (it is off by default): on 1.x **Legacy: enable otmonitor TCP port 25238**, on 2.x **Settings > OpenTherm Gateway > Legacy TCP port 25238**. In OTmonitor choose a TCP connection to the ESP address, port 25238. See [[How to use with OTmonitor]].

## Debug Information page and crash info

Open **Advanced > Debug Information**. It shows the firmware and PIC versions, uptime, number of reboots, free memory, WiFi quality and more. If the ESP restarted because of an error, the panel **Stored Crash / Reboot Diagnostics** further down shows the latest one. A screenshot or copy of this page helps when the ESP keeps rebooting.

## Ask for help

Ask in one of these places:

- **GitHub issue:** [open an issue](https://github.com/rvdbreemen/OTGW-firmware/issues). Attach your log files.
- **Discord:** [join the server](https://discord.gg/zjW3ju7vGQ) and post in the support channel. Attach your logs.

Please include:

1. Firmware version and PIC firmware version.
2. Your hardware: board version, the ESP module (Wemos D1 mini or NodeMCU on 1.x, an ESP32-S3 module such as the LOLIN S3 Mini on 2.x), boiler and thermostat type.
3. What you expected and what happened instead.
4. When it happens (always, after a reboot, at a certain time).
5. The capture (at least 30 minutes, or until the problem happens). Without it the problem cannot be analysed.

The more detail, the faster someone can help.
