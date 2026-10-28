*English: [[Use with OTmonitor|How-to-use-with-OTmonitor]]*

# Gebruik met OTmonitor

🟡 **Knutselaar**

OTmonitor is het computerprogramma van Schelte Bron (de maker van de OTGW PIC-firmware). Het laat het OpenTherm-verkeer zien en je kunt er commando's mee sturen. Je kunt het via je netwerk met de OTGW verbinden. Programma en handleiding: https://otgw.tclcode.com/otmonitor.html

## Eerst: zet de poort aan

De netwerkpoort voor OTmonitor staat **standaard uit**.

1. Open de web UI van de OTGW en ga naar **Settings**.
2. Vink **Legacy: enable otmonitor TCP port 25238** aan.
3. Klik onderaan op **Save** en wacht op "Saving changes... SUCCESS".

## Verbinden

1. Download en start OTmonitor.
2. Druk op `F5` (menu: Options > Settings) en klik op **Connection**.
3. Kies de **TCP**-verbinding.
4. Vul `otgw.local` of het IP-adres van je OTGW in. Werkt `otgw.local` niet op Windows, gebruik dan het IP-adres.
5. Vul als externe poort `25238` in.
6. Klik op **Connect**.

Als het werkt, zie je de OpenTherm-berichten in OTmonitor.

## Goed om te weten

- **Twee clients tegelijk.** De poort accepteert 2 verbindingen (sinds versie 1.7.6). Bijvoorbeeld OTmonitor en Domoticz samen. Beide krijgen alles binnen. Ze sturen om de beurt. Is de ene aan het sturen, dan wacht een commando van de andere soms tot 0,1 seconde. Daarna gaat het in zijn geheel door.
- **Poort 23 is niet deze poort.** Poort 23 is telnet voor debug-uitvoer.
- **Samenvattingsmodus (`PS=1`).** Sommige programma's sturen `PS=1`. De OTGW stuurt dan samenvattingsregels in plaats van ruwe berichten. De firmware begrijpt dit en publiceert de waarden nog steeds naar MQTT. Zie [[Gebruik met Home Assistant, Homey, Domoticz en anderen|NL-Hoe-het-te-gebruiken-met-Home-Assistant,-Homey-of-Domoticz-of-anderen]].
- **Home Assistant.** De ingebouwde "OpenTherm Gateway"-integratie gebruikt dezelfde poort. Combineer die niet met MQTT.

## De PIC-firmware updaten met OTmonitor

Met OTmonitor kun je de PIC-firmware updaten, maar **via wifi raden we dat af**. Valt de wifi-verbinding halverwege weg, dan kan de update mislukken.

De veilige weg is de web UI van de OTGW zelf: ga naar **Advanced > PIC firmware**. Zie [[PIC-firmware|NL-PIC-firmware]].

Gebruik je OTmonitor toch?
- Zorg voor een stabiele wifi-verbinding, of
- verbind via USB, met de Wemos van het OTGW-bord af.
