# Build

## Environment configuration

### Common steps for Windows and Qt platforms

* Download and install [Cmake](https://cmake.org/files/v3.2/cmake-3.2.3-win32-x86.exe)<br>
Note: it will ask you about adding to the `Path` environment variable. Press `Yes`.
* Download and install [python](https://www.python.org/ftp/python/2.7.10/python-2.7.10.msi) and add it to the `Path`
environment variable
* Download and install [perl](http://www.activestate.com/activeperl/downloads/thank-you?dl=http://downloads.activestate.com/ActivePerl/releases/5.20.2.2002/ActivePerl-5.20.2.2002-MSWin32-x86-64int-299195.msi). Add it to 'Path'

### Steps for Windows platform
* Download [sqlite3 sources](https://www.sqlite.org/2015/sqlite-amalgamation-3090200.zip) and [sqlite3 binaries](https://www.sqlite.org/2015/sqlite-dll-win64-x64-3090200.zip). Extract all files to the same directory. Create new  environment variable `SQLITE_DIR` and assign path where sqlite sources and binaries were extracted to this variable.
* Install [Visual Studio 2013](https://www.microsoft.com/en-us/download/confirmation.aspx?id=44914)
* Install [Windows SDK 7.1](https://www.microsoft.com/en-us/download/details.aspx?id=8442)

### Steps for Qt platform
* Install [Visual Studio 2010](http://go.microsoft.com/?linkid=9709969)
* Then install [Visual Studio SP1](https://www.microsoft.com/en-us/download/confirmation.aspx?id=23691)
* Install [Qt framework](http://download.qt.io/official_releases/online_installers/qt-unified-windows-x86-online.exe) Create new environment variable called `QT_HOME_DIR` and assign your qt install dir to this variable. I.e `set QT_HOME_DIR=C:\Qt`

### Not required steps
* Download and install [Doxygen] (http://sourceforge.net/projects/doxygen/files/latest/download) and add it to `Path` envronment variable

## Build

### Common steps for Windows and Qt platforms

* Clone [SDL] repository (https://github.com/LuxoftSDL/sdl_core_winport.git)

### Steps for Windows platform

* Go to directory with cloned repository
* Run prop2013x64.cmd to generate solution for Visual Studio 2013
* After scrip execution finish, go to build directory which is located one directory upper and open smartDeviceLinkCore.sln file using Visual Studio 2013
* Set smartDeviceLink project as a startup and pres `ctrl+alt+F7` to run solution building process
* After building done the executable file will be located in `%BUILD_DIR%\src\appMain\Debug|Release\`

### Steps for Qt platform

By default "Debug" build is used. To build the "Release" add the cmake "-DCMAKE_BUILD_TYPE=Release" parameter to the cmake arguments in the Qt Creator.

* *TODO: finish*

# Run

## Common steps for Windows and Qt platforms

* Clone [Web HMI] (https://github.com/LuxoftSDL/sdl_hmi.git)
* Open `index.html` from Web HMI repository using Google Chrome browser

## Steps for Windows platform

* Usb driver instalation:
    * Download [Usb driver installer](http://zadig.akeo.ie/downloads/zadig_2.1.2.exe)
    * Run it and check Options -> List all devices
    * Connect the cell phone to the PС with the USB cable
    * In the list choose your cell phone
    * Pick the WinUSB (v6.1.7600.16385) driver for the cell phone. If there was some driver already (field Driver is not empty), then reinstall it. _Note_: For some cell phones (e.g. Nexus 4) it's not enough to install only one driver. Check the list of devises and ensure that there are no devices without drives. In the Nexus4 case there was "Android Interface ..."
* Download and install [Visual C++ 2013 Redistributable] (https://www.microsoft.com/en-us/download/details.aspx?id=40784) in case it has not been instaled during previous steps
* Run smartDeviceLink.exe file

## Steps for Qt platform

* Download and install [Visual C++ 2010 Redistributable] (https://www.microsoft.com/en-us/download/details.aspx?id=5555) in case it has not been instaled during previous steps
* Run smartDeviceLink.exe file