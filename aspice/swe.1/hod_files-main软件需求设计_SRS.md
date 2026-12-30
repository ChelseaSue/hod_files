# hod_files-main软件需求设计 软件需求规格说明书

## 文档修订历史

| 版本 | 变更说明 | 作者 | 日期 |
|---|---|---|---|
| V0.1 | 初稿 |  | 2026-12-24 |
| V0.2 | 补充功能安全机制清单、参数容差（3.8）、产线 EOL 模式、E2E 配置、质量约束与设计规范，加热与分时复用按进入 / 执行 / 退出组织，需求表增加需求版本、变更ID 字段。新增：MCU-00009、SYS-00011、SYS-00012、SYS-00013、SAFE-00001、SAFE-00002、SAFE-00003、SAFE-00004、SAFE-00005、SAFE-00006；修改：COM-00004、COM-00005、SYS-00004、SYS-00009（编号省略前缀 HOD-SWRD-PHOENIX-） |  | 2026-12-25 |
| V0.3 | 按复评意见修改：外部看门狗诊断按复位原因区分，产线写入通道与 UDS 一致，阈值类验证取容差带外测试点，过温重启分层，CAN 通信故障按错误类型拆分，附录 A 区分待确认项，安全机制清单增加适用性列。新增：DIAG-00026、DIAG-00027、DIAG-00028；修改：SAFE-00001、MCU-00004、MCU-00007、MCU-00009、UDS-00004、IN-00001、HEAT-00004、HEAT-00005、HEAT-00007、PWR-00001、PWR-00003、PWR-00010、PWR-00011、DIAG-00010、DIAG-00012、DIAG-00018、COM-00005（编号省略前缀 HOD-SWRD-PHOENIX-；首次基线前需求版本不升） |  | 2026-12-25 |
| V0.4 | 按功能安全补充要求（中断与内存分配表）与确认的 MCU 型号 CVM0129CVLF 更新：3.1 MCU 参数，5.2 中断分配，5.3 内存分配，6.1 DFlash 分区，5.7.1 软件开发等级与安全机制清单。新增：SYS-00014、SYS-00015、SAFE-00007；修改：SAFE-00006（编号省略前缀 HOD-SWRD-PHOENIX-） |  | 2026-12-25 |
| V0.5 | 按 CVM0129CVLF 芯片规格更新 3.1（内核、存储、外设、电容检测、工作条件）；功能安全设计只采用模块划分与 ASIL / MPU / ECC 决策，5.2 中断、5.3 内存、6.1 DFlash 的芯片相关参数改为按新芯片确定；按干系人功能安全目标与功能安全设计填写全部需求的 ASIL（5.7.1 分配规则：ASIL B 93 条，其余 QM）。修改：MCU-00005、IN-00006、DIAG-00004、SYS-00009、SYS-00014、SYS-00015、SAFE-00006、SAFE-00007，以及全部需求的 ASIL 字段（编号省略前缀 HOD-SWRD-PHOENIX-；首次基线前需求版本不升） |  | 2026-12-25 |
| V0.6 | 按 CVM012x 系列 Product Brief V1.6 更新 3.1 芯片规格（时钟、复位与低压阈值、EEPROM 模拟、功能安全硬件机制、功耗模式，功能安全等级为 ASIL-B Ready）；QM 与 ASIL B 共存方案确定为全部软件按 ASIL B 开发。新增：SYS-00016；修改：SAFE-00006、SAFE-00007（编号省略前缀 HOD-SWRD-PHOENIX-；首次基线前需求版本不升） |  | 2026-12-25 |
| V0.7 | 按软件实现基线 500283-A2608A_V261218102 回填：3.1 系统主频、编译器、基础软件与调度时基，3.2 CAN 收发器与外部看门狗控制，3.4 Bootloader / App 分区与启动跳转条件，3.5.1 CAN 位速率与采样点、0x7CC 周期、0x5E0 处理，5.2 中断源与优先级，5.3 内存分区，6.1 NVM 分区与管理方式；加热占空比、过温重启条件、HOD 无效请求处理等系统待确认项按实现确定。修改：BOOT-00002、BOOT-00005、COM-00002、COM-00004、COM-00005、COM-00009、DIAG-00017、DIAG-00027、HEAT-00001、HEAT-00004、HEAT-00005、HEAT-00007、HEAT-00008、HEAT-00009、HOD-00003、HOD-00004、HOD-00006、MCU-00003、MCU-00007、NM-00003、NM-00004、OUT-00005、PWR-00001、SWC-00014、UDS-00005（编号省略前缀 HOD-SWRD-PHOENIX-；首次基线前需求版本不升） |  | 2026-12-26 |
| V0.8 | 按量产代码补全可确定的内容并删除无来源的待定项：3.2 MCU 引脚分配，3.4 刷写中断恢复，删除 0x3B2 / 0x3A9 / 0x288 相关接收与超时判定，NM 立即发送次数、0x13C E2E 参数、StrWhlHeatErr 编码、MAT 开路 / 短路判据、SWC 按键与故障处理、DTC 确认与老化、DID 取值与版本号规则、NVM 主备策略、产线数据写入方式按量产实现；网络安全与法规条款按未分配处理；安全机制清单的 TSR 与 FDTI 改为在各安全需求中填写。新增：DIAG-00029；修改：BOOT-00005、COM-00003、COM-00005、DIAG-00005、DIAG-00006、DIAG-00010、DIAG-00012、DIAG-00013、DIAG-00014、DIAG-00015、DIAG-00016、DIAG-00017、DIAG-00018、DIAG-00019、DIAG-00021、DIAG-00022、DIAG-00025、HEAT-00008、HOD-00008、HOD-00010、IN-00001、IN-00003、IN-00006、MCU-00007、MCU-00009、NVM-00002、NVM-00003、NVM-00004、OUT-00003、PWR-00001、SWC-00006、SWC-00010、SWC-00012、SYS-00001、SYS-00010、SYS-00014、UDS-00004、UDS-00007（编号省略前缀 HOD-SWRD-PHOENIX-；首次基线前需求版本不升） |  | 2026-12-26 |
| V0.9 | 按系统需求原文复核追溯：覆盖需求只保留内容确实出自该系统需求的条目，安全机制回链 SYS-0059，只出自干系人需求或量产实现的标为无上游来源并注明来源（系统需求待补充）；附录 A 按覆盖需求字段重新生成。修改覆盖需求：DIAG-00025、DIAG-00029、HEAT-00008、HEAT-00009、HOD-00010、MCU-00006、MCU-00007、MCU-00008、MCU-00009、NVM-00002、SAFE-00004、SAFE-00005（编号省略前缀 HOD-SWRD-PHOENIX-） |  | 2026-12-26 |
| V0.10 | 按软件需求规格说明书模板 V3.1 重排：章节标题、表头、需求表字段与模板一致；参考文献与适用文件精简并核对版本，增加 MCU 安全手册；产品背景使用硬件框图；图统一为 PlantUML；第 3.4～3.6 节只列引用文档，原有参数并入第 4 章相应功能；输入输出表按 HSI、CAN 与 UART 矩阵重写；安全机制与非易失存储需求移到 4.14、4.15；6.1 按量产代码列出 NVM 字段（记录数据区更正为 110 B）；追溯数据改在追溯清单与追溯矩阵中维护。停用（编号不再使用）：SYS-00009、SYS-00010、SYS-00011、SYS-00012、SYS-00013、SYS-00016，内容由 5.4、5.7 节承接。修改：BOOT-00001、BOOT-00005、COM-00001、COM-00004、COM-00005、COM-00008、COM-00009、DIAG-00002、DIAG-00010、DIAG-00014、DIAG-00025、DIAG-00026、DIAG-00027、DIAG-00028、DIAG-00029、MCU-00005、MCU-00006、MCU-00007、MCU-00008、NM-00001、NM-00002、PWR-00009、PWR-00010、PWR-00011、SAFE-00001、SAFE-00002、SAFE-00003、SAFE-00004、SAFE-00005、SAFE-00006、SAFE-00007、SWC-00003、SWC-00007、SWC-00008、SWC-00011、SWC-00012、SYS-00004、SYS-00008、UDS-00002；全部需求去掉需求版本、变更ID、覆盖系统架构、FDTI / FRTI 字段（编号省略前缀 HOD-SWRD-PHOENIX-；首次基线前需求版本不升） |  | 2026-12-28 |
| V0.11 | 需求内容按“系统需求、TSR、安全机制表”的顺序确定，三者均未规定的内容按现有软件补充。主要变化：恢复 0x3B2 / 0x3A9 / 0x288 报文的接收与超时判定；MAT 开路 / 短路判据、StrWhlHeatErr 与 SensorErr 编码、按键 Reserved 处理、供电过低判定、初始化失败处理按系统需求；内部看门狗、LDO 故障、加热关断回读、ADC 与 UART 故障反应按 TSR；启用 MPU 内存保护并更新 5.3 内存分配表。覆盖需求只写系统需求。新增：SAFE-00008、SAFE-00009、SAFE-00010、SAFE-00011、SAFE-00012；修改：BOOT-00002、COM-00002、COM-00003、DIAG-00001、DIAG-00005、DIAG-00006、DIAG-00008、DIAG-00010、DIAG-00011、DIAG-00012、DIAG-00013、DIAG-00015、DIAG-00016、DIAG-00017、DIAG-00018、DIAG-00019、DIAG-00021、DIAG-00022、DIAG-00025、DIAG-00026、DIAG-00027、DIAG-00029、HEAT-00004、HEAT-00005、HEAT-00007、HEAT-00008、HEAT-00009、IN-00006、MCU-00003、MCU-00006、MCU-00008、OUT-00003、PWR-00001、PWR-00010、PWR-00011、SAFE-00001、SAFE-00006、SAFE-00007、SWC-00006、SWC-00010、SYS-00015；仅修改覆盖需求：BOOT-00001、COM-00004、COM-00009、HOD-00008、HOD-00009、MCU-00005、MCU-00007、PWR-00009、SAFE-00002、SAFE-00003、SAFE-00004、SAFE-00005（编号省略前缀 HOD-SWRD-PHOENIX-；首次基线前需求版本不升） |  | 2026-12-28 |
| V0.12 | 3.7.3 功能间接口图重画，标出全部引脚、报文与功能间接口；第 4 章各功能的功能关联图与输入输出描述补齐功能间接口、需求中已规定的 CAN 输出信号和通信功能收发的报文，引脚只列在直接读写它的功能中。需求条目无变化 |  | 2026-12-28 |
| V0.13 | 全部需求的“覆盖需求”增加所覆盖的系统架构 ID（第一行系统需求，第二行系统架构）；细化以下需求的系统架构追溯：MCU-00003、HOD-00006、HOD-00007、HEAT-00008、TDM-00003、SWC-00014、DIAG-00001、DIAG-00002、DIAG-00005、DIAG-00014、UDS-00003、UDS-00004、UDS-00005、UDS-00006、BOOT-00002、BOOT-00004、SAFE-00005、SAFE-00011、SAFE-00012、SYS-00001（编号省略前缀 HOD-SWRD-PHOENIX-）。需求内容无变化 |  | 2026-12-28 |
| V0.14 | 3.2 硬件关联图按软硬件接口与 Phoenix 引脚配置重画，3.7.3 功能间接口图按第 4 章输入输出表重画；输入输出表的引脚来源 / 目标写明具体硬件，更正 MCU_SBC_OUT 的引脚号和 ADC 采样引脚的说明，复位输入引脚名改为 MCU_SWD_RST 并区分看门狗复位与电压检测复位。需求条目无变化 |  | 2026-12-28 |
| V0.15 | 需求按软件边界可判定的程度描述，内部实现（查表与中断方式、触控驱动、存储地址与标志、主备区写入顺序、中断优先级）改为对外表现或指标；验证标准改用引脚电平和总线信号判定；“测试”补充软件合格性测试，或写明故障注入、测量、分析、评审；更正离手判定的默认阈值与迟滞（50 / 10，持续 20 ms）。修改内容：BOOT-00005、HOD-00003、HOD-00004、IN-00001、IN-00002、IN-00003、IN-00004、IN-00005、IN-00006、IN-00007、NVM-00002、NVM-00003、NVM-00004、OUT-00001、OUT-00003、SYS-00014、SYS-00015；仅修改测试方式：COM-00007、COM-00009、DIAG-00002、DIAG-00003、DIAG-00004、DIAG-00005、DIAG-00006、DIAG-00007、DIAG-00008、DIAG-00009、DIAG-00014、DIAG-00022、HOD-00006、MCU-00003、MCU-00005、MCU-00006、MCU-00008、NVM-00001、OUT-00004、PWR-00009、PWR-00010、PWR-00011、SWC-00004、SWC-00007、SWC-00008、SWC-00011、SWC-00012、SWC-00014、SYS-00003、SYS-00004、SYS-00005、SYS-00006、TDM-00003（编号省略前缀 HOD-SWRD-PHOENIX-；首次基线前需求版本不升）。需求编号与追溯关系无变化 |  | 2026-12-30 |

# 1 引言Introduction

## 1.1 目标Purpose

本文档描述从系统需求和技术安全概念导出的 HOD Phoenix 控制器软件功能需求、功能安全需求和性能需求，用于指导之后的软件架构设计、详细设计、编码和验证活动。

## 1.2 范围Scope

本文档适用于 HOD Phoenix 项目 HOD 控制器应用软件与 Bootloader 的设计和开发。结构件、方向盘 MAT 本体及硬件电路设计不在本文档范围内。

## 1.3 需阅读人员Target Reader

- 项目经理 Project Manager
- 项目组成员 Project Team Members
- 功能安全经理 Functional Safety Manager
- 功能安全工程师 Functional Safety Engineer
- 质量和审查人员 QA and Assessor
- 产品测试人员 Product Test Engineer
- 顾客代表 Customer Representative
- 功能安全评估师 Functional safety assessor
- 其他与项目相关人员 Other relevant person

## 1.4 术语和缩写Terms & Abbreviations

| 术语与缩写 Terms & Abbreviations | 定义 Definition |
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
| NVM | 非易失性存储（EEPROM/DFlash） |
| ASIL | Automotive Safety Integrity Level，汽车安全完整性等级 |
| TSR / TSC | 技术安全需求 / 技术安全概念 |
| FDTI / FRTI / FHTI | 故障检测时间间隔 / 故障反应时间间隔 / 故障处理时间间隔 |
| AoU | Assumption of Use，芯片安全手册中的使用假设 |
| MPU | Memory Protection Unit，存储器保护单元 |
| FHU / ERM / CMU | MCU 故障处理单元 / 错误报告模块（ECC 错误计数）/ 时钟监控单元 |
| HSI | Hardware Software Interface，软硬件接口 |

Table: 术语、缩写及首字母缩略词 / Terms & Abbreviations and Acronyms

## 1.5 参考文献References

| 缩略词Acronym | 文档名称Document title | 参考文档Reference | 状态Status | 版本Version |
|---|---|---|---|---|
| SYS | 系统需求规格说明书 | HOD_Phoenix_系统需求规格说明书 | 发布 | V0.2 |
| STK | 干系人需求规格说明书 | HOD Phoenix-干系人需求规格说明书 | 发布 | V1.0 |
| HSI | 软硬件接口文档 | HOD_NIO_Pisces HSI Document -HSI_V1.0_20260921.xlsx | 发布 | V1.0 |
| HWBD | 硬件框图 | HOD_Phoenix_硬件框图_V1.0_20261027.vsdx | 发布 | V1.0 |
| CANM | CAN FD 通信矩阵 | NT3_NIO_CANFD_info_V_3_6_0_Internal_xihua.xlsx | 发布 | V3.6.0 |
| UARTM | UART 信号矩阵 | Cetus_SWC-UART信号矩阵表V1_13_20261109.xlsx | 发布 | V1.13 |
| DIAGP | 诊断参数表 | NIO-DOC-DAX-HOD_Pisces Diagnostic Parameters Template_V1.2.xlsx | 发布 | V1.2 |
| NM | 网络管理规范 | HOD_Cetus_Network_Management_V2_3_20250224.pdf | 发布 | V2.3 |
| TSC | 技术安全需求与技术安全概念 | HOD_NIO_Pisces_TSR&TSC_V1.0_20260921.docx | 发布 | V1.0 |
| SM | 技术安全需求与安全机制表 | HOD_NIO_Pisces_TSR&SM_V1.0_20260921.xlsx | 发布 | V1.0 |
| MCU-PB | CVM012x 系列芯片规格 | CVM012x Product Brief（CVA-CVM012x-PB-001） | 发布 | V1.6 |
| MCU-SM | CVM012x 系列功能安全手册 | 安全手册(NEMO) V0.10_CE.pdf（CVA-CVM012x-SM-001） | 发布 | V0.10 |

Table: 参考文档 / Reference documents

## 1.6 适用文件Applicable documents

| 缩略词Acronym | 文档名称Document title | 参考文档Reference | 状态Status | 版本Version |
|---|---|---|---|---|
| NT3-CAN | CAN 网络规范 | NIO-TS-0000001 NT3_CAN_Networking_Specification | 引用 | V1.2 |
| NT3-E2E | 通信功能安全规范 | NIO-TS-0000013 NT3+_Vehicle_Network_Communication_Functional_Safety_Specification | 引用 | V3.0 |
| NT3-UDS | UDS 诊断规范 | NIO-TS-0000010 NT3_General_UDS_Diagnostic_Specification | 引用 | V1.2 |
| NT3-DID | 标准诊断数据规范 | NIO-TS-0000004 NT3_UDS_Standardized_Diagnostic_Data_Specification | 引用 | V1.2 |
| NT3-FLASH | 刷写规范 | NIO-TS-0000005 NT3_Flash_Programming_Specification | 引用 | V1.2 |
| NT3-DTC | DTC 规范 | NIO-TS-0001791 Diagnostic DTC Specification | 引用 | V1.3 |
| REL | 可靠性与寿命规范 | NIO-TS-0000166 Reliability and Lifetime Specification（系统需求引用编号 NIO-TP.20.002-2023） | 引用 | V4.0 |
| CODE | 软件编程指南 | AU-FS-R&D-605-Software Coding Guideline-软件编程指南 | 引用 | — |
| NAME | 软件文件命名规则 | Het-DEV-GUI-01-Naming rules for software documents | 引用 | — |
| MISRA | C 语言编码标准 | MISRA C:2012 | 引用 | 2012 |

Table: 适用文件 / Applicable documents

# 2 产品总览Product Overview

HOD 控制器安装于方向盘内，检测驾驶员是否手握方向盘，并实现方向盘加热、方向盘左 / 右开关（SWC）信号采集与背光调节，通过 CAN FD 与整车交互，通过 UART 与左右 SWC 模块交互。

![](srs_images/02_5.2.3.1.HOD造型示意图.png)

Figure: HOD 控制器外形图 / Outline of the HOD controller

![](srs_images/03_5.2.3.2.HOD爆炸图.jpeg)

Figure: HOD 控制器爆炸图 / Exploded view of the HOD controller

## 2.1 产品定义Product identification

| 项目ID Project ID | 500283-A2608A |
|---|---|
| 项目名称Project Name | HOD Phoenix |
| 项目类型Project Type | TOUCH |
| 产品类型Product Type | HOD |
| 客户Customer | NIO |
| 车辆Vehicle | Phoenix |

Table: 产品定义 / Product identification

## 2.2 功能列表Function list

| NO. | 一级功能模块 Level 1 functional module | 二级功能模块 Level 2 functional module | 三级功能模块 Level 3 functional module | ASIL | 备注 Note |
|---|---|---|---|---|---|
| 1 | 初始化 | 上电 / 唤醒初始化 | 自检、初始化失败重试 | QM |  |
| 2 | 初始化 | SWC OTA | 版本查询、阈值写入 | ASIL B |  |
| 3 | 方向盘 HOD 功能 | 离手状态识别 | 空盘基准、阈值与迟滞判定、温度补偿 | ASIL B |  |
| 4 | 方向盘 HOD 功能 | 工作模式切换 | Normal / Sleep | ASIL B |  |
| 5 | 方向盘加热功能 | NTC 温度检测 | 温度换算与上报 | QM |  |
| 6 | 方向盘加热功能 | 加热调节 / 加热关闭 | 开启条件、占空比、关闭条件 | QM |  |
| 7 | HOD 和加热分时复用 | 时间片调度 | 加热 150 ms / HOD 50 ms | QM |  |
| 8 | HOD 和加热分时复用 | 加热与感应互斥 | 互斥控制、离手状态保持 | ASIL B |  |
| 9 | SWC 模块功能 | SWC 供电 | C4 TS_VCC 控制 | ASIL B |  |
| 10 | SWC 模块功能 | SWC 信号识别 | 左 / 右开关单键、双键、三键识别 | ASIL B |  |
| 11 | SWC 模块功能 | 背光亮度调节 | 背光占空比转发 | ASIL B |  |
| 12 | 故障处理功能 | 电源故障处理 | 供电过低 / 过高关闭通信 | QM |  |
| 13 | 故障处理功能 | 电源故障处理 | 欠压、过压、LDO 故障 | ASIL B |  |
| 14 | 故障处理功能 | HOD 故障处理 | EEPROM、CPU、感应、参数配置、通信故障 | ASIL B |  |
| 15 | 故障处理功能 | 加热故障处理 | MAT 开路、过温、NTC 开短路 | QM |  |
| 16 | 故障处理功能 | 加热故障处理 | MAT 短路 / 过流、加热关断输出回读 | ASIL B |  |
| 17 | 故障处理功能 | SWC 故障处理 | 硬线故障、按键卡滞、供电短路 | ASIL B |  |
| 18 | CAN 信号处理功能 | CAN FD 收发 | E2E 保护、超时监控 | ASIL B |  |
| 19 | UART 通信功能 | UART 主节点调度 | 帧校验、接收错误监控 | ASIL B |  |
| 20 | CAN 网络管理 | 网络管理状态机 | 休眠与唤醒 | QM |  |
| 21 | UDS 功能 | 诊断服务 | DID、DTC、安全访问 | QM |  |
| 22 | Bootloader 功能 | CAN 刷写 | 擦除、下载、校验、跳转 | QM |  |
| 23 | 功能安全机制 | MCU 安全机制 | 看门狗、RAM 测试、ECC、MPU、寄存器保护、异常处理 | ASIL B |  |
| 24 | 非易失存储 | 参数存储 | 校验、主备份 | ASIL B |  |
| 25 | 非易失存储 | 诊断数据存储 | DTC、刷写记录 | QM |  |

Table: 功能列表 / Function list

## 2.3 产品背景Product Context

下图为 HOD 控制器的硬件框图，表示微控制器与电源、CAN 收发器、方向盘 MAT（加热与感应）、NTC 及左右 SWC 模块之间的接口。

![](srs_images/HOD_Phoenix_硬件框图.png)

Figure: HOD 控制器硬件框图 / Hardware block diagram of the HOD controller

## 2.4 产品变体Product Variants

NA

# 3 软件总体Software Overall

## 3.1 软件产品概览Software Product overview

| MCU类型MCU type | CVM0129CVLF |
|---|---|
| 软件平台SW Platform to use | Het SW platform |
| Boot-loader类型Boot-loader type | UDS bootloader by CAN communication |
| 变体数量与定义Number of variant & identification | NA |
| 通信Communication | CAN FD，UART |

Table: 产品概览 / Product overview

## 3.2 软/硬件环境Hardware / Software Context

软件运行在主控芯片 CVM0129CVLF 上，通过 MCU 外设访问下图所示的硬件；MCU 与各硬件之间的引脚、外设类型和方向，以及控制器连接器引脚见图中标注。

![](srs_images/硬件环境图.png)

Figure: 硬件关联图 / Hardware context diagram

## 3.3 变体管理Variants Management

### 3.3.1 硬件变体Hardware Variants

NA

### 3.3.2 软件变体Software Variants

NA

## 3.4 引导程序Bootloader

引导程序开发引用以下文档，需求见 4.12：

- NIO-TS-0000005 NT3_Flash_Programming_Specification V1.2
- NIO-TS-0000010 NT3_General_UDS_Diagnostic_Specification V1.2
- NIO-DOC-DAX-HOD_Pisces Diagnostic Parameters Template V1.2

## 3.5 通讯管理Communication Management

通讯开发引用以下文档，需求见 4.10、4.11 与 4.13：

- NT3_NIO_CANFD_info_V_3_6_0_Internal_xihua（CAN FD 通信矩阵，本控制器节点名 SWC）
- Cetus_SWC-UART信号矩阵表 V1.13（UART 信号矩阵）
- HOD_Cetus_Network_Management V2.3（网络管理）
- NIO-TS-0000001 NT3_CAN_Networking_Specification V1.2
- NIO-TS-0000013 NT3+_Vehicle_Network_Communication_Functional_Safety_Specification V3.0（E2E）
- NIO-TS-0000010 NT3_General_UDS_Diagnostic_Specification V1.2
- NIO-TS-0000004 NT3_UDS_Standardized_Diagnostic_Data_Specification V1.2
- NIO-DOC-DAX-HOD_Pisces Diagnostic Parameters Template V1.2

## 3.6 软件外部接口及信号映射Software External Interfaces and Signal mapping

软件外部接口及信号映射见以下文档，各功能使用的引脚和信号见第 4 章的功能输入输出描述：

- HOD_NIO_Pisces HSI Document V1.0（软硬件接口）
- HOD_Phoenix_硬件框图 V1.0（连接器引脚）
- NT3_NIO_CANFD_info_V_3_6_0_Internal_xihua（CAN 信号）
- Cetus_SWC-UART信号矩阵表 V1.13（UART 信号）

## 3.7 软件功能Software Features

### 3.7.1 功能识别Features Identification

| 功能名称Feature Name | 描述Brief description |
|---|---|
| MCU管理 MCU Management | 上电 / 唤醒初始化、自检、运行期 MCU 安全监控、看门狗管理 |
| 输入管理 Input Management | 电压、温度、按键电压、感应数据、过流信号的采集与物理量换算 |
| 输出管理 Output Management | SWC 供电、加热高 / 低边、LDO 使能、CAN 收发器模式输出 |
| 离手检测 Hands Off Detection | 空盘基准、Hands On / Off 判定、模式切换、温度补偿 |
| 方向盘加热 Steering Wheel Heating | NTC 温度上报、加热开启 / 关闭 / 调节 |
| 分时复用 Time Division Multiplexing | 200 ms 周期内加热与 HOD 时间片调度 |
| SWC开关 SWC Switch | SWC 供电、阈值写入、左 / 右开关识别、背光调节 |
| 电源管理 Power Management | 供电过低 / 过高通信关闭、欠压 / 过压、LDO 供电故障 |
| 故障管理 Diagnostic Management | HOD、加热、SWC、通信故障的检测、恢复、优先级与 DTC |
| 通信 Communication | CAN FD 收发、E2E、UART 主节点调度与帧校验 |
| 诊断服务 UDS Service | UDS 服务、DID、DTC 服务、时间参数 |
| 引导程序 Bootloader | CAN 刷写、启动校验与跳转 |
| 网络管理 Network Management | AUTOSAR CAN NM、休眠唤醒 |
| 安全机制 Safety Mechanism | MCU 安全手册使用假设落实、启动 RAM 测试、任务时间监控、内核异常处理、看门狗潜伏故障诊断 |
| 非易失存储 Non-volatile Storage | 参数、DTC 与刷写记录的存储与校验 |

Table: 功能分解 / Functional breakdown

### 3.7.2 各功能模式的适用性Applicability of each feature for function modes

| 功能Features | 初始模式Initialization Mode | 开发模式Exploitation Mode | 编程模式Programming Mode |
|---|---|---|---|
| MCU管理 MCU Management | √ | √ | √ |
| 输入管理 Input Management | √ | √ | / |
| 输出管理 Output Management | √ | √ | / |
| 离手检测 Hands Off Detection | / | √ | / |
| 方向盘加热 Steering Wheel Heating | / | √ | / |
| 分时复用 Time Division Multiplexing | / | √ | / |
| SWC开关 SWC Switch | √ | √ | / |
| 电源管理 Power Management | / | √ | / |
| 故障管理 Diagnostic Management | √ | √ | / |
| 通信 Communication | √ | √ | √ |
| 诊断服务 UDS Service | / | √ | √ |
| 引导程序 Bootloader | / | / | √ |
| 网络管理 Network Management | √ | √ | / |
| 安全机制 Safety Mechanism | √ | √ | / |
| 非易失存储 Non-volatile Storage | √ | √ | √ |

Table: 功能适用性 / Applicability of features

√ 表示功能在该模式下可用，/ 表示不可用。

### 3.7.3 功能间接口Interface between features

下图从软件功能的角度给出各功能之间、功能与 MCU 外部硬件之间的接口，信号明细见第 4 章各功能的输入输出描述。

![](srs_images/功能间接口图_按表生成.png)

Figure: 功能间接口 / Interface between features

# 4 功能需求Functional Requirements

## 4.1 功能MCU管理Feature MCU Management

### 4.1.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "MCU管理" as M <<main>>
rectangle "上电 / 复位 / 网络唤醒" as I0
I0 --> M
rectangle "LDO 与外部看门狗" as I1
I1 --> M : RESETB
rectangle "安全机制" as I2
I2 --> M : 看门狗控制
rectangle "非易失存储" as I3
I3 --> M : 校验结果
rectangle "LDO 与外部看门狗 " as O0
M --> O0 : 使能，喂狗
rectangle "安全机制 " as O1
M --> O1 : 硬件安全机制状态，任务执行时间，复位原因
rectangle "各应用功能" as O2
M --> O2 : 初始化完成
rectangle "故障管理" as O3
M --> O3 : 自检与监控结果
rectangle "通信" as O4
M --> O4 : 报文初值
@enduml
```

Figure: MCU管理功能关联 / MCU management feature context

![](srs_images/05_初始化（SYS-0001）.png)

Figure: 初始化状态图 / Initialization state diagram

### 4.1.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| MCU_SWD_RST | GPIO_input | [0 - 1] | / | 复位输入 RESETB：喂狗超时或 LDO 输出欠压时由 LDO 复位 MCU，低电平有效 | HW LDO 与外部看门狗 | MCU管理 |
| MCU_SWD_RST | GPIO_input | [0 - 1] | / | 复位输入 RESETB：VD 检测到 LDO 输出过压或欠压时复位 MCU，低电平有效 | HW 电压检测芯片 | MCU管理 |
| EXTAL | Clock_input | 16 | MHz | 外部晶体时钟输入 | HW 晶振 | MCU管理 |
| 看门狗控制请求 | 内部接口 | / | / | 外部看门狗的使能、喂狗、停喂与恢复控制（MCU_WDT_INH、MCU_WDT_SCK） | 安全机制 | MCU管理 |
| 存储数据校验结果 | 内部接口 | [0 - 1] | / | 供上电自检使用的 checksum 校验结果：1 校验错误 | 非易失存储 | MCU管理 |

Table: MCU管理功能输入 / MCU management feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| MCU_WDT_INH | GPIO_output | [0 - 1] | / | 外部看门狗使能（PTA12）：高电平使能，低电平禁能 | MCU管理 | HW LDO 与外部看门狗 |
| MCU_WDT_SCK | GPIO_output | [0 - 1] | / | 外部看门狗喂狗脉冲（PTB5），每 20 ms 翻转一次 | MCU管理 | HW LDO 与外部看门狗 |
| HOD_Watchdog_Error | CAN_signal | [0 - 1] | / | HOD 看门狗故障标志：0x1 Error | MCU管理 | CAN 0x7CC |
| HODCPUErr | CAN_signal | [0 - 1] | / | HOD CPU 故障标志：0x1 Error | MCU管理 | CAN 0x7CC |
| HODEEPROMErr | CAN_signal | [0 - 1] | / | HOD EEPROM 故障标志：0x1 Error | MCU管理 | CAN 0x7CC |
| StrWhlHeatSts | CAN_signal | [0 - 1] | / | 加热状态：0x0 Heat OFF，0x1 Heat ON，初始化时为 0x0 | MCU管理 | CAN 0x237 |
| HODSts_CAN | CAN_signal | [0x0 - 0xF] | / | 离手状态：0x0 Hands Off，0x1 Energy Saving，0x2 Hands On，0x3 Hands Not Available，0x4 Hands On Error，0xF SNA | MCU管理 | CAN 0x237 |
| HODErrSts_CAN | CAN_signal | [0x0 - 0xF] | / | HOD 故障状态，取值见 4.9.3 故障优先级表，按优先级仲裁后输出 | MCU管理 | CAN 0x237 |
| HODRespErr_CAN | CAN_signal | [0 - 1] | / | HOD 响应错误：0x1 Error | MCU管理 | CAN 0x237 |
| SWCFailSts | CAN_signal | [0 - 3] | / | SWC 故障状态：0x0 Normal，0x1 Fail，0x3 Invalid | MCU管理 | CAN 0x29F |
| SWCLe_CentPushSwtSts | CAN_signal | [0 - 3] | / | 左开关中央键，故障时置 0x0 | MCU管理 | CAN 0x29F |
| 自检与监控结果 | 内部接口 | / | / | 上电自检与运行期 MCU 安全监控的结果 | MCU管理 | 故障管理 |
| 复位原因 | 内部接口 | / | / | 本次启动的 MCU 复位原因 | MCU管理 | 故障管理 / 安全机制 |
| 硬件安全机制状态 | 内部接口 | / | / | FHU、ERM、ECC、MPU、HardFault 与 NMI 的状态 | MCU管理 | 安全机制 |
| 任务执行时间 | 内部接口 | / | ms | 各周期任务的执行时间与调度周期 | MCU管理 | 安全机制 |
| 报文初值 | 内部接口 | / | / | 初始化期间各发送信号的初始值 | MCU管理 | 通信 |
| 初始化完成标志 | 内部接口 | [0 - 1] | / | 1 初始化完成 | MCU管理 | 离手检测 / 方向盘加热 / 分时复用 / SWC开关 / 电源管理 / 故障管理 |

Table: MCU管理功能输出 / MCU management feature outputs

### 4.1.3 功能需求Feature Requirements

| 需求ID | HOD-SWRD-PHOENIX-MCU-00001 |
|---|---|
| 标题 | 上电初始化动作 |
| 描述 | 控制器上电或经网络管理唤醒后，MCU 管理模块应执行初始化：①CAN 网络初始化并将 CAN 收发器置于高速（正常）模式；②保持 C4（TS_VCC）SWC 供电输出禁能；③禁能加热输出并置 0x237 StrWhlHeatSts=0x0（Heat OFF）；④启动 HOD 2.5 s 空盘基准采集计时并保持 0x237 HODSts_CAN=0x0（Hands Off）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | MCU 管理 |
| 验证标准 | 上电后监测：首帧 0x237 中 StrWhlHeatSts=0x0、HODSts_CAN=0x0；初始化期间 C4 输出低电平、加热高/低边均关断；CAN 收发器处于高速模式且能正常收发。 |
| 覆盖需求 | 系统需求：SYS-0001<br>系统架构：FB01, FB03, SYS_INT_06, SYS_EXT_12 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-MCU-00002 |
|---|---|
| 标题 | 初始化期间报文外发初值 |
| 描述 | 初始化过程中软件应按 CAN 通信矩阵开始外发报文；每条报文的第一帧有效报文中，能获取真实值的信号按真实值输出，不能获取真实值的信号按通信矩阵定义的初始值输出。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | MCU 管理 |
| 验证标准 | 上电后抓取各外发报文首帧，逐信号核对：已采集到的信号为真实值，其余为矩阵初始值（如 StrWhlTempInfo 未获取时为 0xFF）。 |
| 覆盖需求 | 系统需求：SYS-0001, SYS-0041<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-MCU-00003 |
|---|---|
| 标题 | 初始化失败复位重试 |
| 描述 | 若初始化失败，软件应复位 MCU 并重新执行初始化，直至初始化成功或控制器断电。初始化失败的判定条件：启动自检（芯片功能安全库的内核与外设启动自检、SRAM ECC 检查）、时钟监控（SOSC / PLL 频率超出 ±5%）或系统上下文检查（CMU、AXBS、PLL、Flash 配置及 FHU 通道使能）任一失败。初始化成功前保持加热与 SWC 供电输出禁能。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | QM |
| 功能 | MCU 管理 |
| 验证标准 | 分别注入启动自检失败、时钟频率超差与系统上下文检查失败，观测 MCU 反复复位并重新初始化、输出保持禁能；去除故障后初始化完成并正常工作。 |
| 覆盖需求 | 系统需求：SYS-0001<br>系统架构：FB01, FB05, FB06, SYS_INT_08, SYS_INT_09, SYS_INT_15, SYS_INT_18 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-MCU-00004 |
|---|---|
| 标题 | 复位后重新初始化 |
| 描述 | MCU 因任意原因复位后，软件应重新执行 HOD-SWRD-PHOENIX-MCU-00001 规定的全部初始化动作及 HOD 2.5 s 空盘基准采集；外部看门狗潜伏故障诊断引起的预期复位，其后续处理（不再重复诊断）见 HOD-SWRD-PHOENIX-SAFE-00001。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | MCU 管理 |
| 验证标准 | 运行中分别通过看门狗超时、软件复位、外部 RESETB 触发复位，检查复位后初始化动作与上电时一致；冷启动诊断引起的预期复位后完成初始化，且不再次进入诊断。 |
| 覆盖需求 | 系统需求：SYS-0001<br>系统架构：FB01, FB02, SYS_INT_10 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-MCU-00005 |
|---|---|
| 标题 | 上电自检 |
| 描述 | 初始化完成后软件应执行一次自检，并将结果提供给故障管理模块：①连续 3 次读取 EEPROM 数据并校验 checksum；②连续 3 次检测 ADC 数据转换时间（<2 ms 为正常）及 1 V 参考电压（误差 ±3%）；③连续 3 次检测 MCU 晶振电压与内部稳压器状态；④连续 3 次比对看门狗时钟与 低功耗定时器时钟的频率倍数。 FDTI：<200 ms（上电自检项在初始化时执行）；FRTI：0x237 为 299 ms，0x29F 为 99 ms，复位类反应为 99 ms。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | MCU 管理 |
| 验证标准 | 分别注入 EEPROM 校验错误、ADC 转换超时/参考电压偏差、时钟异常、时钟倍数异常，检查自检结果按条目置位；无注入时全部正常。 |
| 覆盖需求 | 系统需求：SYS-0018, SYS-0019, SYS-0020<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-MCU-00006 |
|---|---|
| 标题 | 运行期 MCU 安全监控 |
| 描述 | MCU 运行期间软件应周期（200 ms 统计窗口）执行以下监控并将结果提供给故障管理模块：①TOUCH 模块故障，200 ms 内 1 次即报告；②ADC 模块故障，200 ms 内 3 次；③SOSC 时钟监控异常，200 ms 内累计 3 次；④PLL 时钟监控异常，200 ms 内累计 3 次；⑤Flash 读 ECC 多 bit 错误，200 ms 内 3 次；⑥安全相关外设寄存器写入值与回读值不一致，200 ms 内 3 次；⑦上电内核自检失败 1 次，或周期（200 ms）内核检测连续 1 次错误。条件②判定后按 HOD-SWRD-PHOENIX-DIAG-00006 处理；③④⑤⑦判定后复位 MCU；⑥发现不一致时重新写入，达到次数后置 0x237 HODSts_CAN=0x3、HODErrSts_CAN=0xB（HOD Generic system Error）、HODRespErr_CAN=0x1，0x29F SWCLe_CentPushSwtSts=0x0、SWCFailSts=0x1。 FDTI：<200 ms（上电自检项在初始化时执行）；FRTI：0x237 为 299 ms，0x29F 为 99 ms，复位类反应为 99 ms。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | MCU 管理 |
| 验证标准 | 按条目逐一注入故障并计数，验证达到次数阈值时按规定处理（复位 MCU 或输出 0x237、0x29F 故障信号）、未达阈值时不处理，统计窗口为 200 ms；寄存器回读不一致时观察到重新写入。 |
| 覆盖需求 | 系统需求：SYS-0018, SYS-0021, SYS-0059<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-MCU-00007 |
|---|---|
| 标题 | 外部看门狗管理 |
| 描述 | 软件应通过 INH 使能 LDO 外部看门狗并周期翻转喂狗信号：冷启动时在外部看门狗潜伏故障诊断开始前使能，诊断期间的停喂与恢复按 HOD-SWRD-PHOENIX-SAFE-00001 执行；其他复位后在初始化中使能。当软件异常未能按时喂狗时，外部看门狗经 RESETB 复位 MCU。外部看门狗使能引脚（PTA12）在初始化中配置，喂狗信号（PTB5）每 20 ms 翻转一次（周期 40 ms），喂狗间隔小于外部看门狗超时时间 360 ms。 FDTI：<360 ms；FRTI：99 ms。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | MCU 管理 |
| 验证标准 | 正常运行时 RESETB 无复位；人为停止喂狗后 360 ms 内 MCU 被复位，复位后重新初始化。 |
| 覆盖需求 | 系统需求：SYS-0059<br>系统架构：FB01, FB02, SYS_INT_02, SYS_INT_10, SYS_INT_11 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-MCU-00008 |
|---|---|
| 标题 | 内部看门狗程序流监控 |
| 描述 | 软件应使能 MCU 内部看门狗（WDOG），监控系统定时器、Flash、SRAM 相关模块与软件运行流；看门狗参考时钟采用 MCU 内部低功耗时钟（LPO），与系统时钟源相互独立；喂狗超时时间为 400 ms±1%，超时后复位 MCU，复位原因提供给故障管理模块。FRTI：99 ms。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | MCU 管理 |
| 验证标准 | 注入任务卡死、程序流跳序，自最后一次喂狗起 400 ms±1% 时 MCU 复位；故障管理可读取看门狗复位原因；核对看门狗时钟配置为低功耗时钟。 |
| 覆盖需求 | 系统需求：SYS-0059<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-MCU-00009 |
|---|---|
| 标题 | 产线数据写入 |
| 描述 | 软件不设置单独的 EOL 模式，产线数据通过 UDS 写入：①在扩展会话下用 0x2E 写 DID 0x3715（ECU 序列号，12 字节），保存到 NVM 后 0xF18C 读出该序列号，0xF18B 生产日期由序列号中的年份与年内天数字段换算（BCD 年 / 月 / 日）；②在扩展会话下用 0x2E 写 DID 0x3756（PCBA 激光码，25 字节）；以上写入不需要安全访问，仅接受物理寻址请求，默认会话下的写入请求被拒绝且原数据不变。HOD 标定参数（阈值、迟滞、温度补偿）作为软件常量随应用程序发布，不在产线写入；硬件信息 0xF110、0xF111、0xF193 及 Bootloader 版本 0xF150 存放在 Bootloader 固定存储区，随 Bootloader 烧录写入。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | MCU |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | MCU 管理 |
| 验证标准 | 扩展会话下写 0x3715 与 0x3756 后下电重启，0x3715、0xF18C、0x3756 读回与写入一致，0xF18B 为序列号对应的日期；默认会话下写入返回否定响应且读回数据不变；功能寻址写入不被执行。 |
| 覆盖需求 | 系统需求：SYS-0042<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

## 4.2 功能输入管理Feature Input Management

### 4.2.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "输入管理" as M <<main>>
rectangle "B1 供电电压" as I0
I0 --> M : ADC
rectangle "LDO 输出电压" as I1
I1 --> M : ADC
rectangle "A2 MAT NTC" as I2
I2 --> M : ADC
rectangle "C1 SWC 物理按键" as I3
I3 --> M : ADC
rectangle "C4 SWC 供电回采" as I4
I4 --> M : ADC
rectangle "MAT 感应电极" as I5
I5 --> M : TOUCH
rectangle "加热过流信号" as I6
I6 --> M : GPIO 中断
rectangle "分时复用" as I7
I7 --> M : 感应采集启动
rectangle "电源管理" as O0
M --> O0 : 供电电压，VDD
rectangle "方向盘加热" as O1
M --> O1 : 供电电压，MAT 温度
rectangle "离手检测" as O2
M --> O2 : 感应数据，温度
rectangle "SWC开关" as O3
M --> O3 : C1 电压
rectangle "故障管理" as O4
M --> O4 : 电压，温度，过流
rectangle "输出管理" as O5
M --> O5 : 过流
rectangle "引导程序" as O6
M --> O6 : 供电电压
@enduml
```

Figure: 输入管理功能关联 / Input management feature context

### 4.2.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| MCU_POWER_AD | ADC_input | [0.0 - 5.0] | V | B1 供电电压经分压后的采样（PTB9，ADC） | HW 电源输入电路 | 输入管理 |
| VDDA | ADC_input | [4.8 - 5.2] | V | LDO 输出到 MCU 的供电电压监测 | HW LDO 与外部看门狗 | 输入管理 |
| MCU_MAI_TM2 | ADC_input | [0.0 - 5.0] | V | A2 MAT NTC 温度采样（PTB11，ADC） | HW MAT NTC | 输入管理 |
| MCU_MAI_TM1 | ADC_input | [0.0 - 5.0] | V | PCB 温度采样（PTC0，ADC），用于温度补偿 | HW PCB NTC | 输入管理 |
| MCU_HEATING_I_AD | ADC_input | [0.0 - 5.0] | V | MAT 加热电流采样（PTC6，ADC） | HW 分时复用电路 | 输入管理 |
| MCU_KEY_AD | ADC_input | [0.0 - 5.0] | V | C1 SWC 物理按键电压采样（PTB2，ADC）：按键闭合 1.8～2.4 V，断开 3.3～3.9 V，对地短路 0.8～1.4 V，对电源短路 / 开路 4.7～5.3 V | HW SWC 接口电路 | 输入管理 |
| MCU_SWC_POWER_AD | ADC_input | [0.0 - 5.0] | V | C4 SWC 供电输出回采（PTC7，ADC） | HW SWC 接口电路 | 输入管理 |
| Sensor_1 / Sensor_2 感应值 | TOUCH_input | [0 - 65535] | / | A3 / A6 MAT 感应电极自电容检测原始值 | HW 离手检测电路 | 输入管理 |
| A6 感应 I / Q 值 | TOUCH_input | / | / | A6（MAT LSD）感应过程中的 I、Q 检测值，用于 MAT 开路 / 短路诊断 | HW 离手检测电路 | 输入管理 |
| MCU_LS_Switch | GPIO_input | [0 - 1] | / | 加热低边过流中断检测（PTA1），低电平表示过流 | HW 分时复用电路 | 输入管理 |
| HSD_OC | GPIO_input | [0 - 1] | / | 加热高边驱动过流信号，低电平表示过流 | HW 分时复用电路 | 输入管理 |
| 感应采集启动请求 | 内部接口 | [0 - 1] | / | HOD 时间片内、加热输出关断后置 1，启动 MAT 感应采集 | 分时复用 | 输入管理 |

Table: 输入管理功能输入 / Input management feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| PowerVol | CAN_signal | [0.0 - 40.0] | V | 供电电压测量值 | 输入管理 | CAN 0x7CC |
| PCBTemp | CAN_signal | [-40 - 215] | ℃ | PCB 温度测量值 | 输入管理 | CAN 0x7CC |
| Raw0 | CAN_signal | [0 - 65535] | / | 软件滤波后的感应原始值 | 输入管理 | CAN 0x7CC |
| Base0 | CAN_signal | [0 - 65535] | / | 感应基准值 | 输入管理 | CAN 0x7CC |
| Diff0 | CAN_signal | [0 - 65535] | / | 感应增量值 | 输入管理 | CAN 0x7CC |
| 供电电压 | 内部接口 | [0.0 - 40.0] | V | B1 供电电压换算值（MCU_POWER_AD） | 输入管理 | 电源管理 / 方向盘加热 / 故障管理 / 引导程序 |
| LDO 输出电压 | 内部接口 | [4.8 - 5.2] | V | LDO 输入到 MCU 的电压（VDDA），范围为正常范围 | 输入管理 | 电源管理 |
| MAT 温度 | 内部接口 | [-50 - 205] | ℃ | MAT NTC 温度换算值（MCU_MAI_TM2） | 输入管理 | 方向盘加热 / 离手检测 / 故障管理 |
| A2 电压 | 内部接口 | [0.0 - 5.0] | V | MAT NTC 采样电压（MCU_MAI_TM2），用于 NTC 开路 / 短路判定 | 输入管理 | 故障管理 |
| PCB 温度 | 内部接口 | [-40 - 215] | ℃ | PCB 温度换算值（MCU_MAI_TM1），用于温度补偿 | 输入管理 | 离手检测 |
| 感应数据 | 内部接口 | [0 - 65535] | / | MAT 感应通道（A3 / A6）滤波后的原始值、基准值与增量值 | 输入管理 | 离手检测 / 故障管理 |
| A6 感应 I / Q 值 | 内部接口 | / | / | A6 感应过程中的 I、Q 检测值，用于 MAT 开路 / 短路诊断 | 输入管理 | 故障管理 |
| C1 电压 | 内部接口 | [0.0 - 5.0] | V | SWC 物理按键电压与区间判定结果（MCU_KEY_AD）：按键闭合 1.8～2.4 V，断开 3.3～3.9 V，对地短路 0.8～1.4 V，对电源短路 / 开路 4.7～5.3 V | 输入管理 | SWC开关 / 故障管理 |
| C4 电压 | 内部接口 | [0.0 - 5.0] | V | SWC 供电输出回采电压（MCU_SWC_POWER_AD） | 输入管理 | 故障管理 |
| 加热过流标志 | 内部接口 | [0 - 1] | / | 加热低边（MCU_LS_Switch）与高边（HSD_OC）过流检测结果：1 过流 | 输入管理 | 故障管理 / 输出管理 |

Table: 输入管理功能输出 / Input management feature outputs

### 4.2.3 功能需求Feature Requirements

| 需求ID | HOD-SWRD-PHOENIX-IN-00001 |
|---|---|
| 标题 | B1 供电电压采样 |
| 描述 | 输入管理模块应周期采样 B1（Vbat）供电电压，按硬件分压电路换算为物理值（单位 V，分辨率 0.1 V），采样周期不大于 10 ms，在 6～18.5 V 范围内换算误差不超过 ±0.3 V；对采样值进行滤波后提供给电源管理、加热、SWC 与故障管理模块。量程外（B1 < 6 V 或 > 18.5 V）按同一换算关系输出，运算结果饱和在 0～65535 mV，不单独标记无效；量程外的精度不作要求。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | IN |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 输入管理 |
| 验证标准 | 台架上将 B1 电压按 0.1 V 步进扫描 6～18.5 V，读取 0x7CC PowerVol，误差在 ±0.3 V 以内；在 5～6 V 与 18.5～20 V 按确定的量程外行为核对；采样周期测量不大于 10 ms。 |
| 覆盖需求 | 系统需求：SYS-0006, SYS-0007, SYS-0009, SYS-0014, SYS-0015, SYS-0016, SYS-0017, SYS-0023, SYS-0024, SYS-0025, SYS-0026<br>系统架构：FB01, SYS_EXT_05 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-IN-00002 |
|---|---|
| 标题 | LDO 输出电压采样 |
| 描述 | 输入管理模块应周期采样 LDO 输入到 MCU 的电压（VDD），换算为物理值，采样周期不大于 10 ms，供 LDO 过压（>5.2 V）、欠压（<4.8 V）判定使用。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | IN |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 输入管理 |
| 验证标准 | VDD 分别为 5.0 V、5.6 V、4.4 V 并保持 200 ms：5.0 V 时 0x7CC LDO_OvervoltageErr、LDO_UndervoltageErr 均为 0x0，5.6 V 时 LDO_OvervoltageErr=0x1，4.4 V 时 LDO_UndervoltageErr=0x1。 |
| 覆盖需求 | 系统需求：SYS-0031, SYS-0032, SYS-0033<br>系统架构：FB01, FB02, SYS_INT_03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-IN-00003 |
|---|---|
| 标题 | MAT NTC 温度采样与换算 |
| 描述 | 输入管理模块应周期采样 A2（MAT NTC）电压，按硬件所选 NTC（3 号曲线）的阻值-温度特性与分压电路换算为温度（-50～205 ℃，误差 ±1 ℃），并同时提供电压值用于开路（≥4.87 V）、短路（≤0.3 V）与正常区间（[0.38 V, 4.87 V)）判定。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | IN |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 输入管理 |
| 验证标准 | 在恒温箱中以 -40、0、25、65、85 ℃ 等点比对 StrWhlTempInfo 与参考温度，误差 ≤±1 ℃；模拟 A2 开路/短路时电压判定正确。 |
| 覆盖需求 | 系统需求：SYS-0005, SYS-0034, SYS-0037, SYS-0038<br>系统架构：FB01, SYS_EXT_03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-IN-00004 |
|---|---|
| 标题 | C1 物理按键电压采样与区间判定 |
| 描述 | 输入管理模块应周期（不大于 10 ms）采样 C1（APS_Switch）电压并判定区间：按键闭合 2.1±0.3 V；按键断开 3.63±0.3 V；对地短路 1.1±0.3 V；对电源短路/开路 5±0.3 V；其余为区间外。采样电阻与采样电压结果不一致时以采样电压为准。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | IN |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 输入管理 |
| 验证标准 | 以可调电源 / 电阻箱在 C1 施加各区间中心值并在 UART 0x11 上报按键按下：2.1 V 时对应按键 CAN 信号为 0x1，3.63 V 时为 0x0；1.1 V 保持 150 ms 时 0x7CC SWCShortGNDErr=0x1；5 V 保持 150 ms 时 SWCOpenErr=0x1；1.5 V 保持 150 ms 时 0x29F SWCFailSts=0x1 且上述两个标志为 0x0。 |
| 覆盖需求 | 系统需求：SYS-0010, SYS-0011, SYS-0039<br>系统架构：FB01, FB06, SYS_EXT_09, SYS_INT_12 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-IN-00005 |
|---|---|
| 标题 | C4 SWC 供电输出电压回采 |
| 描述 | 输入管理模块应周期（不大于 10 ms）回采 C4（TS_VCC）输出电压，供 SWC 供电对地短路（≤0.5 V）判定与恢复（>0.5 V）判定使用。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | IN |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 输入管理 |
| 验证标准 | C4 使能后对地短路 200 ms，0x7CC SWCPower_ShortGNDErr=0x1；去除短路 200 ms 后为 0x0。 |
| 覆盖需求 | 系统需求：SYS-0040, SYS-0012<br>系统架构：FB01, SYS_EXT_12 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-IN-00006 |
|---|---|
| 标题 | MAT 感应数据采集 |
| 描述 | 在 HOD 时间片内（加热输出关断后），输入管理模块应通过 MCU 内置电容检测模块采集 MAT 感应通道（A3 HOD MAT / A6 MAT LSD）数据，输出经处理的电容变化量（用于离手判定）及 MAT 开路 / 短路诊断所需的数据；加热时间片内不采集感应数据。同时输出 A6 的 I、Q 检测值，用于 MAT 开路 / 短路诊断（见 HOD-SWRD-PHOENIX-DIAG-00015、HOD-SWRD-PHOENIX-DIAG-00016）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | IN |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 输入管理 |
| 验证标准 | Normal Mode 下空盘时 0x237 HODSts_CAN=0x0，三指及双手握持时为 0x2；加热期间测量 A3 / A6 波形，加热时间片内无感应采集；MAT 开路、短路时分别按 HOD-SWRD-PHOENIX-DIAG-00015、HOD-SWRD-PHOENIX-DIAG-00016 报告故障。 |
| 覆盖需求 | 系统需求：SYS-0003, SYS-0006, SYS-0034, SYS-0035, SYS-0036<br>系统架构：FB01, FB04, FB05, SYS_EXT_01, SYS_EXT_02, SYS_INT_07, SYS_INT_13 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-IN-00007 |
|---|---|
| 标题 | 加热过流信号检测 |
| 描述 | 输入管理模块应检测加热低边过流（LSD_OC）与高边过流（HSD_OC）信号（低电平表示过流），对 MAT 低边过流进行连续计数，并将计数与高边过流标志提供给故障管理模块；过流阈值 20 A 由硬件电路实现。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | IN |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 输入管理 |
| 验证标准 | 加热中注入 LSD_OC 低电平脉冲：连续 3 次时按 HOD-SWRD-PHOENIX-DIAG-00006 ③ 置 0x237 HODErrSts_CAN=0x5，2 次时不置位；注入 HSD_OC 低电平时，HOD-SWRD-PHOENIX-DIAG-00013 的加热模块正常条件不再成立。 |
| 覆盖需求 | 系统需求：SYS-0021, SYS-0034, SYS-0036<br>系统架构：FB01, FB05, SYS_INT_16, SYS_INT_17 |
| 发布计划 | B样 |

## 4.3 功能输出管理Feature Output Management

### 4.3.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "输出管理" as M <<main>>
rectangle "SWC开关" as I0
I0 --> M : SWC 供电请求
rectangle "电源管理" as I1
I1 --> M : LDO 关断，供电禁能
rectangle "分时复用" as I2
I2 --> M : 加热输出，占空比
rectangle "故障管理" as I3
I3 --> M : 加热禁能
rectangle "网络管理" as I4
I4 --> M : 收发器模式
rectangle "安全机制" as I5
I5 --> M : 加热关断
rectangle "输入管理" as I6
I6 --> M : 过流
rectangle "C4 SWC 供电" as O0
M --> O0 : GPIO
rectangle "加热高边 / 低边" as O1
M --> O1 : PWM，GPIO
rectangle "LDO" as O2
M --> O2 : 5V_EN
rectangle "CAN 收发器" as O3
M --> O3 : EN，STB
@enduml
```

Figure: 输出管理功能关联 / Output management feature context

### 4.3.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| 加热过流标志 | 内部接口 | [0 - 1] | / | 加热低边（MCU_LS_Switch）与高边（HSD_OC）过流检测结果：1 过流 | 输入管理 | 输出管理 |
| 加热输出请求 | 内部接口 | [0 - 100] | % | 加热时间片内的占空比（MCU_HS_PWM、MCU_LS_PWM），HOD 时间片内为 0 | 分时复用 | 输出管理 |
| 感应 / 加热电源切换请求 | 内部接口 | [0 - 1] | / | 按时间片切换离手检测 5 V 与加热 12 V 电源（MCU_FAN_5V_OUT、MCU_FAN_12V_OUT、MCU_Smart_IO） | 分时复用 | 输出管理 |
| SWC 供电请求 | 内部接口 | [0 - 1] | / | 1 请求 C4 向 SWC 供电（MCU_SBC_OUT） | SWC开关 | 输出管理 |
| SWC 供电禁能请求 | 内部接口 | [0 - 1] | / | 供电过低 / 过高时停止 C4 供电（MCU_SBC_OUT） | 电源管理 | 输出管理 |
| LDO 关断请求 | 内部接口 | [0 - 1] | / | LDO 过压 / 欠压时请求关断 LDO（MCU_LDO_EN） | 电源管理 | 输出管理 |
| 加热禁能请求 | 内部接口 | [0 - 1] | / | 电源过压时请求关断加热输出 | 电源管理 | 输出管理 |
| 加热禁能请求 | 内部接口 | [0 - 1] | / | 存在加热相关故障时请求关断加热输出 | 故障管理 | 输出管理 |
| 加热关断请求 | 内部接口 | [0 - 1] | / | 发生内核硬件异常时关断加热高边与低边（MCU_HS_PWM、MCU_LS_PWM） | 安全机制 | 输出管理 |
| CAN 收发器模式请求 | 内部接口 | [0 - 1] | / | 1 正常模式，0 待机模式（MCU_CAN_STB、MCU_CAN_EN） | 网络管理 | 输出管理 |

Table: 输出管理功能输入 / Output management feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| MCU_SBC_OUT | GPIO_output | [0 - 1] | / | C4 SWC 供电控制（PTA11）：高电平供电，低电平断开 | 输出管理 | HW SWC 接口电路 |
| MCU_HS_PWM | PWM_output | [0 - 100] | % | 加热高边控制（PTC10），频率 5 Hz，高电平导通 | 输出管理 | HW 分时复用电路 |
| MCU_LS_PWM | GPIO_output | [0 - 1] | / | 加热低边控制（PTA0）：高电平导通，低电平断开 | 输出管理 | HW 分时复用电路 |
| MCU_FAN_5V_OUT | GPIO_output | [0 - 1] | / | 离手检测 5 V 电源控制（PTC5） | 输出管理 | HW 分时复用电路 |
| MCU_FAN_12V_OUT | GPIO_output | [0 - 1] | / | 高边驱动芯片电源控制（PTC9） | 输出管理 | HW 分时复用电路 |
| MCU_Smart_IO | GPIO_output | [0 - 1] | / | 加热 12 V 电源 MOS 管开关控制（PTC11） | 输出管理 | HW 分时复用电路 |
| MCU_LDO_EN | GPIO_output | [0 - 1] | / | LDO 输出控制 5V_EN（PTB12）：高电平关断 LDO，低电平保持输出 | 输出管理 | HW LDO 与外部看门狗 |
| MCU_CAN_STB | GPIO_output | [0 - 1] | / | CAN 收发器工作模式控制（PTC1）：高电平正常工作，低电平休眠 | 输出管理 | HW CAN 收发器 |
| MCU_CAN_EN | GPIO_output | [0 - 1] | / | CAN 收发器使能（PTB1）：高电平使能 | 输出管理 | HW CAN 收发器 |

Table: 输出管理功能输出 / Output management feature outputs

### 4.3.3 功能需求Feature Requirements

| 需求ID | HOD-SWRD-PHOENIX-OUT-00001 |
|---|---|
| 标题 | SWC 供电输出控制 |
| 描述 | 输出管理模块应根据 SWC 供电使能请求控制 C4（TS_VCC）：请求使能时 SWC Power Control 输出高电平，请求禁能时输出低电平；上电及复位后默认禁能。电源管理或故障管理的禁能请求优先于使能请求。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | OUT |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 输出管理 |
| 验证标准 | 上电及初始化期间测量 C4 为低电平；初始化完成且 B1=12 V 时 C4 有供电输出；B1 升至 18.4 V 保持 1.1 s 后 C4 关断；B1 恢复至 14 V 后 C4 恢复输出。 |
| 覆盖需求 | 系统需求：SYS-0001, SYS-0009, SYS-0014, SYS-0015, SYS-0016, SYS-0017<br>系统架构：FB01, FB06, SYS_EXT_12, SYS_INT_15 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-OUT-00002 |
|---|---|
| 标题 | 加热输出驱动 |
| 描述 | 输出管理模块应按加热请求驱动加热回路：加热使能时 A6（MAT LSD）低边导通（拉低），A3（HOD MAT）高边输出频率 5 Hz 的 PWM，占空比由加热模块给定；加热禁能时高边停止 PWM 输出、低边断开（A6 悬空），供感应采集使用。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | OUT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 输出管理 |
| 验证标准 | 示波器测量 A3/A6：加热使能时 A3 为 5 Hz PWM 且占空比与请求一致（误差 ±1%），A6 为低；禁能时 A3 无输出、A6 悬空。 |
| 覆盖需求 | 系统需求：SYS-0006, SYS-0007, SYS-0008<br>系统架构：FB01, FB05, SYS_EXT_01, SYS_EXT_02, SYS_INT_08, SYS_INT_09, SYS_INT_18 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-OUT-00003 |
|---|---|
| 标题 | 加热输出强制关断 |
| 描述 | 当存在加热禁能请求（过压故障、MAT 开路/短路/过流故障、加热过温或 NTC 开短路故障、加热关闭条件）时，输出管理模块应关断加热高边与低边输出，且加热禁能请求优先于加热请求；关断响应时间：加热禁能请求产生后 2 ms 内关断高边输出；低边过流发生时不等待故障确认，同样在 2 ms 内关断高边与低边输出。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | OUT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 输出管理 |
| 验证标准 | 加热进行中分别注入各禁能条件及 LSD_OC 低边过流信号，测量 A3 PWM 停止与 A6 断开的时刻，满足响应时间要求；禁能期间加热请求不生效。 |
| 覆盖需求 | 系统需求：SYS-0025, SYS-0035, SYS-0036, SYS-0037<br>系统架构：FB01, FB05, SYS_INT_08, SYS_INT_09, SYS_INT_18 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-OUT-00004 |
|---|---|
| 标题 | LDO 关断控制 |
| 描述 | 输出管理模块应在电源管理模块请求时将 5V_EN 置高电平以关断 LDO 输出；无请求时 5V_EN 保持低电平（LDO 保持输出）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | OUT |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 输出管理 |
| 验证标准 | 模拟 LDO 过压/欠压确认，测量 5V_EN 在确认后 150～200 ms 内变为高电平；正常时为低电平。 |
| 覆盖需求 | 系统需求：SYS-0032, SYS-0033<br>系统架构：FB01, FB02, SYS_INT_01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-OUT-00005 |
|---|---|
| 标题 | CAN 收发器模式控制 |
| 描述 | 输出管理模块应控制 CAN 收发器工作模式：初始化及正常通信时置为高速（正常）模式，网络管理进入总线休眠时置为待机模式。SIT1043 控制电平：正常模式 EN=高、STB=高；进入睡眠时 EN=高、STB=低，收发器关断 INH，LDO 停止输出，控制器下电。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | OUT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 输出管理 |
| 验证标准 | 上电后测量 EN、STB 均为高电平且能正常收发；总线休眠后测量 EN 为高、STB 为低，收发器进入睡眠并关断 LDO 输出；总线唤醒后控制器重新上电并恢复正常模式。 |
| 覆盖需求 | 系统需求：SYS-0001, SYS-0044<br>系统架构：FB01, FB03, SYS_INT_06 |
| 发布计划 | B样 |

## 4.4 功能离手检测Feature Hands Off Detection

### 4.4.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "离手检测" as M <<main>>
rectangle "输入管理" as I0
I0 --> M : 感应数据，温度
rectangle "通信" as I1
I1 --> M : HODFuncReq_CAN
rectangle "分时复用" as I2
I2 --> M : HOD 时间片
rectangle "故障管理" as I3
I3 --> M : HOD 故障状态
rectangle "MCU管理" as I4
I4 --> M : 初始化完成
rectangle "通信" as O0
M --> O0 : HODSts_CAN
@enduml
```

Figure: 离手检测功能关联 / Hands off detection feature context

![](srs_images/07_离手状态识别（SYS-0003）.png)

Figure: 离手状态识别状态图 / Hands off detection state diagram

### 4.4.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| HODFuncReq_CAN | CAN_signal | [0x0 - 0x3] | / | HOD 功能请求：0x0 Sleep Mode，0x1 Normal Mode，0x2 Unused，0x3 SNA | CAN 0x238 | 离手检测 |
| MAT 温度 | 内部接口 | [-50 - 205] | ℃ | MAT NTC 温度换算值（MCU_MAI_TM2） | 输入管理 | 离手检测 |
| PCB 温度 | 内部接口 | [-40 - 215] | ℃ | PCB 温度换算值（MCU_MAI_TM1），用于温度补偿 | 输入管理 | 离手检测 |
| 感应数据 | 内部接口 | [0 - 65535] | / | MAT 感应通道（A3 / A6）滤波后的原始值、基准值与增量值 | 输入管理 | 离手检测 |
| HOD 时间片标志 | 内部接口 | [0 - 1] | / | 1：处于 HOD 时间片，可进行离手判定；0：处于加热时间片，保持最近一次状态 | 分时复用 | 离手检测 |
| HOD 故障状态 | 内部接口 | [0 - 1] | / | 1 存在 HOD 功能故障（与 HODRespErr_CAN=0x1 对应） | 故障管理 | 离手检测 |
| 初始化完成标志 | 内部接口 | [0 - 1] | / | 1 初始化完成 | MCU管理 | 离手检测 |

Table: 离手检测功能输入 / Hands off detection feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| HODSts_CAN | CAN_signal | [0x0 - 0xF] | / | 离手状态：0x0 Hands Off，0x1 Energy Saving，0x2 Hands On，0x3 Hands Not Available，0x4 Hands On Error，0xF SNA | 离手检测 | CAN 0x237 |
| HODSts_Zone1 | CAN_signal | [0 - 3] | / | HOD 1 区状态：0x0 hands off，0x1 hands on | 离手检测 | CAN 0x7CC |

Table: 离手检测功能输出 / Hands off detection feature outputs

### 4.4.3 功能需求Feature Requirements

| 需求ID | HOD-SWRD-PHOENIX-HOD-00001 |
|---|---|
| 标题 | 初始化 2.5 s 空盘基准采集 |
| 描述 | 自初始化开始计时 2.5 s 内，HOD 模块应采集方向盘空盘基准值并保持 0x237 HODSts_CAN=0x0（Hands Off）；若该 2.5 s 内驾驶员持握方向盘后松开，2.5 s 后应正常反馈离手感应状态。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | ASIL B |
| 功能 | 离手检测 |
| 验证标准 | 上电后 2.5 s 内持握再松开，2.5 s 内 HODSts_CAN 始终为 0x0；2.5 s 后持握能正确输出 0x2。 |
| 覆盖需求 | 系统需求：SYS-0001, SYS-0003<br>系统架构：FB01, FB04 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HOD-00002 |
|---|---|
| 标题 | 初始化期间持续持握处理 |
| 描述 | 若从初始化开始驾驶员持握方向盘超过 2.5 s，HOD 模块应在持握期间保持 HODSts_CAN=0x0（Hands Off），直到驾驶员松开且方向盘保持空盘状态超过 100 ms 后，再恢复正常反馈离手感应状态。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | ASIL B |
| 功能 | 离手检测 |
| 验证标准 | 持握方向盘上电并保持 5 s，HODSts_CAN 保持 0x0；松开 100 ms 后恢复正常识别，再次持握输出 0x2。 |
| 覆盖需求 | 系统需求：SYS-0001<br>系统架构：FB01, FB04 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HOD-00003 |
|---|---|
| 标题 | Hands On 判定 |
| 描述 | 当 2.5 s 初始化计时结束、收到 0x238 HODFuncReq_CAN=0x1（Normal Mode）且 HOD 功能无故障时，若处理后的电容变化量 ≥ Hands On 阈值（对应三指握持的电容变化量），HOD 模块应置 HODSts_CAN=0x2（Hands On）。阈值默认 50（电容差值计数），最终以标定结果为准；判定条件应持续 20 ms。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | ASIL B |
| 功能 | 离手检测 |
| 验证标准 | Normal Mode 下按标定手势表执行三指及以上握持，HODSts_CAN 输出 0x2；单指触碰不输出 0x2。 |
| 覆盖需求 | 系统需求：SYS-0003, SYS-0004<br>系统架构：FB01, FB04 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HOD-00004 |
|---|---|
| 标题 | Hands Off 判定（迟滞） |
| 描述 | 在 Normal Mode 且 HOD 功能无故障时，若处理后的电容变化量 < Hands On 阈值 − 迟滞范围，HOD 模块应置 HODSts_CAN=0x0（Hands Off）；电容变化量处于迟滞区间内时保持上一状态。迟滞范围默认 10（即 Hands Off 门限 40），最终以标定结果为准；判定条件应持续 20 ms。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 离手检测 |
| 验证标准 | 以可调电容负载或注入方式使电容变化量在阈值附近往返扫描，验证上升沿 ≥阈值切换为 0x2，下降沿 <阈值−迟滞切换为 0x0，迟滞区间内状态不抖动。 |
| 覆盖需求 | 系统需求：SYS-0003<br>系统架构：FB01, FB04 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HOD-00005 |
|---|---|
| 标题 | Sleep Mode 与 Normal Mode 切换 |
| 描述 | 初始化完成且 HOD 功能无故障时：收到 0x238 HODFuncReq_CAN=0x0（Sleep Mode）时，HOD 模块应置 HODSts_CAN=0x0（Hands Off），并保持对检测通道的数据采集；收到 HODFuncReq_CAN=0x1（Normal Mode）时，按 Hands On/Off 判定结果设置 HODSts_CAN。Sleep Mode 下收到加热请求时仍按分时复用方式加热。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 离手检测 |
| 验证标准 | 持握方向盘时切换 HODFuncReq_CAN 0x1→0x0→0x1，HODSts_CAN 依次为 0x2→0x0→0x2；Sleep Mode 期间感应采集持续进行。 |
| 覆盖需求 | 系统需求：SYS-0004<br>系统架构：FB01, FB03, FB04 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HOD-00006 |
|---|---|
| 标题 | HODFuncReq_CAN 无效值与未接收处理 |
| 描述 | 收到 HODFuncReq_CAN=0x2（Unused）或 0x3（SNA），或上电后尚未收到 0x238 报文时，HOD 模块应置 HODSts_CAN=0x0（Hands Off）；HODRespErr_CAN=0x1 时按 HOD 故障输出 0x3（Hands Not Available），后者优先。0x238 报文超时按同样策略处理。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 离手检测 |
| 验证标准 | Normal 握持状态下分别发送 HODFuncReq_CAN=0x0、0x2、0x3 及停发 0x238，HODSts_CAN 均输出 0x0；同时存在 HOD 故障（HODRespErr_CAN=0x1）时输出 0x3。 |
| 覆盖需求 | 系统需求：SYS-0004<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HOD-00007 |
|---|---|
| 标题 | HOD 功能故障时停止识别输出 |
| 描述 | 当存在 HOD 功能故障（HOD EEPROM、ROM、看门狗、CPU、感应、电源欠压、电源过压、HOD 参数配置、通信、加热、SWC 左模块/供电、SWC 右模块/供电故障之一）时，HOD 模块应停止按离手识别结果输出，HODSts_CAN 按故障管理模块对应需求给定的值输出；故障恢复后恢复正常识别。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 离手检测 |
| 验证标准 | 逐项注入上述故障，检查 HODSts_CAN 不再随握持变化并按故障管理需求输出；故障恢复后识别恢复。 |
| 覆盖需求 | 系统需求：SYS-0003, SYS-0004<br>系统架构：FB01, FB03, FB04 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HOD-00008 |
|---|---|
| 标题 | 标定手势识别性能 |
| 描述 | HOD 识别结果应满足标定手势要求：No.0 空盘、No.1/No.2 单指（7:00 内侧/外侧）必须识别为 Hands Off（优先级 1）；No.3～No.6 二指/三指为 Hands On（灰区，优先级 3）；No.7～No.13（四指、单手 1:00/3:00、单手+触碰车架、双手、最大接触）应识别为 Hands On。干手条件下 HOD 应正确识别三指及以上握持方向盘的状态。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | ASIL B |
| 功能 | 离手检测 |
| 验证标准 | 按标定手势表逐项测试（每项重复次数按 HOD 标定测试规范执行），优先级 1 项目 100% 符合期望结果。 |
| 覆盖需求 | 系统需求：SYS-0056<br>系统架构：FB01, FB04 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HOD-00009 |
|---|---|
| 标题 | 湿手与手套识别性能 |
| 描述 | HOD 在干手、湿手、戴手套时均应满足识别要求：湿手识别性能与干手相同；PE 手套（0.008～0.045 mm）、橡胶手套（0.08～2 mm）、皮手套（1.2～1.4 mm）与无手套性能要求相同；棉手套（2～3 mm）五指及以上握持场景可准确检测。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | ASIL B |
| 功能 | 离手检测 |
| 验证标准 | 分别在湿手及四类手套条件下执行标定手势测试，结果满足上述要求。 |
| 覆盖需求 | 系统需求：SYS-0057<br>系统架构：FB01, FB04 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HOD-00010 |
|---|---|
| 标题 | 加热场景温度补偿 |
| 描述 | HOD 模块应基于 MAT 温度对感应数据进行温度补偿，保证加热与非加热场景下识别结果一致，且在 85 ℃ 环境温度下空盘不得误报 Hands On。补偿以 PCB 温度与 MAT 温度为输入修正空盘基准，单次补偿量与补偿变化率均限幅；补偿参数作为软件常量随应用程序发布，最终值以标定结果为准。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HOD |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | ASIL B |
| 功能 | 离手检测 |
| 验证标准 | 在 -40/23/85 ℃ 环境及加热工况下重复标定手势测试，结果一致；85 ℃ 空盘连续监测期间 HODSts_CAN 不出现 0x2。 |
| 覆盖需求 | 系统需求：SYS-0058<br>系统架构：FB01, FB04 |
| 发布计划 | B样 |

## 4.5 功能方向盘加热Feature Steering Wheel Heating

### 4.5.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "方向盘加热" as M <<main>>
rectangle "通信" as I0
I0 --> M : StrWhlHeatCmd，StrWhlHeatPctSet
rectangle "输入管理" as I1
I1 --> M : 供电电压，MAT 温度
rectangle "故障管理" as I2
I2 --> M : 加热故障
rectangle "分时复用" as O0
M --> O0 : 加热请求，占空比
rectangle "通信" as O1
M --> O1 : 加热状态，MAT 温度
@enduml
```

Figure: 方向盘加热功能关联 / Steering wheel heating feature context

### 4.5.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| StrWhlHeatCmd | CAN_signal | [0 - 1] | / | 加热请求：0x0 Heat OFF，0x1 Heat ON | CAN 0x238 | 方向盘加热 |
| StrWhlHeatPctSet | CAN_signal | [0 - 127] | % | 加热百分比设定，0x7F 无效，有效加热范围 10～100 | CAN 0x238 | 方向盘加热 |
| 供电电压 | 内部接口 | [0.0 - 40.0] | V | B1 供电电压换算值（MCU_POWER_AD） | 输入管理 | 方向盘加热 |
| MAT 温度 | 内部接口 | [-50 - 205] | ℃ | MAT NTC 温度换算值（MCU_MAI_TM2） | 输入管理 | 方向盘加热 |
| 加热故障状态 | 内部接口 | [0 - 1] | / | 1 存在加热模块故障 | 故障管理 | 方向盘加热 |
| 初始化完成标志 | 内部接口 | [0 - 1] | / | 1 初始化完成 | MCU管理 | 方向盘加热 |

Table: 方向盘加热功能输入 / Steering wheel heating feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| StrWhlHeatSts | CAN_signal | [0 - 1] | / | 加热状态：0x0 Heat OFF，0x1 Heat ON | 方向盘加热 | CAN 0x237 |
| StrWhlHeatPctSts | CAN_signal | [0 - 127] | % | 实际响应的加热百分比 | 方向盘加热 | CAN 0x237 |
| StrWhlTempInfo | CAN_signal | [-50 - 205] | ℃ | MAT 温度，偏移 -50 | 方向盘加热 | CAN 0x237 |
| 加热请求 | 内部接口 | [0 - 1] | / | 1 开启加热，0 关闭加热 | 方向盘加热 | 分时复用 |
| 加热占空比 | 内部接口 | [0 - 100] | % | 按 StrWhlHeatPctSet 确定的加热占空比 | 方向盘加热 | 分时复用 |

Table: 方向盘加热功能输出 / Steering wheel heating feature outputs

### 4.5.3 功能需求Feature Requirements

| 需求ID | HOD-SWRD-PHOENIX-HEAT-00001 |
|---|---|
| 标题 | MAT 温度上报 |
| 描述 | 初始化完成后，HEAT 模块应周期通过 0x237 StrWhlTempInfo 上报 MAT NTC 温度（-50～205 ℃，分辨率 1 ℃，偏移 -50）；MAT NTC 开路或短路故障期间输出无效值。无效值编码为 0x7F。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 方向盘加热 |
| 验证标准 | 改变 MAT 温度，0x237 StrWhlTempInfo 跟随变化且误差 ≤±1 ℃；NTC 开路、短路时 StrWhlTempInfo 输出 0x7F。 |
| 覆盖需求 | 系统需求：SYS-0005, SYS-0034, SYS-0037<br>系统架构：FB01, FB03, SYS_EXT_03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HEAT-00002 |
|---|---|
| 标题 | 加热开启条件 |
| 描述 | HEAT 模块应在同时满足以下条件时开启加热：①初始化完成；②加热模块无故障；③收到 0x238 StrWhlHeatCmd=0x1（Heat ON）且 StrWhlHeatPctSet=X（10≤X≤100）；④无加热过温故障（或过温故障已恢复）；⑤连续 200 ms 检测到 B1 供电电压处于 [11 V, 16 V]。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 方向盘加热 |
| 验证标准 | 逐一使上述条件不满足，验证加热不开启；全部满足时开启加热，StrWhlHeatSts=0x1。 |
| 覆盖需求 | 系统需求：SYS-0007, SYS-0008<br>系统架构：FB01, FB05 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HEAT-00007 |
|---|---|
| 标题 | 过温恢复后重新加热 |
| 描述 | 加热过温故障清除后，HEAT 模块应分三步处理：①故障清除：以 HOD-SWRD-PHOENIX-DIAG-00018 的清除结果为准；②允许重启：满足重启触发条件后才允许重新加热，否则即使 0x238 保持原加热请求也保持加热关闭、StrWhlHeatSts=0x0；③实际加热：允许重启后，按 HOD-SWRD-PHOENIX-HEAT-00002 的加热开启条件开始加热。重启触发条件：连续 200 ms MAT 温度 <35 ℃ 且 A2 电压处于 [0.38 V, 4.87 V)，并收到有效的 0x238 加热请求。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 方向盘加热 |
| 验证标准 | 过温清除前发送任何加热请求均不加热；MAT 温度降至 34 ℃ 保持 200 ms 且加热请求有效时恢复加热；36 ℃ 时不恢复；StrWhlHeatCmd=0x0 或 StrWhlHeatPctSet 无效时不加热。 |
| 覆盖需求 | 系统需求：SYS-0007, SYS-0038<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HEAT-00003 |
|---|---|
| 标题 | 加热状态反馈 |
| 描述 | 加热开启后，HEAT 模块应通过 0x237 StrWhlHeatPctSts 反馈实际响应的加热请求百分比，通过 StrWhlHeatSts 反馈实际加热状态（0x1 Heat ON）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 方向盘加热 |
| 验证标准 | 发送 StrWhlHeatPctSet=10/50/100，0x237 StrWhlHeatPctSts 与请求一致，StrWhlHeatSts=0x1。 |
| 覆盖需求 | 系统需求：SYS-0007<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HEAT-00004 |
|---|---|
| 标题 | 加热输出占空比 |
| 描述 | 加热时间片内，HEAT 模块应请求 A3 输出频率 5 Hz 的 PWM（A6 拉低）。占空比与 StrWhlHeatPctSet 的关系：每个 200 ms 周期内的导通时间 = 150 ms × StrWhlHeatPctSet / 100，10%/50%/100% 请求分别导通 15 ms/75 ms/150 ms；周期内收到新请求时按 HOD-SWRD-PHOENIX-TDM-00002、HOD-SWRD-PHOENIX-TDM-00003 处理。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 方向盘加热 |
| 验证标准 | 示波器测量 A3 输出周期 200 ms（±1 ms）；分别发送 10%、50%、100% 请求，每周期导通时间分别为 15 ms、75 ms、150 ms（±1 ms）；周期中途改变请求时符合 TDM-00002、TDM-00003。 |
| 覆盖需求 | 系统需求：SYS-0007, SYS-0008<br>系统架构：FB01, FB05, SYS_INT_08 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HEAT-00008 |
|---|---|
| 标题 | 加热档位 |
| 描述 | 方向盘加热功能应支持 2 档加热：两个档位由请求方以不同的 StrWhlHeatPctSet（10～100%）给出，软件对每一档按收到的百分比执行加热并反馈。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 方向盘加热 |
| 验证标准 | 按两个不同百分比发送两档请求，加热输出与 StrWhlHeatPctSts 分别与请求一致。 |
| 覆盖需求 | 系统需求：NA（系统需求未包含，源自干系人需求 TMP-STK-SOR-5.11-06）<br>系统架构：FB01, FB03, FB05 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HEAT-00009 |
|---|---|
| 标题 | 加热性能支持 |
| 描述 | 加热控制策略应支持方向盘加热性能目标：14.5 V 供电、环境 -18 ℃ 时，方向盘表面升至 5 ℃ 的时间 <5 min、升至 22 ℃ 的时间 <15 min；5 个测点温度均匀性 ±2 ℃。性能目标通过台架与整车试验验证。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | QM |
| 功能 | 方向盘加热 |
| 验证标准 | 按 NIO-TR.16.001 4.7 加热升温试验执行，测量升温时间与均匀性满足目标。 |
| 覆盖需求 | 系统需求：NA（系统需求未包含，源自干系人需求 TMP-STK-SOR-5.11-07、TMP-STK-SOR-5.11-08、TMP-STK-SOR-5.11-09）<br>系统架构：FB01, FB05 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HEAT-00005 |
|---|---|
| 标题 | 加热关闭 |
| 描述 | 加热模块无故障时，满足以下任一条件，HEAT 模块应退出加热：①收到 0x238 StrWhlHeatCmd=0x0（Heat OFF），或 StrWhlHeatPctSet 处于 0x0～0x9 或 0x65～0x7F；②连续 200 ms 检测到 B1 供电电压 ≤10.5 V。退出时置 StrWhlHeatSts=0x0、StrWhlHeatPctSts=0x0，并关断加热输出；重新加热须满足 HOD-SWRD-PHOENIX-HEAT-00002 的全部条件。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 方向盘加热 |
| 验证标准 | 加热中分别发送 Heat OFF、PctSet=5、PctSet=101 及将 B1 降至 10.1 V 保持 200 ms，加热均关闭且 0x237 信号置 0；B1 为 10.9 V 保持 200 ms 时加热不关闭。 |
| 覆盖需求 | 系统需求：SYS-0006<br>系统架构：FB01, FB05 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-HEAT-00006 |
|---|---|
| 标题 | 加热关闭后恢复连续离手检测 |
| 描述 | 加热关闭后，A6 应停止输出（悬空），A3 用于采集方向盘检测数据，HOD 功能按离手检测需求连续执行，不再进行分时复用。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | HEAT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 方向盘加热 |
| 验证标准 | 加热关闭后持握/松开方向盘，HODSts_CAN 实时响应且不再出现 150 ms 加热时间片。 |
| 覆盖需求 | 系统需求：SYS-0006, SYS-0008<br>系统架构：FB01, FB05 |
| 发布计划 | B样 |

## 4.6 功能分时复用Feature Time Division Multiplexing

### 4.6.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "分时复用" as M <<main>>
rectangle "方向盘加热" as I0
I0 --> M : 加热请求，占空比
rectangle "输出管理" as O0
M --> O0 : 加热时间片：加热输出
rectangle "输入管理" as O1
M --> O1 : HOD 时间片：感应采集
rectangle "离手检测" as O2
M --> O2 : HOD 时间片
rectangle "通信" as O3
M --> O3 : HODSts_CAN
@enduml
```

Figure: 分时复用功能关联 / Time division multiplexing feature context

![](srs_images/09_方向盘HOD和加热分时复用（SYS-0008）.png)

Figure: HOD 与加热分时复用状态图 / HOD and heating time division state diagram

### 4.6.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| StrWhlHeatCmd | CAN_signal | [0 - 1] | / | 加热请求：0x0 Heat OFF，0x1 Heat ON | CAN 0x238 | 分时复用 |
| StrWhlHeatPctSet | CAN_signal | [0 - 127] | % | 加热百分比设定，0x7F 无效，有效加热范围 10～100 | CAN 0x238 | 分时复用 |
| 加热请求 | 内部接口 | [0 - 1] | / | 1 开启加热，0 关闭加热 | 方向盘加热 | 分时复用 |
| 加热占空比 | 内部接口 | [0 - 100] | % | 按 StrWhlHeatPctSet 确定的加热占空比 | 方向盘加热 | 分时复用 |
| 初始化完成标志 | 内部接口 | [0 - 1] | / | 1 初始化完成 | MCU管理 | 分时复用 |

Table: 分时复用功能输入 / Time division multiplexing feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| HODSts_CAN | CAN_signal | [0x0 - 0xF] | / | 离手状态：0x0 Hands Off，0x1 Energy Saving，0x2 Hands On，0x3 Hands Not Available，0x4 Hands On Error，0xF SNA | 分时复用 | CAN 0x237 |
| 感应采集启动请求 | 内部接口 | [0 - 1] | / | HOD 时间片内、加热输出关断后置 1，启动 MAT 感应采集 | 分时复用 | 输入管理 |
| 加热输出请求 | 内部接口 | [0 - 100] | % | 加热时间片内的占空比（MCU_HS_PWM、MCU_LS_PWM），HOD 时间片内为 0 | 分时复用 | 输出管理 |
| 感应 / 加热电源切换请求 | 内部接口 | [0 - 1] | / | 按时间片切换离手检测 5 V 与加热 12 V 电源（MCU_FAN_5V_OUT、MCU_FAN_12V_OUT、MCU_Smart_IO） | 分时复用 | 输出管理 |
| HOD 时间片标志 | 内部接口 | [0 - 1] | / | 1：处于 HOD 时间片，可进行离手判定；0：处于加热时间片，保持最近一次状态 | 分时复用 | 离手检测 |

Table: 分时复用功能输出 / Time division multiplexing feature outputs

### 4.6.3 功能需求Feature Requirements

加热开启即进入分时复用，进入条件见 HOD-SWRD-PHOENIX-HEAT-00002 与 HOD-SWRD-PHOENIX-HEAT-00007；加热关闭即退出，退出条件见 HOD-SWRD-PHOENIX-HEAT-00005 及 4.9 节的加热故障处理。

| 需求ID | HOD-SWRD-PHOENIX-TDM-00001 |
|---|---|
| 标题 | 分时复用周期 |
| 描述 | 初始化完成、加热模块无故障且满足加热开启条件时，TDM 模块应以 200 ms 为周期执行分时复用：每周期加热时间片 150 ms（75%），HOD 时间片 50 ms（25%）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | TDM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 分时复用 |
| 验证标准 | 示波器观测 A3/A6 波形周期 200 ms±1 ms，加热片 150 ms±1 ms，HOD 片 50 ms±1 ms。 |
| 覆盖需求 | 系统需求：SYS-0008<br>系统架构：FB01, FB05 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-TDM-00005 |
|---|---|
| 标题 | 加热与感应互斥 |
| 描述 | TDM 模块应保证加热输出与感应采集互斥：进入 HOD 时间片时先关断加热高边与低边输出，再启动感应采集；加热时间片内的感应数据不得用于离手判定。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | TDM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 分时复用 |
| 验证标准 | 示波器同步观测加热控制信号与感应采集时序，任何时刻二者不重叠。 |
| 覆盖需求 | 系统需求：SYS-0008<br>系统架构：FB01, FB05, SYS_INT_08, SYS_INT_09, SYS_INT_18 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-TDM-00004 |
|---|---|
| 标题 | 分时复用期间离手状态输出 |
| 描述 | 分时复用加热时间片内，HODSts_CAN 应保持最近一次检测到的状态值；HOD 时间片内，HODSts_CAN 按 Hands On/Off 判定与模式切换需求设置。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | TDM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 分时复用 |
| 验证标准 | 加热中持握/松开方向盘，HODSts_CAN 仅在 HOD 时间片内更新，加热片内保持。 |
| 覆盖需求 | 系统需求：SYS-0008<br>系统架构：FB01, FB04 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-TDM-00002 |
|---|---|
| 标题 | 加热时间片内新请求处理 |
| 描述 | 加热时间片内收到新的加热请求 Y（10≤Y≤100 且 Y≠X）时，TDM 模块应按新请求设置新的占空比继续加热；若本周期加热总时间已达 150 ms，则执行 HOD 时间片，待下一周期执行新的加热请求，直到满足加热关闭条件。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | TDM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 分时复用 |
| 验证标准 | 加热片内不同时刻发送新请求，检查占空比切换时机与本周期剩余时间关系正确。 |
| 覆盖需求 | 系统需求：SYS-0008<br>系统架构：FB01, FB05 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-TDM-00003 |
|---|---|
| 标题 | HOD 时间片内请求延后响应 |
| 描述 | HOD 时间片内收到新的加热请求时，TDM 模块应等待 HOD 时间片（50 ms）结束后再响应该请求。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | TDM |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 分时复用 |
| 验证标准 | 在 HOD 时间片内发送新加热请求，检查加热输出在 HOD 片结束前不变化。 |
| 覆盖需求 | 系统需求：SYS-0008<br>系统架构：FB01, FB05 |
| 发布计划 | B样 |

## 4.7 功能SWC开关Feature SWC Switch

### 4.7.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "SWC开关" as M <<main>>
rectangle "左 / 右 SWC 模块" as I0
I0 --> M : UART 0x11 / 0x21 / 0x1A / 0x2A
rectangle "输入管理" as I1
I1 --> M : C1 电压
rectangle "通信" as I2
I2 --> M : BackLiDutyCycCmd
rectangle "故障管理" as I3
I3 --> M : SWC 故障
rectangle "通信" as O0
M --> O0 : CAN 0x29F / 0x04D
rectangle "左 / 右 SWC 模块 " as O1
M --> O1 : UART 0x10 / 0x20 / 0x1E / 0x2E
rectangle "输出管理" as O2
M --> O2 : SWC 供电请求
@enduml
```

Figure: SWC开关功能关联 / SWC switch feature context

![](srs_images/11_左开关状态识别（SYS-0010）.png)

Figure: 左开关状态识别状态图 / Left switch recognition state diagram

### 4.7.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| SWCLe_UpPushSwtSts | UART_signal | [0 - 3] | / | 左开关上键状态：0 Not pressed，1 Pressed，2 Reserved，3 Stuck | UART 0x11 | SWC开关 |
| SWCLe_LePushSwtSts | UART_signal | [0 - 3] | / | 左开关左键状态：0 Not pressed，1 Pressed，2 Reserved，3 Stuck | UART 0x11 | SWC开关 |
| SWCLe_DwnPushSwtSts | UART_signal | [0 - 3] | / | 左开关下键状态：0 Not pressed，1 Pressed，2 Reserved，3 Stuck | UART 0x11 | SWC开关 |
| SWCLe_RiPushSwtSts | UART_signal | [0 - 3] | / | 左开关右键状态：0 Not pressed，1 Pressed，2 Reserved，3 Stuck | UART 0x11 | SWC开关 |
| SWCLe_CentPushSwtSts | UART_signal | [0 - 3] | / | 左开关中央键状态：0 Not pressed，1 Pressed，2 Invalid，3 Stuck | UART 0x11 | SWC开关 |
| SWCLe_CentPushSwtSts_1 | UART_signal | [0 - 3] | / | 左开关中央键 1 状态：0 Not pressed，1 Pressed，2 Invalid，3 Stuck | UART 0x11 | SWC开关 |
| SWCLe_BarTopPressed | UART_signal | [0 - 3] | / | 左开关右上键状态：0 Not pressed，1 Pressed，2 Invalid，3 Stuck | UART 0x11 | SWC开关 |
| SWCLe_BarBtmPressed | UART_signal | [0 - 3] | / | 左开关右下键状态：0 Not pressed，1 Pressed，2 Invalid，3 Stuck | UART 0x11 | SWC开关 |
| SWCLe_ADPhySts | UART_signal | [0 - 3] | / | 左开关物理按键状态：0 Not pressed，1 Pressed，2 Abnormal，3 Stuck | UART 0x11 | SWC开关 |
| SWCLe_MaxTriSw | UART_signal | [0 - 15] | / | 左开关触摸信号量最大按键 | UART 0x11 | SWC开关 |
| SWCLe_InitUpdtThrdFlag | UART_signal | [0 - 1] | / | 左开关触摸阈值初始化标志：0 normal，1 Abnormal | UART 0x11 | SWC开关 |
| SWCRI_UpPushSwtSts | UART_signal | [0 - 3] | / | 右开关上键状态：0 Not pressed，1 Pressed，2 Reserved，3 Stuck | UART 0x21 | SWC开关 |
| SWCRI_LePushSwtSts | UART_signal | [0 - 3] | / | 右开关左键状态：0 Not pressed，1 Pressed，2 Reserved，3 Stuck | UART 0x21 | SWC开关 |
| SWCRI_DwnPushSwtSts | UART_signal | [0 - 3] | / | 右开关下键状态：0 Not pressed，1 Pressed，2 Reserved，3 Stuck | UART 0x21 | SWC开关 |
| SWCRI_RiPushSwtSts | UART_signal | [0 - 3] | / | 右开关右键状态：0 Not pressed，1 Pressed，2 Reserved，3 Stuck | UART 0x21 | SWC开关 |
| SWCRI_CentPushSwtSts | UART_signal | [0 - 3] | / | 右开关中央键状态：0 Not pressed，1 Pressed，2 Reserved，3 Stuck | UART 0x21 | SWC开关 |
| SWCRI_BarTopPressed | UART_signal | [0 - 3] | / | 右开关左上键状态（2 可表示 Invalid）：0 Not pressed，1 Pressed，2 Reserved，3 Stuck | UART 0x21 | SWC开关 |
| SWCRI_BarBtmPressed | UART_signal | [0 - 3] | / | 右开关左下键状态：0 Not pressed，1 Pressed，2 Reserved，3 Stuck | UART 0x21 | SWC开关 |
| SWCRI_ADPhySts | UART_signal | [0 - 3] | / | 右开关物理按键状态：0 Not pressed，1 Pressed，2 Abnormal，3 Stuck | UART 0x21 | SWC开关 |
| SWCRi_InitUpdtThrdFlag | UART_signal | [0 - 1] | / | 右开关触摸阈值初始化标志：0 normal，1 Abnormal | UART 0x21 | SWC开关 |
| SWC_SwVersM，SWC_SwVersS | UART_signal | [0 - 255] | / | 左 / 右 SWC 软件主版本号与子版本号 | UART 0x1A / 0x2A | SWC开关 |
| BackLiDutyCycCmd | CAN_signal | [0 - 100] | % | 背光占空比请求，0x7F 无效 | CAN 0x173 | SWC开关 |
| C1 电压 | 内部接口 | [0.0 - 5.0] | V | SWC 物理按键电压与区间判定结果（MCU_KEY_AD）：按键闭合 1.8～2.4 V，断开 3.3～3.9 V，对地短路 0.8～1.4 V，对电源短路 / 开路 4.7～5.3 V | 输入管理 | SWC开关 |
| SWC 故障状态 | 内部接口 | [0 - 1] | / | 1 存在左 / 右开关故障 | 故障管理 | SWC开关 |
| 初始化完成标志 | 内部接口 | [0 - 1] | / | 1 初始化完成 | MCU管理 | SWC开关 |

Table: SWC开关功能输入 / SWC switch feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| SWCLe_UpPushSwtSts | CAN_signal | [0 - 3] | / | 左开关上键：0x0 Not pressed，0x1 Pressed，0x3 Invalid | SWC开关 | CAN 0x29F |
| SWCLe_LePushSwtSts | CAN_signal | [0 - 3] | / | 左开关左键：0x0 Not pressed，0x1 Pressed，0x3 Invalid | SWC开关 | CAN 0x29F |
| SWCLe_DwnPushSwtSts | CAN_signal | [0 - 3] | / | 左开关下键：0x0 Not pressed，0x1 Pressed，0x3 Invalid | SWC开关 | CAN 0x29F |
| SWCLe_RiPushSwtSts | CAN_signal | [0 - 3] | / | 左开关右键：0x0 Not pressed，0x1 Pressed，0x3 Invalid | SWC开关 | CAN 0x29F |
| SWCLe_CentPushSwtSts | CAN_signal | [0 - 3] | / | 左开关中央键：0x0 Not pressed，0x1 Pressed，0x3 Invalid | SWC开关 | CAN 0x29F |
| SWCRi_UpPushSwtSts | CAN_signal | [0 - 3] | / | 右开关上键：0x0 Not pressed，0x1 Pressed，0x3 Invalid | SWC开关 | CAN 0x29F |
| SWCRi_LePushSwtSts | CAN_signal | [0 - 3] | / | 右开关左键：0x0 Not pressed，0x1 Pressed，0x3 Invalid | SWC开关 | CAN 0x29F |
| SWCRi_DwnPushSwtSts | CAN_signal | [0 - 3] | / | 右开关下键：0x0 Not pressed，0x1 Pressed，0x3 Invalid | SWC开关 | CAN 0x29F |
| SWCRi_RiPushSwtSts | CAN_signal | [0 - 3] | / | 右开关右键：0x0 Not pressed，0x1 Pressed，0x3 Invalid | SWC开关 | CAN 0x29F |
| SWCRi_CentPushSwtSts | CAN_signal | [0 - 3] | / | 右开关中央键：0x0 Not pressed，0x1 Pressed，0x3 Invalid | SWC开关 | CAN 0x29F |
| SWCLe_BarTopPressed | CAN_signal | [0 - 1] | / | 左开关右上键：0x1 Pressed | SWC开关 | CAN 0x04D |
| SWCLe_BarBtmPressed | CAN_signal | [0 - 1] | / | 左开关右下键：0x1 Pressed | SWC开关 | CAN 0x04D |
| SWCRi_BarTopPressed | CAN_signal | [0 - 1] | / | 右开关左上键：0x1 Pressed | SWC开关 | CAN 0x04D |
| SWCRi_BarBtmPressed | CAN_signal | [0 - 1] | / | 右开关左下键：0x1 Pressed | SWC开关 | CAN 0x04D |
| SWCLeSts | CAN_signal | [0 - 1] | / | 左开关有效性：0x0 valid，0x1 invalid | SWC开关 | CAN 0x04D |
| SWCRiSts | CAN_signal | [0 - 1] | / | 右开关有效性：0x0 valid，0x1 invalid | SWC开关 | CAN 0x04D |
| BackLiDutyCycCmd | UART_signal | [0 - 100] | % | SWC 背光占空比 | SWC开关 | UART 0x10 / 0x20 |
| Left / Up / CenPad1 / CenPad2 / Down / BarTop / Right / BarBtm_threshold | UART_signal | [0 - 255] | / | 左开关按键阈值 | SWC开关 | UART 0x1E |
| Right / Up / CenPad1 / Down / BarTop / Left / BarBtm_threshold | UART_signal | [0 - 255] | / | 右开关按键阈值 | SWC开关 | UART 0x2E |
| SWCPower_ShortGNDErr | CAN_signal | [0 - 1] | / | SWC 供电对地短路标志：0x1 Error | SWC开关 | CAN 0x7CC |
| SWC 供电请求 | 内部接口 | [0 - 1] | / | 1 请求 C4 向 SWC 供电（MCU_SBC_OUT） | SWC开关 | 输出管理 |

Table: SWC开关功能输出 / SWC switch feature outputs

### 4.7.3 功能需求Feature Requirements

| 报文 | Left | Up | CenPad1 | CenPad2 | Down | BarTop | Right | BarBtm |
|---|---|---|---|---|---|---|---|---|
| 0x1E（左） | 39 | 51 | 45 | 60 | 40 | 51 | 54 | 52 |
| 0x2E（右） | 54 | 51 | 87 | — | 40 | 51 | 39 | 52 |

Table: 按键阈值表 / Switch threshold

左开关组合按键规则的前提：C1 连续 40 ms 为 2.1±0.3 V。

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

Table: 左开关组合按键规则 / Left switch combination rules

右开关组合按键规则的前提：UART 0x21 SWCRI_ADPhySts=0x1（Pressed）。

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

Table: 右开关组合按键规则 / Right switch combination rules

| 需求ID | HOD-SWRD-PHOENIX-SWC-00001 |
|---|---|
| 标题 | SWC 模块供电使能 |
| 描述 | 控制器上电且休眠唤醒后，在初始化完成且 B1 供电电压无故障时，SWC 模块应请求使能 C4 向 SWC 模块提供电源电压（9～16 V），并置 0x7CC SWCPower_ShortGNDErr=0x0（No error）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | SWC 开关 |
| 验证标准 | 初始化完成后测量 C4 输出电压与 B1 一致（9～16 V），0x7CC SWCPower_ShortGNDErr=0x0；B1 故障期间 C4 不使能。 |
| 覆盖需求 | 系统需求：SYS-0009<br>系统架构：FB01, FB06, SYS_EXT_12, SYS_INT_15 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SWC-00002 |
|---|---|
| 标题 | SWC 版本查询 |
| 描述 | HOD 功能无故障且初始化完成后，SWC 模块应向左、右 SWC 各发送 3 帧 UART 0x1A、0x2A 帧头以读取 SWC 软件版本，并判断应答中的版本信息：报文为 31 30 xx … FE 时判定为 V1.0，否则判定为非 V1.0。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | SWC 开关 |
| 验证标准 | UART 抓包确认初始化后发送 3 帧 0x1A、0x2A 帧头；分别模拟 V1.0 与非 V1.0 应答，判定结果正确。 |
| 覆盖需求 | 系统需求：SYS-0002<br>系统架构：FB01, FB06, SYS_INT_14 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SWC-00003 |
|---|---|
| 标题 | SWC 按键阈值写入 |
| 描述 | 版本判定为非 V1.0 时，SWC 模块应先发送 3 帧 0x1E（左开关）与 0x2E（右开关）阈值报文（阈值见 4.7.3 按键阈值表，帧格式 [ID][8 字节阈值][校验][FE]），之后开始周期发送 0x11、0x21 帧头；版本为 V1.0 时直接开始周期发送 0x11、0x21 帧头。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | SWC 开关 |
| 验证标准 | 模拟非 V1.0 应答，抓包确认 3 帧 0x1E/0x2E 数据与阈值表一致、随后进入 0x11/0x21 周期调度；V1.0 时不发送 0x1E/0x2E。 |
| 覆盖需求 | 系统需求：SYS-0002<br>系统架构：FB01, FB06, SYS_INT_14 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SWC-00004 |
|---|---|
| 标题 | 阈值写入失败重试 |
| 描述 | 若应答的 0x11、0x21 报文最后一字节（SWCLe_InitUpdtThrdFlag / SWCRi_InitUpdtThrdFlag）为 1（Abnormal），SWC 模块应重复执行阈值写入；累计 3 次均未成功后不再发送 0x1E、0x2E，正常周期调度 0x11、0x21 帧头。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | SWC 开关 |
| 验证标准 | 模拟 InitUpdtThrdFlag 持续为 1，确认阈值写入重复 3 次后停止；在第 2 次后置 0，确认不再重试。 |
| 覆盖需求 | 系统需求：SYS-0002<br>系统架构：FB01, FB06 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SWC-00005 |
|---|---|
| 标题 | 左开关有效性输出 |
| 描述 | 初始化完成且 SWC 左开关无故障时，SWC 模块应置 0x04D SWCLeSts=0x0（valid）；C1 采样电压处于 2.1～3.63 V（±0.3 V，即物理按键闭合或断开）时为 valid；SWC 供电短路故障时置 SWCLeSts=0x1（invalid）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | SWC 开关 |
| 验证标准 | 正常工况 SWCLeSts=0x0；C4 对地短路时 SWCLeSts=0x1。 |
| 覆盖需求 | 系统需求：SYS-0010, SYS-0040<br>系统架构：FB01, FB06 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SWC-00006 |
|---|---|
| 标题 | 左开关单按键识别 |
| 描述 | 初始化完成且左开关无故障时，对 UART 0x11 的 SWCLe_UpPushSwtSts、SWCLe_LePushSwtSts、SWCLe_DwnPushSwtSts、SWCLe_RiPushSwtSts（→0x29F 同名信号）、SWCLe_BarBtmPressed、SWCLe_BarTopPressed（→0x04D 同名信号）：当 C1 连续 40 ms 为 2.1±0.3 V 且 UART 信号=0x1（Pressed）时，置对应 CAN 信号为 0x1；UART 信号=0x0 时置 0x0；UART 信号=0x2（Reserved）时保持上一状态；UART 信号=0x3（Stuck）时置 0x0，中央键 Stuck 的故障处理见 HOD-SWRD-PHOENIX-DIAG-00021。中央键需 SWCLe_CentPushSwtSts=0x1 且 SWCLe_CentPushSwtSts_1=0x1 才置 0x29F SWCLe_CentPushSwtSts=0x1。全部按键（含中央键）均需满足上述 C1 电压条件才输出 0x1。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | SWC 开关 |
| 验证标准 | 逐键注入 UART 0x11 的 0x0～0x3 并组合 C1 电压条件：UART=0x1 且 C1 为 2.1±0.3 V 持续 40 ms 时输出 0x1；由 0x1 变为 0x2 时保持 0x1，由 0x0 变为 0x2 时保持 0x0；UART=0x0、0x3 时输出 0x0。 |
| 覆盖需求 | 系统需求：SYS-0010<br>系统架构：FB01, FB06, SYS_EXT_09 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SWC-00007 |
|---|---|
| 标题 | 左开关双键组合识别 |
| 描述 | 左开关两个按键同时按下时，SWC 模块应按 4.7.3 左开关组合按键规则 L2-1～L2-9 输出；其他两键同时按下的组合不处理，外发默认值（Not pressed）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | SWC 开关 |
| 验证标准 | 按规则表逐条注入组合及若干未列组合，检查输出与规则表一致、未列组合输出默认值。 |
| 覆盖需求 | 系统需求：SYS-0010<br>系统架构：FB01, FB06 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SWC-00008 |
|---|---|
| 标题 | 左开关三键组合识别 |
| 描述 | 左开关三个（或以上）按键同时按下时，SWC 模块应按 4.7.3 左开关组合按键规则 L3-1～L3-5 输出；其他三键同时按下的组合不处理，外发默认值。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | SWC 开关 |
| 验证标准 | 按规则表逐条注入三键组合及未列组合，检查输出正确。 |
| 覆盖需求 | 系统需求：SYS-0010<br>系统架构：FB01, FB06 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SWC-00009 |
|---|---|
| 标题 | 右开关有效性输出 |
| 描述 | 初始化完成且 SWC 右开关无故障时，SWC 模块应置 0x04D SWCRiSts=0x0（valid）；SWC 供电短路故障时置 SWCRiSts=0x1（invalid）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | SWC 开关 |
| 验证标准 | 正常工况 SWCRiSts=0x0；C4 对地短路时 SWCRiSts=0x1。 |
| 覆盖需求 | 系统需求：SYS-0011, SYS-0040<br>系统架构：FB01, FB06 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SWC-00010 |
|---|---|
| 标题 | 右开关单按键识别 |
| 描述 | 初始化完成且右开关无故障时，对 UART 0x21 的 SWCRI_UpPushSwtSts、SWCRI_LePushSwtSts、SWCRI_DwnPushSwtSts、SWCRI_RiPushSwtSts、SWCRI_CentPushSwtSts（→0x29F SWCRi_ 同名信号）及 SWCRI_BarTopPressed、SWCRI_BarBtmPressed（→0x04D SWCRi_BarTopPressed、SWCRi_BarBtmPressed）：当 UART 信号=0x1 且 SWCRI_ADPhySts=0x1（Pressed）时，置对应 CAN 信号为 0x1；UART 信号=0x0 时置 0x0；UART 信号=0x2（Reserved）时保持上一状态；UART 信号=0x3（Stuck）时置 0x0。BarTop / BarBtm 信号按同名一一对应映射（SWCRI_BarTopPressed→SWCRi_BarTopPressed）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | SWC 开关 |
| 验证标准 | 逐键注入 UART 0x21 的 0x0～0x3 并组合 ADPhySts，检查 0x29F / 0x04D 输出符合规则，其中 0x2 时输出保持上一状态。 |
| 覆盖需求 | 系统需求：SYS-0011<br>系统架构：FB01, FB06 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SWC-00011 |
|---|---|
| 标题 | 右开关双键组合识别 |
| 描述 | 右开关两个按键同时按下时，SWC 模块应按 4.7.3 右开关组合按键规则 R2-1～R2-7 输出；其他两键同时按下的组合不处理，外发默认值。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | SWC 开关 |
| 验证标准 | 按规则表逐条注入组合及未列组合，检查输出正确。 |
| 覆盖需求 | 系统需求：SYS-0011<br>系统架构：FB01, FB06 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SWC-00012 |
|---|---|
| 标题 | 右开关三键组合识别 |
| 描述 | 右开关三个按键同时按下时，SWC 模块应按 4.7.3 右开关组合按键规则 R3-1～R3-5 输出；其他三键同时按下的组合不处理，外发默认值。三键组合同样要求 SWCRI_ADPhySts=0x1（Pressed）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | SWC 开关 |
| 验证标准 | 按规则表逐条注入三键组合及未列组合，检查输出正确。 |
| 覆盖需求 | 系统需求：SYS-0011<br>系统架构：FB01, FB06 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SWC-00013 |
|---|---|
| 标题 | 背光亮度调节 |
| 描述 | 初始化完成后，收到 0x173 BackLiDutyCycCmd=X（0≤X≤100）时，SWC 模块应置 UART 0x10 BackLiDutyCycCmd=X 与 UART 0x20 BackLiDutyCycCmd=X，由左右 SWC 执行背光亮度调节。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | SWC 开关 |
| 验证标准 | 发送 BackLiDutyCycCmd=0/50/100，UART 0x10/0x20 下一调度周期内输出相同值，SWC 背光亮度对应变化。 |
| 覆盖需求 | 系统需求：SYS-0013<br>系统架构：FB01, FB06, SYS_INT_14 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SWC-00014 |
|---|---|
| 标题 | 背光请求无效值处理 |
| 描述 | 收到 0x173 BackLiDutyCycCmd 为无效值（101～127，含 0x7F）时，SWC 模块的 UART 0x10/0x20 BackLiDutyCycCmd 输出 0；0x173 报文超时期间同样输出 0。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SWC |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | SWC 开关 |
| 验证标准 | 分别发送 BackLiDutyCycCmd=101、127 及停发 0x173，UART 0x10 / 0x20 的 BackLiDutyCycCmd 均为 0；恢复有效请求 0～100 后按请求值输出。 |
| 覆盖需求 | 系统需求：SYS-0013<br>系统架构：FB01, FB03, FB06, SYS_INT_14 |
| 发布计划 | B样 |

## 4.8 功能电源管理Feature Power Management

### 4.8.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "电源管理" as M <<main>>
rectangle "输入管理" as I0
I0 --> M : 供电电压，VDD
rectangle "通信" as O0
M --> O0 : CAN 收发启停
rectangle "输出管理" as O1
M --> O1 : SWC 供电，LDO 关断，加热禁能
rectangle "左 / 右 SWC 模块" as O2
M --> O2 : PowerSts
rectangle "故障管理" as O3
M --> O3 : 欠压，过压，LDO 故障
@enduml
```

Figure: 电源管理功能关联 / Power management feature context

### 4.8.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| 供电电压 | 内部接口 | [0.0 - 40.0] | V | B1 供电电压换算值（MCU_POWER_AD） | 输入管理 | 电源管理 |
| LDO 输出电压 | 内部接口 | [4.8 - 5.2] | V | LDO 输入到 MCU 的电压（VDDA），范围为正常范围 | 输入管理 | 电源管理 |
| 初始化完成标志 | 内部接口 | [0 - 1] | / | 1 初始化完成 | MCU管理 | 电源管理 |

Table: 电源管理功能输入 / Power management feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| PowerSts | UART_signal | [0 - 3] | / | 电源模式：0 B mode，1 A mode，2～3 Reserved | 电源管理 | UART 0x10 / 0x20 |
| LDO_OvervoltageErr | CAN_signal | [0 - 1] | / | LDO 过压标志：0x1 Error | 电源管理 | CAN 0x7CC |
| LDO_UndervoltageErr | CAN_signal | [0 - 1] | / | LDO 欠压标志：0x1 Error | 电源管理 | CAN 0x7CC |
| PowerUndervoltageErr | CAN_signal | [0 - 1] | / | 电源电压欠压标志：0x1 Error | 电源管理 | CAN 0x7CC |
| PowerOvervoltageErr | CAN_signal | [0 - 1] | / | 电源电压过压标志：0x1 Error | 电源管理 | CAN 0x7CC |
| HODSts_CAN | CAN_signal | [0x0 - 0xF] | / | 离手状态：0x0 Hands Off，0x1 Energy Saving，0x2 Hands On，0x3 Hands Not Available，0x4 Hands On Error，0xF SNA | 电源管理 | CAN 0x237 |
| HODErrSts_CAN | CAN_signal | [0x0 - 0xF] | / | HOD 故障状态，取值见 4.9.3 故障优先级表，按优先级仲裁后输出 | 电源管理 | CAN 0x237 |
| HODRespErr_CAN | CAN_signal | [0 - 1] | / | HOD 响应错误：0x1 Error | 电源管理 | CAN 0x237 |
| StrWhlHeatPctSts | CAN_signal | [0 - 127] | % | 实际响应的加热百分比，电源过压时置 0x0 | 电源管理 | CAN 0x237 |
| SWCFailSts | CAN_signal | [0 - 3] | / | SWC 故障状态：0x0 Normal，0x1 Fail，0x3 Invalid | 电源管理 | CAN 0x29F |
| SWCLe_CentPushSwtSts | CAN_signal | [0 - 3] | / | 左开关中央键，故障时置 0x0 | 电源管理 | CAN 0x29F |
| SWC 供电禁能请求 | 内部接口 | [0 - 1] | / | 供电过低 / 过高时停止 C4 供电（MCU_SBC_OUT） | 电源管理 | 输出管理 |
| LDO 关断请求 | 内部接口 | [0 - 1] | / | LDO 过压 / 欠压时请求关断 LDO（MCU_LDO_EN） | 电源管理 | 输出管理 |
| 加热禁能请求 | 内部接口 | [0 - 1] | / | 电源过压时请求关断加热输出 | 电源管理 | 输出管理 |
| CAN 收发允许 | 内部接口 | [0 - 1] | / | 供电过低 / 过高时为 0，停止收发 CAN 报文 | 电源管理 | 通信 |
| 电源与 LDO 故障 | 内部接口 | / | / | 供电欠压、过压与 LDO 过压、欠压的判定结果 | 电源管理 | 故障管理 |

Table: 电源管理功能输出 / Power management feature outputs

### 4.8.3 功能需求Feature Requirements

| 区间 | 电压范围 | 判定时间 | 软件动作 |
|---|---|---|---|
| 通信关闭（供电过低） | 5.7 V < V ≤ 6 V | 1 s（±10%） | 关闭 CAN 通信，停止 C4 供电 |
| 欠压故障 | 6 V < V ≤ 8.5 V | 200 ms | HODErrSts_CAN=0x8，PowerSts=B mode |
| 正常 | 9 V ≤ V ≤ 16 V | 200 ms | 正常功能，PowerSts=A mode |
| 过压故障 | 16.5 V ≤ V ≤ 18.5 V / V > 18.5 V | 1300 ms / 100 ms | HODErrSts_CAN=0x9，禁能加热，PowerSts=B mode |
| 通信关闭（供电过高） | V ≥ 18 V | 1 s | 关闭 CAN 通信，停止 C4 供电 |

Table: 供电电压区间与软件动作 / Supply voltage ranges and software actions

| 需求ID | HOD-SWRD-PHOENIX-PWR-00001 |
|---|---|
| 标题 | 供电过低关闭通信 |
| 描述 | 初始化完成后周期检测，连续 1 s（±10%）检测到 5.7 V < B1 供电电压 ≤ 6 V 时，电源管理模块应关闭 CAN 通信（停止收发报文），并停止 C4 对 SWC 供电。B1 ≤5.7 V 时 LDO 输出可能不足并引起 MCU 复位，不作功能要求。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | QM |
| 功能 | 电源管理 |
| 验证标准 | B1 保持 5.85 V 1.1 s 时 CAN 总线上不再出现本节点报文且 C4 关断，保持 0.8 s 则不触发；B1 保持 6.3 V 1.1 s 不触发本故障。 |
| 覆盖需求 | 系统需求：SYS-0014<br>系统架构：FB01, FB03, SYS_EXT_05, SYS_EXT_12 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-PWR-00002 |
|---|---|
| 标题 | 供电过低恢复 |
| 描述 | 检测到供电过低后，连续 1 s 检测到 B1 供电电压 ≥6.5 V 时，电源管理模块应恢复 CAN 通信；同时若连续 200 ms 检测到 B1 ≤8.5 V，置 UART 0x10/0x20 PowerSts=0x0（B mode）；若连续 200 ms 检测到 9 V≤B1≤16 V，置 PowerSts=0x1（A mode）并恢复 C4 对 SWC 供电。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | QM |
| 功能 | 电源管理 |
| 验证标准 | 供电过低后将 B1 升至 7 V，1 s 后 CAN 恢复、PowerSts=B mode、C4 仍关断；升至 12 V 200 ms 后 PowerSts=A mode、C4 恢复。 |
| 覆盖需求 | 系统需求：SYS-0015<br>系统架构：FB01, FB03, SYS_EXT_05, SYS_EXT_12 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-PWR-00003 |
|---|---|
| 标题 | 供电过高关闭通信 |
| 描述 | 初始化完成后周期检测，连续 1 s 检测到 B1 供电电压 ≥18 V 时，电源管理模块应关闭 CAN 通信（停止收发报文），并停止 C4 对 SWC 供电。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | QM |
| 功能 | 电源管理 |
| 验证标准 | B1 升至 18.4 V 保持 1.1 s，CAN 报文停止且 C4 关断；B1 为 17.6 V 保持 1.1 s 时不触发。 |
| 覆盖需求 | 系统需求：SYS-0016<br>系统架构：FB01, FB03, SYS_EXT_05, SYS_EXT_12 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-PWR-00004 |
|---|---|
| 标题 | 供电过高恢复 |
| 描述 | 检测到供电过高后，连续 1 s 检测到 B1 供电电压 ≤17.5 V 时，电源管理模块应恢复 CAN 通信；同时若连续 200 ms 检测到 B1 ≥16.5 V，置 UART 0x10/0x20 PowerSts=0x0（B mode）；若连续 200 ms 检测到 9 V≤B1≤16 V，置 PowerSts=0x1（A mode）并恢复 C4 对 SWC 供电。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | QM |
| 功能 | 电源管理 |
| 验证标准 | 供电过高后将 B1 降至 17 V，1 s 后 CAN 恢复、PowerSts=B mode；降至 14 V 200 ms 后 PowerSts=A mode、C4 恢复。 |
| 覆盖需求 | 系统需求：SYS-0017<br>系统架构：FB01, FB03, SYS_EXT_05, SYS_EXT_12 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-PWR-00005 |
|---|---|
| 标题 | 电源电压欠压故障 |
| 描述 | 初始化完成后周期检测，连续 200 ms 检测到 6 V < B1 供电电压 ≤ 8.5 V 时，电源管理模块应判定电源电压欠压故障：按优先级置 0x237 HODErrSts_CAN=0x8（Undervoltage Error）、HODRespErr_CAN=0x1、HODSts_CAN=0x3（Hands Not Available），并置 UART 0x10/0x20 PowerSts=0x0（B mode）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | ASIL B |
| 功能 | 电源管理 |
| 验证标准 | B1 降至 8 V 保持 200 ms，0x237 与 UART 信号如上；保持 150 ms 时不触发。 |
| 覆盖需求 | 系统需求：SYS-0023<br>系统架构：FB01, SYS_EXT_05 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-PWR-00006 |
|---|---|
| 标题 | 电源电压欠压恢复 |
| 描述 | 欠压故障后，连续 200 ms 检测到 9 V ≤ B1 供电电压 ≤ 16 V 时，电源管理模块应清除欠压故障，HOD 功能恢复正常执行，并置 UART 0x10/0x20 PowerSts=0x1（A mode）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | ASIL B |
| 功能 | 电源管理 |
| 验证标准 | 欠压后将 B1 升至 12 V，200 ms 后 HODErrSts_CAN 不再为 0x8，HOD 正常识别，PowerSts=A mode。 |
| 覆盖需求 | 系统需求：SYS-0024<br>系统架构：FB01, SYS_EXT_05 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-PWR-00007 |
|---|---|
| 标题 | 电源电压过压故障 |
| 描述 | 初始化完成后周期检测，连续 1300 ms 检测到 16.5 V ≤ B1 ≤ 18.5 V，或连续 100 ms 检测到 B1 > 18.5 V 时，电源管理模块应判定电源电压过压故障：按优先级置 HODErrSts_CAN=0x9（Overvoltage Error）、HODRespErr_CAN=0x1、HODSts_CAN=0x3、StrWhlHeatPctSts=0x0，禁能加热，并置 UART 0x10/0x20 PowerSts=0x0（B mode）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | ASIL B |
| 功能 | 电源管理 |
| 验证标准 | B1 升至 17 V 保持 1.3 s、升至 19 V 保持 100 ms，分别触发过压故障，0x237/UART 信号与加热状态如上。 |
| 覆盖需求 | 系统需求：SYS-0025<br>系统架构：FB01, SYS_EXT_05 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-PWR-00008 |
|---|---|
| 标题 | 电源电压过压恢复 |
| 描述 | 过压故障后，连续 200 ms 检测到 9 V ≤ B1 供电电压 ≤ 16 V 时，电源管理模块应清除过压故障，HOD 功能恢复正常执行，加热功能按加热开启条件恢复，并置 UART 0x10/0x20 PowerSts=0x1（A mode）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | ASIL B |
| 功能 | 电源管理 |
| 验证标准 | 过压后将 B1 降至 14 V，200 ms 后故障清除、HOD 正常、加热请求有效时加热恢复，PowerSts=A mode。 |
| 覆盖需求 | 系统需求：SYS-0026<br>系统架构：FB01, SYS_EXT_05 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-PWR-00009 |
|---|---|
| 标题 | LDO 供电正常判定 |
| 描述 | 初始化完成后周期检测，连续 200 ms 检测到 LDO 输入到 MCU 的电压处于 [4.8 V, 5.2 V]（5.2 V 边界误差 +0.3 V，4.8 V 边界误差 -0.3 V）时，电源管理模块应置 0x7CC LDO_OvervoltageErr=0x0、LDO_UndervoltageErr=0x0。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 电源管理 |
| 验证标准 | 注入 VDD=5.0 V 保持 200 ms，两标志为 0；从故障值恢复至 5.0 V 后 200 ms 标志清零。 |
| 覆盖需求 | 系统需求：SYS-0031<br>系统架构：FB01, FB02, SYS_INT_03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-PWR-00010 |
|---|---|
| 标题 | LDO 供电过压处理 |
| 描述 | 初始化完成后周期检测，连续 200 ms 检测到 LDO 输入到 MCU 的电压 > 5.2 V（误差 +0.3 V）时，电源管理模块应置 0x7CC LDO_OvervoltageErr=0x1，按优先级置 0x237 HODSts_CAN=0x3、HODErrSts_CAN=0xB（HOD Generic system Error）、HODRespErr_CAN=0x1，0x29F SWCLe_CentPushSwtSts=0x0、SWCFailSts=0x1，并在确认故障后 150～200 ms 内请求 5V_EN 输出高电平关断 LDO 输出。 FDTI：200 ms；FRTI：0x237 为 299 ms，0x29F 为 99 ms。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 电源管理 |
| 验证标准 | 注入 VDD=5.6 V 保持 200 ms，LDO_OvervoltageErr=0x1，0x237 与 0x29F 信号如上，随后 150～200 ms 内 5V_EN 变高；VDD=5.1 V 保持 200 ms 时不触发。 |
| 覆盖需求 | 系统需求：SYS-0032<br>系统架构：FB01, FB02, SYS_INT_01, SYS_INT_03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-PWR-00011 |
|---|---|
| 标题 | LDO 供电欠压处理 |
| 描述 | 初始化完成后周期检测，连续 200 ms 检测到 LDO 输入到 MCU 的电压 < 4.8 V（误差 -0.3 V）时，电源管理模块应置 0x7CC LDO_UndervoltageErr=0x1，按优先级置 0x237 HODSts_CAN=0x3、HODErrSts_CAN=0xB（HOD Generic system Error）、HODRespErr_CAN=0x1，0x29F SWCLe_CentPushSwtSts=0x0、SWCFailSts=0x1，并在确认故障后 150～200 ms 内请求 5V_EN 输出高电平关断 LDO 输出。 FDTI：200 ms；FRTI：0x237 为 299 ms，0x29F 为 99 ms。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | PWR |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 电源管理 |
| 验证标准 | 注入 VDD=4.4 V 保持 200 ms，LDO_UndervoltageErr=0x1，0x237 与 0x29F 信号如上，随后 150～200 ms 内 5V_EN 变高；VDD=4.9 V 保持 200 ms 时不触发。 |
| 覆盖需求 | 系统需求：SYS-0033<br>系统架构：FB01, FB02, SYS_INT_01, SYS_INT_03 |
| 发布计划 | B样 |

## 4.9 功能故障管理Feature Diagnostic Management

### 4.9.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "故障管理" as M <<main>>
rectangle "MCU管理" as I0
I0 --> M : 自检与监控结果
rectangle "安全机制" as I1
I1 --> M : 安全机制结果
rectangle "输入管理" as I2
I2 --> M : 电压，温度，过流，感应数据
rectangle "通信" as I3
I3 --> M : 超时，E2E，无效值，UART 错误
rectangle "电源管理" as I4
I4 --> M : 电源与 LDO 故障
rectangle "通信" as O0
M --> O0 : 故障状态信号
rectangle "离手检测 / 方向盘加热 / SWC开关" as O1
M --> O1 : 故障状态
rectangle "非易失存储 / 诊断服务" as O2
M --> O2 : DTC
rectangle "输出管理" as O3
M --> O3 : 加热禁能
@enduml
```

Figure: 故障管理功能关联 / Diagnostic management feature context

### 4.9.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| MCU_HS_PWM / MCU_LS_PWM 回读 | GPIO_input | [0 - 1] | / | 加热高边（PTC10）与低边（PTA0）引脚电平回读 | HW 分时复用电路 | 故障管理 |
| VehSpd_Rdnt1 | CAN_signal | [0 - 360] | km/h | 车速，精度 0.05625，0x1FFF 无效 | CAN 0x11E | 故障管理 |
| VehSpdSts_Rdnt1 | CAN_signal | [0 - 1] | / | 车速有效性：0x1 有效 | CAN 0x11E | 故障管理 |
| VehStateDetailed | CAN_signal | [0x0 - 0xF] | / | 整车状态：0x0 PARKED，0x1 DRVRDY，0x2 DRIVING，0x3 SWUPDATE，0x4 CHARGING，0x5 PWRSWAP，0xF INVALID | CAN 0x13C | 故障管理 |
| StrWhlHeatPctSet | CAN_signal | [0 - 127] | % | 加热百分比设定，0x7F 无效，有效加热范围 10～100 | CAN 0x238 | 故障管理 |
| BackLiDutyCycCmd | CAN_signal | [0 - 100] | % | 背光占空比请求，0x7F 无效 | CAN 0x173 | 故障管理 |
| Yr | CAN_signal | [2000 - 2254] | 年 | 日期：年，用于 DTC 扩展数据 | CAN 0x3B2 | 故障管理 |
| Mth | CAN_signal | [0 - 15] | 月 | 日期：月，用于 DTC 扩展数据 | CAN 0x3B2 | 故障管理 |
| Day | CAN_signal | [0 - 31] | 日 | 日期：日，用于 DTC 扩展数据 | CAN 0x3B2 | 故障管理 |
| Hr | CAN_signal | [0 - 23] | 时 | 时间：时，用于 DTC 扩展数据 | CAN 0x3B2 | 故障管理 |
| Min | CAN_signal | [0 - 59] | 分 | 时间：分，用于 DTC 扩展数据 | CAN 0x3B2 | 故障管理 |
| Sec | CAN_signal | [0 - 59] | 秒 | 时间：秒，用于 DTC 扩展数据 | CAN 0x3B2 | 故障管理 |
| VehOdometer | CAN_signal | [0 - 16777215] | km | 车辆里程，用于 DTC 扩展数据 | CAN 0x3A9 | 故障管理 |
| LVBattU_LFP | CAN_signal | [0 - 65.535] | V | 低压蓄电池电压，用于 DTC 扩展数据 | CAN 0x288 | 故障管理 |
| SWCLe_* / SWCRI_* 按键状态 | UART_signal | [0 - 3] | / | 左 / 右开关按键与物理按键状态，信号明细见 4.7.2 | UART 0x11 / 0x21 | 故障管理 |
| SWCLe_EPSWPushSwt1Sts | UART_signal | [0 - 3] | / | 左开关西南侧按键状态：0 Not pressed，1 Pressed，2～3 Reserved，用于按键卡滞判定 | UART 0x11 | 故障管理 |
| SWCLe_EPSEPushSwt1Sts | UART_signal | [0 - 3] | / | 左开关东南侧按键状态：0 Not pressed，1 Pressed，2～3 Reserved，用于按键卡滞判定 | UART 0x11 | 故障管理 |
| 供电电压 | 内部接口 | [0.0 - 40.0] | V | B1 供电电压换算值（MCU_POWER_AD） | 输入管理 | 故障管理 |
| MAT 温度 | 内部接口 | [-50 - 205] | ℃ | MAT NTC 温度换算值（MCU_MAI_TM2） | 输入管理 | 故障管理 |
| A2 电压 | 内部接口 | [0.0 - 5.0] | V | MAT NTC 采样电压（MCU_MAI_TM2），用于 NTC 开路 / 短路判定 | 输入管理 | 故障管理 |
| 感应数据 | 内部接口 | [0 - 65535] | / | MAT 感应通道（A3 / A6）滤波后的原始值、基准值与增量值 | 输入管理 | 故障管理 |
| A6 感应 I / Q 值 | 内部接口 | / | / | A6 感应过程中的 I、Q 检测值，用于 MAT 开路 / 短路诊断 | 输入管理 | 故障管理 |
| C1 电压 | 内部接口 | [0.0 - 5.0] | V | SWC 物理按键电压与区间判定结果（MCU_KEY_AD）：按键闭合 1.8～2.4 V，断开 3.3～3.9 V，对地短路 0.8～1.4 V，对电源短路 / 开路 4.7～5.3 V | 输入管理 | 故障管理 |
| C4 电压 | 内部接口 | [0.0 - 5.0] | V | SWC 供电输出回采电压（MCU_SWC_POWER_AD） | 输入管理 | 故障管理 |
| 加热过流标志 | 内部接口 | [0 - 1] | / | 加热低边（MCU_LS_Switch）与高边（HSD_OC）过流检测结果：1 过流 | 输入管理 | 故障管理 |
| 电源与 LDO 故障 | 内部接口 | / | / | 供电欠压、过压与 LDO 过压、欠压的判定结果 | 电源管理 | 故障管理 |
| 通信错误 | 内部接口 | / | / | CAN 报文超时、Checksum、Counter 错误，以及 UART 错误的检测结果 | 通信 | 故障管理 |
| 自检与监控结果 | 内部接口 | / | / | 上电自检与运行期 MCU 安全监控的结果 | MCU管理 | 故障管理 |
| 复位原因 | 内部接口 | / | / | 本次启动的 MCU 复位原因 | MCU管理 | 故障管理 |
| 安全机制结果 | 内部接口 | / | / | 外部 / 内部看门狗潜伏故障诊断、DFlash 写入校验等安全机制的结果 | 安全机制 | 故障管理 |
| 初始化完成标志 | 内部接口 | [0 - 1] | / | 1 初始化完成 | MCU管理 | 故障管理 |

Table: 故障管理功能输入 / Diagnostic management feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| HODErrSts_CAN | CAN_signal | [0x0 - 0xF] | / | HOD 故障状态，取值见 4.9.3 故障优先级表 | 故障管理 | CAN 0x237 |
| HODRespErr_CAN | CAN_signal | [0 - 1] | / | HOD 响应错误：0x1 Error | 故障管理 | CAN 0x237 |
| HODSts_CAN | CAN_signal | [0x0 - 0xF] | / | 离手状态：0x0 Hands Off，0x1 Energy Saving，0x2 Hands On，0x3 Hands Not Available，0x4 Hands On Error，0xF SNA | 故障管理 | CAN 0x237 |
| StrWhlHeatErr | CAN_signal | [0x0 - 0x7] | / | 加热故障状态，取值见 4.9.3 加热故障优先级表；0x7 Invalid | 故障管理 | CAN 0x237 |
| SWCFailSts | CAN_signal | [0 - 3] | / | SWC 故障状态：0x0 Normal，0x1 Fail，0x3 Invalid | 故障管理 | CAN 0x29F |
| MATOpenErr_Zone1 | CAN_signal | [0 - 1] | / | MAT 开路：0x1 Error | 故障管理 | CAN 0x7CC |
| StrWhlHeat_ShortGNDErr | CAN_signal | [0 - 1] | / | 加热对地短路：0x1 Error | 故障管理 | CAN 0x7CC |
| NTC_OpenErr | CAN_signal | [0 - 1] | / | NTC 开路：0x1 Error | 故障管理 | CAN 0x7CC |
| NTC_ShortGNDErr | CAN_signal | [0 - 1] | / | NTC 对地短路：0x1 Error | 故障管理 | CAN 0x7CC |
| SWCShortGNDErr | CAN_signal | [0 - 1] | / | SWC 按键对地短路：0x1 Error | 故障管理 | CAN 0x7CC |
| SWCOpenErr | CAN_signal | [0 - 1] | / | SWC 按键开路：0x1 Error | 故障管理 | CAN 0x7CC |
| SWCPower_ShortGNDErr | CAN_signal | [0 - 1] | / | SWC 供电对地短路：0x1 Error | 故障管理 | CAN 0x7CC |
| UARTErr | CAN_signal | [0 - 1] | / | UART 通信故障：0x1 Error | 故障管理 | CAN 0x7CC |
| SensorErr | CAN_signal | [0 - 1] | / | 感应采样故障：0x1 Error | 故障管理 | CAN 0x7CC |
| StrWhlHeatSts | CAN_signal | [0 - 1] | / | 加热状态：0x0 Heat OFF，0x1 Heat ON，加热故障时置 0x0 | 故障管理 | CAN 0x237 |
| StrWhlTempInfo | CAN_signal | [-50 - 205] | ℃ | MAT 温度，NTC 开路 / 短路时输出无效值 | 故障管理 | CAN 0x237 |
| SWCLe_* / SWCRi_* 按键信号 | CAN_signal | [0 - 3] | / | 左 / 右开关按键信号，SWC 故障时强制为 0x0，信号明细见 4.7.2 | 故障管理 | CAN 0x29F / 0x04D |
| SWCLeSts | CAN_signal | [0 - 1] | / | 左开关有效性，故障时置 0x1 invalid | 故障管理 | CAN 0x04D |
| SWCRiSts | CAN_signal | [0 - 1] | / | 右开关有效性，故障时置 0x1 invalid | 故障管理 | CAN 0x04D |
| MATShortGNDErr_Zone1 | CAN_signal | [0 - 1] | / | MAT 对地短路标志：0x1 Error | 故障管理 | CAN 0x7CC |
| HOD_ROM_Error | CAN_signal | [0 - 1] | / | HOD ROM 故障标志：0x1 Error | 故障管理 | CAN 0x7CC |
| HOD_Communication_Error | CAN_signal | [0 - 1] | / | HOD 通信故障标志：0x1 Error | 故障管理 | CAN 0x7CC |
| HODGenericSystemErr | CAN_signal | [0 - 1] | / | HOD 系统故障标志：0x1 Error | 故障管理 | CAN 0x7CC |
| 加热禁能请求 | 内部接口 | [0 - 1] | / | 存在加热相关故障时请求关断加热输出 | 故障管理 | 输出管理 |
| HOD 故障状态 | 内部接口 | [0 - 1] | / | 1 存在 HOD 功能故障（与 HODRespErr_CAN=0x1 对应） | 故障管理 | 离手检测 |
| 加热故障状态 | 内部接口 | [0 - 1] | / | 1 存在加热模块故障 | 故障管理 | 方向盘加热 |
| SWC 故障状态 | 内部接口 | [0 - 1] | / | 1 存在左 / 右开关故障 | 故障管理 | SWC开关 |
| DTC 数据 | 内部接口 | / | / | DTC 状态与扩展数据 | 故障管理 | 非易失存储 / 诊断服务 |

Table: 故障管理功能输出 / Diagnostic management feature outputs

### 4.9.3 功能需求Feature Requirements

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

Table: HODErrSts_CAN 故障优先级表（序号越小优先级越高） / HODErrSts_CAN fault priority

| 优先级 | 故障名称 | 关联信号值 |
|---|---|---|
| 1 | 加热短路故障 | StrWhlHeatErr=0x1：Heater Short to GND |
| 2 | 加热对电源短路 / 开路故障 | StrWhlHeatErr=0x2：Heater short to PWR or Heater Open |
| 3 | 感应对地短路故障 | StrWhlHeatErr=0x3：Sensor short to GND |
| 4 | 感应对电源短路 / 开路故障 | StrWhlHeatErr=0x4：Sensor short to PWR or Sensor Open |
| 5 | 加热过温故障 | StrWhlHeatErr=0x5：Over temperature |

Table: 加热故障优先级表（StrWhlHeatErr） / StrWhlHeatErr fault priority

| DTC（显示） | DTC（Hex） | 名称 | 关联故障检测 |
|---|---|---|---|
| B000117 | 0x800117 | 电源电压高 | 电源电压过压故障 |
| B000116 | 0x800116 | 电源电压低 | 电源电压欠压故障 |
| U000388 | 0xC00388 | CAN 总线关断 | CAN Bus-off |
| U323882 / U313C82 | 0xF23882 / 0xF13C82 | 0x238 / 0x13C Message Counter 错误 | CAN 报文 Counter 故障（DIAG-00027） |
| U313C83 / U323883 | 0xF13C83 / 0xF23883 | 0x13C / 0x238 CRC 错误 | CAN 报文 Checksum 故障（DIAG-00026） |
| U313C87 / U311E87 / U317387 / U323887 / U33B287 / U33A987 | 0xF13C87 / 0xF11E87 / 0xF17387 / 0xF23887 / 0xF3B287 / 0xF3A987 | 丢失 0x13C / 0x11E / 0x173 / 0x238 / 0x3B2 / 0x3A9 | CAN 报文接收超时故障（DIAG-00010） |
| U313C86 / U311E86 / U323886 | 0xF13C86 / 0xF11E86 / 0xF23886 | 0x13C / 0x11E / 0x238 报文无效 | CAN 信号无效值故障（DIAG-00028） |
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

Table: DTC 表 / DTC list

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00001 |
|---|---|
| 标题 | HOD 模块正常判定 |
| 描述 | 初始化完成后，上电自检全部正常且周期检测未发现以下任一故障时，故障管理模块应置 0x237 HODErrSts_CAN=0x0（No Error）、HODRespErr_CAN=0x0：运行期 MCU 安全监控故障；连续 3 次 MAT 低边过流中断；A2 电压连续 200 ms 不在 [0.38 V, 4.87 V)；未过温或过温已恢复时 MAT 温度连续 200 ms 不低于 65 ℃；0x173、0x3B2、0x11E、0x13C、0x238 报文未接收；0x13C、0x238 Checksum 或 Counter 错误；0x11E VehSpdSts_Rdnt1=0x0 或 VehSpd_Rdnt1=0x1FFF；0x13C VehStateDetailed=0xF；0x238 StrWhlHeatPctSet=0x7F；0x173 BackLiDutyCycCmd=0x7F；UART 0x11、0x21 未接收或 PID 错误。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 无故障工况下 HODErrSts_CAN=0x0、HODRespErr_CAN=0x0；逐项注入条件后不再为 0x0。 |
| 覆盖需求 | 系统需求：SYS-0018<br>系统架构：FB01, FB03, FB05, FB06, SYS_EXT_03, SYS_INT_14, SYS_INT_16 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00002 |
|---|---|
| 标题 | HODErrSts_CAN 优先级仲裁 |
| 描述 | 当单个或多个 HOD 相关故障同时存在时，故障管理模块应从高优先级向低优先级判断，按识别到的最高优先级故障设置 0x237 HODErrSts_CAN（优先级见 4.9.3 故障优先级表）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 同时注入多个故障组合（如欠压+通信故障、EEPROM+CPU），HODErrSts_CAN 均输出最高优先级故障码；高优先级故障恢复后输出次高优先级故障码。 |
| 覆盖需求 | 系统需求：SYS-0018<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00003 |
|---|---|
| 标题 | HOD EEPROM 故障 |
| 描述 | 初始化完成后自检一次，连续 3 次读取 EEPROM 数据的 checksum 校验错误时，故障管理模块应按优先级置 HODErrSts_CAN=0x1（HOD EEPROM Error），并记录 DTC B22E042。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 篡改 EEPROM 数据使 checksum 错误，上电后 HODErrSts_CAN=0x1 且 DTC B22E042 置位。 |
| 覆盖需求 | 系统需求：SYS-0019<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00004 |
|---|---|
| 标题 | HOD CPU 故障 |
| 描述 | 初始化完成后自检一次，满足以下任一条件时，故障管理模块应按优先级置 HODErrSts_CAN=0x4（HOD CPU Error）、HODRespErr_CAN=0x1、HODSts_CAN=0x3（Hands Not Available），并记录 DTC B22E171：①连续 3 次 ADC 数据转换时间 ≥2 ms 且参考电压不等于 1 V（±3%）；②连续 3 次 MCU 晶振电压与内部稳压器异常；③连续 3 次看门狗时钟与 低功耗定时器时钟频率倍数比对异常。满足条件①时同时置 0x29F SWCFailSts=0x1（Fail）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 分别注入三类自检异常，检查 0x237、0x29F 信号与 DTC 符合要求。 |
| 覆盖需求 | 系统需求：SYS-0020<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00005 |
|---|---|
| 标题 | HOD ROM、看门狗与 coding 故障 |
| 描述 | 故障管理模块应按优先级输出以下故障：①HOD ROM 故障（HODErrSts_CAN=0x2）：启动时 Flash 完整性检查失败，或 Flash ECC 多 bit 错误达到 HOD-SWRD-PHOENIX-MCU-00006 ⑤ 的次数（MCU 复位后置位）；②HOD Watchdog 故障（0x3）：外部看门狗潜伏故障诊断未通过（见 HOD-SWRD-PHOENIX-SAFE-00001），或运行中发生非预期的看门狗复位。发生①或②时同时置 HODSts_CAN=0x3、HODRespErr_CAN=0x1，②还应置 0x29F SWCLe_CentPushSwtSts=0x0、SWCFailSts=0x1；重新上电且自检通过后清除。③HOD coding 故障（0xA）【TBD-待补充：HOD coding 故障的检测与恢复条件，系统需求只定义了信号值】。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 注入 Flash 完整性错误与 Flash 多 bit 错误，HODErrSts_CAN=0x2；断开外部看门狗复位通路后冷启动、运行中停止喂狗，HODErrSts_CAN=0x3；去除故障并重新上电后清除。 |
| 覆盖需求 | 系统需求：SYS-0018<br>系统架构：FB01, FB02, SYS_INT_10 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00006 |
|---|---|
| 标题 | HOD 感应故障 |
| 描述 | 初始化完成后，满足以下任一条件时故障管理模块应判定 HOD 感应故障，并置 HODSts_CAN=0x3（Hands Not Available）、HODRespErr_CAN=0x1：①使用 TOUCH 模块时 200 ms 内检测到 1 次故障，按优先级置 HODErrSts_CAN=0x6（HOD Sense Interruption Error）；②MCU 运行期间 200 ms 内检测到 3 次 ADC 模块故障，按优先级置 HODErrSts_CAN=0xB（HOD Generic system Error），并置 0x29F SWCLe_CentPushSwtSts=0x0、SWCFailSts=0x1；③连续 3 次 MAT 低边过流中断（电流 >20 A），置 HODErrSts_CAN=0x5（HOD Guard Interruption Error），并同时触发 MAT 短路/过流故障处理。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 分别注入 TOUCH 故障、ADC 故障计数、3 次低边过流中断，检查 0x237 信号输出及 MAT 短路/过流处理被触发。 |
| 覆盖需求 | 系统需求：SYS-0021<br>系统架构：FB01, FB04, FB05, SYS_INT_16 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00007 |
|---|---|
| 标题 | HOD 感应故障恢复 |
| 描述 | 在初始化完成且无 MAT 故障（MAT 短路、过流、开路）的前提下，检测到 TOUCH 故障后 200 ms 内 TOUCH 故障次数为 0，且检测到 ADC 模块故障后 200 ms 内故障次数小于 3 次时，故障管理模块应清除感应故障，置 HODErrSts_CAN=0x0（无其他故障时）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 感应故障后移除注入，200 ms 后 HODErrSts_CAN 恢复为 0x0；存在 MAT 故障时不恢复。 |
| 覆盖需求 | 系统需求：SYS-0022<br>系统架构：FB01, FB04 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00008 |
|---|---|
| 标题 | HOD 参数配置故障 |
| 描述 | 初始化完成后周期检测，连续 3 次写入感应采样的配置参数与回读参数不一致时，软件应重新初始化感应采样，故障管理模块应按优先级置 HODErrSts_CAN=0xB（HOD Generic system Error）、HODRespErr_CAN=0x1、HODSts_CAN=0x3，并记录 DTC B22E386。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 注入配置回读不一致 3 次，0x237 信号与 DTC 如上；2 次不触发。 |
| 覆盖需求 | 系统需求：SYS-0027<br>系统架构：FB01, FB04 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00009 |
|---|---|
| 标题 | HOD 参数配置故障恢复 |
| 描述 | 检测到 HOD 参数配置故障后，连续 200 ms 写入配置参数与回读参数一致时，故障管理模块应清除参数配置故障。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 参数配置故障后恢复一致性并保持 200 ms，故障清除。 |
| 覆盖需求 | 系统需求：SYS-0028<br>系统架构：FB01, FB04 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00010 |
|---|---|
| 标题 | CAN 报文接收超时故障 |
| 描述 | 初始化完成后周期检测，满足以下任一条件时，故障管理模块应按优先级置 HODErrSts_CAN=0xC（Communication Error），并记录 4.9.3 DTC 表对应的报文丢失 DTC：①连续 200 ms 未接收到 0x11E；②连续 200 ms 未接收到 0x13C；③连续 200 ms 未接收到 0x173；④连续 1 s 未接收到 0x238；⑤连续 5 s 未接收到 0x3B2；⑥连续 5 s 未接收到 0x3A9。超时计时自通信初始化完成（接收报文组启动）起开始，上电后一直未收到某报文同样按超时判定。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 逐个报文停发：未达超时门限（如 0x13C 停发 190 ms）不触发，达到门限（0x13C 停发 210 ms）时 HODErrSts_CAN=0xC 且对应丢失 DTC 置位；其余报文按各自门限同样验证。 |
| 覆盖需求 | 系统需求：SYS-0029<br>系统架构：FB01, FB03, SYS_EXT_07, SYS_EXT_08 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00026 |
|---|---|
| 标题 | CAN 报文 Checksum 故障 |
| 描述 | 初始化完成后，检测到 1 帧 0x13C 或 1 帧 0x238 Checksum 错误时，故障管理模块应按优先级置 HODErrSts_CAN=0xC（Communication Error），并记录 4.9.3 DTC 表对应的 CRC 错误 DTC；该错误帧按 HOD-SWRD-PHOENIX-COM-00005 丢弃。故障置位后，收到 1 帧 Checksum 正确的报文时判定 Checksum 恢复正确。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 只改变 0x13C（或 0x238）的 CRC 使其错误、计数器保持有效：注入 1 帧即 HODErrSts_CAN=0xC 且 CRC 错误 DTC 置位，该帧信号未生效。 |
| 覆盖需求 | 系统需求：SYS-0029<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00027 |
|---|---|
| 标题 | CAN 报文 Counter 故障 |
| 描述 | 初始化完成后，连续 5 帧 0x13C 或连续 5 帧 0x238 Counter 错误时，故障管理模块应按优先级置 HODErrSts_CAN=0xC（Communication Error），并记录 4.9.3 DTC 表对应的 Message Counter 错误 DTC。收到 1 帧 Counter 正确的报文时连续错误计数清零；故障置位后，连续收到 5 帧 Counter 正确的报文时判定 Counter 恢复正确。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | CRC 保持有效、只改变计数器：连续 4 帧计数器错误不触发，连续 5 帧触发 HODErrSts_CAN=0xC 且 Counter 错误 DTC 置位；发送 4 帧错误、1 帧正确、再 4 帧错误的序列，不触发本故障；故障后连续 5 帧正确时恢复，4 帧时不恢复。 |
| 覆盖需求 | 系统需求：SYS-0029<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00028 |
|---|---|
| 标题 | CAN 信号无效值故障 |
| 描述 | 初始化完成后，满足以下任一条件时，故障管理模块应按优先级置 HODErrSts_CAN=0xC（Communication Error），并记录 4.9.3 DTC 表对应的报文无效 DTC（如有）：①0x11E 连续 10 帧 VehSpdSts_Rdnt1=0x0 或连续 10 帧 VehSpd_Rdnt1=0x1FFF；②0x13C 连续 10 帧 VehStateDetailed=0xF；③0x238 连续 10 帧 StrWhlHeatPctSet=0x7F；④0x173 连续 10 帧 BackLiDutyCycCmd=0x7F。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 逐个信号注入无效值：连续 9 帧不触发，连续 10 帧时 HODErrSts_CAN=0xC 且对应 DTC 置位。 |
| 覆盖需求 | 系统需求：SYS-0029<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00029 |
|---|---|
| 标题 | 加热关断输出回读诊断 |
| 描述 | 加热禁能输出时，故障管理模块应周期回读高边与低边输出引脚电平；回读值与预期输出值不一致时重新禁能加热输出，连续 3 次禁能失败后按优先级置 HODErrSts_CAN=0xB（HOD Generic system Error）、HODRespErr_CAN=0x1、HODSts_CAN=0x3；检测到 1 次回读值与预期输出值一致时清除。 FDTI：<200 ms；FRTI：0x237 为 299 ms。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 加热禁能时强制 HS 或 LS 引脚回读为高电平：第 1、2 次不一致时重新禁能且不报故障，第 3 次后 HODErrSts_CAN=0xB、HODRespErr_CAN=0x1、HODSts_CAN=0x3；撤除后回读 1 次一致即清除。 |
| 覆盖需求 | 系统需求：SYS-0059<br>系统架构：FB01, FB05 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00011 |
|---|---|
| 标题 | UART 通信故障 |
| 描述 | 初始化完成后周期检测，检测到以下任一 UART 错误时，故障管理模块应置 0x7CC UARTErr=0x1（Error）并记录对应 DTC：连续 3 帧 UART 通信错误；UART 溢出错误；奇偶校验错误；帧错误；接收 FIFO 错误位；接收帧结束字节非 0xFE；Checksum 错误；从节点响应超时。UART 0x11 响应超时（28 ms）或校验和错误时，还应丢弃该帧，按优先级置 0x237 HODErrSts_CAN=0xC（Communication Error），并置 0x29F SWCLe_CentPushSwtSts=0x0、SWCFailSts=0x1。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 通过 UART 干扰工具逐项注入错误，0x7CC UARTErr=0x1，左/右开关对应 DTC 置位；0x11 响应超时或校验和错误时 HODErrSts_CAN=0xC、SWCLe_CentPushSwtSts=0x0、SWCFailSts=0x1。 |
| 覆盖需求 | 系统需求：SYS-0029<br>系统架构：FB01, FB06, SYS_INT_14 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00012 |
|---|---|
| 标题 | 通信故障恢复 |
| 描述 | 任一通信故障发生后，同时满足以下条件时，故障管理模块应清除通信故障：①接收到 0x11E、0x13C、0x173、0x238、0x3B2、0x288、0x3A9 CAN 报文；②接收到 UART 0x11、0x21 报文且 PID 正确；③0x13C、0x238 Checksum 与 Counter 均正确；④0x11E VehSpdSts_Rdnt1≠0x0 且 VehSpd_Rdnt1≠0x1FFF；⑤0x13C VehStateDetailed≠0xF；⑥0x238 StrWhlHeatPctSet≠0x7F 且 0x173 BackLiDutyCycCmd≠0x7F。只满足部分条件时通信故障保持。满足条件②时置 0x7CC UARTErr=0x0。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 通信故障后恢复全部报文与有效值，HODErrSts_CAN 不再为 0xC、UARTErr=0x0；只恢复部分报文时 HODErrSts_CAN 保持 0xC。 |
| 覆盖需求 | 系统需求：SYS-0030<br>系统架构：FB01, FB03, FB06 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00013 |
|---|---|
| 标题 | 加热模块正常判定 |
| 描述 | 初始化完成后周期检测，同时满足以下条件时，故障管理模块应置 0x237 StrWhlHeatErr=0x0，StrWhlTempInfo 实时反馈 MAT 温度，并置 0x7CC MATOpenErr_Zone1=0x0、StrWhlHeat_ShortGNDErr=0x0：①连续 200 ms MAT 温度 <65 ℃；②感应过程中（单感应及分时复用感应）未检测到 A6 的 I>16000 且 Q<100；③感应过程中未检测到 A6 的 I<100 且 Q<100；④加热过程中未检测到 MAT 高边过流中断；⑤未检测到连续 3 次 MAT 低边过流中断；⑥连续 200 ms A2 电压处于 [0.38 V, 4.87 V)。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 故障管理 |
| 验证标准 | 无故障工况 StrWhlHeatErr=0x0 且 0x7CC 标志为 0；逐项注入后不再为正常。 |
| 覆盖需求 | 系统需求：SYS-0034<br>系统架构：FB01, FB05, SYS_EXT_01, SYS_EXT_03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00014 |
|---|---|
| 标题 | StrWhlHeatErr 优先级仲裁 |
| 描述 | 当多个加热相关故障同时存在时，故障管理模块应从高优先级向低优先级判断，按识别到的最高优先级故障设置 0x237 StrWhlHeatErr（优先级见 4.9.3 加热故障优先级表）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 故障管理 |
| 验证标准 | 同时注入 MAT 短路与过温，StrWhlHeatErr=0x2；短路恢复后输出 0x5。同时注入 MAT 开路与 NTC 开路，输出 0x1。 |
| 覆盖需求 | 系统需求：SYS-0034<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00015 |
|---|---|
| 标题 | MAT 开路故障 |
| 描述 | 在感应过程中（单感应及分时复用感应）连续 30 ms 检测到 A6 的 I<100 且 Q<100 时，故障管理模块应：置 0x237 StrWhlHeatErr=0x2、StrWhlHeatSts=0x0；按优先级置 HODErrSts_CAN=0x5、HODRespErr_CAN=0x1、HODSts_CAN=0x3；置 0x7CC MATOpenErr_Zone1=0x1；禁能加热功能；记录 DTC B22C013。以 10 ms 为周期连续 3 次未检测到上述条件时清除本故障。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 故障管理 |
| 验证标准 | 断开 MAT 连接，I<100 且 Q<100 持续 30 ms 后上述信号与 DTC 置位、加热停止，持续 20 ms 不触发；恢复连接后连续 3 个 10 ms 周期正常，故障清除。 |
| 覆盖需求 | 系统需求：SYS-0035<br>系统架构：FB01, FB05, SYS_EXT_01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00016 |
|---|---|
| 标题 | MAT 短路/过流故障 |
| 描述 | 满足以下任一条件时，故障管理模块应：置 0x237 StrWhlHeatErr=0x1、StrWhlHeatSts=0x0；按优先级置 HODErrSts_CAN=0x5、HODRespErr_CAN=0x1、HODSts_CAN=0x3；置 0x7CC StrWhlHeat_ShortGNDErr=0x1；禁能加热功能；记录 DTC B22C111：①MAT 短路：感应过程中（单感应及分时复用感应）连续 30 ms 检测到 A6 的 I>16000 且 Q<100；②MAT 过流：连续 3 次 MAT 低边过流中断，且检测到 A6 的 I>16000 且 Q<100。满足条件①时感应采样的错误状态（对应系统需求中的 BPFF、OCSEN、TX1F、TX2F）置位，同时置 0x7CC SensorErr=0x1（Error）。以 10 ms 为周期连续 3 次未检测到上述条件时清除本故障。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 使 I>16000 且 Q<100 保持 30 ms，及在该条件下注入 3 次低边过流，分别检查信号、DTC 与加热禁能，短路时 SensorErr=0x1；持续 20 ms 或仅 2 次过流不触发；撤除后连续 3 个 10 ms 周期正常，故障清除。 |
| 覆盖需求 | 系统需求：SYS-0036, SYS-0021<br>系统架构：FB01, FB05, SYS_EXT_01, SYS_INT_16 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00017 |
|---|---|
| 标题 | 加热过温与 NTC 开短路故障 |
| 描述 | 初始化完成后周期检测，满足以下任一条件时，故障管理模块应置 StrWhlHeatSts=0x0、按优先级置 HODErrSts_CAN=0x7（Heating Error）并禁用加热功能：①连续 200 ms MAT 温度 ≥65 ℃（StrWhlTempInfo 实时反馈，关断 A3）；②连续 200 ms A2 电压 ≥4.87 V（NTC 开路，StrWhlTempInfo 输出无效值，0x7CC NTC_OpenErr=0x1，DTC B22B013）；③连续 200 ms A2 电压 ≤0.3 V（NTC 短路，StrWhlTempInfo 输出无效值，0x7CC NTC_ShortGNDErr=0x1，DTC B22B111）。以上三种情况均属加热过温故障，按优先级置 StrWhlHeatErr=0x5。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 故障管理 |
| 验证标准 | 分别加热 MAT 至 66 ℃、断开 NTC、短接 NTC 并保持 200 ms，检查信号、DTC 与加热禁用。 |
| 覆盖需求 | 系统需求：SYS-0037<br>系统架构：FB01, SYS_EXT_03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00018 |
|---|---|
| 标题 | 加热过温与 NTC 故障恢复 |
| 描述 | 在初始化完成且无 MAT 故障的前提下，已确认加热过温故障后：连续 200 ms A2 电压处于 [0.38 V, 4.87 V) 时，故障管理模块应置 0x7CC NTC_OpenErr=0x0、NTC_ShortGNDErr=0x0；同时满足连续 200 ms MAT 温度 <35 ℃ 时，清除加热过温故障，加热功能按加热开启条件恢复。由 NTC 开路或短路引起的加热过温故障按相同条件恢复。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 故障管理 |
| 验证标准 | 过温后降温至 34 ℃ 保持 200 ms，故障清除；36 ℃ 时不清除；NTC 恢复连接后 NTC 标志清零。仅 NTC 开路或短路后恢复连接：A2 电压正常 200 ms 后 NTC 标志清零，MAT 温度 <35 ℃ 保持 200 ms 后加热恢复。 |
| 覆盖需求 | 系统需求：SYS-0038<br>系统架构：FB01, SYS_EXT_03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00019 |
|---|---|
| 标题 | SWC 硬线故障 |
| 描述 | SWC 模块上电且初始化完成后周期检测，满足以下任一条件时，故障管理模块应置 0x29F SWCFailSts=0x1（Fail）、按优先级置 0x237 HODErrSts_CAN=0xD（Left SWC Error），并记录对应 DTC：①连续 150 ms C1 电压为 1.1±0.3 V（对地短路，并置 0x7CC SWCShortGNDErr=0x1）；②连续 150 ms C1 电压为 5±0.3 V（对电源短路/开路，并置 0x7CC SWCOpenErr=0x1）；③连续 150 ms C1 电压 <2.1 V 或 >3.63 V（不含①②）；④连续 30 s±3 s C1 电压为 2.1±0.3 V。条件①②时，左右开关全部按键信号（0x29F SWCLe_/SWCRi_ Le/Cent/Ri/Up/DwnPushSwtSts 与 0x04D SWCLe_/SWCRi_ BarBtm/BarTopPressed）强制为 0x0（Not Pressed）；条件③④时，左开关全部按键信号强制为 0x0。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 分别将 C1 对地短路、对电源短路、置 1.5 V、保持 2.1 V 30 s，检查 SWCFailSts、HODErrSts_CAN=0xD、0x7CC 标志与 DTC；前两种情况左右开关全部按键输出 0x0，后两种情况左开关全部按键输出 0x0、右开关按键正常输出。 |
| 覆盖需求 | 系统需求：SYS-0039<br>系统架构：FB01, FB06, SYS_EXT_09 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00020 |
|---|---|
| 标题 | SWC 按键卡滞故障 |
| 描述 | 持续 30 s±3 s 检测到 UART 上报某按键为 0x1（Pressed）时（左：SWCLe_Up/Le/Dwn/Ri/CentPushSwtSts、SWCLe_BarTopPressed、SWCLe_BarBtmPressed、SWCLe_EPSWPushSwt1Sts、SWCLe_EPSEPushSwt1Sts；右：SWCRI_Up/Le/Dwn/Ri/CentPushSwtSts、SWCRI_BarTopPressed、SWCRI_BarBtmPressed），故障管理模块应置 0x29F SWCFailSts=0x1、记录对应卡滞 DTC，并仅将触发故障的按键 CAN 信号强制为 0x0；左开关卡滞置 0x237 HODErrSts_CAN=0xD（Left SWC Error），右开关卡滞置 0xE（Right SWC Error）（按优先级）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 模拟单键 UART Pressed 持续 33 s，对应 CAN 信号被屏蔽、SWCFailSts=0x1、HODErrSts_CAN=0xD/0xE、DTC 置位；27 s 内松开不触发。 |
| 覆盖需求 | 系统需求：SYS-0039<br>系统架构：FB01, FB06 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00021 |
|---|---|
| 标题 | SWC 物理通道异常与 UART 信号无效故障 |
| 描述 | 满足以下任一条件时，故障管理模块应置 0x29F SWCFailSts=0x1 并记录对应 DTC：①持续 30 s±3 s UART 上报 SWCRI_ADPhySts=0x1（Pressed）；②UART 上报 SWCRI_ADPhySts=0x2（Abnormal）；③UART 0x11 中 SWCLe_CentPushSwtSts、SWCLe_BarTopPressed、SWCLe_BarBtmPressed 或 SWCLe_CentPushSwtSts_1=0x2（Invalid）；④右开关 SWCRI_BarTopPressed=0x2（Invalid）或 SWCRI_ADPhySts=0x2（Abnormal）。条件①②置 HODErrSts_CAN=0xE 并屏蔽右开关全部按键。条件③④按 UART 0x11 / 0x21 判定，按键输出保持上一状态。⑤UART 0x11 校验正确且 SWCLe_CentPushSwtSts=0x3（Stuck）时，按优先级置 HODErrSts_CAN=0xD，并置 0x29F SWCLe_CentPushSwtSts=0x0、SWCFailSts=0x1。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 按条件逐项注入 UART 信号值，检查 SWCFailSts、HODErrSts_CAN 与 DTC。 |
| 覆盖需求 | 系统需求：SYS-0039<br>系统架构：FB01, FB06 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00022 |
|---|---|
| 标题 | SWC 故障恢复 |
| 描述 | SWC 模块故障的恢复条件：①硬线故障：以 20 ms 为周期连续 10 次检测到 C1 电压处于正常区间（左侧物理按键卡滞为以 10 ms 为周期连续 3 次）；②按键卡滞、按键信号无效与中央键 Stuck：收到对应 UART 按键信号=0x0（Not pressed）；③右侧物理通道异常：收到 SWCRI_ADPhySts=0x0（Not pressed）。全部 SWC 故障恢复后置 SWCFailSts=0x0，按键信号恢复按 UART 输出；DTC 按 HOD-SWRD-PHOENIX-DIAG-00025 的老化规则处理。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 逐项注入 SWC 硬线故障、按键卡滞、ADPhySts=0x2、UART 信号无效后撤除故障，满足对应恢复条件前 SWCFailSts 保持 0x1，满足后回到 0x0 且按键信号恢复正常输出，DTC 状态变为历史故障。 |
| 覆盖需求 | 系统需求：SYS-0039<br>系统架构：FB01, FB06 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00023 |
|---|---|
| 标题 | SWC 供电短路故障 |
| 描述 | SWC 模块上电且初始化完成后周期检测，连续 200 ms 检测到 C4 电压 ≤0.5 V 时，故障管理模块应：置 0x7CC SWCPower_ShortGNDErr=0x1；置 0x29F SWCFailSts=0x1 及左右开关 Up/Dwn/Cent/Le/Ri 按键信号为 0x0；置 0x04D SWCLeSts=0x1、SWCRiSts=0x1 及 SWCLe_/SWCRi_ BarTop/BarBtmPressed=0x0。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | C4 对地短路 200 ms，检查 0x7CC、0x29F、0x04D 信号；150 ms 不触发。 |
| 覆盖需求 | 系统需求：SYS-0040<br>系统架构：FB01, FB06, SYS_EXT_12 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00024 |
|---|---|
| 标题 | SWC 供电短路故障恢复 |
| 描述 | 检测到 SWC 供电短路故障后，连续 200 ms 检测到 C4 电压 >0.5 V 时，故障管理模块应置 0x7CC SWCPower_ShortGNDErr=0x0。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 故障管理 |
| 验证标准 | 去除短路保持 200 ms，SWCPower_ShortGNDErr=0x0。 |
| 覆盖需求 | 系统需求：SYS-0012<br>系统架构：FB01, FB06, SYS_EXT_12 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-DIAG-00025 |
|---|---|
| 标题 | DTC 管理 |
| 描述 | 故障管理模块应按 4.9.3 DTC 表记录与上报 DTC：DTC 状态位符合 ISO 14229-1；扩展数据记录 0x01 包含发生计数、时间戳（年/月/日/时/分/秒）、里程、低压蓄电池电压、车速（依次取自 0x3B2、0x3A9、0x288、0x11E）；电源过压、欠压时分别记录 B000117、B000116。DTC 确认、老化与清除策略：故障去抖由各故障需求规定的检测时间完成，故障管理模块上报一次失败即置 testFailed；确认阈值为 1 个操作循环；故障消失后连续 40 个操作循环未再出现时老化清除；DTC 状态与扩展数据在进入休眠前及清除 DTC 时写入 NVM。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | DIAG |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 故障管理 |
| 验证标准 | 逐个触发故障，通过 19 02 读取 DTC 及状态，通过 19 06 读取扩展数据，内容正确；14 FF FF FF 后 DTC 清除。 |
| 覆盖需求 | 系统需求：SYS-0042<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

## 4.10 功能通信Feature Communication

### 4.10.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "通信" as M <<main>>
rectangle "整车 CAN FD" as I0
I0 --> M : 接收报文
rectangle "左 / 右 SWC 模块" as I1
I1 --> M : UART 应答
rectangle "电源管理" as I2
I2 --> M : 通信允许
rectangle "网络管理" as I3
I3 --> M : 通信请求
rectangle "MCU管理" as I4
I4 --> M : 报文初值
rectangle "各应用功能" as I5
I5 --> M : 待发送信号
rectangle "整车 CAN FD " as O0
M --> O0 : 发送报文
rectangle "左 / 右 SWC 模块 " as O1
M --> O1 : UART 帧头与数据
rectangle "各应用功能 " as O2
M --> O2 : 接收信号
rectangle "故障管理" as O3
M --> O3 : 通信错误
@enduml
```

Figure: 通信功能关联 / Communication feature context

### 4.10.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| MCU_CAN_RX | CAN_input | / | / | CAN 收发器接收数据 RXD（B2 / B4） | HW CAN 收发器 | 通信 |
| MCU_RX1 | UART_input | / | / | 左 SWC UART 接收（C7） | HW SWC 接口电路 | 通信 |
| MCU_RX2 | UART_input | / | / | 右 SWC UART 接收（C2） | HW SWC 接口电路 | 通信 |
| ZONE_13C_CRC | CAN_signal | [0 - 255] | / | 0x13C E2E CRC | CAN 0x13C | 通信 |
| ZONE_13C_MsgCntr | CAN_signal | [0 - 14] | / | 0x13C E2E 计数器 | CAN 0x13C | 通信 |
| ZONE_238_CRC | CAN_signal | [0 - 65535] | / | 0x238 E2E CRC | CAN 0x238 | 通信 |
| ZONE_238_MsgCntr | CAN_signal | [0 - 255] | / | 0x238 E2E 计数器 | CAN 0x238 | 通信 |
| VC_Data_5E0_Payload | CAN_signal | 6 字节 | / | 0x5E0 报文数据，应用功能不使用 | CAN 0x5E0 | 通信 |
| BCU_11E | CAN_frame | 8 字节 | / | 周期 20 ms；信号明细见 4.9.2、4.12.2 | CAN 0x11E | 通信 |
| ZONE_13C | CAN_frame | 8 字节 | / | 周期 20 ms；信号明细见 4.9.2 | CAN 0x13C | 通信 |
| ZONE_173 | CAN_frame | 24 字节 | / | 周期 20 ms；信号明细见 4.7.2、4.9.2 | CAN 0x173 | 通信 |
| ZONE_238 | CAN_frame | 64 字节 | / | 周期 100 ms；信号明细见 4.4.2～4.6.2、4.9.2 | CAN 0x238 | 通信 |
| ZONE_288 | CAN_frame | 64 字节 | / | 周期 100 ms；信号明细见 4.9.2 | CAN 0x288 | 通信 |
| ZONE_3A9 | CAN_frame | 8 字节 | / | 周期 1000 ms；信号明细见 4.9.2 | CAN 0x3A9 | 通信 |
| ZONE_3B2 | CAN_frame | 8 字节 | / | 周期 1000 ms；信号明细见 4.9.2 | CAN 0x3B2 | 通信 |
| VC_Data_5E0 | CAN_frame | 8 字节 | / | 周期 50 ms；应用功能不使用 | CAN 0x5E0 | 通信 |
| NM_ZONE_FTM | CAN_frame | 8 字节 | / | 网络管理报文，见 4.13.2 | CAN 0x505 | 通信 |
| DIAG_REQ_SWC | CAN_frame | 64 字节 | / | 诊断与刷写请求，见 4.11.2、4.12.2 | CAN 0x62A | 通信 |
| DIAG_REQ_AllECU | CAN_frame | 8 字节 | / | 功能寻址诊断请求，见 4.11.2 | CAN 0x601 | 通信 |
| UART 0x11 帧 | UART_frame | / | / | 左开关按键状态应答，信号明细见 4.7.2 | UART 0x11 | 通信 |
| UART 0x21 帧 | UART_frame | / | / | 右开关按键状态应答，信号明细见 4.7.2 | UART 0x21 | 通信 |
| UART 0x1A 帧 | UART_frame | / | / | 左开关软件版本应答 | UART 0x1A | 通信 |
| UART 0x2A 帧 | UART_frame | / | / | 右开关软件版本应答 | UART 0x2A | 通信 |
| 通信请求 | 内部接口 | [0 - 1] | / | 1 允许应用报文通信，0 总线休眠，停止发送应用报文 | 网络管理 | 通信 |
| CAN 收发允许 | 内部接口 | [0 - 1] | / | 供电过低 / 过高时为 0，停止收发 CAN 报文 | 电源管理 | 通信 |
| 报文初值 | 内部接口 | / | / | 初始化期间各发送信号的初始值 | MCU管理 | 通信 |

Table: 通信功能输入 / Communication feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| MCU_CAN_TX | CAN_output | / | / | 发送到 CAN 收发器的数据 TXD（B2 / B4） | 通信 | HW CAN 收发器 |
| MCU_TX1 | UART_output | / | / | 左 SWC UART 发送（C3） | 通信 | HW SWC 接口电路 |
| MCU_TX2 | UART_output | / | / | 右 SWC UART 发送（C6） | 通信 | HW SWC 接口电路 |
| HOD_237_CRC | CAN_signal | [0 - 65535] | / | 0x237 E2E CRC | 通信 | CAN 0x237 |
| HOD_237_MsgCntr | CAN_signal | [0 - 255] | / | 0x237 E2E 计数器 | 通信 | CAN 0x237 |
| SWC_29F_CRC | CAN_signal | [0 - 255] | / | 0x29F E2E CRC | 通信 | CAN 0x29F |
| SWC_29F_MsgCntr | CAN_signal | [0 - 14] | / | 0x29F E2E 计数器 | 通信 | CAN 0x29F |
| SWC_237 | CAN_frame | 24 字节 | / | 周期 100 ms；信号明细见 4.4.2、4.5.2、4.9.2 | 通信 | CAN 0x237 |
| SWC_29F | CAN_frame | 8 字节 | / | 周期 20 ms；信号明细见 4.7.2、4.9.2 | 通信 | CAN 0x29F |
| SWC_4D | CAN_frame | 8 字节 | / | 周期 10 ms；信号明细见 4.7.2 | 通信 | CAN 0x04D |
| HOD_Info_02 | CAN_frame | 64 字节 | / | 周期 50 ms；调试与故障标志信号，明细见各功能输出表 | 通信 | CAN 0x7CC |
| NM_SWC | CAN_frame | 8 字节 | / | 网络管理报文，见 4.13.2 | 通信 | CAN 0x52A |
| DIAG_RESP_SWC | CAN_frame | 64 字节 | / | 诊断与刷写响应，见 4.11.2、4.12.2 | 通信 | CAN 0x6AA |
| UART 0x10 帧 | UART_frame | / | / | 发送到左开关的背光占空比与电源模式 | 通信 | UART 0x10 |
| UART 0x20 帧 | UART_frame | / | / | 发送到右开关的背光占空比与电源模式 | 通信 | UART 0x20 |
| UART 0x1E 帧 | UART_frame | / | / | 发送到左开关的按键阈值 | 通信 | UART 0x1E |
| UART 0x2E 帧 | UART_frame | / | / | 发送到右开关的按键阈值 | 通信 | UART 0x2E |
| 通信错误 | 内部接口 | / | / | CAN 报文超时、Checksum、Counter 错误，以及 UART 错误的检测结果 | 通信 | 故障管理 |

Table: 通信功能输出 / Communication feature outputs

### 4.10.3 功能需求Feature Requirements

| 需求ID | HOD-SWRD-PHOENIX-COM-00001 |
|---|---|
| 标题 | CAN FD 通信 |
| 描述 | 通信模块应按 CAN FD 通信矩阵 NT3_NIO_CANFD_info_V_3_6_0 中节点 SWC 的定义收发报文，物理层符合 ISO 11898-5、数据链路层符合 ISO 11898-1，仲裁段位速率 500 kbit/s、数据段 2 Mbit/s（BRS 开启），位速率误差 ±0.1%，采样点均为 80%；网络管理报文 0x52A / 0x505 为经典 CAN 帧，其余报文为 CAN FD 帧；在电源管理模块禁止通信时停止收发。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 通信 |
| 验证标准 | CANoe 加载通信矩阵进行一致性测试：报文 ID、长度、信号布局、位速率符合矩阵；通信关闭条件下无收发。 |
| 覆盖需求 | 系统需求：SYS-0041<br>系统架构：FB01, FB03, SYS_EXT_07, SYS_EXT_08, SYS_INT_04, SYS_INT_05 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-COM-00002 |
|---|---|
| 标题 | CAN 报文周期发送 |
| 描述 | 通信模块应按以下周期发送报文：0x237 100 ms、0x29F 20 ms、0x04D 10 ms、0x7CC 50 ms；周期误差符合 NT3_CAN_Networking_Specification。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 通信 |
| 验证标准 | CANoe 统计各报文周期，平均值与抖动符合要求。 |
| 覆盖需求 | 系统需求：SYS-0041<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-COM-00003 |
|---|---|
| 标题 | CAN 报文接收与超时监控 |
| 描述 | 通信模块应接收 0x11E、0x13C、0x173、0x238、0x288、0x3A9、0x3B2、0x5E0 报文并解析信号，按故障管理模块要求的门限（0x11E/0x13C/0x173 200 ms，0x238 1 s，0x3B2/0x3A9 5 s）监控接收超时并上报。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 通信 |
| 验证标准 | 停发各报文，超时门限到达时上报超时；恢复后超时清除。 |
| 覆盖需求 | 系统需求：SYS-0041, SYS-0029<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-COM-00004 |
|---|---|
| 标题 | 发送报文 E2E 保护 |
| 描述 | 通信模块应对发送报文计算并填充 CRC 与报文计数器：①0x29F 按 E2E Profile 1 保护（NIO-TS-0000013）：CRC 采用 CRC-8-SAE J1850（多项式 0x1D，初值与异或值均为 0xFF），计算时先纳入 16 bit DataID（取报文 ID 0x029F，先低字节后高字节，DataIDMode 为 BOTH，DataID 不随报文发送），再纳入除 CRC 字节外的全部数据字节；SWC_29F_MsgCntr 为 4 bit，初值 0，每发送一帧加 1，达到 14（0xE）后下一帧回到 0。②0x237（HOD_237_CRC 16 bit、HOD_237_MsgCntr 8 bit，24 字节）超出 Profile 1 适用的 8 字节范围，按 E2E Profile 5 保护：CRC-16-CCITT-FALSE（多项式 0x1021，初值 0xFFFF），计算时纳入 16 bit DataID 0x0237，保护长度 24 字节；CRC 位于字节 0～1，HOD_237_MsgCntr 位于字节 2，每发送一帧加 1（0～255 循环）。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 通信 |
| 验证标准 | 先用示例向量核对 CRC 算法：DataID 0x123、数据全 0 时，计数器 0 的 CRC 为 0xB0，计数器 1 的 CRC 为 0xED。再抓取 0x29F，按上述配置计算的 CRC 与报文内容一致，计数器 0→14 连续递增后回到 0；抓取 0x237，按 Profile 5（CRC-16-CCITT-FALSE、DataID 0x0237、24 字节）计算的 CRC 与报文一致，计数器 0→255 连续递增后回到 0。 |
| 覆盖需求 | 系统需求：SYS-0041, SYS-0059<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-COM-00005 |
|---|---|
| 标题 | 接收报文 E2E 校验 |
| 描述 | 通信模块应对接收报文执行 E2E 校验：①0x13C 按 E2E Profile 1 校验（NIO-TS-0000013）：CRC-8-SAE J1850（多项式 0x1D，初值与异或值 0xFF），DataID 0x013C，ZONE_13C_MsgCntr 为 4 bit（0～14）；校验参数 MaxDeltaCounterInit=3、MaxNoNewOrRepeatedData=2、SyncCounterInit=1；校验结果为 OK 或 OKSOMELOST 时接收该帧，为 WRONGCRC、REPEATED、WRONGSEQUENCE 或 SYNC 时丢弃该帧并上报故障管理模块。②0x238（ZONE_238_CRC 16 bit、ZONE_238_MsgCntr 8 bit）执行 CRC 与计数器校验，按 E2E Profile 5 校验：CRC-16-CCITT-FALSE（多项式 0x1021，初值 0xFFFF），DataID 0x0238，保护长度 64 字节，ZONE_238_MsgCntr 为 8 bit（0～255），MaxDeltaCounter=3。③0x5E0 按 E2E Profile 1 校验（DataID 0x05E0），应用功能不使用其数据。Checksum 错误与连续 Counter 错误的故障判定见 HOD-SWRD-PHOENIX-DIAG-00026、HOD-SWRD-PHOENIX-DIAG-00027；校验失败帧的信号不得用于功能判定。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 通信 |
| 验证标准 | 对 0x13C 分别注入 CRC 错误帧、计数器重复帧、计数器跳变大于 3 的帧，检查该帧被丢弃、信号未生效且错误被上报；计数器跳变 2 或 3（丢帧）时该帧被接收。对 0x238 按 Profile 5（DataID 0x0238、64 字节、MaxDeltaCounter=3）注入相同类型的错误帧，结果相同。 |
| 覆盖需求 | 系统需求：SYS-0041, SYS-0029<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-COM-00006 |
|---|---|
| 标题 | UART 物理参数 |
| 描述 | 通信模块应以 19200 bit/s、8 数据位、1 停止位、奇校验与左右 SWC 进行 UART 通信。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 通信 |
| 验证标准 | 示波器/逻辑分析仪测量位宽与帧格式符合参数。 |
| 覆盖需求 | 系统需求：SYS-0041<br>系统架构：FB01, FB06, SYS_EXT_10, SYS_EXT_11, SYS_EXT_14, SYS_EXT_15, SYS_INT_14 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-COM-00007 |
|---|---|
| 标题 | UART 帧格式与校验 |
| 描述 | 通信模块应按 UART 帧格式收发：BYTE0 起始字节 0xAA，BYTE1 PID（低 6 位为 ID，P0=ID0⊕ID1⊕ID2⊕ID4，P1=¬(ID1⊕ID3⊕ID4⊕ID5)），BYTE2～BYTE9 数据段，BYTE10 校验和（起始字节+PID+数据段作带进位加法，结果≥256 时减 255，最终取反），BYTE11 结束字节 0xFE；接收时按相同算法校验（和与校验字节相加为 0xFF 为正确）。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 通信 |
| 验证标准 | 对全部报文 ID 计算 PID 与校验和并与 UART 矩阵比对；注入错误校验和/结束字节，接收方判定错误。 |
| 覆盖需求 | 系统需求：SYS-0041<br>系统架构：FB01, FB06 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-COM-00008 |
|---|---|
| 标题 | UART 主节点调度 |
| 描述 | 通信模块作为 UART 主节点应控制全部报文调度：帧头始终由 HOD 发送，SWC 不主动发送帧头；正常工作期间以 20 ms 周期调度 0x10、0x11（左）与 0x20、0x21（右），应答由报文发送方填充，事件报文 0x1A、0x2A、0x1E、0x2E 按 SWC 模块请求调度。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 通信 |
| 验证标准 | UART 抓包确认各报文周期 20 ms±1 ms，帧头均由 HOD 发出。 |
| 覆盖需求 | 系统需求：SYS-0041, SYS-0002<br>系统架构：FB01, FB06, SYS_INT_14 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-COM-00009 |
|---|---|
| 标题 | UART 接收错误监控 |
| 描述 | 通信模块应检测 UART 溢出、奇偶校验、帧、接收 FIFO 错误，以及 PID 错误、校验和错误、结束字节非 0xFE、从节点响应超时，并分左右开关上报故障管理模块；错误帧数据不得用于按键识别。从节点响应超时时间为 28 ms（自帧头发送起）。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | COM |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 通信 |
| 验证标准 | 逐项注入 UART 错误，检查上报类型正确，按键输出不受错误帧影响。 |
| 覆盖需求 | 系统需求：SYS-0029, SYS-0041<br>系统架构：FB01, FB06 |
| 发布计划 | B样 |

## 4.11 功能诊断服务Feature UDS Service

### 4.11.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "诊断服务" as M <<main>>
rectangle "诊断仪" as I0
I0 --> M : 0x62A / 0x601
rectangle "故障管理" as I1
I1 --> M : DTC
rectangle "非易失存储" as I2
I2 --> M : DID 数据
rectangle "诊断仪 " as O0
M --> O0 : 0x6AA
rectangle "非易失存储 " as O1
M --> O1 : 写入数据
rectangle "引导程序" as O2
M --> O2 : 编程会话请求
@enduml
```

Figure: 诊断服务功能关联 / UDS service feature context

### 4.11.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| DIAG_REQ_SWC | CAN_signal | 64 字节 | / | 物理寻址诊断请求 | CAN 0x62A | 诊断服务 |
| DIAG_REQ_AllECU | CAN_signal | 8 字节 | / | 功能寻址诊断请求 | CAN 0x601 | 诊断服务 |
| DTC 数据 | 内部接口 | / | / | DTC 状态与扩展数据 | 故障管理 | 诊断服务 |
| DID 读取数据 | 内部接口 | / | / | 供 0x22 读取的 DID 数据 | 非易失存储 | 诊断服务 |

Table: 诊断服务功能输入 / UDS service feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| DIAG_RESP_SWC | CAN_signal | 64 字节 | / | 诊断响应 | 诊断服务 | CAN 0x6AA |
| 编程会话请求 | 内部接口 | [0 - 1] | / | 收到 10 02 时请求进入引导程序 | 诊断服务 | 引导程序 |
| DID 写入数据 | 内部接口 | / | / | 通过 0x2E 写入的 DID 数据 | 诊断服务 | 非易失存储 |

Table: 诊断服务功能输出 / UDS service feature outputs

### 4.11.3 功能需求Feature Requirements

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

Table: 诊断服务表 / UDS services

| 需求ID | HOD-SWRD-PHOENIX-UDS-00001 |
|---|---|
| 标题 | 诊断通信寻址 |
| 描述 | 诊断服务模块应基于 DoCAN 实现诊断通信：物理请求 ID 0x62A，功能请求 ID 0x601，响应 ID 0x6AA；网络层参数：N_As/N_Ar 70 ms，N_Bs 1000 ms，N_Cr 1000 ms，N_Br、N_Cs <70 ms；Block Size 0；STmin APP 模式 20 ms、Bootloader 模式 0 ms。 |
| 类型 | Interface |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | UDS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 诊断服务 |
| 验证标准 | 诊断仪物理/功能寻址请求均能得到正确响应；多帧传输时 FC 帧 BS、STmin 符合要求。 |
| 覆盖需求 | 系统需求：SYS-0042<br>系统架构：FB01, FB03, SYS_EXT_07, SYS_EXT_08 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-UDS-00002 |
|---|---|
| 标题 | 诊断服务支持 |
| 描述 | 诊断服务模块应按 4.11.3 诊断服务表支持诊断服务、子功能、会话与安全等级，不支持的服务/子功能返回相应否定响应码（NRC）；SPRMIB 抑制正响应按 NT3_General_UDS_Diagnostic_Specification 执行。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | UDS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 诊断服务 |
| 验证标准 | 按服务表逐项执行正/负测试，响应与会话、安全等级限制一致。 |
| 覆盖需求 | 系统需求：SYS-0042<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-UDS-00003 |
|---|---|
| 标题 | 应用层时间参数 |
| 描述 | 诊断服务模块应满足应用层时间参数：P2Server ≤50 ms，P2*Server ≤2000 ms，S3Server 5000 ms（非默认会话无请求 5 s 后回到默认会话），P4Server ≤300 s；ECU 复位时间小于 1 s 时 0x11 正响应不携带 reset_time 参数。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | UDS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 诊断服务 |
| 验证标准 | 测量响应时间与会话超时，满足参数要求。 |
| 覆盖需求 | 系统需求：SYS-0042<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-UDS-00004 |
|---|---|
| 标题 | DID 读写 |
| 描述 | 诊断服务模块应支持 0x22 读取以下 DID：0xF110 硬件号（11）、0xF111 硬件基线号（2）、0xF118 软件号（11）、0xF119 软件基线号（2）、0xF010 刷写次数（4）、0xF15B 读取指纹（12）、0xF186 当前会话（1）、0xF18A 供应商代码（8）、0xF18B 生产日期（3）、0xF19E 诊断数据库版本（3）、0xF150 Bootloader 版本（10）、0xF18C ECU 序列号（12）、0xF193 供应商硬件号（9）、0xF195 供应商软件号（10）；支持 0x2E 写入 0xF15A 写指纹（12）。产线数据写入（0x3715 序列号、0x3756 PCBA 激光码）见 HOD-SWRD-PHOENIX-MCU-00009。固定 DID 取值：0xF118 为客户软件零件号（如“P0463045 AA”）、0xF119 为软件基线号（如“01”）、0xF18A 为供应商代码“V92242”、0xF195 按 HOD-SWRD-PHOENIX-SYS-00001 编码、0xF19E 为诊断数据库版本；0xF110、0xF111、0xF150、0xF193 取自 Bootloader 固定存储区。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | UDS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 诊断服务 |
| 验证标准 | 逐个读取 DID，长度与格式正确；写入 0xF15A 后读取 0xF15B 内容一致。 |
| 覆盖需求 | 系统需求：SYS-0042<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-UDS-00005 |
|---|---|
| 标题 | 安全访问 |
| 描述 | 诊断服务模块应支持安全访问 Level 2（27 03/04）与 Level 4（27 07/08）。种子与密钥均为 4 字节，算法按客户安全访问规范；连续 3 次密钥错误后拒绝该等级的访问请求 10 s（NRC 0x36 / 0x37），Level 2 的失败计数掉电保持。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | UDS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 诊断服务 |
| 验证标准 | 使用正确密钥解锁成功；错误密钥返回 NRC 0x35，第 3 次错误后返回 NRC 0x36，10 s 内再次请求种子返回 NRC 0x37，10 s 后可重新请求；Level 2 锁定期间下电再上电，锁定状态保持。 |
| 覆盖需求 | 系统需求：SYS-0042<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-UDS-00006 |
|---|---|
| 标题 | DTC 诊断服务 |
| 描述 | 诊断服务模块应支持 0x19 01/02/06/0A 读取 DTC 数量、状态、扩展数据与支持的 DTC，0x14 FF FF FF 清除全部 DTC，0x85 01/02 控制 DTC 记录开关（关闭期间不更新 DTC 状态）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | UDS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 诊断服务 |
| 验证标准 | 触发故障后读取 DTC；执行 85 02 后触发新故障，DTC 不记录；85 01 后恢复记录。 |
| 覆盖需求 | 系统需求：SYS-0042<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-UDS-00007 |
|---|---|
| 标题 | 通信控制 |
| 描述 | 诊断服务模块应支持 0x28 00（使能收发）与 0x28 01（使能接收、禁止发送），通信类型参数为 0x01（常规应用报文），网络管理报文与诊断报文不受影响。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | UDS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 诊断服务 |
| 验证标准 | 执行 28 01 后应用报文停止发送、仍能接收诊断请求；28 00 后恢复。 |
| 覆盖需求 | 系统需求：SYS-0042<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

## 4.12 功能引导程序Feature Bootloader

### 4.12.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "引导程序" as M <<main>>
rectangle "诊断仪 / OTA" as I0
I0 --> M : 下载数据
rectangle "诊断服务" as I1
I1 --> M : 编程会话请求
rectangle "输入管理" as I2
I2 --> M : 供电电压
rectangle "通信" as I3
I3 --> M : 车速
rectangle "诊断仪 / OTA " as O0
M --> O0 : 诊断响应
rectangle "PFlash 应用区" as O1
M --> O1 : 擦除，写入
rectangle "非易失存储" as O2
M --> O2 : 刷写计数，刷写指纹
@enduml
```

Figure: 引导程序功能关联 / Bootloader feature context

### 4.12.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| DIAG_REQ_SWC | CAN_signal | 64 字节 | / | 刷写请求与下载数据 | CAN 0x62A | 引导程序 |
| VehSpd_Rdnt1 | CAN_signal | [0 - 360] | km/h | 车速，精度 0.05625，0x1FFF 无效 | CAN 0x11E | 引导程序 |
| VehSpdSts_Rdnt1 | CAN_signal | [0 - 1] | / | 车速有效性：0x1 有效 | CAN 0x11E | 引导程序 |
| 供电电压 | 内部接口 | [0.0 - 40.0] | V | B1 供电电压换算值（MCU_POWER_AD） | 输入管理 | 引导程序 |
| 编程会话请求 | 内部接口 | [0 - 1] | / | 收到 10 02 时请求进入引导程序 | 诊断服务 | 引导程序 |

Table: 引导程序功能输入 / Bootloader feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| DIAG_RESP_SWC | CAN_signal | 64 字节 | / | 刷写响应 | 引导程序 | CAN 0x6AA |
| 应用程序数据 | PFlash | / | / | 擦除并写入 PFlash 应用区的程序数据 | 引导程序 | 片内 PFlash |
| 刷写记录 | 内部接口 | / | / | 刷写尝试计数与刷写指纹 | 引导程序 | 非易失存储 |

Table: 引导程序功能输出 / Bootloader feature outputs

### 4.12.3 功能需求Feature Requirements

| RID | 名称 | 会话 | 安全等级 |
|---|---|---|---|
| 0x0202 | Check Memory（内存检查） | 编程 | L4 |
| 0x0203 | CheckProgrammingPreCondition（重编程预条件检查） | 扩展 | Locked/L2 |
| 0xFF00 | EraseMemory（擦除内存） | 编程 | L4 |
| 0xFF01 | CheckProgrammingDependencies（编程依赖性检查） | 编程 | L4 |

Table: 刷写例程表 / Programming routines

| 需求ID | HOD-SWRD-PHOENIX-BOOT-00001 |
|---|---|
| 标题 | 基于 CAN 的软件刷写 |
| 描述 | Bootloader 应支持通过 CAN（DoCAN）刷写应用软件，刷写流程符合 NT3_Flash_Programming_Specification：编程会话 10 02、安全访问 Level 4、例程 0xFF00 擦除、0x34/0x36/0x37 下载、例程 0x0202 内存校验（RSA3072）、例程 0xFF01 编程依赖性检查、0x11 01 复位；刷写文件格式为 Hex；Flash Driver 在刷写时下载到 RAM 运行，不常驻 PFlash；不支持独立标定文件刷写。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | BOOT |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | QM |
| 功能 | 引导程序 |
| 验证标准 | 使用刷写工具完成完整刷写流程，刷写后应用正常运行；篡改签名时 0x0202 校验失败且不跳转应用。 |
| 覆盖需求 | 系统需求：SYS-0043<br>系统架构：FB01, FB03, SYS_EXT_07, SYS_EXT_08 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-BOOT-00002 |
|---|---|
| 标题 | 刷写前置条件检查 |
| 描述 | 执行例程 0x0203（31 01 02 03）时，软件应检查刷写前置条件并返回结果。前置条件：车速 ≤3 km/h（0x11E VehSpdSts_Rdnt1 有效且未超时时取当前车速，否则取最近一次有效车速；本次唤醒或上电后从未收到有效车速时视为满足），且 B1 供电电压 9～16 V；两项均满足时返回满足，否则返回不满足。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | BOOT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 引导程序 |
| 验证标准 | 分别设置车速 0 km/h 与 5 km/h、B1 为 8.5 V / 12 V / 16.5 V，以及车速无效或 0x11E 超时（最近有效车速分别为 0、5 km/h 与从未收到），执行 0x0203，仅在当前或最近有效车速 ≤3 km/h（或从未收到有效车速）且 9 V≤B1≤16 V 时返回满足。 |
| 覆盖需求 | 系统需求：SYS-0043<br>系统架构：FB01, FB03, SYS_EXT_05 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-BOOT-00003 |
|---|---|
| 标题 | 刷写性能 |
| 描述 | 整个应用软件刷写时间应不超过 90 s。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | BOOT |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | QM |
| 功能 | 引导程序 |
| 验证标准 | 在标准网络负载下多次刷写，最长时间 ≤90 s。 |
| 覆盖需求 | 系统需求：SYS-0043<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-BOOT-00004 |
|---|---|
| 标题 | 刷写记录 |
| 描述 | Bootloader 应在每次刷写后更新 0xF010 刷写尝试计数（最大 65535）及刷写指纹（0xF15A 写入，0xF15B 读取：刷写日期年/月/日与维修门店/工具代码）。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | BOOT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 引导程序 |
| 验证标准 | 刷写前后读取 0xF010 递增 1，0xF15B 内容与写入的指纹一致。 |
| 覆盖需求 | 系统需求：SYS-0043<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-BOOT-00005 |
|---|---|
| 标题 | 启动校验与应用跳转 |
| 描述 | Bootloader 应在上电时校验应用程序有效性：应用程序完整刷写并校验成功后才有效；有效且没有刷写请求时启动应用程序，无效时停留在 Bootloader 等待刷写。应用程序收到编程会话请求时，应复位进入 Bootloader。刷写开始后、校验成功前发生中断的，应用程序保持无效，再次上电停留在 Bootloader，可重新执行完整刷写；不支持 Bootloader 自身刷写。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | BOOT |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 引导程序 |
| 验证标准 | 刷写中途断电后上电，控制器停留在 Bootloader 并可重新刷写；完整刷写后上电正常运行应用程序；应用程序运行中请求编程会话后，由 Bootloader 响应诊断请求。 |
| 覆盖需求 | 系统需求：SYS-0043<br>系统架构：FB01 |
| 发布计划 | B样 |

## 4.13 功能网络管理Feature Network Management

### 4.13.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "网络管理" as M <<main>>
rectangle "整车 CAN FD" as I0
I0 --> M : NM 0x505
rectangle "整车 CAN FD " as O0
M --> O0 : NM 0x52A
rectangle "通信" as O1
M --> O1 : 通信请求，休眠
rectangle "输出管理" as O2
M --> O2 : 收发器模式
@enduml
```

Figure: 网络管理功能关联 / Network management feature context

### 4.13.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| NM_ZONE_FTM | CAN_signal | 8 字节 | / | ZONE 网络管理报文 | CAN 0x505 | 网络管理 |

Table: 网络管理功能输入 / Network management feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| ScrNodId_SWC | CAN_signal | [0 - 255] | / | 源节点标识 | 网络管理 | CAN 0x52A |
| RepMsgReq_SWC | CAN_signal | [0 - 1] | / | 重复报文请求：0x1 Repeat message request | 网络管理 | CAN 0x52A |
| ActvWakeup_SWC | CAN_signal | [0 - 1] | / | 主动唤醒位（预留） | 网络管理 | CAN 0x52A |
| NetMngtCoorn_SWC | CAN_signal | [0 - 3] | / | 网络管理协调位（预留） | 网络管理 | CAN 0x52A |
| PtlNetInfo_SWC | CAN_signal | [0 - 1] | / | 部分网络信息位（预留） | 网络管理 | CAN 0x52A |
| PN1_SWC～PN48_SWC | CAN_signal | [0 - 1] | / | 部分网络位：0x0 Not awake，0x1 Awake | 网络管理 | CAN 0x52A |
| CAN 收发器模式请求 | 内部接口 | [0 - 1] | / | 1 正常模式，0 待机模式（MCU_CAN_STB、MCU_CAN_EN） | 网络管理 | 输出管理 |
| 通信请求 | 内部接口 | [0 - 1] | / | 1 允许应用报文通信，0 总线休眠，停止发送应用报文 | 网络管理 | 通信 |

Table: 网络管理功能输出 / Network management feature outputs

### 4.13.3 功能需求Feature Requirements

| 需求ID | HOD-SWRD-PHOENIX-NM-00001 |
|---|---|
| 标题 | AUTOSAR CAN 网络管理 |
| 描述 | 网络管理模块应按 AUTOSAR CAN NM 实现网络管理状态机（Bus-Sleep、Repeat Message、Normal Operation、Ready Sleep、Prepare Bus-Sleep），发送 NM 报文 0x52A（NM_SWC），接收 NM 报文 0x505（NM_ZONE_FTM），并遵循网络管理规范 HOD_Cetus_Network_Management V2.3。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 网络管理 |
| 验证标准 | 按网络管理测试规范验证状态迁移、NM 报文内容与源节点 ID。 |
| 覆盖需求 | 系统需求：SYS-0044<br>系统架构：FB01, FB03, SYS_EXT_07, SYS_EXT_08 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-NM-00002 |
|---|---|
| 标题 | 网络管理时间参数 |
| 描述 | 网络管理模块应满足：NM-Timeout Timer 2000 ms（±1%）、Repeat Message Timer 3200 ms（±1%）、Wait Bus Sleep Timer 2000 ms（±1%）、节点状态迁移后立即发送 NM 报文 20 次（可配 0～255）且间隔 50 ms（±10%）、正常 NM 报文周期 640 ms（±5%）、NM 报文发送偏移 0～100 ms（±10%）、Time_StartNM_TX 10 ms（±10%）；以上参数均可配置。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 网络管理 |
| 验证标准 | CANoe 测量各定时参数，满足标称值与容差。 |
| 覆盖需求 | 系统需求：SYS-0044<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-NM-00003 |
|---|---|
| 标题 | 唤醒与休眠 |
| 描述 | 控制器上电后接收网络管理信号并唤醒，执行初始化；总线休眠条件满足后停止应用报文发送并将 CAN 收发器置于待机模式。唤醒源为 CAN 总线唤醒（经 CAN 收发器），软件无本地唤醒请求；非默认诊断会话期间请求网络保持唤醒。总线休眠后，软件先完成 DTC 与 NVM 写入（等待写入完成），再将 CAN 收发器置于睡眠模式（EN=高、STB=低），由收发器关断 LDO 使控制器下电；MCU 不使用 STOP / STANDBY 低功耗模式。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 网络管理 |
| 验证标准 | 发送 / 停发 NM 报文，验证控制器唤醒初始化与总线休眠过程符合时间参数；进入总线休眠后测量 STB 拉低、LDO 输出关断，DTC 与 NVM 数据在下电前写入完成（再上电后可读回）。 |
| 覆盖需求 | 系统需求：SYS-0044, SYS-0001<br>系统架构：FB01, FB03, SYS_INT_06 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-NM-00004 |
|---|---|
| 标题 | 部分网络（PN） |
| 描述 | NM 报文中的部分网络信息（PtlNetInfo、PN1～PN48）与 ActvWakeup、RepMsgReq、NetMngtCoorn 等控制位应按网络管理规范设置。本节点不启用部分网络（PN）功能，PN1～PN48 与 PtlNetInfo 按网络管理规范默认值发送，不按 PN 过滤唤醒。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 网络管理 |
| 验证标准 | 抓取 NM 报文，检查控制位设置符合规范，PN 位为默认值；发送 PN 位变化的 NM 报文，节点唤醒行为不受 PN 位影响。 |
| 覆盖需求 | 系统需求：SYS-0044<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

## 4.14 功能安全机制Feature Safety Mechanism

### 4.14.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "安全机制" as M <<main>>
rectangle "MCU 硬件安全机制" as I0
I0 --> M : FHU，ERM，ECC，MPU，HardFault / NMI
rectangle "MCU管理" as I1
I1 --> M : 复位原因，任务执行时间
rectangle "MCU管理 " as O0
M --> O0 : 看门狗控制
rectangle "故障管理" as O1
M --> O1 : 安全机制结果
rectangle "输出管理" as O2
M --> O2 : 关断加热输出
rectangle "MCU 复位" as O3
M --> O3
@enduml
```

Figure: 安全机制功能关联 / Safety mechanism feature context

### 4.14.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| 复位原因 | 内部接口 | / | / | 本次启动的 MCU 复位原因 | MCU管理 | 安全机制 |
| 硬件安全机制状态 | 内部接口 | / | / | FHU、ERM、ECC、MPU、HardFault 与 NMI 的状态 | MCU管理 | 安全机制 |
| 任务执行时间 | 内部接口 | / | ms | 各周期任务的执行时间与调度周期 | MCU管理 | 安全机制 |

Table: 安全机制功能输入 / Safety mechanism feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| HODErrSts_CAN | CAN_signal | [0x0 - 0xF] | / | HOD 故障状态，0x3 为 HOD Watchdog Error | 安全机制 | CAN 0x237 |
| HODSts_CAN | CAN_signal | [0x0 - 0xF] | / | 离手状态：0x0 Hands Off，0x1 Energy Saving，0x2 Hands On，0x3 Hands Not Available，0x4 Hands On Error，0xF SNA | 安全机制 | CAN 0x237 |
| HODRespErr_CAN | CAN_signal | [0 - 1] | / | HOD 响应错误：0x1 Error | 安全机制 | CAN 0x237 |
| SWCFailSts | CAN_signal | [0 - 3] | / | SWC 故障状态：0x0 Normal，0x1 Fail，0x3 Invalid | 安全机制 | CAN 0x29F |
| SWCLe_CentPushSwtSts | CAN_signal | [0 - 3] | / | 左开关中央键，故障时置 0x0 | 安全机制 | CAN 0x29F |
| 加热关断请求 | 内部接口 | [0 - 1] | / | 发生内核硬件异常时关断加热高边与低边（MCU_HS_PWM、MCU_LS_PWM） | 安全机制 | 输出管理 |
| 看门狗控制请求 | 内部接口 | / | / | 外部看门狗的使能、喂狗、停喂与恢复控制（MCU_WDT_INH、MCU_WDT_SCK） | 安全机制 | MCU管理 |
| 安全机制结果 | 内部接口 | / | / | 外部 / 内部看门狗潜伏故障诊断、DFlash 写入校验等安全机制的结果 | 安全机制 | 故障管理 |

Table: 安全机制功能输出 / Safety mechanism feature outputs

### 4.14.3 功能需求Feature Requirements

| 需求ID | HOD-SWRD-PHOENIX-SAFE-00001 |
|---|---|
| 标题 | 外部看门狗潜伏故障诊断 |
| 描述 | 软件应按复位原因区分三种启动并分别处理：①冷启动（上电复位）：初始化阶段先通过 INH 使能外部看门狗，记录"诊断进行中"状态（复位后可读取）后停止喂狗，等待外部看门狗经 RESETB 复位 MCU；②诊断引起的预期复位（复位原因为外部看门狗复位且"诊断进行中"状态有效）：清除该状态，判定诊断通过，按 HOD-SWRD-PHOENIX-MCU-00004 重新初始化并恢复正常喂狗，本次上电不再执行诊断；③异常复位（复位原因为外部看门狗复位且无"诊断进行中"状态）：不执行诊断，按 HOD Watchdog 故障处理（见 HOD-SWRD-PHOENIX-DIAG-00005）。冷启动停止喂狗后超过诊断超时时间仍未发生复位时，软件应恢复喂狗、清除"诊断进行中"状态，判定外部看门狗潜伏故障，置 0x237 HODSts_CAN=0x3、HODErrSts_CAN=0x3（HOD Watchdog Error）、HODRespErr_CAN=0x1，0x29F SWCLe_CentPushSwtSts=0x0、SWCFailSts=0x1，并继续完成初始化。诊断超时时间为 360 ms。 FDTI：360 ms（初始化时执行一次）；FRTI：0x237 为 299 ms，0x29F 为 99 ms。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SAFE |
| 测试 | SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 功能安全机制 |
| 验证标准 | ①正常冷启动：观察到一次 RESETB 预期复位后进入正常运行，不再复位，HODErrSts_CAN≠0x3；②断开 RESETB 复位通路后冷启动：360 ms 后 HODErrSts_CAN=0x3、HODRespErr_CAN=0x1，软件完成初始化并持续运行；③运行中人为停止喂狗导致复位：复位后不进入诊断流程，按 HOD Watchdog 故障处理。 |
| 覆盖需求 | 系统需求：SYS-0059, SYS-0018<br>系统架构：FB01, FB02, SYS_INT_02, SYS_INT_10, SYS_INT_11 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SAFE-00002 |
|---|---|
| 标题 | 启动 RAM 测试 |
| 描述 | 上电初始化时，软件应对安全相关 RAM 区域逐块执行写入—回读测试（写入特定码型后逐单元回读比对）；连续 3 次检测到读写错误时判定 RAM 测试失败并复位 MCU。 FDTI：<200 ms（初始化时执行一次）；FRTI：99 ms。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SAFE |
| 测试 | SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 功能安全机制 |
| 验证标准 | 正常上电时 RAM 测试通过；通过调试器在测试过程中持续篡改某一单元的回读值，连续 3 次错误后 MCU 复位，仅篡改 1 次时不复位。 |
| 覆盖需求 | 系统需求：SYS-0059<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SAFE-00003 |
|---|---|
| 标题 | 任务执行时间监控 |
| 描述 | 软件应监控各周期任务的执行时间与调度周期；任务单次执行时间超过 1 ms（与 HOD-SWRD-PHOENIX-SYS-00003 一致）或未按周期执行，连续 2 个周期时复位 MCU。 FDTI：<200 ms；FRTI：99 ms。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SAFE |
| 测试 | SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 功能安全机制 |
| 验证标准 | 注入使某任务超期 1 个周期，MCU 不复位；连续超期 2 个周期，MCU 复位。 |
| 覆盖需求 | 系统需求：SYS-0059, SYS-0048<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SAFE-00004 |
|---|---|
| 标题 | DFlash 写入后校验 |
| 描述 | 软件每次擦除或写入 DFlash 后应回读校验；校验失败时应重新擦写，重新擦写后校验仍失败时向故障管理模块报告 EEPROM 故障。 FDTI：<200 ms；FRTI：99 ms。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SAFE |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 功能安全机制 |
| 验证标准 | 模拟一次写入校验失败，软件重新擦写后校验通过且不报告故障；模拟持续失败，报告 EEPROM 故障。 |
| 覆盖需求 | 系统需求：SYS-0059<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SAFE-00005 |
|---|---|
| 标题 | 内核硬件异常处理 |
| 描述 | 软件应使能 HardFault 与 NMI 异常处理；MCU 运行中发生内核硬件异常（HardFault、NMI）时，软件应关断加热高边与低边输出并复位 MCU，复位后重新初始化，故障管理模块可读取复位原因。 FDTI：<200 ms；FRTI：99 ms。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SAFE |
| 测试 | SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 功能安全机制 |
| 验证标准 | 注入非法地址访问触发内核异常，加热输出关断、MCU 复位并重新初始化，复位原因可读取。 |
| 覆盖需求 | 系统需求：SYS-0059<br>系统架构：FB01, FB05, SYS_INT_08, SYS_INT_09, SYS_INT_18 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SAFE-00006 |
|---|---|
| 标题 | MCU 安全手册 AoU 落实 |
| 描述 | 软件应满足 MCU 安全手册 CVA-CVM012x-SM-001 V0.10 中分配给软件的使用假设：①不关闭芯片默认使能的安全机制（System_AoU_007），发布软件禁用调试模式（009）；②启动时依次检查芯片故障状态并处理、使能安全机制、检查初始化状态，之后才启动安全相关功能（011）；③使能安全相关的 FHU 故障通道并配置反应类型：R1 报警中断、R2 NMI 中断、R3 芯片复位（013）；④启动时检查 Flash 完整性（CRC 或哈希），失败时不启动安全相关功能（017）；⑤检测栈上溢与下溢（018）；⑥功能安全相关模块使用 PLL 时钟（019）；⑦按 HOD-SWRD-PHOENIX-MCU-00008 配置内部看门狗，锁定看门狗配置，并设置控制流检查点（020）；⑧周期执行 ADC 自检（021）；⑨监控 MCU 供电电压（023）；⑩回读比较安全相关 GPIO 输出（028）；⑪按 HOD-SWRD-PHOENIX-SAFE-00008 配置 MPU（022）。MCU 不进入 STANDBY 模式（015 不适用），PWM、MFT 不承担安全功能（025、026 不适用）。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SAFE |
| 测试 | 评审；SWE.5 集成测试 |
| ASIL | ASIL B |
| 功能 | 功能安全机制 |
| 验证标准 | 逐条核对上述使用假设，每条都有对应的软件配置或实现及验证记录；注入 Flash 完整性错误与栈溢出，软件不启动或停止安全相关功能并进入安全状态。 |
| 覆盖需求 | 系统需求：SYS-0059<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SAFE-00007 |
|---|---|
| 标题 | Flash 与 SRAM ECC 使能 |
| 描述 | 软件应在初始化时使能 PFlash（Bootloader 区、应用程序区）与 SRAM 的 ECC，并按 5.3 内存分配表使能 DFlash 各分区的 ECC/EDC【TBD-待补充：安全手册与芯片规格未写明 DFlash 的 ECC/EDC 能力，需芯片厂商确认】。2 bit 不可纠正错误：Flash 按 HOD-SWRD-PHOENIX-MCU-00006 ⑤ 的次数判定后复位 MCU，SRAM 出错时立即复位 MCU。1 bit 可纠正错误由芯片自动纠正，软件应使能 ERM 计数并周期读取，计数超过配置的阈值时向故障管理模块报告（System_AoU_016）。 FDTI：<200 ms；FRTI：99 ms。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SAFE |
| 测试 | 代码评审；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 功能安全机制 |
| 验证标准 | 读取 ECC/EDC 使能配置，确认 5.3 表中全部分区与 SRAM 已使能；利用错误注入功能注入 Flash、SRAM 多 bit 错误，处理结果符合要求；注入 1 bit 错误至超过阈值，故障管理模块收到报告。 |
| 覆盖需求 | 系统需求：SYS-0059<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SAFE-00008 |
|---|---|
| 标题 | MPU 内存保护 |
| 描述 | 软件应在启动安全相关功能前使能 MPU，对 5.3 内存分配表中安全相关的代码、数据、栈与外设寄存器区配置访问权限：ASIL B 数据区只允许 ASIL B 软件写入，QM 软件不得写入；代码区只允许读取与执行。发生越权访问时应阻止该访问，并按 HOD-SWRD-PHOENIX-SAFE-00005 处理。上电自检不得改变运行期的 MPU 配置。 FDTI：<200 ms；FRTI：99 ms。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SAFE |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 功能安全机制 |
| 验证标准 | 核对 MPU 区域与权限配置覆盖 5.3 表中全部 MPU=Y 的存储区；从 QM 软件写 ASIL B 数据区、写代码区，被保护内存内容不变且 MCU 复位；上电自检后 MPU 配置与设定一致。 |
| 覆盖需求 | 系统需求：SYS-0059<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SAFE-00009 |
|---|---|
| 标题 | 安全配置寄存器写保护与自检 |
| 描述 | 软件应在初始化完成后使能安全配置寄存器的写锁定，防止运行期错误写入。上电时自检一次：在未解锁的情况下写入与初始值不同的值并回读，回读值发生改变时重新使能写保护；连续 3 次使能失败后置 0x237 HODSts_CAN=0x3、HODErrSts_CAN=0xB（HOD Generic system Error）、HODRespErr_CAN=0x1，0x29F SWCLe_CentPushSwtSts=0x0、SWCFailSts=0x1。 FDTI：<200 ms；FRTI：0x237 为 299 ms，0x29F 为 99 ms。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SAFE |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 功能安全机制 |
| 验证标准 | 写锁定后尝试修改安全配置寄存器，寄存器值不变；上电自检时模拟写保护失效 2 次后恢复，不报故障；连续 3 次失效，0x237、0x29F 信号如上。 |
| 覆盖需求 | 系统需求：SYS-0059<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SAFE-00010 |
|---|---|
| 标题 | 安全配置寄存器配置检查 |
| 描述 | 软件应在运行过程中对安全配置寄存器的值执行 CRC 校验；CRC 校验错误时重新配置安全配置寄存器。 FDTI：<200 ms；FRTI：99 ms。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SAFE |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 功能安全机制 |
| 验证标准 | 运行中篡改一个安全配置寄存器，200 ms 内检出 CRC 错误，99 ms 内寄存器恢复为设定值。 |
| 覆盖需求 | 系统需求：SYS-0059<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SAFE-00011 |
|---|---|
| 标题 | 内部看门狗潜伏故障诊断 |
| 描述 | 上电时软件应模拟一次应用程序不喂内部看门狗的场景，并保持对外部看门狗的正常喂狗；400 ms±1% 后仍未检测到内部看门狗复位源时，判定内部看门狗存在潜伏故障，软件应复位看门狗模块并重新配置。由本诊断引起的预期复位应与异常复位区分，本次上电不再重复诊断。 FDTI：<500 ms；FRTI：99 ms。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SAFE |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 功能安全机制 |
| 验证标准 | 正常上电时观察到一次由内部看门狗引起的预期复位，之后正常运行；模拟内部看门狗不产生复位，500 ms 内判定故障并重新初始化看门狗模块。 |
| 覆盖需求 | 系统需求：SYS-0059<br>系统架构：FB01, FB02, SYS_INT_11 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SAFE-00012 |
|---|---|
| 标题 | MCU 电源欠压监控 |
| 描述 | 软件应配置并使能 MCU 内部低电压检测；MCU 电源电压 ≤2.4 V（误差 ±3%）时复位 MCU，电压恢复后重新初始化。 FDTI：<200 ms；FRTI：99 ms。 |
| 类型 | Safety |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SAFE |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 功能安全机制 |
| 验证标准 | 核对低电压检测配置已使能；将 MCU 电源电压降至 2.3 V，MCU 复位；恢复至 5 V 后完成初始化。 |
| 覆盖需求 | 系统需求：SYS-0059<br>系统架构：FB01, SYS_INT_03 |
| 发布计划 | B样 |

## 4.15 功能非易失存储Feature Non-volatile Storage

### 4.15.1 功能关联Feature Context

```plantuml
@startuml
left to right direction
skinparam defaultFontName "Microsoft YaHei"
skinparam shadowing false
skinparam ArrowColor #444444
skinparam rectangle {
  BackgroundColor #F5F8FC
  BorderColor #4A6A8A
}
skinparam rectangle<<main>> {
  BackgroundColor #D6E6F5
  BorderColor #1F4E79
}
hide stereotype
rectangle "非易失存储" as M <<main>>
rectangle "故障管理" as I0
I0 --> M : DTC
rectangle "诊断服务" as I1
I1 --> M : DID 数据
rectangle "引导程序" as I2
I2 --> M : 刷写计数，刷写指纹
rectangle "DFlash" as O0
M --> O0 : 擦除，写入，回读
rectangle "MCU管理" as O1
M --> O1 : 校验结果
rectangle "诊断服务 " as O2
M --> O2 : DID 数据
@enduml
```

Figure: 非易失存储功能关联 / Non-volatile storage feature context

### 4.15.2 功能输入输出描述Feature Inputs and Outputs description

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| DFlash 读取数据 | DFlash | / | / | 从 DFlash 读出与回读校验的数据 | 片内 DFlash | 非易失存储 |
| DTC 数据 | 内部接口 | / | / | DTC 状态与扩展数据 | 故障管理 | 非易失存储 |
| DID 写入数据 | 内部接口 | / | / | 通过 0x2E 写入的 DID 数据 | 诊断服务 | 非易失存储 |
| 刷写记录 | 内部接口 | / | / | 刷写尝试计数与刷写指纹 | 引导程序 | 非易失存储 |

Table: 非易失存储功能输入 / Non-volatile storage feature inputs

| 名称Name | 类型Type | 范围Range | 单位Unit | 描述Description | 来源Source | 目标Destination |
|---|---|---|---|---|---|---|
| HODEEPROMErr | CAN_signal | [0 - 1] | / | HOD EEPROM 故障标志：0x1 Error | 非易失存储 | CAN 0x7CC |
| DFlash 擦写数据 | DFlash | / | / | 写入 DFlash 的数据，内容见第 6 章 | 非易失存储 | 片内 DFlash |
| DID 读取数据 | 内部接口 | / | / | 供 0x22 读取的 DID 数据 | 非易失存储 | 诊断服务 |
| 存储数据校验结果 | 内部接口 | [0 - 1] | / | 供上电自检使用的 checksum 校验结果：1 校验错误 | 非易失存储 | MCU管理 |

Table: 非易失存储功能输出 / Non-volatile storage feature outputs

本功能通过 MCU 内部 DFlash 读写数据，没有外部硬件引脚；存储内容见第 6 章。

### 4.15.3 功能需求Feature Requirements

| 需求ID | HOD-SWRD-PHOENIX-NVM-00001 |
|---|---|
| 标题 | EEPROM 数据校验 |
| 描述 | NVM 模块应为存储数据提供 checksum 校验，在上电自检时供连续 3 次读取校验使用；校验失败时报告 EEPROM 故障。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NVM |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 非易失存储 |
| 验证标准 | 篡改存储数据后上电，校验失败被检测并报告；正常数据校验通过。 |
| 覆盖需求 | 系统需求：SYS-0019<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-NVM-00002 |
|---|---|
| 标题 | 应用参数冗余存储 |
| 描述 | 软件应对应用参数冗余存储：上电时任一份数据损坏，应使用未损坏的一份并修复损坏的一份；各份均损坏时使用默认值。写入过程中断电，再上电后参数应为写入前或写入后的完整数据，不得出现错误数据。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NVM |
| 测试 | SWE.4 单元测试；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 非易失存储 |
| 验证标准 | 分别破坏其中一份数据后上电，参数读回正确，再破坏另一份后上电，参数仍正确；同时破坏全部数据后上电，参数为默认值；写入过程中多次断电再上电，读回数据为写入前或写入后的完整值。 |
| 覆盖需求 | 系统需求：SYS-0059<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-NVM-00003 |
|---|---|
| 标题 | DTC 与诊断数据存储 |
| 描述 | NVM 模块应非易失地保存 DTC 状态与扩展数据、刷写计数、刷写指纹、生产日期与序列号，断电后保持；写入失败时重试，应用参数仅在数据变化时写入，DTC 在进入休眠前及清除 DTC 时写入，控制器寿命期（10 年 / 20 万公里）内的擦写次数不超过芯片规定的 DFlash 擦写寿命。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NVM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试；分析（擦写寿命） |
| ASIL | QM |
| 功能 | 非易失存储 |
| 验证标准 | 产生 DTC 后断电重启，DTC 及扩展数据保持；刷写后计数与指纹保持。按写入时机计算寿命期内各存储区的擦写次数，不超过芯片规格值。 |
| 覆盖需求 | 系统需求：SYS-0042, SYS-0043<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-NVM-00004 |
|---|---|
| 标题 | 标定数据存储 |
| 描述 | HOD 识别所需的参数（Hands On 阈值、迟滞、温度补偿参数）应随应用程序发布：控制器无需写入标定数据即可按这些参数识别，NVM 数据丢失或损坏不影响识别参数；参数变更通过软件版本发布实现。 |
| 类型 | Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | NVM |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | ASIL B |
| 功能 | 非易失存储 |
| 验证标准 | 未写入过数据的控制器上电后，离手识别符合 HOD-SWRD-PHOENIX-HOD-00008；擦除或篡改 NVM 数据后上电，识别结果不变。 |
| 覆盖需求 | 系统需求：SYS-0056, SYS-0058<br>系统架构：FB01 |
| 发布计划 | B样 |

# 5 非功能需求Non Functional Requirements

## 5.1 软件版本Software version

软件版本通过 DID 0xF118、0xF119、0xF195、0xF150、0xF19E 标识。

| 需求ID | HOD-SWRD-PHOENIX-SYS-00001 |
|---|---|
| 标题 | 软件版本标识 |
| 描述 | 软件应通过 DID 0xF118、0xF119、0xF195、0xF150、0xF19E 提供可读的软件版本标识，每次发布的软件版本号唯一且与配置管理记录一致。版本号编码规则：0xF195 为 10 位 ASCII，格式为“A”+ 发布日期 YYMMDD + 3 位序号（如 A261218102，对应软件发布基线 V261218102）；0xF118 为客户软件零件号，0xF119 为基线号，软件功能变更时按客户零件号规则更新。 |
| 类型 | Non-Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 系统级约束 |
| 验证标准 | 读取上述 DID，内容与发布记录一致。 |
| 覆盖需求 | 系统需求：SYS-0042, SYS-0050<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

## 5.2 实时约束Real Time Constraints

| 需求ID | HOD-SWRD-PHOENIX-SYS-00002 |
|---|---|
| 标题 | 总线请求响应时间 |
| 描述 | 从软件收到总线信号请求到将响应结果反馈到总线上的最大时间应不超过 500 ms。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | QM |
| 功能 | 系统级约束 |
| 验证标准 | 对 HODFuncReq_CAN、StrWhlHeatCmd、BackLiDutyCycCmd 等请求测量请求帧到响应信号变化的时间，最大值 ≤500 ms。 |
| 覆盖需求 | 系统需求：SYS-0045<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SYS-00003 |
|---|---|
| 标题 | 任务最大运行时间 |
| 描述 | 软件任意 Task 的单次最大运行时间应不超过 1 ms。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.5 集成测试（测量） |
| ASIL | ASIL B |
| 功能 | 系统级约束 |
| 验证标准 | 通过 GPIO 翻转或跟踪工具测量各任务最长执行时间（含最坏路径），均 ≤1 ms。 |
| 覆盖需求 | 系统需求：SYS-0048<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SYS-00004 |
|---|---|
| 标题 | 判定参数容差 |
| 描述 | 软件实现的数值判定参数误差应满足以下容差：时间 ms 级 ±1 ms、s 级 ±100 ms；电压 ±0.3 V（仅适用于电源电压检测与 SWC 按键电压检测）；电流 mA 级 ±10 mA、A 级 ±100 mA；温度 ±1 ℃。需求中单独标注容差的按标注执行（如供电过低判定 1 s±10%、SWC 卡滞 30 s±3 s、ADC 参考电压 ±3%、网络管理时间参数）。容差指量程内的检测与判定精度，量程外输入的处理由各需求单独规定。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.4 单元测试；SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 系统级约束 |
| 验证标准 | 对各去抖 / 超时计时器与电压、电流、温度阈值进行边界测试，在容差带两侧分别取点，判定结果符合要求。 |
| 覆盖需求 | 系统需求：SYS-0045<br>系统架构：FB01 |
| 发布计划 | B样 |

| 模块 | 中断用途 | 中断源 | 优先级 | ASIL |
|---|---|---|---|---|
| 看门狗 | 看门狗定时器溢出 | WDOG_IRQn | 不使能中断，超时直接复位 | ASIL B |
| CAN | CAN FD 接收 / 发送、总线错误 | CAN_ORed_IRQn、CAN_ORed_0_31_MB_IRQn、CAN_ORed_32_63_MB_IRQn | 2 | ASIL B |
| 定时器 | 1 ms 调度时基 | SysTick_IRQn | 2 | ASIL B |
| ADC | ADC 转换完成 | ADC_IRQn | 2 | ASIL B |
| IO | 加热低边过流检测引脚 | PORT_IRQn | 1 | ASIL B |
| UART | UART 接收 / 发送（左、右 SWC） | UART0_RxTx_IRQn、UART1_RxTx_IRQn | 1 | ASIL B |

Table: 中断分配 / Interrupt allocation

优先级为 Cortex-M0+ NVIC 优先级（0～3），数值越小优先级越高。上表以外的中断（DMA、LPTMR、MFT、CMU、FHU、TOUCH 等）不使能。各中断的最坏触发频率在软件架构设计的时序分析中给出。

| 需求ID | HOD-SWRD-PHOENIX-SYS-00014 |
|---|---|
| 标题 | 中断使用约束 |
| 描述 | 软件应只使能中断分配表所列的中断；各中断按最坏触发频率同时发生时，仍应满足 HOD-SWRD-PHOENIX-SYS-00003 的任务运行时间和 HOD-SWRD-PHOENIX-SYS-00006 的 CPU 负载要求。 |
| 类型 | Non-Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | 代码评审；SWE.5 集成测试（测量） |
| ASIL | ASIL B |
| 功能 | 系统级约束 |
| 验证标准 | 代码评审确认未使能中断分配表以外的中断；最坏工况下测量，任务运行时间 ≤1 ms、CPU 负载 ≤60%。 |
| 覆盖需求 | 系统需求：SYS-0047, SYS-0048, SYS-0059<br>系统架构：FB01 |
| 发布计划 | B样 |

## 5.3 资源约束Resources constraints

| 存储区 | 类型 | 起始地址 / 大小 | ASIL | MPU | ECC/EDC | 软件独立性要求 |
|---|---|---|---|---|---|---|
| Bootloader 代码区（含 0xF110、0xF111、0xF150、0xF193 固定存储槽） | PFlash | 0x0000_0000 / 40 KB | ASIL B | Y | Y | Y |
| 应用程序代码区（含应用有效标志 0x0003_7BF8，8 B） | PFlash | 0x0000_A000 / 184 KB | ASIL B | Y | Y | Y |
| Bootloader 验签算法数据 | DFlash | 0x1000_0000 / 16 KB | ASIL B | Y | Y | Y |
| NVM 主区（应用参数、标定参数、序列号 0xF18C） | DFlash | 0x1000_4000 / 4 KB | ASIL B | Y | Y | Y |
| NVM 备份区 | DFlash | 0x1000_5000 / 4 KB | ASIL B | Y | Y | Y |
| 重编程请求标志 / 生产日期（0xF18B） | DFlash | 0x1000_6000 / 1 KB | ASIL B | Y | Y | Y |
| 刷写计数（0xF010） | DFlash | 0x1000_6400 / 1 KB | ASIL B | Y | Y | Y |
| DTC 数据 | DFlash | 0x1000_6800 / 4 KB | ASIL B | Y | Y | Y |
| Bootloader 元数据（刷写指纹 0xF15B、安全访问失败标志） | DFlash | 0x1000_7800 / 2 KB | ASIL B | Y | Y | Y |
| ASIL B 软件数据区与栈 | SRAM | 由软件架构设计分配 | ASIL B | Y | Y | Y |
| QM 软件数据区 | SRAM | 由软件架构设计分配 | QM | Y | Y | Y |

Table: 内存分配表 / Memory allocation

全部存储区访问方式为读写。PFlash 共 224 KB、DFlash 共 32 KB（默认含 2 KB EEPROM 模拟），各存储区的起始地址与大小如上表，DFlash 32 KB 已全部分配（擦除粒度 1 KB，编程粒度 8 B，共享扇区须读—改—擦—写）；SRAM 16 KB 中 0x2000_00C0 起 32 B 为 Bootloader 与应用共享的不初始化区（复位交接与看门狗诊断状态），栈 2944 B 位于 0x2000_3480～0x2000_3FFF；安全相关存储区的 MPU 保护要求见 HOD-SWRD-PHOENIX-SAFE-00008，QM 软件不得写入 ASIL B 存储区。芯片规格与安全手册只写明 PFlash 与 SRAM 带 ECC，DFlash 的 ECC/EDC 能力【TBD-待补充：DFlash 是否支持 ECC/EDC】。

| 需求ID | HOD-SWRD-PHOENIX-SYS-00005 |
|---|---|
| 标题 | 资源使用率 |
| 描述 | 在 SOP 阶段，ECU 的 FLASH、RAM、NV-RAM 资源使用率及 MCU 负载均不得超过 80%。 |
| 类型 | Non-Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | 分析（链接 map 文件）；SWE.5 集成测试（负载测量） |
| ASIL | QM |
| 功能 | 系统级约束 |
| 验证标准 | 根据链接 map 文件统计 FLASH/RAM/NV-RAM 占用率，结合负载测量，均 ≤80%。 |
| 覆盖需求 | 系统需求：SYS-0046<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SYS-00006 |
|---|---|
| 标题 | CPU 负载 |
| 描述 | 软件运行时 CPU 最大负载应不超过 60%（含最坏工况：分时复用加热、全部报文收发、诊断会话）。 |
| 类型 | Performance |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.6 软件合格性测试（台架测量） |
| ASIL | QM |
| 功能 | 系统级约束 |
| 验证标准 | 在最坏工况下用空闲任务计数或跟踪工具测量 CPU 负载，峰值 ≤60%。 |
| 覆盖需求 | 系统需求：SYS-0047<br>系统架构：FB01 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SYS-00015 |
|---|---|
| 标题 | 存储分区 |
| 描述 | 软件应按 5.3 内存分配表隔离各存储区：Bootloader 与应用程序不越出各自的 PFlash 分区，DFlash 各类数据不越出各自的存储区；安全相关存储区按 HOD-SWRD-PHOENIX-SAFE-00008 由 MPU 保护。ASIL 为 QM 的软件与 ASIL B 软件之间应保持独立，不得写入 ASIL B 存储区；未能证明隔离有效的 QM 软件应按 ASIL B 开发。 |
| 类型 | Non-Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | 分析（链接 map 文件）；评审；SWE.5 集成测试（故障注入） |
| ASIL | ASIL B |
| 功能 | 系统级约束 |
| 验证标准 | 分析 Bootloader 与应用程序的链接 map 文件，代码与常量不超出各自的分区；应用程序刷写后 Bootloader 内容不变；MPU 配置与内存分配表的 MPU 列一致，越权写入按 HOD-SWRD-PHOENIX-SAFE-00008 被阻止；评审 QM 软件与 ASIL B 软件的隔离证据。 |
| 覆盖需求 | 系统需求：SYS-0046, SYS-0059<br>系统架构：FB01 |
| 发布计划 | B样 |

## 5.4 质量约束Quality constraints

### 5.4.1 文件命名规则File Name Rule

| FILES DESCRIPTION |  |
|---|---|
| XXX_prg.c | Main module for the XXX module management |
| XXX_priv.h | Private interface for the XXX module management |
| XXX_int.h | Public interface for the XXX module management |
| XXX_cfg.h | Configuration and option-selectable header file for the XXX module management |
| XXX_cfg.c | Configuration and option-selectable source file for the XXX module management |

Table: 文件命名规则 / File name rule

### 5.4.2 编码规范Coding Rule

软件编码遵循公司《AU-FS-R&D-605-Software Coding Guideline-软件编程指南》，静态测试遵循 MISRA C:2012。

### 5.4.3 代码命名规范Code Naming Rule

代码命名遵循公司《Het-DEV-GUI-01-Naming rules for software documents》。

## 5.5 设计规范Design Rules

NA

## 5.6 可靠性Dependability

| 需求ID | HOD-SWRD-PHOENIX-SYS-00007 |
|---|---|
| 标题 | 可靠性 |
| 描述 | 软件应支持控制器满足 10 年/20 万公里寿命内累计失效率 ≤5% 的可靠性要求（NIO-TP.20.002-2023）：异常时通过看门狗与故障安全状态（加热禁能、HODSts_CAN=0x3）保证可控，故障消除后按恢复条件自动恢复。 |
| 类型 | Non-Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.6 软件合格性测试（HIL/台架） |
| ASIL | QM |
| 功能 | 系统级约束 |
| 验证标准 | 可靠性试验（耐久、温度循环、电源扰动）期间软件无死机、无非预期复位，故障注入后均进入安全状态并可恢复。 |
| 覆盖需求 | 系统需求：SYS-0049<br>系统架构：FB01, FB02 |
| 发布计划 | B样 |

| 需求ID | HOD-SWRD-PHOENIX-SYS-00008 |
|---|---|
| 标题 | 可维护性 |
| 描述 | 软件应支持售后维护：通过 UDS 读取版本信息、DTC 及扩展数据，支持清除 DTC 与基于 CAN 的软件刷写。 |
| 类型 | Non-Functional |
| 需求成熟度 | Draft |
| 变体 | NA |
| 分配 | SYS |
| 测试 | SWE.5 集成测试；SWE.6 软件合格性测试 |
| ASIL | QM |
| 功能 | 系统级约束 |
| 验证标准 | 售后诊断工具执行读版本、读/清 DTC、刷写流程，全部成功。 |
| 覆盖需求 | 系统需求：SYS-0050<br>系统架构：FB01, FB03 |
| 发布计划 | B样 |

## 5.7 安全性Safety

本项目中使用安全等级为 TSC 文件中描述的 ASIL B。

The Safety Level used in this project is ASIL B described in TSC documents.

# 6 非易失性存储器内容Non-volatile Memory Content

## 6.1 数据内存内容定义Data flash Content definition

| 名称Signal Name | 描述Description | 类型Type | ID | 数值Value | 单位Unit | Rational: |
|---|---|---|---|---|---|---|
| u16EepromVer | NVM 数据版本号 | uint16 | 1 | 0x0001 | / |  |
| u16AutoLoopCnt | 膜片 1 自动校准循环计数 | uint16 | 2 | 10000 | 次 |  |
| u16AutoLoopCnt_2 | 膜片 2 自动校准循环计数 | uint16 | 3 | 10000 | 次 |  |
| u16ReprogramCnt | 重编程计数 | uint16 | 4 | 0 | 次 |  |
| u8DV_IqOffsetVal_1～8 | DV 测试感应偏移值 | uint8 × 8 | 5～12 | 0 | / | DID 0x3730 |
| u8DV_DynCanIdOffset_1～8 | DV 测试 CAN ID 偏移与 0x7CC 使能 | uint8 × 8 | 13～20 | 0 | / | DID 0x3731 |
| u8PreAdjustYear / Mth / Day | 上次校准日期 | uint8 × 3 | 21～23 | 0x16 / 0x08 / 0x01 | 年 / 月 / 日 |  |
| u8McuInitNum | MCU 初始化次数 | uint8 | 24 | 0 | 次 |  |
| u8McuSleepFlag | MCU 休眠标志 | uint8 | 25 | 0 | / |  |
| u8McuFisrtRunFlag | 首次运行标志 | uint8 | 26 | 0 | / |  |
| u8SaveSelfCalibStatus | 自校准状态 | uint8 | 27 | 0 | / |  |
| u8F18CFirstStoreFlag | 序列号首次写入标志 | uint8 | 28 | 0 | / | DID 0xF18C |
| u8F18BFirstStoreFlag | 生产日期首次写入标志 | uint8 | 29 | 0 | / | DID 0xF18B |
| u8SecAccAttemptCnt | 安全访问剩余尝试次数，范围 0～3 | uint8 | 30 | 3 | 次 | 失败计数掉电保持 |
| u8F18B_Year / Month / Date | 生产日期，范围 0～99 / 1～12 / 1～31 | uint8 × 3 | 31～33 | 0 / 1 / 1 | 年 / 月 / 日 | DID 0xF18B |
| u8F18C_EcuSerialNum | ECU 序列号，ASCII | uint8 × 12 | 34～45 | 0x20 × 12 | / | DID 0xF18C，经 0x3715 写入 |
| u8InternalDid_3732_Data0～7 | 内部诊断数据 | uint8 × 8 | 46～53 | 0 | / | DID 0x3732 |
| u8InternalDid_3734_Data0～7 | 内部诊断数据 | uint8 × 8 | 54～61 | 0 | / | DID 0x3734 |
| u8Reserved_Data0～24 | PCBA 激光码 | uint8 × 25 | 62～86 | 0 | / | DID 0x3756 |
| u8Reserved_Data25～44 | 预留 | uint8 × 20 | 87～106 | 0 | / |  |
| u8ChecksumLsb / Msb | 记录数据区 16 位累加和取反 | uint8 × 2 | / | 随数据计算 | / | 数据完整性校验 |
| 重编程请求标志 | 请求进入 Bootloader 的标志 | uint8[] | / | 由应用写入 | / | DFlash 0x1000_60F0，请求编程会话时写入 |
| 生产日期 | 生产日期存储副本 | BCD × 3 | / | 产线写入 | 年 / 月 / 日 | DID 0xF18B，DFlash 0x1000_6010 |
| 刷写计数 | 刷写尝试计数，范围 0～65535 | uint32 | / | 0 | 次 | DID 0xF010，DFlash 0x1000_64F0，刷写时更新 |
| DTC 数据 | DTC 状态与扩展数据 | Struct | / | 无故障记录 | / | DFlash 0x1000_6800，4 KB，进入休眠前或清除 DTC 时写入 |
| 刷写指纹 | 刷写日期与维修门店 / 工具代码 | uint8 × 12 | / | 刷写时写入 | / | DID 0xF15B，DFlash 0x1000_7800，应用只读 |
| 安全访问失败标志 | Bootloader 安全访问失败记录 | uint8[] | / | 刷写时写入 | / | DFlash 0x1000_7820，应用只读 |
| 验签算法数据 | 刷写验签用数据 | uint8[] | / | 随 Bootloader 烧录 | / | DFlash 0x1000_0000，16 KB，应用禁止擦写 |

Table: NVM 数据内容 / NVM content

NVM 参数记录的数据在主区与备份区各保存一份，每条记录为记录头 16 B + 数据 110 B + 校验和 2 B，共 128 B；存储区划分见 5.3。

# 7 行业要求Industry Requirements

- ISO 26262：道路车辆功能安全
- ISO 11898-1、ISO 11898-5：CAN 数据链路层与物理层
- ISO 14229-1：统一诊断服务（UDS）
- ISO 15765-2：基于 CAN 的诊断通信传输层（DoCAN）
- AUTOSAR CAN Network Management：CAN 网络管理
- AUTOSAR E2E Protocol：端到端通信保护
- MISRA C:2012：C 语言编码标准
- Automotive SPICE：软件过程评估模型
