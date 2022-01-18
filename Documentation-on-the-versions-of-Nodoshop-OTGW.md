# Hardware OpenTherm Gateway

The original hardware design was by Schelte Bron back in 2009. More details: https://otgw.tclcode.com/index.html#intro

This firmware runs on an ESP8266 attached to the OTGW serial port. We recommend the Nodo Shop kit which is designed to accept a WeMos D1 Mini.
https://www.nodo-shop.nl/nl/48-opentherm-

There have been several different versions of the OTGW made by Nodo Shop:
| PCB version  | Features | Documentation |
|---|---|---|
| <2.0 | 24V | [Dutch](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Montage_aansluiten_OTGWV7.pdf)<br>[English](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV7E.pdf)  |
| 2.0  | 24V | [English](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV2.0.pdf) |
| 2.3  | 5V | [English/Dutch](https://www.nodo-shop.nl/en/index.php?controller=attachment&id_attachment=34) |

With pre-v2.3 versions of the PCB, there are jumpers that need to be set up correctly. A hint that you have not set up your hardware correctly is the software unable to find the firmware version or the inability to flash your PIC.