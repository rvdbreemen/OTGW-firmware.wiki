To compile the OTGW firmware there are several things you will need.

1. Working installation of Arduino IDE (https://www.arduino.cc/) or Visual Code (https://maker.pro/arduino/tutorial/how-to-use-visual-studio-code-for-arduino).  

2. Fetch the source code from Github to a local folder on your computer.

3. Open **OTGW-firmware.ino** in Arduino IDE

3. **Sketch -> Verify/Compile**. Arduino will identify missing libraries. 

4. **Tools -> Manage Libraries** to obtain additional libraries as needed
<table>
<tr><th><a href=https://github.com/ropg/ezTime>ezTime</a></th></tr>
<tr><th><a href=https://github.com/jandrassy/TelnetStream>Telnet Stream</a></th</tr>
<tr><th><a href=https://arduinojson.org/>Arduino Json</a></th></tr>

<tr><th>MQTT pubsub client</th><td>https://github.com/knolleary/pubsubclient</td></tr>
<tr><th>Manage Wifi</th><td>https://github.com/tzapu/WiFiManager</td></tr>
</table>

4. Set up NodeMCU by adding ESP8266 to your development IDE.<br>
a) instruction on adding ESP8266 (https://randomnerdtutorials.com/how-to-install-esp8266-board-arduino-ide/)<br>
b) configure the NodeMCU board in the IDE 

5. You should be able to compile the project if you did these steps. 

6. After complication and uploading this to your NodeMCU you need to upload the files from the data directory to the LittleFS filesystem. [[How to upload files to LittleFS]]

_If you want to autogenerate the build numbers (like I do in my IDE). Then add you can find out how I auto increment my projects using some handy scripting. Just check out my other repo on that: https://github.com/rvdbreemen/autoinc-semver_