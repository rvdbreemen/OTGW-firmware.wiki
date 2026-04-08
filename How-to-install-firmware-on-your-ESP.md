# How to install firmware on your ESP for the first time

Each release contains two files that both need to be flashed:

| File | What it contains |
| --- | --- |
| `ino.bin` | The firmware — all logic, MQTT, REST API, OpenTherm processing |
| `littlefs.bin` | The web interface — HTML, CSS, JavaScript, default config files |

---

## Prepare

1. If your ESP is attached to the OTGW, disconnect the gateway and unplug the ESP from the OTGW.
2. Connect the ESP to a PC or Mac using a Micro USB cable (make sure the cable supports data transfer, not just power).
3. Download the [latest release](https://github.com/rvdbreemen/OTGW-firmware/releases/latest) and rename the files:
   - The firmware file to `ino.bin`
   - The filesystem file to `littlefs.bin`

## For Windows

1. If no driver is found, try: [WeMos CH340](https://github.com/wemos/ch340_driver/raw/master/CH341SER_WIN_3.5.ZIP) or [NodeMCU / SiLabs](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers).
2. Download [esptool](https://github.com/espressif/esptool/releases/download/v4.5.1/esptool-v4.5.1-win64.zip) and unzip it.
3. Make sure `esptool` is on your path.
4. Run: `esptool write_flash 0x0 ino.bin 0x200000 littlefs.bin`

## For Mac / Linux

1. Open a terminal and navigate to the folder with the bin files.
2. Install esptool: `pip install esptool` (or follow the [official instructions](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html)).
3. Run: `esptool.py -p /dev/tty.usbserial-120 write_flash 0x0 ino.bin 0x200000 littlefs.bin`
   - Replace `/dev/tty.usbserial-120` with your actual serial port. Use `ls /dev/tty*` to find it.

## Once flashing completes

1. Several lines of information will appear as the ESP is written. The blue LED should blink rapidly then slow down.
2. Unplug the ESP and install it into your OTGW (make sure it is the right way round!), then power on the OTGW.

Now move on to [configure the WiFi settings](https://github.com/rvdbreemen/OTGW-firmware/wiki/Configure-WiFi-settings-using-the-Web-UI).

---

> **Already running v1.x and want to upgrade?** Use the faster OTA method instead: [[Upgrade to new release using Over The Air flashing]]
>
> **Upgrading from v0.9.x or v0.10.x to v1.x?** Read the [upgrade guide](https://github.com/rvdbreemen/OTGW-firmware/blob/dev/docs/upgrade-from-0.x.md) first — you can jump directly to the latest version without flashing each intermediate release.
