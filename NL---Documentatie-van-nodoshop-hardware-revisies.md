*English: [[What do I need? OTGW hardware versions|Versions-of-OTGW]]*

# Wat heb ik nodig? OTGW-hardwareversies

🟢 **Nieuwe gebruiker**

Op deze pagina lees je welke hardware je nodig hebt voor de OTGW-firmware. Je leest ook hoe je alles aansluit en wat je controleert als het niet start. De pagina gaat over de OTGW-set van Nodo Shop.

## Wat doen de onderdelen?

* De **OpenTherm Gateway (OTGW)** is een printplaat die Schelte Bron in 2009 ontwierp. Hij zit tussen je thermostaat en je ketel. Een chip op de print, de **PIC**, leest en wijzigt de OpenTherm-berichten. Meer over het oorspronkelijke ontwerp: [otgw.tclcode.com](https://otgw.tclcode.com/index.html#intro).
* De print zelf heeft geen wifi. Voor wifi plaats je een **wifi-module** met een **ESP8266**-chip. Deze firmware draait op die module.
* De firmware werkt op de **Wemos D1 mini** en op de oudere **NodeMCU**. Nodo Shop gebruikte de NodeMCU tot en met printversie 2.0 en de Wemos D1 mini vanaf versie 2.3.
* Je zet **één** netwerkmodule op de print: de wifi-module of de Ethernet-module (USR-TCP232-T2). De Ethernet-module heeft geen ESP8266. Deze firmware draait er dus niet op. Je krijgt dan geen webpagina, MQTT of REST API. OTmonitor en de OpenTherm Gateway-integratie van Home Assistant werken wel met een Ethernet-module.

## Voordat je begint

* De ESP8266 ondersteunt alleen **2,4 GHz** wifi. Hij kan geen verbinding maken met een 5 GHz-netwerk. Gebruikt je router één naam voor beide banden en maakt de OTGW geen verbinding? Probeer dan een aparte 2,4 GHz-netwerknaam.
* Je thermostaat en je ketel moeten allebei **OpenTherm** spreken. Een gewone aan/uit-thermostaat (twee draden, geen OpenTherm) werkt niet. Je kunt je ketel of thermostaat opzoeken in de [equipment matrix](https://otgw.tclcode.com/matrix.cgi) van Schelte. Let op: die matrix is een lijst van apparaten waarvan iemand een log heeft geüpload. Het is geen garantie. En een apparaat dat er niet in staat, kan toch werken.
* De OTGW heeft een eigen **voeding** nodig. Hij kan zijn stroom niet uit de OpenTherm-draden halen. Welke voeding je nodig hebt, hangt af van de printversie:
  * **Versie 2.3 en nieuwer:** voeding via de USB-B-aansluiting van de print. Gebruik een goede 5 V USB-adapter en een korte kabel. De handleiding vraagt minstens 500 mA. Een sterkere adapter, bijvoorbeeld 2 A, geeft meer marge, want de wifi-module trekt extra stroom.
  * **Ouder dan 2.3:** een aparte gelijkspanningsvoeding van 19 tot 24 V (middenpen plus). Zie de handleiding van jouw print.

  Een zwakke voeding of een lange, dunne kabel is een veelvoorkomende oorzaak van willekeurige resets.

## Aansluiten

De OTGW komt tussen de thermostaat en de ketel. De print heeft twee aansluitingen: één voor de thermostaat en één voor de ketel.

1. Zet de verwarming uit voordat je aan de draden komt.
2. Sluit de twee draden van de ketel aan op de **Boiler**-contacten.
3. Sluit de twee draden van de thermostaat aan op de **Therm**-contacten.
4. **De polariteit maakt niet uit.** Het maakt niet uit welke van de twee draden op welk contact komt. Verwissel alleen de Boiler- en Therm-aansluiting niet.

Heb je een **ketelmodule** (een kastje tussen thermostaat en ketel, bijvoorbeeld een Honeywell T6 bij een Intergas-ketel)? Zet de OTGW dan tussen de ketel en die module. Zet hem niet tussen de module en het display.

Een thermostaat zonder ketel werkt meestal niet met de gateway-firmware. De thermostaat krijgt dan geen antwoord.

## Printversies en jumpers

Nodo Shop maakte meerdere versies van de print. Het versienummer staat op de print.

| Printversie | Documentatie |
|---|---|
| Ouder dan 2.0 | [Nederlands](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Montage_aansluiten_OTGWV7.pdf), [Engels](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV7E.pdf) |
| 2.0 | [Engels](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV2.0.pdf) |
| 2.3 en nieuwer | [Engels](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV2.3.pdf), [Engels en Nederlands, 1x4-indeling](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV2.3_1x4_EN_NL.pdf), [2x2-indeling](https://github.com/rvdbreemen/OTGW-firmware/blob/main/hardware/Assembly_and_use_OTGWV2.3_2x2.pdf) |

Let op bij de print:

* **Prints van voor 2.3 hebben jumpers** (voor de RX- en TX-lijnen naar de wifi-module). Zet ze zoals de handleiding van jouw versie zegt. Staat een jumper verkeerd, dan kan de firmware niet met de PIC praten. Je merkt dat doordat de firmware de PIC-versie niet vindt. Of je kunt de PIC niet flashen.
* **Versie 2.3 en nieuwer heeft hiervoor geen jumpers nodig.**
* **De USB-jumper mag er bij normaal gebruik niet op zitten.** Hij is alleen bedoeld om via USB aan de PIC te werken.
* Soldeer alle pinnen van de Wemos D1 mini en druk hem stevig in de voet. Een losse module geeft willekeurige fouten.
* Voed de print niet via de USB-poort van de Wemos zolang die op de OTGW-print zit. De seriële lijn wordt gedeeld. En je omzeilt dan de zekering van de print. Haal de Wemos eerst van de print als je via USB flasht (zie [[De firmware voor het eerst installeren|NL-Flashen-van-de-binary-release-naar-de-ESP]]).
* Niet elke Wemos D1 mini is hetzelfde. De handleiding van Nodo Shop waarschuwt dat sommige een kleine 3,3 V-regelaar hebben. Een Wemos D1 mini van Nodo Shop past zeker.

## Volgende stap

[[De firmware voor het eerst installeren|NL-Flashen-van-de-binary-release-naar-de-ESP]]
