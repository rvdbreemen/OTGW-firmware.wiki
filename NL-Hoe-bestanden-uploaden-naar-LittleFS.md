*English: [[Upload files to the file system (LittleFS)|How-to-upload-files-to-LittleFS]]*

# Bestanden uploaden naar het bestandssysteem (LittleFS)

🔵 **Ontwikkelaar**

De gateway bewaart zijn webpagina's, instellingen en PIC-firmwarebestanden in een klein bestandssysteem, LittleFS. Je kunt die bestanden bekijken en losse bestanden wijzigen vanuit je browser. De Arduino IDE heb je daarvoor niet nodig.

## De bestandspagina openen

1. Open de webinterface van je gateway.
2. Klik op **Advanced** en dan op **File system contents**.
3. Je ziet de pagina "FSexplorer ESP" met een lijst bestanden.

Je kunt ook direct naar `http://<je-gateway>/FSexplorer`.

## Wat kun je doen

- **Downloaden**: klik op "Download" naast een bestand.
- **Verwijderen**: klik op "Delete" naast een bestand. Denk eerst na: er komt geen vraag en je kunt het niet ongedaan maken.
- **Uploaden**: kies een bestand onder "Upload File" en klik op **Upload**. Het bestand komt in de map die je open hebt ("Current directory"). Een bestandsnaam mag maximaal 30 tekens lang zijn.

Heb je een **Protected Endpoints Password** ingesteld, dan vraagt de browser om in te loggen als je uploadt, verwijdert of `settings.ini` opent. De gebruikersnaam is `admin`.

## Bestanden die ertoe doen

- `settings.ini`: al je instellingen. Download het als back-up. Je wachtwoorden staan er leesbaar in, dus deel het niet.
- `dallas_labels.ini`: de namen die je je temperatuursensoren gaf, als je die gebruikt.
- `/pic16f88/` en `/pic16f1847/`: de PIC-firmwarebestanden (`.hex`) voor de twee PIC-typen. Zie [[PIC-firmware|NL-PIC-firmware]].

## Upload hier geen firmware

Upload geen `.ino.bin`- of `.littlefs.bin`-bestanden in FSexplorer. Ze worden dan alleen als bestand opgeslagen en er gebeurt niets. Wil je ze flashen? Gebruik dan de Flash utility: [[Bijwerken via wifi|NL-Bijwerken-via-Over-The-Air-flashing]]. De knop "Update Firmware" op deze pagina opent die utility.

## Je eigen PIC hex-bestand

De PIC-flashlijst leest alleen de map die bij jouw PIC-type hoort: `/pic16f88` of `/pic16f1847`. Een hex-bestand in de hoofdmap verschijnt niet in de lijst. Een `.ver`-bestand is niet nodig.

1. Klik in de bestandslijst op de map van jouw PIC-type. Bij "Current directory" staat nu die map.
2. Upload je `.hex`-bestand. Het komt in die map terecht.

## Een nieuw bestandssysteem flashen

Flash je een `*.littlefs.bin`-image, dan worden **alle bestanden vervangen** door de bestanden uit het image.

- Je instellingen schrijft de firmware zelf terug na de flash.
- De Flash utility zet je sensornamen (`dallas_labels.ini`) vanuit de browser terug.
- Andere bestanden die je toevoegde, bijvoorbeeld eigen hex-bestanden, blijven **niet** behouden.
- Vink op de Flash utility "Download backups" aan, dan staan `settings.ini` en `dallas_labels.ini` eerst op je computer.

Flashen via USB met `flash_otgw.bat` of `flash_otgw.sh` wist de hele chip. Je instellingen en wifi zijn dan weg.
