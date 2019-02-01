**BLINK**
* It is really very easy to built IoT projects using BLYNK. The first you need is to have the BLINK App installed on you phone its Library on the Arduino IDE. If you do not have them yet, please follow the bellow steps:

* Download BLYNK app for Apple Iphone or Google Android
* Install BLYNK Library for Arduino. Note that you will download the zip file (There are 5 files there that you must manually install in your Arduino Library).
* Once the Arduino IDE is reloaded, you should be OK to start using BLINK on your IoT project.
* Now, let's open our app at the SmartPhone:

* Open Blynk app.Tap on "Create New Project" screen
* Give a name for your project (For example "ArduFarmBot 2")
* Select the appropriated Hardware Model: "NodeMCU"
* Take note from Authorization Token (you can e-mail it to you to ease copy&past on your code)
* Press "OK". A Blank screen with dots will appear.
* Tap the Screen to open the "Widget Box"
* OK, let's take a moment and think about our ArduFarmBot 2 Blynk App and define what will be the Widgets to be installed. Revisiting the general specification at introduction, we can summarize that our app we be needed for:

* Read all Sensors and verify the actuators status
* Take remote actions, "turning on/off" Pump and Lamp
* Sending messages when the System is "off-line" and/or an actuator is ON
* Record the general sensors data
* In order to organize things, let's split the above "tasks" in 3 tabs:

* SENSORS
* ACTUATORS / CONTROL
* GRAPHICS
* "Tabs" will be the first Widget to be installed. Enter on it and define the above "Tab names"

* Next, go to each Tab and install the Widgets as described bellow:

* SENSORS
* Gauge: "Temp Air [oC]" Blue; input: V10 0 to 50; frequency: 5 sec
* Gauge: "Humidity Air [%]" Green; input: V11 0 to 100; frequency: 5 sec
* Gauge: "Soil Humidity [%]" Red; input: V12 0 to 100; frequency: 5 sec
* Gauge: "Soil Temperature[oC]" Yellow; input: V13 -10 to 50; frequency: 5 sec
* LED: "PUMP" Red; V0
* LED: "LAMP" Green; V1
* ACTUATORS / CONTROL
* Button: "PUMP" Red; output: V3 0 to 1; mode: Switch; label: on: ACT, off: OK
* Button: "LAMP" Green; output: V4 0 to 1; mode: Switch; label: on: ACT, off: OK
* LED: "PUMP" Red; V0
* LED: "LAMP" Green; V6
* Notifications: Notify When HW goes offline: ON
* GRAPHICS
* Data to Show:
* V10 "Temp Air"
* V11 "Humidity Air"
* V12 "Soil Humidity "
* V13 "Soil Temp"
'''