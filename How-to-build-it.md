## What you need
A [kit](https://www.tindie.com/products/philibertc/pellet-heater-controller/) or:
- An ESP8266 module (I recommend the D1 Mini). (approx. 5€)
- 3 PC817 or compatible (I use LTV-817A). (less than 4€ for 10pcs)
- 3 470 Ohms resistors. (less than 2€ for 100pcs)
- That's all!

## The circuit
![image](https://user-images.githubusercontent.com/57588282/128608590-39b0e0ff-b224-42bd-bb20-524a78f282f6.png)

`Enable_RX` is D2 (GPIO4) on ESP8266 or GPIO35 on ESP32.  
`RX` is D3 (GPIO0) on ESP8266 or GPIO32 on ESP32.  
`TX` is D4 (GPIO2) on ESP8266 or GPIO33 on ESP32.

The optocouplers are used to convert between 3.3V and 5V logic and also to protect the pellet stove and the ESP from each other in case of problem.

## Stove's mainboard pinout
There is a 4 pin connector (CN13 or SERIALE) with 5V, 20V, Serial, GND:

<details>
<summary><b>Schematics</b></summary>

<p align="center">
  <img src="https://user-images.githubusercontent.com/57588282/131531945-22b093b1-1757-4a82-a29e-b54d00d0ac6f.png" />
</p>
<table><tr>
<td> <img src="https://user-images.githubusercontent.com/57588282/133886798-e9a35942-9dad-4a9d-a861-0ae5c7e25d59.png" alt="Connector" style="width: 250px;"/> </td>
<td> <img src="https://user-images.githubusercontent.com/57588282/133889340-4191e813-1f91-44b8-8232-8bea3f137c58.png" alt="Drawing" style="width: 250px;"/> </td>
</tr></table>
  
</details>