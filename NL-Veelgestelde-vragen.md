*English: [[Frequently asked questions|Frequently-Asked-Questions]]*

# Veelgestelde vragen

🟢 **Nieuwe gebruiker** · 🟡 **Knutselaar** · 🔵 **Ontwikkelaar**

Dit zijn de vragen die de afgelopen jaren het vaakst in de community zijn gesteld. Hier staat het korte antwoord. De volledige uitleg vind je op de gelinkte pagina.

Staat je vraag er niet bij? Stel hem op [Discord](https://discord.gg/zjW3ju7vGQ) of maak een [GitHub issue](https://github.com/rvdbreemen/OTGW-firmware/issues) aan.

## Inhoud

**Nieuwe gebruiker** 🟢

1. [Wat is de OTGW en wat doet deze firmware?](#1-wat-is-de-otgw-en-wat-doet-deze-firmware)
2. [Welke hardware heb ik nodig?](#2-welke-hardware-heb-ik-nodig)
3. [Werkt het met mijn ketel en thermostaat?](#3-werkt-het-met-mijn-ketel-en-thermostaat)
4. [Hoe sluit ik de OTGW aan?](#4-hoe-sluit-ik-de-otgw-aan)
5. [Hoe installeer ik de firmware de eerste keer?](#5-hoe-installeer-ik-de-firmware-de-eerste-keer)
6. [Hoe verbind ik met wifi of wissel ik later van wifi? Kan 5 GHz?](#6-hoe-verbind-ik-met-wifi-of-wissel-ik-later-van-wifi-kan-5-ghz)
7. [Ik kan de webpagina van mijn OTGW niet vinden](#7-ik-kan-de-webpagina-van-mijn-otgw-niet-vinden)
8. [Hoe werk ik bij zonder mijn instellingen kwijt te raken?](#8-hoe-werk-ik-bij-zonder-mijn-instellingen-kwijt-te-raken)
9. [Wat betekenen de blauwe leds?](#9-wat-betekenen-de-blauwe-leds)
10. [De OTGW ziet geen thermostaat of geen ketel](#10-de-otgw-ziet-geen-thermostaat-of-geen-ketel)
11. [Mijn OTGW herstart steeds](#11-mijn-otgw-herstart-steeds)
12. [Hoe vraag ik om hulp en welke logs hebben jullie nodig?](#12-hoe-vraag-ik-om-hulp-en-welke-logs-hebben-jullie-nodig)

**Knutselaar** 🟡

13. [Hoe koppel ik de OTGW aan Home Assistant?](#13-hoe-koppel-ik-de-otgw-aan-home-assistant)
14. [Een entiteit die ik verwacht verschijnt niet of staat op unknown](#14-een-entiteit-die-ik-verwacht-verschijnt-niet-of-staat-op-unknown)
15. [Entiteiten zijn niet beschikbaar of staan er dubbel](#15-entiteiten-zijn-niet-beschikbaar-of-staan-er-dubbel)
16. [Kan ik de ingebouwde OpenTherm Gateway-integratie van Home Assistant gebruiken?](#16-kan-ik-de-ingebouwde-opentherm-gateway-integratie-van-home-assistant-gebruiken)
17. [Werkt het met Domoticz, Homey, openHAB of Node-RED?](#17-werkt-het-met-domoticz-homey-openhab-of-node-red)
18. [Hoe stuur ik een commando naar de OTGW?](#18-hoe-stuur-ik-een-commando-naar-de-otgw)
19. [Mijn thermostaat negeert de kamertemperatuur die ik stuur](#19-mijn-thermostaat-negeert-de-kamertemperatuur-die-ik-stuur)
20. [Hoe stuur ik zelf de aanvoertemperatuur?](#20-hoe-stuur-ik-zelf-de-aanvoertemperatuur)
21. [Hoe stuur ik de buitentemperatuur naar mijn thermostaat?](#21-hoe-stuur-ik-de-buitentemperatuur-naar-mijn-thermostaat)
22. [Hoe stuur ik het warme water aan?](#22-hoe-stuur-ik-het-warme-water-aan)
23. [Een waarde ontbreekt of toont ??? of ignored](#23-een-waarde-ontbreekt-of-toont--of-ignored)
24. [De modulatie staat op 0 procent. Staat mijn ketel uit?](#24-de-modulatie-staat-op-0-procent-staat-mijn-ketel-uit)
25. [Wat is het verschil tussen gateway-modus en monitor-modus?](#25-wat-is-het-verschil-tussen-gateway-modus-en-monitor-modus)
26. [Wat betekenen Error 01 tot Error 04 in de log?](#26-wat-betekenen-error-01-tot-error-04-in-de-log)
27. [Welke PIC-firmware moet ik draaien en hoe werk ik die bij?](#27-welke-pic-firmware-moet-ik-draaien-en-hoe-werk-ik-die-bij)
28. [Waar sluit ik een DS18B20-temperatuursensor aan?](#28-waar-sluit-ik-een-ds18b20-temperatuursensor-aan)
29. [Hoe gebruik ik OTmonitor of de Domoticz-plugin met deze firmware?](#29-hoe-gebruik-ik-otmonitor-of-de-domoticz-plugin-met-deze-firmware)
30. [Kan ik ketelinstellingen uitlezen of wijzigen via de OTGW?](#30-kan-ik-ketelinstellingen-uitlezen-of-wijzigen-via-de-otgw)
31. [Mijn ketel slaat steeds aan en uit. Kan de OTGW dat oplossen?](#31-mijn-ketel-slaat-steeds-aan-en-uit-kan-de-otgw-dat-oplossen)

**Ontwikkelaar** 🔵

32. [Waar zit de REST API en waarom werken oude voorbeelden niet?](#32-waar-zit-de-rest-api-en-waarom-werken-oude-voorbeelden-niet)
33. [Hoe praat ik via het netwerk rechtstreeks met de PIC?](#33-hoe-praat-ik-via-het-netwerk-rechtstreeks-met-de-pic)
34. [Wat laat de telnet-debugpoort zien?](#34-wat-laat-de-telnet-debugpoort-zien)
35. [Hoe bouw ik de firmware zelf?](#35-hoe-bouw-ik-de-firmware-zelf)
36. [Kan ik eigen bestanden op het bestandssysteem zetten?](#36-kan-ik-eigen-bestanden-op-het-bestandssysteem-zetten)
37. [Is er een endpoint voor Telegraf of InfluxDB?](#37-is-er-een-endpoint-voor-telegraf-of-influxdb)

---

## Nieuwe gebruiker

🟢 **Nieuwe gebruiker**

### 1. Wat is de OTGW en wat doet deze firmware?

De OpenTherm Gateway (OTGW) zit tussen je thermostaat en je ketel. OpenTherm is de taal waarin die twee met elkaar praten. De OTGW leest elk bericht mee en kan sommige berichten aanpassen.

Schelte Bron heeft de OTGW ontworpen. Nodo Shop verkoopt hem als bouwpakket. Een kleine chip op de print, de PIC, doet het OpenTherm-werk.

Deze firmware draait op het wifi-bordje op de OTGW: een Wemos D1 mini met een ESP8266-chip. Je krijgt er een webpagina bij, MQTT voor Home Assistant en andere systemen, een REST API en een netwerkpoort voor OTmonitor.

Meer: [[Start|NL-Start]], [de OTGW-site van Schelte](https://otgw.tclcode.com/)

### 2. Welke hardware heb ik nodig?

- Een OTGW-print van [Nodo Shop](https://www.nodo-shop.nl).
- Een Wemos D1 mini (ESP8266).
- Een goede 5 V USB-adapter en een korte USB-kabel. Een zwakke voeding geeft vaak herstarts. Op de probleemoplossingspagina van Schelte staat: meet je minder dan 4,75 V op de print, neem dan een andere kabel.
- Prints van vóór v2.3 hebben een adapter van 19 tot 24 V gelijkspanning nodig. Kijk in de handleiding van jouw printversie.
- Een ketel en een thermostaat die allebei OpenTherm spreken.

De ESP8266 werkt alleen met 2,4 GHz-wifi. De OTGW met de Ethernet-module (USR-TCP232) heeft geen ESP8266. Deze firmware draait daar dus niet op.

Meer: [[Hardwareversies van de OTGW|NL---Documentatie-van-nodoshop-hardware-revisies]]

### 3. Werkt het met mijn ketel en thermostaat?

Ze moeten allebei OpenTherm spreken. Een simpele aan/uit-thermostaat (twee draden, geen OpenTherm) stuurt niets wat de OTGW kan lezen.

Kijk in de apparatenlijst (equipment matrix) op de site van Schelte. Daar staan ketels en thermostaten waarvan iemand een log heeft geüpload. Staat jouw model er niet bij? Dan betekent dat alleen dat nog niemand een log heeft gestuurd, niet dat het niet werkt.

Meer: [Equipment matrix](https://otgw.tclcode.com/matrix.cgi)

### 4. Hoe sluit ik de OTGW aan?

1. Sluit de draden van de thermostaat aan op de **Therm**-aansluiting.
2. Sluit de draden van de ketel aan op de **Boiler**-aansluiting. Verwissel de twee connectors niet.

De polariteit maakt niet uit: je mag de twee draden allebei kanten op aansluiten.

Sommige thermostaten werken met een aparte ketelmodule (bijvoorbeeld Toon). Zet de OTGW dan tussen de ketel en die module. Nooit tussen de module en het scherm.

Meer: [[Hardwareversies van de OTGW|NL---Documentatie-van-nodoshop-hardware-revisies]]

### 5. Hoe installeer ik de firmware de eerste keer?

Download de nieuwste release. Flash via USB met `flash_otgw.bat` (Windows) of `flash_otgw.sh` (Linux, macOS). Het script zet beide bestanden erop: de firmware (`*.ino.bin`) en het bestandssysteem (`*.littlefs.bin`).

Let op: dit script wist de hele chip. Je wifi en instellingen zijn dan weg. Bij een eerste installatie is dat prima. Werk later bij via wifi (OTA, zie vraag 8).

Meer: [[De firmware installeren|NL-Flashen-van-de-binary-release-naar-de-ESP]], [Releases](https://github.com/rvdbreemen/OTGW-firmware/releases/latest)

### 6. Hoe verbind ik met wifi of wissel ik later van wifi? Kan 5 GHz?

**De eerste keer:** de OTGW maakt een eigen wifi-netwerk aan, bijvoorbeeld `OTGW-AA:BB:CC:DD:EE:FF`. Er zit geen wachtwoord op. Verbind ermee en open http://192.168.4.1. Kies je eigen netwerk en vul het wachtwoord in. Kies je binnen 240 seconden niets, dan herstart de OTGW.

**Later wisselen:** klik op "Reset WiFi" naast de SSID op de Settings-pagina. Of ga naar Advanced > File system contents en klik op "Reset Wireless". De OTGW herstart en opent zijn eigen netwerk weer.

**5 GHz:** nee. De ESP8266 kan alleen 2,4 GHz.

Meer: [[Wifi instellen|NL-Configueer-de-WIFI-instellingen-met-de-Web-UI]]

### 7. Ik kan de webpagina van mijn OTGW niet vinden

- Probeer http://otgw.local. Dat werkt via mDNS, en niet elk apparaat kan dat. Heb je de hostnaam veranderd? Gebruik dan `<hostnaam>.local`.
- Probeer op Windows ook http://OTGW (of je eigen hostnaam).
- Kijk in je router bij de verbonden apparaten. De OTGW staat daar met zijn hostnaam (standaard `OTGW`). Open dan het IP-adres in je browser.

Meer: [[Wifi instellen|NL-Configueer-de-WIFI-instellingen-met-de-Web-UI]]

### 8. Hoe werk ik bij zonder mijn instellingen kwijt te raken?

Werk bij via wifi (OTA):

1. Ga naar Advanced > File system contents en klik op "Update Firmware".
2. Flash het bestand `*.ino.bin` met "Flash Firmware". Wacht tot de OTGW opnieuw is opgestart.
3. Flash het bestand `*.littlefs.bin` met "Flash LittleFS".

Je instellingen en wifi blijven bewaard. Na het flashen van het bestandssysteem zet de OTGW zijn instellingen zelf terug. Laat "Download backups" aangevinkt als extra zekerheid.

Kom je van 1.3.x of ouder? Dan is de volgorde andersom: eerst `*.littlefs.bin`, daarna `*.ino.bin`. De indeling van het bestandssysteem is in 1.4.0 veranderd, dus je kunt je instellingen kwijtraken. Bewaar eerst `settings.ini`.

Op een telefoon of kleine tablet zie je de knop "Update Firmware" niet. Open dan rechtstreeks `http://<ip-van-je-otgw>/update`.

Meer: [[Bijwerken via OTA|NL-Bijwerken-via-Over-The-Air-flashing]]

### 9. Wat betekenen de blauwe leds?

- Leds blijven aan: de OTGW start op of wacht op wifi.
- LED1 gaat elke seconde aan of uit: de firmware draait.
- LED2 knippert: er kwam een bericht binnen van de PIC. Alleen een NodeMCU heeft LED2. Een Wemos D1 mini heeft alleen LED1.

Het knipperen kun je uitzetten met de instelling "Heartbeat LED".

Meer: [[De betekenis van de blauwe leds|NL-De-betekenis-van-de-blauwe-LEDs]]

### 10. De OTGW ziet geen thermostaat of geen ketel

In de log komen regels met `T` van de thermostaat en regels met `B` van de ketel. Zie je geen `T`- of `B`-regels, dan komt er geen OpenTherm-signaal binnen.

- Controleer de bedrading en de schroefaansluitingen.
- Controleer of de ketel aan staat. De ketelkant van de OTGW krijgt zijn stroom van de ketel.
- Controleer de voeding (zie vraag 11).
- Fouten in de log? Zie vraag 26.

Op de site van Schelte staat een stappenplan om problemen op te sporen. Er is ook een speciale diagnose-firmware voor de PIC.

Meer: [[Debuggen|NL-Hoe-de-OTGW-firmware-te-debuggen]], [Problemen oplossen](https://otgw.tclcode.com/debugging.html), [Diagnose-firmware](https://otgw.tclcode.com/diagnose.html)

### 11. Mijn OTGW herstart steeds

Vaak ligt het aan de voeding. Probeer eerst een andere goede 5 V-adapter en kabel.

- **De PIC herstart:** in de log zie je `OpenTherm Gateway x.y`. Stuur het commando `PR=Q` om de reden te zien. Het antwoord `B` betekent brown-out: de spanning zakte te ver weg.
- **De ESP herstart:** kijk bij Advanced > Debug Information. Daar zie je "Number of Reboots" en de laatste crash onder "Stored Crash / Reboot Diagnostics".
- Staat "Scheduled Nightly Restart" aan? Dan is één herstart per nacht normaal.

Meer: [[Debuggen|NL-Hoe-de-OTGW-firmware-te-debuggen]], [De voeding controleren](https://otgw.tclcode.com/debugging.html#power)

### 12. Hoe vraag ik om hulp en welke logs hebben jullie nodig?

Vraag het op [Discord](https://discord.gg/zjW3ju7vGQ) of maak een [GitHub issue](https://github.com/rvdbreemen/OTGW-firmware/issues) aan. Een probleem nemen we alleen in analyse met een **capture** waarin het echt is opgetreden: het OpenTherm-verkeer en de firmware-log. Een schermafbeelding of een korte beschrijving is niet genoeg. Stuur mee:

- Een capture, gemaakt met het capture-script. Op **2.x** zit het in de flash-zip: `capture-mqtt-debug.bat` (Windows) of `capture-mqtt-debug.sh` (Linux, macOS); post de upload-zip die het maakt. Op **1.x** gebruik je `capture-mqtt-debug.bat` (Windows) of `capture-otgw.sh` (Linux, macOS) uit de releasebestanden. Zie [[Debuggen en hulp vragen|NL-Hoe-de-OTGW-firmware-te-debuggen]].
- Start het voordat het probleem optreedt en laat het lopen tot het is gebeurd.
- Vermeld welke firmwareversie en PIC-versie je hebt.

Let op: een opname bevat je wifi-naam, je MQTT-gebruikersnaam en het adres van je broker. Kijk hem na voordat je hem openbaar deelt.

Meer: [[Debuggen|NL-Hoe-de-OTGW-firmware-te-debuggen]]

---

## Knutselaar

🟡 **Knutselaar**

### 13. Hoe koppel ik de OTGW aan Home Assistant?

Via MQTT. MQTT is een berichtensysteem: een broker (een kleine server) geeft berichten door tussen apparaten.

1. Installeer een MQTT-broker, bijvoorbeeld de Mosquitto-add-on in Home Assistant.
2. Vul in de Settings van de OTGW "MQTT Broker Host/IP", "MQTT User" en "MQTT Password" in.
3. Vink "MQTT Enabled" aan. Na een verse installatie staat dit uit.
4. Laat "MQTT Auto-Discovery Prefix" op `homeassistant` staan.

Home Assistant vindt de OTGW dan vanzelf.

Meer: [[Home Assistant en anderen|NL-Hoe-het-te-gebruiken-met-Home-Assistant,-Homey-of-Domoticz-of-anderen]]

### 14. Een entiteit die ik verwacht verschijnt niet of staat op unknown

- Staat "MQTT Enabled" aan?
- De OTGW maakt een entiteit pas aan als hij die waarde op de OpenTherm-bus heeft gezien. Bij sommige waarden duurt dat een paar minuten.
- De OTGW ziet alleen wat je thermostaat aan de ketel vraagt. Vraagt de thermostaat nooit om een waarde, dan verschijnt die ook niet. Zie vraag 23.
- **Unknown:** de waarden worden niet bewaard (retained) op de broker. Herstart Home Assistant, dan stuurt de OTGW elke waarde opnieuw zodra hij die op de OpenTherm-bus ziet. Een waarde die niet verandert, stuurt hij ook één keer per "MQTT Interval" opnieuw (standaard 60 seconden).

Meer: [[Home Assistant en anderen|NL-Hoe-het-te-gebruiken-met-Home-Assistant,-Homey-of-Domoticz-of-anderen]]

### 15. Entiteiten zijn niet beschikbaar of staan er dubbel

**Niet beschikbaar:** alle entiteiten worden "unavailable" als de OTGW de verbinding met de MQTT-broker kwijt is. Controleer de wifi en de broker.

**Dubbel, of met `_2`:** Home Assistant houdt vaak een oud apparaat vast van een eerdere installatie. Verwijder het oude apparaat, ruim de oude bewaarde (retained) discovery-berichten op en herstart Home Assistant. De handleiding hieronder legt dat stap voor stap uit.

Meer: [Oude MQTT-topics opruimen](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/guides/MQTT_STALE_TOPICS_CLEANUP_NL.md)

### 16. Kan ik de ingebouwde OpenTherm Gateway-integratie van Home Assistant gebruiken?

Ja. Die integratie praat met de OTGW via poort 25238. Die poort staat standaard uit.

1. Vink in de Settings "Legacy: enable otmonitor TCP port 25238" aan.
2. Voeg in Home Assistant de integratie "OpenTherm Gateway" toe met `socket://<ip-van-je-otgw>:25238`.

Gebruik deze integratie niet tegelijk met MQTT-discovery. Dan krijg je dubbele entiteiten en twee systemen die allebei commando's sturen. Kies er één.

Meer: [[Home Assistant en anderen|NL-Hoe-het-te-gebruiken-met-Home-Assistant,-Homey-of-Domoticz-of-anderen]]

### 17. Werkt het met Domoticz, Homey, openHAB of Node-RED?

Ja, allemaal via MQTT.

- **Domoticz:** voeg de hardware "MQTT Auto Discovery Client Gateway with LAN interface" toe.
- **openHAB:** gebruik de MQTT-binding en accepteer de gevonden Things in de Inbox.
- **Homey:** gebruik de [OpenTherm Gateway MQTT-app](https://homey.app/en-us/app/com.gruijter.otgw/OpenTherm-Gateway-MQTT/).
- **Node-RED:** lees de topics onder `<prefix>/value/<node-id>/` en stuur commando's naar `<prefix>/set/<node-id>/`.

`<prefix>` is de instelling "MQTT Base Topic" (standaard `OTGW`). `<node-id>` is "MQTT Unique ID" (standaard `otgw-` plus het MAC-adres, bijvoorbeeld `otgw-AABBCCDDEEFF`).

Meer: [[Home Assistant en anderen|NL-Hoe-het-te-gebruiken-met-Home-Assistant,-Homey-of-Domoticz-of-anderen]], [Domoticz-handleiding (Engels)](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/guides/DOMOTICZ.md), [openHAB-handleiding (Engels)](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/guides/OPENHAB.md)

### 18. Hoe stuur ik een commando naar de OTGW?

Een commando ziet eruit als `XX=waarde`, bijvoorbeeld `TT=20.5`. Je kunt het op drie manieren sturen:

- **Webpagina:** typ het in het commandovak onder de log en klik op "Send".
- **MQTT:** publiceer `TT=20.5` naar `<prefix>/set/<node-id>/command` (zie vraag 17 voor `<prefix>` en `<node-id>`). Er zijn ook topics met een naam, zoals `.../setpoint` met als inhoud `20.5`.
- **REST:** `POST /api/v2/otgw/commands` met `{"command":"TT=20.5"}`.

Probeer een commando eerst met de hand. Automatiseer het daarna pas.

Meer: [[Commando's sturen|NL-Commandos-sturen-naar-de-OTGW]], [[De MQTT set-commando's|NL-De-MQTT-set-commandos-gebruiken]], [Alle PIC-commando's](https://otgw.tclcode.com/firmware.html#commands)

### 19. Mijn thermostaat negeert de kamertemperatuur die ik stuur

`TT` verandert de ingestelde temperatuur tot de volgende programmawissel. `TC` verandert hem blijvend. `TT=0` of `TC=0` maakt het weer ongedaan.

Dit werkt alleen als je thermostaat zelf om de override vraagt (OpenTherm-bericht 9). De OTGW zet jouw waarde in het antwoord op die vraag. Sommige thermostaten vragen er nooit om, en dan werkt het niet.

- Sommige thermostaten moeten eerst toestemming geven. Bij een Remeha iSense zet je externe bediening aan in het installateursmenu.
- Het kan even duren voordat de thermostaat de nieuwe waarde toont. Bij sommige thermostaten duurt dat 10 minuten of langer.
- Stuur het commando één keer. Herhaal het niet elke paar seconden.

**Remeha iSense: TC=0 zet het klokprogramma niet terug.** Dit is een bekende eigenaardigheid. De iSense neemt een extern setpoint één keer over en volgt latere wijzigingen op bericht 9 niet betrouwbaar; daarom wist de PIC-firmware een oude override voordat hij een nieuwe zet. Gebeurt er niets na `TC=0`:

1. Controleer of de iSense externe invoer accepteert: Menu > Instellingen > Installateur > Externe ingang moet op *Toestaan* staan. Dat is de fabrieksinstelling, dus dit speelt alleen als iemand het heeft veranderd.
2. Geef hem een paar minuten. De thermostaat vraagt bericht 9 en 100 in zijn eigen tempo op, niet elke seconde.
3. Blijft de override staan? Stuur `SR=99:0,1`. Bericht 99 is de remote override operating mode, en een low byte van 1 betekent in de OpenTherm-specificatie "Auto (klokprogramma)". Een communitylid bevestigde dat de iSense daarmee teruggaat naar zijn klokprogramma.
4. Een ingesteld antwoord blijft actief tot je het wist. Staat de iSense weer op zijn programma, stuur dan `CR=99`.

Via MQTT stuur je deze als payload naar `<basistopic>/set/<node-id>/command`. Werkt het dan nog niet, deel dan een paar minuten log rond het commando (zie vraag 12).

Bronnen: [OpenTherm-specificatie v4.2, MsgID 9 en 99](https://github.com/rvdbreemen/OTGW-firmware/blob/dev/docs/opentherm%20specification/OpenTherm-Protocol-Specification-v4.2.md), [PIC-commando's TC, SR, CR](https://otgw.tclcode.com/firmware.html#commands), [equipment matrix](https://otgw.tclcode.com/matrix.cgi) (elke vermelde iSense-versie leest bericht 9, 99 en 100), de installatiehandleiding van de Remeha iSense (tabel installateursinstellingen, *Externe ingang*) en de supportkanalen op de OTGW-Discord.

Meer: [TT-commando](https://otgw.tclcode.com/firmware.html#cmdtt), [[Commando's sturen|NL-Commandos-sturen-naar-de-OTGW]]

### 20. Hoe stuur ik zelf de aanvoertemperatuur?

- `CS=<temp>` bepaalt de gevraagde aanvoertemperatuur (control setpoint): de watertemperatuur waar de ketel naar stookt. Met `CS=0` krijgt de thermostaat de regie terug.
- Een `CS`-waarde van 8 of hoger moet je minstens elke minuut opnieuw sturen. Anders geeft de OTGW de regie terug aan de thermostaat. Dat is een veiligheid voor als je eigen programma vastloopt. Dit bestaat sinds PIC-firmware 5.2. Tot en met 5.7 (PIC16F88) en 6.4 (PIC16F1847) verlopen ook lagere waarden.
- Stoppen met verwarmen: stuur een lage `CS` en `CH=0`.
- `MM=<0-100>` begrenst de maximale modulatie. `MM=0` betekent minimaal vermogen, niet uit. Een niet-numerieke waarde (bijvoorbeeld `MM=T`) wist de instelling.

Let op: als je de thermostaat overneemt, kan zijn eigen regeling in de war raken. Test het voorzichtig.

Meer: [CS-commando](https://otgw.tclcode.com/firmware.html#cmdcs), [[De MQTT set-commando's|NL-De-MQTT-set-commandos-gebruiken]]

### 21. Hoe stuur ik de buitentemperatuur naar mijn thermostaat?

Stuur `OT=<temp>`, bijvoorbeeld `OT=7.3`. Toegestaan is -40 tot +64. Een niet-numerieke waarde (bijvoorbeeld `OT=-`) wist hem weer.

Via MQTT: publiceer `7.3` naar `<prefix>/set/<node-id>/outside`.

De thermostaat gebruikt de waarde alleen als hij om de buitentemperatuur vraagt. Niet elke thermostaat doet dat.

Meer: [OT-commando](https://otgw.tclcode.com/firmware.html#cmdot), [[De MQTT set-commando's|NL-De-MQTT-set-commandos-gebruiken]]

### 22. Hoe stuur ik het warme water aan?

- `HW=1` zegt tegen de ketel dat hij water warm moet houden, `HW=0` dat het niet hoeft. Elk ander los teken (bijvoorbeeld `HW=T`) geeft de regie terug aan de thermostaat. Dit werkt alleen als de ketel de kamerunit hierover laat beslissen.
- `HW=P` warmt het water één keer op (push). Alleen met een PIC16F1847, en nog experimenteel.
- `SW=<temp>` zet de warmwatertemperatuur. `SW=0` geeft die terug aan de thermostaat. Niet elke ketel ondersteunt dit.
- `BW=1` blokkeert alle warmwaterfuncties, bijvoorbeeld als een zonneboiler je warme water maakt. `BW=0` geeft het terug aan de thermostaat. Alleen met een PIC16F1847.

Meer: [HW-commando](https://otgw.tclcode.com/firmware.html#cmdhw), [BW-commando](https://otgw.tclcode.com/firmware.html#cmdbw)

### 23. Een waarde ontbreekt of toont ??? of ignored

- **Ontbreekt:** de OTGW ziet alleen wat de thermostaat vraagt. Stuur één keer `AA=<id>`. Dan vraagt de OTGW die waarde zelf aan de ketel. De PIC onthoudt dit, ook na een stroomstoring. Met `DA=<id>` haal je hem weer weg.
- Zet `AA` niet in het opstartcommando. Elke `AA` voegt een regel toe aan de lijst in de PIC (maximaal 32). Staat `AA` in het opstartcommando, dan groeit de lijst bij elke herstart tot hij vol is.
- `AA` heeft vrije slots nodig. Lees het deel "additional" op de site van Schelte.
- **`???`:** deze firmware toont geen `???`. Andere programma's tonen het als de ketel antwoordt met "Unknown-Data-Id": de ketel kent die waarde niet. In de log van deze firmware zie je dan `Unknown-Data-Id` met "(boiler does not implement)".
- **`<ignored>`:** een label dat deze firmware in de log zet. De OTGW heeft dit bericht vervangen door een eigen versie: de volgende regel (`R` of `A`) laat zien wat er echt is doorgestuurd. Het label staat ook bij een bericht met een pariteitsfout. Het is geen beslissing van de ketel.

Meer: [AA-commando](https://otgw.tclcode.com/firmware.html#cmdaa), [Vrije slots](https://otgw.tclcode.com/firmware.html#additional)

### 24. De modulatie staat op 0 procent. Staat mijn ketel uit?

Niet per se. Modulatie (OpenTherm-bericht 17) is relatief: een percentage tussen het minimale en het maximale vermogen van de ketel. Brandt de vlam, dan betekent 0% dus dat de ketel op zijn laagste vermogen brandt.

Wil je weten of de ketel echt brandt? Kijk dan naar de vlamstatus.

Meer: [OpenTherm-specificatie (Engels)](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/opentherm%20specification/OpenTherm-Protocol-Specification-v4.2.md)

### 25. Wat is het verschil tussen gateway-modus en monitor-modus?

- **Gateway-modus (`GW=1`):** de OTGW ontvangt elk bericht en stuurt het door. Hij kan berichten aanpassen. Deze modus heb je nodig voor commando's als `TT` of `CS`.
- **Monitor-modus (`GW=0`):** het signaal gaat er rechtstreeks doorheen. De OTGW luistert alleen mee en kan niets veranderen. Handig om de bedrading te testen.

De PIC slaat de modus op, dus na een herstart staat hij er nog. Bij een PIC16F1847 werkt dit vanaf firmware 6.3. De webpagina toont de modus bovenaan het OpenTherm Monitor-paneel. Wil je de modus bij elke start instellen? Zet `GW=1` in "Boot Command" en vink "Run Boot Command" aan.

Meer: [GW-commando](https://otgw.tclcode.com/firmware.html#cmdgw)

### 26. Wat betekenen Error 01 tot Error 04 in de log?

De PIC meldt deze fouten als hij een kapot OpenTherm-bericht ontvangt.

- **Error 01:** het signaal wisselt te snel van niveau. Staat standaard uit.
- **Error 02:** de stopbit was 0 in plaats van 1.
- **Error 03:** een bit kwam niet aan op het moment dat het verwacht werd. Tot ongeveer één per minuut is geen probleem.
- **Error 04:** een pariteitsfout. Veel van deze fouten betekenen dat de gegevens mogelijk niet kloppen.

Zie je veel Error 01- of Error 03-regels? Dan staat de referentiespanning van de PIC misschien verkeerd. `PR=V` laat de instelling zien en met `VR=<0-9>` verander je hem.

Meer: [Errors](https://otgw.tclcode.com/firmware.html#errors), [VR-commando](https://otgw.tclcode.com/firmware.html#cmdvr), [Problemen oplossen](https://otgw.tclcode.com/debugging.html)

### 27. Welke PIC-firmware moet ik draaien en hoe werk ik die bij?

Er zijn twee PIC-chips:

- PIC16F88: gateway-firmware 5.x (of ouder).
- PIC16F1847: gateway-firmware 6.x.

Bijwerken: ga naar Advanced > PIC firmware. Klik op ↺ om de nieuwe versie te downloaden en daarna op ↓ om hem te flashen. Als je de ESP flasht, verandert er niets aan de PIC.

De PIC flashen met OTmonitor via het netwerk wordt afgeraden.

Meer: [[PIC-firmware|NL-PIC-firmware]], [Wijzigingen per PIC-versie](https://otgw.tclcode.com/changelog.html)

### 28. Waar sluit ik een DS18B20-temperatuursensor aan?

Je hebt twee mogelijkheden:

- **Op de Wemos (ESP):** sluit hem aan met een pull-up-weerstand, vink "GPIO Sensors Enabled" aan en herstart. De OTGW zoekt alleen bij het opstarten naar sensoren. De waarden gaan naar MQTT en Home Assistant.
- **Op de PIC:** de PIC gebruikt de waarde in de OpenTherm-berichten, als buitentemperatuur of retourtemperatuur (`TS=O` of `TS=R`). Met een PIC16F1847 en firmware 6.6 of nieuwer publiceert de instelling "PIC Temperature Sensor" de meting ook naar MQTT.

Meer: [[DS18B20-sensoren gebruiken|NL-DS18B20-sensoren-gebruiken]]

### 29. Hoe gebruik ik OTmonitor of de Domoticz-plugin met deze firmware?

Beide verbinden met poort 25238. Die staat standaard uit: vink "Legacy: enable otmonitor TCP port 25238" aan. Verbind OTmonitor daarna met `<ip-van-je-otgw>:25238`. Er kunnen twee programma's tegelijk verbinden.

De Domoticz-plugin stuurt `PS=1`. Dan stuurt de PIC niet meer elk bericht door. Hij stuurt alleen een samenvattingsregel als de plugin daarom vraagt. De firmware leest die regel en publiceert de waarden naar MQTT. Je krijgt dan minder updates dan met gewone berichten. Met `PS=0` ga je terug.

Meer: [[Gebruik met OTmonitor|NL-Hoe-te-gebruiken-met-OTmonitor]], [OTmonitor](https://otgw.tclcode.com/otmonitor.html)

### 30. Kan ik ketelinstellingen uitlezen of wijzigen via de OTGW?

Een deel van de waarden kun je uitlezen. Sommige ketels hebben extra parameters (Transparent Slave Parameters). Met `PM=10` vraag je die op. Met `PM=12` vraag je de foutgeschiedenis (het foutgeheugen) op. Met een PIC16F1847 kun je met `TP` één parameter lezen of schrijven.

Elke fabrikant bepaalt zelf wat die parameters betekenen, en niet elke ketel ondersteunt ze. Meestal verander je ketelinstellingen op de ketel zelf.

Meer: [PM-commando](https://otgw.tclcode.com/firmware.html#cmdpm), [TP-commando](https://otgw.tclcode.com/firmware.html#cmdtp)

### 31. Mijn ketel slaat steeds aan en uit. Kan de OTGW dat oplossen?

Niet uit zichzelf. Schelte zegt het zo: de regelaar (je thermostaat) moet pendelen voorkomen. De firmware doet dat niet. Kijk naar de instellingen van je thermostaat en ketel, of vraag je installateur.

---

## Ontwikkelaar

🔵 **Ontwikkelaar**

### 32. Waar zit de REST API en waarom werken oude voorbeelden niet?

De API zit onder `/api/v2/`. Oude voorbeelden met `/api/v0/` of `/api/v1/` krijgen HTTP 410: die versies zijn in 1.2.0 verwijderd.

Voorbeeld: `curl http://otgw.local/api/v2/device/info`

Heb je een "Protected Endpoints Password" ingesteld? Dan heb je voor wijzigingen (en voor het uitlezen van de instellingen) HTTP Basic Auth nodig met gebruiker `admin`.

Meer: [[De REST API gebruiken|NL-Hoe-de-REST-API-te-gebruiken]], [API-overzicht (Engels)](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/api/README.md)

### 33. Hoe praat ik via het netwerk rechtstreeks met de PIC?

1. Vink "Legacy: enable otmonitor TCP port 25238" aan.
2. Open een TCP-verbinding naar `<ip-van-je-otgw>:25238`.
3. Je ontvangt elke regel die de PIC stuurt.
4. Stuur een commando en sluit het af met een carriage return (`\r`).

Er kunnen twee programma's verbinden. Er kan er maar één tegelijk schrijven. Dit is dezelfde poort die OTmonitor en de Home Assistant-integratie gebruiken.

Meer: [[Commando's sturen|NL-Commandos-sturen-naar-de-OTGW]]

### 34. Wat laat de telnet-debugpoort zien?

Verbind met telnet (bijvoorbeeld PuTTY) op poort 23. Je ziet dan de debuguitvoer van de firmware. Druk op `h` voor het menu. Elke toets doet één ding:

- `1` tot `6`: zet debuguitvoer aan of uit voor OpenTherm, REST, MQTT en meer.
- `D`: toont alle instellingen en de status.
- `F`: stuurt MQTT-discovery voor alle waarden opnieuw.
- `R`: herstart de OTGW.

Meer: [[Debuggen|NL-Hoe-de-OTGW-firmware-te-debuggen]]

### 35. Hoe bouw ik de firmware zelf?

Clone de repository met git (`git clone --branch v1.7.7 https://github.com/rvdbreemen/OTGW-firmware.git`). Gebruik geen ZIP-download, want het buildscript haalt twee libraries op met git. Voeg geen `--recurse-submodules` toe. Eén submodule is privé, en dan mislukt de clone. Start daarna `build.bat` (Windows) of `./build.sh` (Linux, macOS). Naast git heb je alleen Python 3 nodig. Het script installeert arduino-cli, de ESP8266-core 2.7.4 en alle libraries. Het maakt de `.ino.bin` en de `.littlefs.bin`.

Meer: [[Compileren|NL-Hoe-OTGW-firmware-te-compileren]]

### 36. Kan ik eigen bestanden op het bestandssysteem zetten?

Ja. Ga naar Advanced > File system contents en gebruik het vak "Upload File".

- Een eigen PIC-hexbestand zet je in de map `/pic16f88/` of `/pic16f1847/`, niet in de hoofdmap. Dan verschijnt het op de PIC firmware-pagina.
- Een `.bin`-bestand dat je hier uploadt, wordt alleen opgeslagen, niet geflasht. Gebruik daarvoor "Update Firmware".
- Een update met "Flash LittleFS" vervangt het hele bestandssysteem. Je instellingen en sensornamen komen terug, maar andere bestanden die je zelf hebt toegevoegd niet. Bewaar een kopie.

Meer: [[Bestanden uploaden naar LittleFS|NL-Hoe-bestanden-uploaden-naar-LittleFS]]

### 37. Is er een endpoint voor Telegraf of InfluxDB?

Ja: `GET /api/v2/otgw/telegraf`. Dat geeft dezelfde gegevens als `/api/v2/otgw/otmonitor`.

Er zit een limiet op: ongeveer één verzoek per 1,5 seconde. Snellere verzoeken krijgen HTTP 429 met een `Retry-After`-header. Vraag dus niet vaker dan eens per 2 seconden.

Meer: [[De REST API gebruiken|NL-Hoe-de-REST-API-te-gebruiken]]
