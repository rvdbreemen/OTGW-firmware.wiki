To compile the OTGW firmware there are several things you will need.

1. Install <a href=https://www.arduino.cc/>Arduino IDE</a>

2. Unzip the <a href=https://github.com/rvdbreemen/OTGW-firmware/archive/main.zip>source</a> into a local folder on your computer.

3. Open Arduino IDE then use **File -> Open** to load **OTGW-firmware.ino**

4. Use **Tools -> Manage Libraries** to obtain these additional libraries:
<ul>
<li><a href=https://github.com/ropg/ezTime>ezTime</a>
<li><a href=https://github.com/jandrassy/TelnetStream>TelnetStream</a>
<li><a href=https://arduinojson.org/>ArduinoJson</a>
<li><a href=https://github.com/tzapu/WiFiManager>WiFiManager</a>
<li><a href=https://github.com/knolleary/pubsubclient>Pubsubclient</a>
</ul>

5. Add NodeMCU to Arduino IDE: https://randomnerdtutorials.com/how-to-install-esp8266-board-arduino-ide/

6. If the NodeMCU isn't already running, power off the gateway, unplug the NodeMCU then plug it in to your computer with a MicroUSB lead.

7. You should now be able to compile and upload to the gateway using **Sketch -> Upload** (first time) or just use OTA upgrade.

8. After uploading the code you also need to upload the files from the data directory. [[How to upload files to LittleFS]]

9. Once you have Arduino working you might wish to install <a href=https://code.visualstudio.com/download>Visual Studio Code</a>.

10. You will also need the <a href="https://marketplace.visualstudio.com/items?itemName=vsciot-vscode.vscode-arduino">Visual Studio Code Arduino extension</a>.

11. You should now be able to open Visual Studio Code and compile the project.

_If you want to autogenerate the build numbers (like I do in my IDE). Then add you can find out how I auto increment my projects using some handy scripting. Just check out my other repo on that: https://github.com/rvdbreemen/autoinc-semver_