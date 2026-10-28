*Nederlands: [[De OTGW verbinden met je wifi|NL-Configueer-de-WIFI-instellingen-met-de-Web-UI]]*

# Connect the OTGW to your WiFi

🟢 **New user**

Do this after the [[first install|How-to-install-firmware-on-your-ESP]], or when you get a new WiFi network. The OTGW has no WiFi login yet, so it opens its own WiFi network. You use that network to tell the OTGW which home network to use.

**Important:** the ESP8266 only works on **2.4 GHz** WiFi. It cannot join a 5 GHz-only network. If your router uses one name for both bands and the OTGW does not connect, try a separate 2.4 GHz network name.

## Connect to your WiFi

1. Power the OTGW. Wait a moment until it opens its setup network.
2. On your phone or computer, open the WiFi settings.
3. Connect to the network named after the device and its MAC address, for example `OTGW-AA:BB:CC:DD:EE:FF`. There is no password.
4. A setup page should open by itself. If it does not, open `http://192.168.4.1` in your browser.
5. Choose your WiFi network, enter the password and save.
6. The OTGW connects to your network and completes its start. Your phone or computer goes back to its normal WiFi.

Good to know:

- While the setup network is open, both blue LEDs stay on (see [[The meaning of the blue LEDs|The-meaning-of-the-blue-LEDs]]).
- The setup page stays open for **240 seconds**. If nobody finishes in that time, the OTGW restarts and tries again.
- After a restart the OTGW first tries your saved network for up to 2 minutes. During that time the LEDs stay on too.

## Find the web page of your OTGW

Try these in order:

1. Open `http://otgw.local`. This is the default name. If you changed the hostname in the settings, use `http://<hostname>.local`.
2. On Windows the plain name `http://otgw` can also work.
3. On Android, `.local` names often do not work. Use the IP address instead.
4. Look in your router for the device named `OTGW` (or your hostname). That list shows the IP address. Then open `http://<ip address>`.

Do not connect a USB cable to the ESP while it sits on the OTGW board.

Next step: [[Configure the OTGW firmware settings|How-to-setup-another-OTGW-using-the-WebUI]].

## Change to another WiFi network later

Choose one of these ways. The first two erase the saved WiFi login and restart the OTGW into setup mode.

**A. Settings page**

1. Open the web page of the OTGW and click **Settings**.
2. Find the row **Wi-Fi Network (SSID)**. Click the **Reset WiFi** button next to it.
3. Confirm. The OTGW restarts and opens its setup network. Continue at "Connect to your WiFi" above.

(The confirm text calls the setup network `OTGW-XXXXXX`. The real name is `<hostname>-<MAC>`, for example `OTGW-AA:BB:CC:DD:EE:FF`.)

**B. File system contents**

1. Click **Advanced** > **File system contents**.
2. Click **Reset Wireless** under "System Actions".

**C. Triple reset (when you cannot open the web page)**

Press the reset button on the ESP module (Wemos or NodeMCU) three times quickly, one press right after the other. Do not use the reset button on the OTGW board itself. That button resets the PIC, not the ESP. The OTGW then opens the setup network. Your saved WiFi login is **not** erased. Pick a network and save. Or wait until the setup time ends: then the OTGW goes back to the old network.

Is the old network gone? Then you do not need to do anything special. After a restart the OTGW tries the saved network for up to 2 minutes. When that fails, it opens the setup network by itself.

## Use a fixed IP address (optional)

By default the OTGW gets its address from your router (DHCP). You can set a fixed address instead.

1. Click **Settings**.
2. Find the row **IP Configuration**. Untick **Use DHCP (automatic IP)**.
3. Fill in **IP Address**, **Subnet Mask** and **Gateway**. **DNS Server 1** and **DNS Server 2** are optional.
4. Save. The page warns you that a reboot is needed. Restart the OTGW, for example with **ReBoot** under **Advanced** > **File system contents**.

If an address is not valid, the OTGW uses DHCP again. It is often easier to give the OTGW a fixed address in your router.

## Trouble?

- No setup network? Check the power supply first. See the [[Frequently Asked Questions|Frequently-Asked-Questions]].
- Cannot find the page? Ask for help on [Discord](https://discord.gg/zjW3ju7vGQ).
