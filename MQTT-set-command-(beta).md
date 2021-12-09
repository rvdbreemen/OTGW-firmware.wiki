With version 9.1 (currently in beta) a list of set commands have been added to the MQTT set topic list. 



|     |   |   |
|-----|---|---|
|  command   | <any command>  | string  |
|  setpoint  | TT  | temp = [number e.g. 20.5] |
|  constant| TC  | temp = [number e.g. 20.5]|
|  outside| OT  | temp = [number e.g. 20.5]|
|  hotwater   | HW  | temp = [number e.g. 20.5]|
|  gatewaymode| GW  | on = 1 or off = R or 0 |
|  setback| SB| temp = [number e.g. 20.5]  |
|  maxchsetpt| SH| temp = [number e.g. 20.5]|
|  maxdhwsetpt|SW| temp = [number e.g. 20.5]|
|  maxmodulation|MM| level = [0-100]% |
|  ctrlsetpt|CS| temp = [number e.g. 20.5]|
|  ctrlsetpt2|C2| temp = [number e.g. 20.5]|
|  chenable|CH| on = 1 or off = 0|
|  chenable2|H2|  on = 1 or off = 0|
|  ventsetpt|VS| level = [0-100]% |
|  temperaturesensor|TS| function |
|addalternative|AA|function|
|delalternative|DA|function|
|unknownid|UI|function|
|knownid|KI|function|
|priomsg|PM|function|
|setresponse|SR|function|
|clearrespons|CR|function|
|resetcounter|RS|function|
|ignoretransitations|IT|function|
|overridehb|OH|function|
|forcethermostat|FT|function|
|voltageref|VR|function|
|debugptr|DP|function|

So from 0.9.1 you can just do this:
MQTT put message to: 
topic OTGWDEV/set/otgw-8CAAB55908D6/setpoint
value: 21.5
The firmware will then tell the OTGW this:
TT=21.5
I have all commands of the OTGW that made sense to me.
Also I made sure it's backward compatible to the initial support.
Topic: OTGWDEV/set/otgw-8CAAB55908D6/command 
value: TT=21.5
This way your automations in Nodered or YAML will be more readable 😉
And some people told me they expected this anyway...
So who wants to test the v0.9.1-beta for me?