# SmartToF SDK installation and configuration in Windows
## Verified OS
- Windows 7,10 of 32/64 bits

## Installation
You only need to install USB driver under windows.
1. Install USB driver

  Double click to run install_driver.bat in [SDK/windows/drivers/usb_driver/](https://github.com/smarttofsdk/SDK/tree/master/windows/drivers/usb_driver) to install USB driver for 3D camera module.
* **NOTE**: the USB driver file path cannot include chinese path, otherwise the installation would failed.

2. Verify the driver

  You can find SmartToF-Ex usb device under the Windows Device Manager, and you can run SmartToFCli or SmartTofViewer under tools directory of the SDK.
