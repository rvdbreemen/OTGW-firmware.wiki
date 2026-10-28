*Nederlands: [[Bestanden uploaden naar het bestandssysteem (LittleFS)|NL-Hoe-bestanden-uploaden-naar-LittleFS]]*

# Upload files to the file system (LittleFS)

🔵 **Developer**

The gateway keeps its web pages, settings and PIC firmware files in a small file system called LittleFS. You can look at these files and change single files from your browser. You do not need the Arduino IDE.

## Open the file system page

1. Open the web UI of your gateway.
2. Click **Advanced** and then **File system contents**.
3. You see the page "FSexplorer ESP" with a list of files.

You can also go straight to `http://<your-gateway>/FSexplorer`.

## What you can do

- **Download**: click "Download" next to a file.
- **Delete**: click "Delete" next to a file. Think first: there is no question and no undo.
- **Upload**: choose a file under "Upload File" and click **Upload**. The file goes into the folder you have open ("Current directory"). A file name can be at most 30 characters.

If you set a **Protected Endpoints Password**, the browser asks for a login when you upload, delete or open `settings.ini`. The user name is `admin`.

## Files that matter

- `settings.ini`: all your settings. Download it as a backup. It holds your passwords in plain text, so keep it private.
- `dallas_labels.ini`: the names you gave to your temperature sensors, if you use them.
- `/pic16f88/` and `/pic16f1847/`: the PIC firmware files (`.hex`) for the two PIC types. See [[PIC firmware|PIC-firmware]].

## Do not upload firmware here

Do not upload `.ino.bin` or `.littlefs.bin` files in FSexplorer. They would only be stored as a file and nothing happens. To flash them, use the Flash utility: [[Upgrade over the air|Upgrade-to-new-release-using-Over-The-Air-flashing]]. The "Update Firmware" button on this page opens that utility.

## Your own PIC hex file

The PIC flash list only reads the folder that belongs to your PIC type: `/pic16f88` or `/pic16f1847`. A hex file in the root folder does not show up in the list. You do not need a `.ver` file.

1. Click the folder of your PIC type in the file list. "Current directory" now shows that folder.
2. Upload your `.hex` file. It is stored in that folder.

## Flashing a new file system

When you flash a `*.littlefs.bin` image, **all files are replaced** by the files in the image.

- Your settings are written back by the firmware itself after the flash.
- The Flash utility puts your sensor names (`dallas_labels.ini`) back from the browser.
- Other files you added, for example your own hex files, are **not** kept.
- Tick "Download backups" on the Flash utility to get `settings.ini` and `dallas_labels.ini` on your computer first.

A flash over USB with `flash_otgw.bat` or `flash_otgw.sh` erases the whole chip, so settings and WiFi are gone.
