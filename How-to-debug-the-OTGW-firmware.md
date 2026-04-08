# How to debug the OTGW firmware

When reporting an issue, always include logs. A description alone rarely provides enough information to diagnose a problem. In most cases, capture **10 to 30 minutes** of logging while the issue is occurring or reproducible.

There are two complementary log sources:

1. **Telnet log** — real-time firmware output, the most useful for diagnosing issues
2. **OpenTherm Monitor download** — browser-captured log of OpenTherm traffic from the web UI

Capture both if possible, and share them via [Discord](https://discord.gg/t7UjUGFEdP) or a [GitHub issue](https://github.com/rvdbreemen/OTGW-firmware/issues).

---

## Telnet log (firmware log)

The firmware outputs continuous debug information on **TCP port 23**. Connect with any Telnet client.

### Windows

- **PuTTY** (recommended): Download from <https://www.putty.org/>. Set connection type to _Raw_ or _Telnet_, host to `otgw.local` (or the IP address), port `23`.
- **Built-in Telnet** (Windows 10/11): Enable via _Turn Windows features on or off_ > _Telnet Client_, then run `telnet otgw.local 23` in a Command Prompt.

### Mac / Linux

- **Ghostty**: Download from <https://ghostty.org/> and connect with `telnet otgw.local 23`.
- **Built-in**: Open a terminal and run `telnet otgw.local 23` or `nc otgw.local 23`.

### Saving the log

In PuTTY: go to _Session_ > _Logging_, set log type to _All session output_, and choose a file before connecting. On Mac/Linux: `telnet otgw.local 23 | tee otgw-debug.log`.

---

## OpenTherm Monitor log (web UI)

From v1.0.0 onward, the web interface includes an **OpenTherm Monitor** panel on the main dashboard. It shows live OpenTherm traffic in real time.

To capture a log:

1. Open the OTGW web UI in a browser on a laptop or desktop.
2. On the main dashboard, find the **OpenTherm Monitor** panel and select the first tab (live log).
3. Let it run while the issue occurs.
4. Click the **Download** button to save the log to your browser's download folder.

---

## Checking MQTT with MQTT Explorer

If your issue involves MQTT — missing values, wrong topics, or Home Assistant entities not updating — use [MQTT Explorer](http://mqtt-explorer.com/) to verify what the firmware is publishing.

1. Install MQTT Explorer on your PC.
2. Connect it to your MQTT broker using the same credentials as the OTGW firmware.
3. You should see data arriving under your configured MQTT topic (default: `OTGW/`).

![MQTT explorer screenshot](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/MQTTexplorer1.png)

If no data appears, check that the broker address, port, and credentials in the OTGW settings match your broker.

---

## Reporting a bug or asking for help

If you cannot solve the problem yourself, or you believe you have found a bug:

- **GitHub Issues**: [Open an issue](https://github.com/rvdbreemen/OTGW-firmware/issues) — attach your log files directly to the issue.
- **Discord**: Join the community and post your logs in the appropriate channel.

Always include: firmware version, a description of the problem, and the log files. The more context you provide, the faster the problem can be diagnosed.
