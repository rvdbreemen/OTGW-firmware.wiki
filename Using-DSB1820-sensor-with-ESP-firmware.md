The ESP firmware directly supports one or more DS18B20 sensors you can read out using the firmware. And you can control some of the pins based on the status bits of example CH on/off or flame on/off to control a relay for example.

# Temperature sensor and Relay control
So the firmware can use the free GPIO pins on the ESP 8266 to read a DS18B20 or control a relay for switching purposes. For this you have to use a free pin on the ESP, since not all pins are used you may any of those pins, it's been made configurable in the Webui settings page. 

# Available pins of ESP
OTGW version 2.0 was not designed with this in mind, BUT you can do it anyway. You should not use any of the "in use pins".  The OTGW version 2.3 has additional holes next to all pins, so you can easily solder your wires. 

On PCB the following pins are free for use in the OTGW design, all other pins are used to control or communicate with the PIC of LEDs.
| Pin  | GPIO  | NodeMCU (v2.0) | Wemos D1 mini (v2.3) | Remark |
|---|:-:|:-:|:-:|---|
| D3 | 0  | X | X| |
| D6 | 12  |X | X| |
| D7 | 13  |X | X| |
| D8 | 15  | X | X| |
| SD3| 10 | X | | Not available on Wemos D1 Mini|

Any of these pins can be used to connect your sensor. All the other pins on the NodeMCU are in use, and should not be used to connect anything. 

# Pinout of NodeMCU 
Red circles mark the free pins on NodeMCU. The design of v2.0 (and before) had no use for the free pins, so the pins are not connected to anything on the board itself. Probably it is best to solder a wire to the NodeMCU, the alternative would be to take out the NodeMCU and bend the pin so you have better access. Either way, it's up to you.
![pinout picture of nodemcu](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/nodemcu-pinout-ds18b20.png)


# Pinout of Wemos D1 Mini
Red circles mark the free pins on Wemos D1 Mini. With the PCB version 2.3 you have additional holes on the PCB you can use to solder your wires too, this was done to make it easier to access the free pins for just this purpose.
![pinout picture of wemos d1 mini](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/wemosd1mini-pinout-ds18b20.png)




