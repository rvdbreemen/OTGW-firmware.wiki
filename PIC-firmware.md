*Nederlands: [[PIC-firmware: wat het is en hoe je het bijwerkt|NL-PIC-firmware]]*

# PIC firmware: what it is and how to update it

🟡 **Tinkerer**

**Short answer:** if your gateway works, you do not need to update the PIC firmware. Update only when you need a fix or a feature from the [changelog](https://otgw.tclcode.com/changelog.html).

## What is the PIC?

The OpenTherm Gateway has two brains:

- The **PIC**: a small chip that talks OpenTherm to your boiler and thermostat. It runs the firmware written by Schelte Bron. Commands such as `TT=`, `CS=` and `GW=` are handled here.
- The **ESP** (Wemos D1 mini or NodeMCU): runs *this* project. It gives you the web UI, MQTT and the REST API.

These are two separate pieces of software. **Flashing the ESP firmware does not update the PIC.** The PIC firmware has its own version number.

## Which PIC do I have?

There are two chips:

| Chip | Gateway firmware | Where |
|---|---|---|
| PIC16F88 | 5.x or older (the ESP ships 5.8, and 4.3 as an extra file) | older boards |
| PIC16F1847 | 6.x (the ESP ships 6.8) | newer boards |

The ESP firmware finds out which chip you have from the PIC firmware version. The web UI only offers hex files that fit your chip.

## Three kinds of PIC firmware

| Firmware | What it is for |
|---|---|
| **gateway** | Normal use. Sits between thermostat and boiler. This is what you want. |
| **interface** | For experiments. The OTGW no longer acts as a gateway. You send the raw OpenTherm messages yourself (for example `901B0A00`), so you need a program that does this. |
| **diagnose** | A temporary test firmware to find hardware problems. |

The PIC holds **one** of these at a time. Flashing `diagnose` or `interface` replaces `gateway`. When you are done, flash `gateway.hex` again.

## Which version is installed?

Pick one:

- Open **Advanced > PIC firmware**. The top shows "PIC Device:", "PIC Type:" and "PIC Firmware Version:".
- Open **Advanced > Debug Information** and look for "PIC Firmware Version" and "PIC Firmware Type".
- Send the command `PR=A` (see [[How to send commands to the OTGW with MQTT or REST or Net2Ser|How-to-send-commands-to-the-OTGW-with-MQTT-or-REST-or-Net2Ser]]). The PIC answers with its welcome message, for example `OpenTherm Gateway 6.8`.

## Update the PIC from the web UI

The update has two steps: first **download** the file to the ESP, then **flash** it into the PIC.

1. Open **Advanced > PIC firmware**.
2. Look at the banner. It checks for a new version when you open the page. If there is one, it says: "New PIC firmware available: X → Y. Click ↺ to download, then ↓ to flash."
3. In the row of the file you want (for example `gateway.hex`), click the refresh icon ↺. Its tooltip is "Update firmware from web". The ESP downloads the file from otgw.tclcode.com and stores it in its file system. The PIC does not change yet.
4. Check that the version in the row is now the new one.
5. Click the install icon ↓ in the same row. Its tooltip is "Install firmware onto pic".
6. Wait. The page shows "Flashing ... : N%" and then "Successfully flashed to ...". Do not remove power during this.

Good to know:

- The download uses plain HTTP, so do this only on your own network.
- The ESP already holds a set of hex files, so step 3 is only needed to get a newer version.
- "Could not check for updates" means the check failed. Usually the ESP could not reach otgw.tclcode.com. It also shows when the ESP does not know which PIC it has.

## Diagnose firmware

Since firmware 1.7.6 the web UI has a **Diagnose** page. It appears in the Advanced menu only when the PIC runs `diagnose` firmware.

1. On **Advanced > PIC firmware**, flash `diagnose.hex`.
2. Open **Advanced > Diagnose**. The page opens by itself the first time.
3. Type a test number in the box and press Enter (or click Send).
4. [Schelte's diagnose page](https://otgw.tclcode.com/diagnose.html) explains every test. In short: tests 1 to 3 run until you press Enter in an empty box. Test 5 asks for a reference voltage. Test 4 needs a loop between the two interfaces and interrupts the traffic between thermostat and boiler.
5. When you are done, go back to **Advanced > PIC firmware** and flash `gateway.hex`. The Diagnose page disappears when the gateway firmware is detected again.

## When a flash fails

After a failed flash the PIC may no longer answer the ESP. The fix is to put the gateway firmware back:

1. Open **Advanced > PIC firmware**.
2. Flash `gateway.hex` again with the install icon ↓.

This only works while the ESP still knows which PIC you have. If the ESP cannot tell (for example after a restart), it shows "no pic found" and cannot pick the right file. If that happens, or the flash fails again, ask for help (see [[How to debug and ask for help|How-to-debug-the-OTGW-firmware]]). Say which PIC firmware you had before and what the page showed.

## Updating with OTmonitor (alternative)

OTmonitor can also flash the PIC (File > Firmware upgrade), but it is riskier:

- Use a **stable** connection. A WiFi drop during the flash can corrupt the PIC.
- The safest way is USB with the Wemos **removed** from the board. The Wemos can send commands that disturb the flash.

For most people the web UI is the better choice. See also [[How to use with OTmonitor]].

## More information

- Repo guide: [PIC_FIRMWARE_EN.md](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/guides/PIC_FIRMWARE_EN.md). Its menu names differ a little from the current web UI, so follow the steps on this page.
- Schelte Bron's pages: [firmware](https://otgw.tclcode.com/firmware.html), [changelog](https://otgw.tclcode.com/changelog.html), [download](https://otgw.tclcode.com/download.html), [diagnose](https://otgw.tclcode.com/diagnose.html).
