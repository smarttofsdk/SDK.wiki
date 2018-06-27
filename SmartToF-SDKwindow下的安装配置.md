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
双击运行[SDK/Windows/drivers](https://github.com/smarttofsdk/SDK/tree/master/windows/drivers)下的install_driver.bat批处理文件，进行3D摄像模组的usb驱动安装。
* **注意**：USB驱动所在目录不要包含中文路径，否则驱动安装会不成功。
4. 测试运行
在[SDK/windows/samples/c](https://github.com/smarttofsdk/SDK/tree/master/windows/samples/c)文件夹下的CMakeList.txt 所在目录建立文件夹build,打开msys2编译相应工程。
~~~C
  1$ cd build    
  2$ cmake .. -G "Visual Studio 12 2013"   //根据安装的VS版本选择生成工程 这里是生成的vs2013
  3$ 生成工程成功后进入打开dmcam_c_samples.sln,利用vs编译生成可执行文件。
~~~
 最后运行vs编译生成的.exe文件。
