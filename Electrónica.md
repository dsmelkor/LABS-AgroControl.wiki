# Instalación

![](https://cdn.instructables.com/FRY/D8RO/IZ6BG9UM/FRYD8ROIZ6BG9UM.LARGE.jpg?auto=webp&width=685)


**OLED**

  Its is a I2C display, so we will connect it to the NodeMCU I2C pins, using:
* SCL ==> D1 (5)
* SDA ==> D2 (4)
* The SSD1306 can be powered with 5V (external) or 3.3V directly from the NodeMCU module. The first option was the chosen one (5V).


Once we have connected the display, let's download and install its library on our Arduino IDE. We will use the ACROBOT library version:
[https://github.com/acrobotic/Ai_Ardulib_SSD1306](https://github.com/acrobotic/Ai_Ardulib_SSD1306)


**DHT22**

* VCC (we will connect to 3.3V from NodeMCU);
* Data out;
* Not connected and
* Ground.

The sensor should be powered between 3.3V and 5V and will work from -40oC to +80oC 
[https://github.com/adafruit/DHT-sensor-library](https://github.com/adafruit/DHT-sensor-library)


**MOISTURE SENSOR**

The LM393 module has 2 outputs, one digital (D0) that can be set-up using the potentiometer that exist on it and an analog one (A0). This module can be sourced with 3.3V, what is very convenient when working with an NodeMCU. What we will do, is install the LM393 4 pins as bellow:

* LM393 A0 output to A0 NodeMCU A0 input
* LM393 VCC to NodeMCU VCC or to NodeMCU GPIO D3*
* LM393 GND to NodeMCU GND
* LM393 D0 open

It's important to highlight that the correct is to connect the Sensor VCC to a Digital Pin as output, so the LM393 will be powered only when we need a read. This is important no only to save power, but also to protect the probes from corrosion.
the NodeMCU did not worked well the soilMoisterVcc PIN connected, connect powered the LM393 direct to VCC (5V)



**TEMP SENSOR DS18B20**

it good to use even over long distances! The sensor works from 3.0 to 5.0V.

The sensor has 3 wires:
*   Black: GND
*   Red: VCC
*   Yellow: 1-Wire Data 
  
  In order to use the DS18B20 properly, two libraries will be necessary: (Install both libraries in your Arduino IDE Library depository)

1. OneWire  [https://github.com/adafruit/ESP8266-Arduino/tree/esp8266/libraries/OneWire](https://github.com/adafruit/ESP8266-Arduino/tree/esp8266/libraries/OneWire)
2. DallasTemperature [https://github.com/milesburton/Arduino-Temperature-Control-Library](https://github.com/milesburton/Arduino-Temperature-Control-Library)
 


**LEDs**

 Note that LEDs connected on NodeMCU, are for testing only. They will "simulate", the Pump (Red LED) and the Lamp (Green LED). 

 For the final circuity the Relays will connected to those outputs as described on the next Step.
 

**BUTTONS**

 Pump and/or Lamp. For that, three push-buttons will be incorporate to the project:

* RED: Pump Manual Ctrl
* GREEN: Lamp manual Ctrl
* WHITE: Sensor Read Button (To update sensors, "light on" the OLED and present data 


***


### [pagina de configuración BLINK](https://github.com/desarrollo-sandiego/LABS-AgroControl/wiki/Software-BlinkAPP)
