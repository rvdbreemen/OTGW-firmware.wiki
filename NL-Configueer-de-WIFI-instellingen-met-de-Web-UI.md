*English: [[Connect the OTGW to your WiFi|Configure-WiFi-settings-using-the-Web-UI]]*

# De OTGW verbinden met je wifi

🟢 **Nieuwe gebruiker**

Doe dit na de [[eerste installatie|NL-Flashen-van-de-binary-release-naar-de-ESP]], of als je een nieuw wifi-netwerk hebt. De OTGW heeft dan nog geen wifi-login. Hij opent daarom zijn eigen wifi-netwerk. Via dat netwerk geef je hem de gegevens van je eigen wifi.

**Belangrijk:** de ESP8266 werkt alleen op **2,4 GHz** wifi. Hij kan niet verbinden met een netwerk dat alleen 5 GHz heeft. Gebruikt je router één naam voor beide banden en maakt de OTGW geen verbinding? Probeer dan een aparte 2,4 GHz-netwerknaam.

## Verbinden met je wifi

1. Geef de OTGW stroom. Wacht even tot hij zijn instelnetwerk opent.
2. Open op je telefoon of computer de wifi-instellingen.
3. Verbind met het netwerk van de OTGW. De naam bestaat uit de apparaatnaam en het MAC-adres, bijvoorbeeld `OTGW-AA:BB:CC:DD:EE:FF`. Er is geen wachtwoord.
4. Normaal opent er vanzelf een instelpagina. Gebeurt dat niet? Ga dan in je browser naar `http://192.168.4.1`.
5. Kies je wifi-netwerk, vul het wachtwoord in en sla op.
6. De OTGW verbindt met je netwerk en start verder op. Je telefoon of computer gaat terug naar je gewone wifi.

Goed om te weten:

- Zolang het instelnetwerk open is, branden beide blauwe leds continu (zie [[De betekenis van de blauwe leds|NL-De-betekenis-van-de-blauwe-LEDs]]).
- De instelpagina blijft **240 seconden** open. Ben je dan nog niet klaar? Dan start de OTGW opnieuw op en probeert hij het opnieuw.
- Na een herstart probeert de OTGW eerst je opgeslagen netwerk, tot 2 minuten lang. Ook dan blijven de leds aan.

## De webpagina van je OTGW vinden

Probeer dit in volgorde:

1. Open `http://otgw.local`. Dit is de standaardnaam. Heb je de hostnaam (Hostname) in de instellingen veranderd? Gebruik dan `http://<hostname>.local`.
2. Op Windows kan ook de kale naam `http://otgw` werken.
3. Op Android werken `.local`-namen vaak niet. Gebruik dan het IP-adres.
4. Zoek in je router naar het apparaat `OTGW` (of je eigen hostnaam). Die lijst toont het IP-adres. Open dan `http://<ip-adres>`.

Sluit geen USB-kabel aan op de ESP terwijl hij op het OTGW-bord zit.

Volgende stap: [[De instellingen van de OTGW-firmware|NL-Configureren-van-de-OTGW-firmware-instellingen]].

## Later naar een ander wifi-netwerk

Kies een van deze manieren. De eerste twee wissen de opgeslagen wifi-login en starten de OTGW op in instelmodus.

**A. Via de Settings-pagina**

1. Open de webpagina van de OTGW en klik op **Settings**.
2. Zoek de rij **Wi-Fi Network (SSID)**. Klik op de knop **Reset WiFi** ernaast.
3. Bevestig. De OTGW start opnieuw op en opent zijn instelnetwerk. Ga verder bij "Verbinden met je wifi" hierboven.

(De bevestigingstekst noemt het instelnetwerk `OTGW-XXXXXX`. De echte naam is `<hostname>-<MAC>`, bijvoorbeeld `OTGW-AA:BB:CC:DD:EE:FF`.)

**B. Via File system contents**

1. Klik op **Advanced** > **File system contents**.
2. Klik onder "System Actions" op **Reset Wireless**.

**C. Drie keer resetten (als je de webpagina niet meer kunt openen)**

Druk de resetknop van de ESP-module (Wemos of NodeMCU) drie keer snel achter elkaar in. De OTGW opent dan het instelnetwerk. Je opgeslagen wifi-login wordt **niet** gewist. Kies een netwerk en sla op. Of laat de tijd verlopen, dan gaat de OTGW terug naar het oude netwerk.

Gebruik hiervoor niet de resetknop op de OTGW-print zelf. Die reset de PIC, niet de ESP.

Bestaat het oude netwerk niet meer? Dan hoef je niets bijzonders te doen. Na een herstart probeert de OTGW het opgeslagen netwerk tot 2 minuten lang. Lukt dat niet, dan opent hij zelf het instelnetwerk.

## Een vast IP-adres gebruiken (optioneel)

Standaard krijgt de OTGW zijn adres van je router (DHCP). Je kunt ook een vast adres instellen.

1. Klik op **Settings**.
2. Zoek de rij **IP Configuration**. Haal het vinkje weg bij **Use DHCP (automatic IP)**.
3. Vul **IP Address**, **Subnet Mask** en **Gateway** in. **DNS Server 1** en **DNS Server 2** zijn optioneel.
4. Sla op. De pagina waarschuwt dat een herstart nodig is. Start de OTGW opnieuw op, bijvoorbeeld met **ReBoot** onder **Advanced** > **File system contents**.

Is een adres ongeldig? Dan gebruikt de OTGW weer DHCP. Vaak is het makkelijker om in je router een vast adres voor de OTGW te reserveren.

## Problemen?

- Geen instelnetwerk? Controleer eerst de voeding. Zie de [[Veelgestelde vragen|NL-Veelgestelde-vragen]].
- Kun je de pagina niet vinden? Vraag hulp op [Discord](https://discord.gg/zjW3ju7vGQ).
