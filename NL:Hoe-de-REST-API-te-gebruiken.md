De REST API is gebouwd voor interactie met de ESP 8266-firmware en de OpenTherm Gateway.

# Systeem-API (v0)
## GET /api/v0/devtime
Retourneert de apparaattijd

## GET /api/v0/devinfo
Retourneert de apparaatinformatie

# OTGW API (v0)
## GET /api/v0/otgw/{msgid}
Retourneert de waarde van de aangevraagde {msgid}. De JSON bevat: Msg-beschrijving, Msg-waarde, Msg-eenheid (indien aanwezig).
Het msgid tussen 0 en 127 wordt gebruikt, 128+ zijn gereserveerd volgens de specificatie.

# OTGW API (v1)
De API v1 voegt iets meer toe dan dit:

## GET /api/v1/otgw/otmonitor/
Retourneert een array van een JSON-sleutelwaardepaar, met alle relevante OTGW-monitorwaarden.

## GET /api/v1/otgw/id/{msgid}
Retourneert de waarde van de aangevraagde {msgid}.
De JSON bevat: Msg-beschrijving, Msg-waarde, Msg-eenheid (indien aanwezig).
Het msgid tussen 0 en 127 wordt gebruikt, 128+ zijn gereserveerd volgens de specificatie.

## GET /api/v1/otgw/label/{msglabel}
Retourneert de waarde van de aangevraagde {msgid by label}.
De JSON bevat: Msg-beschrijving, Msg-waarde, Msg-eenheid (indien aanwezig).
Het msgid tussen 0 en 127 wordt gebruikt, 128+ zijn gereserveerd volgens de specificatie.

## POST /api/v1/otgw/command/{command text}
Post naar deze API en het zal de {command text} naar de OTGW sturen.
Moet een simpele OK retourneren.
Op dit moment controleert het niet of het commando correct is ontvangen door de OTGW.
** waarschuwing: niet volledig getest, het zou moeten werken **

Ik zou graag een Swagger API-document willen schrijven, maar dat kost meer tijd.