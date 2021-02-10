To flash the binary release use the Espressif flash tool. 

Just follow the steps below:
1. Power down the gateway and unplug the NodeMCU from the gateway. 
1. Connect the NodeMCU to your PC using a MicroUSB lead.
1. Download the binary files **OTGW-firmware.ino.bin** and **OTGW-firmware.mklittlefs.bin** [from here](https://github.com/rvdbreemen/OTGW-firmware/releases/latest)
1. Download the Espressif Flash Tool v3.8.5 directly using [(this link)](https://www.espressif.com/sites/default/files/tools/flash_download_tool_v3.8.5.zip).
1. Unpack the downloaded ZIP file and launch **flash_download_tool_3.8.5.exe**. It can take a few seconds to start.
1. Click on the **Developer Mode** button.
1. Click on the **ESP8266 DownloadTool** button.
1. When the flashtool starts up, make the following settings (see picture below)

![flash tool settings](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/2021-01-12-espresiff-flash-tool.png)

Set the following:
* first line, click on the dots [...] and select **OTGW-firmware.ino.bin**
* first line, the second box enter **[0x0]**
* second line, click on the dots [...] and select **OTGW-firmware.mklittlefs.bin**
* second line, second box enter **[0x200000]**
* set the SPI speed to **80MHz**
* set the SPI mode to **DIO**
* set flash size to **32Mbit**

6. Make sure the checkboxes are checked, otherwise they won't be flashed.
6. If you do not know the COM port, click on the dropdown selector to see what COM ports are available
7. Connect your NodeMCU ESP 8266 to your mini USB cable
8. Select the correct COM device and flash speed (it depends on your machine, but it should be the newly appeared COM port)
9. Make sure you select COM speed **921600**.
9. Now put your NodeMCU into flash mode. You do this by pressing the [FLASH] button, then press the [RST] button once, then release the [FLASH] button. Then the blue led should stay turned off. If that happens you are in flashmode (aka "waiting for download").
10. Now you can press START to flash the NodeMCU ESP 8266 device. Just wait for it to finish, if finished then press the [RST] button again.

Now continue to the initial WIFI configuration on first time flash... 
Read more here: [[Configure WIFI settings using the webui]]

# Flashing using the CLI tool: esptool.py
When you have the Arduino IDE installed, you also have the esptool.py installed, it's the commandline flash tool for ESP devices.

In that case flashing is done like this:
1. Put your NodeMCU into flashmode. You do this by pressing the [FLASH] button, then press the [RESET] button once, then release the [FLASH] button. Then the blue led should stay turned off. If that happens you are in flashmode (aka "waiting for download").
1. Press [START] to flash the NodeMCU ESP 8266 device. Just wait and see.
1. Enter `esptool.py --baud 921600 write_flash 0 OTGW-firmware.ino.bin 0x200000 OTGW-firmware.mklittlefs.bin`
1. After flashing hit the [RST] button

Or even simpler, if you have nothing installed, download the older esptool from https://github.com/igrr/esptool-ck/releases. Then the command is:
* esptool -cd nodemcu -cb 921600 -cf OTGW-firmware.ino.bin -ca 0x200000 -cf OTGW-firmware.mklittlefs.bin

