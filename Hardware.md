## Required hardware

Current hardware for TSC consists of
* a Raspberry Pi 3 Model B with 1 GByte RAM, Heatsinks might be a good idea as well, or a cooling fan
* a 16 GByte Micro SD card
* two Phidget 1067 stepper controllers
* two Power supplies - one sufficient for driving the stepper motors the other for the Pi

Hardware can be bought from vendors like [Conrad](http://www.conrad.at), [Semaf](http://electronics.semaf.at), [EXP-Tech](http://www.exp-tech.de), [NoDNA](http://www.nodna.de), [Phidgets.com](http://www.phidgets.com), [Pimoroni](http://shop.pimoroni.com), [SparkFun](http://www.sparkfun.com), [AdaFruit](http://www.adafruit.com) or on EBay. 

## Optional hardware

The Raspberry Pi doesn't have a RTC on board. If You want to operate TSC stand-alone, that is not connected to your (W)LAN, You'll need
* a buffered hardware clock; currently, the Adafruit DS3231 buffered, temperature compensated clock is used: [Setup of DS3231](https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi/set-rtc-time?view=all).