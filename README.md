![语言](https://img.shields.io/badge/语言-verilog_(IEEE1364_2001)-9A90FD.svg) ![部署](https://img.shields.io/badge/部署-Gowin_V1.9-FF1010.svg)

| [中文](#cn)  |  [English](#en)

<span id="cn">国产高云FPGA实现MIPI视频解码转HDMI输出，基于OV5647摄像头，提供Gowin工程源码和技术支持</span>
===========================

# 1、前言

国产FPGA现状：

“苟利国家生死以，岂因祸福避趋之！”大洋彼岸的我优秀地下档员，敏锐地洞察到祖国的短板在于先进制程半导体的制造领域，于是本着为中华民族伟大复兴的中国梦贡献绵薄之力的初心，懂先生站在高略高度和长远角度谋划，宁愿背当代一世之骂名也要为祖国千秋万世谋，2018年7月，懂先生正式打响毛衣战，随后又使出恰勃纸战术，旨在为祖国先进制程半导体领域做出自主可控的战略推动；

2019年初我刚出道时，还是Xilinx遥遥领先的时代(现在貌似也是)，那时的国产FPGA还处于黑铁段位；

然而才短短7年，如今的国产FPGA属于百家争鸣、百花齐放、八仙过海、神仙打架、方兴未艾、得陇望蜀、友商都是XX的喜极而泣之局面，此情此景，不得不吟唱老人家的诗句：魏武挥鞭，东临碣石有遗篇，萧瑟秋风今又是，换了人间。



目前对于国产FPGA优势有以下几点： 1：性价比高，与同级别国外大厂芯片相比，价格相差几倍甚至十几倍；

2：自主可控，国产FPGA拥有完整自主知识产权的产业链，从芯片到相关EDA工具；

3：响应迅速，FAE技术支持比较到位，及时解决开发过程中遇到的问题，毕竟中文数据手册；

4：采购方便，产业链自主可控，采购便捷；

FPGA实现MIPI视频解码现状：

MIPI视频解码分为D-PHY和CSI-2两大部分，其中D-PHY属于物理层，依托硬件，灵活性不高，方案不多；

CSI-2属于协议层，依托代码，灵活性很高，方案很多；

所以只要实现了D-PHY，MIPI-CSI解码其实就很灵活了；

第一种D-PHY方案是使用FPGA内部资源，目前FPGA内部继承了硬核MIPI D-PHY的可选方案还是很丰富，国产的高云、安路、易灵思等都有，Xilinx则只有UltraScale+高端系列FPGA才有，该方案优点是设计简单，缺点是硬件成本较高；

第二种是使用专用的D-PHY芯片，比如MC20901，该方案优点是设计简单，缺点是硬件成本较高；

第三种是使用权电阻网络实现D-PHY功能，该方案是Xilinx官方推荐的一种简单、低速的D-PHY方案，通常用于测试，该方案优点是电路简单，硬件成本低，缺点是性能适中，无法用于高端场景；

然后D-PHY信号进入FPGA内部的MIPI CSI-2 RX IP实现CSI功能，即实现MIPI视频解码，另外，也可以使用自己写的CSI模块实现CSI功能；

本设计使用国产高云系列FPGA，所以无需考虑D-PHY部分；

## 工程概述

本设计使用国产高云GW5A-LV25UG324ES型号的FPGA做MIPI视频解码转HDMI输出系统；

输入视频源为OV5647摄像头，FPGA首先使用纯verilog代码是实现的OV5647配置模块对OV5647摄像头做i2c配置，将其配置为MIPI 2 Lane的、RAW8颜色格式的、分辨率为1920x1080@30Hz的状态输出；

然后MIPI视频送入高云官方提供的MIPI-DPHY硬核IP实现DPHY功能，分离出LP和HS电路以及控制信号；

然后DPHY视频送入高云官方提供的MIPI-CSI2-RX硬核IP实现MIPI视频协议层解码功能，解出有效视频数据和控制数据；

然后解码视频送入高云官方提供的MIPI-Byte-To-Pixel-Converter硬核IP实现视频格式转换功能，将解码视频数据包转换成标准像素格式数据，并从同步短包中恢复视频同步信号；

然后视频送入纯verilog实现的Bayer转RGB模块实现颜色空间转换，将RAW8图像转换为RGB888图像；

然后视频送入高云官方提供的Video-Frame-Buffer硬核IP实现视频缓存功能，本设计使用3帧缓存；

然后使用纯verilog实现Native视频时序生成模块控制视频从DDR3中读出，并做输出视频同步；

然后同步视频送入高云官方提供的DVI-TX硬核IP实现视频接口转换功能，将RGB888视频流编码为HDMI差分视频流输出；

最后使用HDMI显示器显示即可；

针对市场主流需求，本设计提供1套PDS工程源码，具体如下： 现对上述1套工程源码做如下解释，方便读者理解：

![](https://i-blog.csdnimg.cn/direct/9a8795c666e24e13a11697df5ae8bda3.png)

### 工程源码1

开发板FPGA型号为高云GW5A-LV25UG324ES；

输入视频源为OV5647摄像头，FPGA首先使用纯verilog代码是实现的OV5647配置模块对OV5647摄像头做i2c配置，将其配置为MIPI 2 Lane的、RAW8颜色格式的、分辨率为1920x1080@30Hz的状态输出；

然后MIPI视频送入高云官方提供的MIPI-DPHY硬核IP实现DPHY功能，分离出LP和HS电路以及控制信号；

然后DPHY视频送入高云官方提供的MIPI-CSI2-RX硬核IP实现MIPI视频协议层解码功能，解出有效视频数据和控制数据；

然后解码视频送入高云官方提供的MIPI-Byte-To-Pixel-Converter硬核IP实现视频格式转换功能，将解码视频数据包转换成标准像素格式数据，并从同步短包中恢复视频同步信号；

然后视频送入纯verilog实现的Bayer转RGB模块实现颜色空间转换，将RAW8图像转换为RGB888图像；

然后视频送入高云官方提供的Video-Frame-Buffer硬核IP实现视频缓存功能，本设计使用3帧缓存；

然后使用纯verilog实现Native视频时序生成模块控制视频从DDR3中读出，并做输出视频同步；

然后同步视频送入高云官方提供的DVI-TX硬核IP实现视频接口转换功能，将RGB888视频流编码为HDMI差分视频流输出，输出分辨率为1920x1080@60Hz；

最后使用HDMI显示器显示即可；

本工程适用于国产高云FPGA实现MIPI视频解码转HDMI应用；

本文详细描述了国产高云FPGA图像视频采集系统的设计方案，工程代码可综合编译上板调试，可直接项目移植，适用于在校学生、研究生项目开发，也适用于在职工程师做学习提升，可应用于医疗、军工等行业的高速接口或图像处理领域；

提供完整的、跑通的工程源码和技术支持；

工程源码和技术支持的获取方式放在了文章末尾，请耐心看到最后；

## 免责声明

本工程及其源码即有自己写的一部分，也有网络公开渠道获取的一部分(包括CSDN、Xilinx官网、Altera官网以及其他开源免费获取渠道等等)，若大佬们觉得有所冒犯，请私信批评教育；

部分模块源码转载自上述网络，版权归原作者所有，如有侵权请联系我们删除；

基于此，本工程及其源码仅限于读者或粉丝个人学习和研究，禁止用于商业用途，若由于读者或粉丝自身原因用于商业用途所导致的法律问题，与本博客及博主无关，请谨慎使用。



# 2、相关方案推荐

## 我已有的所有工程源码总目录----方便你快速找到自己喜欢的项目

其实一直有朋友反馈，说我的博客文章太多了，乱花渐欲迷人，自己看得一头雾水，不方便快速定位找到自己想要的项目，所以本博文置顶，列出我目前已有的所有项目，并给出总目录，每个项目的文章链接，当然，本博文实时更新。



以下是博客地址： 点击直接前往

## 国产高云FPGA基础教程

高云FPGA开发软件Gowin的下载、安装、Licence共享，工程搭建、代码添加、综合、编译、下载、各种IP的调用、配置、使用等基础操作，是做高云FPGA开发的基本功，当然，如果你已是有经验的工程师，则可以省略这一步，为此，我专门开设了专栏，详细讲述国产高云FPGA基础教程，甚至可以说是保姆级的教程，专栏地址如下： 点击直接前往

## 国产高云FPGA相关方案推荐

鉴于国产高云FPGA的优异表现和市场需求，我专门开设了一个人国产高云FPGA专栏，里面收录了基于国产高云FPGA的图像处理、UDP网络通信、GT高速接口、PCIE等博客，感兴趣的可以去看看，博客地址：点击直接前往

## 我这里已有的 MIPI 编解码方案

我这里目前已有丰富的基于FPGA的MIPI编解码方案，主要是MIPI解码的，既有纯vhdl实现的MIPI解码，也有调用Xilinx官方IP实现的MIPI解码，既有2line的MIPI解码，也有4line的MIPI解码，既有4K分辨率的MIPI解码，也有小到720P分辨率的MIPI解码，既有基于Xilinx平台FPGA的MIPI解码也有基于Altera平台FPGA的MIPI解码，还有基于Lattice平台FPGA的MIPI解码，后续还将继续推出更过国产FPGA的MIPI解码方案，毕竟目前国产化方案才是未来主流，后续也将推出更多MIPI编码的DSI方案，努力将FPGA的MIPI编解码方案做成白菜价。



基于此，我专门建了一个MIPI编解码的专栏，并将MIPI编解码的博客都放到了专栏里整理，对FPGA编解码MIPI有项目需求或学习兴趣的兄弟可以去我的专栏看看，专栏地址如下： 点击直接前往专栏

# 3、设计思路框架

## 工程设计原理框图

工程设计原理框图如下：

![](https://i-blog.csdnimg.cn/direct/29e6bd6115cc4580ae424eebe9665eaa.png)

## OV5647摄像头及其配置

视频输入源为OV5647 MIPI摄像头，FPGA首先使用纯verilog代码是实现的OV5647配置模块对OV5647摄像头做i2c配置，将其配置为MIPI 2 Lane的、RAW8颜色格式的、分辨率为1920x1080@30Hz的状态输出；

OV5647摄像头如下： OV5647配置模块代码如下：

![](https://i-blog.csdnimg.cn/direct/f4cbca1b34d14dedb21670e681123ce1.jpeg)

![](https://i-blog.csdnimg.cn/direct/c005dd4d34df4d61bef63ce7450cb090.png)

## MIPI-DPHY

使用高云官方提供的MIPI-DPHY硬核IP实现DPHY功能，分离出LP和HS电路以及控制信号；

MIPI-DPHY硬核IP配置如下： 工程中IP核例化如下：

![](https://i-blog.csdnimg.cn/direct/01747d08ae4e4b1d879d464fdc1b08ad.png)

![](https://i-blog.csdnimg.cn/direct/d5a386bd3f804066b9806fc90c95304d.png)

## MIPI-CSI2-RX

DPHY视频送入高云官方提供的MIPI-CSI2-RX硬核IP实现MIPI视频协议层解码功能，解出有效视频数据和控制数据；

MIPI-CSI2-RX硬核IP配置如下： 工程中IP核例化如下：

![](https://i-blog.csdnimg.cn/direct/064d158781e744b2babf4e462a9364b9.png)

![](https://i-blog.csdnimg.cn/direct/d56eae8d863943ccaf92faca788f4a9b.png)

## 视频格式转换

然后解码视频送入高云官方提供的MIPI-Byte-To-Pixel-Converter硬核IP实现视频格式转换功能，将解码视频数据包转换成标准像素格式数据，并从同步短包中恢复视频同步信号；

MIPI-Byte-To-Pixel-Converter硬核IP配置如下： 工程中IP核例化如下：

![](https://i-blog.csdnimg.cn/direct/0a9f15352fbf48fcbfb7f6874a31c20e.png)

![](https://i-blog.csdnimg.cn/direct/53db9034dba245ef8571b2505870ea50.png)

## Bayer转RGB

然后视频送入纯verilog实现的Bayer转RGB模块实现颜色空间转换，将RAW8图像转换为RGB888图像；

代码如下：

![](https://i-blog.csdnimg.cn/direct/9496afab7bd94fc3aa33c14a31442901.png)

## Video Frame Buffer 图像缓存

调用高云官方的Video Frame Buffer IP核将视频送到外接DDR3中做三帧缓存；

该部分是图像采集显示系统的重点，如果是其他FPGA，则需要写一大堆代码才能实现，花费时间和精力很多，但高云FPGA通过集成硬核IP轻松实现了该功能，即Video Frame Buffer IP核；

IP使用非常简单，配置如下： 工程中IP核例化如下：

![](https://i-blog.csdnimg.cn/direct/b56db61833964d25abb40d8bb1077c61.png)

![](https://i-blog.csdnimg.cn/direct/56d2cdbbd08d425192f1e4e21f5cff72.png)

## DDR3 控制器

调用高云官方的DDR3 Memory Interface IP核实现图像数据到DDR3颗粒的搬运工作，类似于Xilinx的MIG；

DDR3 Memory Interface IP配置如下： 工程中IP核例化如下：

![](https://i-blog.csdnimg.cn/direct/c66b2fca17c849c190b22797fa025efd.png)

![](https://i-blog.csdnimg.cn/direct/007f851d15f14a78945db9b45811a6ad.png)

## HDMI输出架构

然后使用纯verilog实现Native视频时序生成模块控制视频从DDR3中读出，并做输出视频同步；

然后同步视频送入高云官方提供的DVI-TX硬核IP实现视频接口转换功能，将RGB888视频流编码为HDMI差分视频流输出；

最后使用HDMI显示器显示即可；

DVI-TX硬核IP配置如下： HDMI输出架构代码如下：

![](https://i-blog.csdnimg.cn/direct/12a320c53ca84951a11418e821386e69.png)

![](https://i-blog.csdnimg.cn/direct/d183d048fdf343cf886a76fc735066ef.png)

## 工程源码架构

工程源码架构如下： 我发布的工程源码均已编译通过，如下：

![](https://i-blog.csdnimg.cn/direct/ca92479c7d7b4b95bfedeeda8818cea4.png)

![](https://i-blog.csdnimg.cn/blog_migrate/bc6464c6ec4be5c3d2c5efad64d158ee.png)

# 4、Gowin工程源码1详解：OV5647 MIPI转HDMI

开发板FPGA型号：国产高云–GW5A-LV25UG324ES；

开发环境：Gowin-V1.9；

输入：OV5647摄像头；

MIPI-2 Lane；

RAW8色域；

分辨率1920x1080@30Hz；

输出：HDMI，逻辑编码；

分辨率1920x1080@60Hz；

MIPI-DPHY方案：高云官方硬核IP方案；

MIPI-CSI2-RX方案：高云官方硬核IP方案；

图像缓存方案：高云官方硬核IP方案，3帧缓存；

工程源码架构请参考前面第3章节中的《工程源码架构》小节；

工程作用：此工程目的是让读者掌握紫光同创FPGA实现MIPI视频解码转HDMI输出的设计能力，以便能够移植和设计自己的项目；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/direct/a44b6d9d9fe247928476eda8050034d2.png)

# 5、上板调试验证并演示

## 准备工作

你需要有以下装备才能移植并测试该工程代码： 1：FPGA开发板；

2：OV5647摄像头；

3：HDMI传输线；

4：HDMI显示，要求分辨率支持1920x1080；

开发板连接如下：

![](https://i-blog.csdnimg.cn/direct/2aec6028c0034f359089b5031353794a.jpeg)

## 国产高云FPGA实现MIPI视频解码转HDMI输出演示

国产高云FPGA实现MIPI视频解码转HDMI输出演示如下：

[点击前往观看](https://live.csdn.net/v/embed/471679)

# 6、工程源码

工程代码如下：

![](https://i-blog.csdnimg.cn/direct/fe5666b90b664f2287f262dea544a944.png)

# 8、工程代码获取
代码太大，无法邮箱发送，以百度网盘链接方式发送；

网盘资料如下：

![](https://i-blog.csdnimg.cn/direct/5416e633520140499b6bdbe94313df1f.png)

工程代码可直接到阿里巴巴旗下的淘宝购买；

购买链接如下：

[点击前往购买](https://item.taobao.com/item.htm?ft=t&id=928511665401)

# 相关链接
我已有的所有FPGA工程源码总目录----方便你快速找到自己喜欢的项目：

https://blog.csdn.net/qq_41667729/article/details/136248861

我的淘宝（阿里巴巴集团）店铺：

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361

<span id="en">Domestic Gowin FPGA Implementation of MIPI Video Decoding to HDMI Output, Based on OV5647 Camera, with Gowin Project Source Code and Technical Support</span>
===========================

# 1. Background
## Current State of Domestic FPGA

The bottleneck of the motherland lies in the manufacturing of advanced-process semiconductors. In July 2018, the trade war formally began, aiming to make strategic promotion of independent and controllable domestic semiconductors;

In early 2019, when I first started, Xilinx was still far ahead (and it still is now). At that time, domestic FPGAs were still at a very early stage;

However, in just 7 years, domestic FPGAs have now entered a period of flourishing development, with many manufacturers competing;

## Current State of MIPI Video Decoding on FPGAs

MIPI video decoding consists of two major parts: D-PHY and CSI-2. D-PHY belongs to the physical layer, relying on hardware, with low flexibility and few solutions;

CSI-2 belongs to the protocol layer, relying on code, with high flexibility and many solutions;

So as long as D-PHY is implemented, MIPI-CSI decoding is actually very flexible;

## Project Overview

![Overview of the project source release](./figures/fig01_project_list_EN.png)

This design uses a domestic Gowin GW5A-LV25UG324ES FPGA to build a MIPI video decoding to HDMI output system;

The input video source is the OV5647 camera. The FPGA first uses an OV5647 configuration module implemented in pure Verilog code to perform I2C configuration on the OV5647 camera;

Then the MIPI video enters the Gowin official MIPI-DPHY hard core IP to implement the D-PHY function;

Then the decoded video enters the Gowin official MIPI-Byte-To-Pixel-Converter hard core IP for video format conversion;

Then the video enters the pure Verilog Bayer-to-RGB module for color space conversion;

Then the video enters the Gowin official Video-Frame-Buffer hard core IP for video buffering, with 3-frame buffering used in this design;

Then a pure Verilog Native video timing generation module controls reading the video from DDR3 and performs output video synchronization;

Then the synchronized video enters the Gowin official DVI-TX hard core IP for video interface conversion;

Finally, an HDMI monitor displays the result;

This project source code can be synthesized and compiled, and can be ported to other projects directly. It is suitable for undergraduate and postgraduate project work, as well as for practicing engineers to learn and improve;

It can be applied to digital imaging and image transmission in the medical, defense and other industries;

## Disclaimer

This project and its source code contain both parts written by myself and parts obtained from public channels (including CSDN, Xilinx official website, Altera official website and other open-source free channels, etc.).

# 2. Related Solutions

## Complete Index of All My Project Sources

https://blog.csdn.net/qq_41667729/article/details/136248861

## Gowin FPGA Basic Tutorials

## Related Gowin FPGA Solutions

## MIPI Encode/Decode Solutions I Already Have

# 3. Design Approach and Framework

## Engineering Block Diagram

![Design block diagram](./figures/fig02_block_diagram_EN.png)

## OV5647 Camera and Its Configuration

The OV5647 camera is configured via I2C by a pure Verilog OV5647 configuration module;

![OV5647 configuration](https://i-blog.csdnimg.cn/direct/f4cbca1b34d14dedb21670e681123ce1.jpeg)

## MIPI-DPHY

The MIPI-DPHY function is implemented by the Gowin official MIPI_DPHY hard core IP;

![MIPI DPHY](https://i-blog.csdnimg.cn/direct/01747d08ae4e4b1d879d464fdc1b08ad.png)

## MIPI-CSI2-RX

The MIPI-CSI2-RX function is implemented by the Gowin official MIPI_CSI2_RX hard core IP;

## Video Format Conversion

The decoded video enters the Gowin official MIPI-Byte-To-Pixel-Converter hard core IP for video format conversion;

## Bayer to RGB

The video enters the pure Verilog Bayer-to-RGB module for color space conversion;

## Video Frame Buffer

The video enters the Gowin official Video-Frame-Buffer hard core IP for video buffering;

## DDR3 Controller

The DDR3 controller is implemented by the Gowin official DDR3 Memory Interface hard core IP;

## HDMI Output Architecture

The synchronized video enters the Gowin official DVI-TX hard core IP for video interface conversion;

## Project Source Architecture

![Project source architecture](https://i-blog.csdnimg.cn/direct/ca92479c7d7b4b95bfedeeda8818cea4.png)

# 4. Gowin Project 1: OV5647 MIPI to HDMI

## Design Overview

This project uses the Gowin GW5A-LV25UG324ES FPGA, with the OV5647 camera as the input video source;

## Project Structure

![Project structure](https://i-blog.csdnimg.cn/direct/a44b6d9d9fe247928476eda8050034d2.png)

## Key Modules

The key modules include the OV5647 configuration module, MIPI DPHY, MIPI CSI2 RX, MIPI Byte To Pixel Converter, Bayer to RGB, Video Frame Buffer, DDR3 controller and DVI-TX;

# 5. On-Board Debug and Demonstration

## Preparation

Hardware required: 1. FPGA development board; 2. OV5647 camera; 3. HDMI cable; 4. HDMI monitor supporting 1920x1080;

## Gowin FPGA MIPI Video Decoding to HDMI Output Demo

The demonstration of domestic Gowin FPGA MIPI video decoding to HDMI output is as follows:

[Watch the video](https://live.csdn.net/v/embed/471679)

# 6. Project Source

The project source code is as follows:

# 8. Obtaining the Project Source

The source package is too large for e-mail delivery and is distributed via a Baidu Netdisk link;

Package contents:

![Baidu Netdisk package contents](https://i-blog.csdnimg.cn/direct/5416e633520140499b6bdbe94313df1f.png)

The project source can be purchased directly on Taobao (Alibaba Group);

Purchase link:

[Go to the purchase page](https://item.taobao.com/item.htm?ft=t&id=928511665401)

# Related Links

Master index of all my FPGA project sources -- find the project you want quickly:

https://blog.csdn.net/qq_41667729/article/details/136248861

My Taobao (Alibaba Group) storefront:

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361
