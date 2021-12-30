The ESP firmware directly supports one or more DS18B20 sensors you can read out using the firmware. And you can control some of the pins based on the status bits of example CH on/off or flame on/off to control a relay for example.

# Which pins are free to use on NodeMCU (v2.0) or Wemos (v2.3)
OTGW version 2.0 was not designed with this in mind, BUT you can do it anyway. You should not use any of the "in use pins". 

On V2.0 OTGW there are the following pins are NOT in use by the OTGW design.
| Pin  | GPIO  | Remark |
|---|---|---|
| D3 | 0  | |
| D6 | 12  | |
| D7 | 13  | |
| D8 | 15  | |
| SD3| 10 | Not available on Wemos D1 Mini|

Any of these pins can be used to connect your sensor. All the other pins on the NodeMCU are in use, and should not be used to connect anything. 

![reference nodemcu pinout picture](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/nodemcu-pinout-ds18b20.png)




