Using the OTGW firmware can be done in two ways, through serial2network connection or through MQTT:

# serial 2 network integration
Port 1023 is the serial 2 network port. You can use any of the existing integrations that work with the serial setup.

# MQTT integration
However, I build an MQTT interface for the purpose of integrating OTGW with your Home Assistant or any other home automation solution for that matter.

Just goto the settings page, and setup your MQTT broker (can be part of Home Assistant). Once you have setup the MQTT broker, and it connects. The OTGW-firmware will send the Home Assistant Discovery messages. That way the Home Assistant software can automagically configure the topics, you will the information as sensors in your device list.

<add examples here>