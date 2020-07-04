

所有队伍的可执行通过`start.sh`运行, 运行时需要指明IP, 一般本地运行默认为`127.0.0.1`即可

`./start.sh 127.0.0.1`

1. UT的代码使用了一些额外的库，运行前需要安装

### librcsc
https://github.com/mhauskn/librcsc

>The librcsc is the basic library package to develop the RoboCup Soccer Simulation client and tools.

```
git clone https://github.com/mhauskn/librcsc
cd librcsc
mkdir build && cd build
cmake .. && make -j$(nproc)
cp lib/*.so /where/ut/is/libs
```
在build/lib下有运行所需的动态库, 复制到UT的libs文件夹下即可

### LIBLINEAR
LIBLINEAR -- A Library for Large Linear Classification

```sh
wget http://www.csie.ntu.edu.tw/~cjlin/cgi-bin/liblinear.cgi?+http://www.csie.ntu.edu.tw/~cjlin/liblinear+tar.gz -O liblinear.tar.gz
tar -xzf liblinear.tar.gz
cd liblinear-*
make lib
cp liblinear.so.3 /where/ut/is/libs/liblinear.so.1
```
得到`liblinear.so.3`,改名复制到UT的libs文件夹下


### libboost
主要是动态库版本号不对应，添加软连接即可

查看当前boost版本号
```sh
ls /usr/lib/x86_64-linux-gnu/libboost_*
```
看到类似于`libboost_regex.so.1.65.1`的动态库, 代表版本号是`1.65.1`


ldd查看可执行需要的版本号

```sh
ldd utaustinvilla |grep boost
```
>libboost_system.so.1.58.0 => not found


批量创建软连接
```sh
# 创建从OLDV指向CVER的链接
CVER=1.65.1  # 当前版本号
OLDV=1.58.0  # 需要的版本号
cd /usr/lib/x86_64-linux-gnu/

for i in $(ls libboost_*.a); do 
    sudo ln -s ${i::-1}so.${CVER} ${i::-1}so.${OLDV}; 
done
```

2. FCPortugal的代码使用了lua
```sh
sudo apt install liblua5.1-0 -y
```

3. ITAndroids使用了tensorflow, 但似乎是cpu指令集版本不一致warning, 但不影响运行

    真正的问题是不能正确的将host转为IP, 因此直接传IP 127.0.0.1即可(本地运行的话)

