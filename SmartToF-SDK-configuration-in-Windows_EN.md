# SmartToF SDK installation and configuration in Windows
## 1. Preparation
- Support Windows 7,10 of 32/64 bits
- Download and install the following prerequisites：
  - msys2: msys2-i686-20161025.exe
  - python: python3.4 32-bit
## 2. Specific steps
1. Open msys2. Install gcc, gdb, make packages with the following commands
~~~C
  pacman -S msys/make
  pacman -S msys/gcc
~~~
2. Install packages according to different versions of mingw
- If you are using mingw32.exe，then run
~~~C
  pacman -S mingw32/mingw-w64-i686-gcc
  pacman -S mingw32/mingw-w64-i686-gdb
  pacman -S mingw32/mingw-w64-i686-make
~~~
- If you are using mingw64.exe，then run
~~~C
  pacman -S mingw32/mingw-w64-x86_64-gcc
  pacman -S mingw32/mingw-w64-x86_64-gdb
  pacman -S mingw32/mingw-w64-x86_64-make
~~~
3. Install USB driver
  Double click to run install_driver.bat in [SDK/windows/drivers/usb_driver/](https://github.com/smarttofsdk/SDK/tree/master/windows/drivers/usb_driver) to install USB driver for 3D camera module.
* **NOTE**: the USB driver file path cannot include chinese path,otherwise the installation would failed.
4. Test running
  In the directory containing CMakeList.txt in [SDK/windows/dmcam/samples/c](https://github.com/smarttofsdk/SDK/tree/master/windows/dmcam/samples/c), make a new directory "build". Open msys2 to compile projects.
~~~C
  1$ cd build
  2$ cmake .. -G "MSYS Makefiles"   //You can try again if you fail for the first time
  3$ make -j  //or mingw32-make
~~~
 There will be .exe files of the name beginning with corresponding sample generated in the "build" directory.