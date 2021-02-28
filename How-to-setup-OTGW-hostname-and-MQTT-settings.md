On the setting page seen below, you can setup the device hostname and the MQTT settings to connect to an MQTT broker.

![Settings page](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/OTGW-settings.png)

1. You can leave the default OTGW, but in case you want to have more than one OTGW based NodeMCU device setup or simply want another name for your device. Change it here. 
1. The MQTT settings can be setup here, the following parameters: MTTQ broker address (by name or IP), the MQTT port can be changed (default: 1883), username/password and finally the top topic for this firmware. Important again if you implement multiple OTGW devices in one setup.
1. You can change the homeassistant prefix. You **only** do that if you change your home assistant setup, normally this default is good. 
1. Also you can modify your timezone here, and even disable the NTP function completly, when you have firewalled your device to the internet.
1. To finish setting up the firmware, just hit the [SAVE] button. The settings are stored in the devices flash memory. 
1. Just to make sure, hit the [RESET] button. 

If you now go [BACK] or goto the [http://otgw.local](http://otgw.local) you will see the OpenTherm webui to monitor your boiler and thermostat in realtime. Enjoy!

# Can I turn off the MQTT integration?
Yes, you can just uncheck the MQTT enable. All MQTT messages are stopped.

