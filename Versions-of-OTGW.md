*Nederlands: [[Wat heb ik nodig? OTGW-hardwareversies|NL---Documentatie-van-nodoshop-hardware-revisies]]*

# What do I need? OTGW hardware versions

🟢 **New user**

This page tells you which hardware you need to run the OTGW-firmware. It also shows how to connect it, and what to check when it does not start. It describes the Nodo Shop OTGW kit.

## What the parts do

* The **OpenTherm Gateway (OTGW)** is a circuit board designed by Schelte Bron in 2009. It sits between your thermostat and your boiler. A chip on it, the **PIC**, reads and changes the OpenTherm messages. More about the original design: [otgw.tclcode.com](https://otgw.tclcode.com/index.html#intro).
* The board itself has no WiFi. For WiFi you add a **WiFi module** with an **ESP8266** chip. This firmware runs on that module.
* The firmware supports the **Wemos D1 mini** and the older **NodeMCU**. Nodo Shop used the NodeMCU on boards up to version 2.0 and the Wemos D1 mini from version 2.3 on.
* You fit **one** network module on the board: either the WiFi module or the Ethernet module (USR-TCP232-T2). The Ethernet module has no ESP8266 chip. This firmware does not run on it, so you get no web page, MQTT or REST API with it. You can still use OTmonitor or the Home Assistant OpenTherm Gateway integration with an Ethernet module.

## Before you start

* The ESP8266 only supports **2.4 GHz** WiFi. It cannot connect to a 5 GHz network. If your router uses one name for both bands and the OTGW does not connect, try a separate 2.4 GHz network name.
* Your thermostat and your boiler must both speak **OpenTherm**. A plain on/off thermostat (two wires, no OpenTherm) does not work. You can check a boiler or thermostat on Schelte's [equipment matrix](https://otgw.tclcode.com/matrix.cgi). This matrix only lists devices for which someone uploaded a log. It is not a guarantee, and a device that is not listed can still work.
* The OTGW needs its own **power**. It cannot take its power from the OpenTherm wires. What you need depends on the board version:
  * **Version 2.3 and later:** power over the USB-B connector of the board. Use a good 5 V USB adapter and a short cable. The manual asks for at least 500 mA. A stronger adapter, for example 2 A, is safer, because the WiFi module uses extra current.
  * **Before 2.3:** a separate DC power supply of 19 to 24 V (centre pin positive). See the manual of your board.

  A weak power supply or a long, thin cable is a common cause of random resets.

## Wiring

The OTGW goes between the thermostat and the boiler. The board has two connections: one for the thermostat and one for the boiler.

1. Switch off the heating system before you touch the wires.
2. Connect the two wires of the boiler to the **Boiler** contacts.
3. Connect the two wires of the thermostat to the **Therm** contacts.
4. **Polarity does not matter.** It does not matter which of the two wires goes to which contact. But do not swap the Boiler and Therm connectors.

Does your setup have a **boiler module** (a box between thermostat and boiler, for example a Honeywell T6 with an Intergas boiler)? Then put the OTGW between the boiler and that module. Do not put it between the module and its display.

A thermostat without a boiler usually does not work with the gateway firmware. The thermostat then gets no replies.

## Board versions and jumpers

Nodo Shop made several versions of the board. The version number is printed on the board.

| PCB version | Documentation |
|---|---|
| Before 2.0 | [Dutch](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Montage_aansluiten_OTGWV7.pdf), [English](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV7E.pdf) |
| 2.0 | [English](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV2.0.pdf) |
| 2.3 and later | [English](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV2.3.pdf), [English and Dutch, 1x4 layout](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV2.3_1x4_EN_NL.pdf), [2x2 layout](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV2.3_2x2.pdf) |

Notes on the board:

* **Boards before 2.3 have jumpers** (for the RX and TX lines to the WiFi module). Set them as the manual of your version says. With a wrong jumper setting the firmware cannot talk to the PIC. You see this when the firmware does not find the PIC version, or when you cannot flash the PIC.
* **Version 2.3 and later needs no jumpers** for this.
* **The USB jumper must not be fitted for normal use.** It is only for working on the PIC through USB.
* Solder all pins of the Wemos D1 mini and press it firmly into its socket. A loose module gives random errors.
* Do not power the board through the USB port of the Wemos while it sits on the OTGW board. The serial line is shared, and the power then does not go through the fuse of the board. For flashing over USB, take the Wemos off the board first (see [[Install the firmware for the first time|How-to-install-firmware-on-your-ESP]]).
* Not every Wemos D1 mini is the same. The Nodo Shop manual warns that some have a small 3.3 V regulator. A Wemos D1 mini from Nodo Shop is known to fit.

## Next step

[[Install the firmware for the first time|How-to-install-firmware-on-your-ESP]]
