*English: [[English start page|Home]]*

# OTGW-firmware wiki

🟢 **Nieuwe gebruiker** · 🟡 **Knutselaar** · 🔵 **Ontwikkelaar**

De OpenTherm Gateway (OTGW) zit tussen je thermostaat en je ketel. Hij kan de berichten ertussen lezen en aanpassen. De OTGW-firmware draait op een kleine wifi-module (een ESP8266, zoals een Wemos D1 mini) op de OTGW. Je krijgt er een webpagina, MQTT, een REST API en een netwerkpoort bij. Zo koppel je de OTGW aan Home Assistant, Homey, Domoticz en andere systemen.

Deze wiki beschrijft firmware 1.x. De nieuwste versie staat op de [Releases-pagina](https://github.com/rvdbreemen/OTGW-firmware/releases/latest).

## Begin hier (eerste keer)

1. [[Wat heb ik nodig? OTGW-hardwareversies|NL---Documentatie-van-nodoshop-hardware-revisies]]
2. [[De firmware voor het eerst installeren|NL-Flashen-van-de-binary-release-naar-de-ESP]]
3. [[De OTGW verbinden met je wifi|NL-Configueer-de-WIFI-instellingen-met-de-Web-UI]]
4. [[De instellingen van de OTGW-firmware|NL-Configureren-van-de-OTGW-firmware-instellingen]]
5. [[Gebruik met Home Assistant, Homey, Domoticz en anderen|NL-Hoe-het-te-gebruiken-met-Home-Assistant,-Homey-of-Domoticz-of-anderen]]

## 🟢 Nieuwe gebruikers

* [[Wat heb ik nodig? OTGW-hardwareversies|NL---Documentatie-van-nodoshop-hardware-revisies]]: welke hardware, aansluiten, jumpers en voeding.
* [[De firmware voor het eerst installeren|NL-Flashen-van-de-binary-release-naar-de-ESP]]: zet de firmware op je wifi-module.
* [[De OTGW verbinden met je wifi|NL-Configueer-de-WIFI-instellingen-met-de-Web-UI]]: eerste keer instellen en je wifi wijzigen.
* [[De instellingen van de OTGW-firmware|NL-Configureren-van-de-OTGW-firmware-instellingen]]: alle instellingen uitgelegd.
* [[Bijwerken naar een nieuwe versie via wifi|NL-Bijwerken-via-Over-The-Air-flashing]]: bijwerken zonder kabel.
* [[De betekenis van de blauwe leds|NL-De-betekenis-van-de-blauwe-LEDs]]: wat de twee blauwe leds je vertellen.
* [[Veelgestelde vragen|NL-Veelgestelde-vragen]]: antwoorden op wat mensen het vaakst vragen.

## 🟡 Knutselaars

* [[Gebruik met Home Assistant, Homey, Domoticz en anderen|NL-Hoe-het-te-gebruiken-met-Home-Assistant,-Homey-of-Domoticz-of-anderen]]: koppel je domotica.
* [[De MQTT set-commando's gebruiken|NL-De-MQTT-set-commandos-gebruiken]]: waarden aanpassen via MQTT.
* [[Commando's sturen naar de OTGW|NL-Commandos-sturen-naar-de-OTGW]]: via MQTT, REST of de netwerkpoort.
* [[Gebruik met OTmonitor|NL-Hoe-te-gebruiken-met-OTmonitor]]: de desktoptool van Schelte Bron.
* [[PIC-firmware: wat het is en hoe je het bijwerkt|NL-PIC-firmware]]: de chip die OpenTherm spreekt.
* [[DS18B20-sensoren, relaisuitgangen en S0-teller|NL-DS18B20-sensoren-gebruiken]]: extra sensoren en uitgangen.
* [[Debuggen en hulp vragen|NL-Hoe-de-OTGW-firmware-te-debuggen]]: logs en wat je ons moet sturen.

## 🔵 Ontwikkelaars

* [[De REST API gebruiken|NL-Hoe-de-REST-API-te-gebruiken]]: de `/api/v2`-endpoints.
* [[De firmware zelf compileren|NL-Hoe-OTGW-firmware-te-compileren]]: bouw hem uit de broncode.
* [[Bestanden uploaden naar het bestandssysteem (LittleFS)|NL-Hoe-bestanden-uploaden-naar-LittleFS]]: de webbestanden op het apparaat aanpassen.

## Hulp

* Begin met de [[Veelgestelde vragen|NL-Veelgestelde-vragen]] en [[Debuggen en hulp vragen|NL-Hoe-de-OTGW-firmware-te-debuggen]].
* Vraag het op [Discord](https://discord.gg/zjW3ju7vGQ).
* Meld een probleem of vraag een functie aan: [GitHub issues](https://github.com/rvdbreemen/OTGW-firmware/issues).
* Het OTGW-ontwerp en de PIC-firmware komen van Schelte Bron: [otgw.tclcode.com](https://otgw.tclcode.com).
* Hardware kopen: [Nodo Shop](https://www.nodo-shop.nl).
