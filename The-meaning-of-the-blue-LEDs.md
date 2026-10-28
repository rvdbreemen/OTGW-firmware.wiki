*Nederlands: [[De betekenis van de blauwe LEDs|NL-De-betekenis-van-de-blauwe-LEDs]]*

# The meaning of the blue LEDs

🟢 **New user**

The OTGW has two blue LEDs on the WiFi module. They show what the firmware is doing. This page explains what you should see. It also explains what is wrong when you see something else.

* **LED1** is next to the antenna (GPIO2). It shows that the firmware is alive.
* **LED2** is on the NodeMCU board (GPIO16). It shows that messages arrive from the OTGW.
* A **Wemos D1 mini** (boards from version 2.3) has only one LED. You see LED1 only.

## 1. Start-up

Right after power-on or a reset, the firmware starts like this:

1. Both LEDs turn on.
2. The firmware connects to your WiFi. LED1 stays on while it does this. It can take up to two minutes if the WiFi is slow or far away.
3. When WiFi works (and the clock sync is started), LED1 blinks 3 times and turns off.
4. The firmware starts its other services: telnet, the web server, MQTT and more. It also resets the PIC.
5. When start-up is complete, LED2 blinks 3 times and turns off.

The time this takes depends on your WiFi. Do not count on a fixed number of seconds.

### Things that can go wrong at start-up

* **Both LEDs stay on for a long time.** The firmware cannot connect to your WiFi. If it has no usable WiFi settings, it opens its own setup network for up to 4 minutes. Connect to it and set up your WiFi: see [[Connect the OTGW to your WiFi|Configure-WiFi-settings-using-the-Web-UI]]. If the setup time runs out, the firmware restarts and tries again.
* **LED1 stays on for more than a few seconds, then goes off.** WiFi is slow to connect. Your signal may be weak. Move the OTGW closer to the router, or find a better place for it.
* **LED2 stays on.** Start-up has not finished. Wait a little. If it never finishes, see "Boot loops" below.

## 2. Normal operation

When everything works, both LEDs blink on their own:

* **LED1** toggles about once per second. This is the heartbeat of the firmware. If it stops, the firmware is stuck, and the hardware watchdog resets the module.
* **LED2** toggles each time a line arrives from the PIC. That is each OpenTherm message the gateway reports. If your thermostat and boiler are connected and talking, LED2 blinks all the time. The speed depends on how often they talk.
* While the PIC is being flashed, LED2 flickers as the data goes to the PIC. LED1 keeps its heartbeat.

### Switch the heartbeat off

You can stop the blinking. Open the web page, go to **Settings** and untick **Heartbeat LED**. Then the LEDs stay off during normal operation. At start-up the LEDs still turn on, but the two "blink 3 times" steps are skipped: the LEDs just turn off.

## Boot loops

A boot loop means that the module restarts again and again. You see the LEDs turn on, blink 3 times and turn off. A few seconds later this all happens again.

What to do:

1. Check the power first. A weak adapter or a long thin cable is a common cause. See [[What do I need? OTGW hardware versions|Versions-of-OTGW]].
2. Describe exactly what the LEDs do. A short video helps.
3. Capture the debug log from telnet port 23. How: [[How to debug and ask for help|How-to-debug-the-OTGW-firmware]].
4. If the module restarts too fast, you cannot capture the log over the network. Take the module off the OTGW board and connect only the module to your computer by USB. Open its serial port and watch what happens during start-up. The release has a helper for this on Windows: `capture-usb-serial.bat`. The telnet debug log does not go to USB, so you see less there.
5. Cannot explain what you see? Ask on [Discord](https://discord.gg/zjW3ju7vGQ) or open a [GitHub issue](https://github.com/rvdbreemen/OTGW-firmware/issues), and include the log.
