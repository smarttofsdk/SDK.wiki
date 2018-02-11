# SmartToF SDK windows下的安装配置
## 1.安装配置准备
- 支持windows7、10,32和64位
- 下载安装以下程序：
  - msys2:版本是msys2-i686-20161025.exe
  - python:版本是python3.4 32位
## 2.具体步骤
1. 打开msys2软件，安装gcc、gdb、make等相关包，具体命令如下
~~~C
  pacman -S msys/make
  pacman -S msys/gcc
~~~
2. 分别安装不同版本的对应包
- 若使用mingw32.exe，则分别运行
~~~C
  pacman -S mingw32/mingw-w64-i686-gcc
  pacman -S mingw32/mingw-w64-i686-gdb
  pacman -S mingw32/mingw-w64-i686-make
  pacman -S mingw32/mingw-w64-i686-cmake
~~~
- 若使用mingw64.exe，则分别运行
~~~C
  pacman -S mingw64/mingw-w64-x86_64-gcc
  pacman -S mingw64/mingw-w64-x86_64-gdb
  pacman -S mingw64/mingw-w64-x86_64-make
  pacman -S mingw64/mingw-w64-x86_64-cmake
~~~
3. 安装USB驱动
双击运行[SDK/windows/drivers/usb_driver/](https://github.com/smarttofsdk/SDK/tree/master/windows/drivers/usb_driver)下的install_driver.bat批处理文件，进行3D摄像模组的usb驱动安装。
4. 测试运行
在[SDK/windows/dmcam/samples/c](https://github.com/smarttofsdk/SDK/tree/master/windows/dmcam/samples/c)文件夹下的CMakeList.txt 所在目录建立文件夹build， 打开msys2编译相应工程。
~~~C
  1$ cd build
  2$ cmake .. -G "MSYS Makefiles"   //第一次cmake失败可以再尝试一次
  3$ make -j  //or mingw32-make
~~~
 在build目录下有相应的sample开头的.exe格式的可执行文件生成。
