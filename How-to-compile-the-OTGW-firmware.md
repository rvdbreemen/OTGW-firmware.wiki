*Nederlands: [[De firmware zelf compileren|NL-Hoe-OTGW-firmware-te-compileren]]*

# Compile the firmware yourself

🔵 **Developer**

Most people do not need this. Download a ready-made release instead: https://github.com/rvdbreemen/OTGW-firmware/releases/latest

Compile it yourself if you want to change the code or test a fix.

## What you need

- Python 3
- Git
- An internet connection. The build script downloads the rest.

You do **not** need `make`, the Arduino IDE or PlatformIO. The build script installs `arduino-cli` for you if it is missing.

## Steps

1. Clone the repository. Use a release tag such as `v1.7.7` (the released code). Or use the branch `otgw-1.x.x` (the newest 1.x work, which can be a beta). Do not use the `dev` branch. A plain clone gives you that branch, and it is not the 1.x firmware.
   ```
   git clone --branch v1.7.7 https://github.com/rvdbreemen/OTGW-firmware.git
   cd OTGW-firmware
   ```
   Two libraries (SimpleTelnet and OpenTherm) are git submodules. The build script downloads them itself. To do it by hand: `git submodule update --init src/libraries/SimpleTelnet src/libraries/OpenTherm`. Do not use `--recurse-submodules`: it also tries a private submodule and fails.
2. Run the build script.
   - Windows: `build.bat`
   - Linux or macOS: `./build.sh`
3. Wait. The first run is slow, because it downloads the ESP8266 core and the libraries.
4. Take the results from the `build` folder:
   - `OTGW-firmware-<version>.ino.bin`: the firmware
   - `OTGW-firmware.<version>.littlefs.bin`: the file system (note the dot after `OTGW-firmware`)

   `<version>` includes the git hash, for example `1.7.7+4a15d9e`.

The wrappers create their own Python environment (`.build-venv`) and then run `build.py`. Useful options:

| Option | Meaning |
|---|---|
| `--firmware` | Build only the firmware |
| `--filesystem` | Build only the file system |
| `--clean` | Remove the build output and the downloaded core and libraries |
| `--distclean` | Does the same as `--clean` |

## What the build uses

- ESP8266 Arduino core **2.7.4**. The 1.x line is built on this core.
- Board: Wemos D1 mini with a 4 MB flash chip, of which 2 MB is the file system (flash layout `4M2M`).
- No ArduinoJson. The firmware builds its JSON by hand.

## Flash the result

- Already installed? Upload both files over WiFi: [[Upgrade over the air|Upgrade-to-new-release-using-Over-The-Air-flashing]]. Flash the firmware first, then the file system.
- First install over USB: [[Install the firmware on your ESP|How-to-install-firmware-on-your-ESP]].

## Notes

- Do not run two builds at the same time in one folder. They use the same work folders and break each other's build.
- There is also a repository guide, `docs/guides/BUILD.md`. It says you need `make`. `build.bat` and `build.sh` do not use `make`, so follow this page.
