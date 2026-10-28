*Nederlands: [[Nederlandse startpagina|NL-Start]]*

# OTGW-firmware wiki

🟢 **New user** · 🟡 **Tinkerer** · 🔵 **Developer**

The OpenTherm Gateway (OTGW) sits between your thermostat and your boiler. It can read and change the messages between them. The OTGW-firmware runs on a small WiFi module (an ESP8266, such as a Wemos D1 mini) on the OTGW. It gives you a web page, MQTT, a REST API and a network port. With these you can connect the OTGW to Home Assistant, Homey, Domoticz and other systems.

This wiki describes firmware 1.x. The latest release is on the [Releases page](https://github.com/rvdbreemen/OTGW-firmware/releases/latest).

## Start here (first time)

1. [[What do I need? OTGW hardware versions|Versions-of-OTGW]]
2. [[Install the firmware for the first time|How-to-install-firmware-on-your-ESP]]
3. [[Connect the OTGW to your WiFi|Configure-WiFi-settings-using-the-Web-UI]]
4. [[Configure the OTGW firmware settings|How-to-setup-another-OTGW-using-the-WebUI]]
5. [[Use with Home Assistant, Homey, Domoticz and others|How-to-use-it-with-Home-Assistant,-Homey-or-Domoticz-or-others]]

## 🟢 New users

* [[What do I need? OTGW hardware versions|Versions-of-OTGW]]: which hardware, wiring, jumpers and power.
* [[Install the firmware for the first time|How-to-install-firmware-on-your-ESP]]: put the firmware on your WiFi module.
* [[Connect the OTGW to your WiFi|Configure-WiFi-settings-using-the-Web-UI]]: first setup and changing your WiFi.
* [[Configure the OTGW firmware settings|How-to-setup-another-OTGW-using-the-WebUI]]: every setting explained.
* [[Upgrade to a new release over WiFi|Upgrade-to-new-release-using-Over-The-Air-flashing]]: update without a cable.
* [[The meaning of the blue LEDs|The-meaning-of-the-blue-LEDs]]: what the two blue LEDs tell you.
* [[Frequently asked questions|Frequently-Asked-Questions]]: answers to what people ask most.

## 🟡 Tinkerers

* [[Use with Home Assistant, Homey, Domoticz and others|How-to-use-it-with-Home-Assistant,-Homey-or-Domoticz-or-others]]: connect your home automation.
* [[Use the MQTT set commands|Using-the-MQTT-set-commands]]: change values through MQTT.
* [[Send commands to the OTGW|How-to-send-commands-to-the-OTGW-with-MQTT-or-REST-or-Net2Ser]]: MQTT, REST or the network port.
* [[Use with OTmonitor|How-to-use-with-OTmonitor]]: the desktop tool by Schelte Bron.
* [[PIC firmware: what it is and how to update it|PIC-firmware]]: the chip that talks OpenTherm.
* [[DS18B20 sensors, relay outputs and S0 counter|Using-DS18B20-sensor-with-ESP-firmware]]: extra sensors and outputs.
* [[How to debug and ask for help|How-to-debug-the-OTGW-firmware]]: logs and what to send us.

## 🔵 Developers

* [[Use the REST API|How-to-use-the-REST-API]]: the `/api/v2` endpoints.
* [[Compile the firmware yourself|How-to-compile-the-OTGW-firmware]]: build it from source.
* [[Upload files to the file system (LittleFS)|How-to-upload-files-to-LittleFS]]: change the web files on the device.

## Help

* Start with the [[Frequently asked questions|Frequently-Asked-Questions]] and [[How to debug and ask for help|How-to-debug-the-OTGW-firmware]].
* Ask on [Discord](https://discord.gg/zjW3ju7vGQ).
* Report a problem or request a feature: [GitHub issues](https://github.com/rvdbreemen/OTGW-firmware/issues).
* The OTGW design and the PIC firmware come from Schelte Bron: [otgw.tclcode.com](https://otgw.tclcode.com).
* Buy the hardware: [Nodo Shop](https://www.nodo-shop.nl).
