To install firmware on your ESP using `esptool.exe`:

1. If your ESP is already on the OTGW, power down the gateway and unplug the ESP from the OTGW.
1. Connect the ESP to a Windows PC using a Micro USB lead.
1. If no driver is found, install the correct driver: [WeMos](https://github.com/wemos/ch340_driver/raw/master/CH341SER_WIN_3.5.ZIP) or [NodeMCU](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers).
1. Use `mode|for /f "tokens=4" %a in ('findstr COM') do @echo %a` to identify your COM port, for example `COM3`
1. Download both .bin files from [the release page](https://github.com/rvdbreemen/OTGW-firmware/releases/latest), then [download](https://github.com/igrr/esptool-ck/releases/download/0.4.13/esptool-0.4.13-win32.zip) and unzip `esptool.exe`.
1. Rename the .bin files to `ino.bin` and `fs.bin` and place them in the same directory as `esptool.exe`.
1. Run `esptool -cp COM3 -cb 921600 -cf ino.bin -ca 0x200000 -cf fs.bin` to program your ESP (takes a minute or two).
1. You should see a series of lines ending with `[ 100% ]`. The blue light should blink fast during programming then slowly.
1. Unplug the ESP and install into your OTGW (be sure it's the right way round!), then power on the OTGW.

If you prefer to use the GUI:
1. Download the Espressif Flash Tool directly using [(this link)](https://www.espressif.com/en/support/download/other-tools).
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

9. Make sure the checkboxes are checked, otherwise, they won't be flashed.
1. If you do not know the COM port, click on the dropdown selector to see what COM ports are available
1. Connect your ESP 8266 devkit to your (mini) USB cable
1. Select the correct COM device and flash speed (it depends on your machine, but it should be the newly appeared COM port)
1. Make sure you select COM speed **921600**.
1. Now put your ESP board into flash mode. You do this by pressing the [FLASH] button, then press the [RST] button once, then release the [FLASH] button. Then the blue led should stay turned off. If that happens you are in flash mode (aka "waiting for download").
1. Now you can press START to flash the ESP board. Just wait for it to finish, if finished then press the [RST] button again.

Now continue to the initial WIFI configuration on first-time flash... 
Read more here: [[Configure WiFi settings using the Web UI]]

if you prefer to use `esptool.py` which comes with Arduino IDE:
1. If you have a NodeMCU, put your ESP into flash mode by pressing the [FLASH] button, then press the [RESET] button once, then release the [FLASH] button. Then the blue led should stay turned off. If that happens you are in flash mode (aka "waiting for download").
1. Enter `esptool.py --baud 921600 write_flash 0 ino.bin 0x200000 fs.bin`




