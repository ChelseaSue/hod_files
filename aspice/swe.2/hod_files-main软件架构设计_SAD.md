# hod_files-main软件架构设计 软件架构设计规格说明书

# 1 引言Introduction

## 1.1 文档范围Document Scope

本文档是 HOD Phoenix 项目（项目标识符 500283-A2608A）的软件架构设计文档，适用于 HOD 离手检测控制器的应用程序和引导程序。

本文档包含以下内容：

- 软件实时约束：从软件需求、硬件、安全需求和外购组件中提取的初始化、输入、输出、通信、诊断和资源约束；
- 实时分析：实时约束与进程的对应关系、运行模式、功能模式和共享资源；
- 实时架构：任务、中断、调度和共享资源保护；
- 静态架构：分层、组件定义、接口和子系统；
- 内存、鲁棒性和安全机制设计；
- 组件描述和各功能的动态时序；
- 软件需求到组件的分配。

各组件的内部设计在软件详细设计文档中完成。

## 1.2 目的和目标Goals and Objectives

HOD 控制器安装在方向盘内，检测驾驶员是否手握方向盘，并实现方向盘加热、左右开关（SWC）信号采集和背光调节。软件的目标如下：

- 在加热和感应共用 MAT 的条件下，以 200 ms 分时周期完成离手检测和加热；
- 通过 CAN FD 与整车交互，通过 UART 与左右 SWC 模块交互；
- 在电源、感应、加热、SWC 和 MCU 故障时进入安全状态，并向整车报告故障；
- 满足离手检测和 SWC 相关功能 ASIL B 的安全需求；
- 支持 UDS 诊断和基于 CAN 的软件刷写；
- 软件资源使用率不超过 80%，CPU 负载不超过 60%。

## 1.3 设计方法和标准Design Methodology and Standards

软件架构采用分层和组件化方法设计，静态结构用分层图和组件表描述，动态行为用状态机和时序图描述，备选方案用 Pugh 矩阵评估。

| # | 文档Document Name | 参考文献Reference | 版本Version |
|---|---|---|---|
| 1 | Automotive SPICE 过程评估模型（SWE.2 软件架构设计） | VDA QMC | 3.1 |
| 2 | 道路车辆功能安全 第 6 部分：软件层面产品开发 | ISO 26262-6 | 2018 |
| 3 | 道路车辆 控制器局域网（CAN）第 1 部分：数据链路层和物理信令 | ISO 11898-1 | 2015 |
| 4 | 道路车辆 统一诊断服务（UDS）第 1 部分：应用层 | ISO 14229-1 | 2020 |
| 5 | 道路车辆 基于控制器局域网的诊断通信 第 2 部分：传输层和网络层服务 | ISO 15765-2 | 2016 |
| 6 | AUTOSAR CAN Network Management 规范（仅用于网络管理协议） | AUTOSAR SWS CanNm | 4.2.2 |

## 1.4 参考文档Reference Documents

| # | 文档Document Name | 参考文献Reference | 版本Version |
|---|---|---|---|
| 1 | hod_files-main 软件需求规格说明书 | hod_files-main软件需求设计_SRS | V0.15 |
| 2 | HOD 软硬件接口文档 | R&D-406-Cetus-HOD HSI Document | V2.1 |
| 3 | HOD Phoenix 原理图 | HOD_Phoenix | V1.0 |
| 4 | HOD Phoenix 硬件框图 | HOD_Phoenix_硬件框图 | V1.0 |
| 5 | 整车 CAN FD 通信矩阵 | NT3_NIO_CANFD_info_Internal | V3.6.0 |
| 6 | SWC UART 信号矩阵表 | Cetus_SWC-UART信号矩阵表 | V1.13 |
| 7 | HOD 功能安全需求 | Pisces_HOD_FSR | V1.0 |
| 8 | HOD 技术安全需求与技术安全方案 | HOD_NIO_Pisces_TSR&TSC | V1.0 |
| 9 | HOD 技术安全需求与安全机制表 | HOD_NIO_Pisces_TSR&SM | V1.0 |
| 10 | MCU 芯片规格书 | 曦华芯片规格书（CVM012x） | 【TBD-待补充：芯片规格书版本号】 |
| 11 | MCU 安全手册 | 安全手册（NEMO） | V0.10 |

# 2 术语和缩写Terms and Abbreviations

| 缩写Abbreviation | 描述Description |
|---|---|
| ADC | 模数转换器 |
| AoU | 安全手册中的使用假设 |
| ASIL | 汽车安全完整性等级 |
| C1、C4 等 | HOD 控制器连接器引脚号 |
| CMU | 时钟监控单元 |
| COTS | 外购组件 |
| DFlash / PFlash | 数据 Flash / 程序 Flash |
| DID / RID | 诊断数据标识符 / 诊断例程标识符 |
| DTC | 诊断故障码 |
| E2E | 端到端保护 |
| ECC | 错误检测与纠正码 |
| ERM | 存储器错误报告模块 |
| FDTI | 故障检测时间 |
| FHU | 故障汇集单元 |
| FRTI | 故障反应时间 |
| HOD | 离手检测 |
| LDO | 低压差线性稳压器 |
| MAT | 方向盘感应与加热垫 |
| MPU | 内存保护单元 |
| NM / PN | 网络管理 / 部分网络 |
| NTC | 负温度系数热敏电阻 |
| NVM | 非易失存储器 |
| PDU | 协议数据单元 |
| QM | 质量管理（无 ASIL 要求） |
| SCST | 结构化内核自检 |
| SWC | 方向盘开关模块 |
| TDM | 分时复用 |
| TOUCH | MCU 片上触摸感应模块 |
| UDS | 统一诊断服务 |
| WDOG | MCU 内部看门狗 |

# 3 系统描述System Description

## 3.1 系统简介System Overview

HOD 控制器由 MCU、LDO（带外部看门狗）、电压检测芯片、CAN FD 收发器、加热与感应分时复用电路和 SWC 供电及 UART 电平转换电路组成。外部连接方向盘 MAT、左右 SWC 模块和整车 CAN FD 网络。系统没有硬件变体和软件变体。

![HOD 控制器造型示意图](sad_images/HOD造型示意图.png)

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam linetype ortho
left to right direction
rectangle "整车电源 KL30 / KL31" as BAT
rectangle "整车 CAN FD 网络\nZONE、BCU、诊断仪" as VEH
rectangle "方向盘 MAT\n加热丝、感应电极、NTC" as MAT
rectangle "左 SWC 模块" as SWL
rectangle "右 SWC 模块" as SWR
package "HOD 控制器" as ECU {
  rectangle "LDO 与外部看门狗\nLN232435AQ1CHR" as LDO
  rectangle "电压检测\nR3152N001A" as VD
  rectangle "MCU\nCVM0129CVLF" as MCU
  rectangle "CAN FD 收发器\nSIT1043QTK" as TRX
  rectangle "加热与感应分时复用电路\nNCV68261 与 MOSFET" as TDM
  rectangle "SWC 供电与 UART 电平转换" as SWP
}
BAT --> LDO : B1 Vbat
LDO --> MCU : 5 V、RESETB
VD --> MCU : RESET
MCU --> LDO : 5V_EN、喂狗
MCU <--> TRX : TXD、RXD、STB、EN
TRX <--> VEH : CAN FD
MCU --> TDM : 高边、低边、升压控制
TDM --> MCU : 过流、感应
TDM <--> MAT : A3、A6
MAT --> MCU : A2 NTC
MCU <--> SWP : UART0、UART1
SWP --> SWL : C4、C3
SWL --> SWP : C1、C7
SWP --> SWR : C4、C6
SWR --> SWP : C2
@enduml
```

| 器件 | 作用 |
|---|---|
| MCU CVM0129CVLF | 32 位 Cortex-M0+，主频 80 MHz，224 KB PFlash、32 KB DFlash、16 KB SRAM，片上 CAN FD、UART、ADC 和 TOUCH，运行全部软件 |
| LDO LN232435AQ1CHR | 提供 5 V 电源，内置看门狗，喂狗超时后复位 MCU；输出由收发器的 INH 信号使能 |
| 电压检测 R3152N001A | 监测 5 V 电源，过压或欠压时复位 MCU |
| CAN FD 收发器 SIT1043QTK | 整车 CAN FD 物理层，支持正常、待机和睡眠模式，睡眠时关断 INH |
| 加热驱动 NCV68261 与 MOSFET | 加热高边和低边开关，低边过流检测 |
| MAT | 加热丝、感应电极和 NTC，加热与感应共用电极 |
| 左、右 SWC 模块 | 触摸和物理按键、背光，经 UART 与 HOD 通信 |

## 3.2 部署视图 Deployment view

软件全部部署在 MCU 上，分为引导程序和应用程序两个独立链接的映像。

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
node "MCU CVM0129CVLF" as MCU {
  node "PFlash 224 KB" as PF {
    artifact "引导程序映像\n0x00000000，40 KB" as FBL
    artifact "应用程序映像\n0x0000A000，184 KB" as APP
  }
  node "DFlash 32 KB" as DF {
    artifact "引导程序密码算法\n16 KB" as SEC
    artifact "应用参数主区与备份区\n8 KB" as NV
    artifact "重编程标志、DTC、引导程序元数据\n8 KB" as META
  }
  node "SRAM 16 KB" as RAM {
    artifact "运行数据与堆栈" as DAT
  }
}
node "CAN FD 收发器" as TRX
node "左、右 SWC 模块" as SWC
node "整车网络与诊断仪" as VEH
FBL --> SEC : 签名校验
FBL --> META : 标志、计数、指纹
APP --> NV : 参数
APP --> META : DTC、重编程请求
APP --> DAT
APP --> TRX : FlexCAN
FBL --> TRX : FlexCAN
TRX --> VEH : CAN FD 2 Mbit/s
APP --> SWC : UART 19200 bit/s
@enduml
```

| 软件单元 | 部署节点 | 运行时机 | 与其他节点的通信 |
|---|---|---|---|
| 引导程序 | PFlash 引导区，密码算法在 DFlash | 复位后先运行；无有效应用或有重编程标志时停留 | CAN FD 诊断报文 0x62A、0x601、0x6AA |
| 应用程序 | PFlash 应用区 | 引导程序校验通过后跳转运行 | CAN FD 应用、网络管理和诊断报文；UART 左、右 SWC |
| 参数与诊断数据 | DFlash | 应用程序和引导程序读写 | 应用程序与引导程序通过重编程标志和计数交互 |

## 3.3 软件特性Software Features

| 特性 Feature | 子特性 Sub Feature | 描述 Description | 适用的组件 Applicable Components |
|---|---|---|---|
| 初始化 | 上电和唤醒初始化 | 时钟、驱动、协议栈和应用初始化，自检和看门狗潜伏故障诊断，失败复位重试 | 启动编排、MCU 安全机制、看门狗驱动、时钟复位与时基 |
| 离手检测 | 离手状态识别 | 空盘基准、阈值和迟滞判定、温度补偿 | 离手检测、感应触摸库 |
| 离手检测 | 工作模式切换 | Normal Mode 和 Sleep Mode | 报文信号与诊断数据、离手检测 |
| 方向盘加热 | 温度检测 | NTC 温度换算和上报 | 温度监测、加热与分时复用 |
| 方向盘加热 | 加热调节和关闭 | 开启条件、占空比、关闭条件 | 加热与分时复用 |
| 分时复用 | 200 ms 周期 | 加热 150 ms，HOD 50 ms，互斥 | 加热与分时复用、离手检测 |
| SWC 开关 | 供电 | C4 供电输出控制 | SWC 开关通信与识别、数字输出 |
| SWC 开关 | 按键识别 | 左右开关单键、双键和三键识别 | SWC 开关通信与识别、物理按键监测、应用报文刷新与端到端保护 |
| SWC 开关 | 背光 | 背光占空比转发 | SWC 开关通信与识别 |
| 电源管理 | 供电过低、过高、欠压、过压 | 关闭通信、降级和恢复 | 电压监测、报文信号与诊断数据、故障管理 |
| 电源管理 | LDO 故障 | 过压、欠压判定和关断 | 电压监测、故障管理 |
| 故障管理 | 故障仲裁和 DTC | 优先级仲裁、故障上报、DTC 记录 | 故障管理、报文信号与诊断数据、诊断事件管理 |
| 通信 | CAN FD、UART | 报文收发、E2E 保护、超时监控 | CAN 通信协议栈、应用报文刷新与端到端保护、SWC 开关通信与识别 |
| 网络管理 | 休眠和唤醒 | AUTOSAR CAN NM 协议 | CAN 网络管理、通信诊断调度与休眠 |
| 诊断 | UDS 服务 | 会话、安全访问、DID、DTC、例程、通信控制 | UDS 诊断服务、诊断事件管理 |
| 刷写 | 引导程序 | 基于 CAN 的刷写、签名校验、启动校验 | 引导程序、编程请求 |
| 非易失存储 | 参数和诊断数据 | 校验、主备份、循环写入 | 非易失存储、DFlash 驱动 |

## 3.4 软件上下文图Software Context Diagram

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
left to right direction
rectangle "ZONE、BCU" as ZONE
rectangle "诊断仪" as TOOL
rectangle "左 SWC 模块" as SWL
rectangle "右 SWC 模块" as SWR
rectangle "MAT 与加热电路" as MAT
rectangle "LDO、电压检测、外部看门狗" as LDO
rectangle "CAN FD 收发器" as TRX
rectangle "引导程序" as BL
rectangle "HOD 应用程序" as SW #DDEBF7
ZONE --> SW : 0x11E、0x13C、0x173、0x238、0x5E0\n0x288、0x3A9、0x3B2、0x505
SW --> ZONE : 0x237、0x29F、0x04D、0x7CC、0x52A
TOOL --> SW : 0x62A、0x601
SW --> TOOL : 0x6AA
SW --> SWL : UART 0x10、0x11 帧头、0x1A 帧头、0x1E
SWL --> SW : UART 0x11、0x1A 应答，C1 电压
SW --> SWR : UART 0x20、0x21 帧头、0x2A 帧头、0x2E
SWR --> SW : UART 0x21、0x2A 应答
SW --> MAT : 高边、低边、升压控制
MAT --> SW : 感应信号、NTC 电压、低边过流中断
SW --> LDO : 5V_EN、看门狗使能、喂狗
LDO --> SW : 5 V 回采、复位
SW --> TRX : STB、EN
SW --> BL : 重编程标志、重编程计数
BL --> SW : 跳转、复位原因
@enduml
```

## 3.5 软件外部接口Software External Interfaces

**硬件接口**

| 信号名 Signal Name | 引脚名 Pin Name | 描述 Description | 输入/输出 Input / Output | 连接的外设 Connected Peripheral |
|---|---|---|---|---|
| MCU_POWER_AD | TK_ADC09 | B1 供电电压采样，6～18.5 V 内误差不超过 ±0.3 V | 输入（模拟） | B1 分压电路 |
| VDD | ADC 内部通道 | LDO 输出电压采样，正常 4.8～5.2 V | 输入（模拟） | LDO |
| MCU_MAI_TM2 | PB11 | A2 MAT NTC 电压 | 输入（模拟） | MAT NTC |
| MCU_MOS_AD | PB13 | 控制器 PCB / MOS 温度 | 输入（模拟） | 板上 NTC |
| MCU_KEY_AD | PB2 | C1 物理按键电压 | 输入（模拟） | 左 SWC APS_Switch |
| MCU_SWC_POWER_AD | PC7 | C4 供电输出回采 | 输入（模拟） | SWC 供电电路 |
| MCU_HEATING_I_AD | PC6 | 加热电流采样 | 输入（模拟） | 加热电路 |
| Sensor_1、Sensor_2、Sensor_3 | PC2、PC3、PC12、PC13 | 参考通道、MAT 低边（A6）和 HOD MAT（A3）感应通道 | 输入（TOUCH） | MAT |
| MCU_LS_Switch | PA1 | 低边过流信号，低电平有效 | 输入（中断） | 加热低边驱动 |
| MCU_HS_PWM | PC10 | 加热高边控制，A3 输出 5 Hz PWM | 输出（数字） | 加热高边驱动 |
| MCU_LS_PWM | PA0 | 加热低边控制，A6 | 输出（数字） | 加热低边驱动 |
| MCU_Smart_IO | PC11 | 加热高边使能 | 输出（数字） | 智能高边驱动 |
| MCU_FAN_5V_OUT | PC5 | 加热驱动 5 V 供电控制 | 输出（数字） | 分时复用电路 |
| MCU_FAN_12V_OUT | PC9 | 加热驱动 12 V 供电控制 | 输出（数字） | 分时复用电路 |
| MCU_SBC_OUT | PA11 | C4 SWC 供电控制，高电平供电 | 输出（数字） | SWC 供电电路 |
| MCU_LDO_EN | PB12 | 5V_EN，高电平关断 LDO 输出 | 输出（数字） | LDO |
| MCU_WDT_EN | PA12 | 外部看门狗使能 | 输出（数字） | LDO |
| MCU_WDT_SCK | PB5 | 外部看门狗喂狗信号 | 输出（数字） | LDO |
| RESETB | RESET | 外部看门狗和电压检测复位 | 输入 | LDO、电压检测 |
| MCU_CAN_TX、MCU_CAN_RX | PA3、PA2 | CAN FD 收发 | 输出、输入 | CAN FD 收发器 |
| MCU_CAN_STB、MCU_CAN_EN | PC1、PB1 | 收发器模式控制：EN=高、STB=高为正常模式，EN=高、STB=低进入睡眠模式 | 输出（数字） | CAN FD 收发器 |
| LTS_Uart_TX、LTS_Uart_RX | PB6、PB7 | C3、C7 左 SWC UART1，19200 bit/s，奇校验 | 输出、输入 | 左 SWC 模块 |
| RTS_Uart_TX、RTS_Uart_RX | PB14、PB15 | C6、C2 右 SWC UART0，19200 bit/s，奇校验 | 输出、输入 | 右 SWC 模块 |

A1、A4 和 C5 为预留引脚，软件不使用。A5、B3、C8 为地。

**CAN FD 接口**

| 信号名 Signal Name | 引脚名 Pin Name | 描述 Description | 输入/输出 Input / Output | 连接的外设 Connected Peripheral |
|---|---|---|---|---|
| 0x237 SWC_237 | CAN FD | 100 ms，24 字节：HODSts_CAN、HODErrSts_CAN、HODRespErr_CAN、StrWhlHeatSts、StrWhlHeatPctSts、StrWhlHeatErr、StrWhlTempInfo、背光状态、HOD_237_CRC、HOD_237_MsgCntr | 输出 | ZONE |
| 0x29F SWC_29F | CAN FD | 20 ms，8 字节：左右开关 Up、Le、Dwn、Ri、Cent 按键，SWCFailSts、SWC_29F_CRC、SWC_29F_MsgCntr | 输出 | ZONE |
| 0x04D SWC_4D | CAN FD | 10 ms，8 字节：SWCLeSts、SWCRiSts、左右开关 BarTopPressed 和 BarBtmPressed | 输出 | ZONE |
| 0x7CC HOD_Info_02 | CAN FD | 50 ms，64 字节：LDO、MAT、NTC、SWC、UART 故障标志，电压、温度、感应数据和复位标志 | 输出 | ZONE |
| 0x52A NM_SWC | CAN | 网络管理报文，经典 CAN 帧，8 字节 | 输出 | 整车网络 |
| 0x6AA DIAG_RESP_SWC | CAN FD | 诊断响应，64 字节 | 输出 | 诊断仪 |
| 0x11E BCU_11E | CAN FD | 20 ms：VehSpd_Rdnt1、VehSpdSts_Rdnt1 | 输入 | BCU |
| 0x13C ZONE_13C | CAN FD | 20 ms：VehStateDetailed、DrvState、OperatorState、CRC、计数器 | 输入 | ZONE |
| 0x173 ZONE_173 | CAN FD | 20 ms：BackLiDutyCycCmd、SWCBLWorkMode | 输入 | ZONE |
| 0x238 ZONE_238 | CAN FD | 100 ms：HODFuncReq_CAN、StrWhlHeatCmd、StrWhlHeatPctSet、CRC、计数器 | 输入 | ZONE |
| 0x5E0 VC_Data_5E0 | CAN FD | 50 ms：VC_Data_5E0_Payload，做 E2E Profile 1 校验，应用不使用其数据 | 输入 | ZONE |
| 0x288 | CAN FD | 100 ms，64 字节：LVBattU_LFP，用于 DTC 扩展数据和通信故障恢复判断 | 输入 | ZONE |
| 0x3A9 | CAN FD | 1000 ms，8 字节：VehOdometer，用于 DTC 扩展数据 | 输入 | ZONE |
| 0x3B2 | CAN FD | 1000 ms，8 字节：年、月、日、时、分、秒，用于 DTC 扩展数据 | 输入 | ZONE |
| 0x505 NM_ZONE_FTM | CAN | 网络管理报文，经典 CAN 帧，8 字节 | 输入 | ZONE_FTM |
| 0x62A、0x601 | CAN FD | 物理寻址和功能寻址诊断请求 | 输入 | 诊断仪 |

**UART 接口**

| 信号名 Signal Name | 引脚名 Pin Name | 描述 Description | 输入/输出 Input / Output | 连接的外设 Connected Peripheral |
|---|---|---|---|---|
| 0x10、0x20 | UART1、UART0 | 20 ms：BackLiDutyCycCmd、PowerSts，左开关另含背光工作模式 | 输出 | 左、右 SWC 模块 |
| 0x11 | UART1 | 20 ms：左开关按键状态、SWCLe_ADPhySts、SWCLe_MaxTriSw、SWCLe_InitUpdtThrdFlag | 输入 | 左 SWC 模块 |
| 0x21 | UART0 | 20 ms：右开关按键状态、SWCRI_ADPhySts、SWCRi_InitUpdtThrdFlag | 输入 | 右 SWC 模块 |
| 0x1A、0x2A | UART1、UART0 | 事件：SWC 软件版本 SWC_SwVersM | 输入 | 左、右 SWC 模块 |
| 0x1E、0x2E | UART1、UART0 | 事件：8 字节按键阈值 | 输出 | 左、右 SWC 模块 |

# 4 设计约束Design Constraints

## 4.1 初始化约束Constraints on Initialization

| 约束来源 Constraint Origin | 描述 Description | 类型 Type |
|---|---|---|
| HOD-SWRD-PHOENIX-MCU-00001 | 初始化期间收发器置正常模式，C4 和加热输出禁能，StrWhlHeatSts=0x0，HODSts_CAN=0x0 | 输出初值 |
| HOD-SWRD-PHOENIX-MCU-00002 | 初始化过程中开始外发报文，取不到真实值的信号使用通信矩阵初始值 | CAN 可用性 |
| HOD-SWRD-PHOENIX-MCU-00003、HOD-SWRD-PHOENIX-MCU-00004 | 初始化失败（启动自检、时钟监控或系统上下文检查任一失败）时复位重试，成功前保持加热和 SWC 供电禁能；任意原因复位后重新执行全部初始化和空盘基准采集 | 重新初始化 |
| HOD-SWRD-PHOENIX-MCU-00005 | 初始化完成后执行一次自检：EEPROM 校验、ADC 转换时间和参考电压、晶振和稳压器、看门狗时钟与低功耗定时器时钟比对，各连续 3 次 | 自检 |
| HOD-SWRD-PHOENIX-MCU-00007 | 冷启动时在外部看门狗潜伏故障诊断开始前使能外部看门狗，其他复位后在初始化中使能；除诊断停喂外，初始化期间喂狗间隔小于 360 ms | 看门狗刷新 |
| HOD-SWRD-PHOENIX-SAFE-00001、HOD-SWRD-PHOENIX-SAFE-00011 | 冷启动时执行内部和外部看门狗潜伏故障诊断，诊断引起的预期复位后不重复执行 | 自检 |
| HOD-SWRD-PHOENIX-SAFE-00002 | 初始化时对安全相关 RAM 做写入—回读测试，连续 3 次错误时复位 | 自检 |
| HOD-SWRD-PHOENIX-SAFE-00006 | 启动顺序：检查芯片故障状态、使能安全机制、检查初始化状态，之后才启动安全相关功能；Flash 完整性检查失败时不启动 | 初始化顺序 |
| HOD-SWRD-PHOENIX-HOD-00001、HOD-SWRD-PHOENIX-HOD-00002 | 从初始化开始 2.5 s 内采集空盘基准 | 响应时间 |
| MCU 芯片规格书 | 系统时钟切换到 PLL 前必须等待外部晶振和 PLL 锁定 | 锁相环稳定时间 |
| 恒润协议栈 | Dem_PreInit 在其他协议栈模块之前执行，Dem_Init 在 NVM 数据可读后执行 | 初始化顺序 |

## 4.2 输入约束Constraints on Inputs

| 约束来源 Constraint Origin | 描述 Description | 约束类型 Constraint Type | 值 Value |
|---|---|---|---|
| HOD-SWRD-PHOENIX-IN-00001、HOD-SWRD-PHOENIX-IN-00002 | B1 和 LDO 输出电压采样 | 周期 | ≤10 ms，设计值 5 ms |
| HOD-SWRD-PHOENIX-IN-00003 | MAT NTC 采样和换算 | 周期 | 10 ms |
| HOD-SWRD-PHOENIX-IN-00004、HOD-SWRD-PHOENIX-IN-00005 | C1、C4 电压采样 | 周期 | ≤10 ms，设计值 10 ms、5 ms |
| HOD-SWRD-PHOENIX-IN-00006 | 感应数据只在 HOD 时间片采集 | 调度 | 每 200 ms 周期内 50 ms |
| HOD-SWRD-PHOENIX-IN-00007、HOD-SWRD-PHOENIX-OUT-00003 | 低边过流信号检测和关断 | 响应时间 | 中断响应，2 ms 内关断高边和低边 |
| HOD-SWRD-PHOENIX-SWC-00006 | C1 闭合区间持续时间 | 时间间隔 | 40 ms |
| HOD-SWRD-PHOENIX-COM-00003 | 0x11E、0x13C、0x173 接收超时；0x238 接收超时；0x3B2、0x3A9 接收超时 | 时间间隔 | 200 ms；1 s；5 s |
| HOD-SWRD-PHOENIX-COM-00009 | SWC 从节点应答超时 | 响应时间 | 28 ms |
| HOD-SWRD-PHOENIX-SYS-00004 | 时间判定精度 | 抖动 | ms 级 ±1 ms，s 级 ±100 ms |

## 4.3 输出约束Constraints on Outputs

| 约束来源 Constraint Origin | 描述 Description | 约束类型 Constraint Type | 值 Value |
|---|---|---|---|
| HOD-SWRD-PHOENIX-COM-00002 | 0x04D、0x29F、0x237、0x7CC 发送 | 周期 | 10 ms、20 ms、100 ms、50 ms |
| HOD-SWRD-PHOENIX-COM-00008 | UART 0x10、0x11、0x20、0x21 调度 | 周期 | 20 ms |
| HOD-SWRD-PHOENIX-OUT-00002 | A3 加热 PWM | 周期 | 200 ms（5 Hz） |
| HOD-SWRD-PHOENIX-TDM-00001 | 加热时间片和 HOD 时间片 | 周期 | 150 ms 和 50 ms |
| HOD-SWRD-PHOENIX-OUT-00003 | 加热强制关断 | 响应时间 | ≤2 ms |
| HOD-SWRD-PHOENIX-OUT-00004、HOD-SWRD-PHOENIX-PWR-00010、HOD-SWRD-PHOENIX-PWR-00011 | LDO 故障确认后关断 | 响应时间 | 150～200 ms |
| HOD-SWRD-PHOENIX-SYS-00002 | 总线请求到响应 | 响应时间 | ≤500 ms |
| HOD-SWRD-PHOENIX-MCU-00007 | 外部看门狗喂狗 | 周期 | 20 ms，小于 360 ms 超时 |
| HOD-SWRD-PHOENIX-NM-00002 | 立即 NM 报文；正常 NM 报文 | 周期 | 50 ms×20 次；640 ms |

## 4.4 硬件约束和依赖Hardware Constraints & Dependencies

| 约束来源 Constraint Origin | 描述 Description | 类型 Type |
|---|---|---|
| HOD_Phoenix 原理图 | 外部晶振 16 MHz，经 PLL 得到 80 MHz 系统时钟 | 时钟 |
| HOD-SWRD-PHOENIX-SYS-00004 | 1 ms 定时中断作为调度时基 | 定时器 |
| HOD_Phoenix 原理图 | 加热和感应共用 MAT 电极，加热打开时不能采样 | 数字端口 |
| HOD_Phoenix 原理图 | 低边过流信号低电平有效，接 PA1，下降沿触发 | 中断 |
| TSR-SMSPF-006-02 | 外部看门狗超时 360 ms，超时后经 RESETB 复位 MCU | 看门狗 |
| MCU 芯片规格书 | 内部看门狗时钟可选 128 kHz 低功耗振荡器，精度 ±10% | 看门狗 |
| MCU 芯片规格书 | PFlash 224 KB、DFlash 32 KB、SRAM 16 KB；DFlash 编程粒度 8 字节，擦除粒度 1 KB | 存储器 |
| MCU 芯片规格书 | 两个 UART、一个 CAN FD 控制器，全部占用 | 外设 |
| TSR-SMSPF-003-02 | 电压检测芯片在 LDO 输出 ≥5.3 V 或 ≤4.7 V 时直接复位 MCU | 复位 |
| HOD-SWRD-PHOENIX-SAFE-00012 | MCU 内部低电压检测在电源 ≤2.4 V（误差 ±3%）时复位 MCU | 复位 |

## 4.5 通信/网络约束Communication/Network Constraints

| 约束来源 Constraint Origin | 描述 Description | 类型 Type |
|---|---|---|
| HOD-SWRD-PHOENIX-COM-00001 | CAN FD 仲裁段 500 kbit/s，数据段 2 Mbit/s，使能 BRS，采样点 80%；0x52A、0x505 使用经典 CAN 帧 | CAN 协议 |
| HOD-SWRD-PHOENIX-COM-00004、HOD-SWRD-PHOENIX-COM-00005 | 0x237、0x29F 发送保护，0x13C、0x238、0x5E0 接收校验 | CAN 报文 |
| HOD-SWRD-PHOENIX-COM-00006、HOD-SWRD-PHOENIX-COM-00007 | UART 19200 bit/s、8 数据位、1 停止位、奇校验；帧 0xAA、PID、8 字节数据、校验和、0xFE | 串行通信 |
| HOD-SWRD-PHOENIX-NM-00001、HOD-SWRD-PHOENIX-NM-00002 | AUTOSAR CAN NM 状态机和时间参数 | 网络管理 |
| HOD-SWRD-PHOENIX-UDS-00001 | 诊断标识符 0x62A、0x601、0x6AA，网络层时间参数，STmin 应用 20 ms、引导程序 0 ms | 诊断传输 |
| HOD-SWRD-PHOENIX-PWR-00001、HOD-SWRD-PHOENIX-PWR-00003 | 供电 5.7～6 V 或 ≥18 V 持续 1 s 停止全部 CAN 收发 | 通信使能 |

## 4.6 诊断约束Diagnostic Constraints

| 约束来源 Constraint Origin | 描述 Description | 类型 Type |
|---|---|---|
| HOD-SWRD-PHOENIX-MCU-00006 | 200 ms 窗口内完成 TOUCH、ADC、时钟、Flash ECC、寄存器回读和内核检测；时钟、Flash ECC 和内核故障确认后复位 MCU | MCU 检查 |
| HOD-SWRD-PHOENIX-NVM-00001 | 上电连续 3 次读取 EEPROM 并校验 | EEPROM 检查 |
| HOD-SWRD-PHOENIX-SAFE-00002、HOD-SWRD-PHOENIX-SAFE-00007 | SRAM 自检连续 3 次失败、SRAM 2 bit ECC 错误、Flash 2 bit ECC 错误达到规定次数时复位；1 bit 错误计数超过阈值时上报 | RAM、ROM 检查 |
| HOD-SWRD-PHOENIX-DIAG-00029 | 加热禁能时回读输出引脚，连续 3 次不符上报故障 | 端口检查 |
| HOD-SWRD-PHOENIX-DIAG-00002、HOD-SWRD-PHOENIX-DIAG-00014 | HODErrSts_CAN 和 StrWhlHeatErr 按优先级输出 | 故障检测 |
| HOD-SWRD-PHOENIX-SAFE-00001、HOD-SWRD-PHOENIX-SAFE-00009 | 安全相关故障的上报时间：0x237 不超过 299 ms，0x29F 不超过 99 ms | 故障反应 |
| HOD-SWRD-PHOENIX-SAFE-00004 | DFlash 每次擦除或写入后回读校验，重新擦写后仍失败时上报 EEPROM 故障 | EEPROM 检查 |
| HOD-SWRD-PHOENIX-SAFE-00005 | HardFault、NMI 时先关断加热高边和低边，再复位 MCU | 内核检查 |
| HOD-SWRD-PHOENIX-SAFE-00010 | 运行期对安全配置寄存器做 CRC 校验，错误时重新配置 | MCU 检查 |
| HOD-SWRD-PHOENIX-DIAG-00025 | DTC 表全部条目的检测和记录 | 诊断报文 |
| HOD-SWRD-PHOENIX-UDS-00003 | P2Server ≤50 ms，P2*Server ≤2000 ms，S3Server 5000 ms | 诊断报文 |

## 4.7 尺寸和性能约束Dimensioning and Performance Constraints

| 约束来源 Constraint Origin | 描述 Description | 类型 Type |
|---|---|---|
| HOD-SWRD-PHOENIX-SYS-00005 | 应用 PFlash 占用不超过 80%，按 184 KB 应用区为 150732 字节 | 代码大小 |
| HOD-SWRD-PHOENIX-SYS-00005 | SRAM 占用不超过 80%，按 16 KB 为 13107 字节，包含堆栈 | RAM 大小 |
| 应用程序链接配置 | 主堆栈 2944 字节，中断和任务共用 | 堆栈 |
| MCU 芯片规格书 | 应用参数主区和备份区各 4 KB，DTC 4 KB | EEPROM 大小 |
| HOD-SWRD-PHOENIX-SYS-00006 | CPU 最大负载不超过 60% | CPU 负载 |
| HOD-SWRD-PHOENIX-SYS-00003 | 任务单次执行时间不超过 1 ms | 执行时间 |
| HOD-SWRD-PHOENIX-BOOT-00003 | 整个应用刷写时间不超过 90 s | 刷写时间 |
| HOD-SWRD-PHOENIX-SYS-00015 | PFlash、DFlash 和 SRAM 按 SRS 5.3 内存分配表分区，QM 软件不能写入 ASIL B 存储区 | 存储器分区 |
| HOD-SWRD-PHOENIX-NVM-00003 | 10 年 / 20 万公里内的擦写次数不超过芯片规定的 DFlash 擦写寿命 | EEPROM 寿命 |

## 4.8 调度约束Scheduling Constraints

| 约束来源 Constraint Origin | 描述 Description | 类型Type |
|---|---|---|
| HOD-SWRD-PHOENIX-SYS-00004 | 使用一个 1 ms 定时中断作为调度表的时间基准 | 时基 |
| HOD-SWRD-PHOENIX-SYS-00003 | 任务运行到结束，不能包含等待循环 | 执行时间 |
| HOD-SWRD-PHOENIX-SAFE-00003 | 任务单次执行时间超过 1 ms 或未按周期执行，连续 2 个周期时复位 MCU | 执行时间 |
| HOD-SWRD-PHOENIX-TDM-00005 | 分时周期内先停采样再开加热，先关加热再启动采样 | 顺序 |
| HOD-SWRD-PHOENIX-MCU-00007 | 喂狗任务周期 20 ms，在全部运行模式下保持调度 | 周期 |
| HOD-SWRD-PHOENIX-SYS-00014 | 只使能 SRS 中断分配表所列的中断，按最坏触发频率同时发生时仍满足任务运行时间和 CPU 负载要求 | 中断 |
| 恒润协议栈 | CanSM、CanNm、Com、CanTp、Dcm、Dem 主函数周期与配置一致，均为 10 ms | 周期 |

## 4.9 集成约束Integration Constraints

| 约束来源 Constraint Origin | 描述 Description | 组件名 Component Name | 组件类型 Component Type |
|---|---|---|---|
| 恒润协议栈集成手册 | 主函数只能在对应模块初始化后调用；配置文件由工具生成 | CAN 通信协议栈、CAN 网络管理、UDS 诊断服务、诊断事件管理 | COTS |
| 恒润协议栈集成手册 | 收发回调在中断上下文执行，回调内不调用协议栈服务 | CAN 通信协议栈 | COTS |
| 芯片安全手册 | 内核自检执行期间需要关闭中断，测试后恢复现场 | 芯片功能安全库 | COTS |
| 芯片安全手册 | FHU 反应在使能故障源之前配置 | 芯片功能安全库 | COTS |
| 触摸库头文件 | 转换启动后经回调或标志获取结果，不允许重入 | 感应触摸库 | COTS |
| 引导程序集成 | 应用向量表位于 0x0000A000，应用有效标志位于 0x00037BF8 | 引导程序 | COTS |

## 4.10 其它约束Other Constraints

### 4.10.1 工具Bug列表的约束Constraints from Bug list of Tools

| 约束来源 Constraint Origin | 描述 Description | 工具名 Tool Name | 工具类型 Tool Type |
|---|---|---|---|
| 工具缺陷清单 | 【TBD-待补充：IAR 编译器和链接器的版本及已知缺陷清单】 | IAR Embedded Workbench for Arm | 编译器、链接器 |
| 工具缺陷清单 | 【TBD-待补充：协议栈配置工具的版本及已知缺陷清单】 | 恒润协议栈配置工具 | 代码生成器 |

### 4.10.2 标准/复用/COTS组件的缺陷列表的约束Constraints from Bug list of Standard/Reused/COTS components

| 约束来源 Constraint Origin | 描述 Description | 组件名 Component Name | 组件类型 Component Type |
|---|---|---|---|
| 组件缺陷清单 | 【TBD-待补充：恒润协议栈和引导程序的缺陷清单】 | CAN 通信协议栈、CAN 网络管理、UDS 诊断服务、诊断事件管理、引导程序 | COTS |
| 组件缺陷清单 | 【TBD-待补充：芯片 SDK、CAN 驱动、触摸库和安全库的缺陷清单（芯片勘误表）】 | 芯片外设驱动库、CAN 控制器驱动、感应触摸库、芯片功能安全库 | COTS |

# 5 实时分析Real Time Analysis

## 5.1 进程识别Processes Identification HOD-SWAD-PHOENIX-SYS-00001

| 约束来源 Constraint Origin | 基本操作 Basic Operation | 进程 Process | 周期/频率 Period / Frequency | 响应时间 Response-time | 抖动 Jitter |
|---|---|---|---|---|---|
| HOD-SWRD-PHOENIX-SYS-00004 | 调度时基计数，置任务就绪 | P_TICK | 1 ms | 即时 | ≤0.1 ms |
| HOD-SWRD-PHOENIX-IN-00006、HOD-SWRD-PHOENIX-HOD-00001～00010 | 感应采样、滤波、基准跟踪、离手判定 | P_HOD | 1 ms | 1 ms | ≤1 ms |
| HOD-SWRD-PHOENIX-TDM-00001～00005、HOD-SWRD-PHOENIX-HEAT-00001～00009 | 分时周期推进，加热输出控制，MAT 监测 | P_HEAT | 1 ms | 1 ms | ≤1 ms |
| HOD-SWRD-PHOENIX-IN-00007、HOD-SWRD-PHOENIX-OUT-00003 | 低边过流时关断加热高边和低边，并累加计数 | P_OC | 事件 | 中断响应 | NA |
| HOD-SWRD-PHOENIX-IN-00001、HOD-SWRD-PHOENIX-IN-00002、HOD-SWRD-PHOENIX-IN-00005 | 电压换算、滤波、故障判定 | P_VLT | 5 ms | 5 ms | ≤1 ms |
| HOD-SWRD-PHOENIX-IN-00003 | 温度换算、滤波、NTC 故障判定 | P_TMP | 10 ms、20 ms | 20 ms | ≤1 ms |
| HOD-SWRD-PHOENIX-IN-00004 | C1 电压采样和区间判定 | P_KEY | 10 ms | 10 ms | ≤1 ms |
| HOD-SWRD-PHOENIX-MCU-00005、HOD-SWRD-PHOENIX-IN-00001～00005 | ADC 通道扫描和转换时间检查 | P_ADC | 5 ms | 5 ms | ≤1 ms |
| HOD-SWRD-PHOENIX-COM-00007～00009 | UART 字节接收和线路错误记录 | P_UARTRX | 事件，最高约 0.57 ms/字节 | 一个字节时间内 | NA |
| HOD-SWRD-PHOENIX-SWC-00005～00012 | UART 应答帧解析 | P_SWCRX | 1 ms | 1 ms | ≤1 ms |
| HOD-SWRD-PHOENIX-COM-00008、HOD-SWRD-PHOENIX-SWC-00001～00014 | UART 报文调度、版本和阈值流程、按键识别、供电控制 | P_SWC | 5 ms | 5 ms | ≤1 ms |
| HOD-SWRD-PHOENIX-COM-00001 | CAN 收发中断处理 | P_CANISR | 事件 | 一帧时间内 | NA |
| HOD-SWRD-PHOENIX-COM-00004、HOD-SWRD-PHOENIX-COM-00005 | 应用报文信号刷新和 E2E | P_E2E | 5 ms | 5 ms | ≤1 ms |
| HOD-SWRD-PHOENIX-COM-00002、HOD-SWRD-PHOENIX-COM-00003、HOD-SWRD-PHOENIX-NM-00001、HOD-SWRD-PHOENIX-NM-00002 | 通信、模式管理和网络管理主函数 | P_CAN | 10 ms | 10 ms | ≤1 ms |
| HOD-SWRD-PHOENIX-UDS-00001～00007 | 诊断传输、服务处理、休眠判断 | P_DIAG | 10 ms | ≤50 ms（P2Server） | ≤1 ms |
| HOD-SWRD-PHOENIX-COM-00002 | 0x7CC 信息报文更新 | P_INFO | 50 ms | 50 ms | ≤1 ms |
| HOD-SWRD-PHOENIX-DIAG-00001～00024、HOD-SWRD-PHOENIX-DIAG-00026～00029、HOD-SWRD-PHOENIX-MCU-00006、HOD-SWRD-PHOENIX-SAFE-00006、HOD-SWRD-PHOENIX-SAFE-00007、HOD-SWRD-PHOENIX-SAFE-00009、HOD-SWRD-PHOENIX-SAFE-00010 | 故障查询和仲裁，运行期自检推进 | P_FLT | 10 ms | 10 ms | ≤1 ms |
| HOD-SWRD-PHOENIX-DIAG-00025 | DTC 检测和上报 | P_DTC | 10 ms | 10 ms | ≤1 ms |
| HOD-SWRD-PHOENIX-NVM-00001～00004 | NVM 请求处理、写入调度、擦写步骤 | P_NVM | 5 ms、10 ms | 异步，不限 | NA |
| HOD-SWRD-PHOENIX-MCU-00007、HOD-SWRD-PHOENIX-MCU-00008、HOD-SWRD-PHOENIX-SAFE-00003 | 存活和执行时间评估，内部和外部看门狗刷新 | P_WDG | 20 ms | <360 ms | ≤20 ms |

## 5.2 时基识别Timing bases identification HOD-SWAD-PHOENIX-SYS-00002

全部周期进程由同一个 1 ms 定时中断派生，周期取 1 ms、5 ms、10 ms、20 ms 和 50 ms 五档。

| 进程 Process | 描述 Description | 周期/频率 Period / Frequency | 响应时间 Response-time | 抖动 Jitter |
|---|---|---|---|---|
| P_TICK、P_HOD、P_HEAT、P_SWCRX | 1 ms 时基：分时复用时间片、感应采样步骤和 UART 帧解析 | 1 ms | 1 ms | ≤1 ms |
| P_ADC、P_VLT、P_SWC、P_E2E、P_NVM | 5 ms 时基：采样、电压判定、UART 调度、报文刷新 | 5 ms | 5 ms | ≤1 ms |
| P_TMP、P_KEY、P_CAN、P_DIAG、P_FLT、P_DTC、P_NVM | 10 ms 时基：温度、按键、协议栈主函数、故障管理、存储调度 | 10 ms | 10 ms | ≤1 ms |
| P_TMP、P_WDG | 20 ms 时基：温度滤波、看门狗 | 20 ms | 20 ms | ≤1 ms |
| P_INFO | 50 ms 时基：信息报文 | 50 ms | 50 ms | ≤1 ms |
| P_OC、P_UARTRX、P_CANISR | 事件触发，由硬件中断启动 | 事件 | 中断响应 | NA |

## 5.3 软件运行模式Software Operating Modes HOD-SWAD-PHOENIX-SYS-00003

全局运行模式影响全部进程。初始化、通信关闭、编程和休眠模式优先于各功能自己的模式。

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam linetype ortho
hide empty description
left to right direction
state "Init 初始化" as Init
state "Normal 正常" as Normal
state "Degraded 降级" as Degraded
state "CommOff 通信关闭" as CommOff
state "Programming 编程" as Programming
state "Sleep 休眠" as Sleep
[*] --> Init : C1
Init --> Init : C2
Init --> Normal : C3
Normal --> Degraded : C4
Degraded --> Normal : C5
Normal --> CommOff : C6
Degraded --> CommOff : C6
CommOff --> Normal : C7
Normal --> Programming : C8
Programming --> Init : C9
Normal --> Sleep : C10
Sleep --> Init : C11
Normal --> Init : C12
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-MCU-00001~00004、HOD-SWRD-PHOENIX-PWR-00001~00008、HOD-SWRD-PHOENIX-NM-00003、HOD-SWRD-PHOENIX-BOOT-00001、HOD-SWRD-PHOENIX-SAFE-00001、HOD-SWRD-PHOENIX-SAFE-00002、HOD-SWRD-PHOENIX-SAFE-00011、HOD-SWRD-PHOENIX-SAFE-00012

| 运行模式 Operating Mode | 描述 Description |
|---|---|
| Init 初始化 | 时钟、驱动、协议栈和应用初始化，启动自检；冷启动时执行看门狗潜伏故障诊断。加热和 C4 输出禁能，HODSts_CAN=0x0 |
| Normal 正常 | 全部功能可用，周期监控运行 |
| Degraded 降级 | B1 欠压或过压。加热禁能，HODSts_CAN=0x3，PowerSts=0x0，CAN 通信保持 |
| CommOff 通信关闭 | B1 过低或过高持续 1 s。停止 CAN 收发，关闭 C4 和加热，监控继续运行 |
| Programming 编程 | 引导程序运行，接收并写入新的应用程序 |
| Sleep 休眠 | 网络管理进入总线休眠。停止应用报文，关闭全部输出，DTC 和 NVM 写入完成后收发器进入睡眠模式，关断 INH，LDO 停止输出，控制器下电 |

| 转换 | 源模式 | 目标模式 | 触发条件 |
|---|---|---|---|
| C1 | 上电 | Init | 上电复位（含休眠下电后的 CAN 唤醒），引导程序校验应用有效后跳转 |
| C2 | Init | Init | 启动自检、时钟监控或系统上下文检查失败，软件复位 MCU；看门狗潜伏故障诊断引起的预期复位 |
| C3 | Init | Normal | 全部初始化完成，任务激活，中断打开 |
| C4 | Normal | Degraded | 6 V < B1 ≤ 8.5 V 持续 200 ms；或 16.5～18.5 V 持续 1300 ms；或 >18.5 V 持续 100 ms |
| C5 | Degraded | Normal | 9 V ≤ B1 ≤ 16 V 持续 200 ms |
| C6 | Normal、Degraded | CommOff | 5.7 V < B1 ≤ 6 V 持续 1 s；或 B1 ≥18 V 持续 1 s |
| C7 | CommOff | Normal | B1 ≥6.5 V 或 B1 ≤17.5 V 持续 1 s；C4 供电在 9～16 V 持续 200 ms 后恢复 |
| C8 | Normal | Programming | 诊断请求 10 02，供电无欠压和过压，车速不大于 3 km/h，写重编程标志后复位 |
| C9 | Programming | Init | 刷写完成，11 01 复位 |
| C10 | Normal | Sleep | 网络管理进入 Bus-Sleep 且保持 500 ms，DTC 和 NVM 写入完成（等待上限 1 s） |
| C11 | Sleep | Init | CAN 总线唤醒收发器，INH 使能 LDO，控制器重新上电并初始化 |
| C12 | Normal | Init | 看门狗复位、安全机制复位、内核硬件异常或任务执行时间超限复位、低压检测复位、11 01 诊断复位或电压检测复位 |

| 运行模式 Operating Mode | 进程 Processes |
|---|---|
| Init 初始化 | 初始化序列；任务激活后运行 P_TICK、P_WDG 和各周期进程 |
| Normal 正常 | 全部进程 |
| Degraded 降级 | 全部进程；P_HEAT 保持加热禁能，P_HOD 继续采样但结果不输出 |
| CommOff 通信关闭 | P_TICK、P_HOD、P_HEAT（加热禁能）、P_VLT、P_TMP、P_KEY、P_ADC、P_FLT、P_DTC、P_NVM、P_CAN（只做模式管理）、P_WDG |
| Programming 编程 | 引导程序主循环，应用进程不运行 |
| Sleep 休眠 | 无（MCU 已下电），唤醒由收发器检测 |

| 初始化序列 Initialization sequence | 进程 Processes | 描述 Description | 响应时间+抖动 Response Time + Jitter |
|---|---|---|---|
| 1 | 引导程序 | 检查重编程标志和应用有效标志，跳转应用 | 【TBD-待补充：引导程序启动到跳转的实测时间】 |
| 2 | 时钟初始化 | 外部晶振和 PLL 锁定，系统时钟 80 MHz | 与第 3～8 步合计，见下方说明 |
| 3 | 启动自检 | 读取复位原因和芯片故障状态，内核自检，SRAM 写入—回读测试，ECC 使能，启动 Flash 完整性检查 | 同上 |
| 4 | 驱动初始化 | 端口、看门狗、DFlash、ADC、UART、中断；冷启动时执行看门狗潜伏故障诊断 | 同上 |
| 5 | 感应初始化 | 感应通道、基准采集开始，2.5 s 计时起点 | 同上 |
| 6 | 协议栈初始化 | CAN 控制器、CanIf、CanTp、CanSM、CanNm、Com、Dem、Dcm | 同上 |
| 7 | 监测和存储初始化 | 电压、温度、NVM 恢复、运行期自检配置 | 同上 |
| 8 | 安全配置检查和任务激活 | 时钟监控和系统上下文检查，MPU 使能，安全配置寄存器写锁定和自检，激活 21 个任务，打开中断 | 同上 |
| 9 | 空盘基准采集 | HODSts_CAN 保持 0x0 | 2500 ms ±100 ms |

除看门狗潜伏故障诊断停喂外，初始化步骤之间的喂狗间隔小于 360 ms。冷启动时诊断另占用约 760 ms（内部看门狗 400 ms，外部看门狗 360 ms）和两次重新启动的时间，2.5 s 基准采集在诊断结束后开始。应用初始化第 2～8 步的总时间需在样件上测量，结果填入上表【TBD-待补充：应用初始化各步骤的实测时间】。

设计要点：

- 模式由供电状态、网络管理状态和诊断请求决定，不设单独的模式变量对外写入接口；各组件通过查询接口得到所需状态。
- 休眠要求全部条件成立：网络管理处于总线休眠、处于默认诊断会话、NVM 无未完成写入。
- 供电从降级直接恢复时，离手检测不重新采集基准，沿用故障前的基准。

## 5.4 软件功能模式Software Functional Modes HOD-SWAD-PHOENIX-SYS-00004

| 功能模式 FUNCTIONAL MODE | 运行模式 OPERATING MODE | SW功能 SW Functions | 描述 Description |
|---|---|---|---|
| 基准采集 | Init、Normal | 离手检测 | 2.5 s 空盘基准采集，输出 Hands Off |
| HOD Sleep Mode | Normal | 离手检测 | HODFuncReq_CAN=0x0，保持采样，输出 Hands Off |
| HOD Normal Mode | Normal | 离手检测 | HODFuncReq_CAN=0x1，按识别结果输出 |
| HOD 不可用 | Normal、Degraded | 离手检测 | 故障期间输出 Hands Not Available 或故障对应值 |
| 单感应 | Normal | 分时复用 | 加热关闭，连续采样 |
| 分时加热 | Normal | 加热、分时复用 | 200 ms 周期，加热 150 ms，HOD 50 ms |
| 加热禁能 | Init、Normal、Degraded、CommOff | 加热 | 故障或供电不满足，加热输出关断 |
| SWC 版本和阈值 | Normal | SWC 开关 | 上电后查询版本并写入阈值 |
| SWC 周期通信 | Normal、Degraded | SWC 开关 | 20 ms 周期通信、按键识别、背光 |
| SWC 供电关闭 | Init、CommOff、Sleep | SWC 开关 | C4 关闭，UART 停止 |
| 网络管理各状态 | Normal、Degraded | 网络管理 | Repeat Message、Normal Operation、Ready Sleep、Prepare Bus-Sleep、Bus-Sleep |

### 5.4.1 离手检测功能模式 HOD-SWAD-PHOENIX-HOD-00013

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam linetype ortho
hide empty description
left to right direction
state "Baseline 基准采集" as Base
state "HoldWait 持握等待" as Hold
state "SleepMode 睡眠模式" as Slp
state "NormalMode 识别输出" as Nor
state "NotAvailable 不可用" as Na
[*] --> Base : F1
Base --> Slp : F2
Base --> Nor : F3
Base --> Hold : F4
Hold --> Slp : F5
Hold --> Nor : F6
Slp --> Nor : F7
Nor --> Slp : F8
Nor --> Na : F9
Slp --> Na : F9
Na --> Nor : F10
Na --> Slp : F11
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-HOD-00001~00007

| 状态 | HODSts_CAN | 说明 |
|---|---|---|
| Baseline 基准采集 | 0x0 | 初始化开始后 2.5 s 内采集空盘基准 |
| HoldWait 持握等待 | 0x0 | 2.5 s 结束时仍检测到持握，等待松开 |
| SleepMode 睡眠模式 | 0x0 | 继续采样和更新基准，不输出识别结果 |
| NormalMode 识别输出 | 0x0 或 0x2 | 变化量 ≥ 阈值输出 0x2，< 阈值 − 迟滞输出 0x0，迟滞区间保持；持续 20 ms 后切换 |
| NotAvailable 不可用 | 0x3 或故障对应值 | 存在 HOD 功能故障 |

| 转换 | 条件 |
|---|---|
| F1 | 感应初始化完成 |
| F2 | 2.5 s 计时结束，空盘，HODFuncReq_CAN 不为 0x1 |
| F3 | 2.5 s 计时结束，空盘，HODFuncReq_CAN=0x1 |
| F4 | 2.5 s 计时结束，持握未松开 |
| F5 | 空盘状态持续超过 100 ms，HODFuncReq_CAN 不为 0x1 |
| F6 | 空盘状态持续超过 100 ms，HODFuncReq_CAN=0x1 |
| F7 | 收到 HODFuncReq_CAN=0x1，且 0x238 未超时 |
| F8 | 收到 HODFuncReq_CAN=0x0、0x2 或 0x3，或 0x238 超时 |
| F9 | 出现 HOD 功能故障 |
| F10 | 故障清除，HODFuncReq_CAN=0x1 |
| F11 | 故障清除，HODFuncReq_CAN 不为 0x1 |

设计要点：睡眠模式下采样和基准跟踪不停止，切换到识别输出时不需要重新采集基准。加热时间片内状态保持不变。

### 5.4.2 加热与分时复用功能模式 HOD-SWAD-PHOENIX-HEAT-00012

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam linetype ortho
hide empty description
left to right direction
state "HeatOff 单感应" as Off
state "HeatSlot 加热时间片" as Slot
state "SenseSlot HOD 时间片" as Sense
state "HeatInhibit 加热禁能" as Inh
[*] --> Off : F1
Off --> Slot : F2
Slot --> Sense : F3
Sense --> Slot : F4
Slot --> Off : F5
Sense --> Off : F5
Off --> Inh : F6
Slot --> Inh : F6
Sense --> Inh : F6
Inh --> Off : F7
Slot --> Slot : F8
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-HEAT-00002~00007、HOD-SWRD-PHOENIX-TDM-00001~00005

| 状态 | 高边 A3 | 低边 A6 | 感应 | StrWhlHeatSts |
|---|---|---|---|---|
| HeatOff 单感应 | 关断 | 断开 | 连续采样 | 0x0 |
| HeatSlot 加热时间片 | 按占空比导通 | 导通 | 停止，离手状态保持 | 0x1 |
| SenseSlot HOD 时间片 | 关断 | 断开 | 采样 | 0x1 |
| HeatInhibit 加热禁能 | 关断 | 断开 | 连续采样 | 0x0 |

| 转换 | 条件 |
|---|---|
| F1 | 初始化完成 |
| F2 | StrWhlHeatCmd=0x1，10≤StrWhlHeatPctSet≤100，B1 处于 11～16 V 持续 200 ms，无加热禁能故障 |
| F3 | 加热时间片满 150 ms |
| F4 | HOD 时间片满 50 ms，加热条件仍成立；新的加热百分比在此时生效 |
| F5 | StrWhlHeatCmd=0x0，或 StrWhlHeatPctSet 为 0～9 或 0x65～0x7F，或 B1 ≤10.5 V 持续 200 ms |
| F6 | 过压、MAT 开路、MAT 短路、过流、过温、NTC 开路或短路。请求产生后 2 ms 内关断高边和低边 |
| F7 | 对应故障恢复：MAT 开路、短路和过流以 10 ms 为周期连续 3 次未检测到；过温和 NTC 故障需要 A2 电压处于 [0.38 V, 4.87 V) 且 MAT 温度 <35 ℃，持续 200 ms |
| F8 | 加热时间片内收到新的有效百分比，本周期累计加热时间未满 150 ms，按新值继续 |

设计要点：

- 高边在加热时间片内的导通时间为 150 ms × StrWhlHeatPctSet%，换算周期占空比为 75% × X%。
- 状态转换只在 1 ms 任务中发生；低边过流时中断立即关断高边和低边并计数，本加热时间片内不再打开；未确认为 MAT 过流时，下一加热时间片重新打开，连续 3 次过流且满足 I/Q 条件后进入 HeatInhibit。
- HeatInhibit 恢复后先回到 HeatOff，满足全部开启条件才重新加热。

### 5.4.3 SWC 通信功能模式 HOD-SWAD-PHOENIX-SWC-00013

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam linetype ortho
hide empty description
left to right direction
state "PowerOff 供电关闭" as Poff
state "Version 版本查询" as Ver
state "Threshold 阈值写入" as Thr
state "Cyclic 周期通信" as Cyc
[*] --> Poff : F1
Poff --> Ver : F2
Ver --> Thr : F3
Ver --> Cyc : F4
Thr --> Cyc : F5
Cyc --> Thr : F6
Cyc --> Poff : F7
Ver --> Poff : F7
Thr --> Poff : F7
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-SWC-00001~00004、HOD-SWRD-PHOENIX-PWR-00001~00004

| 状态 | 说明 |
|---|---|
| PowerOff 供电关闭 | C4 输出关闭，不发送 UART 帧头 |
| Version 版本查询 | C4 打开，向左、右 SWC 各发送 3 帧 0x1A、0x2A 帧头 |
| Threshold 阈值写入 | 发送 3 帧 0x1E、0x2E，之后读取 0x11、0x21 中的写入标志 |
| Cyclic 周期通信 | 20 ms 周期调度 0x10、0x11、0x20、0x21 |

| 转换 | 条件 |
|---|---|
| F1 | 初始化，C4 默认禁能 |
| F2 | 初始化完成且 B1 无故障 |
| F3 | 版本判定为非 V1.0 |
| F4 | 版本判定为 V1.0 |
| F5 | 3 帧阈值报文发送完成 |
| F6 | 应答中的写入标志为 1，且累计写入次数少于 3 次 |
| F7 | B1 ≤6 V 或 ≥18 V 持续 1 s，或进入休眠 |

### 5.4.4 网络管理功能模式 HOD-SWAD-PHOENIX-NM-00006

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam linetype ortho
hide empty description
left to right direction
state "BusSleep 总线休眠" as Bsm
state "RepeatMessage 重复报文" as Rms
state "NormalOperation 正常运行" as Nos
state "ReadySleep 准备休眠" as Rss
state "PrepareBusSleep 预休眠" as Pbs
[*] --> Bsm : F1
Bsm --> Rms : F2
Rms --> Nos : F3
Rms --> Rss : F4
Nos --> Rss : F5
Rss --> Nos : F6
Nos --> Rms : F7
Rss --> Rms : F7
Rss --> Pbs : F8
Pbs --> Rms : F9
Pbs --> Bsm : F10
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-NM-00001~00004

| 状态 | 说明 |
|---|---|
| BusSleep 总线休眠 | 不发送报文，可进入休眠模式 |
| RepeatMessage 重复报文 | 先以 50 ms 间隔发送 20 次立即 NM 报文，再按 640 ms 发送，持续 3200 ms |
| NormalOperation 正常运行 | 本节点请求网络，640 ms 周期发送 NM 报文 |
| ReadySleep 准备休眠 | 本节点已释放网络，不发送 NM 报文，应用报文继续 |
| PrepareBusSleep 预休眠 | 停止应用报文，等待 2000 ms |

| 转换 | 条件 |
|---|---|
| F1 | 网络管理初始化 |
| F2 | 本地网络请求，或收到 NM 报文 0x505 |
| F3 | 3200 ms 到，本节点请求网络 |
| F4 | 3200 ms 到，本节点未请求网络 |
| F5 | 本节点释放网络 |
| F6 | 本节点再次请求网络 |
| F7 | 收到重复报文请求 |
| F8 | 2000 ms 内没有收到 NM 报文 |
| F9 | 收到 NM 报文或本地网络请求 |
| F10 | 2000 ms 到 |

## 5.5 共享资源Shared Resources HOD-SWAD-PHOENIX-SYS-00005

### 5.5.1 硬件资源Hardware Resources

| 硬件资源 HW Resource | 硬件资源使用情况描述 HW Resource Usage Description |
|---|---|
| MAT 电极 A3、A6 | 加热输出和感应采样分时使用，由加热与分时复用组件调度 |
| ADC | 电压、温度、按键和参考电压通道共用，由 5 ms 扫描任务启动，中断保存结果 |
| DFlash 控制器 | 应用参数、DTC、重编程标志共用，擦写由 10 ms 存储任务触发，DTC 在休眠前和清除时写入 |
| 1 ms 定时器 | 调度时基，中断写入，任务只读 |
| GPIO 输出寄存器 | 加热输出（加热任务和过流中断）、SWC 供电、LDO 使能、收发器模式和喂狗信号由不同任务写不同引脚 |
| 看门狗 | 初始化、看门狗任务和休眠流程刷新；冷启动时潜伏故障诊断停止刷新 |

### 5.5.2 软件资源Software Resources

| 数据/缓存 Data/Buffer | 软件资源使用情况说明 SW Resource Usage Description | 位置（RAM/NVM） Location(RAM / NVM) |
|---|---|---|
| UART 接收队列（左、右各 30 字节） | UART 中断写入，SWC 接收任务读出 | RAM |
| UART 线路错误标志 | UART 中断置位，SWC 任务读取并清除 | RAM |
| 低边过流计数 | 端口中断累加并置关断标志，加热任务读取并清零 | RAM |
| ADC 结果缓存 | ADC 中断写入，电压、温度、按键任务读取 | RAM |
| Com 信号缓存 | CAN 中断写接收数据、取发送数据，报文刷新任务读写 | RAM |
| 0x237、0x29F 发送数据与 CRC、计数器 | 报文刷新任务写入，发送触发时读取 | RAM |
| 报文接收超时标志 | 通信任务写入，故障、信号和加热任务读取 | RAM |
| 任务就绪标志和计时器 | 时基中断写入，主循环读取 | RAM |
| 应用参数 RAM 镜像 | 诊断、故障和存储任务读写 | RAM |
| 应用参数记录 | 存储任务写入，初始化读取 | NVM |
| DTC 状态和扩展数据 | 诊断事件管理读写 | RAM、NVM |
| 重编程标志和重编程计数 | 应用程序写入，引导程序读取和清除 | NVM |
| 复位原因标志、看门狗诊断进行中状态 | 复位前写入，启动后读取 | RAM（非初始化区） |
| 任务执行时间和激活间隔 | 调度器写入，看门狗任务读取 | RAM |

## 5.6 预估负载率Estimated Workload HOD-SWAD-PHOENIX-SYS-00006

### 5.6.1 分析最坏情况下的CPU负载率Analyse the Worst case of CPU load HOD-SWAD-PHOENIX-SYS-00007

| 运行模式 | 活动的进程 | 负载特征 |
|---|---|---|
| Init 初始化 | 顺序初始化 | 不参与周期负载计算 |
| Normal 正常，单感应 | 全部周期进程 | 感应采样和算法连续运行 |
| Normal 正常，分时加热并处理诊断会话 | 全部周期进程，CAN 和 UART 中断满负载 | 最坏情况：HOD 时间片内采样算法、故障检测、DTC 上报、诊断响应和 NVM 写入同时活动 |
| Degraded 降级 | 全部周期进程，加热禁能 | 低于最坏情况 |
| CommOff 通信关闭 | 无 CAN 收发 | 低于最坏情况 |
| Normal 到 Sleep 的转换 | 停止应用报文，保存 DTC 和 NVM | 低于最坏情况 |

全部周期任务在 50 ms 整数倍时刻同时就绪的概率由首次延时错开，最坏时刻为 10 ms 任务与 5 ms 任务、1 ms 任务同时就绪。最坏情况负载率的数值为【TBD-待补充：各任务和中断最坏执行时间的实测值】，上限为 60%。

### 5.6.2 CPU负载率测试步骤CPU load measurement steps

采用混合方法：用操作系统后台计数测平均负载，用 GPIO 翻转和逻辑分析仪测任务和中断的最长执行时间。

1. 标定空闲计数：只保留 1 ms 时基中断，关闭全部任务，在后台计数 `u16CntTaskBackground` 每 128 ms 清零前读取一次，取平均值作为满空闲值 N0。
2. 进入最坏工况：B1 为 14 V，0x238 请求加热 100%，全部接收报文按矩阵周期发送，左右 SWC 正常应答，诊断仪保持扩展会话并循环读取 DTC，同时触发一次 NVM 写入。
3. 每 128 ms 在清零前记录后台计数 N，平均负载 = (1 − N / N0) × 100%，连续记录 10 min，取最大值。
4. 在被测任务的入口和出口翻转测试引脚，用逻辑分析仪测量执行时间，记录最大值和平均值；每次只测一个任务，避免多个引脚翻转叠加。
5. 用同样方法测量 CAN、UART、ADC、端口和时基中断的执行时间，按 7.1.1 的最坏触发频率施加激励，并统计 1 ms 窗口内的最大总执行时间。
6. 判定：平均负载峰值不超过 60%；任一任务单次执行时间不超过 1 ms；1 ms 窗口内的总执行时间记录为峰值负载。

后台计数和引脚翻转会增加少量执行时间，先单独测出一次翻转的时间，再从测量结果中扣除。最坏路径通过故障注入和加热边沿对齐覆盖，不采用统计方法推断最大值。

# 6 备选方案及论证Design Alternatives and Justification

备选方案采用 Pugh 矩阵评估。每个标准的权重为 1～3，3 为最重要；方案得分为各标准满足度与权重乘积之和，得分最高者为选定方案。

| 标准满足度 Criteria Fulfillment Degree | 描述 Description |
|---|---|
| +1 | 完全满足标准 |
| 0 | 部分满足标准 |
| -1 | 不满足标准，或需要较大代价才能满足 |

## 6.1 RTOS/调度原则选择RTOS / Scheduling principle Choice

软件包含 1 ms 到 50 ms 的周期任务和少量中断，SRAM 只有 16 KB，需要确定使用协作式调度还是抢占式 RTOS。

### 6.1.1 选择标准Selection Criteria

| 设计标准 Design Criteria | 权重 Weight | 描述 Description |
|---|---|---|
| RAM 占用 | 3 | 调度器和任务堆栈的 RAM 开销 |
| 实时性 | 3 | 1 ms 任务的抖动不超过 1 ms |
| 可验证性 | 2 | 共享数据少，执行顺序确定，便于安全分析 |
| 复用程度 | 2 | 现有平台代码可直接使用 |
| 紧急响应 | 2 | 高优先级任务的抢占能力 |

### 6.1.2 设计方案选择Design Solution Alternatives

| 项目 | 方案 1：平台协作式调度器 HTOS | 方案 2：抢占式 RTOS（OSEK 类） |
|---|---|---|
| 提供商 | 和而泰平台组件 | 第三方 |
| 核 | 单核 | 单核 |
| 可扩展性等级 | 不适用（不是 AUTOSAR OS） | SC1 |
| AUTOSAR 兼容性 | 不要求 | 兼容 OSEK |
| 安全级别 | 随应用按 ASIL B 流程验证 | 需要供应商安全包 |
| 任务抢占 | 无，任务运行到结束 | 支持 |
| 中断嵌套 | 支持，按 NVIC 优先级 | 支持 |
| 堆栈 | 全部任务共用一个堆栈 | 每个任务或优先级独立堆栈 |

### 6.1.3 设计方案的选择和依据Selected Design Solution and Rationale

| 设计标准 Design Criteria | 权重 Weight | 方案#1 Solution #1 | 方案#2 Solution #2 |
|---|---|---|---|
| RAM 占用 | 3 | +1 | -1 |
| 实时性 | 3 | 0 | +1 |
| 可验证性 | 2 | +1 | 0 |
| 复用程度 | 2 | +1 | 0 |
| 紧急响应 | 2 | -1 | +1 |
| 总分 | — | 5 | 2 |

选定方案 1。时基为 1 ms 定时中断，全部任务协作式运行。需要立即响应的过流、UART 和 CAN 事件由中断处理。协作式调度的前提是任务单次执行时间不超过 1 ms，长操作分步执行。

## 6.2 NVM设计选择NVM Design Choice

需要保存应用参数、故障信息、DTC、刷写计数和指纹。MCU 提供 32 KB DFlash 和 2 KB FlexRAM，没有外部 EEPROM。

### 6.2.1 选择标准Selection Criteria

| 设计标准 Design Criteria | 权重 Weight | 描述 Description |
|---|---|---|
| 数据安全 | 3 | 写入过程中掉电不丢失已有数据 |
| 写入寿命 | 3 | 满足 10 年使用的写入次数 |
| 存储占用 | 2 | 占用的 DFlash 和 RAM |
| 复用程度 | 2 | 现有存储组件可直接使用 |

### 6.2.2 设计方案选择Design Solution Alternatives

- 方案 1：在 DFlash 中软件管理主区和备份区，每区 32 条记录循环写入，每条记录带校验和。
- 方案 2：使用 FlexRAM 的硬件 EEPROM 仿真，数据写入 FlexRAM 后由硬件存储。

### 6.2.3 设计方案的选择和依据Selected Design Solution and Rationale

| 设计标准 Design Criteria | 权重 Weight | 方案#1 Solution #1 | 方案#2 Solution #2 |
|---|---|---|---|
| 数据安全 | 3 | +1 | 0 |
| 写入寿命 | 3 | 0 | +1 |
| 存储占用 | 2 | 0 | -1 |
| 复用程度 | 2 | +1 | -1 |
| 总分 | — | 5 | -1 |

选定方案 1。主区和备份区满足双份存储要求；循环写入把擦除次数降为写入次数的 1/32；硬件仿真需要占用 DFlash 作为备份空间，而 DFlash 已全部分配。

## 6.3 通信组件MBR（购买再利用）的选择Communication Component MBR(Make-buy-reuse) Choice

CAN FD 通信、网络管理和 UDS 诊断有完整的规范，需要确定自行开发还是采购协议栈。

### 6.3.1 设计标准Selection Criteria

| 设计标准 Design Criteria | 权重 Weight | 描述 Description |
|---|---|---|
| 规范符合性 | 3 | 符合 AUTOSAR CAN NM、ISO 14229 和 ISO 15765 |
| 开发周期 | 2 | 达到可集成状态的时间 |
| 成本 | 2 | 采购或开发费用 |
| 配置维护 | 1 | 通信矩阵变化后的更新工作量 |

### 6.3.2 设计方案选择Design Solution Alternatives

- 方案 1：采购恒润科技 AUTOSAR 4.2.2 通信和诊断协议栈，由工具根据通信矩阵生成配置。
- 方案 2：自行开发通信、网络管理和诊断组件。

### 6.3.3 设计方案的选择和依据Selected Design Solution and Rationale

| 设计标准 Design Criteria | 权重 Weight | 方案#1 Solution #1 | 方案#2 Solution #2 |
|---|---|---|---|
| 规范符合性 | 3 | +1 | -1 |
| 开发周期 | 2 | +1 | -1 |
| 成本 | 2 | -1 | +1 |
| 配置维护 | 1 | +1 | 0 |
| 总分 | — | 4 | -3 |

选定方案 1。协议栈和引导程序采用同一供应商，应用侧通过信号接口和回调使用协议栈。UART 通信使用 SWC 模块专用协议，由本项目自行开发。

## 6.4 软件架构选择Software Architecture choice

需要确定采用自定义分层架构，还是完整的 AUTOSAR 经典平台架构（RTE、AUTOSAR OS 和全套基础软件）。软件需求没有提出 AUTOSAR 架构要求。

### 6.4.1 选择标准Selection Criteria

| 设计标准 Design Criteria | 权重 Weight | 描述 Description |
|---|---|---|
| 资源占用 | 3 | 在 184 KB 应用区和 16 KB SRAM 内实现全部功能 |
| 复用程度 | 3 | 现有应用、驱动和平台组件可直接使用 |
| 开发周期 | 2 | 完成移植、配置和验证的时间 |
| 标准化和可移植性 | 2 | 接口标准化，应用与硬件分离 |
| 成本 | 2 | 工具链和基础软件费用 |

### 6.4.2 设计方案选择Design Solution Alternatives

- 方案 1：自定义分层架构。应用、服务、硬件抽象、微控制器抽象和芯片支持分层，跨组件访问经接口门面；通信和诊断协议栈作为外购组件集成在服务层。
- 方案 2：AUTOSAR 经典平台架构。应用按软件组件开发，经 RTE 通信，采用 AUTOSAR OS 和全套基础软件。

### 6.4.3 设计方案的选择和依据Selected Design Solution and Rationale

| 设计标准 Design Criteria | 权重 Weight | 方案#1 Solution #1 | 方案#2 Solution #2 |
|---|---|---|---|
| 资源占用 | 3 | +1 | -1 |
| 复用程度 | 3 | +1 | -1 |
| 开发周期 | 2 | +1 | -1 |
| 标准化和可移植性 | 2 | 0 | +1 |
| 成本 | 2 | +1 | -1 |
| 总分 | — | 10 | -8 |

选定方案 1，不采用 AUTOSAR 架构。协议栈虽然符合 AUTOSAR 4.2.2，但只作为外购的通信和诊断组件使用，应用组件不经 RTE 通信，调度采用平台协作式调度器。产品没有变体，不设产品线适配层。

# 7 架构设计Architectural Design

## 7.1 实时架构Real Time Architecture

软件由 6 类中断和 21 个周期任务组成。中断只做数据搬移、计数和置标志，低边过流中断另外直接关断加热输出，业务处理全部在任务中完成。

### 7.1.1 中断Interrupts HOD-SWAD-PHOENIX-SYS-00008

| 中断 | 中断源 | 进程 | 优先级 * | 触发 | 处理内容 |
|---|---|---|---|---|---|
| ISR_PORT | PORTA，PA1 低边过流 | P_OC | 1 | 下降沿 | 关断加热高边和低边，过流计数加 1 |
| ISR_UART | UART0、UART1 接收和线路错误 | P_UARTRX | 1 | 接收完成、线路错误 | 字节入队，记录错误类型 |
| ISR_TICK | 1 ms 定时中断（SysTick） | P_TICK | 2 | 周期 1 ms | 任务计时，置就绪标志 |
| ISR_CAN | FlexCAN 收发、总线关断 | P_CANISR | 2 | 报文收发、总线关断 | 接收指示、发送确认 |
| ISR_ADC | ADC 转换完成 | P_ADC | 2 | 转换完成 | 保存转换结果 |
| ISR_FAULT | HardFault、NMI（含 FHU 的 NMI 反应） | 安全复位 | 固定最高 | 内核异常、越权访问、安全机制报警 | 关断加热高边和低边，记录复位原因并复位 |

\* 数值越小优先级越高（范围 0～3）。DMA、LPTMR、MFT、CMU、FHU、TOUCH 中断不使能；内部看门狗不使能中断，超时直接复位。FHU 故障通道的反应配置为 NMI 或芯片复位，其余通道的状态由 T_FLT 周期读取。

各中断的最坏触发频率如下，用于任务运行时间和 CPU 负载分析：

| 中断 | 最坏触发频率（次/s） | 依据 |
|---|---|---|
| ISR_PORT | 5 | 过流后本加热时间片内不再打开输出，每 200 ms 周期最多 1 次 |
| ISR_UART | 3490 | 19200 bit/s、每字节 11 bit，每通道最多 1745 字节/s，两个通道 |
| ISR_TICK | 1000 | 1 ms 周期 |
| ISR_CAN | 接收 192、发送 180，另加网络管理报文 20 和诊断报文 50 | 应用报文按通信矩阵周期；立即 NM 报文间隔 50 ms；诊断连续帧 STmin 20 ms |
| ISR_ADC | 2200 | 5 ms 扫描一轮，11 个通道，按每通道 1 次计 |
| ISR_FAULT | 单次 | 发生后复位，不重复触发 |

将进程分配给中断而不是任务的理由：

- 过流需要在 2 ms 内关断加热并逐次计数，1 ms 任务查询的余量不足，且会漏掉两次查询之间的过流；
- UART 每 0.57 ms 可收到一个字节，接收寄存器只能保存一个字节，任务抖动会造成溢出；
- CAN 收发和 ADC 转换完成由硬件触发，用中断避免任务等待；
- 时基需要固定的 1 ms 间隔。

### 7.1.2 循环任务Cyclic Tasks HOD-SWAD-PHOENIX-SYS-00009

| 任务 | 入口函数 | 进程 | 触发类型 | 周期 (ms) | 偏移量 (ms) | 优先级 * |
|---|---|---|---|---|---|---|
| T_HOD | `AALGO_vidAlgoMainFunction` | P_HOD | 调度表 | 1 | 1 | 相同 |
| T_HEAT | `AHODM_vidMainFunction` | P_HEAT | 调度表 | 1 | 0 | 相同 |
| T_SWCR | `HSWC_vidHodSwcRxMainFun` | P_SWCRX | 调度表 | 1 | 0 | 相同 |
| T_SWCC | `HSWC_vidHodSwcComMainFun` | P_SWC | 调度表 | 5 | 0 | 相同 |
| T_ADC | `DADC_vidMainFunction` | P_ADC | 调度表 | 5 | 5 | 相同 |
| T_VLTU | `HVLT_vidRunnableUpdtUnfiltered` | P_VLT | 调度表 | 5 | 0 | 相同 |
| T_VLTF | `HVLT_vidRunnableUpdtFiltered` | P_VLT | 调度表 | 5 | 0 | 相同 |
| T_TRAG | `HTEMPRAG_vidHandleTempRange` | P_TMP | 调度表 | 5 | 0 | 相同 |
| T_E2E | `DIAP_vidE2eMainFunction` | P_E2E | 调度表 | 5 | 5 | 相同 |
| T_NVM | `HNVM_vidMainFunction` | P_NVM | 调度表 | 5 | 2 | 相同 |
| T_CAN | `DIAP_vidCanMainFunction` | P_CAN | 调度表 | 10 | 1 | 相同 |
| T_DIAG | `DIAP_vidUdsMainFuntion` | P_DIAG | 调度表 | 10 | 5 | 相同 |
| T_FLT | `AFAULTM_vidFaultManageMainFunction` | P_FLT | 调度表 | 10 | 1 | 相同 |
| T_DTC | `AMSG_vidDetectDtcMainFunction` | P_DTC | 调度表 | 10 | 10 | 相同 |
| T_KEY | `HKEY_vidKeyMainFunction` | P_KEY | 调度表 | 10 | 0 | 相同 |
| T_TMPU | `HTEMP_vidRunnableUpdtUnfiltered` | P_TMP | 调度表 | 10 | 2 | 相同 |
| T_NVMW | `DMEM_vidWriteEmulatedEepromScheduler` | P_NVM | 调度表 | 10 | 0 | 相同 |
| T_NVMD | `DMEM_vidLowLevelDriver` | P_NVM | 调度表 | 10 | 0 | 相同 |
| T_TMPF | `HTEMP_vidRunnableUpdtFiltered` | P_TMP | 调度表 | 20 | 2 | 相同 |
| T_WDG | `DWDG_vidTrigger`、`SWDM_vidRunnable` | P_WDG | 调度表 | 20 | 0 | 相同 |
| T_INFO | `DIAP_vidDvMsgMainFuntion` | P_INFO | 调度表 | 50 | 0 | 相同 |

\* 全部任务在同一就绪队列中按就绪先后执行，不抢占。

调度规则：

- 1 ms 定时中断更新任务计时，到期的任务进入就绪队列，主循环依次执行。
- 任务单次执行时间不超过 1 ms，由任务存活监控检查。感应转换、NVM 擦写和运行期自检拆成步骤，每个周期执行一步。
- 运行期自检在 T_FLT 中每 10 ms 推进一步，分 20 步，200 ms 完成一轮。
- 任务到期时把任务号写入就绪队列；上一次激活还没有执行时，新的激活继续排队。就绪队列深度大于任务总数，队列满时在下一个 1 ms 重试。

信号从输入到输出的延迟：

| 路径 | 经过的任务 | 最大延迟 |
|---|---|---|
| 0x238 HODFuncReq_CAN → 0x237 HODSts_CAN | T_CAN、T_E2E、T_E2E、报文周期 | 10 + 5 + 5 + 100 = 120 ms |
| 0x238 StrWhlHeatCmd → 0x237 StrWhlHeatSts | T_CAN、T_E2E、T_HEAT、T_E2E、报文周期（供电电压已满足） | 10 + 5 + 1 + 5 + 100 = 121 ms |
| 感应变化 → 0x237 HODSts_CAN（分时加热） | 加热时间片 150 ms、判定持续时间 20 ms（T_HOD）、T_E2E、报文周期 | 150 + 20 + 5 + 100 = 275 ms |
| UART 0x11 按键 → 0x29F | UART 周期 20 ms、T_SWCR、T_SWCC、T_E2E、报文周期 | 20 + 1 + 5 + 5 + 20 = 51 ms |
| 0x173 BackLiDutyCycCmd → UART 0x10、0x20 | T_CAN、T_SWCC、UART 周期 | 10 + 5 + 20 = 35 ms |
| 故障确认 → 0x237 HODErrSts_CAN | T_FLT、T_E2E、报文周期 | 10 + 5 + 100 = 115 ms |
| 故障确认 → 0x29F SWCFailSts | T_FLT、T_E2E、报文周期 | 10 + 5 + 20 = 35 ms |
| 低边过流 → 高边、低边关断 | ISR_PORT | 中断响应，<2 ms |
| 加热禁能请求 → 高边、低边关断 | T_HEAT | 1 ms，<2 ms |

总线信号路径都小于 500 ms；加热关断小于 2 ms；故障上报满足 0x237 不超过 299 ms、0x29F 不超过 99 ms 的安全要求。

### 7.1.3 最坏情况下的CPU负载计算Worst case CPU load calculation HOD-SWAD-PHOENIX-SYS-00010

| 进程类别 | 激活频率（次/s） | 最坏执行时间 | 负载 |
|---|---|---|---|
| 1 ms 任务：T_HOD、T_HEAT、T_SWCR | 3 × 1000 | 按 5.6.2 测量 | 测量后计算 |
| 5 ms 任务：7 个 | 7 × 200 | 按 5.6.2 测量 | 测量后计算 |
| 10 ms 任务：8 个 | 8 × 100 | 按 5.6.2 测量 | 测量后计算 |
| 20 ms 任务：T_TMPF、T_WDG | 2 × 50 | 按 5.6.2 测量 | 测量后计算 |
| 50 ms 任务：T_INFO | 20 | 按 5.6.2 测量 | 测量后计算 |
| ISR_TICK | 1000 | 按 5.6.2 测量 | 测量后计算 |
| ISR_UART | 3490 | 按 5.6.2 测量 | 测量后计算 |
| ISR_CAN | 442 | 按 5.6.2 测量 | 测量后计算 |
| ISR_ADC | 2200 | 按 5.6.2 测量 | 测量后计算 |
| ISR_PORT | 5 | 按 5.6.2 测量 | 测量后计算 |
| 合计 | — | — | 【TBD-待补充：最坏情况 CPU 负载率，由任务和中断实测时间计算】，上限 60% |

负载 = Σ（激活频率 × 最坏执行时间）。

### 7.1.4 共享资源保护Shared Resources Protection HOD-SWAD-PHOENIX-SYS-00011

任务之间不抢占，任务与任务共享的数据不需要互斥保护。需要保护的是中断与任务共享的数据，以及应用程序与引导程序共享的数据。

#### 7.1.4.1 硬件资源Hardware Resources

| 硬件资源 HW Resource | 保护分析 Protection Analysis |
|---|---|
| MAT 电极 A3、A6 | 需要保护。加热和采样同时进行会损坏采样结果，由分时状态机保证互斥 |
| ADC | 不需要保护。只有 T_ADC 启动转换，中断只写结果 |
| DFlash 控制器 | 需要保护。多个组件可能请求擦写，由存储组件串行执行 |
| 1 ms 定时器 | 不需要保护。中断写入，任务读取 32 位以内的数据为单次访问 |
| GPIO 输出寄存器 | 不需要保护。使用置位和清零寄存器，单次写入只影响一个引脚 |
| 加热高边、低边引脚 | 需要保护。加热任务打开输出时，过流中断可能要求关断 |
| 看门狗 | 需要保护。刷新序列由两次写入组成，中断不能插入其他刷新；潜伏故障诊断期间要停止刷新 |

| 硬件资源 | 保护机制 | 分配的组件 |
|---|---|---|
| MAT 电极 A3、A6 | 分时状态机：先停采样再开加热，先关加热再启动采样 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-HOD-00001 |
| DFlash 控制器 | 擦写请求排队，每次只执行一个操作；驱动返回忙状态时上层等待下一周期 | HOD-SWAD-PHOENIX-NVM-00001、HOD-SWAD-PHOENIX-EEP-00001 |
| 看门狗 | 刷新序列在临界区内执行，只有 T_WDG、初始化和休眠流程调用；诊断由看门狗驱动自身控制停喂 | HOD-SWAD-PHOENIX-WDG-00001 |
| 加热高边、低边引脚 | 过流中断置关断标志后写引脚；加热任务打开输出前在临界区内检查该标志 | HOD-SWAD-PHOENIX-HEAT-00001 |

#### 7.1.4.2 软件资源Software Resources

| 数据/缓存 Data/Buffer | 保护分析 Protection Analysis |
|---|---|
| UART 接收队列 | 需要保护。中断写、任务读，读写指针可能同时变化 |
| UART 线路错误标志 | 需要保护。任务清除时中断可能置位 |
| 低边过流计数 | 需要保护。任务清零时中断可能累加 |
| ADC 结果缓存 | 不需要保护。16 位数据单次写入，任务读取的是最近一次完整结果 |
| Com 信号缓存 | 需要保护。多字节信号在中断和任务间传递 |
| 0x237、0x29F 发送数据与 CRC、计数器 | 需要保护。数据和 CRC 必须来自同一次刷新 |
| 报文接收超时标志 | 不需要保护。单字节标志，只由通信任务写入 |
| 任务就绪标志和计时器 | 需要保护。主循环清除时中断可能置位 |
| 应用参数 RAM 镜像 | 不需要保护。只在任务中访问 |
| 应用参数记录 | 需要保护。写入过程中可能掉电 |
| DTC 状态和扩展数据 | 需要保护。写入过程中可能掉电 |
| 重编程标志和重编程计数 | 需要保护。跨映像传递，写入过程中可能掉电 |
| 复位原因标志、看门狗诊断进行中状态 | 需要保护。上电后内容随机 |
| 任务执行时间和激活间隔 | 不需要保护。调度器和看门狗任务都在主循环中运行 |

| 数据/缓存 | 保护机制 | 分配的组件 |
|---|---|---|
| UART 接收队列、线路错误标志 | 单生产者单消费者队列；取出和清除操作在临界区内完成 | HOD-SWAD-PHOENIX-SWC-00001 |
| 低边过流计数 | 任务读取并清零时进入临界区 | HOD-SWAD-PHOENIX-HEAT-00001 |
| Com 信号缓存 | 协议栈内部临界区 | HOD-SWAD-PHOENIX-COM-00001 |
| 0x237、0x29F 发送数据 | 写入期间置忙标志，忙时推迟本次发送 | HOD-SWAD-PHOENIX-E2E-00001 |
| 任务就绪标志和计时器 | 临界区 | HOD-SWAD-PHOENIX-OS-00001 |
| 应用参数记录 | 校验和、主区和备份区先后写入 | HOD-SWAD-PHOENIX-NVM-00001 |
| DTC 状态和扩展数据 | 数据校验，写入完成后再休眠 | HOD-SWAD-PHOENIX-DEM-00001 |
| 重编程标志和重编程计数 | 固定标志值 0xA5A5A5A5，写后回读 | HOD-SWAD-PHOENIX-BRQ-00001 |
| 复位原因标志、看门狗诊断进行中状态 | 数据与反码同时保存并校验，与硬件复位状态寄存器一起判断 | HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-WDG-00001 |

## 7.2 静态架构Static Architecture

### 7.2.1 分层架构Layered Architecture

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam packageStyle rectangle
skinparam linetype ortho
skinparam rectangle {
  BorderColor #555555
}
package "应用层" as LAPP {
  rectangle "离手检测" as HOD #E2F0D9
  rectangle "加热与分时复用" as HEAT #E2F0D9
  rectangle "故障管理" as FLT #E2F0D9
  rectangle "报文信号与诊断数据" as MSG #E2F0D9
  rectangle "应用报文刷新与端到端保护" as E2E #E2F0D9
  rectangle "通信诊断调度与休眠" as DIA #E2F0D9
}
package "服务层" as LSVC {
  rectangle "任务调度" as OS #DDEBF7
  rectangle "启动编排" as SMI #DDEBF7
  rectangle "任务存活监控" as SWD #DDEBF7
  rectangle "CAN 通信协议栈" as COM #FCE4D6
  rectangle "CAN 网络管理" as NM #FCE4D6
  rectangle "UDS 诊断服务" as DCM #FCE4D6
  rectangle "诊断事件管理" as DEM #FCE4D6
  rectangle "非易失存储" as NVM #E2F0D9
  rectangle "编程请求" as BRQ #FCE4D6
}
package "硬件抽象层" as LHAL {
  rectangle "电压监测" as VLT #DDEBF7
  rectangle "温度监测" as TMP #DDEBF7
  rectangle "SWC 开关通信与识别" as SWC #E2F0D9
  rectangle "物理按键监测" as KEY #E2F0D9
  rectangle "感应触摸库" as TCH #FCE4D6
  rectangle "数字输出" as DIO #DDEBF7
}
package "微控制器抽象层" as LMCAL {
  rectangle "ADC 驱动" as ADC #DDEBF7
  rectangle "CAN 控制器驱动" as CAN #FCE4D6
  rectangle "DFlash 驱动" as EEP #DDEBF7
  rectangle "中断管理" as ISR #DDEBF7
  rectangle "时钟、复位与时基" as MCU #DDEBF7
  rectangle "MCU 安全机制" as MFS #DDEBF7
  rectangle "端口驱动" as PORT #DDEBF7
  rectangle "UART 驱动" as UART #DDEBF7
  rectangle "看门狗驱动" as WDG #DDEBF7
}
package "芯片支持层" as LCHIP {
  rectangle "芯片外设驱动库" as SDK #FCE4D6
  rectangle "芯片功能安全库" as SAF #FCE4D6
}
package "横切层" as LCOM {
  rectangle "接口门面与协议栈集成" as IFC #E2F0D9
  rectangle "公共基础库" as LIB #DDEBF7
}
package "引导程序层" as LBOOT {
  rectangle "引导程序" as BOOT #FCE4D6
}
LAPP -down-> LSVC
LAPP -down-> LHAL
LAPP -down-> LMCAL
LSVC -down-> LHAL
LSVC -down-> LMCAL
LSVC -down-> LCHIP
LHAL -down-> LMCAL
LHAL -down-> LCHIP
LMCAL -down-> LCHIP
LBOOT -down-> LCHIP
@enduml
```

颜色表示组件类型：绿色为 Dev（本项目开发），蓝色为 Reused（复用平台组件并修改），橙色为 COTS（外购组件）。横切层可被各层使用，图中不画连线。

**分层规则**

| 规则 | 内容 |
|---|---|
| 单向 | 只允许上层使用下层，下层不能直接调用上层 |
| 不越层 | 跨层访问只限于下表列出的结构边，未列出的都不允许 |
| 层内隔离 | 同层组件不直接包含对方的头文件，协作经接口门面 |
| 下层通知上层 | 使用接口门面登记的回调，回调在下层上下文中执行，只置标志和拷贝数据 |
| 横切层 | 各层都可以使用；横切层不包含业务逻辑，不使用其他层的组件 |
| 引导程序 | 与应用程序独立链接，不共用代码和 RAM 数据，只通过 DFlash 标志交互 |

**允许的结构边**

| 源层 | 目标层 | 用途 |
|---|---|---|
| 应用层 | 服务层 | 使用通信、网络管理、诊断和存储服务 |
| 应用层 | 硬件抽象层 | 读取电压、温度、按键和 SWC 状态，控制输出 |
| 应用层 | 微控制器抽象层 | 查询 ADC、看门狗和 MCU 故障状态，读取过流引脚，切换收发器模式 |
| 服务层 | 硬件抽象层 | 启动编排初始化电压和温度监测 |
| 服务层 | 微控制器抽象层 | 使用 CAN、DFlash、看门狗、复位和时基驱动 |
| 服务层 | 芯片支持层 | 启动编排配置系统时钟 |
| 硬件抽象层 | 微控制器抽象层 | 使用 ADC、UART 和端口驱动 |
| 硬件抽象层 | 芯片支持层 | 感应触摸库访问 TOUCH 外设 |
| 微控制器抽象层 | 芯片支持层 | 使用芯片外设驱动库和功能安全库 |
| 引导程序层 | 芯片支持层 | 引导程序使用芯片外设驱动库 |

**拒绝的接口**

| 接口 | 原因 |
|---|---|
| 应用层 → 芯片支持层 | 应用不能访问寄存器，更换芯片时应用代码不变 |
| 硬件抽象层 → 服务层、应用层 | 避免形成循环；存活指示和数据请求经接口门面 |
| 微控制器抽象层 → 硬件抽象层、应用层 | 中断数据经接口门面回调上报 |
| 应用程序 → 引导程序 | 两个映像不互相调用函数，只通过 DFlash 标志交互 |

### 7.2.2 开发视图和用例视图Development view and use case view

**开发视图**

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
folder "HOD_Phoenix/Source" as SRC {
  folder "APP" as D1 {
    file "AALGO、AHODM、FAULTM\nAMSG、E2E、DIAP" as F1
  }
  folder "BSW" as D2 {
    file "Bsw、Callout、Config、Crc、DMEM" as F2
  }
  folder "HAL" as D3 {
    file "HVLT、HTEMP、HTEMPRAG、HSWC\nHKEY、HNVM、HTOUCH、HDIO、LDEM" as F3
  }
  folder "MCAL" as D4 {
    file "Adc、Can、Eep、ISR、Mcu、Gpt\nMFS、Port、UART、Wdg" as F4
  }
  folder "Platform" as D5 {
    file "HTOS、SWC_ASPU、SWC_SMIC、SWC_SWDM\nCVM012x、LFIL、LMATH、Util" as F5
  }
}
folder "bootloader" as BL {
  file "引导程序工程" as F6
}
D1 ..> D2
D1 ..> D3
D1 ..> D4
D2 ..> D4
D3 ..> D4
D4 ..> D5
BL ..> D5 : 使用同一版本 SDK
@enduml
```

| 目录 | 内容 | 对应的层 | 构建产物 |
|---|---|---|---|
| `APP` | 应用组件，每个模块含 `_prg.c`、`_cfg.c`、`_int.h`、`_cfg.h`、`_priv.h` | 应用层 | 应用程序映像 |
| `BSW` | 协议栈、回调、配置、CRC 和存储调度 | 服务层、横切层 | 应用程序映像 |
| `HAL` | 板级硬件抽象、存储管理和接口门面头文件 | 硬件抽象层、服务层、横切层 | 应用程序映像 |
| `MCAL` | 片上外设驱动和安全机制 | 微控制器抽象层、芯片支持层 | 应用程序映像 |
| `Platform` | 调度器、启动编排、存活监控、SDK 和公共库 | 服务层、芯片支持层、横切层 | 应用程序映像 |
| `bootloader` | 引导程序工程 | 引导程序层 | 引导程序映像 |

使用 IAR 工具链，应用程序和引导程序是两个独立工程，各有链接脚本。

**用例视图**

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
left to right direction
actor "驾驶员" as DRV
actor "整车控制器 ZONE" as ZONE
actor "售后与产线诊断仪" as TOOL
rectangle "HOD 软件" as SW {
  usecase "识别离手状态" as U1
  usecase "方向盘加热" as U2
  usecase "识别左右开关按键" as U3
  usecase "调节开关背光" as U4
  usecase "报告故障和降级" as U5
  usecase "网络休眠与唤醒" as U6
  usecase "诊断与读取数据" as U7
  usecase "软件刷写" as U8
}
DRV --> U1
DRV --> U3
ZONE --> U1
ZONE --> U2
ZONE --> U4
U5 --> ZONE
ZONE --> U6
TOOL --> U7
TOOL --> U8
U1 ..> U5 : 包含
U2 ..> U5 : 包含
U3 ..> U5 : 包含
@enduml
```

| 用例 | 参与者 | 前提 | 结果 | 时序 |
|---|---|---|---|---|
| 识别离手状态 | 驾驶员、ZONE | 初始化完成，HODFuncReq_CAN=0x1 | 0x237 HODSts_CAN | 9.4.2 |
| 方向盘加热 | ZONE | B1 处于 11～16 V，无加热故障 | 加热输出，0x237 加热状态和温度 | 9.4.3 |
| 识别左右开关按键 | 驾驶员 | SWC 供电正常 | 0x29F、0x04D 按键信号 | 9.4.6 |
| 调节开关背光 | ZONE | SWC 通信正常 | UART 0x10、0x20 背光占空比 | 9.4.7 |
| 报告故障和降级 | ZONE | — | HODErrSts_CAN、StrWhlHeatErr、SWCFailSts、DTC | 9.4.4、9.4.10 |
| 网络休眠与唤醒 | ZONE | 网络管理条件成立 | 停止通信并下电，CAN 唤醒后重新上电初始化 | 9.2、9.3 |
| 诊断与读取数据 | 诊断仪 | 供电允许通信 | 诊断响应 0x6AA | 9.4.12 |
| 软件刷写 | 诊断仪 | 供电和车速满足条件 | 新的应用程序 | 9.4.13 |

### 7.2.3 组件定义Components Definition

软件共有 35 个组件。下表给出全部组件的编号、所属层、依赖和需求分配，后面各小节按子系统给出类型、开发方法、ASIL 等级和资源。产品没有软件变体。

| 组件ID | 组件名 | 层 | 描述 | 依赖 | 实现需求 |
|---|---|---|---|---|---|
| HOD-SWAD-PHOENIX-HOD-00001 | 离手检测 `AALGO` | 应用层 | 采集 MAT 感应数据，建立空盘基准，做滤波、温度补偿和阈值迟滞判定，输出 Hands On / Hands Off 状态，并提供感应 I/Q、TOUCH 故障和采样超时状态。 | HOD-SWAD-PHOENIX-TCH-00001、HOD-SWAD-PHOENIX-TMP-00001、HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001 | HOD-SWRD-PHOENIX-MCU-00001、HOD-SWRD-PHOENIX-MCU-00004、HOD-SWRD-PHOENIX-MCU-00006、HOD-SWRD-PHOENIX-IN-00006、HOD-SWRD-PHOENIX-HOD-00001、HOD-SWRD-PHOENIX-HOD-00002、HOD-SWRD-PHOENIX-HOD-00003、HOD-SWRD-PHOENIX-HOD-00004、HOD-SWRD-PHOENIX-HOD-00005、HOD-SWRD-PHOENIX-HOD-00006、HOD-SWRD-PHOENIX-HOD-00008、HOD-SWRD-PHOENIX-HOD-00009、HOD-SWRD-PHOENIX-HOD-00010、HOD-SWRD-PHOENIX-HEAT-00006、HOD-SWRD-PHOENIX-TDM-00004、HOD-SWRD-PHOENIX-TDM-00005、HOD-SWRD-PHOENIX-DIAG-00006、HOD-SWRD-PHOENIX-DIAG-00007、HOD-SWRD-PHOENIX-DIAG-00008、HOD-SWRD-PHOENIX-DIAG-00009、HOD-SWRD-PHOENIX-DIAG-00015、HOD-SWRD-PHOENIX-DIAG-00016、HOD-SWRD-PHOENIX-NVM-00004 |
| HOD-SWAD-PHOENIX-HEAT-00001 | 加热与分时复用 `AHODM` | 应用层 | 以 200 ms 为周期调度加热时间片和 HOD 时间片，判断加热开启和关闭条件，按请求百分比输出占空比，监测 MAT 开路、短路、过流和过温，给出加热状态、温度和加热故障码。 | HOD-SWAD-PHOENIX-TMP-00001、HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-DIO-00001、HOD-SWAD-PHOENIX-PORT-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001 | HOD-SWRD-PHOENIX-MCU-00001、HOD-SWRD-PHOENIX-IN-00007、HOD-SWRD-PHOENIX-OUT-00002、HOD-SWRD-PHOENIX-OUT-00003、HOD-SWRD-PHOENIX-HEAT-00001、HOD-SWRD-PHOENIX-HEAT-00002、HOD-SWRD-PHOENIX-HEAT-00003、HOD-SWRD-PHOENIX-HEAT-00004、HOD-SWRD-PHOENIX-HEAT-00005、HOD-SWRD-PHOENIX-HEAT-00006、HOD-SWRD-PHOENIX-HEAT-00007、HOD-SWRD-PHOENIX-HEAT-00008、HOD-SWRD-PHOENIX-HEAT-00009、HOD-SWRD-PHOENIX-TDM-00001、HOD-SWRD-PHOENIX-TDM-00002、HOD-SWRD-PHOENIX-TDM-00003、HOD-SWRD-PHOENIX-TDM-00004、HOD-SWRD-PHOENIX-TDM-00005、HOD-SWRD-PHOENIX-PWR-00007、HOD-SWRD-PHOENIX-PWR-00008、HOD-SWRD-PHOENIX-DIAG-00006、HOD-SWRD-PHOENIX-DIAG-00013、HOD-SWRD-PHOENIX-DIAG-00014、HOD-SWRD-PHOENIX-DIAG-00015、HOD-SWRD-PHOENIX-DIAG-00016、HOD-SWRD-PHOENIX-DIAG-00017、HOD-SWRD-PHOENIX-DIAG-00018、HOD-SWRD-PHOENIX-DIAG-00029、HOD-SWRD-PHOENIX-SAFE-00006、HOD-SWRD-PHOENIX-SYS-00007 |
| HOD-SWAD-PHOENIX-FLT-00001 | 故障管理 `FAULTM` | 应用层 | 周期查询各组件的故障状态，按优先级仲裁 HODErrSts_CAN，给出 HODRespErr_CAN、SWCFailSts 和通信故障，请求 LDO 关断，并提供进入编程会话的条件判断。 | HOD-SWAD-PHOENIX-NVM-00001、HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-KEY-00001、HOD-SWAD-PHOENIX-TMP-00001、HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-DIO-00001、HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001 | HOD-SWRD-PHOENIX-MCU-00005、HOD-SWRD-PHOENIX-MCU-00006、HOD-SWRD-PHOENIX-MCU-00008、HOD-SWRD-PHOENIX-OUT-00004、HOD-SWRD-PHOENIX-HOD-00007、HOD-SWRD-PHOENIX-PWR-00005、HOD-SWRD-PHOENIX-PWR-00006、HOD-SWRD-PHOENIX-PWR-00007、HOD-SWRD-PHOENIX-PWR-00008、HOD-SWRD-PHOENIX-PWR-00010、HOD-SWRD-PHOENIX-PWR-00011、HOD-SWRD-PHOENIX-DIAG-00001、HOD-SWRD-PHOENIX-DIAG-00002、HOD-SWRD-PHOENIX-DIAG-00003、HOD-SWRD-PHOENIX-DIAG-00004、HOD-SWRD-PHOENIX-DIAG-00005、HOD-SWRD-PHOENIX-DIAG-00006、HOD-SWRD-PHOENIX-DIAG-00007、HOD-SWRD-PHOENIX-DIAG-00008、HOD-SWRD-PHOENIX-DIAG-00009、HOD-SWRD-PHOENIX-DIAG-00010、HOD-SWRD-PHOENIX-DIAG-00011、HOD-SWRD-PHOENIX-DIAG-00012、HOD-SWRD-PHOENIX-DIAG-00013、HOD-SWRD-PHOENIX-DIAG-00015、HOD-SWRD-PHOENIX-DIAG-00016、HOD-SWRD-PHOENIX-DIAG-00017、HOD-SWRD-PHOENIX-DIAG-00018、HOD-SWRD-PHOENIX-DIAG-00019、HOD-SWRD-PHOENIX-DIAG-00020、HOD-SWRD-PHOENIX-DIAG-00021、HOD-SWRD-PHOENIX-DIAG-00022、HOD-SWRD-PHOENIX-DIAG-00023、HOD-SWRD-PHOENIX-DIAG-00024、HOD-SWRD-PHOENIX-DIAG-00026、HOD-SWRD-PHOENIX-DIAG-00027、HOD-SWRD-PHOENIX-DIAG-00028、HOD-SWRD-PHOENIX-DIAG-00029、HOD-SWRD-PHOENIX-SAFE-00001、HOD-SWRD-PHOENIX-SAFE-00009、HOD-SWRD-PHOENIX-SYS-00007 |
| HOD-SWAD-PHOENIX-MSG-00001 | 报文信号与诊断数据 `AMSG` | 应用层 | 判定 HODSts_CAN 输出值，监控 CAN 报文接收超时，按供电电压判断通信使能，执行 DTC 检测和上报，提供 DID、例程和刷写前置条件数据，组织 0x7CC 信息报文，并给出休眠请求。 | HOD-SWAD-PHOENIX-COM-00001、HOD-SWAD-PHOENIX-NM-00001、HOD-SWAD-PHOENIX-DCM-00001、HOD-SWAD-PHOENIX-DEM-00001、HOD-SWAD-PHOENIX-NVM-00001、HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-KEY-00001、HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-TMP-00001、HOD-SWAD-PHOENIX-EEP-00001、HOD-SWAD-PHOENIX-MCU-00001、HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001 | HOD-SWRD-PHOENIX-MCU-00009、HOD-SWRD-PHOENIX-HOD-00005、HOD-SWRD-PHOENIX-HOD-00006、HOD-SWRD-PHOENIX-HOD-00007、HOD-SWRD-PHOENIX-PWR-00001、HOD-SWRD-PHOENIX-PWR-00002、HOD-SWRD-PHOENIX-PWR-00003、HOD-SWRD-PHOENIX-PWR-00004、HOD-SWRD-PHOENIX-PWR-00009、HOD-SWRD-PHOENIX-PWR-00010、HOD-SWRD-PHOENIX-PWR-00011、HOD-SWRD-PHOENIX-DIAG-00010、HOD-SWRD-PHOENIX-DIAG-00011、HOD-SWRD-PHOENIX-DIAG-00012、HOD-SWRD-PHOENIX-DIAG-00025、HOD-SWRD-PHOENIX-DIAG-00026、HOD-SWRD-PHOENIX-DIAG-00027、HOD-SWRD-PHOENIX-DIAG-00028、HOD-SWRD-PHOENIX-COM-00003、HOD-SWRD-PHOENIX-UDS-00004、HOD-SWRD-PHOENIX-UDS-00005、HOD-SWRD-PHOENIX-BOOT-00002、HOD-SWRD-PHOENIX-NM-00003、HOD-SWRD-PHOENIX-SYS-00001 |
| HOD-SWAD-PHOENIX-E2E-00001 | 应用报文刷新与端到端保护 `E2E` | 应用层 | 在应用数据和 Com 信号之间传递数据：对 0x13C、0x238、0x5E0 做 E2E 校验，检查无效值，把 0x237、0x29F、0x04D 的信号写入 Com，并为 0x237、0x29F 计算 CRC 和计数器。 | HOD-SWAD-PHOENIX-COM-00001、HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-KEY-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001 | HOD-SWRD-PHOENIX-MCU-00002、HOD-SWRD-PHOENIX-HEAT-00003、HOD-SWRD-PHOENIX-SWC-00005、HOD-SWRD-PHOENIX-SWC-00006、HOD-SWRD-PHOENIX-SWC-00007、HOD-SWRD-PHOENIX-SWC-00008、HOD-SWRD-PHOENIX-SWC-00009、HOD-SWRD-PHOENIX-SWC-00010、HOD-SWRD-PHOENIX-SWC-00011、HOD-SWRD-PHOENIX-SWC-00012、HOD-SWRD-PHOENIX-DIAG-00010、HOD-SWRD-PHOENIX-DIAG-00012、HOD-SWRD-PHOENIX-DIAG-00019、HOD-SWRD-PHOENIX-DIAG-00020、HOD-SWRD-PHOENIX-DIAG-00023、HOD-SWRD-PHOENIX-DIAG-00026、HOD-SWRD-PHOENIX-DIAG-00027、HOD-SWRD-PHOENIX-DIAG-00028、HOD-SWRD-PHOENIX-COM-00004、HOD-SWRD-PHOENIX-COM-00005、HOD-SWRD-PHOENIX-SYS-00002 |
| HOD-SWAD-PHOENIX-DIA-00001 | 通信诊断调度与休眠 `DIAP` | 应用层 | 在任务中调用通信、网络管理和诊断模块的主函数，按供电状态启停 CAN 通信，并执行休眠流程。 | HOD-SWAD-PHOENIX-COM-00001、HOD-SWAD-PHOENIX-NM-00001、HOD-SWAD-PHOENIX-DCM-00001、HOD-SWAD-PHOENIX-DEM-00001、HOD-SWAD-PHOENIX-NVM-00001、HOD-SWAD-PHOENIX-PORT-00001、HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-OUT-00005、HOD-SWRD-PHOENIX-PWR-00001、HOD-SWRD-PHOENIX-PWR-00002、HOD-SWRD-PHOENIX-PWR-00003、HOD-SWRD-PHOENIX-PWR-00004、HOD-SWRD-PHOENIX-UDS-00001、HOD-SWRD-PHOENIX-NM-00003、HOD-SWRD-PHOENIX-SYS-00002 |
| HOD-SWAD-PHOENIX-OS-00001 | 任务调度 `HTOS` `SWC_ASPU` | 服务层 | 基于 1 ms 时基的协作式任务调度器：任务激活表、周期和首次延时管理、就绪队列、临界区、任务计时和后台计数。 | HOD-SWAD-PHOENIX-MCU-00001、HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-SAFE-00003、HOD-SWRD-PHOENIX-SAFE-00008、HOD-SWRD-PHOENIX-SYS-00002、HOD-SWRD-PHOENIX-SYS-00003、HOD-SWRD-PHOENIX-SYS-00004、HOD-SWRD-PHOENIX-SYS-00005、HOD-SWRD-PHOENIX-SYS-00006、HOD-SWRD-PHOENIX-SYS-00014 |
| HOD-SWAD-PHOENIX-SMI-00001 | 启动编排 `SWC_SMIC` | 服务层 | 按固定顺序完成时钟、驱动、协议栈和应用组件的初始化，检查初始化结果，失败时请求复位重试。 | HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-TMP-00001、HOD-SWAD-PHOENIX-PORT-00001、HOD-SWAD-PHOENIX-EEP-00001、HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-UART-00001、HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-ISR-00001、HOD-SWAD-PHOENIX-CAN-00001、HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-MCU-00001、HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-MCU-00001、HOD-SWRD-PHOENIX-MCU-00003、HOD-SWRD-PHOENIX-MCU-00004、HOD-SWRD-PHOENIX-SAFE-00001、HOD-SWRD-PHOENIX-SAFE-00006、HOD-SWRD-PHOENIX-SAFE-00011 |
| HOD-SWAD-PHOENIX-SWD-00001 | 任务存活监控 `SWC_SWDM` | 服务层 | 收集被监控任务的存活指示，检查任务执行时间和激活周期，在监控窗口结束时给出程序流是否正常的结论，作为内部看门狗刷新的条件。 | HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-MCU-00008、HOD-SWRD-PHOENIX-SAFE-00003、HOD-SWRD-PHOENIX-SYS-00007 |
| HOD-SWAD-PHOENIX-COM-00001 | CAN 通信协议栈 `Com` `CanIf` `CanTp` `CanSM` `BswM` `PduR` `Det` | 服务层 | 完成 CAN 报文的信号打包解包、周期发送、接收超时、PDU 路由、诊断传输层和通信模式管理。 | HOD-SWAD-PHOENIX-CAN-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001 | HOD-SWRD-PHOENIX-MCU-00002、HOD-SWRD-PHOENIX-SWC-00013、HOD-SWRD-PHOENIX-SWC-00014、HOD-SWRD-PHOENIX-COM-00001、HOD-SWRD-PHOENIX-COM-00002、HOD-SWRD-PHOENIX-COM-00003、HOD-SWRD-PHOENIX-UDS-00001、HOD-SWRD-PHOENIX-UDS-00007、HOD-SWRD-PHOENIX-SYS-00005 |
| HOD-SWAD-PHOENIX-NM-00001 | CAN 网络管理 `CanNm` `Nm` | 服务层 | 实现 AUTOSAR CAN NM 状态机，发送 0x52A，接收 0x505，向上报告网络状态。 | HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-NM-00001、HOD-SWRD-PHOENIX-NM-00002、HOD-SWRD-PHOENIX-NM-00003、HOD-SWRD-PHOENIX-NM-00004 |
| HOD-SWAD-PHOENIX-DCM-00001 | UDS 诊断服务 `Dcm` | 服务层 | 处理 UDS 请求：会话、安全等级、子功能检查，DID 读写、例程、DTC 读取与清除、通信控制，并按时间参数给出响应。 | HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001 | HOD-SWRD-PHOENIX-MCU-00009、HOD-SWRD-PHOENIX-UDS-00001、HOD-SWRD-PHOENIX-UDS-00002、HOD-SWRD-PHOENIX-UDS-00003、HOD-SWRD-PHOENIX-UDS-00004、HOD-SWRD-PHOENIX-UDS-00005、HOD-SWRD-PHOENIX-UDS-00006、HOD-SWRD-PHOENIX-UDS-00007、HOD-SWRD-PHOENIX-BOOT-00001、HOD-SWRD-PHOENIX-BOOT-00002、HOD-SWRD-PHOENIX-SYS-00001、HOD-SWRD-PHOENIX-SYS-00008 |
| HOD-SWAD-PHOENIX-DEM-00001 | 诊断事件管理 `Dem` | 服务层 | 维护 DTC 状态字节、扩展数据和存储条目，提供 DTC 查询、清除和记录开关控制。 | HOD-SWAD-PHOENIX-EEP-00001、HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-DIAG-00025、HOD-SWRD-PHOENIX-UDS-00006、HOD-SWRD-PHOENIX-SYS-00008、HOD-SWRD-PHOENIX-NVM-00003 |
| HOD-SWAD-PHOENIX-NVM-00001 | 非易失存储 `HNVM` `DMEM` | 服务层 | 管理应用参数和诊断数据的读写：记录格式、校验、主备双份、循环写入、写后校验、异步写入调度和启动时恢复。 | HOD-SWAD-PHOENIX-EEP-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001 | HOD-SWRD-PHOENIX-MCU-00005、HOD-SWRD-PHOENIX-MCU-00009、HOD-SWRD-PHOENIX-DIAG-00003、HOD-SWRD-PHOENIX-DIAG-00025、HOD-SWRD-PHOENIX-UDS-00004、HOD-SWRD-PHOENIX-SAFE-00004、HOD-SWRD-PHOENIX-SYS-00005、HOD-SWRD-PHOENIX-NVM-00001、HOD-SWRD-PHOENIX-NVM-00002、HOD-SWRD-PHOENIX-NVM-00003 |
| HOD-SWAD-PHOENIX-BRQ-00001 | 编程请求 `App_Boot` | 服务层 | 进入编程会话时累加重编程计数、写入重编程标志并复位，使引导程序接管。 | HOD-SWAD-PHOENIX-EEP-00001、HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-MCU-00001、HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-BOOT-00001、HOD-SWRD-PHOENIX-NVM-00003 |
| HOD-SWAD-PHOENIX-VLT-00001 | 电压监测 `HVLT` | 硬件抽象层 | 换算和滤波 B1、LDO 输出和 C4 回采电压，按门限和持续时间判定欠压、过压、LDO 故障和 SWC 供电短路。 | HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001 | HOD-SWRD-PHOENIX-IN-00001、HOD-SWRD-PHOENIX-IN-00002、HOD-SWRD-PHOENIX-IN-00005、HOD-SWRD-PHOENIX-HEAT-00002、HOD-SWRD-PHOENIX-PWR-00001、HOD-SWRD-PHOENIX-PWR-00002、HOD-SWRD-PHOENIX-PWR-00003、HOD-SWRD-PHOENIX-PWR-00004、HOD-SWRD-PHOENIX-PWR-00005、HOD-SWRD-PHOENIX-PWR-00006、HOD-SWRD-PHOENIX-PWR-00007、HOD-SWRD-PHOENIX-PWR-00008、HOD-SWRD-PHOENIX-PWR-00009、HOD-SWRD-PHOENIX-PWR-00010、HOD-SWRD-PHOENIX-PWR-00011、HOD-SWRD-PHOENIX-DIAG-00023、HOD-SWRD-PHOENIX-DIAG-00024 |
| HOD-SWAD-PHOENIX-TMP-00001 | 温度监测 `HTEMP` `HTEMPRAG` | 硬件抽象层 | 采样 MAT NTC 和 PCB 温度，查表换算、滤波，判定 NTC 开路和短路。 | HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001 | HOD-SWRD-PHOENIX-IN-00003、HOD-SWRD-PHOENIX-HOD-00010、HOD-SWRD-PHOENIX-HEAT-00001、HOD-SWRD-PHOENIX-DIAG-00013、HOD-SWRD-PHOENIX-DIAG-00017、HOD-SWRD-PHOENIX-DIAG-00018 |
| HOD-SWAD-PHOENIX-SWC-00001 | SWC 开关通信与识别 `HSWC` | 硬件抽象层 | 作为 UART 主节点调度左右 SWC 报文，解析按键状态并做单键、双键、三键识别，完成版本查询、阈值写入、背光和电源模式下发、SWC 供电控制以及 UART 和按键故障检测。 | HOD-SWAD-PHOENIX-UART-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001 | HOD-SWRD-PHOENIX-OUT-00001、HOD-SWRD-PHOENIX-SWC-00001、HOD-SWRD-PHOENIX-SWC-00002、HOD-SWRD-PHOENIX-SWC-00003、HOD-SWRD-PHOENIX-SWC-00004、HOD-SWRD-PHOENIX-SWC-00005、HOD-SWRD-PHOENIX-SWC-00006、HOD-SWRD-PHOENIX-SWC-00007、HOD-SWRD-PHOENIX-SWC-00008、HOD-SWRD-PHOENIX-SWC-00009、HOD-SWRD-PHOENIX-SWC-00010、HOD-SWRD-PHOENIX-SWC-00011、HOD-SWRD-PHOENIX-SWC-00012、HOD-SWRD-PHOENIX-SWC-00013、HOD-SWRD-PHOENIX-SWC-00014、HOD-SWRD-PHOENIX-PWR-00001、HOD-SWRD-PHOENIX-PWR-00002、HOD-SWRD-PHOENIX-PWR-00003、HOD-SWRD-PHOENIX-PWR-00004、HOD-SWRD-PHOENIX-PWR-00005、HOD-SWRD-PHOENIX-PWR-00006、HOD-SWRD-PHOENIX-PWR-00007、HOD-SWRD-PHOENIX-PWR-00008、HOD-SWRD-PHOENIX-DIAG-00011、HOD-SWRD-PHOENIX-DIAG-00012、HOD-SWRD-PHOENIX-DIAG-00020、HOD-SWRD-PHOENIX-DIAG-00021、HOD-SWRD-PHOENIX-DIAG-00022、HOD-SWRD-PHOENIX-DIAG-00023、HOD-SWRD-PHOENIX-COM-00006、HOD-SWRD-PHOENIX-COM-00007、HOD-SWRD-PHOENIX-COM-00008、HOD-SWRD-PHOENIX-COM-00009 |
| HOD-SWAD-PHOENIX-KEY-00001 | 物理按键监测 `HKEY` | 硬件抽象层 | 采样 C1 电压并判定闭合、断开、对地短路、对电源短路或开路和区间外状态，检测硬线故障和长时间闭合。 | HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-IN-00004、HOD-SWRD-PHOENIX-SWC-00005、HOD-SWRD-PHOENIX-SWC-00006、HOD-SWRD-PHOENIX-SWC-00007、HOD-SWRD-PHOENIX-SWC-00008、HOD-SWRD-PHOENIX-DIAG-00019 |
| HOD-SWAD-PHOENIX-TCH-00001 | 感应触摸库 `HTOUCH` | 硬件抽象层 | 芯片厂商提供的触摸感应库，配置 TOUCH 通道、启动转换并返回感应原始值。 | HOD-SWAD-PHOENIX-SDK-00001 | HOD-SWRD-PHOENIX-IN-00006 |
| HOD-SWAD-PHOENIX-DIO-00001 | 数字输出 `HDIO` | 硬件抽象层 | 按信号名提供加热驱动、SWC 供电、LDO 使能等输出控制和回读。 | HOD-SWAD-PHOENIX-PORT-00001 | HOD-SWRD-PHOENIX-OUT-00001、HOD-SWRD-PHOENIX-OUT-00002、HOD-SWRD-PHOENIX-OUT-00003、HOD-SWRD-PHOENIX-OUT-00004、HOD-SWRD-PHOENIX-SWC-00001、HOD-SWRD-PHOENIX-PWR-00010、HOD-SWRD-PHOENIX-PWR-00011、HOD-SWRD-PHOENIX-DIAG-00029 |
| HOD-SWAD-PHOENIX-ADC-00001 | ADC 驱动 `Adc` | 微控制器抽象层 | 循环转换全部模拟通道，保存最新结果，监控转换时间和 1 V 参考电压。 | HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-MCU-00005、HOD-SWRD-PHOENIX-MCU-00006、HOD-SWRD-PHOENIX-IN-00001、HOD-SWRD-PHOENIX-IN-00002、HOD-SWRD-PHOENIX-IN-00003、HOD-SWRD-PHOENIX-IN-00004、HOD-SWRD-PHOENIX-IN-00005、HOD-SWRD-PHOENIX-DIAG-00004、HOD-SWRD-PHOENIX-DIAG-00006、HOD-SWRD-PHOENIX-DIAG-00007、HOD-SWRD-PHOENIX-SAFE-00006 |
| HOD-SWAD-PHOENIX-CAN-00001 | CAN 控制器驱动 `Can` | 微控制器抽象层 | 芯片厂商提供的 CAN FD 控制器驱动，完成控制器模式切换、发送和接收中断处理。 | HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001 | HOD-SWRD-PHOENIX-COM-00001、HOD-SWRD-PHOENIX-COM-00002 |
| HOD-SWAD-PHOENIX-EEP-00001 | DFlash 驱动 `Eep` | 微控制器抽象层 | 提供 DFlash 的读、编程和扇区擦除，并读取硬件信息。 | HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-LIB-00001 | HOD-SWRD-PHOENIX-SAFE-00004、HOD-SWRD-PHOENIX-SYS-00015、HOD-SWRD-PHOENIX-NVM-00003 |
| HOD-SWAD-PHOENIX-ISR-00001 | 中断管理 `ISR` | 微控制器抽象层 | 配置中断优先级和使能，把中断向量分配到各驱动处理函数，并提供 HardFault 和 NMI 的异常入口。 | HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-IN-00007、HOD-SWRD-PHOENIX-COM-00009、HOD-SWRD-PHOENIX-SAFE-00005、HOD-SWRD-PHOENIX-SYS-00014 |
| HOD-SWAD-PHOENIX-MCU-00001 | 时钟、复位与时基 `Mcu` `Gpt` | 微控制器抽象层 | 提供系统时钟、1 ms 时基、软件复位、复位原因和临界区接口。 | HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-MCU-00003、HOD-SWRD-PHOENIX-SAFE-00012 |
| HOD-SWAD-PHOENIX-MFS-00001 | MCU 安全机制 `MFS` | 微控制器抽象层 | 执行启动自检和运行期自检，配置故障汇集单元和 MPU，汇总 CPU、时钟、存储器和寄存器故障，处理内核硬件异常，提供安全复位。 | HOD-SWAD-PHOENIX-SAF-00001、HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-MCU-00003、HOD-SWRD-PHOENIX-MCU-00005、HOD-SWRD-PHOENIX-MCU-00006、HOD-SWRD-PHOENIX-DIAG-00004、HOD-SWRD-PHOENIX-DIAG-00005、HOD-SWRD-PHOENIX-SAFE-00001、HOD-SWRD-PHOENIX-SAFE-00002、HOD-SWRD-PHOENIX-SAFE-00003、HOD-SWRD-PHOENIX-SAFE-00005、HOD-SWRD-PHOENIX-SAFE-00006、HOD-SWRD-PHOENIX-SAFE-00007、HOD-SWRD-PHOENIX-SAFE-00008、HOD-SWRD-PHOENIX-SAFE-00009、HOD-SWRD-PHOENIX-SAFE-00010、HOD-SWRD-PHOENIX-SAFE-00011、HOD-SWRD-PHOENIX-SYS-00015 |
| HOD-SWAD-PHOENIX-PORT-00001 | 端口驱动 `Port` | 微控制器抽象层 | 配置引脚复用、方向、初值和中断，提供引脚读写，控制 CAN 收发器模式。 | HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-MCU-00001、HOD-SWRD-PHOENIX-MCU-00007、HOD-SWRD-PHOENIX-IN-00007、HOD-SWRD-PHOENIX-OUT-00005、HOD-SWRD-PHOENIX-NM-00003、HOD-SWRD-PHOENIX-SAFE-00005 |
| HOD-SWAD-PHOENIX-UART-00001 | UART 驱动 `UART` | 微控制器抽象层 | 初始化两个 UART 通道，发送字节和数据块，在中断中上报接收字节和线路错误。 | HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-COM-00006、HOD-SWRD-PHOENIX-COM-00009 |
| HOD-SWAD-PHOENIX-WDG-00001 | 看门狗驱动 `Wdg` | 微控制器抽象层 | 使能和刷新 MCU 内部看门狗，使能外部看门狗并输出喂狗翻转信号，执行看门狗潜伏故障诊断，提供看门狗复位判断。 | HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001 | HOD-SWRD-PHOENIX-MCU-00007、HOD-SWRD-PHOENIX-MCU-00008、HOD-SWRD-PHOENIX-DIAG-00005、HOD-SWRD-PHOENIX-SAFE-00001、HOD-SWRD-PHOENIX-SAFE-00006、HOD-SWRD-PHOENIX-SAFE-00011、HOD-SWRD-PHOENIX-SYS-00007 |
| HOD-SWAD-PHOENIX-SDK-00001 | 芯片外设驱动库 `CVM012x` `Hirain_Drv` | 芯片支持层 | 芯片厂商提供的外设驱动、寄存器定义和启动代码。 | 无 | （服务于微控制器抽象层各驱动、感应触摸库、启动编排和引导程序） |
| HOD-SWAD-PHOENIX-SAF-00001 | 芯片功能安全库 `SAF` | 芯片支持层 | 芯片厂商提供的内核自检（SCST）、存储器自检和安全监控库。 | 无 | HOD-SWRD-PHOENIX-MCU-00005、HOD-SWRD-PHOENIX-MCU-00006、HOD-SWRD-PHOENIX-SAFE-00002、HOD-SWRD-PHOENIX-SAFE-00006、HOD-SWRD-PHOENIX-SAFE-00007 |
| HOD-SWAD-PHOENIX-IFC-00001 | 接口门面与协议栈集成 `Interface` `Callout` `Config` | 横切层 | 用门面头文件（`AFIC.h`、`HFIC.h`、`MFIC.h`、`SFIC.h`）集中映射跨组件访问，用回调和配置文件把协议栈、任务表和应用组件连接起来。 | 无 | HOD-SWRD-PHOENIX-UDS-00007 |
| HOD-SWAD-PHOENIX-LIB-00001 | 公共基础库 `LFIL` `LMATH` `Util` `LDEM` `Crc` `Common` `Version` `Base` | 横切层 | 滤波、查表和数学运算、故障去抖、CRC 与 E2E 算法、安全访问算法、公共类型和软件版本信息。 | 无 | HOD-SWRD-PHOENIX-COM-00004、HOD-SWRD-PHOENIX-COM-00005、HOD-SWRD-PHOENIX-UDS-00005、HOD-SWRD-PHOENIX-SYS-00001、HOD-SWRD-PHOENIX-NVM-00001 |
| HOD-SWAD-PHOENIX-BOOT-00001 | 引导程序 `Boot` | 引导程序层 | 上电后判断启动路径，校验应用程序有效性并跳转，或停留等待刷写；完成基于 CAN 的擦除、下载、签名校验和刷写记录。 | HOD-SWAD-PHOENIX-SDK-00001 | HOD-SWRD-PHOENIX-BOOT-00001、HOD-SWRD-PHOENIX-BOOT-00003、HOD-SWRD-PHOENIX-BOOT-00004、HOD-SWRD-PHOENIX-BOOT-00005、HOD-SWRD-PHOENIX-SYS-00008、HOD-SWRD-PHOENIX-SYS-00015、HOD-SWRD-PHOENIX-NVM-00003 |

#### 7.2.3.1 APP (应用层) APP (Application layer)

实现离手检测、加热与分时复用、故障仲裁、报文信号组包和通信诊断调度。只使用下层提供的物理量和服务，不访问寄存器。

| 组件名 Component Name | 描述 Description | 类型 Type | 开发方法 Development Method | ASIL等级 ASIL level | 适用的软件变体 Applicable SW Variant | 适用的进程 Applied Process | 硬件资源/访问类型 HW resource / Access Type | 组件ID |
|---|---|---|---|---|---|---|---|---|
| 离手检测 | 采集 MAT 感应数据，建立空盘基准，做滤波、温度补偿和阈值迟滞判定，输出 Hands On / Hands Off 状态，并提供感应 I/Q、TOUCH 故障和采样超时状态。 | Dev | 手写代码 | B | 全部（无变体） | T_HOD（1 ms） | TOUCH 感应通道 / 读 | HOD-SWAD-PHOENIX-HOD-00001 |
| 加热与分时复用 | 以 200 ms 为周期调度加热时间片和 HOD 时间片，判断加热开启和关闭条件，按请求百分比输出占空比，监测 MAT 开路、短路、过流和过温，给出加热状态、温度和加热故障码。 | Dev | 手写代码 | B（加热关断、分时复用、过流和 MAT 短路监测），加热控制 QM | 全部（无变体） | T_HEAT（1 ms）、ISR_PORT | 加热高边、低边和升压控制引脚 / 写、回读；低边过流引脚 / 中断 | HOD-SWAD-PHOENIX-HEAT-00001 |
| 故障管理 | 周期查询各组件的故障状态，按优先级仲裁 HODErrSts_CAN，给出 HODRespErr_CAN、SWCFailSts 和通信故障，请求 LDO 关断，并提供进入编程会话的条件判断。 | Dev | 手写代码 | B | 全部（无变体） | T_FLT（10 ms） | 无直接访问 | HOD-SWAD-PHOENIX-FLT-00001 |
| 报文信号与诊断数据 | 判定 HODSts_CAN 输出值，监控 CAN 报文接收超时，按供电电压判断通信使能，执行 DTC 检测和上报，提供 DID、例程和刷写前置条件数据，组织 0x7CC 信息报文，并给出休眠请求。 | Dev | 手写代码 | B | 全部（无变体） | T_DTC（10 ms）；由 T_DIAG、T_CAN 调用 | 无直接访问 | HOD-SWAD-PHOENIX-MSG-00001 |
| 应用报文刷新与端到端保护 | 在应用数据和 Com 信号之间传递数据：对 0x13C、0x238、0x5E0 做 E2E 校验，检查无效值，把 0x237、0x29F、0x04D 的信号写入 Com，并为 0x237、0x29F 计算 CRC 和计数器。 | Dev | 手写代码 | B | 全部（无变体） | T_E2E（5 ms） | 无直接访问 | HOD-SWAD-PHOENIX-E2E-00001 |
| 通信诊断调度与休眠 | 在任务中调用通信、网络管理和诊断模块的主函数，按供电状态启停 CAN 通信，并执行休眠流程。 | Dev | 手写代码 | B | 全部（无变体） | T_DIAG（10 ms）、T_CAN（10 ms）、T_E2E（5 ms）、T_INFO（50 ms） | CAN 收发器模式引脚 / 经端口驱动写 | HOD-SWAD-PHOENIX-DIA-00001 |

#### 7.2.3.2 SVC (服务层) SVC (Service layer)

提供任务调度、启动编排、存活监控、CAN 通信与网络管理、诊断、非易失存储和编程请求服务。

| 组件名 Component Name | 描述 Description | 类型 Type | 开发方法 Development Method | ASIL等级 ASIL level | 适用的软件变体 Applicable SW Variant | 适用的进程 Applied Process | 硬件资源/访问类型 HW resource / Access Type | 组件ID |
|---|---|---|---|---|---|---|---|---|
| 任务调度 | 基于 1 ms 时基的协作式任务调度器：任务激活表、周期和首次延时管理、就绪队列、临界区、任务计时和后台计数。 | Reused | 手写代码（修改） | B | 全部（无变体） | ISR_TICK（1 ms）；后台循环 | 1 ms 定时器 / 经驱动 | HOD-SWAD-PHOENIX-OS-00001 |
| 启动编排 | 按固定顺序完成时钟、驱动、协议栈和应用组件的初始化，检查初始化结果，失败时请求复位重试。 | Reused | 手写代码（修改） | B | 全部（无变体） | 初始化（主函数内顺序执行） | 无直接访问 | HOD-SWAD-PHOENIX-SMI-00001 |
| 任务存活监控 | 收集被监控任务的存活指示，检查任务执行时间和激活周期，在监控窗口结束时给出程序流是否正常的结论，作为内部看门狗刷新的条件。 | Reused | 手写代码（修改） | B | 全部（无变体） | T_WDG（20 ms） | 无直接访问 | HOD-SWAD-PHOENIX-SWD-00001 |
| CAN 通信协议栈 | 完成 CAN 报文的信号打包解包、周期发送、接收超时、PDU 路由、诊断传输层和通信模式管理。 | COTS | 供应商代码 | QM(B) | 全部（无变体） | T_CAN（10 ms）、T_DIAG（10 ms）、ISR_CAN | 无直接访问 | HOD-SWAD-PHOENIX-COM-00001 |
| CAN 网络管理 | 实现 AUTOSAR CAN NM 状态机，发送 0x52A，接收 0x505，向上报告网络状态。 | COTS | 供应商代码 | QM | 全部（无变体） | T_CAN（10 ms） | 无直接访问 | HOD-SWAD-PHOENIX-NM-00001 |
| UDS 诊断服务 | 处理 UDS 请求：会话、安全等级、子功能检查，DID 读写、例程、DTC 读取与清除、通信控制，并按时间参数给出响应。 | COTS | 供应商代码 | QM | 全部（无变体） | T_DIAG（10 ms） | 无直接访问 | HOD-SWAD-PHOENIX-DCM-00001 |
| 诊断事件管理 | 维护 DTC 状态字节、扩展数据和存储条目，提供 DTC 查询、清除和记录开关控制。 | COTS | 供应商代码 | QM | 全部（无变体） | T_DIAG（10 ms）、T_DTC（10 ms） | 无直接访问 | HOD-SWAD-PHOENIX-DEM-00001 |
| 非易失存储 | 管理应用参数和诊断数据的读写：记录格式、校验、主备双份、循环写入、写后校验、异步写入调度和启动时恢复。 | Dev | 手写代码 | B | 全部（无变体） | T_NVMW、T_NVMD（10 ms）、T_NVM（5 ms） | DFlash / 经驱动读写擦 | HOD-SWAD-PHOENIX-NVM-00001 |
| 编程请求 | 进入编程会话时累加重编程计数、写入重编程标志并复位，使引导程序接管。 | COTS | 供应商代码 | QM | 全部（无变体） | T_DIAG（10 ms） | 无直接访问 | HOD-SWAD-PHOENIX-BRQ-00001 |

#### 7.2.3.3 HAL (硬件抽象层) HAL (Hardware Abstraction Layer)

把 ECU 板级硬件（电压分压、NTC、按键电阻网络、左右 SWC 模块、感应电极、输出驱动）抽象为物理量和功能接口，屏蔽引脚和通道分配。

| 组件名 Component Name | 描述 Description | 类型 Type | 开发方法 Development Method | ASIL等级 ASIL level | 适用的软件变体 Applicable SW Variant | 适用的进程 Applied Process | 硬件资源/访问类型 HW resource / Access Type | 组件ID |
|---|---|---|---|---|---|---|---|---|
| 电压监测 | 换算和滤波 B1、LDO 输出和 C4 回采电压，按门限和持续时间判定欠压、过压、LDO 故障和 SWC 供电短路。 | Reused | 手写代码（修改） | B | 全部（无变体） | T_VLTU、T_VLTF（5 ms） | ADC 电压通道 / 读 | HOD-SWAD-PHOENIX-VLT-00001 |
| 温度监测 | 采样 MAT NTC 和 PCB 温度，查表换算、滤波，判定 NTC 开路和短路。 | Reused | 手写代码（修改） | B | 全部（无变体） | T_TMPU（10 ms）、T_TMPF（20 ms）、T_TRAG（5 ms） | ADC 温度通道 / 读 | HOD-SWAD-PHOENIX-TMP-00001 |
| SWC 开关通信与识别 | 作为 UART 主节点调度左右 SWC 报文，解析按键状态并做单键、双键、三键识别，完成版本查询、阈值写入、背光和电源模式下发、SWC 供电控制以及 UART 和按键故障检测。 | Dev | 手写代码 | B | 全部（无变体） | T_SWCR（1 ms）、T_SWCC（5 ms）、ISR_UART | UART0、UART1 / 读写；SWC 供电引脚 / 写 | HOD-SWAD-PHOENIX-SWC-00001 |
| 物理按键监测 | 采样 C1 电压并判定闭合、断开、对地短路、对电源短路或开路和区间外状态，检测硬线故障和长时间闭合。 | Dev | 手写代码 | B | 全部（无变体） | T_KEY（10 ms） | ADC 按键通道 / 读 | HOD-SWAD-PHOENIX-KEY-00001 |
| 感应触摸库 | 芯片厂商提供的触摸感应库，配置 TOUCH 通道、启动转换并返回感应原始值。 | COTS | 供应商代码 | B | 全部（无变体） | T_HOD（1 ms） | TOUCH 外设 / 读写寄存器 | HOD-SWAD-PHOENIX-TCH-00001 |
| 数字输出 | 按信号名提供加热驱动、SWC 供电、LDO 使能等输出控制和回读。 | Reused | 手写代码（修改） | B | 全部（无变体） | 由调用者任务执行 | GPIO / 写、回读 | HOD-SWAD-PHOENIX-DIO-00001 |

#### 7.2.3.4 MCAL (微控制器抽象层) MCAL (Microcontroller Abstraction Layer)

封装 MCU 片上外设，向上提供与芯片寄存器无关的驱动接口。

| 组件名 Component Name | 描述 Description | 类型 Type | 开发方法 Development Method | ASIL等级 ASIL level | 适用的软件变体 Applicable SW Variant | 适用的进程 Applied Process | 硬件资源/访问类型 HW resource / Access Type | 组件ID |
|---|---|---|---|---|---|---|---|---|
| ADC 驱动 | 循环转换全部模拟通道，保存最新结果，监控转换时间和 1 V 参考电压。 | Reused | 手写代码（修改） | B | 全部（无变体） | T_ADC（5 ms）、ISR_ADC | ADC / 读写 | HOD-SWAD-PHOENIX-ADC-00001 |
| CAN 控制器驱动 | 芯片厂商提供的 CAN FD 控制器驱动，完成控制器模式切换、发送和接收中断处理。 | COTS | 供应商代码 | QM(B) | 全部（无变体） | ISR_CAN、T_CAN（10 ms） | FlexCAN / 读写 | HOD-SWAD-PHOENIX-CAN-00001 |
| DFlash 驱动 | 提供 DFlash 的读、编程和扇区擦除，并读取硬件信息。 | Reused | 手写代码（修改） | B | 全部（无变体） | T_NVMD（10 ms）、初始化 | DFlash 控制器 / 读写擦 | HOD-SWAD-PHOENIX-EEP-00001 |
| 中断管理 | 配置中断优先级和使能，把中断向量分配到各驱动处理函数，并提供 HardFault 和 NMI 的异常入口。 | Reused | 手写代码（修改） | B | 全部（无变体） | 初始化、ISR_FAULT | NVIC / 写 | HOD-SWAD-PHOENIX-ISR-00001 |
| 时钟、复位与时基 | 提供系统时钟、1 ms 时基、软件复位、复位原因和临界区接口。 | Reused | 手写代码（修改） | B | 全部（无变体） | 初始化、ISR_TICK | 时钟、复位、定时器 / 读写 | HOD-SWAD-PHOENIX-MCU-00001 |
| MCU 安全机制 | 执行启动自检和运行期自检，配置故障汇集单元和 MPU，汇总 CPU、时钟、存储器和寄存器故障，处理内核硬件异常，提供安全复位。 | Reused | 手写代码（修改） | B | 全部（无变体） | 初始化、T_FLT（10 ms） | FHU、CMU、EIM/ERM、MPU / 读写 | HOD-SWAD-PHOENIX-MFS-00001 |
| 端口驱动 | 配置引脚复用、方向、初值和中断，提供引脚读写，控制 CAN 收发器模式。 | Reused | 手写代码（修改） | B | 全部（无变体） | 初始化、ISR_PORT | PORT、GPIO / 读写 | HOD-SWAD-PHOENIX-PORT-00001 |
| UART 驱动 | 初始化两个 UART 通道，发送字节和数据块，在中断中上报接收字节和线路错误。 | Reused | 手写代码（修改） | B | 全部（无变体） | ISR_UART | UART0、UART1 / 读写 | HOD-SWAD-PHOENIX-UART-00001 |
| 看门狗驱动 | 使能和刷新 MCU 内部看门狗，使能外部看门狗并输出喂狗翻转信号，执行看门狗潜伏故障诊断，提供看门狗复位判断。 | Reused | 手写代码（修改） | B | 全部（无变体） | 初始化、T_WDG（20 ms） | 内部看门狗、外部看门狗引脚 / 写 | HOD-SWAD-PHOENIX-WDG-00001 |

#### 7.2.3.5 CHIP (芯片支持层) CHIP (Chip Support Layer)

芯片厂商提供的外设驱动库和功能安全库，只由微控制器抽象层、启动代码、感应库和引导程序使用。

| 组件名 Component Name | 描述 Description | 类型 Type | 开发方法 Development Method | ASIL等级 ASIL level | 适用的软件变体 Applicable SW Variant | 适用的进程 Applied Process | 硬件资源/访问类型 HW resource / Access Type | 组件ID |
|---|---|---|---|---|---|---|---|---|
| 芯片外设驱动库 | 芯片厂商提供的外设驱动、寄存器定义和启动代码。 | COTS | 供应商代码 | B | 全部（无变体） | 由调用者执行 | 片上外设寄存器 / 读写 | HOD-SWAD-PHOENIX-SDK-00001 |
| 芯片功能安全库 | 芯片厂商提供的内核自检（SCST）、存储器自检和安全监控库。 | COTS | 供应商代码 | B | 全部（无变体） | 初始化、T_FLT（10 ms） | 内核、存储器、FHU、CMU / 读写 | HOD-SWAD-PHOENIX-SAF-00001 |

#### 7.2.3.6 COMMON (横切层) COMMON (Cross-cutting Layer)

各层公用的接口门面、协议栈集成配置和基础库，不含业务逻辑。

| 组件名 Component Name | 描述 Description | 类型 Type | 开发方法 Development Method | ASIL等级 ASIL level | 适用的软件变体 Applicable SW Variant | 适用的进程 Applied Process | 硬件资源/访问类型 HW resource / Access Type | 组件ID |
|---|---|---|---|---|---|---|---|---|
| 接口门面与协议栈集成 | 用门面头文件（`AFIC.h`、`HFIC.h`、`MFIC.h`、`SFIC.h`）集中映射跨组件访问，用回调和配置文件把协议栈、任务表和应用组件连接起来。 | Dev | 手写代码 | B | 全部（无变体） | 由调用者执行 | 无直接访问 | HOD-SWAD-PHOENIX-IFC-00001 |
| 公共基础库 | 滤波、查表和数学运算、故障去抖、CRC 与 E2E 算法、安全访问算法、公共类型和软件版本信息。 | Reused | 手写代码（修改） | B | 全部（无变体） | 由调用者执行 | 无 | HOD-SWAD-PHOENIX-LIB-00001 |

#### 7.2.3.7 BOOT (引导程序层) BOOT (Bootloader Layer)

独立链接的引导程序映像，与应用程序通过共享 DFlash 标志交互，不与应用程序同时运行。

| 组件名 Component Name | 描述 Description | 类型 Type | 开发方法 Development Method | ASIL等级 ASIL level | 适用的软件变体 Applicable SW Variant | 适用的进程 Applied Process | 硬件资源/访问类型 HW resource / Access Type | 组件ID |
|---|---|---|---|---|---|---|---|---|
| 引导程序 | 上电后判断启动路径，校验应用程序有效性并跳转，或停留等待刷写；完成基于 CAN 的擦除、下载、签名校验和刷写记录。 | COTS | 供应商代码 | QM，存储分区和启动校验按 B | 全部（无变体） | 引导程序主循环 | CAN、PFlash、DFlash、看门狗 / 读写擦 | HOD-SWAD-PHOENIX-BOOT-00001 |

### 7.2.4 接口设计Interfaces Design

**通信机制**

| 场景 | 机制 | 说明 |
|---|---|---|
| 上层使用下层 | 直接函数调用 | 调用者为任务上下文，返回状态码，结果经指针参数返回 |
| 同层组件协作 | 接口门面宏 | `AFIC.h`（应用层）、`HFIC.h`（硬件抽象层）、`MFIC.h`（微控制器抽象层）、`SFIC.h`（服务层）映射到目标函数，调用者不包含目标组件的头文件 |
| 下层通知上层 | 登记的回调 | UART、端口和 CAN 中断经回调上报，回调只置标志和拷贝数据；低边过流回调另外直接关断加热输出 |
| 故障状态传递 | 统一查询接口 | 形式为 `LBTY_tenuErrorStatus 函数(u8 条目号, LDEM_tenuDefectState *状态)`，故障管理和 DTC 检测用函数指针表调用 |
| 应用与协议栈 | 信号接口和回调 | 信号读写用 Com_SendSignal、Com_ReceiveSignal；诊断数据由 Dcm 回调取得 |
| 应用与引导程序 | DFlash 标志 | 重编程标志、重编程计数、应用有效标志 |

时序图中的箭头表示数据或调用的方向，不表示组件之间的结构依赖；结构依赖以 7.2.3 的组件表为准。

**接口清单**

各接口的参数、返回值和说明见第 8 章对应组件。

| 接口ID | 接口名 | 提供组件 | 原型 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-HOD-00002 | `AALGO_vidHodInit` | 离手检测 | `void AALGO_vidHodInit(void)` | 启动编排 |
| HOD-SWAD-PHOENIX-HOD-00003 | `AALGO_vidAlgoMainFunction` | 离手检测 | `void AALGO_vidAlgoMainFunction(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-HOD-00004 | `AALGO_u8GetHandsState` | 离手检测 | `u8 AALGO_u8GetHandsState(void)` | 报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-HOD-00005 | `AALGO_vidHodStartSamp` | 离手检测 | `void AALGO_vidHodStartSamp(void)` | 加热与分时复用 |
| HOD-SWAD-PHOENIX-HOD-00006 | `AALGO_vidHodStopSamp` | 离手检测 | `void AALGO_vidHodStopSamp(void)` | 加热与分时复用 |
| HOD-SWAD-PHOENIX-HOD-00007 | `AALGO_vidHodReInit` | 离手检测 | `void AALGO_vidHodReInit()` | 加热与分时复用、故障管理 |
| HOD-SWAD-PHOENIX-HOD-00008 | `AALGO_vidSetHodDectionEnable` | 离手检测 | `void AALGO_vidSetHodDectionEnable(LBTY_tenuBoolean enuDectionState)` | 加热与分时复用、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-HOD-00009 | `AALGO_enuGetIQValFilter` | 离手检测 | `LBTY_tenuErrorStatus AALGO_enuGetIQValFilter(u8 u8EleCpy, u16 *pu16Value)` | 加热与分时复用、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-HOD-00010 | `AALGO_enuGetTouchErr` | 离手检测 | `LBTY_tenuErrorStatus AALGO_enuGetTouchErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 故障管理 |
| HOD-SWAD-PHOENIX-HOD-00011 | `AALGO_enuGetTouchConversionTimeoutErr` | 离手检测 | `LBTY_tenuErrorStatus AALGO_enuGetTouchConversionTimeoutErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 故障管理 |
| HOD-SWAD-PHOENIX-HOD-00012 | `AALGO_enuGetCfgParaErr` | 离手检测 | `LBTY_tenuErrorStatus AALGO_enuGetCfgParaErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 故障管理 |
| HOD-SWAD-PHOENIX-HEAT-00002 | `AHODM_vidMainFunction` | 加热与分时复用 | `void AHODM_vidMainFunction(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-HEAT-00003 | `AHMOD_vidOperationIo` | 加热与分时复用 | `void AHMOD_vidOperationIo(void)` | 中断管理、端口驱动 |
| HOD-SWAD-PHOENIX-HEAT-00004 | `AHODM_u16GetStrWhlTempInfo` | 加热与分时复用 | `uint16 AHODM_u16GetStrWhlTempInfo(void)` | 应用报文刷新与端到端保护 |
| HOD-SWAD-PHOENIX-HEAT-00005 | `AHODM_u8GetStrWhlHeatPctSts` | 加热与分时复用 | `uint8 AHODM_u8GetStrWhlHeatPctSts(void)` | 应用报文刷新与端到端保护 |
| HOD-SWAD-PHOENIX-HEAT-00006 | `AHODM_u8GetStrWhlHeatgSts` | 加热与分时复用 | `uint8 AHODM_u8GetStrWhlHeatgSts(void)` | 应用报文刷新与端到端保护 |
| HOD-SWAD-PHOENIX-HEAT-00007 | `AHODM_GetStrWhlHeatErro` | 加热与分时复用 | `tenuWheelDft AHODM_GetStrWhlHeatErro(void)` | 应用报文刷新与端到端保护 |
| HOD-SWAD-PHOENIX-HEAT-00008 | `AHODM_enuGetHeatOpenCircuitStatus` | 加热与分时复用 | `LBTY_tenuErrorStatus AHODM_enuGetHeatOpenCircuitStatus(u8 u8IdCpy, LDEM_tenuDefectState *penuDefect)` | 故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-HEAT-00009 | `AHODM_enuGetHeatShortToGNDStatus` | 加热与分时复用 | `LBTY_tenuErrorStatus AHODM_enuGetHeatShortToGNDStatus(u8 u8IdCpy, LDEM_tenuDefectState *penuDefect)` | 故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-HEAT-00010 | `AHODM_enuGetHeatOverTempStatus` | 加热与分时复用 | `LBTY_tenuErrorStatus AHODM_enuGetHeatOverTempStatus(u8 u8IdCpy, LDEM_tenuDefectState *penuDefect)` | 故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-HEAT-00011 | `AHMOD_enuGetLowMatOvercurrentInt` | 加热与分时复用 | `LBTY_tenuErrorStatus AHMOD_enuGetLowMatOvercurrentInt(u8 id, LDEM_tenuDefectState *pu8Value)` | 故障管理 |
| HOD-SWAD-PHOENIX-HEAT-00015 | `AHODM_enuGetHeatoffOutStatus` | 加热与分时复用 | `LBTY_tenuErrorStatus AHODM_enuGetHeatoffOutStatus(u8 u8IdCpy, LDEM_tenuDefectState *penuDefect)` | 故障管理 |
| HOD-SWAD-PHOENIX-FLT-00002 | `AFAULTM_vidFaultManageMainFunction` | 故障管理 | `void AFAULTM_vidFaultManageMainFunction(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-FLT-00003 | `AFAULTM_u8GetHodErrSts` | 故障管理 | `uint8 AFAULTM_u8GetHodErrSts(void)` | 应用报文刷新与端到端保护 |
| HOD-SWAD-PHOENIX-FLT-00004 | `AFAULTM_u8GetHodRespErr` | 故障管理 | `uint8 AFAULTM_u8GetHodRespErr(void)` | 应用报文刷新与端到端保护、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-FLT-00005 | `AFAULTM_u8GetSwcFailSts` | 故障管理 | `uint8 AFAULTM_u8GetSwcFailSts(void)` | 应用报文刷新与端到端保护 |
| HOD-SWAD-PHOENIX-FLT-00006 | `AFAULTM_enuGetFaultSts` | 故障管理 | `u8 AFAULTM_enuGetFaultSts(u8 u8FaultIndex)` | 报文信号与诊断数据、加热与分时复用 |
| HOD-SWAD-PHOENIX-FLT-00007 | `AFAULT_u8GetUartCommErr` | 故障管理 | `u8 AFAULT_u8GetUartCommErr(void)` | 报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-FLT-00008 | `AFAULT_u8GetCommunicatinErr` | 故障管理 | `u8 AFAULT_u8GetCommunicatinErr(void)` | 报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-FLT-00009 | `AFATLT_vidLDOErrHandle` | 故障管理 | `void AFATLT_vidLDOErrHandle(void)` | 本组件主函数 |
| HOD-SWAD-PHOENIX-FLT-00010 | `FAULTM_bCheckSession1002Condition` | 故障管理 | `uint8 FAULTM_bCheckSession1002Condition(void)` | UDS 诊断服务 |
| HOD-SWAD-PHOENIX-FLT-00012 | `DMCU_enuGetFlashTestErrSta` | 故障管理 | `LBTY_tenuErrorStatus DMCU_enuGetFlashTestErrSta(u8 u8Id, LDEM_tenuDefectState *penuDefect)` | 本组件主函数 |
| HOD-SWAD-PHOENIX-MSG-00002 | `AMSG_u8E2eGetHODStsSignal` | 报文信号与诊断数据 | `uint8 AMSG_u8E2eGetHODStsSignal(void)` | 应用报文刷新与端到端保护 |
| HOD-SWAD-PHOENIX-MSG-00003 | `AMSG_enuGetLoseErrtState` | 报文信号与诊断数据 | `LBTY_tenuErrorStatus AMSG_enuGetLoseErrtState(u8 u8Id, LDEM_tenuDefectState *penuDefect)` | 故障管理 |
| HOD-SWAD-PHOENIX-MSG-00004 | `AMSG_bolGetToutFlg0x13C` | 报文信号与诊断数据 | `boolean AMSG_bolGetToutFlg0x13C(void)` | 应用报文刷新与端到端保护、故障管理 |
| HOD-SWAD-PHOENIX-MSG-00005 | `AMSG_bolGetToutFlg0x238` | 报文信号与诊断数据 | `boolean AMSG_bolGetToutFlg0x238(void)` | 应用报文刷新与端到端保护、加热与分时复用 |
| HOD-SWAD-PHOENIX-MSG-00006 | `AMSG_bolComJudgeVltLevel` | 报文信号与诊断数据 | `boolean AMSG_bolComJudgeVltLevel(void)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-MSG-00007 | `AMSG_vidDetectDtcMainFunction` | 报文信号与诊断数据 | `void AMSG_vidDetectDtcMainFunction(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-MSG-00008 | `AMSG_vidPreProgramConditionCheck` | 报文信号与诊断数据 | `void AMSG_vidPreProgramConditionCheck(void)` | UDS 诊断服务 |
| HOD-SWAD-PHOENIX-MSG-00009 | `App_GetSleepRequest` | 报文信号与诊断数据 | `boolean App_GetSleepRequest(void)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-MSG-00010 | `AMSG_u8DescWriteDid3715` | 报文信号与诊断数据 | `Std_ReturnType AMSG_u8DescWriteDid3715(uint8 *pu8Data, uint8 *ErrorCode)` | UDS 诊断服务 |
| HOD-SWAD-PHOENIX-MSG-00011 | `DVTEST_vidWriteDid3756` | 报文信号与诊断数据 | `LBTY_tenuErrorStatus DVTEST_vidWriteDid3756(u8 *pu8Data)` | UDS 诊断服务 |
| HOD-SWAD-PHOENIX-E2E-00002 | `App_vidRefreshInputs` | 应用报文刷新与端到端保护 | `void App_vidRefreshInputs(void)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-E2E-00003 | `App_vidRefreshOutputs` | 应用报文刷新与端到端保护 | `void App_vidRefreshOutputs(void)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-E2E-00004 | `E2E_enuGetCrcErrtState` | 应用报文刷新与端到端保护 | `LBTY_tenuErrorStatus E2E_enuGetCrcErrtState(u8 u8Id, LDEM_tenuDefectState *penuDefect)` | 故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-E2E-00005 | `E2E_enuGetCntErrtState` | 应用报文刷新与端到端保护 | `LBTY_tenuErrorStatus E2E_enuGetCntErrtState(u8 u8Id, LDEM_tenuDefectState *penuDefect)` | 故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-E2E-00006 | `E2E_enuGetInvalidValErrtState` | 应用报文刷新与端到端保护 | `LBTY_tenuErrorStatus E2E_enuGetInvalidValErrtState(u8 u8Id, LDEM_tenuDefectState *penuDefect)` | 故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-E2E-00007 | `E2E_enuGetCanCommenStat` | 应用报文刷新与端到端保护 | `LBTY_tenuErrorStatus E2E_enuGetCanCommenStat(u8 u8Id, LDEM_tenuDefectState *penuDefect)` | 故障管理 |
| HOD-SWAD-PHOENIX-DIA-00002 | `DIAP_vidUdsMainFuntion` | 通信诊断调度与休眠 | `void DIAP_vidUdsMainFuntion(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-DIA-00003 | `DIAP_vidCanMainFunction` | 通信诊断调度与休眠 | `void DIAP_vidCanMainFunction(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-DIA-00004 | `DIAP_vidE2eMainFunction` | 通信诊断调度与休眠 | `void DIAP_vidE2eMainFunction(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-DIA-00005 | `DIAP_vidDvMsgMainFuntion` | 通信诊断调度与休眠 | `void DIAP_vidDvMsgMainFuntion(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-OS-00002 | `HTOS_vidStartOS` | 任务调度 | `void HTOS_vidStartOS(void)` | 启动编排 |
| HOD-SWAD-PHOENIX-OS-00003 | `HTOS_vidScheduler` | 任务调度 | `void HTOS_vidScheduler(void)` | 主循环 |
| HOD-SWAD-PHOENIX-OS-00004 | `HTOS_u8ActivateTask` | 任务调度 | `u8 HTOS_u8ActivateTask(u8 u8TaskNbr, tenuTaskState enuState)` | 激活表处理 |
| HOD-SWAD-PHOENIX-OS-00005 | `HTOS_u8TerminateTask` | 任务调度 | `u8 HTOS_u8TerminateTask(u8 u8TaskNbr, tenuTaskState enuState)` | 休眠流程 |
| HOD-SWAD-PHOENIX-OS-00006 | `ASPU_vidInitialization` | 任务调度 | `void ASPU_vidInitialization(LBTY_tenuBoolean enuBistCondStatus, LBTY_tenuBoolean enuRecoveryCondStatus)` | 启动编排 |
| HOD-SWAD-PHOENIX-OS-00007 | `HTOS_enuGetTaskTiming` | 任务调度 | `LBTY_tenuErrorStatus HTOS_enuGetTaskTiming(u8 u8TaskNbr, u32 *pu32ExecTime, u32 *pu32Interval)` | 任务存活监控 |
| HOD-SWAD-PHOENIX-SMI-00002 | `SMIC_vidInitClkGenerator` | 启动编排 | `void SMIC_vidInitClkGenerator(void)` | 主函数 |
| HOD-SWAD-PHOENIX-SMI-00003 | `vidCallStdInit` | 启动编排 | `void vidCallStdInit(void)` | 主函数 |
| HOD-SWAD-PHOENIX-SMI-00004 | `vidCheckModesConditions` | 启动编排 | `void vidCheckModesConditions(void)` | 主函数 |
| HOD-SWAD-PHOENIX-SWD-00002 | `SWDM_vidInit` | 任务存活监控 | `void SWDM_vidInit(void)` | 启动编排 |
| HOD-SWAD-PHOENIX-SWD-00003 | `SWDM_enuUpdateActivity` | 任务存活监控 | `LBTY_tenuErrorStatus SWDM_enuUpdateActivity(u8 EntityIDCpy)` | 各周期任务 |
| HOD-SWAD-PHOENIX-SWD-00004 | `SWDM_vidRunnable` | 任务存活监控 | `void SWDM_vidRunnable(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-COM-00002 | `Com_SendSignal` | CAN 通信协议栈 | `uint8 Com_SendSignal(Com_SignalIdType SignalId, const void *SignalDataPtr)` | 应用报文刷新与端到端保护、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-COM-00003 | `Com_ReceiveSignal` | CAN 通信协议栈 | `uint8 Com_ReceiveSignal(Com_SignalIdType SignalId, void *SignalDataPtr)` | 应用报文刷新与端到端保护、报文信号与诊断数据、SWC 开关通信与识别 |
| HOD-SWAD-PHOENIX-COM-00004 | `Com_IpduGroupControl` | CAN 通信协议栈 | `void Com_IpduGroupControl(Com_IpduGroupVector ipduGroupVector, boolean Initialize)` | 通信诊断调度与休眠、UDS 诊断服务 |
| HOD-SWAD-PHOENIX-COM-00005 | `Com_MainFunctionRx` | CAN 通信协议栈 | `void Com_MainFunctionRx(void)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-COM-00006 | `Com_MainFunctionTx` | CAN 通信协议栈 | `void Com_MainFunctionTx(void)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-COM-00007 | `CanSM_RequestComMode` | CAN 通信协议栈 | `Std_ReturnType CanSM_RequestComMode(NetworkHandleType network, ComM_ModeType ComM_Mode)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-COM-00008 | `CanSM_MainFunction` | CAN 通信协议栈 | `void CanSM_MainFunction(void)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-COM-00009 | `CanTp_MainFunction` | CAN 通信协议栈 | `void CanTp_MainFunction(void)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-NM-00002 | `CanNm_NetworkRequest` | CAN 网络管理 | `Std_ReturnType CanNm_NetworkRequest(NetworkHandleType nmChannelHandle)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-NM-00003 | `CanNm_NetworkRelease` | CAN 网络管理 | `Std_ReturnType CanNm_NetworkRelease(NetworkHandleType nmChannelHandle)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-NM-00004 | `CanNm_GetState` | CAN 网络管理 | `Std_ReturnType CanNm_GetState(NetworkHandleType nmChannelHandle, Nm_StateType *nmStatePtr, Nm_ModeType *nmModePtr)` | 报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-NM-00005 | `CanNm_MainFunction` | CAN 网络管理 | `void CanNm_MainFunction(void)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-DCM-00002 | `Dcm_Init` | UDS 诊断服务 | `void Dcm_Init(const uint32 *ConfigPtr)` | 启动编排 |
| HOD-SWAD-PHOENIX-DCM-00003 | `Dcm_MainFunction` | UDS 诊断服务 | `void Dcm_MainFunction(void)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-DCM-00004 | `Dcm_GetSesCtrlType` | UDS 诊断服务 | `Std_ReturnType Dcm_GetSesCtrlType(Dcm_SesCtrlType *SesCtrlType)` | 报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-DEM-00002 | `Dem_PreInit` | 诊断事件管理 | `void Dem_PreInit(void)` | 启动编排 |
| HOD-SWAD-PHOENIX-DEM-00003 | `Dem_Init` | 诊断事件管理 | `void Dem_Init(const Dem_ConfigType *ConfigPtr)` | 启动编排 |
| HOD-SWAD-PHOENIX-DEM-00004 | `Dem_SetEventStatus` | 诊断事件管理 | `Std_ReturnType Dem_SetEventStatus(Dem_EventIdType EventId, Dem_EventStatusType EventStatus)` | 报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-DEM-00005 | `Dem_MainFunction` | 诊断事件管理 | `void Dem_MainFunction(void)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-DEM-00006 | `Dem_ClearDTC` | 诊断事件管理 | `Dem_ReturnClearDTCType Dem_ClearDTC(uint32 DTC, Dem_DTCFormatType DTCFormat, Dem_DTCOriginType DTCOrigin)` | UDS 诊断服务 |
| HOD-SWAD-PHOENIX-NVM-00002 | `HNVM_vidInit` | 非易失存储 | `void HNVM_vidInit(void)` | 启动编排 |
| HOD-SWAD-PHOENIX-NVM-00003 | `HNVM_vidMainFunction` | 非易失存储 | `void HNVM_vidMainFunction(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-NVM-00004 | `HNVM_enuReadById` | 非易失存储 | `LBTY_tenuErrorStatus HNVM_enuReadById(u16 u16Id, u16 *u16Data)` | 报文信号与诊断数据、UDS 诊断服务 |
| HOD-SWAD-PHOENIX-NVM-00005 | `HNVM_enuWriteById` | 非易失存储 | `LBTY_tenuErrorStatus HNVM_enuWriteById(u16 u16Id, u16 u16Data)` | 报文信号与诊断数据、UDS 诊断服务 |
| HOD-SWAD-PHOENIX-NVM-00006 | `HNVM_stdReadZone` | 非易失存储 | `LBTY_tenuErrorStatus HNVM_stdReadZone(HNVM_tenuZoneId enuZoneId)` | 报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-NVM-00007 | `HNVM_stdWriteZone` | 非易失存储 | `LBTY_tenuErrorStatus HNVM_stdWriteZone(HNVM_tenuZoneId enuZoneId)` | 报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-NVM-00008 | `HNVM_stdWriteDTC` | 非易失存储 | `LBTY_tenuErrorStatus HNVM_stdWriteDTC(void)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-NVM-00009 | `HNVM_enuGetEepErrtState` | 非易失存储 | `LBTY_tenuErrorStatus HNVM_enuGetEepErrtState(u8 u8Id, LDEM_tenuDefectState *penuDefect)` | 故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-NVM-00010 | `HNVM_enuIsWritePending` | 非易失存储 | `LBTY_tenuBoolean HNVM_enuIsWritePending(void)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-NVM-00011 | `DMEM_vidWriteEmulatedEepromScheduler` | 非易失存储 | `void DMEM_vidWriteEmulatedEepromScheduler(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-NVM-00012 | `DMEM_vidLowLevelDriver` | 非易失存储 | `void DMEM_vidLowLevelDriver(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-BRQ-00002 | `Boot_ReprogramCallBack` | 编程请求 | `void Boot_ReprogramCallBack()` | UDS 诊断服务 |
| HOD-SWAD-PHOENIX-VLT-00002 | `HVLT_vidInit` | 电压监测 | `void HVLT_vidInit(void)` | 启动编排 |
| HOD-SWAD-PHOENIX-VLT-00003 | `HVLT_vidRunnableUpdtUnfiltered` | 电压监测 | `void HVLT_vidRunnableUpdtUnfiltered(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-VLT-00004 | `HVLT_vidRunnableUpdtFiltered` | 电压监测 | `void HVLT_vidRunnableUpdtFiltered(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-VLT-00005 | `HVLT_enuGetPotFiltered` | 电压监测 | `LBTY_tenuErrorStatus HVLT_enuGetPotFiltered(u8 u8EleCpy, u16 *u16Voltage)` | 加热与分时复用、报文信号与诊断数据、SWC 开关通信与识别 |
| HOD-SWAD-PHOENIX-VLT-00006 | `HVLT_enuGetDefectState` | 电压监测 | `LBTY_tenuErrorStatus HVLT_enuGetDefectState(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 故障管理、加热与分时复用、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-TMP-00002 | `HTEMP_vidInit` | 温度监测 | `void HTEMP_vidInit(void)` | 启动编排 |
| HOD-SWAD-PHOENIX-TMP-00003 | `HTEMP_vidRunnableUpdtUnfiltered` | 温度监测 | `void HTEMP_vidRunnableUpdtUnfiltered(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-TMP-00004 | `HTEMP_vidRunnableUpdtFiltered` | 温度监测 | `void HTEMP_vidRunnableUpdtFiltered(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-TMP-00005 | `HTEMP_enuGetTempFiltered` | 温度监测 | `LBTY_tenuErrorStatus HTEMP_enuGetTempFiltered(u8 u8EleCpy, u16 *u16Temperature)` | 加热与分时复用、离手检测 |
| HOD-SWAD-PHOENIX-TMP-00006 | `HTEMP_enuGetNTCAdOCSCDefect` | 温度监测 | `LBTY_tenuErrorStatus HTEMP_enuGetNTCAdOCSCDefect(u8 u8Id, LDEM_tenuDefectState *enuDefect)` | 加热与分时复用、故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-TMP-00007 | `HTEMPRAG_vidHandleTempRange` | 温度监测 | `void HTEMPRAG_vidHandleTempRange(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-SWC-00002 | `HSWC_vidHodSwcRxMainFun` | SWC 开关通信与识别 | `void HSWC_vidHodSwcRxMainFun(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-SWC-00003 | `HSWC_vidHodSwcComMainFun` | SWC 开关通信与识别 | `void HSWC_vidHodSwcComMainFun(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-SWC-00004 | `HSWC_vidUARTIRQHandler` | SWC 开关通信与识别 | `void HSWC_vidUARTIRQHandler(enuUARTIDN enuUART_ID, u8 u8data)` | UART 驱动、中断管理 |
| HOD-SWAD-PHOENIX-SWC-00005 | `HSWC_vidUARTLineStatusErrorIRQHandler` | SWC 开关通信与识别 | `void HSWC_vidUARTLineStatusErrorIRQHandler(enuUARTIDN enuUART_ID, u32 u32Status)` | UART 驱动、中断管理 |
| HOD-SWAD-PHOENIX-SWC-00006 | `HSWC_enuGetReceiveSignalVal` | SWC 开关通信与识别 | `LBTY_tenuErrorStatus HSWC_enuGetReceiveSignalVal(tenuSWC enuSwcSelect, u8 u8SignalId, u8 *pu8Data)` | 应用报文刷新与端到端保护、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-SWC-00007 | `HSWC_enuSetSignalVal` | SWC 开关通信与识别 | `LBTY_tenuErrorStatus HSWC_enuSetSignalVal(tenuSWC enuSwcSelect, u8 u8SignalId, u8 u8SetVal)` | 故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-SWC-00008 | `HSWC_enuGetSwcLeftComErrSts` | SWC 开关通信与识别 | `LBTY_tenuErrorStatus HSWC_enuGetSwcLeftComErrSts(u8 u8Id, LDEM_tenuDefectState *penuDefect)` | 报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-SWC-00009 | `HSWC_enuGetSwcRightComErrSts` | SWC 开关通信与识别 | `LBTY_tenuErrorStatus HSWC_enuGetSwcRightComErrSts(u8 u8Id, LDEM_tenuDefectState *penuDefect)` | 报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-SWC-00010 | `HSWC_enuGetSwcStuckSts` | SWC 开关通信与识别 | `LBTY_tenuErrorStatus HSWC_enuGetSwcStuckSts(u8 u8Id, LDEM_tenuDefectState *penuDefect)` | 应用报文刷新与端到端保护、故障管理 |
| HOD-SWAD-PHOENIX-SWC-00011 | `HSWC_enuGetRightPhyButtonSts` | SWC 开关通信与识别 | `LBTY_tenuErrorStatus HSWC_enuGetRightPhyButtonSts(u8 u8Id, LDEM_tenuDefectState *penuDefect)` | 故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-SWC-00012 | `HSWC_u8GetC4IGStatus` | SWC 开关通信与识别 | `u8 HSWC_u8GetC4IGStatus(void)` | 故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-KEY-00002 | `HKEY_vidKeyMainFunction` | 物理按键监测 | `void HKEY_vidKeyMainFunction(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-KEY-00003 | `HKEY_u8GetKeyState` | 物理按键监测 | `u8 HKEY_u8GetKeyState(void)` | SWC 开关通信与识别、应用报文刷新与端到端保护 |
| HOD-SWAD-PHOENIX-KEY-00004 | `HKEY_GetKeyErrState` | 物理按键监测 | `LBTY_tenuErrorStatus HKEY_GetKeyErrState(uint8 u8KeyID, LDEM_tenuDefectState *penuDefect)` | 故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-KEY-00005 | `HSWC_enuGetC1ADkeyErrSts` | 物理按键监测 | `LBTY_tenuErrorStatus HSWC_enuGetC1ADkeyErrSts(u8 u8Id, LDEM_tenuDefectState *penuDefect)` | 报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-DIO-00002 | `DDIO_enuSetPin` | 数字输出 | `LBTY_tenuErrorStatus DDIO_enuSetPin(u8 u8PinCpy)` | 加热与分时复用、SWC 开关通信与识别、故障管理 |
| HOD-SWAD-PHOENIX-DIO-00003 | `DDIO_enuRstPin` | 数字输出 | `LBTY_tenuErrorStatus DDIO_enuRstPin(u8 u8PinCpy)` | 加热与分时复用、SWC 开关通信与识别、故障管理 |
| HOD-SWAD-PHOENIX-ADC-00002 | `DADC_enuInit` | ADC 驱动 | `LBTY_tenuErrorStatus DADC_enuInit(void)` | 启动编排 |
| HOD-SWAD-PHOENIX-ADC-00003 | `DADC_vidMainFunction` | ADC 驱动 | `void DADC_vidMainFunction(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-ADC-00004 | `DADC_enuGetAdSingle` | ADC 驱动 | `LBTY_tenuErrorStatus DADC_enuGetAdSingle(u8 u8AdLogicChannelCpy, pu16 pu16AdConvResult)` | 电压监测、温度监测、物理按键监测、离手检测 |
| HOD-SWAD-PHOENIX-ADC-00005 | `DADC_u8GetADCErrorState` | ADC 驱动 | `u8 DADC_u8GetADCErrorState(void)` | 故障管理 |
| HOD-SWAD-PHOENIX-ADC-00006 | `DADC_enuGetRegisterCheckErr` | ADC 驱动 | `LBTY_tenuErrorStatus DADC_enuGetRegisterCheckErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 故障管理 |
| HOD-SWAD-PHOENIX-CAN-00002 | `Can_Init` | CAN 控制器驱动 | `void Can_Init(const Can_ConfigType *Config)` | 启动编排 |
| HOD-SWAD-PHOENIX-CAN-00003 | `Can_Write` | CAN 控制器驱动 | `Std_ReturnType Can_Write(Can_HwHandleType Hth, const Can_PduType *PduInfo)` | CAN 通信协议栈 |
| HOD-SWAD-PHOENIX-CAN-00004 | `Can_SetControllerMode` | CAN 控制器驱动 | `Std_ReturnType Can_SetControllerMode(uint8 Controller, Can_ControllerStateType Transition)` | CAN 通信协议栈 |
| HOD-SWAD-PHOENIX-CAN-00005 | `Can_MainFunction_Mode` | CAN 控制器驱动 | `void Can_MainFunction_Mode(void)` | CAN 通信协议栈 |
| HOD-SWAD-PHOENIX-EEP-00002 | `Eep_Init` | DFlash 驱动 | `void Eep_Init(void)` | 启动编排 |
| HOD-SWAD-PHOENIX-EEP-00003 | `Eep_Read` | DFlash 驱动 | `Std_ReturnType Eep_Read(uint32 TargetAddress, uint8 *SourceAddress, uint32 Length)` | 非易失存储、诊断事件管理、编程请求 |
| HOD-SWAD-PHOENIX-EEP-00004 | `Eep_Write` | DFlash 驱动 | `Std_ReturnType Eep_Write(uint32 TargetAddress, uint8 *SourceAddress, uint32 Length)` | 非易失存储、诊断事件管理、编程请求 |
| HOD-SWAD-PHOENIX-EEP-00005 | `Eep_EraseSector` | DFlash 驱动 | `Std_ReturnType Eep_EraseSector(uint32 TargetAddress)` | 非易失存储、编程请求 |
| HOD-SWAD-PHOENIX-EEP-00006 | `Eep_EraseDtc` | DFlash 驱动 | `Std_ReturnType Eep_EraseDtc(void)` | 诊断事件管理 |
| HOD-SWAD-PHOENIX-EEP-00007 | `Eep_ReadHwVer` | DFlash 驱动 | `Std_ReturnType Eep_ReadHwVer(typEcuHwNumber_F110 *SourceAddress)` | 报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-ISR-00002 | `HardFault_Handler` | 中断管理 | `void HardFault_Handler(void)` | 内核向量表 |
| HOD-SWAD-PHOENIX-ISR-00003 | `NMI_Handler` | 中断管理 | `void NMI_Handler(void)` | 内核向量表 |
| HOD-SWAD-PHOENIX-MCU-00002 | `DMCU_enuReset` | 时钟、复位与时基 | `void DMCU_enuReset(void)` | 编程请求、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-MCU-00003 | `DMCU_enuSysTickInit` | 时钟、复位与时基 | `void DMCU_enuSysTickInit(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-MCU-00004 | `DMCU_vidEnterCriticalZone` | 时钟、复位与时基 | `void DMCU_vidEnterCriticalZone(void)` | 任务调度 及各组件 |
| HOD-SWAD-PHOENIX-MCU-00005 | `DMCU_vidExitCriticalZone` | 时钟、复位与时基 | `void DMCU_vidExitCriticalZone(void)` | 任务调度 及各组件 |
| HOD-SWAD-PHOENIX-MFS-00002 | `DMFS_vidStartupTest` | MCU 安全机制 | `void DMFS_vidStartupTest(void)` | 主函数 |
| HOD-SWAD-PHOENIX-MFS-00003 | `DMFS_vidScmCheck` | MCU 安全机制 | `void DMFS_vidScmCheck(void)` | 主函数 |
| HOD-SWAD-PHOENIX-MFS-00004 | `DMFS_vidInit` | MCU 安全机制 | `void DMFS_vidInit(void)` | 启动编排 |
| HOD-SWAD-PHOENIX-MFS-00005 | `DMFS_vidhandleOperation` | MCU 安全机制 | `void DMFS_vidhandleOperation(void)` | 故障管理 |
| HOD-SWAD-PHOENIX-MFS-00006 | `DMFS_enuGetCPUErr` | MCU 安全机制 | `LBTY_tenuErrorStatus DMFS_enuGetCPUErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-MFS-00007 | `DMFS_vidCheckStackOverFlowErr` | MCU 安全机制 | `LBTY_tenuErrorStatus DMFS_vidCheckStackOverFlowErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 故障管理 |
| HOD-SWAD-PHOENIX-MFS-00008 | `DMFS_vidSystemReset` | MCU 安全机制 | `void DMFS_vidSystemReset(void)` | 主函数、启动编排、任务存活监控 |
| HOD-SWAD-PHOENIX-MFS-00010 | `DMFS_vidMpuSetPartition` | MCU 安全机制 | `void DMFS_vidMpuSetPartition(u8 u8Partition)` | 启动编排、任务调度 |
| HOD-SWAD-PHOENIX-MFS-00011 | `DMFS_vidCoreExceptionHandler` | MCU 安全机制 | `void DMFS_vidCoreExceptionHandler(void)` | 中断管理 |
| HOD-SWAD-PHOENIX-MFS-00012 | `DMFS_enuGetRegLockErr` | MCU 安全机制 | `LBTY_tenuErrorStatus DMFS_enuGetRegLockErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 故障管理 |
| HOD-SWAD-PHOENIX-MFS-00013 | `DMFS_enuGetFlashIntegrityErr` | MCU 安全机制 | `LBTY_tenuErrorStatus DMFS_enuGetFlashIntegrityErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 启动编排、故障管理 |
| HOD-SWAD-PHOENIX-PORT-00002 | `DPORT_enuInit` | 端口驱动 | `LBTY_tenuErrorStatus DPORT_enuInit(void)` | 启动编排 |
| HOD-SWAD-PHOENIX-PORT-00003 | `DPORT_enuReadPin` | 端口驱动 | `GPIO_LVL_t DPORT_enuReadPin(u8 u8PinCpy)` | 加热与分时复用、数字输出 |
| HOD-SWAD-PHOENIX-PORT-00004 | `DPORT_enuSetPin` | 端口驱动 | `LBTY_tenuErrorStatus DPORT_enuSetPin(u8 u8PinCpy)` | 数字输出 |
| HOD-SWAD-PHOENIX-PORT-00005 | `DPORT_enuClearPin` | 端口驱动 | `LBTY_tenuErrorStatus DPORT_enuClearPin(u8 u8PinCpy)` | 数字输出 |
| HOD-SWAD-PHOENIX-PORT-00006 | `DPORT_enuTogglePin` | 端口驱动 | `LBTY_tenuErrorStatus DPORT_enuTogglePin(u8 u8PinCpy)` | 数字输出、看门狗驱动 |
| HOD-SWAD-PHOENIX-PORT-00007 | `DPORT_vidSleepModeSet` | 端口驱动 | `void DPORT_vidSleepModeSet(u8 u8Status)` | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-UART-00002 | `DUART_vidUartInit` | UART 驱动 | `void DUART_vidUartInit(void)` | 启动编排、SWC 开关通信与识别 |
| HOD-SWAD-PHOENIX-UART-00003 | `DUART_u32WriteByte` | UART 驱动 | `u32 DUART_u32WriteByte(enuUARTIDN id, u8 u8Data)` | SWC 开关通信与识别 |
| HOD-SWAD-PHOENIX-UART-00004 | `DUART_u32WriteData` | UART 驱动 | `u32 DUART_u32WriteData(enuUARTIDN id, const u8 *pu8Data, u32 u32Len)` | SWC 开关通信与识别 |
| HOD-SWAD-PHOENIX-WDG-00002 | `DWDG_vidInit` | 看门狗驱动 | `void DWDG_vidInit(void)` | 启动编排 |
| HOD-SWAD-PHOENIX-WDG-00003 | `DWDG_vidTrigger` | 看门狗驱动 | `void DWDG_vidTrigger(void)` | 任务调度 |
| HOD-SWAD-PHOENIX-WDG-00004 | `DWDG_vidRefresh` | 看门狗驱动 | `void DWDG_vidRefresh(void)` | 启动编排、任务存活监控 |
| HOD-SWAD-PHOENIX-WDG-00005 | `DWDG_vidExterWdgTrigger` | 看门狗驱动 | `void DWDG_vidExterWdgTrigger(void)` | 启动编排、通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-WDG-00006 | `DWDG_vidReset` | 看门狗驱动 | `void DWDG_vidReset(void)` | 编程请求 |
| HOD-SWAD-PHOENIX-WDG-00007 | `DCFS_enuGetWdgErrDiag` | 看门狗驱动 | `LBTY_tenuErrorStatus DCFS_enuGetWdgErrDiag(u8 id, LDEM_tenuDefectState *pu8Value)` | 故障管理 |
| HOD-SWAD-PHOENIX-WDG-00009 | `DWDG_vidLatentFaultTest` | 看门狗驱动 | `void DWDG_vidLatentFaultTest(void)` | 启动编排 |
| HOD-SWAD-PHOENIX-IFC-00002 | `SchM_Switch_Dcm_DcmCommunicationControl_0` | 接口门面与协议栈集成 | `Std_ReturnType SchM_Switch_Dcm_DcmCommunicationControl_0(Rte_ModeType_DcmCommunicationControl_0 nextMode)` | UDS 诊断服务 |

### 7.2.5 子系统Subsystems

每个子系统单独开发和集成测试。

| 子系统 | 组件 | 提供给其他子系统的接口 | 集成测试阶段 |
|---|---|---|---|
| APP (应用层) | 离手检测、加热与分时复用、故障管理、报文信号与诊断数据、应用报文刷新与端到端保护、通信诊断调度与休眠 | 无，由任务调度器调用主函数 | 第 4 阶段：应用集成 |
| SVC (服务层) | 任务调度、启动编排、任务存活监控、CAN 通信协议栈、CAN 网络管理、UDS 诊断服务、诊断事件管理、非易失存储、编程请求 | 调度、通信、诊断、网络管理、存储、编程请求 | 第 3 阶段：服务集成 |
| HAL (硬件抽象层) | 电压监测、温度监测、SWC 开关通信与识别、物理按键监测、感应触摸库、数字输出 | 电压、温度、按键、SWC、感应和数字输出 | 第 2 阶段：板级硬件集成 |
| MCAL (微控制器抽象层) | ADC 驱动、CAN 控制器驱动、DFlash 驱动、中断管理、时钟、复位与时基、MCU 安全机制、端口驱动、UART 驱动、看门狗驱动 | ADC、CAN、DFlash、中断、时钟复位、安全机制、端口、UART、看门狗 | 第 1 阶段：驱动集成 |
| CHIP (芯片支持层) | 芯片外设驱动库、芯片功能安全库 | 外设驱动和安全库函数 | 第 1 阶段：驱动集成 |
| COMMON (横切层) | 接口门面与协议栈集成、公共基础库 | 接口门面、回调、公共算法和类型 | 随各阶段集成 |
| BOOT (引导程序层) | 引导程序 | 重编程标志、应用有效标志（DFlash） | 独立集成，应用集成后做刷写联调 |

**免于干扰设计**

| 分区 | 组件 | 措施 |
|---|---|---|
| ASIL B 分区 | 离手检测、加热与分时复用、故障管理、报文信号与诊断数据、应用报文刷新与端到端保护、通信诊断调度与休眠、任务调度、启动编排、任务存活监控、SWC 开关通信与识别、物理按键监测、电压监测、温度监测、数字输出、非易失存储及其使用的驱动、安全库、接口门面和公共基础库 | 安全数据集中放在独立的 RAM 段；输入经校验、范围检查或 E2E 检查后使用 |
| QM 分区 | CAN 通信协议栈、CAN 网络管理、UDS 诊断服务、诊断事件管理、编程请求 | 不写安全数据段；0x13C、0x238、0x237、0x29F 由 E2E 保护，通信栈出错时可检出 |

- 内存干扰：调度 QM 组件的主函数前，MPU 将安全数据段设为只读，返回后恢复读写。代码区只允许读取和执行；安全相关的栈和外设寄存器区同样由 MPU 保护。越权访问被阻止并触发 HardFault，按内核硬件异常处理。上电自检结束后恢复 MPU 的运行期配置。
- 时间干扰：任务存活监控检查安全相关任务按期执行，QM 任务超时导致的延迟由内部看门狗检出。全部周期任务的执行时间和激活周期受监控，执行超过 1 ms 或未按周期执行连续 2 个周期时复位 MCU。
- 通信干扰：CAN 使用 E2E 保护，UART 使用校验和、应答超时和 C1 电压冗余判断。

## 7.3 内存消耗Memory Consumption HOD-SWAD-PHOENIX-SYS-00012

### 7.3.1 内存大小Memory Size HOD-SWAD-PHOENIX-SYS-00013

下表为应用程序和引导程序链接结果的统计值。Flash Code 列包含代码和常量，初始值已计入该列。

| 子系统 Subsystem | Flash Code (bytes) | ROM Init Data (bytes) | RAM Code (bytes) | RAM Data (bytes) | RAM Stack (bytes) | EEPROM (bytes) |
|---|---|---|---|---|---|---|
| APP 应用层 | 17461 | 已计入 Flash Code | 0 | 2225 | 共用 | 0 |
| SVC 服务层 | 39680 | 已计入 Flash Code | 0 | 3643 | 共用 | 主区 4096、备份区 4096、DTC 4096、标志和计数 2048 |
| HAL 硬件抽象层 | 13256 | 已计入 Flash Code | 0 | 2086 | 共用 | 0 |
| MCAL 微控制器抽象层 | 12237 | 已计入 Flash Code | 0 | 413 | 共用 | 0 |
| CHIP 芯片支持层 | 40614 | 已计入 Flash Code | 0 | 688 | 共用 | 0 |
| COMMON 横切层 | 22050 | 已计入 Flash Code | 0 | 2453 | 共用 | 0 |
| 编译器运行库、堆和链接器数据 | 7776 | 已计入 Flash Code | 0 | 1530 | 2944 | 0 |
| 应用程序合计 | 153074 | — | 0 | 13038 | 2944 | 14336 |
| BOOT 引导程序 | 49874 | 已计入 Flash Code | 592（下载的 Flash Driver） | 11839 | 3072 | 密码算法 16384、元数据 2048 |

| 存储器 | 可用 (bytes) | 已用 (bytes) | 使用率 | 目标 |
|---|---|---|---|---|
| 应用 PFlash 区 | 188416 | 153074 | 81.2% | ≤80%，即 150732 |
| SRAM（应用运行时） | 16384 | 15982 | 97.5% | ≤80%，即 13107 |
| DFlash | 32768 | 按分区全部分配 | 100%（分区） | 【TBD-待补充：NV-RAM 使用率的统计口径（按分区或按有效数据）】 |

SOP 前应用 PFlash 至少减少 2342 字节，SRAM 至少减少 2875 字节。减少的途径见 7.5。

### 7.3.2 内存映射Memory Map

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
left to right direction
rectangle "PFlash 224 KB" as P {
  rectangle "0x00000000～0x00009FFF\n引导程序 40 KB" as P1 #FCE4D6
  rectangle "0x0000A000～0x00037FFF\n应用程序 184 KB" as P2 #E2F0D9
}
rectangle "DFlash 32 KB" as D {
  rectangle "0x10000000～0x10003FFF\n引导程序密码算法 16 KB" as D1 #FCE4D6
  rectangle "0x10004000～0x10004FFF\n应用参数主区 4 KB" as D2 #E2F0D9
  rectangle "0x10005000～0x10005FFF\n应用参数备份区 4 KB" as D3 #E2F0D9
  rectangle "0x10006000～0x100067FF\n重编程标志、生产信息、计数 2 KB" as D4 #DDEBF7
  rectangle "0x10006800～0x100077FF\nDTC 4 KB" as D5 #E2F0D9
  rectangle "0x10007800～0x10007FFF\n引导程序元数据 2 KB" as D6 #FCE4D6
}
rectangle "SRAM 16 KB" as R {
  rectangle "0x20000000\n向量表与非初始化区" as R1 #DDEBF7
  rectangle "0x200000E0\n应用数据 13216 字节" as R2 #E2F0D9
  rectangle "0x20003480\n主堆栈 2944 字节" as R3 #FFF2CC
}
P1 -[hidden]- P2
D1 -[hidden]- D2
R1 -[hidden]- R2
@enduml
```

| 内存段Memory Segment | 类型Type | 起始地址Start Address | 长度Length |
|---|---|---|---|
| BOOT_CODE | PFlash | 0x00000000 | 40 KB |
| BOOT_INFO（F193、F111、F110、F150） | PFlash | 0x00009FC0 | 64 B |
| APP_CODE | PFlash | 0x0000A000 | 184 KB |
| APP_VALID_FLAG | PFlash | 0x00037BF8 | 8 B |
| BOOT_CRYPTO | DFlash | 0x10000000 | 16 KB |
| NVM_MAIN | DFlash | 0x10004000 | 4 KB |
| NVM_BACKUP | DFlash | 0x10005000 | 4 KB |
| BOOT_REQUEST、F18B 生产日期（请求标志 0x100060F0） | DFlash | 0x10006000 | 1 KB |
| REPROG_COUNTER（计数 0x100064F0） | DFlash | 0x10006400 | 1 KB |
| DTC_DATA | DFlash | 0x10006800 | 4 KB |
| BOOT_META（指纹 0x10007800、安全标志 0x10007820） | DFlash | 0x10007800 | 2 KB |
| FLEXRAM（未使用） | FlexRAM | 0x14000000 | 2 KB |
| RAM_VECTOR | SRAM | 0x20000000 | 192 B |
| RAM_NOINIT | SRAM | 0x200000C0 | 32 B |
| RAM_DATA | SRAM | 0x200000E0 | 13216 B |
| CSTACK | SRAM | 0x20003480 | 2944 B |
| BOOT_FLASH_DRIVER（引导程序运行时） | SRAM | 0x200013B0 | 592 B |

各存储区的安全属性如下，PFlash 和 SRAM 使能 ECC：

| 存储区 | ASIL | MPU 保护 | 说明 |
|---|---|---|---|
| BOOT_CODE、BOOT_INFO、APP_CODE、APP_VALID_FLAG | B | 只允许读取和执行 | 应用程序运行时不写 PFlash |
| BOOT_CRYPTO、BOOT_META | B | 只读 | 应用程序禁止擦写 |
| NVM_MAIN、NVM_BACKUP、BOOT_REQUEST、REPROG_COUNTER、DTC_DATA | B | 只有存储驱动写入 | 共享扇区写入时先读出、修改、擦除再写回；DFlash 的 ECC/EDC 能力【TBD-待补充：DFlash 是否支持 ECC/EDC】 |
| RAM_NOINIT | B | QM 组件不能写入 | 引导程序和应用程序共享，保存复位交接和看门狗诊断状态 |
| RAM_DATA：ASIL B 数据区、CSTACK | B | QM 组件不能写入安全数据区 | 安全数据区由 `SAFETY_START_SEC_VAR` 段组成 |
| RAM_DATA：QM 数据区 | QM | 可读写 | 协议栈缓存和 QM 组件数据 |

| 内存段起始/结束 Memory Segment Start/Stop | 内存类型 Memory Class | 分配段 Assigned Segment |
|---|---|---|
| `<模块>_START_SEC_CODE` / `<模块>_STOP_SEC_CODE` | CODE | APP_CODE |
| `<模块>_START_SEC_CONST` / `<模块>_STOP_SEC_CONST` | CONST | APP_CODE |
| `<模块>_START_SEC_VAR_INIT` / `<模块>_STOP_SEC_VAR_INIT` | VAR | RAM_DATA |
| `<模块>_START_SEC_VAR_ZERO_INIT` / `<模块>_STOP_SEC_VAR_ZERO_INIT` | VAR | RAM_DATA |
| `<模块>_START_SEC_VAR_NOINIT` / `<模块>_STOP_SEC_VAR_NOINIT` | VAR_NOINIT | RAM_NOINIT |
| `SAFETY_START_SEC_VAR` / `SAFETY_STOP_SEC_VAR` | VAR，MPU 保护 | RAM_DATA 内按 MPU 粒度对齐的安全数据区 |

**NVM 数据字典**

| 数据 | 位置 | 长度 (bytes) | 默认值 | 写入时机 | 保护 |
|---|---|---|---|---|---|
| 存储版本号 | 主区、备份区记录 | 2 | ROM 默认值 | 首次上电、版本变化 | 校验和、双份 |
| DV 测试感应偏移、报文调试标志（DID 0x3730、0x3731、0x3732、0x3734） | 主区、备份区记录 | 32 | 0 | 诊断写入 | 校验和、双份 |
| PCBA 激光码（DID 0x3756） | 主区、备份区记录 | 25 | 0 | 产线写入 | 校验和、双份 |
| 当前故障和历史故障 | 主区、备份区记录 | 随故障项定义 | 0 | 故障状态变化 | 校验和、双份 |
| 序列号 F18C | 主区、备份区记录 | 12 | 0x20 | 产线经 DID 0x3715 写入 | 校验和、双份 |
| 安全访问剩余尝试次数 | 主区、备份区记录 | 1 | 3 | 剩余次数变化 | 校验和、双份 |
| DTC 状态和扩展数据 | DTC_DATA | 1392 | 无 DTC | 进入休眠前、清除 DTC 时 | 模块内校验 |
| 重编程标志 | BOOT_REQUEST | 4 | 未编程 | 进入编程会话 | 固定标志值 |
| 生产日期 F18B | BOOT_REQUEST | 3 | 未编程 | 写入序列号时由年份和年内天数换算 | 无 |
| 刷写次数 F010 | REPROG_COUNTER | 4 | 0 | 每次请求编程 | 写后回读 |
| 刷写指纹 F15A、F15B | BOOT_META | 12 | 未编程 | 刷写时 | 无 |
| 硬件号 F110、硬件基线号 F111、供应商硬件号 F193 | BOOT_INFO | 11、2、9 | 出厂值 | 引导程序烧录 | 只读 |

## 7.4 软件鲁棒性分析与设计SW Robustness Analysis and Design

### 7.4.1 故障处理管理Failure Handling Management

故障处理分为检测、确认、仲裁和反应四步。检测和确认在采集数据的组件内完成，仲裁由故障管理组件完成，反应由输出组件执行。

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
start
:采集和检测\n电压、温度、感应、按键、通信、MCU 自检;
:按持续时间或连续次数确认故障;
if (需要立即关断加热?) then (是)
  :2 ms 内关断高边和低边;
else (否)
endif
:故障管理 10 ms 查询全部故障;
:按优先级仲裁 HODErrSts_CAN;
if (内核异常、多位 ECC、时钟丢失、任务超时?) then (是)
  :关断加热、记录复位原因并复位 MCU;
  stop
else (否)
endif
:更新 0x237、0x29F、0x04D、0x7CC;
:DTC 检测任务上报 Dem 事件;
:满足恢复条件后清除故障;
stop
@enduml
```

**时间分配**

| 阶段 | 分配 | 上限 |
|---|---|---|
| 检测与确认 | 各监测任务按 5 ms 或 10 ms 判定，确认时间见下表 | 安全需求的 FDTI |
| 仲裁 | T_FLT 10 ms | 10 ms |
| 信号刷新 | T_E2E 5 ms | 5 ms |
| 报文发送 | 0x237 100 ms，0x29F 20 ms | 0x237 299 ms，0x29F 99 ms（FRTI） |

**故障和反应**

| 故障 | 确认条件 | 反应 | 恢复条件 | 检测组件 | ASIL |
|---|---|---|---|---|---|
| HOD EEPROM 故障 | 上电连续 3 次读取校验错误；或 DFlash 写入、擦除校验失败，重新擦写后仍失败 | HODErrSts_CAN=0x1，DTC B22E042 | 下次上电自检通过；重新写入校验通过 | 非易失存储 | B |
| HOD ROM 故障 | 启动 Flash 完整性检查失败；Flash 多位 ECC 错误达到规定次数，复位后置位 | HODErrSts_CAN=0x2，HODRespErr_CAN=0x1，HODSts_CAN=0x3，不启动安全相关功能 | 重新上电且自检通过 | MCU 安全机制 | B |
| HOD Watchdog 故障 | 外部看门狗潜伏故障诊断 360 ms 内没有复位；运行中发生非预期的看门狗复位 | HODErrSts_CAN=0x3，HODRespErr_CAN=0x1，HODSts_CAN=0x3，SWCLe_CentPushSwtSts=0x0，SWCFailSts=0x1 | 重新上电且自检通过 | 看门狗驱动 | B |
| HOD CPU 故障 | 上电 ADC 时间和参考电压、晶振和稳压器、看门狗时钟比对连续 3 次异常 | HODErrSts_CAN=0x4，HODRespErr_CAN=0x1，HODSts_CAN=0x3，DTC B22E171；ADC 异常时 SWCFailSts=0x1 | 下次上电自检通过 | MCU 安全机制、ADC 驱动 | B |
| TOUCH 故障 | 200 ms 内 1 次 | HODErrSts_CAN=0x6，HODRespErr_CAN=0x1，HODSts_CAN=0x3 | 200 ms 内故障次数为 0，且无 MAT 故障 | 离手检测 | B |
| ADC 模块故障 | 200 ms 内 3 次 | HODErrSts_CAN=0xB，HODRespErr_CAN=0x1，HODSts_CAN=0x3，SWCLe_CentPushSwtSts=0x0，SWCFailSts=0x1 | 200 ms 内少于 3 次 | ADC 驱动 | B |
| 参数配置故障 | 感应配置写入和回读连续 3 次不一致 | HODErrSts_CAN=0xB，HODRespErr_CAN=0x1，HODSts_CAN=0x3，重新初始化感应，DTC B22E386 | 连续 200 ms 一致 | 离手检测 | B |
| 安全寄存器回读故障、写锁定失败 | 写入值与回读值不一致，重新写入后 200 ms 内累计 3 次；写锁定连续 3 次使能失败 | HODErrSts_CAN=0xB，HODRespErr_CAN=0x1，HODSts_CAN=0x3，SWCLe_CentPushSwtSts=0x0，SWCFailSts=0x1 | 200 ms 内回读一致；重新上电后写锁定自检通过 | MCU 安全机制 | B |
| 加热禁能回读失败 | 禁能期间回读值与预期不一致，重新禁能连续 3 次失败 | HODErrSts_CAN=0xB，HODRespErr_CAN=0x1，HODSts_CAN=0x3 | 回读一致 1 次 | 加热与分时复用 | B |
| MAT 开路 | 感应过程中 I<100 且 Q<100 持续 30 ms | 禁能加热，StrWhlHeatErr=0x2，HODErrSts_CAN=0x5，HODRespErr_CAN=0x1，HODSts_CAN=0x3，DTC B22C013 | 10 ms 周期连续 3 次未检测到 | 加热与分时复用 | QM |
| MAT 短路、过流 | 感应过程中 I>16000 且 Q<100 持续 30 ms；或连续 3 次低边过流且 I>16000、Q<100 | 过流时先在中断中关断输出；禁能加热，StrWhlHeatErr=0x1，HODErrSts_CAN=0x5，HODRespErr_CAN=0x1，HODSts_CAN=0x3，DTC B22C111；短路时 0x7CC SensorErr=0x1 | 10 ms 周期连续 3 次未检测到 | 加热与分时复用 | B |
| 加热过温 | MAT 温度 ≥65 ℃ 持续 200 ms | 禁能加热，StrWhlHeatErr=0x5，HODErrSts_CAN=0x7 | MAT 温度 <35 ℃ 且 A2 处于 [0.38 V, 4.87 V)，持续 200 ms | 加热与分时复用 | QM |
| NTC 开路、短路 | A2 ≥4.87 V 或 ≤0.3 V 持续 200 ms | 禁能加热，StrWhlHeatErr=0x5，HODErrSts_CAN=0x7，StrWhlTempInfo=0x7F，DTC B22B013、B22B111 | A2 处于 [0.38 V, 4.87 V) 持续 200 ms 后清除 NTC 故障标志；加热恢复条件同加热过温 | 温度监测 | QM |
| 电源欠压、过压 | 见 5.3 转换 C4 | HODErrSts_CAN=0x8 或 0x9，HODRespErr_CAN=0x1，HODSts_CAN=0x3，PowerSts=0x0，过压时禁能加热，DTC B000116、B000117 | 9～16 V 持续 200 ms | 电压监测 | B |
| LDO 过压、欠压 | LDO 输出 >5.2 V 或 <4.8 V 持续 200 ms | 0x7CC LDO 故障标志置 1，HODErrSts_CAN=0xB，HODRespErr_CAN=0x1，HODSts_CAN=0x3，SWCLe_CentPushSwtSts=0x0，SWCFailSts=0x1；150～200 ms 内关断 LDO | 4.8～5.2 V 持续 200 ms | 电压监测 | B |
| CAN 通信故障 | 接收超时、CRC 错误 1 帧、计数器错误连续 5 帧、无效值连续 10 帧 | HODErrSts_CAN=0xC，对应 DTC；0x238 超时时 HODSts_CAN=0x0 | HOD-SWRD-PHOENIX-DIAG-00012 的全部条件成立 | 报文信号与诊断数据、应用报文刷新与端到端保护 | B |
| UART 通信故障 | 连续 3 帧通信错误，或溢出、奇偶校验、帧、FIFO、结束字节、校验和错误，或应答超时 28 ms | 0x7CC UARTErr=0x1，对应 DTC；0x11 超时或校验和错误时丢弃该帧，HODErrSts_CAN=0xC，SWCLe_CentPushSwtSts=0x0，SWCFailSts=0x1 | 收到 0x11、0x21 且 PID 正确 | SWC 开关通信与识别 | B |
| SWC 硬线故障 | ①C1 对地短路、②对电源短路或开路、③区间外，持续 150 ms；④闭合持续 30 s | SWCFailSts=0x1，HODErrSts_CAN=0xD，对应 DTC；①②左右开关全部按键信号置 0x0，③④左开关全部按键信号置 0x0 | C1 处于正常区间，20 ms 周期连续 10 次；④为 10 ms 周期连续 3 次 | 物理按键监测 | B |
| SWC 按键卡滞 | 某按键持续 30 s 为按下 | SWCFailSts=0x1，HODErrSts_CAN=0xD 或 0xE，屏蔽该按键 | 收到对应按键信号 0x0 | SWC 开关通信与识别 | B |
| 右侧物理通道异常 | SWCRI_ADPhySts=0x1 持续 30 s，或 SWCRI_ADPhySts=0x2 | SWCFailSts=0x1，HODErrSts_CAN=0xE，右开关全部按键信号置 0x0 | 收到 SWCRI_ADPhySts=0x0 | SWC 开关通信与识别 | B |
| 按键信号无效 | UART 中央键或 Bar 按键信号为 0x2 | SWCFailSts=0x1，对应 DTC，按键输出保持上一状态 | 收到对应按键信号 0x0 | SWC 开关通信与识别 | B |
| 左中央键 Stuck | UART 0x11 中央键信号为 0x3 | HODErrSts_CAN=0xD，SWCLe_CentPushSwtSts=0x0，SWCFailSts=0x1 | 收到中央键信号 0x0 | SWC 开关通信与识别 | B |
| SWC 供电短路 | C4 ≤0.5 V 持续 200 ms | SWCPower_ShortGNDErr=0x1，SWCFailSts=0x1，SWCLeSts、SWCRiSts=0x1，按键信号置 0x0 | C4 >0.5 V 持续 200 ms | 电压监测 | B |
| 内核硬件异常（HardFault、NMI，含 MPU 越权访问） | 1 次 | 关断加热高边和低边，复位 MCU | 重新初始化，复位原因可读 | MCU 安全机制、中断管理 | B |
| 时钟丢失、Flash 多位 ECC | 200 ms 内 3 次 | 复位 MCU | 重新初始化 | MCU 安全机制 | B |
| SRAM 多位 ECC、内核自检失败、SRAM 自检连续 3 次失败、电源 ≤2.4 V | 1 次（SRAM 自检 3 次） | 复位 MCU | 重新初始化 | MCU 安全机制、时钟、复位与时基 | B |
| 任务执行超过 1 ms 或未按周期执行 | 连续 2 个周期 | 复位 MCU | 重新初始化 | 任务存活监控 | B |

安全状态：加热禁能，HODSts_CAN=0x3（Hands Not Available），HODRespErr_CAN=0x1；SWC 相关故障时按键信号置 0x0 且 SWCFailSts=0x1。无法保证输出正确时复位 MCU。

### 7.4.2 看门狗Watchdog

| 项目 | 内部看门狗 WDOG | 外部看门狗（LDO 内置） |
|---|---|---|
| 监控对象 | 任务执行和程序流 | MCU 整体运行 |
| 时钟 | LPO 128 kHz，与系统时钟独立 | LDO 内部振荡器 |
| 超时 | 400 ms | 360 ms |
| 刷新 | T_WDG 每 100 ms 刷新一次，窗口关闭 | T_WDG 每 20 ms 翻转一次喂狗信号 |
| 刷新条件 | 任务存活监控判定全部被监控任务正常，且控制流检查点按顺序到达 | T_WDG 按期运行 |
| 超时反应 | 复位 MCU | 经 RESETB 复位 MCU |
| 使能 | 驱动初始化时，配置后锁定 | 冷启动时在潜伏故障诊断前使能，其他复位后在初始化中使能；PA12 保持高电平 |
| 潜伏故障诊断 | 冷启动执行一次：停止刷新内部看门狗，外部看门狗正常喂狗；400 ms±1% 后没有内部看门狗复位时判定潜伏故障，复位看门狗模块并重新配置 | 冷启动执行一次：停止喂外部看门狗，内部看门狗正常刷新；360 ms 内没有复位时恢复喂狗，上报 HOD Watchdog 故障并继续初始化 |

- 除潜伏故障诊断停喂外，刷新只在看门狗任务、初始化步骤之间和休眠流程中执行，中断中不刷新。
- 复位后读取复位原因，区分上电、看门狗、软件和低电压复位；没有诊断进行中状态的看门狗复位判为异常复位，不执行诊断，将看门狗故障报告给故障管理组件。
- DFlash 擦除期间任务仍按期运行，不需要延长超时。
- 潜伏故障诊断先测内部看门狗，再测外部看门狗；开始前把诊断进行中状态写入非初始化 RAM 区，复位后据此识别预期复位，清除该状态并继续下一项，本次上电不重复诊断。

### 7.4.3 输入/输出Input / Outputs

- 模拟输入先滤波再判定，每个故障判定都有持续时间要求。
- C1 物理按键与 UART 按键状态互相校验，两者都满足才输出按下。
- 未使用的引脚配置为禁用或固定输出低电平。
- 加热、SWC 供电输出的上电默认值为关闭；高边和低边引脚在关断状态下完成方向配置；5V_EN 默认低电平，保持 LDO 输出。
- 加热禁能期间周期回读高边和低边引脚。加热禁能请求来自多个组件时，任一请求有效即在 2 ms 内关断；低边过流由中断直接关断。
- 同一个输出引脚只由一个组件控制：加热引脚属于加热与分时复用，C4 属于 SWC 开关通信与识别，5V_EN 属于故障管理，收发器模式属于通信诊断调度与休眠。

### 7.4.4 NVM

- 每条记录带 2 字节校验和，主区和备份区双份存储，读取顺序为主区最新记录、备份区最新记录、ROM 默认值。
- 备份区恢复成功后回写主区；主区有效而备份区损坏时重写备份区，两份都损坏时使用默认值。
- 每次擦除和写入后回读比较，失败时重新擦写一次，仍失败时上报 HOD EEPROM 故障；写入和擦除分步执行，不阻塞其他任务。
- 应用参数只在数据变化时写入，DTC 在进入休眠前和清除 DTC 时写入，以控制擦写次数。
- 上电自检连续 3 次读取校验失败时上报 HOD EEPROM 故障，应用使用 ROM 默认值继续运行。
- 休眠和复位前等待未完成的写入，最长 1 s。

#### 7.4.4.1 NVM访问影响分析Impact analysis of NVM access

| 运行模式 Operating mode | NVM访问 NVM access | 影响分析 Impact analysis |
|---|---|---|
| Init 初始化 | 读：应用参数、DTC | 顺序读取，增加初始化时间，不影响周期任务 |
| Normal 正常 | 读、写、擦除：参数、故障记录；清除 DTC 时写 DTC | 每 10 ms 执行一步；擦除 1 KB 扇区期间 DFlash 不可读，读取请求从 RAM 镜像返回；代码在 PFlash 运行，不受影响 |
| Degraded 降级 | 写：欠压、过压故障记录 | 供电低时写入可能中断，由主备双份和校验和保护 |
| CommOff 通信关闭 | 写：未完成的请求 | 同降级模式 |
| Programming 编程 | 读、写、擦除：引导程序写标志、计数、指纹和应用区 | 应用程序不运行；中断后应用有效标志保持无效，可重新刷写 |
| Sleep 休眠 | 无 | DTC 和 NVM 写入完成后控制器才下电 |

### 7.4.5 微控制器Microcontroller

- 系统时钟为外部 16 MHz 晶振经 PLL 得到的 80 MHz，时钟监控单元监控晶振和 PLL，频率超出 ±5% 判为异常；安全相关模块使用 PLL 时钟。
- 内部低电压检测使能，电源 ≤2.4 V（误差 ±3%）时复位，电压恢复后重新初始化。
- Flash 和 SRAM 的 ECC 使能：SRAM 2 bit 错误经 FHU 立即复位；Flash 2 bit 错误 200 ms 内 3 次后复位；1 bit 错误由芯片纠正，ERM 计数由 T_FLT 周期读取，超过阈值时上报故障管理组件，阈值【TBD-待补充：ERM 1 bit 错误计数阈值】。
- FHU 的安全相关故障通道全部使能，反应配置为 NMI 或芯片复位；不需要立即反应的通道由 T_FLT 周期读取状态。
- 启动时检查应用区 Flash 完整性（CRC），失败时上报 HOD ROM 故障，不启动安全相关功能。
- 不关闭芯片默认使能的安全机制，发布软件禁用调试模式。
- 安全相关外设的配置寄存器在初始化后写锁定；运行期周期计算寄存器 CRC，不一致时重新配置；写入后回读，不一致时重新写入，200 ms 内累计 3 次时上报 HODErrSts_CAN=0xB、SWCFailSts=0x1。
- 上电执行写锁定自检：未解锁时写入与初始值不同的值并回读，值被改变时重新使能写保护，连续 3 次失败时上报 HODErrSts_CAN=0xB、SWCFailSts=0x1。
- MCU 只使用 RUN 模式，不进入 STOP 和 STANDBY 模式。

### 7.4.6 复位/初始化Reset/ Initializations

- 任意原因复位后执行相同的初始化流程，不保留运行数据；复位原因和看门狗诊断进行中状态保存在非初始化 RAM 区。
- 初始化失败的判定包括：启动自检（内核和外设自检、SRAM ECC）失败、时钟监控（晶振和 PLL 频率超出 ±5%）异常、系统上下文（CMU、AXBS、PLL、Flash 配置和 FHU 通道使能）检查不通过。失败时复位重试，成功前保持加热和 SWC 供电禁能。
- 引脚在时钟配置完成后最先初始化，保证输出处于安全电平。
- 启动顺序：读取芯片故障状态并处理，使能安全机制，检查初始化状态，之后才启动安全相关功能。
- 全局中断在全部初始化和任务激活完成后打开。

### 7.4.7 中断Interrupt

- 中断处理时间短于 1 ms 任务间隔，不调用阻塞函数，不写 NVM。只使能 7.1.1 所列的中断。
- UART 和过流中断优先级高于时基和 CAN 中断，避免丢失字节和过流脉冲。
- 未使用的中断向量指向统一处理函数，记录后复位。
- HardFault 和 NMI 使用同一处理流程：直接写寄存器关断加热高边和低边，保存复位原因，复位 MCU。

### 7.4.8 结构体Structure

- 报文和 NVM 记录结构体按固定字节布局定义，用编译期检查确认长度。
- 配置表用常量结构体数组定义，放在 Flash，数组长度由枚举的最后一项给出。
- 结构体之间不用 `memcpy` 转换类型，逐字段赋值。

### 7.4.9 变量Variables

- 组件内部变量声明为 `static`，跨组件访问只能通过接口函数。
- 中断与任务共享的变量声明为 `volatile`。
- 变量在初始化函数中赋初值，不依靠编译器默认值；复位原因变量除外。
- 安全相关变量放入安全数据段。

### 7.4.10 堆栈Stack

- 任务和中断共用一个 2944 字节主堆栈。
- 堆栈底部和顶部外侧填充固定值，运行期检查填充值是否被改写，检测上溢和下溢，异常时按 CPU 故障处理。
- 禁止递归调用；应用组件不使用动态内存。
- 链接后用调用图计算最大堆栈深度，再加上两级中断嵌套的占用，结果应小于堆栈大小的 80%。

### 7.4.11 鲁棒性Robustness

- 接口函数检查指针参数和条目号范围，无效时返回错误状态，不修改输出。
- 接收数据先做长度、校验和范围检查，再更新应用数据。
- 超时、无效值和通信丢失都有确定的输出：HODFuncReq_CAN 无效或超时时输出 0x0；背光请求无效时输出 0；加热请求无效时关闭加热。
- 状态机包含默认分支，进入未定义状态时回到初始状态并关闭输出。

### 7.4.12 操作系统Operating System

- 调度器为单核协作式，任务不抢占，任务内不使用等待循环。
- 任务表在编译期确定，运行期不新增任务。
- 任务没有按期执行时由任务存活监控检出，不刷新内部看门狗；任务单次执行超过 1 ms 或未按周期执行，连续 2 个周期时直接复位 MCU。

### 7.4.13 其他项Miscellaneous

- 安全访问的种子由多个变化量混合产生，每次请求不同；连续 3 次失败后锁定 10 s，剩余次数保存在 NVM，掉电保持。
- 应用程序刷写采用 RSA3072 签名校验，校验不通过的程序不启动。
- 软件版本号只在一个位置定义，诊断和引导程序读取同一数据；F195 的格式为“A”+ 年月日（YYMMDD）+ 3 位序号，例如 A261218102。

## 7.5 软件设计局限性SW Design Limitations

| 局限 | 原因 | 对功能的影响 | 措施 |
|---|---|---|---|
| 应用 PFlash 使用率 81.2%，SRAM 使用率 97.5%，高于 80% 目标 | 协议栈配置和 DTC 数据占用较大，芯片 SRAM 只有 16 KB | 功能可以运行，后续增加功能的余量不足 | 删除编译器运行库的动态内存（约 1 KB 堆）；按 DTC 表裁剪 Dem 和 Com 缓存；合并电压和温度通道的滤波缓存；上电自检代码与运行期自检共用 |
| 加热时间片内不能更新离手状态 | 加热和感应共用 MAT 电极 | 分时加热时离手状态最多延迟 150 ms 更新 | 总延迟 275 ms，小于 500 ms |
| 高边过流没有中断信号 | 硬件只向 MCU 提供低边过流信号 | 高边对地短路只能由加热后的低边电流和感应 I/Q 间接判断 | 高边标志由回读和加热电流采样得到；硬件增加 HSD_OC 信号后改为中断检测 |
| 内部看门狗超时精度为 ±10% | 芯片低功耗振荡器精度 ±10% | 实际超时为 360～440 ms，达不到 ±1% 的精度要求 | 刷新周期 100 ms，留有余量；外部看门狗提供独立的 360 ms 监控 |
| 协作式调度没有抢占 | 选定的调度方案 | 任一任务超时都会推迟其他任务 | 任务执行时间上限 1 ms，由任务执行时间监控检出超时并复位 |
| 冷启动和 CAN 唤醒后约 0.8 s 内不能通信 | 每次上电都执行看门狗潜伏故障诊断，休眠后控制器下电，唤醒等同于冷启动 | 唤醒后第一帧报文延后发送 | 诊断紧接驱动初始化执行，诊断产生的复位后不重复执行；实际时间按 5.3 的初始化时间测量 |

# 8 软件组件Software Components

本章按子系统给出每个组件的约束、接口和配置。组件实现的需求见 7.2.3，接口汇总见 7.2.4。各接口的参数取值范围在软件详细设计中给出。

## 8.1 APP (应用层) APP (Application layer)

实现离手检测、加热与分时复用、故障仲裁、报文信号组包和通信诊断调度。只使用下层提供的物理量和服务，不访问寄存器。

### 8.1.1 离手检测 HOD-SWAD-PHOENIX-HOD-00001

采集 MAT 感应数据，建立空盘基准，做滤波、温度补偿和阈值迟滞判定，输出 Hands On / Hands Off 状态，并提供感应 I/Q、TOUCH 故障和采样超时状态。实现模块：`AALGO`。

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
left to right direction
rectangle "离手检测" as HOD #E2F0D9
rectangle "启动编排" as SMI
rectangle "任务调度" as OS
rectangle "报文信号与诊断数据" as MSG
rectangle "加热与分时复用" as HEAT
rectangle "故障管理" as FLT
rectangle "温度监测" as TMP
rectangle "感应触摸库" as TCH
rectangle "ADC 驱动" as ADC
rectangle "接口门面与协议栈集成" as IFC
rectangle "公共基础库" as LIB
SMI --> HOD
OS --> HOD
MSG --> HOD
HEAT --> HOD
FLT --> HOD
HOD --> TMP
HOD --> TCH
HOD --> ADC
HOD --> IFC
HOD --> LIB
@enduml
```

#### 8.1.1.1 资源约束Resources Constraints

- TOUCH 模块和对应的感应引脚（PC2、PC3、PC12、PC13）由本组件独占。
- 单次执行时间不超过 1 ms，触摸转换按步骤分到多个 1 ms 周期执行，不等待转换完成。

#### 8.1.1.2 外部接口（依赖关系）External Interfaces (Dependencies)

依赖：HOD-SWAD-PHOENIX-TCH-00001、HOD-SWAD-PHOENIX-TMP-00001、HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001

| 提供组件 | 使用的接口 | 访问方式 |
|---|---|---|
| 温度监测 | `HTEMP_enuGetTempFiltered` | 直接调用 |
| ADC 驱动 | `DADC_enuGetAdSingle` | 直接调用 |
| 感应触摸库 | 触摸库接口 | 直接调用 |
| 接口门面与协议栈集成 | 门面头文件和回调 | 直接调用 |
| 公共基础库 | 公共类型和算法函数 | 直接调用 |

#### 8.1.1.3 设计约束Design Constraints

- 只在 HOD 时间片内启动采样；加热时间片内的数据不参与基准更新和离手判定。
- 初始化开始后 2.5 s 内采集空盘基准，期间输出 Hands Off；持握超过 2.5 s 时保持 Hands Off，直到空盘状态持续超过 100 ms。
- 判定采用迟滞：变化量 ≥ Hands On 阈值判为 Hands On；< 阈值 − 迟滞范围判为 Hands Off；处于迟滞区间保持上一状态；条件持续 20 ms 后才切换状态。
- 基准更新和补偿使用 PCB 温度和 MAT 滤波温度，区分升温、降温和稳态阶段；单次补偿量和补偿变化率均限幅。
- 感应配置参数写入后回读比较，连续 3 次不一致时重新初始化感应模块并上报参数配置故障。

#### 8.1.1.4 组件API Component APIs

##### 8.1.1.4.1 服务Services

###### 8.1.1.4.1.1 AALGO_vidHodInit HOD-SWAD-PHOENIX-HOD-00002

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HOD-00002 |
| 原型 | `void AALGO_vidHodInit(void)` |
| 描述 | 初始化感应通道和算法参数，启动 2.5 s 空盘基准采集。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 启动编排 |

###### 8.1.1.4.1.2 AALGO_vidAlgoMainFunction HOD-SWAD-PHOENIX-HOD-00003

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HOD-00003 |
| 原型 | `void AALGO_vidAlgoMainFunction(void)` |
| 描述 | 1 ms 主函数：推进采样步骤，完成滤波、基准跟踪、补偿和离手判定。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 任务调度 |

###### 8.1.1.4.1.3 AALGO_u8GetHandsState HOD-SWAD-PHOENIX-HOD-00004

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HOD-00004 |
| 原型 | `u8 AALGO_u8GetHandsState(void)` |
| 描述 | 返回最近一次离手判定结果。加热时间片内返回值保持不变。 |
| 参数 | 无 |
| 返回值 | `u8`，取值见描述 |
| 使用者 | 报文信号与诊断数据 |

###### 8.1.1.4.1.4 AALGO_vidHodStartSamp HOD-SWAD-PHOENIX-HOD-00005

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HOD-00005 |
| 原型 | `void AALGO_vidHodStartSamp(void)` |
| 描述 | 进入 HOD 时间片，启动感应采样。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 加热与分时复用 |

###### 8.1.1.4.1.5 AALGO_vidHodStopSamp HOD-SWAD-PHOENIX-HOD-00006

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HOD-00006 |
| 原型 | `void AALGO_vidHodStopSamp(void)` |
| 描述 | 进入加热时间片前停止感应采样。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 加热与分时复用 |

###### 8.1.1.4.1.6 AALGO_vidHodReInit HOD-SWAD-PHOENIX-HOD-00007

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HOD-00007 |
| 原型 | `void AALGO_vidHodReInit()` |
| 描述 | 重新初始化感应模块和基准。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 加热与分时复用、故障管理 |

###### 8.1.1.4.1.7 AALGO_vidSetHodDectionEnable HOD-SWAD-PHOENIX-HOD-00008

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HOD-00008 |
| 原型 | `void AALGO_vidSetHodDectionEnable(LBTY_tenuBoolean enuDectionState)` |
| 描述 | 使能或停止离手识别结果输出，采样保持运行。 |
| 参数 | `enuDectionState`：输入 |
| 返回值 | 无 |
| 使用者 | 加热与分时复用、报文信号与诊断数据 |

###### 8.1.1.4.1.8 AALGO_enuGetIQValFilter HOD-SWAD-PHOENIX-HOD-00009

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HOD-00009 |
| 原型 | `LBTY_tenuErrorStatus AALGO_enuGetIQValFilter(u8 u8EleCpy, u16 *pu16Value)` |
| 描述 | 返回滤波后的感应 I/Q 分量，用于 MAT 开路和短路诊断。 |
| 参数 | `u8EleCpy`：输入；`pu16Value`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 加热与分时复用、报文信号与诊断数据 |

###### 8.1.1.4.1.9 AALGO_enuGetTouchErr HOD-SWAD-PHOENIX-HOD-00010

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HOD-00010 |
| 原型 | `LBTY_tenuErrorStatus AALGO_enuGetTouchErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` |
| 描述 | 返回 TOUCH 模块故障状态。 |
| 参数 | `u8IdCpy`：输入，条目或通道编号；`enuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理 |

###### 8.1.1.4.1.10 AALGO_enuGetTouchConversionTimeoutErr HOD-SWAD-PHOENIX-HOD-00011

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HOD-00011 |
| 原型 | `LBTY_tenuErrorStatus AALGO_enuGetTouchConversionTimeoutErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` |
| 描述 | 返回感应转换超时故障状态。 |
| 参数 | `u8IdCpy`：输入，条目或通道编号；`enuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理 |

###### 8.1.1.4.1.11 AALGO_enuGetCfgParaErr HOD-SWAD-PHOENIX-HOD-00012

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HOD-00012 |
| 原型 | `LBTY_tenuErrorStatus AALGO_enuGetCfgParaErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` |
| 描述 | 返回感应配置参数写入与回读比较的结果。 |
| 参数 | `u8IdCpy`：输入，条目或通道编号；`enuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理 |

#### 8.1.1.5 组件配置Component Configuration

- Hands On 阈值 50，迟滞范围 10（Hands Off 门限 40），判定持续时间 20 ms；温度补偿参数为 `AALGO_cfg` 中的常量。以上参数随应用程序发布，不依赖 NVM 数据。
- 基准跟踪去抖计数（`AALGO_cfg.c`）：手离开/触碰确认计数 40 次、稳定确认 3 次、超时计数按温度阶段取 30～250 次。
- 空盘基准采集时间 2.5 s，空盘恢复确认时间 100 ms。

### 8.1.2 加热与分时复用 HOD-SWAD-PHOENIX-HEAT-00001

以 200 ms 为周期调度加热时间片和 HOD 时间片，判断加热开启和关闭条件，按请求百分比输出占空比，监测 MAT 开路、短路、过流和过温，给出加热状态、温度和加热故障码。实现模块：`AHODM`。

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
left to right direction
rectangle "加热与分时复用" as HEAT #E2F0D9
rectangle "任务调度" as OS
rectangle "中断管理" as ISR
rectangle "端口驱动" as PORT
rectangle "应用报文刷新与端到端保护" as E2E
rectangle "故障管理" as FLT
rectangle "报文信号与诊断数据" as MSG
rectangle "离手检测" as HOD
rectangle "电压监测" as VLT
rectangle "温度监测" as TMP
rectangle "数字输出" as DIO
rectangle "接口门面与协议栈集成" as IFC
rectangle "公共基础库" as LIB
OS --> HEAT
ISR --> HEAT
PORT <--> HEAT
E2E --> HEAT
FLT <--> HEAT
MSG <--> HEAT
HEAT --> HOD
HEAT --> VLT
HEAT --> TMP
HEAT --> DIO
HEAT --> IFC
HEAT --> LIB
@enduml
```

#### 8.1.2.1 资源约束Resources Constraints

- 输出引脚：PC5（5V 驱动供电）、PC9（12V 驱动供电）、PA0（低边）、PC10（高边）、PC11（Smart IO）；输入中断：PA1（低边过流）。
- 1 ms 周期任务，单次执行不超过 1 ms；引脚动作按时间片内毫秒序号触发，不在任务内延时。

#### 8.1.2.2 外部接口（依赖关系）External Interfaces (Dependencies)

依赖：HOD-SWAD-PHOENIX-TMP-00001、HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-DIO-00001、HOD-SWAD-PHOENIX-PORT-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001

| 提供组件 | 使用的接口 | 访问方式 |
|---|---|---|
| 离手检测 | `AALGO_vidHodStartSamp`、`AALGO_vidHodStopSamp`、`AALGO_vidHodReInit`、`AALGO_vidSetHodDectionEnable`、`AALGO_enuGetIQValFilter` | 经接口门面 |
| 故障管理 | `AFAULTM_enuGetFaultSts` | 经接口门面 |
| 报文信号与诊断数据 | `AMSG_bolGetToutFlg0x238` | 经接口门面 |
| 电压监测 | `HVLT_enuGetPotFiltered`、`HVLT_enuGetDefectState` | 直接调用 |
| 温度监测 | `HTEMP_enuGetTempFiltered`、`HTEMP_enuGetNTCAdOCSCDefect` | 直接调用 |
| 数字输出 | `DDIO_enuSetPin`、`DDIO_enuRstPin` | 直接调用 |
| 端口驱动 | `DPORT_enuReadPin` | 直接调用 |
| 接口门面与协议栈集成 | 门面头文件和回调 | 直接调用 |
| 公共基础库 | 公共类型和算法函数 | 直接调用 |

#### 8.1.2.3 设计约束Design Constraints

- 加热禁能请求优先于加热请求；过压、MAT 开路/短路/过流、过温、NTC 开短路或关闭条件任一成立，2 ms 内关断高边和低边。
- 进入 HOD 时间片时先关高边、再关低边和升压供电，最后启动采样；进入加热时间片时先停采样，再依次打开 5V 供电、低边和 12V 供电、Smart IO、高边。
- 加热禁能期间周期回读高边和低边引脚，回读值与期望不符时重新关断，连续 3 次失败后上报 HODErrSts_CAN=0xB、HODRespErr_CAN=0x1、HODSts_CAN=0x3；检测到 1 次一致时清除。
- 低边过流时在中断中直接关断高边和低边，不等待故障确认，本加热时间片内不再打开；连续 3 次过流且满足 I/Q 条件时在任务中确认 MAT 过流，未确认时下一加热时间片重新打开。

#### 8.1.2.4 组件API Component APIs

##### 8.1.2.4.1 服务Services

###### 8.1.2.4.1.1 AHODM_vidMainFunction HOD-SWAD-PHOENIX-HEAT-00002

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HEAT-00002 |
| 原型 | `void AHODM_vidMainFunction(void)` |
| 描述 | 1 ms 主函数：推进 200 ms 分时周期，更新加热状态机、输出引脚和 MAT 监测。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 任务调度 |

###### 8.1.2.4.1.2 AHMOD_vidOperationIo HOD-SWAD-PHOENIX-HEAT-00003

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HEAT-00003 |
| 原型 | `void AHMOD_vidOperationIo(void)` |
| 描述 | 低边过流中断回调：立即关断加热高边和低边，累加过流计数。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 中断管理、端口驱动 |

###### 8.1.2.4.1.3 AHODM_u16GetStrWhlTempInfo HOD-SWAD-PHOENIX-HEAT-00004

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HEAT-00004 |
| 原型 | `uint16 AHODM_u16GetStrWhlTempInfo(void)` |
| 描述 | 返回 MAT 温度信号值；NTC 开路或短路时返回无效值 0x7F。 |
| 参数 | 无 |
| 返回值 | `uint16`，取值见描述 |
| 使用者 | 应用报文刷新与端到端保护 |

###### 8.1.2.4.1.4 AHODM_u8GetStrWhlHeatPctSts HOD-SWAD-PHOENIX-HEAT-00005

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HEAT-00005 |
| 原型 | `uint8 AHODM_u8GetStrWhlHeatPctSts(void)` |
| 描述 | 返回实际响应的加热百分比，退出加热或加热故障时为 0。 |
| 参数 | 无 |
| 返回值 | `uint8`，取值见描述 |
| 使用者 | 应用报文刷新与端到端保护 |

###### 8.1.2.4.1.5 AHODM_u8GetStrWhlHeatgSts HOD-SWAD-PHOENIX-HEAT-00006

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HEAT-00006 |
| 原型 | `uint8 AHODM_u8GetStrWhlHeatgSts(void)` |
| 描述 | 返回实际加热状态：0x0 Heat OFF，0x1 Heat ON。 |
| 参数 | 无 |
| 返回值 | `uint8`，取值见描述 |
| 使用者 | 应用报文刷新与端到端保护 |

###### 8.1.2.4.1.6 AHODM_GetStrWhlHeatErro HOD-SWAD-PHOENIX-HEAT-00007

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HEAT-00007 |
| 原型 | `tenuWheelDft AHODM_GetStrWhlHeatErro(void)` |
| 描述 | 返回按优先级仲裁后的加热故障码 StrWhlHeatErr。 |
| 参数 | 无 |
| 返回值 | `tenuWheelDft`，取值见描述 |
| 使用者 | 应用报文刷新与端到端保护 |

###### 8.1.2.4.1.7 AHODM_enuGetHeatOpenCircuitStatus HOD-SWAD-PHOENIX-HEAT-00008

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HEAT-00008 |
| 原型 | `LBTY_tenuErrorStatus AHODM_enuGetHeatOpenCircuitStatus(u8 u8IdCpy, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回 MAT 开路故障状态。 |
| 参数 | `u8IdCpy`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理、报文信号与诊断数据 |

###### 8.1.2.4.1.8 AHODM_enuGetHeatShortToGNDStatus HOD-SWAD-PHOENIX-HEAT-00009

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HEAT-00009 |
| 原型 | `LBTY_tenuErrorStatus AHODM_enuGetHeatShortToGNDStatus(u8 u8IdCpy, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回 MAT 对地短路和过流故障状态。 |
| 参数 | `u8IdCpy`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理、报文信号与诊断数据 |

###### 8.1.2.4.1.9 AHODM_enuGetHeatOverTempStatus HOD-SWAD-PHOENIX-HEAT-00010

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HEAT-00010 |
| 原型 | `LBTY_tenuErrorStatus AHODM_enuGetHeatOverTempStatus(u8 u8IdCpy, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回加热过温故障状态。 |
| 参数 | `u8IdCpy`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理、报文信号与诊断数据 |

###### 8.1.2.4.1.10 AHMOD_enuGetLowMatOvercurrentInt HOD-SWAD-PHOENIX-HEAT-00011

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HEAT-00011 |
| 原型 | `LBTY_tenuErrorStatus AHMOD_enuGetLowMatOvercurrentInt(u8 id, LDEM_tenuDefectState *pu8Value)` |
| 描述 | 返回低边连续过流中断的故障状态。 |
| 参数 | `id`：输入，条目或通道编号；`pu8Value`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理 |

###### 8.1.2.4.1.11 AHODM_enuGetHeatoffOutStatus HOD-SWAD-PHOENIX-HEAT-00015

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-HEAT-00015 |
| 原型 | `LBTY_tenuErrorStatus AHODM_enuGetHeatoffOutStatus(u8 u8IdCpy, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回加热禁能期间高边和低边输出回读故障的状态。 |
| 参数 | `u8IdCpy`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理 |

#### 8.1.2.5 组件配置Component Configuration

- 周期 200 ms，加热时间片 150 ms，HOD 时间片 50 ms，高边 PWM 频率 5 Hz。
- 加热占空比：150 ms × StrWhlHeatPctSet%，即周期占空比 75% × X%。
- 开启电压 11～16 V 持续 200 ms；关闭电压 ≤10.5 V 持续 200 ms。
- 过温确认 65 ℃、恢复 35 ℃，均持续 200 ms；MAT 开路、短路确认 30 ms，10 ms 周期连续 3 次未检测到时恢复；过流阈值 20 A 由硬件确定。
- 加热档位：支持 2 档，由请求方以不同的 StrWhlHeatPctSet 给出，软件按收到的百分比执行，不设档位换算表。

### 8.1.3 故障管理 HOD-SWAD-PHOENIX-FLT-00001

周期查询各组件的故障状态，按优先级仲裁 HODErrSts_CAN，给出 HODRespErr_CAN、SWCFailSts 和通信故障，请求 LDO 关断，并提供进入编程会话的条件判断。实现模块：`FAULTM`。

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
left to right direction
rectangle "故障管理" as FLT #E2F0D9
rectangle "任务调度" as OS
rectangle "应用报文刷新与端到端保护" as E2E
rectangle "报文信号与诊断数据" as MSG
rectangle "加热与分时复用" as HEAT
rectangle "UDS 诊断服务" as DCM
rectangle "离手检测" as HOD
rectangle "非易失存储" as NVM
rectangle "电压监测" as VLT
rectangle "温度监测" as TMP
rectangle "SWC 开关通信与识别" as SWC
rectangle "物理按键监测" as KEY
rectangle "数字输出" as DIO
rectangle "ADC 驱动" as ADC
rectangle "MCU 安全机制" as MFS
rectangle "看门狗驱动" as WDG
rectangle "接口门面与协议栈集成" as IFC
rectangle "公共基础库" as LIB
OS --> FLT
E2E <--> FLT
MSG <--> FLT
HEAT <--> FLT
DCM --> FLT
FLT --> HOD
FLT --> NVM
FLT --> VLT
FLT --> TMP
FLT --> SWC
FLT --> KEY
FLT --> DIO
FLT --> ADC
FLT --> MFS
FLT --> WDG
FLT --> IFC
FLT --> LIB
@enduml
```

#### 8.1.3.1 资源约束Resources Constraints

- 10 ms 周期任务，单次执行不超过 1 ms。
- 故障项配置表 25 项，状态表位于 RAM。

#### 8.1.3.2 外部接口（依赖关系）External Interfaces (Dependencies)

依赖：HOD-SWAD-PHOENIX-NVM-00001、HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-KEY-00001、HOD-SWAD-PHOENIX-TMP-00001、HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-DIO-00001、HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001

| 提供组件 | 使用的接口 | 访问方式 |
|---|---|---|
| 离手检测 | `AALGO_vidHodReInit`、`AALGO_enuGetTouchErr`、`AALGO_enuGetTouchConversionTimeoutErr`、`AALGO_enuGetCfgParaErr` | 经接口门面 |
| 加热与分时复用 | `AHODM_enuGetHeatOpenCircuitStatus`、`AHODM_enuGetHeatShortToGNDStatus`、`AHODM_enuGetHeatOverTempStatus`、`AHMOD_enuGetLowMatOvercurrentInt`、`AHODM_enuGetHeatoffOutStatus` | 经接口门面 |
| 报文信号与诊断数据 | `AMSG_enuGetLoseErrtState`、`AMSG_bolGetToutFlg0x13C` | 经接口门面 |
| 应用报文刷新与端到端保护 | `E2E_enuGetCrcErrtState`、`E2E_enuGetCntErrtState`、`E2E_enuGetInvalidValErrtState`、`E2E_enuGetCanCommenStat` | 经接口门面 |
| 非易失存储 | `HNVM_enuGetEepErrtState` | 直接调用 |
| 电压监测 | `HVLT_enuGetDefectState` | 直接调用 |
| 温度监测 | `HTEMP_enuGetNTCAdOCSCDefect` | 直接调用 |
| SWC 开关通信与识别 | `HSWC_enuSetSignalVal`、`HSWC_enuGetSwcStuckSts`、`HSWC_enuGetRightPhyButtonSts`、`HSWC_u8GetC4IGStatus` | 直接调用 |
| 物理按键监测 | `HKEY_GetKeyErrState` | 直接调用 |
| 数字输出 | `DDIO_enuSetPin`、`DDIO_enuRstPin` | 直接调用 |
| ADC 驱动 | `DADC_u8GetADCErrorState`、`DADC_enuGetRegisterCheckErr` | 直接调用 |
| MCU 安全机制 | `DMFS_vidhandleOperation`、`DMFS_enuGetCPUErr`、`DMFS_vidCheckStackOverFlowErr`、`DMFS_enuGetRegLockErr`、`DMFS_enuGetFlashIntegrityErr` | 直接调用 |
| 看门狗驱动 | `DCFS_enuGetWdgErrDiag` | 直接调用 |
| 接口门面与协议栈集成 | 门面头文件和回调 | 直接调用 |
| 公共基础库 | 公共类型和算法函数 | 直接调用 |

#### 8.1.3.3 设计约束Design Constraints

- 各故障的检测和去抖在检测组件内完成，本组件只查询结果并仲裁，不重复去抖。
- HODErrSts_CAN 优先级：EEPROM > ROM > Watchdog > CPU > 感应/MAT > Sense > 加热 > 欠压 > 过压 > coding > 参数配置 > 通信 > 左 SWC > 右 SWC。
- HODRespErr_CAN 置 1 的故障：ROM、Watchdog、CPU、感应、MAT、欠压、过压、参数配置、加热禁能回读、安全寄存器和 LDO 供电故障。
- LDO 供电故障确认后 150～200 ms 内将 5V_EN 置高，关断 LDO 输出；关断前完成最后一次故障状态外发。
- HOD ROM 故障：启动 Flash 完整性检查失败，或 Flash 多位 ECC 错误达到规定次数，复位后置位。HOD Watchdog 故障：外部看门狗潜伏故障诊断未通过，或发生非预期的看门狗复位；同时置 SWCLe_CentPushSwtSts=0x0、SWCFailSts=0x1。两者在重新上电且自检通过后清除。
- HOD coding 故障的判定与恢复条件【TBD-待补充：HOD coding 故障的检测与恢复条件】。
- SWC 故障恢复条件：硬线故障为 C1 处于正常区间，20 ms 周期连续 10 次（左侧物理按键长时间闭合为 10 ms 周期连续 3 次）；按键卡滞、信号无效和中央键 Stuck 为收到对应按键信号 0x0；右侧物理通道异常为收到 SWCRI_ADPhySts=0x0。全部恢复后 SWCFailSts=0x0。
- 通信故障恢复要求 SRS 规定的条件同时成立，只满足部分条件时保持故障。

#### 8.1.3.4 组件API Component APIs

##### 8.1.3.4.1 服务Services

###### 8.1.3.4.1.1 AFAULTM_vidFaultManageMainFunction HOD-SWAD-PHOENIX-FLT-00002

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-FLT-00002 |
| 原型 | `void AFAULTM_vidFaultManageMainFunction(void)` |
| 描述 | 10 ms 主函数：遍历故障项配置表，刷新故障状态并仲裁优先级。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 任务调度 |

###### 8.1.3.4.1.2 AFAULTM_u8GetHodErrSts HOD-SWAD-PHOENIX-FLT-00003

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-FLT-00003 |
| 原型 | `uint8 AFAULTM_u8GetHodErrSts(void)` |
| 描述 | 返回仲裁后的 HODErrSts_CAN。 |
| 参数 | 无 |
| 返回值 | `uint8`，取值见描述 |
| 使用者 | 应用报文刷新与端到端保护 |

###### 8.1.3.4.1.3 AFAULTM_u8GetHodRespErr HOD-SWAD-PHOENIX-FLT-00004

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-FLT-00004 |
| 原型 | `uint8 AFAULTM_u8GetHodRespErr(void)` |
| 描述 | 返回 HODRespErr_CAN。 |
| 参数 | 无 |
| 返回值 | `uint8`，取值见描述 |
| 使用者 | 应用报文刷新与端到端保护、报文信号与诊断数据 |

###### 8.1.3.4.1.4 AFAULTM_u8GetSwcFailSts HOD-SWAD-PHOENIX-FLT-00005

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-FLT-00005 |
| 原型 | `uint8 AFAULTM_u8GetSwcFailSts(void)` |
| 描述 | 返回 SWCFailSts。 |
| 参数 | 无 |
| 返回值 | `uint8`，取值见描述 |
| 使用者 | 应用报文刷新与端到端保护 |

###### 8.1.3.4.1.5 AFAULTM_enuGetFaultSts HOD-SWAD-PHOENIX-FLT-00006

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-FLT-00006 |
| 原型 | `u8 AFAULTM_enuGetFaultSts(u8 u8FaultIndex)` |
| 描述 | 返回指定故障项的当前状态。 |
| 参数 | `u8FaultIndex`：输入，条目或通道编号 |
| 返回值 | `u8`，取值见描述 |
| 使用者 | 报文信号与诊断数据、加热与分时复用 |

###### 8.1.3.4.1.6 AFAULT_u8GetUartCommErr HOD-SWAD-PHOENIX-FLT-00007

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-FLT-00007 |
| 原型 | `u8 AFAULT_u8GetUartCommErr(void)` |
| 描述 | 返回 UART 通信故障汇总状态（0x7CC UARTErr）。 |
| 参数 | 无 |
| 返回值 | `u8`，取值见描述 |
| 使用者 | 报文信号与诊断数据 |

###### 8.1.3.4.1.7 AFAULT_u8GetCommunicatinErr HOD-SWAD-PHOENIX-FLT-00008

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-FLT-00008 |
| 原型 | `u8 AFAULT_u8GetCommunicatinErr(void)` |
| 描述 | 返回 CAN 通信故障汇总状态。 |
| 参数 | 无 |
| 返回值 | `u8`，取值见描述 |
| 使用者 | 报文信号与诊断数据 |

###### 8.1.3.4.1.8 AFATLT_vidLDOErrHandle HOD-SWAD-PHOENIX-FLT-00009

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-FLT-00009 |
| 原型 | `void AFATLT_vidLDOErrHandle(void)` |
| 描述 | LDO 过压或欠压确认后，在规定时间内置高 5V_EN 关断 LDO。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 本组件主函数 |

###### 8.1.3.4.1.9 FAULTM_bCheckSession1002Condition HOD-SWAD-PHOENIX-FLT-00010

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-FLT-00010 |
| 原型 | `uint8 FAULTM_bCheckSession1002Condition(void)` |
| 描述 | 返回是否允许进入编程会话。 |
| 参数 | 无 |
| 返回值 | `uint8`，取值见描述 |
| 使用者 | UDS 诊断服务 |

###### 8.1.3.4.1.10 DMCU_enuGetFlashTestErrSta HOD-SWAD-PHOENIX-FLT-00012

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-FLT-00012 |
| 原型 | `LBTY_tenuErrorStatus DMCU_enuGetFlashTestErrSta(u8 u8Id, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回 HOD ROM 故障状态，由 Flash 完整性检查结果和 Flash 多位 ECC 复位原因得到。 |
| 参数 | `u8Id`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 本组件主函数 |

#### 8.1.3.5 组件配置Component Configuration

- 故障项配置表：故障编号、检测函数、查询条目号、HODErrSts_CAN 值和优先级。
- 编程会话条件：供电无欠压和过压，车速不大于 3 km/h。

### 8.1.4 报文信号与诊断数据 HOD-SWAD-PHOENIX-MSG-00001

判定 HODSts_CAN 输出值，监控 CAN 报文接收超时，按供电电压判断通信使能，执行 DTC 检测和上报，提供 DID、例程和刷写前置条件数据，组织 0x7CC 信息报文，并给出休眠请求。实现模块：`AMSG`。

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
left to right direction
rectangle "报文信号与诊断数据" as MSG #E2F0D9
rectangle "应用报文刷新与端到端保护" as E2E
rectangle "故障管理" as FLT
rectangle "加热与分时复用" as HEAT
rectangle "通信诊断调度与休眠" as DIA
rectangle "任务调度" as OS
rectangle "UDS 诊断服务" as DCM
rectangle "离手检测" as HOD
rectangle "CAN 通信协议栈" as COM
rectangle "CAN 网络管理" as NM
rectangle "诊断事件管理" as DEM
rectangle "非易失存储" as NVM
rectangle "电压监测" as VLT
rectangle "温度监测" as TMP
rectangle "SWC 开关通信与识别" as SWC
rectangle "物理按键监测" as KEY
rectangle "DFlash 驱动" as EEP
rectangle "时钟、复位与时基" as MCU
rectangle "MCU 安全机制" as MFS
rectangle "看门狗驱动" as WDG
rectangle "接口门面与协议栈集成" as IFC
rectangle "公共基础库" as LIB
E2E <--> MSG
FLT <--> MSG
HEAT <--> MSG
DIA --> MSG
OS --> MSG
DCM <--> MSG
MSG --> HOD
MSG --> COM
MSG --> NM
MSG --> DEM
MSG --> NVM
MSG --> VLT
MSG --> TMP
MSG --> SWC
MSG --> KEY
MSG --> EEP
MSG --> MCU
MSG --> MFS
MSG --> WDG
MSG --> IFC
MSG --> LIB
@enduml
```

#### 8.1.4.1 资源约束Resources Constraints

- DTC 管理表（检测函数、条目号、DTC 事件）位于 Flash，检测状态位于 RAM。
- DTC 检测每 10 ms 执行一次，单次执行不超过 1 ms。

#### 8.1.4.2 外部接口（依赖关系）External Interfaces (Dependencies)

依赖：HOD-SWAD-PHOENIX-COM-00001、HOD-SWAD-PHOENIX-NM-00001、HOD-SWAD-PHOENIX-DCM-00001、HOD-SWAD-PHOENIX-DEM-00001、HOD-SWAD-PHOENIX-NVM-00001、HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-KEY-00001、HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-TMP-00001、HOD-SWAD-PHOENIX-EEP-00001、HOD-SWAD-PHOENIX-MCU-00001、HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001

| 提供组件 | 使用的接口 | 访问方式 |
|---|---|---|
| 离手检测 | `AALGO_u8GetHandsState`、`AALGO_vidSetHodDectionEnable`、`AALGO_enuGetIQValFilter` | 经接口门面 |
| 加热与分时复用 | `AHODM_enuGetHeatOpenCircuitStatus`、`AHODM_enuGetHeatShortToGNDStatus`、`AHODM_enuGetHeatOverTempStatus` | 经接口门面 |
| 故障管理 | `AFAULTM_u8GetHodRespErr`、`AFAULTM_enuGetFaultSts`、`AFAULT_u8GetUartCommErr`、`AFAULT_u8GetCommunicatinErr` | 经接口门面 |
| 应用报文刷新与端到端保护 | `E2E_enuGetCrcErrtState`、`E2E_enuGetCntErrtState`、`E2E_enuGetInvalidValErrtState` | 经接口门面 |
| CAN 通信协议栈 | `Com_SendSignal`、`Com_ReceiveSignal` | 直接调用 |
| CAN 网络管理 | `CanNm_GetState` | 直接调用 |
| UDS 诊断服务 | `Dcm_GetSesCtrlType` | 直接调用 |
| 诊断事件管理 | `Dem_SetEventStatus` | 直接调用 |
| 非易失存储 | `HNVM_enuReadById`、`HNVM_enuWriteById`、`HNVM_stdReadZone`、`HNVM_stdWriteZone`、`HNVM_enuGetEepErrtState` | 直接调用 |
| 电压监测 | `HVLT_enuGetPotFiltered`、`HVLT_enuGetDefectState` | 直接调用 |
| 温度监测 | `HTEMP_enuGetNTCAdOCSCDefect` | 直接调用 |
| SWC 开关通信与识别 | `HSWC_enuGetReceiveSignalVal`、`HSWC_enuSetSignalVal`、`HSWC_enuGetSwcLeftComErrSts`、`HSWC_enuGetSwcRightComErrSts`、`HSWC_enuGetRightPhyButtonSts`、`HSWC_u8GetC4IGStatus` | 直接调用 |
| 物理按键监测 | `HKEY_GetKeyErrState`、`HSWC_enuGetC1ADkeyErrSts` | 直接调用 |
| DFlash 驱动 | `Eep_ReadHwVer` | 直接调用 |
| 时钟、复位与时基 | `DMCU_enuReset` | 直接调用 |
| MCU 安全机制 | `DMFS_enuGetCPUErr` | 直接调用 |
| 看门狗驱动 | 状态查询接口 | 直接调用 |
| 接口门面与协议栈集成 | 门面头文件和回调 | 直接调用 |
| 公共基础库 | 公共类型和算法函数 | 直接调用 |

#### 8.1.4.3 设计约束Design Constraints

- HODSts_CAN：HODRespErr_CAN=0x1 时输出 0x3，优先于其他条件；HODFuncReq_CAN=0x1 且 0x238 未超时时输出算法状态；其余情况（Sleep Mode、0x2、0x3 或未收到 0x238）输出 0x0。
- 接收超时门限：0x11E、0x13C、0x173 为 200 ms，0x238 为 1 s，0x3B2、0x3A9 为 5 s；从通信初始化完成开始计时，一直未收到同样按超时判定。0x288 不判超时，收到 0x288 是通信故障恢复的条件之一。
- 通信使能：5.7～6 V 持续 1 s 或 ≥18 V 持续 1 s 关闭收发；≥6.5 V 或 ≤17.5 V 持续 1 s 恢复。
- DTC 检测覆盖 DTC 表全部条目，每个条目都有对应的检测函数；检测结果通过 Dem 事件上报。
- 产线数据写入只在扩展会话下接受物理寻址请求，不需要安全访问；NVM 初始化完成前拒绝写入，保持原数据。不设置单独的 EOL 模式。

#### 8.1.4.4 组件API Component APIs

##### 8.1.4.4.1 服务Services

###### 8.1.4.4.1.1 AMSG_u8E2eGetHODStsSignal HOD-SWAD-PHOENIX-MSG-00002

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-MSG-00002 |
| 原型 | `uint8 AMSG_u8E2eGetHODStsSignal(void)` |
| 描述 | 返回 0x237 HODSts_CAN 的输出值。 |
| 参数 | 无 |
| 返回值 | `uint8`，取值见描述 |
| 使用者 | 应用报文刷新与端到端保护 |

###### 8.1.4.4.1.2 AMSG_enuGetLoseErrtState HOD-SWAD-PHOENIX-MSG-00003

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-MSG-00003 |
| 原型 | `LBTY_tenuErrorStatus AMSG_enuGetLoseErrtState(u8 u8Id, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回指定报文的接收超时故障状态。 |
| 参数 | `u8Id`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理 |

###### 8.1.4.4.1.3 AMSG_bolGetToutFlg0x13C HOD-SWAD-PHOENIX-MSG-00004

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-MSG-00004 |
| 原型 | `boolean AMSG_bolGetToutFlg0x13C(void)` |
| 描述 | 返回 0x13C 接收超时标志；其余报文有同类接口。 |
| 参数 | 无 |
| 返回值 | `TRUE` 成立，`FALSE` 不成立 |
| 使用者 | 应用报文刷新与端到端保护、故障管理 |

###### 8.1.4.4.1.4 AMSG_bolGetToutFlg0x238 HOD-SWAD-PHOENIX-MSG-00005

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-MSG-00005 |
| 原型 | `boolean AMSG_bolGetToutFlg0x238(void)` |
| 描述 | 返回 0x238 接收超时标志。 |
| 参数 | 无 |
| 返回值 | `TRUE` 成立，`FALSE` 不成立 |
| 使用者 | 应用报文刷新与端到端保护、加热与分时复用 |

###### 8.1.4.4.1.5 AMSG_bolComJudgeVltLevel HOD-SWAD-PHOENIX-MSG-00006

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-MSG-00006 |
| 原型 | `boolean AMSG_bolComJudgeVltLevel(void)` |
| 描述 | 按 B1 电压判断是否允许 CAN 通信。 |
| 参数 | 无 |
| 返回值 | `TRUE` 成立，`FALSE` 不成立 |
| 使用者 | 通信诊断调度与休眠 |

###### 8.1.4.4.1.6 AMSG_vidDetectDtcMainFunction HOD-SWAD-PHOENIX-MSG-00007

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-MSG-00007 |
| 原型 | `void AMSG_vidDetectDtcMainFunction(void)` |
| 描述 | 10 ms 主函数：按 DTC 管理表检测故障并上报 Dem 事件。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 任务调度 |

###### 8.1.4.4.1.7 AMSG_vidPreProgramConditionCheck HOD-SWAD-PHOENIX-MSG-00008

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-MSG-00008 |
| 原型 | `void AMSG_vidPreProgramConditionCheck(void)` |
| 描述 | 检查刷写前置条件，供例程 0x0203 返回结果。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | UDS 诊断服务 |

###### 8.1.4.4.1.8 App_GetSleepRequest HOD-SWAD-PHOENIX-MSG-00009

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-MSG-00009 |
| 原型 | `boolean App_GetSleepRequest(void)` |
| 描述 | 网络管理进入总线休眠且本地无保持条件时返回休眠请求。 |
| 参数 | 无 |
| 返回值 | `TRUE` 成立，`FALSE` 不成立 |
| 使用者 | 通信诊断调度与休眠 |

###### 8.1.4.4.1.9 AMSG_u8DescWriteDid3715 HOD-SWAD-PHOENIX-MSG-00010

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-MSG-00010 |
| 原型 | `Std_ReturnType AMSG_u8DescWriteDid3715(uint8 *pu8Data, uint8 *ErrorCode)` |
| 描述 | 写入 12 字节 ECU 序列号并请求存储，供 F18C 读出和 F18B 换算生产日期。 |
| 参数 | `pu8Data`：输入，写入的数据；`ErrorCode`：输出，否定响应码 |
| 返回值 | `E_OK` 成功，`E_NOT_OK` 失败 |
| 使用者 | UDS 诊断服务 |

###### 8.1.4.4.1.10 DVTEST_vidWriteDid3756 HOD-SWAD-PHOENIX-MSG-00011

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-MSG-00011 |
| 原型 | `LBTY_tenuErrorStatus DVTEST_vidWriteDid3756(u8 *pu8Data)` |
| 描述 | 写入 25 字节 PCBA 激光码并请求存储。 |
| 参数 | `pu8Data`：输入，写入的数据 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | UDS 诊断服务 |

#### 8.1.4.5 组件配置Component Configuration

- DTC 管理表：DTC 事件、检测函数、条目号、使能标志。
- 0x7CC 发送周期 50 ms。
- DTC 策略：去抖由各故障的确认时间完成，上报一次失败即置 testFailed；确认阈值 1 个操作循环；连续 40 个操作循环未再出现时老化清除；进入休眠前和清除 DTC 时写入 NVM。
- 例程 0x0203 前置条件：供电 9～16 V，车速不大于 3 km/h（车速无效时使用最近一次有效值，从未收到时视为满足），检查结果保持 5 s。
- DID 数据内容按 HOD-SWRD-PHOENIX-UDS-00004 的取值：F118 客户软件零件号、F119 软件基线号、F18A 供应商代码“V92242”和 F195 软件版本号为应用常量；F110、F111、F150、F193 从引导程序固定存储区读取；F18B 由序列号换算。

### 8.1.5 应用报文刷新与端到端保护 HOD-SWAD-PHOENIX-E2E-00001

在应用数据和 Com 信号之间传递数据：对 0x13C、0x238、0x5E0 做 E2E 校验，检查无效值，把 0x237、0x29F、0x04D 的信号写入 Com，并为 0x237、0x29F 计算 CRC 和计数器。实现模块：`E2E`。

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
left to right direction
rectangle "应用报文刷新与端到端保护" as E2E #E2F0D9
rectangle "通信诊断调度与休眠" as DIA
rectangle "故障管理" as FLT
rectangle "报文信号与诊断数据" as MSG
rectangle "加热与分时复用" as HEAT
rectangle "CAN 通信协议栈" as COM
rectangle "SWC 开关通信与识别" as SWC
rectangle "物理按键监测" as KEY
rectangle "接口门面与协议栈集成" as IFC
rectangle "公共基础库" as LIB
DIA --> E2E
FLT <--> E2E
MSG <--> E2E
E2E --> HEAT
E2E --> COM
E2E --> SWC
E2E --> KEY
E2E --> IFC
E2E --> LIB
@enduml
```

#### 8.1.5.1 资源约束Resources Constraints

- 5 ms 周期任务，单次执行不超过 1 ms。

#### 8.1.5.2 外部接口（依赖关系）External Interfaces (Dependencies)

依赖：HOD-SWAD-PHOENIX-COM-00001、HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-KEY-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001

| 提供组件 | 使用的接口 | 访问方式 |
|---|---|---|
| 加热与分时复用 | `AHODM_u16GetStrWhlTempInfo`、`AHODM_u8GetStrWhlHeatPctSts`、`AHODM_u8GetStrWhlHeatgSts`、`AHODM_GetStrWhlHeatErro` | 经接口门面 |
| 故障管理 | `AFAULTM_u8GetHodErrSts`、`AFAULTM_u8GetHodRespErr`、`AFAULTM_u8GetSwcFailSts` | 经接口门面 |
| 报文信号与诊断数据 | `AMSG_u8E2eGetHODStsSignal`、`AMSG_bolGetToutFlg0x13C`、`AMSG_bolGetToutFlg0x238` | 经接口门面 |
| CAN 通信协议栈 | `Com_SendSignal`、`Com_ReceiveSignal` | 直接调用 |
| SWC 开关通信与识别 | `HSWC_enuGetReceiveSignalVal`、`HSWC_enuGetSwcStuckSts` | 直接调用 |
| 物理按键监测 | `HKEY_u8GetKeyState` | 直接调用 |
| 接口门面与协议栈集成 | 门面头文件和回调 | 直接调用 |
| 公共基础库 | 公共类型和算法函数 | 直接调用 |

#### 8.1.5.3 设计约束Design Constraints

- 校验失败帧丢弃，其信号不更新到应用数据；校验状态为 OK 或 OKSOMELOST 时才接收。0x5E0 只做校验，应用不使用其数据。
- 0x237 和 0x29F 的数据、计数器和 CRC 在同一次写入中更新，写入期间置忙标志，发送回调在忙标志有效时不取数。
- 初始化期间能取得真实值的信号输出真实值，其余信号输出通信矩阵规定的初始值。
- SWC 供电短路、C1 对地短路或对电源短路 / 开路时，左右开关全部按键信号写 0x0；C1 区间外或长时间闭合时，左开关全部按键信号写 0x0；右侧物理通道异常时，右开关全部按键信号写 0x0；按键卡滞时只屏蔽对应按键；按键信号无效时保持上一状态；左中央键 Stuck 时写 0x0。

#### 8.1.5.4 组件API Component APIs

##### 8.1.5.4.1 服务Services

###### 8.1.5.4.1.1 App_vidRefreshInputs HOD-SWAD-PHOENIX-E2E-00002

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-E2E-00002 |
| 原型 | `void App_vidRefreshInputs(void)` |
| 描述 | 读取 Com 接收信号，执行 E2E 校验和无效值检查，更新应用输入数据。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 通信诊断调度与休眠 |

###### 8.1.5.4.1.2 App_vidRefreshOutputs HOD-SWAD-PHOENIX-E2E-00003

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-E2E-00003 |
| 原型 | `void App_vidRefreshOutputs(void)` |
| 描述 | 收集各组件状态，组装 0x237、0x29F、0x04D 信号并写入 Com。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 通信诊断调度与休眠 |

###### 8.1.5.4.1.3 E2E_enuGetCrcErrtState HOD-SWAD-PHOENIX-E2E-00004

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-E2E-00004 |
| 原型 | `LBTY_tenuErrorStatus E2E_enuGetCrcErrtState(u8 u8Id, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回指定报文的 CRC 故障状态。 |
| 参数 | `u8Id`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理、报文信号与诊断数据 |

###### 8.1.5.4.1.4 E2E_enuGetCntErrtState HOD-SWAD-PHOENIX-E2E-00005

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-E2E-00005 |
| 原型 | `LBTY_tenuErrorStatus E2E_enuGetCntErrtState(u8 u8Id, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回指定报文的计数器故障状态。 |
| 参数 | `u8Id`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理、报文信号与诊断数据 |

###### 8.1.5.4.1.5 E2E_enuGetInvalidValErrtState HOD-SWAD-PHOENIX-E2E-00006

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-E2E-00006 |
| 原型 | `LBTY_tenuErrorStatus E2E_enuGetInvalidValErrtState(u8 u8Id, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回指定报文的无效值故障状态。 |
| 参数 | `u8Id`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理、报文信号与诊断数据 |

###### 8.1.5.4.1.6 E2E_enuGetCanCommenStat HOD-SWAD-PHOENIX-E2E-00007

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-E2E-00007 |
| 原型 | `LBTY_tenuErrorStatus E2E_enuGetCanCommenStat(u8 u8Id, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回 CAN 通信综合故障状态。 |
| 参数 | `u8Id`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理 |

#### 8.1.5.5 组件配置Component Configuration

- E2E Profile 01（CRC-8 SAE J1850，多项式 0x1D，初值和异或值 0xFF，4 bit 计数器 0～14 循环）：0x29F（DataID 0x029F）、0x13C（DataID 0x013C）、0x5E0（DataID 0x05E0）。0x13C 的 MaxDeltaCounterInit 为 3，MaxNoNewOrRepeatedData 为 2，SyncCounterInit 为 1。
- E2E Profile 05（CRC-16-CCITT-FALSE，8 bit 计数器 0～255 循环）：0x237（DataID 0x0237，24 字节）、0x238（DataID 0x0238，64 字节，MaxDeltaCounter 为 3）。
- CRC 错误 1 帧确认，1 帧正确恢复；计数器错误连续 5 帧确认，连续 5 帧正确恢复；无效值连续 10 帧确认。

### 8.1.6 通信诊断调度与休眠 HOD-SWAD-PHOENIX-DIA-00001

在任务中调用通信、网络管理和诊断模块的主函数，按供电状态启停 CAN 通信，并执行休眠流程。实现模块：`DIAP`。

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
left to right direction
rectangle "通信诊断调度与休眠" as DIA #E2F0D9
rectangle "任务调度" as OS
rectangle "报文信号与诊断数据" as MSG
rectangle "应用报文刷新与端到端保护" as E2E
rectangle "CAN 通信协议栈" as COM
rectangle "CAN 网络管理" as NM
rectangle "UDS 诊断服务" as DCM
rectangle "诊断事件管理" as DEM
rectangle "非易失存储" as NVM
rectangle "端口驱动" as PORT
rectangle "看门狗驱动" as WDG
rectangle "接口门面与协议栈集成" as IFC
OS --> DIA
DIA --> MSG
DIA --> E2E
DIA --> COM
DIA --> NM
DIA --> DCM
DIA --> DEM
DIA --> NVM
DIA --> PORT
DIA --> WDG
DIA --> IFC
@enduml
```

#### 8.1.6.1 资源约束Resources Constraints

- 通信主函数 10 ms，应用报文刷新 5 ms，0x7CC 信息报文 50 ms。

#### 8.1.6.2 外部接口（依赖关系）External Interfaces (Dependencies)

依赖：HOD-SWAD-PHOENIX-COM-00001、HOD-SWAD-PHOENIX-NM-00001、HOD-SWAD-PHOENIX-DCM-00001、HOD-SWAD-PHOENIX-DEM-00001、HOD-SWAD-PHOENIX-NVM-00001、HOD-SWAD-PHOENIX-PORT-00001、HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-IFC-00001

| 提供组件 | 使用的接口 | 访问方式 |
|---|---|---|
| 报文信号与诊断数据 | `AMSG_bolComJudgeVltLevel`、`App_GetSleepRequest` | 经接口门面 |
| 应用报文刷新与端到端保护 | `App_vidRefreshInputs`、`App_vidRefreshOutputs` | 经接口门面 |
| CAN 通信协议栈 | `Com_IpduGroupControl`、`Com_MainFunctionRx`、`Com_MainFunctionTx`、`CanSM_RequestComMode`、`CanSM_MainFunction`、`CanTp_MainFunction` | 直接调用 |
| CAN 网络管理 | `CanNm_NetworkRequest`、`CanNm_NetworkRelease`、`CanNm_MainFunction` | 直接调用 |
| UDS 诊断服务 | `Dcm_MainFunction` | 直接调用 |
| 诊断事件管理 | `Dem_MainFunction` | 直接调用 |
| 非易失存储 | `HNVM_stdWriteDTC`、`HNVM_enuIsWritePending` | 直接调用 |
| 端口驱动 | `DPORT_vidSleepModeSet` | 直接调用 |
| 看门狗驱动 | `DWDG_vidExterWdgTrigger` | 直接调用 |
| 接口门面与协议栈集成 | 门面头文件和回调 | 直接调用 |

#### 8.1.6.3 设计约束Design Constraints

- 供电允许时请求 CanSM 进入 Full Communication，供电不允许时请求 No Communication，停止全部收发。
- 休眠前依次完成：停止应用报文、保存 DTC、等待 NVM 写入完成、关闭加热和 SWC 供电、收发器置睡眠模式（EN=高、STB=低）；收发器关断 INH 后 LDO 停止输出，控制器下电。
- 非默认诊断会话期间保持网络请求，不进入休眠。
- 等待 NVM 写入的最长时间为 1 s，期间继续喂狗。

#### 8.1.6.4 组件API Component APIs

##### 8.1.6.4.1 服务Services

###### 8.1.6.4.1.1 DIAP_vidUdsMainFuntion HOD-SWAD-PHOENIX-DIA-00002

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-DIA-00002 |
| 原型 | `void DIAP_vidUdsMainFuntion(void)` |
| 描述 | 10 ms 主函数：执行 CanTp、Dcm、Dem 主函数和休眠判断。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 任务调度 |

###### 8.1.6.4.1.2 DIAP_vidCanMainFunction HOD-SWAD-PHOENIX-DIA-00003

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-DIA-00003 |
| 原型 | `void DIAP_vidCanMainFunction(void)` |
| 描述 | 10 ms 主函数：执行 CanSM、CanNm、Com 主函数和通信使能判断。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 任务调度 |

###### 8.1.6.4.1.3 DIAP_vidE2eMainFunction HOD-SWAD-PHOENIX-DIA-00004

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-DIA-00004 |
| 原型 | `void DIAP_vidE2eMainFunction(void)` |
| 描述 | 5 ms 主函数：刷新应用输入和输出信号。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 任务调度 |

###### 8.1.6.4.1.4 DIAP_vidDvMsgMainFuntion HOD-SWAD-PHOENIX-DIA-00005

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-DIA-00005 |
| 原型 | `void DIAP_vidDvMsgMainFuntion(void)` |
| 描述 | 50 ms 主函数：更新并触发 0x7CC 信息报文。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 任务调度 |

#### 8.1.6.5 组件配置Component Configuration

- 休眠确认延时 500 ms，NVM 写入等待上限 1 s。
- 通信主函数周期与各模块配置中的主函数周期一致（10 ms）。

## 8.2 SVC (服务层) SVC (Service layer)

提供任务调度、启动编排、存活监控、CAN 通信与网络管理、诊断、非易失存储和编程请求服务。

### 8.2.1 复用：任务调度 HOD-SWAD-PHOENIX-OS-00001

基于 1 ms 时基的协作式任务调度器：任务激活表、周期和首次延时管理、就绪队列、临界区、任务计时和后台计数。实现模块：`HTOS` `SWC_ASPU`。

#### 8.2.1.1 复用方法Reusability Method

沿用平台调度器源码，调整任务表和激活表：21 个周期任务及其周期、首次延时按本项目配置，全部任务进入同一就绪队列。派发任务时增加开始和结束时刻的记录，其余内核代码不变。

#### 8.2.1.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-MCU-00001、HOD-SWAD-PHOENIX-IFC-00001

- 任务运行到结束，不等待、不抢占；任何任务单次执行不超过 1 ms。
- 调度器只在主循环中派发任务，中断只置位和累加数据。
- 激活表包含全部 21 个任务，任务号与任务枚举一致。
- 临界区关闭全局中断，只包含少量变量读写，不包含循环等待。
- 派发每个任务时记录开始时刻、结束时刻和相邻两次激活的间隔，供任务存活监控读取；中断占用的时间计入被打断的任务。
- 调用 QM 组件的主函数前后切换 MPU 分区，接口经接口门面访问。

#### 8.2.1.3 使用的APIs Used APIs

##### 8.2.1.3.1 符号Symbols

任务枚举 `T_*`，`HTOS_vidEnterCriticalZone()`、`HTOS_vidLeaveCriticalZone()` 宏。

##### 8.2.1.3.2 类型Types

`tenuTaskState` 任务状态。

##### 8.2.1.3.3 常量Constants

任务总数 21；调度时基 1 ms。

##### 8.2.1.3.4 数据Data

`u16CntTaskBackground` 后台计数，只读，用于 CPU 负载测量；每个任务的最近执行时间和激活间隔，只读。

##### 8.2.1.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-OS-00002 | `HTOS_vidStartOS` | `void HTOS_vidStartOS(void)` | 启动 1 ms 时基并开始调度。 | 启动编排 |
| HOD-SWAD-PHOENIX-OS-00003 | `HTOS_vidScheduler` | `void HTOS_vidScheduler(void)` | 派发就绪任务，由主循环反复调用。 | 主循环 |
| HOD-SWAD-PHOENIX-OS-00004 | `HTOS_u8ActivateTask` | `u8 HTOS_u8ActivateTask(u8 u8TaskNbr, tenuTaskState enuState)` | 激活一个任务。 | 激活表处理 |
| HOD-SWAD-PHOENIX-OS-00005 | `HTOS_u8TerminateTask` | `u8 HTOS_u8TerminateTask(u8 u8TaskNbr, tenuTaskState enuState)` | 停止一个任务。 | 休眠流程 |
| HOD-SWAD-PHOENIX-OS-00006 | `ASPU_vidInitialization` | `void ASPU_vidInitialization(LBTY_tenuBoolean enuBistCondStatus, LBTY_tenuBoolean enuRecoveryCondStatus)` | 按激活表激活全部周期任务。 | 启动编排 |

#### 8.2.1.4 新建/修改APIs New/Modified APIs

##### 8.2.1.4.1 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-OS-00007 | `HTOS_enuGetTaskTiming` | `LBTY_tenuErrorStatus HTOS_enuGetTaskTiming(u8 u8TaskNbr, u32 *pu32ExecTime, u32 *pu32Interval)` | 返回指定任务最近一次的执行时间和激活间隔，参数和返回值待详细设计细化。 | 任务存活监控 |

其余接口原型保持不变。

#### 8.2.1.5 组件配置Component Configuration

- 每个任务配置入口函数、周期、首次延时，取值见 7.1.2。

### 8.2.2 复用：启动编排 HOD-SWAD-PHOENIX-SMI-00001

按固定顺序完成时钟、驱动、协议栈和应用组件的初始化，检查初始化结果，失败时请求复位重试。实现模块：`SWC_SMIC`。

#### 8.2.2.1 复用方法Reusability Method

沿用平台启动模块，按本项目组件调整初始化序列表。修改限于初始化表。

#### 8.2.2.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-TMP-00001、HOD-SWAD-PHOENIX-PORT-00001、HOD-SWAD-PHOENIX-EEP-00001、HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-UART-00001、HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-ISR-00001、HOD-SWAD-PHOENIX-CAN-00001、HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-MCU-00001、HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001

- 初始化顺序：时钟、读取复位原因和芯片故障状态、启动自检（含 SRAM 测试和 Flash 完整性检查）、端口、看门狗潜伏故障诊断（只在冷启动时）、EEPROM、ADC、UART、中断、存储、感应算法、协议栈、电压和温度、NVM、诊断、系统上下文检查、MPU 使能和安全寄存器写锁定。
- 全局中断在任务激活之后才打开。
- 内核或 SRAM 自检、时钟监控或系统上下文检查失败，或初始化接口返回错误时，软件复位 MCU 并重新初始化。
- 初始化期间 SWC 供电和加热输出保持禁能，收发器置正常模式。
- Flash 完整性检查失败时不启动安全相关功能：加热、离手识别和 SWC 供电保持禁能，只运行通信、诊断和故障上报。

#### 8.2.2.3 使用的APIs Used APIs

##### 8.2.2.3.1 符号Symbols

初始化序列表。

##### 8.2.2.3.2 类型Types

NA

##### 8.2.2.3.3 常量Constants

NA

##### 8.2.2.3.4 数据Data

NA

##### 8.2.2.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-SMI-00002 | `SMIC_vidInitClkGenerator` | `void SMIC_vidInitClkGenerator(void)` | 配置外部晶振、PLL 和总线时钟，等待锁定。 | 主函数 |
| HOD-SWAD-PHOENIX-SMI-00003 | `vidCallStdInit` | `void vidCallStdInit(void)` | 初始化驱动、存储和感应算法。 | 主函数 |
| HOD-SWAD-PHOENIX-SMI-00004 | `vidCheckModesConditions` | `void vidCheckModesConditions(void)` | 初始化协议栈、电压温度监测、NVM 和诊断，启动通信。 | 主函数 |

#### 8.2.2.4 新建/修改APIs New/Modified APIs

##### 8.2.2.4.1 服务Services

无新建接口。修改只涉及配置和内部实现，接口原型保持不变。

#### 8.2.2.5 组件配置Component Configuration

- 初始化序列表：每项一个初始化函数和执行阶段。

### 8.2.3 复用：任务存活监控 HOD-SWAD-PHOENIX-SWD-00001

收集被监控任务的存活指示，检查任务执行时间和激活周期，在监控窗口结束时给出程序流是否正常的结论，作为内部看门狗刷新的条件。实现模块：`SWC_SWDM`。

#### 8.2.3.1 复用方法Reusability Method

沿用平台存活监控模块，按本项目任务表配置被监控实体。修改实体配置表，并增加任务执行时间和激活周期的检查。

#### 8.2.3.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-IFC-00001

- 被监控实体覆盖离手检测、加热、故障管理、应用报文刷新、电压和温度采样任务。
- 任一实体在 100 ms 窗口内没有存活指示，本窗口不刷新内部看门狗。
- 对全部周期任务检查单次执行时间和激活间隔：执行时间超过 1 ms 或未按周期执行，连续 2 个周期时，经接口门面调用安全复位。

#### 8.2.3.3 使用的APIs Used APIs

##### 8.2.3.3.1 符号Symbols

实体编号。

##### 8.2.3.3.2 类型Types

NA

##### 8.2.3.3.3 常量Constants

监控窗口 100 ms；任务执行时间上限 1 ms，连续超限次数 2。

##### 8.2.3.3.4 数据Data

实体存活计数，只由本组件清除。

##### 8.2.3.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-SWD-00002 | `SWDM_vidInit` | `void SWDM_vidInit(void)` | 清除全部实体的存活计数，启动监控。 | 启动编排 |
| HOD-SWAD-PHOENIX-SWD-00003 | `SWDM_enuUpdateActivity` | `LBTY_tenuErrorStatus SWDM_enuUpdateActivity(u8 EntityIDCpy)` | 被监控任务报告一次存活。 | 各周期任务 |
| HOD-SWAD-PHOENIX-SWD-00004 | `SWDM_vidRunnable` | `void SWDM_vidRunnable(void)` | 评估监控窗口，全部实体正常时允许刷新内部看门狗；检查任务执行时间和激活间隔，超限时请求安全复位。 | 任务调度 |

#### 8.2.3.4 新建/修改APIs New/Modified APIs

##### 8.2.3.4.1 服务Services

无新建接口。修改只涉及配置和内部实现，接口原型保持不变。

#### 8.2.3.5 组件配置Component Configuration

- 实体编号、期望的最少存活次数、监控窗口；各任务的周期和允许偏差。

### 8.2.4 COTS：CAN 通信协议栈 HOD-SWAD-PHOENIX-COM-00001

完成 CAN 报文的信号打包解包、周期发送、接收超时、PDU 路由、诊断传输层和通信模式管理。实现模块：`Com` `CanIf` `CanTp` `CanSM` `BswM` `PduR` `Det`。

#### 8.2.4.1 复用方法Reusability Method

采用恒润科技 AUTOSAR 4.2.2 通信协议栈源码，不修改模块代码，只生成和维护配置。

#### 8.2.4.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-CAN-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001

- 按 CanIf、CanTp、CanSM、Com 的顺序初始化，之后才能调用主函数。
- 通信模式只由通信诊断调度组件请求。
- 同一信号只由一个组件写入。
- 发送确认和接收指示在 CAN 中断上下文中回调，回调内只置标志和拷贝数据。

#### 8.2.4.3 使用的APIs Used APIs

##### 8.2.4.3.1 符号Symbols

信号编号 `ComConf_ComSignal_*`，I-PDU 组编号。

##### 8.2.4.3.2 类型Types

`Com_SignalIdType`、`Com_IpduGroupVector`、`ComM_ModeType`、`NetworkHandleType`。

##### 8.2.4.3.3 常量Constants

主函数周期 10 ms。

##### 8.2.4.3.4 数据Data

NA

##### 8.2.4.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-COM-00002 | `Com_SendSignal` | `uint8 Com_SendSignal(Com_SignalIdType SignalId, const void *SignalDataPtr)` | 写入一个发送信号。 | 应用报文刷新与端到端保护、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-COM-00003 | `Com_ReceiveSignal` | `uint8 Com_ReceiveSignal(Com_SignalIdType SignalId, void *SignalDataPtr)` | 读取一个接收信号。 | 应用报文刷新与端到端保护、报文信号与诊断数据、SWC 开关通信与识别 |
| HOD-SWAD-PHOENIX-COM-00004 | `Com_IpduGroupControl` | `void Com_IpduGroupControl(Com_IpduGroupVector ipduGroupVector, boolean Initialize)` | 启动或停止 I-PDU 组。 | 通信诊断调度与休眠、UDS 诊断服务 |
| HOD-SWAD-PHOENIX-COM-00005 | `Com_MainFunctionRx` | `void Com_MainFunctionRx(void)` | 接收超时处理。 | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-COM-00006 | `Com_MainFunctionTx` | `void Com_MainFunctionTx(void)` | 周期发送处理。 | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-COM-00007 | `CanSM_RequestComMode` | `Std_ReturnType CanSM_RequestComMode(NetworkHandleType network, ComM_ModeType ComM_Mode)` | 请求 Full Communication 或 No Communication。 | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-COM-00008 | `CanSM_MainFunction` | `void CanSM_MainFunction(void)` | 通信模式状态机和总线关断恢复。 | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-COM-00009 | `CanTp_MainFunction` | `void CanTp_MainFunction(void)` | 诊断传输层定时处理。 | 通信诊断调度与休眠 |

#### 8.2.4.4 新建/修改APIs New/Modified APIs

##### 8.2.4.4.1 服务Services

NA，外购组件的接口不修改。

#### 8.2.4.5 组件配置Component Configuration

- 发送周期：0x04D 10 ms、0x29F 20 ms、0x237 100 ms、0x7CC 50 ms。
- 位时间：仲裁段 500 kbit/s，数据段 2 Mbit/s，使能 BRS，采样点 80%；0x52A 和 0x505 为经典 CAN 帧。
- 接收报文：0x11E、0x13C、0x173、0x238、0x5E0、0x288、0x3A9、0x3B2。
- 诊断传输：物理请求 0x62A、功能请求 0x601、响应 0x6AA；N_As、N_Ar 70 ms，N_Bs、N_Cr 1000 ms，Block Size 0，STmin 20 ms。
- Com I-PDU 组：接收组、应用发送组、信息发送组，供通信控制服务分别启停。

### 8.2.5 COTS：CAN 网络管理 HOD-SWAD-PHOENIX-NM-00001

实现 AUTOSAR CAN NM 状态机，发送 0x52A，接收 0x505，向上报告网络状态。实现模块：`CanNm` `Nm`。

#### 8.2.5.1 复用方法Reusability Method

采用恒润科技 AUTOSAR 4.2.2 网络管理模块，不修改模块代码，只维护配置。

#### 8.2.5.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-IFC-00001

- 主函数以 10 ms 周期调用，周期与配置参数一致。
- 供电禁止通信期间不发送 NM 报文。

#### 8.2.5.3 使用的APIs Used APIs

##### 8.2.5.3.1 符号Symbols

NA

##### 8.2.5.3.2 类型Types

`Nm_StateType`、`Nm_ModeType`、`NetworkHandleType`。

##### 8.2.5.3.3 常量Constants

节点号 0x2A。

##### 8.2.5.3.4 数据Data

NA

##### 8.2.5.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-NM-00002 | `CanNm_NetworkRequest` | `Std_ReturnType CanNm_NetworkRequest(NetworkHandleType nmChannelHandle)` | 请求网络，进入网络模式。 | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-NM-00003 | `CanNm_NetworkRelease` | `Std_ReturnType CanNm_NetworkRelease(NetworkHandleType nmChannelHandle)` | 释放网络，允许休眠。 | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-NM-00004 | `CanNm_GetState` | `Std_ReturnType CanNm_GetState(NetworkHandleType nmChannelHandle, Nm_StateType *nmStatePtr, Nm_ModeType *nmModePtr)` | 读取网络管理状态和模式。 | 报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-NM-00005 | `CanNm_MainFunction` | `void CanNm_MainFunction(void)` | 网络管理状态机主函数。 | 通信诊断调度与休眠 |

#### 8.2.5.4 新建/修改APIs New/Modified APIs

##### 8.2.5.4.1 服务Services

NA，外购组件的接口不修改。

#### 8.2.5.5 组件配置Component Configuration

- NM-Timeout 2000 ms、Repeat Message 3200 ms、Wait Bus Sleep 2000 ms。
- 立即 NM 报文 20 次，间隔 50 ms；正常周期 640 ms；发送偏移 0 ms（允许范围 0～100 ms）；首帧发送时间 10 ms。
- 部分网络（PN）：不启用，控制位和 PN 信息字段发送网络管理规范规定的默认值，不按 PN 信息过滤唤醒。

### 8.2.6 COTS：UDS 诊断服务 HOD-SWAD-PHOENIX-DCM-00001

处理 UDS 请求：会话、安全等级、子功能检查，DID 读写、例程、DTC 读取与清除、通信控制，并按时间参数给出响应。实现模块：`Dcm`。

#### 8.2.6.1 复用方法Reusability Method

采用恒润科技 AUTOSAR 4.2.2 诊断通信管理模块，不修改模块代码，项目数据通过回调提供。

#### 8.2.6.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001

- 回调函数单次执行不超过 1 ms，未完成时返回等待状态。
- 通信控制服务的模式切换作用于应用报文 I-PDU 组，网络管理报文和诊断报文不受影响。通信类型只支持 0x01（应用报文）。
- 安全访问种子和密钥算法使用 Level 2 和 Level 4 各自的密钥。

#### 8.2.6.3 使用的APIs Used APIs

##### 8.2.6.3.1 符号Symbols

DID、RID 编号。

##### 8.2.6.3.2 类型Types

`Dcm_SesCtrlType`、`Dcm_SecLevelType`。

##### 8.2.6.3.3 常量Constants

P2Server 50 ms、P2*Server 2000 ms、S3Server 5000 ms。

##### 8.2.6.3.4 数据Data

NA

##### 8.2.6.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-DCM-00002 | `Dcm_Init` | `void Dcm_Init(const uint32 *ConfigPtr)` | 初始化诊断服务。 | 启动编排 |
| HOD-SWAD-PHOENIX-DCM-00003 | `Dcm_MainFunction` | `void Dcm_MainFunction(void)` | 诊断请求处理和定时监控。 | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-DCM-00004 | `Dcm_GetSesCtrlType` | `Std_ReturnType Dcm_GetSesCtrlType(Dcm_SesCtrlType *SesCtrlType)` | 返回当前诊断会话。 | 报文信号与诊断数据 |

#### 8.2.6.4 新建/修改APIs New/Modified APIs

##### 8.2.6.4.1 服务Services

NA，外购组件的接口不修改。

#### 8.2.6.5 组件配置Component Configuration

- 应用支持的服务：0x10、0x11、0x14、0x19、0x22、0x27、0x28、0x2E、0x31、0x3E、0x85；不支持 0x2F。
- 下载服务 0x34、0x36、0x37 由引导程序提供。
- 安全访问：Level 2（27 03/04）、Level 4（27 07/08），种子和密钥各 4 字节，最多连续失败 3 次，锁定 10 s；Level 2 的失败计数掉电保持。
- DID 写入：0x3715、0x3756 只在扩展会话下支持，只接受物理寻址，不需要安全访问。

### 8.2.7 COTS：诊断事件管理 HOD-SWAD-PHOENIX-DEM-00001

维护 DTC 状态字节、扩展数据和存储条目，提供 DTC 查询、清除和记录开关控制。实现模块：`Dem`。

#### 8.2.7.1 复用方法Reusability Method

采用恒润科技 AUTOSAR 4.2.2 诊断事件管理模块，不修改模块代码，只维护事件和 DTC 配置。

#### 8.2.7.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-EEP-00001、HOD-SWAD-PHOENIX-IFC-00001

- 先执行 Dem_PreInit，NVM 可读后再执行 Dem_Init。
- 事件状态只由 DTC 检测任务上报。

#### 8.2.7.3 使用的APIs Used APIs

##### 8.2.7.3.1 符号Symbols

事件编号 `Dem_Event_0x*`。

##### 8.2.7.3.2 类型Types

`Dem_EventIdType`、`Dem_EventStatusType`。

##### 8.2.7.3.3 常量Constants

DTC 存储区 4 KB，事件存储对象 1392 字节。

##### 8.2.7.3.4 数据Data

NA

##### 8.2.7.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-DEM-00002 | `Dem_PreInit` | `void Dem_PreInit(void)` | 初始化事件状态。 | 启动编排 |
| HOD-SWAD-PHOENIX-DEM-00003 | `Dem_Init` | `void Dem_Init(const Dem_ConfigType *ConfigPtr)` | 读取存储的 DTC 数据并完成初始化。 | 启动编排 |
| HOD-SWAD-PHOENIX-DEM-00004 | `Dem_SetEventStatus` | `Std_ReturnType Dem_SetEventStatus(Dem_EventIdType EventId, Dem_EventStatusType EventStatus)` | 上报事件状态。 | 报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-DEM-00005 | `Dem_MainFunction` | `void Dem_MainFunction(void)` | DTC 状态和存储处理。 | 通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-DEM-00006 | `Dem_ClearDTC` | `Dem_ReturnClearDTCType Dem_ClearDTC(uint32 DTC, Dem_DTCFormatType DTCFormat, Dem_DTCOriginType DTCOrigin)` | 清除 DTC。 | UDS 诊断服务 |

#### 8.2.7.4 新建/修改APIs New/Modified APIs

##### 8.2.7.4.1 服务Services

NA，外购组件的接口不修改。

#### 8.2.7.5 组件配置Component Configuration

- DTC 清单与 SRS 4.9.3 一致，每个 DTC 对应一个事件。
- 扩展数据记录 0x01：发生计数、时间戳、里程、低压蓄电池电压、车速；时间取自 0x3B2，里程取自 0x3A9，电压取自 0x288 LVBattU_LFP，车速取自 0x11E。
- 确认阈值 1 个操作循环，老化 40 个操作循环。

### 8.2.8 非易失存储 HOD-SWAD-PHOENIX-NVM-00001

管理应用参数和诊断数据的读写：记录格式、校验、主备双份、循环写入、写后校验、异步写入调度和启动时恢复。实现模块：`HNVM` `DMEM`。

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
left to right direction
rectangle "非易失存储" as NVM #E2F0D9
rectangle "启动编排" as SMI
rectangle "任务调度" as OS
rectangle "报文信号与诊断数据" as MSG
rectangle "UDS 诊断服务" as DCM
rectangle "离手检测" as HOD
rectangle "通信诊断调度与休眠" as DIA
rectangle "故障管理" as FLT
rectangle "DFlash 驱动" as EEP
rectangle "接口门面与协议栈集成" as IFC
rectangle "公共基础库" as LIB
SMI --> NVM
OS --> NVM
MSG --> NVM
DCM --> NVM
HOD --> NVM
DIA --> NVM
FLT --> NVM
NVM --> EEP
NVM --> IFC
NVM --> LIB
@enduml
```

#### 8.2.8.1 资源约束Resources Constraints

- DFlash 主区 0x10004000、备份区 0x10005000 各 4 KB，每条记录 128 字节（数据 110 字节、校验 2 字节，其余保留）。
- 写入为异步操作，每个 10 ms 周期最多执行一次编程或擦除步骤。

#### 8.2.8.2 外部接口（依赖关系）External Interfaces (Dependencies)

依赖：HOD-SWAD-PHOENIX-EEP-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001

| 提供组件 | 使用的接口 | 访问方式 |
|---|---|---|
| DFlash 驱动 | `Eep_Read`、`Eep_Write`、`Eep_EraseSector` | 直接调用 |
| 接口门面与协议栈集成 | 门面头文件和回调 | 直接调用 |
| 公共基础库 | 公共类型和算法函数 | 直接调用 |

#### 8.2.8.3 设计约束Design Constraints

- 每条记录带校验和；上电时读取主区最新有效记录，主区无效时读备份区，备份区也无效时使用 ROM 默认值。写入中断电时，重新上电后得到写入前或写入后的完整数据。
- 从备份区恢复后，把数据重新写入主区；主区有效而备份区损坏时重写备份区。
- 每次擦除和写入后回读校验，失败时重新擦写一次；重新擦写后仍失败时上报 HOD EEPROM 故障。
- 主区和备份区不在同一次操作中写入，掉电最多损坏其中一份。
- 供电电压检查不通过时不启动新的擦除和编程。
- 应用参数只在数据变化时写入，DTC 在进入休眠前和清除 DTC 时写入。
- 离手识别参数不存放在 NVM，NVM 数据丢失或损坏不影响识别。

#### 8.2.8.4 组件API Component APIs

##### 8.2.8.4.1 服务Services

###### 8.2.8.4.1.1 HNVM_vidInit HOD-SWAD-PHOENIX-NVM-00002

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-NVM-00002 |
| 原型 | `void HNVM_vidInit(void)` |
| 描述 | 读取并校验主区和备份区，建立 RAM 镜像。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 启动编排 |

###### 8.2.8.4.1.2 HNVM_vidMainFunction HOD-SWAD-PHOENIX-NVM-00003

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-NVM-00003 |
| 原型 | `void HNVM_vidMainFunction(void)` |
| 描述 | 5 ms 主函数：处理写入请求。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 任务调度 |

###### 8.2.8.4.1.3 HNVM_enuReadById HOD-SWAD-PHOENIX-NVM-00004

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-NVM-00004 |
| 原型 | `LBTY_tenuErrorStatus HNVM_enuReadById(u16 u16Id, u16 *u16Data)` |
| 描述 | 按字段编号读取数据。 |
| 参数 | `u16Id`：输入，条目或通道编号；`u16Data`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 报文信号与诊断数据、UDS 诊断服务 |

###### 8.2.8.4.1.4 HNVM_enuWriteById HOD-SWAD-PHOENIX-NVM-00005

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-NVM-00005 |
| 原型 | `LBTY_tenuErrorStatus HNVM_enuWriteById(u16 u16Id, u16 u16Data)` |
| 描述 | 按字段编号写入数据并请求存储。 |
| 参数 | `u16Id`：输入，条目或通道编号；`u16Data`：输入 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 报文信号与诊断数据、UDS 诊断服务 |

###### 8.2.8.4.1.5 HNVM_stdReadZone HOD-SWAD-PHOENIX-NVM-00006

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-NVM-00006 |
| 原型 | `LBTY_tenuErrorStatus HNVM_stdReadZone(HNVM_tenuZoneId enuZoneId)` |
| 描述 | 读取一个存储区。 |
| 参数 | `enuZoneId`：输入，条目或通道编号 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 报文信号与诊断数据 |

###### 8.2.8.4.1.6 HNVM_stdWriteZone HOD-SWAD-PHOENIX-NVM-00007

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-NVM-00007 |
| 原型 | `LBTY_tenuErrorStatus HNVM_stdWriteZone(HNVM_tenuZoneId enuZoneId)` |
| 描述 | 请求写入一个存储区。 |
| 参数 | `enuZoneId`：输入，条目或通道编号 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 报文信号与诊断数据 |

###### 8.2.8.4.1.7 HNVM_stdWriteDTC HOD-SWAD-PHOENIX-NVM-00008

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-NVM-00008 |
| 原型 | `LBTY_tenuErrorStatus HNVM_stdWriteDTC(void)` |
| 描述 | 请求保存 DTC 数据。 |
| 参数 | 无 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 通信诊断调度与休眠 |

###### 8.2.8.4.1.8 HNVM_enuGetEepErrtState HOD-SWAD-PHOENIX-NVM-00009

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-NVM-00009 |
| 原型 | `LBTY_tenuErrorStatus HNVM_enuGetEepErrtState(u8 u8Id, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回 EEPROM 校验故障状态（连续 3 次读取校验失败，或重新擦写后校验仍失败）。 |
| 参数 | `u8Id`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理、报文信号与诊断数据 |

###### 8.2.8.4.1.9 HNVM_enuIsWritePending HOD-SWAD-PHOENIX-NVM-00010

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-NVM-00010 |
| 原型 | `LBTY_tenuBoolean HNVM_enuIsWritePending(void)` |
| 描述 | 返回是否有未完成的写入。 |
| 参数 | 无 |
| 返回值 | `LBTY_TRUE` 成立，`LBTY_FALSE` 不成立 |
| 使用者 | 通信诊断调度与休眠 |

###### 8.2.8.4.1.10 DMEM_vidWriteEmulatedEepromScheduler HOD-SWAD-PHOENIX-NVM-00011

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-NVM-00011 |
| 原型 | `void DMEM_vidWriteEmulatedEepromScheduler(void)` |
| 描述 | 10 ms 主函数：循环记录的写入调度。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 任务调度 |

###### 8.2.8.4.1.11 DMEM_vidLowLevelDriver HOD-SWAD-PHOENIX-NVM-00012

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-NVM-00012 |
| 原型 | `void DMEM_vidLowLevelDriver(void)` |
| 描述 | 10 ms 主函数：执行一步擦除或编程。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 任务调度 |

#### 8.2.8.5 组件配置Component Configuration

- 存储字段表：字段编号、偏移、长度、默认值。
- 循环记录条数：主区、备份区各 32 条。
- NVM 写入寿命预算：应用参数每写 32 次擦除一次扇区；DTC 每次休眠最多写一次，加上清除 DTC 的次数。10 年内的擦除次数与芯片规定值的比较【TBD-待补充：芯片 DFlash 擦写寿命数值】。

### 8.2.9 COTS：编程请求 HOD-SWAD-PHOENIX-BRQ-00001

进入编程会话时累加重编程计数、写入重编程标志并复位，使引导程序接管。实现模块：`App_Boot`。

#### 8.2.9.1 复用方法Reusability Method

采用恒润科技引导程序配套的应用侧回调代码，按本项目地址修改标志和计数的存放位置。

#### 8.2.9.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-EEP-00001、HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-MCU-00001、HOD-SWAD-PHOENIX-IFC-00001

- 写入标志前刷新看门狗。
- 标志或计数写入失败时不复位，返回否定响应。

#### 8.2.9.3 使用的APIs Used APIs

##### 8.2.9.3.1 符号Symbols

重编程标志值 0xA5A5A5A5。

##### 8.2.9.3.2 类型Types

NA

##### 8.2.9.3.3 常量Constants

标志地址 0x100060F0，计数地址 0x100064F0。

##### 8.2.9.3.4 数据Data

NA

##### 8.2.9.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-BRQ-00002 | `Boot_ReprogramCallBack` | `void Boot_ReprogramCallBack()` | 写入重编程计数和标志并软件复位。 | UDS 诊断服务 |

#### 8.2.9.4 新建/修改APIs New/Modified APIs

##### 8.2.9.4.1 服务Services

NA，外购组件的接口不修改。

#### 8.2.9.5 组件配置Component Configuration

- 标志地址和计数地址与引导程序一致。

## 8.3 HAL (硬件抽象层) HAL (Hardware Abstraction Layer)

把 ECU 板级硬件（电压分压、NTC、按键电阻网络、左右 SWC 模块、感应电极、输出驱动）抽象为物理量和功能接口，屏蔽引脚和通道分配。

### 8.3.1 复用：电压监测 HOD-SWAD-PHOENIX-VLT-00001

换算和滤波 B1、LDO 输出和 C4 回采电压，按门限和持续时间判定欠压、过压、LDO 故障和 SWC 供电短路。实现模块：`HVLT`。

#### 8.3.1.1 复用方法Reusability Method

沿用平台电压监测模块，修改通道表和门限表，并增加过压的双时间判据和 LDO 门限条目，修改量不超过 30%。

#### 8.3.1.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001

- 判定只使用滤波值，持续时间以 5 ms 周期计数；量程外的 B1 按同一关系换算，结果饱和在 0～65535 mV。
- 欠压、过压恢复统一采用 9～16 V 持续 200 ms。

#### 8.3.1.3 使用的APIs Used APIs

##### 8.3.1.3.1 符号Symbols

电压通道编号、故障条目编号。

##### 8.3.1.3.2 类型Types

`LDEM_tenuDefectState` 故障状态。

##### 8.3.1.3.3 常量Constants

电压单位 mV。

##### 8.3.1.3.4 数据Data

NA

##### 8.3.1.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-VLT-00002 | `HVLT_vidInit` | `void HVLT_vidInit(void)` | 初始化滤波和故障状态。 | 启动编排 |
| HOD-SWAD-PHOENIX-VLT-00003 | `HVLT_vidRunnableUpdtUnfiltered` | `void HVLT_vidRunnableUpdtUnfiltered(void)` | 5 ms：读取 ADC 结果并换算电压。 | 任务调度 |
| HOD-SWAD-PHOENIX-VLT-00004 | `HVLT_vidRunnableUpdtFiltered` | `void HVLT_vidRunnableUpdtFiltered(void)` | 5 ms：滤波并更新故障状态。 | 任务调度 |
| HOD-SWAD-PHOENIX-VLT-00005 | `HVLT_enuGetPotFiltered` | `LBTY_tenuErrorStatus HVLT_enuGetPotFiltered(u8 u8EleCpy, u16 *u16Voltage)` | 返回滤波后的电压。 | 加热与分时复用、报文信号与诊断数据、SWC 开关通信与识别 |
| HOD-SWAD-PHOENIX-VLT-00006 | `HVLT_enuGetDefectState` | `LBTY_tenuErrorStatus HVLT_enuGetDefectState(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 返回指定电压故障状态。 | 故障管理、加热与分时复用、报文信号与诊断数据 |

#### 8.3.1.4 新建/修改APIs New/Modified APIs

##### 8.3.1.4.1 服务Services

无新建接口。修改只涉及配置和内部实现，接口原型保持不变。

#### 8.3.1.5 组件配置Component Configuration

- 欠压：6 V < B1 ≤ 8.5 V 持续 200 ms。
- 过压：16.5～18.5 V 持续 1300 ms，或 >18.5 V 持续 100 ms。
- 恢复：9～16 V 持续 200 ms。
- LDO：<4.8 V 欠压、>5.2 V 过压，均持续 200 ms；电压检测误差 ±0.3 V。
- C4 对地短路：≤0.5 V 持续 200 ms；>0.5 V 持续 200 ms 恢复。

### 8.3.2 复用：温度监测 HOD-SWAD-PHOENIX-TMP-00001

采样 MAT NTC 和 PCB 温度，查表换算、滤波，判定 NTC 开路和短路。实现模块：`HTEMP` `HTEMPRAG`。

#### 8.3.2.1 复用方法Reusability Method

沿用平台温度监测模块，修改通道表、NTC 查找表和门限。修改限于配置。

#### 8.3.2.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001

- 温度范围 -50～205 ℃，误差 ±1 ℃。
- 开路和短路用电压判定，不用换算后的温度判定。

#### 8.3.2.3 使用的APIs Used APIs

##### 8.3.2.3.1 符号Symbols

温度通道编号。

##### 8.3.2.3.2 类型Types

`LDEM_tenuDefectState`。

##### 8.3.2.3.3 常量Constants

NA

##### 8.3.2.3.4 数据Data

NA

##### 8.3.2.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-TMP-00002 | `HTEMP_vidInit` | `void HTEMP_vidInit(void)` | 初始化滤波和故障状态。 | 启动编排 |
| HOD-SWAD-PHOENIX-TMP-00003 | `HTEMP_vidRunnableUpdtUnfiltered` | `void HTEMP_vidRunnableUpdtUnfiltered(void)` | 10 ms：读取 ADC 结果并换算温度。 | 任务调度 |
| HOD-SWAD-PHOENIX-TMP-00004 | `HTEMP_vidRunnableUpdtFiltered` | `void HTEMP_vidRunnableUpdtFiltered(void)` | 20 ms：温度滤波。 | 任务调度 |
| HOD-SWAD-PHOENIX-TMP-00005 | `HTEMP_enuGetTempFiltered` | `LBTY_tenuErrorStatus HTEMP_enuGetTempFiltered(u8 u8EleCpy, u16 *u16Temperature)` | 返回滤波后的温度。 | 加热与分时复用、离手检测 |
| HOD-SWAD-PHOENIX-TMP-00006 | `HTEMP_enuGetNTCAdOCSCDefect` | `LBTY_tenuErrorStatus HTEMP_enuGetNTCAdOCSCDefect(u8 u8Id, LDEM_tenuDefectState *enuDefect)` | 返回 NTC 开路或短路故障状态。 | 加热与分时复用、故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-TMP-00007 | `HTEMPRAG_vidHandleTempRange` | `void HTEMPRAG_vidHandleTempRange(void)` | 5 ms：更新温度区间。 | 任务调度 |

#### 8.3.2.4 新建/修改APIs New/Modified APIs

##### 8.3.2.4.1 服务Services

无新建接口。修改只涉及配置和内部实现，接口原型保持不变。

#### 8.3.2.5 组件配置Component Configuration

- NTC 开路 ≥4.87 V，短路 ≤0.3 V，正常区间 [0.38 V, 4.87 V)，均持续 200 ms。
- NTC 特性：MAT NTC 使用 3 号曲线，R-T 查找表位于 `HTEMP_cfg.c`，分压电阻 10 kΩ。

### 8.3.3 SWC 开关通信与识别 HOD-SWAD-PHOENIX-SWC-00001

作为 UART 主节点调度左右 SWC 报文，解析按键状态并做单键、双键、三键识别，完成版本查询、阈值写入、背光和电源模式下发、SWC 供电控制以及 UART 和按键故障检测。实现模块：`HSWC`。

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
left to right direction
rectangle "SWC 开关通信与识别" as SWC #E2F0D9
rectangle "任务调度" as OS
rectangle "UART 驱动" as UART
rectangle "中断管理" as ISR
rectangle "应用报文刷新与端到端保护" as E2E
rectangle "报文信号与诊断数据" as MSG
rectangle "故障管理" as FLT
rectangle "CAN 通信协议栈" as COM
rectangle "电压监测" as VLT
rectangle "物理按键监测" as KEY
rectangle "数字输出" as DIO
rectangle "接口门面与协议栈集成" as IFC
rectangle "公共基础库" as LIB
OS --> SWC
UART <--> SWC
ISR --> SWC
E2E --> SWC
MSG --> SWC
FLT --> SWC
SWC --> COM
SWC --> VLT
SWC --> KEY
SWC --> DIO
SWC --> IFC
SWC --> LIB
@enduml
```

#### 8.3.3.1 资源约束Resources Constraints

- 左 SWC 使用 UART1（PB6/PB7），右 SWC 使用 UART0（PB14/PB15），各有深度 30 字节的接收队列。
- SWC 供电输出 PA11（C4）。

#### 8.3.3.2 外部接口（依赖关系）External Interfaces (Dependencies)

依赖：HOD-SWAD-PHOENIX-UART-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001

| 提供组件 | 使用的接口 | 访问方式 |
|---|---|---|
| CAN 通信协议栈 | `Com_ReceiveSignal` | 接口门面回调 |
| 电压监测 | `HVLT_enuGetPotFiltered` | 经接口门面 |
| 物理按键监测 | `HKEY_u8GetKeyState` | 经接口门面 |
| 数字输出 | `DDIO_enuSetPin`、`DDIO_enuRstPin` | 经接口门面 |
| UART 驱动 | `DUART_vidUartInit`、`DUART_u32WriteByte`、`DUART_u32WriteData` | 直接调用 |
| 接口门面与协议栈集成 | 门面头文件和回调 | 直接调用 |
| 公共基础库 | 公共类型和算法函数 | 直接调用 |

#### 8.3.3.3 设计约束Design Constraints

- 帧头只由本组件发送，同一通道上一帧应答结束或超时后才发送下一帧。
- 只有 PID、校验和、结束字节都正确的帧才更新按键数据。
- 左开关全部按键（含中央键）以 C1 连续 40 ms 处于闭合区间为前提，右开关全部按键以 SWCRI_ADPhySts=0x1 为前提；按键信号为 Reserved（0x2）时保持上一状态，为 Stuck（0x3）时输出 0x0。
- 组合键按 SRS 4.7.3 的规则表判定，表外组合输出未按下。
- 初始化完成且 B1 无故障后才使能 C4；电源管理和故障管理的禁能请求优先。

#### 8.3.3.4 组件API Component APIs

##### 8.3.3.4.1 服务Services

###### 8.3.3.4.1.1 HSWC_vidHodSwcRxMainFun HOD-SWAD-PHOENIX-SWC-00002

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-SWC-00002 |
| 原型 | `void HSWC_vidHodSwcRxMainFun(void)` |
| 描述 | 1 ms 主函数：处理接收队列，校验并解析应答帧。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 任务调度 |

###### 8.3.3.4.1.2 HSWC_vidHodSwcComMainFun HOD-SWAD-PHOENIX-SWC-00003

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-SWC-00003 |
| 原型 | `void HSWC_vidHodSwcComMainFun(void)` |
| 描述 | 5 ms 主函数：报文调度、版本和阈值流程、供电控制、按键识别和故障判定。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 任务调度 |

###### 8.3.3.4.1.3 HSWC_vidUARTIRQHandler HOD-SWAD-PHOENIX-SWC-00004

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-SWC-00004 |
| 原型 | `void HSWC_vidUARTIRQHandler(enuUARTIDN enuUART_ID, u8 u8data)` |
| 描述 | UART 接收中断回调：字节入队。 |
| 参数 | `enuUART_ID`：输入，条目或通道编号；`u8data`：输入 |
| 返回值 | 无 |
| 使用者 | UART 驱动、中断管理 |

###### 8.3.3.4.1.4 HSWC_vidUARTLineStatusErrorIRQHandler HOD-SWAD-PHOENIX-SWC-00005

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-SWC-00005 |
| 原型 | `void HSWC_vidUARTLineStatusErrorIRQHandler(enuUARTIDN enuUART_ID, u32 u32Status)` |
| 描述 | UART 线路错误中断回调：记录溢出、奇偶、帧和 FIFO 错误。 |
| 参数 | `enuUART_ID`：输入，条目或通道编号；`u32Status`：输入 |
| 返回值 | 无 |
| 使用者 | UART 驱动、中断管理 |

###### 8.3.3.4.1.5 HSWC_enuGetReceiveSignalVal HOD-SWAD-PHOENIX-SWC-00006

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-SWC-00006 |
| 原型 | `LBTY_tenuErrorStatus HSWC_enuGetReceiveSignalVal(tenuSWC enuSwcSelect, u8 u8SignalId, u8 *pu8Data)` |
| 描述 | 读取左或右开关的接收信号。 |
| 参数 | `enuSwcSelect`：输入；`u8SignalId`：输入，条目或通道编号；`pu8Data`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 应用报文刷新与端到端保护、报文信号与诊断数据 |

###### 8.3.3.4.1.6 HSWC_enuSetSignalVal HOD-SWAD-PHOENIX-SWC-00007

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-SWC-00007 |
| 原型 | `LBTY_tenuErrorStatus HSWC_enuSetSignalVal(tenuSWC enuSwcSelect, u8 u8SignalId, u8 u8SetVal)` |
| 描述 | 设置下发信号（背光、PowerSts）。 |
| 参数 | `enuSwcSelect`：输入；`u8SignalId`：输入，条目或通道编号；`u8SetVal`：输入 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理、报文信号与诊断数据 |

###### 8.3.3.4.1.7 HSWC_enuGetSwcLeftComErrSts HOD-SWAD-PHOENIX-SWC-00008

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-SWC-00008 |
| 原型 | `LBTY_tenuErrorStatus HSWC_enuGetSwcLeftComErrSts(u8 u8Id, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回左 SWC 指定通信错误状态。 |
| 参数 | `u8Id`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 报文信号与诊断数据 |

###### 8.3.3.4.1.8 HSWC_enuGetSwcRightComErrSts HOD-SWAD-PHOENIX-SWC-00009

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-SWC-00009 |
| 原型 | `LBTY_tenuErrorStatus HSWC_enuGetSwcRightComErrSts(u8 u8Id, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回右 SWC 指定通信错误状态。 |
| 参数 | `u8Id`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 报文信号与诊断数据 |

###### 8.3.3.4.1.9 HSWC_enuGetSwcStuckSts HOD-SWAD-PHOENIX-SWC-00010

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-SWC-00010 |
| 原型 | `LBTY_tenuErrorStatus HSWC_enuGetSwcStuckSts(u8 u8Id, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回按键卡滞状态。 |
| 参数 | `u8Id`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 应用报文刷新与端到端保护、故障管理 |

###### 8.3.3.4.1.10 HSWC_enuGetRightPhyButtonSts HOD-SWAD-PHOENIX-SWC-00011

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-SWC-00011 |
| 原型 | `LBTY_tenuErrorStatus HSWC_enuGetRightPhyButtonSts(u8 u8Id, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回右开关物理通道故障状态。 |
| 参数 | `u8Id`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理、报文信号与诊断数据 |

###### 8.3.3.4.1.11 HSWC_u8GetC4IGStatus HOD-SWAD-PHOENIX-SWC-00012

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-SWC-00012 |
| 原型 | `u8 HSWC_u8GetC4IGStatus(void)` |
| 描述 | 返回 C4 供电状态。 |
| 参数 | 无 |
| 返回值 | `u8`，取值见描述 |
| 使用者 | 故障管理、报文信号与诊断数据 |

#### 8.3.3.5 组件配置Component Configuration

- 19200 bit/s、8 数据位、1 停止位、奇校验；帧长 12 字节。
- 0x10、0x11、0x20、0x21 周期 20 ms；0x1A、0x2A、0x1E、0x2E 各发 3 帧。
- 从节点应答超时 28 ms；通信错误连续 3 帧确认；按键卡滞 30 s。
- 故障恢复条件见故障管理组件；0x11 超时或校验和错误时丢弃该帧。
- 0x1E 阈值 {39,51,45,60,40,51,54,52}，0x2E 阈值 {54,51,87,0,40,51,39,52}。
- C4 关断：B1 ≤6 V 或 ≥18 V 持续 1 s；恢复：9～16 V 持续 200 ms。
- 背光请求无效（101～127）或 0x173 超时时下发 0。

### 8.3.4 物理按键监测 HOD-SWAD-PHOENIX-KEY-00001

采样 C1 电压并判定闭合、断开、对地短路、对电源短路或开路和区间外状态，检测硬线故障和长时间闭合。实现模块：`HKEY`。

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
left to right direction
rectangle "物理按键监测" as KEY #E2F0D9
rectangle "任务调度" as OS
rectangle "SWC 开关通信与识别" as SWC
rectangle "应用报文刷新与端到端保护" as E2E
rectangle "故障管理" as FLT
rectangle "报文信号与诊断数据" as MSG
rectangle "ADC 驱动" as ADC
rectangle "接口门面与协议栈集成" as IFC
OS --> KEY
SWC --> KEY
E2E --> KEY
FLT --> KEY
MSG --> KEY
KEY --> ADC
KEY --> IFC
@enduml
```

#### 8.3.4.1 资源约束Resources Constraints

- ADC 通道 PB2（C1）。

#### 8.3.4.2 外部接口（依赖关系）External Interfaces (Dependencies)

依赖：HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-IFC-00001

| 提供组件 | 使用的接口 | 访问方式 |
|---|---|---|
| ADC 驱动 | `DADC_enuGetAdSingle` | 直接调用 |
| 接口门面与协议栈集成 | 门面头文件和回调 | 直接调用 |

#### 8.3.4.3 设计约束Design Constraints

- 闭合确认时间 40 ms；硬线故障确认时间 150 ms；长时间闭合 30 s±3 s。
- 硬线故障恢复：C1 处于正常区间，20 ms 周期连续 10 次；长时间闭合恢复：10 ms 周期连续 3 次。

#### 8.3.4.4 组件API Component APIs

##### 8.3.4.4.1 服务Services

###### 8.3.4.4.1.1 HKEY_vidKeyMainFunction HOD-SWAD-PHOENIX-KEY-00002

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-KEY-00002 |
| 原型 | `void HKEY_vidKeyMainFunction(void)` |
| 描述 | 10 ms 主函数：采样、去抖和故障判定。 |
| 参数 | 无 |
| 返回值 | 无 |
| 使用者 | 任务调度 |

###### 8.3.4.4.1.2 HKEY_u8GetKeyState HOD-SWAD-PHOENIX-KEY-00003

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-KEY-00003 |
| 原型 | `u8 HKEY_u8GetKeyState(void)` |
| 描述 | 返回物理按键状态。 |
| 参数 | 无 |
| 返回值 | `u8`，取值见描述 |
| 使用者 | SWC 开关通信与识别、应用报文刷新与端到端保护 |

###### 8.3.4.4.1.3 HKEY_GetKeyErrState HOD-SWAD-PHOENIX-KEY-00004

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-KEY-00004 |
| 原型 | `LBTY_tenuErrorStatus HKEY_GetKeyErrState(uint8 u8KeyID, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回指定按键故障状态。 |
| 参数 | `u8KeyID`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 故障管理、报文信号与诊断数据 |

###### 8.3.4.4.1.4 HSWC_enuGetC1ADkeyErrSts HOD-SWAD-PHOENIX-KEY-00005

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-KEY-00005 |
| 原型 | `LBTY_tenuErrorStatus HSWC_enuGetC1ADkeyErrSts(u8 u8Id, LDEM_tenuDefectState *penuDefect)` |
| 描述 | 返回 C1 按键电路故障状态。 |
| 参数 | `u8Id`：输入，条目或通道编号；`penuDefect`：输出，保存结果 |
| 返回值 | `LBTY_OK` 成功，`LBTY_NOK` 失败 |
| 使用者 | 报文信号与诊断数据 |

#### 8.3.4.5 组件配置Component Configuration

- 闭合 2.1±0.3 V；断开 3.63±0.3 V；对地短路 1.1±0.3 V；对电源短路或开路 5±0.3 V。

### 8.3.5 COTS：感应触摸库 HOD-SWAD-PHOENIX-TCH-00001

芯片厂商提供的触摸感应库，配置 TOUCH 通道、启动转换并返回感应原始值。实现模块：`HTOUCH`。

#### 8.3.5.1 复用方法Reusability Method

采用芯片厂商提供的触摸库（目标文件和头文件），不修改。

#### 8.3.5.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-SDK-00001

- 加热输出打开时不得启动转换。
- 转换结果在下一个 1 ms 周期读取。

#### 8.3.5.3 使用的APIs Used APIs

##### 8.3.5.3.1 符号Symbols

感应通道编号。

##### 8.3.5.3.2 类型Types

触摸配置结构体。

##### 8.3.5.3.3 常量Constants

NA

##### 8.3.5.3.4 数据Data

NA

##### 8.3.5.3.5 服务Services

触摸库初始化、启动转换和读取结果函数，只由离手检测组件调用。

#### 8.3.5.4 新建/修改APIs New/Modified APIs

##### 8.3.5.4.1 服务Services

NA，外购组件的接口不修改。

#### 8.3.5.5 组件配置Component Configuration

- 启用感应正向、反向和参考通道，扫描参数由离手检测组件给出。
- I/Q 数据格式：【TBD-待补充：MCU TOUCH 方案的 I/Q 数据格式和量程】。

### 8.3.6 复用：数字输出 HOD-SWAD-PHOENIX-DIO-00001

按信号名提供加热驱动、SWC 供电、LDO 使能等输出控制和回读。实现模块：`HDIO`。

#### 8.3.6.1 复用方法Reusability Method

沿用平台数字输出模块，修改信号与引脚映射表。

#### 8.3.6.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-PORT-00001

- 上电默认值：加热、SWC 供电关闭，5V_EN 为低（LDO 输出保持）。
- 回读接口返回引脚实际电平，加热禁能期间由加热与分时复用组件周期调用。

#### 8.3.6.3 使用的APIs Used APIs

##### 8.3.6.3.1 符号Symbols

输出信号宏，如 `MCU_HS_PWM_High`、`MCU_LS_PWM_Low_GetPinVal`。

##### 8.3.6.3.2 类型Types

NA

##### 8.3.6.3.3 常量Constants

NA

##### 8.3.6.3.4 数据Data

NA

##### 8.3.6.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-DIO-00002 | `DDIO_enuSetPin` | `LBTY_tenuErrorStatus DDIO_enuSetPin(u8 u8PinCpy)` | 置高一个输出信号。 | 加热与分时复用、SWC 开关通信与识别、故障管理 |
| HOD-SWAD-PHOENIX-DIO-00003 | `DDIO_enuRstPin` | `LBTY_tenuErrorStatus DDIO_enuRstPin(u8 u8PinCpy)` | 置低一个输出信号。 | 加热与分时复用、SWC 开关通信与识别、故障管理 |

#### 8.3.6.4 新建/修改APIs New/Modified APIs

##### 8.3.6.4.1 服务Services

无新建接口。修改只涉及配置和内部实现，接口原型保持不变。

#### 8.3.6.5 组件配置Component Configuration

- 信号与引脚映射，见 3.5。

## 8.4 MCAL (微控制器抽象层) MCAL (Microcontroller Abstraction Layer)

封装 MCU 片上外设，向上提供与芯片寄存器无关的驱动接口。

### 8.4.1 复用：ADC 驱动 HOD-SWAD-PHOENIX-ADC-00001

循环转换全部模拟通道，保存最新结果，监控转换时间和 1 V 参考电压。实现模块：`Adc`。

#### 8.4.1.1 复用方法Reusability Method

沿用平台 ADC 驱动，修改通道表。

#### 8.4.1.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001

- 5 ms 完成一轮全部通道转换。
- 转换时间 ≥2 ms 或参考电压偏离 1 V±3% 连续 3 次，报告 ADC 故障；运行期周期执行 ADC 自检，200 ms 内 3 次异常时报告 ADC 模块故障。

#### 8.4.1.3 使用的APIs Used APIs

##### 8.4.1.3.1 符号Symbols

逻辑通道编号。

##### 8.4.1.3.2 类型Types

NA

##### 8.4.1.3.3 常量Constants

NA

##### 8.4.1.3.4 数据Data

转换结果缓存，只读。

##### 8.4.1.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-ADC-00002 | `DADC_enuInit` | `LBTY_tenuErrorStatus DADC_enuInit(void)` | 初始化 ADC 并校准。 | 启动编排 |
| HOD-SWAD-PHOENIX-ADC-00003 | `DADC_vidMainFunction` | `void DADC_vidMainFunction(void)` | 5 ms：启动一轮转换并检查转换时间。 | 任务调度 |
| HOD-SWAD-PHOENIX-ADC-00004 | `DADC_enuGetAdSingle` | `LBTY_tenuErrorStatus DADC_enuGetAdSingle(u8 u8AdLogicChannelCpy, pu16 pu16AdConvResult)` | 返回一个通道的最新结果。 | 电压监测、温度监测、物理按键监测、离手检测 |
| HOD-SWAD-PHOENIX-ADC-00005 | `DADC_u8GetADCErrorState` | `u8 DADC_u8GetADCErrorState(void)` | 返回 ADC 模块故障状态。 | 故障管理 |
| HOD-SWAD-PHOENIX-ADC-00006 | `DADC_enuGetRegisterCheckErr` | `LBTY_tenuErrorStatus DADC_enuGetRegisterCheckErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 返回 ADC 寄存器回读检查结果。 | 故障管理 |

#### 8.4.1.4 新建/修改APIs New/Modified APIs

##### 8.4.1.4.1 服务Services

无新建接口。修改只涉及配置和内部实现，接口原型保持不变。

#### 8.4.1.5 组件配置Component Configuration

- 通道：B1、LDO 输出、MAT NTC、PCB 温度、C1、C4 回采、加热电流、参考电压。

### 8.4.2 COTS：CAN 控制器驱动 HOD-SWAD-PHOENIX-CAN-00001

芯片厂商提供的 CAN FD 控制器驱动，完成控制器模式切换、发送和接收中断处理。实现模块：`Can`。

#### 8.4.2.1 复用方法Reusability Method

采用芯片厂商 MCAL CAN 驱动，不修改代码，只维护配置。

#### 8.4.2.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001、HOD-SWAD-PHOENIX-LIB-00001

- 驱动接口符合 AUTOSAR 4.2.2 CAN 驱动接口，供 CanIf 调用。

#### 8.4.2.3 使用的APIs Used APIs

##### 8.4.2.3.1 符号Symbols

硬件对象句柄。

##### 8.4.2.3.2 类型Types

`Can_PduType`、`Can_ControllerStateType`。

##### 8.4.2.3.3 常量Constants

NA

##### 8.4.2.3.4 数据Data

NA

##### 8.4.2.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-CAN-00002 | `Can_Init` | `void Can_Init(const Can_ConfigType *Config)` | 初始化控制器。 | 启动编排 |
| HOD-SWAD-PHOENIX-CAN-00003 | `Can_Write` | `Std_ReturnType Can_Write(Can_HwHandleType Hth, const Can_PduType *PduInfo)` | 请求发送一个 PDU。 | CAN 通信协议栈 |
| HOD-SWAD-PHOENIX-CAN-00004 | `Can_SetControllerMode` | `Std_ReturnType Can_SetControllerMode(uint8 Controller, Can_ControllerStateType Transition)` | 切换控制器模式。 | CAN 通信协议栈 |
| HOD-SWAD-PHOENIX-CAN-00005 | `Can_MainFunction_Mode` | `void Can_MainFunction_Mode(void)` | 控制器模式轮询。 | CAN 通信协议栈 |

#### 8.4.2.4 新建/修改APIs New/Modified APIs

##### 8.4.2.4.1 服务Services

NA，外购组件的接口不修改。

#### 8.4.2.5 组件配置Component Configuration

- CAN FD，仲裁段 500 kbit/s，数据段 2 Mbit/s，采样点 80%，使能 BRS，14 个报文缓冲区。
- 收发和总线关断采用中断方式。

### 8.4.3 复用：DFlash 驱动 HOD-SWAD-PHOENIX-EEP-00001

提供 DFlash 的读、编程和扇区擦除，并读取硬件信息。实现模块：`Eep`。

#### 8.4.3.1 复用方法Reusability Method

沿用平台存储驱动，修改地址表，增加写后回读比较。

#### 8.4.3.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-LIB-00001

- 编程粒度 8 字节，擦除粒度 1 KB。
- 擦除和编程后回读比较，不一致时返回错误，由上层重新擦写；共享扇区写入时先读出、修改、擦除再写回。
- 擦除和编程期间不访问同一存储块。

#### 8.4.3.3 使用的APIs Used APIs

##### 8.4.3.3.1 符号Symbols

NA

##### 8.4.3.3.2 类型Types

NA

##### 8.4.3.3.3 常量Constants

扇区大小 1 KB。

##### 8.4.3.3.4 数据Data

NA

##### 8.4.3.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-EEP-00002 | `Eep_Init` | `void Eep_Init(void)` | 初始化 Flash 控制器。 | 启动编排 |
| HOD-SWAD-PHOENIX-EEP-00003 | `Eep_Read` | `Std_ReturnType Eep_Read(uint32 TargetAddress, uint8 *SourceAddress, uint32 Length)` | 读取数据。 | 非易失存储、诊断事件管理、编程请求 |
| HOD-SWAD-PHOENIX-EEP-00004 | `Eep_Write` | `Std_ReturnType Eep_Write(uint32 TargetAddress, uint8 *SourceAddress, uint32 Length)` | 编程并回读校验。 | 非易失存储、诊断事件管理、编程请求 |
| HOD-SWAD-PHOENIX-EEP-00005 | `Eep_EraseSector` | `Std_ReturnType Eep_EraseSector(uint32 TargetAddress)` | 擦除一个扇区并校验。 | 非易失存储、编程请求 |
| HOD-SWAD-PHOENIX-EEP-00006 | `Eep_EraseDtc` | `Std_ReturnType Eep_EraseDtc(void)` | 擦除 DTC 存储区并校验。 | 诊断事件管理 |
| HOD-SWAD-PHOENIX-EEP-00007 | `Eep_ReadHwVer` | `Std_ReturnType Eep_ReadHwVer(typEcuHwNumber_F110 *SourceAddress)` | 读取硬件号。 | 报文信号与诊断数据 |

#### 8.4.3.4 新建/修改APIs New/Modified APIs

##### 8.4.3.4.1 服务Services

无新建接口。修改只涉及配置和内部实现，接口原型保持不变。

#### 8.4.3.5 组件配置Component Configuration

- 可写地址范围：0x10004000～0x10007FFF。

### 8.4.4 复用：中断管理 HOD-SWAD-PHOENIX-ISR-00001

配置中断优先级和使能，把中断向量分配到各驱动处理函数，并提供 HardFault 和 NMI 的异常入口。实现模块：`ISR`。

#### 8.4.4.1 复用方法Reusability Method

沿用平台中断管理模块，修改中断配置表。

#### 8.4.4.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001

- 中断处理只做数据搬移、置标志和计数；低边过流中断另外直接关断加热输出。
- 只使能 7.1.1 所列的中断，WDOG、DMA、LPTMR、MFT、CMU、FHU、TOUCH 中断保持禁用。
- HardFault 和 NMI 入口调用 MCU 安全机制的统一处理函数：关断加热高边和低边、记录复位原因、复位 MCU。

#### 8.4.4.3 使用的APIs Used APIs

##### 8.4.4.3.1 符号Symbols

NA

##### 8.4.4.3.2 类型Types

NA

##### 8.4.4.3.3 常量Constants

NA

##### 8.4.4.3.4 数据Data

NA

##### 8.4.4.3.5 服务Services

中断配置在初始化时执行一次。异常入口由内核向量表调用，不供其他组件调用。

#### 8.4.4.4 新建/修改APIs New/Modified APIs

##### 8.4.4.4.1 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-ISR-00002 | `HardFault_Handler` | `void HardFault_Handler(void)` | HardFault 异常入口，调用统一处理函数。 | 内核向量表 |
| HOD-SWAD-PHOENIX-ISR-00003 | `NMI_Handler` | `void NMI_Handler(void)` | NMI 异常入口，处理 FHU 的 NMI 反应。 | 内核向量表 |

#### 8.4.4.5 组件配置Component Configuration

- 中断源、优先级和使能状态，见 7.1.1。

### 8.4.5 复用：时钟、复位与时基 HOD-SWAD-PHOENIX-MCU-00001

提供系统时钟、1 ms 时基、软件复位、复位原因和临界区接口。实现模块：`Mcu` `Gpt`。

#### 8.4.5.1 复用方法Reusability Method

沿用平台 MCU 驱动，修改时钟参数。

#### 8.4.5.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001

- 时钟监控在 PLL 锁定后使能，频率超出 ±5% 判为异常，200 ms 内累计 3 次时复位 MCU。
- 低电压检测复位（≤2.4 V，误差 ±3%）保持使能，电压恢复后重新初始化，复位原因可读。

#### 8.4.5.3 使用的APIs Used APIs

##### 8.4.5.3.1 符号Symbols

NA

##### 8.4.5.3.2 类型Types

NA

##### 8.4.5.3.3 常量Constants

系统时钟 80 MHz。

##### 8.4.5.3.4 数据Data

NA

##### 8.4.5.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-MCU-00002 | `DMCU_enuReset` | `void DMCU_enuReset(void)` | 软件复位 MCU。 | 编程请求、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-MCU-00003 | `DMCU_enuSysTickInit` | `void DMCU_enuSysTickInit(void)` | 启动 1 ms 时基。 | 任务调度 |
| HOD-SWAD-PHOENIX-MCU-00004 | `DMCU_vidEnterCriticalZone` | `void DMCU_vidEnterCriticalZone(void)` | 进入临界区。 | 任务调度 及各组件 |
| HOD-SWAD-PHOENIX-MCU-00005 | `DMCU_vidExitCriticalZone` | `void DMCU_vidExitCriticalZone(void)` | 退出临界区。 | 任务调度 及各组件 |

#### 8.4.5.4 新建/修改APIs New/Modified APIs

##### 8.4.5.4.1 服务Services

无新建接口。修改只涉及配置和内部实现，接口原型保持不变。

#### 8.4.5.5 组件配置Component Configuration

- 外部晶振 16 MHz，PLL 输出 80 MHz；时基中断 1 ms。

### 8.4.6 复用：MCU 安全机制 HOD-SWAD-PHOENIX-MFS-00001

执行启动自检和运行期自检，配置故障汇集单元和 MPU，汇总 CPU、时钟、存储器和寄存器故障，处理内核硬件异常，提供安全复位。实现模块：`MFS`。

#### 8.4.6.1 复用方法Reusability Method

沿用平台安全机制模块，接入芯片安全库，按 200 ms 统计窗口拆分运行期自检步骤，并增加 MPU 分区、寄存器写锁定自检、Flash 完整性检查和内核异常处理。修改量不超过 30%。

#### 8.4.6.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-SAF-00001、HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001

- 启动自检包括内核自检和 SRAM 写入—回读测试，SRAM 测试连续 3 次错误时判定失败；启动自检失败时复位 MCU 重试。
- 启动时先读取 FHU 故障状态和复位原因，再使能安全机制和检查初始化状态，最后才允许启动安全相关功能。
- 运行期自检由故障管理任务每 10 ms 推进一步，200 ms 内完成一轮。
- 单步自检不超过 1 ms，内核自检期间关闭中断的时间不超过 100 us。
- 安全数据区由 MPU 保护：调度 QM 组件前设为只读，返回后恢复。MPU 在启动安全相关功能前使能，越权访问按内核硬件异常处理；上电自检结束后恢复运行期 MPU 配置。
- 安全相关外设配置寄存器在初始化后写锁定，上电时自检一次写锁定，连续 3 次使能失败时上报故障；运行期周期计算 CRC，不一致时重新配置。
- 写入值与回读值不一致时重新写入，200 ms 内累计 3 次时上报故障。
- FHU 的安全相关故障通道全部使能，反应配置为 NMI 或芯片复位，不使能 FHU 中断；其余通道状态在运行期自检中读取。
- PFlash 和 SRAM 使能 ECC：SRAM 2 bit 错误立即复位；Flash 2 bit 错误 200 ms 内 3 次后复位；1 bit 错误由 ERM 计数，超过阈值时上报。DFlash 按芯片能力使能 ECC/EDC。
- 不关闭芯片默认使能的安全机制，发布软件禁用调试模式。

#### 8.4.6.3 使用的APIs Used APIs

##### 8.4.6.3.1 符号Symbols

复位标志读取宏 `DMFS_Get*RstFlag`。

##### 8.4.6.3.2 类型Types

NA

##### 8.4.6.3.3 常量Constants

统计窗口 200 ms。

##### 8.4.6.3.4 数据Data

复位原因标志和看门狗诊断进行中状态，位于非初始化 RAM，带反码校验，只读。

##### 8.4.6.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-MFS-00002 | `DMFS_vidStartupTest` | `void DMFS_vidStartupTest(void)` | 启动自检：内核、SRAM 测试、ECC 使能和 Flash 完整性检查。 | 主函数 |
| HOD-SWAD-PHOENIX-MFS-00003 | `DMFS_vidScmCheck` | `void DMFS_vidScmCheck(void)` | 检查系统上下文：CMU、AXBS、PLL、Flash 配置和 FHU 通道使能。 | 主函数 |
| HOD-SWAD-PHOENIX-MFS-00004 | `DMFS_vidInit` | `void DMFS_vidInit(void)` | 配置故障汇集单元和运行期自检，写锁定安全寄存器并自检。 | 启动编排 |
| HOD-SWAD-PHOENIX-MFS-00005 | `DMFS_vidhandleOperation` | `void DMFS_vidhandleOperation(void)` | 推进一步运行期自检。 | 故障管理 |
| HOD-SWAD-PHOENIX-MFS-00006 | `DMFS_enuGetCPUErr` | `LBTY_tenuErrorStatus DMFS_enuGetCPUErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 返回 CPU 故障状态。 | 故障管理、报文信号与诊断数据 |
| HOD-SWAD-PHOENIX-MFS-00007 | `DMFS_vidCheckStackOverFlowErr` | `LBTY_tenuErrorStatus DMFS_vidCheckStackOverFlowErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 返回堆栈上溢和下溢检查结果。 | 故障管理 |
| HOD-SWAD-PHOENIX-MFS-00008 | `DMFS_vidSystemReset` | `void DMFS_vidSystemReset(void)` | 安全复位。 | 主函数、启动编排、任务存活监控 |

#### 8.4.6.4 新建/修改APIs New/Modified APIs

##### 8.4.6.4.1 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-MFS-00010 | `DMFS_vidMpuSetPartition` | `void DMFS_vidMpuSetPartition(u8 u8Partition)` | 使能 MPU 并切换到 ASIL B 或 QM 分区的访问权限。 | 启动编排、任务调度 |
| HOD-SWAD-PHOENIX-MFS-00011 | `DMFS_vidCoreExceptionHandler` | `void DMFS_vidCoreExceptionHandler(void)` | HardFault 和 NMI 统一处理：关断加热高边和低边，保存复位原因，复位 MCU。 | 中断管理 |
| HOD-SWAD-PHOENIX-MFS-00012 | `DMFS_enuGetRegLockErr` | `LBTY_tenuErrorStatus DMFS_enuGetRegLockErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 返回安全寄存器写锁定和回读故障状态。 | 故障管理 |
| HOD-SWAD-PHOENIX-MFS-00013 | `DMFS_enuGetFlashIntegrityErr` | `LBTY_tenuErrorStatus DMFS_enuGetFlashIntegrityErr(u8 u8IdCpy, LDEM_tenuDefectState *enuDefect)` | 返回启动 Flash 完整性检查结果。 | 启动编排、故障管理 |

以上接口的参数和返回值待详细设计细化。其余接口原型保持不变。

#### 8.4.6.5 组件配置Component Configuration

- 200 ms 窗口内的确认次数：TOUCH 1 次，ADC 3 次，外部晶振时钟 3 次，PLL 3 次，Flash 多位 ECC 3 次，寄存器回读 3 次，内核自检 1 次。
- MPU 分区：ASIL B 数据区和堆栈、QM 数据区、代码区（只读执行）、安全相关外设寄存器区，地址见 7.3.2。
- 启动 Flash 完整性检查：对应用程序代码区计算 CRC，与编译时写入的值比较。

### 8.4.7 复用：端口驱动 HOD-SWAD-PHOENIX-PORT-00001

配置引脚复用、方向、初值和中断，提供引脚读写，控制 CAN 收发器模式。实现模块：`Port`。

#### 8.4.7.1 复用方法Reusability Method

沿用平台端口驱动，修改引脚配置表。

#### 8.4.7.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001

- 引脚初值保证上电后加热和 SWC 供电关闭。
- 收发器正常模式：CAN_EN 高、CAN_STB 高；睡眠模式：CAN_EN 高、CAN_STB 低，收发器关断 INH。

#### 8.4.7.3 使用的APIs Used APIs

##### 8.4.7.3.1 符号Symbols

引脚编号。

##### 8.4.7.3.2 类型Types

`GPIO_LVL_t`。

##### 8.4.7.3.3 常量Constants

NA

##### 8.4.7.3.4 数据Data

NA

##### 8.4.7.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-PORT-00002 | `DPORT_enuInit` | `LBTY_tenuErrorStatus DPORT_enuInit(void)` | 按配置表初始化全部引脚。 | 启动编排 |
| HOD-SWAD-PHOENIX-PORT-00003 | `DPORT_enuReadPin` | `GPIO_LVL_t DPORT_enuReadPin(u8 u8PinCpy)` | 读取引脚电平。 | 加热与分时复用、数字输出 |
| HOD-SWAD-PHOENIX-PORT-00004 | `DPORT_enuSetPin` | `LBTY_tenuErrorStatus DPORT_enuSetPin(u8 u8PinCpy)` | 置高引脚。 | 数字输出 |
| HOD-SWAD-PHOENIX-PORT-00005 | `DPORT_enuClearPin` | `LBTY_tenuErrorStatus DPORT_enuClearPin(u8 u8PinCpy)` | 置低引脚。 | 数字输出 |
| HOD-SWAD-PHOENIX-PORT-00006 | `DPORT_enuTogglePin` | `LBTY_tenuErrorStatus DPORT_enuTogglePin(u8 u8PinCpy)` | 翻转引脚。 | 数字输出、看门狗驱动 |
| HOD-SWAD-PHOENIX-PORT-00007 | `DPORT_vidSleepModeSet` | `void DPORT_vidSleepModeSet(u8 u8Status)` | 切换收发器正常或睡眠模式。 | 通信诊断调度与休眠 |

#### 8.4.7.4 新建/修改APIs New/Modified APIs

##### 8.4.7.4.1 服务Services

无新建接口。修改只涉及配置和内部实现，接口原型保持不变。

#### 8.4.7.5 组件配置Component Configuration

- 引脚配置表，见 3.5。

### 8.4.8 复用：UART 驱动 HOD-SWAD-PHOENIX-UART-00001

初始化两个 UART 通道，发送字节和数据块，在中断中上报接收字节和线路错误。实现模块：`UART`。

#### 8.4.8.1 复用方法Reusability Method

沿用平台 UART 驱动，修改通道和波特率配置。

#### 8.4.8.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001

- 接收采用中断方式，发送不等待超过一个字节时间。

#### 8.4.8.3 使用的APIs Used APIs

##### 8.4.8.3.1 符号Symbols

通道编号。

##### 8.4.8.3.2 类型Types

`enuUARTIDN`。

##### 8.4.8.3.3 常量Constants

NA

##### 8.4.8.3.4 数据Data

NA

##### 8.4.8.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-UART-00002 | `DUART_vidUartInit` | `void DUART_vidUartInit(void)` | 初始化两个通道。 | 启动编排、SWC 开关通信与识别 |
| HOD-SWAD-PHOENIX-UART-00003 | `DUART_u32WriteByte` | `u32 DUART_u32WriteByte(enuUARTIDN id, u8 u8Data)` | 发送一个字节。 | SWC 开关通信与识别 |
| HOD-SWAD-PHOENIX-UART-00004 | `DUART_u32WriteData` | `u32 DUART_u32WriteData(enuUARTIDN id, const u8 *pu8Data, u32 u32Len)` | 发送一段数据。 | SWC 开关通信与识别 |

#### 8.4.8.4 新建/修改APIs New/Modified APIs

##### 8.4.8.4.1 服务Services

无新建接口。修改只涉及配置和内部实现，接口原型保持不变。

#### 8.4.8.5 组件配置Component Configuration

- 两个通道均为 19200 bit/s、8 数据位、1 停止位、奇校验。

### 8.4.9 复用：看门狗驱动 HOD-SWAD-PHOENIX-WDG-00001

使能和刷新 MCU 内部看门狗，使能外部看门狗并输出喂狗翻转信号，执行看门狗潜伏故障诊断，提供看门狗复位判断。实现模块：`Wdg`。

#### 8.4.9.1 复用方法Reusability Method

沿用平台看门狗驱动，修改超时配置和刷新条件，增加潜伏故障诊断。

#### 8.4.9.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-SDK-00001、HOD-SWAD-PHOENIX-IFC-00001

- 内部看门狗在初始化早期使能，超时 400 ms，时钟使用独立的 128 kHz 低功耗振荡器，配置后锁定。
- 外部看门狗每 20 ms 翻转一次喂狗信号，超时 360 ms 时经 RESETB 复位 MCU；使能引脚 PA12 在使能后保持高电平。
- 内部看门狗每 100 ms 刷新一次，仅在任务存活监控允许时刷新。
- 冷启动时依次诊断内部和外部看门狗，诊断前把“诊断进行中”状态写入非初始化 RAM 区；发生预期复位后清除该状态，本次上电不重复诊断。
- 内部看门狗诊断时停止刷新内部看门狗、继续喂外部看门狗，400 ms±1% 内没有复位时复位看门狗模块并重新配置。
- 外部看门狗诊断时停止喂外部看门狗、继续刷新内部看门狗，360 ms 内没有复位时恢复喂狗并上报 HOD Watchdog 故障。
- 看门狗复位且没有“诊断进行中”状态时，按异常复位上报 HOD Watchdog 故障，不执行诊断。

#### 8.4.9.3 使用的APIs Used APIs

##### 8.4.9.3.1 符号Symbols

NA

##### 8.4.9.3.2 类型Types

NA

##### 8.4.9.3.3 常量Constants

NA

##### 8.4.9.3.4 数据Data

喂狗计数，只读。

##### 8.4.9.3.5 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-WDG-00002 | `DWDG_vidInit` | `void DWDG_vidInit(void)` | 配置并使能内部看门狗。 | 启动编排 |
| HOD-SWAD-PHOENIX-WDG-00003 | `DWDG_vidTrigger` | `void DWDG_vidTrigger(void)` | 20 ms：翻转外部看门狗信号，按条件刷新内部看门狗。 | 任务调度 |
| HOD-SWAD-PHOENIX-WDG-00004 | `DWDG_vidRefresh` | `void DWDG_vidRefresh(void)` | 刷新内部看门狗。 | 启动编排、任务存活监控 |
| HOD-SWAD-PHOENIX-WDG-00005 | `DWDG_vidExterWdgTrigger` | `void DWDG_vidExterWdgTrigger(void)` | 翻转一次外部看门狗喂狗信号。 | 启动编排、通信诊断调度与休眠 |
| HOD-SWAD-PHOENIX-WDG-00006 | `DWDG_vidReset` | `void DWDG_vidReset(void)` | 通过看门狗触发复位。 | 编程请求 |
| HOD-SWAD-PHOENIX-WDG-00007 | `DCFS_enuGetWdgErrDiag` | `LBTY_tenuErrorStatus DCFS_enuGetWdgErrDiag(u8 id, LDEM_tenuDefectState *pu8Value)` | 返回看门狗故障状态：外部看门狗潜伏故障或非预期的看门狗复位。 | 故障管理 |

#### 8.4.9.4 新建/修改APIs New/Modified APIs

##### 8.4.9.4.1 服务Services

| 接口ID | 接口名 | 原型 | 说明 | 使用者 |
|---|---|---|---|---|
| HOD-SWAD-PHOENIX-WDG-00009 | `DWDG_vidLatentFaultTest` | `void DWDG_vidLatentFaultTest(void)` | 按复位原因和诊断进行中状态，执行或跳过内部和外部看门狗潜伏故障诊断，参数和返回值待详细设计细化。 | 启动编排 |

其余接口原型保持不变。

#### 8.4.9.5 组件配置Component Configuration

- 内部看门狗：时钟 LPO 128 kHz，超时 400 ms，窗口关闭，超时动作为复位。
- 外部看门狗：喂狗周期 20 ms，使能引脚 PA12，喂狗引脚 PB5。

## 8.5 CHIP (芯片支持层) CHIP (Chip Support Layer)

芯片厂商提供的外设驱动库和功能安全库，只由微控制器抽象层、启动代码、感应库和引导程序使用。

### 8.5.1 COTS：芯片外设驱动库 HOD-SWAD-PHOENIX-SDK-00001

芯片厂商提供的外设驱动、寄存器定义和启动代码。实现模块：`CVM012x` `Hirain_Drv`。

#### 8.5.1.1 复用方法Reusability Method

采用芯片厂商 SDK，不修改源码；未使用的驱动不编入工程。

#### 8.5.1.2 设计约束Design Constraints

依赖：无

- 只能由微控制器抽象层、启动编排、感应库和引导程序调用。
- 驱动代码遵循安全手册给出的使用假设。

#### 8.5.1.3 使用的APIs Used APIs

##### 8.5.1.3.1 符号Symbols

寄存器和外设基地址定义。

##### 8.5.1.3.2 类型Types

各外设配置结构体。

##### 8.5.1.3.3 常量Constants

NA

##### 8.5.1.3.4 数据Data

NA

##### 8.5.1.3.5 服务Services

各外设驱动函数，由上层驱动组件封装后使用。

#### 8.5.1.4 新建/修改APIs New/Modified APIs

##### 8.5.1.4.1 服务Services

NA，外购组件的接口不修改。

#### 8.5.1.5 组件配置Component Configuration

- 启用的外设：ADC、时钟、CMU、FHU、EIM/ERM、FlexCAN、Flash、PINS、UART、WDG、MPU、CRC、PDB、LPTMR、TOUCH。

### 8.5.2 COTS：芯片功能安全库 HOD-SWAD-PHOENIX-SAF-00001

芯片厂商提供的内核自检（SCST）、存储器自检和安全监控库。实现模块：`SAF`。

#### 8.5.2.1 复用方法Reusability Method

采用芯片厂商功能安全库，不修改。

#### 8.5.2.2 设计约束Design Constraints

依赖：无

- 内核自检按测试项调用，由 MCU 安全机制组件安排调用次序和中断保护。
- 测试结果与库给定的期望签名比较。

#### 8.5.2.3 使用的APIs Used APIs

##### 8.5.2.3.1 符号Symbols

测试项编号。

##### 8.5.2.3.2 类型Types

NA

##### 8.5.2.3.3 常量Constants

NA

##### 8.5.2.3.4 数据Data

NA

##### 8.5.2.3.5 服务Services

内核自检、存储器自检和安全监控函数，由 MCU 安全机制组件调用。

#### 8.5.2.4 新建/修改APIs New/Modified APIs

##### 8.5.2.4.1 服务Services

NA，外购组件的接口不修改。

#### 8.5.2.5 组件配置Component Configuration

- 内核自检测试项、SRAM 自检范围、Flash 校验范围由 MCU 安全机制组件配置。

## 8.6 COMMON (横切层) COMMON (Cross-cutting Layer)

各层公用的接口门面、协议栈集成配置和基础库，不含业务逻辑。

### 8.6.1 接口门面与协议栈集成 HOD-SWAD-PHOENIX-IFC-00001

用门面头文件（`AFIC.h`、`HFIC.h`、`MFIC.h`、`SFIC.h`）集中映射跨组件访问，用回调和配置文件把协议栈、任务表和应用组件连接起来。实现模块：`Interface` `Callout` `Config`。

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
left to right direction
rectangle "接口门面与协议栈集成" as IFC #E2F0D9
rectangle "UDS 诊断服务" as DCM
DCM --> IFC
@enduml
```

#### 8.6.1.1 资源约束Resources Constraints

- 门面为宏映射，不占用 RAM；协议栈配置数据位于 Flash。

#### 8.6.1.2 外部接口（依赖关系）External Interfaces (Dependencies)

依赖：无

#### 8.6.1.3 设计约束Design Constraints

- 同层组件之间、下层向上层的通知，只能通过门面或本组件的回调访问。
- 门面只做名称映射，不加入判断和计算。
- 协议栈配置由配置工具生成，不手工修改生成文件。

#### 8.6.1.4 组件API Component APIs

##### 8.6.1.4.1 服务Services

###### 8.6.1.4.1.1 SchM_Switch_Dcm_DcmCommunicationControl_0 HOD-SWAD-PHOENIX-IFC-00002

| 项目 | 内容 |
|---|---|
| 接口ID | HOD-SWAD-PHOENIX-IFC-00002 |
| 原型 | `Std_ReturnType SchM_Switch_Dcm_DcmCommunicationControl_0(Rte_ModeType_DcmCommunicationControl_0 nextMode)` |
| 描述 | 通信控制服务的模式切换：启停应用报文 I-PDU 组，网络管理和诊断报文不受影响。 |
| 参数 | `nextMode`：输入 |
| 返回值 | `E_OK` 成功，`E_NOT_OK` 失败 |
| 使用者 | UDS 诊断服务 |

#### 8.6.1.5 组件配置Component Configuration

- 通信、网络管理和诊断模块配置，与通信矩阵和诊断参数一致。

### 8.6.2 复用：公共基础库 HOD-SWAD-PHOENIX-LIB-00001

滤波、查表和数学运算、故障去抖、CRC 与 E2E 算法、安全访问算法、公共类型和软件版本信息。实现模块：`LFIL` `LMATH` `Util` `LDEM` `Crc` `Common` `Version` `Base`。

#### 8.6.2.1 复用方法Reusability Method

沿用平台公共库和协议栈自带的 CRC、E2E 库，不修改算法，只增加本项目版本信息。

#### 8.6.2.2 设计约束Design Constraints

依赖：无

- 函数可重入，不保存调用者状态。
- 不访问外设。

#### 8.6.2.3 使用的APIs Used APIs

##### 8.6.2.3.1 符号Symbols

公共类型 `u8`、`u16`、`LBTY_*`。

##### 8.6.2.3.2 类型Types

`LBTY_tenuErrorStatus`、`LBTY_tenuBoolean`、`LDEM_tenuDefectState`。

##### 8.6.2.3.3 常量Constants

软件版本号，格式为“A”+ YYMMDD + 3 位序号。

##### 8.6.2.3.4 数据Data

NA

##### 8.6.2.3.5 服务Services

滤波、查表、去抖、CRC、E2E 和安全访问算法函数，各组件按需调用。

#### 8.6.2.4 新建/修改APIs New/Modified APIs

##### 8.6.2.4.1 服务Services

无新建接口。修改只涉及配置和内部实现，接口原型保持不变。

#### 8.6.2.5 组件配置Component Configuration

- 去抖参数由使用者给出。

## 8.7 BOOT (引导程序层) BOOT (Bootloader Layer)

独立链接的引导程序映像，与应用程序通过共享 DFlash 标志交互，不与应用程序同时运行。

### 8.7.1 COTS：引导程序 HOD-SWAD-PHOENIX-BOOT-00001

上电后判断启动路径，校验应用程序有效性并跳转，或停留等待刷写；完成基于 CAN 的擦除、下载、签名校验和刷写记录。实现模块：`Boot`。

#### 8.7.1.1 复用方法Reusability Method

采用恒润科技引导程序 5.7 版源码，按本项目存储分区、CAN 标识符和安全算法配置。

#### 8.7.1.2 设计约束Design Constraints

依赖：HOD-SWAD-PHOENIX-SDK-00001

- 应用程序有效标志只在签名校验和依赖性检查通过后写入；擦除前先清除有效标志。
- 刷写中断后有效标志保持无效，复位后停留在引导程序，可重新刷写。
- 引导程序自身和密码算法区不通过诊断刷写更新。
- 下载的 Flash Driver 在 RAM 中执行，刷写结束后清除，不常驻 PFlash。
- 不支持独立的标定文件刷写。

#### 8.7.1.3 使用的APIs Used APIs

##### 8.7.1.3.1 符号Symbols

启动状态 `APPLICATION_VALID`。

##### 8.7.1.3.2 类型Types

NA

##### 8.7.1.3.3 常量Constants

引导程序版本 F150。

##### 8.7.1.3.4 数据Data

重编程标志、重编程计数、指纹，位于 DFlash。

##### 8.7.1.3.5 服务Services

不向应用程序提供函数接口，通过 DFlash 标志交互。

#### 8.7.1.4 新建/修改APIs New/Modified APIs

##### 8.7.1.4.1 服务Services

NA，外购组件的接口不修改。

#### 8.7.1.5 组件配置Component Configuration

- 启动判据：重编程标志 → 应用有效标志 → 复位标志。
- 下载：服务 0x34、0x36、0x37，STmin 0 ms，RSA3072 签名校验。
- 例程：0xFF00 擦除、0x0202 校验、0xFF01 依赖性检查。
- 整个应用刷写时间不超过 90 s。

# 9 时序管理Sequence Management

图中箭头表示调用或数据传递的方向。CAN 信号写作“报文 ID 信号名”，UART 信号写作“UART 帧 ID 信号名”。

## 9.1 初始化时序Initialization Sequence HOD-SWAD-PHOENIX-SMI-00005

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "引导程序" as BOOT
participant "启动编排" as SMI
participant "MCU 安全机制" as MFS
participant "驱动层" as DRV
participant "离手检测" as HOD
participant "CAN 协议栈" as COM
participant "监测与存储" as MON
participant "任务调度" as OS
participant "整车 CAN" as VEH
BOOT -> BOOT : 检查重编程标志和应用有效标志
BOOT -> SMI : 跳转应用程序
SMI -> SMI : 配置外部晶振和 PLL，等待锁定
SMI -> MFS : 读取复位原因和芯片故障状态
SMI -> MFS : DMFS_vidStartupTest，内核自检、SRAM 测试、ECC 使能、Flash 完整性检查
alt 内核或 SRAM 自检、时钟监控或系统上下文检查失败
  MFS -> MFS : 记录复位原因，软件复位
else 自检通过
  SMI -> DRV : 喂外部看门狗
  SMI -> DRV : 初始化端口、看门狗、DFlash、ADC、UART、中断
  note right of DRV : 收发器正常模式\nC4 和加热输出禁能
  opt 冷启动
    SMI -> DRV : DWDG_vidLatentFaultTest
    note right of DRV : 内部和外部看门狗潜伏故障诊断\n见 9.4.16
  end
  SMI -> HOD : AALGO_vidHodInit
  HOD -> HOD : 启动 2.5 s 空盘基准采集
  SMI -> DRV : 刷新看门狗
  SMI -> COM : 初始化 CAN、CanIf、CanTp、CanSM、CanNm、Com、Dem、Dcm
  SMI -> MON : 初始化电压、温度监测，恢复 NVM 数据
  SMI -> MFS : DMFS_vidScmCheck，检查系统上下文
  SMI -> MFS : DMFS_vidMpuSetPartition，使能 MPU
  SMI -> MFS : 安全配置寄存器写锁定和自检
  SMI -> OS : 启动 1 ms 时基，激活 21 个任务
  SMI -> SMI : 打开全局中断
  loop 主循环
    OS -> OS : 派发就绪任务
  end
  COM -> VEH : 0x52A NM_SWC
  COM -> VEH : 0x237 HODSts_CAN=0x0，StrWhlHeatSts=0x0
  COM -> VEH : 0x29F、0x04D 初始值或真实值
end
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-MCU-00001~00004、HOD-SWRD-PHOENIX-BOOT-00005、HOD-SWRD-PHOENIX-OUT-00001、HOD-SWRD-PHOENIX-OUT-00005、HOD-SWRD-PHOENIX-HOD-00001、HOD-SWRD-PHOENIX-SAFE-00001、HOD-SWRD-PHOENIX-SAFE-00002、HOD-SWRD-PHOENIX-SAFE-00006、HOD-SWRD-PHOENIX-SAFE-00007、HOD-SWRD-PHOENIX-SAFE-00008、HOD-SWRD-PHOENIX-SAFE-00009、HOD-SWRD-PHOENIX-SAFE-00011

- 初始化失败时复位重试，直到成功或断电；成功前保持加热和 SWC 供电禁能。
- 除看门狗潜伏故障诊断停喂外，从首次喂狗开始，相邻两次喂外部看门狗的间隔小于 360 ms。
- 每条报文的第一帧就使用真实值或通信矩阵规定的初始值。
- Flash 完整性检查失败时，加热、离手识别和 SWC 供电保持禁能，0x237 上报 HOD ROM 故障。

## 9.2 休眠时序Sleep Sequence HOD-SWAD-PHOENIX-DIA-00006

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "整车 CAN" as VEH
participant "CAN 网络管理" as NM
participant "通信诊断调度与休眠" as DIA
participant "诊断事件管理" as DEM
participant "非易失存储" as NVM
participant "加热与 SWC 供电" as OUTP
participant "CAN 协议栈" as COM
participant "端口驱动" as PORT
VEH -> NM : 0x505 NM_ZONE_FTM 停止发送
NM -> NM : 2000 ms 超时，进入 Prepare Bus-Sleep
DIA -> COM : 停止应用报文 0x237、0x29F、0x04D、0x7CC
NM -> NM : 2000 ms 到，进入 Bus-Sleep
DIA -> NM : CanNm_GetState
NM --> DIA : Bus-Sleep
DIA -> NVM : HNVM_stdWriteDTC
NVM -> DEM : 读取 DTC 状态和扩展数据
DIA -> DIA : Bus-Sleep 保持 500 ms
loop 等待写入完成，上限 1 s
  DIA -> NVM : HNVM_enuIsWritePending
  NVM --> DIA : 写入状态
end
DIA -> OUTP : 关断加热输出和 C4 供电
DIA -> COM : CanSM_RequestComMode（No Communication）
DIA -> PORT : DPORT_vidSleepModeSet
PORT -> PORT : CAN_EN 高，CAN_STB 低，收发器进入睡眠模式
PORT -> PORT : 收发器关断 INH，LDO 停止输出
note over DIA, PORT : 控制器下电
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-NM-00001~00003、HOD-SWRD-PHOENIX-OUT-00005、HOD-SWRD-PHOENIX-NVM-00003

- 诊断会话处于非默认会话时，本节点保持网络请求，不进入休眠。
- 收发器进入睡眠模式后控制器下电，MCU 不使用 STOP 和 STANDBY 模式。
- 切换睡眠模式后如果 LDO 因总线重新活动而没有断电，软件不再喂狗，外部看门狗在 360 ms 后复位 MCU 并重新初始化。

## 9.3 唤醒时序Wakeup Sequence HOD-SWAD-PHOENIX-DIA-00007

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "整车 CAN" as VEH
participant "CAN FD 收发器" as TRX
participant "LDO" as LDO
participant "引导程序" as BOOT
participant "启动编排" as SMI
participant "CAN 网络管理" as NM
VEH -> TRX : 0x505 NM_ZONE_FTM
TRX -> LDO : INH 有效
LDO -> BOOT : 输出 5 V，MCU 上电复位
BOOT -> BOOT : 检查重编程标志和应用有效标志
BOOT -> SMI : 跳转应用程序
SMI -> TRX : CAN_EN 高，CAN_STB 高，正常模式
SMI -> SMI : 执行初始化时序（冷启动）
SMI -> NM : 初始化网络管理
VEH -> NM : 0x505 NM_ZONE_FTM
NM -> NM : 进入 Repeat Message
loop 20 次，间隔 50 ms
  NM -> VEH : 0x52A NM_SWC
end
loop 周期 640 ms
  NM -> VEH : 0x52A NM_SWC
end
NM -> NM : 3200 ms 到，进入 Normal Operation 或 Ready Sleep
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-NM-00001~00004、HOD-SWRD-PHOENIX-MCU-00001、HOD-SWRD-PHOENIX-MCU-00004

- 唤醒源只有 CAN 总线，软件没有本地唤醒请求。唤醒使控制器重新上电，与上电初始化使用同一流程，包括看门狗潜伏故障诊断。
- 首帧 NM 报文在网络启动后 10 ms 内发出，发送偏移在 0～100 ms 范围内可配置。

## 9.4 时序图Sequence Diagrams

### 9.4.1 上电自检与运行期自检 HOD-SWAD-PHOENIX-MFS-00009

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "故障管理" as FLT
participant "MCU 安全机制" as MFS
participant "芯片功能安全库" as SAF
participant "ADC 驱动" as ADC
participant "非易失存储" as NVM
participant "离手检测" as HOD
participant "报文刷新与 E2E" as E2E
participant "整车 CAN" as VEH
group 上电自检，初始化完成后执行一次
  NVM -> NVM : 连续 3 次读取并校验 EEPROM
  ADC -> ADC : 连续 3 次检查转换时间小于 2 ms 和 1 V 参考电压
  MFS -> MFS : 连续 3 次检查晶振和稳压器
  MFS -> MFS : 连续 3 次比对看门狗时钟与低功耗定时器时钟的频率倍数
  FLT -> NVM : HNVM_enuGetEepErrtState
  FLT -> ADC : DADC_u8GetADCErrorState
  FLT -> MFS : DMFS_enuGetCPUErr
end
loop 运行期自检，200 ms 一轮
  FLT -> MFS : DMFS_vidhandleOperation，每 10 ms 一步
  MFS -> SAF : 内核自检、时钟监控、ECC 和 ERM 计数、寄存器回读和 CRC、FHU 状态
  SAF --> MFS : 结果
  FLT -> HOD : AALGO_enuGetTouchErr
  FLT -> ADC : DADC_u8GetADCErrorState
end
alt 内核自检失败，或时钟异常、Flash 多位 ECC 200 ms 内 3 次
  MFS -> MFS : 关断加热高边和低边，记录复位原因，复位 MCU
else 安全寄存器不一致
  MFS -> MFS : 重新写入，200 ms 内 3 次时上报故障
  E2E -> VEH : 0x237 HODErrSts_CAN=0xB，0x29F SWCFailSts=0x1
else 其他故障
  FLT -> FLT : 按优先级仲裁
  E2E -> FLT : 读取 HODErrSts、HODRespErr
  E2E -> VEH : 0x237 HODErrSts_CAN，HODRespErr_CAN
end
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-MCU-00005、HOD-SWRD-PHOENIX-MCU-00006、HOD-SWRD-PHOENIX-DIAG-00001~00007、HOD-SWRD-PHOENIX-NVM-00001、HOD-SWRD-PHOENIX-SAFE-00002、HOD-SWRD-PHOENIX-SAFE-00006、HOD-SWRD-PHOENIX-SAFE-00007、HOD-SWRD-PHOENIX-SAFE-00009、HOD-SWRD-PHOENIX-SAFE-00010

### 9.4.2 离手检测与上报 HOD-SWAD-PHOENIX-HOD-00014

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "整车 CAN" as VEH
participant "CAN 协议栈" as COM
participant "报文刷新与 E2E" as E2E
participant "报文信号与诊断数据" as MSG
participant "离手检测" as HOD
participant "感应触摸库" as TCH
participant "温度监测" as TMP
VEH -> COM : 0x238 HODFuncReq_CAN
E2E -> COM : 读取 0x238，校验 CRC 和计数器
E2E -> MSG : HODFuncReq_CAN
loop 1 ms
  HOD -> TCH : 启动感应转换
  TCH --> HOD : 感应原始值
  HOD -> TMP : 读取 PCB 温度和 MAT 滤波温度
  HOD -> HOD : 滤波、温度补偿、基准跟踪
  alt 变化量不小于 50 持续 20 ms
    HOD -> HOD : 状态为 Hands On
  else 变化量小于 40 持续 20 ms
    HOD -> HOD : 状态为 Hands Off
  else 处于迟滞区间
    HOD -> HOD : 保持上一状态
  end
end
E2E -> MSG : AMSG_u8E2eGetHODStsSignal
MSG -> HOD : AALGO_u8GetHandsState
alt HODRespErr_CAN=0x1
  MSG --> E2E : 0x3 Hands Not Available
else HODFuncReq_CAN=0x1 且 0x238 未超时
  MSG --> E2E : 0x2 Hands On 或 0x0 Hands Off
else 其他情况
  MSG --> E2E : 0x0 Hands Off
end
E2E -> COM : 写入信号、计数器和 CRC
COM -> VEH : 0x237 HODSts_CAN
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-HOD-00001~00010、HOD-SWRD-PHOENIX-IN-00006、HOD-SWRD-PHOENIX-NVM-00004

### 9.4.3 加热与分时复用 HOD-SWAD-PHOENIX-HEAT-00013

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "整车 CAN" as VEH
participant "报文刷新与 E2E" as E2E
participant "加热与分时复用" as HEAT
participant "电压监测" as VLT
participant "温度监测" as TMP
participant "离手检测" as HOD
participant "数字输出" as DIO
VEH -> E2E : 0x238 StrWhlHeatCmd=0x1，StrWhlHeatPctSet=X
E2E -> HEAT : 加热请求和百分比
HEAT -> VLT : 读取 B1 电压
HEAT -> TMP : 读取 MAT 温度和 NTC 状态
HEAT -> HEAT : 11～16 V 持续 200 ms，无加热禁能故障
loop 200 ms 周期，加热条件成立
  group 加热时间片 150 ms
    HEAT -> HOD : AALGO_vidHodStopSamp
    HEAT -> DIO : 依次打开 5V 供电、低边、12V 供电、Smart IO
    HEAT -> DIO : 高边导通 150 ms × X%
    note right of HOD : 保持最近一次离手状态
    opt 收到新的百分比 Y
      HEAT -> HEAT : 本周期累计未满 150 ms 时按 Y 执行
    end
  end
  group HOD 时间片 50 ms
    HEAT -> DIO : 先关高边，再关低边和 12V、5V 供电
    HEAT -> HOD : AALGO_vidHodStartSamp
    HOD -> HOD : 采样和离手判定
    opt 收到新的加热请求
      HEAT -> HEAT : 记录请求，时间片结束后执行
    end
  end
  E2E -> HEAT : 读取加热状态、百分比、温度
  E2E -> VEH : 0x237 StrWhlHeatSts=0x1，StrWhlHeatPctSts，StrWhlTempInfo
end
VEH -> E2E : 0x238 StrWhlHeatCmd=0x0
E2E -> HEAT : 关闭请求
HEAT -> DIO : 关断高边和低边
HEAT -> HOD : AALGO_vidHodStartSamp
E2E -> VEH : 0x237 StrWhlHeatSts=0x0，StrWhlHeatPctSts=0x0
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-HEAT-00001~00009、HOD-SWRD-PHOENIX-TDM-00001~00005、HOD-SWRD-PHOENIX-OUT-00002、HOD-SWRD-PHOENIX-OUT-00003

### 9.4.4 加热故障处理 HOD-SWAD-PHOENIX-HEAT-00014

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "过流中断" as ISR
participant "加热与分时复用" as HEAT
participant "离手检测" as HOD
participant "温度监测" as TMP
participant "数字输出" as DIO
participant "故障管理" as FLT
participant "报文刷新与 E2E" as E2E
participant "整车 CAN" as VEH
ISR -> HEAT : AHMOD_vidOperationIo
HEAT -> DIO : 立即关断高边和低边，过流计数加 1
HEAT -> HOD : AALGO_enuGetIQValFilter
alt 连续 3 次低边过流且 I 大于 16000、Q 小于 100
  HEAT -> HEAT : 判定 MAT 过流
else 感应过程中 I 大于 16000 且 Q 小于 100 持续 30 ms
  HEAT -> HEAT : 判定 MAT 短路
else 感应过程中 I 小于 100 且 Q 小于 100 持续 30 ms
  HEAT -> HEAT : 判定 MAT 开路
else MAT 温度不低于 65 ℃ 持续 200 ms
  TMP -> HEAT : MAT 温度
  HEAT -> HEAT : 判定过温
else A2 不低于 4.87 V 或不高于 0.3 V 持续 200 ms
  TMP -> HEAT : NTC 开路或短路
end
HEAT -> DIO : 2 ms 内关断高边和低边
loop 禁能期间
  HEAT -> DIO : 回读输出引脚
  opt 回读值与预期不一致
    HEAT -> DIO : 重新关断，连续 3 次失败时上报故障
  end
end
FLT -> HEAT : 查询故障状态
FLT -> HEAT : AHODM_enuGetHeatoffOutStatus
FLT -> FLT : 仲裁 HODErrSts_CAN
E2E -> HEAT : AHODM_GetStrWhlHeatErro
E2E -> VEH : 0x237 StrWhlHeatErr，StrWhlHeatSts=0x0，HODErrSts_CAN，HODSts_CAN
E2E -> VEH : 0x7CC MATOpenErr_Zone1，StrWhlHeat_ShortGNDErr，NTC_OpenErr，NTC_ShortGNDErr，短路时 SensorErr=0x1
HEAT -> HEAT : 恢复条件满足后清除故障
HEAT -> HEAT : 重新判断加热开启条件
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-IN-00003、HOD-SWRD-PHOENIX-IN-00007、HOD-SWRD-PHOENIX-OUT-00003、HOD-SWRD-PHOENIX-DIAG-00013~00018、HOD-SWRD-PHOENIX-DIAG-00029、HOD-SWRD-PHOENIX-HEAT-00007

### 9.4.5 SWC 上电、版本查询与阈值写入 HOD-SWAD-PHOENIX-SWC-00014

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "SWC 开关通信与识别" as SWC
participant "数字输出" as DIO
participant "左 SWC" as SWL
participant "右 SWC" as SWR
SWC -> SWC : 初始化完成，B1 无故障
SWC -> DIO : C4 供电使能
DIO -> SWL : 供电
DIO -> SWR : 供电
loop 3 帧
  SWC -> SWL : UART 0x1A 帧头
  SWL --> SWC : UART 0x1A SWC_SwVersM
  SWC -> SWR : UART 0x2A 帧头
  SWR --> SWC : UART 0x2A SWC_SwVersM
end
alt 版本不是 V1.0
  loop 累计最多 3 次
    loop 3 帧
      SWC -> SWL : UART 0x1E 左开关阈值
      SWC -> SWR : UART 0x2E 右开关阈值
    end
    SWC -> SWL : UART 0x11 帧头
    SWL --> SWC : UART 0x11 SWCLe_InitUpdtThrdFlag
    SWC -> SWR : UART 0x21 帧头
    SWR --> SWC : UART 0x21 SWCRi_InitUpdtThrdFlag
    break 写入标志为 0
      SWC -> SWC : 阈值写入成功
    end
  end
else 版本为 V1.0
  SWC -> SWC : 跳过阈值写入
end
SWC -> SWC : 进入 20 ms 周期通信
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-SWC-00001~00004、HOD-SWRD-PHOENIX-OUT-00001、HOD-SWRD-PHOENIX-COM-00008

### 9.4.6 SWC 按键识别与上报 HOD-SWAD-PHOENIX-SWC-00015

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "左、右 SWC" as SW
participant "UART 驱动" as UART
participant "SWC 开关通信与识别" as SWC
participant "物理按键监测" as KEY
participant "故障管理" as FLT
participant "报文刷新与 E2E" as E2E
participant "整车 CAN" as VEH
loop 20 ms
  SWC -> UART : UART 0x11、0x21 帧头
  UART -> SW : 发送
  SW -> UART : 应答数据
  UART -> SWC : HSWC_vidUARTIRQHandler，字节入队
  SWC -> SWC : 校验 PID、校验和、结束字节
end
loop 10 ms
  KEY -> KEY : 采样 C1，判定区间
end
SWC -> KEY : HKEY_u8GetKeyState
alt 单键
  SWC -> SWC : UART 按下且物理条件成立时输出按下，Reserved 保持，Stuck 输出未按下
else 双键或三键
  SWC -> SWC : 按组合规则输出，规则外输出未按下
end
SWC -> SWC : 按键持续按下 30 s 判定卡滞
FLT -> SWC : HSWC_enuGetSwcStuckSts
FLT -> KEY : HKEY_GetKeyErrState
E2E -> SWC : HSWC_enuGetReceiveSignalVal
alt 供电短路、C1 对地短路或对电源短路 / 开路
  E2E -> VEH : 0x29F 左右开关按键信号=0x0，SWCFailSts=0x1
  E2E -> VEH : 0x04D 左右开关按键信号=0x0
else C1 区间外或长时间闭合
  E2E -> VEH : 0x29F、0x04D 左开关按键信号=0x0，SWCFailSts=0x1
else 右侧物理通道异常
  E2E -> VEH : 0x29F、0x04D 右开关按键信号=0x0，SWCFailSts=0x1
else 按键卡滞或左中央键 Stuck
  E2E -> VEH : 0x29F、0x04D 对应按键=0x0，SWCFailSts=0x1
else 无故障
  E2E -> VEH : 0x29F SWCLe、SWCRi 的 Up、Le、Dwn、Ri、CentPushSwtSts
  E2E -> VEH : 0x04D SWCLeSts、SWCRiSts、BarTopPressed、BarBtmPressed
end
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-SWC-00005~00012、HOD-SWRD-PHOENIX-IN-00004、HOD-SWRD-PHOENIX-IN-00005、HOD-SWRD-PHOENIX-DIAG-00019~00024、HOD-SWRD-PHOENIX-COM-00006~00009

### 9.4.7 背光调节 HOD-SWAD-PHOENIX-SWC-00016

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "整车 CAN" as VEH
participant "CAN 协议栈" as COM
participant "SWC 开关通信与识别" as SWC
participant "左 SWC" as SWL
participant "右 SWC" as SWR
VEH -> COM : 0x173 BackLiDutyCycCmd=X
SWC -> COM : 读取 BackLiDutyCycCmd
alt X 为 0～100
  SWC -> SWC : 下发值为 X
else X 为 101～127 或 0x173 接收超时
  SWC -> SWC : 下发值为 0
end
loop 20 ms
  SWC -> SWL : UART 0x10 BackLiDutyCycCmd，PowerSts
  SWC -> SWR : UART 0x20 BackLiDutyCycCmd，PowerSts
end
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-SWC-00013、HOD-SWRD-PHOENIX-SWC-00014

### 9.4.8 电源故障与通信关闭 HOD-SWAD-PHOENIX-VLT-00007

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "电压监测" as VLT
participant "报文信号与诊断数据" as MSG
participant "通信诊断调度与休眠" as DIA
participant "故障管理" as FLT
participant "加热与分时复用" as HEAT
participant "SWC 开关通信与识别" as SWC
participant "报文刷新与 E2E" as E2E
participant "整车 CAN" as VEH
loop 5 ms
  VLT -> VLT : 采样和滤波 B1
end
alt 欠压：6～8.5 V 持续 200 ms
  FLT -> VLT : HVLT_enuGetDefectState
  FLT -> SWC : PowerSts=0x0
  E2E -> VEH : 0x237 HODErrSts_CAN=0x8，HODRespErr_CAN=0x1，HODSts_CAN=0x3
else 过压：16.5～18.5 V 持续 1300 ms，或大于 18.5 V 持续 100 ms
  FLT -> VLT : HVLT_enuGetDefectState
  HEAT -> HEAT : 禁能加热
  FLT -> SWC : PowerSts=0x0
  E2E -> VEH : 0x237 HODErrSts_CAN=0x9，HODRespErr_CAN=0x1，HODSts_CAN=0x3，StrWhlHeatPctSts=0x0
else 供电过低 5.7～6 V 或过高 18 V 以上，持续 1 s
  DIA -> MSG : AMSG_bolComJudgeVltLevel
  MSG -> VLT : 读取 B1
  DIA -> DIA : CanSM 请求 No Communication
  SWC -> SWC : 关闭 C4 供电
end
alt 不低于 6.5 V 或不高于 17.5 V，持续 1 s
  DIA -> DIA : CanSM 请求 Full Communication
end
alt 9～16 V 持续 200 ms
  FLT -> FLT : 清除欠压、过压故障
  FLT -> SWC : PowerSts=0x1
  SWC -> SWC : 恢复 C4 供电
  HEAT -> HEAT : 重新判断加热开启条件
end
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-PWR-00001~00008、HOD-SWRD-PHOENIX-IN-00001

### 9.4.9 LDO 故障处理 HOD-SWAD-PHOENIX-VLT-00008

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "电压监测" as VLT
participant "故障管理" as FLT
participant "报文刷新与 E2E" as E2E
participant "报文信号与诊断数据" as MSG
participant "数字输出" as DIO
participant "整车 CAN" as VEH
participant "LDO" as LDO
loop 5 ms
  VLT -> VLT : 采样 LDO 输出
end
alt 4.8～5.2 V 持续 200 ms
  MSG -> VEH : 0x7CC LDO_OvervoltageErr=0x0，LDO_UndervoltageErr=0x0
else 大于 5.2 V 或小于 4.8 V 持续 200 ms
  FLT -> VLT : HVLT_enuGetDefectState
  FLT -> FLT : 记录确认时刻
  E2E -> VEH : 0x237 HODErrSts_CAN=0xB，HODRespErr_CAN=0x1，HODSts_CAN=0x3
  E2E -> VEH : 0x29F SWCFailSts=0x1，SWCLe_CentPushSwtSts=0x0
  MSG -> VEH : 0x7CC LDO_OvervoltageErr 或 LDO_UndervoltageErr=0x1
  FLT -> FLT : 确认后 150～200 ms
  FLT -> DIO : AFATLT_vidLDOErrHandle，5V_EN 置高
  DIO -> LDO : 关断输出，MCU 断电
end
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-PWR-00009~00011、HOD-SWRD-PHOENIX-IN-00002、HOD-SWRD-PHOENIX-OUT-00004

关断前的 150 ms 内，0x237 至少发送一帧，0x29F 至少发送七帧，0x7CC 至少发送两帧。

### 9.4.10 故障仲裁与 DTC 记录 HOD-SWAD-PHOENIX-FLT-00011

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "各检测组件" as DET
participant "故障管理" as FLT
participant "报文刷新与 E2E" as E2E
participant "报文信号与诊断数据" as MSG
participant "诊断事件管理" as DEM
participant "非易失存储" as NVM
participant "整车 CAN" as VEH
loop 10 ms
  FLT -> DET : 按故障项配置表查询故障状态
  DET --> FLT : 正常或故障
  FLT -> FLT : 按优先级取最高故障
  FLT -> FLT : 更新 HODRespErr_CAN、SWCFailSts
end
E2E -> FLT : AFAULTM_u8GetHodErrSts、AFAULTM_u8GetHodRespErr、AFAULTM_u8GetSwcFailSts
E2E -> VEH : 0x237 HODErrSts_CAN、HODRespErr_CAN
E2E -> VEH : 0x29F SWCFailSts
MSG -> VEH : 0x7CC UARTErr 等故障标志
loop 10 ms
  MSG -> DET : 按 DTC 管理表查询故障状态
  MSG -> DEM : Dem_SetEventStatus
end
VEH -> MSG : 0x3B2 时间，0x3A9 VehOdometer，0x288 LVBattU_LFP，0x11E VehSpd_Rdnt1
DEM -> MSG : 读取扩展数据
DEM -> DEM : 更新状态字节和发生计数
alt 进入休眠前或清除 DTC
  DEM -> NVM : 保存 DTC 状态和扩展数据
end
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-DIAG-00001、HOD-SWRD-PHOENIX-DIAG-00002、HOD-SWRD-PHOENIX-DIAG-00005、HOD-SWRD-PHOENIX-DIAG-00008、HOD-SWRD-PHOENIX-DIAG-00009、HOD-SWRD-PHOENIX-DIAG-00025~00028、HOD-SWRD-PHOENIX-NVM-00003

### 9.4.11 CAN 收发与 E2E 保护 HOD-SWAD-PHOENIX-E2E-00008

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "整车 CAN" as VEH
participant "CAN 控制器驱动" as CAN
participant "CAN 协议栈" as COM
participant "报文刷新与 E2E" as E2E
participant "报文信号与诊断数据" as MSG
participant "故障管理" as FLT
group 接收
  VEH -> CAN : 0x11E、0x13C、0x173、0x238、0x288、0x3A9、0x3B2、0x5E0
  CAN -> COM : 接收中断，更新信号缓存
  E2E -> COM : 读取信号
  E2E -> E2E : 校验 0x13C、0x238、0x5E0 的 CRC 和计数器，检查无效值
  alt 校验通过
    E2E -> E2E : 更新应用输入数据
  else CRC 错误
    E2E -> E2E : 丢弃该帧，1 帧确认故障，1 帧正确恢复
  else 计数器错误
    E2E -> E2E : 丢弃该帧，连续 5 帧确认故障，连续 5 帧正确恢复
  else 信号无效值
    E2E -> E2E : 连续 10 帧确认故障
  end
  COM -> MSG : 接收超时通知
  FLT -> E2E : E2E_enuGetCanCommenStat
  FLT -> MSG : AMSG_enuGetLoseErrtState
  FLT -> FLT : HODErrSts_CAN=0xC
end
group 发送
  loop 5 ms
    E2E -> E2E : 组装信号，更新计数器和 CRC
    E2E -> COM : Com_SendSignal
  end
  COM -> CAN : 按周期发送
  CAN -> VEH : 0x04D 10 ms
  CAN -> VEH : 0x29F 20 ms，SWC_29F_CRC、SWC_29F_MsgCntr
  CAN -> VEH : 0x237 100 ms，HOD_237_CRC、HOD_237_MsgCntr
  CAN -> VEH : 0x7CC 50 ms
end
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-COM-00001~00005、HOD-SWRD-PHOENIX-DIAG-00010~00012、HOD-SWRD-PHOENIX-DIAG-00026~00028、HOD-SWRD-PHOENIX-SYS-00002

### 9.4.12 UDS 诊断服务 HOD-SWAD-PHOENIX-DCM-00005

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "诊断仪" as TOOL
participant "CAN 协议栈" as COM
participant "UDS 诊断服务" as DCM
participant "报文信号与诊断数据" as MSG
participant "诊断事件管理" as DEM
participant "非易失存储" as NVM
TOOL -> COM : 0x62A 或 0x601 诊断请求
COM -> DCM : 完整请求
DCM -> DCM : 检查会话、安全等级、长度
alt 不支持或条件不满足
  DCM -> COM : 否定响应 NRC
else 0x22、0x2E 读写 DID
  DCM -> MSG : 取得或校验 DID 数据
  MSG -> NVM : 读写存储数据
  DCM -> COM : 肯定响应
else 扩展会话下物理寻址 2E 3715、2E 3756
  DCM -> MSG : AMSG_u8DescWriteDid3715 或 DVTEST_vidWriteDid3756
  MSG -> NVM : 写入序列号或 PCBA 激光码
  DCM -> COM : 肯定响应
else 0x19、0x14、0x85
  DCM -> DEM : 读取、清除 DTC 或控制记录开关
  DCM -> COM : 肯定响应
else 0x27 安全访问
  DCM -> MSG : 生成种子或校验密钥
  MSG -> NVM : 更新剩余尝试次数
  DCM -> COM : 种子或结果
else 0x28 通信控制
  DCM -> COM : 启停应用报文 I-PDU 组
  DCM -> COM : 肯定响应
end
COM -> TOOL : 0x6AA 诊断响应，P2Server 不超过 50 ms
DCM -> DCM : 5000 ms 无请求，回到默认会话
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-UDS-00001~00007、HOD-SWRD-PHOENIX-SYS-00001、HOD-SWRD-PHOENIX-SYS-00008、HOD-SWRD-PHOENIX-MCU-00009

### 9.4.13 编程请求与软件刷写 HOD-SWAD-PHOENIX-BOOT-00002

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "诊断仪" as TOOL
participant "UDS 诊断服务" as DCM
participant "报文信号与诊断数据" as MSG
participant "故障管理" as FLT
participant "编程请求" as BRQ
participant "引导程序" as BOOT
participant "Flash" as FLS
TOOL -> DCM : 10 03 扩展会话
TOOL -> DCM : 31 01 02 03
DCM -> MSG : 检查供电 9～16 V、车速不大于 3 km/h（无效时用最近有效值，从未收到视为满足）
DCM --> TOOL : 71 01 02 03 结果
TOOL -> DCM : 10 02 编程会话
DCM -> FLT : FAULTM_bCheckSession1002Condition
FLT --> DCM : 供电无欠压和过压，车速不大于 3 km/h
DCM -> BRQ : Boot_ReprogramCallBack
BRQ -> FLS : 重编程计数加 1，写重编程标志
BRQ -> BOOT : 软件复位
BOOT -> FLS : 读取并清除重编程标志
BOOT --> TOOL : 50 02
TOOL -> BOOT : 27 07、27 08 安全访问 Level 4
TOOL -> BOOT : 2E F15A 写指纹
TOOL -> BOOT : 34、36、37 下载 Flash Driver
TOOL -> BOOT : 31 01 FF 00 擦除
BOOT -> FLS : 清除应用有效标志，擦除应用区
TOOL -> BOOT : 34、36、37 下载应用程序
BOOT -> FLS : 编程
TOOL -> BOOT : 31 01 02 02 内存校验
BOOT -> BOOT : RSA3072 签名校验
TOOL -> BOOT : 31 01 FF 01 编程依赖性检查
alt 校验通过
  BOOT -> FLS : 写应用有效标志
  TOOL -> BOOT : 11 01 复位
  BOOT -> BOOT : 复位后校验并跳转应用程序
else 校验失败或中断
  BOOT -> BOOT : 停留在引导程序，等待重新刷写
end
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-BOOT-00001~00005、HOD-SWRD-PHOENIX-UDS-00005

### 9.4.14 非易失数据读写 HOD-SWAD-PHOENIX-NVM-00013

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "使用者组件" as USER
participant "非易失存储" as NVM
participant "DFlash 驱动" as EEP
participant "DFlash" as DF
participant "故障管理" as FLT
group 上电恢复
  NVM -> EEP : 读取主区最新记录
  EEP -> DF : 读
  alt 主区校验通过
    NVM -> NVM : 建立 RAM 镜像，备份区损坏时请求重写备份区
  else 主区校验错误
    NVM -> EEP : 读取备份区最新记录
    alt 备份区校验通过
      NVM -> NVM : 建立 RAM 镜像，请求重写主区
    else 备份区校验错误
      NVM -> NVM : 使用 ROM 默认值
      FLT -> NVM : HNVM_enuGetEepErrtState
    end
  end
end
group 运行期写入
  USER -> NVM : HNVM_enuWriteById，数据变化时写入
  NVM -> NVM : 更新 RAM 镜像，置写入请求
  loop 每 10 ms 一步
    NVM -> EEP : 擦除或编程主区下一条记录
    EEP -> DF : 擦除、编程、回读比较
    EEP --> NVM : 结果
    opt 回读校验失败
      NVM -> EEP : 重新擦写一次
      NVM -> NVM : 仍失败时置 EEPROM 故障
    end
    NVM -> EEP : 主区完成后写备份区
  end
end
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-NVM-00001~00003、HOD-SWRD-PHOENIX-DIAG-00003、HOD-SWRD-PHOENIX-SAFE-00004

### 9.4.15 看门狗与程序流监控 HOD-SWAD-PHOENIX-WDG-00008

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "任务调度" as OS
participant "被监控任务" as TSK
participant "任务存活监控" as SWD
participant "看门狗驱动" as WDG
participant "内部看门狗" as IWD
participant "外部看门狗" as XWD
participant "MCU" as MCU
loop 各任务周期
  OS -> TSK : 派发任务
  TSK -> SWD : SWDM_enuUpdateActivity
  OS -> OS : 记录任务执行时间和激活间隔
end
loop 20 ms
  OS -> WDG : DWDG_vidTrigger
  WDG -> XWD : 翻转喂狗信号
  OS -> SWD : SWDM_vidRunnable
  SWD -> OS : HTOS_enuGetTaskTiming
end
alt 100 ms 窗口内全部实体存活
  SWD -> WDG : 允许刷新
  WDG -> IWD : 刷新
else 任务执行超过 1 ms 或未按周期执行，连续 2 个周期
  SWD -> MCU : 经接口门面请求安全复位
else 有实体未存活
  SWD -> SWD : 不允许刷新
  IWD -> MCU : 400 ms 超时，复位
end
opt 任务调度停止
  XWD -> MCU : 360 ms 超时，RESETB 复位
end
MCU -> WDG : 复位后读取复位原因
WDG -> WDG : 看门狗故障供故障管理查询
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-MCU-00007、HOD-SWRD-PHOENIX-MCU-00008、HOD-SWRD-PHOENIX-SYS-00003、HOD-SWRD-PHOENIX-SYS-00004、HOD-SWRD-PHOENIX-SYS-00007、HOD-SWRD-PHOENIX-SAFE-00003

### 9.4.16 看门狗潜伏故障诊断 HOD-SWAD-PHOENIX-WDG-00010

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "启动编排" as SMI
participant "看门狗驱动" as WDG
participant "非初始化 RAM" as RAM
participant "内部看门狗" as IWD
participant "外部看门狗" as XWD
participant "MCU" as MCU
participant "故障管理" as FLT
SMI -> WDG : DWDG_vidLatentFaultTest
WDG -> RAM : 读取复位原因和诊断进行中状态
alt 冷启动
  WDG -> XWD : PA12 置高，使能外部看门狗
  WDG -> RAM : 记录内部看门狗诊断进行中
  WDG -> XWD : 继续喂狗
  WDG -> IWD : 停止刷新
  alt 400 ms 内复位
    IWD -> MCU : 预期复位，重新启动
  else 400 ms±1% 后没有复位
    WDG -> IWD : 复位看门狗模块并重新配置
  end
  WDG -> RAM : 记录外部看门狗诊断进行中
  WDG -> IWD : 继续刷新
  WDG -> XWD : 停止喂狗
  alt 360 ms 内复位
    XWD -> MCU : RESETB 预期复位，重新启动
  else 360 ms 后没有复位
    WDG -> XWD : 恢复喂狗
    WDG -> RAM : 清除诊断进行中状态
    WDG -> WDG : 判定外部看门狗潜伏故障
  end
else 内部看门狗复位，且内部诊断进行中
  WDG -> RAM : 内部诊断通过，清除状态
  WDG -> WDG : 继续外部看门狗诊断
else 外部看门狗复位，且外部诊断进行中
  WDG -> RAM : 外部诊断通过，清除状态，不再诊断
else 看门狗复位，且没有诊断进行中状态
  WDG -> WDG : 判定异常复位，不执行诊断
else 其他复位
  WDG -> WDG : 不执行诊断
end
WDG --> SMI : 继续初始化
FLT -> WDG : DCFS_enuGetWdgErrDiag
FLT -> FLT : 潜伏故障或异常复位时 HODErrSts_CAN=0x3
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-SAFE-00001、HOD-SWRD-PHOENIX-SAFE-00011、HOD-SWRD-PHOENIX-MCU-00004、HOD-SWRD-PHOENIX-MCU-00007、HOD-SWRD-PHOENIX-DIAG-00005

- 诊断顺序为先内部、后外部；诊断进行中状态和反码存放在非初始化 RAM 区。
- HOD Watchdog 故障时 HODSts_CAN=0x3、HODRespErr_CAN=0x1、SWCLe_CentPushSwtSts=0x0、SWCFailSts=0x1，初始化继续进行。

### 9.4.17 内核硬件异常处理 HOD-SWAD-PHOENIX-MFS-00014

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam SequenceGroupBodyBackgroundColor transparent
participant "内核、MPU、FHU" as CORE
participant "中断管理" as ISR
participant "MCU 安全机制" as MFS
participant "加热输出引脚" as OUTP
participant "非初始化 RAM" as RAM
participant "启动编排" as SMI
participant "故障管理" as FLT
alt 越权访问或内核异常
  CORE -> ISR : HardFault
else 安全机制报警
  CORE -> ISR : NMI
end
ISR -> MFS : DMFS_vidCoreExceptionHandler
MFS -> OUTP : 写寄存器关断高边和低边
MFS -> RAM : 保存复位原因
MFS -> MFS : 复位 MCU
MFS -> SMI : 重新初始化
FLT -> RAM : 读取复位原因
@enduml
```

> 覆盖：HOD-SWRD-PHOENIX-SAFE-00005、HOD-SWRD-PHOENIX-SAFE-00008、HOD-SWRD-PHOENIX-DIAG-00005

# 附：需求追溯矩阵

✅ 表示需求已分配且参数完整；🟡 表示需求已分配，但软件需求或设计输入中仍有待确认的参数。

| 需求 ID | 标题 | 实现组件ID | 相关时序/状态机 | SAD 章节 | 状态 |
|---|---|---|---|---|---|
| HOD-SWRD-PHOENIX-MCU-00001 | 上电初始化动作 | HOD-SWAD-PHOENIX-SMI-00001、HOD-SWAD-PHOENIX-PORT-00001、HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-HOD-00001 | 状态机 5.3、时序 9.1、时序 9.3 | 8.2.2、8.4.7、8.1.2、8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-MCU-00002 | 初始化期间报文外发初值 | HOD-SWAD-PHOENIX-E2E-00001、HOD-SWAD-PHOENIX-COM-00001 | 状态机 5.3、时序 9.1 | 8.1.5、8.2.4 | ✅ |
| HOD-SWRD-PHOENIX-MCU-00003 | 初始化失败复位重试 | HOD-SWAD-PHOENIX-SMI-00001、HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-MCU-00001 | 状态机 5.3、时序 9.1 | 8.2.2、8.4.6、8.4.5 | ✅ |
| HOD-SWRD-PHOENIX-MCU-00004 | 复位后重新初始化 | HOD-SWAD-PHOENIX-SMI-00001、HOD-SWAD-PHOENIX-HOD-00001 | 状态机 5.3、时序 9.1、时序 9.3、时序 9.4.16 | 8.2.2、8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-MCU-00005 | 上电自检 | HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-SAF-00001、HOD-SWAD-PHOENIX-NVM-00001、HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.4.1 | 8.4.6、8.5.2、8.2.8、8.4.1、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-MCU-00006 | 运行期 MCU 安全监控 | HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-SAF-00001、HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-HOD-00001、HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.4.1 | 8.4.6、8.5.2、8.4.1、8.1.1、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-MCU-00007 | 外部看门狗管理 | HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-PORT-00001 | 时序 9.4.15、时序 9.4.16 | 8.4.9、8.4.7 | ✅ |
| HOD-SWRD-PHOENIX-MCU-00008 | 内部看门狗程序流监控 | HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-SWD-00001、HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.4.15 | 8.4.9、8.2.3、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-MCU-00009 | 产线数据写入 | HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-DCM-00001、HOD-SWAD-PHOENIX-NVM-00001 | 时序 9.4.12 | 8.1.4、8.2.6、8.2.8 | ✅ |
| HOD-SWRD-PHOENIX-IN-00001 | B1 供电电压采样 | HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-ADC-00001 | 时序 9.4.8 | 8.3.1、8.4.1 | ✅ |
| HOD-SWRD-PHOENIX-IN-00002 | LDO 输出电压采样 | HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-ADC-00001 | 时序 9.4.9 | 8.3.1、8.4.1 | ✅ |
| HOD-SWRD-PHOENIX-IN-00003 | MAT NTC 温度采样与换算 | HOD-SWAD-PHOENIX-TMP-00001、HOD-SWAD-PHOENIX-ADC-00001 | 时序 9.4.4 | 8.3.2、8.4.1 | ✅ |
| HOD-SWRD-PHOENIX-IN-00004 | C1 物理按键电压采样与区间判定 | HOD-SWAD-PHOENIX-KEY-00001、HOD-SWAD-PHOENIX-ADC-00001 | 时序 9.4.6 | 8.3.4、8.4.1 | ✅ |
| HOD-SWRD-PHOENIX-IN-00005 | C4 SWC 供电输出电压回采 | HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-ADC-00001 | 时序 9.4.6 | 8.3.1、8.4.1 | ✅ |
| HOD-SWRD-PHOENIX-IN-00006 | MAT 感应数据采集 | HOD-SWAD-PHOENIX-HOD-00001、HOD-SWAD-PHOENIX-TCH-00001 | 时序 9.4.2 | 8.1.1、8.3.5 | 🟡 |
| HOD-SWRD-PHOENIX-IN-00007 | 加热过流信号检测 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-PORT-00001、HOD-SWAD-PHOENIX-ISR-00001 | 时序 9.4.4 | 8.1.2、8.4.7、8.4.4 | ✅ |
| HOD-SWRD-PHOENIX-OUT-00001 | SWC 供电输出控制 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-DIO-00001 | 时序 9.1、时序 9.4.5 | 8.3.3、8.3.6 | ✅ |
| HOD-SWRD-PHOENIX-OUT-00002 | 加热输出驱动 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-DIO-00001 | 时序 9.4.3 | 8.1.2、8.3.6 | ✅ |
| HOD-SWRD-PHOENIX-OUT-00003 | 加热输出强制关断 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-DIO-00001 | 时序 9.4.3、时序 9.4.4 | 8.1.2、8.3.6 | ✅ |
| HOD-SWRD-PHOENIX-OUT-00004 | LDO 关断控制 | HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-DIO-00001 | 时序 9.4.9 | 8.1.3、8.3.6 | ✅ |
| HOD-SWRD-PHOENIX-OUT-00005 | CAN 收发器模式控制 | HOD-SWAD-PHOENIX-PORT-00001、HOD-SWAD-PHOENIX-DIA-00001 | 时序 9.1、时序 9.2 | 8.4.7、8.1.6 | ✅ |
| HOD-SWRD-PHOENIX-HOD-00001 | 初始化 2.5 s 空盘基准采集 | HOD-SWAD-PHOENIX-HOD-00001 | 状态机 5.4.1、时序 9.1、时序 9.4.2 | 8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-HOD-00002 | 初始化期间持续持握处理 | HOD-SWAD-PHOENIX-HOD-00001 | 状态机 5.4.1、时序 9.4.2 | 8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-HOD-00003 | Hands On 判定 | HOD-SWAD-PHOENIX-HOD-00001 | 状态机 5.4.1、时序 9.4.2 | 8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-HOD-00004 | Hands Off 判定（迟滞） | HOD-SWAD-PHOENIX-HOD-00001 | 状态机 5.4.1、时序 9.4.2 | 8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-HOD-00005 | Sleep Mode 与 Normal Mode 切换 | HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-HOD-00001 | 状态机 5.4.1、时序 9.4.2 | 8.1.4、8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-HOD-00006 | HODFuncReq_CAN 无效值与未接收处理 | HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-HOD-00001 | 状态机 5.4.1、时序 9.4.2 | 8.1.4、8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-HOD-00007 | HOD 功能故障时停止识别输出 | HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-FLT-00001 | 状态机 5.4.1、时序 9.4.2 | 8.1.4、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-HOD-00008 | 标定手势识别性能 | HOD-SWAD-PHOENIX-HOD-00001 | 时序 9.4.2 | 8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-HOD-00009 | 湿手与手套识别性能 | HOD-SWAD-PHOENIX-HOD-00001 | 时序 9.4.2 | 8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-HOD-00010 | 加热场景温度补偿 | HOD-SWAD-PHOENIX-HOD-00001、HOD-SWAD-PHOENIX-TMP-00001 | 时序 9.4.2 | 8.1.1、8.3.2 | ✅ |
| HOD-SWRD-PHOENIX-HEAT-00001 | MAT 温度上报 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-TMP-00001 | 时序 9.4.3 | 8.1.2、8.3.2 | ✅ |
| HOD-SWRD-PHOENIX-HEAT-00002 | 加热开启条件 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-VLT-00001 | 状态机 5.4.2、时序 9.4.3 | 8.1.2、8.3.1 | ✅ |
| HOD-SWRD-PHOENIX-HEAT-00003 | 加热状态反馈 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-E2E-00001 | 状态机 5.4.2、时序 9.4.3 | 8.1.2、8.1.5 | ✅ |
| HOD-SWRD-PHOENIX-HEAT-00004 | 加热输出占空比 | HOD-SWAD-PHOENIX-HEAT-00001 | 状态机 5.4.2、时序 9.4.3 | 8.1.2 | ✅ |
| HOD-SWRD-PHOENIX-HEAT-00005 | 加热关闭 | HOD-SWAD-PHOENIX-HEAT-00001 | 状态机 5.4.2、时序 9.4.3 | 8.1.2 | ✅ |
| HOD-SWRD-PHOENIX-HEAT-00006 | 加热关闭后恢复连续离手检测 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-HOD-00001 | 状态机 5.4.2、时序 9.4.3 | 8.1.2、8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-HEAT-00007 | 过温恢复后重新加热 | HOD-SWAD-PHOENIX-HEAT-00001 | 状态机 5.4.2、时序 9.4.3、时序 9.4.4 | 8.1.2 | ✅ |
| HOD-SWRD-PHOENIX-HEAT-00008 | 加热档位 | HOD-SWAD-PHOENIX-HEAT-00001 | 时序 9.4.3 | 8.1.2 | ✅ |
| HOD-SWRD-PHOENIX-HEAT-00009 | 加热性能支持 | HOD-SWAD-PHOENIX-HEAT-00001 | 时序 9.4.3 | 8.1.2 | ✅ |
| HOD-SWRD-PHOENIX-TDM-00001 | 分时复用周期 | HOD-SWAD-PHOENIX-HEAT-00001 | 状态机 5.4.2、时序 9.4.3 | 8.1.2 | ✅ |
| HOD-SWRD-PHOENIX-TDM-00002 | 加热时间片内新请求处理 | HOD-SWAD-PHOENIX-HEAT-00001 | 状态机 5.4.2、时序 9.4.3 | 8.1.2 | ✅ |
| HOD-SWRD-PHOENIX-TDM-00003 | HOD 时间片内请求延后响应 | HOD-SWAD-PHOENIX-HEAT-00001 | 状态机 5.4.2、时序 9.4.3 | 8.1.2 | ✅ |
| HOD-SWRD-PHOENIX-TDM-00004 | 分时复用期间离手状态输出 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-HOD-00001 | 状态机 5.4.2、时序 9.4.3 | 8.1.2、8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-TDM-00005 | 加热与感应互斥 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-HOD-00001 | 状态机 5.4.2、时序 9.4.3 | 8.1.2、8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-SWC-00001 | SWC 模块供电使能 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-DIO-00001 | 状态机 5.4.3、时序 9.4.5 | 8.3.3、8.3.6 | ✅ |
| HOD-SWRD-PHOENIX-SWC-00002 | SWC 版本查询 | HOD-SWAD-PHOENIX-SWC-00001 | 状态机 5.4.3、时序 9.4.5 | 8.3.3 | ✅ |
| HOD-SWRD-PHOENIX-SWC-00003 | SWC 按键阈值写入 | HOD-SWAD-PHOENIX-SWC-00001 | 状态机 5.4.3、时序 9.4.5 | 8.3.3 | ✅ |
| HOD-SWRD-PHOENIX-SWC-00004 | 阈值写入失败重试 | HOD-SWAD-PHOENIX-SWC-00001 | 状态机 5.4.3、时序 9.4.5 | 8.3.3 | ✅ |
| HOD-SWRD-PHOENIX-SWC-00005 | 左开关有效性输出 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-E2E-00001、HOD-SWAD-PHOENIX-KEY-00001 | 时序 9.4.6 | 8.3.3、8.1.5、8.3.4 | ✅ |
| HOD-SWRD-PHOENIX-SWC-00006 | 左开关单按键识别 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-E2E-00001、HOD-SWAD-PHOENIX-KEY-00001 | 时序 9.4.6 | 8.3.3、8.1.5、8.3.4 | ✅ |
| HOD-SWRD-PHOENIX-SWC-00007 | 左开关双键组合识别 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-E2E-00001、HOD-SWAD-PHOENIX-KEY-00001 | 时序 9.4.6 | 8.3.3、8.1.5、8.3.4 | ✅ |
| HOD-SWRD-PHOENIX-SWC-00008 | 左开关三键组合识别 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-E2E-00001、HOD-SWAD-PHOENIX-KEY-00001 | 时序 9.4.6 | 8.3.3、8.1.5、8.3.4 | ✅ |
| HOD-SWRD-PHOENIX-SWC-00009 | 右开关有效性输出 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-E2E-00001 | 时序 9.4.6 | 8.3.3、8.1.5 | ✅ |
| HOD-SWRD-PHOENIX-SWC-00010 | 右开关单按键识别 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-E2E-00001 | 时序 9.4.6 | 8.3.3、8.1.5 | ✅ |
| HOD-SWRD-PHOENIX-SWC-00011 | 右开关双键组合识别 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-E2E-00001 | 时序 9.4.6 | 8.3.3、8.1.5 | ✅ |
| HOD-SWRD-PHOENIX-SWC-00012 | 右开关三键组合识别 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-E2E-00001 | 时序 9.4.6 | 8.3.3、8.1.5 | ✅ |
| HOD-SWRD-PHOENIX-SWC-00013 | 背光亮度调节 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-COM-00001 | 时序 9.4.7 | 8.3.3、8.2.4 | ✅ |
| HOD-SWRD-PHOENIX-SWC-00014 | 背光请求无效值处理 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-COM-00001 | 时序 9.4.7 | 8.3.3、8.2.4 | ✅ |
| HOD-SWRD-PHOENIX-PWR-00001 | 供电过低关闭通信 | HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-DIA-00001、HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-VLT-00001 | 状态机 5.3、状态机 5.4.3、时序 9.4.8 | 8.1.4、8.1.6、8.3.3、8.3.1 | ✅ |
| HOD-SWRD-PHOENIX-PWR-00002 | 供电过低恢复 | HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-DIA-00001、HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-VLT-00001 | 状态机 5.3、状态机 5.4.3、时序 9.4.8 | 8.1.4、8.1.6、8.3.3、8.3.1 | ✅ |
| HOD-SWRD-PHOENIX-PWR-00003 | 供电过高关闭通信 | HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-DIA-00001、HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-VLT-00001 | 状态机 5.3、状态机 5.4.3、时序 9.4.8 | 8.1.4、8.1.6、8.3.3、8.3.1 | ✅ |
| HOD-SWRD-PHOENIX-PWR-00004 | 供电过高恢复 | HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-DIA-00001、HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-VLT-00001 | 状态机 5.3、状态机 5.4.3、时序 9.4.8 | 8.1.4、8.1.6、8.3.3、8.3.1 | ✅ |
| HOD-SWRD-PHOENIX-PWR-00005 | 电源电压欠压故障 | HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-SWC-00001 | 状态机 5.3、时序 9.4.8 | 8.3.1、8.1.3、8.3.3 | ✅ |
| HOD-SWRD-PHOENIX-PWR-00006 | 电源电压欠压恢复 | HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-SWC-00001 | 状态机 5.3、时序 9.4.8 | 8.3.1、8.1.3、8.3.3 | ✅ |
| HOD-SWRD-PHOENIX-PWR-00007 | 电源电压过压故障 | HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-SWC-00001 | 状态机 5.3、时序 9.4.8 | 8.3.1、8.1.3、8.1.2、8.3.3 | ✅ |
| HOD-SWRD-PHOENIX-PWR-00008 | 电源电压过压恢复 | HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-SWC-00001 | 状态机 5.3、时序 9.4.8 | 8.3.1、8.1.3、8.1.2、8.3.3 | ✅ |
| HOD-SWRD-PHOENIX-PWR-00009 | LDO 供电正常判定 | HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-MSG-00001 | 时序 9.4.9 | 8.3.1、8.1.4 | ✅ |
| HOD-SWRD-PHOENIX-PWR-00010 | LDO 供电过压处理 | HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-DIO-00001、HOD-SWAD-PHOENIX-MSG-00001 | 时序 9.4.9 | 8.3.1、8.1.3、8.3.6、8.1.4 | ✅ |
| HOD-SWRD-PHOENIX-PWR-00011 | LDO 供电欠压处理 | HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-DIO-00001、HOD-SWAD-PHOENIX-MSG-00001 | 时序 9.4.9 | 8.3.1、8.1.3、8.3.6、8.1.4 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00001 | HOD 模块正常判定 | HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.4.1、时序 9.4.10 | 8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00002 | HODErrSts_CAN 优先级仲裁 | HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.4.1、时序 9.4.10 | 8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00003 | HOD EEPROM 故障 | HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-NVM-00001 | 时序 9.4.1、时序 9.4.14 | 8.1.3、8.2.8 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00004 | HOD CPU 故障 | HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-ADC-00001 | 时序 9.4.1 | 8.1.3、8.4.6、8.4.1 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00005 | HOD ROM、看门狗与 coding 故障 | HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-WDG-00001 | 时序 9.4.1、时序 9.4.10、时序 9.4.16、时序 9.4.17 | 8.1.3、8.4.6、8.4.9 | 🟡 |
| HOD-SWRD-PHOENIX-DIAG-00006 | HOD 感应故障 | HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-HOD-00001、HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-HEAT-00001 | 时序 9.4.1 | 8.1.3、8.1.1、8.4.1、8.1.2 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00007 | HOD 感应故障恢复 | HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-HOD-00001、HOD-SWAD-PHOENIX-ADC-00001 | 时序 9.4.1 | 8.1.3、8.1.1、8.4.1 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00008 | HOD 参数配置故障 | HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-HOD-00001 | 时序 9.4.10 | 8.1.3、8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00009 | HOD 参数配置故障恢复 | HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-HOD-00001 | 时序 9.4.10 | 8.1.3、8.1.1 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00010 | CAN 报文接收超时故障 | HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-E2E-00001 | 时序 9.4.11 | 8.1.3、8.1.4、8.1.5 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00011 | UART 通信故障 | HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-MSG-00001 | 时序 9.4.11 | 8.1.3、8.3.3、8.1.4 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00012 | 通信故障恢复 | HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-E2E-00001、HOD-SWAD-PHOENIX-SWC-00001 | 时序 9.4.11 | 8.1.3、8.1.4、8.1.5、8.3.3 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00013 | 加热模块正常判定 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-TMP-00001、HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.4.4 | 8.1.2、8.3.2、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00014 | StrWhlHeatErr 优先级仲裁 | HOD-SWAD-PHOENIX-HEAT-00001 | 时序 9.4.4 | 8.1.2 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00015 | MAT 开路故障 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-HOD-00001、HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.4.4 | 8.1.2、8.1.1、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00016 | MAT 短路/过流故障 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-HOD-00001、HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.4.4 | 8.1.2、8.1.1、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00017 | 加热过温与 NTC 开短路故障 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-TMP-00001、HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.4.4 | 8.1.2、8.3.2、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00018 | 加热过温与 NTC 故障恢复 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-TMP-00001、HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.4.4 | 8.1.2、8.3.2、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00019 | SWC 硬线故障 | HOD-SWAD-PHOENIX-KEY-00001、HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-E2E-00001 | 时序 9.4.6 | 8.3.4、8.1.3、8.1.5 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00020 | SWC 按键卡滞故障 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-E2E-00001 | 时序 9.4.6 | 8.3.3、8.1.3、8.1.5 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00021 | SWC 物理通道异常与 UART 信号无效故障 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.4.6 | 8.3.3、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00022 | SWC 故障恢复 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.4.6 | 8.3.3、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00023 | SWC 供电短路故障 | HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-E2E-00001 | 时序 9.4.6 | 8.3.1、8.1.3、8.3.3、8.1.5 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00024 | SWC 供电短路故障恢复 | HOD-SWAD-PHOENIX-VLT-00001、HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.4.6 | 8.3.1、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00025 | DTC 管理 | HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-DEM-00001、HOD-SWAD-PHOENIX-NVM-00001 | 时序 9.4.10 | 8.1.4、8.2.7、8.2.8 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00026 | CAN 报文 Checksum 故障 | HOD-SWAD-PHOENIX-E2E-00001、HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-MSG-00001 | 时序 9.4.10、时序 9.4.11 | 8.1.5、8.1.3、8.1.4 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00027 | CAN 报文 Counter 故障 | HOD-SWAD-PHOENIX-E2E-00001、HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-MSG-00001 | 时序 9.4.10、时序 9.4.11 | 8.1.5、8.1.3、8.1.4 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00028 | CAN 信号无效值故障 | HOD-SWAD-PHOENIX-E2E-00001、HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-MSG-00001 | 时序 9.4.10、时序 9.4.11 | 8.1.5、8.1.3、8.1.4 | ✅ |
| HOD-SWRD-PHOENIX-DIAG-00029 | 加热关断输出回读诊断 | HOD-SWAD-PHOENIX-HEAT-00001、HOD-SWAD-PHOENIX-DIO-00001、HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.4.4 | 8.1.2、8.3.6、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-COM-00001 | CAN FD 通信 | HOD-SWAD-PHOENIX-COM-00001、HOD-SWAD-PHOENIX-CAN-00001 | 时序 9.4.11 | 8.2.4、8.4.2 | ✅ |
| HOD-SWRD-PHOENIX-COM-00002 | CAN 报文周期发送 | HOD-SWAD-PHOENIX-COM-00001、HOD-SWAD-PHOENIX-CAN-00001 | 时序 9.4.11 | 8.2.4、8.4.2 | ✅ |
| HOD-SWRD-PHOENIX-COM-00003 | CAN 报文接收与超时监控 | HOD-SWAD-PHOENIX-COM-00001、HOD-SWAD-PHOENIX-MSG-00001 | 时序 9.4.11 | 8.2.4、8.1.4 | ✅ |
| HOD-SWRD-PHOENIX-COM-00004 | 发送报文 E2E 保护 | HOD-SWAD-PHOENIX-E2E-00001、HOD-SWAD-PHOENIX-LIB-00001 | 时序 9.4.11 | 8.1.5、8.6.2 | ✅ |
| HOD-SWRD-PHOENIX-COM-00005 | 接收报文 E2E 校验 | HOD-SWAD-PHOENIX-E2E-00001、HOD-SWAD-PHOENIX-LIB-00001 | 时序 9.4.11 | 8.1.5、8.6.2 | ✅ |
| HOD-SWRD-PHOENIX-COM-00006 | UART 物理参数 | HOD-SWAD-PHOENIX-UART-00001、HOD-SWAD-PHOENIX-SWC-00001 | 时序 9.4.6 | 8.4.8、8.3.3 | ✅ |
| HOD-SWRD-PHOENIX-COM-00007 | UART 帧格式与校验 | HOD-SWAD-PHOENIX-SWC-00001 | 时序 9.4.6 | 8.3.3 | ✅ |
| HOD-SWRD-PHOENIX-COM-00008 | UART 主节点调度 | HOD-SWAD-PHOENIX-SWC-00001 | 时序 9.4.5、时序 9.4.6 | 8.3.3 | ✅ |
| HOD-SWRD-PHOENIX-COM-00009 | UART 接收错误监控 | HOD-SWAD-PHOENIX-SWC-00001、HOD-SWAD-PHOENIX-UART-00001、HOD-SWAD-PHOENIX-ISR-00001 | 时序 9.4.6 | 8.3.3、8.4.8、8.4.4 | ✅ |
| HOD-SWRD-PHOENIX-UDS-00001 | 诊断通信寻址 | HOD-SWAD-PHOENIX-COM-00001、HOD-SWAD-PHOENIX-DCM-00001、HOD-SWAD-PHOENIX-DIA-00001 | 时序 9.4.12 | 8.2.4、8.2.6、8.1.6 | ✅ |
| HOD-SWRD-PHOENIX-UDS-00002 | 诊断服务支持 | HOD-SWAD-PHOENIX-DCM-00001 | 时序 9.4.12 | 8.2.6 | ✅ |
| HOD-SWRD-PHOENIX-UDS-00003 | 应用层时间参数 | HOD-SWAD-PHOENIX-DCM-00001 | 时序 9.4.12 | 8.2.6 | ✅ |
| HOD-SWRD-PHOENIX-UDS-00004 | DID 读写 | HOD-SWAD-PHOENIX-DCM-00001、HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-NVM-00001 | 时序 9.4.12 | 8.2.6、8.1.4、8.2.8 | ✅ |
| HOD-SWRD-PHOENIX-UDS-00005 | 安全访问 | HOD-SWAD-PHOENIX-DCM-00001、HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-LIB-00001 | 时序 9.4.12、时序 9.4.13 | 8.2.6、8.1.4、8.6.2 | ✅ |
| HOD-SWRD-PHOENIX-UDS-00006 | DTC 诊断服务 | HOD-SWAD-PHOENIX-DCM-00001、HOD-SWAD-PHOENIX-DEM-00001 | 时序 9.4.12 | 8.2.6、8.2.7 | ✅ |
| HOD-SWRD-PHOENIX-UDS-00007 | 通信控制 | HOD-SWAD-PHOENIX-DCM-00001、HOD-SWAD-PHOENIX-COM-00001、HOD-SWAD-PHOENIX-IFC-00001 | 时序 9.4.12 | 8.2.6、8.2.4、8.6.1 | ✅ |
| HOD-SWRD-PHOENIX-BOOT-00001 | 基于 CAN 的软件刷写 | HOD-SWAD-PHOENIX-BOOT-00001、HOD-SWAD-PHOENIX-BRQ-00001、HOD-SWAD-PHOENIX-DCM-00001 | 状态机 5.3、时序 9.4.13 | 8.7.1、8.2.9、8.2.6 | ✅ |
| HOD-SWRD-PHOENIX-BOOT-00002 | 刷写前置条件检查 | HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-DCM-00001 | 时序 9.4.13 | 8.1.4、8.2.6 | ✅ |
| HOD-SWRD-PHOENIX-BOOT-00003 | 刷写性能 | HOD-SWAD-PHOENIX-BOOT-00001 | 时序 9.4.13 | 8.7.1 | ✅ |
| HOD-SWRD-PHOENIX-BOOT-00004 | 刷写记录 | HOD-SWAD-PHOENIX-BOOT-00001 | 时序 9.4.13 | 8.7.1 | ✅ |
| HOD-SWRD-PHOENIX-BOOT-00005 | 启动校验与应用跳转 | HOD-SWAD-PHOENIX-BOOT-00001 | 时序 9.1、时序 9.4.13 | 8.7.1 | ✅ |
| HOD-SWRD-PHOENIX-NM-00001 | AUTOSAR CAN 网络管理 | HOD-SWAD-PHOENIX-NM-00001 | 状态机 5.4.4、时序 9.2、时序 9.3 | 8.2.5 | ✅ |
| HOD-SWRD-PHOENIX-NM-00002 | 网络管理时间参数 | HOD-SWAD-PHOENIX-NM-00001 | 状态机 5.4.4、时序 9.2、时序 9.3 | 8.2.5 | ✅ |
| HOD-SWRD-PHOENIX-NM-00003 | 唤醒与休眠 | HOD-SWAD-PHOENIX-NM-00001、HOD-SWAD-PHOENIX-DIA-00001、HOD-SWAD-PHOENIX-PORT-00001、HOD-SWAD-PHOENIX-MSG-00001 | 状态机 5.3、状态机 5.4.4、时序 9.2、时序 9.3 | 8.2.5、8.1.6、8.4.7、8.1.4 | ✅ |
| HOD-SWRD-PHOENIX-NM-00004 | 部分网络（PN） | HOD-SWAD-PHOENIX-NM-00001 | 状态机 5.4.4、时序 9.3 | 8.2.5 | ✅ |
| HOD-SWRD-PHOENIX-SAFE-00001 | 外部看门狗潜伏故障诊断 | HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-SMI-00001、HOD-SWAD-PHOENIX-FLT-00001 | 状态机 5.3、时序 9.1、时序 9.4.16 | 7.4.2、8.4.9、8.4.6、8.2.2、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-SAFE-00002 | 启动 RAM 测试 | HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-SAF-00001 | 时序 9.1、时序 9.4.1 | 8.4.6、8.5.2 | ✅ |
| HOD-SWRD-PHOENIX-SAFE-00003 | 任务执行时间监控 | HOD-SWAD-PHOENIX-OS-00001、HOD-SWAD-PHOENIX-SWD-00001、HOD-SWAD-PHOENIX-MFS-00001 | 时序 9.4.15 | 7.1.2、8.2.1、8.2.3、8.4.6 | ✅ |
| HOD-SWRD-PHOENIX-SAFE-00004 | DFlash 写入后校验 | HOD-SWAD-PHOENIX-NVM-00001、HOD-SWAD-PHOENIX-EEP-00001 | 时序 9.4.14 | 7.4.4、8.2.8、8.4.3 | ✅ |
| HOD-SWRD-PHOENIX-SAFE-00005 | 内核硬件异常处理 | HOD-SWAD-PHOENIX-ISR-00001、HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-PORT-00001 | 时序 9.4.17 | 7.4.7、8.4.4、8.4.6、8.4.7 | ✅ |
| HOD-SWRD-PHOENIX-SAFE-00006 | MCU 安全手册 AoU 落实 | HOD-SWAD-PHOENIX-SMI-00001、HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-SAF-00001、HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-ADC-00001、HOD-SWAD-PHOENIX-HEAT-00001 | 时序 9.1、时序 9.4.1 | 7.4.5、8.2.2、8.4.6、8.5.2、8.4.9、8.4.1、8.1.2 | ✅ |
| HOD-SWRD-PHOENIX-SAFE-00007 | Flash 与 SRAM ECC 使能 | HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-SAF-00001 | 时序 9.1、时序 9.4.1 | 7.3.2、7.4.5、8.4.6、8.5.2 | 🟡 |
| HOD-SWRD-PHOENIX-SAFE-00008 | MPU 内存保护 | HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-OS-00001 | 时序 9.1、时序 9.4.17 | 7.2.5、7.3.2、8.4.6、8.2.1 | ✅ |
| HOD-SWRD-PHOENIX-SAFE-00009 | 安全配置寄存器写保护与自检 | HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-FLT-00001 | 时序 9.1、时序 9.4.1 | 7.4.5、8.4.6、8.1.3 | ✅ |
| HOD-SWRD-PHOENIX-SAFE-00010 | 安全配置寄存器配置检查 | HOD-SWAD-PHOENIX-MFS-00001 | 时序 9.4.1 | 7.4.5、8.4.6 | ✅ |
| HOD-SWRD-PHOENIX-SAFE-00011 | 内部看门狗潜伏故障诊断 | HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-SMI-00001 | 状态机 5.3、时序 9.1、时序 9.4.16 | 7.4.2、8.4.9、8.4.6、8.2.2 | ✅ |
| HOD-SWRD-PHOENIX-SAFE-00012 | MCU 电源欠压监控 | HOD-SWAD-PHOENIX-MCU-00001 | 状态机 5.3 | 7.4.5、8.4.5 | ✅ |
| HOD-SWRD-PHOENIX-SYS-00001 | 软件版本标识 | HOD-SWAD-PHOENIX-LIB-00001、HOD-SWAD-PHOENIX-MSG-00001、HOD-SWAD-PHOENIX-DCM-00001 | 时序 9.4.12 | 8.6.2、8.1.4、8.2.6 | ✅ |
| HOD-SWRD-PHOENIX-SYS-00002 | 总线请求响应时间 | HOD-SWAD-PHOENIX-OS-00001、HOD-SWAD-PHOENIX-DIA-00001、HOD-SWAD-PHOENIX-E2E-00001 | 时序 9.4.11 | 8.2.1、8.1.6、8.1.5 | ✅ |
| HOD-SWRD-PHOENIX-SYS-00003 | 任务最大运行时间 | HOD-SWAD-PHOENIX-OS-00001 | 时序 9.4.15 | 8.2.1 | ✅ |
| HOD-SWRD-PHOENIX-SYS-00004 | 判定参数容差 | HOD-SWAD-PHOENIX-OS-00001 | 时序 9.4.15 | 8.2.1 | ✅ |
| HOD-SWRD-PHOENIX-SYS-00005 | 资源使用率 | HOD-SWAD-PHOENIX-OS-00001、HOD-SWAD-PHOENIX-NVM-00001、HOD-SWAD-PHOENIX-COM-00001 | — | 7.3、7.5、8.2.1、8.2.8、8.2.4 | ✅ |
| HOD-SWRD-PHOENIX-SYS-00006 | CPU 负载 | HOD-SWAD-PHOENIX-OS-00001 | — | 5.6、7.1.3、8.2.1 | ✅ |
| HOD-SWRD-PHOENIX-SYS-00007 | 可靠性 | HOD-SWAD-PHOENIX-WDG-00001、HOD-SWAD-PHOENIX-SWD-00001、HOD-SWAD-PHOENIX-FLT-00001、HOD-SWAD-PHOENIX-HEAT-00001 | 时序 9.4.15 | 8.4.9、8.2.3、8.1.3、8.1.2 | ✅ |
| HOD-SWRD-PHOENIX-SYS-00008 | 可维护性 | HOD-SWAD-PHOENIX-DCM-00001、HOD-SWAD-PHOENIX-DEM-00001、HOD-SWAD-PHOENIX-BOOT-00001 | 时序 9.4.12 | 8.2.6、8.2.7、8.7.1 | ✅ |
| HOD-SWRD-PHOENIX-SYS-00014 | 中断使用约束 | HOD-SWAD-PHOENIX-ISR-00001、HOD-SWAD-PHOENIX-OS-00001 | — | 7.1.1、7.1.3、8.4.4、8.2.1 | ✅ |
| HOD-SWRD-PHOENIX-SYS-00015 | 存储分区 | HOD-SWAD-PHOENIX-MFS-00001、HOD-SWAD-PHOENIX-EEP-00001、HOD-SWAD-PHOENIX-BOOT-00001 | — | 7.3.2、7.2.5、8.4.6、8.4.3、8.7.1 | 🟡 |
| HOD-SWRD-PHOENIX-NVM-00001 | EEPROM 数据校验 | HOD-SWAD-PHOENIX-NVM-00001、HOD-SWAD-PHOENIX-LIB-00001 | 时序 9.4.1、时序 9.4.14 | 8.2.8、8.6.2 | ✅ |
| HOD-SWRD-PHOENIX-NVM-00002 | 应用参数冗余存储 | HOD-SWAD-PHOENIX-NVM-00001 | 时序 9.4.14 | 8.2.8 | ✅ |
| HOD-SWRD-PHOENIX-NVM-00003 | DTC 与诊断数据存储 | HOD-SWAD-PHOENIX-NVM-00001、HOD-SWAD-PHOENIX-DEM-00001、HOD-SWAD-PHOENIX-EEP-00001、HOD-SWAD-PHOENIX-BRQ-00001、HOD-SWAD-PHOENIX-BOOT-00001 | 时序 9.2、时序 9.4.10、时序 9.4.14 | 8.2.8、8.2.7、8.4.3、8.2.9、8.7.1 | 🟡 |
| HOD-SWRD-PHOENIX-NVM-00004 | 标定数据存储 | HOD-SWAD-PHOENIX-HOD-00001 | 时序 9.4.2 | 8.1.1 | ✅ |
