In order to install libraries needed for these examples, download the repository and use the libraries in the "Libraries" folder. Follow [these instructions](https://www.arduino.cc/en/Guide/Libraries) to install them.

There is a known conflict between the IRRemote library provided and the one that comes with the Arduino IDE. Delete the conflicting library by deleting the following folder:\n
**Mac**: _Applications/Arduino (right mouse click -->show package contents) /Contents/Java/libraries/RobotIRremote_\n
**Windows**: _C:\Program Files (x86)\Arduino\libraries\RobotIRremote_\n
If you're using Linux, you don't need my help.

The libraries included are the latest version that have been confirmed to work. Even newer libraries are available at:
[TM1637 Segmented Display](https://github.com/avishorp/TM1637)
[IR Remote Decoder](https://github.com/z3t0/Arduino-IRremote)
[DHT11 Temperature and Humidity Sensor](http://playground.arduino.cc/Main/DHT11Lib)