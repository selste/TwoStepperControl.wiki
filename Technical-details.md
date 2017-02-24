# Technical details

Using the Phidget 1067 boards, TSC can operate two bipolar stepper motors independently with an operating voltage of up to 30 V DC and a maximum coil current of 4 A. Microstepping mode is limited to 1/16 step using this controller. Independent controller boards are necessary as a Raspberry Pi does not feature a real-time operating system, therefore it cannot provide switching pulses to the driver of a stepper. Rather than that, the driver boards are connected via a serial connection (in the case of the Phidget 1067, this is USB 2.0), and basic parameters - the number of steps, the acceleration and the final velocity of the rotation motion - are provided to a separate microcontroller on board of the Phidget 1067.

However, the usage of other stepper controller boards is feasible; a particularly interesting system is based on the STMicro L6470 dSPIN controller, for instance available from [SparkFun](https://www.sparkfun.com/products/13752) - it provides only 3A current but can provide microstepping down to 1/128 step, and it communicates via SPI, a serial protocol also available on the Raspberry Pi.

The development environment used is Qt 5.3.2 using C++ and the Qt-Creator IDE. Further functionality is provided by the libphidget 2.1.8 for controlling the Phidget 1067 boards, [INDI 1.2.0](http://indilib.org/about.html) for interfacing to a guide camera and OpenCV 2 for basic image processing in autoguiding. 

