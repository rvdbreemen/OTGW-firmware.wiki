# Integration with the OTGT-firmware 
The OTGW-firmware can be integrated using the following interfaces:
* Serial over the network connection
* MQTT Integration
* [[Rest API Integration|How to use the REST API]]

# Serial 2 network 
This is the traditional integration you should able to use with any Home Automation that has a serial based integration for OTGW. In the setup of the OTGW in the documentation, you should enter **port 25238** (before 0.7.1 it was port 1023) to make the connection. Yes, this is the same as with _the OTmonitor application_


# MQTT integration
However, I build an MQTT interface for the purpose of integrating OTGW with your Home Assistant or any other home automation solution for that matter.

## MQTT - for Domoticz
Thanks to the user @prodiaki we now have a working Domoticz integration going, it's a work in progress, but it works:
https://github.com/proditaki/OTGW-Domoticz-MQTT-Client

When using with the classing OTGW Domoticz support the command "PS=1" (Print State) is used. This causes the RAW messages to stop flowing from OTGW, so parsing on the NodeMCU stops to. This causes the WebUI to stop updating. With release 0.8.4, this is detected and noted in the WebUI.

## MQTT Discovery - for Home Assistant
Just go to the settings page, and setup your MQTT broker (can be part of Home Assistant). Once you have setup the MQTT broker, and it connects. The OTGW-firmware will send the [Home Assistant MQTT Discovery messages](https://www.home-assistant.io/docs/mqtt/discovery/). That way Home Assistant can automagically configure the topics, you will the information as sensors in your device list.

The MQTT Discovery topic is (setting in the plugin): **homeassistant**

## MQTT Discovery configuration file
On the ESP filesystem you can find this file: **mqttha.cfg**
The format is simple enough, the first is the topic of the homeassistant configuration topic. The second part is the "template" for home assistant that it will use to configurate.

You can use the list of topics below to build your own MQTT integration based on these topics. If you connect [a MQTT Explorer](http://mqtt-explorer.com/) to your broker, you can see ALL messages, there are more than you think.

List of configured MQTT topics:
| Topic | Value |
|-|-|
|/fault| |
|/centralheating | |
|/domestichotwater | |
|/flame | |
|/cooling| |
|/centralheating2| |
|/diagnostic_indicator | |
|/ch_enable | |
|/dhw_enable | |
|/cooling_enable | |
|/otc_active | |
|/ch2_enable | |
|/service_request | |
|/lockout_reset | |
|/low_water_pressure | |
|/gas_flame_fault | |
|/air_pressure_fault | |
|/water_over-temperature | |
|/dhw_present | |
|/control_type | |
|/cooling_config | |
|/dhw_config | |
|/master_low_off_pomp_control_function | |
|/ch2_present | |
|/TSet | |
|/TsetCH2 | |
|/TrOverride | |
|/TrSet | |
|/Troom | |
|/Tboiler | |
|/Tdhw | |
|/Toutside | |
|/Tret | |
|/Tstorage | |
|/Tcollector | |
|/TflowCH2 | |
|/Tdhw2 | |
|/Texhaust | |
|/TdhwSet | |
|/MaxTSet | |
|/CoolingControl | |
|/MaxRelModLevelSetting | |
|/RelModLevel | |
|/CHPressure | |
|/DHWFlowRate | |
|/Hcratio | |
|/OpenThermVersionMaster | |
|/OpenThermVersionSlave | |
|//Statistics| |
|/BurnerStarts | |
|/CHPumpStarts | |
|/DHWPumpValveStarts | |
|/DHWBurnerStarts | |
|/BurnerOperationHours | |
|/CHPumpOperationHours | |
|/DHWPumpValveOperationHours | |
|/DHWBurnerOperationHours | |
|/status_master | |
|/status_slave | |
|/ASF_flags | |
|/ASF_oemfaultcode | |
|/master_configuration | |
|/master_memberid_code | |
|/slave_configuration | |
|/slave_memberid_code | |