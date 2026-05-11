# General Requirements

> 文档编号: `6.3.3.10.5.1.1` · 源 PDF 页: p.56–p.126

车辆配置、泊车以太网/CAN、泊车逻辑判定、HMI 显示与控制、DPA、任意车身姿态车位检测等通用需求。

> **阅读指引**：每页都附有可折叠的 PDF 原文截图，便于与下面的结构化转写逐项比对；需求条目会以独立的字段表呈现。

---

#### 651068 v13 Car Configuration

> **需求 `651068`** · 版本 `v13` · 起始于 p.56

| 字段 | 值 |
| --- | --- |
| 标题 | Car Configuration |
| Purpose | L2_Car Configuration-10V |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 56 页**

<details><summary>展开本页原文截图</summary>

![p.56](assets/pages/p056.png)

</details>

2.38.PrkgDispModuleServiceToADCU. CameraParameterToADCUEvt
.CameraParameterToADCU.CalibrationData1. VehicleSpeedSts

2.40.PrkgDispModuleServiceToADCU. CameraParameterToADCUEvt
.CameraParameterToADCU.CalibrationData1. SteerWheelAngleSts

2.41.PrkgDispModuleServiceToADCU. CameraParameterToADCUEvt
.CameraParameterToADCU.CalibrationData1. Rev[0~3].

2.42.PrkgDispModuleServiceToADCU. CameraParameterToADCUEvt.CameraParameterToADCU.VersionInfor1.
McuVersion

2.43.PrkgDispModuleServiceToADCU. CameraParameterToADCUEvt.CameraParameterToADCU.VersionInfor1.
SocVersion

2.44.PrkgDispModuleServiceToADCU. CameraParameterToADCUEvt.CameraParameterToADCU.VersionInfor1.
QxSwVersion

2.45.PrkgDispModuleServiceToADCU. CameraParameterToADCUEvt.CameraParameterToADCU.VersionInfor1.
HrSwVersion

Timestamp signal:

· 时间戳信号

2.46.PrkgDispModuleServiceToADCU. CameraParameterToADCUEvt.CameraParameterToADCU.TimeStamp

6.3.3.10.5.1 LOOP3-With virtual display
带有虚拟视图的自动泊车方案

自动泊车基本需求：界面按键等显示内容，泊入泊出推荐逻辑，无感泊车需求，dock栏置灰需求，故障诊断相关需
求，KPI需求，视频分辨率

1. APA功能配置PARKING ASSISTANCE
当CCP#142 == 0x80时，须实现自动泊车功能的所有需求。
( VehCfgPrm.BlkIDBytePosn1 == 0x15 && VehCfgPrm.CCPBytePosn3 == 0x80)
当CCP#142 == 0x86时，须实现自动泊车及漂移泊车功能的所有需求。

<!-- end p.56 -->

**原文：源 PDF 第 57 页**

<details><summary>展开本页原文截图</summary>

![p.57](assets/pages/p057.png)

</details>

( VehCfgPrm.BlkIDBytePosn1 == 0x15 && VehCfgPrm.CCPBytePosn3 == 0x86)
当CCP#142 != 0x80 && 0x86时，无须实现自动泊车功能的需求。
 ( VehCfgPrm.BlkIDBytePosn1 == 0x15 && VehCfgPrm.CCPBytePosn3 != 0x80 && 0x86)

2. 车型配置

The software of APA shall adapt to different software parameters based on VEHICLE TYPE(CCP #1)
APA的软件需要根据不同的车型来适配不同的软件参数，车型数据可参考VEHICLE TYPE(CCP #1)
总线数据读取：VehCfgPrm.BlkIDBytePosn1 == 0x01 && VehCfgPrm.CCPBytePosn2 == X（X为车型）

3. RCTB功能配置BLIND SPOT INFORMATION SYSTEM
当CCP#152 == 0x04/0x83时，说明实车配置了RCTB功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x16 && VehCfgPrm.CCPBytePosn6 == 0x04/0x83:BLIS System with
audio and CTA, for Geely)
当CCP#152 != 0x04 && 0x83时，说明实车没有配置RCTB功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x16 && VehCfgPrm.CCPBytePosn6 != 0x04 && 0x83:BLIS System
with audio and CTA, for Geely)

4. RCW功能配置COLLISION MITIG. & WARN. REAR
当CCP#153 == 0x02时，说明实车配置了RCW功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x16 && VehCfgPrm.CCPBytePosn7 == 0x02:With Rear Collision
Warning and Mitigation)
当CCP#153 != 0x02时，说明实车没有配置RCW功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x16 && VehCfgPrm.CCPBytePosn7 !=0x02:With Rear Collision
Warning and Mitigation)

5. ICC功能配置HIGHWAY ASSIST
当CCP#494 == 0x02/0x03时，说明实车配置了ICC功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x47 && VehCfgPrm.CCPBytePosn5 == 0x02/0x03)
当CCP#494 != 0x02 && 0x03时，说明实车没有配置ICC功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x47 && VehCfgPrm.CCPBytePosn5 !=0x02 && 0x03)

6. ACC功能配置CRUISE CONTROL
当CCP#23 == 0x04时，说明实车配置了ACC功能

<!-- end p.57 -->

**原文：源 PDF 第 58 页**

<details><summary>展开本页原文截图</summary>

![p.58](assets/pages/p058.png)

</details>

( VehCfgPrm.BlkIDBytePosn1 == 0x04 && VehCfgPrm.CCPBytePosn3 == 0x04:Adaptive Cruise Control
Stop & Go Level1)
当CCP#23 != 0x04时，说明实车没有配置ACC功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x04 && VehCfgPrm.CCPBytePosn3 !=0x04:Adaptive Cruise Control
Stop & Go Level1)

7. 拖车功能配置TRAILER MODULE, AFTERMARKET

当CCP#211 == 0x02/0x03/0x04/0x05时，说明实车配置了非全自动拖车功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x1F && VehCfgPrm.CCPBytePosn2 == 0x02/0x03/0x04/0x05)
当CCP#211 == 0x80/0x81时，说明实车配置了全自动拖车功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x1F && VehCfgPrm.CCPBytePosn2 == 0x80/0x81)
当CCP#211 == 0x01时，说明实车未配置拖车功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x1F && VehCfgPrm.CCPBytePosn2 == 0x01)

**表格（p.58 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.58](assets/pages/p058_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 0x02
> TRailer Module 13-pos socket, Fixed towbar
> 0x03
> TRailer Module 4/7-pos socket, Fixed towbar
> 0x04
> TRailer Module 13-pos socket, Semi-el retractable towbar
> 0x05
> TRailer Module 4/7-pos socket, Semi-el retractable towbar
> 0x80
> TRailer Module 13-pos socket, Full-el retractable towbar
> 0x81
> TRailer Module 4/7-pos socket, Full-el retractable towbar
> 02/03  表示：固定拖车钩

<!-- table degraded p.58 t1 reason=伪表头:匹配0x[0-9a-fA-F]+ / 空列3/5 llm=n -->

04/05表示:半自动-电动拖车钩
80/81表示：全自动-电动拖车拖车钩

8. RLSM功能配置RAIN SENSOR FUNCTION
当CCP#401 == 0x02/0x03时，说明实车配置了RLSM功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x3A && VehCfgPrm.CCPBytePosn3 == 0x02/0x03)
当CCP#401 != 0x02 && 0x03时，说明实车没有配置RLSM功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x3A && VehCfgPrm.CCPBytePosn3 !=0x02 && 0x03)

9. FCTB功能配置 FRONT CROSS TRAFFIC ALERT
当CCP#479 == 0x02时，说明实车配置了FCTB功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x45 && VehCfgPrm.CCPBytePosn4 == 0x02:With Front Cross Traffic
Alert)
当CCP#479 != 0x02时，说明实车没有配置FCTB功能

<!-- end p.58 -->

**原文：源 PDF 第 59 页**

<details><summary>展开本页原文截图</summary>

![p.59](assets/pages/p059.png)

</details>

( VehCfgPrm.BlkIDBytePosn1 == 0x45 && VehCfgPrm.CCPBytePosn4 !=0x02:With Front Cross Traffic
Alert)

10. AEB功能配置COLLISION MITIGATION SUPPORT FRONT
当CCP#146 == 0x04/0x06时，说明实车配置了AEB功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x15 && VehCfgPrm.CCPBytePosn7 == 0x04/0x06)
当CCP#146 != 0x04 && 0x06时，说明实车没有配置AEB功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x15 && VehCfgPrm.CCPBytePosn7 != 0x04 && 0x06)

11. STEERING WHEEL POSITION(CCP#8),预留，暂时不用。

·  APA lateral control should configure according to this configuration. (Reserved)
·  APA HMI interface should symmetrical display according to this parameter. (Reserved)
总线数据读取：VehCfgPrm.BlkIDBytePosn1 == 0x02 && VehCfgPrm.CCPBytePosn2 == X（X为车辆左右

舵类型）

12. TYRE DIMENSION（CC#17）表示轮胎尺寸
 APA的软件需要根据不同的轮胎尺寸来适配不同的软件参数，轮胎尺寸数据可参考
TYRE DIMENSION（CC#17）
总线数据读取：VehCfgPrm.BlkIDBytePosn1 == 0x03 && VehCfgPrm.CCPBytePosn4 == X（X为轮胎尺

寸）

13. TYRE ROLLING CIRCUMFERENCE(CC#18)表示轮胎周长
 APA的软件需要根据不同的轮胎周长来适配不同的软件参数，轮胎周长数据可参考
总线数据读取：VehCfgPrm.BlkIDBytePosn1 == 0x03 && VehCfgPrm.CCPBytePosn5 == X（X为轮胎周

长）

14. PEB功能配置PARKING ASSISTANCE SUPPORT PEB
当CCP#495 ==0x02时，说明实车配置了PEB功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x47 && VehCfgPrm.CCPBytePosn6 == 0x02：With PEB(PARKING
EMERGENCY BRAKE) )
当CCP#495 != 0x02时，说明实车没有配置PEB功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x47 && VehCfgPrm.CCPBytePosn6 != 0x02：With PEB(PARKING

<!-- end p.59 -->

**原文：源 PDF 第 60 页**

<details><summary>展开本页原文截图</summary>

![p.60](assets/pages/p060.png)

</details>

EMERGENCY BRAKE) )

15. HDC功能配置HILL DESCENT CONTROL
当CCP#53 == 0x02时，说明实车配置了HDC功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x08 && VehCfgPrm.CCPBytePosn5 == 0x02：Hill Descent Control)
当CCP#53 != 0x02时，说明实车没有配置HDC功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x08 && VehCfgPrm.CCPBytePosn5 != 0x02：Hill Descent Control)

16. BUMPER TYPES（CC#139）

保险杠类型

BUMPER TYPES（CCP#139） affects ultrasonic calibration
CCP#139保险杠类型影响超声波校准
总线数据读取：VehCfgPrm.BlkIDBytePosn1 == 0x14 && VehCfgPrm.CCPBytePosn7 == X（X为保险杠类

型）

17. 后视镜折叠功能配置REAR WIEW MIRRORS,OUTER
当CCP#156 == 0x02/0x03/0x81/0x82/0x85时，说明实车配置了后视镜折叠功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x17 && VehCfgPrm.CCPBytePosn3 == 0x02/0x03/0x81/0x82/0x85)
当CCP#156 != 0x02 && 0x03 && 0x81 && 0x82 && 0x85时，说明实车没有配置后视镜折叠功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x17 && VehCfgPrm.CCPBytePosn3 != 0x02 && 0x03 && 0x81 && 0x82
&& 0x85)

<!-- end p.60 -->

**原文：源 PDF 第 61 页**

<details><summary>展开本页原文截图</summary>

![p.61](assets/pages/p061.png)

</details>

18. IMU SENSOR CONFIGURATION（CC#409）

If this CCP == 0x02 || 0x04, this vehicle is equipped with 5 DOF/ 6 DOF IMU, the signal
"AgDataRawSafe", "ADataRawSafe" and "AsyDataWithCmpSafe" shall be sent out.
If this CCP == 0x03 , this vehicle is equipped with 3 DOF, the signal "ADataRawSafe" and
"AsyDataWithCmpSafe" shall be sent out.
总线数据读取：VehCfgPrm.BlkIDBytePosn1 == 0x3B && VehCfgPrm.CCPBytePosn4 == X（X为
CCP#409值）

19. APA标定参数需要可以适配不同车型、轮胎尺寸、动力总成等，在最终软件冻结后，PAS根据接收到
的车辆参数使用相应的标定参数，保证APA功能正常。

20. 空气悬架配置AIR SUSPENSION
当CCP#58 != 0x01时，说明实车配置了空气悬架。
 ( VehCfgPrm.BlkIDBytePosn1 == 0x09 && VehCfgPrm.CCPBytePosn3 != 0x01：Without air suspension)
当CCP#58 == 0x01时，说明实车没有配置空气悬架。
 ( VehCfgPrm.BlkIDBytePosn1 == 0x09 && VehCfgPrm.CCPBytePosn3 == 0x01：Without air suspension)

21. 救援服务功能配置ASSISTANCE SERVICES
当CCP#77 == 0x02/0x80/0x81/0x8C时，说明实车配置了救援服务功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x0B && VehCfgPrm.CCPBytePosn8 == 0x02/0x80/0x81/0x8C)
当CCP#77 != 0x02 && 0x80 && 0x81 && 0x8C时，说明实车没有配置救援服务功能
 ( VehCfgPrm.BlkIDBytePosn1 == 0x0B && VehCfgPrm.CCPBytePosn8 != 0x02 && 0x80 && 0x81 &&
0x8C)

<!-- end p.61 -->

**原文：源 PDF 第 62 页**

<details><summary>展开本页原文截图</summary>

![p.62](assets/pages/p062.png)

</details>

22. 洗车模式功能配置Car wash mode
当CCP#614 == 0x02时，说明实车配置了洗车模式功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x10 && VehCfgPrmExt.CCPBytePosn6 == 0x02：Car wash mode)
当CCP#614 != 0x02时，说明实车没有配置洗车模式功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x10 && VehCfgPrmExt.CCPBytePosn6 != 0x02：Car wash mode)

23. RPA功能配置RPA TYPE
当CCP#640 ==0x02/0x04/0x05/0x06时，说明实车配置了RPA功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x14 && VehCfgPrmExt.CCPBytePosn4 == 0x02/0x04/0x05/0x06)
当CCP#640 != 0x02 && 0x04 && 0x05 && 0x06时，说明实车没有配置RPA功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x14 && VehCfgPrmExt.CCPBytePosn4 != 0x02 && 0x04 && 0x05
&& 0x06)

24. HPA功能配置AVP TYPE
当CCP#639 ==0x06时，说明实车配置了HPA功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x14 && VehCfgPrmExt.CCPBytePosn3 == 0x06)
当CCP#639 != 0x06时，说明实车没有配置HPA功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x14 && VehCfgPrmExt.CCPBytePosn3 != 0x06)

25. HPA-max功能配置AVP TYPE
当CCP#639 ==0x08时，说明实车配置了HPA-max功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x14 && VehCfgPrmExt.CCPBytePosn3 == 0x08)
当CCP#639 != 0x08时，说明实车没有配置HPA-max功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x14 && VehCfgPrmExt.CCPBytePosn3 != 0x08)

26. C-NOA功能配置Commute NOA (Navigation On Assist)
当CCP#784 ==0x02/0x03时，说明实车配置了C-NOA功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x28 && VehCfgPrmExt.CCPBytePosn8 == 0x02/0x03)
当CCP#784 != 0x02 && 0x03时，说明实车没有配置C-NOA功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x28 && VehCfgPrmExt.CCPBytePosn8 != 0x02 && 0x03)

27. MAI功能配置Misoperation acceleration Inhibition
当CCP#783 ==0x02时，说明实车配置了MAI功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x28 && VehCfgPrmExt.CCPBytePosn7 == 0x02)
当CCP#783 != 0x02时，说明实车没有配置MAI功能

<!-- end p.62 -->

**原文：源 PDF 第 63 页**

<details><summary>展开本页原文截图</summary>

![p.63](assets/pages/p063.png)

</details>

( VehCfgPrmExt.BlkIDBytePosn1 == 0x28 && VehCfgPrmExt.CCPBytePosn7 != 0x02)

28. RSA功能配置Remote Control Vehicle
当CCP#773 ==0x03/0x04时，说明实车配置了RSA功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x27 && VehCfgPrmExt.CCPBytePosn4 == 0x03/0x04)
当CCP#773 != 0x03 && 0x04时，说明实车没有配置RSA功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x27 && VehCfgPrmExt.CCPBytePosn4 != 0x03 && 0x04)

29. RVM功能配置Remote Control Vehicle
当CCP#773 ==0x02/0x04时，说明实车配置了RVM功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x27 && VehCfgPrmExt.CCPBytePosn4 == 0x02/0x04)
当CCP#773 != 0x02 && 0x04时，说明实车没有配置RVM功能
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x27 && VehCfgPrmExt.CCPBytePosn4 != 0x02 && 0x04)

30.后轮转向功能/蟹行模式STEERING ASSIST
当CCP#540 ==0x02时，说明实车配置了后轮转向功能/蟹行模式
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x06 && VehCfgPrmExt.CCPBytePosn2 == 0x02)
当CCP#540 != 0x02时，说明实车没有配置后轮转向功能/蟹行模式
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x06 && VehCfgPrmExt.CCPBytePosn2 != 0x02)

31.坦克调头TANK TURN
当CCP#798==0x02/0x03/0x04时，说明实车配置了坦克调头功能。
( VehCfgPrmExt.BlklDBytePosn1==0x2A && VehCfgPrmExt.CCPBytePosn8==0x02/0x03/0x04)
当CCP#798==0x01时，说明实车没有配置坦克调头功能。
( VehCfgPrmExt.BlklDBytePosn1==0x2A && VehCfgPrmExt.CCPBytePosn8==0x01)

32.D2D功能Door to Door
当CCP#829 == 0x02/0x03/0x06时，说明实车配置了D2D功能。
( VehCfgPrmExt.BlklDBytePosn1==0x2F && VehCfgPrmExt.CCPBytePosn4==0x02/0x03/0x06)
当CCP#829 != 0x02 && 0x03 && 0x06时，说明实车未配置D2D功能。
( VehCfgPrmExt.BlklDBytePosn1==0x2F && VehCfgPrmExt.CCPBytePosn4!=0x02 && 0x03 && 0x06)

33.视频教程功能AD TRAINING AND TEST(AD2T)
当CCP#836 == 0x02/0x03时，说明实车配置了智能驾驶视频教程功能。
( VehCfgPrmExt.BlklDBytePosn1==0x30 && VehCfgPrmExt.CCPBytePosn4==0x02/0x03)
当CCP#836 != 0x02 && 0x03时，说明实车未配置智能驾驶视频教程功能。

<!-- end p.63 -->

**原文：源 PDF 第 64 页**

<details><summary>展开本页原文截图</summary>

![p.64](assets/pages/p064.png)

</details>

( VehCfgPrmExt.BlklDBytePosn1==0x30 && VehCfgPrmExt.CCPBytePosn4!=0x02 && 0x03)

34.车辆动力类型PROPULSION TYPE
当CCP#13==0x01/0x80时，说明实车是燃油车或48V混动，该类车型不支持丝滑泊车模式
（VehCfgPrm.BlkIDBytePosn1 == 0x02 && VehCfgPrm.CCPBytePosn7 == 0x01/0x80）
当CCP#13==0x02/0x03/0x04/0x81时，说明实车是HEV/PHEV/BEV/REEV，该类车型可支持丝滑泊车模

式

（VehCfgPrm.BlkIDBytePosn1 == 0x02 && VehCfgPrm.CCPBytePosn7 == 0x02/0x03/0x04/0x81）

35.车辆启动模式START DEVICE
当CCP#22==0x01/0x02/0x03时，说明实车有物理启动开关（钥匙或SSB）
（VehCfgPrm.BlkIDBytePosn1 == 0x04 && VehCfgPrm.CCPBytePosn2 == 0x01/0x02/0x03）
当CCP#22==0x04时，说明实车没有物理启动开关
（VehCfgPrm.BlkIDBytePosn1 == 0x04 && VehCfgPrm.CCPBytePosn2 == 0x04）

36. Drift control 漂移功能(CC #1260)
·  当CCP#1260==0x2 || 0x3 || 0x4，说明车辆配置漂移功能

· 当CCP#1260==0x1，说明车辆未配置漂移功能
( VehCfgPrmExt2.BlklDBytePosn1==0x1 && VehCfgPrmExt2.CCPBytePosn6 ==0x1)

| 赛道功能(CC #1261 | ) |
| --- | --- |

<details><summary>该表原文裁图（p.64 · 表 1） · CSV: [下载](assets/tables/p064_t1.csv)</summary>

![表 1@p.64](assets/pages/p064_t1.png)

</details>

<!-- table ok p.64 t1 bbox=(119.16000366210938, 522.719970703125, 222.60000610351562, 541.7098999023438) -->

·  当CCP#1261==0x2 || 0x3，说明车辆配置赛道功能
( VehCfgPrmExt2.BlklDBytePosn1==0x1 && VehCfgPrmExt2.CCPBytePosn7 ==0x2 || 0x3)
· 当CCP#1261==0x1，说明车辆未配置赛道功能
( VehCfgPrmExt2.BlklDBytePosn1==0x1 && VehCfgPrmExt2.CCPBytePosn7 ==0x1)

38. Get out of stuck 脱困功能(CC #1273)
·  当CCP#1273==0x2，说明车辆配置脱困功能
( VehCfgPrmExt2.BlklDBytePosn1==0x3 && VehCfgPrmExt2.CCPBytePosn5 ==0x2)
·  当CCP#1273==0x1，说明车辆未配置脱困功能
( VehCfgPrmExt2.BlklDBytePosn1==0x3 && VehCfgPrmExt2.CCPBytePosn5 ==0x1)

<!-- end p.64 -->

**原文：源 PDF 第 65 页**

<details><summary>展开本页原文截图</summary>

![p.65](assets/pages/p065.png)

</details>

When CCP#142 == 0x80,all requirements of the automatic parking function must be realized.
( VehCfgPrm.BlkIDBytePosn1 == 0x15 && VehCfgPrm.CCPBytePosn3 == 0x80)
When CCP#142 == 0x86,all requirements of the APA and DPA function must be realized.
( VehCfgPrm.BlkIDBytePosn1 == 0x15 && VehCfgPrm.CCPBytePosn3 == 0x86)
When CCP#142 != 0x80 && 0x86,there is no need to implement the automatic parking function
 ( VehCfgPrm.BlkIDBytePosn1 == 0x15 && VehCfgPrm.CCPBytePosn3 != 0x80 && 0x86)

2.  Vehicle configuration
The software of APA shall adapt to different software parameters based on VEHICLE TYPE(CCP #1)
CAN Data：VehCfgPrm.BlkIDBytePosn1 == 0x01 && VehCfgPrm.CCPBytePosn2 == X（X is the vehicle
type）

3. RCTB Function Configuration BLIND SPOT INFORMATION SYSTEM
If CCP#152 == 0x04/0x83，the RCTB function is configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x16 && VehCfgPrm.CCPBytePosn6 == 0x04/0x83:BLIS System with
audio and CTA, for Geely)
If CCP#152 != 0x04 && 0x83，the RCTB function is not configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x16 && VehCfgPrm.CCPBytePosn6 != 0x04 && 0x83:BLIS System
with audio and CTA, for Geely)

4. RCW Function Configuration COLLISION MITIG. & WARN. REAR
If CCP#153 == 0x02，the RCW function is configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x16 && VehCfgPrm.CCPBytePosn7 == 0x02:With Rear Collision
Warning and Mitigation)
If CCP#153 != 0x02，the RCW function is not configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x16 && VehCfgPrm.CCPBytePosn7 !=0x02:With Rear Collision
Warning and Mitigation)

5.  ICC Function Configuration HIGHWAY ASSIST
If CCP#494 == 0x02/0x03，the ICC function is configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x47 && VehCfgPrm.CCPBytePosn5 == 0x02/0x03)
If CCP#494 != 0x02 && 0x03，the ICC function is not configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x47 && VehCfgPrm.CCPBytePosn5 !=0x02 && 0x03)

**表格（p.65 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.65](assets/pages/p065_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 0x02
> With Highway Assist 1: Automatic lane change assistance is not
> included, hands off is not allowed
> 0x03
> With Highway Assist 2: Automatic lane change assistance is

<!-- table degraded p.65 t1 reason=伪表头:匹配0x[0-9a-fA-F]+ llm=n -->

<!-- end p.65 -->

**原文：源 PDF 第 66 页**

<details><summary>展开本页原文截图</summary>

![p.66](assets/pages/p066.png)

</details>

**表格（p.66 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.66](assets/pages/p066_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> included, hands off is not allowed

<!-- table degraded p.66 t1 reason=伪表头:只1个非空 llm=n -->

6. ACC Function Configuration CRUISE CONTROL
If CCP#23 == 0x04，the ACC function is configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x04 && VehCfgPrm.CCPBytePosn3 == 0x04:Adaptive Cruise Control
Stop & Go Level1)
If CCP#23 != 0x04，the ACC function is not configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x04 && VehCfgPrm.CCPBytePosn3 !=0x04:Adaptive Cruise Control
Stop & Go Level1)

7.  Electric trailer function configuration TRAILER MODULE, AFTERMARKET
If CCP#211 == 0x04/0x05/x80/0x81，the electric trailer function is configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x1F && VehCfgPrm.CCPBytePosn2 == 0x04/0x05/x80/0x81)
If CCP#211 != 0x04 && 0x05 && 0x80 && 0x81，the electric trailer function is not configured for the
vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x1F && VehCfgPrm.CCPBytePosn2 !=0x04 && 0x05 && 0x80 &&
0x81)

**表格（p.66 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.66](assets/pages/p066_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 0x02
> TRailer Module 13-pos socket, Fixed towbar
> 0x03
> TRailer Module 4/7-pos socket, Fixed towbar
> 0x04
> TRailer Module 13-pos socket, Semi-el retractable towbar
> 0x05
> TRailer Module 4/7-pos socket, Semi-el retractable towbar
> 0x80
> TRailer Module 13-pos socket, Full-el retractable towbar
> 0x81
> TRailer Module 4/7-pos socket, Full-el retractable towbar
> 02/03:Secure the trailer hook

<!-- table degraded p.66 t2 reason=伪表头:匹配0x[0-9a-fA-F]+ / 空列3/5 llm=n -->

04/05:Semi-automatic electric tow hook
80/81:Fully automatic - electric trailer tow hook

8. RLSM Function Configuration RAIN SENSOR FUNCTION
If CCP#401 == 0x02/0x03，the RLSM function is configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x3A && VehCfgPrm.CCPBytePosn3 == 0x02/0x03)
If CCP#401 != 0x02 && 0x03，the RLSM function is not configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x3A && VehCfgPrm.CCPBytePosn3 !=0x02 && 0x03)

**表格（p.66 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.66](assets/pages/p066_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> Rain Sensor Function Activated By Button
> Rain Sensor Function Activated By Interval Position

<!-- table degraded p.66 t3 reason=伪表头:只1个非空 llm=n -->

<!-- end p.66 -->

**原文：源 PDF 第 67 页**

<details><summary>展开本页原文截图</summary>

![p.67](assets/pages/p067.png)

</details>

**表格（p.67 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.67](assets/pages/p067_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> Fu

<!-- table degraded p.67 t1 reason=伪表头:只1个非空 llm=n -->

( VehCfgPrm.BlkIDBytePosn1 == 0x45 && VehCfgPrm.CCPBytePosn4 == 0x02:With Front Cross Traffic
Alert)
If CCP#479 != 0x02，the FCTB function is not configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x45 && VehCfgPrm.CCPBytePosn4 !=0x02:With Front Cross Traffic
Alert)

10. AEB Function Configuration COLLISION MITIGATION SUPPORT FRONT
If CCP#146 == 0x04/0x06，the AEB function is configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x15 && VehCfgPrm.CCPBytePosn7 == 0x04/0x06)
If CCP#146 != 0x04 && 0x06，the AEB function is not configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x15 && VehCfgPrm.CCPBytePosn7 != 0x04 && 0x06)

11. STEERING WHEEL POSITION(CCP#8) Reserved

**表格（p.67 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.67](assets/pages/p067_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 0x01
> Left Hand Drive
> 0x02
> Right Hand Drive

<!-- table degraded p.67 t2 reason=伪表头:匹配0x[0-9a-fA-F]+ llm=n -->

·  APA lateral control should configure according to this configuration. (Reserved)
·  APA HMI interface should symmetrical display according to this parameter. (Reserved)
CAN Data：VehCfgPrm.BlkIDBytePosn1 == 0x02 && VehCfgPrm.CCPBytePosn2 == X（X is the vehicle
left and right rudder type）

12. TYRE DIMENSION（CC#17）Tire size
APA's software needs to adapt different software parameters according to different tire sizes, tire size
data can be referred to TYRE DIMENSION（CC#17）
CAN Data：VehCfgPrm.BlkIDBytePosn1 == 0x03 && VehCfgPrm.CCPBytePosn4 == X（X is the Tire
size）

13. TYRE ROLLING CIRCUMFERENCE(CC#18) Tyre circumference
 APA's software needs to adapt different software parameters according to different tire girth, tire girth
data can be referred to TYRE ROLLING CIRCUMFERENCE(CC#18)
CAN Data：VehCfgPrm.BlkIDBytePosn1 == 0x03 && VehCfgPrm.CCPBytePosn5 == X（X is the Tyre
circumference）

14. PEB Function Configuration PARKING ASSISTANCE SUPPORT PEB

<!-- end p.67 -->

**原文：源 PDF 第 68 页**

<details><summary>展开本页原文截图</summary>

![p.68](assets/pages/p068.png)

</details>

If CCP#495 ==0x02，the PEB function is configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x47 && VehCfgPrm.CCPBytePosn6 == 0x02：With PEB(PARKING
EMERGENCY BRAKE) )
If CCP#495 != 0x02，the PEB function is not configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x47 && VehCfgPrm.CCPBytePosn6 != 0x02：With PEB(PARKING
EMERGENCY BRAKE) )

15. HDC Function Configuration HILL DESCENT CONTROL
If CCP#53 == 0x02，the HDC function is configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x08 && VehCfgPrm.CCPBytePosn5 == 0x02：Hill Descent Control)
If CCP#53 != 0x02，the HDC function is not configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x08 && VehCfgPrm.CCPBytePosn5 != 0x02：Hill Descent Control)

16. BUMPER TYPES（CC#139）
Bumper type

**表格（p.68 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.68](assets/pages/p068_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> Standard front bumper
> R-design front bumper
> Kinetic front bumper
> Inscription front bumper
> Low front bumper

<!-- table degraded p.68 t1 reason=伪表头:只1个非空 llm=n -->

BUMPER TYPES（CCP#139） affects ultrasonic calibration
CCP#139 Bumper type affects ultrasonic calibration
CAN Data：VehCfgPrm.BlkIDBytePosn1 == 0x14 && VehCfgPrm.CCPBytePosn7 == X（X is the Bumper
type）

17. Rearview mirror folding function configuration REAR WIEW MIRRORS,OUTER
If CCP#156 == 0x02/0x03/0x81/0x82，the Rearview mirror folding function is configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x17 && VehCfgPrm.CCPBytePosn3 == 0x02/0x03/0x81/0x82)
If CCP#156 != 0x02 && 0x03 && 0x81 && 0x82，the Rearview mirror folding function is not configured
for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x17 && VehCfgPrm.CCPBytePosn3 != 0x02 && 0x03 && 0x81 &&
0x82)

**表格（p.68 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.68](assets/pages/p068_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 0x01
> Without retractable mirrors
> 0x02
> Retractable Rear View Mirrors

<!-- table degraded p.68 t2 reason=伪表头:匹配0x[0-9a-fA-F]+ / 空列3/5 llm=n -->

<!-- end p.68 -->

**原文：源 PDF 第 69 页**

<details><summary>展开本页原文截图</summary>

![p.69](assets/pages/p069.png)

</details>

**表格（p.69 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.69](assets/pages/p069_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 0x80
> Without retractable mirrors and without electric
> defroster
> 0x03
> Retractable Rear View Frameless Mirrors
> 0x81
> Retractable Rear View Mirrors without electric
> defroster
> 0x82
> Retractable Rear View Mirrors with driver side electric
> defroster

<!-- table degraded p.69 t1 reason=伪表头:只1个非空 / 空列3/5 llm=n -->

18. IMU SENSOR CONFIGURATION（CC#409）

**表格（p.69 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.69](assets/pages/p069_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> IMU with 2 DOF (lat. acc. / yaw rate )
> IMU with 5 DOF (long. acc. / lat. acc. / heave acc. / yaw rate / Roll rate)
> IMU with 3 DOF (long. acc. / lat. acc. / yaw rate)
> IMU with 6 DOF (long. acc. / lat. acc. / heave acc. / yaw rate / roll rate / pitch
> rate)

<!-- table degraded p.69 t2 reason=伪表头:只1个非空 llm=n -->

If this CCP == 0x02 || 0x04, this vehicle is equipped with 5 DOF/ 6 DOF IMU, the signal
"AgDataRawSafe", "ADataRawSafe" and "AsyDataWithCmpSafe" shall be sent out.
If this CCP == 0x03 , this vehicle is equipped with 3 DOF, the signal "ADataRawSafe" and
"AsyDataWithCmpSafe" shall be sent out.
CAN Data：VehCfgPrm.BlkIDBytePosn1 == 0x3B && VehCfgPrm.CCPBytePosn4 == X（X is the value of
 CCP#409）

19. APA calibration parameters need to be suitable for different models, tire sizes, powertrains, etc.
After the final software freezes, PAS uses the corresponding calibration parameters according to the
received vehicle parameters to ensure the normal function of APA.

20. Air suspension configuration AIR SUSPENSION
If CCP#58 != 0x01，the Air suspension function is configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x09 && VehCfgPrm.CCPBytePosn3 != 0x01：Without air suspension)
If CCP#58 == 0x01，the Air suspension function is not configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x09 && VehCfgPrm.CCPBytePosn3 == 0x01：Without air suspension)

21. E-CALL function configuration ASSISTANCE SERVICES
If CCP#77 == 0x02/0x80/0x81/0x8C，the E-CALL function is configured for the vehicle
 ( VehCfgPrm.BlkIDBytePosn1 == 0x0B && VehCfgPrm.CCPBytePosn8 == 0x02/0x80/0x81/0x8C)
If CCP#77 != 0x02 && 0x80 && 0x81 && 0x8C，the E-CALL function is not configured for the vehicle

<!-- end p.69 -->

**原文：源 PDF 第 70 页**

<details><summary>展开本页原文截图</summary>

![p.70](assets/pages/p070.png)

</details>

( VehCfgPrm.BlkIDBytePosn1 == 0x0B && VehCfgPrm.CCPBytePosn8 != 0x02 && 0x80 && 0x81 &&
0x8C)

22. Car wash mode function configuration Car wash mode
If CCP#614 == 0x02，the Car wash mode function is configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x10 && VehCfgPrmExt.CCPBytePosn6 == 0x02：Car wash mode)
If CCP#614 != 0x02，the Car wash mode function is not configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x10 && VehCfgPrmExt.CCPBytePosn6 != 0x02：Car wash mode)

23. RPA function configuration RPA TYPE
当CCP#640 ==0x02/0x04/0x05/0x06时，the RPA function is configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x14 && VehCfgPrmExt.CCPBytePosn4 == 0x02/0x04/0x05/0x06)
当CCP#640 != 0x02 && 0x04 && 0x05 && 0x06时，the RPA function is not configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x14 && VehCfgPrmExt.CCPBytePosn4 != 0x02 && 0x04 && 0x05
&& 0x06)

24. HPA function configuration AVP TYPE
If CCP#639 ==0x06，the HPA function is configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x14 && VehCfgPrmExt.CCPBytePosn3 == 0x06)
If CCP#639 != 0x06，the HPA function is not configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x14 && VehCfgPrmExt.CCPBytePosn3 != 0x06)

25. HPA-max function configuration AVP TYPE
If CCP#639 ==0x08，the HPA-max function is configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x14 && VehCfgPrmExt.CCPBytePosn3 == 0x08)
If CCP#639 != 0x08，the HPA-max function is not configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x14 && VehCfgPrmExt.CCPBytePosn3 != 0x08)

26. C-NOA function configuration Commute NOA (Navigation On Assist)
If CCP#784 ==0x02/0x03，the C-NOA function is configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x28 && VehCfgPrmExt.CCPBytePosn8 == 0x02/0x03)
If CCP#784 != 0x02 && 0x03，the C-NOA function is not configured for the vehicle

<!-- end p.70 -->

**原文：源 PDF 第 71 页**

<details><summary>展开本页原文截图</summary>

![p.71](assets/pages/p071.png)

</details>

( VehCfgPrmExt.BlkIDBytePosn1 == 0x28 && VehCfgPrmExt.CCPBytePosn8 != 0x02 && 0x03)

27. MAI function configuration Misoperation acceleration Inhibition
If CCP#783 ==0x02，the MAI function is configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x28 && VehCfgPrmExt.CCPBytePosn7 == 0x02)
If CCP#783 != 0x02，the MAI function is not configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x28 && VehCfgPrmExt.CCPBytePosn7 != 0x02)

28. RSA function configuration Remote Control Vehicle
If CCP#773 ==0x03/0x04，the RSA function is configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x27 && VehCfgPrmExt.CCPBytePosn4 == 0x03/0x04)
If CCP#773 != 0x03 && 0x04，the RSA function is not configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x27 && VehCfgPrmExt.CCPBytePosn4 != 0x03 && 0x04)

29. RVM function configuration Remote Control Vehicle
If CCP#773 ==0x02/0x04，the RVM function is configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x27 && VehCfgPrmExt.CCPBytePosn4 == 0x02/0x04)
If CCP#773 != 0x02 && 0x04，the RVM function is not configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x27 && VehCfgPrmExt.CCPBytePosn4 != 0x02 && 0x04)

30.Rear wheel steering function configuration STEERING ASSIST
If CCP#540 ==0x02，the Rear wheel steering function is configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x06 && VehCfgPrmExt.CCPBytePosn2 == 0x02)
If CCP#540 != 0x02，the Rear wheel steering function is not configured for the vehicle
 ( VehCfgPrmExt.BlkIDBytePosn1 == 0x06 && VehCfgPrmExt.CCPBytePosn2 != 0x02)

31. TANK TURN
When CCP#798==0x02/0x03/0x04, it indicates that the actual vehicle is equipped with the tank U-turn
function.
( VehCfgPrmExt.BlklDBytePosn1==0x2A && VehCfgPrmExt.CCPBytePosn8==0x02/0x03/0x04)
When CCP#798==0x01, it indicates that the actual vehicle is not equipped with the tank U-turn function.
( VehCfgPrmExt.BlklDBytePosn1==0x2A && VehCfgPrmExt.CCPBytePosn8==0x01)

32.D2D function: Door to Door
When CCP#829 == 0x02/0x03/0x06, it indicates that the actual vehicle is equipped with the D2D
function.

<!-- end p.71 -->

**原文：源 PDF 第 72 页**

<details><summary>展开本页原文截图</summary>

![p.72](assets/pages/p072.png)

</details>

( VehCfgPrmExt.BlklDBytePosn1==0x2F && VehCfgPrmExt.CCPBytePosn4==0x02/0x03/0x06)
When CCP#829! When the value is 0x02 && 0x03 && 0x06, it indicates that the actual vehicle is not
equipped with the D2D function.
( VehCfgPrmExt.BlklDBytePosn1==0x2F && VehCfgPrmExt.CCPBytePosn4! =0x02 && 0x03 && 0x06)

33. Video Tutorial Function AD TRAINING AND TEST(AD2T)
When CCP#836 == 0x02/0x03, it indicates that the actual vehicle is equipped with the intelligent driving
video tutorial function.
( VehCfgPrmExt.BlklDBytePosn1==0x30 && VehCfgPrmExt.CCPBytePosn4==0x02/0x03)
When CCP#836! When the number is 0x02 && 0x03, it indicates that the actual vehicle is not equipped
with the intelligent driving video tutorial function.
( VehCfgPrmExt.BlklDBytePosn1==0x30 && VehCfgPrmExt.CCPBytePosn4! =0x02 && 0x03)

34. Vehicle power TYPE: PROPULSION TYPE
When CCP#13==0x01/0x80, it indicates that the actual vehicle is a fuel vehicle or a 48V hybrid. This
type of vehicle does not support the smooth parking mode
( VehCfgPrm.BlkIDBytePosn1 == 0x02 && VehCfgPrm.CCPBytePosn7 == 0x01/0x80)
When CCP#13==0x02/0x03/0x04/0x81, it indicates that the actual vehicle is a HEV/PHEV/BEV/REEV,
and this type of vehicle can support the smooth parking mode
( VehCfgPrm.BlkIDBytePosn1 == 0x02 && VehCfgPrm.CCPBytePosn7 == 0x02/0x03/0x04/0x81)

35. Vehicle START mode START DEVICE
When CCP#22==0x01/0x02/0x03, it indicates that the actual vehicle has a physical start switch (key or
SSB).
( VehCfgPrm.BlkIDBytePosn1 == 0x04 && VehCfgPrm.CCPBytePosn2 == 0x01/0x02/0x03)
When CCP#22==0x04, it indicates that the actual vehicle does not have a physical start switch
( VehCfgPrm.BlkIDBytePosn1 == 0x04 && VehCfgPrm.CCPBytePosn2 == 0x04)

36.Drift control Drift Function (CC #1260
When CCP#1260 equals 0x2, 0x3, and 0x4, it indicates that the vehicle is equipped with a drift function
( VehCfgPrmExt2.BlklDBytePosn1==0x1 && VehCfgPrmExt2.CCPBytePosn6 ==0x2 || 0x3 || 0x4)
When CCP#1260==0x1, it indicates that the vehicle is not equipped with the drift function
(VehCfgPrmExt2.BlklDBytePosn1==0x1 && VehCfgPrmExt2.CCPBytePosn6 ==0x1)

37.Track control (CC #1261)
When CCP#1261==0x2/0x3, it indicates that the vehicle is equipped with a track function

<!-- end p.72 -->

#### 651140 v1a1 VMM

#### 653678 v3a4 Dock Bar

> **需求 `651140`** · 版本 `v1a1` · 起始于 p.73

| 字段 | 值 |
| --- | --- |
| 标题 | VMM |
| Purpose | L2_VMM-10V |
| Verification Method | Test |
| Legacy ID | — |

> **需求 `653678`** · 版本 `v3a4` · 起始于 p.73

| 字段 | 值 |
| --- | --- |
| 标题 | Dock Bar |
| Purpose | L2_Dock Bar-10V |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 73 页**

<details><summary>展开本页原文截图</summary>

![p.73](assets/pages/p073.png)

</details>

( VehCfgPrmExt2.BlklDBytePosn1==0x1 && VehCfgPrmExt2.CCPBytePosn7 ==0x2 || 0x3)
When CCP#1261==0x1, it indicates that the vehicle is not equipped with the track function
( VehCfgPrmExt2.BlklDBytePosn1==0x1 && VehCfgPrmExt2.CCPBytePosn7 ==0x1)

38.Get out of stuck Function (CC #1273)

When CCP#1273==0x2, it indicates that the vehicle is equipped with an escape function

( VehCfgPrmExt2.BlklDBytePosn1==0x3 && VehCfgPrmExt2.CCPBytePosn5 ==0x2)

When CCP#1273==0x1, it indicates that the vehicle is not equipped with the escape function

( VehCfgPrmExt2.BlklDBytePosn1==0x3 && VehCfgPrmExt2.CCPBytePosn5 ==0x1)

VMM working conditions in APA function
The APA funtion is work in Usage mode == driving and Car mode== Normal
APA功能仅在 Usage mode == driving 和Car mode == normal的条件下工作。
( VehModMngtGlbSafe1.UsgModSts == 0xD:Driving && VehModMngtGlbSafe1
.CarModSts1 ==0x0:Normal).

CarModSts1==Normal  Factory   Transport  Crash  Dyno

Abandoned  Inactive  Convenience  Active  Driving

   No  NO  No  No  Yes  No  No  No  No

·  当CCP#774 ==0x02 || 0x03（以太网通讯），在APA泊车功能开启后，车机需监控APA功能状态机
  ADStateService. ADSTSFeatureStatus. IdtADState.FeatureState.ApaState和挡位信号DrvgDirDes，并对dock
  栏状态控制（置灰与不置灰），ASM子系统不再发送Dock置灰与清除置灰信号。

<!-- end p.73 -->

#### 652548 v3a6a1 Non-inductive Park_Ethernet

> **需求 `652548`** · 版本 `v3a6a1` · 起始于 p.74

| 字段 | 值 |
| --- | --- |
| 标题 | Non-inductive Park_Ethernet |
| Purpose | Capsule component and AVM interface enable the APA function |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 74 页**

<details><summary>展开本页原文截图</summary>

![p.74](assets/pages/p074.png)

</details>

·  When CCP#774 ==0x02/0x03 (Ethernet communication), after the APA parking function is enabled, Car
   machine need monitor APA functional state machine ADStateService. ADSTSFeatureStatus. IdtADState
  .FeatureState.ApaState andDrvgDirDes block a signal, and the state of the dock bar control (grey and did not
  ash), The ASM subsystem no longer sends signals for Dock graying and clearing graying.

·  当CCP#774 ==0x04（CAN通讯），在APA泊车功能开启后，车机需监控APA功能状态机
   DrvrAsscSysSts和挡位信号DrvgDirDes，并对dock栏状态控制（置灰与不置灰），ASM子系统不再发送
  Dock置灰与清除置灰信号。
·  When CCP#774 ==0x04 (CAN communication), after the APA parking function is enabled, the vehicle's
  infotainment system needs to monitor the APA function status machine DrvrAsscSysSts and the gear signal
  DrvgDirDes, and control the dock bar status (gray or non-gray). The ASM subsystem no longer sends signals
  for Dock graying and clearing graying.

**表格（p.74 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.74](assets/pages/p074_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v3a6a1 change log:
> 1  、状态栏胶囊组件普通（常显）状态：（  1  ）  IHU  无泊车应用开启
> LSDA,TBA,RPA,RSPA,RPP,HPA,HPA-MAX  功能未显示视频流  PrkgImgDispReq != 0x01 &&
> 0x03 &&0x04 && 0x05 && 0x06 && 0x07 && 0x08 && 0x09  更新为  LSDA  功能：
> LoSpdAndTrkBckSysSts==0x00  、  TBA  功能：  TBASysSts==0x00  、  RPA  功能：
> PrkgAssiSysRemPrkgSts==0x00  、  RSPA  功能：  PrkgAssiSysRemPrkgSts==0x00  、  HPA  功
> 能：  VehHomePrkgSysSts==0x00  、  HPA-MAX  功能：  VehHomePrkgSysSts==0x00
> 2  、状态栏胶囊组件高亮请求状态：  (3)IHU  无泊车应用开启
> LSDA,TBA,RPA,RSPA,RPP,HPA,HPA-MAX  功能未显示视频流  PrkgImgDispReq != 0x01 &&
> 0x03 &&0x04 && 0x05 && 0x06 && 0x07 && 0x08 && 0x09  更新为  LSDA  功能：
> LoSpdAndTrkBckSysSts==0x00  、  TBA  功能：  TBASysSts==0x00  、  RPA  功能：
> PrkgAssiSysRemPrkgSts==0x00  、  RSPA  功能：  PrkgAssiSysRemPrkgSts==0x00  、  HPA  功
> 能：  VehHomePrkgSysSts==0x00  、  HPA-MAX  功能：  VehHomePrkgSysSts==0x00
> 3  、状态栏胶囊组件隐藏状态：（  1  ）  IHU  有其他泊车应用开启
> LSDA,TBA,RPA,RSPA,RPP,HPA,HPA-MAX  功能显示视频流  PrkgImgDispReq = 0x01 &&
> 0x03 &&0x04 && 0x05 && 0x06 && 0x07 && 0x08 && 0x09  更新为  LSDA  功能：
> LoSpdAndTrkBckSysSts !=0x00  、  TBA  功能：  TBASysSts !=0x00  、  RPA  功能：
> PrkgAssiSysRemPrkgSts !=0x00  、  RSPA  功能：  PrkgAssiSysRemPrkgSts !=0x00  、  HPA  功
> 能：  VehHomePrkgSysSts !=0x00  、  HPA-MAX  功能：  VehHomePrkgSysSts !=0x00

<!-- table degraded p.74 t1 reason=伪表头:匹配== / 长度P75=1042 / 格数稀疏2<8.0 llm=n -->

**表格（p.74 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.74](assets/pages/p074_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 1.  当  ASM  检测到同时满足以下条件，需要给  HMI  子系统发送车机界面显示  APA  功能状态栏胶囊组件普通
> （常显）状态请求  ADStateService  .  ADSTSFeatureStatus  .  IdtADState  .FeatureState.PrkgBtnStsDispFloat  == 0x0
> （具体样式见  UI  ）
> （  1  ）  IHU  无泊车应用开启，如：
> APA  ：  DrvrAsscSysSts  = 0x00
> AVM  功能：  MonrSysSts  !=0x03
> LSDA  功能：  LoSpdAndTrkBckSysSts  ==0x00

<!-- table degraded p.74 t2 reason=伪表头:只1个非空 llm=n -->

TBA功能： TBASysSts==0x00

<!-- end p.74 -->

**原文：源 PDF 第 75 页**

<details><summary>展开本页原文截图</summary>

![p.75](assets/pages/p075.png)

</details>

RPA功能： PrkgAssiSysRemPrkgSts==0x00
   RSPA功能： PrkgAssiSysRemPrkgSts==0x00
   HPA功能： VehHomePrkgSysSts==0x00
   HPA-MAX功能： VehHomePrkgSysSts==0x00
   PDC： PrkgDstCtrlSts!= 0x02 && 0x03 && 0x04 && 0x09
  蟹行模式： CrabMovModSts!=0x01 && 0x02 && 0x03
  坦克掉头： TankTurnModSts!=0x01 && 0x02 && 0x03

（2）当前为R挡（ DrvgDirDes=0x01）且车速 VehSpdLgt≤11kph或，（非R挡且车速 VehSpdLgt  ≤30kph）

**表格（p.75 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.75](assets/pages/p075_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 2.  当  ASM  检测到同时满足以下条件，需要给  HMI  子系统发送车机界面显示  APA  功能状态栏胶囊组件高亮请
> 求  ADStateService  .  ADSTSFeatureStatus  .  IdtADState  .FeatureState.PrkgBtnStsDispFloat  == 0x03  （具体样式见
> UI  ）
> （  1  ）后台搜到可泊车位  OR  上次功能退出后的记忆车位有效  OR  满足泊出意图
> （  2  ）满足  VMM  电源模式（  VehModMngtGlbSafe1  .  UsgModSts == 0xD:Driving &&  VehModMngtGlbSafe1

<!-- table degraded p.75 t1 reason=伪表头:只1个非空 llm=n -->

**表格（p.75 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.75](assets/pages/p075_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> PrkgBtnStsDispFloat  == 0x03  （具体样式见

<!-- table degraded p.75 t2 reason=伪表头:匹配== llm=n -->

.CarModSts1 ==0x0:Normal）

（3）IHU无泊车应用开启，如：
   APA： DrvrAsscSysSts = 0x00
   AVM功能： MonrSysSts!=0x03

   LSDA功能： LoSpdAndTrkBckSysSts==0x00
   TBA功能： TBASysSts==0x00
   RPA功能： PrkgAssiSysRemPrkgSts==0x00
   RSPA功能： PrkgAssiSysRemPrkgSts==0x00
   HPA功能： VehHomePrkgSysSts==0x00
   HPA-MAX功能： VehHomePrkgSysSts==0x00
   PDC： PrkgDstCtrlSts!= 0x02 && 0x03 && 0x04 && 0x09
  蟹行模式： CrabMovModSts!=0x01 && 0x02 && 0x03
  坦克掉头： TankTurnModSts!=0x01 && 0x02 && 0x03

（4）满足APA功能自检条件

**表格（p.75 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.75](assets/pages/p075_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 3.  当  ASM  检测到满足以下任一条件，需要给  HMI  子系统发送车机界面显示  APA  功能状态栏胶囊组件隐藏请
> 求  ADStateService  .  ADSTSFeatureStatus  .  IdtADState  .FeatureState.PrkgBtnStsDispFloat == 0x00  （具体样式见
> UI  ）
> （  1  ）  IHU  有其他泊车应用开启，如：
> APA  ：  DrvrAsscSysSts  != 0x00
> AVM  功能：  MonrSysSts  =0x03
> LSDA  功能：  LoSpdAndTrkBckSysSts  !=0x00

<!-- table degraded p.75 t3 reason=伪表头:只1个非空 llm=n -->

**表格（p.75 · 表 4）· 复杂表以原文裁图呈现**

![表 4@p.75](assets/pages/p075_t4.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> PrkgBtnStsDispFloat == 0x00  （具体样式见

<!-- table degraded p.75 t4 reason=伪表头:匹配== llm=n -->

TBA功能： TBASysSts !=0x00
RPA功能： PrkgAssiSysRemPrkgSts !=0x00

<!-- end p.75 -->

**原文：源 PDF 第 76 页**

<details><summary>展开本页原文截图</summary>

![p.76](assets/pages/p076.png)

</details>

RSPA功能： PrkgAssiSysRemPrkgSts !=0x00
HPA功能： VehHomePrkgSysSts !=0x00
HPA-MAX功能： VehHomePrkgSysSts !=0x00

**表格（p.76 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.76](assets/pages/p076_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> PDC  ：  PrkgDstCtrlSts  = 0x02 && 0x03 && 0x04 && 0x09
> 蟹行模式：  CrabMovModSts  =0x01 && 0x02 && 0x03
> 坦克掉头：  TankTurnModSts  =0x01 && 0x02 && 0x03
> （  2  ）当前为（  R  挡且车速＞  11kph  ）或，（非  R  挡且车速＞  30kph  ）
> 注：当  ASM  子系统收到用户点击  状态栏胶囊组件  信号  DrvrAsscSysBtn
> 符合进入条件，则显示  APA  视频流，若不符合，则提示相应故障文言。

<!-- table degraded p.76 t1 reason=伪表头:只1个非空 llm=n -->

4.ASM检测到AVM功能开启后且同时满足以下条件，并同步请求将AVM界面的APA切换按键高亮

g

（1）满足VMM电源模式（ VehModMngtGlbSafe1.UsgModSts == 0xD:Driving && VehModMngtGlbSafe1
.CarModSts1 ==0x0:Normal）

（2）满足APA功能开启自检条件
（3）{ ASM检测到满足泊入逻辑&（后台搜到可泊车位||存在记忆车位）} || ASM检测到满足泊出

  逻辑

5.识别用户泊入意图推荐使用自动泊车，ASM检测到AVM功能开启（ MonrSysSts==0x03）后且同时满足以下条件

时，ASM向HMI发送信号（ ADStateService. ADSTSFeatureStatus. IdtADState
.FeatureState.PrkgActivePush==0x03），此时，HMI会将AVM界面的APA开关置为呼吸闪烁状态。
5.1车辆R挡 DrvgDirDes==0x01
5.2满足APA功能开启自检条件
5.3车尾和已释放车位外侧边线的夹角在30°~90°（TBD）之间
5.4根据后轮轨迹线判断的泊入意图车位距后轴中心5米（TBD）范围内
5.5满足以下任一条件时：

**表格（p.76 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.76](assets/pages/p076_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 轨迹线延伸线只对应到一个
> 判定对该车位
> 垂直  /  水平画线车
> 位
> 可泊车位
> 有泊入意图，
> 且用户开启  APA
> 功能须把该车
> 位置为推荐目
> 标车位
> 垂直画线车位
> 1.  轨迹线延伸线对应到两个可
> 判定对  1  号车位
> 泊车位
> 有泊入意图，
> 2.A  为  1  号车位与轨迹线延伸
> 且用户开启  APA
> 线重叠区域
> 功能须把该车
> 位置为推荐目
> 3.B  为  2  号车位与轨迹线延伸
> 线重叠区域
> 标车位

<!-- table degraded p.76 t2 reason=格数稀疏8<9.0 llm=n -->

<!-- end p.76 -->

**原文：源 PDF 第 77 页**

<details><summary>展开本页原文截图</summary>

![p.77](assets/pages/p077.png)

</details>

**表格（p.77 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.77](assets/pages/p077_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 4.A  ＞  B
> 垂直划线车位
> 1.  轨迹线延伸线对应到两个可
> 判定对  2  号车位
> 泊车位
> 有泊入意图，
> 2.A  为  1  号车位与轨迹线延伸
> 且用户开启  APA
> 线重叠区域
> 功能须把该车
> 位置为推荐目
> 3.B  为  2  号车位与轨迹线延伸
> 线重叠区域
> 标车位
> 4.A  ＜  B
> 垂直划线车位
> 1.  轨迹线延伸线对应到两个可
> 判定对  1  号车位
> 泊车位
> 有泊入意图，
> 2.A  为  1  号车位与轨迹线延伸
> 且用户开启  APA
> 线重叠区域
> 功能须把该车
> 位置为推荐目
> 3.B  为  2  号车位与轨迹线延伸
> 线重叠区域
> 标车位
> 4.A  ＝  B  ，且  1  号车位距离自车
> 后轴中心位置更近
> 水平划线车位
> 1.  轨迹线延伸线对应到两个可
> 判定对  2  号车位
> 泊车位
> 有泊入意图，
> 2.2  号车位距离自车后轴中心
> 且用户开启  APA
> 位置更远
> 功能须把该车
> 位置为推荐目
> 标车位
> 垂直空间车位
> 轨迹线延伸线对应到一个可
> 判定对该车位
> 泊车位
> 有泊入意图，
> 且用户开启  APA
> 功能须把该车
> 位置为推荐目
> 标车位
> 水平空间车位
> 轨迹线延伸线对应到一个可
> 判定对该车位
> 泊车位
> 有泊入意图，
> 且用户开启  APA
> 功能须把该车
> 位置为推荐目
> 标车位
> 注：斜列车位同垂直车位

<!-- table degraded p.77 t1 reason=伪表头:只1个非空 llm=n -->

<!-- end p.77 -->

**原文：源 PDF 第 78 页**

<details><summary>展开本页原文截图</summary>

![p.78](assets/pages/p078.png)

</details>

Eng:
1.When ASM detects that the following conditions are met simultaneously, Need to send HMI subsystem car
machine interface shows APA function status bar capsule component (often show) ordinary state request
ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. PrkgBtnStsDispFloat == 0x01 (For specific
styles, see UI)
(1) The IHU non-parking application is enabled, such as:
APA: DrvrAsscSysSts = 0x00
AVM Function: MonrSysSts! =0x03
LSDA, associates, RPA, RSPA, RPP, HPA, HPA - MAX function not shown streaming video PrkgImgDispReq! =
0x01 && 0x03 && 0x04 && 0x05 && 0x06 && 0x07 && 0x08 && 0x09
PDC: PrkgDstCtrlSts! = 0x02 && 0x03 && 0x04 && 0x09
CrabMovModSts! =0x01 && 0x02 && 0x03
TankTurn: TankTurnModSts! =0x01 && 0x02 && 0x03
(2) Currently in R gear (DrvgDirDes=0x01) and the vehicle speed VehSpdLgt≤11kph or, (not in R gear and the
vehicle speed VehSpdLgt≤ 30kph)

2. When ASM detects that the following conditions are met simultaneously, Need send HMI subsystem car machine
interface components according to APA function status bar capsule highlighting request ADStateService.
ADSTSFeatureStatus. IdtADState. FeatureState. PrkgBtnStsDispFloat = = 0x03 (For specific styles, see UI)
(1) The backend searches for available parking Spaces OR the memory parking Spaces after the last function exit
are valid OR meet the parking intention
(2) meet the VMM power mode (VehModMngtGlbSafe1. UsgModSts = = 0 xd: Driving && VehModMngtGlbSafe1.
CarModSts1 = = 0 x0: Normal)
(3) The IHU non-parking application is enabled, such as:
APA: DrvrAsscSysSts = 0x00
AVM Function: MonrSysSts! =0x03
LSDA, associates, RPA, RSPA, RPP, HPA, HPA - MAX function not shown streaming video PrkgImgDispReq! =
0x01 && 0x03 && 0x04 && 0x05 && 0x06 && 0x07 && 0x08 && 0x09
PDC: PrkgDstCtrlSts! = 0x02 && 0x03 && 0x04 && 0x09
CrabMovModSts! =0x01 && 0x02 && 0x03
TankTurn: TankTurnModSts! =0x01 && 0x02 && 0x03
(4) Meet the self-check conditions for APA functions

3. When ASM detects that any of the following conditions are met, Need to send HMI subsystem car machine
interface shows APA function components to hide status bar capsule request ADStateService.
ADSTSFeatureStatus. IdtADState. FeatureState. PrkgBtnStsDispFloat = = 0x00 (For specific styles, see UI)
(1) IHU has other parking applications enabled, such as:
APA: DrvrAsscSysSts! = 0x00
AVM function: MonrSysSts=0x03

<!-- end p.78 -->

#### 1042380 v2a1 Non-inductive Park_CAN

> **需求 `1042380`** · 版本 `v2a1` · 起始于 p.79

| 字段 | 值 |
| --- | --- |
| 标题 | Non-inductive Park_CAN |
| Purpose | Capsule component and AVM interface enable the APA function |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 79 页**

<details><summary>展开本页原文截图</summary>

![p.79](assets/pages/p079.png)

</details>

LSDA, associates, RPA, RSPA, RPP, HPA, HPA - MAX function display video streaming PrkgImgDispReq = 0 x01
&& 0 x03 && 0 x04 && 0 x05 && 0 x06 && 0 x07 && 0x08 && 0x09
PDC: PrkgDstCtrlSts= 0x02 && 0x03 && 0x04 && 0x09
CrabMovModSts= 0x01&&0x02&&0x03
TankTurn: TankTurnModSts= 0x01&&0x02&&0x03
(2) Currently in (R gear with vehicle speed > 11kph) or (non-R gear with vehicle speed > 30kph)
Note: When the ASM subsystem receives the user's click on the capsule component signal
DrvrAsscSysBtnPush=0x09 in the status bar, it must perform a self-check to enable the function. If the entry
conditions are met, the APA video stream will be displayed; if not, the corresponding fault text will be prompted.

4.ASM detects that the AVM function is enabled and simultaneously meets the following conditions And a
synchronous request to AVM interface of APA switch button highlighted ADStateService. ADSTSFeatureStatus.
IdtADState. FeatureState. PrkgActivePush = = 0 x02:
(1) meet the VMM power mode (VehModMngtGlbSafe1. UsgModSts = = 0 xd: Driving && VehModMngtGlbSafe1.
CarModSts1 = = 0 x0: Normal)
(2) Meet the self-check conditions for enabling the APA function
(3) {ASM detects that the parking logic is met & (Available parking Spaces are found in the background → memory
parking Spaces exist)}} ASM detects that the parking logic is met Logic

5. Identify the user's parking intention and recommend the use of automatic parking. When ASM detects that the
AVM function is enabled （ AVMWorkingStatusSrv. AVMMonrSysSts. IdtAVMMonrSysSts. MonrSysSts==0x03）and

simultaneously meets the following conditions, ASM send signals to the HMI ADStateService. ADSTSFeatureStatus
.PrkgActivePush==0x03, at this point, the HMI of AVM interface APA switch shine for breathing condition, and
according to classical Chinese: "a suitable parking space, if want to parking, please click to"
5.1 Vehicle R gear DrvgDirDes==0x01
5.2 Meet the self-check conditions for enabling the APA function
The Angle between the rear of the vehicle and the outer edge line of the released parking space is between 30° and
90° (TBD)
5.4 The intended parking space determined based on the rear wheel track line is within 5 meters (TBD) from the
center of the rear axle

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

1.当ASM检测到同时满足以下条件，需要给HMI子系统发送车机界面显示 APA功能状态栏胶囊组件普通

<!-- end p.79 -->

**原文：源 PDF 第 80 页**

<details><summary>展开本页原文截图</summary>

![p.80](assets/pages/p080.png)

</details>

**表格（p.80 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.80](assets/pages/p080_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> == 0x01  （具体样式见  UI  ）

<!-- table degraded p.80 t1 reason=伪表头:匹配== llm=n -->

（1）IHU无泊车应用开启，如：
   APA： DrvrAsscSysSts = 0x00
   AVM功能： MonrSysSts!=0x03

   LSDA功能： LoSpdAndTrkBckSysSts==0x00
   TBA功能： TBASysSts==0x00
   RPA功能： PrkgAssiSysRemPrkgSts==0x00
   RSPA功能： PrkgAssiSysRemPrkgSts==0x00
   HPA功能： VehHomePrkgSysSts==0x00
   HPA-MAX功能： VehHomePrkgSysSts==0x00
   PDC： PrkgDstCtrlSts!= 0x02 && 0x03 && 0x04 && 0x09
  蟹行模式： CrabMovModSts!=0x01 && 0x02 && 0x03
  坦克掉头： TankTurnModSts!=0x01 && 0x02 && 0x03

（2）当前为R挡（ DrvgDirDes=0x01）且车速 VehSpdLgt≤11kph或，（非R挡且车速 VehSpdLgt  ≤30kph）

**表格（p.80 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.80](assets/pages/p080_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 2.  当  ASM  检测到同时满足以下条件，需要给  HMI  子系统发送车机界面显示  APA  功能状态栏胶囊组件高亮请
> 求  PrkgBtnStsDispFloat  == 0x03  （具体样式见  UI  ）
> （  1  ）后台搜到可泊车位  OR  上次功能退出后的记忆车位有效  OR  满足泊出意图
> （  2  ）满足  VMM  电源模式（  VehModMngtGlbSafe1  .  UsgModSts == 0xD:Driving &&  VehModMngtGlbSafe1

<!-- table degraded p.80 t2 reason=伪表头:只1个非空 llm=n -->

.CarModSts1 ==0x0:Normal）

（3）IHU无泊车应用开启，如：
   APA： DrvrAsscSysSts = 0x00
   AVM功能： MonrSysSts!=0x03

   LSDA功能： LoSpdAndTrkBckSysSts==0x00
   TBA功能： TBASysSts==0x00
   RPA功能： PrkgAssiSysRemPrkgSts==0x00
   RSPA功能： PrkgAssiSysRemPrkgSts==0x00
   HPA功能： VehHomePrkgSysSts==0x00
   HPA-MAX功能： VehHomePrkgSysSts==0x00
   PDC： PrkgDstCtrlSts!= 0x02 && 0x03 && 0x04 && 0x09
  蟹行模式： CrabMovModSts!=0x01 && 0x02 && 0x03
  坦克掉头： TankTurnModSts!=0x01 && 0x02 && 0x03

（4）满足APA功能自检条件

**表格（p.80 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.80](assets/pages/p080_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 3.  当  ASM  检测到满足以下任一条件，需要给  HMI  子系统发送车机界面显示  APA  功能状态栏胶囊组件隐藏请
> 求  PrkgBtnStsDispFloat  == 0x00  （具体样式见  UI  ）
> （  1  ）  IHU  有其他泊车应用开启，如：
> APA  ：  DrvrAsscSysSts  != 0x00

<!-- table degraded p.80 t3 reason=伪表头:只1个非空 llm=n -->

<!-- end p.80 -->

**原文：源 PDF 第 81 页**

<details><summary>展开本页原文截图</summary>

![p.81](assets/pages/p081.png)

</details>

AVM功能： MonrSysSts=0x03

LSDA功能： LoSpdAndTrkBckSysSts !=0x00
TBA功能： TBASysSts !=0x00
RPA功能： PrkgAssiSysRemPrkgSts !=0x00
RSPA功能： PrkgAssiSysRemPrkgSts !=0x00
HPA功能： VehHomePrkgSysSts !=0x00
HPA-MAX功能： VehHomePrkgSysSts !=0x00

**表格（p.81 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.81](assets/pages/p081_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> PDC  ：  PrkgDstCtrlSts  = 0x02 && 0x03 && 0x04 && 0x09
> 蟹行模式：  CrabMovModSts  =0x01 && 0x02 && 0x03
> 坦克掉头：  TankTurnModSts  =0x01 && 0x02 && 0x03
> （  2  ）当前为（  R  挡且车速＞  11kph  ）或，（非  R  挡且车速＞  30kph  ）
> 注：当  ASM  子系统收到用户点击  状态栏胶囊组件  信号  DrvrAsscSysBtn
> 符合进入条件，则显示  APA  视频流，若不符合，则提示相应故障文言。

<!-- table degraded p.81 t1 reason=伪表头:只1个非空 llm=n -->

4.ASM检测到AVM功能开启后且同时满足以下条件，并同步请求将AVM界面的APA切换按键高亮

PrkgActivePush==0x02：

（1）满足VMM电源模式（ VehModMngtGlbSafe1.UsgModSts == 0xD:Driving && VehModMngtGlbSafe1
.CarModSts1 ==0x0:Normal）

（2）满足APA功能开启自检条件
（3）{ ASM检测到满足泊入逻辑&（后台搜到可泊车位||存在记忆车位）} || ASM检测到满足泊出

  逻辑

5.识别用户泊入意图推荐使用自动泊车，ASM检测到AVM功能开启（ MonrSysSts==0x03）后且同时满足以下条件
时，ASM须向HMI发送信号 PrkgActivePush==0x04，此时，HMI会将AVM界面的APA开关置为呼吸闪烁状态，并且

显示文言：“有合适停车位，若要泊车请点击前往”
5.1车辆R挡 DrvgDirDes==0x01
5.2满足APA功能开启自检条件
5.3车尾和已释放车位外侧边线的夹角在30°~90°（TBD）之间
5.4根据后轮轨迹线判断的泊入意图车位距后轴中心5米（TBD）范围内
5.5满足以下任一条件时：

**表格（p.81 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.81](assets/pages/p081_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 轨迹线延伸线只对应到一个
> 判定对该车位
> 垂直  /  水平画线车
> 位
> 可泊车位
> 有泊入意图，
> 且用户开启  APA
> 功能须把该车
> 位置为推荐目
> 标车位

<!-- table degraded p.81 t2 reason=格数稀疏4<4.8 llm=n -->

<!-- end p.81 -->

**原文：源 PDF 第 82 页**

<details><summary>展开本页原文截图</summary>

![p.82](assets/pages/p082.png)

</details>

**表格（p.82 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.82](assets/pages/p082_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 垂直画线车位
> 1.  轨迹线延伸线对应到两个可
> 判定对  1  号车位
> 泊车位
> 有泊入意图，
> 2.A  为  1  号车位与轨迹线延伸
> 且用户开启  APA
> 线重叠区域
> 功能须把该车
> 位置为推荐目
> 3.B  为  2  号车位与轨迹线延伸
> 线重叠区域
> 标车位
> 4.A  ＞  B
> 垂直划线车位
> 1.  轨迹线延伸线对应到两个可
> 判定对  2  号车位
> 泊车位
> 有泊入意图，
> 2.A  为  1  号车位与轨迹线延伸
> 且用户开启  APA
> 线重叠区域
> 功能须把该车
> 位置为推荐目
> 3.B  为  2  号车位与轨迹线延伸
> 线重叠区域
> 标车位
> 4.A  ＜  B
> 垂直划线车位
> 1.  轨迹线延伸线对应到两个可
> 判定对  1  号车位
> 泊车位
> 有泊入意图，
> 2.A  为  1  号车位与轨迹线延伸
> 且用户开启  APA
> 线重叠区域
> 功能须把该车
> 位置为推荐目
> 3.B  为  2  号车位与轨迹线延伸
> 线重叠区域
> 标车位
> 4.A  ＝  B  ，且  1  号车位距离自车
> 后轴中心位置更近
> 水平划线车位
> 1.  轨迹线延伸线对应到两个可
> 判定对  2  号车位
> 泊车位
> 有泊入意图，
> 2.2  号车位距离自车后轴中心
> 且用户开启  APA
> 位置更远
> 功能须把该车
> 位置为推荐目
> 标车位
> 垂直空间车位
> 轨迹线延伸线对应到一个可
> 判定对该车位
> 泊车位
> 有泊入意图，
> 且用户开启  APA
> 功能须把该车
> 位置为推荐目
> 标车位

<!-- table degraded p.82 t1 reason=格数稀疏20<26.0 llm=n -->

<!-- end p.82 -->

**原文：源 PDF 第 83 页**

<details><summary>展开本页原文截图</summary>

![p.83](assets/pages/p083.png)

</details>

| 水平空间车位 | &nbsp; | 轨迹线延伸线对应到一个可 泊车位 | 判定对该车位 有泊入意图， 且用户开启APA 功能须把该车 位置为推荐目 标车位 |
| --- | --- | --- | --- |
| 注：斜列车位同垂直车位 | &nbsp; | &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.83 · 表 1） · CSV: [下载](assets/tables/p083_t1.csv)</summary>

![表 1@p.83](assets/pages/p083_t1.png)

</details>

<!-- table ok p.83 t1 bbox=(46.379998207092285, 130.2799326578776, 554.3999786376953, 250.71994018554688) -->

<!-- end p.83 -->

#### 652551 v3a9a1 Parking in and out of logical determination

> **需求 `652551`** · 版本 `v3a9a1` · 起始于 p.84

| 字段 | 值 |
| --- | --- |
| 标题 | Parking in and out of logical determination |
| Purpose | — |
| Verification Method | — |
| Legacy ID | — |

**原文：源 PDF 第 84 页**

<details><summary>展开本页原文截图</summary>

![p.84](assets/pages/p084.png)

</details>

3. When ASM detects that any of the following conditions are met, it needs to send a request to the HMI subsystem
for the capsule component to hide the APA function status bar on the vehicle interface: PrkgBtnStsDispFloat ==
0x00 (for specific styles, see UI).
(1) IHU has other parking applications enabled, such as:
APA: DrvrAsscSysSts! = 0x00
AVM function: MonrSysSts=0x03
LSDA, associates, RPA, RSPA, RPP, HPA, HPA - MAX function display video streaming PrkgImgDispReq = 0 x01
&& 0 x03 && 0 x04 && 0 x05 && 0 x06 && 0 x07 && 0x08 && 0x09
PDC: PrkgDstCtrlSts= 0x02 && 0x03 && 0x04 && 0x09
CrabMovModSts= 0x01&&0x02&&0x03
TankTurn: TankTurnModSts= 0x01&&0x02&&0x03
(2) Currently in (R gear with vehicle speed > 11kph) or (non-R gear with vehicle speed > 30kph)
Note: When the ASM subsystem receives the user's click on the capsule component signal
DrvrAsscSysBtnPush=0x09 in the status bar, it must perform a self-check to enable the function. If the entry
conditions are met, the APA video stream will be displayed; if not, the corresponding fault text will be prompted.

4.ASM detects that the AVM function is enabled and simultaneously meets the following conditions, and
synchronously requests to highlight the APA switch key on the AVM interface PrkgActivePush==0x02:
(1) meet the VMM power mode (VehModMngtGlbSafe1. UsgModSts = = 0 xd: Driving && VehModMngtGlbSafe1.
CarModSts1 = = 0 x0: Normal)
(2) Meet the self-check conditions for enabling the APA function
(3) {ASM detects that the parking logic is met & (Available parking Spaces are found in the background → memory
parking Spaces exist)}} ASM detects that the parking logic is met Logic

5. To identify the user's parking intention, it is recommended to use automatic parking. When ASM detects that the
AVM function is enabled (MonrSysSts==0x03) and simultaneously meets the following conditions, ASM must send
a signal PrkgActivePush==0x04 to the HMI. At this point, The HMI will set the APA switch on the AVM interface to
the breathing flashing state and display the text: "Suitable parking Spaces are available. If you want to park, please
click to Go."

5.1 Vehicle R gear DrvgDirDes==0x01
5.2 Meet the self-check conditions for enabling the APA function
5.3 The Angle between the rear of the vehicle and the outer edge line of the released parking space is between 30°
and 90° (TBD)

**表格（p.84 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.84](assets/pages/p084_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 新增对空间车位和指尖泊车车位框的定义：
> v3a9a1 change log:
> 注：

<!-- table degraded p.84 t1 reason=伪表头:匹配change\s*log llm=n -->

<!-- end p.84 -->

**原文：源 PDF 第 85 页**

<details><summary>展开本页原文截图</summary>

![p.85](assets/pages/p085.png)

</details>

**表格（p.85 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.85](assets/pages/p085_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 1  、空间车位泊入或指尖泊车完成后，  ASM  需要记忆此次泊入的  “  虚拟车位框  ”  ；
> 2  、泊出时的车位定义为：上一次泊入时所判定的  “  虚拟车位框  ”  。

<!-- table degraded p.85 t1 reason=伪表头:只1个非空 llm=n -->

1. 当ASM检测到满足APA功能激活条件时，须进一步结合如下条件判断是进入泊入功能还是泊出功能：
1.1 非指尖泊车逻辑中，当满足以下条件时，即认为满足泊出意图：
1.1.1 当处于划线车位（垂直、水平、斜列）、机械车位场景时，若满足以下所有条件，则判定满足泊出意图：
（1）车长方向：自车车辆中心在车位内（可标定）
（2）车宽方向：自车 2/3 车宽在车位内(可标定)
（3）自车车身相对车位夹角在-30°~30°内（可标定）
1.1.2 当处于空间车位（垂直、水平）场景时，若满足以下所有条件，则判定满足泊出意图：
（1）上一次泊入是通过自动泊车/遥控泊车完成泊入
（2）车长方向：自车车辆中心在车位内（可标定）
（3）车宽方向：自车 2/3 车宽在车位内(可标定)
（4）自车车身相对车位夹角在-30°~30°内（可标定）

1.2 在指尖泊车逻辑中，当满足以下所有条件时，则判定满足泊出意图：
1.2.1 上次使用指尖泊车泊入了车位
1.2.2 车辆与泊入时APA划定的“虚拟车位线”之间的位姿关系满足以下三个条件：
（1）车长方向：自车车辆中心在车位内（可标定）
（2）车宽方向：自车 2/3 车宽在车位内(可标定)
（3）自车车身相对车位夹角在-30°~30°内（可标定）

1.3 在不满足1.1和1.2的条件时，则认为满足泊入意图。

注：

1、空间车位泊入或指尖泊车完成后，ASM需要记忆此次泊入的“虚拟车位框”；
2、泊出时的车位定义为：上一次泊入时所判定的“虚拟车位框”。

<!-- end p.85 -->

#### 659329 v1a4 Air suspension requirements

> **需求 `659329`** · 版本 `v1a4` · 起始于 p.86

| 字段 | 值 |
| --- | --- |
| 标题 | Air suspension requirements |
| Purpose | Air suspension requirements |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 86 页**

<details><summary>展开本页原文截图</summary>

![p.86](assets/pages/p086.png)

</details>

(3) The Angle between the vehicle body and the parking space is within -30° to 30° (adjustable).
1.1.2 When in a spatial parking space (vertical or horizontal) scenario, if all of the following conditions are met, it is
determined that the intention to park out is satisfied:
(1) The last parking was completed through automatic parking/remote parking
(2) Vehicle length direction: The center of the self-propelled vehicle is within the parking space (can be marked)
(3) Vehicle width direction: 2/3 of the vehicle width is within the parking space (can be calibrated)
(4) The Angle between the vehicle body and the parking space is within -30° to 30° (adjustable).

1.2 In the fingertip parking logic, when all of the following conditions are met, it is determined that the intention to
park out is satisfied:
1.2.1 Last time I parked in a space using fingertip parking
1.2.2 The pose relationship between the vehicle and the "virtual parking space line" delineated by APA at the time of
parking meets the following three conditions:
(1) Vehicle length direction: The center of the self-propelled vehicle is within the parking space (can be marked)
(2) Vehicle width direction: Two-thirds of the vehicle's width is within the parking space (can be calibrated)
(3) The Angle between the vehicle body and the parking space is within -30° to 30° (adjustable).

1.3 When the conditions of 1.1 and 1.2 are not met, it is considered that the mooring intention is satisfied.

·  当CCP#774 ==0x02 || 0x03（以太网通讯）且配置空气悬架，须实现以下需求：

<!-- end p.86 -->

**原文：源 PDF 第 87 页**

<details><summary>展开本页原文截图</summary>

![p.87](assets/pages/p087.png)

</details>

1.当APA状态机处于非Off状态（ADStateService. ADSTSFeatureStatus. IdtADState
.FeatureState.ApaState!=0x00）时，ASM须持续发送空气悬架锁定请求（SuspLockReq=0x01），在Off状
态下，清除该请求（SuspLockReq=0x00）

注：激活APA功能时，因为自检未通过状态机从Off跳Failure的情况下，不需要发送空气悬架锁定请求

2.不同空气悬架高度下，APA功能的性能表现需一致。

·  当CCP#774 ==0x04（CAN通讯）且配置空气悬架，须实现以下需求：

1.当APA状态机处于非Off状态（DrvrAsscSysSts!=0x00）时，ASM须持续发送空气悬架锁定请求（
SuspLockReq=0x01），在Off状态下，清除该请求（SuspLockReq=0x00）

注：激活APA功能时，因为自检未通过状态机从Off跳Failure的情况下，不需要发送空气悬架锁定请求

2.不同空气悬架高度下，APA功能的性能表现需一致。

Eg:

·  When CCP#774 ==0x02/03(Ethernet communication) and an air suspension is configured (for details, see
  651068), the following requirements must be met:
1. When APA state machine is in the Off state ( ADStateService. ADSTSFeatureStatus. IdtADState
.FeatureState.ApaState !=0x00), ASM must continuously send air suspension lock requests ( SuspLockReq=0x01),
and in the Off state, clear this request ( SuspLockReq=0x00).
Note: When the APA function is activated, if the state machine jumps from Off to Failure due to a failed self-check,
there is no need to send an air suspension lock request
2. The performance of APA function should be consistent under different air suspension heights.

·  When CCP#774 ==0x04(CAN communication) and an air suspension is configured (for details, see 651068),
  the following requirements must be met:
1. When APA state machine is in the Off state ( DrvrAsscSysSts !=0x00), ASM must continuously send air
suspension lock requests ( SuspLockReq=0x01), and in the Off state, clear this request ( SuspLockReq=0x00).
Note: When the APA function is activated, if the state machine jumps from Off to Failure due to a failed self-check,
there is no need to send an air suspension lock request
2. The performance of APA function should be consistent under different air suspension heights.

 659425 v5a6a1  Setting item switch [CS Released]

**表格（p.87 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.87](assets/pages/p087_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v5a6a1 change log:
> 1  、更新泊车速度模式切换按键信号由
> ADUserSettingService.ADUserSettingSts.IdtADUSItems.PrkgSpdReq  更新为
> ADUserSettingService.ADUserSettingSts.IdtADUSItems.[Key,Value]  ，并增加设置按键字段
> 为  PrkgSpdReq  ，  Key  取值为  76  。

<!-- table degraded p.87 t1 reason=伪表头:匹配change\s*log llm=n -->

<!-- end p.87 -->

#### 659425 v5a6a1 Setting item switch

> **需求 `659425`** · 版本 `v5a6a1` · 起始于 p.88

| 字段 | 值 |
| --- | --- |
| 标题 | Setting item switch |
| Purpose | Setting item switch |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 88 页**

<details><summary>展开本页原文截图</summary>

![p.88](assets/pages/p088.png)

</details>

泊车速度模式切换按键设置项需求：

1.驾驶员点击开关，HMI子系统向ASM发送相应开关的请求信号
2.ASM收到请求信号执行相应的逻辑，设置项中的开关需要下电记忆。
·  当CCP#774 ==0x02 || 0x03（以太网通讯），须实现以下需求：

| 开关 | 驾驶员点击开关HMI向ASM发送的信号 | ASM向HMI反馈的 信号 | 备注 |
| --- | --- | --- | --- |
| 泊车速度模式切 换按键 | ADUserSettingService. ADUserSettingSts. IdtADUSItems.[Key,Value] | / | ASM不做反馈 |

<details><summary>该表原文裁图（p.88 · 表 1） · CSV: [下载](assets/tables/p088_t1.csv)</summary>

![表 1@p.88](assets/pages/p088_t1.png)

</details>

<!-- table ok p.88 t1 bbox=(43.690909298983485, 276.8399353027344, 533.0399780273438, 335.2799377441406) -->

注：设置按键字段为PrkgSpdReq，Key取值为76

  xx.PrkgSpdReq == 0 Smooth priority
  xx.PrkgSpdReq == 1 Efficiency priority

  （默认为效率优先）

·  当CCP#774 ==0x04（CAN通讯），须实现以下需求：

| 开关 | 驾驶员点击开关HMI向ASM发送的 信号 | ASM向HMI反馈的信号 | 备注 |
| --- | --- | --- | --- |
| 泊车速度模式切 换按键 | PrkgSpdReq | / | 该按键模式车机周期发 送，ASM不做反馈 |

<details><summary>该表原文裁图（p.88 · 表 2） · CSV: [下载](assets/tables/p088_t2.csv)</summary>

![表 2@p.88](assets/pages/p088_t2.png)

</details>

<!-- table ok p.88 t2 bbox=(43.690909298983485, 460.679931640625, 538.3200073242188, 519.1199340820312) -->

注：PrkgSpdReq==0x01Smooth priority
  PrkgSpdReq==0x02 Efficiency priority

  （默认为效率优先）

<!-- end p.88 -->

#### 677163 v4a5a1 APA Video Stream Display Content Requirement

> **需求 `677163`** · 版本 `v4a5a1` · 起始于 p.89

| 字段 | 值 |
| --- | --- |
| 标题 | APA Video Stream Display Content Requirement |
| Purpose | APA Video Stream Display Content Requirements |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 89 页**

<details><summary>展开本页原文截图</summary>

![p.89](assets/pages/p089.png)

</details>

note：xx.PrkgSpdReq == 0 Smooth priority
  xx.PrkgSpdReq == 1 Efficiency priority

   （The default is efficiency first）

·  When CCP#774 ==0x04(CAN communication), the following requirements must be achieved:

note：PrkgSpdReq==0x01Smooth priority
  PrkgSpdReq==0x02 Efficiency priority

   （The default is efficiency first）

**表格（p.89 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.89](assets/pages/p089_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v4a5a1 change log:
> 删除：【环视接在  ADCU  下，由  ADCU  发出这些信息】
> 1.  当  APA  功能开启后，  ASM  拼接子系统或  ASM  还原世界须显示以下内容：
> 1.1  轨迹线（  ASM  拼接子系统显示在单视图和俯视图上，逻辑与  AVM  一致）
> 1.2 PDC  报警色块（逻辑与  AVM  一致）
> （  1  ）当有虚拟视图时，  ASM  还原世界在虚拟视图上显示  PDC  报警色块。
> （  2  ）当没有虚拟视图时，  ASM  拼接子系统在俯视图上显示  PDC  报警色块。
> 1.3  雷达距离值（逻辑与  AVM  一致）
> （  1  ）当有虚拟视图时，  ASM  还原世界在虚拟视图上显示雷达距离值。
> （  2  ）当没有虚拟视图时，  ASM  拼接子系统在俯视图上显示雷达距离值。
> 1.4  车模联动（显示在俯视图，逻辑与  AVM  一致）
> 1.5  俯视图车模底部的盲区（逻辑与  AVM  一致）
> （  1  ）  ASM  拼接子系统须将俯视图车模底部的盲区依据实景进行实时填充。
> （  2  ）若车辆点火后行驶的距离不足以填充底部盲区，则在行驶约一个车身长度的距离后逐
> 步填充。

<!-- table degraded p.89 t1 reason=伪表头:匹配change\s*log / 长度P75=449 / 格数稀疏2<6.4 llm=n -->

1.当APA处于Active状态（不包括握手成功但还未松开刹车）时，ASM子系统须向 HMI 子系统发送以下显示

内容信号（显示效果，具体以 UE/UI 为准）：

·  当CCP#774 ==0x02 || 0x03（以太网通讯），须实现以下需求：

1.1 虚拟视图界面显示内容：
1.1.1 针对车机实现渲染的虚拟视图项目：
（1）全路径规划进度条（注：①泊车全流程进度条的计算方式为已行驶路径距离（ ADPlanningService.

<!-- end p.89 -->

**原文：源 PDF 第 90 页**

<details><summary>展开本页原文截图</summary>

![p.90](assets/pages/p090.png)

</details>

ADPlanningInf. IdtADPlanning.PlanningTrajectory.ParkInTrajReDistance） / 泊入车位整体需要行驶的距离（
ADPlanningService. ADPlanningInf. IdtADPlanning.PlanningTrajectory.ParkInTrajDistance），该部分由DHU计算；
②若涉及路径重规划，则泊入车位整体需要行驶的距离进行更新。）

（2）单步剩余距离值（ ADPlanningService. ADPlanningInf. IdtADPlanning
.PlanningTrajectory.ParkInTrajReDistance）
1.1.2 针对 ASM 子系统实现渲染的虚拟视图项目：
（1）全路径规划进度条（注：①泊车全流程进度条的计算方式为已行驶路径距离（ ADPlanningService.

ADPlanningInf..IdtADPlanning.PlanningTrajectory.ParkInTrajReDistance） / 泊入车位整体需要行驶的距离（
ADPlanningService. ADPlanningInf..IdtADPlanning.PlanningTrajectory.ParkInTrajDistance），该部分由DHU计算；
②若涉及路径重规划，则泊入车位整体需要行驶的距离进行更新。）

（2）单步剩余距离值（ ADPlanningService. ADPlanningInf..IdtADPlanning
.PlanningTrajectory.ParkInTrajReDistance）
（3）挡位（ DrvgDirDes）
1.2 俯视图界面显示内容：
（1）单次路径规划终点位置示意图
（2）终点车位位置

·  当CCP#774 ==0x04（CAN通讯），须实现以下需求：

1.1 虚拟视图界面显示内容：
1.1.1 针对车机实现渲染的虚拟视图项目：
（1）全路径规划进度条 PrkgProgsDisp!= 0x00（注：①泊车全流程进度条的计算方式为已行驶路径距离 / 泊入车

位整体需要行驶的距离，该部分由DHU计算；②若涉及路径重规划，则泊入车位整体需要行驶的距离进行更新。）

（2）单步剩余距离值 PrkgRemainDstDisp!= 0xFF

1.1.2 针对 ASM 子系统实现渲染的虚拟视图项目：
（1）全路径规划进度条 PrkgProgsDisp!= 0x00（注：①泊车全流程进度条的计算方式为已行驶路径距离 / 泊入车

位整体需要行驶的距离，该部分由DHU计算；②若涉及路径重规划，则泊入车位整体需要行驶的距离进行更新。）

（2）单步剩余距离值 PrkgRemainDstDisp!= 0xFF

（3）挡位（ DrvgDirDes）
1.2 俯视图界面显示内容：
（1）单次路径规划终点位置示意图
（2）终点车位位置

2.当APA功能输出视频流后，如果接收到RCTA子系统发送的信号RctaIndcnLe == 0x1 || 0x3，APA界面的
俯视图车模左后方需要显示RCTA报警条纹(具体参考UI)；如果接收到RCTA子系统发送的信号RctaIndcnRi
== 0x1 ||0x3，APA界面的俯视图车模右后方需要显示RCTA报警条纹(具体参考UI)。
 注： RctaIndcnLe == 0x1/ RctaIndcnRi== 0x1表示一级报警，需要在俯视图区域叠加一级报警条纹；

<!-- end p.90 -->

**原文：源 PDF 第 91 页**

<details><summary>展开本页原文截图</summary>

![p.91](assets/pages/p091.png)

</details>

RctaIndcnLe == 0x3/ RctaIndcnRi== 0x3表示二级报警，需要在俯视图区域叠加二级报警条纹(一级/二级报
警条纹具体参考UI)。

3.APA功能存在白天、黑夜两种UI主题显示需求。具体显示及切换逻辑如下：

4.当 ASM 检测到车机设置项中单位转换为英制时，须对界面内显示的数字进行公英制单位转换：
4.1 公制单位 km/h，转换为英制单位 mph，转换公式：1 mph=1 km/h×1.61 并向上取整
4.2 公制单位 m，转换为英制单位 ft，转换公式：1 ft=1 m×0.3，四舍五入后保留小数点后一位
4.3 公制单位 cm，转换为英制单位 in，转换公制：1 in=1 cm*2.54，四舍五入后保留小数点后一位

<!-- end p.91 -->

**原文：源 PDF 第 92 页**

<details><summary>展开本页原文截图</summary>

![p.92](assets/pages/p092.png)

</details>

(3) Gear DrvgDirDes

·  When CCP#774 ==0x04(CAN communication), the following requirements must be achieved:
1.1 Projects for implementing virtual view rendering for HMI:
(1) Full-path planning progress bar PrkgProgsDisp!= 0x00(Note: The calculation of the progress bar to have driven

path distance  / Anchored into the parking space overall need to driving distance , if involved in path planning, the
anchored into the parking space overall need update driving distance)
(2) step remaining distance PrkgRemainDstDisp!= 0xFF

Note: (1) The accuracy of the single-step residual distance value is 0.1m
1.2 Projects implementing virtual view Rendering for ASM:
(1) Full-path planning progress bar PrkgProgsDisp!= 0x00(Note:Parking the calculation of the progress bar to have

driven path distance  / Anchored into the parking space overall need to driving distance , if involved in path
planning, the anchored into the parking space overall need update driving distance)
(2) step remaining distance PrkgRemainDstDisp!= 0xFF

(3) Gear DrvgDirDes

2.When the APA function outputs the video stream ( PrkgImgDispReq == 0x02: DisplayAPA), if the signal
RctaIndcnLe == 0x1 || 0x3 sent by the RCTA subsystem is received, the top view of the APA interface
needs to display the RCTA alarm stripe behind the left of the model (see UI for details); If the signal
RctaIndcnRi== 0x1 ||0x3 is received from the RCTA subsystem, the top view of the APA interface needs
to display the RCTA alarm stripe behind the right of the model (see UI for details).
  note: RctaIndcnLe == 0x1/ RctaIndcnRi== 0x1 indicates a level 1 alarm, which needs to be
superimposed on the top view area. RctaIndcnLe == 0x3/ RctaIndcnRi== 0x3 indicates a Level 2 alarm,
which needs to be superimposed in the top view area (Level 1 / Level 2 alarm fringe refer to UI for
details).
3.APA functions have two UI theme display requirements, day and night. The specific display and
switching logic is as follows:

**表格（p.92 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.92](assets/pages/p092_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> Signal
> Theme
> HmiThemeModReq  == 0x01[Day]
> Day theme
> Or
> HmiThemeModReq  == 0x02[Auto] and  TwliBriSts
> ==0x01[Day]
> HmiThemeModReq  == 0x00[Night]
> Night theme
> Or
> HmiThemeModReq  == 0x02[Auto] and  TwliBriSts  ==
> 0x00[Night]

<!-- table degraded p.92 t1 reason=格数稀疏6<6.8 llm=n -->

<!-- end p.92 -->

#### 677219 v13a1 No-Resident Button & Interface_Ethernet

#### 677219 自定义泊车按键

> **需求 `677219`** · 版本 `v13a1` · 起始于 p.93

| 字段 | 值 |
| --- | --- |
| 标题 | No-Resident Button & Interface_Ethernet |
| Purpose | No-Resident Button & Interface_Ethernet |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 93 页**

<details><summary>展开本页原文截图</summary>

![p.93](assets/pages/p093.png)

</details>

4. When ASM detects that the units in the vehicle's system Settings have been converted to imperial, the numbers
displayed in the interface must be converted to metric and imperial units:
4.1 The metric unit km/h is converted to the imperial unit mph. The conversion formula is: 1 mph=1 km/h×1.61 and
rounded up
4.2 The metric unit m is converted to the imperial unit ft. The conversion formula is: 1 ft=1 m×0.3, rounded to one
decimal place
4.3 Metric unit cm, converted to imperial unit in, metric conversion: 1 in=1 cm*2.54, rounded to one decimal place

**表格（p.93 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.93](assets/pages/p093_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v13a1 change log:
> 内容更新：  XX.ApaSlelectedDirectionType=1[  垂直前左  ]/3[  垂直向右  ]/4[  垂直后左  ]/6[  垂直后
> 右  ]/7[  水平向左  ]/8[  水平向左  ]/2[  垂直向前  ]/5[  垂直向后  ]  ，根据此信号显示对应的可用车位。
> （有几个车位可用，  ADCU  会发几组数据）更新为
> XX.ApaSlelectedDirectionType=1[  垂直前左  ]/3[  垂直向右  ]/4[  垂直后左  ]/6[  垂直后右  ]/7[  水平向
> 左  ]/8[  水平向右  ]/2[  垂直向前  ]/5[  垂直向后  ]  ，根据此信号显示对应的可用车位。

<!-- table degraded p.93 t1 reason=伪表头:匹配change\s*log / 格数稀疏2<2.2 llm=n -->

泊入：

1、开始泊车按键显示逻辑（ASM子系统须根据车型是否有海外销售的项目（包括既有海外又有国内销售
的项目），按照如下不同逻辑实现"开始泊车"按键显示状态。）

| 对于无海外销售的项目，当APA在Searching状态， | 车辆处于静止，且（P挡/Autohold/踩刹车/保 |
| --- | --- |

<details><summary>该表原文裁图（p.93 · 表 2） · CSV: [下载](assets/tables/p093_t2.csv)</summary>

![表 2@p.93](assets/pages/p093_t2.png)

</details>

<!-- table ok p.93 t2 bbox=(64.35999806722005, 459.7199300130208, 533.0399780273438, 478.85994720458984) -->

| 压）状态 | ，且ASM接收到HMI子系统发送的目标车位信号 |
| --- | --- |

<details><summary>该表原文裁图（p.93 · 表 3） · CSV: [下载](assets/tables/p093_t3.csv)</summary>

![表 3@p.93](assets/pages/p093_t3.png)

</details>

<!-- table ok p.93 t3 bbox=(46.19999694824219, 478.85994720458984, 322.20001220703125, 498.2399444580078) -->

| ， | 或，ASM检测到有默认目标车位后： |
| --- | --- |

<details><summary>该表原文裁图（p.93 · 表 4） · CSV: [下载](assets/tables/p093_t4.csv)</summary>

![表 4@p.93](assets/pages/p093_t4.png)

</details>

<!-- table ok p.93 t4 bbox=(166.6800079345703, 498.2399444580078, 339.05999755859375, 517.0799357096354) -->

· 在路径规划期间或所有路径规划失败时，ASM给HMI子系统发送开始泊车按键置灰（ADStateService.

   ADSTSFeatureStatus. IdtADState.FeatureState.StartParkButtonState = 0x01）的请求；
· 当路径规划成功后，ASM给HMI子系统发送开始泊车按键可选（ADStateService. ADSTSFeatureStatus.

  IdtADState.FeatureState.StartParkButtonState = 0x00）的请求；

1.2 当不满足1.1条件时，ASM给HMI子系统发送开始泊车按键隐藏（ADStateService. ADSTSFeatureStatus.

IdtADState.FeatureState.StartParkButtonState = 0x02）的请求；

| 对于有海外销售的项目（包括既有海外又有国内销售的项目），当APA在Searching状态， | 车辆处于 |
| --- | --- |

<details><summary>该表原文裁图（p.93 · 表 5） · CSV: [下载](assets/tables/p093_t5.csv)</summary>

![表 5@p.93](assets/pages/p093_t5.png)

</details>

<!-- table ok p.93 t5 bbox=(64.35999806722005, 650.5799560546875, 544.4400024414062, 669.6599273681641) -->

| 静止，且踩刹车状态 | ，且ASM接收到HMI子系统发送的目标车位信号 |
| --- | --- |

<details><summary>该表原文裁图（p.93 · 表 6） · CSV: [下载](assets/tables/p093_t6.csv)</summary>

![表 6@p.93](assets/pages/p093_t6.png)

</details>

<!-- table ok p.93 t6 bbox=(46.19999694824219, 669.6599273681641, 378.4199981689453, 689.0399627685547) -->

| ， | 或，ASM检测到有默认目标车位后： |
| --- | --- |

<details><summary>该表原文裁图（p.93 · 表 7） · CSV: [下载](assets/tables/p093_t7.csv)</summary>

![表 7@p.93](assets/pages/p093_t7.png)

</details>

<!-- table ok p.93 t7 bbox=(270.9599914550781, 689.0399627685547, 444.5999755859375, 707.8799235026041) -->

· 在路径规划期间或所有路径规划失败时，ASM给HMI子系统发送开始泊车按键置灰（ADStateService.

   ADSTSFeatureStatus. IdtADState.FeatureState.StartParkButtonState = 0x01）的请求；
· 当路径规划成功后，ASM给HMI子系统发送开始泊车按键可选（ADStateService. ADSTSFeatureStatus.

  IdtADState.FeatureState.StartParkButtonState = 0x00）的请求；

<!-- end p.93 -->

**原文：源 PDF 第 94 页**

<details><summary>展开本页原文截图</summary>

![p.94](assets/pages/p094.png)

</details>

1.4 当不满足1.3条件时，ASM给HMI子系统发送开始泊车按键隐藏（ADStateService. ADSTSFeatureStatus.

IdtADState.FeatureState.StartParkButtonState = 0x02）的请求；

2、离车泊入按键显示逻辑

2.1.当APA处于泊入的Active状态，且保持踩刹车使车辆处于静止状态（从PreActive跳转至Active后一直保持踩刹车
动作），ASM给HMI发送离车泊入按键可选的请求（ ADStateService. ADSTSFeatureStatus. IdtADState

**表格（p.94 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.94](assets/pages/p094_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 2.2.  当  APA  处于  Searching  状态  &  车辆处于静止  &  （车辆处于  P  挡  \|\|Autohold\|\|  踩刹车  \|\|  保压）状态  &  （  ASM  接收到  HMI  子
> 系统  发送的目标车位信号  ADUserOperationService  .  ADUOSelectedSlotIdInf  .IdtADUOSelectedSlotId  =X  \|\| ASM  检测
> 到有默认目标车位）后：

<!-- table degraded p.94 t1 reason=伪表头:匹配\\\|\\\| llm=n -->

**表格（p.94 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.94](assets/pages/p094_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 在路径规划期间  \|\|  所有路径规划失败时，  ASM  给  HMI  子系统  发送离车泊入按键置灰的请求  （

<!-- table degraded p.94 t2 reason=伪表头:匹配\\\|\\\| llm=n -->

ADSTSFeatureStatus. IdtADState.FeatureState.StartReParkButtonState = 0x01）；

| 当路径规划成功后，ASM给HMI | 子系统 | 发送离车泊入按键可选的请求（ |
| --- | --- | --- |

<details><summary>该表原文裁图（p.94 · 表 3） · CSV: [下载](assets/tables/p094_t3.csv)</summary>

![表 3@p.94](assets/pages/p094_t3.png)

</details>

<!-- table ok p.94 t3 bbox=(63.71999867757162, 356.2079345703125, 378.5799967447917, 375.3359436035156) -->

IdtADState.FeatureState.StartReParkButtonState = 0x02）；

2.3.当APA从Active跳转到Suspend状态时，ASM给HMI子系统发送离车泊入按键置灰的请求（ADStateService.

ADSTSFeatureStatus. IdtADState.FeatureState.StartReParkButtonState = 0x01）。

24.当APA处于Suspend状态且所有中断条件均已恢复，ASM子系统须发送离车泊入按键可选的信号（
ADStateService. ADSTSFeatureStatus. IdtADState.FeatureState.StartReParkButtonState = 0x02）。

**表格（p.94 · 表 4）· 复杂表以原文裁图呈现**

![表 4@p.94](assets/pages/p094_t4.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 2.5.  当不满足条件  2.1  、  2.2  、  2.3  时，  ASM  给  HMI  子系统  发送离车泊入按键隐藏的需求  （
> ADSTSFeatureStatus  .  IdtADState  .FeatureState  .  StartReParkButtonState = 0x00  ）。

<!-- table degraded p.94 t4 reason=伪表头:匹配^\s*\d+[、)\.] llm=n -->

**表格（p.94 · 表 5）· 复杂表以原文裁图呈现**

![表 5@p.94](assets/pages/p094_t5.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 2.6.  若未配置  RPA  的车型（  CCP#640 = 01  或  07  ），  ASM  子系统给  HMI  子系统发送不显示  “  离车泊入  ”  按键的信号  （

<!-- table degraded p.94 t5 reason=伪表头:匹配^\s*\d+[、)\.] llm=n -->

ADStateService. ADSTSFeatureStatus. IdtADState.FeatureState.StartReParkButtonState = 0x00）。

3、继续泊车按键显示逻辑

3.1 当APA处于Suspend状态时，ASM子系统须根据以下逻辑发送“继续泊车”按键信号：
（1）中断条件为“APA处于泊入Active状态中，ASM检测到规划路线上有不可跨越的负向障碍物重规划次数≤ 3”时，
且挂P挡和EPB拉起，ASM给HMI发送“继续泊车”按键可选的信号（ ADStateService. ADSTSFeatureStatus.
IdtADState.FeatureState.ParkContinueButton = 0x02）。
（2）中断条件为“APA处于Active状态中，遇到动态障碍物，停障后重规划无法成功规划出路线，且重规划次数 ≤
3”时，且挂P挡和EPB拉起，ASM给HMI发送“继续泊车”按键可选的信号（ ADStateService. ADSTSFeatureStatus.
IdtADState.FeatureState.ParkContinueButton = 0x02）。
（3）中断条件包含除了上述（1）和（2）外的其他中断条件时，且（中断未恢复 || 未挂P挡 ||EPB未拉起）时，
ASM给HMI发送“继续泊车”按键置灰的信号（ ADStateService. ADSTSFeatureStatus. IdtADState
.FeatureState.ParkContinueButton =0x01）。
（4）中断条件包含除了上述（1）和（2）外的其他中断条件时，且中断恢复时，且挂P挡和EPB拉起，ASM给HMI
发送“继续泊车”按键可选的信号（ ADStateService. ADSTSFeatureStatus. IdtADState

<!-- end p.94 -->

**原文：源 PDF 第 95 页**

<details><summary>展开本页原文截图</summary>

![p.95](assets/pages/p095.png)

</details>

.FeatureState.ParkContinueButton = 0x02）。
（5）当不满足条件（1）（2）（3）（4）时，ASM子系统发送“继续泊车”按键隐藏的信号（ ADStateService.
ADSTSFeatureStatus. IdtADState.FeatureState.ParkContinueButton = 0x03）。

**表格（p.95 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.95](assets/pages/p095_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> （  6  ）当  ASM  接收到  HMI  发送的用户点击  “  继续泊车  ”  按键信号后（
> 送  “  继续泊车  ”  按键隐藏的信号（  ADStateService  .  ADSTSFeatureS
> .FeatureState.ParkContinueButton = 0x03  ）。

<!-- table degraded p.95 t1 reason=伪表头:只1个非空 llm=n -->

泊出：

1、泊出推荐方向及方向按键逻辑

1. 1 默认推荐方向逻辑：

1.1.1 当车位为垂直或斜列车位时：
（1）若车头泊出，则系统默认推荐方向的优先级为：向右前＞向左前＞向前
（2）若车尾泊出，则系统默认推荐方向的优先级为：向右后＞向左后＞向后
1.1.2 当车位为水平车位时：
（1）若之前泊入方向是左侧泊入，则系统默认推荐向右泊出。
（2）若之前泊入方向是右侧泊入，则系统默认推荐向左泊出。
1.2. 泊出方向的显示共有三个状态：可选、高亮、隐藏。
1.2.1 当满足进入泊出逻辑时，且APA状态机处于Searching状态时，ASM子系统须根据以下逻辑发送自动

泊出方向按键显示状态：
· 当ASM检测到有系统推荐方向，或接收到HMI子系统发送的用户选择泊出方向的信号时（
   ADAVPOperService. ADAVPOper. IdtADAVPOperRequest.ParkingButtonCmd.ApaSlelectedDirection=
  X），ASM给HMI子系统发送该方向按键高亮的信号（ADStateService. ADSTSFeatureStatus. IdtADState
   .FeatureState.ApaRecommendDirection== X）。
注：1）XX.ApaSlelectedDirection=1[垂直前左]/3[垂直向右]/4[垂直后左]/6[垂直后右]/7[水平向 左]/8[水
平向右]/2[垂直向前]/5[垂直向后]，根据此信号显示选择泊出方向。
  2）XX.ApaRecommendDirection=1[垂直前左高亮]/3[垂直向右高亮]/4[垂直后左高亮]/6[垂直后 右高
亮]/7[水平向左高亮]/8[水平向右高亮]/2[垂直向前高亮]/5[垂直向后高亮]，根据此信号显示对应的泊车方向

高亮状态。
· 当ASM检测到该方向为可泊出方向，但未被用户选中，则ASM给HMI子系统发送该方向按键可选的信
  号（ADStateService. ADSTSFeatureStatus. IdtADState
   .ApaSlelectedDireTypeList.ApaSlelectedDirectionType= X）。
注：XX.ApaSlelectedDirectionType=1[垂直前左]/3[垂直向右]/4[垂直后左]/6[垂直后右]/7[水平向左]/8[水
平向右]/2[垂直向前]/5[垂直向后]，根据此信号显示对应的可用车位。
· 当ASM检测到该方向为不可泊方向，则ASM给HMI发送该方向按键隐藏的信号（ADStateService.
   ADSTSFeatureStatus. IdtADState.ApaSlelectedDireTypeList.ApaSlelectedDirectionType= 0）。

<!-- end p.95 -->

**原文：源 PDF 第 96 页**

<details><summary>展开本页原文截图</summary>

![p.96](assets/pages/p096.png)

</details>

**表格（p.96 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.96](assets/pages/p096_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 1.2.2  当不满足条件  1.2.1  时，所有方向都隐藏。

<!-- table degraded p.96 t1 reason=伪表头:匹配^\s*\d+[、)\.] llm=n -->

2 、开始泊出按键显示条件

2.1 对于无海外销售的项目：

| &nbsp; | 车辆处于静止状态，且此时为P挡或踩刹车或Autohold或保压状态时 | &nbsp; | ，当 |
| --- | --- | --- | --- |
| 直泊出方向（向前、向后、向左前、向右前、向左后、向右后）、水平泊出方向（左前、右前）任一按键为高亮状 | &nbsp; | &nbsp; | &nbsp; |
| 态时，ASM子系统须发送开始泊出按键为可选状态的信号（ | &nbsp; | ADStateService | &nbsp; |

<details><summary>该表原文裁图（p.96 · 表 2） · CSV: [下载](assets/tables/p096_t2.csv)</summary>

![表 2@p.96](assets/pages/p096_t2.png)

</details>

<!-- table ok p.96 t2 bbox=(45.31384409390963, 215.7599334716797, 546.9381824840199, 265.43994140625) -->

.FeatureState.StartParkoutButtonState = 0x02）给HMI子系统。

| 时，ASM子系统须给HMI | 子系统 | 发送开始泊车按键为隐藏状态的信号（ |
| --- | --- | --- |

<details><summary>该表原文裁图（p.96 · 表 3） · CSV: [下载](assets/tables/p096_t3.csv)</summary>

![表 3@p.96](assets/pages/p096_t3.png)

</details>

<!-- table ok p.96 t3 bbox=(153.60000610351562, 290.2499313354492, 468.3599853515625, 307.775927734375) -->

ADSTSFeatureStatus. IdtADState.FeatureState.StartParkoutButtonState = 0x00）。

2.2 对于有海外销售的项目（包括既有海外又有国内销售的项目）：

**表格（p.96 · 表 4）· 复杂表以原文裁图呈现**

![表 4@p.96](assets/pages/p096_t4.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 2.2.1  当  APA  处于泊出  Searching  状态时，车辆处于静止状态，且此时为踩刹车时，当垂直泊出方向（向前、向后、
> 向左前、向右前、向左后、向右后）、水平泊出方向（左前、右前）任一按键为高亮状态时，  ASM  子系统须发送开
> 始泊出按键为可选状态的信号（  ADStateService  .  ADSTSFeatureStatus  .  IdtADState

<!-- table degraded p.96 t4 reason=伪表头:只1个非空 llm=n -->

.FeatureState.StartParkoutButtonState = 0x02）给HMI子系统。

**表格（p.96 · 表 5）· 复杂表以原文裁图呈现**

![表 5@p.96](assets/pages/p096_t5.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 2.2.2  当不满足条件  2.2.1  时，  ASM  子系统须给  HMI  子系统  发送开始泊车按键为隐藏状态的信号（

<!-- table degraded p.96 t5 reason=伪表头:匹配^\s*\d+[、)\.] llm=n -->

ADSTSFeatureStatus. IdtADState.FeatureState.StartParkoutButtonState = 0x00）。

**表格（p.96 · 表 6）· 复杂表以原文裁图呈现**

![表 6@p.96](assets/pages/p096_t6.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 退出指尖泊车按键状态：
> 1.  当  APA  处于指尖泊车的  Searching  状态时，若  ASM  接收到  HMI  子系统  发送的用户点击我要泊车（原退出指尖泊
> 车）按键的信号（  ADUserOperationService  .  ADUOCustomParkingInf  .  IdtADUOCustomParking
> .CustomParkFlag=0x01  ），退出指尖泊车界面，并通过泊入泊出意图来判断进入泊入还是泊出（详见  ID  ：
> 652551  ）：
> （  1  ）若此时满足泊入条件，则进入泊入  Searching  界面。
> （  2  ）若此时满足泊出条件，则进入泊出  Searching  界面。
> 2.  当  APA  处于指尖泊车的  Quit  状态时，若  ASM  接收到  HMI  子系统  发送的用户点击我要泊车（原退出指尖泊车）按键
> 的信号（  ADUserOperationService  .  ADUOCustomParkingInf  .  IdtADUOCustomParking  .CustomParkFlag=0x01  ），
> 退出指尖泊车界面，并通过泊入泊出意图来判断进入泊入还是泊出（详见  ID  ：  652551  ）：
> （  1  ）若此时满足泊入条件，则进入泊入  Searching  界面，并重新判断中断条件。
> （  2  ）若此时满足泊出条件，则进入泊出  Searching  界面，并重新判断中断条件。

<!-- table degraded p.96 t6 reason=伪表头:只1个非空 / 宽表可用列1<2 llm=n -->

车头车尾切换按键逻辑：

**表格（p.96 · 表 7）· 复杂表以原文裁图呈现**

![表 7@p.96](assets/pages/p096_t7.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 1.  当  APA  在  Searching  状态，有目标车位（机械车位、垂直极窄车位、斜列极窄车位、有轮挡的水平车位
> 除外）且目标车位能够规划出车头车尾两种路线时，  ASM  须给  HMI  子系统发送车头车尾切换按键可选（
> ADStateService  .  ADSTSFeatureStatus  .  IdtADState  .FeatureState.ApaAvailableSlotParkingMode= 0x02  ）  的状态。

<!-- table degraded p.96 t7 reason=伪表头:只1个非空 llm=n -->

<!-- end p.96 -->

**原文：源 PDF 第 97 页**

<details><summary>展开本页原文截图</summary>

![p.97](assets/pages/p097.png)

</details>

**表格（p.97 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.97](assets/pages/p097_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 2.  不满足条件  1  时，  ASM  须给  HMI  子系统发送车头车尾切换按键隐藏（  A

<!-- table degraded p.97 t1 reason=伪表头:匹配^\s*\d+[、)\.] llm=n -->

. IdtADState.FeatureState.ApaAvailableSlotParkingMode= 0x03）的状态。

车头车尾泊入

（1）ASM需要根据HMI子系统发送的车头泊入（ ADUserOperationService. ADUOSlelectedSlotParkingmodeInf

.ADUOSlelectedslotParkingmode=0x01）或车尾泊入信号（ ADUserOperationService.
ADUOSlelectedSlotParkingmodeInf.ADUOSlelectedslotParkingmode=0x00）来进行自动泊入；若未接收到车头车
尾切换泊入信号，则默认为车尾泊入（ ADStateService. ADSTSFeatureStatus.ApaAvailableSlotParkingMode=
0x00）；

· 当APA处于泊入Searching状态，若ASM子系统未接收到HMI子系统发送的车头车尾切换按键的信号，默认为车

  尾泊入；若ASM子系统接收到HMI发送的车头车尾切换按键的信号，ASM子系统不需要重新进行路径规划，但

  是需要按照切换后的方式进行泊入。
· 当APA处于指尖泊车Searching状态，若ASM子系统未接收到HMI子系统发送的车头车尾切换按键的信号，则按

  照默认车模的车头车尾朝向进行泊入；若ASM子系统接收到HMI发送的车头车尾切换按键的信号，ASM子系统

  不需要重新进行路径规划，但是需要按照切换后的朝向进行泊入。

**表格（p.97 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.97](assets/pages/p097_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 漂移泊车按键显示逻辑
> 1.ASM  给  HMI  发送  “  漂移泊车  ”  按键高亮、可选、隐藏三种状态信号，发送逻辑如下：
> 1.1  当满足以下任一条件时，  ASM  需要给  HMI  子系统  发送漂移泊车按键高亮的对应信号：

<!-- table degraded p.97 t2 reason=伪表头:只1个非空 llm=n -->

（1）当APA处于Searching状态，有目标车位，且目标车位只支持漂移泊入时，ASM子系统发送漂移泊车按键高亮
的信号 ADStateService. ADSTSFeatureStatus. IdtADState.FeatureState.DynamicParkInMode=0x02。

| （2）当ASM接收到HMI | 子系统 | 发送的请求漂移泊车信号时 |
| --- | --- | --- |

<details><summary>该表原文裁图（p.97 · 表 3） · CSV: [下载](assets/tables/p097_t3.csv)</summary>

![表 3@p.97](assets/pages/p097_t3.png)

</details>

<!-- table ok p.97 t3 bbox=(44.75999855995178, 525.3599650065104, 305.2200012207031, 542.9999389648438) -->

.ParkingButtonCmd.SelectRotPark=0x01[Rotation Parking]，ASM子系统发送漂移泊车按键高亮的信号
ADStateService. ADSTSFeatureStatus. IdtADState.FeatureState.DynamicParkInMode=0x02。

**表格（p.97 · 表 4）· 复杂表以原文裁图呈现**

![表 4@p.97](assets/pages/p097_t4.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 1.2  当满足以下任一条件时，  ASM  需要给  HMI  子系统  发送漂移泊车按键可选的信号

<!-- table degraded p.97 t4 reason=伪表头:匹配^\s*\d+[、)\.] llm=n -->

ADSTSFeatureStatus. IdtADState.FeatureState.DynamicParkInMode=0x03。

（1）当APA处于Searching状态，有目标车位，且目标车位支持漂移泊入，也支持普通泊车方式泊入时。

（2）当ASM子系统收到HMI子系统发送的取消漂移泊入按键的信号 ADAVPOperService. ADAVPOper

.ParkingButtonCmd.SelectRotPark=0x00[Default] 。

**表格（p.97 · 表 5）· 复杂表以原文裁图呈现**

![表 5@p.97](assets/pages/p097_t5.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 1.3  当不满足条件  1.1  和  1.2  时，  ASM  需要给  HMI  子系统  发送漂移泊车按键隐藏的信号

<!-- table degraded p.97 t5 reason=伪表头:匹配^\s*\d+[、)\.] llm=n -->

ADSTSFeatureStatus. IdtADState.FeatureState.DynamicParkInMode=0x00/0x01

泊入泊出状态：

当APA处于ON状态时：

（1）若ASM检测到此时处于泊入状态，则ASM需要给HMI子系统发送泊入状态信号 ADStateService.

<!-- end p.97 -->

**原文：源 PDF 第 98 页**

<details><summary>展开本页原文截图</summary>

![p.98](assets/pages/p098.png)

</details>

ADSTSFeatureStatus. IdtADState.FeatureState.ApaParkingStatus = 0x01

（2）若ASM检测到此时处于泊出状态，则ASM需要给HMI子系统发送泊出状态信号 ADStateService.

ADSTSFeatureStatus. IdtADState.FeatureState.ApaParkingStatus = 0x02

Park in

1. The display logic of the "Start Parking" button (The ASM subsystem must, based on whether the vehicle model
has overseas sales projects (including both overseas and domestic sales projects), implement the display status of
the "Start Parking" button according to the following different logics.)
1.1 For projects without overseas sales, when APA is in the Searching state, the vehicle is stationary and in the (P
gear /Autohold/ brake pedal/pressure holding) state, And ASM receives the HMI target parking signal sent by a
subsystem ADUserOperationService. ADUOSelectedSlotIdInf. IdtADUOSelectedSlotId = X, or, ASM have the
default target detected after parking Spaces:
·   During the path planning period or when all path planning fails, ASM send HMI subsystem start parking button
   buy ash (ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. StartParkButtonState = 0 x01)
  request;
·  When after the success of the path planning, ASM send HMI subsystem start parking button optional
  (ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. StartParkButtonState = 0 x00) request;
1.2 When the conditions of 1.1 are not met, ASM send HMI subsystem start parking button hidden
(ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. StartParkButtonState = 0 x02) request;

1.3 For projects with overseas sales (including those with both overseas and domestic sales), when the APA is in
the Searching state, the vehicle is stationary and the brakes are applied, And ASM receives the HMI target parking
signal sent by a subsystem ADUserOperationService. ADUOSelectedSlotIdInf. IdtADUOSelectedSlotId = X, or,
ASM have the default target detected after parking Spaces:
·   During the path planning period or when all path planning fails, ASM send HMI subsystem start parking button
   buy ash (ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. StartParkButtonState = 0 x01)
  request;
·  When after the success of the path planning, ASM send HMI subsystem start parking button optional
  (ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. StartParkButtonState = 0 x00) request;
1.4 When the conditions of 1.3 are not met, ASM send HMI subsystem start parking button hidden
(ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. StartParkButtonState = 0 x02) request;

2. Display logic of the exit and parking button

2.1 When the APA is in the Active state of parking and the brake is kept applied to keep the vehicle stationary (the
brake is continuously applied after jumping from PreActive to Active), ASM send HMI from car anchored into the
key optional requests (ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. StartReParkButtonState =
0 x02).
2.2. When the APA in the Searching condition & vehicle at rest & (vehicles in a P block | | Autohold | | brake | | the

<!-- end p.98 -->

**原文：源 PDF 第 99 页**

<details><summary>展开本页原文截图</summary>

![p.99](assets/pages/p099.png)

</details>

holding) status & (ASM receives the HMI target parking signal sent by a subsystem ADUserOperationService.
ADUOSelectedSlot IdInf. IdtADUOSelectedSlotId = X | | ASM is detected after the default target parking) :
·   During the path planning period, when all path planning attempts fail, ASM send HMI subsystem from car
   anchored into the button set the request of the ash (ADStateService. ADSTSFeatureStatus. IdtADState.
  FeatureState. StartReParkButtonState = 0 x01);
·  When the path planning is successful, ASM send HMI subsystem from car anchored into the key optional
  requests (ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. StartReParkButtonState = 0 x02);
2.3. When APA jumps from Active to Suspend state, ASM send HMI subsystem from car anchored into the button
set the request of the ash (ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState.
StartReParkButtonState = 0 x01).
2.4. When APA is in the Suspend state and all interrupt conditions have been restored, ASM subsystem must be
sent from the car parking into key optional signal (ADStateService. ADSTSFeatureStatus. IdtADState.
FeatureState. StartReParkButtonState = 0 x02).
2.5. When conditions 2.1, 2.2 and 2.3 are not met, ASM send HMI subsystem is anchored into the car keys hidden
demand (ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. StartReParkButtonState = 0 x00).
2.6. For models not equipped with RPA (CCP#640 = 01 or 07), Subsystems of ASM to HMI sent don't show "away
from the car parking button signal (ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState.
StartReParkButtonState = 0 x00).

3. Continue to display the logic of the parking button

3.1 When the APA is in the Suspend state, the ASM subsystem must send a "Continue parking" key signal based
on the following logic:
(1)When the interruption condition is "APA is in the Active state and ASM detects an insurmountable negative
obstacle on the planned route", And shift into P gear and pull up the EPB，ASM send HMI "continue to parking
button optional signal (ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. ParkContinueButton = 0
x02).
(2) When the interruption condition is "The APA is in the Active state, encounters a dynamic obstacle, the route
cannot be successfully planned after re-planning after stopping the obstacle, and the number of re-planning times is
≤ 3", And shift into P gear and pull up the EPB，ASM send HMI "continue to parking button optional signal
(ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. ParkContinueButton = 0 x02).
(3) When the interrupt condition includes other interrupt conditions besides those mentioned in (1) and (2) above
and the interrupt has not been resumed, And when (the interruption has not been resumed, P gear has not been
engaged, and EPB has not been engaged)，ASM send HMI "continue to parking button buy grey signal
(ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. ParkContinueButton = 0 x01).
(4) When the interrupt conditions include other interrupt conditions except those mentioned in (1) and (2) above,
and when the interrupt is resumed, And shift into P gear and pull up the EPB，ASM send HMI "continue to parking
button optional signal (ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. ParkContinueButton = 0
x02).
(5) When conditions (1), (2), (3), and (4) are not met, ASM subsystem "continue to parking button hidden signals
(ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. ParkContinueButton = 0 x03).

<!-- end p.99 -->

**原文：源 PDF 第 100 页**

<details><summary>展开本页原文截图</summary>

![p.100](assets/pages/p100.png)

</details>

(6) When ASM receives the signal sent by HMI that the user clicks the "Continue Parking" button
(DrvrAsscSysBtnPush = 0x08), ASM subsystem "continue to parking button hidden signals (ADStateService.
ADSTSFeatureStatus. IdtADState. FeatureState. ParkContinueButton = 0 x03).

Park Out

1. Exit the recommended direction and the logic of the direction key
1.1 Default recommended direction logic:
1.1.1 When the parking space is a vertical or inclined train space:
(1) If the front of the vehicle is pulled out, the default recommended direction priority by the system is: right front >
left front > forward
(2) If the rear of the vehicle is parked out, the default recommended direction priority by the system is: to the right
rear > to the left rear > to the rear
1.1.2 When the parking space is a horizontal one:
(1) If the previous mooring direction was to the left, the system defaults to recommending mooring to the right.
(2) If the previous mooring direction was to the right, the system will default to recommending mooring to the left.
1.2. The display of the pokeout direction has three states: optional, highlighted, and hidden.
1.2.1 When the entry and exit logic is met and the APA state machine is in the Searching state, the ASM subsystem
must send the automatic exit direction key display status according to the following logic:
When ASM detects a system-recommended direction, Send or receive the HMI subsystem of the user to select the
mooring out the direction of the signal (ADAVPOperService. ADAVPOper. IdtADAVPOperRequest.
ParkingButtonCmd. ApaSlelectedDirection = X), ASM send HMI subsystem the button highlighted signal
(ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. ApaRecommendDirection = = X).
Note: 1) XX.ApaSlelectedDirection=1[Vertical forward left]/3[vertical right]/4[vertical backward left]/6[vertical
backward right]/7[horizontal left]/8[horizontal left]/2[vertical forward]/5[vertical backward]. Select the direction of
potting based on this signal display.
2) XX.ApaRecommendDirection=1[Vertical front left highlight]/3[vertical right highlight]/4[vertical back left
highlight]/6[vertical back right highlight]/7[Horizontal left highlight]/8[Horizontal left highlight]/2[vertical forward
highlight]/5[vertical backward highlight] Display the corresponding parking direction highlighting status according to
this signal.
·  When ASM detects that this direction is a potable direction but has not been selected by the user, The ASM
   send HMI subsystem optional signal the direction buttons (ADStateService. ADSTSFeatureStatus. IdtADState.
  ApaSlelectedDireTypeList. ApaSlelectedDirectionType = "X)."
Note: XX) [left] before vertical ApaSlelectedDirectionType = 1/3 vertical [right] / [left] after vertical / 4 6 [right] after
vertical / 7 8 level [left] [left] / / 2 / vertical forward / 5 [back] vertically, according to the signal corresponding to a
parking space available. How many parking Spaces are available and how many sets of data will the ADCU send?
·  When ASM detects that this direction is unmooring, The ASM send HMI the direction keys hidden signal
  (ADStateService. ADSTSFeatureStatus. IdtADState. ApaSlelectedDireTypeList. ApaSlelectedDirectionType =
  0).
1.2.2 When condition 1.2.1 is not met, all directions are hidden.

<!-- end p.100 -->

**原文：源 PDF 第 101 页**

<details><summary>展开本页原文截图</summary>

![p.101](assets/pages/p101.png)

</details>

2. The "Start Parking" button displays the conditions

2.1 For projects without overseas sales:
2.1.1 When APA is in the Searching state for parking, the vehicle is stationary, and at this time it is in P gear, the
brake is applied, Autohold is held, or the pressure is maintained, and when any key for the vertical parking direction
(forward, backward, leftfront, rightfront, leftrear, rightrear) or the horizontal parking direction (left front, right front) is
highlighted, Mooring the ASM subsystem shall send start button for optional state signals (ADStateService.
ADSTSFeatureStatus. IdtADState. FeatureState. StartParkoutButtonState = 0x02) For the HMI subsystem.
2.2.2 When condition 2.1.1 is not met, ASM subsystem shall send HMI subsystem start parking button to hide
status signal (ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. StartParkoutButtonState = 0x00).
2.2 For projects with overseas sales (including those with both overseas and domestic sales) :
2.2.1 When APA is in the Searching state for parking, the vehicle is stationary and the brake is applied at this time.
When either the vertical parking direction (forward, backward, leftfront, rightfront, leftrear, rightrear) or the horizontal
parking direction (leftfront, rightfront) key is highlighted, Mooring the ASM subsystem shall send start button for
optional state signals (ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. StartParkoutButtonState =
0x02) For the HMI subsystem.
2.2.2 When condition 2.2.1 is not met, ASM subsystem shall send HMI subsystem start parking button to hide
status signal (ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. StartParkoutButtonState = 0x00).

Exit status of Fingertip parking button:

When APA is in the Searching state of fingertip parking, If the ASM receives the HMI subsystem sends users to
click on I'm going to parking (the original exit fingertips parking) button signal (ADUserOperationService.
ADUOCustomParkingInf. IdtADUOCustomParking. CustomParkFlag = 0 (x01), exit the fingertip parking interface
and determine whether to park in or out based on the intention of parking in and out (for details, see ID: 652551) :
(1) If the mooring conditions are met at this time, the mooring Searching interface will be entered.
(2) If the mooring conditions are met at this time, the mooring Searching interface will be entered.
2. When APA is in the Quit state of fingertip parking, If the ASM receives the HMI subsystem sends users to click on
I'm going to parking (the original exit fingertips parking) button signal (ADUserOperationService.
ADUOCustomParkingInf. IdtADUOCustomParking. CustomParkFlag = 0 (x01), exit the fingertip parking interface
and determine whether to park in or out based on the intention of parking in and out (for details, see ID: 652551) :
(1) If the Park_In conditions are met at this time, the Park_In Searching interface will be entered and the
interruption conditions will be re-judged.
(2) If the Park_Out conditions are met at this time, the Park_Out Searching interface will be entered and the
interruption conditions will be re-judged.

Logic of the front and rear switch buttons:

1.When APA is in the Searching state, there is a target parking space (except for mechanical parking Spaces,
vertical extremely narrow parking Spaces, inclined extremely narrow parking Spaces, and horizontal parking
Spaces with wheel guards), and the target parking space can be planned with both front and rear routes. ASM must
send HMI subsystem front to the rear of the switch button optional (ADStateService. ADSTSFeatureStatus.
IdtADState. FeatureState. ApaAvailableSlotParkingMode = 0 x02) state.

<!-- end p.101 -->

**原文：源 PDF 第 102 页**

<details><summary>展开本页原文截图</summary>

![p.102](assets/pages/p102.png)

</details>

2.When Condition 1 is not met, ASM must send HMI subsystem front to the rear of the switch button hidden
(ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. ApaAvailableSlotParkingMode = 0x03) state.

Park the front and rear of the vehicle

(1) the ASM need according to the HMI subsystem of car parking into (ADUserOperationService.
ADUOSlelectedSlotParkingmodeInf. IdtADUO32bit = 0 x01) or the rear of the anchored into the signal
(ADUserOperation Service. ADUOSlelectedSlotParkingmodeInf. IdtADUO32bit = 0 x00) for automatic parking into;
If did not receive the front to the rear of the anchored into the switch signals, the default for the rear of the anchored
into the (ADStateService. ADSTSFeatureStatus. ApaAvailableSlotParkingMode = 0 x00);
·  When the APA is in the Searching state, if the ASM subsystem does not receive the signal sent by the HMI
   subsystem for the front and rear switch button, it is assumed that the rear is parked by default. If the ASM
   subsystem receives the signal of the front and rear switch button sent by the HMI, the ASM subsystem does not
   need to re-plan the path, but it needs to park in the way after the switch.
·  When APA is in the fingertip parking Searching state, if the ASM subsystem does not receive the signal of the
  front and rear switch button sent by the HMI subsystem, it will park according to the default front and rear
  orientation of the vehicle model. If the ASM subsystem receives the signal of the front and rear switch button
  sent by the HMI, the ASM subsystem does not need to re-plan the path, but it needs to park in the direction
  after the switch.

The display logic of the drift parking button

1.ASM sends three status signals to the HMI for the "Drift Parking" key: highlighted, optional, and hidden. The
sending logic is as follows:
1.1 When any of the following conditions is met, ASM needs to send the corresponding signal for highlighting the
drift parking button to the HMI subsystem:
(1) When APA is in the Searching state, there is a target parking space, and the target parking space only supports
drifting mooring, ASM subsystem drift signal of the parking button highlighted ADStateService.
ADSTSFeatureStatus. IdtADState. FeatureState. DynamicParkInMode = 0 x02.
(2) when the ASM receives the HMI subsystem. Send the request of the drift Parking signal ADAVPOperService
ADAVPOper. ParkingButtonCmd. SelectRotPark = 0 x01 [Rotation Parking], ASM subsystem drift signal of the
parking button highlighted ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. DynamicParkInMode
= 0x02.
1.2 When any of the following conditions is met, ASM need send HMI subsystem drift parking buttons. Optional
signal ADStateService ADSTSFeatureStatus. IdtADState. FeatureState. DynamicParkInMode = 0 x03.
(1) When APA is in the Searching state, there is a target parking space, and the target parking space supports both
drift parking and ordinary parking methods.
(2) when the subsystems of the ASM received HMI send the cancellation of the drift signal ADAVPOperService
anchored into the buttons. The ADAVPOper. ParkingButtonCmd. SelectRotPark = 0 x00 (the Default).
1.3 When conditions 1.1 and 1.2 are not met, ASM need send HMI subsystem drift parking button hidden signal
ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. DynamicParkInMode = 0 x00/0 x01

<!-- end p.102 -->

#### 682498 v4 Signal fault handling policy

> **需求 `682498`** · 版本 `v4` · 起始于 p.103

| 字段 | 值 |
| --- | --- |
| 标题 | Signal fault handling policy |
| Purpose | Signal fault handling policy |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 103 页**

<details><summary>展开本页原文截图</summary>

![p.103](assets/pages/p103.png)

</details>

Parking in and out status

When APA is in the ON state:
(1) If ASM detects that it is in a moored state at this time, The ASM need send HMI subsystem anchored into the
state signal ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. ApaParkingStatus = 0 x01
(2) If ASM detects that it is in the anchored state at this time, ASM need send HMI subsystem moored on a status
signal ADStateService. ADSTSFeatureStatus. IdtADState. FeatureState. ApaParkingStatus = 0 x02

 682497 v2  EDR data - Automatically commanded steering function (ACSF) category A status-
APA [CS Released]

Only for overseas export projects

The subsystem Active Safety Management shall send Autonomous Parking (Automatically
commanded steering function (ACSF) category A) status to subsystem PassiveSafetyManagement to
be saved in case of a crash.
The status shall be able to indicate if funciton is fualted, off, Stand-By or Active as ECE R160 (R_160-
01_S1 version ) requested .

当APA状态为pre active、active、suspend时（DrvrAsscSysSts==0x04/0x07/0x09）若发生以下信号故障

问题，须做关联系统故障处理

1.连续3次收到以下信号的Unknow/Undefine/Reserve：

AsyLatCtrlModReqGroupCfmd, DoorDrvrSts, DoorPassSts, DoorLeReSts, DoorRiReSts, EpbSts, DrvgDirDes,

GearMov, HoodSts, TrSts, WhlDirRotlRe, WhlDirRotlFrnt

<!-- end p.103 -->

**原文：源 PDF 第 104 页**

<details><summary>展开本页原文截图</summary>

![p.104](assets/pages/p104.png)

</details>

2.连续3次收到以下信号QF异常值：

ADataRawSafe.ALatQf != 3、ADataRawSafe.ALgtQf != 3、ADataRawSafe.AVertQf != 3、AgDataRawSafe

.YawRateQf != 3、AgDataRawSafe.RollRateQf != 3、BrkPedlPsd.BrkPedlPsdQf != 3、PinionSteerAgGroup

.PinionSteerAg1Qf != 1/3、VehSpdLgt.VehSpdLgtQf != 3、WhlSpdCircumlFrnt.WhlSpdCircumlFrntLeQf !=

3、WhlSpdCircumlFrnt.WhlSpdCircumlFrntRiQf != 3、WhlSpdCircumlRe.WhlSpdCircumlReLeQf != 3、

WhlSpdCircumlRe.WhlSpdCircumlReRiQf != 3、RoadIncln.RoadInclnQly != 2

3.检测到以下信号发生E2E校验错误:

AsyLatCtrlModReqGroupCfmd, EpbSts, WhlDirRotlRe, WhlDirRotlFrnt, VehMtnSt, ADataRawSafe,

AgDataRawSafe, BrkPedlPsd, WhlSpdCircumlRe, WhlSpdCircumlFrnt, VehSpdLgt, PinionSteerAgGroup,

WhlRotToothCntr, AsyALgtCtrlModCfmd, PrkLatLgtFailr, BltLockStSafeAtDrvr, EngSt1WdSts,

StandStillMgrStsForHld, DrvgDirDes

注：当实际开发未使用到SRS模块发送的定位数据时，不检测ADataRawSafe，AgDataRawSafe，
AsyDataWithCmpSafe信号相关QF，通讯丢失以及E2E校验问题

<!-- end p.104 -->

#### 692152自定义泊车相关

#### 692152 v6 APA Video Stream Display Control Requirements-Cameras on DHU

> **需求 `692152`** · 版本 `v6` · 起始于 p.105

| 字段 | 值 |
| --- | --- |
| 标题 | APA Video Stream Display Control Requirements-Cameras on DHU |
| Purpose | APA Video Stream Display Control Requirements-Cameras on DHU |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 105 页**

<details><summary>展开本页原文截图</summary>

![p.105](assets/pages/p105.png)

</details>

Note: When the location data sent by SRS module is not used in actual development, ADataRawSafe,
AgDataRawSafe, AsyDataWithCmpSafe signal related QF, communication loss and E2E check problems
are not detected

Released]

1.APA功能开启后，ASM控制子系统须将以下信息发送给ASM拼接子系统：

1.1 坐标系定义（泊车单步终点车位框，泊车终点位置车位框与车位的显示均基于此坐标系）

坐标原点：自车车模的后轴中心

X轴：平行于地面指向车辆前方
Y轴：平行于地面指向驾驶员左侧
Z轴：车辆后轴中心点指向正上方

注：坐标系中的三轴（X轴、Y轴、Z轴）精度均为厘米。

1.2 视频流界面内的泊车目标终点车位框：
·  当CCP#774 ==0x02 || 0x03（以太网通讯），须实现以下需求：

当ASM检测到进入指尖泊车，且当前为俯视图时：
（1）若APA处于Searching状态，ASM子系统向ASM拼接子系统发送车位框显示为不可泊请求信号
ADPerceptionService.ADPerceptionSts.IdtADPerception.IdtADPERCPProtoPayload.APASlot.SlotStatus!=0x1，

0：占据(不可用)
1：非占据（可用）
2：未知
3：行人占据
4：两轮车占据
5：锥桶占据

<!-- end p.105 -->

**原文：源 PDF 第 106 页**

<details><summary>展开本页原文截图</summary>

![p.106](assets/pages/p106.png)

</details>

6：地锁占据
7：禁停牌占据
8：其他障碍物占据
9：预留
并同步发送车位框位置坐标信息（ ADPerceptionService.ADPerceptionSts.IdtADPerception.

IdtADPERCPProtoPayload.APASlot.SlotPoints，注：车位框角点顺序：左上、右上、右下、左下）：
· 路径规划失败
· 进入指尖泊车，用户未拖动车位框前，呈现初始车位框的阶段
· 路径规划中
· 用户拖动过程中
（2）当APA处于Searching且路径规划成功、Pre Active、Active、Suspend、Completed状态时，ASM子系统向
ASM拼接子系统发送车位框显示为可泊请求信号 ADPerceptionService.ADPerceptionSts.IdtADPerception.

IdtADPERCPProtoPayload.APASlot.SlotStatus=0x1，

0：占据(不可用)
1：非占据（可用）
2：未知
3：行人占据
4：两轮车占据
5：锥桶占据
6：地锁占据
7：禁停牌占据
8：其他障碍物占据
9：预留
并同步发送车位框位置坐标信息（ ADPerceptionService.ADPerceptionSts.IdtADPerception.APASlot.SlotPoints，

注：车位框角点顺序：左上、右上、右下、左下）：

（3）当APA处于Quit、Failure、Abort状态时，ASM子系统不发送车位框显示状态和车位框坐标给ASM拼接子系

统。

注：车位框坐标以cm为单位发送

·  当CCP#774 ==0x04（CAN通讯）时，须实现以下需求：

当ASM检测到进入指尖泊车，且当前为俯视图时：
（1）若APA处于Searching状态，ASM子系统向ASM拼接子系统发送车位框显示为不可泊请求信号 CustSlotSts
=0x03，并同步发送车位框位置坐标信息（ CustPrkSlotPosn，注：车位框角点顺序：左上、右上、右下、左下）：
· 路径规划失败
· 进入指尖泊车，用户未拖动车位框前，呈现初始车位框的阶段
· 路径规划中
· 用户拖动过程中
（2）当APA处于Searching且路径规划成功、Pre Active、Active、Suspend、Completed状态时，ASM子系统向

<!-- end p.106 -->

**原文：源 PDF 第 107 页**

<details><summary>展开本页原文截图</summary>

![p.107](assets/pages/p107.png)

</details>

ASM拼接子系统发送车位框显示为可泊请求信号 CustSlotSts=0x02，并同步发送车位框位置坐标信息（
CustPrkSlotPosn，注：车位框角点顺序：左上、右上、右下、左下）：
（3）当APA处于Quit、Failure、Abort状态时，ASM子系统向ASM拼接子系统发送车位框隐藏请求信号（
CustSlotSts=0x00）
注：车位框坐标以cm为单位发送

1.3 包络图
·  当CCP#774 ==0x02 || 0x03（以太网通讯），须实现以下需求：

当APA处于Active状态时，ASM子系统须发送包络图的信号给ASM拼接模块子系统，且需要根据周围环境实时更新

轨迹。信号如下：

ASM子系统需要给ASM拼接子系统输出现有局部规划路径（基于后轴中心点未来每步的坐标、自车角度）

**表格（p.107 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.107](assets/pages/p107_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> ADPlanningService  .  ADPlanningInf  .  IdtADPlanning  . PlanningTrajectory.PathPoints、
> 刹  停点（落位框）  ADPlanningService  .  ADPlanningInf  .  IdtADPlanning  . PlanningTraje

<!-- table degraded p.107 t1 reason=极扁平2行×7列 llm=n -->

·  当CCP#774 ==0x04（CAN通讯），须实现以下需求：

**表格（p.107 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.107](assets/pages/p107_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 当  APA  处于  Active  状态时，  ASM  子系统须发送包络图的信号给  ASM  拼接模块子系统，且需要根据周围环境实时更新
> 轨迹。信号如下：
> ASM  子系统需要给  ASM  拼接子系统输出现有局部规划路径，基于后轴中心点未来每步的坐标（  PathPointLine
> .PositionX  ，  PathPointLine  .PositionX  ，）、自车角度（  PathPointLine  .ParkingLinePointTheta  ）  、

<!-- table degraded p.107 t2 reason=伪表头:只1个非空 llm=n -->

| 刹 | 停点（落位框） |
| --- | --- |

<details><summary>该表原文裁图（p.107 · 表 3） · CSV: [下载](assets/tables/p107_t3.csv)</summary>

![表 3@p.107](assets/pages/p107_t3.png)

</details>

<!-- table ok p.107 t3 bbox=(46.19999694824219, 455.87994384765625, 131.00000508626303, 473.39996337890625) -->

<!-- end p.107 -->

**原文：源 PDF 第 108 页**

<details><summary>展开本页原文截图</summary>

![p.108](assets/pages/p108.png)

</details>

1.2 Parking destination destination parking space box within the video stream interface:
·  When CCP#774 ==0x02/0x03(Ethernet communication), the following requirements must be achieved:
When ASM detects entry into fingertip parking and the current view is top view:
(1) If APA is in the Searching state, Subsystems of ASM to ASM splicing send parking box shows as not berth
request signal ( ADPerceptionService.ADPerceptionSts.IdtADPerception.APASlot.SlotStatus!=0x1), and the

synchronous parking box position coordinates information ( ADPerceptionService.ADPerceptionSts.IdtADPerception

.APASlot.SlotPoints, note: The sequence of corner points for parking space frames: upper left, upper right, lower

right, lower left
·  Path planning failed
·  When entering Fingertip Parking, the initial parking frame is presented before the user drags it
·   In path planning
·   During the user's dragging process
(2) When APA is in the states of Searching and successful path planning, pre-active, Active, Suspend, and
Completed, Subsystems of ASM to ASM splicing send parking box shows to be anchored request signal (
ADPerceptionService.ADPerceptionSts.IdtADPerception.APASlot.SlotStatus=0x1), and the synchronous parking

box position coordinates information ( ADPerceptionService.ADPerceptionSts.IdtADPerception.APASlot.SlotPoints,

note: The sequence of corner points for parking space frames: upper left, upper right, lower right, lower left
(3) When APA is in the Quit, Failure, or Abort state, Subsystems of ASM to ASM splicing send parking box hidden
request signal ( ADPerceptionService.ADPerceptionSts.IdtADPerception.APASlot.SlotPoints, That is, the

coordinates of all four points are set to default values: 0.
Note: The coordinates of the parking space frame are sent in centimeters

·  When CCP#774 ==0x04 (CAN communication), the following requirements must be achieved:
When ASM detects entry into fingertip parking and the current view is top view:
(1) If APA is in the Searching state, the ASM subsystem sends a request signal CustSlotSts=0x03 to the ASM
splicing subsystem to display the parking space frame as unparkable, and simultaneously sends the location
coordinate information of the parking space frame ( CustPrkSlotPosn). Note: The order of the corner points of the
parking space frame: Top left, top right, bottom right, bottom left:

<!-- end p.108 -->

#### 714149 v7 Wisdom Parking

> **需求 `714149`** · 版本 `v7` · 起始于 p.109

| 字段 | 值 |
| --- | --- |
| 标题 | Wisdom Parking |
| Purpose | Wisdom Parking |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 109 页**

<details><summary>展开本页原文截图</summary>

![p.109](assets/pages/p109.png)

</details>

·  Path planning failed
·  When entering Fingertip Parking, the initial parking frame is presented before the user drags it
·   In path planning
·   During the user's dragging process
(2) When APA is in the states of Searching and successful path planning, pre-active, Active, Suspend, and
Completed, the ASM subsystem sends a request signal CustSlotSts=0x02 to the ASM splicing subsystem,
indicating that the parking space box is displayed as available for parking. And simultaneously send the position
coordinate information of the parking space frame ( CustPrkSlotPosn, note: the sequence of corner points of the
parking space frame: upper left, upper right, lower right, lower left) :
(3) When the APA is in the Quit, Failure, or Abort state, the ASM subsystem sends a parking space box hiding
request signal to the ASM splicing subsystem ( CustSlotSts=0x00).
Note: The coordinates of the parking space frame are sent in centimeters

3. Envelope diagram
·  When CCP#774 ==0x02/0x03(Ethernet communication), the following requirements must be achieved:
When ASM detects that APA is in an Active state, the ASM splicing subsystem needs to add a projection of the area
swept by the vehicle (including the landing frame) in the real area on the right side. ASM output current local
planning path (based on the rear axle center in the future the coordinates of each step, from the Angle of car)
ADPlanningService.ADPlanningInf.IdtADPlanning. PlanningTrajectory.PathPoints, brake point (fall a box)
ADPlanningService.ADPlanningInf.IdtADPlanning. PlanningTrajectory.Stoppoint.

·  When CCP#774 ==0x04 (CAN communication), the following requirements must be achieved:
When APA is in the Active state, the ASM subsystem must send the envelope diagram signal to the ASM splicing
module subsystem and needs to update the trajectory in real time according to the surrounding environment. The
signal is as follows:
The ASM subsystem needs to output the existing local planning path to the ASM splicing subsystem, based on the
coordinates of each future step of the center point of the rear axis ( PathPointLine.PositionX, PathPointLine
.PositionX) ), since the Angle of the car ( PathPointLine. ParkingLinePointTheta),Brake falls (box) PathPointLine.
StoppointFlag.

·  当CCP#774 ==0x02 || 0x03（以太网通讯），须实现以下需求：

1. 智慧偏移按键状态
1.1 若满足以下所有条件，则ASM须向HMI子系统发送“偏左泊入”“偏右泊入”“居中泊入”按键显示（可选）

<!-- end p.109 -->

**原文：源 PDF 第 110 页**

<details><summary>展开本页原文截图</summary>

![p.110](assets/pages/p110.png)

</details>

**表格（p.110 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.110](assets/pages/p110_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 状态的信号（  ADStateService  .  ADSTSFeatureStatus  .  IdtADState  .FeatureState.c [Actvn]  ）  ：
> （  1  ）  APA  处于泊入  Searching  状态
> （  2  ）有目标车位，且目标车位为垂直、斜列车位，且车位空间宽度  ≥  车宽  +60cm
> （  3  ）当前泊入当时为车尾泊入
> （  4  ）  ASM  判断该车位支持使用非漂移泊车方式进行泊入，且  ASM  未接收到  HMI  发送的请求进入漂移泊车的信号时
> （  ADAVPOperService  .  ADAVPOper  .IdtADAVPOperRequest.ParkingButtonCmd.SelectRotPark=0x01[Rotation
> Parking]  ）。
> 1.2  当不满足条件  1.1  时，  ASM  须向  HMI  子系统发送三个按键隐藏的信号（  ADStateService  .

<!-- table degraded p.110 t1 reason=伪表头:只1个非空 llm=n -->

ADSTSFeatureStatus. IdtADState.FeatureState.PrkgBtnStsDispset==0x00 [Idle]）。

2. 智慧偏移泊入方式
2.1 当ASM接收到HMI子系统发送的“偏左泊入（ ADAVPOperService. ADAVPOper. IdtADAVPOperRequest
.ParkingButtonCmd.DrvrAsscWisdomBtn=0x01[Left]）”、“偏右泊入（ ADAVPOperService. ADAVPOper.
IdtADAVPOperRequest.c=0x02[Right]）”、“居中泊入（ ADAVPOperService. ADAVPOper. IdtADAVPOperRequest
.ParkingButtonCmd.DrvrAsscWisdomBtn=0x03[Middle]）”任意一种泊入请求信号时，ASM需要按照相应的方式规
划泊车路径进行泊入；若ASM未接收到HMI发送的按键选下状态时，ASM需要居中泊入。
2.2 当ASM子系统接收到HMI子系统发送的进入漂移泊车的信号（ ADAVPOperService. ADAVPOper.
IdtADAVPOperRequest.ParkingButtonCmd.SelectRotPark=0x01[Rotation Parking]）时，ASM需要按照“居中泊
入”的方式规划泊车路径进行泊入。

3. 有悬空障碍物时的智慧偏移策略：当APA处于Active状态时，若ASM检测到有悬空障碍物，且ASM子系
统收到HMI发送的智慧偏移方向信号（ADAVPOperService. ADAVPOper. IdtADAVPOperRequest

.ParkingButtonCmd.DrvrAsscWisdomBtn==0x01[Left]/0x02[Right]/0x03[Middle]）
判断与悬空障碍物同向时，ASM控制车辆优先按悬空障碍物的反方向进行偏移避让。

·  当CCP#774 ==0x04（CAN通讯），须实现以下需求：

1. 智慧偏移按键状态

**表格（p.110 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.110](assets/pages/p110_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 1.1  若满足以下所有条件，则  ASM  须向  HMI  子系统发送  “  偏左泊入按键状态可选  PrkgBtnS
> =0x01”  、  “  偏右泊入按键状态可选  PrkgBtnStsDispMiddle  =0x01”  、  “  居中泊入按键状态可选

<!-- table degraded p.110 t2 reason=伪表头:只1个非空 llm=n -->

PrkgBtnStsDispRight=0x01”：

**表格（p.110 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.110](assets/pages/p110_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> （  1  ）  APA  处于泊入  Searching  状态
> （  2  ）有目标车位，且目标车位为垂直、斜列车位，且车位空间宽度  ≥  车宽  +60cm
> （  3  ）当前泊入当时为车尾泊入
> （  4  ）  ASM  判断该车位支持使用非漂移泊车方式进行泊入，且  ASM  未接收到  HMI  发送的请求进入漂移泊车的信号时
> （  DriftPrkgReqCAN  !=  0x01  ）。
> 1.2  当不满足条件  1.1  时，  ASM  须向  HMI  子系统发送三个按键隐藏的信号（  PrkgBtnStsDispLeft  =0x00&

<!-- table degraded p.110 t3 reason=伪表头:只1个非空 llm=n -->

<!-- end p.110 -->

**原文：源 PDF 第 111 页**

<details><summary>展开本页原文截图</summary>

![p.111](assets/pages/p111.png)

</details>

2. 智慧偏移泊入方式
2.1 当ASM子系统接收到HMI子系统发送的“偏左泊入（ DrvrAsscWisdomBtn=0x01[Left]）”、“偏右泊入（
DrvrAsscWisdomBtn=0x02[Right]）”、“居中泊入（ DrvrAsscWisdomBtn=0x03[Middle]）”任意一种泊入请求信号
时，ASM需要按照相应的方式规划泊车路径进行泊入；若ASM未接收到HMI发送的按键选下状态时，ASM需要居中

泊入。

2.2 当ASM子系统接收到HMI子系统发送的进入漂移泊车的信号（ DriftPrkgReqCAN=0x01）时，ASM需要按照“居
中泊入”的方式规划泊车路径进行泊入。

3. 有悬空障碍物时的智慧偏移策略：APA处于Active状态时，若ASM检测到有悬空障碍物，且ASM子系统
收到HMI发送的智慧偏移方向信号（DrvrAsscWisdomBtn=0x01[Left]/0x02[Right]/0x03[Middle]）判断与悬空障
碍物同向时，ASM控制车辆优先按悬空障碍物的反方向进行偏移避让。

<!-- end p.111 -->

**原文：源 PDF 第 112 页**

<details><summary>展开本页原文截图</summary>

![p.112](assets/pages/p112.png)

</details>

2.2 when the ASM subsystem receives the HMI into drift Parking signal sent by a subsystem ( ADAVPOperService.
ADAVPOper. IdtADAVPOperRequest.ParkingButtonCmd.SelectRotPark = 0x01 [Rotation Parking]), ASM needs to
plan the parking path in accordance with the "centered parking" method for parking.

3. Wisdom Parking Strategy when There are suspended obstacles:
When APA is in the Active state, if ASM detects a suspended obstacle, And the ASM subsystem received wisdom
offset direction signal sent by a HMI ( ADAVPOperService. ADAVPOper. IdtADAVPOperRequest.ParkingButtonCmd.
DrvrAsscWisdomBtn = = 0x01 [Left] / 0 x02 [Right] / 0 x03 [Middle]) synthetic judgement and impending obstacles,
ASM controls the vehicle to preferentially offset and avoid the suspended obstacle in the opposite direction.

·  When CCP#774 ==0x04 (CAN communication), the following requirements must be achieved:
1. Wisdom Parking Key status
1.1 If all of the following conditions are met, Then, ASM must send to the HMI subsystem the following: "Left-
mooring key status is optional: PrkgBtnStsDispLeft=0x01", "right-mooring key status is optional:
PrkgBtnStsDispLeft=0x01", and "Centrally mooring key status is optional: PrkgBtnStsDispLeft=0. "x01"
(1) APA is in the Searching state
(2) There is a target parking space, and the target parking space is a vertical or inclined train space, with the space
width of the parking space being no less than the train width plus 60cm
(3) The current parking was the rear parking at that time
(4) When ASM determines that the parking space supports non-drift parking and ASM does not receive the signal
sent by HMI to enter drift parking ( DriftPrkgReqCAN!) =0x01).
1.2 When condition 1.1 is not met, ASM must send three hidden signals to the HMI subsystem ( PrkgBtnStsDispLeft
=0x00& PrkgBtnStsDispLeft=0x01& PrkgBtnStsDispLeft=0x01).

2. Wisdom Parking Park_In mode
2.1 When the ASM subsystem receives the messages "Left Berth ( DrvrAsscWisdomBtn=0x01[Left])", "Right berth (
DrvrAsscWisdomBtn=0x02[right])", and "Center berth ( DrvrAsscWisdomBtn=0x)" sent by the HMI subsystem When
any one of the parking request signals, ASM needs to plan the parking path in the corresponding way for parking. If
ASM does not receive the key selection status sent by HMI, ASM needs to dock in the center.
2.2 When the ASM subsystem receives the signal sent by the HMI subsystem to enter drift parking (
DriftPrkgReqCAN=0x01), the ASM needs to plan the parking path in the "centered parking" manner for parking.

3. Wisdom Parking Strategy when There are suspended obstacles:
When APA is in the Active state, if ASM detects a suspended obstacle and the ASM subsystem receives the
intelligent offset direction signal sent by HMI ( DrvrAsscWisdomBtn=0x01[Left]/0x02[Right]/0x03[Middle]) and
determines that it is in the same direction as the suspended obstacle, ASM controls the vehicle to preferentially
offset and avoid the suspended obstacle in the opposite direction.

<!-- end p.112 -->

#### 839727 v4 DPA Control Mode

> **需求 `839727`** · 版本 `v4` · 起始于 p.113

| 字段 | 值 |
| --- | --- |
| 标题 | DPA Control Mode |
| Purpose | DPA Control Mode |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 113 页**

<details><summary>展开本页原文截图</summary>

![p.113](assets/pages/p113.png)

</details>

前提：整车配置有自动泊车功能（CCP142==86）
·  当CCP#774 ==0x02 || 0x03（以太网通讯），ASM子系统收到HMI发送的漂移泊车

 开启信号 ADAVPOperService. ADAVPOper. IdtADAVPOperRequest
.ParkingButtonCmd.SelectRotPark=0x01[Rotation Parking]，
·  当CCP#774 ==0x04（CAN通讯），ASM子系统收到HMI发送的漂移泊车开启信号 DriftPrkgReqCAN

   =0x01/0x02/0x03，

控车过程中需执行以下逻辑：

1.控制方向盘角度回到0位
2.控制车辆刹停后发送建压请求信号PrkgStandstillReq=0x01
3.建压完成StandStillMgrStsForHld==0x03后，若当前挡位不是D挡DrvgDirDes != 0x03，需要根据路径规划
请求到D挡GearPrkgAssiReqGroup=0x03（加减速方案挡位信号）/ GearSapaToBrkReq=0x03（SV接口方案

挡位信号）

4.挡位切换成功后根据路径规划去请求相应的锁轮模式DPACtrlModReq
5.当接收到Propulsion系统反馈的锁轮完成信号 WhlLockStatus = 0x01、旋转泊车信号 RotaSuspReq=0x02；若
后，再向Propulsion系统发送漂移泊车旋转目标角度信号 DPAAgReqGroup.TrgtAg、旋转角度请求信号
DPAAgReqGroup.RtonAgReq，旋转过程中ASM子系统须实时发送车身实际角度信号 DPAAgReqGroup
.VehAtaRtonlAg 给Propulsion；

6.旋转到合适位置后需要发送暂停漂移信号，等待车辆静止后，发送请求松轮请求信号；以便在漂移泊车中，车辆

能进行旋转并且旋转到规划的位置；

控制锁轮具体模式及对应信号值如下：

| 序号 | 组合方式 {锁轮} | 组合方式 {驱动轮} | 转动 方向 | 甩头/甩尾 | 信号 |
| --- | --- | --- | --- | --- | --- |
| &nbsp; | 左前轮 | 右前轮+左后轮+右后轮 | 左 | 甩尾 | DPACtrlModReq=0x01 |
| &nbsp; | 左前轮 | 右前轮+左后轮+右后轮 | 右 | 甩尾 | DPACtrlModReq=0x02 |
| &nbsp; | 右前轮 | 左前轮+左后轮+右后轮 | 左 | 甩尾 | DPACtrlModReq=0x03 |
| &nbsp; | 右前轮 | 左前轮+左后轮+右后轮 | 右 | 甩尾 | DPACtrlModReq=0x04 |
| &nbsp; | 左后轮 | 左前轮+右前轮+右后轮 | 左 | 甩头 | DPACtrlModReq=0x05 |
| &nbsp; | 左后轮 | 左前轮+右前轮+右后轮 | 右 | 甩头 | DPACtrlModReq=0x06 |
| &nbsp; | 右后轮 | 左前轮+右前轮+左后轮 | 左 | 甩头 | DPACtrlModReq=0x07 |

<details><summary>该表原文裁图（p.113 · 表 1） · CSV: [下载](assets/tables/p113_t1.csv)</summary>

![表 1@p.113](assets/pages/p113_t1.png)

</details>

<!-- table ok p.113 t1 bbox=(46.413331773546005, 613.679931640625, 528.0, 785.7599487304688) -->

<!-- end p.113 -->

**原文：源 PDF 第 114 页**

<details><summary>展开本页原文截图</summary>

![p.114](assets/pages/p114.png)

</details>

| 右后轮 | 左前轮+右前轮+左后轮 | 右 |
| --- | --- | --- |

<details><summary>该表原文裁图（p.114 · 表 1） · CSV: [下载](assets/tables/p114_t1.csv)</summary>

![表 1@p.114](assets/pages/p114_t1.png)

</details>

<!-- table ok p.114 t1 bbox=(81.95999908447266, 130.31993103027344, 348.99428013392856, 149.5199432373047) -->

<!-- end p.114 -->

#### 840175 v6 user-defined parking_Ethernet

> **需求 `840175`** · 版本 `v6` · 起始于 p.115

| 字段 | 值 |
| --- | --- |
| 标题 | user-defined parking_Ethernet |
| Purpose | User-defined parking_Ethernet |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 115 页**

<details><summary>展开本页原文截图</summary>

![p.115](assets/pages/p115.png)

</details>

在指尖泊车界面，须实现以下逻辑：

1.坐标系定义

坐标原点：自车车模的后轴中心

X轴：平行于地面指向车辆前方
Y轴：平行于地面指向驾驶员左侧

2.对用户选择的自定义车位位置进行路径规划：
2.1 APA处于Searching状态，ASM子系统需接收ASM拼接子系统发送的自定义车位框坐标信号
ADUserOperationService. ADUOCustomParkingInf. IdtADUOCustomParking.APAImagePointSeN（单位为
cm）、自定义车位类型 ADUserOperationService. ADUOCustomParkingInf. IdtADUOCustomParking
.ParkingTypeSeN（其中：0:垂直 1:水平 2:斜列 3:机械车位）和指尖泊车车模朝向

ADUserOperationService. ADUOCustomParkingInf. IdtADUOCustomParking.ApaCustomParkVehDirStsSeN
（其中0：默认无效 1：与开口方向一致 2：与开口方向相反）。

2.2 ASM子系统开始进行路径规划逻辑：若自定义车位框吸附功能开启 ADAVPOperService. ADAVPOper.
IdtADAVPOperRequest.ParkingButtonCmd.APAPrkgAdsorption= 0x01[On]，则须等自定义车位框吸附完成后再进

行路径规划；

注：当开始规划路径，若在10s内未规划出路径就判断为路径规划不成功；若再次接到自定义车位框坐标信号和用

户滑动或旋转自定义车位框信号变为未滑动和旋转后，则重新开始计时；

注：进行路径规划前首先判断该车位是否有障碍物，若有障碍物，则不再进行规划

3.若吸附按键为开启状态，须执行以下逻辑：
3.1 当检测到用户松开车位框（ ADUserOperationService. ADUOCustomParkingInf. IdtADUOCustomParking
.ParkingTypeSeN）时，判断ASM拼接子系统发送的车位坐标 ADUserOperationService. ADUOCustomParkingInf.
IdtADUOCustomParking.APAImagePointSeN（单位为cm）是否满足吸附逻辑（吸附逻辑见下图），若满足，则

对该车位进行吸附修正，将修正后的车位坐标（ ADPerceptionService.ADPerceptionSts.IdtADPerception

.APASlot.SlotPoints 和 ADPerceptionService.ADPerceptionSts.IdtADPerception.APASlot.SlotStatus）发送给ASM拼

<!-- end p.115 -->

**原文：源 PDF 第 116 页**

<details><summary>展开本页原文截图</summary>

![p.116](assets/pages/p116.png)

</details>

接子系统，并以此位置进行路径规划，其余逻辑不变。

3.2 若不满足吸附逻辑，直接进行路径规划，其余逻辑不变

4.指尖泊车逻辑中车位框状态：
当ASM检测到进入指尖泊车，且当前为俯视图时：
（1）若APA处于Searching状态，ASM子系统向ASM拼接子系统发送车位框显示为不可泊请求信号

0：占据(不可用)
1：非占据（可用）
2：未知
3：行人占据
4：两轮车占据
5：锥桶占据
6：地锁占据
7：禁停牌占据
8：其他障碍物占据
9：预留
并同步发送车位框位置坐标信息（ ADPerceptionService.ADPerceptionSts.IdtADPerception.APASlot.SlotPoints，

注：车位框角点顺序：左上、右上、右下、左下）：
· 路径规划失败
· 进入指尖泊车，用户未拖动车位框前，呈现初始车位框的阶段
· 路径规划中
· 用户拖动过程中

**表格（p.116 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.116](assets/pages/p116_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> （  2  ）当  APA  处于  Searching  且路径规划成功、  Pre Active  、  Active  、  Suspend  、  Completed  状态时，  ASM  子系统向
> ASM  拼接子系统发送车位框显示为可泊请求信号  ADPerceptionService  .  ADPerceptionSts  .  IdtADPerception
> .  APASlot  .  SlotStatus  =  1  ，

<!-- table degraded p.116 t1 reason=伪表头:只1个非空 / 宽表可用列1<2 llm=n -->

0：占据(不可用)
1：非占据（可用）
2：未知
3：行人占据
4：两轮车占据
5：锥桶占据
6：地锁占据
7：禁停牌占据
8：其他障碍物占据
9：预留

并同步发送车位框位置坐标信息。

（3）当APA处于Quit、Failure、Abort状态时，ASM子系统向ASM拼接子系统发送车位框隐藏请求信号（
ADPerceptionService. ADPerceptionSts.IdtADPerception.APASlot.SlotPoints，即四个点的坐标全部发默认值：

<!-- end p.116 -->

**原文：源 PDF 第 117 页**

<details><summary>展开本页原文截图</summary>

![p.117](assets/pages/p117.png)

</details>

0）。

5.在指尖泊车界面，当用户点击开始泊车按键 DrvrAsscSysBtnPush = 0x08后，ASM须以当前用户放置的位置为目

标车位进行握手控车。

6.指尖泊车界面逻辑：
当ASM子系统接收到HMI子系统发送的用户点击退出指尖泊车按键的信号时 ADUserOperationService.
ADUOCustomParkingInf. IdtADUOCustomParking.CustomParkFlag=0x01，退出指尖泊车界面，并退回至“进入指
尖泊车之前的界面”：
1.1 当APA处于Searching状态时：
（1）若进入指尖泊车之前的界面为泊入界面，则进入泊入Searching
（2）若进入指尖泊车之前的界面为泊出界面，则进入泊出Searching
1.2 当APA处于Quit状态时：
（1）若进入指尖泊车之前的界面为泊入界面，则进入泊入Quit
（2）若进入指尖泊车之前的界面为泊出界面，则进入泊出Quit

7.自定义车位框方向定义
（x1，y1）、（x2，y2）为车头方向，（x3，y3）、（x4，y4）为车尾方向，ASM子系统路径规划依此坐标进行车

头、车尾方向判断

注：1.自定义车位吸附逻辑：

**表格（p.117 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.117](assets/pages/p117_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 线车位
> 自定义车位框拖动位置与线车位重合面积  ≥2/3  （  TBD  ）且车位框的中心线与线车位的中心线夹
> 角在  -15°~15°  之间：车位框与线车位对齐，居中放置。
> 自定义车位框拖动位置与线车位重合面积＜  2/3  （  TBD  ）  或  车位框的中心线与线车位的中心线
> 夹角超出  ±15°  ：自定义车位框完全贴合用户拖动的位置，不做对齐修正
> 空旷地面  1.  空旷地面一侧有路沿
> 当车位框距离路沿  ≥30cm  ，车位框停留在用户拖动的位置；当车位框距离障碍物＜  30cm  ，且
> 自定义车位框长边与路沿的夹角在  -15~15°  之间，用户松手自动贴边至路沿，使车位框与路沿
> 齐平，相距  15cm  。

<!-- table degraded p.117 t1 reason=格数稀疏4<7.2 llm=n -->

<!-- end p.117 -->

**原文：源 PDF 第 118 页**

<details><summary>展开本页原文截图</summary>

![p.118](assets/pages/p118.png)

</details>

**表格（p.118 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.118](assets/pages/p118_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 2.  空旷地面一侧有墙壁
> 当车位框距离墙壁  ≥30cm  ，车位框停留在用户拖动的位置；当车位框距离墙壁＜  30cm  ，且自
> 定义车位框长边当前与路沿的夹角在  -15~15°  之间，用户松手自动贴边至墙壁，使车位框与路
> 沿齐平，相距  30cm  。
> 3.  空旷地面一侧有旁车
> 当车辆与旁车之间的通道满足自定义车位框的放置要求，当自定义车位框与他车边缘夹角在  -
> 15°~15°  之间，且车位框距离他车边缘＜  15cm(  允许入侵旁车边缘  )  ，车位框自动与他车边缘齐
> 平，相距  15cm  。
> 可能情况：
> 最终效果：
> 以上三种策略优先级为：墙壁＞路沿＞旁车

<!-- table degraded p.118 t1 reason=伪表头:只1个非空 / 格数稀疏2<19.8 llm=n -->

自定义车位框吸附KPI要求

| KPI类型 | KPI数值要求 |
| --- | --- |
| 吸附划线车位时的位置要求 | 居中放置 |
| 吸附划线车位时允许的横向偏差 | ±10cm |
| 吸附划线车位时允许的纵向偏差 | ±10cm |
| 吸附周边障碍物（路沿/墙壁/他车）边缘的位置要求 | 车身与障碍物边缘平行 |
| 吸附周边障碍物（路沿/墙壁/他车）边缘允许的横向偏差 | ±10cm |
| 吸附周边障碍物（路沿/墙壁/他车）边缘允许的纵向偏差 | 车辆中心与障碍物的夹角≤5° |
| 吸附成功率 | ≥90% |
| 吸附车位耗时 | ≤0.5s |

<details><summary>该表原文裁图（p.118 · 表 2） · CSV: [下载](assets/tables/p118_t2.csv)</summary>

![表 2@p.118](assets/pages/p118_t2.png)

</details>

<!-- table ok p.118 t2 bbox=(46.4057126726423, 644.5799560546875, 554.3485456194196, 775.4399566650391) -->

<!-- end p.118 -->

**原文：源 PDF 第 119 页**

<details><summary>展开本页原文截图</summary>

![p.119](assets/pages/p119.png)

</details>

Eng
In the custom parking interface, the following logic must be implemented:
1.Definition of coordinate system
Coordinate origin: the center of the rear axle of the car model
X-axis: Parallel to the ground pointing in front of the vehicle
Y-axis: Parallel to the ground pointing to the left of the driver

2. Path planning for the custom parking space locations selected by users:
2.1 APA is in the Searching state ASM subsystem receives the ASM splicing custom parking frame coordinate
signal sent by a subsystem ADUserOperationService. ADUOCustomParkingInf. IdtADUOCustomParking
.APAImagePointSeN (in cm) and pick up Received the ASM shows that the system sends the custom car type
ADUserOperationService. ADUOCustomParkingInf. IdtADUOCustomParking.ParkingTypeSeN,（including:0:

Vertical  1: Level、2: Diagonal arrangement、3: Mechanical parking Spaces ）andFingertips parking car model
towards ADUserOperationService. ADUOCustomParkingInf. IdtADUOCustomParking.
ApaCustomParkVehDirStsSeN (including 0: invalid default 1: Consistent with the opening direction 2: Opposite to
the opening direction.

2.2 The ASM subsystem begins the path planning logic: If the custom car box open ADAVPOperService adsorption
function. ADAVPOperService. ADAVPOper. IdtADAVPOperRequest.ParkingButtonCmd.APAPrkgAdsorption= 0x01
[On]. Then, the path planning should be carried out only after the custom parking space frame is fully attached.
Note: When starting to plan the path, if the path is not planned within 10 seconds, it is judged as an unsuccessful
path planning. If the custom parking space frame coordinate signal is received again and the user's sliding or
rotating custom parking space frame signal changes to no sliding or rotation, the timing will be restarted.
Note: Before conducting route planning, first determine whether there are any obstacles in the parking space. If
there are obstacles, no further planning will be carried out

3. If the adsorption button is in the on state, the following logic must be executed:
3.1 when detected user loosen parking box ( ADUserOperationService. ADUOCustomParkingInf.
IdtADUOCustomParking.ParkingTypeSeN), Determine the parking space coordinates sent by the ASM splicing
subsystem ADUserOperationService. ADUOCustomParkingInf. IdtADUOCustomParking.APAImagePointSeN (in

cm) whether meet the adsorption logic (see below adsorption logic If the figure is met, the parking space will be
adsorbed and corrected. The revised parking space coordinates ( ADPerceptionService.ADPerceptionSts.

IdtADPerception.APASlot.SlotPoints and ADPerceptionService.ADPerceptionSts.IdtADPerception

.APASlot.SlotStatus) sent to the ASM splicing subsystem, and position of path planning, the rest of the logic

remains the same.
3.2 If the adsorption logic is not satisfied, proceed directly with path planning, while the rest of the logic remains
unchanged

4. The status of parking space boxes in the fingertip parking logic:

<!-- end p.119 -->

**原文：源 PDF 第 120 页**

<details><summary>展开本页原文截图</summary>

![p.120](assets/pages/p120.png)

</details>

When ASM detects entry into fingertip parking and the current view is top view:
(1) If APA is in the Searching state, Subsystems of ASM to ASM splicing send parking box shows as not berth

| APASlot | .SlotStatus |
| --- | --- |
| &nbsp; | &nbsp; |

<details><summary>该表原文裁图（p.120 · 表 1） · CSV: [下载](assets/tables/p120_t1.csv)</summary>

![表 1@p.120](assets/pages/p120_t1.png)

</details>

<!-- table ok p.120 t1 bbox=(361.44000244140625, 163.7999267578125, 445.44000244140625, 180.83993530273438) -->

0: Occupied (unavailable)
1: Non-occupied (available)
2: Unknown
3: Pedestrian occupation
4: Occupied by two-wheelers
5: Cone bucket occupation
6: Ground lock occupation
7: No suspension of license plate occupation
8: Occupied by other obstacles
9: Reserved
Parking Spaces and the synchronous frame position coordinates information ( ADPerceptionService.

ADPerceptionSts.IdtADPerception.APASlot.SlotPoints, note: parking frame angular point order: upper left, upper

right, lower right, lower left) :
·  Path planning failed
·  When entering Fingertip Parking, the initial parking frame is presented before the user drags it
·   In path planning
·   During the user's dragging process

(2) When APA is in the states of Searching and successful path planning, pre-active, Active, Suspend, and
Completed, Subsystems of ASM to ASM splicing send parking box shows to be anchored request signal
ADPerceptionService.ADPerceptionSts.IdtADPerception.APASlot.SlotPoints = 1,

0: Occupied (unavailable)
1: Non-occupied (available)
2: Unknown
3: Pedestrian occupation
4: Occupied by two-wheelers
5: Cone bucket occupation
6: Ground lock occupation
7: No suspension of license plate occupation
8: Occupied by other obstacles
9: Reserved
And simultaneously send the position coordinate information of the parking space frame.

(3) When APA is in the Quit, Failure, or Abort state, Subsystems of ASM to ASM splicing send parking box hidden
request signal ( ADPerceptionService.ADPerceptionSts.IdtADPerception.APASlot.SlotPoints, namely four points

coordinates all hair default: 0).

<!-- end p.120 -->

#### 852834 v1 Dectect Parking Slot in any vehicle attitude

> **需求 `852834`** · 版本 `v1` · 起始于 p.121

| 字段 | 值 |
| --- | --- |
| 标题 | Dectect Parking Slot in any vehicle attitude |
| Purpose | Dectect Parking Slot in any vehicle attitude |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 121 页**

<details><summary>展开本页原文截图</summary>

![p.121](assets/pages/p121.png)

</details>

5. On the fingertip parking interface, when the user clicks the start parking button DrvrAsscSysBtnPush = 0x08,
ASM must take the current parking position of the user as the target parking space to handle and control the
vehicle.

6. Fingertip parking interface logic
When the ASM subsystem receives the HMI subsystem send when users click exit fingertips parking key signal
ADUserOperationService. ADUOCustomParkingInf. IdtADUOCustomParking.CustomParkFlag=0x01, Exit the
Fingertip Parking interface and go back to "Interface before entering Fingertip Parking" :
1.1 When APA is in the Searching state:
(1) If the interface before entering Fingertip Parking is the parking entry interface, then enter Parking Entry
Searching
(2) If the interface before entering the Fingertip parking is the parking exit interface, then enter the Parking Exit
Searching
1.2 When APA is in the Quit state:
(1) If the interface before entering Fingertip Parking is the parking interface, then enter Parking Quit
(2) If the interface before entering Fingertip Parking is the exit interface, then enter exit Quit

7. Customize the orientation definition of parking space frames
(x1, y1), (x2, y2) represent the direction of the front of the vehicle, and (x3, y3), (x4, y4) represent the direction of
the rear. The ASM subsystem path planning determines the directions of the front and rear of the vehicle based on
these coordinates.

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm.>>

1.针对已释放的车位，当满足以下任意条件时，须保持车位能稳定释放并且可以支持自动泊车：

1.1.车辆搜索到可泊车位（划线+空间+机械车位类型）时，用户控制自身车辆与可泊车位形成任意夹角
（0~360°），已释放车位依然能保持稳定的可泊性；(如下图所示)

<!-- end p.121 -->

**原文：源 PDF 第 122 页**

<details><summary>展开本页原文截图</summary>

![p.122](assets/pages/p122.png)

</details>

1.2.若自车部分侵占可泊车位（划线车位）时，已释放车位依然能保持稳定的可泊性；(如下图所示)

1 3 针对有轮档的水平划线车位，且车头方向与有轮档的车位朝向相反，需要释放该车位的可泊性，完成掉头泊入

<!-- end p.122 -->

#### 1030314 v3 Rearview mirror folding and unfolding strategy when active

> **需求 `1030314`** · 版本 `v3` · 起始于 p.123

| 字段 | 值 |
| --- | --- |
| 标题 | Rearview mirror folding and unfolding strategy when active |
| Purpose | Rearview mirror folding and unfolding strategy when active |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 123 页**

<details><summary>展开本页原文截图</summary>

![p.123](assets/pages/p123.png)

</details>

车位的路径规划

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

一、泊入控车前

ASM子系统不会请求展开或折叠外后视镜（不区分车位类型）

二、泊出控车前

ASM子系统不会请求展开或折叠外后视镜（不区分车位类型）

三、泊入控车后

1.当APA处于泊入Active状态下：
1.1 在泊入机械车位或窄车位，且处于最后一步单步轨迹时：
（1）若车辆最后一段路径轨迹的起点在后轴中心离库位入口 >= 50cm处的位置，ASM向Window Mirror&Roof
Control子系统发送外后视镜折叠请求信号 MirrOpenClsReq==0x1。
（2）若车辆最后一段路径轨迹的起点在后轴中心离车位入口 < 50cm处的位置，则车辆刹停后，ASM向Window
Mirror&Roof Control子系统发送外后视镜折叠请求信号 MirrOpenClsReq==0x1，折叠完成后再起步泊入车位。
1.2 当（泊入非机械车位，且非窄车位时）||（泊入机械车位或窄车位，且未处于最后一步轨迹）时：

<!-- end p.123 -->

**原文：源 PDF 第 124 页**

<details><summary>展开本页原文截图</summary>

![p.124](assets/pages/p124.png)

</details>

ASM不会请求展开或折叠外后视镜。
2.当APA处于Abort、Completed状态下：
若泊入Active过程中ASM请求了Window Mirror&Roof Control子系统折叠外后视镜后，ASM由Active状态跳变为
Abort或Completed状态时，ASM不向Window Mirror&Roof Control子系统发送外后视镜展开请求信号，保持后视镜
折叠 MirrFoldStsAtPass== 0x02/ MirrFoldStsAtDrvr == 0x02。

四、泊出控车后

当APA处于泊出Pre Active状态下：
1.若后视镜此时为展开状态：
1.1 若ASM检测到车位为窄车位或机械车位时：
（1）ASM向Window Mirror&Roof Control子系统发送外后视镜折叠请求信号 MirrOpenClsReq==0x1，并开始泊出进

程。

（2）在泊出过程中，当满足条件2.1、2.2时，ASM向Window Mirror&Roof Control子系统发送外后视镜展开请求信
号 MirrOpenClsReq==0x2。
1.2 若ASM检测到车位为非窄车位且非机械车位时：
ASM不会请求折叠外后视镜，正常完成泊出流程。
2.若后视镜此时为折叠状态：
2.1 若ASM检测到车位为机械车位时：车辆B柱驶出载车板尽头+1m（标定量）（见下图），ASM向Window
Mirror&Roof Control子系统发送外后视镜展开请求信号 MirrOpenClsReq==0x2。
2.2 若ASM检测到车位为非机械车位时：车辆B柱驶出库口车位线（可标定）时，ASM向Window Mirror&Roof
Control子系统发送外后视镜展开请求信号 MirrOpenClsReq==0x2。

五、后视镜折叠时的视图需求

**表格（p.124 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.124](assets/pages/p124_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> CCP#774 ==0x02 \|\| 0x03  （以太网通讯）

<!-- table degraded p.124 t1 reason=伪表头:匹配== llm=n -->

**表格（p.124 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.124](assets/pages/p124_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 1.  当  ASM  向  Window Mirror&Roof Control  子系统发送后视镜折叠请求信号  MirrO
> HMI  发送视图切换的信号  ADAVPStsService  .ApaParkingStatus.ViewSwitchReq  ：
> （  1  ）若环视摄像头部署在后视镜壳上，则不切换为轮毂视图，  ASM  给  HMI  发送

<!-- table degraded p.124 t2 reason=伪表头:匹配^\s*\d+[、)\.] llm=n -->

.ApaParkingStatus.ViewSwitchReq ==0x00

<!-- end p.124 -->

#### 1031987 v3a1 Send prompt information to the HMI based on the DWM table

> **需求 `1031987`** · 版本 `v3a1` · 起始于 p.125

| 字段 | 值 |
| --- | --- |
| 标题 | Send prompt information to the HMI based on the DWM table |
| Purpose | Send prompt information to the HMI based on the DWM table |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 125 页**

<details><summary>展开本页原文截图</summary>

![p.125](assets/pages/p125.png)

</details>

（2）若环视摄像头部署在后视镜柱上，则切换为轮毂视图，ASM给HMI发送 ADAVPStsService
.ApaParkingStatus.ViewSwitchReq ==0x01
2. 当ASM子系统给HMI子系统发送 ADAVPStsService.ApaParkingStatus.ViewSwitchReq ==0x01信号后，若ASM子

**表格（p.125 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.125](assets/pages/p125_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> Req  ==0x1  时，需要再同步向
> 的信号。

<!-- table degraded p.125 t1 reason=伪表头:只1个非空 llm=n -->

注：当用户点击切换至其他视图时，优先相应用户的请求。

·  CCP#774 ==0x04（CAN通讯），须实现以下需求：

**表格（p.125 · 表 2）· 复杂表以原文裁图呈现**

![表 2@p.125](assets/pages/p125_t2.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> 1.  当  ASM  向  Window Mirror&Roof Control  子系统发送后视镜折叠请求信号  MirrO
> HMI  发送视图切换的信号  ViewLayoutReq  ：
> （  1  ）若环视摄像头部署在后视镜壳上，则不切换为轮毂视图，  ASM  给  HMI  发送
> （  2  ）若环视摄像头部署在后视镜柱上，则切换为轮毂视图，  ASM  给  HMI  发送  Vie
> 2.  当  ASM  子系统给  HMI  子系统发送  ViewLayoutReq  ==0x01  信号后，若  ASM  子系
> 子系统发送后视镜展开请求信号  MirrOpenClsReq  ==0x1  时，需要再同步向  HMI  发

<!-- table degraded p.125 t2 reason=伪表头:匹配^\s*\d+[、)\.] llm=n -->

==0x00的信号。

注：当用户点击切换至其他视图时，优先相应用户的请求。

**表格（p.125 · 表 3）· 复杂表以原文裁图呈现**

![表 3@p.125](assets/pages/p125_t3.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v3a1 change log:
> 增加区分高低配发送  DWM  表逻辑，高配采用以太，低配采用  CAN  。

<!-- table degraded p.125 t3 reason=伪表头:匹配change\s*log llm=n -->

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

ASM检测到触发条件满足时需依据DWM表给HMI发送对应文言、语音播报、chime 音。

注：

高配（即CCP744=02/03）DWM表通过以太网发送UID: ADAlertService. ADAlertAlarmInfoInfSts
.IdtADAlertAlarmInfoInfSts.AlarmID=相应的UID。

低配（即CCP744=04）DWM表通过CAN通讯发送UID: PrkgFctFltUID=相应的UID。

<!-- end p.125 -->

#### 1042949 v1a1 APA Lighting Requirements

> **需求 `1042949`** · 版本 `v1a1` · 起始于 p.126

| 字段 | 值 |
| --- | --- |
| 标题 | APA Lighting Requirements |
| Purpose | APA Lighting Requirements |
| Verification Method | Test |
| Legacy ID | — |

**原文：源 PDF 第 126 页**

<details><summary>展开本页原文截图</summary>

![p.126](assets/pages/p126.png)

</details>

**表格（p.126 · 表 1）· 复杂表以原文裁图呈现**

![表 1@p.126](assets/pages/p126_t1.png)

> **以下为上表原文文本（未通过结构化识别，请以上方裁图为准）**
>
> v1a1 change log:
> 删除：注：  E05M-FS  项目没有转向拨杆，只有快拆开关提供的转向开关信号，当
> CCP#1==0xC9  时，使用  E05M-FS  快拆开关信号：
> （  1  ）  .  在水平向左泊出时，  ASM  子系统须持续发送打开左转向灯信号
> TurnIndcrSwt==0x01  ，直至退出该状态时清除该信号；
> （  2  ）  .  在水平向右泊出时，  ASM  子系统须持续发送打开右转向灯信号
> TurnIndcrSwt==0x02  ，直至退出该状态时清除该信号；

<!-- table degraded p.126 t1 reason=伪表头:匹配== / 格数稀疏2<2.8 llm=n -->

<<Template Note: To print in A4 format the width of the description field content (pictures and tables) must be limited to 17 cm. If the aspect
ratio of the inserted image is greater than 1.3:1, the image should be inserted into the requirement as an attachment>>

1、双闪灯：
（1）. 当APA处于Suspend状态时，ASM子系统需要给Exterior Light发送显示双闪灯的信号 RCVEmgyLampReq
=0x2。

（2）. 当不满足条件1时，ASM子系统不给Exterior Light发送显示双闪灯的信号。

2、转向灯：
当APA处于泊出Active时，若泊出方向为向左前、左后、右前、右后时，ASM需要在切换挡位前，给Exterior Light

发送显示相应转向灯的信号（切换挡位后，不再发送显示信号），具体如下：

（1）.在水平向左泊出时，ASM子系统须持续发送打开左转向灯信号 RCVEmgyLampReq==0x03/TurnIndcrSwt
==0x01，直至退出该状态时清楚该信号；

（2）.在水平向右泊出时，ASM子系统须持续发送打开右转向灯信号 RCVEmgyLampReq==0x04/TurnIndcrSwt
==0x02，直至退出该状态时清楚该信号；

此时若进入Suspend，再进入Active后，ASM不再给Exterior Light发送显示转向灯的信号。

<!-- end p.126 -->
