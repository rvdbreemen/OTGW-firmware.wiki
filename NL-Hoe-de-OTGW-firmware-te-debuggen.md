*English: [[How to debug and ask for help|How-to-debug-the-OTGW-firmware]]*

# Debuggen en hulp vragen

🟡 **Knutselaar** (de snelle controle hieronder is ook prima voor 🟢 nieuwe gebruikers)

Een beschrijving alleen is zelden genoeg om een probleem te vinden. Een **log** wel. Deze pagina laat zien wat je vastlegt, hoe, en waar je het naartoe stuurt.

> **Geen capture, geen analyse.** Een gemeld probleem nemen we alleen in analyse als er een capture bij zit waarin het probleem echt is opgetreden: het OpenTherm-verkeer en de firmware-log. Een schermafbeelding of een korte beschrijving is niet genoeg. De [capture-scripts](#capture-scripts-alles-in-één) hieronder maken die capture in één keer.

Deze pagina geldt voor beide firmwarelijnen. Waar ze verschillen staat erbij **1.x** (ESP8266, Wemos D1 mini of NodeMCU) of **2.x** (ESP32-S3, bijvoorbeeld de LOLIN S3 Mini).

## Wat leg je vast?

- Leg minstens **30 minuten** vast, of tot het probleem optreedt.
- Start met loggen *voordat* je het probleem uitlokt. Dan zie je wat eraan voorafging.
- Zip de bestanden als ze groot zijn.
- Noteer je **firmwareversie** (staat in de kop van de web UI), je **PIC-firmwareversie** en wat je verwachtte dat er zou gebeuren.

Twee logs helpen het meest:

1. De **firmware-log** op telnet-poort 23: wat de ESP doet (wifi, MQTT, commando's).
2. De **OpenTherm-log**: de berichten tussen thermostaat en ketel.

## Snelle controle

Veel problemen vind je hier, nog voordat je een log nodig hebt.

1. **Stroom.** Een zwakke of lange USB-kabel en een slechte adapter zijn een veelvoorkomende oorzaak van resets. Gebruik een goede 5 V-adapter van 2 A en een korte kabel. Herstart de PIC, dan toont de OpenTherm Monitor een regel als `OTGW PIC restarted [6.8]`. Stuur `PR=Q` om de reden van de laatste reset op te vragen. Het antwoord `B` (brown-out) betekent dat de voedingsspanning wegzakte.
2. **Lees de letters in de OpenTherm-log.** `T` is een bericht van de thermostaat en `B` een bericht van de ketel. `R` is een verzoek dat de gateway naar de ketel stuurt. `A` is het antwoord dat de gateway naar de thermostaat stuurt. Zie je wel `T` maar nooit `B`, dan antwoordt de ketel niet. De volledige lijst staat op [de firmwarepagina van Schelte](https://otgw.tclcode.com/firmware.html).
3. **Fouten.** Deze meldingen betekenen dat de gateway een bericht niet kon lezen: `Error 01` (signaal verandert te snel, standaard uit), `Error 02` (verkeerde stopbit), `Error 03` (een bit kwam niet aan wanneer dat verwacht werd) en `Error 04` (pariteitsfout). Af en toe één is onschuldig. Veel achter elkaar wijst op de referentiespanning (commando `VR`, zie de [firmwarepagina](https://otgw.tclcode.com/firmware.html)) of op een signaal van thermostaat of ketel dat niet schoon is.
4. **Diagnose-firmware.** Blijven de fouten, flash dan de diagnose-firmware en draai test 5 (spanningen) en test 2 of 3 (bit timing). Zie [[PIC-firmware: wat het is en hoe je het bijwerkt|NL-PIC-firmware]] en [de diagnosepagina van Schelte](https://otgw.tclcode.com/diagnose.html). Flash daarna `gateway.hex` terug.
5. **Gateway- of monitormodus.** `GW=1` is gatewaymodus (kan berichten aanpassen). `GW=0` is monitormodus (geeft berichten alleen door). Werkt alles in monitormodus maar niet in gatewaymodus, dan zegt dat iets. Noem dat detail als je hulp vraagt.

## Telnet-log (firmware-log)

De firmware stuurt debug-informatie via **TCP-poort 23**. Verbind met een telnet-client.

**Windows:**

- **PuTTY** ([putty.org](https://www.putty.org/)): verbindingstype *Telnet* of *Raw*, host `otgw.local` (of het IP-adres), poort `23`. Log opslaan: *Session > Logging > All session output*, kies een bestand en verbind dan.
- Telnet-client van Windows 10/11: zet *Telnet Client* aan onder *Windows-onderdelen in- of uitschakelen* en voer `telnet otgw.local 23` uit.

**Mac / Linux:**

- `nc otgw.local 23 | tee otgw-debug.log` (of `telnet otgw.local 23`).

Bij het verbinden print de firmware een banner met versie, uptime, wifi, geheugen, PIC- en MQTT-status. Bewaar die in je log.

### Toetsen in de telnet-sessie

Je typt losse toetsen. Hoofdletters en kleine letters zijn verschillend. Druk op `h` voor het helpmenu. Sommige toetsen zetten een debuguitvoer aan of uit. Druk je dezelfde toets nog eens, dan gaat hij weer uit.

| Toets | Wat doet het |
|---|---|
| `h` | Helpmenu |
| `D` | Dump van build, runtime, instellingen en status. Wachtwoorden staan er als `***`, maar je wifi-naam, IP-adres, MQTT-broker en MQTT-gebruiker staan erin. |
| `1` | Debug van het verwerken van OpenTherm-berichten aan/uit |
| `2` | Debug van de REST API aan/uit |
| `3` | Debug van MQTT aan/uit |
| `5` | Debug van de sensoren aan/uit |
| `a` | Stuur `PR=A` en ververs de PIC-versie |
| `F` | Stuur de MQTT discovery voor alle waarden opnieuw |
| `q` | Lees de instellingen opnieuw |
| `r` | Verbind wifi en MQTT opnieuw als ze weg zijn |
| `R` | Herstart de ESP |

Een `z`-toets bestaat niet in firmware 1.x. De tabel toont de toetsen van 1.x; druk op 2.x op `h` voor de actuele lijst.

## OpenTherm Monitor-paneel (web UI)

De hoofdpagina van de web UI heeft een paneel **OpenTherm Monitor** met de live OpenTherm-berichten.

1. Open de web UI op een laptop of desktop.
2. Zoek het paneel **OpenTherm Monitor** en kies het eerste tabblad (de live log).
3. Laat het openstaan terwijl het probleem optreedt.
4. Klik op **Download** om de log op te slaan.

## Capture-scripts (alles in één)

De capture-scripts verzamelen in één keer de telnet-log, de OpenTherm-berichten, MQTT-berichten, een browserlog, de opgeslagen crashgegevens en een REST-momentopname. Start het script *voordat* het probleem optreedt en laat het lopen tot het is gebeurd. Welke scripts je gebruikt, hangt af van je firmwarelijn.

### Firmware 2.x (ESP32-S3)

De scripts zitten **in de flash-zip** van elke 2.x-release (`OTGW-firmware-esp32-combo-...-flash.zip`, zie de [releasepagina](https://github.com/rvdbreemen/OTGW-firmware/releases)). Pak de hele zip uit; de scripts hebben `otgw_capture.py` en de map `vendor` ernaast nodig. Python zoeken of halen ze zelf.

| Script | Voor | Gebruik |
|---|---|---|
| `capture-mqtt-debug.bat` | Windows | Dubbelklik voor interactieve vragen, of voer uit: `capture-mqtt-debug.bat --device <gateway-ip> --broker <broker-ip>`. |
| `capture-mqtt-debug.sh` | Linux, macOS | `bash capture-mqtt-debug.sh --device <gateway-ip> --broker <broker-ip>` (`capture-mqtt-debug-macos.sh` doet hetzelfde). |

- Zonder `--device` toont het script de gateways die het op je netwerk vindt, en kies je er een.
- Stoppen met `Q` (of Ctrl+C). Met `--duration <seconden>` stopt het vanzelf; `--long-run` is voor captures van vele uren.
- Na het stoppen schrijft het een **upload-zip** (`...-upload.zip`) naast de run-map. Die zip post je.
- `--help` toont alle opties. De PowerShell-namen van 1.x (`-DeviceHost`, `-BrokerHost`) werken ook.

### Firmware 1.x (ESP8266)

De scripts zijn losse bestanden bij elke 1.x-release (zie de [nieuwste release](https://github.com/rvdbreemen/OTGW-firmware/releases/latest)). Ze schrijven **één transcriptbestand**.

| Script | Voor | Gebruik |
|---|---|---|
| `capture-mqtt-debug.bat` | Windows | Dubbelklik voor interactieve vragen, of voer uit: `capture-mqtt-debug.bat -DeviceHost <ESP-ip> -BrokerHost <broker-ip>`. Met `--help` zie je alle opties (duur, topic, gebruiker, wachtwoord). |
| `capture-otgw.sh` | Linux, macOS, WSL | `bash capture-otgw.sh --device-host <ESP-ip> --broker-host <broker-ip>` (vereist `bash` en `curl`; `mosquitto_sub` voor het MQTT-deel). |
| `capture-usb-serial.bat` | Windows | Logt de seriële poort van de ESP via USB, om een complete crashmelding (stack trace) te pakken. Het zoekt zelf de COM-poort. Stoppen met `Q`. |

Controleer de capture voordat je hem deelt. Hij bevat je wifi-naam, MQTT-gebruikersnaam en brokeradres.

## MQTT controleren

Mist er een waarde, of werkt een Home Assistant-entiteit niet bij? Kijk dan wat de firmware publiceert.

- [MQTT Explorer](http://mqtt-explorer.com/): verbind met je broker met dezelfde inlog als de firmware. Kijk onder je top topic (standaard `OTGW/`).
- Opdrachtregel: `mosquitto_sub -h <broker> -u <gebruiker> -P <wachtwoord> -t "OTGW/#" -v`

Geen data? Controleer brokeradres, poort en inlog in de OTGW-instellingen. Een verse installatie heeft MQTT uitgeschakeld: vink "MQTT Enabled" aan.

## OTmonitor via poort 25238

Je kunt de gateway ook bekijken met OTmonitor van Schelte. Zet eerst de poort aan in Settings (staat standaard uit): op 1.x **Legacy: enable otmonitor TCP port 25238**, op 2.x **Settings > OpenTherm Gateway > Legacy TCP port 25238**. Kies in OTmonitor een TCP-verbinding naar het ESP-adres, poort 25238. Zie [[Gebruik met OTmonitor|NL-Hoe-te-gebruiken-met-OTmonitor]].

## Pagina Debug Information en crashgegevens

Open **Advanced > Debug Information**. Die toont onder meer de firmware- en PIC-versie, uptime, aantal reboots, vrij geheugen en wifi-kwaliteit. Is de ESP onverwacht herstart? Dan toont het paneel **Stored Crash / Reboot Diagnostics** verderop de laatste keer. Een schermafbeelding of kopie van deze pagina helpt als de ESP steeds herstart.

## Hulp vragen

Vraag het op een van deze plekken:

- **GitHub issue:** [maak een issue aan](https://github.com/rvdbreemen/OTGW-firmware/issues). Voeg je logbestanden toe.
- **Discord:** [word lid van de server](https://discord.gg/zjW3ju7vGQ) en post in het ondersteuningskanaal. Voeg je logs toe.

Vermeld altijd:

1. Firmwareversie en PIC-firmwareversie.
2. Je hardware: bordversie, de ESP-module (Wemos D1 mini of NodeMCU op 1.x, een ESP32-S3-module zoals de LOLIN S3 Mini op 2.x), type ketel en thermostaat.
3. Wat je verwachtte en wat er in plaats daarvan gebeurde.
4. Wanneer het gebeurt (altijd, na een reboot, op een vast tijdstip).
5. De capture (minstens 30 minuten, of tot het probleem optreedt). Zonder capture kunnen we het probleem niet analyseren.

Hoe meer details, hoe sneller iemand kan helpen.
