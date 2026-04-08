# Firmware bijwerken via Over The Air flashing

## De twee firmware-bestanden begrijpen

Elke release bevat twee bestanden. Flash **beide** bij een update:

| Bestand | Inhoud | Wanneer flashen |
| --- | --- | --- |
| `ino.bin` | De firmware zelf — alle logica, MQTT, REST API, OpenTherm verwerking | Bij elke update |
| `littlefs.bin` | De webinterface — HTML, CSS, JavaScript, standaard configuratiebestanden | Bij elke update |

**Flash altijd beide bestanden.** Alleen `ino.bin` flashen laat de oude webinterface staan, wat kan leiden tot versieverschillen tussen de UI en de firmware. De veilige regel is: nieuwe release = beide bestanden flashen.

**Volgorde is belangrijk:** flash `ino.bin` eerst, dan `littlefs.bin`. De firmware start op met de nieuwe code, waarna het bestandssysteem wordt bijgewerkt.

---

## Upgrade van v0.x naar v1.x?

Als je v0.9.x of v0.10.x gebruikt en wil upgraden naar v1.x, lees dan eerst de [upgrade-handleiding](https://github.com/rvdbreemen/OTGW-firmware/blob/dev/docs/upgrade-from-0.x.md). Hierin staat wat er is veranderd, welke breaking changes er zijn (REST API-paden, MQTT-topic herbenamingen, GPIO-standaarden) en wat je wint door te upgraden.

Je kunt direct van v0.9.x naar de nieuwste v1.x gaan — je hoeft geen tussenliggende versies één voor één te flashen. Gebruik voor deze sprong de USB-flashmethode beschreven in [[Flashen van de binary release op de ESP8266|NL-Flashen-van-de-binary-release-naar-de-ESP8266]], omdat OTA niet beschikbaar was in v0.x.

---

## Stap-voor-stap OTA-update

1. Download de nieuwste release van de [GitHub releasepagina](https://github.com/rvdbreemen/OTGW-firmware/releases).

2. Ga naar je OTGW-webinterface via <http://otgw.local> of het IP-adres van je OTGW (bijv. <http://192.168.0.10>).

3. Klik op het bestandsverkenner-pictogram in de navigatiebalk.

   ![File Explorer Button](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/otgw-fsexplorer-button.png)

4. **Maak een back-up van je instellingen.** Download `settings.ini` zodat je dit na de update kunt terugzetten. Als je `mqttha.cfg` of andere bestanden hebt aangepast, download deze dan ook.

5. Klik op de knop **[Update Firmware]** in de bestandsverkenner.

   ![Update Firmware button](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/otgw-fsexplorer-update-firmware.png)

   ![Firmware flash utility webpage](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/otwg-firmware-flashing-utility.png)

6. **Flash eerst de firmware (`ino.bin`):**
   Selecteer `ino.bin` en klik op de flash-knop. Wacht totdat het apparaat bevestigt dat het klaar is.

7. **Flash daarna het bestandssysteem (`littlefs.bin`):**
   Selecteer `littlefs.bin` en klik op de flash littlefs-knop. Wacht totdat het klaar is.

   > Vanaf v1.0.0 maakt de firmware automatisch een back-up van `settings.ini` naar de downloadmap van je browser voordat het bestandssysteem wordt geflasht. De firmware probeert `settings.ini` ook automatisch terug te zetten na de update.

8. **Herstel instellingen indien nodig.** Als je instellingen niet automatisch zijn teruggezet, upload dan `settings.ini` via de bestandsverkenner.

9. **Herstart** na het uploaden van `settings.ini` zodat de firmware de nieuwe instellingen inleest.

---

## Aandachtspunten

- **WiFi-instellingen worden niet overschreven** bij een OTA-update. Je verliest je WiFi-verbinding niet tijdens de update.
- Als je WiFi-instellingen wil resetten, wis dan de ESP8266 volledig en voer een nieuwe installatie uit via de USB-methode beschreven in [[Flashen van de binary release op de ESP8266|NL-Flashen-van-de-binary-release-naar-de-ESP8266]].
- Controleer de **upgrade notes** bij elke release op de releasepagina voor versie-specifieke stappen (bijv. het opruimen van Home Assistant-entiteiten na MQTT-topic herbenamingen).
