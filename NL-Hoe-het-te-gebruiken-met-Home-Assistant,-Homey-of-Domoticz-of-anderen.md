*English: [[Use with Home Assistant, Homey, Domoticz and others|How-to-use-it-with-Home-Assistant,-Homey-or-Domoticz-or-others]]*

# Gebruik met Home Assistant, Homey, Domoticz en anderen

🟡 **Knutselaar**

Deze pagina laat zien hoe je de OTGW-firmware koppelt aan je domotica. Home Assistant staat stap voor stap uitgelegd. Korte stukken gaan over Homey, Domoticz, openHAB en Node-RED.

## Kies een manier om te koppelen

| Manier | Gebruik voor | Opmerking |
|---|---|---|
| **MQTT** (aanbevolen) | Home Assistant, Homey, openHAB, Node-RED, Domoticz | Je hebt een MQTT-broker nodig. Waarden, discovery en set-commando's werken allemaal. |
| **Poort 25238** (serieel over het netwerk) | De Home Assistant-integratie "OpenTherm Gateway", OTmonitor, de klassieke Domoticz-plugin | **Standaard uit.** Zie hieronder. |
| **REST API** | Je eigen scripts | Zie [[De REST API gebruiken|NL-Hoe-de-REST-API-te-gebruiken]]. |

*MQTT-broker: de server die berichten tussen apparaten doorgeeft. Mosquitto is een bekende.*

**Gebruik nooit beide in Home Assistant.** Kies de ingebouwde integratie "OpenTherm Gateway" (poort 25238) of MQTT. Gebruik je ze allebei, dan krijg je dubbele entiteiten met dezelfde naam. Dan weet je niet welke de juiste is.

### Poort 25238 staat standaard uit

1. Open de web UI en ga naar **Settings**.
2. Vink **Legacy: enable otmonitor TCP port 25238** aan.
3. Klik onderaan op **Save** en wacht op "Saving changes... SUCCESS".

De poort accepteert 2 clients tegelijk (sinds versie 1.7.6). Voor OTmonitor zie [[Gebruik met OTmonitor|NL-Hoe-te-gebruiken-met-OTmonitor]].

Voor de Home Assistant-integratie "OpenTherm Gateway" vul je als apparaat `socket://<ip-van-je-OTGW>:25238` in. Poort 23 is de debugpoort, niet deze.

## Home Assistant met MQTT, stap voor stap

### 1. De broker instellen

1. Installeer een MQTT-broker. In Home Assistant kun je de add-on **Mosquitto broker** gebruiken.
2. Maak een gebruiker met wachtwoord voor de OTGW. Laat de broker een gebruikersnaam en wachtwoord eisen.
3. Voeg de **MQTT**-integratie toe in Home Assistant (Instellingen > Apparaten & diensten) en stel daarin je broker in.

### 2. De OTGW instellen

1. Open de web UI van de OTGW (`http://otgw.local` of het IP-adres) en ga naar **Settings**.
2. Vink **MQTT Enabled** aan. Na een verse installatie staat MQTT uit.
3. Vul deze velden in:

| Veld | Wat je invult |
|---|---|
| MQTT Broker Host/IP | Het adres van je broker |
| MQTT Broker Port | `1883` (standaard) |
| MQTT User | De gebruiker die je voor de OTGW hebt gemaakt |
| MQTT Password | Het wachtwoord |
| MQTT Base Topic | Laat staan op `OTGW` (standaard) |
| MQTT Auto-Discovery Prefix | `homeassistant` (moet gelijk zijn aan Home Assistant) |

4. Laat **MQTT Unique ID** staan, tenzij je weet waarom je het wijzigt. Standaard is dat `otgw-` met het MAC-adres erachter.
5. Klik onderaan op **Save** en wacht op "Saving changes... SUCCESS".

### 3. Controleren of het werkt

Na korte tijd verschijnt de OTGW in Home Assistant als apparaat met sensoren, binaire sensoren, climate-entiteiten en een paar bedieningselementen. Je hoeft niets te herstarten.

Wil je de ruwe topics bekijken? Verbind [MQTT Explorer](http://mqtt-explorer.com) met je broker. Je ziet daar elk bericht. Dit is de snelste manier om uit te zoeken wat er misgaat.

## Waarom ontbreekt een entiteit, is hij niet beschikbaar of dubbel?

### Ontbreekt

De firmware maakt een entiteit pas aan als die waarde op de OpenTherm-bus is gezien (just-in-time discovery). Veelgebruikte waarden (temperaturen, setpoints) verschijnen binnen seconden. Zeldzame waarden kunnen minuten duren. Stuurt je ketel een waarde nooit, dan verschijnt de entiteit nooit. Dat is normaal.

Alles opnieuw aankondigen:
- Maak telnet-verbinding op poort 23 en druk op `F`, of
- voer `curl -X POST http://otgw.local/api/v2/discovery/republish` uit (maximaal één keer per minuut). Heb je een **Protected Endpoints Password** ingesteld, voeg dan `-u admin:<wachtwoord>` toe.

### Niet beschikbaar

Beschikbaarheid volgt de MQTT-verbinding van de OTGW, niet de ketel. De firmware zet een "last will"-bericht (`offline`) op het topic `<base topic>/value/<node-id>`. De broker stuurt dat als de OTGW wegvalt. Controleer wifi, brokeradres, gebruiker en wachtwoord.

### Verouderd of dubbel

Dit gebeurt na een upgrade van een oude versie, of als je de Unique ID wijzigt. Ruim zo op:

1. Verwijder in Home Assistant het oude OTGW-apparaat en de bijbehorende entiteiten.
2. Verwijder de oude bewaarde (retained) `homeassistant/.../config`-topics van de broker. Dat kan met MQTT Explorer.
3. Herstart Home Assistant.
4. Herstart de OTGW.

Meer uitleg: [handleiding opschonen verouderde topics](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/guides/MQTT_STALE_TOPICS_CLEANUP_NL.md) (Engels: [EN](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/guides/MQTT_STALE_TOPICS_CLEANUP.md)).

### Heb ik "MQTT Raw OpenTherm Messages" nodig?

Nee. Laat **MQTT Raw OpenTherm Messages** uit. Het overspoelt de broker en Home Assistant gebruikt het niet.

## Topicstructuur

Het standaard base topic is `OTGW` en de node-id is `otgw-<MAC>` (het MAC-adres in 12 hexadecimale tekens met hoofdletters, bijvoorbeeld `otgw-AABBCCDDEEFF`).

| Topic | Betekenis |
|---|---|
| `OTGW/value/otgw-AABBCCDDEEFF/<naam>` | Een waarde van de gateway. Waarden worden zonder "retain" gepubliceerd. |
| `OTGW/value/otgw-AABBCCDDEEFF` | `online` / `offline` (het beschikbaarheidstopic) |
| `OTGW/set/otgw-AABBCCDDEEFF/<commando>` | Een commando sturen. Zie [[De MQTT set-commando's gebruiken|NL-De-MQTT-set-commandos-gebruiken]]. |
| `OTGW/value/otgw-AABBCCDDEEFF/otmessage` | Ruwe OpenTherm-frames, alleen als **MQTT Raw OpenTherm Messages** aan staat |

Een waarde wordt verstuurd als die verandert, en daarnaast elke 60 seconden opnieuw als hartslag (instellingen **MQTT Publish On-Change** en **MQTT Interval**). De volledige topiclijst staat in de [MQTT-referentie](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/api/MQTT.md).

## Andere systemen

### Homey

Gebruik de app **OpenTherm Gateway MQTT** van gruijter: https://homey.app/en-us/app/com.gruijter.otgw/OpenTherm-Gateway-MQTT/ . De app leest de MQTT-topics van deze firmware.

### Domoticz

Er zijn drie manieren:

- **MQTT met de ingebouwde auto discovery van Domoticz** (aanbevolen). Voeg in Domoticz de hardware **MQTT Auto Discovery Client Gateway with LAN interface** toe. Vul je broker in en zet **Auto Discovery Prefix** op `homeassistant`, net als in de OTGW. Zet daarna de OTGW-apparaten aan onder **Setup > Devices**. Stap voor stap: de [Domoticz-handleiding](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/guides/DOMOTICZ.md) in de repository (Engels).
- **MQTT-plugin** van proditaki: https://github.com/proditaki/OTGW-Domoticz-MQTT-Client . Deze oudere plugin is voor het laatst bijgewerkt in januari 2022. Het hardwaretype heet **OTGW MqttClient**, met velden voor de broker, het OTGW Server address, het discovery topic (`homeassistant`) en het OTGW-topic (`OTGW`).
- **Klassieke plugin via poort 25238.** Zet eerst de poort aan (zie boven). Deze plugin stuurt `PS=1` (samenvattingsmodus). Daardoor stoppen de ruwe OpenTherm-berichten. De firmware leest de samenvattingsregels en publiceert ze nog steeds naar MQTT. Komen de ruwe berichten terug, dan merkt de firmware dat de samenvattingsmodus weer uit staat.

### openHAB

openHAB leest de Home Assistant discovery-berichten, dus de OTGW verschijnt zonder extra instellingen in de firmware. Zie de [openHAB-handleiding](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/guides/OPENHAB.md).

### Node-RED en andere

Abonneer je op `OTGW/value/#` en publiceer commando's naar `OTGW/set/<node-id>/...` met een MQTT-node. Test een commando eerst met de hand (MQTT Explorer) en automatiseer het daarna.
