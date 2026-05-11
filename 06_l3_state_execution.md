# L3 State Execution

> 文档编号: `6.3.3.10.5.1.2.3` · 源 PDF 页: p.243–p.280

L2/L3 状态描述与执行逻辑，包括 OFF、ON、Searching、Quit、Pre active、Failure、APA/DPA Active、Suspend、Abort、Completed。

> **阅读指引**：每页都附有可折叠的 PDF 原文截图，便于与下面的结构化转写逐项比对；需求条目会以独立的字段表呈现。

---

##### 6.3.3.10.5.1.2.3.1 L2_State Description and Execution

##### 650463 v11a2 OFF

> **需求 `650463`** · 版本 `v11a2` · 起始于 p.243

| 字段 | 值 |
| --- | --- |
| 标题 | OFF |
| Purpose | OFF-10V |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 243 页**

<details><summary>展开本页原文截图</summary>

![p.243](assets/pages/p243.png)

</details>

当采用CAN通讯时（CCP#774 ==0x04）时，需实现以下需求：

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 接收到用户点击可泊车位时 AutPrkgHandSlotNrTrue=X； | And | &nbsp; |

<details><summary>该表原文裁图（p.243 · 表 1） · CSV: [下载](assets/tables/p243_t1.csv)</summary>

![表 1@p.243](assets/pages/p243_t1.png)

</details>

<!-- table ok p.243 t1 bbox=(43.984615325927734, 165.3119384765625, 539.1600341796875, 212.27993774414062) -->

When CAN communication is adopted (CCP#774 ==0x04), the following requirements need to be achieved:

自动泊车各执行状态：包括状态描述，该状态需要实现的逻辑，各状态对应的文言及语音需求

6.3.3.10.5.1.2.3.1 L2_State Description and Execution
自动泊车各个状态的描述以及在该状态下需要实现的逻辑

1. 该状态为APA功能未开启状态，包含后台搜索车位功能场景； 在该状态下，ASM子系统须发送当前所
  处的OFF状态信号。
·  当CCP#774 ==0x02 || 0x03（以太网通讯），须发送如下信号：

  CAN总线： DrvrAsscSysSts=0x00（ADCU与其它控制器之间）

<!-- end p.243 -->

**原文：源 PDF 第 244 页**

<details><summary>展开本页原文截图</summary>

![p.244](assets/pages/p244.png)

</details>

以太信号： ADStateService. ADSTSFeatureStatus.ApaState = 0x00（ADCU与DHU之间使用）

·  当CCP#774 ==0x04（CAN通讯），须发送如下信号：

  CAN总线： DrvrAsscSysSts=0x00
2. 在该状态下，满足如下条件时，ASM子系统进入后台搜车位功能，须实时后台搜索线车位。

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | Usage mode＝driving( VehModMngtGlbSafe1.UsgModSts1 ==0x0D) | and | &nbsp; |
| &nbsp; | Car mode＝Normal ( VehModMngtGlbSafe1.CarModSts1 ==0x0) | &nbsp; | &nbsp; |
| &nbsp; | 向前车速：0km/h≤车速≤25km/h（0km/h≤ VehSpdLgt .VehSpdLgtA≤25km/h && VehSpdLgt.VehSpdLgtQf ==0x03) \|\| 向后车速：0km/h≤车速≤11km/h（0km/h≤ VehSpdLgt .VehSpdLgtA≤11km/h && VehSpdLgt.VehSpdLgtQf ==0x03) \|\| 车辆静止 VehMtnSt==0x01 \|\| 0x02 \|\| 0x03 | &nbsp; | &nbsp; |
| &nbsp; | 满足APA自检条件 | &nbsp; | &nbsp; |
| &nbsp; | 泊车控制器（PAS/ADCU）无故障 | &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.244 · 表 1） · CSV: [下载](assets/tables/p244_t1.csv)</summary>

![表 1@p.244](assets/pages/p244_t1.png)

</details>

<!-- table ok p.244 t1 bbox=(46.386664920383026, 223.0399398803711, 554.339973449707, 496.27992248535156) -->

注：系统搜索车位成功，记忆该车位一段距离(TBD：15米），当前搜索到的车位不做显示。若此时驾驶
员开启泊车功能，须在APA界面显示已经搜索到的车位；若驾驶员不开启泊车功能，超过记忆距离15m

后，丢掉该车位。

3. ASM子系统须记忆APA功能是否是AVM界面激活的。

4. 当泊入的APA功能从Failure、Searching、PreActive、Quit状态跳转到OFF状态，ASM子系统须将原来所有搜到

的车位转换为后台搜到的车位。

在该状态下，除上述需求外，ASM须将所有发送信号置为默认值发送。

<!-- end p.244 -->

##### 650513 v20 ON

> **需求 `650513`** · 版本 `v20` · 起始于 p.245

| 字段 | 值 |
| --- | --- |
| 标题 | ON |
| Purpose | ON-10V |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 245 页**

<details><summary>展开本页原文截图</summary>

![p.245](assets/pages/p245.png)

</details>

·  When CCP#774 ==0x04(CAN communication), the following signal must be sent:
  CAN bus： DrvrAsscSysSts=0x00
2.In this state, when the following conditions are met, ASM subsystem enters the background parking search

function and must search online and ultrasonic parking Spaces in the background in real time.

Note: If the system successfully searches for a parking space, it will remember a certain distance (TBD: 15 meters)
of the parking space. The currently searched parking space will not be displayed. If the driver activates the parking
function at this time, the parking Spaces that have been searched must be displayed on the APA interface. If the
driver does not activate the parking function and exceeds the memory distance by 15 meters, the parking space will
be discarded.

3. The ASM subsystem must remember whether the APA function is activated through the AVM interface.

4. When the APA function of the parked vehicle jumps from the Failure, Searching, PreActive, Quit state to the OFF
state, the ASM subsystem must convert all the previously searched parking Spaces to those searched in the
background.

In this state, in addition to the above requirements, ASM must set all sent signals to the default values for sending

 1. 当APA功能处于开启状态，ASM子系统须发送APA为ON状态的信号。
·  当CCP#774 ==0x02 || 0x03（以太网通讯），须发送如下信号：

<!-- end p.245 -->

**原文：源 PDF 第 246 页**

<details><summary>展开本页原文截图</summary>

![p.246](assets/pages/p246.png)

</details>

CAN总线： DrvrAsscSysSts != 0x00（ADCU与其它控制器之间）
  以太信号： ADStateService. ADSTSFeatureStatus.ApaState != 0x00（ADCU与DHU之间使用）

   注：ON状态就是非OFF状态，包括Failure、Searching、Quit、PreActive、abort、Active、suspend以  及
Completed。

·  当CCP#774 ==0x04（CAN通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts != 0x00

   注：ON状态就是非OFF状态，包括Failure、Searching、Quit、PreActive、abort、Active、suspend以  及
Completed。

2. 在非Failure与非Abort状态下，ASM子系统须发送抑制发动机启停信号来保持发动机正常运转(
EngRunngReqByParkAssi=0x02)，在跳至OFF状态时，清除该信号( EngRunngReqByParkAssi=0x00)。
(可参考LC:VehPrkgDynCtrl中330716)

3. 在Active和Suspend状态且VMM==Normal+Driving( VehModMngtGlbSafe1.UsgMCodSts1==0x0D &&
VehModMngtGlbSafe1.CarModSts1==0x00)满足的情况下，ASM须发送VMM保持driving信号(
PrkgFctVMMModReq=0x01)使VMM维持在APA正常工作状态。直到在非Active且非Suspend状态下，清除
VMM保持信号( PrkgFctVMMModReq=0x00)。

4.当APA功能出于此状态时:
·  当CCP#774 ==0x02 || 0x03（以太网通讯），ASM子系统须向HMI子系统持续发送状态机信号
  ADStateService. ADSTSFeatureStatus.ApaState != 0x00，HMI子系统根据状态机进行APA视频流显示。

  （其中不包括由OFF跳转至的Failure状态）
·  当CCP#774 ==0x04（CAN通讯），ASM子系统须向HMI子系统持续发送状态机信号 DrvrAsscSysSts !=
  0x00，HMI子系统根据状态机进行APA视频流显示。（其中不包括由OFF跳转至的Failure状态）

5.在APA功能开启状态下，如果需要进入AVM界面，须发送进入AVM的请求信号：NoTouchingForAVMReq
=0x05:enter AVM

6.在Pre active，active及suspend状态下，ASM须判断后轮转向状态
6.1 当后轮转向出现故障时PVMCVehCtrlSts1.RWSActrSts != 0x01&&0x02，按照关联系统故障条件进

行处理。

6.2 当后轮转向未出现故障时PVMCVehCtrlSts1.RWSActrSts==0x01/0x02：
· 若算法支持后轮转向的规划控制，ASM发送解除抑制后轮转向信号SteerReInhibReq = 0x02，在其余状
  态下，清除该信号SteerReInhibReq = 0x00
· 若算法不支持后轮转向的规划控制，ASM须发送抑制后轮转向信号SteerReInhibReq = 0x01，在其余状
  态下，清除该信号SteerReInhibReq = 0x00；

<!-- end p.246 -->

**原文：源 PDF 第 247 页**

<details><summary>展开本页原文截图</summary>

![p.247](assets/pages/p247.png)

</details>

7.当识别到CCP#58 != 0X01，且APA状态机为非OFF时 ADStateService. ADSTSFeatureStatus.ApaState != 0x00

**表格（p.247 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.247](assets/pages/p247_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当  CCP#774 ==0x02 \|\| 0x03  （以太网通讯））

<!-- table degraded p.247 t1 reason=伪表头:匹配== llm=n -->

| 通讯）） | ，ASM子系统须给空悬子系统发送锁定空悬信号 | &nbsp; |
| --- | --- | --- |
| ASM子系统给空悬发送解锁空悬信号 | &nbsp; | ； |

<details><summary>该表原文裁图（p.247 · 表 2） · CSV: [下载](assets/tables/p247_t2.csv)</summary>

![表 2@p.247](assets/pages/p247_t2.png)

</details>

<!-- table ok p.247 t2 bbox=(46.19999694824219, 185.87994384765625, 310.6199951171875, 222.2399444580078) -->

8.当APA处于ON状态时，ASM子系统需要给还原世界发送泊入状态信号ApaParkingStatus.Park_In=0x1 及

泊出状态信号 ApaParkingStatus.Park_Out=0x1。

<!-- end p.247 -->

##### 650464 v4a12a1 Searching

> **需求 `650464`** · 版本 `v4a12a1` · 起始于 p.248

| 字段 | 值 |
| --- | --- |
| 标题 | Searching |
| Purpose | Searching-10V |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 248 页**

<details><summary>展开本页原文截图</summary>

![p.248](assets/pages/p248.png)

</details>

6.In Pre active, active, and suspend states, ASM must determine the rear-wheel steering state
6.1 When the rear wheel steering failure PVMCVehCtrlSts4.RWSActrSts! = 0x01&&0x02, ASM sends

SteerReInhibReq=0x00 to continue controlling the car according to the normal parking process
6.2 When the rear wheel steering failurePVMCVehCtrlSts4.RWSActrSts == 0x01/0x02:
·  If the algorithm supports rear-wheel steering planning control, ASM sends the rear-wheel steering signal
  SteerReInhibReq = 0x02, and in other states, clears the signal SteerReInhibReq = 0x00
·  If the algorithm does not support rear-wheel steering planning control, ASM must send a rear-wheel steering
  suppression signal SteerReInhibReq = 0x01, and in other states, clear the signal SteerReInhibReq = 0x00.
7. When is identified CCP#58 != 0x01 and APA state machine for the OFF ADStateService. ADSTSFeatureStatus
.ApaState != 0x00（CCP#774 ==0x02 || 0x03(Ethernet communication)） || DrvrAsscSysSts != 0x00（CCP#774

==0x04(CAN communication)）, the ASM subsystem must send the lock air suspension signal

SuspLockReq=0x01 to the air suspension subsystem; When the APA state machine jumps to OFF, the ASM
subsystem sends an unlock air suspension signal SuspLockReq=0x00 to the air suspension.
8. When APA is in the ON state, the ASM subsystem needs to send the inbound status signal
ApaParkingStatus.Park_In=0x01 and the outbound status signal ApaParkingStatus.Park_Out=0x01 to the
restoring world.

**表格（p.248 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.248](assets/pages/p248_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v4a12a1 change log:
> 1  ）  Seaching  状态下：内容更新：
> 3.3  当车辆静止  &  （非  P  档  \|\|  未踩刹车  \|\|Autohold  未激活  \|\|  非保压）时，须继续搜索车位。更新
> 为当车辆静止  &  （非  P  档  &  未踩刹车  &Autohold  未激活  &  非保压）时，须继续搜索车位。
> 4.2  默认推荐车位的更新逻辑（  1  ）每一次进行车位标号逻辑更新时，都需要默认推荐  1  号车
> 位作为目标车位。更新为每一次进行车位标号逻辑更新时，需要按照  4.1  的流程重新判定默
> 认推荐车位。
> 5.  目标车位的逻辑如下：（  1  ）标号为  1  号的车位须为系统默认车位，被默认选中为目标车
> 位。更新为被默认选中为目标车位。
> 9.2  纵向握手期间：若超过  500ms  纵向未握手成功  ，且，超过  10s  （  TBD  ）未建压成功，则
> ASM  停止发送纵向握手请求信号，且退出功能。（优先级：终止条件＞超过  500ms  纵向未
> 握手成功且超过  10s  （  TBD  ）未建压成功）更新为若超过  500ms  纵向未握手成功  \|\|  纵向握手
> 成功后，超过  10s  （  TBD  ）未建压成功，则  ASM  停止发送纵向握手请求和建压信号，且退出
> 功能。（优先级：终止条件＞超过  500ms  纵向未握手成功且超过  10s  （  TBD  ）未建压成功）
> 2  ）删除：  3.5  如果检测到车辆处于未挂  P  档且未踩刹车且  autohold  未激活且非保压的静止状
> 态时，车位不可以被标号。

<!-- table degraded p.248 t1 reason=伪表头:匹配\\\|\\\| / 长度P75=580 / 格数稀疏2<7.2 llm=n -->

1.该状态表明APA功能处于搜索车位的状态，在该状态下，ASM子系统须发送当前所处的Searching状态

信号。
·  当CCP#774 ==0x02 || 0x03（以太网通讯），须发送如下信号：

**表格（p.248 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.248](assets/pages/p248_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> DrvrAsscSysSts  = 0x03  （  ADCU  与其它控制器之间）
> ADStateService  .  ADSTSFeatureStatus  .ApaState  = 0x03  （  ADCU  与  DHU  之间使用）

<!-- table degraded p.248 t2 reason=伪表头:匹配0x[0-9a-fA-F]+ llm=n -->

<!-- end p.248 -->

**原文：源 PDF 第 249 页**

<details><summary>展开本页原文截图</summary>

![p.249](assets/pages/p249.png)

</details>

·  当CCP#774 ==0x04（CAN通讯），须发送如下信号：

**表格（p.249 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.249](assets/pages/p249_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> CAN  总线：  DrvrAsscSysSts  = 0x03
> 2.  此状态表明  APA  功能已状态开启，处于横纵向握手前的状态，该状态无时长限制。

<!-- table degraded p.249 t1 reason=伪表头:匹配0x[0-9a-fA-F]+ llm=n -->

**表格（p.249 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.249](assets/pages/p249_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 泊入：
> 1.  车位搜索
> 1.1 ASM  子系统须根据车辆行驶状态和车速搜索自车两边的车位。
> 1.2 ASM  子系统搜索车位时，当检测到车辆为：  （  R  挡  DrvgDirDes  =0x01  且车速
> DrvgDirDes  !=0x01  且车速  VehSpdLgt  ≤30kph  ）  \|\|  车辆静止  VehMtnSt  ==0x01 \|\| 0x02

<!-- table degraded p.249 t2 reason=伪表头:只1个非空 / 宽表可用列1<2 llm=n -->

**表格（p.249 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.249](assets/pages/p249_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 1.2 ASM  子系统搜索车位时，当检测到车辆为：  （  R  挡  DrvgDirDes  =0x01  且车速  VehSpdLgt  ≤11kph  ）  \|\|  （非  R  挡
> DrvgDirDes  !=0x01  且车速  VehSpdLgt  ≤30kph  ）  \|\|  车辆静止  VehMtnSt  ==0x01 \|\| 0x02 \|\| 0x03  时  ，需搜索划线车位
> 和空间车位，且同时支持搜索垂直车位、水平车位、斜列车位（具体要求见  KPI  ）。
> 1.3  搜车位过程中，需要对搜索到的车位进行记忆，记忆距离  15m  ，车位记忆从车位释放开始；当车位超
> 过记忆距离时，可以丢弃该车位。
> 1.4  当  ASM  子系统搜到车位时，须按照如下原则释放：
> （  1  ）对于搜到的车位，同时满足空间车位定义和线车位定义，按照线车位定义的类型释放。
> （  2  ）对于搜到的车位，同时满足水平车位定义和垂直车位定义，若有参考车，按参考车停放的方式进行
> 车位释放，若无参考车，按照垂直车位释放。
> （  3  ）对于搜到的车位，当该车位已按照一种车位释放后，不再更改车位定义。
> 注  : 1.  上述内容逻辑优先级从高到低排列。  2.  其他未定义的场景需要综合环境考虑，如附近有参考车据，
> 根参考车进行车位释放，无参考车的单边障碍物（墙、柱）不释放车位。
> 1.5  漂移能力应覆盖的车位类型应该包含：斜列车位、不带轮挡且不带地锁的水平车位、垂直车位、断头路车位、
> 极窄车位、水平纵向受限（短）车位。

<!-- table degraded p.249 t3 reason=伪表头:只1个非空 llm=n -->

**表格（p.249 · 表 4）· 复杂表以原文裁图呈现**

![表 4@p.249](assets/pages/p249_t4.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 2.  车位显示
> 2.1 ASM  子系统搜索到车位后，  需要给  ASM  还原世界发送车位状态：
> （  1  ）当  ASM  检测到车位能够规划出路径时，  ASM  控制子系统需要给  ASM  还原世界发送该车位为可泊的信号

<!-- table degraded p.249 t4 reason=伪表头:只1个非空 llm=n -->

SlotSts=0x01。
（2）当ASM检测到车位不能规划出路径时，ASM控制子系统需要给ASM还原世界发送该车位为不可泊的信号
SlotSts=0x02。

**表格（p.249 · 表 5）· 复杂表以原文裁图呈现**

![表 5@p.249](assets/pages/p249_t5.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> （  3  ）当  ASM  检测到车位能够支持漂移泊入时，  ASM  控制子系统需要给  ASM  还原世界发送该车位为支持漂移泊车车
> 位的信号  DPASlotTyp =0x01  。
> 2.2  从泊入的  Searching  状态跳转到泊出的  Searching  状态，再跳转回泊入的  Searching  ，  ASM  子系统须将
> 原来泊入  Searching  状态下的所有车位呈现。

<!-- table degraded p.249 t5 reason=伪表头:只1个非空 llm=n -->

**表格（p.249 · 表 6）· 复杂表以原文裁图呈现**

![表 6@p.249](assets/pages/p249_t6.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 3.  车位标号
> 3.1  当  ASM  子系统搜索到车位，且检测到车位在前台显示，  且同时检测到车辆处于静止状态

<!-- table degraded p.249 t6 reason=伪表头:只1个非空 llm=n -->

|| 0x02 || 0x03，且此时为P挡 DrvgDirDes==0x00或踩刹车 BrkPedlPsd.BrkPedlPsd==0x01或Autohold激活

<!-- end p.249 -->

**原文：源 PDF 第 250 页**

<details><summary>展开本页原文截图</summary>

![p.250](assets/pages/p250.png)

</details>

LampReqByVehHld==0x01或保压状态 StandStillMgrStsForHld==0x03时，需要对前台显示的车位进行数字标号，

**表格（p.250 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.250](assets/pages/p250_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 标号逻辑为：
> （  1  ）数字标号从  1  开始，上限为  16  。
> （  2  ）数字标号车位距离  车位开口线中心与驾驶员所在位置的欧氏距离  位置依次编号，最近的标为  1  ，依次类
> 推。若左右两侧车位距离相等，则先标号右侧；上下车位距离相等，则先标号上侧。
> 注：  驾驶员位置定义：纵向  X  位置在  B  柱，横向  Y  位置在车辆中心偏左  40cm

<!-- table degraded p.250 t1 reason=伪表头:只1个非空 llm=n -->

**表格（p.250 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.250](assets/pages/p250_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> （  3  ）当只有记忆车位时，不对记忆车位进行标号。
> 3.2  车辆再次移动时，须继续搜索车位；  当再次满足车辆静止  V

<!-- table degraded p.250 t2 reason=伪表头:只1个非空 llm=n -->

**表格（p.250 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.250](assets/pages/p250_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 或踩刹车  BrkPedlPsd  .BrkPedlPsd==0x01  或  Autohold  激活

<!-- table degraded p.250 t3 reason=伪表头:匹配== llm=n -->

**表格（p.250 · 表 4）· 复杂表以原文裁图呈现**

![表 4@p.250](assets/pages/p250_t4.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 状态  StandStillMgrStsForHld  ==0x03  时，需要重新进行标号逻辑。
> 3.3  当车辆静止  &  （非  P  档  &  未踩刹车  &Autohold  未激活  &  非保压）时，须继续搜索车位。当再次满足车辆静止

<!-- table degraded p.250 t4 reason=伪表头:匹配== llm=n -->

VehMtnSt==0x01 || 0x02 || 0x03，且此时为P挡 DrvgDirDes==0x00或踩刹车 BrkPedlPsd.BrkPedlPsd==0x01或
AutoholdLampReqByVehHld==0x01或保压状态 StandStillMgrStsForHld==0x03时，需要重新进行标号逻辑。
3.4 当车辆处于静止状态 VehMtnSt==0x01 || 0x02 || 0x03，且此时为P挡 DrvgDirDes==0x00或踩刹车 BrkPedlPsd
.BrkPedlPsd==0x01或Autohold激活 LampReqByVehHld==0x01或保压状态 StandStillMgrStsForHld==0x03时，当

任意标号车位失效后不刷新上述标号逻辑。

3.5 标号车位显示的样式以UI为准，但标号数字须能完全显示给用户（具体见UI）。

**表格（p.250 · 表 5）· 复杂表以原文裁图呈现**

![表 5@p.250](assets/pages/p250_t5.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 4.  默认推荐车位
> 4.1  在泊入逻辑中，当  ASM  子系统搜索到车位，  并且检测到车辆处于静止状态

<!-- table degraded p.250 t5 reason=伪表头:只1个非空 llm=n -->

0x03，且此时为P挡 DrvgDirDes==0x00或踩刹车 BrkPedlPsd.BrkPedlPsd==0x01或Autohold激活

**表格（p.250 · 表 6）· 复杂表以原文裁图呈现**

![表 6@p.250](assets/pages/p250_t6.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 或保压状态  StandStillMgrStsForHld  ==0x03  ，需要默认选中一个车位：

<!-- table degraded p.250 t6 reason=伪表头:匹配== llm=n -->

**表格（p.250 · 表 7）· 复杂表以原文裁图呈现**

![表 7@p.250](assets/pages/p250_t7.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 4.1.1  若可用车位数量＞  1  ，且标号前  3  的车位为不同类型的车位，则默认推荐最好泊的车位（优先级：非
> 窄车位＞窄车位＞机械车位＞  仅支持漂移泊车的车位  ）
> 4.1.2  若不满足条件  4.1.1  ，则默认推荐  1  号车位。
> 4.2  默认推荐车位的更新逻辑
> （  1  ）每一次进行车位标号逻辑更新时，需要按照  4.1  的流程重新判定默认推荐车位。

<!-- table degraded p.250 t7 reason=伪表头:只1个非空 llm=n -->

<!-- end p.250 -->

**原文：源 PDF 第 251 页**

<details><summary>展开本页原文截图</summary>

![p.251](assets/pages/p251.png)

</details>

5. 目标车位
5.1 在指尖泊车的逻辑中，若路径规划成功时，自定义车位框即为目标车位。
5.2 在泊入的逻辑中，用户可以通过点击屏幕进行目标车位选择，ASM子系统须响应用户的点击车位选

择。目标车位的逻辑如下：

（1）被默认选中为目标车位。
（2）用户点击的车位为目标车位。
（3）只有一个目标车位，即最终系统泊入的车位，且目标车位显示高亮（显示样式以UI为准）
（4）若用户通过AVM界面进入APA功能，满足用户泊车意图的推荐的车位须将推荐车位置为目标车位

| （详见ID： | &nbsp; | 652548 或1042380 | &nbsp; | ） |
| --- | --- | --- | --- | --- |
| （5）当有目标车位时， | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| 5.2 | 车辆处于静止状态 | &nbsp; | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | 或Autohold激活 | &nbsp; |

<details><summary>该表原文裁图（p.251 · 表 1） · CSV: [下载](assets/tables/p251_t1.csv)</summary>

![表 1@p.251](assets/pages/p251_t1.png)

</details>

<!-- table ok p.251 t1 bbox=(46.19999694824219, 296.66996002197266, 213.0, 370.3799540201823) -->

**表格（p.251 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.251](assets/pages/p251_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 为  P  挡  DrvgDirDes  ==0x00  或踩刹车  BrkPedlPsd
> 或保压状态  StandStillMgrStsForHld  ==0x03  ，用

<!-- table degraded p.251 t2 reason=伪表头:只1个非空 llm=n -->

**表格（p.251 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.251](assets/pages/p251_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 户可以通过点击切换车位选择，同时切换目标车位标记；  当车辆处于非静止  \|\|  （非  P  挡  &  非踩刹车  &  非  Autohold&
> 非保压状态）  时，用户不可以切换车位选择。

<!-- table degraded p.251 t3 reason=伪表头:匹配\\\|\\\| llm=n -->

6.车头车尾泊入

6.1 当APA处于泊入Searching状态，若ASM子系统未接收到HMI发送的车头车尾切换按键的信号，默认为车尾泊
入；若ASM子系统接收到HMI发送的车头车尾切换按键的信号，ASM子系统不需要重新进行路径规划，但是需要按

照切换后的方式进行泊入。

6.2 当APA处于指尖泊车Searching状态，若ASM子系统未接收到HMI发送的车头车尾切换按键的信号，则按照默认
车模的车头车尾朝向进行泊入；若ASM子系统接收到HMI发送的车头车尾切换按键的信号，ASM子系统不需要重新

进行路径规划，但是需要按照切换后的朝向进行泊入。

7.路径规划（预规划）
7.1 ASM子系统对于可泊车位后台预先进行路径规划，减少路径规划的等待时间，须按照如下原则进行路

径规划：

（1）依照车位标号顺序依次完成路径规划
（2）若该车型泊车配置支持车头/车尾不同朝向泊入，在后台路径预规划时需要对车头/车尾不同朝向的

泊入路径进行规划

**表格（p.251 · 表 4）· 复杂表以原文裁图呈现**

![表 4@p.251](assets/pages/p251_t4.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 8.  从泊入界面跳转到泊出界面
> 8.1  当  APA  处于泊入界面，且车辆处于静止状态，且此时为  P  挡或踩刹车或  Autohold  或保压状态时，若满足泊出意
> 图，则自动跳转至泊出界面。

<!-- table degraded p.251 t4 reason=伪表头:只1个非空 llm=n -->

9.纵向握手（保压）策略：当ASM检测进入泊入Searching界面时，有目标车位，且车辆处于踩刹车静止（未挂P
挡，且Autohold未激活）时，需进行以下操作：

<!-- end p.251 -->

**原文：源 PDF 第 252 页**

<details><summary>展开本页原文截图</summary>

![p.252](assets/pages/p252.png)

</details>

**表格（p.252 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.252](assets/pages/p252_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 9.1  纵向握手前，  ASM  须进行握手期间的故障检测。
> （  1  ）  若满足检测，  ASM  发送纵向握手请求信号（  PrkgAssiElectcSta
> （  PrkgStandstillReq  ==0x1  ）。
> （  2  ）若不满足检测，则维持现状，不复用原  Pre Active  的跳转逻辑。
> 9.2  纵向握手期间
> （  1  ）握手期间，若检测到  Autohold  激活（  LampReqByVehHld  ==0x0
> 干预（  EPB状态从释放（  EpbSts  == 0x09:ActrAllReld）跳变到拉起(

<!-- table degraded p.252 t1 reason=伪表头:只1个非空 llm=n -->

**表格（p.252 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.252](assets/pages/p252_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> ==0x7）  和建压信号

<!-- table degraded p.252 t2 reason=伪表头:匹配== llm=n -->

AccrPedlPsd.AccrPedlPsd=='1:Yes' & AccrPedlPsd.AccrPedlPsdSts=='1:Yes'），则ASM停止发送纵向握手请求信
号，且APA保持Searching状态。
（2）握手期间中断条件复用控车前的逻辑（Quit），遇到中断条件时，ASM仍旧发送纵向握手请求信号；终止条
件复用控车前的逻辑，遇到终止条件时（Failure），ASM停止发送纵向握手请求信号，并退出功能。
（3）握手期间，若用户主动退出功能，则ASM停止发送纵向握手请求信号，并退出功能。
（4）若超过500ms纵向未握手成功 || 纵向握手成功后，超过10s（TBD）未建压成功，则ASM停止发送纵向握手请
求和建压信号，且退出功能。（优先级：终止条件＞超过500ms纵向未握手成功且超过10s（TBD）未建压成功）

**表格（p.252 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.252](assets/pages/p252_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 9.3  纵向握手成功且建压成功后：
> （  1  ）纵向握手和建压成功后，控车逻辑复用  Active  逻辑。
> （  2  ）纵向握手成功且建压成功后，若检测到  Autohold  激活  (
> 0x01/0x03  、  EPB  干预（  EPB状态从释放（  EpbSts  == 0x09

<!-- table degraded p.252 t3 reason=伪表头:只1个非空 llm=n -->

0x03:AllAppld)）、油门干预（ AccrPedlPsd.AccrPedlPsd=='1:Yes' & AccrPedlPsd.AccrPedlPsdSts=='1:Yes'），则

**表格（p.252 · 表 4）· 复杂表以原文裁图呈现**

![表 4@p.252](assets/pages/p252_t4.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> ASM  发送断开握手的请求，且  APA  保持  Searching  状态。
> （  3  ）纵向握手成功且建压成功后，中断条件复用控车前的逻辑（  Quit  ），遇到中断条件时，不断开纵向握手；终止
> 条件复用控车前的逻辑，遇到终止条件时（  Failure  ），断开纵向握手，并退出功能。
> （  4  ）握手期间，若用户主动退出功能，则  ASM  停止发送纵向握手请求信号，并退出功能。
> 9.4  界面跳转
> （  1  ）若  ASM  检测到进入泊出时，仍保持纵向握手，进入泊出  searching  界面。
> （  2  ）若  ASM  收到  HMI  发送的点击指尖泊车按键的信号时  ADUserOperationService  .  ADUOCustomParkingInf  .
> IdtADUOCustomParking  .CustomParkFlag=0x00/0x02  （  当  CCP#774 ==0x02 \|\| 0x03  （以太网通讯））或

<!-- table degraded p.252 t4 reason=伪表头:只1个非空 llm=n -->

APACustomPrkgReqCAN==0x01/0x02（当CCP#774 ==0x04（CAN通讯）），仍保持纵向握手，进入自定义泊车
searching界面。
9.5 当建压成功后须持续发送建压请求信号 PrkgStandstillReq==0x1，直至断开握手。

9.6 若收到HMI发送的点击“开始泊车”按键的信号 DrvrAsscSysBtnPush = 0x08，则ASM停止发送纵向握手请求信

号；

泊出：

1.此状态表明APA功能已状态开启，处于泊出方向选择状态。该状态下，无时长限制。

2.当APA处于泊出的Searching时，若车辆位置不满足泊出意图判定 || ASM判断车辆两侧均不可泊，APA会退出泊出
界面，跳转到泊入的Searching界面。（ASM判断车辆两侧均不可泊时，在此4s期间，ASM不检测从
Searching to Quit的中断条件）

<!-- end p.252 -->

##### 指尖泊车

**原文：源 PDF 第 253 页**

<details><summary>展开本页原文截图</summary>

![p.253](assets/pages/p253.png)

</details>

3. 当APA处于泊出Searching状态，当且仅有一个高亮状态的泊出方向，即为车辆泊出的方向。

4.纵向握手（保压）策略：当ASM检测到进入泊出界面时，且车辆处于静止状态，且此时为踩刹车、未挂P挡，且
Autohold未激活时，需进行以下操作：
4.1 纵向握手前，ASM须先进行握手前的故障检测（详见ID：665178）
（1）若不满足检测，则维持Searching状态，不复用原Pre Active的跳转逻辑。

**表格（p.253 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.253](assets/pages/p253_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> p  ==0x7  和建压信号

<!-- table degraded p.253 t1 reason=伪表头:匹配== llm=n -->

PrkgStandstillReq==0x1。

4.2 纵向握手期间

干预（EPB状态从释放（ EpbSts == 0x09:ActrAllReld）跳变到拉起(EpbSts == 0x03:AllAppld)）、油门干预（
AccrPedlPsd.AccrPedlPsd=='1:Yes' & AccrPedlPsd.AccrPedlPsdSts=='1:Yes'）
则ASM停止发送纵向握手请求信号，且APA保持Searching状态。
（2）握手期间中断条件复用控车前的逻辑（Quit），遇到中断条件时，ASM仍旧发送纵向握手请求信号；终止条
件复用控车前的逻辑，遇到终止条件时（Failure），ASM停止发送纵向握手请求信号，并退出功能。
（3）握手期间，若用户主动退出功能，则ASM停止发送纵向握手请求信号，并退出功能。
（4）若超过500ms纵向未握手成功 ，且，超过10s（TBD）未建压成功，则ASM停止发送纵向握手请求信号，且

**表格（p.253 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.253](assets/pages/p253_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 退出功能。（优先级：终止条件＞超过  500ms  纵向未握手成功且超过  10s  （  TBD  ）未建压成功）
> 4.3  纵向握手成功且建压成功后：
> （  1  ）纵向握手和建压成功后，控车逻辑复用  Active  逻辑。
> （  2  ）纵向握手成功且建压成功后，若检测到  Autohold  激活（  LampReqByVehHld  ==0x01)  、挡位
> 0x01/0x03  、  EPB  干预（  EPB状态从释放（  EpbSts  == 0x09:ActrAllReld）跳变到拉起(  EpbSts  =

<!-- table degraded p.253 t2 reason=伪表头:只1个非空 llm=n -->

0x03:AllAppld)）、油门干预（ AccrPedlPsd.AccrPedlPsd=='1:Yes' & AccrPedlPsd.AccrPedlPsdSts=='1:Yes'）

**表格（p.253 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.253](assets/pages/p253_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 则  ASM  发送断开握手的请求，且  APA  保持  Searching  状态。
> （  3  ）纵向握手成功且建压成功后，中断条件复用控车前的逻辑（  Quit  ），遇到中断条件时，不断开纵向握手；终止
> 条件复用控车前的逻辑，遇到终止条件时（  Failure  ），断开纵向握手，并退出功能。
> （  4  ）握手期间，若用户主动退出功能，则  ASM  停止发送纵向握手请求信号，并退出功能。
> 4.4  界面跳转
> （  1  ）若  ASM  检测到进入泊入时，仍保持纵向握手，进入泊出  searching  界面。
> （  2  ）若  ASM  收到  HMI  发送的点击指尖泊车按键的信号时  ADUserOperationService  .  ADUOCustomParkingInf  .
> IdtADUOCustomParking  .CustomParkFlag=0x00/0x02  （  当  CCP#774 ==0x02 \|\| 0x03  （以太网通讯））或

<!-- table degraded p.253 t3 reason=伪表头:只1个非空 llm=n -->

APACustomPrkgReqCAN==0x01/0x02（当CCP#774 ==0x04（CAN通讯）），仍保持纵向握手，进入自定义泊车
searching界面。
4.5 当建压成功后须持续发送建压请求信号 PrkgStandstillReq==0x1，直至断开握手。

4.6 若收到HMI发送的点击“开始泊车”按键的信号 DrvrAsscSysBtnPush = 0x08，则ASM停止发送纵向握手请求信

号；

指尖泊车：

此状态表明指尖泊车功能已状态开启，处于横纵向握手前的状态。该状态下，无时长限制。

<!-- end p.253 -->

**原文：源 PDF 第 254 页**

<details><summary>展开本页原文截图</summary>

![p.254](assets/pages/p254.png)

</details>

1. 当APA处于指尖泊车的Searching状态时，若ASM接收到HMI发送的用户点击我要泊车（原退出指尖泊车）按键的
信号，退出指尖泊车界面，并通过泊入泊出意图来判断进入泊入还是泊出（详见ID：665350）：
（1）若此时满足泊入条件，则进入泊入Searching界面。
（2）若此时满足泊出条件，则进入泊出Searching界面。
2.纵向握手（保压）策略：当ASM检测到进入指尖泊车界面时，且车辆处于静止状态，且此时为踩刹车、未挂P
挡，且Autohold未激活时，需进行以下操作：
2.1 纵向握手前，ASM须先进行握手前的故障检测（详见ID：665178）
（1）若不满足检测，则维持Searching状态，不复用原Pre Active的跳转逻辑。

**表格（p.254 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.254](assets/pages/p254_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> p  ==0x7  和建压信号

<!-- table degraded p.254 t1 reason=伪表头:匹配== llm=n -->

PrkgStandstillReq==0x1。

2.2 纵向握手期间

干预（EPB状态从释放（ EpbSts == 0x09:ActrAllReld）跳变到拉起(EpbSts == 0x03:AllAppld)）、油门干预（
AccrPedlPsd.AccrPedlPsd=='1:Yes' & AccrPedlPsd.AccrPedlPsdSts=='1:Yes'）
则ASM停止发送纵向握手请求信号，且APA保持Searching状态。
（2）握手期间中断条件复用控车前的逻辑（Quit），遇到中断条件时，ASM仍旧发送纵向握手请求信号；终止条
件复用控车前的逻辑，遇到终止条件时（Failure），ASM停止发送纵向握手请求信号，并退出功能。

**表格（p.254 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.254](assets/pages/p254_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> （  3  ）握手期间，若用户主动退出功能，则  ASM  停止发送纵向握手请求信号，并退出功能。
> （  4  ）若超过  500ms  纵向未握手成功  ，且，超过  10s  （  TBD  ）未建压成功，则  ASM  停止发送纵向握手请求信号，且
> 退出功能。（优先级：终止条件＞超过  500ms  纵向未握手成功且超过  10s  （  TBD  ）未建压成功）
> 2.3  纵向握手成功且建压成功后：
> （  1  ）纵向握手和建压成功后，控车逻辑复用  Active  逻辑。
> （  2  ）纵向握手成功且建压成功后，若检测到  Autohold  激活（  LampReqByVehHld  ==0x01)  、挡位干预  GearMov  ==
> 0x01/0x03  、  EPB  干预（  EPB状态从释放（  EpbSts  == 0x09:ActrAllReld）跳变到拉起(  EpbSts  ==

<!-- table degraded p.254 t2 reason=伪表头:只1个非空 llm=n -->

0x03:AllAppld)）、油门干预（ AccrPedlPsd.AccrPedlPsd=='1:Yes' & AccrPedlPsd.AccrPedlPsdSts=='1:Yes'）

**表格（p.254 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.254](assets/pages/p254_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 则  ASM  发送断开握手的请求，且  APA  保持  Searching  状态。
> （  3  ）纵向握手成功且建压成功后，中断条件复用控车前的逻辑（  Quit  ），遇到中断条件时，不断开纵向握手；终止
> 条件复用控车前的逻辑，遇到终止条件时（  Failure  ），断开纵向握手，并退出功能。
> （  4  ）握手期间，若用户主动退出功能，则  ASM  停止发送纵向握手请求信号，并退出功能。
> 2.4  界面跳转
> 2.4.1  若  ASM  检测到进入泊入时，仍保持纵向握手，进入泊入  searching  界面。
> 2.4.2  若  ASM  检测到进入泊出时，仍保持纵向握手，进入泊出  searching  界面。
> 2.4.3  若  ASM  收到  HMI  发送的点击指尖泊车按键的信号时  ADUserOperationService  .  ADUOCustomParkingInf  .
> IdtADUOCustomParking  .CustomParkFlag=0x00/0x02  （  当  CCP#774 ==0x02 \|\| 0x03  （以太网通讯））或

<!-- table degraded p.254 t3 reason=伪表头:只1个非空 llm=n -->

APACustomPrkgReqCAN==0x01/0x02（当CCP#774 ==0x04（CAN通讯）），仍保持纵向握手，进入自定义泊车
searching界面。
2.5 当建压成功后须持续发送建压请求信号 PrkgStandstillReq==0x1，直至断开握手。

2.6 若收到HMI发送的点击“开始泊车”按键的信号 DrvrAsscSysBtnPush = 0x08，则ASM停止发送纵向握手请求信

号；

<!-- end p.254 -->

**原文：源 PDF 第 255 页**

<details><summary>展开本页原文截图</summary>

![p.255](assets/pages/p255.png)

</details>

Eng：

1.This status indicates that the APA function is in the state of Searching for parking Spaces. In this state, the ASM
subsystem must send the current Searching status signal.
·  When CCP#774 ==0x02 || 0x03(Ethernet communication), the following signal must be sent:
  CAN bus： DrvrAsscSysSts DrvrAsscSysSts = 0x03
  Ethernet signal： ADStateService. ADSTSFeatureStatus.ApaState = 0x03

·  When CCP#774 ==0x04(CAN communication), the following signal must be sent:
  CAN bus： DrvrAsscSysSts DrvrAsscSysSts = 0x03
2. In this state, the ASM subsystem must send corresponding classical Chinese prompts (for details, see: 650399)
and voice prompt signals (for details, see: 650402).

Park-in
1. Parking space search
1.1 The ASM subsystem must search for parking Spaces on both sides of the vehicle based on its driving status
and speed.
1.2 When the ASM subsystem searches for parking Spaces, if the detected vehicle is: (R gear DrvgDirDes=0x01
and the vehicle speed VehSpdLgt≤11kph)/(Non-R gear DrvgDirDes!) When the vehicle speed VehSpdLgt is ≤30kph
and the vehicle is stationary with VehMtnSt==0x01, 0x02, and 0x03, it is necessary to search for marked parking
Spaces and space parking Spaces, and simultaneously support the search for vertical parking Spaces, horizontal
parking Spaces, and inclined train Spaces (for specific requirements, please refer to KPI).
1.3 During the process of searching for parking Spaces, it is necessary to remember the found parking Spaces.
The memory distance is 15 meters, and the parking space memory starts from the release of the parking space.
When a parking space exceeds the memory distance, it can be discarded.
1.4 When the ASM subsystem detects a parking space, it must be released in accordance with the following
principles:
(1) For the found parking Spaces that simultaneously meet the definitions of spatial parking Spaces and linear
parking Spaces, they will be released according to the types defined as linear parking Spaces.
(2) For the found parking Spaces, if both the horizontal and vertical parking space definitions are met, if there is a
reference vehicle, the parking Spaces will be released in the way the reference vehicle is parked; if there is no
reference vehicle, they will be released as vertical parking Spaces.
(3) For the parking Spaces found, once they have been released as one type of parking space, the definition of the
parking space will not be changed.
Note: 1. The above content is arranged in descending order of logical priority. 2. For other undefined scenarios, a
comprehensive environmental consideration is required. For instance, if there is a reference vehicle nearby, the
parking space will be released based on the reference vehicle. If there is no single-sided obstacle (wall, column)
without a reference vehicle, the parking space will not be released.

<!-- end p.255 -->

**原文：源 PDF 第 256 页**

<details><summary>展开本页原文截图</summary>

![p.256](assets/pages/p256.png)

</details>

The types of parking Spaces that should be covered by the drift capability should include: inclined train Spaces,
horizontal parking Spaces without wheel guards and without ground locks, vertical parking Spaces, dead-end road
parking Spaces, extremely narrow parking Spaces, and horizontally and longitudinally restricted (short) parking
Spaces.

2. Parking space display
2.1 After the ASM subsystem searches for a parking space, it needs to send the parking space status to the ASM
Restore World:
(1) When ASM detects that the parking space can be planned with a path, the ASM control subsystem needs to
send a signal SlotSts=0x01 to the ASM restore world indicating that the parking space is available.
(2) When ASM detects that the parking space cannot be planned with a path, the ASM control subsystem needs to
send a signal SlotSts=0x02 to the ASM restore world indicating that the parking space is uninhabitable.
(3) When ASM detects that a parking space can support drift parking, the ASM control subsystem needs to send a
signal DPASlotTyp =0x01 to the ASM restore world indicating that the parking space supports drift parking.
2.2 When jumping from the Searching state of parking in to the Searching state of parking out and then back to the
Searching state of parking in, the ASM subsystem must present all parking Spaces that were originally in the
Searching state of parking.

3. Parking space numbering
3.1 When the ASM subsystem searches for a parking space, detects that it is displayed on the front desk, and
simultaneously detects that the vehicle is stationary, VehMtnSt==0x01/0x02/0x03 And at this time, when the P gear
DrvgDirDes==0x00 or the brake BrkPedlPsd.BrkPedlPsd==0x01 or the Autohold activation
LampReqByVehHld==0x01 or the pressure-holding state StandStillMgrStsForHld==0x03, The parking Spaces
displayed on the front desk need to be digitally labeled. The labeling logic is:
(1) The numerical labels start from 1 and the upper limit is 16.
(2) The numerically labeled parking Spaces are numbered in sequence based on the Euclidean distance positions
from the center of the parking space opening line to the driver's location. The nearest one is marked as 1, and so
on. If the distance between the parking Spaces on the left and right sides is equal, the right side should be marked
first. If the distance between the upper and lower parking Spaces is equal, the upper side should be marked first.
Note: Driver's position definition: The longitudinal X position is at the B-pillar, and the transverse Y position is 40cm
to the left of the vehicle center

<!-- end p.256 -->

**原文：源 PDF 第 257 页**

<details><summary>展开本页原文截图</summary>

![p.257](assets/pages/p257.png)

</details>

(3) When only memory parking Spaces are available, they should not be numbered.

3.2 When the vehicle moves again, the search for parking Spaces must continue. When the vehicle is stationary
again, VehMtnSt==0x01/0x02/0x03 And at this time, when the P gear DrvgDirDes==0x00 or the brake
BrkPedlPsd.BrkPedlPsd==0x01 or the Autohold activation LampReqByVehHld==0x01 or the pressure-holding state
StandStillMgrStsForHld==0x03, The labeling logic needs to be redone.

3.3 When the vehicle is stationary (not in P gear, the brake is not applied, Autohold is not activated, and the
pressure is not held), you must continue to search for a parking space. When the vehicle is stationary again,
VehMtnSt==0x01/0x02/0x03 And at this time, it is in P gear DrvgDirDes==0x00, or when braking
BrkPedlPsd.BrkPedlPsd==0x01, or when AutoholdLampReqByVehHld==0x01, or when holding pressure and
standing still MGRSTsforHLD ==0x03. The labeling logic needs to be redone.

3.4 When the vehicle is stationary, VehMtnSt==0x01/0x02/0x03 And at this time, when the P gear
DrvgDirDes==0x00 or the brake BrkPedlPsd.BrkPedlPsd==0x01 or the Autohold activation
LampReqByVehHld==0x01 or the pressure-holding state StandStillMgrStsForHld==0x03, When any marked
parking space becomes invalid, the above marking logic will not be refreshed.

3.5 If it is detected that the vehicle is in a stationary state without shifting into P gear, without applying the brakes,
with autohold not activated and not holding pressure, the parking space cannot be marked.

3.6 The style of the marked parking space display shall be in accordance with the UI, but the marked numbers
must be fully displayed to the user (for details, see UI).

4. Default recommended parking Spaces
4.1 In the parking logic, when the ASM subsystem searches for a parking space and detects that the vehicle is
stationary, VehMtnSt==0x01/0x02/0x03 And at this time, it is in P gear DrvgDirDes==0x00 or braking
BrkPedlPsd.BrkPedlPsd==0x01 or Autohold activated LampReqByVehHld==0x01 or holding pressure state
StandStillMgrStsForHld==0x03. A parking space needs to be selected by default:
4.1.1 If the number of available parking Spaces is greater than 1 and the first 3 Spaces marked are of different

<!-- end p.257 -->

**原文：源 PDF 第 258 页**

<details><summary>展开本页原文截图</summary>

![p.258](assets/pages/p258.png)

</details>

types, the parking space that is easiest to park will be recommended by default (priority: non-narrow parking space
> narrow parking space > mechanical parking space > parking space that only supports drift parking).
4.1.2 If condition 4.1.1 is not met, parking space No.1 will be recommended by default.

4.2 Update Logic for default Recommended parking Spaces
Each time the parking space marking logic is updated, parking space No. 1 is recommended as the target parking
space by default.

5. Target parking space
5.1 In the logic of Fingertip Parking, if the path planning is successful, the custom parking space frame is the target
parking space.
5.2 In the parking logic, users can select the target parking space by clicking the screen, and the ASM subsystem
must respond to the user's click for parking space selection. The logic of the target parking space is as follows:
5.3The parking space marked as No. 1 must be the default parking space in the system and be selected as the
target parking space by default.
(2) The parking space clicked by the user is the target parking space.
(3) There is only one target parking space, which is the one ultimately parked in the system, and the target parking
space is highlighted (the display style is subject to the UI).
(4) If the user enters the APA function through the AVM interface, the recommended parking space that meets the
user's parking intention must take the recommended vehicle location as the target parking space (for details, see
ID: 652548 or 1042380).
(5) When there is a target parking space, the ASM subsystem needs to send the ID of the target parking space =
TargetSlotId to the ASM restore world.

5.2 The vehicle is stationary. VehMtnSt==0x01/0x02/0x03 And at this time, it is in P gear DrvgDirDes==0x00 or
braking BrkPedlPsd.BrkPedlPsd==0x01 or Autohold activated LampReqByVehHld==0x01 or holding pressure state
StandStillMgrStsForHld==0x03. Users can click to switch the parking space selection and simultaneously switch
the target parking space marker. When the vehicle is not stationary (not in P gear, not in brake pedal, not in
Autohold, not in pressure-holding state), users are not allowed to switch parking space options.

6. Park the front and rear of the vehicle
6.1 When the APA is in the Searching state for parking, if the ASM subsystem does not receive the signal sent by
the HMI for the front and rear switch button, it defaults to parking the rear. If the ASM subsystem receives the signal
of the front and rear switch button sent by the HMI, the ASM subsystem does not need to re-plan the path, but it
needs to park in the way after the switch.
6.2 When the APA is in the fingertip parking Searching state, if the ASM subsystem does not receive the signal sent
by the HMI for the front and rear switch button, it will park according to the default front and rear orientation of the
vehicle model. If the ASM subsystem receives the signal of the front and rear switch button sent by the HMI, the
ASM subsystem does not need to re-plan the path, but it needs to park in the direction after the switch.

<!-- end p.258 -->

**原文：源 PDF 第 259 页**

<details><summary>展开本页原文截图</summary>

![p.259](assets/pages/p259.png)

</details>

7. Path Planning (Pre-planning)
7.1 The ASM subsystem conducts pre-path planning for available parking Spaces in the background to reduce the
waiting time for path planning. Path planning must be carried out in accordance with the following principles:
(1) Complete the path planning in sequence according to the parking space numbers
(2) If the parking configuration of this vehicle model supports parking in different directions from the front and rear
of the vehicle, the parking paths in different directions from the front and rear of the vehicle need to be planned
during the background path pre-planning

8. Jump from the mooring interface to the mooring interface
8.1 When APA is in the parking interface and the vehicle is stationary, and at this time it is in P gear, brake pedal,
Autohold or pressure-holding state, if the intention to park out is satisfied, it will automatically jump to the parking
out interface.

9. Longitudinal handshake (pressure-holding) strategy: When ASM detection enters the Searching interface and
there is a target parking space, and the vehicle is stationary with the brake pressed (not in P gear and Autohold not
activated), the following operations need to be performed:
9.1 Before the vertical handshake, ASM must conduct fault detection during the handshake.
(1) If meet the detection, ASM send longitudinal handshake request signal
(PrkgAssiElectcStabyProgCtrlModReqGroup = = 0 x7) and build pressure signal (PrkgStandstillReq = = 0 x1).
(2) If the detection is not met, maintain the status quo and do not reuse the original Pre Active jump logic.

9.2 During the vertical handshake
(1)During the handshake, If Autohold activation (LampReqByVehHld ==0x01), gear intervention GearMov ==
0x01/0x03, or EPB intervention (EPB status changes from release (EpbSts == 0x09:ActrAllReld) to pull (EpbSts)
are detected = = 0 x03: AllAppld)), throttle intervention (AccrPedlPsd. AccrPedlPsd = = '1: Yes' & AccrPedlPsd.
AccrPedlPsdSts = =' 1: Yes), the ASM to stop sending the longitudinal handshake request signal, And APA remains
in the Searching state.
(2) During the handshake, the interrupt condition reuses the logic before vehicle control (Quit). When encountering
an interrupt condition, ASM still sends a vertical handshake request signal. The termination condition reuses the
logic before vehicle control. When encountering the termination condition (Failure), ASM stops sending the vertical
handshake request signal and exits the function.
(3) During the handshake, if the user actively exits the function, ASM will stop sending the vertical handshake
request signal and exit the function.
(4) If the vertical handshake is not successful within 500ms and the voltage building is not successful within 10s
(TBD), the ASM will stop sending the vertical handshake request signal and exit the function. (Priority: Termination
condition > longitudinal handshake not successful over 500ms and pressure building not successful over 10s
(TBD))

9.3 After the longitudinal handshake is successful and the pressure building is successful:
(1)After the longitudinal handshake and voltage building are successful, the vehicle control logic reuses the Active

<!-- end p.259 -->

**原文：源 PDF 第 260 页**

<details><summary>展开本页原文截图</summary>

![p.260](assets/pages/p260.png)

</details>

logic.
(2) After the longitudinal handshake is successful and the pressure build-up is successful, If Autohold activation
(LampReqByVehHld ==0x01), gear intervention GearMov == 0x01/0x03, or EPB intervention (EPB status changes
from release (EpbSts == 0x09:ActrAllReld) to pull (EpbSts) are detected = = 0 x03: AllAppld)), throttle intervention
(AccrPedlPsd. AccrPedlPsd = = '1: Yes' & AccrPedlPsd. AccrPedlPsdSts = =' 1: Yes), the ASM send disconnect
request of shaking hands, And APA remains in the Searching state.
(3) After the longitudinal handshake is successful and the voltage building is successful, the interrupt condition is
reused with the logic before vehicle control (Quit). When encountering an interrupt condition, the longitudinal
handshake is not opened. The termination condition reuses the logic before vehicle control. When encountering a
termination condition (Failure), the vertical handshake is disconnected and the function is exited.
(4) During the handshake, if the user actively exits the function, ASM will stop sending the vertical handshake
request signal and exit the function.

9.4 Interface Jump
(1) If ASM detects entry and exit, it still maintains the vertical handshake and enters the searching interface for
entry and exit.
(2) if the ASM received when click on the tip of the finger parking key signal sent by a HMI
ADUserOperationService. ADUOCustomParkingInf. IdtADUOCustomParking. CustomParkFlag = 0 x00/0 x02 (as
CC P#774 ==0x02/0x03 (Ethernet communication) or APACustomPrkgReqCAN==0x01/0x02 (when CCP#774
==0x04 (CAN communication)), still maintain the vertical handshake and enter the custom parking searching
interface.
9.5 After the pressure building is successful, the pressure building request signal PrkgStandstillReq==0x1 must be
continuously sent until the handshake is disconnected.
9.6 If the signal DrvrAsscSysBtnPush = 0x08 sent by HMI for clicking the "Start Parking" button is received, ASM
stops sending the vertical handshake request signal.

Park-Out
1.This status indicates that the APA function has been enabled and is in the state of selecting the direction of
mooring. In this state, there is no time limit.
2. When APA is in the Searching for parking out, if the vehicle's position does not meet the parking out intention
determination, ASM will determine that neither side of the vehicle can be parked. APA will exit the parking out
interface and jump to the Searching interface for parking in. When ASM determines that neither side of the vehicle
can be parked, during this 4s period, ASM does not detect the interruption condition from Searching to Quit.
3. When the APA is in the Searching state for parking, if there is only one highlighted direction for parking, it is the
direction for the vehicle to park.
4. Longitudinal handshake (Pressure-holding) strategy: When ASM detects entering the drive-out interface, the
vehicle is stationary, the brake is applied, P gear is not engaged, and Autohold is not activated, the following
operations need to be performed:
4.1 Before the vertical handshake, ASM must first perform a pre-handshake fault detection (for details, see ID:
665178)

<!-- end p.260 -->

**原文：源 PDF 第 261 页**

<details><summary>展开本页原文截图</summary>

![p.261](assets/pages/p261.png)

</details>

(1) If the detection is not met, maintain the Searching state and do not reuse the original Pre Active jump logic.
(2) if meet detection, ASM send longitudinal handshake request signal PrkgAssiElectcStabyProgCtrlModReqGroup
= = 0 x7 PrkgStandstillReq = = 0 x1 and build pressure signal.
4.2 During the vertical handshake
(1)During the handshake, If Autohold activation (LampReqByVehHld ==0x01), gear intervention GearMov ==
0x01/0x03, or EPB intervention (EPB status changes from release (EpbSts == 0x09:ActrAllReld) to pull (EpbSts)
are detected = = 0 x03: AllAppld)), throttle intervention (AccrPedlPsd. AccrPedlPsd = = '1: Yes' & AccrPedlPsd.
AccrPedlPsdSts = =' 1: Yes)
Then ASM stops sending the vertical handshake request signal, and APA remains in the Searching state.
(2) During the handshake, the interrupt condition reuses the logic before vehicle control (Quit). When encountering
an interrupt condition, ASM still sends a vertical handshake request signal. The termination condition reuses the
logic before vehicle control. When encountering the termination condition (Failure), ASM stops sending the vertical
handshake request signal and exits the function.
(3) During the handshake, if the user actively exits the function, ASM will stop sending the vertical handshake
request signal and exit the function.
(4) If the vertical handshake is not successful within 500ms and the voltage building is not successful within 10s
(TBD), the ASM will stop sending the vertical handshake request signal and exit the function. (Priority: Termination
condition > longitudinal handshake not successful over 500ms and pressure building not successful over 10s
(TBD))

4.3 After the longitudinal handshake is successful and the pressure building is successful:
(1)After the longitudinal handshake and voltage building are successful, the vehicle control logic reuses the Active
logic.
(2) After the longitudinal handshake is successful and the pressure build-up is successful, If Autohold activation
(LampReqByVehHld ==0x01), gear intervention GearMov == 0x01/0x03, or EPB intervention (EPB status changes
from release (EpbSts == 0x09:ActrAllReld) to pull (EpbSts) are detected = = 0 x03: AllAppld)), throttle intervention
(AccrPedlPsd. AccrPedlPsd = = '1: Yes' & AccrPedlPsd. AccrPedlPsdSts = =' 1: Yes)

Then ASM sends a request to break the handshake, and APA remains in the Searching state.
(3) After the longitudinal handshake is successful and the voltage building is successful, the interrupt condition is
reused with the logic before vehicle control (Quit). When encountering an interrupt condition, the longitudinal
handshake is not opened. The termination condition reuses the logic before vehicle control. When encountering a
termination condition (Failure), the vertical handshake is disconnected and the function is exited.
(4) During the handshake, if the user actively exits the function, ASM will stop sending the vertical handshake
request signal and exit the function.

4.4 Interface Jump
(1) If ASM detects the entry into mooring, it still maintains the vertical handshake and enters the mooring out
searching interface.
(2) if the ASM received when click on the tip of the finger parking key signal sent by a HMI

<!-- end p.261 -->

**原文：源 PDF 第 262 页**

<details><summary>展开本页原文截图</summary>

![p.262](assets/pages/p262.png)

</details>

ADUserOperationService. ADUOCustomParkingInf. IdtADUOCustomParking. CustomParkFlag = 0 x00/0 x02 (as
CC P#774 ==0x02/0x03 (Ethernet communication) or APACustomPrkgReqCAN==0x01/0x02 (when CCP#774
==0x04 (CAN communication)), still maintain the vertical handshake and enter the custom parking searching
interface.

4.5 After the pressure building is successful, the pressure building request signal PrkgStandstillReq==0x1 must be
continuously sent until the handshake is disconnected.
4.6 If the signal DrvrAsscSysBtnPush = 0x08 sent by HMI for clicking the "Start Parking" button is received, ASM
stops sending the vertical handshake request signal.

Fingertip Parking
1.This status indicates that the fingertip parking function has been activated and is in the state before the horizontal
and vertical handshake. In this state, there is no time limit.
When APA is in the Searching state of Fingertip Parking, if ASM receives the signal sent by HMI that the user clicks
the "I Want to Park" (originally exiting Fingertip Parking) button, it exits the fingertip parking interface and
determines whether to park in or out based on the intention of parking in and out (for details, see ID: 665350) :
(1) If the mooring conditions are met at this time, the mooring Searching interface will be entered.
(2) If the mooring conditions are met at this time, the mooring Searching interface will be entered.

2. Longitudinal handshake (pressure holding) strategy: When ASM detects entering the fingertip parking interface,
the vehicle is stationary, the brake is applied, P gear is not engaged, and Autohold is not activated, the following
operations need to be performed:
2.1 Before the vertical handshake, ASM must first perform a pre-handshake fault detection (for details, see ID:
665178)
(1) If the detection is not met, maintain the Searching state and do not reuse the original Pre Active jump logic.
(2) if meet detection, ASM send longitudinal handshake request signal PrkgAssiElectcStabyProgCtrlModReqGroup
= = 0 x7 PrkgStandstillReq = = 0 x1 and build pressure signal.

2.2 During the vertical handshake
(1)During the handshake, If Autohold activation (LampReqByVehHld ==0x01), gear intervention GearMov ==
0x01/0x03, or EPB intervention (EPB status changes from release (EpbSts == 0x09:ActrAllReld) to pull (EpbSts)
are detected = = 0 x03: AllAppld)), throttle intervention (AccrPedlPsd. AccrPedlPsd = = '1: Yes' & AccrPedlPsd.
AccrPedlPsdSts = =' 1: Yes),Then ASM stops sending the vertical handshake request signal, and APA remains in
the Searching state.
(2) During the handshake, the interrupt condition reuses the logic before vehicle control (Quit). When encountering
an interrupt condition, ASM still sends a vertical handshake request signal. The termination condition reuses the
logic before vehicle control. When encountering the termination condition (Failure), ASM stops sending the vertical
handshake request signal and exits the function.
(3) During the handshake, if the user actively exits the function, ASM will stop sending the vertical handshake
request signal and exit the function.

<!-- end p.262 -->

##### 650505 v5a6 Quit

> **需求 `650505`** · 版本 `v5a6` · 起始于 p.263

| 字段 | 值 |
| --- | --- |
| 标题 | Quit |
| Purpose | Quit-10V |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 263 页**

<details><summary>展开本页原文截图</summary>

![p.263](assets/pages/p263.png)

</details>

(4) If the vertical handshake is not successful within 500ms and the voltage building is not successful within 10s
(TBD), the ASM will stop sending the vertical handshake request signal and exit the function. (Priority: Termination
condition > longitudinal handshake not successful over 500ms and pressure building not successful over 10s
(TBD))

2.3 After a successful longitudinal handshake and pressure build-up:
(1)After the longitudinal handshake and voltage building are successful, the vehicle control logic reuses the Active
logic.
(2) After the longitudinal handshake is successful and the pressure build-up is successful, If Autohold activation
(LampReqByVehHld ==0x01), gear intervention GearMov == 0x01/0x03, or EPB intervention (EPB status changes
from release (EpbSts == 0x09:ActrAllReld) to pull (EpbSts) are detected = = 0 x03: AllAppld)), throttle intervention
(AccrPedlPsd. AccrPedlPsd = = '1: Yes' & AccrPedlPsd. AccrPedlPsdSts = =' 1: Yes),Then ASM sends a request to
break the handshake, and APA remains in the Searching state.
(3) After the longitudinal handshake is successful and the voltage building is successful, the interrupt condition is
reused with the logic before vehicle control (Quit). When encountering an interrupt condition, the longitudinal
handshake is not opened. The termination condition reuses the logic before vehicle control. When encountering a
termination condition (Failure), the vertical handshake is disconnected and the function is exited.
(4) During the handshake, if the user actively exits the function, ASM will stop sending the vertical handshake
request signal and exit the function.

2.4 Interface Jump
2.4.1 If ASM detects the entry into the mooring, it still maintains the vertical handshake and enters the mooring
searching interface.
2.4.2 If ASM detects entry and exit, it still maintains the vertical handshake and enters the searching interface for
entry and exit.
2.4.3 If the ASM received when click on the tip of the finger parking key signal sent by a HMI
ADUserOperationService. ADUOCustomParkingInf. IdtADUOCustomParking. CustomParkFlag = 0 x00/0 x02
(when CCP# 7 74 ==0x02/0x03 (Ethernet communication) or APACustomPrkgReqCAN==0x01/0x02 (when
CCP#774 ==0x04 (CAN communication)), still maintain the vertical handshake and enter the custom parking
searching interface.
2.5 After the pressure building is successful, the pressure building request signal PrkgStandstillReq==0x1 must be
continuously sent until the handshake is disconnected.
2.6 If the signal DrvrAsscSysBtnPush = 0x08 sent by HMI for clicking the "Start Parking" button is received, ASM
will stop sending the vertical handshake request signal.

<!-- end p.263 -->

##### 当APA处于指尖泊车的Quit状态时

**原文：源 PDF 第 264 页**

<details><summary>展开本页原文截图</summary>

![p.264](assets/pages/p264.png)

</details>

1.在该状态下，ASM子系统须发送当前所处的Quit状态信号。
·  当CCP#774 ==0x02 || 0x03（以太网通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x06（ADCU与其它控制器之间）
  以太信号： ADStateService. ADSTSFeatureStatus.ApaState = 0x08（ADCU与DHU之间使用）

·  当CCP#774 ==0x04（CAN通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x06
2.当APA进入到泊入Quit状态后，车位释放逻辑及响应如下：ASM子系统仍须释放超声波空间车位和视觉线车位，

车位只在界面显示，不再响应用户的点击动作、不再做车位推荐、标号显示。

3.当APA处于指尖泊车的Quit状态时：

**表格（p.264 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.264](assets/pages/p264_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当  CCP#774 ==0x02 \|\| 0x03  （以太网通讯），若  ASM  接收到  HMI  发送的用户点击我要泊车（原退出指
> 尖泊车）按键的信号（  ADUserOperationService  .  ADUOCustomParkingInf  .  IdtADUOCustomParking
> .CustomParkFlag=0x01  ）  ，退出指尖泊车界面，  并通过泊入泊出逻辑来判断进入泊入还是泊出（详见  ID  ：
> 652551  ）：

<!-- table degraded p.264 t1 reason=伪表头:只1个非空 llm=n -->

（1）若此时满足泊入条件，则进入泊入Searching界面，并重新判断中断条件。
（2）若此时满足泊出条件，则进入泊出Searching界面，并重新判断中断条件。

**表格（p.264 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.264](assets/pages/p264_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当  CCP#774 ==0x04  （  CAN  通讯），若  ASM  接收到  HMI  发送的用户点击我要泊车（原退出指尖泊车）
> 按键的信号（  ExitCustomPrkgReq  =0x01  ）  ，退出指尖泊车界面，  并通过泊入泊出逻辑来判断进入泊入还是
> 泊出（详见  ID  ：  652551  ）：

<!-- table degraded p.264 t2 reason=伪表头:匹配== llm=n -->

（1）若此时满足泊入条件，则进入泊入Searching界面，并重新判断中断条件。
（2）若此时满足泊出条件，则进入泊出Searching界面，并重新判断中断条件。

4.当APA处于泊出的Quit时，若车辆位置不满足泊出条件后，APA会退出泊出界面，跳转到泊入的Searching界面，

并重新判断中断条件。

<!-- end p.264 -->

**原文：源 PDF 第 265 页**

<details><summary>展开本页原文截图</summary>

![p.265](assets/pages/p265.png)

</details>

3.When APA is in the Quit state of fingertip parking:
·  When CCP#774 ==0x02 || 0x03(Ethernet communication)， If the ASM receives the HMI to send users to click
   on I will signal of parking (the original exit fingertips parking) buttons ( ADUserOperationService.
   ADUOCustomParkingInf. IdtADUOCustomParking.CustomParkFlag = 0 x01), exit the fingertips parking
  interface, And determine whether to park in or out through the parking logic (for details, see ID: 652551) :
1) If the mooring conditions are met at this time, the mooring Searching interface will be entered and the
interruption conditions will be re-judged.
(2) If the disconnection conditions are met at this time, the disconnection Searching interface will be entered and
the interruption conditions will be re-judged.

·  When CCP#774 ==0x04(CAN communication), if ASM receives the signal sent by HMI from the user clicking
  the "I Want to Park" (originally exiting Fingertip Parking) button ( ExitCustomPrkgReq=0x01), it exits the fingertip
  parking interface. And determine whether to park in or out through the parking logic (for details, see ID:
   652551) :
(1) If the mooring conditions are met at this time, the mooring Searching interface will be entered and the
interruption conditions will be re-judged.
(2) If the disconnection conditions are met at this time, the disconnection Searching interface will be entered and
the interruption conditions will be re-judged.

4. When the APA is in the Quit position for parking, if the vehicle position does not meet the parking conditions, the
APA will exit the parking interface, jump to the Searching interface for parking, and re-judge the interruption
conditions.

<!-- end p.265 -->

**原文：源 PDF 第 266 页**

<details><summary>展开本页原文截图</summary>

![p.266](assets/pages/p266.png)

</details>

Eng:
1.In this state, the ASM subsystem must send the current state ( DrvrAsscSysSts== 0x06 :Quit)

2.In this state, the ASM subsystem sends the corresponding text (see: 653146) and voice (see: 653913) signals;

3.When the fault occurs (see 651185 for details), the corresponding Chinese (see 653146 for details) will be
prompted. During this period, the vehicle can continue to search and release the parking space. If the fault
condition is not recovered after the vehicle steps on the brake to stop, the searched parking space will no longer
show the label, and the parking space cannot be selected until the fault condition is recovered
Note: When the speed exceeds 25km/h or the speed exceeds 25km/h and drops to 22km/h-25km/h, the system
will no longer search the parking space

4.When APA is in the moorin Quit state, ASM subsystem receives the moorout key request signal (
PrkgInOrOutAndCncl==0x02), ASM subsystem must jump to the moorout Quit state.

5.When APA is in the Quit state of mooring, ASM subsystem receives the mooring key request signal (
PrkgInOrOutAndCncl==0x01), ASM subsystem must jump to the corresponding state according to the cause of
mooring interruption.
  If the cause of the mooring interruption is vehicle motion, ASM subsystem must jump to the Searching state of
mooring
  If the cause of the berthing interruption is not braking and is not in P gear, the ASM subsystem must jump to the
Searching state of berthing.
  If the reasons for the logout interruption are not the above two, the ASM subsystem must jump to the Quit state
of the logout.

6.At the docking interface, if ASM detects a vehicle moving or stationary (not braking and not in P gear), Mooring
out direction ( PrkgOutModBtnSts.PrkgOutModBtnSts5 == 0x0:Idle/ PrkgOutModBtnSts.PrkgOutModBtnSts6 ==
0x0:Idle) and mooring out start button must be hidden

7. When APA jumps from Searching to Quit, the vertical handshake has been successful. The following operations
must be performed:

7.1 Jump from the inbound/outbound/custom searching to the quit state. After entering quit, continue to maintain
the vertical handshake.

7.2 When the vertical handshake is successful and after entering Quit, ASM must disconnect the vertical
handshake if any of the following conditions is met;

(1) The non-recoverable fault condition before the vehicle control termination condition (665178) occurs (for details,
see the following description)

<!-- end p.266 -->

##### 650499 v2a4 Pre active

> **需求 `650499`** · 版本 `v2a4` · 起始于 p.267

| 字段 | 值 |
| --- | --- |
| 标题 | Pre active |
| Purpose | Pre Park process active |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 267 页**

<details><summary>展开本页原文截图</summary>

![p.267](assets/pages/p267.png)

</details>

(2) When the VMM is not met

(3) When it is determined that T13: ON to OFF (for details, see ID682433) is satisfied

(4) Intervention gear ( GearMov== 0x01/0x03)

(5) Throttle intervention ( AccrPedlPsd.AccrPedlPsd=='1:Yes' &AccrPedlPsd. AccrPedlPsdSts=='1:Yes')

(6) Intervention in EPB: The EPB state jumps from release ( EpbSts== 0x09:ActrAllReld) to pull ( EpbSts==
0x03:AllAppld).

(7) Detected P gear or Autohold activation (engage P gear ( DrvgDirDes==0x0) or auto hold activation (
LampReqByVehHld==0x01)

1.当APA功能处于横纵向握手时状态，ASM子系统须发送当前所处的Pre Parking状态信号。
·  当CCP#774 ==0x02 || 0x03（以太网通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x09（ADCU与其它控制器之间）
  以太信号： ADStateService. ADSTSFeatureStatus.ApaState = 0x04（ADCU与DHU之间使用）

·  当CCP#774 ==0x04（CAN通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x09
2.在该状态下，满足握手时的故障条件检查(详见:651187)，ASM子系统须按照LC:VehPrkgDynCtrl中
Handshake process章节(详见:262876)进行横、纵向握手操作。

3.在该状态下，不响应用户点击车位的请求。

<!-- end p.267 -->

##### 650504 v3a4 Failure

##### 发送PEB制动

> **需求 `650504`** · 版本 `v3a4` · 起始于 p.268

| 字段 | 值 |
| --- | --- |
| 标题 | Failure |
| Purpose | Failure-10V |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 268 页**

<details><summary>展开本页原文截图</summary>

![p.268](assets/pages/p268.png)

</details>

2.In this state, the fault conditions for handshaking are met (see: 651187), The ASM subsystem must perform
horizontal and vertical handshakes according to the Handshake process section in LC:VehPrkgDynCtrl (see
:262876)

3.In this state, the user's request to click on the parking space is not responded to

1.该状态为APA功能故障状态； 在该状态下，ASM子系统须发送当前所处的Failure状态信号。
·  当CCP#774 ==0x02 || 0x03（以太网通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x02（ADCU与其它控制器之间）
  以太信号： ADStateService. ADSTSFeatureStatus.ApaState = 0x09（ADCU与DHU之间使用）

·  当CCP#774 ==0x04（CAN通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x02
2. 当APA从S1跳转到Failure状态时，ASM子系统须开始4秒计时。
3.如果APA由PreActive状态跳转至该状态的，ASM子系统须清除相应的握手请求信号并发送PEB制动请
求( PrkgEmgyBrkEmgyBrkReq==0x01)使车辆保持静止，车辆静止后ASM须再发送P档请求信号（
PrkgGearReqGroup==0x01：ASILB,触发型信号）请求车辆挂起P档并拉起EPB，退出该状态时清除PEB制动

请求。

<!-- end p.268 -->

##### 650501 v8a6 APA Active

> **需求 `650501`** · 版本 `v8a6` · 起始于 p.269

| 字段 | 值 |
| --- | --- |
| 标题 | APA Active |
| Purpose | Active-10V |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 269 页**

<details><summary>展开本页原文截图</summary>

![p.269](assets/pages/p269.png)

</details>

After the vehicle is stationary, ASM must send a P-gear request signal ( PrkgGearReqGroup==0x01: ASILB, trigger
signal) to request the vehicle to suspend P-gear and pull up EPB, and clear the PEB braking request when exiting
this state

1.在该状态下，ASM子系统须发送当前所处的Active状态信号。
·  当CCP#774 ==0x02 || 0x03（以太网通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x04（ADCU与其它控制器之间）
  以太信号： ADStateService. ADSTSFeatureStatus.ApaState = 0x05（ADCU与DHU之间使用）

·  当CCP#774 ==0x04（CAN通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x04
2.ASM控车过程中需要使用漂移泊车时，按照需求839727执行。
3.若漂移泊车完成由DPA Active跳转到该状态的，正常按照控车流程执行。
4.通过自定义泊车握手成功后，控车流程和泊入控车流程一致。
5.多速度模式切换：
·  当CCP#774 ==0x02 || 0x03（以太网通讯），该状态下当ASM检测到当前处于平顺模式

  ADUserSettingService. ADUserSettingSts.PrkgSpdReq=0x00[Smooth priority]时，整个泊车过程最高车速不

  能超过3km/h；检测到当前处于效率模式ADUserSettingService. ADUserSettingSts

  .PrkgSpdReq=0x01[Efficiency priority]时，整个泊车过程最高车速不能超过5km/h；
·  当CCP#774 ==0x04（CAN通讯），该状态下当ASM检测到当前处于平顺模式PrkgSpdReq
   =0x01[Smooth priority]时，整个泊车过程最高车速不能超过3km/h；检测到当前处于效率模式
  PrkgSpdReq=0x02[Efficiency priority]时，整个泊车过程最高车速不能超过5km/h；
6.在泊车过程中若ASM检测到悬空障碍物，须记忆障碍物位置与状态，并控制车辆进行偏移避让；控车过
程中自车与障碍物的最小距离＞15cm（标定量），最短制动距离为50cm（标定量）

7. 遇到动态障碍物的刹停与等待策略：

7.1. 当APA处于Active状态时，ASM检测到障碍物为动态障碍物，且有碰撞风险时，ASM让车辆减速：

7.1.1 减速至0km/h前，若车辆与动态障碍物碰撞风险消除，则恢复正常泊车状态

7.1.2 减速至0km/h前，若车辆与动态障碍物碰撞风险仍未消除，则减速至0km/h后，等待4s后，判断原路径是否可

用：

（1）原路径可用，即碰撞风险已消除，则按原路径继续泊车

<!-- end p.269 -->

**原文：源 PDF 第 270 页**

<details><summary>展开本页原文截图</summary>

![p.270](assets/pages/p270.png)

</details>

（2）原路径不可用，即碰撞风险未消除，等待8s后，进行路径重规划：若重规划成功，则按可泊路径泊车；若路
径规划不成功，则进入Suspend。

8.障碍物的停障距离：

泊车过程中，根据障碍物类型进行停障距离区分：若障碍物为运动的障碍物，停障后距离50cm；若障碍物为静止的
障碍物，停障后距离30cm。

泊入：

1.满足Pre Active to Active泊入跳转条件（详见：650507）
（1）选中的车位做高亮处理，其余车位不再显示，但须后台记忆
（2）若握手成功后用户还未松开刹车，当检测到刹车松开（BrkPedlPsd由1变为0）信号时，ASM开始控

车流程

（3）若握手成功后用户未踩刹车，ASM直接开始控车流程
（4）若选中车位满足智慧偏移场景，须按照需求:714149实现智慧偏移停车

（4）握手成功后，当ASM子系统检测到刹车松开的信号，ASM应发送加减速度和卸压信号给VDM开始自动泊车，
ASM子系统须丢弃非目标车位。ASM子系统须自动规划最优泊车路径，控制速度、方向盘、制动、EPB、挡位、灯
光（转向灯等），此过程车速上限为5km/h。泊车过程，ASM应使用IMU相关信息使车辆准确泊入。

| （5） 若配置RPA-S的车型（CC 640 02/04），当满足Pre Active To Active泊入跳转条件时，车辆踩刹车静止，在 | 若配置RPA-S的车型（CC 640 02/04），当满足Pre Active To Active泊入跳转条件时，车辆踩刹车静止，在 |
| --- | --- |
| 泊车界面显示RPA软开关，当收到点击“遥控泊车”的信号时，若档位处于非P档，ASM应发送挂P档信号给 | &nbsp; |
| &nbsp; | &nbsp; |
| Propulsion子系统，同时进入RPA逻辑 | &nbsp; |
| &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.270 · 表 1） · CSV: [下载](assets/tables/p270_t1.csv)</summary>

![表 1@p.270](assets/pages/p270_t1.png)

</details>

<!-- table ok p.270 t1 bbox=(46.19999807021197, 468.8564758300781, 545.18779296875, 518.2799072265625) -->

（6）当泊入到目标车位后，ASM子系统须发送P档请求信号（GearPrkgAssiReqGroup=0x01）及EPB请求

信号( PrkgBrkElectcCtrlReq=0x02)，同时ASM子系统须从信号发出开始4秒计时。

**表格（p.270 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.270](assets/pages/p270_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 2.  满足  Suspend to Active  跳转条件（详见：  651323  ）时，  ASM  需发送换挡请求  GearPrkgAssiReqGroup
> =0x02/0x03  ，加减速度（  PrkgSpdCtrlSafeGroup1  ）和卸压信号（  PrkgStandstillReq  =0x0  ）给  VDDM  控制车

<!-- table degraded p.270 t2 reason=伪表头:匹配^\s*\d+[、)\.] llm=n -->

g p  p  g  q

辆继续泊车。

泊出：

1.（1）当满足Pre Active To Active泊出跳转条件时，检测到刹车松开的信号，ASM应发送加减速度和卸压信号给
VDM开始自动泊车。泊车过程，ASM应使用IMU相关信息使车辆准确泊入。
（2）当泊出车位且车辆平行于路面，ASM子系统须D档请求信号及EPB请求信号，同时ASM子系统须从信号发出
开始4秒计时。
（3）当泊入到目标车位后，ASM子系统须发送P档请求信号（GearPrkgAssiReqGroup=0x01）及EPB请求

<!-- end p.270 -->

**原文：源 PDF 第 271 页**

<details><summary>展开本页原文截图</summary>

![p.271](assets/pages/p271.png)

</details>

信号( PrkgBrkElectcCtrlReq=0x02)，同时ASM子系统须从信号发出开始4秒计时。

2.若握手成功后用户还未松开刹车，当检测到刹车松开（BrkPedlPsd由1变为0）信号时，ASM开始控车

流程。

3.若握手成功后用户未踩刹车，ASM直接开始控车流程。

<!-- end p.271 -->

##### 839710 v6 DPA Active

> **需求 `839710`** · 版本 `v6` · 起始于 p.272

| 字段 | 值 |
| --- | --- |
| 标题 | DPA Active |
| Purpose | DPA Active |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 272 页**

<details><summary>展开本页原文截图</summary>

![p.272](assets/pages/p272.png)

</details>

(4)When the Pre active to active jump condition is met, the brake release signal ( BrkPedlPsd. BrkPedlPsd ==
0x0:No) is detected. The ASM subsystem must discard the memory parking space and send a gear shift request
GearPrkgAssiReqGroup=0x02/0x03, a speed increase or decrease ( PrkgSpdCtrlSafeGroup) and a pressure relief
signal ( PrkgStandstillReq=0x0) to the VDM to start parking automatically. During parking, ASM should use IMU
information to park the vehicle accurately.
  (5)Models with RPA (see: 651068) , When the pre-active to active parking jump condition is met, the vehicle steps
on the brake and stops ( BrkPedlPsd.BrkPedlPsd==1:Yes), and the RPA soft switch is displayed on the parking
interface. When receiving the signal of "Remote Parking" ( DrvrAsscSysBtnPush == 0x02:Select Remote Parking), if
the gear is not in P gear ( DrvgDirDes != 0x0), ASM should send a P-file signal to the Propulsion subsystem and
enter the RPA logic
  (6)If the selected parking space meets the intelligent offset scenario, intelligent offset parking must be realized
according to the requirements :714149

2.Meet the Suspend to Active jump condition (see: 651323), ASM needs to send the gear shift request
GearPrkgAssiReqGroup=0x02/0x03, increase and decrease speed ( PrkgSpdCtrlSafeGroup) and pressure relief
signal ( PrkgStandstillReq=0x0) to the VDDM control vehicle to continue parking

3.When parked in the target parking space, ASM subsystem must send P file request signals (
GearPrkgAssiReqGroup=0x01) and EPB request signals ( PrkgBrkElectcCtrlReq=0x02), and ASM subsystem must
time 4 seconds from the signal.

Parking out：

1.If the user has not released the brake after a successful handshake, the ASM will start the vehicle control process
when the brake release signal (BrkPedlPsd changes from 1 to 0) is detected
2. If the user does not apply the brake after a successful handshake, ASM will directly start the vehicle control
process

当APA处于正常系统控车中状态，ASM子系统须发送DPA为Active状态的信号。
1.在该状态下，ASM子系统须发送当前所处的Active状态信号。
·  当CCP#774 ==0x02 || 0x03（以太网通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x04（ADCU与其它控制器之间）
  以太信号： ADStateService. ADSTSFeatureStatus.ApaState = 0x05（ADCU与DHU之间使用）
·  当CCP#774 ==0x04（CAN通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x04

<!-- end p.272 -->

**原文：源 PDF 第 273 页**

<details><summary>展开本页原文截图</summary>

![p.273](assets/pages/p273.png)

</details>

2.在该状态下，ASM须发送抑制后轮转向信号SteerReInhibReq = 0x01
3.在该状态下，ASM若需要TVC响应角度请求，须持续发送旋转请求信号RotaSuspReq=0x02；若需要
TVC停止响应角度请求时，持续发送暂停旋转请求信号RotaSuspReq=0x01
4.在该状态下，ASM须发送旋转角度请求DPAAgReqGroup.RtonAgReq/ DPAAgReqGroup1.RtonAgReq控制车
辆进行旋转（具体请求斜率等可依据实车效果标定）；同步发送目标角度DPAAgReqGroup.TrgtAg/
DPAAgReqGroup1.TrgtAg以及自车实际旋转角度DPAAgReqGroup.VehAtaRtonlAg/ DPAAgReqGroup1
.VehAtaRtonlAg等信息

注：DPAAgReqGroup与DPAAgReqGroup1信号使用以具体项目需求为准，若极氪方案项目则使用则使用

DPAAgReqGroup1，吉利方案项目默认使用DPAAgReqGroup。

5.ASM判断车辆已旋转到目标位置后，发送暂停旋转请求RotaSuspReq=0x01（持续发送，直到退出DPA
状态后清0），车辆静止后发送建压请求PrkgStandstillReq=0x01，等建压完成后StandStillMgrStsForHld
==0x03再发送松轮请求DPACtrlModReq=0x09（持续发送到松轮完成/失败WhlLockStatus==0x02/0x04），

车辆松轮后，跳转至APA Active状态；
6.若由Suspend状态跳转至DAP Active状态，ASM发送继续旋转请求RotaSuspReq=0x02（持续发送）及
旋转角度请求DPAAgReqGroup.RtonAgReq给Propulsion子系统控制车辆继续旋转。
7.在该状态下发生不可恢复故障或VMM不满足，ASM须发送暂停旋转请求RotaSuspReq=0x01（持续发
送，直到退出DPA状态后清0），车辆静止后发送建压请求PrkgStandstillReq=0x01，等建压完成后
StandStillMgrStsForHld==0x03再发送松轮请求DPACtrlModReq=0x09（持续发送到松轮完成/失败
WhlLockStatus==0x02/0x04）
8.当状态处于DPA Active状态时，接收到用户踩下制动踏板信号 BrkPedlPsd.BrkPedlPsd==0x01，应给Propulsion

子系统发送暂停旋转信号，直到用户松开刹车踏板；

9. 漂移泊车旋转角度：

·  当CCP#774 ==0x02 || 0x03（以太网通讯），须实现以下需求：当APA处于DPA Active状态时，ASM需要

  给HMI发送旋转角度 ADPlanningService. ADPlanningInf.RotationParkingInfo.PrkgRotReAg。

·  当CCP#774 ==0x04（CAN通讯），须实现以下需求：当APA处于DPA Active状态时，ASM需要给HMI发

| 送旋转角度 | PrkgRotReAg | 。 |
| --- | --- | --- |

<details><summary>该表原文裁图（p.273 · 表 1） · CSV: [下载](assets/tables/p273_t1.csv)</summary>

![表 1@p.273](assets/pages/p273_t1.png)

</details>

<!-- table ok p.273 t1 bbox=(64.19999694824219, 622.1399383544922, 185.63999938964844, 638.8799438476562) -->

<!-- end p.273 -->

**原文：源 PDF 第 274 页**

<details><summary>展开本页原文截图</summary>

![p.274](assets/pages/p274.png)

</details>

CAN bus： DrvrAsscSysSts = 0x04

2. In this state, ASM must send the rear-wheel steering suppression signal SteerReInhibReq = 0x01

3. In this state, if ASM requires TVC to respond to the Angle request, it must continuously send the rotation request
signal RotaSuspReq=0x02; If the TVC needs to stop responding to the Angle request, continuously send the pause
rotation request signal RotaSuspReq=0x01

4. In this state, the rotation Angle of the ASM must request DPAAgReqGroup. RtonAgReq/DPAAgReqGroup1
RtonAgReq control vehicle rotate (specific request slope can be according to the real vehicle calibration results);
The synchronous target Angle DPAAgReqGroup. TrgtAg/DPAAgReqGroup1. TrgtAg DPAAgReqGroup. And since
the car actual rotating Angle VehAtaRtonlAg/DPAAgReqGroup1 VehAtaRtonlAg information, etc
Note: The use of DPAAgReqGroup and DPAAgReqGroup1 signals is subject to the specific project requirements. If
it is a ZEEKR solution project, DPAAgReqGroup1 will be used. For Geely solution projects, DPAAgReqGroup is
used by default.

5. After ASM determines that the vehicle has rotated to the target position, it sends a pause rotation request
RotaSuspReq=0x01 (continuously sending until 0 is cleared after the DPA state is exited). After the vehicle comes
to a standstill, it sends a pressure build-up request PrkgStandstillReq=0x01. After the pressure building is
completed, StandStillMgrStsForHld==0x03, then send the wheel release request DPACtrlModReq=0x09 (keep
sending until the wheel release is completed/failed WhlLockStatus==0x02/0x04). After the vehicle's wheels are
released, jump to the APA Active status.

6. If it jumps from the Suspend state to the DAP Active state, ASM sends a continuous rotation request
RotaSuspReq=0x02 (continuous sending) and a rotation Angle request DPAAgReqGroup.RtonAgReq to the
Propulsion subsystem to control the vehicle to continue rotating.

7. In this state, if an irrecoverable fault occurs or the VMM is not met, ASM must send a rotation pause request
RotaSuspReq=0x01 (continue sending until 0 is cleared after the DPA state is exited), and then send a voltage
building request PrkgStandstillReq=0x01 after the vehicle comes to a standstill. After the pressure building is
completed, StandStillMgrStsForHld==0x03 and then send the loose wheel request DPACtrlModReq=0x09 (keep
sending until the loose wheel is completed/failed WhlLockStatus==0x02/0x04)

8. When the status is in the DPA Active state, upon receiving the signal BrkPedlPsd.BrkPedlPsd==0x01 when the
user steps on the brake pedal, a pause rotation signal should be sent to the Propulsion subsystem until the user
releases the brake pedal.

9. Drift parking rotation Angle:
·  When CCP#774 ==0x02/0x03 (Ethernet communication), the following requirements must be achieved: When
   APA in the DPA Active state, ASM need send HMI rotation Angle ADPlanningService. ADPlanningInf.
  RotationParkingInfo. PrkgRotReAg.

<!-- end p.274 -->

##### 650502 v3a10a1 Suspend

> **需求 `650502`** · 版本 `v3a10a1` · 起始于 p.275

| 字段 | 值 |
| --- | --- |
| 标题 | Suspend |
| Purpose | Suspend-10V |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 275 页**

<details><summary>展开本页原文截图</summary>

![p.275](assets/pages/p275.png)

</details>

·  When CCP#774 ==0x04 (CAN communication), the following requirements must be met: When APA is in the
   DPA Active state, ASM needs to send the rotation Angle PrkgRotReAg to HMI.

**表格（p.275 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.275](assets/pages/p275_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v3a10a1 change log:
> 内容更新：  5.  当泊入逻辑中时，  APA  处于  Suspend  中，若满足以下任一条件时，且已挂  P
> 挡，且  EPB  已拉齐后，  ASM  控制子系统需要给  ASM  还原世界发送车位状态：
> （  1  ）当车辆处于刹车踏板被踩下，且静止状态下，且不存在其他中断条件，则需要在虚拟
> 试图中显示其他车位的可泊性。
> （  2  ）当不满足条件（  1  ）时，  ASM  需要在恢复所有中断条件后，再在虚拟试图中显示其他
> 车位的可泊性。
> 注：可泊性判断条件与  Searching  场景下一致
> 更新为：当泊入逻辑中时，  APA  处于  Suspend  中，若满足以下任一条件，且已挂  P  挡，且
> EPB  已拉起后，  ASM  控制子系统需要给  ASM  还原世界发送车位状态，并显示车位标号：
> （  1  ）当中断条件为（  “APA  处于  Active  状态中，  ASM  检测到规划路线上有不可跨越的负向障
> 碍物，且重规划次数  ≤3”  ，或，  “APA  处于  Active  状态中，遇到动态障碍物，停障后重规划无
> 法成功规划出路线，且重规划次数  ≤ 3”  ）时，  且不存在其他中断条件，则需要在虚拟试图
> 中显示其他车位的可泊性。
> （  2  ）当不满足条件（  1  ）时，  ASM  需要在恢复所有中断条件后，再在虚拟视图中显示其他
> 车位的可泊性。
> 注：可泊性判断条件、车位标号逻辑与  Searching  场景下一致（详见  650464  ）

<!-- table degraded p.275 t1 reason=伪表头:匹配change\s*log / 长度P75=541 / 格数稀疏2<7.2 llm=n -->

1.该状态为APA功能中断状态； 在该状态下，ASM子系统须发送当前所处的Suspend状态信号。
·  当CCP#774 ==0x02 || 0x03（以太网通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x07（ADCU与其它控制器之间）
  以太信号： ADStateService. ADSTSFeatureStatus.ApaState = 0x07（ADCU与DHU之间使用）
·  当CCP#774 ==0x04（CAN通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x07
2..当从APA Active状态跳转到该状态时，ASM须控制车辆刹停并发送P档请求( GearPrkgAssiReqGroup
=0x01)、拉起EPB请求( PrkgBrkElectcCtrlReq=0x02)和车辆静止请求( PrkgStandstillReq=0x01)。

3.当APA从DPA Active状态跳转到该状态时，ASM须发送暂停旋转请求RotaSuspReq=0x01（持续发送）
且旋转角度请求DPAAgReqGroup.RtonAgReq/ DPAAgReqGroup1.RtonAgReq停止变化；若在此期间发生不可
恢复故障条件（详见：651187），ASM须发送P档请求( GearPrkgAssiReqGroup=0x01)、拉起EPB请求(
PrkgBrkElectcCtrlReq=0x02)，等到P挡和EPB都已拉起之后再发送松轮请求DPACtrlModReq=0x09（持续发
送到松轮完成/失败WhlLockStatus==0x02/0x04）

注：

1）若ASM发送P挡请求及拉EPB请求4s（TBD）后仍未挂起P挡或拉起EPB，则直接发送松轮请求
DPACtrlModReq=0x09（持续发送到松轮完成/失败WhlLockStatus==0x02/0x04）

<!-- end p.275 -->

**原文：源 PDF 第 276 页**

<details><summary>展开本页原文截图</summary>

![p.276](assets/pages/p276.png)

</details>

2）当不可恢复故障中的挡位干预时（GearMov==0x01 or 0x03），ASM直接发送松轮请求
DPACtrlModReq=0x09（持续发送到松轮完成/失败WhlLockStatus==0x02/0x04），不挂P挡，不拉EPB。
3）DPAAgReqGroup与DPAAgReqGroup1信号使用以具体项目需求为准，若极氪方案项目则使用则使用

DPAAgReqGroup1，吉利方案项目默认使用DPAAgReqGroup。

**表格（p.276 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.276](assets/pages/p276_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 4.  中断时长：
> 4.1  当  APA  从  APA Active  跳转到  Suspend  状态，  ASM  须开始进行  30  秒计时，  ASM  要给  HMI  发送显示倒计时的信号

<!-- table degraded p.276 t1 reason=伪表头:匹配^\s*\d+[、)\.] llm=n -->

**表格（p.276 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.276](assets/pages/p276_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> DrvrAsscSysDisp  =0x42  。
> 4.2  在  30  秒期间：
> （  1  ）若  ASM  收到  HMI  发送的点击  “  继续泊车  ”  按键信号  Dr
> 信号，且  APA  状态机跳转到  Active  。
> （  2  ）若  ASM  未收到  HMI  发送的点击  “  继续泊车  ”  按键信号
> 送显示倒计时的信号，且  APA  状态机跳转到  Abort  。

<!-- table degraded p.276 t2 reason=伪表头:匹配0x[0-9a-fA-F]+ llm=n -->

5. 当泊入逻辑中时，APA处于Suspend中，若满足以下任一条件，且已挂P挡，且EPB已拉起后，ASM控制子系统
需要给ASM还原世界发送车位状态，并显示车位标号：
（1）当中断条件为（“APA处于Active状态中，ASM检测到规划路线上有不可跨越的负向障碍物，且重规划次数
≤3”，或，“APA处于Active状态中，遇到动态障碍物，停障后重规划无法成功规划出路线，且重规划次数 ≤ 3”）时，

且不存在其他中断条件，则需要在虚拟试图中显示其他车位的可泊性。

（2）当不满足条件（1）时，ASM需要在恢复所有中断条件后，再在虚拟视图中显示其他车位的可泊性。
注：可泊性判断条件、车位标号逻辑与Searching场景下一致（详见650464）

6.优先级：

6.1 终止条件优先级高于中断条件
6.2 当中断条件没有同时触发时，按照时间前后顺序提示即可
6.3 当两个及以上中断条件同时发生时，需按照优先级进行提示，优先级参考DWM表格。

<!-- end p.276 -->

**原文：源 PDF 第 277 页**

<details><summary>展开本页原文截图</summary>

![p.277](assets/pages/p277.png)

</details>

gear requests (GearPrkgAssiReqGroup=0x01), pull EPB requests (PrkgBrkElectcCtrlReq=0x02), and vehicle stop
requests (PrkgStandstillReq=0x01).

3. When APA jumps from the DPA Active state to this state, Suspend rotation of ASM must request RotaSuspReq =
0 x01 (continuous sent) and the rotation Angle request DPAAgReqGroup. RtonAgReq/DPAAgReqGroup1
RtonAgReq to stop change; If irrecoverable failure conditions occur during this period (for details, see: (651187),
ASM must send a P-file request (GearPrkgAssiReqGroup=0x01) and a pull EPB request
(PrkgBrkElectcCtrlReq=0x02). After both the P gear and EPB have been pulled up, send the loose wheel request
DPACtrlModReq=0x09 (keep sending until the loose wheel is completed/failed WhlLockStatus==0x02/0x04)
Note
1) If ASM has not engaged the P gear or lifted the EPB after sending the P gear request and the EPB pull request
for 4s (TBD), it will directly send the loose wheel request DPACtrlModReq=0x09 (keep sending until the loose wheel
is completed/failed WhlLockStatus==0x02/0x04)

2) When gear intervention occurs in an irrecoverable fault (GearMov==0x01 or 0x03), ASM directly sends a loose
wheel request DPACtrlModReq=0x09 (continuously sent until the loose wheel is completed/failed
WhlLockStatus==0x02/0x04), without engaging the P gear or pulling the EPB.

3) The use of DPAAgReqGroup and DPAAgReqGroup1 signals is subject to the specific project requirements. If it
is a ZEEKR solution project, DPAAgReqGroup1 will be used; for Geely solution projects, DPAAgReqGroup is used
by default.

4. Interruption duration:
4.1 When APA jumps from APA Active to Suspend state, ASM must start a 30-second timing. ASM should send a
countdown signal to HMI: DrvrAsscSysDisp=0x42. Within the 30-second timing period, if all interrupt conditions are
restored, ASM must send a signal indicating that the interrupt has been eliminated and start the 30-second timing.
4.2 During a 30-second period:
(1)If ASM receives the signal DrvrAsscSysBtnPush = 0x08 sent by HMI to click the "Continue Parking" button, ASM
will stop sending the countdown signal and the APA state machine will jump to Active.
(2) If ASM does not receive the "Continue Parking" button click signal DrvrAsscSysBtnPush = 0x08 sent by HMI,
then at the 30s, ASM stops sending the countdown display signal, and the APA state machine jumps to Abort.

5. When parked in the logic, APA is in Suspend. If any of the following conditions are met, P gear has been hung,
and EPB has been pulled up, ASM control subsystem needs to send the parking status to ASM restore world and
display the parking label:
(1) When the interrupt condition is (" APA is in Active state, ASM has detected uncrossable negative obstacles on
the planned route, and the replanning times are ≤3 ", or "APA is in Active state, dynamic obstacles are encountered,
and replanning cannot successfully plan the route after stopping obstacles, and the replanning times are ≤3"), And
there are no other interruption conditions, then it is necessary to show the parking availability of other parking
Spaces in the virtual attempt.

<!-- end p.277 -->

##### 650503 v4a6 Abort

> **需求 `650503`** · 版本 `v4a6` · 起始于 p.278

| 字段 | 值 |
| --- | --- |
| 标题 | Abort |
| Purpose | Abort-10V |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 278 页**

<details><summary>展开本页原文截图</summary>

![p.278](assets/pages/p278.png)

</details>

(2) When condition (1) is not satisfied, ASM needs to restore all interrupt conditions before showing the parking
availability of other parking Spaces in the virtual view.
Note: The parking judgment conditions and parking space labeling logic are consistent with the Searching scenario
 (see 650464 for details)

6. Priority
6.1 Termination conditions have a higher priority than interruption conditions
6.2 When the interrupt conditions are not triggered simultaneously, prompt them in chronological order
6.3 When two or more interrupt conditions occur simultaneously, they should be prompted according to their
priority, which can be referred to the DWM table.

1.当APA处于控车后的不可恢复终止状态，ASM子系统须发送当前所处的Abort状态信号。
·  当CCP#774 ==0x02 || 0x03（以太网通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x08（ADCU与其它控制器之间）
  以太信号： ADStateService. ADSTSFeatureStatus.ApaState = 0xB（ADCU与DHU之间使用）

·  当CCP#774 ==0x04（CAN通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x08
2.在该状态下发生不可恢复故障，ASM须控制车辆刹停后发送挂P挡（GearPrkgAssiReqGroup=0x01）和
拉EPB（PrkgBrkElectcCtrlReq=0x02）请求，当检测到挡位已换到P（DrvgDirDes==0x00）挡且EPB（
EpbSts==0x03））拉起后再断开握手（PrkgAssiElectcStabyProgCtrlModReqGroup=0x0:No Request）
注：当挡位干预时（GearMov==0x01 or 0x03）， ASM执行现有终止逻辑，控制车辆刹停后请求挂P挡、
拉EPB；
3.若由DPA Active状态发生不可恢复故障或VMM不满足而跳转到此状态的，执行上述第2点操作后再跳
abort状态
注：当挡位干预为有效干预时（GearMov==0x01 or 0x03）， 松轮完成跳转至APA Active，ASM执行现有终

止逻辑，控制车辆刹停提示文言退出，请求挂P挡，拉EPB。

4.当APA从S2（Active、DPA Active、Suspend）跳转到Abort状态时，ASM子系统须开始4秒计时。
5.当APA跳至Abort状态时，ASM子系统发送的电源模式维持信号 ON切换为OFF。

（1）若CCP#22==0x04（无物理点火开关）时，须发送下电请求 PrkgUsgDrvModTranReq=0x01（发三  帧1

<!-- end p.278 -->

**原文：源 PDF 第 279 页**

<details><summary>展开本页原文截图</summary>

![p.279](assets/pages/p279.png)

</details>

后回0）；
（2）若CCP#22!=0x04时，无须实现该逻辑。

 650506 v6a5a1  Completed [CS Released]

**表格（p.279 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.279](assets/pages/p279_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v6a5a1 change log:
> 泊入  Completed  文言弹窗提示完成后，退到车机主界面。更新为泊出  Completed  文言弹窗提
> 示完成后，退到车机主界面。

<!-- table degraded p.279 t1 reason=伪表头:匹配change\s*log llm=n -->

<!-- end p.279 -->

##### 650506 v6a5a1 Completed

> **需求 `650506`** · 版本 `v6a5a1` · 起始于 p.280

| 字段 | 值 |
| --- | --- |
| 标题 | Completed |
| Purpose | — |
| Verification Method | — |
| Legacy ID | — |

**原文：源 PDF 第 280 页**

<details><summary>展开本页原文截图</summary>

![p.280](assets/pages/p280.png)

</details>

1.该状态为APA功能泊车完成状态； 在该状态下，ASM子系统须发送当前所处的Completed状态信号。
·  当CCP#774 ==0x02 || 0x03（以太网通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x05（ADCU与其它控制器之间）
  以太信号： ADStateService. ADSTSFeatureStatus.ApaState = 0x06（ADCU与DHU之间使用）
·  当CCP#774 ==0x04（CAN通讯），须发送如下信号：
  CAN总线： DrvrAsscSysSts = 0x05
2.在该状态下，ASM子系统须向VDM子系统发送断开握手请求信号
PrkgAssiElectcStabyProgCtrlModReqGroup=0x0:No Request，并清除档位请求信号、加速度请求信号

PrkgSpdCtrlSafeGroup1、转向请求信号。

3.当APA从Active跳转到Completed状态时，ASM子系统须开始4秒计时，4秒计时结束后须按照如下逻辑判断具体跳

转页面：

3.1 Completed文言弹窗的4s期间，检测到AVM状态开启，则APA进入OFF，进入的界面以UE为准。

3.2 Completed文言弹窗的4s期间，若ASM子系统接收到HMI子系统发送的“退出”按键请求，若此时为R挡则进AVM
界面，若此时为非R挡则进车机主界面。

3.3 Completed文言弹窗的4s期间，若ASM子系统接收到HMI子系统发送的其他低速泊车功能的入口按键
（eg.AVM），进入其他低速泊车功能界面。

3.4 泊入Completed文言弹窗提示完成后，退到车机主界面。
3.5 泊出Completed文言弹窗提示完成后，退到车机主界面。

<!-- end p.280 -->
