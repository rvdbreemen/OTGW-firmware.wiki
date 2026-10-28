*Nederlands: [[DS18B20-sensoren, relaisuitgangen en S0-teller|NL-DS18B20-sensoren-gebruiken]]*

# DS18B20 sensors, relay outputs and S0 counter

🟡 **Tinkerer** (you need to solder)

The ESP can do more than talk to the PIC. With a free pin on the ESP you can:

- read one or more **DS18B20 temperature sensors** (for example on the flow and return pipe),
- switch a **relay** when a boiler status bit changes (for example "central heating is on"),
- count pulses from an **S0 energy meter**.

Sensor values go to MQTT (and to Home Assistant, if you use auto discovery). You can also read them with the REST API.

## Choose a free pin

The OTGW board was not designed for this, but a few ESP pins are not used. The web UI asks for the **GPIO number**, not the label on the board.

| Label | GPIO | Wemos D1 mini (board v2.3 and later) | NodeMCU (board v2.0) |
|---|:-:|:-:|:-:|
| D6 | 12 | free | free |
| D7 | 13 | free | free |
| SD3 | 10 | **not on the board** | free |

Important:

- The firmware default for the DS18B20 pin is **GPIO10 (SD3)**. A Wemos D1 mini has no SD3 pin. On a D1 mini you must **change the pin** to another free pin, for example GPIO13 (D7).
- The S0 counter defaults to GPIO12 (D6). Use a *different* pin for the DS18B20, so the two do not conflict.
- The relay output defaults to GPIO16. That is pin D0, on both the Wemos D1 mini and the NodeMCU. The firmware also uses D0 for the second LED. Choose another free pin for the relay.
- Do not use pins that the board already uses. The firmware only checks that the sensor, S0 and output pins are not the same. If they are, it writes a warning to the telnet debug log and still saves the pin. The web UI shows no warning. The firmware does not check the other pins of the board.
- Board v2.3 has extra holes next to the pins, so you can solder wires easily. On a NodeMCU you can solder to the pin on the NodeMCU or to the bottom of the OTGW board.

## Temperature sensors on the ESP (DS18B20)

### Wiring

1. Connect the sensor data wire (DQ) to your chosen pin.
2. Connect the sensor ground to GND and its supply to 3.3 V.
3. Put a **4.7 kΩ pull-up resistor** (4k7) between the data pin and 3.3 V.
4. You can put several sensors on the same pin. Use a breadboard or a small terminal block to join them.

For long cables, see the table in [dallas-temperature-sensors.md](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/features/dallas-temperature-sensors.md). If you have problems, first test the sensor with only an ESP, as described in [DS18B20 basics](https://www.best-microcontroller-projects.com/ds18b20.html).

### Settings

Open **Settings** in the web UI and look for these settings:

| Setting | Meaning | Default |
|---|---|---|
| GPIO Sensors Enabled | Turn the sensors on | off |
| GPIO Sensor Pin (SD3 = GPIO10 => 10) | GPIO number of the data pin | 10 |
| GPIO Publish Interval (sec) | How often the value is read and sent | 20 |
| GPIO Sensors Legacy Format | Old MQTT address format from before 1.0. Leave it off. | off |

1. Enable the sensors and fill in the GPIO number.
2. Click **Save** and wait about 2 seconds. The firmware writes the settings a moment after the last change.
3. **Reboot the ESP.** The firmware looks for sensors only at start-up. If you add a sensor later, reboot again.

Do not use a very short interval. A range of 10 to 60 seconds works well.

### Where do the values go?

- **MQTT:** each sensor gets its own topic: `<top topic>/value/<node id>/<sensor address>`. The value is in degrees Celsius with one decimal. The sensor address is the 16-digit hex number of that sensor.
- **Home Assistant:** with MQTT auto discovery the sensors appear by themselves.
- **REST:** `GET /api/v2/sensors` shows the sensors and their latest value.
- A sensor that is unplugged keeps its last value and nothing new is sent.

### Sensor labels

A sensor address is hard to read. The firmware gives new sensors a default label. To set your own name, click the sensor name in the table on the main page. You can also use the REST API (`/api/v2/sensors/labels`, see [[How to use the REST API|How-to-use-the-REST-API]]). The labels are stored in the file `dallas_labels.ini`. The Flash utility can download this file as a backup before a file system flash.

### What can I do with it?

The firmware only passes the values on. You decide what they mean: outside, return or flow temperature. Graph them, or send the outside temperature back to the gateway with the MQTT `outside` command (see [[Using the MQTT set commands]]).

## Temperature sensors on the PIC (alternative)

The PIC itself can also read a DS18B20 or DS18S20. This is a different thing from the ESP sensors above.

- The sensor goes on GPIO B of the PIC, with a 4k7 resistor to Vcc. Set that pin to the sensor function with `GB=7`. You choose what it measures with the command `TS=O` (outside temperature) or `TS=R` (return water temperature).
- The value is only shown to the **thermostat** when the thermostat asks for it. If your thermostat never asks, nothing is shown.
- Since firmware 1.7.7 there is a setting **PIC Temperature Sensor**. When it is on, the ESP asks the PIC for the sensor temperature (command `PR=E`) every 3 minutes. It publishes the value to MQTT as `<top topic>/value/<node id>/otgw-pic/temperature_reading`. Schelte's documentation says `PR=E` works on the PIC16F1847 only.

Schelte describes the PIC side on [the firmware page](https://otgw.tclcode.com/firmware.html) (search for "TS=").

## Relay output (GPIO output)

The ESP can switch a pin high or low based on **one bit** of the boiler status. Use it to drive a relay for a pump or valve.

| Setting | Meaning | Default |
|---|---|---|
| GPIO Output Trigger Enabled | Turn the output on | off |
| GPIO Output Pin | GPIO number of the output | 16 |
| GPIO Trigger Bit (0-15) | Which status bit the pin follows | 0 |

Reboot the ESP after you change these settings.

The pin follows the bit all the time: bit set = pin high, bit not set = pin low. The status is a 16-bit number. The boiler (slave) status sits in bits 0 to 7 and the thermostat (master) status in bits 8 to 15. The slave bits are:

| Bit | Meaning |
|:-:|---|
| 0 | Fault |
| 1 | Central heating active |
| 2 | Hot water active |
| 3 | Flame on |

The default (bit 0) is the fault bit. For "pump on while the boiler heats" use bit 1. The OpenTherm specification (MsgID 0, status) lists all status bits.

Connect the pin to a relay board with a driver transistor. Do not connect a relay coil straight to the pin. Be careful with mains voltage.

## S0 pulse counter

The S0 counter counts pulses from an S0 meter (a contact that closes for each unit of energy).

| Setting | Default |
|---|---|
| S0 Counter Enabled | off |
| S0 Counter Pin (D6 = GPIO12 => 12) | 12 (D6) |
| S0 Counter Debounce Time (ms) | 80 |
| S0 Pulses per kWh | 1000 |
| S0 Counter Interval (sec) | 60 |

Reboot after you change these settings. Connect the S0 contact between the pin and GND. The ESP uses an internal pull-up, so you need no resistor.

When pulses arrived, the values are sent each interval to `<top topic>/value/<node id>/`: `s0pulsecount`, `s0pulsecounttot`, `s0pulsetime` and `s0powerkw`.

## Trouble?

- No sensor values: did you reboot after enabling the sensors? Is the pull-up there? Did you change the pin from the default GPIO10 on a Wemos D1 mini?
- Look at it live: connect to telnet port 23 and press `5`. This switches the sensor debug output on or off (see [[How to debug and ask for help|How-to-debug-the-OTGW-firmware]]).
