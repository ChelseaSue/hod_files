# hod_files-main软件需求设计 软件需求规格说明书

# 1 引言

## 1.1 目标

本文档定义 HOD Phoenix 离手检测控制器（含方向盘加热与 SWC 方向盘开关采集）的软件需求，作为软件架构设计、软件详细设计、软件编码与软件测试（SWE.2～SWE.6）的输入和验收依据。本文档中的软件需求由系统需求规格说明书逐条派生，并与系统需求、系统架构保持双向可追溯。

## 1.2 范围

本文档适用于 HOD Phoenix 项目 HOD 控制器应用软件与 Bootloader 的需求定义，覆盖：初始化与 MCU 管理、输入采集与输出驱动、方向盘离手检测（HOD）、方向盘加热、HOD 与加热分时复用（TDM）、SWC 开关信号识别与背光调节、电源电压监控、故障诊断与处理、CAN FD/UART 通信、UDS 诊断、Bootloader 刷写、网络管理、非功能需求与非易失性存储。结构件、方向盘 MAT 本体及硬件电路设计不在本文档范围内。

## 1.3 需阅读人员

项目经理、系统工程师、软件架构师、软件开发工程师、软件测试工程师、功能安全工程师、质量保证（SQA）与配置管理（CM）人员。

## 1.4 术语和缩写

| 术语 | 定义 |
|---|---|
| HOD | Hands Off Detection，离手检测 |
| SWC | Steering Wheel Control，方向盘控制（方向盘左/右开关模块）；在整车 CAN 矩阵中亦为本控制器的节点名 |
| SWCLE / SWCRI | 左方向盘开关模块 / 右方向盘开关模块（UART 从节点） |
| MAT | 方向盘加热/感应垫（加热丝兼作感应电极） |
| NTC | 负温度系数热敏电阻，用于 MAT 温度检测 |
| TDM | Time Division Multiplexing，加热与感应分时复用 |
| LDO | 低压差线性稳压器（含外部看门狗功能） |
| LSD / HSD | Low Side Driver / High Side Driver，加热低边/高边驱动 |
| APS | SWC 物理按键（模拟电压编码）采样输入 |
| EP | SWC 上的 EP 按键（东南 SE / 西南 SW） |
| PID | UART 报文保护标识符（低 6 位为 ID，高 2 位为奇偶校验位） |
| CAN FD | Controller Area Network with Flexible Data-rate |
| E2E | End-to-End 通信保护（CRC + 报文计数器） |
| NM | Network Management，网络管理（AUTOSAR CAN NM） |
| UDS | Unified Diagnostic Services（ISO 14229） |
| DoCAN | 基于 CAN 的诊断通信（ISO 15765） |
| DTC / DID / RID | 诊断故障码 / 数据标识符 / 例程标识符 |
| ECC | Error Correction Code，存储器纠错 |
| SNA | Signal Not Available，信号不可用 |
| ASIL / HARA / TARA | 汽车安全完整性等级 / 危害分析与风险评估 / 威胁分析与风险评估 |
| NVM | 非易失性存储（EEPROM/DFlash） |

## 1.5 参考文献

| 缩略词 | 文档名称 | 参考 | 状态 | 版本 |
|---|---|---|---|---|
| SYS | HOD_Phoenix_系统需求规格说明书 | 系统需求，软件需求的派生来源 | 发布 | V0.2（2026-12-20） |
| SA | HOD_Pisces_系统架构设计规格说明书 | 系统架构元素（FBxx）与接口（SYS_EXT/SYS_INT），平台沿用参考 | 发布（沿用参考） | V1.0（2026-07-17） |
| STK | HOD Phoenix-干系人需求规格说明书 | 干系人需求（TMP-STK-SOR-xx / Req-DTC-xxxx） | 发布 | V1.0（20261112） |
| TR-SW | NIO-TR.16.001 Requirement and Test condition of Steering Wheel | 方向盘加热性能试验要求 | 发布 | V4.0 |
| HSI-P | HOD_NIO_Pisces HSI Document | 软硬件接口（沿用参考） | 发布（沿用参考） | V1.0（20260921） |
| HSI-C | R&D-406-Cetus-HOD HSI Document（硬件） | 软硬件接口（沿用参考） | 发布（沿用参考） | V2.1（20250515） |
| CANM | NT3_NIO_CANFD_info_V_3_6_0_Internal_xihua | CAN FD 通信矩阵（本控制器节点名 SWC） | 发布 | V3.6.0 |
| UARTM | Cetus_SWC-UART信号矩阵表 | HOD 与左右 SWC 之间的 UART 通信矩阵 | 发布 | V1.13（20261109） |
| EID | HOD_Cetus_EID | 连接器与引脚定义 | 发布 | V0.3（20241017） |
| BOM | HOD_Phoenix-关键物料清单 | 关键器件型号（MCU/LDO/CAN 收发器等） | 发布 | V1.0 |
| SCH | HOD_Phoenix 原理图 | 硬件电路与器件连接 | 发布 | V1.0 |
| DIAGP | NIO-DOC-DAX-HOD_Pisces Diagnostic Parameters Template（With Bootloader） | 诊断参数：服务、DID、RID、DTC、时间参数 | 发布 | V1.2（20261112） |
| HWBD | HOD_Phoenix_硬件框图；HOD_Pisces 硬件框图 / 电源树 | 硬件架构框图 | 发布 | V1.0 |

## 1.6 适用文件

| 缩略词 | 文档名称 | 参考 | 状态 | 版本 |
|---|---|---|---|---|
| NT3-CAN | NIO-TS-0000001 NT3_CAN_Networking_Specification | CAN 总线需求（SYS-0041） | 引用 | V1.0 |
| NT3-UDS | NIO-TS-0000010 NT3_General_UDS_Diagnostic_Specification | UDS 诊断要求（SYS-0042） | 引用 | V1.1 |
| NT3-DID | NIO-TS-0000004 NT3_UDS_Standardized_Diagnostic_Data_Specification | 标准诊断数据（SYS-0042） | 引用 | V1.1 |
| NT3-FLASH | NIO-TS-0000005 NT3_Flash_Programming_Specification | Bootloader 刷写规范（SYS-0043） | 引用 | V1.1 |
| NM | HOD_Cetus_Network_Management | 网络管理规范（SYS-0044） | 引用 | V1.0（20240927） |
| REL | NIO-TP.20.002-2023 Reliability and Lifetime Specification | 可靠性与寿命（SYS-0049） | 引用 | V3.0 |
| SOR | Cetus_HOD_SOR | 可维护性/法规/尺寸/材料/包装要求（SYS-0050～SYS-0055） | 引用 | V001（20240801） |
| TSR | R&D 405-HOD ALPS_TSR&TSC | 功能安全技术需求（SYS-0059） | 引用 | 【TBD-待补充：TSR&TSC 文档版本】 |
| ISO 11898 | ISO 11898-1 / ISO 11898-5 | CAN 数据链路层 / 物理层 | 引用 | — |
| ISO 14229 / ISO 15765 | UDS / DoCAN | 诊断协议 | 引用 | — |

# 2 产品总览

HOD 控制器安装于方向盘内，检测驾驶员是否手握方向盘，并实现方向盘加热、方向盘左/右开关（SWC）信号采集与背光调节等功能，通过 CAN FD 与整车（ZONE 域控等节点）交互，通过 UART 与左右 SWC 模块交互。

![HOD 控制器造型示意图](srs_images/02_5.2.3.1.HOD造型示意图.png)

![HOD 控制器爆炸图](srs_images/03_5.2.3.2.HOD爆炸图.jpeg)

## 2.1 产品定义

| 项目 | 内容 |
|---|---|
| 项目ID | 500283-A2608A |
| 项目名 | HOD Phoenix |
| 产品名称 | HOD 离手检测控制器（集成方向盘加热、SWC 开关采集与背光调节） |
| 客户 / 平台 | NIO NT3 平台 |
| 整车网络节点名 | SWC（CAN FD） |
| 零部件构成 | HOD 控制器 ×1、方向盘 MAT ×1、方向盘 MAT 甩线 ×1 |
| 工作电压 / 额定电压 | 9～16 V / 14.4 V |
| 工作温度 / 存储温度 | -40～85 ℃ / -40～95 ℃ |
| 加热工作电压 | 11～16 V |
| SWC 供电电流 | ≤85 mA |

## 2.2 功能列表

ASIL 等级在 HARA 完成后填写；备注列给出干系人需求中的功能安全目标等级，供 HARA 参考。

| NO. | 一级功能模块 | 二级功能模块 | 三级功能模块 | ASIL | 备注 |
|---|---|---|---|---|---|
| 01 | 初始化 | 上电/唤醒初始化 | SWC OTA（版本查询、阈值写入） | 【TBD-待 HARA：ASIL 等级】 | SYS-0001、SYS-0002 |
| 02 | 方向盘 HOD 功能 | 离手状态识别 | 空盘基准、阈值/迟滞判定、温度补偿 | 【TBD-待 HARA：ASIL 等级】 | SYS-0003、SYS-0056～SYS-0058；干系人目标 ASIL B |
| 03 | 方向盘 HOD 功能 | 工作模式切换 | Normal / Sleep | 【TBD-待 HARA：ASIL 等级】 | SYS-0004 |
| 04 | 方向盘加热功能 | NTC 温度检测 | 温度换算与上报 | 【TBD-待 HARA：ASIL 等级】 | SYS-0005；干系人目标 QM |
| 05 | 方向盘加热功能 | 加热调节 / 加热关闭 | 开启条件、占空比、关闭条件 | 【TBD-待 HARA：ASIL 等级】 | SYS-0006、SYS-0007；干系人目标 QM |
| 06 | HOD 和加热分时复用 | 200 ms 周期分时 | 加热 150 ms / HOD 50 ms | 【TBD-待 HARA：ASIL 等级】 | SYS-0008 |
| 07 | SWC 模块功能 | SWC 供电 | C4 TS_VCC 控制 | 【TBD-待 HARA：ASIL 等级】 | SYS-0009；干系人目标 ASIL B |
| 08 | SWC 模块功能 | SWC 信号识别 | 左/右开关单键、双键、三键识别 | 【TBD-待 HARA：ASIL 等级】 | SYS-0010、SYS-0011 |
| 09 | SWC 模块功能 | Backlight 亮度调节 | 背光占空比转发 | 【TBD-待 HARA：ASIL 等级】 | SYS-0013 |
| 10 | 故障处理功能 | 电源故障处理 | 供电过低/过高、欠压/过压、LDO 故障 | 【TBD-待 HARA：ASIL 等级】 | SYS-0014～SYS-0017、SYS-0023～SYS-0026、SYS-0031～SYS-0033 |
| 11 | 故障处理功能 | HOD 故障处理 | EEPROM/CPU/感应/参数配置/通信故障 | 【TBD-待 HARA：ASIL 等级】 | SYS-0018～SYS-0022、SYS-0027～SYS-0030 |
| 12 | 故障处理功能 | 加热故障处理 | MAT 开路/短路/过流、过温、NTC 开短路 | 【TBD-待 HARA：ASIL 等级】 | SYS-0034～SYS-0038 |
| 13 | 故障处理功能 | SWC 故障处理 | 硬线故障、按键卡滞、供电短路 | 【TBD-待 HARA：ASIL 等级】 | SYS-0039、SYS-0040、SYS-0012 |
| 14 | CAN 信号处理功能 | CAN FD 收发、E2E | — | 【TBD-待 HARA：ASIL 等级】 | SYS-0041 |
| 15 | CAN 网络管理 | 网络管理状态机 | AUTOSAR NM | 【TBD-待 HARA：ASIL 等级】 | SYS-0044 |
| 16 | UDS 功能 | 诊断服务、DTC | — | 【TBD-待 HARA：ASIL 等级】 | SYS-0042 |
| 17 | Bootloader 功能 | CAN 刷写 | — | 【TBD-待 HARA：ASIL 等级】 | SYS-0043 |

## 2.3 产品背景

HOD 控制器的外部交互对象如下图所示。

```mermaid
flowchart LR
  KL30["整车电源 KL30/KL31"] -->|"B1 Vbat / B3 GND"| HOD["HOD 控制器"]
  HOD <-->|"CAN FD B2/B4"| BUS["整车 CAN FD（ZONE/BCU/诊断仪）"]
  HOD <-->|"A3 HOD MAT / A6 MAT LSD"| MAT["方向盘 MAT（加热丝/感应电极）"]
  MAT -->|"A2 NTC AD"| HOD
  HOD -->|"C4 TS_VCC"| SWCL["左 SWC 模块"]
  HOD -->|"C4 TS_VCC"| SWCR["右 SWC 模块"]
  HOD <-->|"UART C3/C7"| SWCL
  HOD <-->|"UART C2/C6"| SWCR
  SWCL -->|"C1 APS_Switch"| HOD
```

## 2.4 产品变体

系统需求未定义产品变体，本规范按单一产品配置编写，各需求的变体字段为 NA。

# 3 软件总体

## 3.1 软件产品概览

| 项目 | 内容 |
|---|---|
| MCU 型号 | 曦华科技 CVM0129CVLF（LQFP-48，32 位）【TBD-待补充：系统需求 5.6.4 记为 CVM0128SVLF，与关键物料清单/原理图的 CVM0129CVLF 不一致，需确认】 |
| 内核 / 主频 | 【TBD-待补充：MCU 内核类型与系统主频（原理图晶振 X300 为 16 MHz）】 |
| Flash / RAM / EEPROM | 【TBD-待补充：Phoenix MCU 的 PFlash、DFlash/EEPROM、SRAM 容量】 |
| CAN 控制器 / 收发器 | MCU 内置 CAN FD 控制器 / 芯力特 SIT1043QTK |
| 电源 / 外部看门狗 | LEN LN232435AQ1CHR（5 V LDO，带看门狗）；电压检测 NISSHINBO R3152N001A-TR-AE |
| 加热驱动 | ONSEMI NCV68261MTWAITBG 驱动 + MOSFET（NCEAP40P80G、VS4620DP-G、SDM006N04LV） |
| 感应采样 | MCU TOUCH 模块（TK_ADC 通道）采集 MAT 感应数据【TBD-待补充：Phoenix 感应采样方案确认（MCU TOUCH 或外部 Sensor）】 |
| 编译器 / 工具链 | 【TBD-待补充：编译器与版本】 |
| 操作系统 / 基础软件 | 【TBD-待补充：OS 与基础软件（AUTOSAR 或非 AUTOSAR）选型，见软件架构设计】 |
| 调度时基 | 1 ms 定时中断（HSI ISR 表中 LPIT 1 ms 中断） |

## 3.2 软/硬件环境

软件在 MCU 上运行，通过 MCU 外设访问以下硬件资源。MCU 引脚与外设通道分配以 Phoenix 原理图为准【TBD-待补充：Phoenix HSI（MCU 引脚、ADC 通道、定时器/PWM 通道分配）】。

```mermaid
flowchart TB
  subgraph ECU["HOD 控制器"]
    SW["应用软件 / Bootloader"]
    MCU["MCU CVM0129CVLF"]
    LDO["LDO + 外部看门狗"]
    CANT["CAN 收发器 SIT1043"]
    TDM["加热/感应分时复用电路"]
    SWCC["SWC 供电与 UART 电平转换电路"]
    SW --- MCU
    LDO -->|"VDD / RESETB"| MCU
    MCU -->|"5V_EN / INH / 喂狗"| LDO
    MCU <-->|"TXD / RXD / STB"| CANT
    MCU -->|"P_PWM / Heating_control / MCU_IO"| TDM
    TDM -->|"LSD_OC / HSD_OC / 感应信号"| MCU
    MCU -->|"SWC Power Control"| SWCC
    MCU <-->|"UART1 / UART2"| SWCC
    SWCC -->|"APS 电压 / TS_VCC 回采"| MCU
  end
```

| 硬件信号 | ECU 引脚 / 内部网络 | 方向 | 电气特性 | 软件用途 |
|---|---|---|---|---|
| Vbat 供电电压 | B1 / MCU_POWER_AD | 输入（模拟） | 9～16 V 工作，经分压接入 ADC | 电源电压监控、加热与 SWC 供电使能判断 |
| LDO 输出 VDD | VDD / VDDA | 输入（模拟） | 5 V，4.8～5.2 V 为正常 | LDO 过压/欠压诊断 |
| MAT NTC | A2 / MCU_MAI_TM2 | 输入（模拟） | 0～5 V；≥4.87 V 开路，≤0.3 V 短路 | MAT 温度检测、过温保护 |
| MAT 感应（高边） | A3 HOD MAT | 输出 PWM / 感应输入 | 加热 11～16 V/<13 A | 加热输出、感应采集 |
| MAT 低边 | A6 MAT LSD | 输出（低边）/ 感应输入 | 加热回路低边 | 加热低边控制、I/Q 开短路诊断 |
| 加热高边控制 | P_PWM / MCU_IO | 输出（数字） | 高：导通，低：断开 | 加热高边 PWM 与使能 |
| 加热低边控制 | Heating_control | 输出（数字） | 高：导通，低：断开 | 加热低边使能 |
| 低边/高边过流 | LSD_OC / HSD_OC | 输入（中断） | 低电平：过流 | MAT 过流诊断 |
| SWC 物理按键 | C1 APS_Switch / MCU_KEY_AD | 输入（模拟） | 闭合 2.1±0.3 V，断开 3.63±0.3 V，对地短路 1.1±0.3 V，对电源短路/开路 5±0.3 V | 左开关按键确认、SWC 硬线诊断 |
| SWC 供电输出 | C4 TS_VCC / MCU_SBC_OUT | 输出（数字） | 高：供电，低：断开 | SWC 模块供电 |
| SWC 供电回采 | MCU_SWC_POWER_AD | 输入（模拟） | ≤0.5 V 判为对地短路 | SWC 供电短路诊断 |
| 左 SWC UART | C3 TX / C7 RX | 双向 | 19200 bit/s，8 数据位，奇校验，1 停止位 | 左开关状态、阈值、背光 |
| 右 SWC UART | C6 TX / C2 RX | 双向 | 同上 | 右开关状态、阈值、背光 |
| CAN FD | B2 CAN_L / B4 CAN_H，TXD/RXD | 双向 | ISO 11898-1/-5 | 整车通信、诊断、刷写、网络管理 |
| CAN 收发器模式 | CAN_STB（及 EN） | 输出（数字） | 高速模式 / 待机模式 | 通信模式控制 |
| LDO 使能 | 5V_EN | 输出（数字） | 高：关断 LDO 输出，低：保持输出 | LDO 故障时关断 |
| 外部看门狗 | INH / 喂狗脉冲 / RESETB | 输出 / 输出 / 输入 | INH 高：看门狗监控使能 | 程序流监控 |

## 3.3 变体管理

### 3.3.1 硬件变体

系统需求未定义硬件变体，软件对应单一硬件配置。

### 3.3.2 软件变体

系统需求未定义软件变体及变体编码（诊断参数中 0xF100 车辆配置、0xF101 ECU 配置均为不支持），软件不提供变体配置功能。

## 3.4 引导程序

控制器提供 Bootloader，支持基于 CAN（DoCAN）的软件刷写，刷写流程遵循 NT3_Flash_Programming_Specification。已知参数如下：

| 项目 | 内容 |
|---|---|
| 刷写支持 | 支持；刷写文件格式 Hex；需要 Flash Driver |
| 独立标定文件 | 不支持 |
| Driver / App 大小 | Driver 64 KB，App1 192 KB（诊断参数） |
| 刷写时间 | ≤90 s |
| 内存校验算法 | RSA3072 |
| 刷写会话与安全等级 | 编程会话 10 02，安全访问 Level 4（27 07/27 08） |
| Bootloader 版本标识 | DID 0xF150（10 字节） |
| Bootloader 架构、启动校验与跳转条件 | 【TBD-待补充：Bootloader 设计说明（启动有效性校验、APP 跳转条件、刷写中断恢复）】 |

## 3.5 通讯管理

### 3.5.1 CAN FD 通信

控制器在整车 CAN FD 网络中的节点名为 SWC，物理层符合 ISO 11898-5，数据链路层符合 ISO 11898-1，位速率 2 Mbit/s（±0.1%）【TBD-待补充：仲裁段/数据段位速率与采样点，依据 NT3_CAN_Networking_Specification】。

**发送报文**

| 报文名 | ID | 类型 | 周期 | 长度(Byte) | 主要信号 |
|---|---|---|---|---|---|
| SWC_237 | 0x237 | Cyclic | 100 ms | 24 | HODSts_CAN、HODErrSts_CAN、HODRespErr_CAN、StrWhlHeatSts、StrWhlHeatPctSts、StrWhlHeatErr、StrWhlTempInfo、SWCBackLiSts、SWCBackLiBriSts、HOD_237_CRC、HOD_237_MsgCntr |
| SWC_29F | 0x29F | Cyclic | 20 ms | 8 | SWCLe_/SWCRi_ Up/Le/Dwn/Ri/CentPushSwtSts、SWCFailSts、MenuPushSwtSts、NOMICtrlPushSwtSts、Spare01PushSwtSts、SWCLe_/SWCRi_WhlPlsCntr、SWC_29F_CRC、SWC_29F_MsgCntr |
| SWC_4D | 0x04D | Cyclic | 10 ms | 8 | SWCLeSts、SWCRiSts、SWCLe_/SWCRi_BarTopPressed、SWCLe_/SWCRi_BarBtmPressed、SWCRi_BarPos、SWCRi_BarTouch、SWCSE_KeySts、SWCSW_KeySts |
| HOD_Info_02 | 0x7CC | Cyclic | 【TBD-待补充：0x7CC 发送周期（矩阵周期为 0）】 | 64 | 各故障标志（LDO/MAT/NTC/SWC/UART/电源等）、PowerVol、PCBTemp、SensorErr、Touch_FsmState、复位标志、原始感应数据 |
| NM_SWC | 0x52A | NM | 见 3.5.3 | 8 | 网络管理 PDU |
| DIAG_RESP_SWC | 0x6AA | 诊断 | 事件 | 64 | 诊断响应 |

**接收报文**

| 报文名 | ID | 发送方 | 周期 | 长度(Byte) | 主要信号 |
|---|---|---|---|---|---|
| BCU_11E | 0x11E | BCU | 20 ms | 8 | VehSpdSts_Rdnt1、VehSpd_Rdnt1 |
| ZONE_13C | 0x13C | ZONE | 20 ms | 8 | VehStateDetailed、DrvState、OperatorState、ZONE_13C_CRC、ZONE_13C_MsgCntr |
| ZONE_173 | 0x173 | ZONE | 20 ms | 24 | BackLiDutyCycCmd、SWCBLWorkMode、SWCSE_BLWorkMode、SWCSW_BLWorkMode、ComfEna |
| ZONE_238 | 0x238 | ZONE | 100 ms | 64 | HODFuncReq_CAN、StrWhlHeatCmd、StrWhlHeatPctSet、ZONE_238_CRC、ZONE_238_MsgCntr |
| VC_Data_5E0 | 0x5E0 | — | 50 ms | 8 | VC_Data_5E0_Payload、CRC、MsgCntr【TBD-待补充：0x5E0 报文的用途与处理要求】 |
| 0x3B2 / 0x3A9 / 0x288 | 0x3B2 / 0x3A9 / 0x288 | — | — | — | 系统需求用于通信故障判定【TBD-待补充：0x3B2、0x3A9、0x288 在通信矩阵 V3.6.0 中未定义，需补充报文定义】 |
| NM_ZONE_FTM | 0x505 | ZONE_FTM | NM | 8 | 网络管理 PDU |
| DIAG_REQ_SWC / DIAG_REQ_AllECU | 0x62A / 0x601 | 诊断仪 | 事件 | 64 / 8 | 物理寻址 / 功能寻址诊断请求 |

### 3.5.2 UART 通信

HOD 为 UART 主节点，左右 SWC 为从节点；帧头始终由 HOD 发送，应答由报文发送方填充。通信参数：19200 bit/s、8 数据位、1 停止位、奇校验。帧格式：起始字节 0xAA + PID + 8 字节数据 + 校验和 + 结束字节 0xFE。

| 报文名 | ID | PID | 方向 | 类型 | 周期 | 说明 |
|---|---|---|---|---|---|---|
| HOD_10 | 0x10 | 0x50 | HOD→SWCLE | Cycle | 20 ms | 背光占空比、电源模式 PowerSts、背光工作模式 |
| SWCLE_11 | 0x11 | 0x11 | SWCLE→HOD | Cycle | 20 ms | 左开关按键状态 |
| SWCLE_1A | 0x1A | 0x1A | SWCLE→HOD | Event | — | 左开关版本信息 |
| SWCLE_1E | 0x1E | 0x5E | HOD→SWCLE | Event | — | 写入左开关按键阈值 |
| HOD_20 | 0x20 | 0x20 | HOD→SWCRI | Cycle | 20 ms | 背光占空比、电源模式 PowerSts |
| SWCRI_21 | 0x21 | 0x61 | SWCRI→HOD | Cycle | 20 ms | 右开关按键状态 |
| SWCRI_2A | 0x2A | 0x6A | SWCRI→HOD | Event | — | 右开关版本信息 |
| SWCRI_2E | 0x2E | 0x2E | HOD→SWCRI | Event | — | 写入右开关按键阈值 |

### 3.5.3 网络管理

采用 AUTOSAR CAN NM，发送 NM 报文 0x52A（NM_SWC），接收 NM 报文 0x505（NM_ZONE_FTM）。时间参数如下（均可配置）：

| 参数 | 值 | 容差 | 说明 |
|---|---|---|---|
| NM-Timeout Timer | 2000 ms | ±1% | 连续 NM 报文最大等待时间 |
| Repeat Message Timer | 3200 ms | ±1% | Repeat Message 状态持续时间 |
| Wait Bus Sleep Timer | 2000 ms | ±1% | 最后一帧 NM 报文后至 CAN 休眠的时间 |
| Number_ImmediateNM | 5（0～255 可配） | NA | 节点状态迁移后立即发送 NM 报文次数 |
| Time_ImmediateNM_Cycle | 50 ms | ±10% | 立即 NM 报文间隔 |
| Time_NormalNM_Cycle | 640 ms | ±5% | 正常 NM 报文周期 |
| Time_NM_Cycle_Offset | 0～100 ms | ±10% | NM 报文发送偏移 |
| Time_StartNM_TX | 10 ms | ±10% | 至首帧 NM 报文发送的时间 |

### 3.5.4 诊断通信

诊断协议 DoCAN：物理请求 0x62A，响应 0x6AA，功能请求 0x601。应用层与网络层时间参数见 4.11。

## 3.6 软件外部接口及信号映射

| 接口 | 名称 | 类型 | 描述 |
|---|---|---|---|
| A2 | NTC AD | 模拟输入 | MAT NTC 温度采样 |
| A3 | HOD MAT | 加热高边输出 / 感应 | 加热 PWM 输出（高边），HOD 时间片内作为感应通道 |
| A5 | Sensor GND | GND | 传感器地 |
| A6 | MAT LSD | 加热低边 / 感应 | 加热时拉低，感应时悬空并用于 I/Q 诊断 |
| A1 / A4 / C5 | 预留 | — | 软件不使用 |
| B1 | Vbat | 电源输入 | KL30 供电，软件采样电压 |
| B3 | GND | GND | KL31 |
| B2 / B4 | CAN L / CAN H | CAN FD | 整车通信 |
| C1 | APS_Switch | 模拟输入 | SWC 物理按键电压编码 |
| C2 / C6 | 12V RTS_Uart_RX / TX | UART | 右 SWC 通信 |
| C3 / C7 | 12V LTS_Uart_TX / RX | UART | 左 SWC 通信 |
| C4 | TS_VCC | 电源输出 | SWC 模块供电（9～16 V） |
| C8 | TS_GND | GND | SWC 电源地 |
| 0x238 HODFuncReq_CAN | HOD 功能请求 | CAN 输入 | 0x0 Sleep Mode / 0x1 Normal Mode / 0x2 Unused / 0x3 SNA |
| 0x238 StrWhlHeatCmd | 加热请求 | CAN 输入 | 0x0 Heat OFF / 0x1 Heat ON |
| 0x238 StrWhlHeatPctSet | 加热百分比设定 | CAN 输入 | 0～127 %，0x7F 无效；有效加热范围 10～100 |
| 0x13C VehStateDetailed | 整车状态 | CAN 输入 | 0x0 PARKED / 0x1 DRVRDY / 0x2 DRIVING / 0x3 SWUPDATE / 0x4 CHARGING / 0x5 PWRSWAP / 0xF INVALID |
| 0x11E VehSpd_Rdnt1 / VehSpdSts_Rdnt1 | 车速及有效性 | CAN 输入 | 0～360 km/h，因子 0.05625；有效性 0x1 Valid |
| 0x173 BackLiDutyCycCmd | 背光占空比请求 | CAN 输入 | 0～100 %，0x7F 无效 |
| 0x237 HODSts_CAN | 离手状态 | CAN 输出 | 0x0 Hands Off / 0x1 Energy Saving / 0x2 Hands On / 0x3 Hands Not Available / 0x4 Hands On Error / 0xF SNA |
| 0x237 HODErrSts_CAN | HOD 故障状态 | CAN 输出 | 0x0～0xE 故障码，0xF SNA（见 4.9） |
| 0x237 HODRespErr_CAN | HOD 响应错误 | CAN 输出 | 0x0 No Error / 0x1 Error |
| 0x237 StrWhlHeatSts / StrWhlHeatPctSts | 加热状态 / 实际加热百分比 | CAN 输出 | 0x0 OFF / 0x1 ON；0～127 % |
| 0x237 StrWhlHeatErr | 加热故障 | CAN 输出 | 0x0 无故障 / 0x1 加热对地短路 / 0x2 加热对电源短路或开路 / 0x3 感应对地短路 / 0x4 感应对电源短路或开路 / 0x7 Invalid |
| 0x237 StrWhlTempInfo | MAT 温度 | CAN 输出 | -50～205 ℃，偏移 -50 |
| 0x29F / 0x04D 开关信号 | 左/右开关按键状态 | CAN 输出 | 0x0 Not pressed / 0x1 Pressed（0x29F 另有 0x2 Reserved / 0x3 Invalid） |
| 0x29F SWCFailSts | SWC 故障状态 | CAN 输出 | 0x0 Normal / 0x1 Fail |
| 0x04D SWCLeSts / SWCRiSts | 左/右开关有效性 | CAN 输出 | 0x0 valid / 0x1 invalid |
| UART 0x11 / 0x21 | 左/右开关按键状态 | UART 输入 | 0 Not pressed / 1 Pressed / 2 Reserved（部分信号为 Invalid）/ 3 Stuck |
| UART 0x10 / 0x20 | 背光占空比、电源模式 | UART 输出 | BackLiDutyCycCmd 0～100 有效；PowerSts 0 B mode / 1 A mode |
| UART 0x1E / 0x2E | 按键阈值 | UART 输出 | 每键 8 bit 阈值 |

## 3.7 软件功能

### 3.7.1 功能识别

下表的软件功能划分为建议性方案，待软件架构评审确认【TBD-待补充：软件架构 / SWC 分解评审结论】。

| 功能缩写 | 功能名称 | 描述 |
|---|---|---|
| MCU | MCU 管理 | 上电/唤醒初始化、自检、运行期 MCU 安全监控、看门狗 |
| IN | 输入管理 | 电压、温度、按键电压、感应数据、过流信号的采集与物理量换算 |
| OUT | 输出管理 | SWC 供电、加热高/低边、LDO 使能、CAN 收发器模式输出 |
| HOD | 离手检测 | 空盘基准、Hands On/Off 判定、模式切换、温度补偿 |
| HEAT | 方向盘加热 | NTC 温度上报、加热开启/关闭/调节 |
| TDM | 分时复用 | 200 ms 周期内加热与 HOD 时间片调度 |
| SWC | SWC 开关 | SWC 供电、OTA 阈值写入、左/右开关识别、背光调节 |
| PWR | 电源管理 | 供电过低/过高通信关闭、欠压/过压、LDO 供电故障、PowerSts |
| DIAG | 故障管理 | HOD/加热/SWC/通信故障检测、恢复、优先级与 DTC |
| COM | 通信 | CAN FD 收发、E2E、UART 主节点调度与帧校验 |
| UDS | 诊断服务 | UDS 服务、DID、DTC 服务、时间参数 |
| BOOT | 引导程序 | CAN 刷写 |
| NM | 网络管理 | AUTOSAR CAN NM、休眠唤醒 |
| NVM | 非易失存储 | EEPROM/DFlash 数据存储与校验 |
| SYS | 系统级约束 | 跨模块的实时、资源、可靠性等非功能约束 |

### 3.7.2 各功能模式适用性

```mermaid
stateDiagram-v2
  [*] --> Init: 上电 / 唤醒
  Init --> Init: 初始化失败（复位 MCU）
  Init --> Normal: 初始化完成
  Normal --> Degraded: 欠压 6～8.5 V 或过压故障
  Degraded --> Normal: 9～16 V 持续 200 ms
  Normal --> CommOff: 5.7～6 V 或 ≥18 V 持续 1 s
  Degraded --> CommOff: 5.7～6 V 或 ≥18 V 持续 1 s
  CommOff --> Normal: 恢复条件满足
  Normal --> Programming: 诊断请求 10 02
  Programming --> Init: 刷写完成复位
  Normal --> Sleep: 网络管理请求休眠
  Sleep --> Init: 网络唤醒
```

| 功能 | 初始化 Init | 正常 Normal | 欠压/过压 Degraded | 通信关闭 CommOff | 编程 Programming |
|---|---|---|---|---|---|
| MCU | ✓ | ✓ | ✓ | ✓ | Bootloader 运行 |
| IN | ✓ | ✓ | ✓ | ✓ | — |
| OUT | ✓（输出默认禁能） | ✓ | ✓（加热禁能） | ✓（C4 关闭） | — |
| HOD | 保持 Hands Off | ✓ | 输出 Hands Not Available | 停止外发 | — |
| HEAT | 禁能 | ✓ | 禁能 | 禁能 | — |
| TDM | — | ✓（加热请求时） | — | — | — |
| SWC | 版本查询/阈值写入 | ✓ | ✓（PowerSts=B mode） | C4 关闭 | — |
| PWR | — | ✓ | ✓ | ✓ | — |
| DIAG | 上电自检 | ✓ | ✓ | ✓（不外发） | — |
| COM | ✓ | ✓ | ✓ | 停止 CAN 收发 | Bootloader 通信 |
| UDS | — | ✓ | ✓ | — | Bootloader 诊断 |
| NM | ✓ | ✓ | ✓ | — | — |

### 3.7.3 功能间接口

```mermaid
flowchart LR
  IN["IN 输入管理"] --> HOD["HOD 离手检测"]
  IN --> HEAT["HEAT 加热"]
  IN --> PWR["PWR 电源管理"]
  IN --> SWC["SWC 开关"]
  IN --> DIAG["DIAG 故障管理"]
  COM["COM 通信"] -->|"0x238 / 0x13C / 0x173 / 0x11E / UART 0x11 0x21"| HOD
  COM --> HEAT
  COM --> SWC
  COM --> DIAG
  HEAT --> TDM["TDM 分时复用"]
  TDM --> HOD
  TDM --> OUT["OUT 输出管理"]
  SWC --> OUT
  PWR --> OUT
  PWR --> COM
  DIAG --> HOD
  DIAG --> HEAT
  DIAG --> SWC
  HOD -->|"HODSts_CAN"| COM
  HEAT -->|"StrWhlHeatSts / TempInfo"| COM
  SWC -->|"0x29F / 0x04D / UART 0x10 0x20"| COM
  DIAG -->|"HODErrSts / StrWhlHeatErr / SWCFailSts / 0x7CC"| COM
  DIAG --> NVM["NVM 非易失存储"]
  UDS["UDS 诊断服务"] <--> COM
  UDS --> NVM
  NM["NM 网络管理"] <--> COM
  MCU["MCU 管理"] --> DIAG
```

# 4 功能需求

本章需求中的时间参数误差按附录误差要求执行：ms 级 ±1 ms，s 级 ±100 ms；电源电压与 SWC 按键电压 ±0.3 V；温度 ±1 ℃；电流 mA 级 ±10 mA、A 级 ±100 mA（另有标注的除外）。

## 4.1 功能 MCU 管理

### 4.1.1 功能关联

```mermaid
flowchart LR
  RST["上电 / 复位 / 唤醒"] --> MCU["MCU 管理"]
  WDT["外部看门狗(LDO)"] <-->|"INH / 喂狗 / RESETB"| MCU
  MCU -->|"初始化完成 InitDone"| APP["各应用功能"]
  MCU -->|"自检/监控故障"| DIAG["故障管理"]
  MCU -->|"初始化报文初值"| COM["通信"]
```

![初始化状态图](srs_images/05_初始化（SYS-0001）.png)

### 4.1.2 功能输入输出描述

**输入**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| PowerOn/Reset | Event | — | — | 上电、MCU 复位或网络唤醒事件 | 硬件 / NM | MCU |
| RESETB | Boolean | 0/1 | — | 外部看门狗复位输入 | LDO（SYS_INT_10） | MCU |
| SelfTestResult | Struct | — | — | EEPROM、ADC、时钟、看门狗、内核自检结果 | MCU 内部 | MCU |

**输出**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| InitDone | Boolean | 0/1 | — | 初始化完成标志 | MCU | HOD/HEAT/SWC/PWR/DIAG |
| WDT_INH / WDT_Pulse | Boolean | 0/1 | — | 外部看门狗使能与喂狗脉冲 | MCU | LDO（SYS_INT_02/SYS_INT_11） |
| McuFaultInfo | Struct | — | — | EEPROM/ROM/看门狗/CPU/TOUCH/ADC/时钟/ECC/寄存器故障 | MCU | DIAG |

### 4.1.3 功能需求

**HOD-SWRD-PHOENIX-MCU-00001　上电初始化动作**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-MCU-00001 |
| 标题 | 上电初始化动作 |
| 描述 | 控制器上电或经网络管理唤醒后，MCU 管理模块应执行初始化：①CAN 网络初始化并将 CAN 收发器置于高速（正常）模式；②保持 C4（TS_VCC）SWC 供电输出禁能；③禁能加热输出并置 0x237 StrWhlHeatSts=0x0（Heat OFF）；④启动 HOD 2.5 s 空盘基准采集计时并保持 0x237 HODSts_CAN=0x0（Hands Off）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | MCU 管理 |
| 验证标准 | 上电后监测：首帧 0x237 中 StrWhlHeatSts=0x0、HODSts_CAN=0x0；初始化期间 C4 输出低电平、加热高/低边均关断；CAN 收发器处于高速模式且能正常收发。 |
| 覆盖需求 | SYS-0001 |
| 覆盖系统架构 | FB01, FB03, SYS_INT_06, SYS_EXT_12 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-MCU-00002　初始化期间报文外发初值**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-MCU-00002 |
| 标题 | 初始化期间报文外发初值 |
| 描述 | 初始化过程中软件应按 CAN 通信矩阵开始外发报文；每条报文的第一帧有效报文中，能获取真实值的信号按真实值输出，不能获取真实值的信号按通信矩阵定义的初始值输出。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | MCU 管理 |
| 验证标准 | 上电后抓取各外发报文首帧，逐信号核对：已采集到的信号为真实值，其余为矩阵初始值（如 StrWhlTempInfo 未获取时为 0xFF）。 |
| 覆盖需求 | SYS-0001, SYS-0041 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-MCU-00003　初始化失败复位重试**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-MCU-00003 |
| 标题 | 初始化失败复位重试 |
| 描述 | 若初始化失败，软件应复位 MCU 并重新执行初始化，直至初始化成功或控制器断电。初始化失败的判定条件【TBD-待补充：初始化失败判定条件（外设初始化返回错误、时钟未锁定等）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | MCU 管理 |
| 验证标准 | 故障注入使初始化步骤失败，观测 MCU 复位并重新进入初始化；去除故障后初始化完成并正常工作。 |
| 覆盖需求 | SYS-0001 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-MCU-00004　复位后重新初始化**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-MCU-00004 |
| 标题 | 复位后重新初始化 |
| 描述 | MCU 因任意原因复位后，软件应重新执行 HOD-SWRD-PHOENIX-MCU-00001 规定的全部初始化动作及 HOD 2.5 s 空盘基准采集。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | MCU 管理 |
| 验证标准 | 运行中分别通过看门狗超时、软件复位、外部 RESETB 触发复位，检查复位后初始化动作与上电时一致。 |
| 覆盖需求 | SYS-0001 |
| 覆盖系统架构 | FB01, FB02, SYS_INT_10 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-MCU-00005　上电自检**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-MCU-00005 |
| 标题 | 上电自检 |
| 描述 | 初始化完成后软件应执行一次自检，并将结果提供给故障管理模块：①连续 3 次读取 EEPROM 数据并校验 checksum；②连续 3 次检测 ADC 数据转换时间（<2 ms 为正常）及 1 V 参考电压（误差 ±3%）；③连续 3 次检测 MCU 晶振电压与内部稳压器状态；④连续 3 次比对看门狗时钟与 LPIT 时钟的频率倍数。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | MCU 管理 |
| 验证标准 | 分别注入 EEPROM 校验错误、ADC 转换超时/参考电压偏差、时钟异常、时钟倍数异常，检查自检结果按条目置位；无注入时全部正常。 |
| 覆盖需求 | SYS-0018, SYS-0019, SYS-0020 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-MCU-00006　运行期 MCU 安全监控**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-MCU-00006 |
| 标题 | 运行期 MCU 安全监控 |
| 描述 | MCU 运行期间软件应周期（200 ms 统计窗口）执行以下监控并将结果提供给故障管理模块：①TOUCH 模块故障，200 ms 内 1 次即报告；②ADC 模块故障，200 ms 内 3 次；③SOSC 时钟监控异常，200 ms 内累计 3 次；④PLL 时钟监控异常，200 ms 内累计 3 次；⑤Flash 读 ECC 多 bit 错误，200 ms 内 3 次；⑥寄存器写入值与回读值不一致，200 ms 内 3 次；⑦上电内核自检失败 1 次，或周期（200 ms）内核检测连续 1 次错误。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | MCU 管理 |
| 验证标准 | 按条目逐一注入故障并计数，验证达到次数阈值时报告、未达阈值时不报告，统计窗口为 200 ms。 |
| 覆盖需求 | SYS-0018, SYS-0020, SYS-0021 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-MCU-00007　外部看门狗管理**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-MCU-00007 |
| 标题 | 外部看门狗管理 |
| 描述 | 软件应在初始化后通过 INH 使能 LDO 外部看门狗，并周期翻转喂狗信号；当软件异常未能按时喂狗时，外部看门狗经 RESETB 复位 MCU。喂狗周期与超时窗口【TBD-待补充：LN232435 外部看门狗的喂狗周期与超时窗口（平台参考值为 5 ms 翻转）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | MCU 管理 |
| 验证标准 | 正常运行时 RESETB 无复位；人为停止喂狗后在看门狗超时时间内 MCU 被复位，复位后重新初始化。 |
| 覆盖需求 | SYS-0018 |
| 覆盖系统架构 | FB01, FB02, SYS_INT_02, SYS_INT_10, SYS_INT_11 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-MCU-00008　内部看门狗程序流监控**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-MCU-00008 |
| 标题 | 内部看门狗程序流监控 |
| 描述 | 软件应使能 MCU 内部看门狗（WDOG）监控程序流；检测到看门狗超时时复位 MCU，并将看门狗故障报告给故障管理模块。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | MCU 管理 |
| 验证标准 | 注入任务卡死，验证内部看门狗超时后 MCU 复位；故障管理可读取看门狗复位原因。 |
| 覆盖需求 | SYS-0018 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

## 4.2 功能 输入管理

### 4.2.1 功能关联

```mermaid
flowchart LR
  B1["B1 Vbat"] --> IN["输入管理"]
  VDD["LDO VDD"] --> IN
  NTC["A2 NTC"] --> IN
  APS["C1 APS"] --> IN
  C4["C4 回采"] --> IN
  SEN["MAT 感应 A3/A6"] --> IN
  OC["LSD_OC / HSD_OC"] --> IN
  IN --> PWR["电源管理"]
  IN --> HEAT["加热"]
  IN --> HOD["离手检测"]
  IN --> SWC["SWC 开关"]
  IN --> DIAG["故障管理"]
```

### 4.2.2 功能输入输出描述

**输入**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| B1_Vbat_AD | ADC | 0～4095 | LSB | B1 供电电压分压采样 | B1（SYS_EXT_05） | IN |
| VDD_AD | ADC | 0～4095 | LSB | LDO 输出电压采样 | VDD（SYS_INT_03） | IN |
| NTC_AD | ADC | 0～4095 | LSB | MAT NTC 分压采样 | A2（SYS_EXT_03） | IN |
| APS_AD | ADC | 0～4095 | LSB | SWC 物理按键电压采样 | C1（SYS_EXT_09 / SYS_INT_12） | IN |
| SwcPwr_AD | ADC | 0～4095 | LSB | C4 输出电压回采 | C4（SYS_EXT_12） | IN |
| MatSenseRaw | 数字量 | 【TBD-待补充：感应数据量程】 | — | MAT 感应原始数据（I/Q 分量） | MAT 感应通道（SYS_EXT_01/02） | IN |
| LSD_OC / HSD_OC | Boolean | 0/1 | — | 加热低边/高边过流信号（低有效） | SYS_INT_16 / SYS_INT_17 | IN |

**输出**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| Vbat_Phy | uint16 | 0～40.0 | V | B1 供电电压物理值（分辨率 0.1 V） | IN | PWR/HEAT/SWC/DIAG |
| Vdd_Phy | uint16 | 0～6.00 | V | LDO 输出电压物理值 | IN | PWR |
| MatNtcVolt / MatNtcTemp | uint16 / sint16 | 0～5 V / -50～205 | V / ℃ | MAT NTC 电压与温度 | IN | HEAT/DIAG/HOD |
| ApsVolt / ApsState | uint16 / enum | 0～5 V | V | C1 电压及区间状态（闭合/断开/对地短路/对电源短路或开路/区间外） | IN | SWC/DIAG |
| SwcPwrVolt | uint16 | 0～16 | V | C4 输出回采电压 | IN | DIAG |
| MatSense_I / MatSense_Q / MatCapDelta | uint16 | 【TBD-待补充：感应数据量程】 | — | 感应 I/Q 分量与处理后电容变化量 | IN | HOD/DIAG |
| LsdOcCnt / HsdOcFlag | uint8 / Boolean | — | — | 低边过流中断计数、高边过流标志 | IN | DIAG |

### 4.2.3 功能需求

**HOD-SWRD-PHOENIX-IN-00001　B1 供电电压采样**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-IN-00001 |
| 标题 | B1 供电电压采样 |
| 描述 | 输入管理模块应周期采样 B1（Vbat）供电电压，按硬件分压电路换算为物理值（单位 V，分辨率 0.1 V），采样周期不大于 10 ms，在 6～18.5 V 范围内换算误差不超过 ±0.3 V；对采样值进行滤波后提供给电源管理、加热、SWC 与故障管理模块。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | IN |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 输入管理 |
| 验证标准 | 台架上将 B1 电压按 0.1 V 步进扫描 5～20 V，读取 Vbat_Phy（或 0x7CC PowerVol），误差在 ±0.3 V 以内；采样周期测量不大于 10 ms。 |
| 覆盖需求 | SYS-0006, SYS-0007, SYS-0009, SYS-0014, SYS-0015, SYS-0016, SYS-0017, SYS-0023, SYS-0024, SYS-0025, SYS-0026 |
| 覆盖系统架构 | FB01, SYS_EXT_05 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-IN-00002　LDO 输出电压采样**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-IN-00002 |
| 标题 | LDO 输出电压采样 |
| 描述 | 输入管理模块应周期采样 LDO 输入到 MCU 的电压（VDD），换算为物理值，采样周期不大于 10 ms，供 LDO 过压（>5.2 V）、欠压（<4.8 V）判定使用。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | IN |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 输入管理 |
| 验证标准 | 调节 VDD 输入（或注入 ADC 值）4.3～5.6 V，检查 Vdd_Phy 与实际值一致，边界 4.8 V/5.2 V 判定正确。 |
| 覆盖需求 | SYS-0031, SYS-0032, SYS-0033 |
| 覆盖系统架构 | FB01, FB02, SYS_INT_03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-IN-00003　MAT NTC 温度采样与换算**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-IN-00003 |
| 标题 | MAT NTC 温度采样与换算 |
| 描述 | 输入管理模块应周期采样 A2（MAT NTC）电压，按 NTC 阻值-温度特性换算为温度（-50～205 ℃，误差 ±1 ℃），并同时提供电压值用于开路（≥4.87 V）、短路（≤0.3 V）与正常区间（[0.38 V, 4.87 V)）判定。NTC 特性数据【TBD-待补充：MAT NTC 型号与 R-T 曲线（原理图标注“3 号曲线”）及分压电阻参数】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | IN |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 输入管理 |
| 验证标准 | 在恒温箱中以 -40、0、25、65、85 ℃ 等点比对 StrWhlTempInfo 与参考温度，误差 ≤±1 ℃；模拟 A2 开路/短路时电压判定正确。 |
| 覆盖需求 | SYS-0005, SYS-0034, SYS-0037, SYS-0038 |
| 覆盖系统架构 | FB01, SYS_EXT_03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-IN-00004　C1 物理按键电压采样与区间判定**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-IN-00004 |
| 标题 | C1 物理按键电压采样与区间判定 |
| 描述 | 输入管理模块应周期（不大于 10 ms）采样 C1（APS_Switch）电压并判定区间：按键闭合 2.1±0.3 V；按键断开 3.63±0.3 V；对地短路 1.1±0.3 V；对电源短路/开路 5±0.3 V；其余为区间外。采样电阻与采样电压结果不一致时以采样电压为准。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | IN |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 输入管理 |
| 验证标准 | 以可调电源/电阻箱在各区间中心值与边界值（±0.3 V）施加电压，检查 ApsState 判定正确。 |
| 覆盖需求 | SYS-0010, SYS-0011, SYS-0039 |
| 覆盖系统架构 | FB01, FB06, SYS_EXT_09, SYS_INT_12 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-IN-00005　C4 SWC 供电输出电压回采**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-IN-00005 |
| 标题 | C4 SWC 供电输出电压回采 |
| 描述 | 输入管理模块应周期（不大于 10 ms）回采 C4（TS_VCC）输出电压，供 SWC 供电对地短路（≤0.5 V）判定与恢复（>0.5 V）判定使用。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | IN |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 输入管理 |
| 验证标准 | C4 使能后分别将其对地短路与恢复，检查 SwcPwrVolt 跨越 0.5 V 阈值的判定正确。 |
| 覆盖需求 | SYS-0040, SYS-0012 |
| 覆盖系统架构 | FB01, SYS_EXT_12 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-IN-00006　MAT 感应数据采集**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-IN-00006 |
| 标题 | MAT 感应数据采集 |
| 描述 | 在 HOD 时间片内（加热输出关断后），输入管理模块应采集 MAT 感应通道（A3 HOD MAT / A6 MAT LSD）数据，输出 I、Q 分量（用于 MAT 开路/短路诊断）和经处理的电容变化量（用于离手判定）；加热时间片内不采集感应数据。采集方式与数据格式【TBD-待补充：Phoenix 感应采样实现方式（MCU TOUCH 通道配置或外部 Sensor）及 I/Q 数据格式】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | IN |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 输入管理 |
| 验证标准 | 空盘、单指、三指及双手握持等工况下记录 MatCapDelta 与 I/Q 数据，数据随握持面积单调变化；MAT 开路/短路时 I/Q 落入对应判定区。 |
| 覆盖需求 | SYS-0003, SYS-0006, SYS-0034, SYS-0035, SYS-0036 |
| 覆盖系统架构 | FB01, FB04, FB05, SYS_EXT_01, SYS_EXT_02, SYS_INT_07, SYS_INT_13 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-IN-00007　加热过流信号检测**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-IN-00007 |
| 标题 | 加热过流信号检测 |
| 描述 | 输入管理模块应以外部中断方式检测加热低边过流（LSD_OC）与高边过流（HSD_OC）信号（低电平表示过流），对 MAT 低边过流中断进行连续计数，并将计数与高边过流标志提供给故障管理模块；过流阈值 20 A 由硬件电路实现。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | IN |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 输入管理 |
| 验证标准 | 注入 LSD_OC/HSD_OC 低电平脉冲，检查中断响应与计数正确，连续 3 次低边过流时故障管理得到对应事件。 |
| 覆盖需求 | SYS-0021, SYS-0034, SYS-0036 |
| 覆盖系统架构 | FB01, FB05, SYS_INT_16, SYS_INT_17 |
| 发布计划 | B样 |

## 4.3 功能 输出管理

### 4.3.1 功能关联

```mermaid
flowchart LR
  SWC["SWC 开关"] --> OUT["输出管理"]
  PWR["电源管理"] --> OUT
  TDM["分时复用"] --> OUT
  HEAT["加热"] --> OUT
  NM["网络管理"] --> OUT
  OUT -->|"SWC Power Control"| C4["C4 TS_VCC"]
  OUT -->|"P_PWM / MCU_IO / Heating_control"| HT["加热高/低边"]
  OUT -->|"5V_EN"| LDO["LDO"]
  OUT -->|"CAN_STB"| CANT["CAN 收发器"]
```

### 4.3.2 功能输入输出描述

**输入**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| SwcPwrReq | Boolean | 0/1 | — | SWC 供电使能请求 | SWC/PWR/DIAG | OUT |
| HeatOutReq / HeatDuty | Boolean / uint8 | 0/1，0～100 | % | 加热输出请求与占空比 | TDM/HEAT | OUT |
| HeatInhibit | Boolean | 0/1 | — | 加热禁能请求（故障/电压） | DIAG/PWR/HEAT | OUT |
| LdoOffReq | Boolean | 0/1 | — | 关断 LDO 请求 | PWR | OUT |
| CanTrcvMode | enum | Normal/Standby | — | CAN 收发器模式请求 | MCU/NM | OUT |

**输出**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| SWC Power Control | 数字 | H/L | — | C4 供电控制，高：供电 | OUT | SYS_INT_15 / SYS_EXT_12 |
| P_PWM / MCU_IO | PWM / 数字 | 5 Hz，0～100% | % | 加热高边 PWM 与高边使能 | OUT | SYS_INT_08 / SYS_INT_18 → A3 |
| Heating_control | 数字 | H/L | — | 加热低边控制，高：导通 | OUT | SYS_INT_09 → A6 |
| 5V_EN | 数字 | H/L | — | 高：关断 LDO 输出 | OUT | SYS_INT_01 |
| CAN_STB | 数字 | H/L | — | CAN 收发器模式 | OUT | SYS_INT_06 |

### 4.3.3 功能需求

**HOD-SWRD-PHOENIX-OUT-00001　SWC 供电输出控制**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-OUT-00001 |
| 标题 | SWC 供电输出控制 |
| 描述 | 输出管理模块应根据 SWC 供电使能请求控制 C4（TS_VCC）：请求使能时 SWC Power Control 输出高电平，请求禁能时输出低电平；上电及复位后默认禁能。电源管理或故障管理的禁能请求优先于使能请求。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | OUT |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 输出管理 |
| 验证标准 | 分别给出使能/禁能请求及禁能优先组合，测量 C4 输出电平与请求一致；上电默认 C4 为低。 |
| 覆盖需求 | SYS-0001, SYS-0009, SYS-0014, SYS-0015, SYS-0016, SYS-0017 |
| 覆盖系统架构 | FB01, FB06, SYS_EXT_12, SYS_INT_15 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-OUT-00002　加热输出驱动**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-OUT-00002 |
| 标题 | 加热输出驱动 |
| 描述 | 输出管理模块应按加热请求驱动加热回路：加热使能时 A6（MAT LSD）低边导通（拉低），A3（HOD MAT）高边输出频率 5 Hz 的 PWM，占空比由加热模块给定；加热禁能时高边停止 PWM 输出、低边断开（A6 悬空），供感应采集使用。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | OUT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 输出管理 |
| 验证标准 | 示波器测量 A3/A6：加热使能时 A3 为 5 Hz PWM 且占空比与请求一致（误差 ±1%），A6 为低；禁能时 A3 无输出、A6 悬空。 |
| 覆盖需求 | SYS-0006, SYS-0007, SYS-0008 |
| 覆盖系统架构 | FB01, FB05, SYS_EXT_01, SYS_EXT_02, SYS_INT_08, SYS_INT_09, SYS_INT_18 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-OUT-00003　加热输出强制关断**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-OUT-00003 |
| 标题 | 加热输出强制关断 |
| 描述 | 当存在加热禁能请求（过压故障、MAT 开路/短路/过流故障、加热过温或 NTC 开短路故障、加热关闭条件）时，输出管理模块应关断加热高边与低边输出，且加热禁能请求优先于加热请求；关断响应时间【TBD-待补充：加热关断最大响应时间】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | OUT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 输出管理 |
| 验证标准 | 加热进行中分别注入各禁能条件，测量 A3 PWM 停止与 A6 断开的时刻，满足响应时间要求；禁能期间加热请求不生效。 |
| 覆盖需求 | SYS-0025, SYS-0035, SYS-0036, SYS-0037 |
| 覆盖系统架构 | FB01, FB05, SYS_INT_08, SYS_INT_09, SYS_INT_18 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-OUT-00004　LDO 关断控制**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-OUT-00004 |
| 标题 | LDO 关断控制 |
| 描述 | 输出管理模块应在电源管理模块请求时将 5V_EN 置高电平以关断 LDO 输出；无请求时 5V_EN 保持低电平（LDO 保持输出）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | OUT |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 输出管理 |
| 验证标准 | 模拟 LDO 过压/欠压确认，测量 5V_EN 在确认后 150～200 ms 内变为高电平；正常时为低电平。 |
| 覆盖需求 | SYS-0032, SYS-0033 |
| 覆盖系统架构 | FB01, FB02, SYS_INT_01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-OUT-00005　CAN 收发器模式控制**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-OUT-00005 |
| 标题 | CAN 收发器模式控制 |
| 描述 | 输出管理模块应控制 CAN 收发器工作模式：初始化及正常通信时置为高速（正常）模式，网络管理进入总线休眠时置为待机模式。CAN_STB/EN 的有效电平【TBD-待补充：SIT1043 STB/EN 引脚有效电平（系统架构与 HSI 描述相反）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | OUT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 输出管理 |
| 验证标准 | 上电后测量收发器模式引脚为正常模式电平且能收发；总线休眠后为待机模式电平，总线唤醒后恢复正常模式。 |
| 覆盖需求 | SYS-0001, SYS-0044 |
| 覆盖系统架构 | FB01, FB03, SYS_INT_06 |
| 发布计划 | B样 |

## 4.4 功能 离手检测

### 4.4.1 功能关联

```mermaid
flowchart LR
  IN["输入管理（感应数据/MAT 温度）"] --> HOD["离手检测"]
  COM["通信（0x238 HODFuncReq_CAN）"] --> HOD
  TDM["分时复用（HOD 时间片）"] --> HOD
  DIAG["故障管理（HOD 故障状态）"] --> HOD
  MCU["MCU 管理（InitDone）"] --> HOD
  HOD -->|"0x237 HODSts_CAN"| COM2["通信"]
```

![离手状态识别状态图](srs_images/07_离手状态识别（SYS-0003）.png)

### 4.4.2 功能输入输出描述

**输入**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| MatCapDelta | uint16 | 【TBD-待补充：感应数据量程】 | — | 处理后的电容变化量 | IN | HOD |
| HODFuncReq_CAN | enum | 0x0～0x3 | — | 0x0 Sleep Mode / 0x1 Normal Mode / 0x2 Unused / 0x3 SNA | 0x238 | HOD |
| HodSlotActive | Boolean | 0/1 | — | 当前处于 HOD 时间片 | TDM | HOD |
| HodFaultSts | enum | — | — | HOD 功能故障状态及对应 HODSts 输出要求 | DIAG | HOD |
| MatNtcTemp | sint16 | -50～205 | ℃ | MAT 温度（温度补偿） | IN | HOD |

**输出**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| HODSts_CAN | enum | 0x0～0xF | — | 0x0 Hands Off / 0x2 Hands On / 0x3 Hands Not Available 等 | HOD | 0x237 |

### 4.4.3 功能需求

**HOD-SWRD-PHOENIX-HOD-00001　初始化 2.5 s 空盘基准采集**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HOD-00001 |
| 标题 | 初始化 2.5 s 空盘基准采集 |
| 描述 | 自初始化开始计时 2.5 s 内，HOD 模块应采集方向盘空盘基准值并保持 0x237 HODSts_CAN=0x0（Hands Off）；若该 2.5 s 内驾驶员持握方向盘后松开，2.5 s 后应正常反馈离手感应状态。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 离手检测 |
| 验证标准 | 上电后 2.5 s 内持握再松开，2.5 s 内 HODSts_CAN 始终为 0x0；2.5 s 后持握能正确输出 0x2。 |
| 覆盖需求 | SYS-0001, SYS-0003 |
| 覆盖系统架构 | FB01, FB04 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HOD-00002　初始化期间持续持握处理**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HOD-00002 |
| 标题 | 初始化期间持续持握处理 |
| 描述 | 若从初始化开始驾驶员持握方向盘超过 2.5 s，HOD 模块应在持握期间保持 HODSts_CAN=0x0（Hands Off），直到驾驶员松开且方向盘保持空盘状态超过 100 ms 后，再恢复正常反馈离手感应状态。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 离手检测 |
| 验证标准 | 持握方向盘上电并保持 5 s，HODSts_CAN 保持 0x0；松开 100 ms 后恢复正常识别，再次持握输出 0x2。 |
| 覆盖需求 | SYS-0001 |
| 覆盖系统架构 | FB01, FB04 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HOD-00003　Hands On 判定**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HOD-00003 |
| 标题 | Hands On 判定 |
| 描述 | 当 2.5 s 初始化计时结束、收到 0x238 HODFuncReq_CAN=0x1（Normal Mode）且 HOD 功能无故障时，若处理后的电容变化量 ≥ Hands On 阈值（对应三指握持的电容变化量），HOD 模块应置 HODSts_CAN=0x2（Hands On）。阈值【TBD-待补充：Hands On 阈值标定值】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 离手检测 |
| 验证标准 | Normal Mode 下按标定手势表执行三指及以上握持，HODSts_CAN 输出 0x2；单指触碰不输出 0x2。 |
| 覆盖需求 | SYS-0003, SYS-0004 |
| 覆盖系统架构 | FB01, FB04 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HOD-00004　Hands Off 判定（迟滞）**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HOD-00004 |
| 标题 | Hands Off 判定（迟滞） |
| 描述 | 在 Normal Mode 且 HOD 功能无故障时，若处理后的电容变化量 < Hands On 阈值 − 迟滞范围，HOD 模块应置 HODSts_CAN=0x0（Hands Off）；电容变化量处于迟滞区间内时保持上一状态。迟滞范围【TBD-待补充：迟滞范围标定值】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 离手检测 |
| 验证标准 | 注入电容变化量在阈值附近往返扫描，验证上升沿 ≥阈值切换为 0x2，下降沿 <阈值−迟滞切换为 0x0，迟滞区间内状态不抖动。 |
| 覆盖需求 | SYS-0003 |
| 覆盖系统架构 | FB01, FB04 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HOD-00005　Sleep Mode 与 Normal Mode 切换**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HOD-00005 |
| 标题 | Sleep Mode 与 Normal Mode 切换 |
| 描述 | 初始化完成且 HOD 功能无故障时：收到 0x238 HODFuncReq_CAN=0x0（Sleep Mode）时，HOD 模块应置 HODSts_CAN=0x0（Hands Off），并保持对检测通道的数据采集；收到 HODFuncReq_CAN=0x1（Normal Mode）时，按 Hands On/Off 判定结果设置 HODSts_CAN。Sleep Mode 下收到加热请求时仍按分时复用方式加热。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 离手检测 |
| 验证标准 | 持握方向盘时切换 HODFuncReq_CAN 0x1→0x0→0x1，HODSts_CAN 依次为 0x2→0x0→0x2；Sleep Mode 期间感应采集持续进行。 |
| 覆盖需求 | SYS-0004 |
| 覆盖系统架构 | FB01, FB03, FB04 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HOD-00006　HODFuncReq_CAN 无效值与未接收处理**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HOD-00006 |
| 标题 | HODFuncReq_CAN 无效值与未接收处理 |
| 描述 | 收到 HODFuncReq_CAN=0x2（Unused）或 0x3（SNA），或上电后尚未收到 0x238 报文时，HOD 模块的处理策略【TBD-待补充：HODFuncReq_CAN 无效值/未接收时的 HODSts_CAN 输出策略】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 离手检测 |
| 验证标准 | 分别发送 0x2、0x3 及不发送 0x238，检查 HODSts_CAN 输出符合确定后的策略。 |
| 覆盖需求 | SYS-0004 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HOD-00007　HOD 功能故障时停止识别输出**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HOD-00007 |
| 标题 | HOD 功能故障时停止识别输出 |
| 描述 | 当存在 HOD 功能故障（HOD EEPROM、ROM、看门狗、CPU、感应、电源欠压、电源过压、HOD 参数配置、通信、加热、SWC 左模块/供电、SWC 右模块/供电故障之一）时，HOD 模块应停止按离手识别结果输出，HODSts_CAN 按故障管理模块对应需求给定的值输出；故障恢复后恢复正常识别。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 离手检测 |
| 验证标准 | 逐项注入上述故障，检查 HODSts_CAN 不再随握持变化并按故障管理需求输出；故障恢复后识别恢复。 |
| 覆盖需求 | SYS-0003, SYS-0004 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HOD-00008　标定手势识别性能**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HOD-00008 |
| 标题 | 标定手势识别性能 |
| 描述 | HOD 识别结果应满足标定手势要求：No.0 空盘、No.1/No.2 单指（7:00 内侧/外侧）必须识别为 Hands Off（优先级 1）；No.3～No.6 二指/三指为 Hands On（灰区，优先级 3）；No.7～No.13（四指、单手 1:00/3:00、单手+触碰车架、双手、最大接触）应识别为 Hands On。干手条件下 HOD 应正确识别三指及以上握持方向盘的状态。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 离手检测 |
| 验证标准 | 按标定手势表逐项测试（每项重复次数【TBD-待补充：标定验证样本数与通过率判据】），优先级 1 项目 100% 符合期望结果。 |
| 覆盖需求 | SYS-0056, TMP-STK-SOR-5.11-02 |
| 覆盖系统架构 | FB01, FB04 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HOD-00009　湿手与手套识别性能**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HOD-00009 |
| 标题 | 湿手与手套识别性能 |
| 描述 | HOD 在干手、湿手、戴手套时均应满足识别要求：湿手识别性能与干手相同；PE 手套（0.008～0.045 mm）、橡胶手套（0.08～2 mm）、皮手套（1.2～1.4 mm）与无手套性能要求相同；棉手套（2～3 mm）五指及以上握持场景可准确检测。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 离手检测 |
| 验证标准 | 分别在湿手及四类手套条件下执行标定手势测试，结果满足上述要求。 |
| 覆盖需求 | SYS-0057, TMP-STK-SOR-5.11-03, TMP-STK-SOR-5.11-04 |
| 覆盖系统架构 | FB01, FB04 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HOD-00010　加热场景温度补偿**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HOD-00010 |
| 标题 | 加热场景温度补偿 |
| 描述 | HOD 模块应基于 MAT 温度对感应数据进行温度补偿，保证加热与非加热场景下识别结果一致，且在 85 ℃ 环境温度下空盘不得误报 Hands On。补偿算法与参数【TBD-待补充：温度补偿标定数据】。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 离手检测 |
| 验证标准 | 在 -40/23/85 ℃ 环境及加热工况下重复标定手势测试，结果一致；85 ℃ 空盘连续监测期间 HODSts_CAN 不出现 0x2。 |
| 覆盖需求 | SYS-0058, SYS-0003 |
| 覆盖系统架构 | FB01, FB04 |
| 发布计划 | B样 |

## 4.5 功能 方向盘加热

### 4.5.1 功能关联

```mermaid
flowchart LR
  COM["通信（0x238 StrWhlHeatCmd/PctSet、0x13C）"] --> HEAT["方向盘加热"]
  IN["输入管理（Vbat、MAT 温度）"] --> HEAT
  DIAG["故障管理（加热故障）"] --> HEAT
  HEAT -->|"加热请求 / 占空比"| TDM["分时复用"]
  HEAT -->|"StrWhlHeatSts / PctSts / TempInfo"| COM2["通信 0x237"]
```

### 4.5.2 功能输入输出描述

**输入**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| StrWhlHeatCmd | enum | 0x0/0x1 | — | 加热请求 Heat OFF / Heat ON | 0x238 | HEAT |
| StrWhlHeatPctSet | uint8 | 0～127（0x7F 无效） | % | 加热百分比设定，有效加热范围 10～100 | 0x238 | HEAT |
| VehStateDetailed | enum | 0x0～0xF | — | 整车状态 | 0x13C | HEAT |
| Vbat_Phy | uint16 | 0～40 | V | B1 供电电压 | IN | HEAT |
| MatNtcTemp | sint16 | -50～205 | ℃ | MAT 温度 | IN | HEAT |
| HeatFaultSts | enum | — | — | 加热故障（MAT 开短路/过流/过温/NTC） | DIAG | HEAT |

**输出**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| StrWhlHeatSts | enum | 0x0/0x1 | — | 加热状态 | HEAT | 0x237 |
| StrWhlHeatPctSts | uint8 | 0～127 | % | 实际响应的加热百分比 | HEAT | 0x237 |
| StrWhlTempInfo | uint8 | -50～205（偏移 -50） | ℃ | MAT NTC 温度 | HEAT | 0x237 |
| HeatReq / HeatDuty | Boolean / uint8 | 0/1，0～100 | % | 加热请求与占空比 | HEAT | TDM/OUT |

### 4.5.3 功能需求

**HOD-SWRD-PHOENIX-HEAT-00001　MAT 温度上报**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HEAT-00001 |
| 标题 | MAT 温度上报 |
| 描述 | 初始化完成后，HEAT 模块应周期通过 0x237 StrWhlTempInfo 上报 MAT NTC 温度（-50～205 ℃，分辨率 1 ℃，偏移 -50）；MAT NTC 开路或短路故障期间输出无效值。无效值编码【TBD-待补充：StrWhlTempInfo 无效值（系统需求分别给出 0xFF 与 0x7F，通信矩阵初始值为 0xFF）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 方向盘加热 |
| 验证标准 | 改变 MAT 温度，0x237 StrWhlTempInfo 跟随变化且误差 ≤±1 ℃；NTC 开路/短路时输出确定的无效值。 |
| 覆盖需求 | SYS-0005, SYS-0034, SYS-0037 |
| 覆盖系统架构 | FB01, FB03, SYS_EXT_03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HEAT-00002　加热开启条件**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HEAT-00002 |
| 标题 | 加热开启条件 |
| 描述 | HEAT 模块应在同时满足以下条件时开启加热：①初始化完成；②加热模块无故障；③收到 0x238 StrWhlHeatCmd=0x1（Heat ON）且 StrWhlHeatPctSet=X（10≤X≤100）；④无加热过温故障（或过温故障已恢复）；⑤连续 200 ms 检测到 B1 供电电压处于 [11 V, 16 V]。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 方向盘加热 |
| 验证标准 | 逐一使上述条件不满足，验证加热不开启；全部满足时开启加热，StrWhlHeatSts=0x1。 |
| 覆盖需求 | SYS-0007, SYS-0008 |
| 覆盖系统架构 | FB01, FB05 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HEAT-00003　加热状态反馈**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HEAT-00003 |
| 标题 | 加热状态反馈 |
| 描述 | 加热开启后，HEAT 模块应通过 0x237 StrWhlHeatPctSts 反馈实际响应的加热请求百分比，通过 StrWhlHeatSts 反馈实际加热状态（0x1 Heat ON）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 方向盘加热 |
| 验证标准 | 发送 StrWhlHeatPctSet=10/50/100，0x237 StrWhlHeatPctSts 与请求一致，StrWhlHeatSts=0x1。 |
| 覆盖需求 | SYS-0007 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HEAT-00004　加热输出占空比**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HEAT-00004 |
| 标题 | 加热输出占空比 |
| 描述 | 加热时间片内，HEAT 模块应请求 A3 输出频率 5 Hz 的 PWM（A6 拉低）。占空比与 StrWhlHeatPctSet 的关系【TBD-待补充：占空比定义（系统需求正文为固定 75%，即单周期实际加热 200 ms×75%；状态图为 75%×X%）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 方向盘加热 |
| 验证标准 | 示波器测量 A3 PWM 频率 5 Hz（±1%），占空比与确定的计算关系一致。 |
| 覆盖需求 | SYS-0007, SYS-0008 |
| 覆盖系统架构 | FB01, FB05, SYS_INT_08 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HEAT-00005　加热关闭**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HEAT-00005 |
| 标题 | 加热关闭 |
| 描述 | 加热模块无故障时，满足以下任一条件，HEAT 模块应退出加热：①收到 0x238 StrWhlHeatCmd=0x0（Heat OFF），或 StrWhlHeatPctSet 处于 0x0～0x9 或 0x65～0x7F；②连续 200 ms 检测到 B1 供电电压 ≤10.5 V【TBD-待补充：10.5 V 关闭阈值待系统确认（系统需求标注“参数 to be updated”）】。退出时置 StrWhlHeatSts=0x0、StrWhlHeatPctSts=0x0，并关断加热输出。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 方向盘加热 |
| 验证标准 | 加热中分别发送 Heat OFF、PctSet=5、PctSet=101 及将 B1 降至 10.4 V 保持 200 ms，加热均关闭且 0x237 信号置 0。 |
| 覆盖需求 | SYS-0006 |
| 覆盖系统架构 | FB01, FB05 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HEAT-00006　加热关闭后恢复连续离手检测**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HEAT-00006 |
| 标题 | 加热关闭后恢复连续离手检测 |
| 描述 | 加热关闭后，A6 应停止输出（悬空），A3 用于采集方向盘检测数据，HOD 功能按离手检测需求连续执行，不再进行分时复用。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 方向盘加热 |
| 验证标准 | 加热关闭后持握/松开方向盘，HODSts_CAN 实时响应且不再出现 150 ms 加热时间片。 |
| 覆盖需求 | SYS-0006, SYS-0008 |
| 覆盖系统架构 | FB01, FB05 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HEAT-00007　过温恢复后重新加热**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HEAT-00007 |
| 标题 | 过温恢复后重新加热 |
| 描述 | 加热过温故障恢复后，HEAT 模块应在满足加热开启条件时才重新加热。是否另需 0x13C VehStateDetailed 由 0x0（PARKED）跳变为 0x1（DRVRDY）并收到新的加热请求【TBD-待补充：过温恢复后重新加热的触发条件（系统架构动态行为要求 VehStateDetailed 跳变，系统需求状态图已删除该条件）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 方向盘加热 |
| 验证标准 | 触发过温后恢复，按确定的触发条件验证加热重新开启，不满足时不开启。 |
| 覆盖需求 | SYS-0007, SYS-0038 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HEAT-00008　加热档位**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HEAT-00008 |
| 标题 | 加热档位 |
| 描述 | 方向盘加热功能应提供 2 档加热。档位与 StrWhlHeatPctSet 的对应关系【TBD-待补充：2 档加热与 StrWhlHeatPctSet（10～100%）的映射】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 方向盘加热 |
| 验证标准 | 按确定的映射发送两档请求，加热输出与 StrWhlHeatPctSts 符合对应档位。 |
| 覆盖需求 | SYS-0007, TMP-STK-SOR-5.11-06 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-HEAT-00009　加热性能支持**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-HEAT-00009 |
| 标题 | 加热性能支持 |
| 描述 | 加热控制策略应支持方向盘加热性能目标：14.5 V 供电、环境 -18 ℃ 时，方向盘表面升至 5 ℃ 的时间 <5 min、升至 22 ℃ 的时间 <15 min；5 个测点温度均匀性 ±2 ℃。是否需稳态温度闭环控制（目标 38 ℃、波动 ≤2.5 ℃、15 min 内稳定）【TBD-待补充：稳态温度控制要求是否适用】。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 方向盘加热 |
| 验证标准 | 按 NIO-TR.16.001 4.7 加热升温试验执行，测量升温时间与均匀性满足目标。 |
| 覆盖需求 | SYS-0007, TMP-STK-SOR-5.11-07, TMP-STK-SOR-5.11-08, TMP-STK-SOR-5.11-09 |
| 覆盖系统架构 | FB01, FB05 |
| 发布计划 | B样 |

## 4.6 功能 分时复用

### 4.6.1 功能关联

```mermaid
flowchart LR
  HEAT["加热（请求/占空比）"] --> TDM["分时复用"]
  TDM -->|"加热时间片：加热输出"| OUT["输出管理"]
  TDM -->|"HOD 时间片"| HOD["离手检测"]
  TDM -->|"HOD 时间片：感应采集"| IN["输入管理"]
```

![HOD 与加热分时复用状态图](srs_images/09_方向盘HOD和加热分时复用（SYS-0008）.png)

### 4.6.2 功能输入输出描述

**输入**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| HeatReq / HeatDuty | Boolean / uint8 | 0/1，0～100 | % | 加热请求与占空比 | HEAT | TDM |
| StrWhlHeatPctSet | uint8 | 10～100 | % | 新的加热请求 Y | 0x238 | TDM |

**输出**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| HeatSlotActive / HodSlotActive | Boolean | 0/1 | — | 当前时间片 | TDM | OUT/HOD/IN |
| HeatingTimer / HODFuncTimer | uint16 | 0～150 / 0～50 | ms | 时间片计时 | TDM | 内部 |

### 4.6.3 功能需求

**HOD-SWRD-PHOENIX-TDM-00001　分时复用周期**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-TDM-00001 |
| 标题 | 分时复用周期 |
| 描述 | 初始化完成、加热模块无故障且满足加热开启条件时，TDM 模块应以 200 ms 为周期执行分时复用：每周期加热时间片 150 ms（75%），HOD 时间片 50 ms（25%）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | TDM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 分时复用 |
| 验证标准 | 示波器观测 A3/A6 波形周期 200 ms±1 ms，加热片 150 ms±1 ms，HOD 片 50 ms±1 ms。 |
| 覆盖需求 | SYS-0008 |
| 覆盖系统架构 | FB01, FB05 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-TDM-00002　加热时间片内新请求处理**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-TDM-00002 |
| 标题 | 加热时间片内新请求处理 |
| 描述 | 加热时间片内收到新的加热请求 Y（10≤Y≤100 且 Y≠X）时，TDM 模块应按新请求设置新的占空比继续加热；若本周期加热总时间已达 150 ms，则执行 HOD 时间片，待下一周期执行新的加热请求，直到满足加热关闭条件。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | TDM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 分时复用 |
| 验证标准 | 加热片内不同时刻发送新请求，检查占空比切换时机与本周期剩余时间关系正确。 |
| 覆盖需求 | SYS-0008 |
| 覆盖系统架构 | FB01, FB05 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-TDM-00003　HOD 时间片内请求延后响应**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-TDM-00003 |
| 标题 | HOD 时间片内请求延后响应 |
| 描述 | HOD 时间片内收到新的加热请求时，TDM 模块应等待 HOD 时间片（50 ms）结束后再响应该请求。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | TDM |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 分时复用 |
| 验证标准 | 在 HOD 时间片内发送新加热请求，检查加热输出在 HOD 片结束前不变化。 |
| 覆盖需求 | SYS-0008 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-TDM-00004　分时复用期间离手状态输出**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-TDM-00004 |
| 标题 | 分时复用期间离手状态输出 |
| 描述 | 分时复用加热时间片内，HODSts_CAN 应保持最近一次检测到的状态值；HOD 时间片内，HODSts_CAN 按 Hands On/Off 判定与模式切换需求设置。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | TDM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 分时复用 |
| 验证标准 | 加热中持握/松开方向盘，HODSts_CAN 仅在 HOD 时间片内更新，加热片内保持。 |
| 覆盖需求 | SYS-0008 |
| 覆盖系统架构 | FB01, FB04 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-TDM-00005　加热与感应互斥**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-TDM-00005 |
| 标题 | 加热与感应互斥 |
| 描述 | TDM 模块应保证加热输出与感应采集互斥：进入 HOD 时间片时先关断加热高边与低边输出，再启动感应采集；加热时间片内的感应数据不得用于离手判定。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | TDM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 分时复用 |
| 验证标准 | 示波器同步观测加热控制信号与感应采集时序，任何时刻二者不重叠。 |
| 覆盖需求 | SYS-0008 |
| 覆盖系统架构 | FB01, FB05, SYS_INT_08, SYS_INT_09, SYS_INT_18 |
| 发布计划 | B样 |

## 4.7 功能 SWC 开关

### 4.7.1 功能关联

```mermaid
flowchart LR
  UART["UART 0x11 / 0x21 / 0x1A / 0x2A"] --> SWC["SWC 开关"]
  IN["输入管理（C1 电压）"] --> SWC
  CAN["0x173 BackLiDutyCycCmd"] --> SWC
  PWR["电源管理（PowerSts）"] --> SWC
  DIAG["故障管理（SWC 故障）"] --> SWC
  SWC -->|"0x29F / 0x04D"| COM["通信"]
  SWC -->|"UART 0x10 / 0x20 / 0x1E / 0x2E"| UARTO["UART 输出"]
  SWC -->|"C4 使能请求"| OUT["输出管理"]
```

![左开关状态识别状态图](srs_images/11_左开关状态识别（SYS-0010）.png)

### 4.7.2 功能输入输出描述

**输入**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| SWCLe_Up/Le/Dwn/Ri/CentPushSwtSts、SWCLe_CentPushSwtSts_1、SWCLe_BarTopPressed、SWCLe_BarBtmPressed | enum | 0～3 | — | 左开关按键状态（0 Not pressed / 1 Pressed / 2 Reserved 或 Invalid / 3 Stuck） | UART 0x11 | SWC |
| SWCLe_ADPhySts、SWCLe_MaxTriSw、SWCLe_InitUpdtThrdFlag | enum | — | — | 左开关物理按键状态、触摸最大键、阈值初始化标志 | UART 0x11 | SWC |
| SWCRI_Up/Le/Dwn/Ri/CentPushSwtSts、SWCRI_BarTopPressed、SWCRI_BarBtmPressed、SWCRI_ADPhySts | enum | 0～3 | — | 右开关按键状态与物理按键状态 | UART 0x21 | SWC |
| SWCRi_InitUpdtThrdFlag | enum | 0/1 | — | 右开关阈值初始化标志 | UART 0x21 | SWC |
| SWC_SwVersM | uint8[] | — | — | 左/右开关软件主版本号 | UART 0x1A / 0x2A | SWC |
| ApsState | enum | — | — | C1 电压区间状态 | IN | SWC |
| BackLiDutyCycCmd | uint8 | 0～100（0x7F 无效） | % | 背光占空比请求 | 0x173 | SWC |

**输出**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| SWCLe_*/SWCRi_* Up/Le/Dwn/Ri/CentPushSwtSts | enum | 0～3 | — | 左/右开关按键状态 | SWC | 0x29F |
| SWCLe_/SWCRi_BarTopPressed、BarBtmPressed | enum | 0/1 | — | 左/右开关 Bar 按键状态 | SWC | 0x04D |
| SWCLeSts / SWCRiSts | enum | 0/1 | — | 左/右开关有效性 | SWC | 0x04D |
| BackLiDutyCycCmd | uint8 | 0～100 | % | 背光占空比 | SWC | UART 0x10 / 0x20 |
| Left/Right threshold | uint8 | 0～255 | — | 按键阈值 | SWC | UART 0x1E / 0x2E |

**左开关阈值（UART 0x1E）与右开关阈值（UART 0x2E）**

| 报文 | Left | Up | CenPad1 | CenPad2 | Down | BarTop | Right | BarBtm |
|---|---|---|---|---|---|---|---|---|
| 0x1E（左） | 39 | 51 | 45 | 60 | 40 | 51 | 54 | 52 |
| 0x2E（右） | 54 | 51 | 87 | — | 40 | 51 | 39 | 52 |

**左开关组合按键规则（前提：C1 连续 40 ms 为 2.1±0.3 V）**

| 编号 | UART 0x11 条件 | CAN 输出（置 0x1 Pressed） |
|---|---|---|
| L2-1 | BarTopPressed && (RiPushSwtSts 或 UpPushSwtSts) | 0x04D SWCLe_BarTopPressed |
| L2-2 | RiPushSwtSts && (CentPushSwtSts 或 CentPushSwtSts_1 或 DwnPushSwtSts) | 0x29F SWCLe_RiPushSwtSts |
| L2-3 | UpPushSwtSts && (CentPushSwtSts 或 LePushSwtSts) | 0x29F SWCLe_UpPushSwtSts |
| L2-4 | (CentPushSwtSts && CentPushSwtSts_1) && (DwnPushSwtSts 或 LePushSwtSts) | 0x29F SWCLe_CentPushSwtSts |
| L2-5 | BarBtmPressed && DwnPushSwtSts | 0x04D SWCLe_BarBtmPressed |
| L2-6 | CentPushSwtSts_1 && DwnPushSwtSts | SWCLe_MaxTriSw=0x5 → 0x29F SWCLe_CentPushSwtSts；SWCLe_MaxTriSw=0x3 → 0x29F SWCLe_DwnPushSwtSts |
| L2-7 | (CentPushSwtSts 或 CentPushSwtSts_1) && LePushSwtSts | 0x29F SWCLe_LePushSwtSts |
| L2-8 | UpPushSwtSts && DwnPushSwtSts | 0x29F SWCLe_UpPushSwtSts、SWCLe_DwnPushSwtSts |
| L2-9 | RiPushSwtSts && LePushSwtSts | 0x29F SWCLe_RiPushSwtSts、SWCLe_LePushSwtSts |
| L3-1 | BarTopPressed && RiPushSwtSts && UpPushSwtSts | 0x04D SWCLe_BarTopPressed |
| L3-2 | RiPushSwtSts && CentPushSwtSts_1 && DwnPushSwtSts | 0x29F SWCLe_RiPushSwtSts |
| L3-3 | UpPushSwtSts && CentPushSwtSts && LePushSwtSts | 0x29F SWCLe_UpPushSwtSts |
| L3-4 | CentPushSwtSts && CentPushSwtSts_1 && DwnPushSwtSts && LePushSwtSts | 0x29F SWCLe_CentPushSwtSts |
| L3-5 | RiPushSwtSts && BarBtmPressed && DwnPushSwtSts | 0x29F SWCLe_RiPushSwtSts |

**右开关组合按键规则（前提：UART 0x21 SWCRI_ADPhySts=0x1 Pressed）**

| 编号 | UART 0x21 条件 | CAN 输出（置 0x1 Pressed） |
|---|---|---|
| R2-1 | BarTopPressed && (LePushSwtSts 或 UpPushSwtSts) | 0x04D SWCRi_BarTopPressed |
| R2-2 | LePushSwtSts && (CentPushSwtSts 或 DwnPushSwtSts) | 0x29F SWCRi_LePushSwtSts |
| R2-3 | UpPushSwtSts && (CentPushSwtSts 或 RiPushSwtSts) | 0x29F SWCRi_UpPushSwtSts |
| R2-4 | CentPushSwtSts && (DwnPushSwtSts 或 RiPushSwtSts) | 0x29F SWCRi_CentPushSwtSts |
| R2-5 | BarBtmPressed && DwnPushSwtSts | 0x04D SWCRi_BarBtmPressed |
| R2-6 | UpPushSwtSts && DwnPushSwtSts | 0x29F SWCRi_UpPushSwtSts、SWCRi_DwnPushSwtSts |
| R2-7 | LePushSwtSts && RiPushSwtSts | 0x29F SWCRi_LePushSwtSts、SWCRi_RiPushSwtSts |
| R3-1 | BarTopPressed && LePushSwtSts && UpPushSwtSts | 0x04D SWCRi_BarTopPressed |
| R3-2 | LePushSwtSts && CentPushSwtSts && DwnPushSwtSts | 0x29F SWCRi_LePushSwtSts |
| R3-3 | UpPushSwtSts && CentPushSwtSts && RiPushSwtSts | 0x29F SWCRi_UpPushSwtSts |
| R3-4 | CentPushSwtSts && DwnPushSwtSts && RiPushSwtSts | 0x29F SWCRi_CentPushSwtSts |
| R3-5 | LePushSwtSts && BarBtmPressed && DwnPushSwtSts | 0x04D SWCRi_BarBtmPressed |

### 4.7.3 功能需求

**HOD-SWRD-PHOENIX-SWC-00001　SWC 模块供电使能**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SWC-00001 |
| 标题 | SWC 模块供电使能 |
| 描述 | 控制器上电且休眠唤醒后，在初始化完成且 B1 供电电压无故障时，SWC 模块应请求使能 C4 向 SWC 模块提供电源电压（9～16 V），并置 0x7CC SWCPower_ShortGNDErr=0x0（No error）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | SWC 开关 |
| 验证标准 | 初始化完成后测量 C4 输出电压与 B1 一致（9～16 V），0x7CC SWCPower_ShortGNDErr=0x0；B1 故障期间 C4 不使能。 |
| 覆盖需求 | SYS-0009 |
| 覆盖系统架构 | FB01, FB06, SYS_EXT_12, SYS_INT_15 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SWC-00002　SWC 版本查询**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SWC-00002 |
| 标题 | SWC 版本查询 |
| 描述 | HOD 功能无故障且初始化完成后，SWC 模块应向左、右 SWC 各发送 3 帧 UART 0x1A、0x2A 帧头以读取 SWC 软件版本，并判断应答中的版本信息：报文为 31 30 xx … FE 时判定为 V1.0，否则判定为非 V1.0。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | SWC 开关 |
| 验证标准 | UART 抓包确认初始化后发送 3 帧 0x1A、0x2A 帧头；分别模拟 V1.0 与非 V1.0 应答，判定结果正确。 |
| 覆盖需求 | SYS-0002 |
| 覆盖系统架构 | FB01, FB06, SYS_INT_14 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SWC-00003　SWC 按键阈值写入**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SWC-00003 |
| 标题 | SWC 按键阈值写入 |
| 描述 | 版本判定为非 V1.0 时，SWC 模块应先发送 3 帧 0x1E（左开关）与 0x2E（右开关）阈值报文（阈值见 4.7.2 阈值表，帧格式 [ID][8 字节阈值][校验][FE]），之后开始周期发送 0x11、0x21 帧头；版本为 V1.0 时直接开始周期发送 0x11、0x21 帧头。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | SWC 开关 |
| 验证标准 | 模拟非 V1.0 应答，抓包确认 3 帧 0x1E/0x2E 数据与阈值表一致、随后进入 0x11/0x21 周期调度；V1.0 时不发送 0x1E/0x2E。 |
| 覆盖需求 | SYS-0002 |
| 覆盖系统架构 | FB01, FB06, SYS_INT_14 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SWC-00004　阈值写入失败重试**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SWC-00004 |
| 标题 | 阈值写入失败重试 |
| 描述 | 若应答的 0x11、0x21 报文最后一字节（SWCLe_InitUpdtThrdFlag / SWCRi_InitUpdtThrdFlag）为 1（Abnormal），SWC 模块应重复执行阈值写入；累计 3 次均未成功后不再发送 0x1E、0x2E，正常周期调度 0x11、0x21 帧头。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | SWC 开关 |
| 验证标准 | 模拟 InitUpdtThrdFlag 持续为 1，确认阈值写入重复 3 次后停止；在第 2 次后置 0，确认不再重试。 |
| 覆盖需求 | SYS-0002 |
| 覆盖系统架构 | FB01, FB06 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SWC-00005　左开关有效性输出**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SWC-00005 |
| 标题 | 左开关有效性输出 |
| 描述 | 初始化完成且 SWC 左开关无故障时，SWC 模块应置 0x04D SWCLeSts=0x0（valid）；C1 采样电压处于 2.1～3.63 V（±0.3 V，即物理按键闭合或断开）时为 valid；SWC 供电短路故障时置 SWCLeSts=0x1（invalid）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | SWC 开关 |
| 验证标准 | 正常工况 SWCLeSts=0x0；C4 对地短路时 SWCLeSts=0x1。 |
| 覆盖需求 | SYS-0010, SYS-0040 |
| 覆盖系统架构 | FB01, FB06 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SWC-00006　左开关单按键识别**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SWC-00006 |
| 标题 | 左开关单按键识别 |
| 描述 | 初始化完成且左开关无故障时，对 UART 0x11 的 SWCLe_UpPushSwtSts、SWCLe_LePushSwtSts、SWCLe_DwnPushSwtSts、SWCLe_RiPushSwtSts（→0x29F 同名信号）、SWCLe_BarBtmPressed、SWCLe_BarTopPressed（→0x04D 同名信号）：当 C1 连续 40 ms 为 2.1±0.3 V 且 UART 信号=0x1（Pressed）时，置对应 CAN 信号为 0x1；UART 信号=0x0 时置 0x0；UART 信号=0x2（Reserved）时保持上一状态。中央键需 SWCLe_CentPushSwtSts=0x1 且 SWCLe_CentPushSwtSts_1=0x1 才置 0x29F SWCLe_CentPushSwtSts=0x1。UART 信号=0x3（Stuck）的处理及非中央键是否同样需要 C1 电压条件【TBD-待补充：Stuck 编码处理；非中央键 C1 电压条件（正文要求与状态图不一致）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | SWC 开关 |
| 验证标准 | 逐键注入 UART 0x11 Pressed/Not pressed/Reserved 并组合 C1 电压条件，检查 0x29F/0x04D 输出符合规则。 |
| 覆盖需求 | SYS-0010 |
| 覆盖系统架构 | FB01, FB06, SYS_EXT_09 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SWC-00007　左开关双键组合识别**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SWC-00007 |
| 标题 | 左开关双键组合识别 |
| 描述 | 左开关两个按键同时按下时，SWC 模块应按 4.7.2 左开关组合按键规则 L2-1～L2-9 输出；其他两键同时按下的组合不处理，外发默认值（Not pressed）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | SWC 开关 |
| 验证标准 | 按规则表逐条注入组合及若干未列组合，检查输出与规则表一致、未列组合输出默认值。 |
| 覆盖需求 | SYS-0010 |
| 覆盖系统架构 | FB01, FB06 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SWC-00008　左开关三键组合识别**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SWC-00008 |
| 标题 | 左开关三键组合识别 |
| 描述 | 左开关三个（或以上）按键同时按下时，SWC 模块应按 4.7.2 左开关组合按键规则 L3-1～L3-5 输出；其他三键同时按下的组合不处理，外发默认值。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | SWC 开关 |
| 验证标准 | 按规则表逐条注入三键组合及未列组合，检查输出正确。 |
| 覆盖需求 | SYS-0010 |
| 覆盖系统架构 | FB01, FB06 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SWC-00009　右开关有效性输出**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SWC-00009 |
| 标题 | 右开关有效性输出 |
| 描述 | 初始化完成且 SWC 右开关无故障时，SWC 模块应置 0x04D SWCRiSts=0x0（valid）；SWC 供电短路故障时置 SWCRiSts=0x1（invalid）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | SWC 开关 |
| 验证标准 | 正常工况 SWCRiSts=0x0；C4 对地短路时 SWCRiSts=0x1。 |
| 覆盖需求 | SYS-0011, SYS-0040 |
| 覆盖系统架构 | FB01, FB06 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SWC-00010　右开关单按键识别**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SWC-00010 |
| 标题 | 右开关单按键识别 |
| 描述 | 初始化完成且右开关无故障时，对 UART 0x21 的 SWCRI_UpPushSwtSts、SWCRI_LePushSwtSts、SWCRI_DwnPushSwtSts、SWCRI_RiPushSwtSts、SWCRI_CentPushSwtSts（→0x29F SWCRi_ 同名信号）及 SWCRI_BarTopPressed、SWCRI_BarBtmPressed（→0x04D SWCRi_BarTopPressed、SWCRi_BarBtmPressed）：当 UART 信号=0x1 且 SWCRI_ADPhySts=0x1（Pressed）时，置对应 CAN 信号为 0x1；UART 信号=0x0 时置 0x0；UART 信号=0x2 时保持上一状态。BarTop/BarBtm 信号按同名一一对应映射【TBD-待补充：确认 SWCRI_BarTopPressed 的 CAN 映射（系统需求原文映射至 SWCRi_BarBtmPressed）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | SWC 开关 |
| 验证标准 | 逐键注入 UART 0x21 各状态并组合 ADPhySts，检查 0x29F/0x04D 输出符合规则。 |
| 覆盖需求 | SYS-0011 |
| 覆盖系统架构 | FB01, FB06 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SWC-00011　右开关双键组合识别**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SWC-00011 |
| 标题 | 右开关双键组合识别 |
| 描述 | 右开关两个按键同时按下时，SWC 模块应按 4.7.2 右开关组合按键规则 R2-1～R2-7 输出；其他两键同时按下的组合不处理，外发默认值。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | SWC 开关 |
| 验证标准 | 按规则表逐条注入组合及未列组合，检查输出正确。 |
| 覆盖需求 | SYS-0011 |
| 覆盖系统架构 | FB01, FB06 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SWC-00012　右开关三键组合识别**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SWC-00012 |
| 标题 | 右开关三键组合识别 |
| 描述 | 右开关三个按键同时按下时，SWC 模块应按 4.7.2 右开关组合按键规则 R3-1～R3-5 输出；其他三键同时按下的组合不处理，外发默认值。三键组合是否同样要求 SWCRI_ADPhySts=0x1【TBD-待补充：右开关三键组合的 ADPhySts 前提条件】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | SWC 开关 |
| 验证标准 | 按规则表逐条注入三键组合及未列组合，检查输出正确。 |
| 覆盖需求 | SYS-0011 |
| 覆盖系统架构 | FB01, FB06 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SWC-00013　背光亮度调节**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SWC-00013 |
| 标题 | 背光亮度调节 |
| 描述 | 初始化完成后，收到 0x173 BackLiDutyCycCmd=X（0≤X≤100）时，SWC 模块应置 UART 0x10 BackLiDutyCycCmd=X 与 UART 0x20 BackLiDutyCycCmd=X，由左右 SWC 执行背光亮度调节。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | SWC 开关 |
| 验证标准 | 发送 BackLiDutyCycCmd=0/50/100，UART 0x10/0x20 下一调度周期内输出相同值，SWC 背光亮度对应变化。 |
| 覆盖需求 | SYS-0013 |
| 覆盖系统架构 | FB01, FB06, SYS_INT_14 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SWC-00014　背光请求无效值处理**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SWC-00014 |
| 标题 | 背光请求无效值处理 |
| 描述 | 收到 0x173 BackLiDutyCycCmd 为无效值（101～127，含 0x7F）时，SWC 模块的 UART 0x10/0x20 BackLiDutyCycCmd 输出策略【TBD-待补充：背光无效请求时保持上一值或输出默认值】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | SWC 开关 |
| 验证标准 | 发送 BackLiDutyCycCmd=101、127，检查 UART 输出符合确定的策略。 |
| 覆盖需求 | SYS-0013 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

## 4.8 功能 电源管理

### 4.8.1 功能关联

```mermaid
flowchart LR
  IN["输入管理（Vbat、VDD）"] --> PWR["电源管理"]
  PWR -->|"CAN 收发启停"| COM["通信"]
  PWR -->|"C4 供电 / 5V_EN / 加热禁能"| OUT["输出管理"]
  PWR -->|"PowerSts"| UART["UART 0x10 / 0x20"]
  PWR -->|"欠压/过压故障、LDO 故障"| DIAG["故障管理"]
```

**电源电压区间（B1）**

| 区间 | 电压范围 | 判定时间 | 软件动作 |
|---|---|---|---|
| 通信关闭（供电过低） | 5.7 V < V ≤ 6 V | 1 s（±10%） | 关闭 CAN 通信，停止 C4 供电 |
| 欠压故障 | 6 V < V ≤ 8.5 V | 200 ms | HODErrSts_CAN=0x8，PowerSts=B mode |
| 正常 | 9 V ≤ V ≤ 16 V | 200 ms | 正常功能，PowerSts=A mode |
| 过压故障 | 16.5 V ≤ V ≤ 18.5 V / V > 18.5 V | 1300 ms / 100 ms | HODErrSts_CAN=0x9，禁能加热，PowerSts=B mode |
| 通信关闭（供电过高） | V ≥ 18 V | 1 s | 关闭 CAN 通信，停止 C4 供电 |

### 4.8.2 功能输入输出描述

**输入**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| Vbat_Phy | uint16 | 0～40 | V | B1 供电电压 | IN | PWR |
| Vdd_Phy | uint16 | 0～6 | V | LDO 输出电压 | IN | PWR |

**输出**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| CommEnable | Boolean | 0/1 | — | CAN 通信允许 | PWR | COM |
| PowerSts | enum | 0/1 | — | 0 B mode / 1 A mode | PWR | UART 0x10 / 0x20 |
| UnderVoltFlt / OverVoltFlt | Boolean | 0/1 | — | 电源欠压/过压故障 | PWR | DIAG/HOD/HEAT |
| LDO_OvervoltageErr / LDO_UndervoltageErr | Boolean | 0/1 | — | LDO 过压/欠压 | PWR | 0x7CC |
| SwcPwrReq / LdoOffReq / HeatInhibit | Boolean | 0/1 | — | 输出控制请求 | PWR | OUT |

### 4.8.3 功能需求

**HOD-SWRD-PHOENIX-PWR-00001　供电过低关闭通信**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-PWR-00001 |
| 标题 | 供电过低关闭通信 |
| 描述 | 初始化完成后周期检测，连续 1 s（±10%）检测到 5.7 V < B1 供电电压 ≤ 6 V 时，电源管理模块应关闭 CAN 通信（停止收发报文），并停止 C4 对 SWC 供电。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 电源管理 |
| 验证标准 | B1 降至 5.9 V 保持 1.1 s，CAN 总线上不再出现本节点报文且 C4 关断；保持 0.8 s 则不触发。 |
| 覆盖需求 | SYS-0014 |
| 覆盖系统架构 | FB01, FB03, SYS_EXT_05, SYS_EXT_12 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-PWR-00002　供电过低恢复**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-PWR-00002 |
| 标题 | 供电过低恢复 |
| 描述 | 检测到供电过低后，连续 1 s 检测到 B1 供电电压 ≥6.5 V 时，电源管理模块应恢复 CAN 通信；同时若连续 200 ms 检测到 B1 ≤8.5 V，置 UART 0x10/0x20 PowerSts=0x0（B mode）；若连续 200 ms 检测到 9 V≤B1≤16 V，置 PowerSts=0x1（A mode）并恢复 C4 对 SWC 供电。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 电源管理 |
| 验证标准 | 供电过低后将 B1 升至 7 V，1 s 后 CAN 恢复、PowerSts=B mode、C4 仍关断；升至 12 V 200 ms 后 PowerSts=A mode、C4 恢复。 |
| 覆盖需求 | SYS-0015 |
| 覆盖系统架构 | FB01, FB03, SYS_EXT_05, SYS_EXT_12 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-PWR-00003　供电过高关闭通信**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-PWR-00003 |
| 标题 | 供电过高关闭通信 |
| 描述 | 初始化完成后周期检测，连续 1 s 检测到 B1 供电电压 ≥18 V 时，电源管理模块应关闭 CAN 通信（停止收发报文），并停止 C4 对 SWC 供电。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 电源管理 |
| 验证标准 | B1 升至 18.2 V 保持 1.1 s，CAN 报文停止且 C4 关断。 |
| 覆盖需求 | SYS-0016 |
| 覆盖系统架构 | FB01, FB03, SYS_EXT_05, SYS_EXT_12 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-PWR-00004　供电过高恢复**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-PWR-00004 |
| 标题 | 供电过高恢复 |
| 描述 | 检测到供电过高后，连续 1 s 检测到 B1 供电电压 ≤17.5 V 时，电源管理模块应恢复 CAN 通信；同时若连续 200 ms 检测到 B1 ≥16.5 V，置 UART 0x10/0x20 PowerSts=0x0（B mode）；若连续 200 ms 检测到 9 V≤B1≤16 V，置 PowerSts=0x1（A mode）并恢复 C4 对 SWC 供电。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 电源管理 |
| 验证标准 | 供电过高后将 B1 降至 17 V，1 s 后 CAN 恢复、PowerSts=B mode；降至 14 V 200 ms 后 PowerSts=A mode、C4 恢复。 |
| 覆盖需求 | SYS-0017 |
| 覆盖系统架构 | FB01, FB03, SYS_EXT_05, SYS_EXT_12 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-PWR-00005　电源电压欠压故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-PWR-00005 |
| 标题 | 电源电压欠压故障 |
| 描述 | 初始化完成后周期检测，连续 200 ms 检测到 6 V < B1 供电电压 ≤ 8.5 V 时，电源管理模块应判定电源电压欠压故障：按优先级置 0x237 HODErrSts_CAN=0x8（Undervoltage Error）、HODRespErr_CAN=0x1、HODSts_CAN=0x3（Hands Not Available），并置 UART 0x10/0x20 PowerSts=0x0（B mode）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 电源管理 |
| 验证标准 | B1 降至 8 V 保持 200 ms，0x237 与 UART 信号如上；保持 150 ms 时不触发。 |
| 覆盖需求 | SYS-0023 |
| 覆盖系统架构 | FB01, SYS_EXT_05 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-PWR-00006　电源电压欠压恢复**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-PWR-00006 |
| 标题 | 电源电压欠压恢复 |
| 描述 | 欠压故障后，连续 200 ms 检测到 9 V ≤ B1 供电电压 ≤ 16 V 时，电源管理模块应清除欠压故障，HOD 功能恢复正常执行，并置 UART 0x10/0x20 PowerSts=0x1（A mode）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 电源管理 |
| 验证标准 | 欠压后将 B1 升至 12 V，200 ms 后 HODErrSts_CAN 不再为 0x8，HOD 正常识别，PowerSts=A mode。 |
| 覆盖需求 | SYS-0024 |
| 覆盖系统架构 | FB01, SYS_EXT_05 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-PWR-00007　电源电压过压故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-PWR-00007 |
| 标题 | 电源电压过压故障 |
| 描述 | 初始化完成后周期检测，连续 1300 ms 检测到 16.5 V ≤ B1 ≤ 18.5 V，或连续 100 ms 检测到 B1 > 18.5 V 时，电源管理模块应判定电源电压过压故障：按优先级置 HODErrSts_CAN=0x9（Overvoltage Error）、HODRespErr_CAN=0x1、HODSts_CAN=0x3、StrWhlHeatPctSts=0x0，禁能加热，并置 UART 0x10/0x20 PowerSts=0x0（B mode）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 电源管理 |
| 验证标准 | B1 升至 17 V 保持 1.3 s、升至 19 V 保持 100 ms，分别触发过压故障，0x237/UART 信号与加热状态如上。 |
| 覆盖需求 | SYS-0025 |
| 覆盖系统架构 | FB01, SYS_EXT_05 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-PWR-00008　电源电压过压恢复**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-PWR-00008 |
| 标题 | 电源电压过压恢复 |
| 描述 | 过压故障后，连续 200 ms 检测到 9 V ≤ B1 供电电压 ≤ 16 V 时，电源管理模块应清除过压故障，HOD 功能恢复正常执行，加热功能按加热开启条件恢复，并置 UART 0x10/0x20 PowerSts=0x1（A mode）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 电源管理 |
| 验证标准 | 过压后将 B1 降至 14 V，200 ms 后故障清除、HOD 正常、加热请求有效时加热恢复，PowerSts=A mode。 |
| 覆盖需求 | SYS-0026 |
| 覆盖系统架构 | FB01, SYS_EXT_05 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-PWR-00009　LDO 供电正常判定**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-PWR-00009 |
| 标题 | LDO 供电正常判定 |
| 描述 | 初始化完成后周期检测，连续 200 ms 检测到 LDO 输入到 MCU 的电压处于 [4.8 V, 5.2 V]（5.2 V 边界误差 +0.3 V，4.8 V 边界误差 -0.3 V）时，电源管理模块应置 0x7CC LDO_OvervoltageErr=0x0、LDO_UndervoltageErr=0x0。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 电源管理 |
| 验证标准 | 注入 VDD=5.0 V 保持 200 ms，两标志为 0；从故障值恢复至 5.0 V 后 200 ms 标志清零。 |
| 覆盖需求 | SYS-0031 |
| 覆盖系统架构 | FB01, FB02, SYS_INT_03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-PWR-00010　LDO 供电过压处理**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-PWR-00010 |
| 标题 | LDO 供电过压处理 |
| 描述 | 初始化完成后周期检测，连续 200 ms 检测到 LDO 输入到 MCU 的电压 > 5.2 V（误差 +0.3 V）时，电源管理模块应置 0x7CC LDO_OvervoltageErr=0x1，并在确认故障后 150～200 ms 内请求 5V_EN 输出高电平关断 LDO 输出。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 电源管理 |
| 验证标准 | 注入 VDD=5.5 V 保持 200 ms，LDO_OvervoltageErr=0x1，随后 150～200 ms 内 5V_EN 变高。 |
| 覆盖需求 | SYS-0032 |
| 覆盖系统架构 | FB01, FB02, SYS_INT_01, SYS_INT_03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-PWR-00011　LDO 供电欠压处理**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-PWR-00011 |
| 标题 | LDO 供电欠压处理 |
| 描述 | 初始化完成后周期检测，连续 200 ms 检测到 LDO 输入到 MCU 的电压 < 4.8 V（误差 -0.3 V）时，电源管理模块应置 0x7CC LDO_UndervoltageErr=0x1，并在确认故障后 150～200 ms 内请求 5V_EN 输出高电平关断 LDO 输出。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 电源管理 |
| 验证标准 | 注入 VDD=4.5 V 保持 200 ms，LDO_UndervoltageErr=0x1，随后 150～200 ms 内 5V_EN 变高。 |
| 覆盖需求 | SYS-0033 |
| 覆盖系统架构 | FB01, FB02, SYS_INT_01, SYS_INT_03 |
| 发布计划 | B样 |

## 4.9 功能 故障管理

### 4.9.1 功能关联

```mermaid
flowchart LR
  MCU["MCU 管理（自检/监控）"] --> DIAG["故障管理"]
  IN["输入管理（I/Q、NTC、C1、C4、过流）"] --> DIAG
  COM["通信（超时/E2E/无效值/UART 错误）"] --> DIAG
  PWR["电源管理"] --> DIAG
  DIAG -->|"HODErrSts / HODRespErr / StrWhlHeatErr / SWCFailSts / 0x7CC 标志"| COMO["通信"]
  DIAG -->|"故障状态"| APP["HOD / HEAT / SWC"]
  DIAG -->|"DTC"| NVM["NVM"]
```

**HODErrSts_CAN 故障优先级（序号越低优先级越高）**

| 优先级 | 故障名称 | 关联信号值 |
|---|---|---|
| 0 | No Error | HODErrSts_CAN=0x0 |
| 1 | HOD EEPROM 故障 | 0x1 HOD EEPROM Error |
| 2 | HOD ROM 故障 | 0x2 HOD ROM Error |
| 3 | HOD Watchdog 故障 | 0x3 HOD Watchdog Error |
| 4 | HOD CPU 故障 | 0x4 HOD CPU Error |
| 5 | HOD 感应故障 | 0x5 HOD Guard Interruption Error |
| 6 | HOD Sense Interruption 故障 | 0x6 HOD Sense Interruption Error |
| 7 | 加热故障 | 0x7 Heating Error |
| 8 | 电源电压欠压故障 | 0x8 Undervoltage Error |
| 9 | 电源电压过压故障 | 0x9 Overvoltage Error |
| 10 | HOD coding 故障 | 0xA HOD coding Error |
| 11 | HOD 参数配置故障 | 0xB HOD Generic system Error |
| 12 | 通讯故障 | 0xC Communication Error |
| 13 | SWC 左模块/供电故障 | 0xD Left SWC Error |
| 14 | SWC 右模块故障 | 0xE Right SWC Error |
| 15 | SNA | 0xF |

**StrWhlHeatErr 故障优先级**

| 优先级 | 故障名称 | 关联信号值 |
|---|---|---|
| 1 | 加热短路故障 | 0x1 Heater Short to GND |
| 2 | 加热对电源短路/开路故障 | 0x2 Heater short to PWR or Heater Open |
| 3 | 感应对地短路故障 | 0x3 Sensor short to GND |
| 4 | 感应对电源短路/开路故障 | 0x4 Sensor short to PWR or Sensor Open |
| 5 | 加热过温故障 | 0x5 Over temperature |

### 4.9.2 功能输入输出描述

**输入**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| McuFaultInfo | Struct | — | — | MCU 自检与运行期监控结果 | MCU | DIAG |
| MatSense_I / MatSense_Q | uint16 | — | — | MAT 感应 I/Q 分量 | IN | DIAG |
| MatNtcVolt / MatNtcTemp | uint16 / sint16 | — | V / ℃ | MAT NTC 电压与温度 | IN | DIAG |
| ApsVolt / ApsState | uint16 / enum | 0～5 | V | C1 电压与区间状态 | IN | DIAG |
| SwcPwrVolt | uint16 | 0～16 | V | C4 回采电压 | IN | DIAG |
| LsdOcCnt / HsdOcFlag | uint8 / Boolean | — | — | 过流信息 | IN | DIAG |
| RxTimeout / E2EErr / InvalidSig / UartErr | Struct | — | — | CAN/UART 通信监控结果 | COM | DIAG |
| UART 按键状态 | enum | 0～3 | — | 0x11 / 0x21 按键与 ADPhySts | COM | DIAG |

**输出**

| 名称 | 类型 | 范围 | 单位 | 描述 | 来源 | 目标 |
|---|---|---|---|---|---|---|
| HODErrSts_CAN / HODRespErr_CAN | enum | 0x0～0xF / 0/1 | — | HOD 故障状态 | DIAG | 0x237 |
| StrWhlHeatErr | enum | 0x0～0x7 | — | 加热故障状态 | DIAG | 0x237 |
| SWCFailSts | enum | 0x0～0x3 | — | SWC 故障状态 | DIAG | 0x29F |
| 0x7CC 故障标志 | Boolean | 0/1 | — | MATOpenErr_Zone1、StrWhlHeat_ShortGNDErr、NTC_OpenErr、NTC_ShortGNDErr、SWCShortGNDErr、SWCOpenErr、SWCPower_ShortGNDErr、UARTErr 等 | DIAG | 0x7CC |
| DTC 状态 | uint8 | — | — | 各 DTC 状态字节 | DIAG | NVM / UDS |

### 4.9.3 功能需求

**HOD-SWRD-PHOENIX-DIAG-00001　HOD 模块正常判定**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00001 |
| 标题 | HOD 模块正常判定 |
| 描述 | 初始化完成后，上电自检全部正常且周期检测未发现以下任一故障时，故障管理模块应置 0x237 HODErrSts_CAN=0x0（No Error）、HODRespErr_CAN=0x0：运行期 MCU 安全监控故障；连续 3 次 MAT 低边过流中断；A2 电压连续 200 ms 不在 [0.38 V, 4.87 V)；未过温或过温已恢复时 MAT 温度连续 200 ms 不低于 65 ℃；0x173、0x11E、0x13C、0x238 及系统需求规定的其他报文未接收；0x13C、0x238 Checksum 或 Counter 错误；0x11E VehSpdSts_Rdnt1=0x0 或 VehSpd_Rdnt1=0x1FFF；0x13C VehStateDetailed=0xF；0x238 StrWhlHeatPctSet=0x7F；0x173 BackLiDutyCycCmd=0x7F；UART 0x11、0x21 未接收或 PID 错误。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 无故障工况下 HODErrSts_CAN=0x0、HODRespErr_CAN=0x0；逐项注入条件后不再为 0x0。 |
| 覆盖需求 | SYS-0018 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00002　HODErrSts_CAN 优先级仲裁**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00002 |
| 标题 | HODErrSts_CAN 优先级仲裁 |
| 描述 | 当单个或多个 HOD 相关故障同时存在时，故障管理模块应从高优先级向低优先级判断，按识别到的最高优先级故障设置 0x237 HODErrSts_CAN（优先级见 4.9.1 表）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 同时注入多个故障组合（如欠压+通信故障、EEPROM+CPU），HODErrSts_CAN 均输出最高优先级故障码；高优先级故障恢复后输出次高优先级故障码。 |
| 覆盖需求 | SYS-0018 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00003　HOD EEPROM 故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00003 |
| 标题 | HOD EEPROM 故障 |
| 描述 | 初始化完成后自检一次，连续 3 次读取 EEPROM 数据的 checksum 校验错误时，故障管理模块应按优先级置 HODErrSts_CAN=0x1（HOD EEPROM Error），并记录 DTC B22E042。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 篡改 EEPROM 数据使 checksum 错误，上电后 HODErrSts_CAN=0x1 且 DTC B22E042 置位。 |
| 覆盖需求 | SYS-0019 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00004　HOD CPU 故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00004 |
| 标题 | HOD CPU 故障 |
| 描述 | 初始化完成后自检一次，满足以下任一条件时，故障管理模块应按优先级置 HODErrSts_CAN=0x4（HOD CPU Error）、HODRespErr_CAN=0x1、HODSts_CAN=0x3（Hands Not Available），并记录 DTC B22E171：①连续 3 次 ADC 数据转换时间 ≥2 ms 且参考电压不等于 1 V（±3%）；②连续 3 次 MCU 晶振电压与内部稳压器异常；③连续 3 次看门狗时钟与 LPIT 时钟频率倍数比对异常。满足条件①时同时置 0x29F SWCFailSts=0x1（Fail）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 分别注入三类自检异常，检查 0x237、0x29F 信号与 DTC 符合要求。 |
| 覆盖需求 | SYS-0020 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00005　HOD ROM、看门狗与 coding 故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00005 |
| 标题 | HOD ROM、看门狗与 coding 故障 |
| 描述 | 故障管理模块应检测 HOD ROM 故障（HODErrSts_CAN=0x2）、HOD Watchdog 故障（0x3）与 HOD coding 故障（0xA），并按优先级输出。各故障的检测条件、恢复条件与对应 DTC【TBD-待补充：ROM/Watchdog/coding 故障的判定与恢复条件】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 按确定的判定条件注入故障，HODErrSts_CAN 输出对应值。 |
| 覆盖需求 | SYS-0018 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00006　HOD 感应故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00006 |
| 标题 | HOD 感应故障 |
| 描述 | 初始化完成后，满足以下任一条件时故障管理模块应判定 HOD 感应故障，并置 HODSts_CAN=0x3（Hands Not Available）、HODRespErr_CAN=0x1：①使用 TOUCH 模块时 200 ms 内检测到 1 次故障，按优先级置 HODErrSts_CAN=0x6（HOD Sense Interruption Error）；②MCU 运行期间 200 ms 内检测到 3 次 ADC 模块故障【TBD-待补充：条件②对应的 HODErrSts_CAN 值】；③连续 3 次 MAT 低边过流中断（电流 >20 A），置 HODErrSts_CAN=0x5（HOD Guard Interruption Error），并同时触发 MAT 短路/过流故障处理。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 分别注入 TOUCH 故障、ADC 故障计数、3 次低边过流中断，检查 0x237 信号输出及 MAT 短路/过流处理被触发。 |
| 覆盖需求 | SYS-0021 |
| 覆盖系统架构 | FB01, FB04, FB05, SYS_INT_16 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00007　HOD 感应故障恢复**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00007 |
| 标题 | HOD 感应故障恢复 |
| 描述 | 在初始化完成且无 MAT 故障（MAT 短路、过流、开路）的前提下，检测到 TOUCH 故障后 200 ms 内 TOUCH 故障次数为 0，且检测到 ADC 模块故障后 200 ms 内故障次数小于 3 次时，故障管理模块应清除感应故障，置 HODErrSts_CAN=0x0（无其他故障时）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 感应故障后移除注入，200 ms 后 HODErrSts_CAN 恢复为 0x0；存在 MAT 故障时不恢复。 |
| 覆盖需求 | SYS-0022 |
| 覆盖系统架构 | FB01, FB04 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00008　HOD 参数配置故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00008 |
| 标题 | HOD 参数配置故障 |
| 描述 | 初始化完成后周期检测，连续 3 次写入感应采样的配置参数与回读参数不一致时，故障管理模块应按优先级置 HODErrSts_CAN=0xB（HOD Generic system Error）、HODRespErr_CAN=0x1、HODSts_CAN=0x3，并记录 DTC B22E386。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 注入配置回读不一致 3 次，0x237 信号与 DTC 如上；2 次不触发。 |
| 覆盖需求 | SYS-0027 |
| 覆盖系统架构 | FB01, FB04 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00009　HOD 参数配置故障恢复**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00009 |
| 标题 | HOD 参数配置故障恢复 |
| 描述 | 检测到 HOD 参数配置故障后，连续 200 ms 写入配置参数与回读参数一致时，故障管理模块应清除参数配置故障。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 参数配置故障后恢复一致性并保持 200 ms，故障清除。 |
| 覆盖需求 | SYS-0028 |
| 覆盖系统架构 | FB01, FB04 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00010　CAN 通信故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00010 |
| 标题 | CAN 通信故障 |
| 描述 | 初始化完成后周期检测，满足以下任一条件时，故障管理模块应按优先级置 HODErrSts_CAN=0xC（Communication Error）并记录对应 DTC：①连续 200 ms 未接收到 0x11E；②连续 200 ms 未接收到 0x13C；③连续 200 ms 未接收到 0x173；④连续 1 s 未接收到 0x238；⑤连续 5 s 未接收到 0x3B2；⑥检测到 1 帧 0x13C Checksum 错误；⑦检测到 1 帧 0x238 Checksum 错误；⑧连续 5 帧 0x13C Counter 错误；⑨连续 5 帧 0x238 Counter 错误；⑩0x11E 连续 10 帧 VehSpdSts_Rdnt1=0x0 或连续 10 帧 VehSpd_Rdnt1=0x1FFF；⑪0x13C 连续 10 帧 VehStateDetailed=0xF；⑫0x238 连续 10 帧 StrWhlHeatPctSet=0x7F 或 0x173 连续 10 帧 BackLiDutyCycCmd=0x7F；⑬连续 5 s 未接收到 0x3A9。0x3B2、0x3A9 的报文定义【TBD-待补充：0x3B2、0x3A9 报文定义（通信矩阵 V3.6.0 中本节点未接收）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 逐条注入超时、E2E 错误与无效值，HODErrSts_CAN=0xC 且对应 DTC 置位；未达门限时不触发。 |
| 覆盖需求 | SYS-0029 |
| 覆盖系统架构 | FB01, FB03, SYS_EXT_07, SYS_EXT_08 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00011　UART 通信故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00011 |
| 标题 | UART 通信故障 |
| 描述 | 初始化完成后周期检测，检测到以下任一 UART 错误时，故障管理模块应置 0x7CC UARTErr=0x1（Error）并记录对应 DTC：连续 3 帧 UART 通信错误；UART 溢出错误；奇偶校验错误；帧错误；接收 FIFO 错误位；接收帧结束字节非 0xFE；Checksum 错误；从节点响应超时。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 通过 UART 干扰工具逐项注入错误，0x7CC UARTErr=0x1，左/右开关对应 DTC 置位。 |
| 覆盖需求 | SYS-0029 |
| 覆盖系统架构 | FB01, FB06, SYS_INT_14 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00012　通信故障恢复**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00012 |
| 标题 | 通信故障恢复 |
| 描述 | 任一通信故障发生后，同时满足以下条件时，故障管理模块应清除通信故障：①接收到 0x11E、0x13C、0x173、0x238、0x3B2、0x288、0x3A9 CAN 报文；②接收到 UART 0x11、0x21 报文且 PID 正确；③0x13C、0x238 Checksum 与 Counter 均正确；④0x11E VehSpdSts_Rdnt1≠0x0 且 VehSpd_Rdnt1≠0x1FFF；⑤0x13C VehStateDetailed≠0xF；⑥0x238 StrWhlHeatPctSet≠0x7F 且 0x173 BackLiDutyCycCmd≠0x7F。满足条件②时置 0x7CC UARTErr=0x0。0x288 的报文定义【TBD-待补充：0x288 报文定义】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 通信故障后恢复全部报文与有效值，HODErrSts_CAN 不再为 0xC、UARTErr=0x0。 |
| 覆盖需求 | SYS-0030 |
| 覆盖系统架构 | FB01, FB03, FB06 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00013　加热模块正常判定**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00013 |
| 标题 | 加热模块正常判定 |
| 描述 | 初始化完成后周期检测，同时满足以下条件时，故障管理模块应置 0x237 StrWhlHeatErr=0x0，StrWhlTempInfo 实时反馈 MAT 温度，并置 0x7CC MATOpenErr_Zone1=0x0、StrWhlHeat_ShortGNDErr=0x0：①连续 200 ms MAT 温度 <65 ℃；②感应过程中（单感应及分时复用感应）未检测到 A6 的 I>16000 且 Q<100；③感应过程中未检测到 A6 的 I<100 且 Q<100；④加热过程中未检测到 MAT 高边过流中断；⑤未检测到连续 3 次 MAT 低边过流中断；⑥连续 200 ms A2 电压处于 [0.38 V, 4.87 V)。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 无故障工况 StrWhlHeatErr=0x0 且 0x7CC 标志为 0；逐项注入后不再为正常。 |
| 覆盖需求 | SYS-0034 |
| 覆盖系统架构 | FB01, FB05, SYS_EXT_01, SYS_EXT_03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00014　StrWhlHeatErr 优先级仲裁**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00014 |
| 标题 | StrWhlHeatErr 优先级仲裁 |
| 描述 | 当多个加热相关故障同时存在时，故障管理模块应从高优先级向低优先级判断，按识别到的最高优先级故障设置 0x237 StrWhlHeatErr（优先级见 4.9.1 表）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 同时注入 MAT 短路与过温，StrWhlHeatErr=0x1；短路恢复后输出过温对应值。 |
| 覆盖需求 | SYS-0034 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00015　MAT 开路故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00015 |
| 标题 | MAT 开路故障 |
| 描述 | 在感应过程中（单感应及分时复用感应）连续 30 ms 检测到 A6 的 I<100 且 Q<100 时，故障管理模块应：置 0x237 StrWhlHeatErr=0x2、StrWhlHeatSts=0x0；按优先级置 HODErrSts_CAN=0x5、HODRespErr_CAN=0x1、HODSts_CAN=0x3；置 0x7CC MATOpenErr_Zone1=0x1；禁能加热功能；记录 DTC B22C013。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 断开 MAT 连接，30 ms 后上述信号与 DTC 置位，加热停止；未满 30 ms 不触发。 |
| 覆盖需求 | SYS-0035 |
| 覆盖系统架构 | FB01, FB05, SYS_EXT_01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00016　MAT 短路/过流故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00016 |
| 标题 | MAT 短路/过流故障 |
| 描述 | 满足以下任一条件时，故障管理模块应：置 0x237 StrWhlHeatErr=0x1、StrWhlHeatSts=0x0；按优先级置 HODErrSts_CAN=0x5、HODRespErr_CAN=0x1、HODSts_CAN=0x3；置 0x7CC StrWhlHeat_ShortGNDErr=0x1；禁能加热功能；记录 DTC B22C111：①MAT 短路：感应过程中连续 30 ms 检测到 A6 的 I>16000 且 Q<100；②MAT 过流：连续 3 次 MAT 低边过流中断且检测到 A6 的 I>16000 且 Q<100。满足条件①时按感应错误寄存器（BPFF、OCSEN、TX1F、TX2F）优先级设置 0x7CC SensorErr【TBD-待补充：Phoenix 感应方案下 SensorErr 编码定义】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | MAT 对地短路及注入 3 次低边过流，检查信号、DTC 与加热禁能。 |
| 覆盖需求 | SYS-0036, SYS-0021 |
| 覆盖系统架构 | FB01, FB05, SYS_EXT_01, SYS_INT_16 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00017　加热过温与 NTC 开短路故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00017 |
| 标题 | 加热过温与 NTC 开短路故障 |
| 描述 | 初始化完成后周期检测，满足以下任一条件时，故障管理模块应置 StrWhlHeatSts=0x0、按优先级置 HODErrSts_CAN=0x7（Heating Error）并禁用加热功能：①连续 200 ms MAT 温度 ≥65 ℃（StrWhlTempInfo 实时反馈，关断 A3）；②连续 200 ms A2 电压 ≥4.87 V（NTC 开路，StrWhlTempInfo 输出无效值，0x7CC NTC_OpenErr=0x1，DTC B22B013）；③连续 200 ms A2 电压 ≤0.3 V（NTC 短路，StrWhlTempInfo 输出无效值，0x7CC NTC_ShortGNDErr=0x1，DTC B22B111）。过温对应的 StrWhlHeatErr 编码【TBD-待补充：过温时 StrWhlHeatErr 值（优先级表为 0x5，信号定义中 0x5 为 Invalid）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 分别加热 MAT 至 66 ℃、断开 NTC、短接 NTC 并保持 200 ms，检查信号、DTC 与加热禁用。 |
| 覆盖需求 | SYS-0037 |
| 覆盖系统架构 | FB01, SYS_EXT_03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00018　加热过温与 NTC 故障恢复**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00018 |
| 标题 | 加热过温与 NTC 故障恢复 |
| 描述 | 在初始化完成且无 MAT 故障的前提下，已确认加热过温故障后：连续 200 ms A2 电压处于 [0.38 V, 4.87 V) 时，故障管理模块应置 0x7CC NTC_OpenErr=0x0、NTC_ShortGNDErr=0x0；同时满足连续 200 ms MAT 温度 <35 ℃ 时，清除加热过温故障，加热功能按加热开启条件恢复。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 过温后降温至 34 ℃ 保持 200 ms，故障清除；36 ℃ 时不清除；NTC 恢复连接后 NTC 标志清零。 |
| 覆盖需求 | SYS-0038 |
| 覆盖系统架构 | FB01, SYS_EXT_03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00019　SWC 硬线故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00019 |
| 标题 | SWC 硬线故障 |
| 描述 | SWC 模块上电且初始化完成后周期检测，满足以下任一条件时，故障管理模块应置 0x29F SWCFailSts=0x1（Fail）并记录对应 DTC，同时将左右开关全部按键信号（0x29F SWCLe_/SWCRi_ Le/Cent/Ri/Up/DwnPushSwtSts 与 0x04D SWCLe_/SWCRi_ BarBtm/BarTopPressed）强制为 0x0（Not Pressed）：①连续 150 ms C1 电压为 1.1±0.3 V（对地短路，并置 0x7CC SWCShortGNDErr=0x1）；②连续 150 ms C1 电压为 5±0.3 V（对电源短路/开路，并置 0x7CC SWCOpenErr=0x1）；③连续 150 ms C1 电压 <2.1 V 或 >3.63 V（不含①②）；④连续 30 s±3 s C1 电压为 2.1±0.3 V。条件③④下是否改为仅屏蔽触发键【TBD-待补充：条件③④的按键屏蔽范围（系统需求两处描述不一致）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 分别将 C1 对地短路、对电源短路、置 1.5 V、保持 2.1 V 30 s，检查 SWCFailSts、按键屏蔽、0x7CC 标志与 DTC。 |
| 覆盖需求 | SYS-0039 |
| 覆盖系统架构 | FB01, FB06, SYS_EXT_09 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00020　SWC 按键卡滞故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00020 |
| 标题 | SWC 按键卡滞故障 |
| 描述 | 持续 30 s±3 s 检测到 UART 上报某按键为 0x1（Pressed）时（左：SWCLe_Up/Le/Dwn/Ri/CentPushSwtSts、SWCLe_BarTopPressed、SWCLe_BarBtmPressed、SWCLe_EPSWPushSwt1Sts、SWCLe_EPSEPushSwt1Sts；右：SWCRI_Up/Le/Dwn/Ri/CentPushSwtSts、SWCRI_BarTopPressed、SWCRI_BarBtmPressed），故障管理模块应置 0x29F SWCFailSts=0x1、记录对应卡滞 DTC，并仅将触发故障的按键 CAN 信号强制为 0x0；左开关卡滞置 0x237 HODErrSts_CAN=0xD（Left SWC Error），右开关卡滞置 0xE（Right SWC Error）（按优先级）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 模拟单键 UART Pressed 持续 33 s，对应 CAN 信号被屏蔽、SWCFailSts=0x1、HODErrSts_CAN=0xD/0xE、DTC 置位；27 s 内松开不触发。 |
| 覆盖需求 | SYS-0039 |
| 覆盖系统架构 | FB01, FB06 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00021　SWC 物理通道异常与 UART 信号无效故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00021 |
| 标题 | SWC 物理通道异常与 UART 信号无效故障 |
| 描述 | 满足以下任一条件时，故障管理模块应置 0x29F SWCFailSts=0x1 并记录对应 DTC：①持续 30 s±3 s UART 上报 SWCRI_ADPhySts=0x1（Pressed）；②UART 上报 SWCRI_ADPhySts=0x2（Abnormal）；③UART 0x11 中 SWCLe_CentPushSwtSts、SWCLe_BarTopPressed、SWCLe_BarBtmPressed 或 SWCLe_CentPushSwtSts_1=0x2（Invalid）；④右开关 SWCRI_BarTopPressed=0x2（Invalid）或 SWCRI_ADPhySts=0x2（Abnormal）。条件①②置 HODErrSts_CAN=0xE 并屏蔽右开关触发键。条件③④的报文 ID 与屏蔽范围【TBD-待补充：类别 D 条件中的报文 ID（系统需求写为 0x12）与按键屏蔽范围】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 按条件逐项注入 UART 信号值，检查 SWCFailSts、HODErrSts_CAN 与 DTC。 |
| 覆盖需求 | SYS-0039 |
| 覆盖系统架构 | FB01, FB06 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00022　SWC 故障恢复**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00022 |
| 标题 | SWC 故障恢复 |
| 描述 | SWC 模块故障（硬线故障、按键卡滞、物理通道异常、UART 信号无效）的恢复条件与恢复后动作【TBD-待补充：SWC 模块故障恢复条件（系统需求未定义）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 按确定的恢复条件验证 SWCFailSts 与按键信号恢复。 |
| 覆盖需求 | SYS-0039 |
| 覆盖系统架构 | FB01, FB06 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00023　SWC 供电短路故障**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00023 |
| 标题 | SWC 供电短路故障 |
| 描述 | SWC 模块上电且初始化完成后周期检测，连续 200 ms 检测到 C4 电压 ≤0.5 V 时，故障管理模块应：置 0x7CC SWCPower_ShortGNDErr=0x1；置 0x29F SWCFailSts=0x1 及左右开关 Up/Dwn/Cent/Le/Ri 按键信号为 0x0；置 0x04D SWCLeSts=0x1、SWCRiSts=0x1 及 SWCLe_/SWCRi_ BarTop/BarBtmPressed=0x0。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | C4 对地短路 200 ms，检查 0x7CC、0x29F、0x04D 信号；150 ms 不触发。 |
| 覆盖需求 | SYS-0040 |
| 覆盖系统架构 | FB01, FB06, SYS_EXT_12 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00024　SWC 供电短路故障恢复**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00024 |
| 标题 | SWC 供电短路故障恢复 |
| 描述 | 检测到 SWC 供电短路故障后，连续 200 ms 检测到 C4 电压 >0.5 V 时，故障管理模块应置 0x7CC SWCPower_ShortGNDErr=0x0。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 去除短路保持 200 ms，SWCPower_ShortGNDErr=0x0。 |
| 覆盖需求 | SYS-0012 |
| 覆盖系统架构 | FB01, FB06, SYS_EXT_12 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-DIAG-00025　DTC 管理**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-DIAG-00025 |
| 标题 | DTC 管理 |
| 描述 | 故障管理模块应按 4.9.4 DTC 表记录与上报 DTC：DTC 状态位符合 ISO 14229-1；扩展数据记录 0x01 包含发生计数、时间戳（年/月/日/时/分/秒）、里程、低压蓄电池电压、车速；电源过压、欠压时分别记录 B000117、B000116。DTC 确认、老化与清除策略【TBD-待补充：DTC 确认/老化/去抖策略（NT3_General_UDS_Diagnostic_Specification）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 故障管理 |
| 验证标准 | 逐个触发故障，通过 19 02 读取 DTC 及状态，通过 19 06 读取扩展数据，内容正确；14 FF FF FF 后 DTC 清除。 |
| 覆盖需求 | SYS-0042, SYS-0023, SYS-0025, Req-DTC-0013, Req-DTC-0014 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

### 4.9.4 DTC 定义

| DTC（显示） | DTC（Hex） | 名称 | 关联故障检测 |
|---|---|---|---|
| B000117 | 0x800117 | 电源电压高 | 电源电压过压故障 |
| B000116 | 0x800116 | 电源电压低 | 电源电压欠压故障 |
| U000388 | 0xC00388 | CAN 总线关断 | CAN Bus-off |
| U323882 / U313C82 | 0xF23882 / 0xF13C82 | 0x238 / 0x13C Message Counter 错误 | CAN 通信故障⑧⑨ |
| U313C83 / U323883 | 0xF13C83 / 0xF23883 | 0x13C / 0x238 CRC 错误 | CAN 通信故障⑥⑦ |
| U313C87 / U311E87 / U317387 / U323887 / U33B287 / U33A987 | 0xF13C87 / 0xF11E87 / 0xF17387 / 0xF23887 / 0xF3B287 / 0xF3A987 | 丢失 0x13C / 0x11E / 0x173 / 0x238 / 0x3B2 / 0x3A9 | CAN 通信故障①～⑤⑬ |
| U313C86 / U311E86 / U323886 | 0xF13C86 / 0xF11E86 / 0xF23886 | 0x13C / 0x11E / 0x238 报文无效 | CAN 通信故障⑩～⑫ |
| B223587 / B222887 | 0xA23587 / 0xA22887 | 丢失 UART 0x11 / 0x21 | UART 从节点响应超时 |
| B222982 / B222A82 | 0xA22982 / 0xA22A82 | UART 0x11 / 0x21 校验和错误 | UART Checksum 错误 |
| B222B64～B222F64 | 0xA22B64～0xA22F64 | 左开关 UART 溢出/奇偶/帧/FIFO/帧结构错误 | UART 通信故障（左） |
| B223064～B223464 | 0xA23064～0xA23464 | 右开关 UART 溢出/奇偶/帧/FIFO/帧结构错误 | UART 通信故障（右） |
| B22E042 | 0xA2E042 | HOD EEPROM 故障 | HOD EEPROM 故障 |
| B22E171 | 0xA2E171 | HOD CPU 故障 | HOD CPU 故障 |
| B22E386 | 0xA2E386 | HOD 参数配置故障 | HOD 参数配置故障 |
| B228023～B228623 | 0xA28023～0xA28623 | 左侧触摸 Up/Down/Left/Right/Center/右上/右下按键卡滞 | SWC 按键卡滞（左） |
| B228723～B229323 | 0xA28723～0xA29323 | 右侧触摸 Up/Down/Left/Right/Center/右上/右下按键卡滞 | SWC 按键卡滞（右） |
| B229423 / B229523 / B229623 | 0xA29423 / 0xA29523 / 0xA29623 | 右/左侧 AD 按键电路卡滞、右侧 AD 按键电路故障 | SWC 物理通道异常 |
| B229723 / B229823 | 0xA29723 / 0xA29823 | 西南 / 东南侧 EP 按键卡滞 | SWC 按键卡滞（EP） |
| B22A013 / B22A111 | 0xA2A013 / 0xA2A111 | 左物理按键开路 / 对地短路 | SWC 硬线故障②① |
| B22B013 / B22B111 | 0xA2B013 / 0xA2B111 | MAT NTC 开路 / 对地短路 | NTC 开路/短路 |
| B22C013 / B22C111 | 0xA2C013 / 0xA2C111 | MAT 开路 / MAT 对地短路、对电源短路、过流 | MAT 开路 / MAT 短路过流 |
| B22B211～B22B711 | 0xA2B211～0xA2B711 | 左开关中间/右上/右下/中间 1 按键短路，右开关左上/物理按键短路 | SWC UART 信号无效故障 |

## 4.10 功能 通信

### 4.10.1 功能关联

```mermaid
flowchart LR
  BUS["CAN FD 总线"] <--> COM["通信"]
  SWCL["左 SWC"] <-->|"UART"| COM
  SWCR["右 SWC"] <-->|"UART"| COM
  COM <--> APP["HOD / HEAT / SWC / DIAG"]
  COM <--> UDS["UDS / BOOT"]
  COM <--> NM["NM"]
  PWR["电源管理"] -->|"通信允许"| COM
```

### 4.10.2 功能输入输出描述

输入输出信号见 3.5（报文）与 3.6（信号）。

### 4.10.3 功能需求

**HOD-SWRD-PHOENIX-COM-00001　CAN FD 通信**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-COM-00001 |
| 标题 | CAN FD 通信 |
| 描述 | 通信模块应按 CAN FD 通信矩阵 NT3_NIO_CANFD_info_V_3_6_0 中节点 SWC 的定义收发报文，物理层符合 ISO 11898-5、数据链路层符合 ISO 11898-1，位速率 2 Mbit/s（±0.1%）；在电源管理模块禁止通信时停止收发。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 通信 |
| 验证标准 | CANoe 加载通信矩阵进行一致性测试：报文 ID、长度、信号布局、位速率符合矩阵；通信关闭条件下无收发。 |
| 覆盖需求 | SYS-0041 |
| 覆盖系统架构 | FB01, FB03, SYS_EXT_07, SYS_EXT_08, SYS_INT_04, SYS_INT_05 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-COM-00002　CAN 报文周期发送**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-COM-00002 |
| 标题 | CAN 报文周期发送 |
| 描述 | 通信模块应按以下周期发送报文：0x237 100 ms、0x29F 20 ms、0x04D 10 ms、0x7CC【TBD-待补充：0x7CC 发送周期】；周期误差符合 NT3_CAN_Networking_Specification。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 通信 |
| 验证标准 | CANoe 统计各报文周期，平均值与抖动符合要求。 |
| 覆盖需求 | SYS-0041 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-COM-00003　CAN 报文接收与超时监控**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-COM-00003 |
| 标题 | CAN 报文接收与超时监控 |
| 描述 | 通信模块应接收 0x11E、0x13C、0x173、0x238、0x5E0 报文并解析信号，按故障管理模块要求的门限（0x11E/0x13C/0x173 200 ms，0x238 1 s，0x3B2/0x3A9 5 s）监控接收超时并上报。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 通信 |
| 验证标准 | 停发各报文，超时门限到达时上报超时；恢复后超时清除。 |
| 覆盖需求 | SYS-0041, SYS-0029 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-COM-00004　发送报文 E2E 保护**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-COM-00004 |
| 标题 | 发送报文 E2E 保护 |
| 描述 | 通信模块应对 0x237（HOD_237_CRC 16 bit、HOD_237_MsgCntr 8 bit）与 0x29F（SWC_29F_CRC 8 bit、SWC_29F_MsgCntr 4 bit，0～14 循环）计算并填充 CRC 与报文计数器。E2E 配置文件、CRC 多项式与 Data ID【TBD-待补充：E2E Profile、CRC 多项式与 Data ID】。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 通信 |
| 验证标准 | 抓取发送报文，按确定的 E2E 配置计算 CRC 与计数器，与报文内容一致；计数器连续递增并正确回绕。 |
| 覆盖需求 | SYS-0041 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-COM-00005　接收报文 E2E 校验**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-COM-00005 |
| 标题 | 接收报文 E2E 校验 |
| 描述 | 通信模块应对 0x13C（ZONE_13C_CRC 8 bit、ZONE_13C_MsgCntr 4 bit）与 0x238（ZONE_238_CRC 16 bit、ZONE_238_MsgCntr 8 bit）执行 CRC 与计数器校验，将 Checksum 错误与连续 Counter 错误上报故障管理模块；校验失败帧的信号不得用于功能判定。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 通信 |
| 验证标准 | 注入 CRC 错误帧与计数器跳变帧，检查错误被上报且该帧信号未生效。 |
| 覆盖需求 | SYS-0041, SYS-0029 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-COM-00006　UART 物理参数**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-COM-00006 |
| 标题 | UART 物理参数 |
| 描述 | 通信模块应以 19200 bit/s、8 数据位、1 停止位、奇校验与左右 SWC 进行 UART 通信。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 通信 |
| 验证标准 | 示波器/逻辑分析仪测量位宽与帧格式符合参数。 |
| 覆盖需求 | SYS-0041 |
| 覆盖系统架构 | FB01, FB06, SYS_EXT_10, SYS_EXT_11, SYS_EXT_14, SYS_EXT_15, SYS_INT_14 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-COM-00007　UART 帧格式与校验**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-COM-00007 |
| 标题 | UART 帧格式与校验 |
| 描述 | 通信模块应按 UART 帧格式收发：BYTE0 起始字节 0xAA，BYTE1 PID（低 6 位为 ID，P0=ID0⊕ID1⊕ID2⊕ID4，P1=¬(ID1⊕ID3⊕ID4⊕ID5)），BYTE2～BYTE9 数据段，BYTE10 校验和（起始字节+PID+数据段作带进位加法，结果≥256 时减 255，最终取反），BYTE11 结束字节 0xFE；接收时按相同算法校验（和与校验字节相加为 0xFF 为正确）。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 通信 |
| 验证标准 | 对全部报文 ID 计算 PID 与校验和并与 UART 矩阵比对；注入错误校验和/结束字节，接收方判定错误。 |
| 覆盖需求 | SYS-0041 |
| 覆盖系统架构 | FB01, FB06 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-COM-00008　UART 主节点调度**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-COM-00008 |
| 标题 | UART 主节点调度 |
| 描述 | 通信模块作为 UART 主节点应控制全部报文调度：帧头始终由 HOD 发送，SWC 不主动发送帧头；正常工作期间以 20 ms 周期调度 0x10、0x11（左）与 0x20、0x21（右），事件报文 0x1A、0x2A、0x1E、0x2E 按 SWC 模块请求调度。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 通信 |
| 验证标准 | UART 抓包确认各报文周期 20 ms±1 ms，帧头均由 HOD 发出。 |
| 覆盖需求 | SYS-0041, SYS-0002 |
| 覆盖系统架构 | FB01, FB06, SYS_INT_14 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-COM-00009　UART 接收错误监控**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-COM-00009 |
| 标题 | UART 接收错误监控 |
| 描述 | 通信模块应检测 UART 溢出、奇偶校验、帧、接收 FIFO 错误，以及 PID 错误、校验和错误、结束字节非 0xFE、从节点响应超时，并分左右开关上报故障管理模块；错误帧数据不得用于按键识别。从节点响应超时时间【TBD-待补充：UART 从节点响应超时时间】。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 通信 |
| 验证标准 | 逐项注入 UART 错误，检查上报类型正确，按键输出不受错误帧影响。 |
| 覆盖需求 | SYS-0029, SYS-0041 |
| 覆盖系统架构 | FB01, FB06 |
| 发布计划 | B样 |

## 4.11 功能 诊断服务

### 4.11.1 功能关联

```mermaid
flowchart LR
  TESTER["诊断仪 0x62A / 0x601"] --> UDS["诊断服务"]
  UDS -->|"0x6AA"| TESTER
  UDS <--> DIAG["故障管理（DTC）"]
  UDS <--> NVM["NVM（DID）"]
  UDS -->|"10 02"| BOOT["Bootloader"]
```

### 4.11.2 功能输入输出描述

| 服务 | 子功能 | 支持 | 会话（APP） | 安全等级 |
|---|---|---|---|---|
| 0x10 DiagnosticSessionControl | 01 / 02 / 03 | Y | 默认/编程/扩展 | — |
| 0x11 ECUReset | 01 Hard Reset | Y（02/03 不支持） | 默认/扩展 | — |
| 0x14 ClearDiagnosticInformation | FF FF FF | Y（分组清除不支持） | 默认/扩展 | — |
| 0x19 ReadDTCInformation | 01 / 02 / 06 / 0A | Y（04 不支持） | 默认/扩展 | — |
| 0x22 ReadDataByIdentifier | — | Y | 默认/扩展 | — |
| 0x27 SecurityAccess | 03/04（L2）、07/08（L4） | Y（09/0A 不支持） | 扩展 / 编程 | L2 / L4 |
| 0x28 CommunicationControl | 00 / 01 | Y（02～05 不支持） | 扩展 | — |
| 0x2E WriteDataByIdentifier | — | Y | 扩展 | L2 |
| 0x2F InputOutputControlByIdentifier | — | N | — | — |
| 0x31 RoutineControl | 01 StartRoutine | Y（02/03 不支持） | 扩展/编程 | L2/L4 |
| 0x34 / 0x36 / 0x37 | — | Y | 编程 | L4 |
| 0x3E TesterPresent | 00 | Y | 全部 | — |
| 0x85 ControlDTCSetting | 01 / 02 | Y | 扩展 | — |

### 4.11.3 功能需求

**HOD-SWRD-PHOENIX-UDS-00001　诊断通信寻址**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-UDS-00001 |
| 标题 | 诊断通信寻址 |
| 描述 | 诊断服务模块应基于 DoCAN 实现诊断通信：物理请求 ID 0x62A，功能请求 ID 0x601，响应 ID 0x6AA；网络层参数：N_As/N_Ar 70 ms，N_Bs 1000 ms，N_Cr 1000 ms，N_Br、N_Cs <70 ms；Block Size 0；STmin APP 模式 20 ms、Bootloader 模式 0 ms。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | UDS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 诊断服务 |
| 验证标准 | 诊断仪物理/功能寻址请求均能得到正确响应；多帧传输时 FC 帧 BS、STmin 符合要求。 |
| 覆盖需求 | SYS-0042 |
| 覆盖系统架构 | FB01, FB03, SYS_EXT_07, SYS_EXT_08 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-UDS-00002　诊断服务支持**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-UDS-00002 |
| 标题 | 诊断服务支持 |
| 描述 | 诊断服务模块应按 4.11.2 表支持诊断服务、子功能、会话与安全等级，不支持的服务/子功能返回相应否定响应码（NRC）；SPRMIB 抑制正响应按 NT3_General_UDS_Diagnostic_Specification 执行。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | UDS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 诊断服务 |
| 验证标准 | 按服务表逐项执行正/负测试，响应与会话、安全等级限制一致。 |
| 覆盖需求 | SYS-0042 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-UDS-00003　应用层时间参数**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-UDS-00003 |
| 标题 | 应用层时间参数 |
| 描述 | 诊断服务模块应满足应用层时间参数：P2Server ≤50 ms，P2*Server ≤2000 ms，S3Server 5000 ms（非默认会话无请求 5 s 后回到默认会话），P4Server ≤300 s；ECU 复位时间小于 1 s 时 0x11 正响应不携带 reset_time 参数。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | UDS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 诊断服务 |
| 验证标准 | 测量响应时间与会话超时，满足参数要求。 |
| 覆盖需求 | SYS-0042 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-UDS-00004　DID 读写**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-UDS-00004 |
| 标题 | DID 读写 |
| 描述 | 诊断服务模块应支持 0x22 读取以下 DID：0xF110 硬件号（11）、0xF111 硬件基线号（2）、0xF118 软件号（11）、0xF119 软件基线号（2）、0xF010 刷写次数（4）、0xF15B 读取指纹（12）、0xF186 当前会话（1）、0xF18A 供应商代码（8）、0xF18B 生产日期（3）、0xF19E 诊断数据库版本（3）、0xF150 Bootloader 版本（10）、0xF18C ECU 序列号（12）、0xF193 供应商硬件号（9）、0xF195 供应商软件号（10）；支持 0x2E 写入 0xF15A 写指纹（12）。DID 数据内容【TBD-待补充：各 DID 的具体取值（零件号、版本号、供应商代码）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | UDS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 诊断服务 |
| 验证标准 | 逐个读取 DID，长度与格式正确；写入 0xF15A 后读取 0xF15B 内容一致。 |
| 覆盖需求 | SYS-0042 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-UDS-00005　安全访问**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-UDS-00005 |
| 标题 | 安全访问 |
| 描述 | 诊断服务模块应支持安全访问 Level 2（27 03/04）与 Level 4（27 07/08）。种子-密钥算法、失败次数限制与延时【TBD-待补充：安全访问算法、尝试次数与锁定延时（依据客户规范与 TARA）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | UDS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 诊断服务 |
| 验证标准 | 使用正确密钥解锁成功；错误密钥返回 NRC 0x35，超过次数后返回 NRC 0x36/0x37。 |
| 覆盖需求 | SYS-0042 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-UDS-00006　DTC 诊断服务**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-UDS-00006 |
| 标题 | DTC 诊断服务 |
| 描述 | 诊断服务模块应支持 0x19 01/02/06/0A 读取 DTC 数量、状态、扩展数据与支持的 DTC，0x14 FF FF FF 清除全部 DTC，0x85 01/02 控制 DTC 记录开关（关闭期间不更新 DTC 状态）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | UDS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 诊断服务 |
| 验证标准 | 触发故障后读取 DTC；执行 85 02 后触发新故障，DTC 不记录；85 01 后恢复记录。 |
| 覆盖需求 | SYS-0042 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-UDS-00007　通信控制**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-UDS-00007 |
| 标题 | 通信控制 |
| 描述 | 诊断服务模块应支持 0x28 00（使能收发）与 0x28 01（使能接收、禁止发送），作用于应用报文【TBD-待补充：0x28 作用的报文类型（应用报文/网络管理报文）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | UDS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 诊断服务 |
| 验证标准 | 执行 28 01 后应用报文停止发送、仍能接收诊断请求；28 00 后恢复。 |
| 覆盖需求 | SYS-0042 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

## 4.12 功能 引导程序

### 4.12.1 功能关联

```mermaid
flowchart LR
  TESTER["诊断仪 / OTA"] -->|"10 02 / 27 07-08 / 31 / 34 / 36 / 37"| BOOT["Bootloader"]
  BOOT --> FLASH["PFlash（APP）"]
  BOOT --> NVM["NVM（F010 / F15A）"]
```

### 4.12.2 功能输入输出描述

刷写数据经诊断请求 0x62A 输入，响应经 0x6AA 输出；例程见下表。

| RID | 名称 | 会话 | 安全等级 |
|---|---|---|---|
| 0x0202 | Check Memory（内存检查） | 编程 | L4 |
| 0x0203 | CheckProgrammingPreCondition（重编程预条件检查） | 扩展 | Locked/L2 |
| 0xFF00 | EraseMemory（擦除内存） | 编程 | L4 |
| 0xFF01 | CheckProgrammingDependencies（编程依赖性检查） | 编程 | L4 |

### 4.12.3 功能需求

**HOD-SWRD-PHOENIX-BOOT-00001　基于 CAN 的软件刷写**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-BOOT-00001 |
| 标题 | 基于 CAN 的软件刷写 |
| 描述 | Bootloader 应支持通过 CAN（DoCAN）刷写应用软件，刷写流程符合 NT3_Flash_Programming_Specification：编程会话 10 02、安全访问 Level 4、例程 0xFF00 擦除、0x34/0x36/0x37 下载、例程 0x0202 内存校验（RSA3072）、例程 0xFF01 编程依赖性检查、0x11 01 复位；刷写文件格式为 Hex，需先下载 Flash Driver。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | BOOT |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 引导程序 |
| 验证标准 | 使用刷写工具完成完整刷写流程，刷写后应用正常运行；篡改签名时 0x0202 校验失败且不跳转应用。 |
| 覆盖需求 | SYS-0043, TMP-STK-SOR-5.11-19 |
| 覆盖系统架构 | FB01, FB03, SYS_EXT_07, SYS_EXT_08 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-BOOT-00002　刷写前置条件检查**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-BOOT-00002 |
| 标题 | 刷写前置条件检查 |
| 描述 | 执行例程 0x0203（31 01 02 03）时，软件应检查刷写前置条件并返回结果。前置条件【TBD-待补充：刷写前置条件（诊断参数模板示例为车速 ≤3 km/h、电压 9～16 V，需确认）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | BOOT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 引导程序 |
| 验证标准 | 分别在满足/不满足前置条件时执行 0x0203，结果正确。 |
| 覆盖需求 | SYS-0043 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-BOOT-00003　刷写性能**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-BOOT-00003 |
| 标题 | 刷写性能 |
| 描述 | 整个应用软件刷写时间应不超过 90 s。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | BOOT |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 引导程序 |
| 验证标准 | 在标准网络负载下多次刷写，最长时间 ≤90 s。 |
| 覆盖需求 | SYS-0043 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-BOOT-00004　刷写记录**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-BOOT-00004 |
| 标题 | 刷写记录 |
| 描述 | Bootloader 应在每次刷写后更新 0xF010 刷写尝试计数（最大 65535）及刷写指纹（0xF15A 写入，0xF15B 读取：刷写日期年/月/日与维修门店/工具代码）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | BOOT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 引导程序 |
| 验证标准 | 刷写前后读取 0xF010 递增 1，0xF15B 内容与写入的指纹一致。 |
| 覆盖需求 | SYS-0043 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-BOOT-00005　启动校验与应用跳转**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-BOOT-00005 |
| 标题 | 启动校验与应用跳转 |
| 描述 | Bootloader 应在上电时校验应用程序有效性，有效时跳转至应用，无效时停留在 Bootloader 等待刷写。有效性判据与刷写中断恢复机制【TBD-待补充：应用有效性判据、刷写中断恢复与 Bootloader 自身更新策略】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | BOOT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 引导程序 |
| 验证标准 | 刷写中途断电后上电，控制器停留在 Bootloader 并可重新刷写；完整刷写后正常跳转应用。 |
| 覆盖需求 | SYS-0043 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

## 4.13 功能 网络管理

### 4.13.1 功能关联

```mermaid
flowchart LR
  BUS["CAN FD（NM 0x505）"] --> NM["网络管理"]
  NM -->|"NM 0x52A"| BUS
  NM -->|"通信请求 / 休眠"| COM["通信"]
  NM -->|"收发器模式"| OUT["输出管理"]
```

### 4.13.2 功能输入输出描述

NM 报文与时间参数见 3.5.3。

### 4.13.3 功能需求

**HOD-SWRD-PHOENIX-NM-00001　AUTOSAR CAN 网络管理**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-NM-00001 |
| 标题 | AUTOSAR CAN 网络管理 |
| 描述 | 网络管理模块应按 AUTOSAR CAN NM 实现网络管理状态机（Bus-Sleep、Repeat Message、Normal Operation、Ready Sleep、Prepare Bus-Sleep），发送 NM 报文 0x52A（NM_SWC），接收 NM 报文 0x505（NM_ZONE_FTM），并遵循 HOD_Cetus_Network_Management 规范。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 网络管理 |
| 验证标准 | 按网络管理测试规范验证状态迁移、NM 报文内容与源节点 ID。 |
| 覆盖需求 | SYS-0044 |
| 覆盖系统架构 | FB01, FB03, SYS_EXT_07, SYS_EXT_08 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-NM-00002　网络管理时间参数**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-NM-00002 |
| 标题 | 网络管理时间参数 |
| 描述 | 网络管理模块应满足：NM-Timeout Timer 2000 ms（±1%）、Repeat Message Timer 3200 ms（±1%）、Wait Bus Sleep Timer 2000 ms（±1%）、立即 NM 报文 5 次（可配 0～255）且间隔 50 ms（±10%）、正常 NM 报文周期 640 ms（±5%）、NM 报文发送偏移 0～100 ms（±10%）、Time_StartNM_TX 10 ms（±10%）；以上参数均可配置。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 网络管理 |
| 验证标准 | CANoe 测量各定时参数，满足标称值与容差。 |
| 覆盖需求 | SYS-0044 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-NM-00003　唤醒与休眠**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-NM-00003 |
| 标题 | 唤醒与休眠 |
| 描述 | 控制器上电后接收网络管理信号并唤醒，执行初始化；总线休眠条件满足后停止应用报文发送并将 CAN 收发器置于待机模式。唤醒源、本地唤醒请求及休眠后 MCU 低功耗模式【TBD-待补充：唤醒源与休眠策略（HSI 中 MCU 仅使用 RUN 模式）】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 网络管理 |
| 验证标准 | 发送/停发 NM 报文，验证控制器唤醒初始化与总线休眠过程符合时间参数。 |
| 覆盖需求 | SYS-0044, SYS-0001 |
| 覆盖系统架构 | FB01, FB03, SYS_INT_06 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-NM-00004　部分网络（PN）**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-NM-00004 |
| 标题 | 部分网络（PN） |
| 描述 | NM 报文中的部分网络信息（PtlNetInfo、PN1～PN48）与 ActvWakeup、RepMsgReq、NetMngtCoorn 等控制位应按网络管理规范设置。本节点所属的 PN 簇【TBD-待补充：本节点 PN 簇分配与 PN 唤醒要求】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 网络管理 |
| 验证标准 | 检查 NM 报文控制位与 PN 位设置符合规范。 |
| 覆盖需求 | SYS-0044 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

# 5 非功能需求

## 5.1 软件版本

软件版本通过以下 DID 标识：0xF118 整车厂软件零件号与版本号（11 字节）、0xF119 软件基线号（2 字节）、0xF195 供应商软件版本号（10 字节）、0xF150 Bootloader 版本号（10 字节）、0xF19E 诊断数据库版本（3 字节）。

**HOD-SWRD-PHOENIX-SYS-00001　软件版本标识**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SYS-00001 |
| 标题 | 软件版本标识 |
| 描述 | 软件应通过 DID 0xF118、0xF119、0xF195、0xF150、0xF19E 提供可读的软件版本标识，每次发布的软件版本号唯一且与配置管理记录一致。版本号编码规则【TBD-待补充：软件版本号编码规则】。 |
| 类型 | Non-Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 系统级约束 |
| 验证标准 | 读取上述 DID，内容与发布记录一致。 |
| 覆盖需求 | SYS-0042, SYS-0050 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

## 5.2 实时约束

**HOD-SWRD-PHOENIX-SYS-00002　总线请求响应时间**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SYS-00002 |
| 标题 | 总线请求响应时间 |
| 描述 | 从软件收到总线信号请求到将响应结果反馈到总线上的最大时间应不超过 500 ms。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 系统级约束 |
| 验证标准 | 对 HODFuncReq_CAN、StrWhlHeatCmd、BackLiDutyCycCmd 等请求测量请求帧到响应信号变化的时间，最大值 ≤500 ms。 |
| 覆盖需求 | SYS-0045 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SYS-00003　任务最大运行时间**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SYS-00003 |
| 标题 | 任务最大运行时间 |
| 描述 | 软件任意 Task 的单次最大运行时间应不超过 1 ms。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 系统级约束 |
| 验证标准 | 通过 GPIO 翻转或跟踪工具测量各任务最长执行时间（含最坏路径），均 ≤1 ms。 |
| 覆盖需求 | SYS-0048 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SYS-00004　时间参数精度**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SYS-00004 |
| 标题 | 时间参数精度 |
| 描述 | 软件实现的时间判定参数误差应满足：ms 级 ±1 ms，s 级 ±100 ms；另有标注的除外（如供电过低判定 1 s±10%、SWC 卡滞 30 s±3 s）。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 系统级约束 |
| 验证标准 | 对各去抖/超时计时器进行边界测试，判定时刻在误差范围内。 |
| 覆盖需求 | SYS-0045 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

## 5.3 资源约束

内存分配参考平台 HSI：PFlash 0x00000000 起 64 KB 为 Bootloader，0x00010000 起 192 KB 为应用程序；DFlash 分配见第 6 章。Phoenix MCU 的存储容量与分区【TBD-待补充：Phoenix 存储分区确认】。

**HOD-SWRD-PHOENIX-SYS-00005　资源使用率**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SYS-00005 |
| 标题 | 资源使用率 |
| 描述 | 在 SOP 阶段，ECU 的 FLASH、RAM、NV-RAM 资源使用率及 MCU 负载均不得超过 80%。 |
| 类型 | Non-Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 系统级约束 |
| 验证标准 | 根据链接 map 文件统计 FLASH/RAM/NV-RAM 占用率，结合负载测量，均 ≤80%。 |
| 覆盖需求 | SYS-0046 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SYS-00006　CPU 负载**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SYS-00006 |
| 标题 | CPU 负载 |
| 描述 | 软件运行时 CPU 最大负载应不超过 60%（含最坏工况：分时复用加热、全部报文收发、诊断会话）。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 系统级约束 |
| 验证标准 | 在最坏工况下用空闲任务计数或跟踪工具测量 CPU 负载，峰值 ≤60%。 |
| 覆盖需求 | SYS-0047 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

## 5.4 质量约束

### 5.4.1 文件命名规则

【TBD-待补充：公司软件文件命名规则（规范文档名称与编号）】

### 5.4.2 编码规范

【TBD-待补充：适用的编码规范（如 MISRA C:2012 及公司编码规范）及偏离管理要求】

### 5.4.3 代码命名规范

【TBD-待补充：公司代码命名规范】

## 5.5 设计规范

【TBD-待补充：公司软件设计规范（架构/详细设计方法与模板）】

## 5.6 可靠性

**HOD-SWRD-PHOENIX-SYS-00007　可靠性**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SYS-00007 |
| 标题 | 可靠性 |
| 描述 | 软件应支持控制器满足 10 年/20 万公里寿命内累计失效率 ≤5% 的可靠性要求（NIO-TP.20.002-2023）：异常时通过看门狗与故障安全状态（加热禁能、HODSts_CAN=0x3）保证可控，故障消除后按恢复条件自动恢复。 |
| 类型 | Non-Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 系统级约束 |
| 验证标准 | 可靠性试验（耐久、温度循环、电源扰动）期间软件无死机、无非预期复位，故障注入后均进入安全状态并可恢复。 |
| 覆盖需求 | SYS-0049 |
| 覆盖系统架构 | FB01, FB02 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-SYS-00008　可维护性**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SYS-00008 |
| 标题 | 可维护性 |
| 描述 | 软件应支持售后维护：通过 UDS 读取版本信息、DTC 及扩展数据，支持清除 DTC 与基于 CAN 的软件刷写，满足 Cetus_HOD_SOR 第 17 章合作伙伴售后要求。 |
| 类型 | Non-Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 系统级约束 |
| 验证标准 | 售后诊断工具执行读版本、读/清 DTC、刷写流程，全部成功。 |
| 覆盖需求 | SYS-0050 |
| 覆盖系统架构 | FB01, FB03 |
| 发布计划 | B样 |

## 5.7 安全性

### 5.7.1 功能安全

**HOD-SWRD-PHOENIX-SYS-00009　功能安全需求**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SYS-00009 |
| 标题 | 功能安全需求 |
| 描述 | 软件应实现功能安全技术需求（R&D 405-HOD ALPS_TSR&TSC）分配给软件的安全需求。软件安全需求清单与 ASIL 等级【TBD-待 HARA：功能安全分析结果与软件安全需求（干系人目标：HOD 检测 ASIL B、SWC ASIL B、方向盘加热 QM）】。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | 评审；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 系统级约束 |
| 验证标准 | 安全需求经评审确认并完成追溯，安全机制按 TSR 验证通过。 |
| 覆盖需求 | SYS-0059, TMP-STK-SOR-5.11-05, TMP-STK-SOR-5.11-11, TMP-STK-SOR-5.11-18 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

### 5.7.2 网络安全

系统需求网络安全章节未定义需求。网络安全需求【TBD-待补充：TARA 结论与网络安全需求（安全访问、安全刷写、报文认证等）】。

## 5.8 物理/机械需求（软件不适用）

以下系统需求属于结构/机械域，由硬件与结构设计实现，软件不承接：SYS-0052 尺寸要求（总成 ≤45×45×13 mm）、SYS-0053 重量要求（≤100 g）、SYS-0054 材料要求、SYS-0055 包装要求。

# 6 非易失性存储器内容

## 6.1 数据内存内容定义

下表为 DFlash/EEPROM 数据分配（地址参考平台 HSI，Phoenix 地址与容量【TBD-待补充：Phoenix NVM 数据字典（地址、长度、默认值、写入时机、冗余与校验方式）】）。

| 区域 / 数据 | 参考起始地址 | 大小 | 内容 | 写入时机 |
|---|---|---|---|---|
| 标定数据（预留） | 0x01000000 | 24 KB | HOD 阈值/迟滞、温度补偿等标定参数 | 标定/产线 |
| 主区数据 | 0x01006000 | 8 KB | 应用参数主份 | 参数更新时 |
| 备份区数据 | 0x01008000 | 8 KB | 应用参数备份 | 参数更新时 |
| DTC 数据 | 0x0100A000 | 8 KB | DTC 状态、扩展数据 | DTC 状态变化 / 下电前 |
| 刷写指纹 | 0x0100C000 | 8 KB | 0xF15A / 0xF15B | 刷写时 |
| 刷写计数 | 0x0100E000 | 8 KB | 0xF010 | 刷写时 |
| 生产信息 | 0x01010000 | 8 KB | 0xF18B 生产日期 / 0xF18C 序列号 | 产线写入 |
| 硬件信息 | 【TBD-待补充：存储地址】 | — | 0xF110 硬件号、0xF111 硬件基线号、0xF193 供应商硬件号 | 产线写入 |

**HOD-SWRD-PHOENIX-NVM-00001　EEPROM 数据校验**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-NVM-00001 |
| 标题 | EEPROM 数据校验 |
| 描述 | NVM 模块应为存储数据提供 checksum 校验，在上电自检时供连续 3 次读取校验使用；校验失败时报告 EEPROM 故障。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NVM |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 非易失存储 |
| 验证标准 | 篡改存储数据后上电，校验失败被检测并报告；正常数据校验通过。 |
| 覆盖需求 | SYS-0019 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-NVM-00002　主备份存储**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-NVM-00002 |
| 标题 | 主备份存储 |
| 描述 | NVM 模块应对应用参数采用主区与备份区双份存储，主区数据损坏时可由备份区恢复。主备切换与修复策略【TBD-待补充：主备份切换与修复策略】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NVM |
| 测试 | SWE.4 单元测试；SWE.5 集成测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 非易失存储 |
| 验证标准 | 破坏主区数据后上电，参数由备份区恢复且功能正常。 |
| 覆盖需求 | SYS-0019 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-NVM-00003　DTC 与诊断数据存储**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-NVM-00003 |
| 标题 | DTC 与诊断数据存储 |
| 描述 | NVM 模块应非易失地保存 DTC 状态与扩展数据、刷写计数、刷写指纹、生产日期与序列号，断电后保持；写入失败时重试，写入次数满足寿命要求【TBD-待补充：NVM 写入寿命与写入频次预算】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NVM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 非易失存储 |
| 验证标准 | 产生 DTC 后断电重启，DTC 及扩展数据保持；刷写后计数与指纹保持。 |
| 覆盖需求 | SYS-0042, SYS-0043 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

**HOD-SWRD-PHOENIX-NVM-00004　标定数据存储**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-NVM-00004 |
| 标题 | 标定数据存储 |
| 描述 | NVM 模块应保存 HOD 识别所需的标定参数（Hands On 阈值、迟滞、温度补偿参数），上电时加载；标定数据无效时的默认处理【TBD-待补充：标定参数无效时的默认值与故障处理】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NVM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 非易失存储 |
| 验证标准 | 写入标定参数后断电重启，HOD 使用新参数识别；标定区损坏时按确定策略处理。 |
| 覆盖需求 | SYS-0056, SYS-0058 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

# 7 行业要求

软件开发过程遵循 ASPICE（SWE.1～SWE.6）。适用的行业标准：ISO 11898-1/-5（CAN）、ISO 14229-1（UDS）、ISO 15765-2（DoCAN）、AUTOSAR CAN NM、ISO 26262（功能安全，等级待 HARA）。

**HOD-SWRD-PHOENIX-SYS-00010　法律法规符合性**

| 字段 | 值 |
|---|---|
| 需求ID | HOD-SWRD-PHOENIX-SYS-00010 |
| 标题 | 法律法规符合性 |
| 描述 | 软件应满足 Cetus_HOD_SOR 第 4 章技术法规和认证要求中与软件相关的条款。适用条款【TBD-待补充：SOR 第 4 章中与软件相关的法规条款清单（如软件升级法规 R156、网络安全法规 R155 适用性）】。 |
| 类型 | Non-Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | 评审；SWE.6 软件合格性测试 |
| ASIL | 【TBD-待 HARA：ASIL 等级】 |
| 功能 | 系统级约束 |
| 验证标准 | 法规条款逐条完成符合性评审。 |
| 覆盖需求 | SYS-0051 |
| 覆盖系统架构 | FB01 |
| 发布计划 | B样 |

# 附录 A 系统需求覆盖清单

| 系统需求 ID | 系统需求名称 | 软件需求 | 状态 |
|---|---|---|---|
| SYS-0001 | 初始化 | HOD-SWRD-PHOENIX-MCU-00001, HOD-SWRD-PHOENIX-MCU-00002, HOD-SWRD-PHOENIX-MCU-00003, HOD-SWRD-PHOENIX-MCU-00004, HOD-SWRD-PHOENIX-OUT-00001, HOD-SWRD-PHOENIX-OUT-00005, HOD-SWRD-PHOENIX-HOD-00001, HOD-SWRD-PHOENIX-HOD-00002, HOD-SWRD-PHOENIX-NM-00003 | ✅ |
| SYS-0002 | SWC OTA 功能 | HOD-SWRD-PHOENIX-SWC-00002, HOD-SWRD-PHOENIX-SWC-00003, HOD-SWRD-PHOENIX-SWC-00004, HOD-SWRD-PHOENIX-COM-00008 | ✅ |
| SYS-0003 | 离手状态识别 | HOD-SWRD-PHOENIX-IN-00006, HOD-SWRD-PHOENIX-HOD-00001, HOD-SWRD-PHOENIX-HOD-00003, HOD-SWRD-PHOENIX-HOD-00004, HOD-SWRD-PHOENIX-HOD-00007, HOD-SWRD-PHOENIX-HOD-00010 | ✅ |
| SYS-0004 | HOD 模式切换 | HOD-SWRD-PHOENIX-HOD-00003, HOD-SWRD-PHOENIX-HOD-00005, HOD-SWRD-PHOENIX-HOD-00006, HOD-SWRD-PHOENIX-HOD-00007 | ✅ |
| SYS-0005 | NTC 温度检测 | HOD-SWRD-PHOENIX-IN-00003, HOD-SWRD-PHOENIX-HEAT-00001 | ✅ |
| SYS-0006 | 加热关闭 | HOD-SWRD-PHOENIX-IN-00001, HOD-SWRD-PHOENIX-IN-00006, HOD-SWRD-PHOENIX-OUT-00002, HOD-SWRD-PHOENIX-HEAT-00005, HOD-SWRD-PHOENIX-HEAT-00006 | ✅ |
| SYS-0007 | 加热调节 | HOD-SWRD-PHOENIX-IN-00001, HOD-SWRD-PHOENIX-OUT-00002, HOD-SWRD-PHOENIX-HEAT-00002, HOD-SWRD-PHOENIX-HEAT-00003, HOD-SWRD-PHOENIX-HEAT-00004, HOD-SWRD-PHOENIX-HEAT-00007, HOD-SWRD-PHOENIX-HEAT-00008, HOD-SWRD-PHOENIX-HEAT-00009 | ✅ |
| SYS-0008 | 方向盘 HOD 和加热分时复用 | HOD-SWRD-PHOENIX-OUT-00002, HOD-SWRD-PHOENIX-HEAT-00002, HOD-SWRD-PHOENIX-HEAT-00004, HOD-SWRD-PHOENIX-HEAT-00006, HOD-SWRD-PHOENIX-TDM-00001, HOD-SWRD-PHOENIX-TDM-00002, HOD-SWRD-PHOENIX-TDM-00003, HOD-SWRD-PHOENIX-TDM-00004, HOD-SWRD-PHOENIX-TDM-00005 | ✅ |
| SYS-0009 | SWC 模块供电模式 | HOD-SWRD-PHOENIX-IN-00001, HOD-SWRD-PHOENIX-OUT-00001, HOD-SWRD-PHOENIX-SWC-00001 | ✅ |
| SYS-0010 | 左开关状态识别 | HOD-SWRD-PHOENIX-IN-00004, HOD-SWRD-PHOENIX-SWC-00005, HOD-SWRD-PHOENIX-SWC-00006, HOD-SWRD-PHOENIX-SWC-00007, HOD-SWRD-PHOENIX-SWC-00008 | ✅ |
| SYS-0011 | 右开关状态识别 | HOD-SWRD-PHOENIX-IN-00004, HOD-SWRD-PHOENIX-SWC-00009, HOD-SWRD-PHOENIX-SWC-00010, HOD-SWRD-PHOENIX-SWC-00011, HOD-SWRD-PHOENIX-SWC-00012 | ✅ |
| SYS-0012 | SWC 短路故障恢复 | HOD-SWRD-PHOENIX-IN-00005, HOD-SWRD-PHOENIX-DIAG-00024 | ✅ |
| SYS-0013 | 响应开关调光请求 | HOD-SWRD-PHOENIX-SWC-00013, HOD-SWRD-PHOENIX-SWC-00014 | ✅ |
| SYS-0014 | 电源供电过低故障发生 | HOD-SWRD-PHOENIX-IN-00001, HOD-SWRD-PHOENIX-OUT-00001, HOD-SWRD-PHOENIX-PWR-00001 | ✅ |
| SYS-0015 | 电源供电过低故障恢复 | HOD-SWRD-PHOENIX-IN-00001, HOD-SWRD-PHOENIX-OUT-00001, HOD-SWRD-PHOENIX-PWR-00002 | ✅ |
| SYS-0016 | 电源供电过高故障发生 | HOD-SWRD-PHOENIX-IN-00001, HOD-SWRD-PHOENIX-OUT-00001, HOD-SWRD-PHOENIX-PWR-00003 | ✅ |
| SYS-0017 | 电源供电过高故障恢复 | HOD-SWRD-PHOENIX-IN-00001, HOD-SWRD-PHOENIX-OUT-00001, HOD-SWRD-PHOENIX-PWR-00004 | ✅ |
| SYS-0018 | HOD 模块正常 | HOD-SWRD-PHOENIX-MCU-00005, HOD-SWRD-PHOENIX-MCU-00006, HOD-SWRD-PHOENIX-MCU-00007, HOD-SWRD-PHOENIX-MCU-00008, HOD-SWRD-PHOENIX-DIAG-00001, HOD-SWRD-PHOENIX-DIAG-00002, HOD-SWRD-PHOENIX-DIAG-00005 | ✅ |
| SYS-0019 | HOD EEPROM 故障 | HOD-SWRD-PHOENIX-MCU-00005, HOD-SWRD-PHOENIX-DIAG-00003, HOD-SWRD-PHOENIX-NVM-00001, HOD-SWRD-PHOENIX-NVM-00002 | ✅ |
| SYS-0020 | HOD CPU 故障 | HOD-SWRD-PHOENIX-MCU-00005, HOD-SWRD-PHOENIX-MCU-00006, HOD-SWRD-PHOENIX-DIAG-00004 | ✅ |
| SYS-0021 | HOD 感应故障发生 | HOD-SWRD-PHOENIX-MCU-00006, HOD-SWRD-PHOENIX-IN-00007, HOD-SWRD-PHOENIX-DIAG-00006, HOD-SWRD-PHOENIX-DIAG-00016 | ✅ |
| SYS-0022 | HOD 感应故障恢复 | HOD-SWRD-PHOENIX-DIAG-00007 | ✅ |
| SYS-0023 | 电源电压欠压故障发生 | HOD-SWRD-PHOENIX-IN-00001, HOD-SWRD-PHOENIX-PWR-00005, HOD-SWRD-PHOENIX-DIAG-00025 | ✅ |
| SYS-0024 | 电源电压欠压故障恢复 | HOD-SWRD-PHOENIX-IN-00001, HOD-SWRD-PHOENIX-PWR-00006 | ✅ |
| SYS-0025 | 电源电压过压故障发生 | HOD-SWRD-PHOENIX-IN-00001, HOD-SWRD-PHOENIX-OUT-00003, HOD-SWRD-PHOENIX-PWR-00007, HOD-SWRD-PHOENIX-DIAG-00025 | ✅ |
| SYS-0026 | 电源电压过压故障恢复 | HOD-SWRD-PHOENIX-IN-00001, HOD-SWRD-PHOENIX-PWR-00008 | ✅ |
| SYS-0027 | HOD 参数配置故障发生 | HOD-SWRD-PHOENIX-DIAG-00008 | ✅ |
| SYS-0028 | HOD 参数配置故障恢复 | HOD-SWRD-PHOENIX-DIAG-00009 | ✅ |
| SYS-0029 | 通讯故障发生 | HOD-SWRD-PHOENIX-DIAG-00010, HOD-SWRD-PHOENIX-DIAG-00011, HOD-SWRD-PHOENIX-COM-00003, HOD-SWRD-PHOENIX-COM-00005, HOD-SWRD-PHOENIX-COM-00009 | ✅ |
| SYS-0030 | 通讯故障恢复 | HOD-SWRD-PHOENIX-DIAG-00012 | ✅ |
| SYS-0031 | LDO 供电正常/恢复 | HOD-SWRD-PHOENIX-IN-00002, HOD-SWRD-PHOENIX-PWR-00009 | ✅ |
| SYS-0032 | LDO 供电过压 | HOD-SWRD-PHOENIX-IN-00002, HOD-SWRD-PHOENIX-OUT-00004, HOD-SWRD-PHOENIX-PWR-00010 | ✅ |
| SYS-0033 | LDO 供电欠压 | HOD-SWRD-PHOENIX-IN-00002, HOD-SWRD-PHOENIX-OUT-00004, HOD-SWRD-PHOENIX-PWR-00011 | ✅ |
| SYS-0034 | 加热模块正常 | HOD-SWRD-PHOENIX-IN-00003, HOD-SWRD-PHOENIX-IN-00006, HOD-SWRD-PHOENIX-IN-00007, HOD-SWRD-PHOENIX-HEAT-00001, HOD-SWRD-PHOENIX-DIAG-00013, HOD-SWRD-PHOENIX-DIAG-00014 | ✅ |
| SYS-0035 | MAT 开路故障 | HOD-SWRD-PHOENIX-IN-00006, HOD-SWRD-PHOENIX-OUT-00003, HOD-SWRD-PHOENIX-DIAG-00015 | ✅ |
| SYS-0036 | MAT 短路/过流故障发生 | HOD-SWRD-PHOENIX-IN-00006, HOD-SWRD-PHOENIX-IN-00007, HOD-SWRD-PHOENIX-OUT-00003, HOD-SWRD-PHOENIX-DIAG-00016 | ✅ |
| SYS-0037 | 加热过温故障发生 | HOD-SWRD-PHOENIX-IN-00003, HOD-SWRD-PHOENIX-OUT-00003, HOD-SWRD-PHOENIX-HEAT-00001, HOD-SWRD-PHOENIX-DIAG-00017 | ✅ |
| SYS-0038 | 加热过温故障恢复 | HOD-SWRD-PHOENIX-IN-00003, HOD-SWRD-PHOENIX-HEAT-00007, HOD-SWRD-PHOENIX-DIAG-00018 | ✅ |
| SYS-0039 | SWC 模块故障 | HOD-SWRD-PHOENIX-IN-00004, HOD-SWRD-PHOENIX-DIAG-00019, HOD-SWRD-PHOENIX-DIAG-00020, HOD-SWRD-PHOENIX-DIAG-00021, HOD-SWRD-PHOENIX-DIAG-00022 | ✅ |
| SYS-0040 | SWC 短路故障发生 | HOD-SWRD-PHOENIX-IN-00005, HOD-SWRD-PHOENIX-SWC-00005, HOD-SWRD-PHOENIX-SWC-00009, HOD-SWRD-PHOENIX-DIAG-00023 | ✅ |
| SYS-0041 | CAN 信号处理功能 | HOD-SWRD-PHOENIX-MCU-00002, HOD-SWRD-PHOENIX-COM-00001, HOD-SWRD-PHOENIX-COM-00002, HOD-SWRD-PHOENIX-COM-00003, HOD-SWRD-PHOENIX-COM-00004, HOD-SWRD-PHOENIX-COM-00005, HOD-SWRD-PHOENIX-COM-00006, HOD-SWRD-PHOENIX-COM-00007, HOD-SWRD-PHOENIX-COM-00008, HOD-SWRD-PHOENIX-COM-00009 | ✅ |
| SYS-0042 | UDS 功能 | HOD-SWRD-PHOENIX-DIAG-00025, HOD-SWRD-PHOENIX-UDS-00001, HOD-SWRD-PHOENIX-UDS-00002, HOD-SWRD-PHOENIX-UDS-00003, HOD-SWRD-PHOENIX-UDS-00004, HOD-SWRD-PHOENIX-UDS-00005, HOD-SWRD-PHOENIX-UDS-00006, HOD-SWRD-PHOENIX-UDS-00007, HOD-SWRD-PHOENIX-SYS-00001, HOD-SWRD-PHOENIX-NVM-00003 | ✅ |
| SYS-0043 | Bootloader 功能 | HOD-SWRD-PHOENIX-BOOT-00001, HOD-SWRD-PHOENIX-BOOT-00002, HOD-SWRD-PHOENIX-BOOT-00003, HOD-SWRD-PHOENIX-BOOT-00004, HOD-SWRD-PHOENIX-BOOT-00005, HOD-SWRD-PHOENIX-NVM-00003 | 🟡 部分（关键参数待补充） |
| SYS-0044 | 网络管理 | HOD-SWRD-PHOENIX-OUT-00005, HOD-SWRD-PHOENIX-NM-00001, HOD-SWRD-PHOENIX-NM-00002, HOD-SWRD-PHOENIX-NM-00003, HOD-SWRD-PHOENIX-NM-00004 | 🟡 部分（关键参数待补充） |
| SYS-0045 | 性能需求（响应时间） | HOD-SWRD-PHOENIX-SYS-00002, HOD-SWRD-PHOENIX-SYS-00004 | ✅ |
| SYS-0046 | 资源限制 | HOD-SWRD-PHOENIX-SYS-00005 | ✅ |
| SYS-0047 | CPU 负载要求 | HOD-SWRD-PHOENIX-SYS-00006 | ✅ |
| SYS-0048 | 运行时间限制 | HOD-SWRD-PHOENIX-SYS-00003 | ✅ |
| SYS-0049 | 可靠性 | HOD-SWRD-PHOENIX-SYS-00007 | ✅ |
| SYS-0050 | 可维护性 | HOD-SWRD-PHOENIX-SYS-00001, HOD-SWRD-PHOENIX-SYS-00008 | ✅ |
| SYS-0051 | 法律法规 | HOD-SWRD-PHOENIX-SYS-00010 | 🟡 部分（关键参数待补充） |
| SYS-0052 | 尺寸要求 | — | 🔩 软件不适用：机械尺寸，由结构设计实现 |
| SYS-0053 | 重量要求 | — | 🔩 软件不适用：总成重量，由结构/硬件设计实现 |
| SYS-0054 | 材料要求 | — | 🔩 软件不适用：材料要求，由结构设计实现 |
| SYS-0055 | 包装要求 | — | 🔩 软件不适用：包装与运输要求，非软件范畴 |
| SYS-0056 | 标定需求 | HOD-SWRD-PHOENIX-HOD-00008, HOD-SWRD-PHOENIX-NVM-00004 | ✅ |
| SYS-0057 | 干手/湿手/手套识别 | HOD-SWRD-PHOENIX-HOD-00009 | ✅ |
| SYS-0058 | 加热场景标定（温度补偿） | HOD-SWRD-PHOENIX-HOD-00010, HOD-SWRD-PHOENIX-NVM-00004 | ✅ |
| SYS-0059 | 功能安全 | HOD-SWRD-PHOENIX-SYS-00009 | 🟡 部分（关键参数待补充） |

# 附录 B 系统架构覆盖清单

| 系统架构 ID | 系统架构名称 | 软件需求 | 状态 |
|---|---|---|---|
| FB01 | MCU | HOD-SWRD-PHOENIX-MCU-00001, HOD-SWRD-PHOENIX-MCU-00002, HOD-SWRD-PHOENIX-MCU-00003, HOD-SWRD-PHOENIX-MCU-00004, HOD-SWRD-PHOENIX-MCU-00005, HOD-SWRD-PHOENIX-MCU-00006, HOD-SWRD-PHOENIX-MCU-00007, HOD-SWRD-PHOENIX-MCU-00008, HOD-SWRD-PHOENIX-IN-00001, HOD-SWRD-PHOENIX-IN-00002, HOD-SWRD-PHOENIX-IN-00003, HOD-SWRD-PHOENIX-IN-00004, HOD-SWRD-PHOENIX-IN-00005, HOD-SWRD-PHOENIX-IN-00006, HOD-SWRD-PHOENIX-IN-00007, HOD-SWRD-PHOENIX-OUT-00001, HOD-SWRD-PHOENIX-OUT-00002, HOD-SWRD-PHOENIX-OUT-00003, HOD-SWRD-PHOENIX-OUT-00004, HOD-SWRD-PHOENIX-OUT-00005, HOD-SWRD-PHOENIX-HOD-00001, HOD-SWRD-PHOENIX-HOD-00002, HOD-SWRD-PHOENIX-HOD-00003, HOD-SWRD-PHOENIX-HOD-00004, HOD-SWRD-PHOENIX-HOD-00005, HOD-SWRD-PHOENIX-HOD-00006, HOD-SWRD-PHOENIX-HOD-00007, HOD-SWRD-PHOENIX-HOD-00008, HOD-SWRD-PHOENIX-HOD-00009, HOD-SWRD-PHOENIX-HOD-00010, HOD-SWRD-PHOENIX-HEAT-00001, HOD-SWRD-PHOENIX-HEAT-00002, HOD-SWRD-PHOENIX-HEAT-00003, HOD-SWRD-PHOENIX-HEAT-00004, HOD-SWRD-PHOENIX-HEAT-00005, HOD-SWRD-PHOENIX-HEAT-00006, HOD-SWRD-PHOENIX-HEAT-00007, HOD-SWRD-PHOENIX-HEAT-00008, HOD-SWRD-PHOENIX-HEAT-00009, HOD-SWRD-PHOENIX-TDM-00001, HOD-SWRD-PHOENIX-TDM-00002, HOD-SWRD-PHOENIX-TDM-00003, HOD-SWRD-PHOENIX-TDM-00004, HOD-SWRD-PHOENIX-TDM-00005, HOD-SWRD-PHOENIX-SWC-00001, HOD-SWRD-PHOENIX-SWC-00002, HOD-SWRD-PHOENIX-SWC-00003, HOD-SWRD-PHOENIX-SWC-00004, HOD-SWRD-PHOENIX-SWC-00005, HOD-SWRD-PHOENIX-SWC-00006, HOD-SWRD-PHOENIX-SWC-00007, HOD-SWRD-PHOENIX-SWC-00008, HOD-SWRD-PHOENIX-SWC-00009, HOD-SWRD-PHOENIX-SWC-00010, HOD-SWRD-PHOENIX-SWC-00011, HOD-SWRD-PHOENIX-SWC-00012, HOD-SWRD-PHOENIX-SWC-00013, HOD-SWRD-PHOENIX-SWC-00014, HOD-SWRD-PHOENIX-PWR-00001, HOD-SWRD-PHOENIX-PWR-00002, HOD-SWRD-PHOENIX-PWR-00003, HOD-SWRD-PHOENIX-PWR-00004, HOD-SWRD-PHOENIX-PWR-00005, HOD-SWRD-PHOENIX-PWR-00006, HOD-SWRD-PHOENIX-PWR-00007, HOD-SWRD-PHOENIX-PWR-00008, HOD-SWRD-PHOENIX-PWR-00009, HOD-SWRD-PHOENIX-PWR-00010, HOD-SWRD-PHOENIX-PWR-00011, HOD-SWRD-PHOENIX-DIAG-00001, HOD-SWRD-PHOENIX-DIAG-00002, HOD-SWRD-PHOENIX-DIAG-00003, HOD-SWRD-PHOENIX-DIAG-00004, HOD-SWRD-PHOENIX-DIAG-00005, HOD-SWRD-PHOENIX-DIAG-00006, HOD-SWRD-PHOENIX-DIAG-00007, HOD-SWRD-PHOENIX-DIAG-00008, HOD-SWRD-PHOENIX-DIAG-00009, HOD-SWRD-PHOENIX-DIAG-00010, HOD-SWRD-PHOENIX-DIAG-00011, HOD-SWRD-PHOENIX-DIAG-00012, HOD-SWRD-PHOENIX-DIAG-00013, HOD-SWRD-PHOENIX-DIAG-00014, HOD-SWRD-PHOENIX-DIAG-00015, HOD-SWRD-PHOENIX-DIAG-00016, HOD-SWRD-PHOENIX-DIAG-00017, HOD-SWRD-PHOENIX-DIAG-00018, HOD-SWRD-PHOENIX-DIAG-00019, HOD-SWRD-PHOENIX-DIAG-00020, HOD-SWRD-PHOENIX-DIAG-00021, HOD-SWRD-PHOENIX-DIAG-00022, HOD-SWRD-PHOENIX-DIAG-00023, HOD-SWRD-PHOENIX-DIAG-00024, HOD-SWRD-PHOENIX-DIAG-00025, HOD-SWRD-PHOENIX-COM-00001, HOD-SWRD-PHOENIX-COM-00002, HOD-SWRD-PHOENIX-COM-00003, HOD-SWRD-PHOENIX-COM-00004, HOD-SWRD-PHOENIX-COM-00005, HOD-SWRD-PHOENIX-COM-00006, HOD-SWRD-PHOENIX-COM-00007, HOD-SWRD-PHOENIX-COM-00008, HOD-SWRD-PHOENIX-COM-00009, HOD-SWRD-PHOENIX-UDS-00001, HOD-SWRD-PHOENIX-UDS-00002, HOD-SWRD-PHOENIX-UDS-00003, HOD-SWRD-PHOENIX-UDS-00004, HOD-SWRD-PHOENIX-UDS-00005, HOD-SWRD-PHOENIX-UDS-00006, HOD-SWRD-PHOENIX-UDS-00007, HOD-SWRD-PHOENIX-BOOT-00001, HOD-SWRD-PHOENIX-BOOT-00002, HOD-SWRD-PHOENIX-BOOT-00003, HOD-SWRD-PHOENIX-BOOT-00004, HOD-SWRD-PHOENIX-BOOT-00005, HOD-SWRD-PHOENIX-NM-00001, HOD-SWRD-PHOENIX-NM-00002, HOD-SWRD-PHOENIX-NM-00003, HOD-SWRD-PHOENIX-NM-00004, HOD-SWRD-PHOENIX-SYS-00001, HOD-SWRD-PHOENIX-SYS-00002, HOD-SWRD-PHOENIX-SYS-00003, HOD-SWRD-PHOENIX-SYS-00004, HOD-SWRD-PHOENIX-SYS-00005, HOD-SWRD-PHOENIX-SYS-00006, HOD-SWRD-PHOENIX-SYS-00007, HOD-SWRD-PHOENIX-SYS-00008, HOD-SWRD-PHOENIX-SYS-00009, HOD-SWRD-PHOENIX-NVM-00001, HOD-SWRD-PHOENIX-NVM-00002, HOD-SWRD-PHOENIX-NVM-00003, HOD-SWRD-PHOENIX-NVM-00004, HOD-SWRD-PHOENIX-SYS-00010 | ✅ |
| FB02 | LDO 模块 | HOD-SWRD-PHOENIX-MCU-00004, HOD-SWRD-PHOENIX-MCU-00007, HOD-SWRD-PHOENIX-IN-00002, HOD-SWRD-PHOENIX-OUT-00004, HOD-SWRD-PHOENIX-PWR-00009, HOD-SWRD-PHOENIX-PWR-00010, HOD-SWRD-PHOENIX-PWR-00011, HOD-SWRD-PHOENIX-SYS-00007 | ✅ |
| FB03 | CANFD 通讯模块 | HOD-SWRD-PHOENIX-MCU-00001, HOD-SWRD-PHOENIX-MCU-00002, HOD-SWRD-PHOENIX-OUT-00005, HOD-SWRD-PHOENIX-HOD-00005, HOD-SWRD-PHOENIX-HEAT-00001, HOD-SWRD-PHOENIX-HEAT-00003, HOD-SWRD-PHOENIX-HEAT-00007, HOD-SWRD-PHOENIX-PWR-00001, HOD-SWRD-PHOENIX-PWR-00002, HOD-SWRD-PHOENIX-PWR-00003, HOD-SWRD-PHOENIX-PWR-00004, HOD-SWRD-PHOENIX-DIAG-00010, HOD-SWRD-PHOENIX-DIAG-00012, HOD-SWRD-PHOENIX-DIAG-00025, HOD-SWRD-PHOENIX-COM-00001, HOD-SWRD-PHOENIX-COM-00002, HOD-SWRD-PHOENIX-COM-00003, HOD-SWRD-PHOENIX-COM-00004, HOD-SWRD-PHOENIX-COM-00005, HOD-SWRD-PHOENIX-UDS-00001, HOD-SWRD-PHOENIX-UDS-00002, HOD-SWRD-PHOENIX-UDS-00007, HOD-SWRD-PHOENIX-BOOT-00001, HOD-SWRD-PHOENIX-BOOT-00003, HOD-SWRD-PHOENIX-NM-00001, HOD-SWRD-PHOENIX-NM-00002, HOD-SWRD-PHOENIX-NM-00003, HOD-SWRD-PHOENIX-NM-00004, HOD-SWRD-PHOENIX-SYS-00002, HOD-SWRD-PHOENIX-SYS-00008 | ✅ |
| FB04 | Sensor 采样模块 | HOD-SWRD-PHOENIX-IN-00006, HOD-SWRD-PHOENIX-HOD-00001, HOD-SWRD-PHOENIX-HOD-00002, HOD-SWRD-PHOENIX-HOD-00003, HOD-SWRD-PHOENIX-HOD-00004, HOD-SWRD-PHOENIX-HOD-00005, HOD-SWRD-PHOENIX-HOD-00008, HOD-SWRD-PHOENIX-HOD-00009, HOD-SWRD-PHOENIX-HOD-00010, HOD-SWRD-PHOENIX-TDM-00004, HOD-SWRD-PHOENIX-DIAG-00006, HOD-SWRD-PHOENIX-DIAG-00007, HOD-SWRD-PHOENIX-DIAG-00008, HOD-SWRD-PHOENIX-DIAG-00009 | 🟡 部分（Phoenix 感应采样方案待确认） |
| FB05 | TDM（加热和 Sensor 采样分时复用）模块 | HOD-SWRD-PHOENIX-IN-00006, HOD-SWRD-PHOENIX-IN-00007, HOD-SWRD-PHOENIX-OUT-00002, HOD-SWRD-PHOENIX-OUT-00003, HOD-SWRD-PHOENIX-HEAT-00002, HOD-SWRD-PHOENIX-HEAT-00004, HOD-SWRD-PHOENIX-HEAT-00005, HOD-SWRD-PHOENIX-HEAT-00006, HOD-SWRD-PHOENIX-HEAT-00009, HOD-SWRD-PHOENIX-TDM-00001, HOD-SWRD-PHOENIX-TDM-00002, HOD-SWRD-PHOENIX-TDM-00005, HOD-SWRD-PHOENIX-DIAG-00006, HOD-SWRD-PHOENIX-DIAG-00013, HOD-SWRD-PHOENIX-DIAG-00015, HOD-SWRD-PHOENIX-DIAG-00016 | ✅ |
| FB06 | 按键采集和通讯模块 | HOD-SWRD-PHOENIX-IN-00004, HOD-SWRD-PHOENIX-OUT-00001, HOD-SWRD-PHOENIX-SWC-00001, HOD-SWRD-PHOENIX-SWC-00002, HOD-SWRD-PHOENIX-SWC-00003, HOD-SWRD-PHOENIX-SWC-00004, HOD-SWRD-PHOENIX-SWC-00005, HOD-SWRD-PHOENIX-SWC-00006, HOD-SWRD-PHOENIX-SWC-00007, HOD-SWRD-PHOENIX-SWC-00008, HOD-SWRD-PHOENIX-SWC-00009, HOD-SWRD-PHOENIX-SWC-00010, HOD-SWRD-PHOENIX-SWC-00011, HOD-SWRD-PHOENIX-SWC-00012, HOD-SWRD-PHOENIX-SWC-00013, HOD-SWRD-PHOENIX-DIAG-00011, HOD-SWRD-PHOENIX-DIAG-00012, HOD-SWRD-PHOENIX-DIAG-00019, HOD-SWRD-PHOENIX-DIAG-00020, HOD-SWRD-PHOENIX-DIAG-00021, HOD-SWRD-PHOENIX-DIAG-00022, HOD-SWRD-PHOENIX-DIAG-00023, HOD-SWRD-PHOENIX-DIAG-00024, HOD-SWRD-PHOENIX-COM-00006, HOD-SWRD-PHOENIX-COM-00007, HOD-SWRD-PHOENIX-COM-00008, HOD-SWRD-PHOENIX-COM-00009 | ✅ |
| SYS_EXT_01 | A6：MAT LSD | HOD-SWRD-PHOENIX-IN-00006, HOD-SWRD-PHOENIX-OUT-00002, HOD-SWRD-PHOENIX-DIAG-00013, HOD-SWRD-PHOENIX-DIAG-00015, HOD-SWRD-PHOENIX-DIAG-00016 | ✅ |
| SYS_EXT_02 | A3：HOD MAT | HOD-SWRD-PHOENIX-IN-00006, HOD-SWRD-PHOENIX-OUT-00002 | ✅ |
| SYS_EXT_03 | A2：NTC AD | HOD-SWRD-PHOENIX-IN-00003, HOD-SWRD-PHOENIX-HEAT-00001, HOD-SWRD-PHOENIX-DIAG-00013, HOD-SWRD-PHOENIX-DIAG-00017, HOD-SWRD-PHOENIX-DIAG-00018 | ✅ |
| SYS_EXT_04 | A5：Sensor GND | — | 🔩 软件不适用：传感器地，硬件接地 |
| SYS_EXT_05 | B1：Vbat | HOD-SWRD-PHOENIX-IN-00001, HOD-SWRD-PHOENIX-PWR-00001, HOD-SWRD-PHOENIX-PWR-00002, HOD-SWRD-PHOENIX-PWR-00003, HOD-SWRD-PHOENIX-PWR-00004, HOD-SWRD-PHOENIX-PWR-00005, HOD-SWRD-PHOENIX-PWR-00006, HOD-SWRD-PHOENIX-PWR-00007, HOD-SWRD-PHOENIX-PWR-00008 | ✅ |
| SYS_EXT_06 | B3：GND | — | 🔩 软件不适用：电源地，硬件接地 |
| SYS_EXT_07 | B2：CAN L | HOD-SWRD-PHOENIX-DIAG-00010, HOD-SWRD-PHOENIX-COM-00001, HOD-SWRD-PHOENIX-UDS-00001, HOD-SWRD-PHOENIX-BOOT-00001, HOD-SWRD-PHOENIX-NM-00001 | ✅ |
| SYS_EXT_08 | B4：CAN H | HOD-SWRD-PHOENIX-DIAG-00010, HOD-SWRD-PHOENIX-COM-00001, HOD-SWRD-PHOENIX-UDS-00001, HOD-SWRD-PHOENIX-BOOT-00001, HOD-SWRD-PHOENIX-NM-00001 | ✅ |
| SYS_EXT_09 | C1：APS_Switch | HOD-SWRD-PHOENIX-IN-00004, HOD-SWRD-PHOENIX-SWC-00006, HOD-SWRD-PHOENIX-DIAG-00019 | ✅ |
| SYS_EXT_10 | C2：12V RTS_Uart_RX（右开关接收） | HOD-SWRD-PHOENIX-COM-00006 | ✅ |
| SYS_EXT_11 | C3：12V LTS_Uart_TX（左开关发送） | HOD-SWRD-PHOENIX-COM-00006 | ✅ |
| SYS_EXT_12 | C4：TS_VCC | HOD-SWRD-PHOENIX-MCU-00001, HOD-SWRD-PHOENIX-IN-00005, HOD-SWRD-PHOENIX-OUT-00001, HOD-SWRD-PHOENIX-SWC-00001, HOD-SWRD-PHOENIX-PWR-00001, HOD-SWRD-PHOENIX-PWR-00002, HOD-SWRD-PHOENIX-PWR-00003, HOD-SWRD-PHOENIX-PWR-00004, HOD-SWRD-PHOENIX-DIAG-00023, HOD-SWRD-PHOENIX-DIAG-00024 | ✅ |
| SYS_EXT_13 | C5：预留 | — | 🔩 软件不适用：预留引脚，软件不使用 |
| SYS_EXT_14 | 12V RTS_Uart_TX（右开关发送） | HOD-SWRD-PHOENIX-COM-00006 | ✅ |
| SYS_EXT_15 | C7：12V LTS_Uart_RX（左开关接收） | HOD-SWRD-PHOENIX-COM-00006 | ✅ |
| SYS_EXT_16 | C8：GND | — | 🔩 软件不适用：SWC 电源地，硬件接地 |
| SYS_INT_01 | 5V_EN | HOD-SWRD-PHOENIX-OUT-00004, HOD-SWRD-PHOENIX-PWR-00010, HOD-SWRD-PHOENIX-PWR-00011 | ✅ |
| SYS_INT_02 | INH | HOD-SWRD-PHOENIX-MCU-00007 | ✅ |
| SYS_INT_03 | VDD | HOD-SWRD-PHOENIX-IN-00002, HOD-SWRD-PHOENIX-PWR-00009, HOD-SWRD-PHOENIX-PWR-00010, HOD-SWRD-PHOENIX-PWR-00011 | ✅ |
| SYS_INT_04 | CAN_TXD | HOD-SWRD-PHOENIX-COM-00001 | ✅ |
| SYS_INT_05 | CAN_RXD | HOD-SWRD-PHOENIX-COM-00001 | ✅ |
| SYS_INT_06 | CAN_STB | HOD-SWRD-PHOENIX-MCU-00001, HOD-SWRD-PHOENIX-OUT-00005, HOD-SWRD-PHOENIX-NM-00003 | ✅ |
| SYS_INT_07 | SPI | HOD-SWRD-PHOENIX-IN-00006 | 🟡 部分（Phoenix 感应采样方案待确认） |
| SYS_INT_08 | P_PWM | HOD-SWRD-PHOENIX-OUT-00002, HOD-SWRD-PHOENIX-OUT-00003, HOD-SWRD-PHOENIX-HEAT-00004, HOD-SWRD-PHOENIX-TDM-00005 | ✅ |
| SYS_INT_09 | Heating_control | HOD-SWRD-PHOENIX-OUT-00002, HOD-SWRD-PHOENIX-OUT-00003, HOD-SWRD-PHOENIX-TDM-00005 | ✅ |
| SYS_INT_10 | RESETB | HOD-SWRD-PHOENIX-MCU-00004, HOD-SWRD-PHOENIX-MCU-00007 | ✅ |
| SYS_INT_11 | 喂狗脉冲信号 | HOD-SWRD-PHOENIX-MCU-00007 | ✅ |
| SYS_INT_12 | SWC_APS 采样 | HOD-SWRD-PHOENIX-IN-00004 | ✅ |
| SYS_INT_13 | 模拟量：阻抗 | HOD-SWRD-PHOENIX-IN-00006 | ✅ |
| SYS_INT_14 | Uart 通信 | HOD-SWRD-PHOENIX-SWC-00002, HOD-SWRD-PHOENIX-SWC-00003, HOD-SWRD-PHOENIX-SWC-00013, HOD-SWRD-PHOENIX-DIAG-00011, HOD-SWRD-PHOENIX-COM-00006, HOD-SWRD-PHOENIX-COM-00008 | ✅ |
| SYS_INT_15 | SWC Power Control | HOD-SWRD-PHOENIX-OUT-00001, HOD-SWRD-PHOENIX-SWC-00001 | ✅ |
| SYS_INT_16 | LSD_OC | HOD-SWRD-PHOENIX-IN-00007, HOD-SWRD-PHOENIX-DIAG-00006, HOD-SWRD-PHOENIX-DIAG-00016 | ✅ |
| SYS_INT_17 | HSD_OC | HOD-SWRD-PHOENIX-IN-00007 | ✅ |
| SYS_INT_18 | MCU_IO | HOD-SWRD-PHOENIX-OUT-00002, HOD-SWRD-PHOENIX-OUT-00003, HOD-SWRD-PHOENIX-TDM-00005 | ✅ |

