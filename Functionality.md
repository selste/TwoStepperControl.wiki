## Current functionality
At the time, the following functionality was implemented but not fully tested as far as autoguiding is concerned:
* Equatorial mounts are currently supported. Under windows, the Advanced LX200 ASCOM driver is supported and provides support for GoTo in German equatorial mounts. The driver can be found here: [Advanced LX200 ASCOM driver](https://pixelstelescopes.wordpress.com/advanced-lx200/). In TSC, a meridian flip can be carried out upon the user's command.
* Control of two bipolar stepper motors.
* Internal catalogs or user-edited observation lists; conversion to the current epoch is supported.
* Full GoTo functionality; 2°/sec is a feasible speed for positioning.
* Support for basic LX 200 control using the standard RS232 serial protocol as well as TCP/IP as well as the Advanced LX200 ASCOM driver. 
* Support for a custom Bluetooth handbox for telescope control
* Support for various guiding cameras using the INDI-environment. 
* ST4 based guiding commands for using an external autoguiding program
* Basic autoguiding without additional external hardware
* Free parametrisation of motor current, gears, worm wheels
* Inversion of guiding direction for use on the southern hemisphere
* Sidereal, lunar and solar tracking rates
* Independent WLAN communication to tablets via an autonomous hotspot
* Serial communication vai USB using a built-in USB-RS232 converter.
* Temperature compensated hardware clock.
* Functionality for taking single long-term exposures or exposure series with a DSLR.
* Meridian flip for german equatorial mounts can be triggered by user
 
![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/TablePrograms.jpg)
Table 1: Currently supported planetarium programs. A detailed description of connection parameters and screenshots can be found in the Appendix.

## Future updates
* Support for the more cost effective driver boards like the STMicro L6470 dSPIN stepper driver. 
* Three star alignment
* Support for focuser drives.

## Hotspot configuration for VNC operation without a WLAN router
For operation of TSC via laptop, tablet or cell phone via VNC without access to a WLAN, the Raspian image was configured to instantiate access to an ad-hoc network. Directions were taken from 
[Raspberrry Connect](http://www.raspberryconnect.com/network/item/315-rpi3-auto-wifi-hotspot-if-no-internet). Make sure that your home SSIDs are listed in _/usr/bin/autohotspot_ properly. The name of the hotspot is **TSCHotspot**, and the password is **TSCRaspi** - this is set in _/etc/hostapd/hostapd.conf_.
