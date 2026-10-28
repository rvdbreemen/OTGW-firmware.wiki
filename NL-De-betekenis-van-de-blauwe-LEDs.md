*English: [[The meaning of the blue LEDs|The-meaning-of-the-blue-LEDs]]*

# De betekenis van de blauwe leds

🟢 **Nieuwe gebruiker**

De OTGW heeft twee blauwe leds op de wifi-module. Ze laten zien wat de firmware doet. Op deze pagina lees je wat je hoort te zien en wat er mis is als je iets anders ziet.

* **LED1** zit naast de antenne (GPIO2). Hij laat zien dat de firmware draait.
* **LED2** zit op het NodeMCU-bordje (GPIO16). Hij laat zien dat er berichten van de OTGW binnenkomen.
* Een **Wemos D1 mini** (prints vanaf versie 2.3) heeft maar één led. Je ziet dan alleen LED1.

## 1. Opstarten

Direct na het inschakelen of een reset start de firmware zo:

1. Beide leds gaan aan.
2. De firmware maakt verbinding met je wifi. LED1 blijft aan zolang dat duurt. Bij trage of zwakke wifi kan dat tot twee minuten duren.
3. Werkt de wifi (en is de tijdsynchronisatie gestart)? Dan knippert LED1 3 keer en gaat uit.
4. De firmware start de andere onderdelen: telnet, de webserver, MQTT en meer. Ook de PIC wordt gereset.
5. Is het opstarten klaar? Dan knippert LED2 3 keer en gaat uit.

Hoe lang dit duurt hangt af van je wifi. Reken niet op een vast aantal seconden.

### Wat kan er misgaan bij het opstarten

* **Beide leds blijven lang aan.** De firmware krijgt geen verbinding met je wifi. Heeft hij geen bruikbare wifi-instellingen, dan opent hij zijn eigen instelnetwerk, voor maximaal 4 minuten. Maak daar verbinding mee en stel je wifi in: zie [[De OTGW verbinden met je wifi|NL-Configueer-de-WIFI-instellingen-met-de-Web-UI]]. Loopt die tijd af, dan herstart de firmware en probeert hij het opnieuw.
* **LED1 blijft langer dan een paar seconden aan en gaat dan uit.** De wifi is traag met verbinden. Misschien is je signaal zwak. Zet de OTGW dichter bij de router of kies een betere plek.
* **LED2 blijft aan.** Het opstarten is nog niet klaar. Wacht even. Komt er geen einde aan? Lees dan hieronder over bootloops.

## 2. Normaal bedrijf

Werkt alles, dan knipperen beide leds uit zichzelf:

* **LED1** wisselt ongeveer één keer per seconde. Dit is de hartslag van de firmware. Stopt hij, dan zit de firmware vast. De hardware-watchdog (een ingebouwde bewaker) reset dan de module.
* **LED2** wisselt telkens als er een regel van de PIC binnenkomt. Dat is elk OpenTherm-bericht dat de gateway meldt. Zijn je thermostaat en ketel aangesloten en praten ze met elkaar? Dan knippert LED2 de hele tijd. De snelheid hangt af van hoe vaak ze praten.
* Tijdens het flashen van de PIC flikkert LED2 terwijl de data naar de PIC gaat. LED1 houdt zijn hartslag.

### De hartslag uitzetten

Je kunt het knipperen uitzetten. Open de webpagina, ga naar **Settings** en haal het vinkje weg bij **Heartbeat LED**. Daarna blijven de leds bij normaal bedrijf uit. Bij het opstarten gaan de leds nog wel aan, maar de twee stappen "3 keer knipperen" vallen weg: de leds gaan gewoon uit.

## Bootloops

Bij een bootloop herstart de module steeds opnieuw. Je ziet de leds aangaan, 3 keer knipperen en uitgaan. Een paar seconden later begint alles weer van voren af aan.

Wat doe je dan?

1. Controleer eerst de voeding. Een zwakke adapter of een lange, dunne kabel is een veelvoorkomende oorzaak. Zie [[Wat heb ik nodig? OTGW-hardwareversies|NL---Documentatie-van-nodoshop-hardware-revisies]].
2. Beschrijf precies wat de leds doen. Een korte video helpt.
3. Leg het debuglog vast via telnet op poort 23. Hoe dat gaat staat op [[Debuggen en hulp vragen|NL-Hoe-de-OTGW-firmware-te-debuggen]].
4. Herstart de module te snel om het log via het netwerk op te halen? Haal de module dan van de OTGW-print. Sluit alleen de module via USB aan op je computer. Open de seriële poort en kijk wat er tijdens het opstarten gebeurt. Voor Windows zit hiervoor een hulpscript in de release: `capture-usb-serial.bat`. Het telnet-debuglog gaat niet over USB, dus je ziet daar minder.
5. Kom je er niet uit? Vraag het op [Discord](https://discord.gg/zjW3ju7vGQ) of open een [GitHub issue](https://github.com/rvdbreemen/OTGW-firmware/issues). Voeg het log toe.
