##Known issues
For some cell phones (e.g. Nexus 4) it's not enough to install only one driver.
Check the list of devices and ensure that there are no devices without drives. It means
that some devices create two entries in the list.
E.g. in the Nexus4 case there was "Android Interface ..." without driver.

There is one more thing. To make libusb work we have to install WinUSB drivers for the device. Even if the system has it's own drivers.
This leads to the next situation with some devices. Before drivers update we can see the device in the explorer and e.g. upload files to the device.
But after the update we don't see the device. This can be unacceptable in some use cases.

##Tested devices
 
Devices which work via USB:
- Nexus 4
- Samsung Galaxy S4 mini
- Sony Xperia C2305
 
Devices which don't work. Win drivers were updated, but SDL doesn't register them. There is no message transfer.
- Alcatel OneTouch
- Sony Xperia C2305
 
Devices which don't work. There are no win drivers
- Acer S500

##Information regarding used library

In the posix the libusbx 1.0.16 is used in the SDL. [libusbx](http:\\libusbx.org) is the fork from the libusb(http://libusb.info/).
Currently the libusbx is completely merged into libusb. Current implementation of the usb transport requires the "hot plug" feature.
But it's missing on windows platform( [issue](https://github.com/libusb/libusb/issues/86) ).
There is a "non-official" patch in the [forked repository](https://github.com/dickens/libusbx-hp/tree/windows-hotplug-3).
This patch was applied to our version of the libusbx. The patched version is based on the more recent version, 1.0.17.