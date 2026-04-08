# Hoe de OTGW-firmware te debuggen

Bij het melden van een probleem zijn logs essentieel. Een beschrijving alleen is zelden genoeg om een probleem te diagnosticeren. Leg in de meeste gevallen **10 tot 30 minuten** aan logging vast terwijl het probleem optreedt.

Er zijn twee aanvullende logbronnen:

1. **Telnet-log** — realtime firmware-uitvoer, het meest nuttig voor diagnose
2. **OpenTherm Monitor download** — browsergebaseerde log van OpenTherm-verkeer via de webinterface

Leg beide vast indien mogelijk en deel ze via [Discord](https://discord.gg/t7UjUGFEdP) of een [GitHub issue](https://github.com/rvdbreemen/OTGW-firmware/issues).

---

## Telnet-log (firmware-log)

De firmware stuurt continu debug-informatie via **TCP-poort 23**. Verbind met een Telnet-client.

### Windows

- **PuTTY** (aanbevolen): Download via <https://www.putty.org/>. Stel verbindingstype in op _Raw_ of _Telnet_, host op `otgw.local` (of het IP-adres), poort `23`.
- **Ingebouwde Telnet** (Windows 10/11): Activeer via _Windows-onderdelen in- of uitschakelen_ > _Telnet-client_, voer daarna `telnet otgw.local 23` uit in een opdrachtprompt.

### Mac / Linux

- Open een terminal en voer `telnet otgw.local 23` of `nc otgw.local 23` uit.

### Log opslaan

In PuTTY: ga naar _Session_ > _Logging_, stel logtype in op _All session output_ en kies een bestand vóór het verbinden. Op Mac/Linux: `telnet otgw.local 23 | tee otgw-debug.log`.

---

## OpenTherm Monitor-log (webinterface)

Vanaf v1.0.0 bevat de webinterface een **OpenTherm Monitor**-paneel op het hoofddashboard met realtime OpenTherm-verkeer.

Log vastleggen:

1. Open de OTGW-webinterface in een browser op een laptop of desktop.
2. Zoek op het hoofddashboard het paneel **OpenTherm Monitor** en selecteer het eerste tabblad (live log).
3. Laat het draaien terwijl het probleem optreedt.
4. Klik op de knop **Download** om de log op te slaan in de downloadmap van je browser.

---

## MQTT controleren met MQTT Explorer

Als je probleem met MQTT te maken heeft — ontbrekende waarden, verkeerde topics of Home Assistant-entiteiten die niet bijwerken — gebruik dan [MQTT Explorer](http://mqtt-explorer.com/) om te controleren wat de firmware publiceert.

1. Installeer MQTT Explorer op je pc.
2. Verbind met je MQTT-broker met dezelfde inloggegevens als de OTGW-firmware.
3. Je zou data moeten zien binnenkomen onder je ingestelde MQTT-topic (standaard: `OTGW/`).

Als er geen data verschijnt, controleer dan of het brokeradres, de poort en de inloggegevens in de OTGW-instellingen overeenkomen met je broker.

---

## Bug melden of hulp vragen

Als je het probleem zelf niet kunt oplossen, of een bug vermoedt:

- **GitHub Issues**: [Maak een issue aan](https://github.com/rvdbreemen/OTGW-firmware/issues) en voeg je logbestanden toe aan het issue.
- **Discord**: Sluit je aan bij de community en deel je logs in het juiste kanaal.

Vermeld altijd: de firmwareversie, een beschrijving van het probleem en de logbestanden.
