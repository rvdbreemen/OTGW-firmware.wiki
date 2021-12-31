The ESP firmware directly supports one or more DS18B20 sensors you can read out using the firmware. And you can control some of the pins based on the status bits of example CH on/off or flame on/off to control a relay for example.

# Available pins
OTGW version 2.0 was not designed with this in mind, BUT you can do it anyway. You should not use any of the "in use pins".  The OTGW version 2.3 has additional holes next to all pins, so you can easily solder your wires. 

On PCB the following pins are NOT in use by the OTGW design.
| Pin  | GPIO  | NodeMCU (v2.0) | Wemos D1 mini (v2.3) | Remark |
|---|:-:|:-:|:-:|---|
| D3 | 0  | X | X| |
| D6 | 12  |X | X| |
| D7 | 13  |X | X| |
| D8 | 15  | X | X| |
| SD3| 10 | X | | Not available on Wemos D1 Mini|

Any of these pins can be used to connect your sensor. All the other pins on the NodeMCU are in use, and should not be used to connect anything. 

# Pinout of NodeMCU 
![pinout picture of nodemcu](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/nodemcu-pinout-ds18b20.png)

# Pinout of Wemos D1 Mini
![pinout picture of wemos d1 mini](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/wemosd1mini-pinout-ds18b20.png)




