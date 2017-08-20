## Prerequisites
The development of TSC is done on [Raspbian](https://www.raspberrypi.org/downloads/raspbian) exclusively - it might work on other distros as well, but it's by no means guaranteed!

Most of the libraries used are available as DEB packages, in addition You'll have to manually install [INDI](http://www.indilib.org/) as well as [Wiring Pi](http://wiringpi.com/) - for easy access of the GPIO pins - and the [Phidget21 Libraries](https://www.phidgets.com/downloads/phidget21/libraries/linux/libphidget).

### INDI
INDI needs a whole bunch of libraries to compile and uses [CMake](https://cmake.org/). The list of dependencies to install provided on the Homepage is not correct for Raspbian, use
```
sudo apt-get install libnova-dev libcfitsio-dev libusb-1.0-0-dev zlib1g-dev libgsl0-dev build-essential cmake git libjpeg-dev libcurl4-gnutls-dev qtbase5-dev
```
instead (Raspbian provides _libgsl0_, not _libgsl_).
To build INDI - and install it in _/usr/local_ like Wiring Pi - this command has to be used
```
mkdir -p build/libindi
cd build/libindi
cmake -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_BUILD_TYPE=Debug ../../libindi
make
sudo make install
```
which simply sets a different install prefix for CMake.

To speed things up You can advise _make_ to use more than one thread - please be aware that the processor gets hot really quick without any sort of heat dissipation and will throttle down ... generally though running _make -j 3_ should work just fine.

If You build and install INDI first all the necessary dependencies to build WiringPi and the Phidget Libraries are already available.

### Wiring Pi
The code contains a handy shell script that takes care of building and installing the library. There's also the option of building DEB packages, but that just adds an additional step - building the package(s) and installing afterwards.
The script by default uses the 'canonical' path _/usr/local_.

### Phidget21 Libraries
Make sure to download the latest of the 2.1 series provided - they start with _libphidget_ and at the time of this writing the version was 2.1.8

Run
```
./configure --disable-jni --prefix=/usr/local
make
sudo make install
```
to build the library and install it in _/usr/local_ - again You can instruct make the use more than one thread by appending the '-j' switch.

### Qt and Qt Creator
Raspbian ships with older versions of [Qt Creator](https://www.qt.io/ide/) and [Qt](https://www.qt.io/qt-for-application-development/).
There are tutorials available to set up more recent versions on Raspbian, but for these building instructions we're sticking with the packages provided by Raspbian.

Execute
```
sudo apt-get install qtcreator libqt5serialport5-dev
```sudo apt-get install libopencv-dev
to install Qt Creator 4.2.0 and Qt 5.7.1 and a whole bunch of dependencies.

### OpenCV
Run
```
sudo apt-get install libopencv-dev
```
to install the [OpenCV](http://opencv.org/) library including header files and dependencies.

## TSC
Once all the preliminaries are done with it is finally time to compile TSC itself.
Clone the repository, then start Qt Creator, locate and open the 'TwoStepperControl.pro' file to load the project.
Qt Creator will likely complain about an incomplete setup - there's no 'Kit' configured yet.

### Qt Creator Kit
Open Tools -> Options, then select the 'Build & Run' tab on the left.
On the 'Compilers' page add a new - manual - entry by clicking the 'Add' Button and selecting 'GCC':
![Qt Creator Compiler](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/creator-compiler.png)
Switch to the 'CMake' page, click the 'Browse' button, navigate to and select the cmake binary:
![Qt Creator CMake](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/creator-cmake.png)
If You have [Ninja](https://ninja-build.org/) installed - it is available as a DEB package in Raspbian - click the checkbox as well, in some cases that speeds up build times significantly.

Finally on the 'Kits' page maker sure all the relevant entries are present:
![Qt Creator Kit](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/creator-kit.png)

### Header and Source Modifications
It is necessary to modify a couple of header and source files to successfully compile TSC, because development mostly takes place with all the libraries installed in the 'pi' homedirectory.

Open the 'ccd_client.h' file first, and change the INDI includes:
```
#include <libindi/indidevapi.h>
#include <libindi/indicom.h>
#include <libindi/baseclient.h>
```
Modify the 'ccd_client.cpp' file as well:
```
#include <libindi/basedevice.h>
#include <libindi/indiproperty.h>
```
Next open 'ocv_guiding.h' and change the OpenCV includes:
```
#include <opencv2/core/core.hpp>
#include <opencv2/opencv.hpp>
#include <opencv2/imgproc/imgproc.hpp>
```
The same changes have to be applied to 'mainwindow.cpp', starting in line 14:
```
#include <opencv2/core/core.hpp>
#include <opencv2/opencv.hpp>
#include <opencv2/imgproc/imgproc.hpp>
```
Finally the configuration file for the Qt Creator project - 'TwoStepperControl.pro' has to be edited:
* comment out or delete the INCLUDEPATH statements for the 'pi' user (lines 43 to 46)
* comment out or delete the Linker statements for libindi (lines 64 to 66)
* comment out or delete the INCLUDEPATH and DEPENDPATH statements for libindi (lines 68 and 69)

That's about it ... clicking the green 'Run' arrow button on the left should now result in a successful build of the application!