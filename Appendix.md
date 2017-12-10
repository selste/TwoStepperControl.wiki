## Getting and building new versions of TSC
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

## WLAN setup using TSCs own access point "TSCHotspot"
In absence of WLAN, the Raspberry Pi instantiates it's own hotspot called **TSCHotspot**; the default password is **TSCRaspi**. For communication via VNC or planetarium programs, one has to chose this connection on the client side, that is the tablet, smart phone or computer running VNC or the planetarium program:

![WLAN - Client View](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/WLAN_ClientsView.jpg)
Fig. 15a: Connection to the hotspot of TSC in various operating systems.

![Server View](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/WLAN_ServerView.jpg)
Fig. 15b: Once an available IP address is chosen on the Pi, TSC starts a server that waits for incoming connections from clients.

## Connecting various Planetarium Programs

### Sky Chart
![Choosing a connection in Skychart/Cartes du Ciel](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/CdC_Setup.jpg)
Fig. 16a: Connection in CdC is feasible via LX200 directly in Linux and Windows, or via the Advanced LX200 ASCOM driver in Windows. Denote that the coordinate accuracy has to be set to "High"

![Connections in CdC under LX200](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/CdC_PortSettings.jpg)
Fig. 16b: With direct LX200, one can connect either via the serial port or TCP/IP; a WLAN or Ethernet connection has to be established to the Raspberry Pi, for instance via the "TSCHotspot".

![View in CdC after connection](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/CdC_View.jpg)
Fig. 16c: After connection, the topical position of the scope is displayed in CdC. Moves instantiated via the GUI of TSC are also displayed in the window.

### Sky Safari 5 Plus
![Sky Safari View](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/SkySafariView.jpg)
Fig. 17: Connection and view in Sky Safari 5 Plus on an Android cell phone.

### Computer Aided Astronomy
![C2A](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/c2a_serial.jpg)
Fig. 18: Aside from ASCOM, Computer Aided Astronomy (C2A) also allows to connect directly via the serial port. The appropriate settings are shown here.

### Stellarium
As said before, Stellarium cannot Sync - this has to be done in TSC, but it can slew and display the position of the telescope.
![Stellarium](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/StellariumView.jpg)
Fig. 19: When setting up the connection parameters as shown on the left hand side, Stellarium presents itself like this on both Windows and Linux.

### SkyTechX using Advanced LX200 Driver with ASCOM 6.3
![ASCOM setup in SkyTechX](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/SkyTechX_ASCOM.jpg)
Fig. 21a: Running the Advanced LX200 driver under ASCOM 6.3 and SkyTechX is shown here. Mainly, the right COM port has to be chosen. The dialogue is the same for CdC and C2A.

![SkyTechX-View](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/sktechx_View.jpg)
Fig. 21a: Upon connection, SkyTechX presents itself like this when TSC is connected.

## The Bluetooth-Handbox

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/handbox.jpg)

Fig. 22: The handbox for TSC. It features a simple board with four switches and one speed selection knob. The switch states are read by an Arduino which conveys the actural command via Bluetooth to TSC. The hand box is driven by four 1.5 AA batteries. A fritzing of the board including a PCB design, the Arduino sketch and the parts list can be found in the "Hardware" folder of this repository.

In darkness, touchscreens are cumbersome. A handbox with physical switches is in my opinion preferrable. Using an Arduino and a HC-05 Bluetooth module, the following circuit can easily be realized:

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/hbox-schematic.jpg)
Fig. 23: Schematic for the Bluetooth - handbox shown in Fig. 14. Four directions can be selected, and it is possible to choose between tracking (=sidereal) and faster motion speeds.

It is also necessary to setup the HC-05 and the Raspberry Pi; numerous instructions for setting up a HC-05 using the Arduino itself exist - I follow the instructions from [HC 05 setup](https://myraspberryandme.wordpress.com/2013/11/20/bluetooth-serial-communication-with-hc-05/) here, but I found the setup using the arduino itself cumbersome and instable. Rather than that, I recommend that the HC-05 is directly wired to a USB/RS232 connector on a breadboard using the setup given in Fig 23a.

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/HC05SetupBreadboard.jpg)

Fig. 23a: Setup for programming the HC-05 via a terminal program such as CuteCom on a breadboard. The STATE pin of the HC-05 has to be set to HIGH, this is achieved here via a bridge to VCC.

Once the breadboard is set up, you can connect to the HC-05 and set it up. Prior to firing up the terminal program on your computer, the RESET button has to be pressed on the HC-05. Connection parameters are 9600 baud, 8 data bits, 1 stop, no parity, no handshake. Fig. 22b shows the single steps:

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/TerminalSetup.jpg)
Fig. 23b: Programming the HC-05 via a terminal program: The name, the baud rate and the role (SLAVE in this case) have to be set using Hayes AT-commands. 

* Connect to the HC-05 after pressing the HC-05 RESET button
* Type `AT+NAME:TSC` ... this is the name of your BT-device
* Type `AT+ADDR?` ... this requests the unique MAC address or your HC-05
* Response is, in this case `+ADDR:2016:2:22:0061` ... more on this later ...
* Type `AT+UART:9600,1,0` ... this is the communication parameters set for the HC-05
* Type `AT+ROLE:0` ... this sets your BT-device in SLAVE mode

The crucial thing here is the MAC address, which has to be saved in TSC on the Pi (see also Fig. 6a).
The MAC address `+ADDR:2016:2:22:0061` is 20:16:02:22:00:61 - why the zero is swallowed and some semicolons do no appear, I honestly speaking do not know. However, a MAC address is if the general form `xx:xx:xx:xx:xx:xx` and this might take some educated guesses. 

Next, make sure that Bluez is downloaded - https://learn.adafruit.com/install-bluez-on-the-raspberry-pi/installation 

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

## ST 4
ST 4 command can be read via the GPIO-pins of the Raspberry Pi. The following table gives the pinout necessary:
![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/st4.jpg)

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/st4_pinout.jpg)
