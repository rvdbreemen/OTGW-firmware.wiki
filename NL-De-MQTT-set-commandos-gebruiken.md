*English: [[Use the MQTT set commands|Using-the-MQTT-set-commands]]*

# De MQTT set-commando's gebruiken

🟡 **Knutselaar**

Je kunt de OTGW bedienen door een bericht naar een MQTT "set"-topic te sturen. De firmware maakt er een commando voor de PIC van (de chip die OpenTherm spreekt). Op deze pagina staan alle commando's met een naam.

## Het topic

```
<base topic>/set/<node-id>/<commandonaam>
```

- Het base topic is **MQTT Base Topic** bij Settings. Standaard: `OTGW`.
- De node-id is **MQTT Unique ID**. Standaard: `otgw-` plus het MAC-adres in 12 hexadecimale tekens met hoofdletters.

Voorbeeld: zet het kamersetpoint op 21,5 graden.

- topic: `OTGW/set/otgw-AABBCCDDEEFF/setpoint`
- payload: `21.5`

De firmware stuurt `TT=21.5` naar de PIC.

Goed om te weten:
- De commandonaam is niet hoofdlettergevoelig. Je kunt ook de PIC-code van 2 letters als naam gebruiken: `OTGW/set/otgw-AABBCCDDEEFF/TT` doet hetzelfde als `.../setpoint`.
- Commando's worden genegeerd als er geen PIC is gevonden. Een payload van 128 bytes of meer wordt geweigerd.
- De berichten gaan in de commandowachtrij. Op [[Commando's sturen naar de OTGW|NL-Commandos-sturen-naar-de-OTGW]] lees je hoe de wachtrij werkt en wanneer de firmware het opnieuw probeert. Daar staan ook tips voor commando's die niets lijken te doen.

## Alle commando's met een naam

| Commandonaam | PIC-commando | Payload |
|---|---|---|
| `command` | (de payload zelf) | Een volledig commando, bijvoorbeeld `TT=21.5` |
| `setpoint` | `TT` | Temperatuur, tijdelijke overschrijving van het kamersetpoint |
| `constant` | `TC` | Temperatuur, vaste overschrijving van het kamersetpoint |
| `outside` | `OT` | Buitentemperatuur, bijvoorbeeld `7.3` |
| `hotwater` | `HW` | `0` uit, `1` aan, `P` push (boiler één keer opwarmen), elk ander enkel teken: thermostaat bepaalt |
| `gatewaymode` | `GW` | `1` gateway-modus, `0` monitor-modus |
| `setback` | `SB` | Setbacktemperatuur |
| `maxchsetpt` | `SH` | Maximaal setpoint voor centrale verwarming, `0` geeft de regie terug |
| `maxdhwsetpt` | `SW` | Setpoint warm water, `0` geeft de regie terug |
| `maxmodulation` | `MM` | `0` tot `100` (procent) |
| `ctrlsetpt` | `CS` | Control setpoint (aanvoertemperatuur naar de ketel), `0` geeft de regie terug |
| `ctrlsetpt2` | `C2` | Control setpoint voor het tweede verwarmingscircuit |
| `chenable` | `CH` | `1` aan, `0` uit. Werkt alleen zolang `ctrlsetpt` niet 0 is. Anders beslist de thermostaat. |
| `chenable2` | `H2` | `1` aan, `0` uit. Werkt alleen zolang `ctrlsetpt2` niet 0 is. Anders beslist de thermostaat. |
| `ventsetpt` | `VS` | Ventilatiesetpoint, `0` tot `100` (procent) |
| `temperaturesensor` | `TS` | `O` buiten, `R` retourwater |
| `addalternative` | `AA` | Een Data-ID (1 tot 255) |
| `delalternative` | `DA` | Een Data-ID (1 tot 255) |
| `unknownid` | `UI` | Een Data-ID |
| `knownid` | `KI` | Een Data-ID |
| `priomsg` | `PM` | Een Data-ID |
| `setresponse` | `SR` | `<Data-ID>:<data>`, bijvoorbeeld `18:1,205` |
| `clearrespons` | `CR` | Een Data-ID (de naam heeft geen laatste `e`) |
| `resetcounter` | `RS` | Een tellernaam, bijvoorbeeld `HBS` |
| `ignoretransitations` | `IT` | `1` of `0` (de naam is zo gespeld in de code) |
| `overridehb` | `OH` | `1` of `0` |
| `forcethermostat` | `FT` | Een modelletter |
| `voltageref` | `VR` | Een niveau, één cijfer |
| `debugptr` | `DP` | Een registeradres in hex |
| `gpioa` | `GA` | Een functienummer |
| `gpiob` | `GB` | Een functienummer |
| `leda` t/m `ledf` | `LA` t/m `LF` | Een functieletter |
| `setclock` | `SC` | Tijd en dag in het PIC-formaat `HH:MM/D` (D = 1 maandag t/m 7 zondag), bijvoorbeeld `9:00/1` |
| `resetgateway` | (hardware-reset van de PIC) | `1` |

Let op:
- **`resetgateway`**: de payload moet precies `1` zijn. Elke andere payload wordt genegeerd. Je kunt het maximaal één keer per 5 seconden doen.
- **`temperaturesensor`, `addalternative` en de andere minder gebruikte commando's**: gebruik ze alleen als je weet wat ze doen. Lees eerst de commandoreferentie van Schelte Bron.
- Temperaturen schrijf je met een punt, bijvoorbeeld `20.5`.

## Het algemene commando-topic

Het topic `command` accepteert elk PIC-commando als payload:

- topic: `OTGW/set/otgw-AABBCCDDEEFF/command`
- payload: `TT=21.5`

Zo stuur je een commando dat geen eigen topic heeft.

## Wat betekenen de commando's?

Schelte Bron schreef de PIC-firmware van de OTGW. Op zijn pagina staat elk commando met grenzen en voorbeelden (in het Engels): https://otgw.tclcode.com/firmware.html#configuration
