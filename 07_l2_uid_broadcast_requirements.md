# L2_UID broadcast requirements

> 文档编号: `6.3.3.10.5.1.2.3.2` · 源 PDF 页: p.281–p.308

L2 UID 广播相关需求。

> **阅读指引**：每页都附有可折叠的 PDF 原文截图，便于与下面的结构化转写逐项比对；需求条目会以独立的字段表呈现。

---

**原文：源 PDF 第 281 页**

<details><summary>展开本页原文截图</summary>

![p.281](assets/pages/p281.png)

</details>

3.1 During the 4s period of the Completed classical Chinese pop-up window, if the AVM status is detected to be
enabled, APA will enter OFF, and the interface entered will be based on UE.
3.2 During the 4s period of the Completed classical Chinese pop-up window, if the ASM subsystem receives the
"Exit" key request sent by the HMI subsystem, if it is in R gear at this time, it will enter the AVM interface; if it is not
in R gear at this time, it will enter the main interface of the vehicle's infotainment system.
3.3 During the 4s period of the Completed classical Chinese pop-up window, if the ASM subsystem receives the
entry key (eg.AVM) for other low-speed parking functions sent by the HMI subsystem, it will enter the interface of
other low-speed parking functions.
3.4 After parking in the Completed classical Chinese pop-up window, return to the main interface of the vehicle's
infotainment system.
3.5 After parking out the Completed classical Chinese pop-up window, return to the main interface of the vehicle's
infotainment system.

 1042318 v1a1  OFF [CS Released]

**表格（p.281 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.281](assets/pages/p281_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v1a1 change log:
> 1  、删除  24268  SR APP  有可泊车位
> 2  、更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=
> 相应的  UID  。

<!-- table degraded p.281 t1 reason=伪表头:匹配change\s*log llm=n -->

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

当APA处于OFF状态时，若满足以下条件，ASM子系统须给HMI子系统发送相应的UID。（注：若有变更，以线

下DWM表为准。）

**表格（p.281 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.281](assets/pages/p281_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> 高配：
> 1  ）满足  VMM  电源模式
> 当高配采用以太网通讯（即
> 2  ）满足  APA  功能开启自检条件
> ADStateService  .  ADSTSFeatureStatus  .
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> 3  ）  ASM  检测到后台搜到可泊车
> ASM  子系统发送  ADAlertService  .
> IdtADState  .FeatureState.
> 位  OR  存在记忆车位
> ADAlertAlarmInfoInfSts
> PrkgActivePush==0x02
> .IdtADAlertAlarmInfoInfSts.AlarmI
> D=  相应的  UID  ，其余内容以
> 低配：
> Fault DWM  表为准。
> PrkgActivePush  ==0x05
> 当低配采用  CAN  通讯（即
> CCP#774 ==0x04  ）  ，  ASM  子系
> 统发送  PrkgFctFltUID  =  相应的

<!-- table degraded p.281 t2 reason=宽表可用列1<2 llm=n -->

**表格（p.281 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.281](assets/pages/p281_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> CCP#774 ==0x04  ）  ，  ASM  子系
> 统发送  PrkgFctFltUID  =  相应的

<!-- table degraded p.281 t3 reason=伪表头:匹配== llm=n -->

<!-- end p.281 -->

**原文：源 PDF 第 282 页**

<details><summary>展开本页原文截图</summary>

![p.282](assets/pages/p282.png)

</details>

**表格（p.282 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.282](assets/pages/p282_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> UID  ，其余内容以  Fault DWM  表为
> 1  ）满足  VMM  电源模式
> 准。
> 2  ）满足  APA  功能开启自检条件
> 高配：
> 3  ）  ASM  检测满足泊出意图
> ADStateService  .  ADSTSFeatureStatus  .
> IdtADState  .FeatureState.
> PrkgActivePush==0x02
> 低配：
> PrkgActivePush  ==0x06

<!-- table degraded p.282 t1 reason=伪表头:匹配== / 格数稀疏4<6.6 llm=n -->

1042319 v1a1  OFF to Failure [CS Released]

**表格（p.282 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.282](assets/pages/p282_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v1a1 change log:
> 1  、  24026  电动拖车钩开启更新为拖车钩开启、  24083ADCU  域内故障更新为泊车控制器
> （  PAS/ADCU  ）故障
> 2  、删除  24084  中控故障和胎压系统故障
> 3  、新增  24110  悬架高度调节中、  24273  胎压异常
> 4  、更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=
> 相应的  UID  。

<!-- table degraded p.282 t2 reason=伪表头:匹配change\s*log / 格数稀疏2<2.8 llm=n -->

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

当APA满足由OFF状态跳转到Failure状态，ASM子系统须给HMI子系统发送相应的UID。（注：若有变更，以线

下DWM表为准。）

**表格（p.282 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.282](assets/pages/p282_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> 24012  车速满足（  D  挡  &V  ＞  30  ）  \|\|
> D  挡  :  VehSpdLgt  .VehSpdLgtQf=0x03&
> （  R  挡  &V  ＞  11  ）时，用户激
> VehSpdLgt  .VehSpdLgtA  ＞  30km/h
> 活  APA  功能
> R  挡  :  VehSpdLgt  .VehSpdLgtQf=0x03&
> VehSpdLgt  .VehSpdLgtA  ＞  11km/h
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> ASM  子系统发送  ADAlertService  .
> ADAlertAlarmInfoInfSts

<!-- table degraded p.282 t3 reason=格数稀疏8<11.0 llm=n -->

**表格（p.282 · 表 4）· 复杂表以原文裁图呈现**

![表 4@p.282](assets/pages/p282_t4.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> ASM  子系统发送  ADAlertService  .

<!-- table degraded p.282 t4 reason=伪表头:只1个非空 llm=n -->

<!-- end p.282 -->

**原文：源 PDF 第 283 页**

<details><summary>展开本页原文截图</summary>

![p.283](assets/pages/p283.png)

</details>

**表格（p.283 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.283](assets/pages/p283_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> .IdtADAlertAlarmInfoInfSts.AlarmID
> 24014  坡度过陡  (  坡度＞  15%  ）
> RoadIncln  .RoadIncln and  RoadIncln
> =  相应的  UID  ，其余内容以
> .RoadInclnQly == 0x02:Qly2_Vld
> Fault DWM  表为准。
> 24020  雨量过大  (  ＞  14.4mm/h  ）
> RainfallAmnt  != 0x0F && 0x0D >=
> RainfallAmnt  >= 0x08
> 24025  洗车模式激活
> ScenarioMod  ==0x06 \|\| 0xC
> 24026  拖车钩开启
> 全自动：  FullElecTwbrPosn  != 0x01
> 非全自动：  TrlrPrsnt  ==0x01:TrlrPrsnt
> 当低配采用  CAN  通讯（即
> CCP#774 ==0x04  ）  ，  ASM  子系统
> 24027  低功耗模式激活
> HmiSupEndMod  ==0x01 &&
> 发送  PrkgFctFltUID  =  相应的  UID  ，其
> （超级续航模式）
> ADCUMaxEvMod  ==0x01
> 余内容以  Fault DWM  表为准。
> 24028  悬架异常
> SuspFailrSts  .SuspFailrSts !=0x0
> 24048  使用  SOS  电话
> CalltypeAndSts  .ecallstatus=
> 0x01/0x02/0x03/0x04/0x06
> 24076  前部超声波雷达有脏污遮挡
> ObjOnIfOfSnsr  =0x1
> 24077  后部超声波雷达有脏污遮挡
> ObjOnIfOfSnsr  =0x2
> 前环视摄像头故障
> ImgSnsrFrntWrg  == 0x01:Fault
> 后环视摄像头故障
> ImgSnsrReWrg  == 0x01:Fault
> 左环视摄像头故障
> ImgSnsrLeWrg  == 0x01:Fault
> 右环视摄像头故障
> ImgSnsrRiWrg  == 0x01:Fault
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
> OutdSnsrFltReShoRi  == 0x01:Fault

<!-- table degraded p.283 t1 reason=伪表头:匹配== llm=n -->

<!-- end p.283 -->

**原文：源 PDF 第 284 页**

<details><summary>展开本页原文截图</summary>

![p.284](assets/pages/p284.png)

</details>

**表格（p.284 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.284](assets/pages/p284_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 右后三超声波雷达故障
> InsdSnsrFltReShoRi  == 0x01:Fault
> 软件逻辑判断
> 24083  泊车控制器（  PAS/ADCU  ）
> 故障
> 动力系统故障
> PrkLatLgtFailr  != 0x0:Nofailure
> 驾驶员安全带故障
> 标志位
> BltLockStSafeAtDrvr
> .BltLockStErrSts==0x1
> 制动系统故障
> PrkLatLgtFailr  ==0x02:Brake Failure
> EPB  故障
> EpbSts == 0xF:EpbSts_Err
> 横向控制系统故障
> PrkLatLgtFailr  ==0x01:Steering Failure
> 关联系统故障
> 软件逻辑判断
> ACC:  AsyALgtSts
> .AsyALgtSts==0x02/0x04/0x05/0x06
> ACC\ICC\C-NOA\D2D
> ICC:  AsyALatIndcr  ==0x03/0x04
> 行车功能激活
> C-NOA:  AsyALgtSts
> .AsyALgtSts==0x02/0x04/0x05/0x06  或
> AsyCNOACrsSts  ==0x04-0x0E
> D2D:  AsyD2DSts
> ==0x01/0x02/0x03/0x04
> 24110  悬架高度调节中
> SuspFailrSts  .SuspFailrSts ==0x05 \|\|
> 0x06
> PEB  激活  :  PrkgEmgyBrkSysSts  ==0x03
> MAI  激活  :  MAISts  ==0x03
> FCTB/AEB  激活  :  SftyDecelGroupSafe
> .AsySftyEnaDecel==0x01:On
> PEB  、  MAI  、  AEB  、  FCTB  、
> RCW  激活  :  RcwmBrkReq
> RCW  、  RCTB  、  LCA  、
> .RcwmBrkReq==0x01:On
> DOW  、  TSI  、  TLA  主动安全
> RCTB  激活  :  RctaBrkReq
> 功能激活时，尝试激活  APA
> .RctaBrkReq==0x0:YES
> 功能
> LCA  激活  :  LcmaOn  ==0x02

<!-- table degraded p.284 t1 reason=伪表头:匹配== llm=n -->

<!-- end p.284 -->

**原文：源 PDF 第 285 页**

<details><summary>展开本页原文截图</summary>

![p.285](assets/pages/p285.png)

</details>

**表格（p.285 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.285](assets/pages/p285_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> DOW  激活  :  DoorOpenwarnOn1  ==0x03
> TSI  激活  :  RoadSgnInfoSts  ==0x02 \|\|0x03
> \|\|0x04
> TLA  激活  :  TrfcLiSts  ==0x06
> 24150  系统检测到  ESC  处于
> EscSt  ==0X03 \|\| 0X04
> 非标准状态
> 24273  胎压异常
> LeFrntTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> LeReTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> RiFrntTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> RiReTireMsg  .PWarnFlg==0x1\|\|
> 0x2

<!-- table degraded p.285 t1 reason=伪表头:只1个非空 llm=n -->

1042320 v1a1  Seaching [CS Released]

**表格（p.285 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.285](assets/pages/p285_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v1a1 change log:
> 1  、更新  24333  、  24002  、  24334  、  24335  、  24004  、  24006  子场景
> 2  、  UID 24335  更新为  24890  并更新子场景
> 3  、更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=
> 相应的  UID  。

<!-- table degraded p.285 t2 reason=伪表头:匹配change\s*log llm=n -->

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

当APA处于Searching状态时，若满足以下条件，ASM子系统须给HMI子系统发送相应的UID。（注：若有变更，

以线下DWM表为准。）

**表格（p.285 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.285](assets/pages/p285_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 文言  &  语音  &  音效
> 子场景
> 备注
> UID  号
> D  挡  :  DrvgDirDes  ==0x03&&
> 24333  用户首次进入泊入搜车位状态，
> 车速满足（  D  挡  &0≤V≤25  ）  \|\|  （非
> VehSpdLgt  .VehSpdLgtQf=0x03
> D  挡  &0≤V≤8  ），且未搜到可泊车
> &0≤  VehSpdLgt  .VehSpdLgtA≤30km/h
> 位
> R  挡  :  DrvgDirDes  ==0x01&&
> VehSpdLgt  .VehSpdLgtQf=0x03

<!-- table degraded p.285 t3 reason=极扁平2行×11列 llm=n -->

<!-- end p.285 -->

**原文：源 PDF 第 286 页**

<details><summary>展开本页原文截图</summary>

![p.286](assets/pages/p286.png)

</details>

**表格（p.286 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.286](assets/pages/p286_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> &0≤  VehSpdLgt  .VehSpdLgtA≤8km/h
> 用户非首次进入泊入搜车位状
> D  挡  :  DrvgDirDes  ==0x03&&
> 态，车速满足（  D  挡  &0≤V≤25  ）  \|\|
> VehSpdLgt  .VehSpdLgtQf=0x03
> （非  D  挡  &0≤V≤8  ）  \|\|  速度超过  D
> &0≤  VehSpdLgt  .VehSpdLgtA≤25km/h
> 档  25km/h  后再次减到  20km/h  以
> R  挡  :  DrvgDirDes  ==0x01&&
> 下  \|\|  速度超过  R  档  8km/h  后再次减
> VehSpdLgt  .VehSpdLgtQf=0x03
> 到  5km/h  以下，且未搜到可泊车
> &0≤  VehSpdLgt  .VehSpdLgtA≤8km/h
> 位
> 当高配采用以太网通讯（即
> D  挡  :  DrvgDirDes  ==0x03&&
> 24002  车速满足（  D  挡  25≤V≤30  且车速
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> 未降至  20km/h  以下）  \|\|  （  R  挡
> VehSpdLgt  .VehSpdLgtQf=0x03
> ASM  子系统发送  ADAlertService  .
> 8≤V≤11  ，且车速未降至  5km/h  以
> &25≤  VehSpdLgt
> ADAlertAlarmInfoInfSts
> .IdtADAlertAlarmInfoInfSts.Alarm
> 下）
> .VehSpdLgtA≤30km/h
> ID=  相应的  UID  ，其余内容以
> R  挡  :  DrvgDirDes  ==0x01&&
> Fault DWM  表为准。
> VehSpdLgt  .VehSpdLgtQf=0x03
> &8≤  VehSpdLgt  .VehSpdLgtA≤11km/h
> VehMtnSt  !=0x01 \|\| 0x02 \|\| 0x03
> 24334  进入泊入后，首次找到可泊车
> \|\|
> 位，且【车辆非静止  \|\|  （车辆
> VehMtnSt  ==0x01 \|\| 0x02 \|\| 0x03&&
> 静止  &  非  P  挡  &  非  Autohold&  非
> DrvgDirDes  !=0x00&&
> 踩刹车  &  非保压）】
> LampReqByVehHld  ==0x00&&
> 当低配采用  CAN  通讯（即
> BrkPedlPsd  ==0x00&&
> CCP#774 ==0x04  ）  ，  ASM  子
> StandStillMgrStsForHldByBrk  ==0x00
> 系统发送  PrkgFctFltUID  =  相应的
> VehMtnSt  !=0x01 \|\| 0x02 \|\| 0x03
> 24335  进入泊入后，非首次找到可泊
> UID  ，其余内容以  Fault DWM  表
> \|\|
> 车位，且【车辆非静止  \|\|  （车
> 为准。
> VehMtnSt  ==0x01 \|\| 0x02 \|\| 0x03&&
> 辆静止  &  非  P  挡  &  非  Autohold&
> DrvgDirDes  !=0x00&&
> 非踩刹车  &  非保压）】
> LampReqByVehHld  ==0x00&&
> BrkPedlPsd  ==0x00&&
> StandStillMgrStsForHldByBrk  ==0x00

<!-- table degraded p.286 t1 reason=伪表头:匹配== / 格数稀疏20<25.8 llm=n -->

**表格（p.286 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.286](assets/pages/p286_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> ASM  子系统发送  ADAlertService  .

<!-- table degraded p.286 t2 reason=伪表头:只1个非空 llm=n -->

**表格（p.286 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.286](assets/pages/p286_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> CCP#774 ==0x04  ）  ，  ASM  子
> 系统发送  PrkgFctFltUID  =  相应的

<!-- table degraded p.286 t3 reason=伪表头:匹配== llm=n -->

<!-- end p.286 -->

**原文：源 PDF 第 287 页**

<details><summary>展开本页原文截图</summary>

![p.287](assets/pages/p287.png)

</details>

**表格（p.287 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.287](assets/pages/p287_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 24004  在泊入场景中找到可泊车位  &  路
> 径规划成功  &  车辆静止  &  （满足  P
> VehMtnSt  ==0x01 \|\| 0x02 \|\| 0x03&&
> 挡  \|\|Autohold\|\|  踩刹车  \|\|  保压）（适
> DrvgDirDes  ==0x00&&
> 用于无车头车尾切换的车型）
> LampReqByVehHld  ==0x01&&
> BrkPedlPsd  ==0x01&&
> StandStillMgrStsForHldByBrk  ==0x03
> VehMtnSt  ==0x01 \|\| 0x02 \|\| 0x03&&
> 24006  泊入场景中，车辆静止  &  （满足  P
> 挡  \|\|Autohold\|\|  踩刹车  \|\|  保压）  &  目
> DrvgDirDes  ==0x00&&
> 标车位为小车位  &  路径规划成功
> LampReqByVehHld  ==0x01&&
> BrkPedlPsd  ==0x01&&
> StandStillMgrStsForHldByBrk  ==0x03
> 软件逻辑判断
> 24097  推荐车位或用户选择车位不可
> 泊
> 软件逻辑判断
> 24099  目标车位的路径规划成功，且
> 为车尾泊入  (  适用于有车头车
> 尾切换的车型  )
> 软件逻辑判断
> 24100  目标车位的路径规划成功，且
> 为车头泊入  (  适用于有车头车
> 尾切换的车型  )
> 软件逻辑判断
> 24104  指尖泊车逻辑中，对车位在路
> 径规划中
> 软件逻辑判断
> 24105  指尖泊车逻辑中，检测到车位
> 不可泊
> 软件逻辑判断
> 24106  指尖泊车逻辑中，检测到车位
> 可泊
> VehMtnSt  ==0x01 \|\| 0x02 \|\| 0x03&&
> 24454  在指尖泊车中，车辆保持静止
> DrvgDirDes  ==0x00&&
> &  （  P  挡  \|\|Autohold\|\|  踩刹车  \|\|  保
> LampReqByVehHld  ==0x01&&
> 压）

<!-- table degraded p.287 t1 reason=伪表头:匹配== llm=n -->

<!-- end p.287 -->

**原文：源 PDF 第 288 页**

<details><summary>展开本页原文截图</summary>

![p.288](assets/pages/p288.png)

</details>

**表格（p.288 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.288](assets/pages/p288_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> BrkPedlPsd  ==0x01&&
> StandStillMgrStsForHldByBrk  ==0x03
> 24118  车辆保持静止  &  （  P  挡  \|\|
> VehMtnSt  ==0x01 \|\| 0x02 \|\| 0x03&&
> Autohold\|\|  踩刹车  \|\|  保压），用
> DrvgDirDes  ==0x00&&
> 户点击不可选车位（仅适用于
> LampReqByVehHld  ==0x01&&
> 未配置车头车尾切换的车型）
> BrkPedlPsd  ==0x01&&
> StandStillMgrStsForHldByBrk  ==0x03
> VehMtnSt  ==0x01 \|\| 0x02 \|\| 0x03&&
> 24300  车辆保持静止  &  （  P  挡  \|\|
> DrvgDirDes  ==0x00&&
> Autohold\|\|  踩刹车  \|\|  保压），用
> LampReqByVehHld  ==0x01&&
> 户点击不可选车位（当前选择
> BrkPedlPsd  ==0x01&&
> 了车头泊入方向）
> StandStillMgrStsForHldByBrk  ==0x03
> VehMtnSt  ==0x01 \|\| 0x02 \|\| 0x03&&
> 24301  车辆保持静止  &  （  P  挡  \|\|
> DrvgDirDes  ==0x00&&
> Autohold\|\|  踩刹车  \|\|  保压），用
> LampReqByVehHld  ==0x01&&
> 户点击不可选车位（当前选择
> BrkPedlPsd  ==0x01&&
> 了车尾泊入方向）
> StandStillMgrStsForHldByBrk  ==0x03
> 软件逻辑判断
> 24139  泊出功能就绪，有可用的泊出
> 方向（适用于国内车型）
> 软件逻辑判断
> 24455  已有目标的泊出方向，且用户
> 未踩住刹车，且未点击开始泊
> 车（适用于海外车型）
> 软件逻辑判断
> 24145  在泊出逻辑中，无可用泊出方
> 向
> 软件逻辑判断
> 24459  车辆处于运动状态，用户点击
> 车位
> 24460  车辆处于  非  P  档  且  非

<!-- table degraded p.288 t1 reason=伪表头:只1个非空 llm=n -->

<!-- end p.288 -->

**原文：源 PDF 第 289 页**

<details><summary>展开本页原文截图</summary>

![p.289](assets/pages/p289.png)

</details>

**表格（p.289 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.289](assets/pages/p289_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> DrvgDirDes  !=0x00&&
> autohold  状态  且  未踩刹车  且
> LampReqByVehHld  ==0x00&&
> 未保压  的静止状态时，用户
> BrkPedlPsd  ==0x00&&
> 点击车位
> StandStillMgrStsForHldByBrk  ==0x00
> 24461  泊入逻辑中，对目标车位进行
> 路径规划中，且规划时间为
> 500ms  至得到路径规划结果期
> 软件逻辑判断
> 间
> 软件逻辑判断
> 24474  若附近有障碍物，点击障碍物
> 侧的智慧偏移方向后
> 软件逻辑判断
> 24266  目标车位为机械车位
> 24888  用户选择车位后，仅以当前选
> 择的车头  /  车尾泊入方式与推
> 荐泊入方向一致且对应方向有
> 负向障碍物
> 软件逻辑判断
> 软件逻辑判断
> 24269  触发越线偏移
> 软件逻辑判断
> 24277  融合车位场景下越线偏移

<!-- table degraded p.289 t1 reason=伪表头:匹配== llm=n -->

1042321 v1a1  Seaching to Quit [CS Released]

**表格（p.289 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.289](assets/pages/p289_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v1a1 change log:
> 1  、删除  24018  光照过弱（＜  5lux  ）
> 2  、子场景更新：  24457  电源模式不在  driving  更新为电源模式不满足、  24467  增加泊入或指
> 尖泊车逻辑中、  24148  泊入、泊出控车前，后视镜被折叠更新为泊入控车前，用户手动折叠
> 后视镜
> 3  、更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=
> 相应的  UID  。

<!-- table degraded p.289 t2 reason=伪表头:匹配change\s*log / 格数稀疏2<2.8 llm=n -->

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

当APA满足由Searching状态跳转到Quit状态，ASM子系统须给HMI子系统发送相应的UID。（注：若有变更，以

线下DWM表为准。）

<!-- end p.289 -->

**原文：源 PDF 第 290 页**

<details><summary>展开本页原文截图</summary>

![p.290](assets/pages/p290.png)

</details>

| UID号 | &nbsp; | &nbsp; | 子场景 | &nbsp; | &nbsp; | &nbsp; | 文言&语音&音效 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 备注 | &nbsp; |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| &nbsp; | &nbsp; | 坡度过陡(坡度＞15%） | &nbsp; | &nbsp; | 当高配采用以太网通讯（即 CCP#774 ==0x02 \|\| 0x03）， ASM子系统发送 ADAlertService. ADAlertAlarmInfoInfSts .IdtADAlertAlarmInfoInfSts.AlarmID =相应的UID，其余内容以 Fault DWM表为准。 当低配采用CAN通讯（即 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | RoadIncln.RoadIncln and RoadIncln .RoadInclnQly == 0x02:Qly3 Vld _ | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 存在目标车位后，监测到主 驾无人 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | DrvrSeatSnsrSts==0x00 && DrvrSeatSts==0x01 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 电源模式不满足 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | VehModMngtGlbSafe1.UsgModSts != 0xD:Driving | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 控车前车门打开 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 主驾： DoorDrvrSts==0x01 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 副驾： DoorPassSts==0x01 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 左后门： DoorLeReSts==0x01 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 右后门： DoorRiReSts==0x01 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 后备盖打开 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | TrSts == 0x01:opend | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 引擎盖打开 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | HoodSts == 0x01:opend | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 补能口盖打开 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 加油盖( TankFlapSts==0x1) | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 充电盖( ChrgLidDCorAcDcSts==0x1) | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | CCP#774 ==0x04） | &nbsp; | &nbsp; | &nbsp; | ，ASM子系统 | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 安全带未系（仅适用于海外 车型） | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | BltLockStSafeAtDrvr.BltLockSt1 ==0x0:unlocked | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 发送 | PrkgFctFltUID | &nbsp; | = | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 泊入或指尖泊车逻辑中，档位 处于M档且不支持从M档切至 自动挡（当搜到车位且车辆踩 刹车静止时检测） | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | DrvgDirDes == 0x04:ManModeindcn | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 满足泊出条件时，车辆开始 运动或处于（未踩刹车且非 P档且非autohold且非保压 静止）状态 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | BrkPedlPsd==0x00&& DrvgDirDes！ =0x00&& LampReqByVehHld ==0x00&& StandStillMgrStsForHldByBrk==0x00 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 泊入控车前，用户手动折叠后 视镜 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | MirrFoldStsAtDrvr==0x02& MirrFoldStsAtPass==0x02 | &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.290 · 表 1） · CSV: [下载](assets/tables/p290_t1.csv)</summary>

![表 1@p.290](assets/pages/p290_t1.png)

</details>

<!-- table ok p.290 t1 bbox=(44.26736851742393, 130.55992889404297, 544.3200073242188, 779.2799682617188) -->

**表格（p.290 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.290](assets/pages/p290_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> ASM  子系统发送  ADAlertService  .

<!-- table degraded p.290 t2 reason=伪表头:只1个非空 llm=n -->

<!-- end p.290 -->

**原文：源 PDF 第 291 页**

<details><summary>展开本页原文截图</summary>

![p.291](assets/pages/p291.png)

</details>

**表格（p.291 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.291](assets/pages/p291_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 24473  指尖泊车界面控车前，首次
> BrkPedlPsd  ==0x00&&  DrvgDirDes  ！
> 车辆开始运动或处于（未踩
> =0x00&&  LampReqByVehHld
> 刹车且非  P  档且非  autohold
> ==0x00&&
> StandStillMgrStsForHldByBrk  ==0x00
> 且非保压静止）状态
> 24339  指尖泊车界面控车前，非首
> BrkPedlPsd  ==0x00&&  DrvgDirDes  ！
> 次车辆开始运动或处于（未
> =0x00&&  LampReqByVehHld
> 踩刹车且非  P  档且非
> ==0x00&&
> StandStillMgrStsForHldByBrk  ==0x00
> autohold  且非保压静止）状
> 态

<!-- table degraded p.291 t1 reason=伪表头:匹配== / 格数稀疏8<9.0 llm=n -->

1042323 v1a1  Seaching to Failure [CS Released]

**表格（p.291 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.291](assets/pages/p291_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v1a1 change log:
> 1  、  24010  更新：  ADCU  域内故障更新为泊车控制器（  PAS/ADCU  ）故障、删除中控故障和
> 胎压系统故障、新增车辆模式不满足
> 2  、删除  24016  坡度过陡  (  坡度＞  15%  ）
> 3  、新增  24046  使用  SOS  电话、  24272  胎压异常
> 4  、  24111  电动拖车钩打开更新为拖车钩打开
> 5  、更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=
> 相应的  UID  。

<!-- table degraded p.291 t2 reason=伪表头:匹配change\s*log / 格数稀疏2<3.2 llm=n -->

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

当APA满足由Seaching状态跳转到Failure状态，ASM子系统须给HMI子系统发送相应的UID。（注：若有变更，以

线下DWM表为准。）

**表格（p.291 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.291](assets/pages/p291_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> ImgSnsrFrntWrg  == 0x01:Fault
> 前环视摄像头故障
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，  ASM
> 子系统发送  ADAlertService  .
> ADAlertAlarmInfoInfSts
> .IdtADAlertAlarmInfoInfSts.AlarmID=
> 相应的  UID  ，其余内容以  Fault DWM
> 表为准。

<!-- table degraded p.291 t3 reason=宽表可用列1<2 llm=n -->

<!-- end p.291 -->

**原文：源 PDF 第 292 页**

<details><summary>展开本页原文截图</summary>

![p.292](assets/pages/p292.png)

</details>

**表格（p.292 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.292](assets/pages/p292_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> ImgSnsrReWrg  == 0x01:Fault
> 后环视摄像头故障
> ImgSnsrLeWrg  == 0x01:Fault
> 左环视摄像头故障
> ImgSnsrRiWrg  == 0x01:Fault
> 右环视摄像头故障
> SnsrFltFrntShoSideLe  ==0x01:Fault
> 左前一超声波雷达故障
> OutdSnsrFltFrntShoLe  ==0x01:Fault
> 左前二超声波雷达故障
> InsdSnsrFltFrntShoLe  == 0x01:Fault
> 左前三超声波雷达故障
> SnsrFltFrntShoSideRi  == 0x01:Fault
> 右前一超声波雷达故障
> OutdSnsrFltFrntShoRi  == 0x01:Fault
> 右前二超声波雷达故障
> InsdSnsrFltFrntShoRi  == 0x01:Fault
> 右前三超声波雷达故障
> SnsrFltReShoSideLe  == 0x01:Fault
> 左后一超声波雷达故障
> 当低配采用  CAN  通讯（即  CCP#774
> OutdSnsrFltReShoLe  == 0x01:Fault
> 左后二超声波雷达故障
> ==0x04  ）  ，  ASM  子系统发送
> InsdSnsrFltReShoLe  == 0x01:Fault
> 左后三超声波雷达故障
> PrkgFctFltUID  =  相应的  UID  ，其余内
> SnsrFltReShoSideRi  == 0x01:Fault
> 右后一超声波雷达故障
> 容以  Fault DWM  表为准。
> OutdSnsrFltReShoRi  == 0x01:Fault
> 右后二超声波雷达故障
> InsdSnsrFltReShoRi  == 0x01:Fault
> 右后三超声波雷达故障
> 软件逻辑判断
> 泊车控制器（  PAS/ADCU  ）
> 故障
> PrkLatLgtFailr  != 0x0:Nofailure
> 动力系统故障
> BltLockStSafeAtDrvr
> 驾驶员安全带故障标志
> .BltLockStErrSts==0x1
> 位  （仅适用于海外车
> 型）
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
> D  挡  :  VehSpdLgt  .VehSpdLgtQf=0x03&
> （  R  挡  &V  ＞  11  ）
> VehSpdLgt  .VehSpdLgtA  ＞  30km/h

<!-- table degraded p.292 t1 reason=伪表头:匹配== llm=n -->

<!-- end p.292 -->

**原文：源 PDF 第 293 页**

<details><summary>展开本页原文截图</summary>

![p.293](assets/pages/p293.png)

</details>

**表格（p.293 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.293](assets/pages/p293_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> R  挡  :  VehSpdLgt  .VehSpdLgtQf=0x03&
> VehSpdLgt  .VehSpdLgtA  ＞  11km/h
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

<!-- table degraded p.293 t1 reason=伪表头:只1个非空 llm=n -->

1068374 v1  Quit to Failure [CS Released]

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

当APA满足由Quit状态跳转到Failure状态，ASM子系统须给HMI子系统发送相应的UID。（注：若有变更，以线下

DWM表为准。）

**表格（p.293 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.293](assets/pages/p293_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> ImgSnsrFrntWrg  == 0x01:Fault
> 前环视摄像头故障

<!-- table degraded p.293 t2 reason=极扁平2行×11列 llm=n -->

<!-- end p.293 -->

**原文：源 PDF 第 294 页**

<details><summary>展开本页原文截图</summary>

![p.294](assets/pages/p294.png)

</details>

**表格（p.294 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.294](assets/pages/p294_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> ImgSnsrReWrg  == 0x01:Fault
> 后环视摄像头故障
> ImgSnsrLeWrg  == 0x01:Fault
> 左环视摄像头故障
> ImgSnsrRiWrg  == 0x01:Fault
> 右环视摄像头故障
> SnsrFltFrntShoSideLe  ==0x01:Fault
> 左前一超声波雷达故障
> 当  CCP#142 == 0x80 \|\| 86  且
> OutdSnsrFltFrntShoLe  ==0x01:Fault
> 左前二超声波雷达故障
> CCP#774 ==0x02 \|\| 0x03  时，  ASM
> InsdSnsrFltFrntShoLe  == 0x01:Fault
> 左前三超声波雷达故障
> 子系统发送  ADAlertService  .
> SnsrFltFrntShoSideRi  == 0x01:Fault
> 右前一超声波雷达故障
> ADAlertAlarmInfoInfSts
> OutdSnsrFltFrntShoRi  == 0x01:Fault
> 右前二超声波雷达故障
> .IdtADAlertAlarmInfoInfSts.AlarmI
> InsdSnsrFltFrntShoRi  == 0x01:Fault
> 右前三超声波雷达故障
> D=  相应的  UID  ，其余内容以
> SnsrFltReShoSideLe  == 0x01:Fault
> 左后一超声波雷达故障
> Fault DWM  表为准。
> OutdSnsrFltReShoLe  == 0x01:Fault
> 左后二超声波雷达故障
> InsdSnsrFltReShoLe  == 0x01:Fault
> 左后三超声波雷达故障
> SnsrFltReShoSideRi  == 0x01:Fault
> 右后一超声波雷达故障
> OutdSnsrFltReShoRi  == 0x01:Fault
> 右后二超声波雷达故障
> InsdSnsrFltReShoRi  == 0x01:Fault
> 右后三超声波雷达故障
> 当  CCP#142 == 0x80 \|\| 86  且
> 软件逻辑判断
> 泊车控制器
> CCP#774 ==0x04  时，  ASM  子系统
> （PAS/ADCU）故障
> 发送  PrkgFctFltUID  =  相应的  UID  ，
> PrkLatLgtFailr  != 0x0:Nofailure
> 动力系统故障
> 其余内容以  Fault DWM  表为准。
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

<!-- table degraded p.294 t1 reason=伪表头:匹配== llm=n -->

<!-- end p.294 -->

**原文：源 PDF 第 295 页**

<details><summary>展开本页原文截图</summary>

![p.295](assets/pages/p295.png)

</details>

**表格（p.295 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.295](assets/pages/p295_t1.png)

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
> LeFrntTireMsg  .PWarnFlg==0x1 \|\| 0x2  \|\|
> LeReTireMsg  .PWarnFlg==0x1 \|\| 0x2  \|\|
> RiFrntTireMsg  .PWarnFlg==0x1 \|\| 0x2  \|\|
> RiReTireMsg  .PWarnFlg==0x1 \|\| 0x2

<!-- table degraded p.295 t1 reason=伪表头:只1个非空 llm=n -->

1042324 v1a1  Pre Active to Failure [CS Released]

**表格（p.295 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.295](assets/pages/p295_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v1a1 change log:
> 1  、  24010  更新：  ADCU  域内故障更新为泊车控制器（  PAS/ADCU  ）故障、删除中控故障和
> 胎压系统故障、新增车辆模式不满足
> 2  、  24111  电动拖车钩打开更新为拖车钩打开
> 3  、  24770  子场景变更
> 4  、更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=
> 相应的  UID  。

<!-- table degraded p.295 t2 reason=伪表头:匹配change\s*log / 格数稀疏2<2.8 llm=n -->

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

当APA满足由Pre Active状态跳转到Failure状态，ASM子系统须给HMI子系统发送相应的UID。（注：若有变更，

以线下DWM表为准。）

**表格（p.295 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.295](assets/pages/p295_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> ImgSnsrFrntWrg  == 0x01:Fault
> 前环视摄像头故障

<!-- table degraded p.295 t3 reason=极扁平2行×11列 llm=n -->

<!-- end p.295 -->

**原文：源 PDF 第 296 页**

<details><summary>展开本页原文截图</summary>

![p.296](assets/pages/p296.png)

</details>

**表格（p.296 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.296](assets/pages/p296_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> ImgSnsrReWrg  == 0x01:Fault
> 后环视摄像头故障
> ImgSnsrLeWrg  == 0x01:Fault
> 左环视摄像头故障
> 当高配采用以太网通讯（即
> ImgSnsrRiWrg  == 0x01:Fault
> 右环视摄像头故障
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> SnsrFltFrntShoSideLe  ==0x01:Fault
> 左前一超声波雷达故障
> ASM  子系统发送  ADAlertService  .
> OutdSnsrFltFrntShoLe  ==0x01:Fault
> 左前二超声波雷达故障
> ADAlertAlarmInfoInfSts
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
> SnsrFltReShoSideRi  == 0x01:Fault
> 右后一超声波雷达故障
> OutdSnsrFltReShoRi  == 0x01:Fault
> 右后二超声波雷达故障
> InsdSnsrFltReShoRi  == 0x01:Fault
> 右后三超声波雷达故障
> 泊车控制器
> 软件逻辑判断
> （  PAS/ADCU  ）故障
> PrkLatLgtFailr  != 0x0:Nofailure
> 动力系统故障
> BltLockStSafeAtDrvr
> 驾驶员安全带故障标志
> .BltLockStErrSts==0x1
> 位  （仅海外车型）
> PrkLatLgtFailr  ==0x02:Brake Failure
> 制动系统故障
> EpbSts  == 0xF:EpbSts_Err
> EPB故障
> PrkLatLgtFailr  ==0x01:Steering Failure
> 横向控制系统故障
> 当低配采用  CAN  通讯（即
> 车辆模式不满足
> VehModMngtGlbSafe1  .CarModSts1
> CCP#774 ==0x04  ）  ，  ASM  子系统
> !=0x0:Normal
> 软件逻辑判断
> 关联系统故障
> 发送  PrkgFctFltUID  =  相应的  UID  ，其
> 余内容以  Fault DWM  表为准。
> ACC:  AsyALgtSts
> .AsyALgtSts==0x02/0x04/0x05/0x0

<!-- table degraded p.296 t1 reason=伪表头:匹配== llm=n -->

<!-- end p.296 -->

**原文：源 PDF 第 297 页**

<details><summary>展开本页原文截图</summary>

![p.297](assets/pages/p297.png)

</details>

**表格（p.297 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.297](assets/pages/p297_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> ACC\ICC\C-NOA\D2D  行
> 车功能激活
> ICC:  AsyALatIndcr  ==0x03/0x04
> C-NOA:  AsyALgtSts
> .AsyALgtSts==0x02/0x04/0x05/0x0
> 6  或  AsyCNOACrsSts  ==0x04-0x0E
> D2D:  AsyD2DSts
> ==0x01/0x02/0x03/0x04
> PEB  激活  :  PrkgEmgyBrkSysSts
> ==0x03
> MAI  激活  :  MAISts  ==0x03
> FCTB/AEB  激活  :  SftyDecelGroupSafe
> 24446  PEB  、  MAI  、  AEB  、
> .AsySftyEnaDecel==0x01:On
> FCTB  、  RCW  、  RCTB  、
> RCW  激活  :  RcwmBrkReq
> LCA  、  DOW  、  TSI  、  TLA
> .RcwmBrkReq==0x01:On
> 主动安全功能激活时，
> RCTB  激活  :  RctaBrkReq
> 尝试激活  APA  功能
> .RctaBrkReq==0x0:YES
> LCA  激活  :  LcmaOn  ==0x02
> DOW  激活  :  DoorOpenwarnOn1  ==0x03
> TSI  激活  :  RoadSgnInfoSts  ==0x02 \|\|
> 0x03 \|\|0x04
> TLA  激活  :  TrfcLiSts  ==0x06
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

<!-- table degraded p.297 t1 reason=伪表头:只1个非空 llm=n -->

<!-- end p.297 -->

**原文：源 PDF 第 298 页**

<details><summary>展开本页原文截图</summary>

![p.298](assets/pages/p298.png)

</details>

| &nbsp; | 超声波同频干扰 | &nbsp; | 软件逻辑判断 |
| --- | --- | --- | --- |
| &nbsp; | 点选漂移泊车选项后，APA 进入Pre Active状态时，触 发后轮转向高温\|\|轮边电机 故障\|\|摩擦系数导致无法正 常漂移 | &nbsp; | 软件逻辑判断 |

<details><summary>该表原文裁图（p.298 · 表 1） · CSV: [下载](assets/tables/p298_t1.csv)</summary>

![表 1@p.298](assets/pages/p298_t1.png)

</details>

<!-- table ok p.298 t1 bbox=(44.11384582519531, 130.31993103027344, 542.1000061035156, 236.63992309570312) -->

1042325 v1a1  Active [CS Released]

**表格（p.298 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.298](assets/pages/p298_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v1a1 change log:
> 1  、更新  24005  、  24007  、  24011  、  24267  、  24138  、  24140  、  24153  子场景
> 2  、新增  24277  在泊入控车过程中，融合车位场景下越线偏移
> 3  、更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=
> 相应的  UID  。

<!-- table degraded p.298 t2 reason=伪表头:匹配change\s*log llm=n -->

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

1、当APA处于Active状态时，若满足以下条件，ASM子系统须给HMI子系统发送相应的UID。（注：若有变更，

以线下DWM表为准。）

**表格（p.298 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.298](assets/pages/p298_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> 24005  从  Pre Active  跳转至  Active  ，且刹车
> 高配：  ADStateService  .
> 踏板处于踩下状态
> ADSTSFeatureStatus  .ApaState
> = 0x04 to 0x05 &&  BrkPedlPsd
> ==0x01
> 低配：  DrvrAsscSysBtnPush
> 当高配采用以太网通讯（即
> ==0x09 to 0x05  &&  BrkPedlPsd
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> ==0x01
> ASM  子系统发送  ADAlertService  .
> ADAlertAlarmInfoInfSts
> .IdtADAlertAlarmInfoInfSts.AlarmID=
> 相应的  UID  ，其余内容以  Fault DWM
> 表为准。

<!-- table degraded p.298 t3 reason=极扁平2行×11列 llm=n -->

**表格（p.298 · 表 4）· 复杂表以原文裁图呈现**

![表 4@p.298](assets/pages/p298_t4.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> ASM  子系统发送  ADAlertService  .

<!-- table degraded p.298 t4 reason=伪表头:只1个非空 llm=n -->

<!-- end p.298 -->

**原文：源 PDF 第 299 页**

<details><summary>展开本页原文截图</summary>

![p.299](assets/pages/p299.png)

</details>

**表格（p.299 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.299](assets/pages/p299_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 24007  从  Pre Active  跳转至  Active  ，且刹车
> 高配：  ADStateService  .
> 踏板处于松开状态
> ADSTSFeatureStatus  .ApaState
> = 0x04 to 0x05 &&  BrkPedlPsd
> ==0x00
> 低配：  DrvrAsscSysBtnPush
> ==0x09 to 0x05  &&  BrkPedlPsd
> ==0x00
> 软件逻辑判断
> 24011  系统触发动态障碍物刹停，从进入
> 停障等待，到车辆恢复到正常泊车
> 当低配采用  CAN  通讯（即
> 状态  \|\|  进入  Suspend\|\|  进入  Abort  的
> 时间内
> CCP#774 ==0x04  ）  ，  ASM  子系统
> 24267  在泊入控车中，且目标车位为机械
> 高配：  ADStateService  .
> 发送  PrkgFctFltUID  =  相应的  UID  ，其
> 车位，且从  Pre Active  跳转至
> ADSTSFeatureStatus  .ApaState
> Active  ，且刹车踏板被松开
> 余内容以  Fault DWM  表为准。
> = 0x04 to 0x05 &&  BrkPedlPsd
> ==0x00
> 低配：  DrvrAsscSysBtnPush
> ==0x09 to 0x05  &&  BrkPedlPsd
> ==0x00
> 24138  在泊入机械车位或窄车位的  Active
> MirrFoldStsAtDrvr  &&
> 过程中，系统请求自动折叠后视镜
> MirrFoldStsAtPass  ==0x02
> 24140  在泊出机械车位或窄车位的  Active
> MirrFoldStsAtDrvr  &&
> 过程中，系统请求自动折叠后视镜
> MirrFoldStsAtPass  ==0x02
> 软件逻辑判断
> 24469  本次控车状态中，当障碍物距离自
> 车首次靠近  30cm  （可标定）时
> 软件逻辑判断
> 24337  本次控车状态中，当障碍物距离自
> 车非首次靠近  30cm  （可标定）时
> 软件逻辑判断
> 24472  状态机从  APA Active  跳转至  DPA
> Active
> 软件逻辑判断
> 24476  初始判断车位为非窄车位，泊入控
> 车过程中判断车位为窄车位
> 软件逻辑判断
> 24477  控车过程中，若悬空障碍物的深度
> 超过  40cm  （  TBD  ）以上，自车边

<!-- table degraded p.299 t1 reason=伪表头:匹配== llm=n -->

**表格（p.299 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.299](assets/pages/p299_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> CCP#774 ==0x04  ）  ，  ASM  子系统
> 发送  PrkgFctFltUID  =  相应的  UID  ，其

<!-- table degraded p.299 t2 reason=伪表头:匹配== llm=n -->

<!-- end p.299 -->

**原文：源 PDF 第 300 页**

<details><summary>展开本页原文截图</summary>

![p.300](assets/pages/p300.png)

</details>

| &nbsp; | 缘在当前行进方向与悬空障碍物的 边缘距离≤150±10（TBD）cm。当 不满足前条件，或障碍物与自车不 重叠时，不再发该UID。 | &nbsp; | 软件逻辑判断 |
| --- | --- | --- | --- |
| &nbsp; | 系统发现VRU与自车有碰撞风险并 触发减速时 | &nbsp; | 软件逻辑判断 |
| &nbsp; | 在泊入控车过程中，融合车位场景 下越线偏移 | &nbsp; | 软件逻辑判断 |

<details><summary>该表原文裁图（p.300 · 表 1） · CSV: [下载](assets/tables/p300_t1.csv)</summary>

![表 1@p.300](assets/pages/p300_t1.png)

</details>

<!-- table ok p.300 t1 bbox=(44.17714255196707, 130.31993103027344, 542.8800048828125, 264.9599304199219) -->

2、当APA处于DPA Active状态时，若满足以下条件，ASM子系统须给HMI子系统发送相应的UID。

**表格（p.300 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.300](assets/pages/p300_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ），详见：
> ADAlertService ADAlertAlarmInfoInfSts
> .IdtADAlertAlarmInfoInfSts.AlarmID=  相
> 24472  漂移泊车阶段
> 软件逻辑判断
> 应的  UID  ，其余内容结合  DWM  表。
> 当低配采用  CAN  通讯（即  CCP#774
> ==0x04  ），详见  PrkgFctFltUID  =  相应
> 的  UID  ，其余内容结合  DWM  表。

<!-- table degraded p.300 t2 reason=宽表可用列1<2 llm=n -->

**表格（p.300 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.300](assets/pages/p300_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> ==0x04  ），详见  PrkgFctFltUID  =

<!-- table degraded p.300 t3 reason=伪表头:匹配== llm=n -->

1042326 v1a1  Active to Suspend [CS Released]

**表格（p.300 · 表 4）· 复杂表以原文裁图呈现**

![表 4@p.300](assets/pages/p300_t4.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v1a1 change log:
> 1  、更新  24009  子场景
> 2  、删除  24019  光照过弱（＜  5lux  ）、  24030  悬架异常
> 3  、更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=
> 相应的  UID  。

<!-- table degraded p.300 t4 reason=伪表头:匹配change\s*log llm=n -->

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

当APA满足由Active状态跳转到Suspend状态，ASM子系统须给HMI子系统发送相应的UID。（注：若有变更，以

线下DWM表为准。）

<!-- end p.300 -->

**原文：源 PDF 第 301 页**

<details><summary>展开本页原文截图</summary>

![p.301](assets/pages/p301.png)

</details>

| UID号 | &nbsp; | &nbsp; | 子场景 | &nbsp; | &nbsp; | &nbsp; | 文言&语音&音效 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 备注 | &nbsp; |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| &nbsp; | &nbsp; | 遇到运动的障碍物，停障后重规 划无法成功规划出路线，且重规 划次数≤3次，且P挡和EPB已拉起 | &nbsp; | &nbsp; | 当高配采用以太网通讯（即 CCP#774 ==0x02 \|\| 0x03）， ASM子系统发送 ADAlertService. ADAlertAlarmInfoInfSts .IdtADAlertAlarmInfoInfSts.AlarmID =相应的UID，其余内容以 Fault DWM表为准。 当低配采用CAN通讯（即 CCP#774 ==0x04），ASM子系 统发送 PrkgFctFltUID=相应的UID， 其余内容以Fault DWM表为准。 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | DrvgDirDes==0x00&& EpbSts ==0x03 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 车门打开 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 主驾： DoorDrvrSts==0x01 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 副驾： DoorPassSts==0x01 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 左后门： DoorLeReSts==0x01 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 右后门： DoorRiReSts==0x01 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 后备箱打开 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | TrSts==0x01 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 补能口盖打开 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 加油盖: TankFlapSts==0x1 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 充电盖: ChrgLidDCorAcDcSts ==0x1 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 机盖打开 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | HoodSts==0x01 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | （泊入、泊出过程中系统请求展 开后视镜失败）\|\|（泊入、泊出过 程中，用户主动折叠后视镜） | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 加速踏板被干预 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | AccrPedlPsd .AccrPedlPsd=='1:Yes' & AccrPedlPsd .AccrPedlPsdSts=='1:Yes' | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | CCP#774 ==0x04） | &nbsp; | &nbsp; | &nbsp; | ，ASM子系 | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 刹停减速到0 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | BrkPedlPsd.BrkPedlPsd==0x1 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 统发送 | PrkgFctFltUID | &nbsp; | = | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 泊车路径中有非动态VRU障碍物 （轿车、SUV、MPV、货车、客 车）&系统判断有碰撞风险 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 软件逻辑判断 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 用户未坐在驾驶位 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | DrvrSeatSnsrSts==0x00 && DrvrSeatSts==0x01 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | （泊入、泊出过程中系统请求展 开后视镜失败）\|\|（泊入、泊出过 程中，用户主动展开后视镜） | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 软件逻辑判断 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | 泊入控车过程中，检测到规划路 线上有不可跨越的负向障碍物 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | 软件逻辑判断 | &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.301 · 表 1） · CSV: [下载](assets/tables/p301_t1.csv)</summary>

![表 1@p.301](assets/pages/p301_t1.png)

</details>

<!-- table ok p.301 t1 bbox=(44.30400009155274, 130.55992889404297, 543.5999755859375, 788.39990234375) -->

**表格（p.301 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.301](assets/pages/p301_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> ASM  子系统发送  ADAlertService  .

<!-- table degraded p.301 t2 reason=伪表头:只1个非空 llm=n -->

<!-- end p.301 -->

**原文：源 PDF 第 302 页**

<details><summary>展开本页原文截图</summary>

![p.302](assets/pages/p302.png)

</details>

1042327 v1a1  Active to Abort [CS Released]

**表格（p.302 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.302](assets/pages/p302_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v1a1 change log:
> 1  、  24010  更新：  ADCU  域内故障更新为泊车控制器（  PAS/ADCU  ）故障、删除中控故障和
> 胎压系统故障、新增车辆模式不满足、后转故障、电源模式不满足
> 2  、新增  24016  坡度过陡  (  坡度＞  15%  ）、  24030  悬架异常、  24047  使用  SOS  电话、  24272  胎压
> 异常
> 24111  电动拖车钩打开更新为拖车钩打开
> 3  、更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=
> 相应的  UID  。

<!-- table degraded p.302 t1 reason=伪表头:匹配change\s*log / 格数稀疏2<3.2 llm=n -->

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

当APA满足由Active状态跳转到Abort状态，ASM子系统须给HMI子系统发送相应的UID。（注：若有变更，以线

下DWM表为准。）

**表格（p.302 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.302](assets/pages/p302_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> ImgSnsrFrntWrg  == 0x01:Fault
> 前环视摄像头故障
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> ASM  子系统发送  ADAlertService  .
> ADAlertAlarmInfoInfSts
> .IdtADAlertAlarmInfoInfSts.AlarmI
> D=  相应的  UID  ，其余内容以
> Fault DWM  表为准。

<!-- table degraded p.302 t2 reason=极扁平2行×11列 llm=n -->

**表格（p.302 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.302](assets/pages/p302_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> ASM  子系统发送  ADAlertService  .

<!-- table degraded p.302 t3 reason=伪表头:只1个非空 llm=n -->

<!-- end p.302 -->

**原文：源 PDF 第 303 页**

<details><summary>展开本页原文截图</summary>

![p.303](assets/pages/p303.png)

</details>

**表格（p.303 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.303](assets/pages/p303_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> ImgSnsrReWrg  == 0x01:Fault
> 后环视摄像头故障
> ImgSnsrLeWrg  == 0x01:Fault
> 左环视摄像头故障
> ImgSnsrRiWrg  == 0x01:Fault
> 右环视摄像头故障
> SnsrFltFrntShoSideLe  == 0x01:Fault
> 左前一超声波雷达故障
> OutdSnsrFltFrntShoLe  == 0x01:Fault
> 左前二超声波雷达故障
> InsdSnsrFltFrntShoLe  == 0x01:Fault
> 左前三超声波雷达故障
> SnsrFltFrntShoSideRi  == 0x01:Fault
> 右前一超声波雷达故障
> OutdSnsrFltFrntShoRi  == 0x01:Fault
> 右前二超声波雷达故障
> InsdSnsrFltFrntShoRi  == 0x01:Fault
> 右前三超声波雷达故障
> 当低配采用  CAN  通讯（即
> SnsrFltReShoSideLe  == 0x01:Fault
> 左后一超声波雷达故障
> CCP#774 ==0x04  ）  ，  ASM  子系
> OutdSnsrFltReShoLe  == 0x01:Fault
> 左后二超声波雷达故障
> 统发送  PrkgFctFltUID  =  相应的
> InsdSnsrFltReShoLe  == 0x01:Fault
> 左后三超声波雷达故障
> UID  ，其余内容以  Fault DWM  表为
> SnsrFltReShoSideRi  == 0x01:Fault
> 右后一超声波雷达故障
> 准。
> OutdSnsrFltReShoRi  == 0x01:Fault
> 右后二超声波雷达故障
> InsdSnsrFltReShoRi  == 0x01:Fault
> 右后三超声波雷达故障
> 泊车控制器（  PAS/ADCU  ）
> 故障
> PrkLatLgtFailr  != 0x0:Nofailure
> 动力系统故障
> BltLockStSafeAtDrvr
> 驾驶员安全带故障标志位
> .BltLockStErrSts==0x1
> 胎压系统故障
> PrkLatLgtFailr  ==0x02:Brake Failure
> 制动系统故障
> EpbSts  == 0xF:EpbSts_Err
> EPB故障
> PrkLatLgtFailr  ==0x01:Steering Failure
> 横向控制系统故障
> 车辆模式不满足
> VehModMngtGlbSafe1  .CarModSts1
> !=0x0:Normal
> 后转故障
> PVMCVehCtrlSts1  .RWSActrSts !=
> 0x01&&0x02
> 电源模式不满足
> VehModMngtGlbSafe1  .UsgModSts !=
> 0xD:Driving
> 软件逻辑判断
> 关联系统故障

<!-- table degraded p.303 t1 reason=伪表头:匹配== llm=n -->

<!-- end p.303 -->

**原文：源 PDF 第 304 页**

<details><summary>展开本页原文截图</summary>

![p.304](assets/pages/p304.png)

</details>

**表格（p.304 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.304](assets/pages/p304_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 坡度过陡  (  坡度＞  15%  ）
> RoadIncln  .RoadIncln and  RoadIncln
> .RoadInclnQly == 0x02:Qly4_Vld
> 雨量过大  (  ＞  14.4mm/h  ）
> RainfallAmnt  != 0x0F && 0x0D >=
> RainfallAmnt  >= 0x10
> 悬架异常
> SuspFailrSts  .SuspFailrSts !=0x0
> 使用  SOS  电话
> CalltypeAndSts
> .ecallstatus=0x01/0x02/0x03/0x04/0x06
> EPB  被干预
> EPB  状态从释放（  EpbSts  ==
> 0x09:ActrAllReld  ）跳变到拉起  (  EpbSts
> == 0x03:AllAppld)
> 挡位被干预
> GearMov  == 0x01/0x03
> 方向盘被干预
> SteerStsToParkAssi  == 0x04
> 软件逻辑判断
> 轮子卡住  \|\|  车身无法移动
> 软件逻辑判断
> 泊入过程中揉库次数超  20  次  \|\|
> 泊出过程中揉库次数超  8  次
> 控制横向跟踪误差超出阈值
> 软件逻辑判断
> 5cm
> 当速度多模式设定为  “  舒适
> （平顺）  ”  时，控车速度高于
> 4km/h  ，且车速维持  1s  ）  \|\|
> 平顺模式：  PrkgSpdReq  ==0x01
> （当速度多模式设定为  “  效
> 效率模式：  PrkgSpdReq  ==0x01
> 率  ”  时，控车速度高于
> 6km/h  ，且车速维持  1s  ）
> 软件逻辑判断
> 泊入过程中控车超时  5min\|\|  泊
> 出过程中控车超时  3min
> 软件逻辑判断
> 中断次数超限  8  次
> 软件逻辑判断
> 遇到障碍物导致的重规划  3  次
> 还未完成入库
> 电动拖车钩打开
> 全自动：  FullElecTwbrPosn  != 0x01
> 非全自动：  TrlrPrsnt  == 0x01:TrlrPrsnt
> 用漂移泊车控车过程中，漂
> 软件逻辑判断

<!-- table degraded p.304 t1 reason=伪表头:匹配== llm=n -->

<!-- end p.304 -->

**原文：源 PDF 第 305 页**

<details><summary>展开本页原文截图</summary>

![p.305](assets/pages/p305.png)

</details>

**表格（p.305 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.305](assets/pages/p305_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 移能力发生故障
> 胎压异常
> LeFrntTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> LeReTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> RiFrntTireMsg  .PWarnFlg==0x1 \|\| 0x2
> \|\|
> RiReTireMsg  .PWarnFlg==0x1 \|\| 0x2

<!-- table degraded p.305 t1 reason=伪表头:只1个非空 llm=n -->

1042328 v1a1  Suspend [CS Released]

**表格（p.305 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.305](assets/pages/p305_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v1a1 change log:
> 更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=  相应
> 的  UID  。

<!-- table degraded p.305 t2 reason=伪表头:匹配change\s*log llm=n -->

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

当APA满足由Active状态跳转到Suspend状态，ASM子系统须给HMI子系统发送相应的UID。（注：若有变更，以

线下DWM表为准。）

| UID号 | &nbsp; | 子场景 | &nbsp; | &nbsp; | 文言&语音&音效 | &nbsp; | &nbsp; | 备注 | &nbsp; |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| &nbsp; | 已拉起EPB后，检测到中断条 件恢复 | &nbsp; | &nbsp; | 当高配采用以太网通讯（即CCP#774 | &nbsp; | &nbsp; | PrkgBrkElectcCtrlReq=0x02 | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | ==0x02 | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.305 · 表 3） · CSV: [下载](assets/tables/p305_t3.csv)</summary>

![表 3@p.305](assets/pages/p305_t3.png)

</details>

<!-- table ok p.305 t3 bbox=(44.39199930826823, 456.2399444580078, 542.2200317382812, 689.2799072265625) -->

**表格（p.305 · 表 4）· 复杂表以原文裁图呈现**

![表 4@p.305](assets/pages/p305_t4.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 0x03  ）  ，  ASM  子系统发送

<!-- table degraded p.305 t4 reason=伪表头:匹配0x[0-9a-fA-F]+ llm=n -->

**表格（p.305 · 表 5）· 复杂表以原文裁图呈现**

![表 5@p.305](assets/pages/p305_t5.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当低配采用  CAN  通讯（即  CCP#774
> ==0x04  ）  ，  ASM  子系统发送  PrkgFct
> =  相应的  UID  ，其余内容以  Fault DWM  表

<!-- table degraded p.305 t5 reason=伪表头:只1个非空 llm=n -->

1042330 v1a1  Suspend to Abort [CS Released]

**表格（p.305 · 表 6）· 复杂表以原文裁图呈现**

![表 6@p.305](assets/pages/p305_t6.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v1a1 change log:
> 更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=  相应
> 的  UID  。

<!-- table degraded p.305 t6 reason=伪表头:匹配change\s*log llm=n -->

<!-- end p.305 -->

**原文：源 PDF 第 306 页**

<details><summary>展开本页原文截图</summary>

![p.306](assets/pages/p306.png)

</details>

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

当APA满足由Suspend状态跳转到Abort状态，ASM子系统须给HMI子系统发送相应的UID。（注：若有变更，以

线下DWM表为准。）

**表格（p.306 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.306](assets/pages/p306_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，  ASM
> 子系统发送  ADAlertService  .
> ADAlertAlarmInfoInfSts
> .IdtADAlertAlarmInfoInfSts.AlarmID=
> 24060  中断超时  30s
> 软件逻辑判断
> 相应的  UID  ，其余内容以  Fault DWM  表
> 为准。
> 当低配采用  CAN  通讯（即  CCP#774
> ==0x04  ）  ，  ASM  子系统发送
> PrkgFctFltUID  =  相应的  UID  ，其余内容
> 以  Fault DWM  表为准。

<!-- table degraded p.306 t1 reason=宽表可用列1<2 llm=n -->

1042331 v1a1  Completed [CS Released]

**表格（p.306 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.306](assets/pages/p306_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v1a1 change log:
> 更新：文言  &  语音  &  音效发给以太信号或  CAN  信号  =  相应的  UID  给  HMI  子系统更新为  xxx=  相应
> 的  UID  。

<!-- table degraded p.306 t2 reason=伪表头:匹配change\s*log llm=n -->

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

当APA处于Completed状态时，若满足以下条件，ASM子系统须给HMI子系统发送相应的UID。（注：若有变更，

以线下DWM表为准。）

**表格（p.306 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.306](assets/pages/p306_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 子场景
> 备注
> UID  号
> 文言  &  语音  &  音效
> 当高配采用以太网通讯（即
> CCP#774 ==0x02 \|\| 0x03  ）  ，
> ASM  子系统发送  ADAlertService  .
> 泊入完成
> ADAlertAlarmInfoInfSts
> .IdtADAlertAlarmInfoInfSts.AlarmID=
> \|\|
> 软件逻辑判断
> 相应的  UID  ，其余内容以  Fault DWM
> 泊出完成
> 表为准。

<!-- table degraded p.306 t3 reason=宽表可用列1<2 llm=n -->

<!-- end p.306 -->

**原文：源 PDF 第 307 页**

<details><summary>展开本页原文截图</summary>

![p.307](assets/pages/p307.png)

</details>

**表格（p.307 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.307](assets/pages/p307_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> \|\|
> 指尖泊车完成
> 当低配采用  CAN  通讯（即
> CCP#774 ==0x04  ）  ，  ASM  子系统
> 发送  PrkgFctFltUID  =  相应的  UID  ，其
> 余内容以  Fault DWM  表为准。

<!-- table degraded p.307 t1 reason=伪表头:匹配== / 格数稀疏4<4.6 llm=n -->

**表格（p.307 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.307](assets/pages/p307_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> CCP#774 ==0x04  ）  ，  ASM  子系统
> 发送  PrkgFctFltUID  =  相应的  UID  ，其

<!-- table degraded p.307 t2 reason=伪表头:匹配== llm=n -->

6.3.3.10.5.1.2.3.3 L2_Voice Interaction
自动泊车各状态下需要播报的语音需求

 653909 v1a1  Voice_OFF [CS Released]

APA功能OFF状态下语音如下表所示：

| 关联子系统 | 语音指令 | 子系统动作 | 信号 |
| --- | --- | --- | --- |
| HMI — ASM | 你好吉利/领克/几何，我要泊车 | HMI子系统发送APA开 关被按下对应信号给 ASM子系统 | DrvrAsscSysBtnPush==0x09 |
| &nbsp; | 你好吉利/领克/几何，我要泊入 | &nbsp; | &nbsp; |
| &nbsp; | 你好吉利/领克/几何，我要泊出 | &nbsp; | &nbsp; |
| &nbsp; | 你好吉利/领克，打开自动泊车 | &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.307 · 表 3） · CSV: [下载](assets/tables/p307_t3.csv)</summary>

![表 3@p.307](assets/pages/p307_t3.png)

</details>

<!-- table ok p.307 t3 bbox=(44.1257141658238, 418.91993713378906, 533.9200032552084, 510.11993408203125) -->

<!-- end p.307 -->

**原文：源 PDF 第 308 页**

<details><summary>展开本页原文截图</summary>

![p.308](assets/pages/p308.png)

</details>

6.3.3.10.5.2 LOOP3-Without virtual display
不带虚拟视图的自动泊车方案

6.3.3.10.5.2.1 L3_General Requirements
自动泊车基本需求：界面按键等显示内容，泊入泊出推荐逻辑，无感泊车需求，dock栏置灰需求，故障诊断相关需
求，KPI需求，视频分辨率

 667335 v7  Car Configuration  [Released]

1. APA功能配置PARKING ASSISTANCE
当CCP#142 == 0x80时，须实现自动泊车功能的所有需求。
( VehCfgPrm.BlkIDBytePosn1 == 0x15 && VehCfgPrm.CCPBytePosn3 == 0x80)
当CCP#142 == 0x86时，须实现自动泊车及漂移泊车功能的所有需求。
( VehCfgPrm.BlkIDBytePosn1 == 0x15 && VehCfgPrm.CCPBytePosn3 == 0x86)
当CCP#142 != 0x80 && 0x86时，无须实现自动泊车功能的需求。
 ( VehCfgPrm.BlkIDBytePosn1 == 0x15 && VehCfgPrm.CCPBytePosn3 != 0x80 && 0x86)

2. 车型配置

The software of APA shall adapt to different software parameters based on VEHICLE TYPE(CCP #1)
APA的软件需要根据不同的车型来适配不同的软件参数，车型数据可参考VEHICLE TYPE(CCP #1)
总线数据读取：VehCfgPrm.BlkIDBytePosn1 == 0x01 && VehCfgPrm.CCPBytePosn2 == X（X为车型）

3. RCTB功能配置BLIND SPOT INFORMATION SYSTEM
当CCP#152 == 0x04/0x83时，说明实车配置了RCTB功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x16 && VehCfgPrm.CCPBytePosn6 == 0x04 && 0x83:BLIS System
with audio and CTA, for Geely)
当CCP#152 != 0x04 && 0x83时，说明实车没有配置RCTB功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x16 && VehCfgPrm.CCPBytePosn6 != 0x04 && 0x83:BLIS System
with audio and CTA, for Geely)

4. RCW功能配置COLLISION MITIG. & WARN. REAR
当CCP#153 == 0x02时，说明实车配置了RCW功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x16 && VehCfgPrm.CCPBytePosn7 == 0x02:With Rear Collision

<!-- end p.308 -->
