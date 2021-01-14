To flash the binary release Espressif had made a simple to use flash tool. 

Just follow the steps below:
1. Download the binary release files **OTGW-firmware.ino.bin** and **OTGW-firmware.spiff.bin** [from here](https://github.com/rvdbreemen/OTGW-firmware/releases/latest)
1. Download the Espressif Flash Tool v3.8.5 directly using [(this link)](https://www.espressif.com/sites/default/files/tools/flash_download_tool_v3.8.5.zip).
1. Unpack the downloaded ZIP file and launch the flashtool (a executable called: flash_download_tool_3.8.5.exe)
1. Click on the **Developer Mode** button.
1. Click on the **ESP8266 DownloadtTool** button.
1. Then the flashtool opens up, and make the following settings (see picture below)

![flash tool settings](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/2021-01-12-espresiff-flash-tool.png)

Make the following settings:
* first line, click on the dots [...] and select the **OTGW-firmware.ino.bin**
* first line, the second box enter **[0x0]**
* second line, click on the dots [...] and select the **OTGW-firmware.spiff.bin**
* second line, the second box enter **[0x200000]**
* set the SPI speed to **80MHz**
* set the SPI mode to **DIO**
* set flash size to **32Mbit**

6. Make sure that the checkboxes are checked, otherwise they won't be flashed.
6. If you do not know the COM port, click on the dropdown selector to see what COM ports are available
7. Connect your NodeMCU ESP 8266 to your mini USB cable
8. Select the correct COM device and flashspeed (it depends on your machine, but it should be the newly appeared COM port)
9. Make sure you select the COM speed **921600**.
9. Now put your NodeMCU into flashmode. You do this by pressing the [FLASH] button, then press the [RESET] button once, then release the [FLASH] button. Then the blue led should stay turned off. If that happens you are in flashmode (aka "waiting for download").
10. Now you can press [START] to flash the NodeMCU ESP 8266 device. Just wait for it to finish, if finished hit the [RESET] buttong again.

Now continue to the initial WIFI configuration on first time flash... 
Read more here: [[How to setup the OTGW firmware for the NodeMCU]]

# Flashing using the CLI tool: esptool.py
When you have the Arduino IDE installed, you also have the esptool.py installed, it's the commandline flash tool for ESP devices.

In that case flashing is done like this:
1. Now put your NodeMCU into flashmode. You do this by pressing the [FLASH] button, then press the [RESET] button once, then release the [FLASH] button. Then the blue led should stay turned off. If that happens you are in flashmode (aka "waiting for download").
1. Now you can press [START] to flash the NodeMCU ESP 8266 device. Just wait and see.
1. Then `esptool.py --baud 921600 write_flash 0 OTGW-firmware.ino.bin 0x200000 OTGW-firmware.spiffs.bin`
1. After flashing hit the [RESET] button

Or even simpler, if you have nothing installed. Then you can download the older esptool from https://github.com/igrr/esptool-ck/releases. Then the command is:
* esptool -cd nodemcu -cb 921600 -cf OTGW-firmware.ino.bin -ca 0x200000 -cf OTGW-firmware.spiffs.bin

