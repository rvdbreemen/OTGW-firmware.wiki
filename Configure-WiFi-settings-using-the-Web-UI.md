After first flash, or, when you alter your WiFi network, then you need to configure your wifi settings.

1. Wait for the ESP to go into the AP config mode.
1. Open your WiFi setting (smartphone or computer)
1. Then select **OTGW-XX-XX-XX-XX-XX**
1. A configuration screen should pop up. If this does not happen, just go to **192.168.4.1**
1. Now simply configure your WiFi setup.
1. After the device is connected to WiFi, connect to the WebUI and goto [http://otgw.local](http://otgw.local)
1. Known issue: Multicast DNS doesn't work for all, then find out the IP address by looking at the serial output (9600 baud) while connected to USB. It will tell you the IP address on boot

In the Web UI you can go to Settings by clicking: 
![settings icon](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/2021-01-12-settings-icon.png)

Read more on how to continue to setup the OTGW firmware on the ESP 8266.


