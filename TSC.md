# TSC - an open control system for astronomical telescopes using a Raspberry Pi 3
Wolfgang Birkfellner, April 2017

## Design philosophy
Two Stepper Control (TSC) is a software project for standalone control of astronomical telescopes. It is open source and I do not intend to make it an enterprise. The sourcecode is hosted under [GitHUB](https://github.com/selste/TwoStepperControl). The basic design philosophy is that everything that is necessary for an amateur astronomers observing session is provided by a single hardware unit without additional cables, adapters, laptops, monitors and so on. These tasks include
* compensation of the Earth's motion
* positioning in accordance to a given set of celestial coordinates based on internal catalogues or observation lists
* parametrization of different mounts for different gears, worms and currents
* interfacing to a CCD-camera for autoguiding for guide star selection and focusing
* autoguiding using the aforementioned CCD camera
* support for a wireless handbox
* sufficient power for large amateur telescopes in the 100 kg + class

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/development_stage.jpg)

Fig. 1: A very early version of TSC driving the authors 12.5" f/4 Houghton telescope. The optical tube assembly weights approximately 80 kg, and all mobile parts of the mount have a total weight of more than 350 kg. A video showing TSC moving this telescope can be found under [https://www.youtube.com/watch?v=UP_1_4hufko](https://www.youtube.com/watch?v=UP_1_4hufko).

While TSC should be capable of driving a telescope by itself using a miniature computer (currently a Raspberry Pi 3 Model B), it also provides interfaces to external hardware. These include
* a basic LX200 interface to communicate via the serial port or W-LAN with external planetarium programs such as Cartes du Ciel, CAA, SkyTechX or SkySafari Plus and KStars.
* a interface to the Advanced LX200 ASCOM driver - [Advanced LX 200 ASCOM driver](https://pixelstelescopes.wordpress.com/advanced-lx200/). 
* a ST4 interface for using an external autoguiding software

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

## Current functionality
At the time, the following functionality was implemented but not fully tested as far as autoguiding is concerned:
* Equatorial fork mounts are currently supported. Under windows, the Advanced LX200 ASCOM driver is supported and provides support for GoTo in German equatorial mounts. The driver can be found here: [Advanced LX200 ASCOM driver](https://pixelstelescopes.wordpress.com/advanced-lx200/)
* Control of two bipolar stepper motors.
* Internal catalogs or user-edited observation lists; conversion to the current epoch is supported.
* Full GoTo functionality; 2°/sec is a feasible speed for positioning.
* Support for basic LX 200 control using the standard RS232 serial protocol as well as TCP/IP as well as the Advanced LX200 ASCOM driver. 
* Support for a custom Bluetooth handbox for telescope control
* Support for various cameras using the INDI-environment. 
* ST 4 based guiding commands for using an external autoguiding program
* Basic autoguiding without additional external hardware
* Free parametrisation of motor current, gears, worm wheels
* Inversion of guiding direction for use on the southern hemisphere
 
![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/TablePrograms.jpg)
Table 1: Currently supported planetarium programs. A detailed description of connection parameters and screenshots can be found in the Appendix.

## Future updates
* Support for the more cost effective driver boards like the STMicro L6470 dSPIN stepper driver. 
* Direct support for german equatorial mounts without utilizing ASCOM functionality.
* Three star alignment
* Encoder support for monitoring drive operation.

## Hotspot configuration for VNC operation without a WLAN router
For operation of TSC via laptop, tablet or cell phone via VNC without access to a WLAN, the Raspian image was configured to instantiate access to an ad-hoc network. Directions were taken from 
[Raspberrry Connect](http://www.raspberryconnect.com/network/item/315-rpi3-auto-wifi-hotspot-if-no-internet). Make sure that your home SSIDs are listed in _/usr/bin/autohotspot_ properly. The name of the hotspot is **TSCHotspot**, and the password is **TSCRaspi** - this is set in _/etc/hostapd/hostapd.conf_.

## User interface elements
### Main screen
![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/mainscreen.jpg)
Fig. 4: Main screen of TSC. Motion in four directions is carried out by pressing the four corresponding buttons; three speeds can be chosen. "Tracking" speed is sidereal speed, "Move" speed can be chosen freely, and GoTo speed can be chosen but not selected as it is only used during a GoTo - process. Current relative hour angle and declination are permamently displayed. During GoTo, the remaining time for the slew is also displayed. Tracking - compensation of Earth motion - can be started or stopped. "Emergency Stop" is a button that halts all drives immediately, and "Exit" terminates the program.

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/catalogscreen.jpg)
Fig. 5: Screen showing internal catalogues of TSC. The files can be assembled by a spreadsheet program and are saved as .csv files. If they are renamed with a .tsc ending and put in a dedicated "Catalogs" folder in the working directory, they are read into the program. The position can be updated to the current year. "Sync mount" synchronizes the position of the mount pointing to a known object with the internal clock of TSC. After syncing, the telescope can be pointed at an objet's cordinates by issuing the "GoTo" command.

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/interfaces1a.jpg)
Fig. 6a: Dialogue for various interfaces; the serial interface for basic LX200 communication can be opened here. It allow for controlling TSC over a RS 232 connection via an external planetarium program like Cartes du Ciel. It is possible to report the position of the telescope to the planetarium program in two formats; LX200 knows either a precise format ("HH:MM.T"  - the simple format - or "HH:MM:TT", the exact format). The data sent to and from the planetarium program can be logged, and the received coordinates - right ascension and declination - are also displayed. The custom handbox (see also Fig. 20 and the appendix for a more precise description) connects itself via Bluetooth. The MAC address of the Bluetooth adapter can be stored, and the port for Bluetooth-communication can be restarted if a connection cannot be established. And finally, an external autoguiding program connected to the GPIO-ports of the raspberry can be used for guiding astronomical images.

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/interfaces1b.jpg)
Fig. 6b: Alternative view of the "LX200, BT and ST4" dialogue; some programs like Sky Safari Plus and Cartes du Ciel can also connect via TCP/IP and deploy LX 200 commands. As TSC establishes a hotspot when a W-LAN is absent, one can also probe the available IP-addresses and start a server that awaits incoming connections from these programs.

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/interfaces1c.jpg)
Fig. 6c: Not yet fully tested, but in theory TSC supports a plethora of CCD-cameras for guiding using the INDI - server functionality. The verified vendors including the generic Video4Linux interface are enabled, and an INDI server can be started for this particular camera. Upon connection, data are received and displayed in the dialogue shown in Fig. 7.

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/guide1.jpg)
Fig. 7: The first dialog for guiding. Continuous acquisition of images from the autoguiding camera can be started here. If supported, gain and exposure time are also set and the focal length of the guidescope is also stored here. The images can be saved as JPG data if the checkbox in the lower part of the dialog is activated.

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/guide2.jpg)
Fig. 8: By clicking on the approximate position of the guidestar, this region of interest is selected.

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/guide3.jpg)
Fig. 9: By confirming the guidestar, some simple image processing techniques are employed. The intensity threshold sets all pixels below a certain intensity to zero while maintaining the gray values above the threshold. Brightness and contrast can be adjusted. A 3x3 median filter removes hotpixels and other salt-and-pepper noise. The center of gravity of the guidestar is then computed. The field-of-view - the region of interest around the guidestar - can be halved or doubled if necessary.

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/guide4.jpg)
Fig. 10: In order to determine the relative orientation of the camera relative to the coordinate system of the mount, the system is calibrated. Five repeated motions in RA-direction are carried out in order to determine the relative angle of the camera and mount coordinate system. Declination backlash is also determined. A dialogue box keeps the user updated on calibration progress.

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/guide5.jpg)
Fig. 11: In guiding mode, deviations from the initial position of the guidestar are compensated for photographic exposure. It has to be stated that this feature is not fully tested yet. 

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/params.jpg)
Fig. 12: The dialogue for setting parameters. Above all, the number of worm teeth, the ratio of a planetary gear and an additional gear (such as a pulley) can be stored here. The sidereal speed for each drive is computed accordingly, and it is possible to set the acceleration and maximum coil current for the drives. These settings are also stored in a readable preference file called "TSC_Preferences.tsp". 

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/localSettings.jpg)
Fig. 13: Some parameters can be set here. It is strongly recommended to install a buffered hardware clock module such as the Adafruit DS3231 as the Raspberry does not have such a device, and therefore tends to provide wrong time readings in absence of an internet connection.

## Appendix - Getting and building new versions of TSC
The Raspian image for TSC comes with the development environment used to program TSC; updating new (or experimental) versions is therefore quite easy.

![Git](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/git.jpg)
Fig. 14a: First, the current version is to be downloaded from [Github Link](https://github.com/selste/TwoStepperControl) via the "Clone or download" button.

![Zip](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/zip.jpg)
Fig. 14b: The resulting file is to be uncompressed and should be put in the home directory

![DIrectory view](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/dir.jpg)
Fig. 14c: Inside the resulting folder, locate the file **TwoStepperControl.pro** and double-click it.

![QtCreator](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/qqtcreator.jpg)
Fig. 14d: After this, QtCreator opens up - just press the **Run** button; be aware that a first build might take a few minutes. Do not edit anything unless you know what you are doing.

After the first build, the program is found in **build-TwoStepperControl-TSC-Release** and can of course be run without the development environment.

## Appendix - Connecting various Planetarium Programs

### W-LAN setup using TSCs own access point "TSCHotspot"
In absence of WLAN, the Raspberry Pi instantiates it's own hotspot called **TSCHotspot**; the default password is **TSCRaspi**. For communication via VNC or planetarium programs, one has to chose this connection on the client side, that is the tablet, smart phone or computer running VNC or the planetarium program:

![WLAN - Client View](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/WLAN_ClientsView.jpg)
Fig. 14a: Connection to the hotspot of TSC in various operating systems.

![Server View](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/WLAN_ServerView.jpg)
Fig. 14b: Once an available IP address is chosen on the Pi, TSC starts a server that waits for incoming connections from clients.

### Sky Chart - Cartes du Ciel
![Choosing a connection in Skychart/Cartes du Ciel](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/CdC_Setup.jpg)
Fig. 15a: Connection in CdC is feasible via LX200 directly in Linux and Windows, or via the Advanced LX200 ASCOM driver in Windows. Denote that the coordinate accuracy has to be set to "High"

![Connections in CdC under LX200](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/CdC_PortSettings.jpg)
Fig. 15b: With direct LX200, one can connect either via the serial port or TCP/IP; a WLAN or Ethernet connection has to be established to the Raspberry Pi, for instance via the "TSCHotspot".

![View in CdC after connection](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/CdC_View.jpg)
Fig. 15c: After connection, the topical position of the scope is displayed in CdC. Moves instantiated via the GUI of TSC are also displayed in the window.

### Sky Safari 5 Plus (for Android)
![Sky Safari View](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/SkySafariView.jpg)
Fig. 16: Connection and view in Sky Safari 5 Plus on an Android cell phone.

### ASCOM 6.3, Advanced LX200 Driver, under Windows 7 Professional, in SkyTechX
![ASCOM setup in SkyTechX](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/SkyTechX_ASCOM.jpg)
Fig. 17a: Running the Advanced LX200 driver under ASCOM 6.3 and SkyTechX is shown here. Mainly, the right COM port has to be chosen. The dialogue is the same for CdC and C2A.

![SkyTechX-View](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/sktechx_View.jpg)
Fig. 17b: Upon connection, SkyTechX presents itself like this when TSC is connected.

### Computer Aided Astronomy
![C2A](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/c2a_serial.jpg)
Fig. 18: Aside from ASCOM, Computer Aided Astronomy (C2A) also allows to connect directly via the serial port. The appropriate settings are shown here.

### Stellarium
As said before, Stellarium cannot Sync - this has to be done in TSC, but it can slew and display the position of the telescope.
![Stellarium](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/StellariumView.jpg)
Fig. 19: When setting up the connection parameters as shown on the left hand side, Stellarium presents itself like this on both Windows and Linux.

## Appendix - The Bluetooth-Handbox

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/handbox.jpg)

Fig. 20: The handbox for TSC. It features a simple board with four switches and one speed selection knob. The switch states are read by an Arduino which conveys the actural command via Bluetooth to TSC. The hand box is driven by a 9V battery. A detailed description of the board schematic and the Arduino sketch can be found in the appendix.

In darkness, touchscreens are cumbersome. A handbox with physical switches is in my opinion preferrable. Using an Arduino and a HC-05 Bluetooth module, the following circuit can easily be realized:

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/hbox-schematic.jpg)
Fig. 21: Schematic for the Bluetooth - handbox shown in Fig. 14. Four directions can be selected, and it is possible to choose between tracking (=sidereal) and faster motion speeds.

A sketch for the Arduino named "sketch_handbox_TSC.ino" can be found in the repository. However, it is also necessary to setup the HC-05 and the Raspberry Pi; for this purpose, a second sketch "sketch_HC05_setup.ino" needs to be uploaded. I follow the instructions from [HC 05 setup](https://myraspberryandme.wordpress.com/2013/11/20/bluetooth-serial-communication-with-hc-05/).

For setup, the HC-05 “STATE” has to be connected to 5V. The sketch “sketch_HC05_setup.ino” is used to configure the HC-05. CR/LF have to be enabled for communicating via the serial interface.
Send the following commands:

1. AT+NAME:TSC

2. AT+ADDR? gives the MAC address of the device – write it down!

3. AT+UART:9600,1,0 sets the communication parameters

4. AT+ROLE: 0 makes the device a slave

Disconnect the wire from 5V to the STATE pin.

Make sure that Bluez is downloaded - https://learn.adafruit.com/install-bluez-on-the-raspberry-pi/installation 
Write a file rfcomm.conf in /etc/bluetooth; it should read:

1. `rfcomm0 {`

2. `# Automatically bind the device at startup`

3. `bind yes;`

4. `# Bluetooth address of the device`

5. `device 98:D3:31:FB:2A:8C`

6. `#  your MAC address for the HC05 should go here!`

7. `# RFCOMM channel for the connection`

8. `channel 1;`

9. `# Description of the connection`

10. `comment "TSC";`

11. `}`

Write a file “pincodes” in “/var/lib/bluetooth/xx:xx:xx:xx:xx:xx/” where the PIN code of the HC05 is stored; this is usually **1234**, it can be edited in setup, but this is default.

Upload sketch_handbox_TSC.ino to the Arduino and try to pair the HC05 by using the BT-tool of Raspian … it should work now.

## Appendix - ST 4
ST 4 command can be read via the GPIO-pins of the Raspberry Pi. The following table gives the pinout necessary:
![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/st4.jpg)

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/st4_pinout.jpg)

## Appendix - Custom catalog files
In the working directory, a folder "Catalogs" is found; one can design a custom catalog using a spreadsheet program. The files are to be saved as .csv files but need to be renamed to the ending .tsc afterwards and put in the "Catalogs" folder. The format is rather simple:
* Number of entries in the first cell of the first row.
* Epoch in the first cell of the second row.
* Constellation, Object name, RA hour, RA minute, RA second, sign of the declination, declination degrees, declination minutes, declination seconds.
* Example (start of the Messier list):

`110,,,,,,,,`

`2000,,,,,,,,`

`Taurus,Messier 1,5,34,30,+,22,1,0`

`Aquarius,Messier 2,21,33,30,-,0,49,0`

and so on...

## Appendix - Wiring the components
![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/CompWiring.jpg)

Fig. 22: A gross wiring diagram of the single components of TSC. Basically, 12 V are supplied to the stepper boards, and the remainder is on 5V. Take care that all supply lines are connected in parallel. Serial port connections and ST4 port connections are not shown here.
