To flash the binary release Espressif had made a simple to use flash tool. 

Just follow the steps below:
1. Download the binary release files ([OTGW-firmware.ino.bin](https://github.com/rvdbreemen/OTGW-firmware/releases/download/v0.6.0/OTGW-firmware.ino.bin) and [OTGW-firmware.spiff.bin](https://github.com/rvdbreemen/OTGW-firmware/releases/download/v0.6.0/OTGW-firmware.spiffs.bin)) [from here](https://github.com/rvdbreemen/OTGW-firmware/releases/tag/v0.6.0)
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

6. If you do not know the COM port, click on the dropdown selector to see what COM ports are available
7. Connect your NodeMCU ESP 8266 to your mini USB cable
8. Select the correct COM device and flashspeed (it depends on your machine, but it should be the newly appeared COM port)
9. Make sure you select the COM speed 115200.
9. Now put your NodeMCU into flashmode. You do this by pressing the [FLASH] button, then press the [RESET] button once, then release the [FLASH] button. Then the blue led should stay turned off. If that happens you are in flashmode (aka "waiting for download").
10. Now you can press [START] to flash the NodeMCU ESP 8266 device. Just wait and see.

Cross your fingers, and wait for a while. When done, reset, and wait for the ESP to go into the config mode (blue led will turn on solid). Then open your wifi and select the OTGW-XX-XX-XX-XX-XX wifi and you should be greeted by the Wifi configuration setup.


