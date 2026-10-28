*English: [[Send commands to the OTGW|How-to-send-commands-to-the-OTGW-with-MQTT-or-REST-or-Net2Ser]]*

# Commando's sturen naar de OTGW

🟡 **Knutselaar**

Een commando is een korte tekst voor de PIC, zoals `TT=20.5`. Het formaat is altijd twee letters, `=` en een waarde. Op deze pagina lees je hoe je een commando stuurt. Je leest ook waarom sommige commando's genegeerd lijken te worden.

## Manieren om een commando te sturen

| Manier | Hoe | Handig voor |
|---|---|---|
| **Web UI** | Opdrachtbalk in het paneel **OpenTherm Monitor** (tabblad Log, boven het log) | Snel testen |
| **MQTT** | Publiceer naar `OTGW/set/<node-id>/command` of naar een topic met een naam | Domotica. Zie [[De MQTT set-commando's gebruiken|NL-De-MQTT-set-commandos-gebruiken]]. |
| **REST API** | `POST /api/v2/otgw/commands` | Scripts |
| **Poort 25238** | Typ het commando in een ruwe TCP-verbinding | OTmonitor en andere seriële programma's |

De telnetpoort (23) is voor debug-uitvoer en debugtoetsen. Je stuurt er geen commando's mee naar de PIC.

### Web UI

1. Open de web UI en kijk naar het paneel **OpenTherm Monitor**, tabblad **Log**. Het commandovak staat boven het log.
2. Typ een commando in het vak, bijvoorbeeld `TT=20.5`.
3. Klik op **Send**. Je ziet "Queued: ..." als de firmware het heeft aangenomen.

De opdrachtbalk is alleen zichtbaar als er een PIC is gevonden.

### MQTT

- topic: `OTGW/set/otgw-AABBCCDDEEFF/command`
- payload: `TT=20.5`

Vervang `OTGW` door je **MQTT Base Topic** en de node-id door je **MQTT Unique ID**.

### REST API

```
curl -X POST -H "Content-Type: application/json" -d '{"command":"TT=20.5"}' http://otgw.local/api/v2/otgw/commands
```

Het antwoord is `202` met `{"status":"queued"}`. Je krijgt `503` als er geen PIC is gevonden. De oude adressen `/api/v0` en `/api/v1` bestaan sinds versie 1.2.0 niet meer en geven `410`. Meer in [[De REST API gebruiken|NL-Hoe-de-REST-API-te-gebruiken]].

### Poort 25238

1. Vink bij Settings **Legacy: enable otmonitor TCP port 25238** aan. De poort staat standaard uit.
2. Open een ruwe TCP-verbinding naar `<ip>:25238`.
3. Stuur het commando en sluit af met een carriage return (`\r`).

De poort accepteert 2 clients tegelijk (sinds versie 1.7.6). Een commando op deze poort gaat direct naar de PIC, niet via de wachtrij van de firmware. Staat er nog een commando met dezelfde twee letters in de wachtrij, dan haalt de firmware dat uit de wachtrij.

## Wat gebeurt er na het sturen

Bij de web UI, MQTT en REST zet de firmware het commando in een wachtrij en wacht op bevestiging van de PIC. Komt die niet, dan stuurt de firmware het commando na 5 seconden opnieuw. Dat doet hij maximaal 5 keer. Daarna gooit hij het commando weg.

De PIC antwoordt met een korte reactie (bijvoorbeeld `TT: 20.50`). Je ziet die in het log van het paneel OpenTherm Monitor. Foutantwoorden zijn `NG` (no good), `SE` (syntaxfout), `BV` (bad value) en `OR` (buiten bereik).

## De OTGW moet in gateway-modus staan

Commando's die berichten wijzigen werken alleen in gateway-modus (`GW=1`). In monitor-modus (`GW=0`) geeft de OTGW alles ongewijzigd door. Je kunt `GW=1` als opstartcommando instellen: vink bij Settings **Run Boot Command** aan en zet `GW=1` bij **Boot Command**.

## De meest gebruikte commando's

Lees ook altijd de commandoreferentie van Schelte Bron (Engels): https://otgw.tclcode.com/firmware.html#configuration

### TT en TC: het kamersetpoint wijzigen

- `TT=20.5` wijzigt het setpoint tot de volgende wijziging in het thermostaatprogramma.
- `TC=20.5` houdt het setpoint vast tot je het annuleert.
- `TT=0` of `TC=0` annuleert de overschrijving.
- Toegestane waarden: 0,0 tot 30,0.

**Gebeurt er niets?**
1. De thermostaat moet bediening op afstand toestaan. Sommige thermostaten hebben daar een instelling voor. Bij een Remeha iSense zet je externe sturing aan in het installateursmenu.
2. Geef het tijd, een minuut of langer. De OTGW past het setpointbericht (MsgID 9) aan dat de thermostaat opvraagt. Dat gebeurt alleen als de thermostaat het opvraagt. Hoe vaak dat gebeurt, verschilt per thermostaat. Schelte zag een oudere iSense het eens per 40 seconden vragen en een nieuwere elke 8 seconden.
3. Stuur het commando niet om de paar seconden.
4. Sommige thermostaten accepteren het nooit, omdat ze nooit om MsgID 9 vragen. Schelte meldt dit voor de Siemens QAA73. In de log van een gebruiker vroeg een Honeywell Round Modulation er ook niet om.

### CS: de aanvoertemperatuur naar de ketel sturen

- `CS=45.8` stelt de watertemperatuur in die naar de ketel gaat. `CS=0` geeft de regie terug aan de thermostaat.
- Een waarde van 8 of hoger **moet je minstens elke minuut herhalen**, zolang je het nodig hebt. Stop je daarmee, dan geeft de OTGW na 1 tot 2 minuten de regie terug.
- Let op: de PIC gebruikt dezelfde timer van 1 minuut voor de klok. Staat **Send Time to Thermostat** aan bij Settings (standaard staat het uit), dan stuurt de firmware elke minuut een `SC`-commando. Volgens Schelte houdt dat de `CS`-waarde ook actief.
- Verwarmen stoppen: zet een lage `CS` en stuur `CH=0`.
- Let op: dit kan de regeling van je thermostaat verstoren.

### MM: de modulatie begrenzen

- `MM=50` begrenst de maximale modulatie op 50%. Waarden van 0 tot 100.
- Een niet-numerieke waarde, zoals `MM=T`, wist de begrenzing.
- Modulatie is relatief. 0% is het laagste vermogen, niet "uit".

### SH en SW: maximaal setpoint verwarming en warm water

- `SH=60` stelt het maximale setpoint voor centrale verwarming in. `SH=0` geeft de regie terug.
- `SW=55` stelt het setpoint voor warm water in. `SW=0` geeft de regie terug.
- Dit werkt alleen met ketels die dit ondersteunen.

### HW: warm water

- `HW=1` houdt het water warm, `HW=0` niet. `HW=P` warmt de boiler één keer op (alleen op de 16F1847-PIC, experimenteel).
- Elke andere enkele letter, zoals `HW=T`, geeft de regie terug aan de thermostaat.
- Dit werkt alleen als de ketel zo is ingesteld dat de kamerunit hierover mag beslissen.

### OT: buitentemperatuur

- `OT=7.3` stuurt de buitentemperatuur naar de thermostaat. Toegestaan: -40,0 tot +64,0.
- Een niet-numerieke waarde, zoals `OT=-`, wist de waarde.
- De OTGW geeft deze waarde alleen aan de thermostaat als die om de buitentemperatuur vraagt (MsgID 27). Vraagt je thermostaat er nooit om, dan gebeurt er niets.

## Test eerst

Probeer een commando eerst met de hand in de web UI. Kijk of de PIC antwoordt. Automatiseer het daarna.
