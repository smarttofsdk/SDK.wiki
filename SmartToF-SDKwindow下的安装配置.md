# SmartToF SDK windows下的安装配置

## 1.使用前准备
- 装有windows的PC,支持windows7、10,32和64位
- 下载Smarttof SDK,([网址链接](https://github.com/smarttofsdk/SDK/releases))
- 安装模组USB驱动，双击运行[SDK/Windows/drivers](https://github.com/smarttofsdk/SDK/tree/master/windows/drivers)下的install_driver.bat批处理文件，进行模组设备的USB驱动安装。
* **注意**：USB驱动所在目录不要包含中文路径，否则驱动安装会不成功。

- 下载安装以下程序：
  - cmake:根据自己系统下载对应安装包，[官网链接](https://cmake.org/download/)。
  - python:版本是python3.4 32位

## 2.模组工具使用
SDK中包含SmartTOFViewer图像显示工具和dmcam-cli命令行工具，使用Smarttofviewer可以作为初步评估模组图像使用，并且包括点云显示，双击.exe文件可以运行。dmcam-cli命令行工具可以进行模组信息打印、采集数据、升级等，具体可以参考[SmartTof_Cli说明文档.pdf](https://github.com/smarttofsdk/SDK/blob/master/doc/SmartTof_Cli%E8%AF%B4%E6%98%8E%E6%96%87%E6%A1%A3.pdf)
## 3.SDK样例使用

SDK中包含C、C++、python等样例，如果要进行样例测试，需要安装相应的开发工具。

- 开发工具准备
  - cmake:根据自己系统下载对应安装包，[官网链接](https://cmake.org/download/)。
  - python：支持python2.7、python3.4、python3.5、python3.6， 32位和64位。
- 开发环境验证
打开cmd命令行工具，输入以下命令
~~~C
cmake --version
~~~
如果能正常显示安装的cmake版本号则安装成功，如果没有正常显示安装的版本号，则需要将    cmake添加到系统环境变量中。
- C样例测试运行
在[SDK/windows/samples/c](https://github.com/smarttofsdk/SDK/tree/master/windows/samples/c)文件夹下的CMakeList.txt 所在目录建立文件夹build,打开命令行工具，进入到CMakeList.txt所在目录编译相应工程。
~~~C
  1$ cd build    
  2$ cmake .. -G "Visual Studio 12 2013"   //根据安装的VS版本选择生成工程 这里是生成的vs2013
  3$ 生成工程成功后进入打开dmcam_c_samples.sln,利用vs编译生成可执行文件。
~~~
 最后运行vs编译生成的.exe文件。
