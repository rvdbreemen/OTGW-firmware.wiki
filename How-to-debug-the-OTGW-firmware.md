To debug the firmware the best thing is to not just report you have an issue, but to supply some logging from the firmware. In most cases you will need to capture between 10-30minute of logging. 

There are at least two types of logs you would need to catch:
1. Logging direct from firmware (telnet to: otgw.local:23)
2. Browser based logging from the OpenTherm Monitor webpage (just click download)

Capture both, and share them thru Discord or the Github Issue system.

# Logging the firmware
To debug the firmware, just connect to port 23 using a Telnet client. On windows you can use PuTTY (https://www.putty.org/), on Mac and Linux there is Ghosthy (https://ghostty.org/).

To share a debug log, just store the logfile. Then add the logfile to a github issue or put it in the discord channel to enable help with debugging your issue remotely.

If you cannot solve problems by yourself, or, found a bug, or can't get it to work. Just post an "issue" right here in github. Or come and join my Discord community.

# Logging from >1.0.0
From 1.0.0 the web-application from the firmware, when used on a laptop computer, in the main page has a windows called OpenTherm Monitor. In that you have three tabs, but the first tab has a live realtime logging screen. When you run the logging for a while and see the line come in, capture logs by clicking on the DOWNLOAD button. 

That will trigger the download of logfile to your browser download folder.

# Checking MQTT using MQTT explorer
To make sure your MQTT is working correctly after you can use the MQTT Explorer client tool (http://mqtt-explorer.com/). After setting up MQTT explorer on your PC, you can logon to your MQTT hub. When you have MQTT configured using the WebUI, you should see data go through your MQTT broker.
![MQTT explorer screenshot](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/MQTTexplorer1.png)


