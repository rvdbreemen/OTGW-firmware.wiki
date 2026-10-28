*English: [[Configure the OTGW firmware settings|How-to-setup-another-OTGW-using-the-WebUI]]*

# De instellingen van de OTGW-firmware

🟢 **Nieuwe gebruiker** 🟡 **Knutselaar**

Deze pagina legt elke instelling uit die je in de webinterface kunt wijzigen. De OTGW werkt ook met de standaardwaarden. De meeste mensen hebben alleen het MQTT-deel nodig.

## Instellingen wijzigen

1. Open de webpagina van je OTGW (zie [[De OTGW verbinden met je wifi|NL-Configueer-de-WIFI-instellingen-met-de-Web-UI]]).
2. Klik rechtsboven op **Settings**.
3. Wijzig een veld. Onderaan verschijnt een knop **Save**.
4. Klik op **Save**. De pagina meldt "Saving changes... SUCCESS".

Let op:

- De Settings-pagina is één lange lijst. Op deze pagina zijn de instellingen per onderwerp gegroepeerd, zodat je ze makkelijker vindt.
- De instellingen staan in het bestand `settings.ini` op het apparaat. Bijwerken via wifi behoudt ze (zie [[Bijwerken naar een nieuwe versie via wifi|NL-Bijwerken-via-Over-The-Air-flashing]]).
- Flash je via USB en wis je daarbij de hele chip (eerste installatie)? Dan gaan alle instellingen terug naar de standaardwaarden.
- Sommige wijzigingen werken pas na een herstart. Dat geldt voor de hostnaam en een vast IP-adres. Het geldt ook als je een sensor, teller of uitgang aan- of uitzet, of de pin ervan wijzigt. Herstart met **Advanced** > **File system contents** > **ReBoot**.

## Netwerk

| Label | Standaard | Wat het doet |
| --- | --- | --- |
| **Hostname** | `OTGW` | De naam van het apparaat op je netwerk. De webpagina is dan `http://<hostname>.local`. Gebruik letters, cijfers en streepjes. Herstart nodig. |
| **Wi-Fi Network (SSID)** | | Het netwerk waarmee je verbonden bent. Je kunt hier niets typen. De knop **Reset WiFi** wist de opgeslagen wifi-login (zie de wifi-pagina). |
| **IP Configuration** | DHCP | Haal het vinkje weg bij **Use DHCP (automatic IP)** om **IP Address**, **Subnet Mask**, **Gateway** en **DNS Server 1/2** in te stellen. Herstart nodig. |
| **Protected Endpoints Password** | leeg | Een wachtwoord voor de beheerpagina's: instellingen, bestandssysteem, herstart en firmware-update. De gebruikersnaam is `admin`. Leeg betekent geen wachtwoord. |
| **Legacy: enable otmonitor TCP port 25238** | uit | Opent TCP-poort 25238. Zet dit aan als je OTmonitor, de Home Assistant-integratie "OpenTherm Gateway" of Domoticz via het netwerk gebruikt. Er kunnen maximaal twee programma's tegelijk verbinden. |
| **Scheduled Nightly Restart** | uit | Start het apparaat één keer per dag opnieuw op. Heeft de tijd (NTP) nodig. |
| **Nightly Restart Hour (0-23)** | 4 | Het uur van die herstart. |

## MQTT en Home Assistant

Met MQTT stuurt de OTGW zijn waarden naar Home Assistant en andere systemen. Je hebt een MQTT-broker nodig (bijvoorbeeld Mosquitto). De broker is de server die berichten tussen apparaten doorgeeft.

**Een verse installatie begint met MQTT uit.** Vink eerst **MQTT Enabled** aan, anders wordt er niets gepubliceerd.

| Label | Standaard | Wat het doet |
| --- | --- | --- |
| **MQTT Enabled** | uit bij een verse installatie | Zet MQTT aan of uit. |
| **MQTT Broker Host/IP** | `homeassistant.local` | Naam of IP-adres van je broker. |
| **MQTT Broker Port** | 1883 | De poort van de broker. Verander dit alleen als je broker een andere poort gebruikt. |
| **MQTT User** | leeg | Gebruikersnaam voor de broker. Laat leeg als je broker geen login vraagt. |
| **MQTT Password** | leeg | Wachtwoord voor de broker. Na het opslaan zie je het nooit meer. |
| **MQTT Base Topic** | `OTGW` | Het begin van elk topic. Geef elke OTGW een eigen basistopic als je er meer dan één hebt. |
| **MQTT Auto-Discovery Prefix** | `homeassistant` | Het voorvoegsel waarop Home Assistant naar nieuwe apparaten luistert. Verander het alleen als je dit ook in Home Assistant hebt veranderd. |
| **MQTT Unique ID** | `otgw-<MAC>` | De identiteit van dit apparaat in Home Assistant. Laat dit staan. |
| **MQTT Publish On-Change** | aan | Publiceert een waarde als die verandert. Af en toe stuurt hij de waarde nog eens. |
| **MQTT Interval** | 60 | Seconden tussen die herhalingen. Vink je **MQTT Publish On-Change** uit, dan verdwijnt dit veld en wordt de waarde `0`. De OTGW publiceert dan elk bericht (het oude gedrag). |
| **MQTT Separate Sources** | uit | Publiceert waarden van thermostaat en ketel op aparte topics. |
| **MQTT Raw OpenTherm Messages** | uit | Publiceert elk ruw OpenTherm-bericht. Dit overspoelt de broker. Je hebt het normaal niet nodig. |

Meer over MQTT en Home Assistant: [[Home Assistant, Homey, Domoticz en anderen|NL-Hoe-het-te-gebruiken-met-Home-Assistant,-Homey-of-Domoticz-of-anderen]].

## Tijd

| Label | Standaard | Wat het doet |
| --- | --- | --- |
| **NTP Enabled** | aan | Haalt de tijd op bij een tijdserver. De nachtelijke herstart heeft dit nodig. |
| **NTP Timezone** | `Europe/Amsterdam` | Je tijdzone als naam, bijvoorbeeld `Europe/London`. |
| **NTP Hostname** | `pool.ntp.org` | De tijdserver. De standaardwaarde is meestal prima. |
| **Send Time to Thermostat** | uit | Stuurt de tijd via de OTGW naar de thermostaat. |

## Opstartcommando

| Label | Standaard | Wat het doet |
| --- | --- | --- |
| **Run Boot Command** | uit | Stuurt de commando's hieronder na elke start naar de OTGW. |
| **Boot Command** | `GW=1` bij een verse installatie | Een of meer commando's, gescheiden door `;`. Elk commando ziet eruit als `XX=waarde`, bijvoorbeeld `GW=1`. Maximaal 128 tekens. |

Goed om te weten:

- Een verse installatie heeft al `GW=1` (gateway-modus) in dit veld staan. Het wordt alleen verstuurd als **Run Boot Command** aan staat.
- Zet er **geen** `AA=` in. De PIC bewaart dat commando zelf, dus je hoeft het maar één keer te sturen. Schelte Bron (maker van de PIC-firmware) raadt aan om nooit een `AA`-commando in het opstartcommando te zetten.
- Het opstartcommando wordt overgeslagen als er geen PIC is, of als op de PIC de diagnose-firmware draait.
- Commando's staan uitgelegd op de [[commando-pagina|NL-Commandos-sturen-naar-de-OTGW]].

## Sensoren en uitgangen

Zet je een van deze aan of uit, of wijzig je een pin of triggerbit? Dan is een herstart nodig. Een nieuw interval werkt meteen. Bedrading en gebruik: [[DS18B20-sensoren|NL-DS18B20-sensoren-gebruiken]].

| Label | Standaard | Wat het doet |
| --- | --- | --- |
| **GPIO Sensors Enabled** | uit | Zet DS18B20-temperatuursensoren aan op een vrije pin. |
| **GPIO Sensor Pin (SD3 = GPIO10 => 10)** | 10 | Het GPIO-nummer van die pin. |
| **GPIO Publish Interval (sec)** | 20 | Hoe vaak sensorwaarden worden verstuurd. |
| **GPIO Sensors Legacy Format** | uit | Het oude berichtformaat. Laat uit. |
| **S0 Counter Enabled** | uit | Telt pulsen van een energiemeter (S0-uitgang). |
| **S0 Counter Pin (D6 = GPIO12 => 12)** | 12 | Het GPIO-nummer van de ingang. |
| **S0 Counter Interval (sec)** | 60 | Hoe vaak de telling wordt verstuurd. |
| **S0 Counter Debounce Time (ms)** | 80 | Negeert pulsen die dichter op elkaar zitten dan dit. |
| **S0 Pulses per kWh** | 1000 | Het pulsaantal van je meter. |
| **GPIO Output Trigger Enabled** | uit | Schakelt een pin met een OpenTherm-statusvlag (bijvoorbeeld "centrale verwarming aan"). |
| **GPIO Output Pin** | 16 | Het GPIO-nummer van de uitgang. |
| **GPIO Trigger Bit (0-15)** | 0 | Welke statusvlag de pin schakelt. |
| **PIC Temperature Sensor** | uit | Leest elke 3 minuten een temperatuursensor op de PIC en publiceert die. Nieuw in 1.7.7. |

## Overig

| Label | Standaard | Wat het doet |
| --- | --- | --- |
| **Heartbeat LED** | aan | Laat de blauwe led knipperen. Zet dit uit als het licht je stoort. Zie [[de blauwe leds|NL-De-betekenis-van-de-blauwe-LEDs]]. |
| **Dark Theme** | uit | Donkere kleuren voor de webpagina. De knop bovenin schakelt het ook om. |

Er is ook een pagina **Advanced** > **Webhook**. Die roept een webadres aan als een statusvlag van de ketel verandert. De meeste mensen hebben dit nooit nodig.

## Goed om te weten

- Wachtwoorden worden na het opslaan nooit meer getoond. In het veld staat dan een tijdelijke aanduiding.
- `settings.ini` is een gewoon tekstbestand. Je kunt het downloaden via **Advanced** > **File system contents**.
- Werkt iets niet na een wijziging? Controleer de spelling, sla op en start het apparaat opnieuw op.
