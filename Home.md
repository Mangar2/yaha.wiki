# Welcome to yaha Wiki

This is a wiki for a "developers" home automation system. The home automation is running already in my home since several years. I now decided to make it public and refactoring the code. 

Piece by piece you will find source-code for
* Arduinos
* ESP8266
* ZWave
* Raspberry pi (or windows)
* Simple Browser-Client

The home automation is made for "developers". As I am currently alone in this project it is not perfect and concentrates on functionality. It is NOT SIMPLE to use.

Please leave me a hint, if you like to participate on the development.

The home automation consists of the following main parts (only some of them are already available for public):

* The message broker (mqtt style, but based on http)
* An automation module
* A module to communicate with some external resources, currently
  * Alexa 
  * [Pushover](pushover) (a message app)
  * [Opensensemap](opensensemap) (a webpage holding sensor data)
  * sunnyportal (my solar panel portal provider). NOTE: the used code is not allowed, only tolerated!
* Integration with Arduino (based on RS385 serial connections and a homemade token ring communication)
* Integration with Arduino attached by USB (very old, will be provide last - probably)
* Integration with ERP 8266
* Integration with ZWAVE (currently by IPSymcon and in migration to open zwave)

The server is built with node.js
Web interfaces are currently in plain html/bootstrap/jquery, but planned to migrate to Angular and maybe nativescript

[Modules](full list of available node.js modules) 
