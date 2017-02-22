Welcome to the TwoStepperControl wiki!

Two Stepper Control (TSC) is a software project for standalone control of astronomical telescopes. The basic design philosophy is that everything that is necessary for an amateur astronomers endeavours is provided by a single hardware unit. These tasks include
* compensation of the Earth's motion
* positioning in accordance to a given set of celestial coordinates based on internal catalogues or observation lists
* parametrization of different mounts for different gears, worms and currents
* interfacing to a CCD-camera for autoguiding for guide star selection and focusing
* autoguiding using the aforementioned CCD camera
* support for a wireless handbox
* sufficient power for large amateur telescopes in the 100 kg + class

While TSC should be capable of driving a telescope by itself using a miniature computer (currently a Raspberry Pi 3 Model B), it also provides interfaces to external hardware. These include
* a basic LX200 interface to communicate via the serial port with external planetarium programs such as Cartes du Ciel or CAA.
* a ST4 interface for using an external autoguiding software

To the time being, the basic hardware necessary to assemble a control unit consists of
* a Raspberry Pi 3 Model B running Raspian Jessie
* a powered USB 2 hub
* two Phidget 1067 bipolar stepper controllers. Maximum voltage for the 1067 is 30 V DC, maximum current per coil is 4 A. This provides enough torque to drive even very heavy telescopes at the cost of a rather coarse subdivision of 16 microsteps. Details on the 1067 can be found under [http://www.phidgets.com/docs/1067_User_Guide](http://www.phidgets.com/docs/1067_User_Guide)
* a sufficient power supply for the steppers (usually in the 12 V range) and a power supply capable of providing stable 5 V and at least 2 A for the Raspberry Pi 3. It makes sense to combine the power supplies, therefore a combination of a 12 V power supply in the range of 120 or more Watts (see Fig. 1)



With this setup and a WLAN-connection, it is possible to operate TSC