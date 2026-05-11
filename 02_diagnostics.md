# Diagnostics

> 文档编号: `6.3.3.10.5.1.1.1` · 源 PDF 页: p.127–p.143

诊断相关需求。

> **阅读指引**：每页都附有可折叠的 PDF 原文截图，便于与下面的结构化转写逐项比对；需求条目会以独立的字段表呈现。

---

**原文：源 PDF 第 127 页**

<details><summary>展开本页原文截图</summary>

![p.127](assets/pages/p127.png)

</details>

(2). When parking horizontally to the right, the ASM subsystem must continuously send the signal
RCVEmgyLampReq==0x04/TurnIndcrSwt==0x02 to open the right turn signal until the signal is clear when exiting
this state.
If Suspend is entered at this time and then Active is entered, ASM will no longer send signals to Exterior Light to
display the turn signal.

自动泊车故障诊断需求

 653861 v1a1  Diagnostics - Accessible data [CS Released]

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm.>>

the Diagonistic service via
  PORT
  DrvrAsscSysSts
RPA system State  RPA system State  Read RPA system status by
  the Diagonistic service via
  PORT
  PrkgAssiSysRemPrkgSts

ranges)by the Diagonistic
  service
Autonomous parking  Maximum speed for park
Parameter  slot scanning
Autonomous parking  Maximum number of
Parameter  moves for perpendicular
  parking
Autonomous parking  Maximum number of
Parameter  moves for parallel parking
Autonomous parking  Maximum number of
Parameter  moves for parking out
Autonomous parking  Maximum pinion angle
Parameter
Autonomous parking  Maximum pinion angle

<!-- end p.127 -->

**原文：源 PDF 第 128 页**

<details><summary>展开本页原文截图</summary>

![p.128](assets/pages/p128.png)

</details>

**表格（p.128 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.128](assets/pages/p128_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> Parameter
> speed, moving car
> Autonomous parking
> Maximum pinion angle
> Parameter
> speed, stationary car
> Autonomous parking
> Maximum delta of real
> Parameter
> angle and requested angle
> for first request
> Autonomous parking
> Maximum delta of real
> Parameter
> angle and requested angle
> Autonomous parking
> suspend reason
> Parameter
> Autonomous parking
> Maximum speed for
> Parameter
> automatic parking
> Autonomous parking
> with undo function or not
> Parameter
> Autonomous parking
> Enable wheel
> Parameter
> circumference calculation
> with WCCA module
> Autonomous parking
> Maximum distance for slot
> Parameter
> tracking
> Autonomous parking
> Time Out for auto parking
> Parameter
> Autonomous parking
> Time Out for searching
> Parameter
> Autonomous parking
> Maximum pinion angle
> Parameter
> acceleration, moving car
> Autonomous parking
> Maximum pinion angle
> Parameter
> acceleration, stationary
> car
> USS threshold (with 12
> USS Threshold 1~13
> sensors)
> USS internal status (with
> 0 =
> 12 sensors)
> Unprogrammed/Reprogra
> mming,
> 1 = Normal range,
> 2 = Extended range,
> 3 = NULL thresholds
> parking slot 1
> parking slot type:
> 0=No parking slot
> 1=Vertical
> 2=Horizontal
> 3=Tilting
> parking slot 1
> parking slot length
> parking slot 1
> parking slot width
> parking slot 1
> Parking starting point
> location information
> （  X,Y  ）
> parking slot 1
> Parking end point location
> information  （  X,Y  ）
> parking slot 2
> ...
> SOD information
> SOD type 0 = no obstacle
> 1=obstacle
> SOD information
> SOD position X
> SOD information
> SOD position Y

<!-- table degraded p.128 t1 reason=空列6/9 / 宽表可用列1<2 llm=n -->

<!-- end p.128 -->

**原文：源 PDF 第 129 页**

<details><summary>展开本页原文截图</summary>

![p.129](assets/pages/p129.png)

</details>

653864 v1a1  Diagnostic configuration parameters [CS Released]

以下参数可以由OEM通过诊断服务配置，量产阶段，需要供应商能够通过配置文件更新下述值。

**表格（p.129 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.129](assets/pages/p129_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 序号
> 项目
> 系统设计
> Unit  size(b
> factor
> offset  min value
> max
> its)
> value
> TCU响应超时
> 4s
> s
> 系统中断次数限
> 8次
> 制
> 泊车过程车速阀
> APA
> km/h
> 值
> 4kph，
> RPA 4kph
> 寻车过程车速阀
> 22kph
> km/h
> 值
> 系统开启车速阀
> 30KPH
> km/h
> 值
> 搜寻车位方向
> 两侧同时
> 0(  代表单
> 1(  代表双
> 搜索，两
> 侧搜车
> 侧搜车位  )
> 侧车位都
> 位  )
> 显示

<!-- table degraded p.129 t1 reason=宽表可用列1<2 llm=n -->

<!-- end p.129 -->

**原文：源 PDF 第 130 页**

<details><summary>展开本页原文截图</summary>

![p.130](assets/pages/p130.png)

</details>

**表格（p.130 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.130](assets/pages/p130_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 车位斜坡坡度限
> ≤10%
> °
> 制
> the time of
> 500ms
> ms
> handshake
> timeout with
> VDDM

<!-- table degraded p.130 t1 reason=空列6/9 / 宽表可用列1<2 llm=n -->

<!-- end p.130 -->

**原文：源 PDF 第 131 页**

<details><summary>展开本页原文截图</summary>

![p.131](assets/pages/p131.png)

</details>

841863 v3  DTC  [Released]

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm.>>

All DTC/DID/Control Routine shall be same Logic with GNDP , The Function Related VDS logic shall designed by SO

DTC List:

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D45186 | Power Steering Control Module (PSCM) Bus Signal / Message Failures Signal invalid |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。 | &nbsp; |

<details><summary>该表原文裁图（p.131 · 表 1） · CSV: [下载](assets/tables/p131_t1.csv)</summary>

![表 1@p.131](assets/pages/p131_t1.png)

</details>

<!-- table ok p.131 t1 bbox=(45.114285423642116, 655.1099548339844, 554.327978515625, 802.7279541015625) -->

<!-- end p.131 -->

**原文：源 PDF 第 132 页**

<details><summary>展开本页原文截图</summary>

![p.132](assets/pages/p132.png)

</details>

**表格（p.132 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.132](assets/pages/p132_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 5  、车辆电压处于  10 -18V  正常电压范围内才可检测。
> 6  、当前使用模式处于驾驶模式（  Driving  ）
> Detection Criteria
> 每200ms检测一次，若连续3次信号  PinionSteerAgGroup  .PinionSteerAgQf  == 0 \|\| 2，则上报故
> (故障上报条件)
> 障
> Failed Criteria
> 每200ms检测一次，若信号  PinionSteerAgGroup  .PinionSteerAgQf  == 0 \|\| 2，则判定为故障
> (故障失败条件)
> Passed Criteria
> 每200ms检测一次，若信号  PinionSteerAgGroup  .PinionSteerAgQf  ＞2，则判定无故障
> (故障成功条件)

<!-- table degraded p.132 t1 reason=伪表头:只1个非空 llm=n -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | E62986 | Invalid Data Received in WhlSpdCircumlFrntLe Bus Signal / Message Failures Signal invalid |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每200ms检测一次，若连续3次信号 WhlSpdCircumlFrnt.LeQf == 0 \|\| 2，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每200ms检测一次，若信号 WhlSpdCircumlFrnt.LeQf == 0 \|\| 2，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每200ms检测一次，若信号 WhlSpdCircumlFrnt.LeQf ＞2，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.132 · 表 2） · CSV: [下载](assets/tables/p132_t2.csv)</summary>

![表 2@p.132](assets/pages/p132_t2.png)

</details>

<!-- table ok p.132 t2 bbox=(46.59673441672812, 234.9899387359619, 554.2929473052154, 466.48793334960936) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | E62A86 | Invalid Data Received in WhlSpdCircumlFrntRi Bus Signal / Message Failures Signal invalid |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每200ms检测一次，若连续3次信号 WhlSpdCircumlFrnt.RiQf == 0 \|\| 2，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每200ms检测一次，若信号 WhlSpdCircumlFrnt.RiQf == 0 \|\| 2，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每200ms检测一次，若信号 WhlSpdCircumlFrnt.RiQf ＞2，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.132 · 表 3） · CSV: [下载](assets/tables/p132_t3.csv)</summary>

![表 3@p.132](assets/pages/p132_t3.png)

</details>

<!-- table ok p.132 t3 bbox=(46.59673441672812, 477.6299514770508, 554.2929473052154, 709.1279418945312) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | E62B86 | Invalid Data Received in WhlSpdCircumlReLe Bus Signal / Message Failures Signal invalid |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |

<details><summary>该表原文裁图（p.132 · 表 4） · CSV: [下载](assets/tables/p132_t4.csv)</summary>

![表 4@p.132](assets/pages/p132_t4.png)

</details>

<!-- table ok p.132 t4 bbox=(46.59673441672812, 720.2699279785156, 554.2929473052154, 790.6499633789062) -->

<!-- end p.132 -->

**原文：源 PDF 第 133 页**

<details><summary>展开本页原文截图</summary>

![p.133](assets/pages/p133.png)

</details>

**表格（p.133 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.133](assets/pages/p133_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> Yes
> CSD-Notification_181
> DrvrAsscSysDisp  ==0x22
> Test Run Criteria
> 在以下情况下，控制模块开始测试故障诊断码：
> (故障使能条件)
> 1  、车辆模式转换  5±2s  内应该限制故障检测。
> 2  、在车辆使用模式转换的  5±2s  内应该限制故障检测。
> 3  、车辆模式处于工厂（  Factory  ）、运输  (Transport)  、撞击  (Crash)  模式时应禁止故障监控。
> 4  、当电源可用性受到限制时，所有  DTC  测试应被禁止。
> 5  、车辆电压处于  10 -18V  正常电压范围内才可检测。
> 6  、当前使用模式处于驾驶模式（  Driving  ）
> Detection Criteria
> 每200ms检测一次，若连续3次信号  WhlSpdCircumlRe  .LeQf  == 0 \|\| 2，则上报故障
> (故障上报条件)
> Failed Criteria
> 每200ms检测一次，若信号  WhlSpdCircumlRe  .LeQf  == 0 \|\| 2，则判定为故障
> (故障失败条件)
> Passed Criteria
> 每200ms检测一次，若信号  WhlSpdCircumlRe  .LeQf  ＞2，则判定无故障
> (故障成功条件)

<!-- table degraded p.133 t1 reason=伪表头:匹配== llm=n -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | E62C86 | Invalid Data Received in WhlSpdCircumlReRi Bus Signal / Message Failures Signal invalid |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每200ms检测一次，若连续3次信号 WhlSpdCircumlRe.RiQf == 0 \|\| 2，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每200ms检测一次，若信号 WhlSpdCircumlRe.RiQf == 0 \|\| 2，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每200ms检测一次，若信号 WhlSpdCircumlRe.RiQf ＞2，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.133 · 表 2） · CSV: [下载](assets/tables/p133_t2.csv)</summary>

![表 2@p.133](assets/pages/p133_t2.png)

</details>

<!-- table ok p.133 t2 bbox=(46.593191187432474, 302.54995346069336, 554.3005458286831, 534.0479370117188) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | E67A86 | Invalid Data Received in VehSpdLgt SafeGroup Bus Signal / Message Failures Signal invalid |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每200ms检测一次，若连续3次信号 VehSpdLgt.Qf== 0 \|\| 2，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每200ms检测一次，若信号 VehSpdLgt.Qf== 0 \|\| 2，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每200ms检测一次，若信号 VehSpdLgt.Qf ＞2，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.133 · 表 3） · CSV: [下载](assets/tables/p133_t3.csv)</summary>

![表 3@p.133](assets/pages/p133_t3.png)

</details>

<!-- table ok p.133 t3 bbox=(46.593191187432474, 545.18994140625, 554.3005458286831, 776.687939453125) -->

<!-- end p.133 -->

**原文：源 PDF 第 134 页**

<details><summary>展开本页原文截图</summary>

![p.134](assets/pages/p134.png)

</details>

| (关联故障ID) | (来源与GNDP编码) | (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | EC5686 | Invalid Data Received in BrkPedlPsd/BrkPedlPsd Bus Signal / Message Failures Signal invalid |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每200ms检测一次，若连续3次信号 BrkPedlPsd.Qf== 0 \|\| 2，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每200ms检测一次，若信号 BrkPedlPsd.Qf== 0 \|\| 2，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每200ms检测一次，若信号 BrkPedlPsd.Qf ＞2，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.134 · 表 1） · CSV: [下载](assets/tables/p134_t1.csv)</summary>

![表 1@p.134](assets/pages/p134_t1.png)

</details>

<!-- table ok p.134 t1 bbox=(46.59818155115301, 130.4699306488037, 554.2799736471737, 351.64793090820314) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | EC7F86 | Invalid Data Received in RoadInclnGroup/RoadIncln Bus Signal / Message Failures Signal invalid |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每200ms检测一次，若连续3次信号 RoadIncln.Qly != 2，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每200ms检测一次，若信号 RoadIncln.Qly != 2，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每200ms检测一次，若信号 RoadIncln.Qly == 2，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.134 · 表 2） · CSV: [下载](assets/tables/p134_t2.csv)</summary>

![表 2@p.134](assets/pages/p134_t2.png)

</details>

<!-- table ok p.134 t2 bbox=(46.59818155115301, 362.78993225097656, 554.2799736471737, 594.287939453125) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D10383 | Interrupted Communication with Brake Control Module (BCM) Bus Signal / Message Failures Value of signal protection calculation incorrect |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每10ms检测一次，若连续5次信号 EpbSts（电子手刹工作状态）、 VehMtnSt（车辆运动状 | &nbsp; |

<details><summary>该表原文裁图（p.134 · 表 3） · CSV: [下载](assets/tables/p134_t3.csv)</summary>

![表 3@p.134](assets/pages/p134_t3.png)

</details>

<!-- table ok p.134 t3 bbox=(46.59818155115301, 605.4299240112305, 554.2799736471737, 802.7279541015625) -->

<!-- end p.134 -->

**原文：源 PDF 第 135 页**

<details><summary>展开本页原文截图</summary>

![p.135](assets/pages/p135.png)

</details>

**表格（p.135 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.135](assets/pages/p135_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 态）、  BrkPedlPsd  （刹车踏板踩下指令）的  checksum OR signal counter  出现错误，则上报
> 故障
> Failed Criteria
> 每  10ms  检测一次，若信号  EpbSts  （电子手刹工作状态）、  VehMtnSt  （车辆运动状态）、
> (故障失败条件)
> BrkPedlPsd  （刹车踏板踩下指令）的  checksum OR signal counter  出现错误，则判定为故障
> Passed Criteria
> 每  10ms  检测一次，若信号  EpbSts  （电子手刹工作状态）、  VehMtnSt  （车辆运动状态）、
> (故障成功条件)
> BrkPedlPsd  （刹车踏板踩下指令）的  checksum OR signal counter  检测无误，则判定无故障

<!-- table degraded p.135 t1 reason=伪表头:只1个非空 llm=n -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | E70B83 | Corrupted Data Received in PrimWhlRotToothCntr Bus Signal / Message Failures Value of signal protection calculation incorrect |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每10ms检测一次，若连续3次信号 WhlSpdCircumlRe、 WhlRotToothCntr（车辆后轮轮速信 号/车辆轮速脉冲信号）的checksum OR signal counter 出现错误，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每10ms检测一次，若信号 WhlSpdCircumlRe、 WhlRotToothCntr的checksum OR signal counter 出现错误，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每10ms检测一次，若信号 WhlSpdCircumlRe、 WhlRotToothCntr的checksum OR signal counter 检测无误，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.135 · 表 2） · CSV: [下载](assets/tables/p135_t2.csv)</summary>

![表 2@p.135](assets/pages/p135_t2.png)

</details>

<!-- table ok p.135 t2 bbox=(46.593191187432474, 214.22993850708008, 554.2933078342014, 461.0879272460937) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | E73083 | Corrupted Data Recieved in WhlDirRotlFrntForBkp Bus Signal / Message Failures Value of signal protection calculation incorrect |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每10ms检测一次，若连续5次信号 WhlDirRotlFrnt、 WhlDirRotlRe（前轮/后轮方向信号）的 checksum OR signal counter 出现错误，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每10ms检测一次，若信号 WhlDirRotlFrnt、 WhlDirRotlRe的checksum OR signal counter 出 现错误，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每10ms检测一次，若信号 WhlDirRotlFrnt、 WhlDirRotlRe的checksum OR signal counter 检 测无误，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.135 · 表 3） · CSV: [下载](assets/tables/p135_t3.csv)</summary>

![表 3@p.135](assets/pages/p135_t3.png)

</details>

<!-- table ok p.135 t3 bbox=(46.593191187432474, 472.2299461364746, 554.2933078342014, 719.087939453125) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | E78D83 | Corrupted Data Received In PinionSteerAgGroup Bus Signal / Message Failures Value of signal protection calculation incorrect |
| Warning Indicator | NotificationId | Fault indicator signal |

<details><summary>该表原文裁图（p.135 · 表 4） · CSV: [下载](assets/tables/p135_t4.csv)</summary>

![表 4@p.135](assets/pages/p135_t4.png)

</details>

<!-- table ok p.135 t4 bbox=(46.593191187432474, 730.2299423217773, 554.2933078342014, 802.6499633789062) -->

<!-- end p.135 -->

**原文：源 PDF 第 136 页**

<details><summary>展开本页原文截图</summary>

![p.136](assets/pages/p136.png)

</details>

| (是否有故障指示) | (故障灯&故障文言警示ID) | (触发CSD/HMI故障灯/文言指示的信号) |
| --- | --- | --- |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每10ms检测一次，若连续5次信号 PinionSteerAgGroup（转向角速度）的checksum OR signal counter 出现错误，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每10ms检测一次，若信号 PinionSteerAgGroup的checksum OR signal counter 出现错误，则 判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每10ms检测一次，若信号 PinionSteerAgGroup的checksum OR signal counter 检测无误，则 判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.136 · 表 1） · CSV: [下载](assets/tables/p136_t1.csv)</summary>

![表 1@p.136](assets/pages/p136_t1.png)

</details>

<!-- table ok p.136 t1 bbox=(46.598048512528585, 130.4699306488037, 554.2877157888105, 310.8479309082031) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | EC2983 | Invalid Data Recieved From Brake Control Module BCM Bus Signal / Message Failures Signal invalid |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每20ms检测一次，若连续3次信号 WhlSpdCircumlFrnt（前轮速度）、 AsyALgtCtrlModCfmd （车辆纵向控制反馈信号）、 AsyLatCtrlModReqGroupCfmd（车辆横向控制模式信号）、 PrkLatLgtFailr（底盘系统故障)、 StandStillMgrStsForHld（制动系统保持状态）的checksum OR signal counter 出现错误，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每20ms检测一次，若信号 WhlSpdCircumlFrnt、 AsyALgtCtrlModCfmd、 AsyLatCtrlModReqGroupCfmd、 PrkLatLgtFailr、 StandStillMgrStsForHld的checksum OR signal counter 出现错误，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每20ms检测一次，若信号 WhlSpdCircumlFrnt、 AsyALgtCtrlModCfmd、 AsyLatCtrlModReqGroupCfmd、 PrkLatLgtFailr、 StandStillMgrStsForHld的checksum OR signal counter 检测无误，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.136 · 表 2） · CSV: [下载](assets/tables/p136_t2.csv)</summary>

![表 2@p.136](assets/pages/p136_t2.png)

</details>

<!-- table ok p.136 t2 bbox=(46.598048512528585, 321.9899368286133, 554.2877157888105, 601.9679321289062) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D44783 | Engine Control Module (ECM) Bus Signal / Message Failures Value of signal protection calculation incorrect |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria | 每20ms检测一次，若连续3次信号 EngSt1WdSts（车辆工作状态）的checksum OR signal | &nbsp; |

<details><summary>该表原文裁图（p.136 · 表 3） · CSV: [下载](assets/tables/p136_t3.csv)</summary>

![表 3@p.136](assets/pages/p136_t3.png)

</details>

<!-- table ok p.136 t3 bbox=(46.598048512528585, 613.1099548339844, 554.2877157888105, 802.7279541015625) -->

<!-- end p.136 -->

**原文：源 PDF 第 137 页**

<details><summary>展开本页原文截图</summary>

![p.137](assets/pages/p137.png)

</details>

| (故障上报条件) | counter 出现错误，则上报故障 |
| --- | --- |
| Failed Criteria (故障失败条件) | 每20ms检测一次，若信号 EngSt1WdSts的checksum OR signal counter 出现错误，则判定为 故障 |
| Passed Criteria (故障成功条件) | 每20ms检测一次，若信号 EngSt1WdSts的checksum OR signal counter 检测无误，则判定无 故障 |

<details><summary>该表原文裁图（p.137 · 表 1） · CSV: [下载](assets/tables/p137_t1.csv)</summary>

![表 1@p.137](assets/pages/p137_t1.png)

</details>

<!-- table ok p.137 t1 bbox=(46.593191187432474, 130.36793212890626, 554.2933078342014, 192.04794006347657) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | C15183 | Lost Communication With Supplement Restraint System (SRS) Bus Signal / Message Failures Value of signal protection calculation incorrect |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每10ms检测一次，若连续5次信号 BltLockStSafeAtDrvr（安全带信号）的checksum OR signal counter 出现错误，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每10ms检测一次，若信号 BltLockStSafeAtDrvr的checksum OR signal counter 出现错误，则 判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每10ms检测一次，若信号 BltLockStSafeAtDrvr的checksum OR signal counter 检测无误，则 判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.137 · 表 2） · CSV: [下载](assets/tables/p137_t2.csv)</summary>

![表 2@p.137](assets/pages/p137_t2.png)

</details>

<!-- table ok p.137 t2 bbox=(46.593191187432474, 203.18993759155273, 554.2933078342014, 450.0479431152344) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | E72E83 | Corrupted Data Recieved in VehSpdLgt Bus Signal / Message Failures Value of signal protection calculation incorrect |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每10ms检测一次，若连续5次信号 VehSpdLgt（车辆速度信号）的checksum OR signal counter 出现错误，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每10ms检测一次，若信号 VehSpdLgt的checksum OR signal counter 出现错误，则判定为故 障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每10ms检测一次，若信号 VehSpdLgt的checksum OR signal counter 检测无误，则判定无故 障 | &nbsp; |

<details><summary>该表原文裁图（p.137 · 表 3） · CSV: [下载](assets/tables/p137_t3.csv)</summary>

![表 3@p.137](assets/pages/p137_t3.png)

</details>

<!-- table ok p.137 t3 bbox=(46.593191187432474, 461.18992614746094, 554.2933078342014, 708.0479370117188) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D12683 | Interrupted Communication with Engine Control Module (ECM) Bus Signal / Message Failures Value of signal protection calculation incorrect |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |

<details><summary>该表原文裁图（p.137 · 表 4） · CSV: [下载](assets/tables/p137_t4.csv)</summary>

![表 4@p.137](assets/pages/p137_t4.png)

</details>

<!-- table ok p.137 t4 bbox=(46.593191187432474, 719.18994140625, 554.2933078342014, 800.6099319458008) -->

<!-- end p.137 -->

**原文：源 PDF 第 138 页**

<details><summary>展开本页原文截图</summary>

![p.138](assets/pages/p138.png)

</details>

**表格（p.138 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.138](assets/pages/p138_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> Yes
> CSD-Notification_181
> DrvrAsscSysDisp  ==0x22
> Test Run Criteria
> 在以下情况下，控制模块开始测试故障诊断码：
> (故障使能条件)
> 1  、车辆模式转换  5±2s  内应该限制故障检测。
> 2  、在车辆使用模式转换的  5±2s  内应该限制故障检测。
> 3  、车辆模式处于工厂（  Factory  ）、运输  (Transport)  、撞击  (Crash)  模式时应禁止故障监控。
> 4  、当电源可用性受到限制时，所有  DTC  测试应被禁止。
> 5  、车辆电压处于  10 -18V  正常电压范围内才可检测。
> 6  、当前使用模式处于驾驶模式（  Driving  ）
> Detection Criteria
> 每  20ms  检测一次，若连续  3  次信号  DrvgDirDes  （挡位信号）的  checksum OR signal counter
> (故障上报条件)
> 出现错误，则上报故障
> Failed Criteria
> 每  20ms  检测一次，若信号  DrvgDirDes  的  checksum OR signal counter  出现错误，则判定为故
> (故障失败条件)
> 障
> Passed Criteria
> 每  20ms  检测一次，若信号  DrvgDirDes  的  checksum OR signal counter  检测无误，则判定无故
> (故障成功条件)
> 障

<!-- table degraded p.138 t1 reason=伪表头:匹配== llm=n -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D10387 | Interrupted Communication with Brake Control Module (BCM) Bus Signal / Message Failures Missing message |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每150ms检测一次，若连续5次信号 BrkPedlPsd, RoadIncln, WhlSpdCircumlRe, WhlSpdCircumlFrnt, VehSpdLgt, EpbSts, AsyALgtCtrlModCfmd, PrkLatLgtFailr, AsyLatCtrlModReqGroupCfmd, VehMtnSt, WhlRotToothCntr, WhlDirRotlRe, WhlDirRotlFrnt, StandStillMgrStsForHld的UB位未更新，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每150ms检测一次，若信号 BrkPedlPsd, RoadIncln, WhlSpdCircumlRe, WhlSpdCircumlFrnt, VehSpdLgt, EpbSts, AsyALgtCtrlModCfmd, PrkLatLgtFailr, AsyLatCtrlModReqGroupCfmd, VehMtnSt, WhlRotToothCntr, WhlDirRotlRe, WhlDirRotlFrnt, StandStillMgrStsForHld的UB位 未更新，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每150ms检测一次，若信号 BrkPedlPsd, RoadIncln, WhlSpdCircumlRe, WhlSpdCircumlFrnt, VehSpdLgt, EpbSts, AsyALgtCtrlModCfmd, PrkLatLgtFailr, AsyLatCtrlModReqGroupCfmd, VehMtnSt, WhlRotToothCntr, WhlDirRotlRe, WhlDirRotlFrnt, StandStillMgrStsForHld的UB位 更新，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.138 · 表 2） · CSV: [下载](assets/tables/p138_t2.csv)</summary>

![表 2@p.138](assets/pages/p138_t2.png)

</details>

<!-- table ok p.138 t2 bbox=(46.58918885926943, 306.86994552612305, 554.297116960798, 619.9679321289062) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D14A87 | Interrupted Communication with Zone Controller Unit Driver Master (ZCUDM) Bus Signal / Message Failures Missing message |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。 | &nbsp; |

<details><summary>该表原文裁图（p.138 · 表 3） · CSV: [下载](assets/tables/p138_t3.csv)</summary>

![表 3@p.138](assets/pages/p138_t3.png)

</details>

<!-- table ok p.138 t3 bbox=(46.58918885926943, 631.1099548339844, 554.297116960798, 802.7279541015625) -->

<!-- end p.138 -->

**原文：源 PDF 第 139 页**

<details><summary>展开本页原文截图</summary>

![p.139](assets/pages/p139.png)

</details>

**表格（p.139 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.139](assets/pages/p139_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 6  、当前使用模式处于驾驶模式（  Driving  ）
> Detection Criteria
> 每  200ms  检测一次，若连续  5  次信号  DoorDrvrSts  ,  HoodSts  ,  TrSts  ,  DoorPassSts  ,
> (故障上报条件)
> DoorLeReSts  ,  DoorRiReSts  ,  VehModMngtGlbSafe1  的  UB  位未更新，则上报故障
> Failed Criteria
> 每  200ms  检测一次，若信号  DoorDrvrSts  ,  HoodSts  ,  TrSts  ,  DoorPassSts  ,  DoorLeReSts  ,
> (故障失败条件)
> DoorRiReSts  ,  VehModMngtGlbSafe1  的  UB  位未更新，则判定为故障
> Passed Criteria
> 每  200ms  检测一次，若信号  DoorDrvrSts  ,  HoodSts  ,  TrSts  ,  DoorPassSts  ,  DoorLeReSts  ,
> (故障成功条件)
> DoorRiReSts  ,  VehModMngtGlbSafe1  的  UB  位更新，则判定无故障

<!-- table degraded p.139 t1 reason=伪表头:只1个非空 llm=n -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D16C87 | Interrupted Communication With Trailer Module (TRM) Bus Signal / Message Failures Missing message |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每950ms检测一次，若连续3次信号 TrlrPrsnt的UB位未更新，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每950ms检测一次，若信号 TrlrPrsnt的UB位未更新，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每950ms检测一次，若信号 TrlrPrsnt的UB位更新，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.139 · 表 2） · CSV: [下载](assets/tables/p139_t2.csv)</summary>

![表 2@p.139](assets/pages/p139_t2.png)

</details>

<!-- table ok p.139 t2 bbox=(46.593191187432474, 227.4299373626709, 554.3005458286831, 469.9679321289062) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D10687 | Interrupted Communication with Driver Door Module (DDM) Bus Signal / Message Failures Missing message |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每100ms检测一次，若连续15次信号 MirrFoldStsAtDrvr的UB位未更新，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每100ms检测一次，若信号 MirrFoldStsAtDrvr的UB位未更新，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每100ms检测一次，若信号 MirrFoldStsAtDrvr的UB位更新，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.139 · 表 3） · CSV: [下载](assets/tables/p139_t3.csv)</summary>

![表 3@p.139](assets/pages/p139_t3.png)

</details>

<!-- table ok p.139 t3 bbox=(46.593191187432474, 481.1099548339844, 554.3005458286831, 723.6479248046875) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D10D87 | Interrupted Communication with Passenger Door Module (PDM) Bus Signal / Message Failures Missing message |

<details><summary>该表原文裁图（p.139 · 表 4） · CSV: [下载](assets/tables/p139_t4.csv)</summary>

![表 4@p.139](assets/pages/p139_t4.png)

</details>

<!-- table ok p.139 t4 bbox=(46.593191187432474, 734.7899475097656, 554.3005458286831, 792.8159057617188) -->

<!-- end p.139 -->

**原文：源 PDF 第 140 页**

<details><summary>展开本页原文截图</summary>

![p.140](assets/pages/p140.png)

</details>

| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| --- | --- | --- |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每100ms检测一次，若连续15次信号 MirrFoldStsAtPass的UB位未更新，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每100ms检测一次，若信号 MirrFoldStsAtPass的UB位未更新，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每100ms检测一次，若信号 MirrFoldStsAtPass的UB位更新，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.140 · 表 1） · CSV: [下载](assets/tables/p140_t1.csv)</summary>

![表 1@p.140](assets/pages/p140_t1.png)

</details>

<!-- table ok p.140 t1 bbox=(46.6018602238145, 130.4699306488037, 554.2874736785889, 314.9279418945313) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | C15187 | Interrupted Communication with Supplementary Restraint System (SRS) Bus Signal / Message Failures Missing message |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每200ms检测一次，若连续3次信号 BltLockStSafeAtDrvr的UB位未更新，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每200ms检测一次，若信号 BltLockStSafeAtDrvr的UB位未更新，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每200ms检测一次，若信号 BltLockStSafeAtDrvr的UB位更新，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.140 · 表 2） · CSV: [下载](assets/tables/p140_t2.csv)</summary>

![表 2@p.140](assets/pages/p140_t2.png)

</details>

<!-- table ok p.140 t2 bbox=(46.6018602238145, 326.06993865966797, 554.2874736785889, 568.6079345703125) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D11387 | Interrupted Communication with Power Steering Control Module (PSCM) Bus Signal / Message Failures Missing message |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每200ms检测一次，若连续3次信号 PinionSteerAgGroup, SteerStsToParkAssi的UB位未更 新，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每200ms检测一次，若信号 PinionSteerAgGroup, SteerStsToParkAssi的UB位未更新，则判定 为故障 | &nbsp; |

<details><summary>该表原文裁图（p.140 · 表 3） · CSV: [下载](assets/tables/p140_t3.csv)</summary>

![表 3@p.140](assets/pages/p140_t3.png)

</details>

<!-- table ok p.140 t3 bbox=(46.6018602238145, 579.7499313354492, 554.2874736785889, 802.3679443359375) -->

<!-- end p.140 -->

**原文：源 PDF 第 141 页**

<details><summary>展开本页原文截图</summary>

![p.141](assets/pages/p141.png)

</details>

| Passed Criteria (故障成功条件) | 每200ms检测一次，若信号 PinionSteerAgGroup, SteerStsToParkAssi的UB位更新，则判定无 故障 |
| --- | --- |

<details><summary>该表原文裁图（p.141 · 表 1） · CSV: [下载](assets/tables/p141_t1.csv)</summary>

![表 1@p.141](assets/pages/p141_t1.png)

</details>

<!-- table ok p.141 t1 bbox=(46.586086604906164, 130.36793212890626, 554.2933078342014, 154.60793762207032) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D12A87 | Interrupted Communication with Infotainment Head Unit (IHU) Bus Signal / Message Failures Missing message |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每300ms检测一次，若信号 IHUfail的UB位未更新，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每300ms检测一次，若信号 IHUfail的UB位未更新，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每300ms检测一次，若信号 IHUfail的UB位更新，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.141 · 表 2） · CSV: [下载](assets/tables/p141_t2.csv)</summary>

![表 2@p.141](assets/pages/p141_t2.png)

</details>

<!-- table ok p.141 t2 bbox=(46.586086604906164, 165.74994277954102, 554.2933078342014, 408.287939453125) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D44787 | Engine Control Module (ECM) Bus Signal / Message Failures Missing message |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每20ms检测一次，若连续3次信号 EngSt1WdSts的UB位未更新，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每20ms检测一次，若信号 EngSt1WdSts的UB位未更新，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每20ms检测一次，若信号 EngSt1WdSts的UB位更新，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.141 · 表 3） · CSV: [下载](assets/tables/p141_t3.csv)</summary>

![表 3@p.141](assets/pages/p141_t3.png)

</details>

<!-- table ok p.141 t3 bbox=(46.586086604906164, 419.42992401123047, 554.2933078342014, 650.9279418945313) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D10087 | Interrupted Communication with Active Safety Domain Master (ASDM) Bus Signal / Message Failures Missing message |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。 | &nbsp; |

<details><summary>该表原文裁图（p.141 · 表 4） · CSV: [下载](assets/tables/p141_t4.csv)</summary>

![表 4@p.141](assets/pages/p141_t4.png)

</details>

<!-- table ok p.141 t4 bbox=(46.586086604906164, 662.069938659668, 554.2933078342014, 802.7279541015625) -->

<!-- end p.141 -->

**原文：源 PDF 第 142 页**

<details><summary>展开本页原文截图</summary>

![p.142](assets/pages/p142.png)

</details>

**表格（p.142 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.142](assets/pages/p142_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 3  、车辆模式处于工厂（  Factory  ）、运输  (Transport)  、撞击  (Crash)  模式时应禁止故障监控。
> 4  、当电源可用性受到限制时，所有  DTC  测试应被禁止。
> 5  、车辆电压处于  10 -18V  正常电压范围内才可检测。
> 6  、当前使用模式处于驾驶模式（  Driving  ）
> Detection Criteria
> 每  150ms  检测一次，若连续  15  次信号  AsyALgtCtrlMod  ,  AsyLatCtrlModReqGroup  的  UB  位未更
> (故障上报条件)
> 新，则上报故障
> Failed Criteria
> 每  150ms  检测一次，若信号  AsyALgtCtrlMod  ,  AsyLatCtrlModReqGroup  的  UB  位未更新，则判
> (故障失败条件)
> 定为故障
> Passed Criteria
> 每  150ms  检测一次，若信号  AsyALgtCtrlMod  ,  AsyLatCtrlModReqGroup  的  UB  位更新，则判定
> (故障成功条件)
> 无故障

<!-- table degraded p.142 t1 reason=伪表头:只1个非空 llm=n -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D12687 | Interrupted Communication with Engine Control Module (ECM) Bus Signal / Message Failures Missing message |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每20ms检测一次，若连续3次信号 DrvgDirDes的UB位未更新，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每20ms检测一次，若信号 DrvgDirDes的UB位未更新，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每20ms检测一次，若信号 DrvgDirDes的UB位更新，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.142 · 表 2） · CSV: [下载](assets/tables/p142_t2.csv)</summary>

![表 2@p.142](assets/pages/p142_t2.png)

</details>

<!-- table ok p.142 t2 bbox=(46.59652146049168, 259.3499412536621, 554.3011510512408, 501.8879333496094) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | C29487 | Lost Communication With Powertrain Control Monitor Module Bus Signal / Message Failures Missing message |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每100ms检测一次，若连续3次信号 AccrPedlPsd, GearMov, TrsmParkLockd的UB位未更新， 则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每100ms检测一次，若信号 AccrPedlPsd, GearMov, TrsmParkLockd的UB位未更新，则判定 为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每100ms检测一次，若信号 AccrPedlPsd, GearMov, TrsmParkLockd的UB位更新，则判定无 故障 | &nbsp; |

<details><summary>该表原文裁图（p.142 · 表 3） · CSV: [下载](assets/tables/p142_t3.csv)</summary>

![表 3@p.142](assets/pages/p142_t3.png)

</details>

<!-- table ok p.142 t3 bbox=(46.59652146049168, 511.82994842529297, 554.3011510512408, 758.6879516601563) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |

<details><summary>该表原文裁图（p.142 · 表 4） · CSV: [下载](assets/tables/p142_t4.csv)</summary>

![表 4@p.142](assets/pages/p142_t4.png)

</details>

<!-- table ok p.142 t4 bbox=(46.59652146049168, 768.6299362182617, 554.3011510512408, 791.2499465942383) -->

<!-- end p.142 -->

**原文：源 PDF 第 143 页**

<details><summary>展开本页原文截图</summary>

![p.143](assets/pages/p143.png)

</details>

| S-121-01 | D44B92 | Brake Booster Module (BBM) Component Failures Performance or incorrect operation |
| --- | --- | --- |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每200ms检测一次，若连续3次信号 EpbSts==15，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每200ms检测一次，若信号 EpbSts==15，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每200ms检测一次，若信号 EpbSts!=15，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.143 · 表 1） · CSV: [下载](assets/tables/p143_t1.csv)</summary>

![表 1@p.143](assets/pages/p143_t1.png)

</details>

<!-- table ok p.143 t1 bbox=(46.594285420009065, 130.27193298339844, 554.2874736785889, 339.1679321289063) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D12A86 | Interrupted Communication with Infotainment Head Unit (IHU) Bus Signal /Message Failures Signal invalid |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每80ms检测一次，若连续3次信号 IHUfail==1，则上报故障 | &nbsp; |
| Failed Criteria (故障失败条件) | 每80ms检测一次，若信号 IHUfail==1，则判定为故障 | &nbsp; |
| Passed Criteria (故障成功条件) | 每80ms检测一次，若信号 IHUfail!=1，则判定无故障 | &nbsp; |

<details><summary>该表原文裁图（p.143 · 表 2） · CSV: [下载](assets/tables/p143_t2.csv)</summary>

![表 2@p.143](assets/pages/p143_t2.png)

</details>

<!-- table ok p.143 t2 bbox=(46.594285420009065, 350.30993270874023, 554.2874736785889, 592.8479614257812) -->

| Function ID (关联故障ID) | DTC (来源与GNDP编码) | Description (对应编码的描述) |
| --- | --- | --- |
| S-121-01 | D44786 | Engine Control Module (ECM) Bus Signal /Message Failures Signal invalid |
| Warning Indicator (是否有故障指示) | NotificationId (故障灯&故障文言警示ID) | Fault indicator signal (触发CSD/HMI故障灯/文言指示的信号) |
| Yes | CSD-Notification 181 | DrvrAsscSysDisp==0x22 |
| Test Run Criteria (故障使能条件) | _ 在以下情况下，控制模块开始测试故障诊断码：  ·  1、车辆模式转换5±2s内应该限制故障检测。  ·  2、在车辆使用模式转换的5±2s内应该限制故障检测。  ·  3、车辆模式处于工厂（Factory）、运输(Transport)、撞击(Crash)模式时应禁止故障监控。  ·  4、当电源可用性受到限制时，所有DTC测试应被禁止。  ·  5、车辆电压处于10 -18V正常电压范围内才可检测。  ·  6、当前使用模式处于驾驶模式（Driving） | &nbsp; |
| Detection Criteria (故障上报条件) | 每40ms检测一次，若连续3次信号 DcDcActvd!=1、 EngSt1WdSts!=0x05 && 0x06 && 0x07 && 0x08，则上报故障 | &nbsp; |

<details><summary>该表原文裁图（p.143 · 表 3） · CSV: [下载](assets/tables/p143_t3.csv)</summary>

![表 3@p.143](assets/pages/p143_t3.png)

</details>

<!-- table ok p.143 t3 bbox=(46.594285420009065, 602.7899475097656, 554.2874736785889, 790.1278930664063) -->

<!-- end p.143 -->
