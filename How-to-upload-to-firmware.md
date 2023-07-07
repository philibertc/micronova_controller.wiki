## Uploading firmware
### With Arduino IDE
- Install ESP cards with the board manager (custom URLs: `http://arduino.esp8266.com/stable/package_esp8266com_index.json,https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`)
- Install WifiManager, PubSubClient and ArduinoOTA libraries
- Copy the content of `micronova_controller.ino`
- Edit the first 6 lines (see below)
- Connect your ESP to your computer and flash
- You will be able to update the firmware using the network port (with password micronova)

## Parameters to be modified before compilation
The first six lines (with #define) must be edited:
- Optionally adapt `mqtt_port` if you aren't using 1883
- Optionally adapt `mqtt_topic` if you have multiple stoves
- Setup `mqtt_user` and `mqtt_pass` (leave "" if you don't have credentials)
- Optionally set `hydro_mode` from `0` to `1` if your pellet stove has the boiler feature

## Configure WiFi and the MQTT broker URL
- Connect to the `micronova` WiFi network
- Go to 192.168.4.1
- Setup your WiFi credentials