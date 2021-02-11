To compile the OTGW firmware there are several things you will need.

1. Working installation of Arduino IDE (https://www.arduino.cc/) or a Visual Code environment (https://maker.pro/arduino/tutorial/how-to-use-visual-studio-code-for-arduino).  

1. Fetch the source code from Github to a local folder on your computer.

2. Copy the OTGWserial library from the **libaries** folder to **Arduino\libraries** in your home directory.

2. Next step is to download all necessary libraries for compilation:
- MQTT pubsub client (version 2.8) - https://github.com/knolleary/pubsubclient
- Manage Wifi (version 2.0.4-beta) - https://github.com/tzapu/WiFiManager
- Telnet Stream (version 1.2.1) - https://github.com/jandrassy/TelnetStream
- ezTime version (0.8.3) - https://github.com/ropg/ezTime
- Arduino Json (6.17.2) - https://arduinojson.org/

3. Then make sure to set up NodeMCU by adding ESP8266 to your development IDE.<br>
a) instruction on adding ESP8266 (https://randomnerdtutorials.com/how-to-install-esp8266-board-arduino-ide/)<br>
b) configure the NodeMCU board in the IDE 

4. You should be able to compile the project if you did these steps. 

5. After complication and uploading this to your NodeMCU you need to upload the files from the data directory to the LittleFS filesystem. [[How to upload files to LittleFS]]

_If you want to autogenerate the build numbers (like I do in my IDE). Then add you can find out how I auto increment my projects using some handy scripting. Just check out my other repo on that: https://github.com/rvdbreemen/autoinc-semver_