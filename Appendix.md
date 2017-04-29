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
