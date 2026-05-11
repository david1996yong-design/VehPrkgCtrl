# VehPrkgCtrl 文档索引

本目录是 `VehPrkgCtrl.pdf` 按章节自动转写的 Markdown 版本，覆盖源 PDF 共 253 页内容。每一页都附有原始 PDF 的整页截图（可折叠），便于对照校对结构化转写是否正确。

## 如何校对

1. 打开感兴趣的章节 md；
2. 页内找到 **原文：源 PDF 第 N 页** 标识，展开 `<details>` 即可查看该页高清截图；
3. 将截图与紧随其后的字段表 / markdown 表 / 正文逐项比对；
4. 若转写缺漏或与截图不一致，请以截图（即 PDF 原文）为准。

## 章节一览

| # | 章节 | 文档编号 | 页 | 表格(md/LLM/裁图) | 文件 |
| - | --- | --- | ---: | ---: | --- |
| 00 | General Requirements | `6.3.3.10.5.1.1` | 56–126（71）| 79 (19/0/60) | [`01_general_requirements.md`](01_general_requirements.md) |
| 01 | Diagnostics | `6.3.3.10.5.1.1.1` | 127–143（17）| 46 (37/0/9) | [`02_diagnostics.md`](02_diagnostics.md) |
| 02 | KPI | `6.3.3.10.5.1.1.2` | 144–197（54）| 52 (45/0/7) | [`03_kpi.md`](03_kpi.md) |
| 03 | L3 Condition Defined | `6.3.3.10.5.1.2.1` | 198–216（19）| 39 (4/0/35) | [`04_l3_condition_defined.md`](04_l3_condition_defined.md) |
| 04 | L3 State Transition | `6.3.3.10.5.1.2.2` | 217–242（26）| 41 (20/0/21) | [`05_l3_state_transition.md`](05_l3_state_transition.md) |
| 05 | L3 State Execution | `6.3.3.10.5.1.2.3` | 243–280（38）| 42 (6/0/36) | [`06_l3_state_execution.md`](06_l3_state_execution.md) |
| 06 | L2_UID broadcast requirements | `6.3.3.10.5.1.2.3.2` | 281–308（28）| 62 (6/0/56) | [`07_l2_uid_broadcast_requirements.md`](07_l2_uid_broadcast_requirements.md) |

## 章节内容简介

### [General Requirements](01_general_requirements.md)

- **文档编号**: `6.3.3.10.5.1.1`  ·  **页范围**: p.56–p.126  ·  **表格**: 79（md 19 / LLM 0 / 裁图 60）  ·  **md 字符数**: 140,770

车辆配置、泊车以太网/CAN、泊车逻辑判定、HMI 显示与控制、DPA、任意车身姿态车位检测等通用需求。

### [Diagnostics](02_diagnostics.md)

- **文档编号**: `6.3.3.10.5.1.1.1`  ·  **页范围**: p.127–p.143  ·  **表格**: 46（md 37 / LLM 0 / 裁图 9）  ·  **md 字符数**: 48,388

诊断相关需求。

### [KPI](03_kpi.md)

- **文档编号**: `6.3.3.10.5.1.1.2`  ·  **页范围**: p.144–p.197  ·  **表格**: 52（md 45 / LLM 0 / 裁图 7）  ·  **md 字符数**: 79,617

自动泊车相关 KPI 指标、车位与场景能力要求。

### [L3 Condition Defined](04_l3_condition_defined.md)

- **文档编号**: `6.3.3.10.5.1.2.1`  ·  **页范围**: p.198–p.216  ·  **表格**: 39（md 4 / LLM 0 / 裁图 35）  ·  **md 字符数**: 33,822

L3 状态机启动前、握手前后系统故障与可恢复/不可恢复条件定义。

### [L3 State Transition](05_l3_state_transition.md)

- **文档编号**: `6.3.3.10.5.1.2.2`  ·  **页范围**: p.217–p.242  ·  **表格**: 41（md 20 / LLM 0 / 裁图 21）  ·  **md 字符数**: 36,086

OFF、Searching、Pre active、Active、Suspend、Abort、Completed 等状态之间的转换条件。

### [L3 State Execution](06_l3_state_execution.md)

- **文档编号**: `6.3.3.10.5.1.2.3`  ·  **页范围**: p.243–p.280  ·  **表格**: 42（md 6 / LLM 0 / 裁图 36）  ·  **md 字符数**: 82,462

L2/L3 状态描述与执行逻辑，包括 OFF、ON、Searching、Quit、Pre active、Failure、APA/DPA Active、Suspend、Abort、Completed。

### [L2_UID broadcast requirements](07_l2_uid_broadcast_requirements.md)

- **文档编号**: `6.3.3.10.5.1.2.3.2`  ·  **页范围**: p.281–p.308  ·  **表格**: 62（md 6 / LLM 0 / 裁图 56）  ·  **md 字符数**: 54,348

L2 UID 广播相关需求。

## 输出目录说明

```
VehPrkgCtrl/
├── index.md                     # 本文件
├── <slug>.md …                  # 7 个章节 md
├── assets/pages/pNNN.png        # 整页原文截图（150 DPI）
├── assets/pages/pNNN_tK.png     # 每张表的独立裁图（200 DPI）
└── assets/tables/pNNN_tK.csv    # 合格表的 CSV 副本（UTF-8 BOM）
```

> 说明：转写由 `convert_pdf.py` 自动生成。表格识别分三档落地：
> 1. **PyMuPDF 结构化识别**：`page.find_tables()` + 质量体检（列数一致性、空列率、单元格长度、宽表稀疏等）；合格者输出为标准 GFM 表格并附 CSV 下载与原文裁图折叠。
> 2. **LLM 视觉识别**：不合格者把裁图喂给 `claude` CLI（sonnet 模型）重新识别，产物作为 GFM 表格直接嵌入；LLM 输出会经过结构校验（首行管道、分隔符行、列数一致），通过才使用，结果缓存到 `.llm_table_cache/`。
> 3. **裁图 + 引用块原文**：LLM 识别失败或未启用时，直接嵌入裁图并把该区域文字按顺序放进引用块，确保对人和 AI 均可靠且可检索。
>
> 需求字段表从正文中识别 `Purpose` / `Verification Method` / `Legacy ID` 提取；页眉/页脚已按坐标与关键字过滤。
