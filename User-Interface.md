## User interface elements
### Main screen
![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/mainscreen.jpg)
Fig. 4: Main screen of TSC. Motion in four directions is carried out by pressing the four corresponding buttons; three speeds can be chosen. "Tracking" speed is sidereal speed, "Move" speed can be chosen freely, and GoTo speed can be chosen but not selected as it is only used during a GoTo - process. Current relative hour angle and declination are permamently displayed. During GoTo, the remaining time for the slew is also displayed. Tracking - compensation of Earth motion - can be started or stopped. "Emergency Stop" is a button that halts all drives immediately, and "Exit" terminates the program.

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/catalogscreen.jpg)
Fig. 5: Screen showing internal catalogues of TSC. The files can be assembled by a spreadsheet program and are saved as .csv files. If they are renamed with a .tsc ending and put in a dedicated "Catalogs" folder in the working directory, they are read into the program. The position can be updated to the current year. "Sync mount" synchronizes the position of the mount pointing to a known object with the internal clock of TSC. After syncing, the telescope can be pointed at an objet's cordinates by issuing the "GoTo" command.

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/interfaces1a.jpg)
Fig. 6a: Dialogue for various interfaces; the serial interface for basic LX200 communication can be opened here. It allow for controlling TSC over a RS 232 connection via an external planetarium program like Cartes du Ciel. It is possible to report the position of the telescope to the planetarium program in two formats; LX200 knows either a precise format ("HH:MM.T"  - the simple format - or "HH:MM:TT", the exact format). The data sent to and from the planetarium program can be logged, and the received coordinates - right ascension and declination - are also displayed. The custom handbox (see also Fig. 21 and the appendix for a more precise description) connects itself via Bluetooth. The MAC address of the Bluetooth adapter can be stored, and the port for Bluetooth-communication can be restarted if a connection cannot be established. And finally, an external autoguiding program connected to the GPIO-ports of the raspberry can be used for guiding astronomical images.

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