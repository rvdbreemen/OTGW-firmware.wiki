Op de instellingen pagina, kan je de instellingen doen van de firmware, zoals de hostnaam en de MQTT instellingen om te koppelen met de MQTT broker.

![Settings page](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/2021-01-12-settings-page.png)

1. You can leave the default OTGW, but in case you want to have more than one OTGW based NodeMCU device setup or simply want another name for your device. Change it here. 
2. The MQTT settings can be setup here, the following parameters: MTTQ broker address (by name or IP), the MQTT port can be changed (default: 1883), username/password and finally the top topic for this firmware. Important again if you implement multiple OTGW devices in one setup.
3. After setting up, hit the [SAVE] button, so the settings are stored in the devices flash. 
4. Just to make sure, hit the [RESET] button. 

If you now go [BACK] or goto the [http://otgw.local](http://otgw.local) you will see the OpenTherm webui to monitor your boiler and thermostat in realtime. Enjoy!

# Can I turn off the MQTT integration?
Yes, you can do that. Simple remove the MQTT broker hostname, and it will no longer try to connect to an MQTT broker. It is as simple as that.


