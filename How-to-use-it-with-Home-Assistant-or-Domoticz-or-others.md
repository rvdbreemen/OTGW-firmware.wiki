# Integration with the OTGW-firmware 
The OTGW-firmware can be integrated using the following interfaces:
* Serial over the network connection
* MQTT Integration
* [[Rest API Integration|How to use the REST API]]

# Serial 2 network 
This is the traditional integration you should able to use with any Home Automation that has a serial-based integration for OTGW. In the setup of the OTGW in the documentation, you should enter **port 25238** (before 0.7.1 it was port 1023) to make the connection. Yes, this is the same as with _the OTmonitor application_

Warning: Do not use the serial over network option with the native HA integration at the same time as the MQTT integration. The behavior will most likely become unpredictable.


# MQTT integration
However, I build an MQTT interface for the purpose of integrating OTGW with your Home Assistant or any other home automation solution for that matter.

## MQTT - for Domoticz
Thanks to the user @prodiaki we now have a working Domoticz integration going, it's a work in progress, but it works:
https://github.com/proditaki/OTGW-Domoticz-MQTT-Client

When used with the classic OTGW Domoticz plugin the command "PS=1" (Print State) is used. This causes the RAW openTherm messages to stop flowing from OTGW, so parsing on the NodeMCU stops too. This causes the WebUI to stop updating. With release 0.8.4, this is detected and noted in the WebUI.

## MQTT Discovery - for Home Assistant
Just go to the settings page, and setup your MQTT broker (can be part of Home Assistant). Once you have setup the MQTT broker, and it connects. The OTGW-firmware will send the [Home Assistant MQTT Discovery messages](https://www.home-assistant.io/docs/mqtt/discovery/). That way Home Assistant can automagically configure the topics, you will the information as sensors in your device list.

The MQTT Discovery topic is (setting in the plugin): **homeassistant**

## MQTT Discovery configuration file
On the ESP filesystem, you can find this file: **mqttha.cfg**
The format is simple enough, the first is the topic of the home assistant configuration topic. The second part is the "template" for home assistant that it will use to configure.

You can use the list of topics below to build your own MQTT integration based on these topics. If you connect [a MQTT Explorer](http://mqtt-explorer.com/) to your broker, you can see ALL messages, there are more than you think.

List of configured MQTT topics can best be seen in MQTT Explorer (http://mqtt-explorer.com/) on the MQTT Hub.