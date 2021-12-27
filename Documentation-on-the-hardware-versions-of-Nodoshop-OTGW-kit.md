# Hardware OpenTherm Gateway

The original hardware design was done by Schelte Bron back in 2009. More details on the original work is found here: https://otgw.tclcode.com/index.html#intro

The Nodoshop hardware can be found here: 
https://www.nodo-shop.nl/nl/opentherm-gateway/188-opentherm-gateway.html

Over time we have seen different versions of the OTGW PCB made by Nodoshop:
| PCB version  | Features | Documentation |
|---|---|---|
| 1.x  | 24V adaptor  | [Dutch](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Montage_aansluiten_OTGWV7.pdf)<br>[English](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV7E.pdf)  |
| 2.0  | 24V adaptor  | [English](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV2.0.pdf) |
| 2.3  | 5V adaptor  | [English/Dutch](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV2.3_1x4_EN_NL.pdf) |

With pre-v2.3 versions of the PCB, there are jumpers that need to be set up correctly. A hint that you have not set up your hardware correctly is the software unable to find the firmware version or the inability to flash your PIC.