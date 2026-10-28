*English: [[DS18B20 sensors, relay outputs and S0 counter|Using-DS18B20-sensor-with-ESP-firmware]]*

# DS18B20-sensoren, relaisuitgangen en S0-teller

🟡 **Knutselaar** (je moet kunnen solderen)

De ESP kan meer dan praten met de PIC. Met een vrije pin op de ESP kun je:

- een of meer **DS18B20-temperatuursensoren** uitlezen (bijvoorbeeld op de aanvoer- en retourleiding),
- een **relais** schakelen als een statusbit van de ketel verandert (bijvoorbeeld "cv is aan"),
- pulsen tellen van een **S0-energiemeter**.

De sensorwaarden gaan naar MQTT (en naar Home Assistant, als je auto discovery gebruikt). Je kunt ze ook uitlezen met de REST API.

## Kies een vrije pin

Het OTGW-bord is hier niet voor ontworpen, maar een paar ESP-pinnen zijn ongebruikt. De web UI vraagt om het **GPIO-nummer**, niet om het label op het bord.

| Label | GPIO | Wemos D1 mini (bord v2.3 en nieuwer) | NodeMCU (bord v2.0) |
|---|:-:|:-:|:-:|
| D6 | 12 | vrij | vrij |
| D7 | 13 | vrij | vrij |
| SD3 | 10 | **niet aanwezig op het bord** | vrij |

Let op:

- De standaardwaarde in de firmware voor de DS18B20-pin is **GPIO10 (SD3)**. Een Wemos D1 mini heeft geen SD3-pin. Op een D1 mini moet je de pin **aanpassen** naar een andere vrije pin, bijvoorbeeld GPIO13 (D7).
- De S0-teller gebruikt standaard GPIO12 (D6). Kies voor de DS18B20 een *andere* pin, zodat ze elkaar niet in de weg zitten.
- De relaisuitgang gebruikt standaard GPIO16. Dat is pin D0, op zowel de Wemos D1 mini als de NodeMCU. De firmware gebruikt D0 ook voor de tweede led. Kies een andere vrije pin voor het relais.
- Gebruik geen pinnen die het bord al gebruikt. De firmware controleert alleen of de sensor-, S0- en uitgangspin niet gelijk zijn. Zijn ze dat wel, dan schrijft hij een waarschuwing in het telnet-debuglog en slaat hij de pin toch op. De web UI toont geen waarschuwing. De overige pinnen van het bord controleert de firmware niet.
- Bord v2.3 heeft extra gaatjes naast de pinnen, zodat je makkelijk draadjes kunt solderen. Bij een NodeMCU kun je solderen op de pin van de NodeMCU of op de onderkant van het OTGW-bord.

## Temperatuursensoren op de ESP (DS18B20)

### Aansluiten

1. Sluit de datadraad (DQ) van de sensor aan op je gekozen pin.
2. Sluit de massa van de sensor aan op GND en de voeding op 3,3 V.
3. Plaats een **pull-up-weerstand van 4,7 kΩ** (4k7) tussen de datapin en 3,3 V.
4. Je kunt meerdere sensoren op dezelfde pin zetten. Gebruik een breadboard of een kleine klemmenstrook om ze te verbinden.

Voor lange kabels staat er een tabel in [dallas-temperature-sensors.md](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/features/dallas-temperature-sensors.md) (Engels). Heb je problemen? Test de sensor dan eerst met alleen een ESP, zoals beschreven in [DS18B20 basics](https://www.best-microcontroller-projects.com/ds18b20.html) (Engels).

### Instellingen

Open **Settings** in de web UI en zoek deze instellingen:

| Instelling | Betekenis | Standaard |
|---|---|---|
| GPIO Sensors Enabled | Zet de sensoren aan | uit |
| GPIO Sensor Pin (SD3 = GPIO10 => 10) | GPIO-nummer van de datapin | 10 |
| GPIO Publish Interval (sec) | Hoe vaak de waarde wordt gelezen en verstuurd | 20 |
| GPIO Sensors Legacy Format | Oud MQTT-adresformaat van voor 1.0. Laat uit. | uit |

1. Zet de sensoren aan en vul het GPIO-nummer in.
2. Klik op **Save** en wacht ongeveer 2 seconden. De firmware slaat de instellingen kort na de laatste wijziging op.
3. **Herstart de ESP.** De firmware zoekt alleen bij het opstarten naar sensoren. Voeg je later een sensor toe, herstart dan opnieuw.

Gebruik geen heel kort interval. Tussen 10 en 60 seconden werkt goed.

### Waar komen de waarden terecht?

- **MQTT:** elke sensor krijgt een eigen topic: `<top topic>/value/<node id>/<sensoradres>`. De waarde is in graden Celsius met één decimaal. Het sensoradres is het 16-cijferige hexadecimale nummer van die sensor.
- **Home Assistant:** met MQTT auto discovery verschijnen de sensoren vanzelf.
- **REST:** `GET /api/v2/sensors` toont de sensoren en hun laatste waarde.
- Koppel je een sensor los, dan blijft zijn laatste waarde staan. Er wordt dan niets nieuws verstuurd.

### Sensorlabels

Een sensoradres is lastig te lezen. De firmware geeft nieuwe sensoren een standaardlabel. Een eigen naam geef je door op de sensornaam in de tabel op de hoofdpagina te klikken. Het kan ook met de REST API (`/api/v2/sensors/labels`, zie [[De REST API gebruiken|NL-Hoe-de-REST-API-te-gebruiken]]). De labels staan in het bestand `dallas_labels.ini`. De Flash utility kan dit bestand downloaden als back-up vóór een flash van het bestandssysteem.

### Wat kan ik ermee?

De firmware geeft de waarden alleen door. Jij bepaalt wat ze betekenen: buiten-, retour- of aanvoertemperatuur. Maak er grafieken van, of stuur de buitentemperatuur terug naar de gateway met het MQTT-commando `outside` (zie [[De MQTT set-commando's gebruiken|NL-De-MQTT-set-commandos-gebruiken]]).

## Temperatuursensoren op de PIC (alternatief)

De PIC zelf kan ook een DS18B20 of DS18S20 uitlezen. Dit is iets anders dan de ESP-sensoren hierboven.

- De sensor komt op GPIO B van de PIC, met een weerstand van 4k7 naar Vcc. Zet die pin op de sensorfunctie met `GB=7`. Wat hij meet kies je met het commando `TS=O` (buitentemperatuur) of `TS=R` (retourwatertemperatuur).
- De waarde wordt alleen aan de **thermostaat** getoond als de thermostaat ernaar vraagt. Vraagt je thermostaat er nooit naar, dan zie je niets.
- Sinds firmware 1.7.7 is er een instelling **PIC Temperature Sensor**. Staat die aan, dan vraagt de ESP de PIC elke 3 minuten om de sensortemperatuur (commando `PR=E`). Hij publiceert die naar MQTT als `<top topic>/value/<node id>/otgw-pic/temperature_reading`. Volgens de documentatie van Schelte werkt `PR=E` alleen op de PIC16F1847.

Schelte beschrijft de PIC-kant op [de firmwarepagina](https://otgw.tclcode.com/firmware.html) (zoek op "TS=").

## Relaisuitgang (GPIO-uitgang)

De ESP kan een pin hoog of laag schakelen op basis van **één bit** van de ketelstatus. Gebruik dit om een relais voor een pomp of klep aan te sturen.

| Instelling | Betekenis | Standaard |
|---|---|---|
| GPIO Output Trigger Enabled | Zet de uitgang aan | uit |
| GPIO Output Pin | GPIO-nummer van de uitgang | 16 |
| GPIO Trigger Bit (0-15) | Welk statusbit de pin volgt | 0 |

Herstart de ESP na het wijzigen van deze instellingen.

De pin volgt het bit voortdurend: bit gezet = pin hoog, bit niet gezet = pin laag. De status is een getal van 16 bits. De ketelstatus (slave) staat in bit 0 tot en met 7 en de thermostaatstatus (master) in bit 8 tot en met 15. De slave-bits zijn:

| Bit | Betekenis |
|:-:|---|
| 0 | Storing |
| 1 | Centrale verwarming actief |
| 2 | Warm water actief |
| 3 | Vlam aan |

De standaard (bit 0) is het storingsbit. Voor "pomp aan zolang de ketel verwarmt" gebruik je bit 1. De OpenTherm-specificatie (MsgID 0, status) geeft alle statusbits.

Sluit de pin aan op een relaisbordje met een drivertransistor. Sluit een relaisspoel nooit direct aan op de pin. Wees voorzichtig met netspanning.

## S0-pulsteller

De S0-teller telt pulsen van een S0-meter (een contact dat sluit bij elke eenheid energie).

| Instelling | Standaard |
|---|---|
| S0 Counter Enabled | uit |
| S0 Counter Pin (D6 = GPIO12 => 12) | 12 (D6) |
| S0 Counter Debounce Time (ms) | 80 |
| S0 Pulses per kWh | 1000 |
| S0 Counter Interval (sec) | 60 |

Herstart na het wijzigen van deze instellingen. Sluit het S0-contact aan tussen de pin en GND. De ESP gebruikt een interne pull-up, dus je hebt geen weerstand nodig.

Zijn er pulsen binnengekomen, dan worden de waarden per interval verstuurd naar `<top topic>/value/<node id>/`: `s0pulsecount`, `s0pulsecounttot`, `s0pulsetime` en `s0powerkw`.

## Problemen?

- Geen sensorwaarden: heb je de ESP herstart na het aanzetten van de sensoren? Zit de pull-up erin? Heb je op een Wemos D1 mini de pin aangepast van de standaard GPIO10?
- Live meekijken: verbind met telnet-poort 23 en druk op `5` om de sensor-debuguitvoer aan of uit te zetten (zie [[Debuggen en hulp vragen|NL-Hoe-de-OTGW-firmware-te-debuggen]]).
