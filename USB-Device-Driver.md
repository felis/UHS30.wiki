**Introduction to USB devices**

As perceived by humans, a USB device is a piece of hardware that does useful things. 

From the USB host point of view a USB device is a piece of hardware exhibiting the following behaviour:

1. it may appear and disappear on the USB bus at any time or be already present when USB host powers on
2. when it appears, it needs to be reset. After reset, it will answer requests at address 0. At this point, certain pieces of device-specific data become available and software running on the host can determine device type 
3. if we want to communicate with the device, host needs to assign it the non-zero address and pick device configuration
4. after addressing and configuring we can start exchanging useful information with the device. The exchange is specific to the device (class).

Steps 2 and 3 are called _enumeration_.

In UHS3, enumeration is performed by USB Core component. Since different devices require different actions to be performed 

 
**Base device driver class**

The `UHS_USBInterface` class in UHS_usbhost.h file provides common interface to device drivers. Every new device must inherit from it. 

**Coding a device driver**

  