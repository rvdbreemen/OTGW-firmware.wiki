# Firmware flashen op de ESP8266 (eerste installatie)

Elke release bestaat uit twee bestanden die allebei geflasht moeten worden:

| Bestand | Inhoud |
| --- | --- |
| `ino.bin` | De firmware zelf — alle logica, MQTT, REST API, OpenTherm verwerking |
| `littlefs.bin` | De webinterface — HTML, CSS, JavaScript, standaard configuratiebestanden |

---

## Voorbereiding

1. Als je ESP is aangesloten op de OTGW, verbreek dan de verbinding en verwijder de ESP uit de OTGW.
2. Sluit de ESP aan op een pc met een Micro USB-kabel (gebruik een kabel die data ondersteunt, niet alleen stroom).
3. Download de [nieuwste release](https://github.com/rvdbreemen/OTGW-firmware/releases/latest) en hernoem de bestanden:
   - Het firmware-bestand naar `ino.bin`
   - Het bestandssysteem-bestand naar `littlefs.bin`

## Windows

1. Als er geen driver wordt gevonden, probeer: [WeMos CH340](https://github.com/wemos/ch340_driver/raw/master/CH341SER_WIN_3.5.ZIP) of [NodeMCU / SiLabs](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers).
2. Download [esptool](https://github.com/espressif/esptool/releases/download/v4.5.1/esptool-v4.5.1-win64.zip) en pak het uit.
3. Zorg dat `esptool` op je pad staat.
4. Voer uit: `esptool write_flash 0x0 ino.bin 0x200000 littlefs.bin`

## Mac / Linux

1. Open een terminal en navigeer naar de map met de bin-bestanden.
2. Installeer esptool: `pip install esptool` (of volg de [officiële instructies](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html)).
3. Voer uit: `esptool.py -p /dev/tty.usbserial-120 write_flash 0x0 ino.bin 0x200000 littlefs.bin`
   - Vervang `/dev/tty.usbserial-120` door je eigen poort. Gebruik `ls /dev/tty*` om deze te vinden.

## Na het flashen

1. Er verschijnen diverse regels informatie terwijl de ESP wordt beschreven. De blauwe LED knippert snel en daarna langzaam.
2. Ontkoppel de ESP en installeer deze in de OTGW (let op de juiste kant!), zet daarna de OTGW aan.

Ga nu verder met [het instellen van de WiFi-verbinding](https://github.com/rvdbreemen/OTGW-firmware/wiki/NL-Configueer-de-WIFI-instellingen-met-de-Web-UI).

---

> **Al actief op v1.x en wil je updaten?** Gebruik de snellere OTA-methode: [[Firmware bijwerken via Over The Air flashing|NL-Bijwerken-via-Over-The-Air-flashing]]
>
> **Upgrade van v0.9.x of v0.10.x naar v1.x?** Lees eerst de [upgrade-handleiding](https://github.com/rvdbreemen/OTGW-firmware/blob/dev/docs/upgrade-from-0.x.md) — je kunt direct naar de nieuwste versie springen zonder tussenliggende versies te flashen.
