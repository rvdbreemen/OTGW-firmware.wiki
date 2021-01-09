To configure the MQTT broker you can just goto the UI.

1. Goto the UI using the local address, just launch your browser and goto: http://OTGW.local
2. Next in the UI goto the settings page (icon: gear on the right of the menu bar)
![OTGW setting page](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/OTGW-settings.png)
3. Setup your MQTT broker, username/password and OTGW maintopic
4. The just hit "Save"

This should be enough to setup the MQTT broker, if this does not work right away, then reset the ESP8266 and see if it works.

Debug using a telnet to port 23 using a Telnet client like PuTTY.

