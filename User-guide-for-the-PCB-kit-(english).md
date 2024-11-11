## User Manual

### What you need
- A WeMos D1 Mini (with male and female headers)
- 3 resistors of about 330 - 470 Ohms
- 3 PC817 or similar (I use LTV-817A)
- Screw terminals (a block of 3 and possibly a block of 2) or male pins (a bar of 3 and possibly 2)
- Some cables (including female breadboard style cables)
- A 5V USB power supply or a 20V to 3.3V buck converter
- Possibly a row of 10 male pins (for additional pins on top of the board)

### Step 1: soldering

You must first solder the resistors and optoisolators. There is no specific direction for the resistors. The small dot on the optoisolators must be aligned with the square footprint.

Then you can solder the WeMos D1 Mini. Be careful to solder the two rows of female headers and then clip the WeMos on them and not to solder directly the male pins of the WeMos on the PCB (if the WeMos is too close to the PCB, it becomes impossible to connect a micro USB cable to it).

You can then solder the screw terminal or the pins at the bottom right of the PCB and possibly also on the 2 power input footprints (only if you use a power supply other than USB).

### Step 2: analysis of the pinout

Let's move on to the analysis of the card pinout in the heater. On the heater's mainboard, there is a black 4 pins connector:
<p align="center">
  <img src="https://user-images.githubusercontent.com/57588282/131531945-22b093b1-1757-4a82-a29e-b54d00d0ac6f.png" />
</p>
Here is the pinout:
<table><tr>
<td> <img src="https://user-images.githubusercontent.com/57588282/133886798-e9a35942-9dad-4a9d-a861-0ae5c7e25d59.png" alt="Connector" style="width: 250px;"/> </td>
<td> <img src="https://user-images.githubusercontent.com/57588282/133889340-4191e813-1f91-44b8-8232-8bea3f137c58.png" alt="Drawing" style="width: 250px;"/> </td>
</tr></table>
If you have a multimeter, you can check it like this: put the COM of the voltmeter on the pin marked GND on my diagram and the red probe on the pin marked Serial, then move it on the pin 20V, then finally move it on the pin 5V.
The results (in order) should be 5V, then 20V, then another 5V.

5V goes to 5V (From heater), GND to GND (From heater) and Serial to Serial (From heater).
The 20V pin is only used if you want to power the board from a buck converter via the 3.3V pin and not by USB.

### Step 3: uploading firmware

#### With esptool or NodeMCU PyFlasher
- Download the hex file corresponding to your board and your language at github.com/philibertc/micronova_controller/releases,
- Connect your ESP to your computer,
- Flash your ESP with that bin file (for esptool: `esptool write_flash *.bin`).

#### With Arduino IDE
- Install ESP8266 cards with the board manager (custom URL: `http://arduino.esp8266.com/stable/package_esp8266com_index.json`),
- Install WifiManager and PubSubClient libraries,
- Copy the content of `micronova_controller.ino`,
- Connect your ESP to your computer and flash it.

### Step 4: configuration

Once the ESP is flashed and powered up, wait a few seconds then connect to the WiFi network "Pellet heater controller" and configure the following options:
- Connect to the `Pellet heater controller` WiFi network.
- Go to 192.168.4.1.
- Setup your WiFi credentials.
- Setup `mqtt_server` (the IP of your MQTT broker).
- Optionally adapt `mqtt_port` if you aren't using 1883.
- Optionally adapt `base_topic` if you have multiple stoves.
- Optionally setup `mqtt_user` and `mqtt_pass`.
- Optionally set `hydro_mode` from `0` to `1` if your pellet stove has the boiler feature.

### Control it via MQTT

The documentation is regularly updated here: github.com/philibertc/micronova_controller/wiki

### Any problem or question?

There's a new Discord server for mutual aid: [Invite here](https://github.com/philibertc/micronova_controller/discussions/63)  
Do not hesitate to contact me via Tindie. You can also create a public discussion on GitHub (github.com/philibertc/micronova_controller/discussions/).