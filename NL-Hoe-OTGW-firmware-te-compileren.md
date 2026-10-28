*English: [[Compile the firmware yourself|How-to-compile-the-OTGW-firmware]]*

# De firmware zelf compileren

🔵 **Ontwikkelaar**

De meeste mensen hebben dit niet nodig. Download liever een kant-en-klare release: https://github.com/rvdbreemen/OTGW-firmware/releases/latest

Compileer zelf als je de code wilt aanpassen of een fix wilt testen.

## Wat heb je nodig

- Python 3
- Git
- Een internetverbinding. Het buildscript downloadt de rest.

Je hebt **geen** `make`, Arduino IDE of PlatformIO nodig. Het buildscript installeert `arduino-cli` zelf als die ontbreekt.

## Stappen

1. Clone de repository. Gebruik een release-tag zoals `v1.7.7` (de uitgebrachte code), of de branch `otgw-1.x.x` (het nieuwste 1.x-werk, dat een bèta kan zijn). Gebruik niet de `dev`-branch. Die krijg je bij een gewone clone, maar dat is niet de 1.x-firmware.
   ```
   git clone --branch v1.7.7 https://github.com/rvdbreemen/OTGW-firmware.git
   cd OTGW-firmware
   ```
   Twee libraries (SimpleTelnet en OpenTherm) zijn git submodules. Het buildscript haalt ze zelf op. Met de hand gaat het zo: `git submodule update --init src/libraries/SimpleTelnet src/libraries/OpenTherm`. Gebruik geen `--recurse-submodules`: dat probeert ook een privé-submodule en mislukt.
2. Start het buildscript.
   - Windows: `build.bat`
   - Linux of macOS: `./build.sh`
3. Wacht. De eerste keer duurt lang, want het script downloadt de ESP8266-core en de libraries.
4. Pak de resultaten uit de map `build`:
   - `OTGW-firmware-<versie>.ino.bin`: de firmware
   - `OTGW-firmware.<versie>.littlefs.bin`: het bestandssysteem (let op de punt na `OTGW-firmware`)

   `<versie>` bevat de git-hash, bijvoorbeeld `1.7.7+4a15d9e`.

De wrappers maken een eigen Python-omgeving (`.build-venv`) en starten daarna `build.py`. Handige opties:

| Optie | Betekenis |
|---|---|
| `--firmware` | Bouw alleen de firmware |
| `--filesystem` | Bouw alleen het bestandssysteem |
| `--clean` | Verwijder de build-uitvoer en de gedownloade core en libraries |
| `--distclean` | Doet hetzelfde als `--clean` |

## Wat de build gebruikt

- ESP8266 Arduino-core **2.7.4**. De 1.x-lijn is op deze core gebouwd.
- Board: Wemos D1 mini met 4 MB flash, waarvan 2 MB bestandssysteem (flash-indeling `4M2M`).
- Geen ArduinoJson. De firmware bouwt zijn JSON zelf op.

## Het resultaat flashen

- Al geïnstalleerd? Upload beide bestanden via wifi: [[Bijwerken via wifi|NL-Bijwerken-via-Over-The-Air-flashing]]. Flash eerst de firmware, daarna het bestandssysteem.
- Eerste installatie via USB: [[De firmware voor het eerst installeren|NL-Flashen-van-de-binary-release-naar-de-ESP]].

## Let op

- Start geen twee builds tegelijk in één map. Ze gebruiken dezelfde werkmappen en verstoren elkaar.
- In de repository staat ook een gids, `docs/guides/BUILD.md`. Die zegt dat je `make` nodig hebt. `build.bat` en `build.sh` gebruiken geen `make`, dus volg deze pagina.
