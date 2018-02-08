# SmartToF SDK installation and configuration in Linux
## 1. Preparation
- Support Ubuntu 14,16 of 32/64 bits
## 2. Specific steps
1. Open Terminal. Install cmake with the command
~~~C
  sudo apt-get install cmake
~~~
You do not need to install USB driver because Ubuntu has its own libusb driver

2. Test running: In the directory containing CMakeList.txt in [SDK/linux/dmcam/sample/c/](https://github.com/smarttofsdk/SDK/tree/master/linux/dmcam/samples/c), make directory "build". Open terminal to compile projects.
~~~C
  1$ cd build
  2$ cmake .. -G "Unix Makefiles"
  3$ make -j
~~~
  There will be executable files of the name beginning with corresponding sample generated in the "build" directory.