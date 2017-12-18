# 0) Prologue

In this project we control LEDs and display analog voltages using a web interface and an ESP8266.


## 0.a) Install
* If you don't have arduino, you can download it here: https://www.arduino.cc/en/main/software
* If you use windows/OSx you will probably need drivers: https://wiki.wemos.cc/downloads
* Start arduino and open the Preferences window
* In the Additional Board Manager URLs field, enter: http://arduino.esp8266.com/versions/2.3.0/package_esp8266com_index.json
* Open Tools -> Board -> Boards Manager
* Type esp and the esp8266 platform will appear, install it

## 0.b) WIFI Test
To test the WIFI, the simplest is the creation of an access point:
* Select your board: Tools -> Board -> Wemos D1 R2 & mini (or nodeMCU for some)
* Open the program from Examples -> ESP8266WiFi -> WiFiAccessPoint
* Use a custom name for the ssid (line 38)
* Upload the program, you should now see your access point!


# 1) workshop
https://github.com/honnet/iot_intro

Documentation:
* https://github.com/esp8266/Arduino/tree/master/doc/esp8266wifi#table-of-contents
* http://esp8266.github.io/Arduino/versions/2.3.0


# 2) Epilogue

## 2.a) simple challenges
* Display LED stat on web page
* Display counter of how many times the physical button was pressed
* If physical button is pushed, refresh analog value on the web interface
   * Test the WiFiMesh examples
   * Display real time sensor values graph (with d3.js or [FS browser example](https://github.com/esp8266/Arduino/tree/master/libraries/ESP8266WebServer/examples/FSBrowser))
   * Use the clouds platforms below (see "Extra" section)

## 2.b) Cloud challenges
Services to experiment:
* https://arest.io/cloud + [github example](https://github.com/marcoschwartz/aREST/blob/master/examples/ESP8266_cloud/ESP8266_cloud.ino)
* http://mydevices.com
* http://blynk.cc
* http://droplit.io
* http://ubidots.com
* http://calaos.fr/en
