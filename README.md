# PCB 设计作品集

嘉立创 EDA 专业版 · 机器人控制、嵌入式系统与电源设计

## 双路可调电源板 · 70 × 50 mm

左侧电源输入分成上下两路，每路配有调节电位器，右侧分别引出输出端子和标明正负极的排针。四角预留安装孔，孔中心距为 66 × 46 mm。

| 嘉立创 EDA · 3D 装配视图 | 嘉立创 EDA · PCB 布局与布线 |
| :---: | :---: |
| [![蓝色电源板与两路调节电位器](dual-power-3d.png)](dual-power-3d.png) | [![双路电源板的铜箔、过孔及尺寸标注](dual-power.png)](dual-power.png) |

## 四轴飞行器控制板 · 约 53 × 62 mm

控制板采用 STM32F103C8T6 主控。顶层集中布置主控和外围电路，板边设有 PCB 天线、复位按键和状态指示灯。底层的四组电机接口分布在板身两侧，四个机臂末端各预留一个安装孔。

| 嘉立创 EDA · 3D 装配视图 | PCB 顶层 | PCB 底层 |
| :---: | :---: | :---: |
| [![飞控板正面装配与板边天线](flight-controller-3d.png)](flight-controller-3d.png) | [![顶层主控及外围电路布线](flight-controller.png)](flight-controller.png) | [![底层四组电机接口及走线](flight-controller-bottom.png)](flight-controller-bottom.png) |

## TI MSPM0G3507 电赛核心板

核心板采用 TI MSPM0G3507 单片机，主控位于板面中部，引脚通过左右两侧的双排排针连接外设。板顶集中布置 SWD 调试接口、S1 和 S2 两个按键及 LED 指示灯，便于程序下载与现场调试。底层可见晶振 Y1 和多组贴片阻容器件。

| 嘉立创 EDA · PCB 顶层 | 嘉立创 EDA · PCB 底层 |
| :---: | :---: |
| [![TI 核心板顶层的主控扇出、排针与 SWD 接口](ti-core-top.png)](ti-core-top.png) | [![TI 核心板底层的晶振与阻容布局](ti-core-bottom.png)](ti-core-bottom.png) |

## TI 四层扩展板 · 140 × 58 mm

板左侧集中布置电源输入、开关和供电电路，右侧预留核心板插座，四个按键沿右侧板边排列。扩展接口分布在上下两条长边，内层走线绕开中央安装孔，连接核心板与外围接口。

[![TI 扩展板的嘉立创 EDA 3D 装配视图](ti-expansion-3d.png)](ti-expansion-3d.png)

| PCB 顶层 | PCB 底层 |
| :---: | :---: |
| [![顶层器件布局与尺寸标注](ti-expansion-top.png)](ti-expansion-top.png) | [![底层铺铜与过孔分布](ti-expansion-bottom.png)](ti-expansion-bottom.png) |
| **内层走线（金色）** | **内层走线（绿色）** |
| [![金色内层的接口走线](ti-expansion-gold.png)](ti-expansion-gold.png) | [![绿色内层的接口走线](ti-expansion-green.png)](ti-expansion-green.png) |

## 四路舵机接口板 · 90 × 80 mm

四组电路横向并排，每路配有调节电位器、滤波电容和三针舵机接口。四个接口沿板下沿排列，与上方的调节电位器一一对应，方便接线和逐路调试。

| 嘉立创 EDA · 3D 装配视图 | 嘉立创 EDA · PCB 布局与布线 |
| :---: | :---: |
| [![四组电位器与三针舵机接口](servo-3d.png)](servo-3d.png) | [![四路舵机接口板的元件布局与走线](servo.png)](servo.png) |

## 51 单片机核心板

主控位于板面中央，P0 至 P3 端口通过上下两排排针引出。左下角预留 TX、RX 串口引脚，右侧排针提供 5 V、3.3 V 和 GND 接线点。板上配有外部晶振、复位按键和两个用户按键，便于调试串口通信和按键输入。

| 嘉立创 EDA · 3D 装配视图 | PCB 顶层 | PCB 底层 |
| :---: | :---: | :---: |
| [![51 单片机核心板的主控、晶振和排针](mcu51-3d.png)](mcu51-3d.png) | [![顶层的端口引出和按键布局](mcu51-top.png)](mcu51-top.png) | [![底层的信号走线与铺铜](mcu51-bottom.png)](mcu51-bottom.png) |

## 四口 USB 扩展坞

采用长条形 PCB，上行接口位于板顶，四个 USB-A 下行接口沿右侧板边等距排列。集线器主控位于板中部，数据线从主控成对引出，分别连接各端口。板角预留四个安装孔，方便固定到外壳。

| 嘉立创 EDA · 3D 装配视图 | 嘉立创 EDA · PCB 布局与布线 |
| :---: | :---: |
| [![四口 USB 扩展坞的接口排列与装配](usb-hub-3d.png)](usb-hub-3d.png) | [![USB 集线器主控与四路端口走线](usb-hub.png)](usb-hub.png) |

## 双摇杆无线遥控器

PCB 采用双握柄外形，左右各预留一个摇杆安装位，每侧握柄上设有四个十字排列的按键。天线接口位于板顶中央，USB 接口位于左上角，方便握持时连接线缆。

| 嘉立创 EDA · 3D 装配视图 | PCB 顶层 | PCB 底层 |
| :---: | :---: | :---: |
| [![遥控器的按键与天线接口](remote-3d.png)](remote-3d.png) | [![顶层双摇杆安装位和按键布局](remote.png)](remote.png) | [![底层走线与铺铜](remote-bottom.png)](remote-bottom.png) |

点击图片可查看原图。下方其他项目为简化布线图，青绿色和蓝色分别表示顶层与底层走线，金色表示焊盘。

## 机器人与运动控制

### ROS 2 小车底盘接口板 · 100 × 100 mm

以 STM32 核心板为中心引出串口、定时器通道和电机控制信号。RDK X3 根据 LD06 激光雷达数据完成 SLAM 建图和 Nav2 导航，通过串口向底盘发送运动指令。

<img src="ros-chassis.png" alt="底盘接口板的核心板插座与电机走线" width="480">

## 嵌入式开发与无线通信

### STM32 电赛板 · 80 × 100 mm

从中央主控向板边排针引出多组 GPIO。板上集成供电和串口通信电路，便于接入外设和调试。

<img src="stm32-contest.png" alt="电赛板的主控扇出与外设接口" width="480">

### 电机与通信接口板 · 100 × 60 mm

板上引出 A、B 两组电机控制信号，同时布置蓝牙串口、SPI 信号和降压模块接口。与 ROS 2 底盘板相比，这块板采用横向布局，连接器分布在长边附近。

[![电机控制与通信接口布局](motor-io.png)](motor-io.png)
