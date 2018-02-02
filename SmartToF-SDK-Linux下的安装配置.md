# SmartToF SDK Linux下的安装配置
## 1.安装配置前准备
- 支持ubuntu14、16,32位和64位
## 2.具体步骤
1. 打开终端，安装cmake，输入安装命令
~~~C
  sudo apt-get install cmake
~~~
ubuntu自带libusb驱动，无需额外安装usb驱动

2. 测试运行 在[SDK/linux/dmcam/sample/c/](https://github.com/smarttofsdk/SDK/tree/master/linux/dmcam/samples/c)文件夹下的CMakeList.txt所在目录建立文件夹build， 打开终端编译相应工程。
~~~C
  1$ cd build
  2$ cmake .. -G "Unix Makefiles"
  3$ make -j
~~~
  在build目录下有对应的sample开头的可执行文件生成。