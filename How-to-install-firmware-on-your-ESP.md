To install firmware on your ESP using `esptool.exe`:

1. If your ESP is already on the OTGW, power down the gateway and unplug the ESP from the OTGW.
1. Connect the ESP to a PC using a Micro USB lead. If no driver, try: [WeMos](https://github.com/wemos/ch340_driver/raw/master/CH341SER_WIN_3.5.ZIP) or [NodeMCU](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers).
1. Download both .bin files from [our github](https://github.com/rvdbreemen/OTGW-firmware/releases/latest) and also [esptool](https://github.com/igrr/esptool-ck/releases/download/0.4.13/esptool-0.4.13-win32.zip) (you will need to unzip it).
1. Rename the .bin files to `ino.bin` and `fs.bin`. Make sure `esptool.exe` is on your path.
1. Identify your ESP port, e.g. on Windows try `mode|for /f "tokens=4" %a in ('findstr COM') do @echo %a`.
1. Run `esptool -cp COM3 -cd nodemcu -cb 921600 erase_flash -cf ino.bin -ca 0x200000 -cf fs.bin` (replace `COM3` with ESP port).
1. You should see a series of lines ending with `[ 100% ]`. The blue light should blink fast during programming then slowly.
1. Unplug the ESP and install into your OTGW (be sure it's the right way round!), then power on the OTGW.