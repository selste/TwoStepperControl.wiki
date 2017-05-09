## Required hardware
![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/tsc.jpg)
Fig. 2: Current hardware for TSC, consisting of a Raspberry Pi 3 Model B, a USB 2.0 hub, two Phidget 1067 stepper controllers, a RS232 breakout board, an Adafruit 5" HDMI touchscreen display and an internal 12V-5V step-down converter for supplying the Raspberry.

Hardware can be bought from typical vendors like [Conrad](http://www.conrad.at), [Semaf](http://electronics.semaf.at), [EXP-Tech](http://www.exp-tech.de), [NoDNA](http://www.nodna.de), [Phidgets.com](http://www.phidgets.com), [Pimoroni](http://shop.pimoroni.com), [SparkFun](http://www.sparkfun.com), [AdaFruit](http://www.adafruit.com) or EBay. For the time being, the basic hardware necessary to assemble a control unit consists of
* Raspberry Pi 3 Model B with 1 GB RAM (~45 €). With the current image of Raspian, the hostname is **TSC** and the password is **TSCRaspi**. The default user is **pi**.
* a powered USB 2 hub
* various HDMI and USB connector cables
* a set of heatsinks for the Raspberry Pi (e.g. from [Pimoroni](https://shop.pimoroni.com/products/heatsink) or [Conrad](https://www.conrad.at/de/kuehlungs-kit-raspberry-pi-a-b-b-cubieboard-banana-pi-1267831.html)).
* 16 GB SD Card - the software can be cloned onto this one by copying an image of Raspian running TSC, thus rendering installation of the software and the prerequisites really simple. Cost is ~10€.
* a 5V fan for cooling the Raspberry Pi 3
* two Phidget 1067 bipolar stepper controllers. Maximum voltage for the 1067 is 30 V DC, maximum current per coil is 4 A. This provides enough torque to drive even very heavy telescopes at the cost of a rather coarse subdivision of 16 microsteps. Details on the 1067 can be found under [http://www.phidgets.com/docs/1067_User_Guide](http://www.phidgets.com/docs/1067_User_Guide). Available in Germany via [NoDNA](www.nodna.de), cost is about 200 € for both. Alternative driver boards are under investigation.
* A buffered hardware clock; ciurrently, the Adafruit DS3231 buffered, temperature compensated clock is used: [Setup of DS3231](https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi/set-rtc-time?view=all). It is possible to operate TSC without this gadget, but a telescope controller should know the accurate time! Cost is ~ 15 €.
* a sufficient power supply for the steppers (usually in the 12 V range) and a power supply capable of providing stable 5 V and at least 2 A for the Raspberry Pi 3. It makes sense to combine the power supplies, therefore a combination of a 12 V power supply in the range of 120 or more Watts and a powerful step down converter from 12 V to 5 V makes sense. A MeanWell RS-100-12 costs about 30€ on EBay, and 12V-5V step-down buck converters are available on EBay for a few Euros.
* Switches, cables, housings. Panel mount USB connectors like this one - [panel-mount USB](http://www.exp-tech.de/panel-mount-usb-cable-a-male-a-female) - are recommended.

With this setup and a WLAN-connection, it is possible to operate TSC via  [VNC](https://en.wikipedia.org/wiki/Virtual_Network_Computing) on a cell phone, tablet or laptop (Figs. 3a and b). It is also possible to set up a Raspberry Pi 3 to create an ad-hoc network, for instance by following the instructions from [Raspberry Connect](http://www.raspberryconnect.com/network/item/315-rpi3-auto-wifi-hotspot-if-no-internet). However, TSC is more powerful than a standard telescope handbox, and in order to utilize these features, we recommend the additional use of 
* a 5 - 7" touchscreen display; the minimum screen size is 800x480 pixels - [Adafruit](https://learn.adafruit.com/adafruit-5-800x480-tft-hdmi-monitor-touchscreen-backpack/raspberry-pi-config?view=all) or [Pi Display](https://www.adafruit.com/product/2718). Cost is ~ 80 €. It is not recommended to use displays with smaller resolution.
* A small wireless keyboard for basic parameter input is handy although not necessary. For operation, a keyboard is not necessary. 
* an Arduino Uno compatible microcontroller and a HC-05 compatible bluetooth controller (to be found for instance here - [HC-05 supply](https://www.sgbotic.com/index.php?dispatch=products.view&product_id=1939)) for the handbox, a housing and a 9V battery holder. 
* a RS 232 interface for the Raspberry and a USB - RS232 converter for LX 200 operation; initially, this device from [Conrad](https://www.conrad.at/de/rs232-erweiterungs-platine-fuer-den-raspberry-pi-1337093.html) was used. It requires a nullmodem cable and a USB/RS232 converter in addition. Alternatively, a direct converter based on a CP2102 can be used and is installed now - here is an example board: [CP2102-Breakout](https://www.amazon.de/USB-TTL-Konverter-Modul-mit-eingebautem-CP2102/dp/B00AFRXKFU)

![Export of the TSC user interface to a smartphone via VNC.](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/tsc_vnc.jpg)
Fig. 3a: If a WLAN-connection is present, the graphical user interface of TSC can be transferred to a tablet or smartphone. A direct ad-hoc WiFi solution for cases where a WLAN is missing is also possible when following the instructions from [Raspberrry Connect](http://www.raspberryconnect.com/network/item/315-rpi3-auto-wifi-hotspot-if-no-internet). The current SD-card image for TSC is configured that way - but keep in mind that your WLAN-router is found in **/usr/bin/autohotspot**. Just change the line **ssids=('mySSID1' 'mySSID2')** to your SSID. The display in the background is a standard computer monitor connected to the Raspberry Pi via HDMI. The hotspot is called **TSCHotspot** and the password is ****TSCRaspi****. 

![TSC-GUI export to a laptop via VNC.](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/VNC_login.jpg) Fig3b: The GUI of TSC, exported via a RealVNC Client to a Laptop. The RealVNC client can be found under [RealVNC website](https://www.realvnc.com/).

## Technical details
Using the Phidget 1067 boards, TSC can operate two bipolar stepper motors independently with an operating voltage of up to 30 V DC and a maximum coil current of 4 A. Microstepping mode is limited to 1/16 step using this controller. Independent controller boards are necessary as a Raspberry Pi does not feature a real-time operating system, therefore it cannot provide switching pulses to the driver of a stepper. Rather than that, the driver boards are connected via a serial connection (in the case of the Phidget 1067, this is USB 2.0), and basic parameters - the number of steps, the acceleration and the final velocity of the rotation motion - are provided to a separate microcontroller on board of the Phidget 1067.

However, the usage of other stepper controller boards is feasible; a particularly interesting system is based on the STMicro L6470 dSPIN controller, for instance available from [SparkFun](https://www.sparkfun.com/products/13752) - it provides only 3A current but can provide microstepping down to 1/128 step, and it communicates via SPI, a serial protocol also available on the Raspberry Pi.

The development environment used is Qt 5.3.2 using C++ and the Qt-Creator IDE. Further functionality is provided by the libphidget 2.1.8 for controlling the Phidget 1067 boards, [INDI 1.2.0](http://indilib.org/about.html) for interfacing to a guide camera and OpenCV 2 for basic image processing in autoguiding.

## Wiring the components
![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/CompWiring.jpg)

A gross wiring diagram of the single components of TSC. Basically, 12 V are supplied to the stepper boards, and the remainder is on 5V. Take care that all supply lines are connected in parallel. Serial port connections and ST4 port connections are not shown here.

