# SmartToF SDK windows下的安装配置
## 1.安装配置准备
- 支持windows7、10,32和64位
- 下载安装以下程序：
  - cmake:根据自己系统下载对应安装包，[官网链接](https://cmake.org/download/)。
  - python:版本是python3.4 32位
## 2.具体步骤
1. 打开cmd命令行工具，输入以下命令
~~~C
cmake --version
~~~
如果能正常显示安装的cmake版本号则安装成功，如果没有正常显示安装的版本号，则需要将cmake添加到系统环境变量中。
2. 安装USB驱动
双击运行[SDK/Windows/drivers](https://github.com/smarttofsdk/SDK/tree/master/windows/drivers)下的install_driver.bat批处理文件，进行3D摄像模组的usb驱动安装。
* **注意**：USB驱动所在目录不要包含中文路径，否则驱动安装会不成功。
3. 测试运行
在[SDK/windows/samples/c](https://github.com/smarttofsdk/SDK/tree/master/windows/samples/c)文件夹下的CMakeList.txt 所在目录建立文件夹build,打开命令行工具，进入到CMakeList.txt所在目录编译相应工程。
~~~C
  1$ cd build    
  2$ cmake .. -G "Visual Studio 12 2013"   //根据安装的VS版本选择生成工程 这里是生成的vs2013
  3$ 生成工程成功后进入打开dmcam_c_samples.sln,利用vs编译生成可执行文件。
~~~
 最后运行vs编译生成的.exe文件。
