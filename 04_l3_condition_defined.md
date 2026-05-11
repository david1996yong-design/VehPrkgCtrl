# L3 Condition Defined

> 文档编号: `6.3.3.10.5.1.2.1` · 源 PDF 页: p.198–p.216

L3 状态机启动前、握手前后系统故障与可恢复/不可恢复条件定义。

> **阅读指引**：每页都附有可折叠的 PDF 原文截图，便于与下面的结构化转写逐项比对；需求条目会以独立的字段表呈现。

---

### 6.3.3.10.5.1.2 L3_StateMachine

##### 650615 v2a12a1 System check before function on

> **需求 `650615`** · 版本 `v2a12a1` · 起始于 p.198

| 字段 | 值 |
| --- | --- |
| 标题 | System check before function on |
| Purpose | — |
| Verification Method | — |
| Legacy ID | — |

**原文：源 PDF 第 198 页**

<details><summary>展开本页原文截图</summary>

![p.198](assets/pages/p198.png)

</details>

6.3.3.10.5.1.2 L3_StateMachine

自动泊车开启前自检条件，搜车位时可恢复故障及不可恢复故障条件，控车后可恢复故障及不可恢复故障条件

**表格（p.198 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.198](assets/pages/p198_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v2a12a1 change log:
> 1  ）更新  APA  功能在  OFF  状态下的自检条件及信号内容
> 2  ）新增：
> 3  、坦克掉头功能开启

<!-- table degraded p.198 t1 reason=伪表头:匹配change\s*log llm=n -->

<!-- end p.198 -->

**原文：源 PDF 第 199 页**

<details><summary>展开本页原文截图</summary>

![p.199](assets/pages/p199.png)

</details>

**表格（p.199 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.199](assets/pages/p199_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 接收到坦克掉头状态为  TankTurnModSts==0x02 ready/0x03 active
> 4  、漂移  /  赛道  /  越野模式功能请求握手及控车
> 接收到漂移  /  赛道  /  越野模式功能请求握手信号  PVMCLongCtrlModReq==0x05/0x06  或各功能
> 激活信号
> PVMCVehCtrlSts1.ManDriftModFctSts==0x02/PVMCVehCtrlSts1.PwrAssiDriftModFctSts==
> 0x02/PVMCVehCtrlSts1.SteerAssiDriftModFctSts==0x02/PVMCVehCtrlSts1.TrackModFctS
> ts==0x02
> 3  ）更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=
> 相应的  UID  。

<!-- table degraded p.199 t1 reason=伪表头:只1个非空 / 格数稀疏2<4.0 llm=n -->

1、当ASM收到HMI发送的请求开启APA功能信号，ASM子系统须检测如下所有条件，任一或多个条件满足时，
ASM子系统须使APA状态由OFF跳转到Failure，发送的状态信号发生相应变化。（注：若有变更，以线下DWM

表为准。）

**表格（p.199 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.199](assets/pages/p199_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> 24012  车速满足（  D  挡  &V  ＞  30  ）  \|\|
> D  挡  :  DrvgDirDes  ==0x03&&  VehSpdLgt
> （  R  挡  &V  ＞  11  ）时，用户激
> .VehSpdLgtQf=0x03&  VehSpdLgt
> 活  APA  功能
> .VehSpdLgtA  ＞  30km/h
> R  挡  :  DrvgDirDes  ==0x01&&  VehSpdLgt
> .VehSpdLgtQf=0x03&  VehSpdLgt
> .VehSpdLgtA  ＞  11km/h
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> ASM  子系统发送  ADAlertService  .
> ADAlertAlarmInfoInfSts
> .IdtADAlertAlarmInfoInfSts.AlarmID
> =  相应的  UID  ，其余内容以
> Fault DWM  表为准。

<!-- table degraded p.199 t2 reason=极扁平2行×11列 llm=n -->

**表格（p.199 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.199](assets/pages/p199_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> ASM  子系统发送  ADAlertService  .

<!-- table degraded p.199 t3 reason=伪表头:只1个非空 llm=n -->

<!-- end p.199 -->

**原文：源 PDF 第 200 页**

<details><summary>展开本页原文截图</summary>

![p.200](assets/pages/p200.png)

</details>

**表格（p.200 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.200](assets/pages/p200_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 24014  坡度过陡  (  坡度＞  15%  ）
> RoadIncln  .RoadIncln and  RoadIncln
> .RoadInclnQly == 0x02:Qly2_Vld
> 24020  雨量过大  (  ＞  14.4mm/h  ）
> RainfallAmnt  != 0x0F && 0x0D >=
> RainfallAmnt  >= 0x08
> 24025  洗车模式激活
> ScenarioMod  ==0x06 \|\| 0xC
> 24026  拖车钩开启
> 全自动：  FullElecTwbrPosn  != 0x01
> 非全自动：  TrlrPrsnt  == 0x01:TrlrPrsnt
> 24028  悬架异常
> SuspFailrSts  .SuspFailrSts !=0x0
> 24048  使用  SOS  电话
> CalltypeAndSts  .ecallstatus=
> 0x01/0x02/0x03/0x04/0x06
> 24076  前部超声波雷达有脏污遮挡
> ObjOnIfOfSnsr  =0x1
> 24077  后部超声波雷达有脏污遮挡
> ObjOnIfOfSnsr  =0x2
> 当低配采用  CAN  通讯（即
> 前环视摄像头故障
> ImgSnsrFrntWrg  == 0x01:Fault
> CCP#774 ==0x04  ）  ，  ASM  子系
> 后环视摄像头故障
> ImgSnsrReWrg  == 0x01:Fault
> 统发送  PrkgFctFltUID  =  相应的
> 左环视摄像头故障
> ImgSnsrLeWrg  == 0x01:Fault
> UID  ，其余内容以  Fault DWM  表为
> 右环视摄像头故障
> ImgSnsrRiWrg  == 0x01:Fault
> 准。
> 左前一超声波雷达故障
> SnsrFltFrntShoSideLe  == 0x01:Fault
> 左前二超声波雷达故障
> OutdSnsrFltFrntShoLe  ==0x01:Fault
> 左前三超声波雷达故障
> InsdSnsrFltFrntShoLe  == 0x01:Fault
> 右前一超声波雷达故障
> SnsrFltFrntShoSideRi  == 0x01:Fault
> 右前二超声波雷达故障
> OutdSnsrFltFrntShoRi  == 0x01:Fault
> 右前三超声波雷达故障
> InsdSnsrFltFrntShoRi  == 0x01:Fault
> 左后一超声波雷达故障
> SnsrFltReShoSideLe  == 0x01:Fault
> 左后二超声波雷达故障
> OutdSnsrFltReShoLe  == 0x01:Fault
> 左后三超声波雷达故障
> InsdSnsrFltReShoLe  == 0x01:Fault
> 右后一超声波雷达故障
> SnsrFltReShoSideRi  == 0x01:Fault
> 右后二超声波雷达故障
> OutdSnsrFltFrntShoRi  == 0x01:Fault
> 右后三超声波雷达故障
> InsdSnsrFltReShoRi  == 0x01:Fault
> 软件逻辑判断
> 24083  泊车控制器（  PAS/ADCU  ）
> 故障

<!-- table degraded p.200 t1 reason=伪表头:匹配== llm=n -->

**表格（p.200 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.200](assets/pages/p200_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> CCP#774 ==0x04  ）  ，  ASM  子系
> 统发送  PrkgFctFltUID  =  相应的

<!-- table degraded p.200 t2 reason=伪表头:匹配== llm=n -->

<!-- end p.200 -->

**原文：源 PDF 第 201 页**

<details><summary>展开本页原文截图</summary>

![p.201](assets/pages/p201.png)

</details>

**表格（p.201 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.201](assets/pages/p201_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 动力系统故障
> PrkLatLgtFailr  != 0x0:Nofailure
> 驾驶员安全带故障
> BltLockStSafeAtDrvr
> .BltLockStErrSts==0x1
> 标志位
> 制动系统故障
> PrkLatLgtFailr  ==0x02:Brake Failure
> EPB  故障
> EpbSts  == 0xF:EpbSts_Err
> 横向控制系统故障
> PrkLatLgtFailr  ==0x01:Steering Failure
> 关联系统故障
> 软件逻辑判断
> ACC:  AsyALgtSts
> .AsyALgtSts==0x02/0x04/0x05/0x06
> 24088  ACC\ICC\C-NOA\D2D
> ICC:  AsyALatIndcr  ==0x03/0x04
> 行车功能激活
> C-NOA:  AsyALgtSts
> .AsyALgtSts==0x02/0x04/0x05/0x06  或
> AsyCNOACrsSts  ==0x04-0x0E
> D2D:  AsyD2DSts  ==0x01/0x02/0x03/0x04
> 24110  悬架高度调节中
> SuspFailrSts  .SuspFailrSts ==0x05 \|\| 0x06
> PEB  激活  :  PrkgEmgyBrkSysSts  ==0x03
> MAI  激活  :  MAISts  ==0x03
> FCTB/AEB  激活  :  SftyDecelGroupSafe
> .AsySftyEnaDecel==0x01:On
> 24444  PEB  、  MAI  、  AEB  、
> RCW  激活  :  RcwmBrkReq
> FCTB  、  RCW  、  RCTB  、
> .RcwmBrkReq==0x01:On
> LCA  、  DOW  、  TSI  、  TLA  主
> RCTB  激活  :  RctaBrkReq
> 动安全功能激活时，尝试激
> .RctaBrkReq==0x0:YES
> 活  APA  功能
> LCA  激活  :  LcmaOn  ==0x02
> DOW  激活：  DoorOpenwarnOn1  ==0x03
> TSI  激活  :  RoadSgnInfoSts  ==0x02 \|\|0x03 \|\|
> 0x04
> TLA  激活：  TrfcLiSts  ==0x06
> 24150  系统检测到  ESC  处于
> EscSt  ==0X03 \|\| 0X04

<!-- table degraded p.201 t1 reason=伪表头:匹配!= llm=n -->

<!-- end p.201 -->

##### 651184 v1a7a1 System unrecoverable fault before handshaking

> **需求 `651184`** · 版本 `v1a7a1` · 起始于 p.202

| 字段 | 值 |
| --- | --- |
| 标题 | System unrecoverable fault before handshaking |
| Purpose | L2_System unrecoverable fault before handshaking-10V |
| Verification Method | Analysis AND Test |
| Legacy ID | — |

**原文：源 PDF 第 202 页**

<details><summary>展开本页原文截图</summary>

![p.202](assets/pages/p202.png)

</details>

**表格（p.202 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.202](assets/pages/p202_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 非标准状态
> 24273  胎压异常
> LeFrntTireMsg  .PWarnFlg==0x1 \|\| 0x2  \|\|
> LeReTireMsg  .PWarnFlg==0x1 \|\| 0x2  \|\|
> RiFrntTireMsg  .PWarnFlg==0x1 \|\| 0x2  \|\|
> RiReTireMsg  .PWarnFlg==0x1 \|\| 0x2

<!-- table degraded p.202 t1 reason=伪表头:只1个非空 llm=n -->

**表格（p.202 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.202](assets/pages/p202_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 2  、超级续航模式开启（仅适用配置  ADCU  域控制器的项目）
> 接收到车机发送的超级续航模式开启信号：  HmiSupEndMod  ==0x01 &&  ADCUMaxEvMod  ==0x01

<!-- table degraded p.202 t2 reason=伪表头:只1个非空 llm=n -->

3、坦克掉头功能开启
接收到坦克掉头状态为TankTurnModSts==0x02 ready/0x03 active

**表格（p.202 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.202](assets/pages/p202_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 4  、漂移  /  赛道  /  越野模式功能请求握手及控车
> 接收到漂移  /  赛道  /  越野模式功能请求握手信号  PVMC
> PVMCVehCtrlSts1  .ManDriftModFctSts==0x02/  PVMC
> PVMCVehCtrlSts1  .SteerAssiDriftModFctSts==0x02/

<!-- table degraded p.202 t3 reason=伪表头:只1个非空 llm=n -->

**表格（p.202 · 表 4）· 复杂表以原文裁图呈现**

![表 4@p.202](assets/pages/p202_t4.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v1a7a1 change log:
> 1  ）更新  APA  功能控车前终止需求及信号内容
> 2  ）更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=
> 相应的  UID  。
> 3  ）新增  Quit-Failure  、  Pre Active-Failure  需求  UID  和信号。

<!-- table degraded p.202 t4 reason=伪表头:匹配change\s*log llm=n -->

当APA处于Searching、Quit、Pre-Active状态时，ASM子系统须检测如下所有条件，任一或多个条件满足时，ASM

子系统须使APA状态由Searching、Quit、Pre-Active跳转到Failure，发送的状态信号发生相应变化。（注：若有变

更，以线下DWM表为准。）

**表格（p.202 · 表 5）· 复杂表以原文裁图呈现**

![表 5@p.202](assets/pages/p202_t5.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 1)  Searching to Failure  ：
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> ImgSnsrFrntWrg  == 0x01:Fault
> 前环视摄像头故障

<!-- table degraded p.202 t5 reason=伪表头:只1个非空 llm=n -->

<!-- end p.202 -->

**原文：源 PDF 第 203 页**

<details><summary>展开本页原文截图</summary>

![p.203](assets/pages/p203.png)

</details>

**表格（p.203 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.203](assets/pages/p203_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> ImgSnsrReWrg  == 0x01:Fault
> 后环视摄像头故障
> 当  CCP#142 == 0x80 \|\| 86  且
> ImgSnsrLeWrg  == 0x01:Fault
> 左环视摄像头故障
> CCP#774 ==0x02 \|\| 0x03  时，  ASM  子
> ImgSnsrRiWrg  == 0x01:Fault
> 右环视摄像头故障
> 系统发送  ADAlertService  .
> SnsrFltFrntShoSideLe  ==0x01:Fault
> 左前一超声波雷达故障
> ADAlertAlarmInfoInfSts
> OutdSnsrFltFrntShoLe  ==0x01:Fault
> 左前二超声波雷达故障
> .IdtADAlertAlarmInfoInfSts.AlarmID=
> InsdSnsrFltFrntShoLe  == 0x01:Fault
> 左前三超声波雷达故障
> 相应的  UID  ，其余内容以  Fault DWM
> SnsrFltFrntShoSideRi  == 0x01:Fault
> 右前一超声波雷达故障
> 表为准。
> OutdSnsrFltFrntShoRi  == 0x01:Fault
> 右前二超声波雷达故障
> InsdSnsrFltFrntShoRi  == 0x01:Fault
> 右前三超声波雷达故障
> SnsrFltReShoSideLe  == 0x01:Fault
> 左后一超声波雷达故障
> OutdSnsrFltReShoLe  == 0x01:Fault
> 左后二超声波雷达故障
> InsdSnsrFltReShoLe  == 0x01:Fault
> 左后三超声波雷达故障
> 当  CCP#142 == 0x80 \|\| 86  且
> SnsrFltReShoSideRi  == 0x01:Fault
> 右后一超声波雷达故障
> CCP#774 ==0x04  时，  ASM  子系统发
> OutdSnsrFltReShoRi  == 0x01:Fault
> 右后二超声波雷达故障
> 送  PrkgFctFltUID  =  相应的  UID  ，其余
> InsdSnsrFltReShoRi  == 0x01:Fault
> 右后三超声波雷达故障
> 内容以  Fault DWM  表为准。
> 软件逻辑判断
> 泊车控制器
> （PAS/ADCU）故障
> PrkLatLgtFailr  != 0x0:Nofailure
> 动力系统故障
> BltLockStSafeAtDrvr
> 驾驶员安全带故障标志
> .BltLockStErrSts==0x1
> 位（仅海外车型）
> PrkLatLgtFailr  ==0x02:Brake Failure
> 制动系统故障
> EpbSts  == 0xF:EpbSts_Err
> EPB故障
> PrkLatLgtFailr  ==0x01:Steering Failure
> 横向控制系统故障
> 车辆模式不满足
> VehModMngtGlbSafe1  .CarModSts1
> !=0x0:Normal
> 软件逻辑判断
> 关联系统故障
> 24013  车速满足（  D  挡  &V  ＞  30  ）  \|\|
> D  挡：
> DrvgDirDes  ==0x03&&  VehSpdLgt
> （  R  挡  &V  ＞  11  ）
> .VehSpdLgtQf=0x03&  VehSpdLgt

<!-- table degraded p.203 t1 reason=伪表头:匹配== llm=n -->

**表格（p.203 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.203](assets/pages/p203_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当  CCP#142 == 0x80 \|\| 86  且
> CCP#774 ==0x04  时，  ASM  子系统发
> 送  PrkgFctFltUID  =  相应的  UID  ，其余

<!-- table degraded p.203 t2 reason=伪表头:只1个非空 llm=n -->

<!-- end p.203 -->

**原文：源 PDF 第 204 页**

<details><summary>展开本页原文截图</summary>

![p.204](assets/pages/p204.png)

</details>

**表格（p.204 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.204](assets/pages/p204_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> .VehSpdLgtA  ＞  30km/h
> R  挡：  DrvgDirDes  ==0x01&&  VehSpdLgt
> .VehSpdLgtQf=0x03&  VehSpdLgt
> .VehSpdLgtA  ＞  11km/h
> 24021  雨量过大  (  ＞  14.4mm/h  ）
> RainfallAmnt  != 0x0F && 0x0D >=
> RainfallAmnt  >= 0x09
> 24029  悬架异常
> SuspFailrSts  .SuspFailrSts !=0x0
> 24046  使用  SOS  电话
> CalltypeAndSts
> .ecallstatus=0x01/0x02/0x03/0x04/0x06
> 24094  洗车模式激活
> ScenarioMod  ==0x06 \|\| 0xC
> 24111  拖车钩打开
> 全自动：  FullElecTwbrPosn  != 0x01
> 非全自动：  TrlrPrsnt  == 0x01:TrlrPrsnt
> 24151  用户通过语音调节  ESC  至
> EscSt  ==0x03 \|\| 0x04
> 非标准状态
> 24272  胎压异常
> LeFrntTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> LeReTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> RiFrntTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> RiReTireMsg  .PWarnFlg==0x1 \|\|
> 0x2

<!-- table degraded p.204 t1 reason=伪表头:只1个非空 llm=n -->

2)Quit to Failure：

**表格（p.204 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.204](assets/pages/p204_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> ImgSnsrFrntWrg  == 0x01:Fault
> 前环视摄像头故障

<!-- table degraded p.204 t2 reason=极扁平2行×11列 llm=n -->

<!-- end p.204 -->

**原文：源 PDF 第 205 页**

<details><summary>展开本页原文截图</summary>

![p.205](assets/pages/p205.png)

</details>

| &nbsp; | 后环视摄像头故障 | 当CCP#142 |
| --- | --- | --- |
| &nbsp; | 左环视摄像头故障 | CCP#774 ==0x02 |
| &nbsp; | 右环视摄像头故障 | 系统发送 |
| &nbsp; | 左前一超声波雷达故障 | &nbsp; |
| &nbsp; | 左前二超声波雷达故障 | &nbsp; |
| &nbsp; | 左前三超声波雷达故障 | &nbsp; |
| &nbsp; | 右前一超声波雷达故障 | &nbsp; |
| &nbsp; | 右前二超声波雷达故障 | &nbsp; |
| &nbsp; | 右前三超声波雷达故障 | &nbsp; |
| &nbsp; | 左后一超声波雷达故障 | &nbsp; |
| &nbsp; | 左后二超声波雷达故障 | &nbsp; |
| &nbsp; | 左后三超声波雷达故障 | &nbsp; |
| &nbsp; | 右后一超声波雷达故障 | &nbsp; |
| &nbsp; | 右后二超声波雷达故障 | &nbsp; |
| &nbsp; | 右后三超声波雷达故障 | &nbsp; |
| &nbsp; | 泊车控制器 （PAS/ADCU）故障 | &nbsp; |
| &nbsp; | 动力系统故障 | &nbsp; |
| &nbsp; | 驾驶员安全带故障标志 位（仅海外车型） | &nbsp; |
| &nbsp; | 制动系统故障 | &nbsp; |
| &nbsp; | EPB故障 | &nbsp; |
| &nbsp; | 横向控制系统故障 | &nbsp; |
| &nbsp; | 车辆模式不满足 | &nbsp; |
| &nbsp; | 关联系统故障 | &nbsp; |
| &nbsp; | 车速满足（D挡&V＞30）\|\| （R挡&V＞11） | &nbsp; |

<details><summary>该表原文裁图（p.205 · 表 1） · CSV: [下载](assets/tables/p205_t1.csv)</summary>

![表 1@p.205](assets/pages/p205_t1.png)

</details>

<!-- table ok p.205 t1 bbox=(43.200000286102295, 130.37326388888889, 282.3600158691406, 802.679931640625) -->

**表格（p.205 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.205](assets/pages/p205_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当  CCP#142 == 0x80 \|\| 86  且
> CCP#774 ==0x04  时，  ASM  子系统发
> 送  PrkgFctFltUID  =  相应的  UID  给  HMI  子

<!-- table degraded p.205 t2 reason=伪表头:只1个非空 llm=n -->

<!-- end p.205 -->

**原文：源 PDF 第 206 页**

<details><summary>展开本页原文截图</summary>

![p.206](assets/pages/p206.png)

</details>

**表格（p.206 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.206](assets/pages/p206_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> .VehSpdLgtA  ＞  30km/h
> R  挡：  DrvgDirDes  ==0x01&&  VehSpdLgt
> .VehSpdLgtQf=0x03&  VehSpdLgt
> .VehSpdLgtA  ＞  11km/h
> 24021  雨量过大  (  ＞  14.4mm/h  ）
> RainfallAmnt  != 0x0F && 0x0D >=
> RainfallAmnt  >= 0x09
> 24029  悬架异常
> SuspFailrSts  .SuspFailrSts !=0x0
> 24046  使用  SOS  电话
> CalltypeAndSts
> .ecallstatus=0x01/0x02/0x03/0x04/0x06
> 24094  洗车模式激活
> ScenarioMod  ==0x06 \|\| 0xC
> 24111  拖车钩打开
> 全自动：  FullElecTwbrPosn  != 0x01
> 非全自动：  TrlrPrsnt  == 0x01:TrlrPrsnt
> 24151  用户通过语音调节  ESC  至
> EscSt  ==0x03 \|\| 0x04
> 非标准状态
> 24272  胎压异常
> LeFrntTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> LeReTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> RiFrntTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> RiReTireMsg  .PWarnFlg==0x1 \|\| 0x2

<!-- table degraded p.206 t1 reason=伪表头:只1个非空 llm=n -->

3)Pre-Active to Failure：

**表格（p.206 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.206](assets/pages/p206_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> ImgSnsrFrntWrg  == 0x01:Fault
> 前环视摄像头故障

<!-- table degraded p.206 t2 reason=极扁平2行×11列 llm=n -->

<!-- end p.206 -->

**原文：源 PDF 第 207 页**

<details><summary>展开本页原文截图</summary>

![p.207](assets/pages/p207.png)

</details>

| &nbsp; | 后环视摄像头故障 | 当CCP#142 |
| --- | --- | --- |
| &nbsp; | 左环视摄像头故障 | CCP#774 ==0x02 |
| &nbsp; | 右环视摄像头故障 | 系统发送 |
| &nbsp; | 左前一超声波雷达故障 | &nbsp; |
| &nbsp; | 左前二超声波雷达故障 | &nbsp; |
| &nbsp; | 左前三超声波雷达故障 | &nbsp; |
| &nbsp; | 右前一超声波雷达故障 | &nbsp; |
| &nbsp; | 右前二超声波雷达故障 | &nbsp; |
| &nbsp; | 右前三超声波雷达故障 | &nbsp; |
| &nbsp; | 左后一超声波雷达故障 | &nbsp; |
| &nbsp; | 左后二超声波雷达故障 | &nbsp; |
| &nbsp; | 左后三超声波雷达故障 | &nbsp; |
| &nbsp; | 右后一超声波雷达故障 | &nbsp; |
| &nbsp; | 右后二超声波雷达故障 | &nbsp; |
| &nbsp; | 右后三超声波雷达故障 | &nbsp; |
| &nbsp; | 泊车控制器 （PAS/ADCU）故障 | &nbsp; |
| &nbsp; | 动力系统故障 | &nbsp; |
| &nbsp; | 驾驶员安全带故障标志 位（仅海外车型） | &nbsp; |
| &nbsp; | 制动系统故障 | &nbsp; |
| &nbsp; | EPB故障 | &nbsp; |
| &nbsp; | 横向控制系统故障 | &nbsp; |
| &nbsp; | 车辆模式不满足 | &nbsp; |
| &nbsp; | 关联系统故障 | &nbsp; |
| &nbsp; | ACC\ICC\C-NOA\D2D行车 功能激活 | &nbsp; |

<details><summary>该表原文裁图（p.207 · 表 1） · CSV: [下载](assets/tables/p207_t1.csv)</summary>

![表 1@p.207](assets/pages/p207_t1.png)

</details>

<!-- table ok p.207 t1 bbox=(43.200000286102295, 130.37326388888889, 282.3600158691406, 788.8799438476562) -->

**表格（p.207 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.207](assets/pages/p207_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当  CCP#142 == 0x80 \|\| 86  且
> CCP#774 ==0x04  时，  ASM  子系统发
> 送  PrkgFctFltUID  =  相应的  UID  给  HMI  子

<!-- table degraded p.207 t2 reason=伪表头:只1个非空 llm=n -->

<!-- end p.207 -->

**原文：源 PDF 第 208 页**

<details><summary>展开本页原文截图</summary>

![p.208](assets/pages/p208.png)

</details>

**表格（p.208 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.208](assets/pages/p208_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> ICC:  AsyALatIndcr  ==0x03/0x04
> C-NOA:  AsyALgtSts
> .AsyALgtSts==0x02/0x04/0x05/0x06  或
> AsyCNOACrsSts  ==0x04-0x0E
> D2D:  AsyD2DSts
> ==0x01/0x02/0x03/0x04
> 24446  PEB  、  MAI  、  AEB  、
> PEB  激活  :  PrkgEmgyBrkSysSts  ==0x03
> FCTB  、  RCW  、  RCTB  、
> MAI  激活  :  MAISts  ==0x03
> LCA  、  DOW  、  TSI  、  TLA  主
> FCTB/AEB  激活  :  SftyDecelGroupSafe
> 动安全功能激活
> .AsySftyEnaDecel==0x01:On:
> RCW  激活  RcwmBrkReq
> .RcwmBrkReq==0x01:On
> RCTB  激活  :  RctaBrkReq
> .RctaBrkReq==0x0:YES
> LCA  激活  :  LcmaOn  ==0x02
> DOW  激活：  DoorOpenwarnOn1  ==0x03
> TSI  激活  :  RoadSgnInfoSts  ==0x02 \|\|0x03
> \|\|0x04
> TLA  激活：  TrfcLiSts  ==0x06
> 24447  雨量大于  14.4mm
> RainfallAmnt  != 0x0F && 0x0D >=
> RainfallAmnt  >= 0x10
> 24448  SOS  开启
> CalltypeAndSts
> .ecallstatus=0x01/0x02/0x03/0x04/0x06
> 24450  拖车钩开启
> 全自动：  FullElecTwbrPosn  != 0x01
> 非全自动：  TrlrPrsnt  == 0x01:TrlrPrsnt
> 24451  洗车模式开启
> ScenarioMod  ==0x06 \|\| 0xC
> 软件逻辑判断
> 24343  超声波同频干扰
> 软件逻辑判断
> 24470  点选漂移泊车选项后，  APA
> 进入  Pre Active  状态时，触

<!-- table degraded p.208 t1 reason=伪表头:只1个非空 llm=n -->

<!-- end p.208 -->

##### 651185 v3a8a1 System recoverable fault before handshaking

> **需求 `651185`** · 版本 `v3a8a1` · 起始于 p.209

| 字段 | 值 |
| --- | --- |
| 标题 | System recoverable fault before handshaking |
| Purpose | L2_System recoverable fault before handshaking-10V |
| Verification Method | Analysis AND Test |
| Legacy ID | — |

**原文：源 PDF 第 209 页**

<details><summary>展开本页原文截图</summary>

![p.209](assets/pages/p209.png)

</details>

**表格（p.209 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.209](assets/pages/p209_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 发后轮转向高温  \|\|  轮边电机
> 故障  \|\|  摩擦系数导致无法正
> 常漂移

<!-- table degraded p.209 t1 reason=伪表头:只1个非空 / 空列3/4 llm=n -->

**表格（p.209 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.209](assets/pages/p209_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v3a8a1 change log:
> 1  、删除  24018  光照过弱（＜  5lux  ）
> 2  、更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=
> 相应的  UID  。

<!-- table degraded p.209 t2 reason=伪表头:匹配change\s*log llm=n -->

**表格（p.209 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.209](assets/pages/p209_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当  APA  功能处于  Searching  状态，须实时检测如下所有条件，任一或多个条件满足时，  ASM  子系统须使  APA  状态由
> Searching  跳转到  Quit  ，发送的状态信号发生相应变化。（  注：若有变更，以线下  DWM  表为准。）
> 文言  &  语音  &  音效
> 子场景
> 备注
> UID  号
> 24015  坡度过陡  (  坡度＞  15%  ）
> RoadIncln  .RoadIncln and  RoadIncln
> .RoadInclnQly == 0x02:Qly3_Vld
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> ASM  子系统发送  ADAlertService  .
> ADAlertAlarmInfoInfSts
> .IdtADAlertAlarmInfoInfSts.AlarmID
> =  相应的  UID  ，其余内容以
> Fault DWM  表为准。
> 当低配采用  CAN  通讯（即
> CCP#774 ==0x04  ）  ，  ASM  子系统
> 发送  PrkgFctFltUID  =  相应的  UID  ，其

<!-- table degraded p.209 t3 reason=伪表头:只1个非空 / 宽表可用列1<2 llm=n -->

**表格（p.209 · 表 4）· 复杂表以原文裁图呈现**

![表 4@p.209](assets/pages/p209_t4.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> ASM  子系统发送  ADAlertService  .

<!-- table degraded p.209 t4 reason=伪表头:只1个非空 llm=n -->

<!-- end p.209 -->

**原文：源 PDF 第 210 页**

<details><summary>展开本页原文截图</summary>

![p.210](assets/pages/p210.png)

</details>

**表格（p.210 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.210](assets/pages/p210_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 余内容以  Fault DWM  表为准。
> 24101  存在目标车位后，监测到主
> DrvrSeatSnsrSts  ==0x00 &&
> Fault DWM  表为准。
> 驾无人
> DrvrSeatSts  ==0x01
> 24457  电源模式不在  driving
> VehModMngtGlbSafe1  .UsgModSts
> != 0xD:Driving
> 主驾：  DoorDrvrSts  ==0x01
> 副驾：  DoorPassSts  ==0x01
> 24462  控车前车门打开
> 左后门：  DoorLeReSts  ==0x01
> 右后门：  DoorRiReSts  ==0x01
> 24463  后备盖打开
> TrSts  == 0x01:opend
> 24464  引擎盖打开
> HoodSts  == 0x01:opend
> 24465  补能口盖打开
> 加油盖  TankFlapSts  ==0x1
> 充电盖  ChrgLidDCorAcDcSts  ==0x1
> 24466  安全带未系（仅适用于海外
> BltLockStSafeAtDrvr  .BltLockSt1
> 车型）
> ==0x0:unlocked
> 24467  档位处于  M  档且不支持从  M
> 档切至自动档（适用不能自
> DrvgDirDes  ==
> 动切换自动挡的车辆）
> 0x04:ManModeindcn
> BrkPedlPsd  ==0x00&&  DrvgDirDes
> 24468  满足泊出条件时，车辆开始
> !=0x00&&  LampReqByVehHld
> 运动或处于（未踩刹车且非
> ==0x00&&
> P  档且非  autohold  且非保压
> StandStillMgrStsForHldByBrk  ==0x00
> 静止）状态
> MirrFoldStsAtDrvr  ==0x02&
> 24148  泊入、泊出控车前，后视镜
> MirrFoldStsAtPass  ==0x02
> 被折叠
> BrkPedlPsd  ==0x00&&  DrvgDirDes
> 24473  指尖泊车界面控车前，首次
> !=0x00&&  LampReqByVehHld
> 车辆开始运动或处于（未踩
> ==0x00&&
> 刹车且非  P  档且非  autohold
> StandStillMgrStsForHldByBrk  ==0x00

<!-- table degraded p.210 t1 reason=伪表头:匹配== llm=n -->

<!-- end p.210 -->

##### 651186 v2a9a1 System recoverable fault after handshaking

> **需求 `651186`** · 版本 `v2a9a1` · 起始于 p.211

| 字段 | 值 |
| --- | --- |
| 标题 | System recoverable fault after handshaking |
| Purpose | — |
| Verification Method | — |
| Legacy ID | — |

**原文：源 PDF 第 211 页**

<details><summary>展开本页原文截图</summary>

![p.211](assets/pages/p211.png)

</details>

**表格（p.211 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.211](assets/pages/p211_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 且非保压静止）状态
> BrkPedlPsd  ==0x00&&  DrvgDirDes
> 24339  指尖泊车界面控车前，非首
> !=0x00&&  LampReqByVehHld
> 次车辆开始运动或处于（未
> ==0x00&&
> 踩刹车且非  P  档且非
> StandStillMgrStsForHldByBrk  ==0x00
> autohold  且非保压静止）状
> 态

<!-- table degraded p.211 t1 reason=伪表头:只1个非空 llm=n -->

**表格（p.211 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.211](assets/pages/p211_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v2a9a1 change log:
> 1  ）、  24009  子场景更新：遇到动态障碍物停障后重规划无法成功规划出路线更新为遇到运
> 动的障碍物，停障后重规划无法成功规划出路线，且重规划次数  ≤3  次，且  P  挡和  EPB  已拉起
> 2  ）、删除  24019  光照过弱（＜  5lux  ）、  24030  悬架异常

<!-- table degraded p.211 t2 reason=伪表头:匹配change\s*log llm=n -->

<!-- end p.211 -->

**原文：源 PDF 第 212 页**

<details><summary>展开本页原文截图</summary>

![p.212](assets/pages/p212.png)

</details>

**表格（p.212 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.212](assets/pages/p212_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 3  ）、  24044  子场景更新：（泊入、泊出过程中系统请求展开后视镜失败）  \|\|  （泊入、泊出过
> 程中，用户主动折叠后视镜）更新为
> 1  、环视摄像头部署在后视镜壳上的车型：在泊入机械车位或窄车位的  Active  过程中，且位
> 于最后一步单步轨迹时，  ASM  未发送后视镜折叠请求时，用户手动折叠后视镜
> 2  、环视摄像头部署在后视镜壳上的车型：（泊入非机械车位，且非窄车位时）  \|\|  （泊入机
> 械车位或窄车位，且未处于最后一步轨迹）的  Active  过程中，用户手动折叠后视镜
> 3  、环视摄像头部署在后视镜壳上的车型：在泊出机械车位或窄车位的  Active  过程中，  ASM
> 发送后视镜展开请求后，用户手动折叠
> 4  、环视摄像头部署在后视镜壳上的车型：在泊出非机械车位且非窄车位的  Active  过程中，
> 用户手动折叠后视镜
> 5  、环视摄像头部署在后视镜壳上的车型：在所有车位类型的泊出  Active  过程中，  ASM  发送
> 后视镜展开请求后，  5s  内  ASM  未接收到后视镜展开成功的信号反馈
> 6  、环视摄像头部署在后视镜壳上的车型：在所有车位类型的泊出  Active  过程中，  ASM  发送
> 后视镜展开请求后，用户手动折叠
> 4  ）、  24058  子场景更新：泊车路径中有非动态  VRU  障碍物（轿车、  SUV  、  MPV  、货车、客
> 车）  &  系统判断有碰撞风险更新为泊车路径中有静止的障碍物且系统判断有碰撞风险
> 5  ）、  24149  子场景更新：（泊入、泊出过程中系统请求展开后视镜失败）  \|\|  （泊入、泊出过
> 程中，用户主动展开后视镜）更新为
> 1  、在泊入机械车位或窄车位的  Active  过程中，且位于最后一步单步轨迹时，  ASM  发送后视
> 镜折叠请求后，用户手动展开
> 2  、在泊入机械车位或窄车位的  Active  过程中，且位于最后一步单步轨迹时，  ASM  发送后视
> 镜折叠请求后，  5s  内  ASM  未接收到后视镜折叠成功的信号反馈
> 3  、在泊出机械车位或窄车位的  Active  过程中，  ASM  发送后视镜折叠请求后，  5s  内  ASM  未接
> 收到后视镜折叠成功的信号反馈
> 6  ）、  24889  子场景更新：泊入控车过程中，检测到规划路线上有不可跨越的负向障碍物更
> 新为在泊入  \|\|  泊出  \|\|  指尖泊车的过程中，当  ASM  检测到规划路径上存在不可跨越的负向障碍
> 物时
> 7  ）、更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为
> xxx=  相应的  UID  。

<!-- table degraded p.212 t1 reason=伪表头:只1个非空 / 长度P75=1012 / 格数稀疏2<13.0 llm=n -->

**表格（p.212 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.212](assets/pages/p212_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当  APA  功能处于  Active  状态，须实时检测如下所有条件，任一或多个条件满足时，  ASM  子系统须使  APA  状态由  Active
> 跳转到  Suspend  ，发送的状态信号发生相应变化。（  注：若有变更，以线下  DWM  表为准。）
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> 软件逻辑判断场景
> 24009  遇到运动的障碍物，停障后重规
> DrvgDirDes  ==0x00&  EpbSts
> 划无法成功规划出路线，且重规
> ==0x03
> 划次数  ≤3  次，且  P  挡和  EPB  已拉起
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，  ASM
> 子系统发送  ADAlertService  .
> ADAlertAlarmInfoInfSts
> .IdtADAlertAlarmInfoInfSts.AlarmID=  相

<!-- table degraded p.212 t2 reason=伪表头:只1个非空 / 宽表可用列1<2 llm=n -->

**表格（p.212 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.212](assets/pages/p212_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，  ASM
> 子系统发送  ADAlertService  .

<!-- table degraded p.212 t3 reason=伪表头:只1个非空 llm=n -->

<!-- end p.212 -->

**原文：源 PDF 第 213 页**

<details><summary>展开本页原文截图</summary>

![p.213](assets/pages/p213.png)

</details>

**表格（p.213 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.213](assets/pages/p213_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 应的  UID  ，其余内容以  Fault DWM  表为
> 主驾：  DoorDrvrSts  ==0x01
> 准。
> 副驾：  DoorPassSts  ==0x01
> 24032  车门打开
> 左后门：  DoorLeReSts  ==0x01
> 右后门：  DoorRiReSts  ==0x01
> 24035  后备箱打开
> TrSts  ==0x01
> 24038  补能口盖打开
> 加油盖  TankFlapSts  ==0x1
> 当低配采用  CAN  通讯（即  CCP#774
> 充电盖  ChrgLidDCorAcDcSts
> ==0x04  ）  ，  ASM  子系统发送
> ==0x1
> PrkgFctFltUID  =  相应的  UID  ，其余内容
> 24041  机盖打开
> HoodSts  ==0x01
> 以  Fault DWM  表为准。
> 24044  1  、环视摄像头部署在后视镜壳上
> 的车型：在泊入机械车位或窄车
> 位的  Active  过程中，且位于最后一
> 步单步轨迹时，  ASM  未发送后视
> 镜折叠请求时，用户手动折叠后
> 视镜
> 2  、环视摄像头部署在后视镜壳上
> 的车型：（泊入非机械车位，且
> 非窄车位时）  \|\|  （泊入机械车位或
> 窄车位，且未处于最后一步轨
> 软件逻辑判断
> 迹）的  Active  过程中，用户手动折
> 叠后视镜
> 3  、环视摄像头部署在后视镜壳上
> 的车型：在泊出机械车位或窄车
> 位的  Active  过程中，  ASM  发送后视
> 镜展开请求后，用户手动折叠
> 4  、环视摄像头部署在后视镜壳上
> 的车型：在泊出非机械车位且非
> 窄车位的  Active  过程中，用户手动
> 折叠后视镜
> 5  、环视摄像头部署在后视镜壳上
> 的车型：在所有车位类型的泊出
> Active  过程中，  ASM  发送后视镜展
> 开请求后，  5s  内  ASM  未接收到后
> 视镜展开成功的信号反馈
> 6  、环视摄像头部署在后视镜壳上
> 的车型：在所有车位类型的泊出
> Active  过程中，  ASM  发送后视镜展

<!-- table degraded p.213 t1 reason=伪表头:匹配== / 宽表可用列1<2 llm=n -->

<!-- end p.213 -->

##### 651187 v5a13a1 System unrecoverable fault after handshaking or when handshaking

> **需求 `651187`** · 版本 `v5a13a1` · 起始于 p.214

| 字段 | 值 |
| --- | --- |
| 标题 | System unrecoverable fault after handshaking or when handshaking |
| Purpose | L2_System unrecoverable fault after handshak or when handshaking-10V |
| Verification Method | — |
| Legacy ID | — |

**原文：源 PDF 第 214 页**

<details><summary>展开本页原文截图</summary>

![p.214](assets/pages/p214.png)

</details>

**表格（p.214 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.214](assets/pages/p214_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 开请求后，用户手动折叠
> 24054  加速踏板被干预
> AccrPedlPsd
> .AccrPedlPsd=='1:Yes' &
> AccrPedlPsd
> .AccrPedlPsdSts=='1:Yes'
> 24057  刹停减速到  0
> BrkPedlPsd  .BrkPedlPsd==0x1
> 24058  泊车路径中有静止的障碍物且系
> 统判断有碰撞风险
> 24050  用户未坐在驾驶位
> DrvrSeatSnsrSts  ==0x00 &&
> DrvrSeatSts  ==0x01
> 24149  1  、在泊入机械车位或窄车位的
> Active  过程中，且位于最后一步单
> 步轨迹时，  ASM  发送后视镜折叠
> 请求后，用户手动展开
> 2  、在泊入机械车位或窄车位的
> Active  过程中，且位于最后一步单
> 软件逻辑判断
> 步轨迹时，  ASM  发送后视镜折叠
> 请求后，  5s  内  ASM  未接收到后视
> 镜折叠成功的信号反馈
> 3  、在泊出机械车位或窄车位的
> Active  过程中，  ASM  发送后视镜折
> 叠请求后，  5s  内  ASM  未接收到后
> 视镜折叠成功的信号反馈
> 24889  在泊入  \|\|  泊出  \|\|  指尖泊车的过程
> 中，当  ASM  检测到规划路径上存
> 软件逻辑判断
> 在不可跨越的负向障碍物时

<!-- table degraded p.214 t1 reason=伪表头:只1个非空 llm=n -->

Released]

**表格（p.214 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.214](assets/pages/p214_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v5a13a1 change log:
> 1  、  24010  ：  ADCU  域内故障更新为泊车控制器（  PAS/ADCU  ）故障、删除中控故障和胎压
> 系统故障、新增车辆模式不满足、后转故障、电源模式不满足
> 2  、新增  24016  坡度过陡  (  坡度＞  15%  ）、  24030  悬架异常、  24272  胎压异常
> 3  、子场景更新：  24059  轮子卡住  \|\|  车身无法移动更新为轮子卡住  \|\|  车身无法移动  \|\|  机械车位
> 的泊入最后一步前后轮因斜坡或限位装置阻力卡住无法通过
> 24061  泊入过程中揉库次数超  20  次  \|\|  泊出过程中揉库次数超  8  次更新为泊入过程中揉库次数超
> 20  次  \|\|  泊出过程中揉库次数超  8  次  \|\|  指尖泊车过程中揉库次数超  20  次
> 24111  电动拖车钩打开更新为拖车钩打开
> 4  、删除  24094  洗车模式激活  和  24096  低功耗模式激活（超级续航模式）
> 5  、更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=
> 相应的  UID  。

<!-- table degraded p.214 t2 reason=伪表头:匹配\\\|\\\| / 长度P75=418 / 格数稀疏2<5.0 llm=n -->

<!-- end p.214 -->

**原文：源 PDF 第 215 页**

<details><summary>展开本页原文截图</summary>

![p.215](assets/pages/p215.png)

</details>

APA功能开启，控车后检测出以下任一或多个条件时，功能退出；或握手时检测出以下任一或多个条件
时，握手失败，功能退出。（注：若有变更，以线下DWM表为准。）

| UID号 | &nbsp; | &nbsp; | 子场景 | &nbsp; | &nbsp; | 文言&语音&音效 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 备注 | &nbsp; |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| &nbsp; | &nbsp; | 前环视摄像头故障 | &nbsp; | &nbsp; | 当高配采用以太网通讯（即 CCP#774 ==0x02 \|\| 0x03）， ASM子系统发送 ADAlertService. ADAlertAlarmInfoInfSts .IdtADAlertAlarmInfoInfSts.AlarmID =相应的UID，其余内容以 Fault DWM表为准。 当低配采用CAN通讯（即 CCP#774 ==0x04），ASM子系 统发送 PrkgFctFltUID=相应的UID， 其余内容以Fault DWM表为准。 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | ImgSnsrFrntWrg == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 后环视摄像头故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | ImgSnsrReWrg == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 左环视摄像头故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | ImgSnsrLeWrg == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 右环视摄像头故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | ImgSnsrRiWrg == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 左前一超声波雷达故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | SnsrFltFrntShoSideLe == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 左前二超声波雷达故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | OutdSnsrFltFrntShoLe == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 左前三超声波雷达故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | InsdSnsrFltReShoLe == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 右前一超声波雷达故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | SnsrFltFrntShoSideRi == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 当高配采用以太网通讯（即 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 右前二超声波雷达故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | OutdSnsrFltFrntShoRi == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | CCP#774 ==0x02 | &nbsp; | 0x03） | &nbsp; | ， | &nbsp; | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 右前三超声波雷达故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | InsdSnsrFltReShoLe == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | ASM子系统发送 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 左后一超声波雷达故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | SnsrFltReShoSideLe == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 左后二超声波雷达故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | OutdSnsrFltReShoLe == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 左后三超声波雷达故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | InsdSnsrFltReShoLe == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 右后一超声波雷达故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | SnsrFltReShoSideRi == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 右后二超声波雷达故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | OutdSnsrFltReShoRi == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 右后三超声波雷达故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | InsdSnsrFltReShoRi == 0x01:Fault | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 泊车控制器（PAS/ADCU） 故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 软件逻辑判断 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 动力系统故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | PrkLatLgtFailr != 0x0:Nofailure | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 驾驶员安全带故障标志位 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | BltLockStSafeAtDrvr .BltLockStErrSts==0x1 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 制动系统故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | PrkLatLgtFailr==0x02:Brake Failure | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | EPB故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | EpbSts == 0xF:EpbSts Err _ | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 横向控制系统故障 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | PrkLatLgtFailr==0x01:Steering Failure | &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.215 · 表 1） · CSV: [下载](assets/tables/p215_t1.csv)</summary>

![表 1@p.215](assets/pages/p215_t1.png)

</details>

<!-- table ok p.215 t1 bbox=(43.45333353678385, 205.79994201660156, 542.8800048828125, 784.1998901367188) -->

**表格（p.215 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.215](assets/pages/p215_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> CCP#774 ==0x04  ）  ，  ASM  子系
> 统发送  PrkgFctFltUID  =  相应的  UID  ，

<!-- table degraded p.215 t2 reason=伪表头:匹配== llm=n -->

<!-- end p.215 -->

**原文：源 PDF 第 216 页**

<details><summary>展开本页原文截图</summary>

![p.216](assets/pages/p216.png)

</details>

| &nbsp; | 关联系统故障 | &nbsp; | 软件逻辑判断 |
| --- | --- | --- | --- |
| &nbsp; | 车辆模式不满足 | &nbsp; | VehModMngtGlbSafe1.CarModSts1 !=0x0:Normal |
| &nbsp; | 后转故障 | &nbsp; | PVMCVehCtrlSts1.RWSActrSts != 0x01&&0x02 |
| &nbsp; | 电源模式不满足 | &nbsp; | VehModMngtGlbSafe1.UsgModSts != 0xD:Driving |
| &nbsp; | 坡度过陡(坡度＞15%） | &nbsp; | &nbsp; |
| &nbsp; | 雨量过大(＞14.4mm/h） | &nbsp; | RainfallAmnt != 0x0F && 0x0D >= RainfallAmnt >= 0x10 |
| &nbsp; | 悬架异常 | &nbsp; | SuspFailrSts.SuspFailrSts !=0x0 |
| &nbsp; | 使用SOS电话 | &nbsp; | CalltypeAndSts .ecallstatus=0x01/0x02/0x03/0x04/0x0 |
| &nbsp; | EPB被干预 | &nbsp; | EPB状态从释放（ EpbSts == 0x09:ActrAllReld）跳变到拉起( EpbSts == 0x03:AllAppld) |
| &nbsp; | 挡位被干预 | &nbsp; | GearMov == 0x01/0x03 |
| &nbsp; | 方向盘被干预 | &nbsp; | SteerStsToParkAssi == 0x04 |
| &nbsp; | 轮子卡住\|\|车身无法移动\|\|机 械车位的泊入最后一步前后 轮因斜坡或限位装置阻力卡 住无法通过 | &nbsp; | 软件逻辑判断 |
| &nbsp; | 泊入过程中揉库次数超20次\|\| 泊出过程中揉库次数超8次\|\| 指尖泊车过程中揉库次数超 20次 | &nbsp; | 软件逻辑判断 |
| &nbsp; | 控制横向跟踪误差超出阈值 5cm | &nbsp; | 软件逻辑判断 |
| &nbsp; | 当速度多模式设定为“舒适 （平顺）”时，控车速度高于 4km/h，且车速维持1s）\|\| （当速度多模式设定为“效 率”时，控车速度高于 6km/h，且车速维持1s） | &nbsp; | 平顺模式： PrkgSpdReq==0x01 效率模式： PrkgSpdReq==0x01 |

<details><summary>该表原文裁图（p.216 · 表 1） · CSV: [下载](assets/tables/p216_t1.csv)</summary>

![表 1@p.216](assets/pages/p216_t1.png)

</details>

<!-- table ok p.216 t1 bbox=(44.20000012715658, 130.31993103027344, 542.8800048828125, 793.4400024414062) -->

<!-- end p.216 -->
