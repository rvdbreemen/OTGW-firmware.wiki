*English: [[Upgrade to a new release over WiFi|Upgrade-to-new-release-using-Over-The-Air-flashing]]*

# Bijwerken naar een nieuwe versie via wifi

🟢 **Nieuwe gebruiker**

Gebruik deze pagina als de firmware al draait en je een nieuwere versie wilt. Je uploadt de nieuwe bestanden via de webpagina van de OTGW. Je hebt geen USB-kabel nodig. Je wifi-login blijft staan en je instellingen blijven behouden.

> **Nieuw apparaat, of draait de firmware nog niet?** Gebruik [[De firmware voor het eerst installeren|NL-Flashen-van-de-binary-release-naar-de-ESP]].

> **Let op:** dit werkt alleen de ESP bij. De PIC (de chip die met de ketel praat) wordt **niet** bijgewerkt. Zie daarvoor [[PIC-firmware|NL-PIC-firmware]].

## De twee bestanden

Download beide bij de [nieuwste release](https://github.com/rvdbreemen/OTGW-firmware/releases/latest). Lees daar ook de releasenotes, vooral het deel "Upgrade".

| Bestand | Wat het is |
| --- | --- |
| `OTGW-firmware-<versie>.ino.bin` | De firmware (het programma). |
| `OTGW-firmware.<versie>.littlefs.bin` | Het bestandssysteem (de webpagina's). Let op de punt na `OTGW-firmware`. |

Flash altijd **allebei**. Kom je van 1.4 of nieuwer? Flash dan eerst de firmware (`*.ino.bin`) en daarna het bestandssysteem (`*.littlefs.bin`). Kom je van 1.3.x of ouder? Dan is het andersom, zie [Bijwerken vanaf een oudere versie](#bijwerken-vanaf-een-oudere-versie). Hernoem de bestanden niet.

## Stappen

1. Open de webpagina van je OTGW (`http://otgw.local` of het IP-adres).
2. Klik op **Advanced** > **File system contents**.
3. Klik onder "System Actions" op de knop **Update Firmware**. De pagina "OTGW firmware Flash utility" opent.
   - Op een telefoon is de knop verborgen. Typ daar (of altijd) `http://<ip-adres>/update` in de adresbalk.
4. Kies in het vak voor de firmware het bestand `*.ino.bin` en klik op **Flash Firmware**.
5. Wacht. De pagina meldt "Flash complete! Device rebooting..." en de OTGW start opnieuw op. Is hij weer online, dan meldt de pagina "Device is back online!" en opent de startpagina. Dat duurt een minuut of twee.
6. Ga terug naar `http://<ip-adres>/update`.
7. Laat het vinkje bij **Download backups (settings.ini + dallas_labels.ini if available)** aan staan. Je browser bewaart dan eerst een kopie van je instellingen.
8. Kies in het vak voor het bestandssysteem het bestand `*.littlefs.bin` en klik op **Flash LittleFS**.
9. Wacht opnieuw tot de OTGW is herstart en de webpagina laadt.
10. Ververs de pagina in je browser (Ctrl+F5), zodat je de nieuwe versie ziet.

## Na het bijwerken

- Na het flashen van het bestandssysteem worden je instellingen automatisch teruggezet. Open **Settings** en controleer of alles er nog staat.
- Je wifi-login wordt niet aangeraakt.
- Is een instelling kwijt? Hernoem de back-up uit stap 7 (de naam lijkt op `settings-<datum en tijd>.ini`) naar `settings.ini`. Open dan **Advanced** > **File system contents**, upload het bestand met de knop **Upload** en klik op **ReBoot**. Het uploadvak weigert namen van meer dan 30 tekens.
- Heb je een **Protected Endpoints Password** ingesteld? Dan vraagt de browser op de updatepagina om een login (gebruiker `admin`).
- Upload **geen** `.bin`-bestanden met het gewone uploadvak. Gebruik de twee Flash-knoppen.

## Bijwerken vanaf een oudere versie

- **Van 0.10.x tot en met 1.3.x:** in 1.4 is de indeling van het bestandssysteem veranderd (van 1 MB naar 2 MB). Flash in deze volgorde. Anders wist de nieuwe firmware het oude bestandssysteem en ben je je instellingen kwijt:
  1. Download eerst `settings.ini` (Advanced > File system contents, of laat **Download backups** aangevinkt).
  2. Flash eerst het bestandssysteem (`*.littlefs.bin`) met **Flash LittleFS**. Wacht op de herstart.
  3. De webpagina ziet er nu misschien kapot uit. Dat is normaal. Typ zelf `http://<ip-adres>/update` en flash de firmware (`*.ino.bin`) met **Flash Firmware**.
  4. Controleer je instellingen. Zijn ze weg? Hernoem je bewaarde bestand naar `settings.ini`, upload het via Advanced > File system contents en klik op **ReBoot**.

  Er is sinds 0.10.x veel aan de instellingen veranderd. Controleer ze dus na het bijwerken. Kijk extra goed naar de **MQTT**-login en de Dallas-sensorpin (**GPIO Sensor Pin**) en herstel wat niet klopt. Een korte lijst van wijzigingen staat in de [upgrade-handleiding voor 0.x](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/archive/upgrade-from-0.x.md) (Engels).
- **Van ouder dan 0.10:** bijwerken via wifi is voor deze versies niet getest. Flash dan via USB. Zie [[De firmware voor het eerst installeren|NL-Flashen-van-de-binary-release-naar-de-ESP]]. Dit wist je instellingen. Schrijf de belangrijkste dus eerst op.

## Problemen?

- De pagina reageert niet na het flashen: wacht twee minuten en laad opnieuw.
- Het flashen stopt halverwege: probeer opnieuw. Zorg voor een goed wifi-signaal.
- Kom je er niet uit? Vraag het op [Discord](https://discord.gg/zjW3ju7vGQ) en lees de [[Veelgestelde vragen|NL-Veelgestelde-vragen]].
