The ESP firmware directly supports one or more DS18B20 sensors you can read out using the firmware. And you can control some of the pins based on the status bits of example CH on/off or flame on/off to control a relay for example.

# Which pins are free to use on NodeMCU
First off, the OTGW version 2.0 was not designed with this in mind, BUT you can do it anyway. You need to bend your NodeMCU pin so it does not connect, and you should not use any of the "in use pins". 

So on V2.0 OTGW there are the following pins NOT in use by the OTGW design: D0, D3, D4, D6, D7, D8, SD0-3 and AD0.

Any of these pins can be used for to connect your sensor to. All the other pins on the NodeMCU are in use, and should not be used to connect anything to.




