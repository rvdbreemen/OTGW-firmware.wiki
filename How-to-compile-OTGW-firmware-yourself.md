To compile the OTGW firmware there are a couple of things to make sure you have setup.

1. Working installation of Arduino IDE (https://www.arduino.cc/) or a Visual Code environment (https://maker.pro/arduino/tutorial/how-to-use-visual-studio-code-for-arduino).  Either way you need to setup the basic IDE environment.

2. Next step is to download all necesary library's for compilation:
- MQTT pubsub client (version 2.8) - https://github.com/knolleary/pubsubclient
- Manage Wifi (version 2.0.4-beta) - https://github.com/tzapu/WiFiManager
- Telnet Stream (version 1.2.1) - https://github.com/jandrassy/TelnetStream
- ezTime version (0.8.3) - https://github.com/ropg/ezTime
- Arduino Json (6.17.2) - https://arduinojson.org/

3. Then make sure to setup your board, a NodeMCU, by adding ESP8266 to you development IDE.
a) instruction on adding ESP8266 (https://randomnerdtutorials.com/how-to-install-esp8266-board-arduino-ide/)
b) configure the NodeMCU board in the IDE 

4. You should be able to compile the project if you did these steps. 

5. After complication and uploading this to your NodeMCU you need to upload the files from the data directory to the LittleFS filesystem. [[How to upload the files to the LittleFS filesystem|https://github.com/rvdbreemen/OTGW-firmware/wiki/Upload-files-to-LittleFS-(filesystem)]]

_If you want to autogenerate the build numbers (like I do in my IDE). Then add you can find out how I auto increment my projects using some handy scripting. Just check out my other repo on that: https://github.com/rvdbreemen/autoinc-semver_