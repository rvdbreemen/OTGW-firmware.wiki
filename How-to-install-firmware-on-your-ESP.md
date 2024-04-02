To install firmware on your ESP

1. If your ESP is attached to the OTGW, disconnect the gateway then unplug the ESP from the OTGW.
1. Connect the ESP to a PC using a Micro USB lead. If no driver, try: [WeMos](https://github.com/wemos/ch340_driver/raw/master/CH341SER_WIN_3.5.ZIP) or [NodeMCU](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers).
1. Download [.bin files](https://github.com/rvdbreemen/OTGW-firmware/releases/latest) and [esptool](https://github.com/espressif/esptool/releases/download/v4.5.1/esptool-v4.5.1-win64.zip) (you will need to unzip it).
1. Rename the .bin files to `ino.bin` and `fs.bin`. Make sure `esptool` is on your path.
1. Type `esptool write_flash 0x0 ino.bin 0x200000 fs.bin` 
1. Several lines of information will appear as the ESP is written. The blue light should blink fast then slowly.
1. Unplug the ESP and install into your OTGW (be sure it's the right way round!), then power on the OTGW.

Now move on to [configure the wifi](https://github.com/rvdbreemen/OTGW-firmware/wiki/Configure-WiFi-settings-using-the-Web-UI).