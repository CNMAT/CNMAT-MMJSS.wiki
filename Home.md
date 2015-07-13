CNMAT-MMJSS-2015
================

![touch code](http://t1.gstatic.com/images?q=tbn:ANd9GcQhncIUXDWl4Ic5IbrgyVnBxulNuRfDnOyvUH4_Cuvz3Vh5plxE)

---
Welcome to the 2015 edition of CNMAT's Max/MSP/Jitter Summer School.

Introduction — https://docs.cycling74.com/max7/

[Max/MSP/Jitter download v7.0.4](https://cycling74.com/downloads)

*Note:  Windows users should install _both_ the 32-bit version of Max 6 and 32-bit version of Max 7.  We cannot offer full 64-bit support at this time, although we will in the near future.

---
**For this class, we need to install some files and folders, which operate as an extension to the Max application.**

================

**Installation part 1:**

Download these zipped archives of the current materials:

[CNMAT MMJ Summer School Files (updated each day)](https://github.com/CNMAT/CNMAT-MMJSS/archive/master.zip)

[CNMAT MMJ Depot](https://github.com/CNMAT/CNMAT-MMJ-Depot/archive/master.zip)

[CNMAT odot Library Mac](https://github.com/CNMAT/CNMAT-odot/releases/download/v1.0.9rc9-mmjss2015/odot-Max-MacOSX-v1.0.9rc-mmjss2015-0-gf872be7-master.tgz) / [CNMAT odot Library Win](https://github.com/CNMAT/CNMAT-odot/releases/download/v1.0.9rc9-mmjss2015/odot-Max-Win32-v1.0.9rc-mmjss2015-0-gf872be7-master.zip)

[CNMAT Externals Mac](https://github.com/CNMAT/CNMAT-odot/releases/download/v1.0.9rc9-mmjss2015/CNMAT_Externals-Max-OSX-1.0.1-mmjss2015-2-gc4800c0-master.zip) / [CNMAT Externals Win](https://github.com/CNMAT/CNMAT-odot/releases/download/v1.0.9rc9-mmjss2015/CNMAT_Externals-Max-Win32-1.0.1-mmjss2015-2-gc4800c0-master.zip)

Double-click to unzip, and place the resultant folders in the following location(s), depending on your OS:

Mac:

    `~/Documents/Max\ 7/Packages/`

Win (please copy all packages to both folder locations):

    `C:\Users\<your username>\Documents\Max 7\Packages`

    `C:\Users\<your username>\Documents\Max\Packages`

================

**Installation part 2:**

- Launch Max application

- Go to Max -> Options -> File Preferences

- Add a search path preference for the following folder (+ button), then click on 'choose':

    Choose this folder for Mac:  `~/Documents/Max\ 7/Packages/odot/dev`    

    Choose this folder for Win Max 7:  `C:\Users\<your username>\Documents\Max 7\Packages\odot\dev`

    Choose this folder in Win Max 6:  `C:\Users\<your username>\Documents\Max\Packages\odot\dev`

- If you're having trouble, please ask one of our beloved TAs!

---

**Mac users:**

Please let your TA know if you have Unity3D game engine software installed. Unity comes with a tool that likes to alter file associations. We will be able to solve this issue without much trouble.

**Esplora Guidelines Mac**

Each day, please do the following after finding your seat and setting up:

- With Max quit, plug your Esplora device into a USB port
- Launch Max
- Find my-esplora in `Extras -> MMJSS-extras -> my-esplora`
- Mouse over the menu and wait 3 seconds 
- Choose your Esplora port
- Save patch
- Close patch

---

**Windows users:**

In addition to running 32-bit Max 7, You'll need to install 32-bit Max 6.1.10.  You can find that [here](https://cycling74.com/thanks-for-downloading-max6?filepivot_alias=win-32-epii4).

Please make sure to install Arduino environment, found [here](http://arduino.googlecode.com/files/arduino-1.0.5-r2-windows.exe)

The Max application will not always respond well to hot plugging (unplugging and re-plugging).  The easiest way to avoid this issue is to follow the Esplora guidelines below.

**Esplora Guidelines Windows**

- With Max quit, plug your Esplora device into a USB port
- Launch Max 6, and open the Max 6 server patch: `Extras -> MMJSS-extras -> o.m6_server`.
- Find my-esplora in `C:\Users\Documents\Max 7\Packages\MMJSS-master\extras\my-esplora.maxpat`, and overwrite that file with [this one](https://github.com/CNMAT/CNMAT-MMJSS/releases/download/1.0.3a/my-esplora-win.zip).

---

![touch your code](http://t1.gstatic.com/images?q=tbn:ANd9GcTjOiSBJi294xe0PDYihmHrCs8HZ6KmXNLq4iCUhdtttytdX2UZ)