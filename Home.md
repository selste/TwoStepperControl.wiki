# TSC - an open control system for astronomical telescopes using a Raspberry Pi 3
Wolfgang Birkfellner, 2017

## Design philosophy
Two Stepper Control (TSC) is a software project for standalone control of astronomical telescopes. It is open source and I do not intend to make it an enterprise. The sourcecode is hosted under [GitHub](https://github.com/selste/TwoStepperControl). The basic design philosophy is that everything that is necessary for an amateur astronomers observing session is provided by a single hardware unit without additional cables, adapters, laptops, monitors and so on. These tasks include
* compensation of the Earth's motion using tow bipolar stepper motors
* positioning in accordance to a given set of celestial coordinates based on internal catalogues or observation lists
* parameterization of different mounts for different gears, worms and currents
* interfacing to a CCD-camera for autoguiding for guide star selection and focusing
* autoguiding using the aforementioned CCD camera
* support for a wireless handbox
* independent operation in absence of WLAN and other communication networks; this includes a temperature compensated hardware clock 
* support for DSLR timers
* sufficient power for large amateur telescopes in the 100 kg + class

While TSC should be capable of driving a telescope by itself using a miniature computer (currently a Raspberry Pi 3 Model B), it also provides interfaces to external hardware. These include
* a basic LX200 interface to communicate via the serial port or W-LAN with external planetarium programs such as Cartes du Ciel, CAA, SkyTechX or SkySafari Plus and KStars.
* a interface to the Advanced LX200 ASCOM driver - [Advanced LX 200 ASCOM driver](https://pixelstelescopes.wordpress.com/advanced-lx200/). 
* a ST4 interface for using an external autoguiding software

![](https://github.com/selste/TwoStepperControl/blob/master/Manual_Imagedata/development_stage.jpg)

Fig. 1: A very early version of TSC driving the authors 12.5" f/4 Houghton telescope. The optical tube assembly weights approximately 80 kg, and all mobile parts of the mount have a total weight of more than 350 kg. A video showing TSC moving this telescope can be found under [https://www.youtube.com/watch?v=UP_1_4hufko](https://www.youtube.com/watch?v=UP_1_4hufko).