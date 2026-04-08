# Upgrade to a new release using Over The Air flashing

## Understanding the two firmware files

Each release contains two files. You need to flash **both** when upgrading:

| File | What it contains | When to flash |
| --- | --- | --- |
| `ino.bin` | The firmware itself — all the logic, MQTT, REST API, OT processing | Every upgrade |
| `littlefs.bin` | The web interface files — HTML, CSS, JavaScript, default config files | Every upgrade |

**Always flash both.** Flashing only `ino.bin` leaves the old web interface in place, which can cause mismatches between the UI and the firmware behaviour. The safe rule is: new release = flash both files.

**Order matters:** flash `ino.bin` first, then `littlefs.bin`. The firmware starts up with the new code first, then the filesystem is updated to match.

---

## Upgrading from v0.x to v1.x?

If you are running v0.9.x or v0.10.x and want to upgrade to v1.x, read the [Upgrading from v0.x guide](https://github.com/rvdbreemen/OTGW-firmware/blob/dev/docs/upgrade-from-0.x.md) first. It explains what changed, what breaking changes to expect (REST API paths, MQTT topic renames, GPIO defaults), and what you gain from upgrading.

You can upgrade directly from v0.9.x to the latest v1.x release — there is no need to flash intermediate versions one by one. Use the USB flashing method described in [[How to install firmware on your ESP]] for this jump, as OTA was not available in v0.x.

---

## Step-by-step OTA upgrade

To upgrade the firmware once you are set up, you can perform an Over-The-Air (OTA) upgrade via the web interface.

1. Download the latest release from the [GitHub release page](https://github.com/rvdbreemen/OTGW-firmware/releases).

2. Go to your OTGW web interface at http://otgw.local or the IP address of your OTGW (e.g. http://192.168.0.10).

3. Click the file-explorer icon in the navigation bar.

   ![File Explorer Button](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/otgw-fsexplorer-button.png)

4. **Back up your settings.** Download `settings.ini` so you can restore it after the upgrade. If you have customised `mqttha.cfg` or other files, download those too.

5. Click the **[Update Firmware]** button in the file explorer.

   ![Update Firmware button](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/otgw-fsexplorer-update-firmware.png)

   ![Firmware flash utility webpage](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/otwg-firmware-flashing-utility.png)

6. **Flash the firmware (`ino.bin`) first:**
   Select `ino.bin` and click the flash firmware button. Wait until the device confirms it is done.

7. **Flash the filesystem (`littlefs.bin`) second:**
   Select `littlefs.bin` and click the flash littlefs button. Wait until complete.

   > From v1.0.0 onward, the firmware automatically backs up `settings.ini` to your browser's download folder before flashing the filesystem. It also attempts to restore `settings.ini` automatically after the filesystem update.

8. **Restore settings if needed.** If your settings were not restored automatically, upload `settings.ini` via the file explorer.

9. **Reboot** after uploading `settings.ini` to make sure the firmware reads the new settings into memory.

---

## Notes

- **WiFi credentials are not overwritten** by OTA flashing. You will not lose your WiFi connection during an upgrade.
- If you need to reset WiFi settings, erase the ESP8266 fully and perform a fresh flash using the USB method described in [[How to install firmware on your ESP]].
- Check the **Upgrade notes** section in each release on the releases page for any version-specific steps (e.g. re-applying Home Assistant entity cleanup after MQTT topic renames).
