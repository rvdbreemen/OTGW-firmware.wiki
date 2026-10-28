*English: [[Install the firmware for the first time|How-to-install-firmware-on-your-ESP]]*

# De firmware voor het eerst installeren

🟢 **Nieuwe gebruiker**

Gebruik deze pagina voor een nieuwe ESP, of als je met een schone lei wilt beginnen. Je flasht (installeert) de firmware via USB, vanaf je pc of Mac.

> **Draait de firmware al?** Gebruik deze pagina dan niet. Ga naar [[Bijwerken naar een nieuwe versie via wifi|NL-Bijwerken-via-Over-The-Air-flashing]]. Daar blijven je wifi en je instellingen behouden.

> **Let op:** de USB-methode hieronder wist de hele chip. Je wifi-gegevens en al je instellingen zijn daarna weg. Bij een eerste installatie is dat prima. Wil je je instellingen bewaren? Download dan eerst `settings.ini` (zie de pagina over bijwerken).

## Wat heb je nodig

- Het ESP8266-bordje (Wemos D1 mini of NodeMCU) dat op je OTGW zit.
- Een USB-kabel die **data** doorgeeft. Veel goedkope kabels laden alleen op. Ziet je pc het bordje niet? Probeer dan eerst een andere kabel.
- Een pc of Mac.
- De twee bestanden van de [nieuwste release](https://github.com/rvdbreemen/OTGW-firmware/releases/latest):

| Bestand | Wat het is |
| --- | --- |
| `OTGW-firmware-<versie>.ino.bin` | De firmware: het programma zelf. |
| `OTGW-firmware.<versie>.littlefs.bin` | Het bestandssysteem: de webpagina's. Let op de punt na `OTGW-firmware`. |

`<versie>` is de volledige versie met code, bijvoorbeeld `1.7.7+4a15d9e`. Je hebt altijd **allebei** de bestanden nodig. Hernoem ze niet.

## Voorbereiden

1. Haal de OTGW van de stroom.
2. Haal de Wemos / NodeMCU **van** het OTGW-bord. Flash hem niet terwijl hij op het bord zit. Het bord en de USB-poort delen dezelfde seriële lijn. Daardoor kan het flashen mislukken.
3. Sluit de ESP met de USB-kabel aan op je computer.
4. Controleer of de computer een seriële poort ziet. Zo niet, installeer dan een driver:
   - Wemos D1 mini (CH340-chip): [CH340-driver](https://github.com/wemos/ch340_driver/raw/master/CH341SER_WIN_3.5.ZIP)
   - NodeMCU (CP210x-chip): [SiLabs CP210x-driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

## Optie A: het flash-script (het makkelijkst)

De release bevat twee scripts. Je hebt geen Python nodig. Ze downloaden bij het eerste gebruik zelf het flashprogramma (esptool) en controleren dat.

1. Download `flash_otgw.bat` (Windows) of `flash_otgw.sh` (Mac / Linux) bij de [nieuwste release](https://github.com/rvdbreemen/OTGW-firmware/releases/latest).
2. Zet het script in een map. Zet de twee `.bin`-bestanden in dezelfde map. Laat je ze weg, dan downloadt het script zelf de nieuwste release.
3. Start het script:
   - Windows: dubbelklik op `flash_otgw.bat`.
   - Mac / Linux: open een terminal in de map en voer `bash flash_otgw.sh` uit.
4. Het script zoekt zelf de USB-poort. Het laat zien wat het gaat doen en vraagt `Continue? [y/N]`. Typ `y`. Antwoord je op Windows niet binnen 30 seconden, dan wordt de vraag geannuleerd.
5. Wacht tot het script `Flash complete.` meldt.

Handige opties: `--list-ports` toont de poorten die het script ziet. Met `--port <poort>` kies je zelf een poort. Met `--baud <getal>` stel je de snelheid in (standaard 460800). Met `--yes` slaat het script de vraag over.

## Optie B: esptool zelf gebruiken

1. Installeer esptool. Windows: download het bij de [esptool-releases](https://github.com/espressif/esptool/releases). Mac / Linux: `pip install esptool`.
2. Open een terminal in de map met de twee `.bin`-bestanden.
3. Voer dit commando uit. Vervang de poort en de bestandsnamen door die van jou:

```
esptool --chip esp8266 --port <poort> --baud 460800 write_flash --flash_mode dio -z --erase-all 0x0 OTGW-firmware-<versie>.ino.bin 0x200000 OTGW-firmware.<versie>.littlefs.bin
```

- `<poort>` is `COM3` of iets dergelijks op Windows, en `/dev/tty.usbserial-xxxx` of `/dev/ttyUSB0` op Mac / Linux.
- `0x0` is waar de firmware komt. `0x200000` is waar het bestandssysteem komt.
- Laat je `--erase-all` weg, dan blijft de oude wifi-login op de chip staan. Het oude instellingenbestand wordt wel vervangen door het bestandssysteem.

## Als het flashen mislukt

Probeer dit in volgorde:

1. **Gebruik een andere USB-kabel of USB-poort.** Een kabel die alleen laadt is een veelvoorkomende oorzaak.
2. **Controleer dat het bordje los zit.** De Wemos mag niet op het OTGW-bord zitten.
3. **Verlaag de snelheid.** Gebruik `--baud 115200` in plaats van 460800.
4. **Wis eerst.** Voer `esptool --port <poort> erase_flash` uit en flash daarna opnieuw.
5. **Zet compressie uit.** Vervang `-z` door `--no-compress` (kort: `-u`). Alleen `-z` weghalen is niet genoeg, want esptool comprimeert standaard. Dat is trager, maar sommige gebruikers hadden er baat bij.
6. **Gebruik `--flash_mode dio`.** Gebruik nooit `qio`. Sommige bordjes (met een Boya-flashchip) werken alleen met `dio`. Het script doet dit al.

Kom je er niet uit? Vraag het op [Discord](https://discord.gg/zjW3ju7vGQ) of lees de [[Veelgestelde vragen|NL-Veelgestelde-vragen]].

## Na het flashen

1. Haal de USB-kabel eruit.
2. Zet de ESP terug op het OTGW-bord. Let op de richting: hij moet dezelfde kant op zitten als eerst.
3. Geef de OTGW stroom met zijn eigen adapter. Gebruik de USB-poort van de ESP niet terwijl hij op het bord zit.
4. Volgende stap: [[De OTGW verbinden met je wifi|NL-Configueer-de-WIFI-instellingen-met-de-Web-UI]].

## Kom je van een hele oude versie?

Draai je 0.9.x of 0.10.x? Lees dan eerst de [upgrade-handleiding voor 0.x](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/archive/upgrade-from-0.x.md) (Engels). Deze USB-methode wist alles, dus je kunt direct naar de nieuwste versie.
