*Nederlands: [[Bijwerken naar een nieuwe versie via wifi|NL-Bijwerken-via-Over-The-Air-flashing]]*

# Upgrade to a new release over WiFi

🟢 **New user**

Use this page when the firmware already runs and you want a newer version. You upload the new files through the web page of the OTGW. You need no USB cable. Your WiFi login stays, and your settings are kept.

> **New device, or not running the firmware yet?** Use [[Install the firmware for the first time|How-to-install-firmware-on-your-ESP]].

> **Note:** this updates the ESP only. It does **not** update the PIC (the chip that talks to the boiler). See [[PIC firmware|PIC-firmware]] for that.

## The two files

Download both from the [latest release](https://github.com/rvdbreemen/OTGW-firmware/releases/latest). Read the release notes there too, especially the "Upgrade" section.

| File | What it is |
| --- | --- |
| `OTGW-firmware-<version>.ino.bin` | The firmware (the program). |
| `OTGW-firmware.<version>.littlefs.bin` | The file system (the web pages). Note the dot after `OTGW-firmware`. |

Always flash **both**. Coming from 1.4 or newer: first the firmware (`*.ino.bin`), then the file system (`*.littlefs.bin`). Coming from 1.3.x or older: use the opposite order, see [Coming from an older version](#coming-from-an-older-version). Do not rename the files.

## Steps

1. Open the web page of your OTGW (`http://otgw.local` or its IP address).
2. Click **Advanced** > **File system contents**.
3. Click the **Update Firmware** button under "System Actions". The page "OTGW firmware Flash utility" opens.
   - The button is hidden on a phone. On a phone (or any time) type `http://<ip address>/update` in the address bar instead.
4. Under the firmware box, choose the `*.ino.bin` file and click **Flash Firmware**.
5. Wait. The page shows "Flash complete! Device rebooting..." and the OTGW restarts. When it is back, the page shows "Device is back online!" and opens the home page. This takes a minute or two.
6. Go back to `http://<ip address>/update`.
7. Leave the checkbox **Download backups (settings.ini + dallas_labels.ini if available)** ticked. Your browser then saves a copy of your settings first.
8. Under the file system box, choose the `*.littlefs.bin` file and click **Flash LittleFS**.
9. Wait again until the OTGW has restarted and the web page loads.
10. Refresh the page in your browser (Ctrl+F5) so you see the new version.

## After the upgrade

- Your settings are written back automatically after the file system step. Open **Settings** and check that they are all there.
- Your WiFi login is not touched.
- If a setting got lost: find the backup you saved in step 7. Its name looks like `settings-<date and time>.ini`. Rename it to `settings.ini`. Then open **Advanced** > **File system contents**, upload it with the **Upload** button, and click **ReBoot**. The upload box refuses names longer than 30 characters.
- If you set a **Protected Endpoints Password**, the browser asks for a login (user `admin`) on the update page.
- Do **not** upload `.bin` files with the normal Upload box. Use the two Flash buttons.

## Coming from an older version

- **From 0.10.x up to 1.3.x:** the file system layout changed in 1.4 (from 1 MB to 2 MB). Flash in this order. If you do not, the new firmware erases the old file system and your settings:
  1. Download `settings.ini` first (Advanced > File system contents, or keep **Download backups** ticked).
  2. Flash the file system (`*.littlefs.bin`) first with **Flash LittleFS**. Wait for the restart.
  3. The web page may now look broken. That is normal. Type `http://<ip address>/update` yourself and flash the firmware (`*.ino.bin`) with **Flash Firmware**.
  4. Check your settings. If they are gone, rename your saved file to `settings.ini`, upload it via Advanced > File system contents, and click **ReBoot**.

  The settings changed a lot since 0.10.x, so check them after the upgrade. Look closely at the **MQTT** login and at the Dallas sensor pin (**GPIO Sensor Pin**), and fix what is wrong. A short list of changes is in the [upgrade guide for 0.x](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/archive/upgrade-from-0.x.md).
- **From older than 0.10:** the upgrade over WiFi is not tested for these versions. Flash over USB instead. See [[Install the firmware for the first time|How-to-install-firmware-on-your-ESP]]. This erases your settings, so write down the important ones first.

## Trouble?

- The page does not respond after flashing: wait two minutes, then reload.
- Flashing stops before the end: try again. Make sure your WiFi signal is good.
- Still stuck? Ask on [Discord](https://discord.gg/zjW3ju7vGQ) and see the [[Frequently Asked Questions|Frequently-Asked-Questions]].
