# SmartToF SDK installation and configuration in Windows
## 1. Preparation
- Support Windows 7,10 of 32/64 bits
- Download and install the following prerequisites：
  - cmake:Download the right version that fits for your system (See [Web Link](https://cmake.org/))
  - python: python3.4 32-bit
## 2. Specific steps
1. Open the command line tool and enter the following commands
~~~C
  cmake --version
~~~
if the command line tool show the right version you just installed,go to the next step,otherwise you should add the cmake into system environment variable.
2. Install USB driver
  Double click to run install_driver.bat in [SDK/windows/drivers/usb_driver/](https://github.com/smarttofsdk/SDK/tree/master/windows/drivers/usb_driver) to install USB driver for 3D camera module.
* **NOTE**: the USB driver file path cannot include chinese path,otherwise the installation would failed.
3. Test running
  In the directory containing CMakeList.txt in [SDK/windows/dmcam/samples/c](https://github.com/smarttofsdk/SDK/tree/master/windows/dmcam/samples/c), make a new directory "build". Open command line tool to compile projects.
~~~C
  1$ cd build
  2$ cmake .. -G "MSYS Makefiles"   //You can try again if you fail for the first time
  3$ make -j  //or mingw32-make
~~~
 There will be .exe files of the name beginning with corresponding sample generated in the "build" directory.
