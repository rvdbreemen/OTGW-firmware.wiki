On the setting page seen below, you can setup the device hostname and the MQTT settings to connect to an MQTT broker.

![Hostname of OTGW gateway](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/OTGWsettings-hostname.png)

1. You can leave the default OTGW, but in case you want to have more than one OTGW based NodeMCU device setup or simply want another name for your device. Change it here. 

![MQTT settings](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/OTGWsettings-mqtt.png)

1. The MQTT settings can be set up here, the following parameters: MTTQ broker address (by name or IP), the MQTT port can be changed (default: 1883), username/password, and finally the top topic for this firmware. _Important again if you implement multiple OTGW devices in one setup._
1. You can change the home assistant prefix. You **only** do that if you change your home assistant setup, normally this default is good. 

![MQTT settings](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/OTGWsettings-ntp.png)

1. Also you can modify your timezone here, and even disable the NTP function completely when you have firewalled your device to the internet.
1. You can setup your own NTP server (e.g. local router or an alternative NTP server of your choice)

![MQTT settings](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/OTGWsettings-blueled.png)

1. To turn of the blue blinking status led, you can disable it here. 

![MQTT settings](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/OTGWsettings-gpiosensor.png)

1. This enables you to setup Dallas-type temperture sensors DS18B20 on your ESP8266 pins that are free. This requires some hacking of your pins, like bending them. 

![MQTT settings](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/OTGWsettings-gpiooutput.png)
 
1. This enables you to control free pins on your ESP devkit that are unused, based on a the statusbit of message 0 of the OpenTherm protocol.

![MQTT settings](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/OTGWsettings-bootcmd.png)

1. This enabled you to setup boot time commands. They are send after every reboot of your OTGW / ESP 8266. You can send multiple commands using the ";" as a seperator. So sending `AA=28;MM=100;GW=1`. Would send the following commands to OTGW: `AA=28`, `MM=100` and `GW=1`.


#Saving your configuration changes
1. To finish setting up the firmware, just hit the [SAVE] button. The settings are stored in the devices flash memory. 
1. Just to make sure, hit the [RESET] button. 

If you now go [BACK] you will see the OpenTherm WebUI to monitor your boiler and thermostat in real time. Enjoy!

# Can I turn off the MQTT integration?
Yes, you can just uncheck the MQTT enable. All MQTT messages are stopped.

