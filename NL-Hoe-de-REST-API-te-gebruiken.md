*English: [[Use the REST API|How-to-use-the-REST-API]]*

# De REST API gebruiken

🔵 **Ontwikkelaar**

De firmware heeft een REST API. Je kunt die gebruiken vanuit scripts, Node-RED, Telegraf en andere tools. De API werkt met gewone HTTP en JSON.

De huidige API is **`/api/v2`**. De oudere `/api/v0` en `/api/v1` zijn verwijderd in firmware 1.2.0. Ze geven HTTP-status 410 en de melding `API version removed; use /api/v2`.

Vervang in de voorbeelden hieronder `otgw.local` door de hostnaam of het IP-adres van je gateway.

## Controleer of het werkt

```
curl http://otgw.local/api/v2/health
curl http://otgw.local/api/v2/device/info
```

- `health` laat zien of de firmware gezond is.
- `device/info` toont de firmwareversie, de uptime en andere gegevens van het apparaat.

## OpenTherm-waarden lezen

Alle waarden, in hetzelfde formaat als otmonitor:

```
curl http://otgw.local/api/v2/otgw/otmonitor
```

Dezelfde gegevens staan ook op `/api/v2/otgw/telegraf`. Gebruik die naam als je Telegraf voedt.

Eén OpenTherm-bericht, op basis van het bericht-ID (hier ID 25, de aanvoertemperatuur van de ketel):

```
curl http://otgw.local/api/v2/otgw/messages/25
```

`/api/v2/otgw/id/25` doet hetzelfde.

## Een commando naar de gateway sturen

Stuur een gateway-commando als JSON. Dit voorbeeld stelt de kamertemperatuur-override in op 21,5 graden:

```
curl -X POST -H "Content-Type: application/json" -d '{"command":"TT=21.5"}' http://otgw.local/api/v2/otgw/commands
```

- Een commando bestaat uit twee letters, een is-teken en een waarde, zoals `TT=21.5`.
- De firmware zet het commando in een wachtrij. Je krijgt `202` met `{"status":"queued"}`. Dat betekent "geaccepteerd", niet "de ketel heeft het gedaan".
- Je krijgt `400` als het formaat niet klopt, en `503` als de gateway geen PIC-chip heeft.
- Alle commando's staan op de site van Schelte Bron: https://otgw.tclcode.com/firmware.html

Meer manieren om commando's te sturen: [[Commando's sturen naar de OTGW|NL-Commandos-sturen-naar-de-OTGW]].

## Andere handige endpoints

| Endpoint | Wat het doet |
|---|---|
| `GET /api/v2/sensors` | Dallas-temperatuursensoren |
| `GET /api/v2/settings` | De instellingen lezen |
| `POST /api/v2/mqtt/republish` | Alle MQTT-waarden opnieuw publiceren (`503` als MQTT niet verbonden is) |
| `POST /api/v2/otgw/discovery` | De Home Assistant discovery-berichten opnieuw sturen |
| `GET /api/v2/pic/settings` | Instellingen van de PIC-chip |
| `GET /api/v2/debug` | Debuginformatie |

Voorbeeld:

```
curl -X POST http://otgw.local/api/v2/mqtt/republish
```

De volledige lijst met endpoints, met request-bodies en antwoorden, staat in de referentie (Engels): https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/api/README.md

## Wachtwoord

Je kunt de beheerfuncties beveiligen met een wachtwoord. Stel het in bij de instellingen als **Protected Endpoints Password**.

- De gebruikersnaam is altijd `admin`.
- Met een wachtwoord heb je het nodig voor elke `POST` en `PUT`, en ook voor `GET /api/v2/settings` en `GET /api/v2/debug`.
- Zonder wachtwoord is geen login nodig.

```
curl -u admin:jouwwachtwoord http://otgw.local/api/v2/settings
```

De API laat de wachtwoorden in de instellingen nooit zien. Je ziet een tijdelijke aanduiding.

## Limieten

- Sommige leesaanroepen hebben een limiet. `otmonitor` en `telegraf` delen één budget van één verzoek per 1,5 seconde. Twee snel achter elkaar mag. `device/time` staat één verzoek per 4 seconden toe.
- Een open tabblad met de web UI gebruikt hetzelfde `otmonitor`-budget. Met twee of meer tabbladen open krijg je weigeringen.
- Zit je erboven, dan krijg je status `429` en een `Retry-After`-header. Wacht zo lang en probeer opnieuw.
- De ESP8266 heeft weinig geheugen. Is het geheugen bijna op, dan antwoordt de API met `500` (sommige aanroepen met `503`). Vraag gegevens dus niet vaker op dan nodig.

## Meer

- [[De OTGW-firmware debuggen|NL-Hoe-de-OTGW-firmware-te-debuggen]]
- MQTT-topics (Engels): https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/api/MQTT.md
