To compile the OTGW firmware there are several things you will need.

1. Install Arduino IDE (https://www.arduino.cc/) or Visual Code (https://maker.pro/arduino/tutorial/how-to-use-visual-studio-code-for-arduino).  

2. Fetch the source from Github to a local folder on your computer.

3. Copy **libraries/OTGWSerial** to your Arduino libraries folder.

3. Open **OTGW-firmware.ino** in Arduino IDE

4. Use **Tools -> Manage Libraries** to obtain these additional libraries:
<ul>
<li><a href=https://github.com/ropg/ezTime>ezTime</a>
<li><a href=https://github.com/jandrassy/TelnetStream>TelnetStream</a>
<li><a href=https://arduinojson.org/>ArduinoJson</a>
<li><a href=https://github.com/tzapu/WiFiManager>WiFiManager</a>
<li><a href=https://github.com/knolleary/pubsubclient>Pubsubclient</a>
</ul>

5. Copy the folder libaries/OTGWSerial/* to <user documents>/Arduino/libraries/

6. Add NodeMCU to IDE: https://randomnerdtutorials.com/how-to-install-esp8266-board-arduino-ide/

7. Power off the gateway, unplug the NodeMCU then plug it in to your computer.

8. You should now be able to compile and upload using **Sketch -> Upload**. 

9. After uploading the code you also need to upload the files from the data directory. [[How to upload files to LittleFS]]

_If you want to autogenerate the build numbers (like I do in my IDE). Then add you can find out how I auto increment my projects using some handy scripting. Just check out my other repo on that: https://github.com/rvdbreemen/autoinc-semver_