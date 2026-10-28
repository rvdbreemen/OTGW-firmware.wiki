*Nederlands: [[De firmware voor het eerst installeren|NL-Flashen-van-de-binary-release-naar-de-ESP]]*

# Install the firmware for the first time

🟢 **New user**

Use this page for a new ESP, or when you want to start clean. You flash the firmware over USB, from your PC or Mac.

> **Already running the firmware?** Do not use this page. Use [[Upgrade to a new release over WiFi|Upgrade-to-new-release-using-Over-The-Air-flashing]]. It keeps your WiFi and settings.

> **Warning:** the USB method below erases the whole chip. Your WiFi login and all settings are gone afterwards. That is fine for a first install. If you have settings you want to keep, download `settings.ini` first (see the upgrade page).

## What you need

- The ESP8266 board (Wemos D1 mini or NodeMCU) that sits on your OTGW.
- A USB cable that **carries data**. Many cheap cables only charge. If your PC does not see the board, try another cable first.
- A PC or Mac.
- The two files of the [latest release](https://github.com/rvdbreemen/OTGW-firmware/releases/latest):

| File | What it is |
| --- | --- |
| `OTGW-firmware-<version>.ino.bin` | The firmware: the program itself. |
| `OTGW-firmware.<version>.littlefs.bin` | The file system: the web pages. Note the dot after `OTGW-firmware`. |

`<version>` is the full version with its code, for example `1.7.7+4a15d9e`. You always need **both** files. Do not rename them.

## Prepare

1. Unplug the OTGW from its power supply.
2. Take the Wemos / NodeMCU **off** the OTGW board. Do not flash it while it sits on the board. The board and the USB port share the same serial line, and this can make the flash fail.
3. Connect the ESP to your computer with the USB cable.
4. Check that the computer sees a serial port. If not, install a driver:
   - Wemos D1 mini (CH340 chip): [CH340 driver](https://github.com/wemos/ch340_driver/raw/master/CH341SER_WIN_3.5.ZIP)
   - NodeMCU (CP210x chip): [SiLabs CP210x driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

## Option A: the flash script (easiest)

The release contains two scripts. They need no Python. The first time you use them, they download the flash tool (esptool) for you and check it.

1. Download `flash_otgw.bat` (Windows) or `flash_otgw.sh` (Mac / Linux) from the [latest release](https://github.com/rvdbreemen/OTGW-firmware/releases/latest).
2. Put the script in a folder. Put the two `.bin` files in the same folder. If you leave them out, the script downloads the latest release itself.
3. Start the script:
   - Windows: double-click `flash_otgw.bat`.
   - Mac / Linux: open a terminal in the folder and run `bash flash_otgw.sh`.
4. The script finds the USB port by itself. It shows what it will do and asks `Continue? [y/N]`. Type `y`. On Windows the question cancels itself after 30 seconds.
5. Wait until it says `Flash complete.`

Useful options: `--list-ports` shows the ports it sees. `--port <port>` picks a port yourself. `--baud <number>` sets the speed (default 460800). `--yes` skips the question.

## Option B: esptool by hand

1. Install esptool. Windows: download it from the [esptool releases](https://github.com/espressif/esptool/releases). Mac / Linux: `pip install esptool`.
2. Open a terminal in the folder with the two `.bin` files.
3. Run this command. Replace the port and the file names with your own:

```
esptool --chip esp8266 --port <port> --baud 460800 write_flash --flash_mode dio -z --erase-all 0x0 OTGW-firmware-<version>.ino.bin 0x200000 OTGW-firmware.<version>.littlefs.bin
```

- `<port>` is `COM3` or similar on Windows, and `/dev/tty.usbserial-xxxx` or `/dev/ttyUSB0` on Mac / Linux.
- `0x0` is where the firmware goes. `0x200000` is where the file system goes.
- Without `--erase-all` the old WiFi login stays on the chip. The old settings file is still replaced by the new file system.

## When flashing fails

Try these in order:

1. **Use another USB cable or port.** A charge-only cable is a common cause.
2. **Check that the board sits alone on the cable.** The Wemos must not be on the OTGW board.
3. **Lower the speed.** Use `--baud 115200` instead of 460800.
4. **Erase first.** Run `esptool --port <port> erase_flash`, then flash again.
5. **Turn off compression.** Replace `-z` with `--no-compress` (short: `-u`). Just removing `-z` is not enough, because esptool compresses by default. This is slower, but it has helped some users.
6. **Use `--flash_mode dio`.** Never use `qio`. Some boards (with a Boya flash chip) only work with `dio`. The script already does this.

Still stuck? Ask on [Discord](https://discord.gg/zjW3ju7vGQ) or read the [[Frequently Asked Questions|Frequently-Asked-Questions]].

## After flashing

1. Unplug the USB cable.
2. Put the ESP back on the OTGW board. Check the direction: it must face the same way as before.
3. Power the OTGW with its own power supply. Do not use the USB port of the ESP while it sits on the board.
4. Next step: [[Connect the OTGW to your WiFi|Configure-WiFi-settings-using-the-Web-UI]].

## Coming from a very old version?

Are you running 0.9.x or 0.10.x? Read the [upgrade guide for 0.x](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/archive/upgrade-from-0.x.md) first. This USB method erases everything, so you can go straight to the latest version.
