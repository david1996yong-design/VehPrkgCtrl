# L3 State Transition

> 文档编号: `6.3.3.10.5.1.2.2` · 源 PDF 页: p.217–p.242

OFF、Searching、Pre active、Active、Suspend、Abort、Completed 等状态之间的转换条件。

> **阅读指引**：每页都附有可折叠的 PDF 原文截图，便于与下面的结构化转写逐项比对；需求条目会以独立的字段表呈现。

---

##### 650401 v2a8 T1:OFF to Failure

> **需求 `650401`** · 版本 `v2a8` · 起始于 p.217

| 字段 | 值 |
| --- | --- |
| 标题 | T1:OFF to Failure |
| Purpose | T1:OFF to Failure-10V |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 217 页**

<details><summary>展开本页原文截图</summary>

![p.217](assets/pages/p217.png)

</details>

**表格（p.217 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.217](assets/pages/p217_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 软件逻辑判断
> 泊入过程中控车超时  5min\|\|  泊
> 出过程中控车超时  3min
> 软件逻辑判断
> 中断次数超限  8  次
> 软件逻辑判断
> 遇到障碍物导致的重规划  3  次
> 还未完成入库
> 拖车钩打开
> 全自动  :  FullElecTwbrPosn  != 0x01
> 非全自动  :  TrlrPrsnt  == 0x01:TrlrPrsnt
> 用漂移泊车控车过程中，漂
> 软件逻辑判断
> 移能力发生故障
> 胎压异常
> LeFrntTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> LeReTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> RiFrntTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> RiReTireMsg  .PWarnFlg==0x1 \|\| 0x2

<!-- table degraded p.217 t1 reason=伪表头:匹配\\\|\\\| llm=n -->

自动泊车状态机跳转需求

当满足以下条件时，状态机由OFF变成Failure

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |

<details><summary>该表原文裁图（p.217 · 表 2） · CSV: [下载](assets/tables/p217_t2.csv)</summary>

![表 2@p.217](assets/pages/p217_t2.png)

</details>

<!-- table ok p.217 t2 bbox=(44.057142802647185, 576.3599243164062, 542.7771519252232, 595.5599365234375) -->

<!-- end p.217 -->

**原文：源 PDF 第 218 页**

<details><summary>展开本页原文截图</summary>

![p.218](assets/pages/p218.png)

</details>

**表格（p.218 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.218](assets/pages/p218_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 车机主界面点击软开关  /SR  界面点击  APA  开关进入
> 当  CCP#774
> (  DrvrAsscSysBtnPush  == 0x09)
> ==0x02 \|\| 0x03  （以
> 太网通讯），胶囊
> \|\|
> 组件采用服务信
> 驾驶员语音开启  (  DrvrAsscSysBtnPush  == 0x09)
> 号。
> \|\|
> AVM  界面点击  APA  按键软开关进入  (  DrvrAsscSysBtnPush  == 0x09)
> \|\|
> 当  CCP#774
> 驾驶员硬开关  /  自定义开关开启（  DrvrAsscSysBtnPush  == 0x09  ）
> and
> ==0x04  （  CAN  通
> 讯），胶囊组件采
> \|\|
> 用  CAN  信号。
> （检测到满足状态栏胶囊组件激活条件（  ADStateService  .
> ADSTSFeatureStatus  .  IdtADState  .FeatureState.PrkgBtnStsDispFloat  ==
> 0x01/0x03
> \|\|
> 检测到满足状态栏胶囊组件激活条件（  PrkgBtnStsDispFloat  ==
> 0x01/0x03  ）  &  点击胶囊组件进入（  DrvrAsscSysBtnPush  == 0x09  ））
> APA  开启前自检条件不满足
> 详见  650615

<!-- table degraded p.218 t1 reason=伪表头:匹配== / 宽表可用列1<2 llm=n -->

<!-- end p.218 -->

##### 650398 v6a1a7 T2:OFF to Searching

> **需求 `650398`** · 版本 `v6a1a7` · 起始于 p.219

| 字段 | 值 |
| --- | --- |
| 标题 | T2:OFF to Searching |
| Purpose | OFF-Searching |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 219 页**

<details><summary>展开本页原文截图</summary>

![p.219](assets/pages/p219.png)

</details>

当满足以下条件时，状态机由OFF跳至searching

泊入：

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 点击车机主界面软开关/SR界面APA开关（ DrvrAsscSysBtnPush == 0x09）&& APA开启前自检条件满足(详见：650615) && 满足系统推荐泊入条件(详见：652551) | &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.219 · 表 1） · CSV: [下载](assets/tables/p219_t1.csv)</summary>

![表 1@p.219](assets/pages/p219_t1.png)

</details>

<!-- table ok p.219 t1 bbox=(43.79999993064187, 687.9599609375, 525.0, 802.679931640625) -->

<!-- end p.219 -->

**原文：源 PDF 第 220 页**

<details><summary>展开本页原文截图</summary>

![p.220](assets/pages/p220.png)

</details>

**表格（p.220 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.220](assets/pages/p220_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 语音开启  /  硬开关开启（  DrvrAsscSysBtnPush
> == 0x09  ）  (  详见：  653909) &&
> APA  开启前自检条件满足  (  详见：  650615) &&
> 满足系统推荐泊入条件  (  详见：  652551)
> 点击  AVM  界面  APA  按键软开关  （
> DrvrAsscSysBtnPush  == 0x09  ）  &&
> or
> APA  开启前自检条件满足  (  详见：  650615) &&
> 满足系统推荐泊入条件  (  详见：  652551)
> （检测到满足状态栏胶囊组件激活条件
> ADStateService  .  ADSTSFeatureStatus  .
> IdtADState  .FeatureState.PrkgBtnStsDispFloat
> 当采用以太网通讯（当  CCP#774
> == 0x01/0x03
> ==0x02 \|\| 0x03  ）时，胶囊组件采用
> \|\|
> 服务信号。  《详见  ID: 652548)
> 检测到满足状态栏胶囊组件激活条件
> PrkgBtnStsDispFloat  == 0x01/0x03  ）
> 当采用  CAN  通讯时（  CCP#774
> &&
> ==0x04  ）时，胶囊组件采用  CAN  信
> 点击胶囊组件进入（  DrvrAsscSysBtnPush  ==
> 号。  《详见  ID: 1042380)
> 0x09  ）
> &&
> APA  开启前自检条件满足  (  详见：  650615)
> 接收到车机方向盘自定义开关开启  APA  请求信号
> （  DrvrAsscSysBtnPush  == 0x09  ）  &&
> APA  开启前自检条件满足  (  详见：  650615)
> 接收到离车泊入期间  RPA  请求拉起  APA  信号
> （  DrvrAsscSysBtnPush  ==0x0D  ）
> &&
> APA  开启前自检条件满足  (  详见：  650615)

<!-- table degraded p.220 t1 reason=伪表头:匹配== llm=n -->

**表格（p.220 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.220](assets/pages/p220_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当采用以太网通讯（当  CCP#774
> ==0x02 \|\| 0x03  ）时，胶囊组件采用
> 服务信号。  《详见  ID: 652548)

<!-- table degraded p.220 t2 reason=伪表头:只1个非空 llm=n -->

泊出：

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 点击车机主界面软开关/SR界面APA开关（ DrvrAsscSysBtnPush == 0x09） && APA开启前自检条件满足(详见：650615) && 满足系统推荐泊出条件(详见：652551) | &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.220 · 表 3） · CSV: [下载](assets/tables/p220_t3.csv)</summary>

![表 3@p.220](assets/pages/p220_t3.png)

</details>

<!-- table ok p.220 t3 bbox=(43.892307868370644, 675.8399047851562, 525.3771449497768, 802.679931640625) -->

<!-- end p.220 -->

**原文：源 PDF 第 221 页**

<details><summary>展开本页原文截图</summary>

![p.221](assets/pages/p221.png)

</details>

**表格（p.221 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.221](assets/pages/p221_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 语音开启  /  硬开关开启  /  自定义硬开关开启（
> DrvrAsscSysBtnPush  == 0x09  ）  (  详见：
> 653909) &&
> or
> APA  开启前自检条件满足  (  详见：  650615)
> &&
> 满足系统推荐泊出条件  (  详见：  652551)
> 点击  AVM  界面软开关（  DrvrAsscSysBtnPush
> == 0x09  ）  &&
> APA  开启前自检条件满足  (  详见：  650615) &
> 满足系统推荐泊出条件  (  详见：  652551)
> （检测到满足状态栏胶囊组件激活条件
> ADStateService  .  ADSTSFeatureStatus  .
> IdtADState  .FeatureState.PrkgBtnStsDispFloat
> 当采用以太网通讯（当  CCP#774
> == 0x01/0x03
> ==0x02 \|\| 0x03  ）时，胶囊组件采用服
> \|\|
> 务信号。  《详见  ID: 652548)
> 检测到满足状态栏胶囊组件激活条件
> PrkgBtnStsDispFloat  == 0x01/0x03  ）
> 当采用  CAN  通讯时（  CCP#774
> &&
> ==0x04  ）时，胶囊组件采用  CAN  信
> 点击胶囊组件进入（  DrvrAsscSysBtnPush=  =
> 号。  《详见  ID: 1042380)
> 0x09  ）
> &&
> APA  开启前自检条件满足  (  详见：  650615)

<!-- table degraded p.221 t1 reason=伪表头:匹配== / 格数稀疏12<15.2 llm=n -->

<!-- end p.221 -->

**原文：源 PDF 第 222 页**

<details><summary>展开本页原文截图</summary>

![p.222](assets/pages/p222.png)

</details>

**表格（p.222 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.222](assets/pages/p222_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> Voice on/hard switch on (  DrvrAsscSysBtnPush
> == 0x09) (for details, see: 653909) &&
> The self-check conditions for APA before
> opening are met (for details, see: 650615) &&
> Meet the system-recommended mooring
> conditions (for details, see: 652551)
> Click the APA key soft switch on the AVM
> interface (  DrvrAsscSysBtnPush  == 0x09) &&
> The self-check conditions for APA before
> opening are met (for details, see: 650615) &&
> Meet the system-recommended mooring
> conditions (for details, see: 652551)
> (detected ADStateService status bar capsule
> component activation condition.
> ADStateService  .  ADSTSFeatureStatus  .
> or
> IdtADState  .FeatureState.PrkgBtnStsDispFloat
> When CCP#774 = 0x02/0x03(Ethernet
> = = 0x01/0 x03
> communication), the capsule assembly
> \|\|
> adopts the service signal.
> The capsule component activation condition
> PrkgBtnStsDispFloat  == 0x01/0x03 was
> When CCP#774 = 0x04(CAN
> detected to be met.
> communication), the capsule assembly
> &&
> adopts the CAN signal.
> Click on the capsule component to enter (
> DrvrAsscSysBtnPush  == 0x09)
> &&
> The self-check conditions for APA before
> opening are met (for details, see: 650615)
> Received the APA request signal for the custom
> switch on the car's steering wheel (
> DrvrAsscSysBtnPush  == 0x09) &&
> The self-check conditions for APA before
> opening are met (for details, see: 650615)
> During the period of leaving the vehicle and
> parking, the RPA requests to trigger the APA
> signal (  DrvrAsscSysBtnPush  ==0x0D).
> &&
> The self-check conditions for APA before
> opening are met (for details, see: 650615)

<!-- table degraded p.222 t1 reason=伪表头:匹配== / 格数稀疏20<24.4 llm=n -->

Parking out：

<!-- end p.222 -->

**原文：源 PDF 第 223 页**

<details><summary>展开本页原文截图</summary>

![p.223](assets/pages/p223.png)

</details>

**表格（p.223 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.223](assets/pages/p223_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> NO.
> Conditions
> Logical
> note
> Click the soft switch on the main interface of
> the car  DrvrAsscSysBtnPush  == 0x09  &&
> APA pre-opening self-test conditions are met
> (see 650615) &&
> Meet the system's recommended docking
> conditions (see: 652551)
> or
> Voice on/Hard Switch on  DrvrAsscSysBtnPush
> == 0x09  (see 653909) &&
> APA pre-opening self-test conditions are met
> (see 650615) &&
> Meet the system's recommended docking
> conditions (see: 652551)
> Click the soft switch of AVM interface
> DrvrAsscSysBtnPush  == 0x09  &&
> APA pre-opening self-test conditions are met
> (see 650615) &&
> Meet the system's recommended docking
> conditions (see: 652551)
> (detected ADStateService status bar capsule
> component activation condition.
> When CCP#774 = 0x02/0x03(Ethernet
> ADStateService  .  ADSTSFeatureStatus  .
> communication), the capsule assembly
> IdtADState  .FeatureState.PrkgBtnStsDispFloat
> adopts the service signal.
> = = 0 x01/0 x03
> \|\|
> When CCP#774 = 0x04(CAN
> The capsule component activation condition
> communication), the capsule assembly
> PrkgBtnStsDispFloat  == 0x01/0x03 was
> adopts the CAN signal.
> detected to be met  ）
> &&
> Click on the capsule component
> DrvrAsscSysBtnPush  ==0x09
> &&
> The self-check conditions for APA before
> opening are met (for details, see: 650615)

<!-- table degraded p.223 t1 reason=格数稀疏20<22.2 llm=n -->

650494 v3a8  T3:Searching to Pre active [CS Released]

<!-- end p.223 -->

##### 650494 v3a8 T3:Searching to Pre active

> **需求 `650494`** · 版本 `v3a8` · 起始于 p.224

| 字段 | 值 |
| --- | --- |
| 标题 | T3:Searching to Pre active |
| Purpose | Searching to Pre Park process active |
| Verification Method | Analysis AND Test |
| Legacy ID | — |

**原文：源 PDF 第 224 页**

<details><summary>展开本页原文截图</summary>

![p.224](assets/pages/p224.png)

</details>

泊入/指尖泊车场景：

| 序号 | &nbsp; | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- | --- |
| &nbsp; | &nbsp; | 车辆静止( VehMtnSt==0x01 \|\| 0x02 \|\| 0x03) | and | &nbsp; |
| &nbsp; | 2.1 | 踩刹车( BrkPedlPsd.BrkPedlPsd==0x01)或挂P挡( DrvgDirDes ==0x00)或auto hold激活( LampReqByVehHld==0x01)或保压（ StandStillMgrStsForHld==0x03） | &nbsp; | 2.1针对无海外销 售的项目。  ·  2.2针对有海外销 售的项目。 |
| &nbsp; | 2.2 | 踩刹车( BrkPedlPsd.BrkPedlPsd==0x01) | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 点击开始泊车按钮( DrvrAsscSysBtnPush==0x08) | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 无控车前可恢复故障条件和不可恢复故障条件发生 | &nbsp; | (详见651185) (详见651184) |

<details><summary>该表原文裁图（p.224 · 表 1） · CSV: [下载](assets/tables/p224_t1.csv)</summary>

![表 1@p.224](assets/pages/p224_t1.png)

</details>

<!-- table ok p.224 t1 bbox=(44.24210538362202, 201.35995483398438, 543.2676814152644, 395.63995361328125) -->

泊出场景：

| 序号 | &nbsp; | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- | --- |
| &nbsp; | &nbsp; | 车辆静止( VehMtnSt==0x01 \|\| 0x02 \|\| 0x03) | and | &nbsp; |
| &nbsp; | 2.1 | 踩刹车( BrkPedlPsd.BrkPedlPsd==0x01)或挂P挡( DrvgDirDes ==0x0)或auto hold激活( LampReqByVehHld==0x01)或保压（ StandStillMgrStsForHld==0x03） | &nbsp; | 2.1针对无海外销 售的项目。2.2针 对有海外销售的 项目 |
| &nbsp; | 2.2 | 踩刹车( BrkPedlPsd.BrkPedlPsd==0x01) | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 点击开始泊出按钮( DrvrAsscSysBtnPush==0x0A) | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 无控车前可恢复故障条件和不可恢复故障条件发生 | &nbsp; | (详见651185) (详见651184) |

<details><summary>该表原文裁图（p.224 · 表 2） · CSV: [下载](assets/tables/p224_t2.csv)</summary>

![表 2@p.224](assets/pages/p224_t2.png)

</details>

<!-- table ok p.224 t2 bbox=(44.24210538362202, 434.0399169921875, 543.2676814152644, 628.3199462890625) -->

<!-- end p.224 -->

##### 651319 v5a1a4 T4:S1 to Failure

> **需求 `651319`** · 版本 `v5a1a4` · 起始于 p.225

| 字段 | 值 |
| --- | --- |
| 标题 | T4:S1 to Failure |
| Purpose | Searching to Failure |
| Verification Method | Analysis AND Test |
| Legacy ID | — |

**原文：源 PDF 第 225 页**

<details><summary>展开本页原文截图</summary>

![p.225](assets/pages/p225.png)

</details>

Parking out：

国内项目：

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 有控车前不可恢复故障条件发生 | or | (详见651184) |
| &nbsp; | 有握手时不可恢复故障条件发生(仅PreActive状态 判断) | &nbsp; | (详见651187) |

<details><summary>该表原文裁图（p.225 · 表 1） · CSV: [下载](assets/tables/p225_t1.csv)</summary>

![表 1@p.225](assets/pages/p225_t1.png)

</details>

<!-- table ok p.225 t1 bbox=(44.68799953460693, 696.0799357096354, 554.4399820963541, 776.5999552408854) -->

<!-- end p.225 -->

##### 651312 v4a5 T5:Searching to Quit

> **需求 `651312`** · 版本 `v4a5` · 起始于 p.226

| 字段 | 值 |
| --- | --- |
| 标题 | T5:Searching to Quit |
| Purpose | Searching to Quit |
| Verification Method | Analysis AND Test |
| Legacy ID | — |

**原文：源 PDF 第 226 页**

<details><summary>展开本页原文截图</summary>

![p.226](assets/pages/p226.png)

</details>

销售国外项目：

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 有控车前不可恢复故障条件发生 | or | (详见651184) |
| &nbsp; | 有握手时不可恢复故障条件发生(仅PreActive状态 判断) | &nbsp; | (详见651187) |

<details><summary>该表原文裁图（p.226 · 表 1） · CSV: [下载](assets/tables/p226_t1.csv)</summary>

![表 1@p.226](assets/pages/p226_t1.png)

</details>

<!-- table ok p.226 t1 bbox=(46.379998207092285, 182.11994171142578, 554.3999786376953, 262.6399383544922) -->

Sales overseas projects:

泊入

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 满足控车前可恢复故障条件发生 | &nbsp; | (详见651185) |

<details><summary>该表原文裁图（p.226 · 表 2） · CSV: [下载](assets/tables/p226_t2.csv)</summary>

![表 2@p.226](assets/pages/p226_t2.png)

</details>

<!-- table ok p.226 t2 bbox=(46.379998207092285, 718.5199381510416, 554.3999786376953, 759.919911702474) -->

<!-- end p.226 -->

**原文：源 PDF 第 227 页**

<details><summary>展开本页原文截图</summary>

![p.227](assets/pages/p227.png)

</details>

泊出/指尖泊车

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 有控车前可恢复故障条件发生 | or | (详见651185) |
| &nbsp; | 车辆运动 | &nbsp; | &nbsp; |
| &nbsp; | 车辆静止( VehMtnSt==0x01 \|\| 0x02 \|\| 0x03)&& 未踩刹车 BrkPedlPsd.BrkPedlPsd==0x0 && 未挂P 档 DrvgDirDes!=0x0 && auto hold未激活 LampReqByVehHld!=0x01&& 车辆未处于保压状态 | &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.227 · 表 1） · CSV: [下载](assets/tables/p227_t1.csv)</summary>

![表 1@p.227](assets/pages/p227_t1.png)

</details>

<!-- table ok p.227 t1 bbox=(46.341816121881656, 150.0799357096354, 554.3699760437012, 287.9099311828613) -->

**表格（p.227 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.227](assets/pages/p227_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> &  车辆未处于保压状态

<!-- table degraded p.227 t2 reason=伪表头:只1个非空 llm=n -->

1.当APA从T5（Searching-Quit）跳转时已经纵向握手成功，须进行以下操作：
1.1 由泊入/泊出/自定义searching 跳转至 quit 状态，进入quit 后继续保持纵向握手
1.2 当纵向握手成功后，进入Quit后，判断满足以下任意一个条件时，ASM须断开纵向握手
（1）发生控车前终止条件（详见651184）
（2）Autohold激活时（ LampReqByVehHld ==0x01）

（3）干预挡位时（ GearMov == 0x01/0x03）
（4）干预油门时（ AccrPedlPsd.AccrPedlPsd=='1:Yes' & AccrPedlPsd.AccrPedlPsdSts=='1:Yes'）
（5）干预EPB时：EPB状态从释放（ EpbSts == 0x09:ActrAllReld）跳变到拉起(EpbSts == 0x03:AllAppld)
（6）用户主动退出功能

Parking out/custom parking：

<!-- end p.227 -->

##### 651314 v3a9 T6:Quit to Searching

> **需求 `651314`** · 版本 `v3a9` · 起始于 p.228

| 字段 | 值 |
| --- | --- |
| 标题 | T6:Quit to Searching |
| Purpose | Quit to Searching |
| Verification Method | Analysis AND Test |
| Legacy ID | — |

**原文：源 PDF 第 228 页**

<details><summary>展开本页原文截图</summary>

![p.228](assets/pages/p228.png)

</details>

1.When APA jumps from T5 (Searching-Quit) and the vertical handshake has been successful, the following
operations must be performed:
1.1 Jump from the inbound/outbound/custom searching to the quit state. After entering quit, continue to maintain
the vertical handshake
1.2 When the vertical handshake is successful and you enter Quit, ASM must disconnect the vertical handshake if
any of the following conditions is met
(1)Termination conditions before vehicle control occurs (665178)
(2) When P gear or Autohold activation is detected (P gear ( DrvgDirDes==0x0) or auto hold activation (
LampReqByVehHld ==0x01)
(3) When intervening in gears ( GearMov == 0x01/0x03)
(4) the intervention when the throttle ( AccrPedlPsd AccrPedlPsd = = '1: Yes' & AccrPedlPsd. AccrPedlPsdSts = =' 1:
Yes)
(5) When intervening in EPB: The EPB state jumps from release ( EpbSts == 0x09:ActrAllReld) to pull ( EpbSts ==
0x03:AllAppld).
(6) User active exit function.

泊入：

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 所有可恢复故障条件恢复 | and | (详见651185) 恢复至故障前的状态 |

<details><summary>该表原文裁图（p.228 · 表 1） · CSV: [下载](assets/tables/p228_t1.csv)</summary>

![表 1@p.228](assets/pages/p228_t1.png)

</details>

<!-- table ok p.228 t1 bbox=(46.352725289084695, 572.3599650065104, 554.4545288085938, 632.2399698893229) -->

泊出：

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |

<details><summary>该表原文裁图（p.228 · 表 2） · CSV: [下载](assets/tables/p228_t2.csv)</summary>

![表 2@p.228](assets/pages/p228_t2.png)

</details>

<!-- table ok p.228 t2 bbox=(46.352725289084695, 690.1999308268229, 554.4545288085938, 710.9599405924479) -->

<!-- end p.228 -->

**原文：源 PDF 第 229 页**

<details><summary>展开本页原文截图</summary>

![p.229](assets/pages/p229.png)

</details>

**表格（p.229 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.229](assets/pages/p229_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 所有可恢复故障条件恢复  &&  车辆静止（  VehMtnSt
> (  详见  651185  )
> 恢复至故障前的状态
> ==0x01 \|\| 0x02 \|\| 0x03  ）  &&
> 踩刹车  BrkPedlPsd  .BrkPedlPsd==0x01
> 回到泊出  Searching  界面
> 或挂  P  挡  (  DrvgDirDes  ==0x00)
> 或  auto hold  激活  (  LampReqByVehHld  ==0x01)
> or
> 或保压（  StandStillMgrStsForHld  ==0x03  ）
> &&  满足泊出意图判定（详见  ID  ：  665350  ）
> 当车辆位置不满足泊出意图（详见  ID  ：  665350  ）的判定时，
> 且仅是因为因为车辆运动导致的  Quit
> 进入泊入  Searching  界面

<!-- table degraded p.229 t1 reason=伪表头:匹配== llm=n -->

**表格（p.229 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.229](assets/pages/p229_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 满足泊出意图判定（详见  ID  ：  665350  ）

<!-- table degraded p.229 t2 reason=伪表头:只1个非空 llm=n -->

指尖泊车

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 所有可恢复故障条件恢复 && 车辆静止（ VehMtnSt==0x01 \|\| 0x02 \|\| 0x03）&& 踩刹车 BrkPedlPsd.BrkPedlPsd==0x01) 或挂P挡( DrvgDirDes==0x00) 或auto hold激活( LampReqByVehHld==0x01) 或保压（ StandStillMgrStsForHld==0x03） | and | (详见651185) 恢复至故障前的状态 回到指尖泊车Searching界 面 |

<details><summary>该表原文裁图（p.229 · 表 3） · CSV: [下载](assets/tables/p229_t3.csv)</summary>

![表 3@p.229](assets/pages/p229_t3.png)

</details>

<!-- table ok p.229 t3 bbox=(46.379998207092285, 383.4799296061198, 554.3999786376953, 523.3999532063802) -->

Parking out：

<!-- end p.229 -->

##### 650507 v3a1 T7:Pre active to Active

> **需求 `650507`** · 版本 `v3a1` · 起始于 p.230

| 字段 | 值 |
| --- | --- |
| 标题 | T7:Pre active to Active |
| Purpose | T7:Pre active to Active-10V |
| Verification Method | Analysis AND Test |
| Legacy ID | — |

**原文：源 PDF 第 230 页**

<details><summary>展开本页原文截图</summary>

![p.230](assets/pages/p230.png)

</details>

Custom parking

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 横纵向握手成功( AsyLatCtrlModReqGroupCfmd .LatCtrlMod==0x0D && AsyALgtCtrlModCfmd .AsyALgtCtrlMod1==0x0B) | &nbsp; | (详见LC VehPrkgDynCtrl) |
| &nbsp; | . | &nbsp; | &nbsp; |
| &nbsp; | . | &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.230 · 表 1） · CSV: [下载](assets/tables/p230_t1.csv)</summary>

![表 1@p.230](assets/pages/p230_t1.png)

</details>

<!-- table ok p.230 t1 bbox=(46.36940989774816, 593.4799499511719, 554.4211569393383, 671.4932929144966) -->

<!-- end p.230 -->

##### 651321 v2a1 T9:Active to Suspend

##### 651323 v2a2 T10:Suspend to Active

> **需求 `651321`** · 版本 `v2a1` · 起始于 p.231

| 字段 | 值 |
| --- | --- |
| 标题 | T9:Active to Suspend |
| Purpose | Park process active to Suspend |
| Verification Method | Analysis AND Test |
| Legacy ID | — |

> **需求 `651323`** · 版本 `v2a2` · 起始于 p.231

| 字段 | 值 |
| --- | --- |
| 标题 | T10:Suspend to Active |
| Purpose | Suspend to Park process active |
| Verification Method | Analysis AND Test |
| Legacy ID | — |

**原文：源 PDF 第 231 页**

<details><summary>展开本页原文截图</summary>

![p.231](assets/pages/p231.png)

</details>

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 有控车后的可恢复故障条件发生 | &nbsp; | (详见651186) |

<details><summary>该表原文裁图（p.231 · 表 1） · CSV: [下载](assets/tables/p231_t1.csv)</summary>

![表 1@p.231](assets/pages/p231_t1.png)

</details>

<!-- table ok p.231 t1 bbox=(46.3515769556949, 230.5999272664388, 554.4568256578947, 271.9999287923177) -->

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 控车后触发中断条件后的30s内收到“继续泊车”按键 信号( PrkgIntrptReldBtn == 0x01 \|\| 相应坐标 PrkgTouchCoornReq) | &nbsp; | (详见651186) |

<details><summary>该表原文裁图（p.231 · 表 2） · CSV: [下载](assets/tables/p231_t2.csv)</summary>

![表 2@p.231](assets/pages/p231_t2.png)

</details>

<!-- table ok p.231 t2 bbox=(46.3515769556949, 513.7999064127604, 554.4568256578947, 592.1599527994791) -->

651324 v7a5  T11:S2 to Abort [CS Released]

<!-- end p.231 -->

##### 651324 v7a5 T11:S2 to Abort

> **需求 `651324`** · 版本 `v7a5` · 起始于 p.232

| 字段 | 值 |
| --- | --- |
| 标题 | T11:S2 to Abort |
| Purpose | Park process active to Abort |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 232 页**

<details><summary>展开本页原文截图</summary>

![p.232](assets/pages/p232.png)

</details>

**表格（p.232 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.232](assets/pages/p232_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 序号
> 条件
> 逻辑关系
> 备注
> APA  Active  状态下跳转  为  Abort  ：
> 满足任一泊车终止条件且挡位为  P  挡（  DrvgDirDes
> ==0x0  ）且  EPB  （  EpbSts  ==0x03  ）拉起
> \|\|
> 泊入完成，  4S  后未拉起  EPB  或挂  P  档
> (  泊车终止条件详见  651187)
> \|\|
> 泊出完成，  4s  后未拉起  EPB  或挂  P  挡
> \|\|
> 发生泊车终止条件，  4S  后未拉起  EPB  或挂  P  档
> \|\|
> 挡位干预（  GearMov  ==0x01 or 0x03  ）
> DPA Active  状态下跳转  为  Abort
> （  1  ）当泊车过程中满足终止条件（详见  ID  ：  665181  ）
> 中任一条件时，  APA  子系统须先请求松轮（
> DPACtrlModReq  =0x09  ）  ，松轮成功后  WhlLockStatus
> ==0x02  ，从  DPA Active  跳转到  APA  Active  后，再从  APA
> Active  跳转  Abort  ；
> or
> （  2  ）  APA  子系统须请求松轮（  DPACtrlModReq
> =0x09  ）  ，接收到  Propulsion  松轮失败（  WhlLockStatus
> ==0x04  ）  ，则状态须从  DPA Active  跳转到  APA  Active
> 后，再从  APA Active  跳转  Abort  ；
> 1.  若由  APA Active  跳转到  Suspend  状态  再跳转为
> Abort  下：
> 满足任一泊车终止条件且挡位为  P  挡（  DrvgDirDes
> ==0x0  ）且  EPB  （  EpbSts  ==0x03  ））拉起
> \|\|
> ASM  发送  P  档请求（  GearPrkgAssiReqGroup  =0x1  ）
> 4s  后没有收到  P  档状态信号  (  DrvgDirDes  ==0x0)

<!-- table degraded p.232 t1 reason=宽表可用列1<2 llm=n -->

| 状态下跳转 | 为Abort | ： |
| --- | --- | --- |

<details><summary>该表原文裁图（p.232 · 表 2） · CSV: [下载](assets/tables/p232_t2.csv)</summary>

![表 2@p.232](assets/pages/p232_t2.png)

</details>

<!-- table ok p.232 t2 bbox=(152.39999389648438, 214.26539195667613, 252.48001098632812, 233.43993123372397) -->

<!-- end p.232 -->

**原文：源 PDF 第 233 页**

<details><summary>展开本页原文截图</summary>

![p.233](assets/pages/p233.png)

</details>

**表格（p.233 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.233](assets/pages/p233_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> \|\|
> ASM  发送拉起  EPB  请求  (  PrkgBrkElectcCtrlReq
> =0x02)  ，  4s  后没有收到  EPB  拉起状态信号  (  EpbSts
> (  详见  651187)
> ==0x03)
> \|\|
> 挡位干预（  GearMov  ==0x01 or 0x03  ）
> \|\|
> 接收到挡位信号无效值（  DrvgDirDes
> ==0x05/0x06/0x07  ）
> \|\|
> 接收到  EPB  信号无效值  /  故障值（  EpbSts  !=0x03 &&
> 0x05 && 0x06 && 0x09 && 0x0A && 0x0C  ）
> 2.  若由  DPA Active  跳转到  Suspend  状态  再跳转为
> Abort  下：
> 满足任一泊车终止条件且挡位为  P  挡（  DrvgDirDes
> ==0x0  ）且  EPB  （  EpbSts  ==0x03  ））拉起
> \|\|
> 满足任一泊车终止条件且松轮完成  WhlLockStatus
> ==0x02
> \|\|
> 满足任一泊车终止条件，  ASM  发送松轮请求  (
> DPACtrlModReq  =0x09) 4s  （  TBD  ）后没有收到松轮
> 完成或失败状态反馈  WhlLockStatus  ==0x02/0x04
> \|\|
> 满足任一泊车终止条件，  ASM  接收到松轮失败状态
> WhlLockStatus  ==0x04

<!-- table degraded p.233 t1 reason=伪表头:匹配== / 长度P75=523 / 格数稀疏4<20.4 llm=n -->

**表格（p.233 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.233](assets/pages/p233_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 挡位干预（  GearMov  ==0x01 or 0x03  ）

<!-- table degraded p.233 t2 reason=伪表头:匹配== llm=n -->

<!-- end p.233 -->

**原文：源 PDF 第 234 页**

<details><summary>展开本页原文截图</summary>

![p.234](assets/pages/p234.png)

</details>

**表格（p.234 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.234](assets/pages/p234_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> pulled up after 4S
> (  See parking termination
> \|\|
> conditions for details  651187)
> After the mooring is complete, the EPB is not pulled up
> or in P gear after 4s
> \|\|
> The parking termination condition occurred, and the
> EPB or P gear was not pulled up after 4S
> \|\|
> Effective gear intervention (  GearMov  ==0x01 or 0x03)
> In the Active state of DPA, it jumps to Abort
> (1) When the termination condition is met during the
> parking process (for details, see ID When any of the
> or
> conditions in 665181) is met, the APA subsystem must
> first request a loose wheel (  DPACtrlModReq  =0x09).
> After the loose wheel is successful,  WhlLockStatus
> ==0x02, jump from DPA Active to APA Active, and then
> jump from APA Active to Abort.
> (2) The APA subsystem must request a loose
> Propulsion (  DPACtrlModReq  =0x09). If it receives a
> failed loose propulsion (  WhlLockStatus  ==0x04), the
> status must jump from DPA Active to APA Active. Then
> jump from APA Active to Abort;
> 1. If the APA Active jumps to the Suspend state and
> then to Abort:
> Any parking termination condition is met, the gear is P (
> DrvgDirDes  ==0x0), and EPB (  EpbSts  ==0x03) is
> engaged
> \|\|
> ASM sent a P-file request (  GearPrkgAssiReqGroup
> (see 651187)
> =0x1) for 4 seconds but did not receive the p-file status
> signal (  DrvgDirDes  ==0x0).
> \|\|
> ASM sent a request to lift the EPB (
> PrkgBrkElectcCtrlReq  =0x02), but no EPB lifting status
> signal was received 4 seconds later (  EpbSts  ==0x03).
> \|\|
> Gear intervention (  GearMov  ==0x01 or 0x03)
> \|\|
> The invalid value of the gear signal received (
> DrvgDirDes  ==0x05/0x06/0x07)

<!-- table degraded p.234 t1 reason=伪表头:匹配== / 长度P75=593 / 格数稀疏12<27.0 llm=n -->

<!-- end p.234 -->

##### 651316 v4a3 T12:Active to Completed

> **需求 `651316`** · 版本 `v4a3` · 起始于 p.235

| 字段 | 值 |
| --- | --- |
| 标题 | T12:Active to Completed |
| Purpose | active to Completed |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 235 页**

<details><summary>展开本页原文截图</summary>

![p.235](assets/pages/p235.png)

</details>

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 泊车完成 | and | PAS/ADCU自行判断 |
| &nbsp; | 方向盘回正( PinionSteerAgGroup.PinionSteerAg1) | &nbsp; | 误差±10° |
| &nbsp; | 泊入： EPB拉起( EpbSts==0x03 )且P挡拉起( DrvgDirDes ==0x00) \|\| 泊出： | &nbsp; | 如果4s后未满足该条件，则 状态跳转至Abort 注：计时起点从发送EPB和 档位请求开始 |

<details><summary>该表原文裁图（p.235 · 表 1） · CSV: [下载](assets/tables/p235_t1.csv)</summary>

![表 1@p.235](assets/pages/p235_t1.png)

</details>

<!-- table ok p.235 t1 bbox=(46.367998123168945, 633.0799357096354, 554.4239807128906, 795.3199259440104) -->

<!-- end p.235 -->

##### 651313 v6a11a1 T13:ON to OFF

> **需求 `651313`** · 版本 `v6a11a1` · 起始于 p.236

| 字段 | 值 |
| --- | --- |
| 标题 | T13:ON to OFF |
| Purpose | Quit to OFF |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 236 页**

<details><summary>展开本页原文截图</summary>

![p.236](assets/pages/p236.png)

</details>

**表格（p.236 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.236](assets/pages/p236_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> EPB  拉起  (  EpbSts  ==0x03)  并且档位拉至  P  档  (
> DrvgDirDes  ==0x00)

<!-- table degraded p.236 t1 reason=伪表头:只1个非空 / 空列3/4 llm=n -->

**表格（p.236 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.236](assets/pages/p236_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v6a11a1 change log:
> 1  、新增  Suspend  接收到退出按键信号
> 2  、更新  Searching  、  Active  、  Suspend  状态下收到关门离车泊入按键、遥控泊车按键信号
> 3  、更新  Failure  、  Abort  、  Completed  状态机下需求

<!-- table degraded p.236 t2 reason=伪表头:匹配change\s*log llm=n -->

当ASM检测到满足如下条件时，ASM子系统须使APA状态由ON跳转到OFF，发送的状态信号发生相应变化，退至

界面如下：

| 序号 | 状态机 | 跳转条件 | 逻辑关系 | 跳转界面 |
| --- | --- | --- | --- | --- |
| &nbsp; | Searching Quit Failure Abort Completed | 1、接收到APA“退出”按键信号 DrvrAsscSysBtnPush==0x05  ·  2、接收到APA硬开关信号（包括自 定义按键/硬开关） DrvrAsscSysBtnPush==0x05  ·  3、接收到Home按键信号 DrvrAsscSysBtnPush==0x05  ·  4、接收到Dock栏内APA功能软开关 信号 DrvrAsscSysBtnPush==0x05 注：收到以上信号时，立即退出功能 | &nbsp; | 1、如果此时为R挡，退到AVM界面  ·  2、如果此时为非R挡，退到车机主 界面 |

<details><summary>该表原文裁图（p.236 · 表 3） · CSV: [下载](assets/tables/p236_t3.csv)</summary>

![表 3@p.236](assets/pages/p236_t3.png)

</details>

<!-- table ok p.236 t3 bbox=(45.13714163643973, 604.5599365234375, 539.8800048828125, 802.679931640625) -->

<!-- end p.236 -->

**原文：源 PDF 第 237 页**

<details><summary>展开本页原文截图</summary>

![p.237](assets/pages/p237.png)

</details>

**表格（p.237 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.237](assets/pages/p237_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 1、接收到HPA、HPA-Max开启信号
> VehHomePrkgSysSts  ==0x01切换至
> 0x15
> 2、接收到APA界面内TBA软开关信
> Searching
> 号  TrackingBackAssiSwt  ==0x01
> Quit
> 3、接收到RSA与底盘握手控车信号
> Failure
> ISAWrksts  ==0x03/0x05
> Abort
> 4、接收到RVM与底盘握手控车信号
> 进入相应功能界面
> Pre Active
> RVMWrksts  ==0x03/0x05
> Completed
> 5、接收到超级续航模式的开启信号
> HmiSupEndMod  ==0x01&&
> ADCUMaxEvMod  ==0x01
> or
> 6、接收到APA界面内LSDA软开关信
> 号  LoSpdDrvgAssiSwt  ==0x01
> 注：收到以上信号时，立即退出功能
> 1、接收到“退出”按键信号
> DrvrAsscSysBtnPush  ==0x05
> Suspend
> R挡下退到AVM界面，非R挡下退到
> 注：收到以上信号时，立即退出功能
> 车机主界面
> 1、接收到AVM硬开关信号（包括自
> 定义按键）：  SwtDispOnAndOffReq
> Searching
> ==0x01
> Quit
> 2、接收到语音进入AVM信号：
> 跳转到AVM界面
> SwtDispOnAndOffReq  ==0x01
> Failure
> Abort
> 3、接收到APA界面内AVM软开关信
> 号：  PrkgFctSwt  ==0x02
> Completed
> 4、接收到Dock栏内AVM软开关信
> 号：  SwtDispOnAndOffReq  ==0x01
> 注：收到以上信号时，立即退出功能
> 用户点击关门离车泊入确认按键：
> ADAVPOperService
> .IdtADAVPOperParkingButtonCmdRP
> ASelectParIn==0x02:ClsDoorPrkgIn
> 跳转至关门离车泊入界面
> \|\|
> RPASelectParIn  ==  0x02:ClsDoorPrkgIn
> 注：收到以上信号时，立即退出功能
> Searching
> Active

<!-- table degraded p.237 t1 reason=伪表头:匹配== llm=n -->

<!-- end p.237 -->

**原文：源 PDF 第 238 页**

<details><summary>展开本页原文截图</summary>

![p.238](assets/pages/p238.png)

</details>

**表格（p.238 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.238](assets/pages/p238_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 用户点击遥控泊车确认按键：
> ADAVPOperService
> .IdtADAVPOperParkingButtonCmdRP
> ASelectParIn==0x01:PhonePrkgIn
> \|\|
> 跳转至遥控泊车界面
> RPASelectParIn  ==0x01: PhonePrkgIn
> 注：收到以上信号时，立即退出功能
> 在泊车终止界面持续4s后，无其余点
> R挡下退到AVM界面，非R挡下退到
> 击动作
> 车机主界面
> Failure
> 终止文言弹窗的4s期间，检测到
> 进入的界面以UE为准
> AVM状态开启，则APA进入OFF
> 在泊车终止界面持续4s后，无其余点
> 退到车机主界面
> 击动作
> Abort
> 终止文言弹窗的4s期间，检测到
> 进入的界面以UE为准
> AVM状态开启，则APA进入OFF
> 在泊车完成界面持续4s后，无其余点
> 退到车机主界面
> 击动作
> Completed
> 终止文言弹窗的4s期间，检测到
> 进入的界面以UE为准
> AVM状态开启，则APA进入OFF

<!-- table degraded p.238 t1 reason=伪表头:匹配== llm=n -->

<!-- end p.238 -->

**原文：源 PDF 第 239 页**

<details><summary>展开本页原文截图</summary>

![p.239](assets/pages/p239.png)

</details>

**表格（p.239 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.239](assets/pages/p239_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 1、  Received the activation signals of
> HPA and HPA-MAX:
> VehHomePrkgSysSts  ==0x01 to 0x15
> 2、  Received the TBA soft switch
> signal within the APA interface:
> TrackingBackAssiSwt  ==0x01
> 3、  Received the handshake vehicle-
> Searching
> control signal between RSA and
> Quit
> Enter the corresponding function
> chassis:  ISAWrksts  ==0x03/0x05
> or
> Failure
> interface for the received signal
> 4、  Received the handshake vehicle
> Abort
> control signal between RVM and
> Pre Active
> chassis:  RVMWrksts  ==0x03/0x05
> Completed
> 5、  Received the signal to activate the
> Super Battery Life mode:
> HmiSupEndMod  ==0x01&&
> ADCUMaxEvMod  ==0x01
> 6、  Received the LSDA soft-switch
> signal within the APA interface:
> LoSpdDrvgAssiSwt  ==0x01
> Note: Exit the function immediately
> upon receiving the above signal
> 1. Received the "exit" button signal
> Retreat to AVM interface in R gear,
> DrvrAsscSysBtnPush  ==0x05
> and retreat to main interface in non-
> R gear
> Suspend
> Note: When receiving the above signal,
> immediately quit the function
> 1、  Received AVM hard switch signals
> (including custom keys):
> SwtDispOnAndOffReq  ==0x01
> 2、  Received the voice-activated entry
> into AVM signal:  SwtDispOnAndOffReq
> ==0x01
> Searching
> Jump to the AVM interface
> 3、  Received the AVM soft switch
> Quit
> signal within the APA interface:
> Failure
> PrkgFctSwt  ==0x02
> Abort
> 4、  Received the AVM soft switch
> Completed
> signal in the Dock bar  :
> SwtDispOnAndOffReq  ==  0x01

<!-- table degraded p.239 t1 reason=伪表头:匹配== / 格数稀疏15<26.8 llm=n -->

<!-- end p.239 -->

**原文：源 PDF 第 240 页**

<details><summary>展开本页原文截图</summary>

![p.240](assets/pages/p240.png)

</details>

**表格（p.240 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.240](assets/pages/p240_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> Note: Exit the function immediately
> upon receiving the above signal
> User clicks the button to close the door
> and exit the car  ：
> ADAVPOperService
> Jump to the interface for leaving the
> .IdtADAVPOperParkingButtonCmdRPA
> vehicle and parking
> SelectParIn==0x02:ClsDoorPrkgIn
> \|\|
> RPASelectParIn  ==0x02:ClsDoorPrkgIn
> Note: When receiving the above signal,
> Searching
> immediately quit the function
> Active
> Suspend
> User clicks the remote parking
> confirmation button:
> ADAVPOperService
> .IdtADAVPOperParkingButtonCmdRPA
> SelectParIn==0x01:PhonePrkgIn
> \|\|
> Jump to the remote parking interface
> RPASelectParIn  ==0x01: PhonePrkgIn
> Note: When receiving the above signal,
> immediately quit the function
> After the parking termination interface
> When in R gear, retreat to the AVM
> lasts for 4s, there are no other clicking
> interface; when not in R gear, retreat
> actions
> to the main interface of the vehicle's
> infotainment system
> Failure
> During the 4s period of the termination
> The interface entered shall be based
> of the Classical Chinese pop-up
> on UE
> window, if the AVM state is detected to
> be open, the APA will enter OFF
> Retreat to the main interface of the
> vehicle's infotainment system
> After the parking termination interface

<!-- table degraded p.240 t1 reason=伪表头:只1个非空 llm=n -->

<!-- end p.240 -->

##### 839607 v1 T16:APA Active to DPA Active

> **需求 `839607`** · 版本 `v1` · 起始于 p.241

| 字段 | 值 |
| --- | --- |
| 标题 | T16:APA Active to DPA Active |
| Purpose | T16:APA Active to DPA Active |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 241 页**

<details><summary>展开本页原文截图</summary>

![p.241](assets/pages/p241.png)

</details>

当满足以下条件时，状态机由APA Active变成DPA Active

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 接收到锁轮完成信号 WhlLockStatus==0x01 | and | &nbsp; |
| &nbsp; | 挡位为D挡或者R挡（ DrvgDirDes==0x01 \|\| 0x03） | &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.241 · 表 1） · CSV: [下载](assets/tables/p241_t1.csv)</summary>

![表 1@p.241](assets/pages/p241_t1.png)

</details>

<!-- table ok p.241 t1 bbox=(43.984615325927734, 630.2399291992188, 529.3200073242188, 704.8799438476562) -->

<!-- end p.241 -->

##### 852161 v1a3 T18:Suspend to Searching

> **需求 `852161`** · 版本 `v1a3` · 起始于 p.242

| 字段 | 值 |
| --- | --- |
| 标题 | T18:Suspend to Searching |
| Purpose | T18:Suspend to Searching |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 242 页**

<details><summary>展开本页原文截图</summary>

![p.242](assets/pages/p242.png)

</details>

839608 v2  T17:DPA Active to APA Active [CS Released]

当满足以下条件时，状态机由DPA Active变成APA Active

| 序号 | 条件 | 逻辑关系 | 备注 |
| --- | --- | --- | --- |
| &nbsp; | 接收到松轮完成信号 WhlLockStatus==0x02 | or | &nbsp; |
| &nbsp; | 接收到松轮失败信号 WhlLockStatus==0x04 | &nbsp; | &nbsp; |
| &nbsp; | 发送了请求松轮 DPACtrlModReq==0x09信号后，Propulsion子系统响 应超时（4s tunable） | &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.242 · 表 1） · CSV: [下载](assets/tables/p242_t1.csv)</summary>

![表 1@p.242](assets/pages/p242_t1.png)

</details>

<!-- table ok p.242 t1 bbox=(44.485713958740234, 305.2799377441406, 529.3200073242188, 407.63995361328125) -->

当ASM检测到满足如下条件时，ASM子系统须使APA状态由Suspend跳转到Searching，发送的状态信号发生相应

变化。

**表格（p.242 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.242](assets/pages/p242_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当采用以太网通讯（当  CCP#774 ==0x02 \|\| 0x03  ）时，需实现以下需求：
> 序号
> 条件
> 逻辑关系
> 备注
> 接收到用户点击可泊车位时  ADUserOperationService  .
> ADUOSelectedSlotIdInf  .IdtADUOSelectedSlotId  =X  ；
> And

<!-- table degraded p.242 t2 reason=伪表头:只1个非空 llm=n -->

<!-- end p.242 -->
