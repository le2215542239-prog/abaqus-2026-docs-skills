# Chapter 010: Analysis Techniques（3/7）

> 来源：Abaqus Analysis Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：AM Thermomechanical/Eigenstrain-Based 概览、Powder Bed（trajectory/pattern 法）、FDM 与 LDED、Eigenstrain Powder Bed、Machining/Material Removal、ABQ_AM_EigenStrain_* 与 ABQ_AM_MaterialDeposition_* 参数表类型

## 核心要点
本章讲增材制造（AM）过程仿真的两大路线（热机顺序耦合、eigenstrain 固有应变法）与各工艺的 special-purpose 技术，以及配套 `ABQ_AM_*` 参数表/事件序列。做打印变形与残余应力预测时查阅。

## 关键概念
- **Thermomechanical（顺序热-力）**：瞬态热传导（渐进沉积 + 移动热源）→ 静态应力分析由温度场驱动；可含支撑结构与基板。
- **Eigenstrain（固有应变/假定应变）**：单次应力分析，单元激活时施加预定义 eigenstrain 代表过程引起的非弹性变形；σ = D_el:(ε − ε*)；建模快但更近似；可后续做去支撑、性能测试分析。
- **Progressive element activation**：层层沉积的模拟机制（见 ch009）。
- **Special-purpose 技术**：内置用户子程序（名以 `ABQ_` 开头），通过 table collection 驱动，无需自编子程序；2025 FD04 起内置表类型定义自动生成（SIM 输出除外）。
- **Table collection 前缀约定**：trajectory-based 用 `ABQ_AM`、热机 pattern-based 用 `ABQ_TMP`、eigenstrain pattern-based 用 `ABQ_EIG`。

## 命令与 API
**工艺→方法映射**：
- **Powder bed（SLS/SLA）**：trajectory-based（event series 定义 recoater 中心运动，infinite line 交切约定；`ABQ_AM_MaterialDeposition` 设 Deposition Process = `Roller`）或 pattern-based（不需轨迹，定义矩形 patch 单元胞的扫描图案）。
- **FDM / LDED**：event series 定义喷嘴运动；`ABQ_AM_MaterialDeposition` 设 Deposition Process = `Bead`；`ABQ_AM_MaterialDeposition_Bead` 定义 bead 高宽（矩形截面假设）。
- **Machining/Removal**：`ABQ_AM_MaterialRemoval`（1 参数 Event Series，必须）+ `ABQ_AM_MaterialRemoval_Bead`；event series 至少一个字段定义工具 on/off，另可 5 字段定义变高宽与刀具方向向量。
- **Eigenstrain powder bed**：pattern-based 或 trajectory-based；`ABQ_AM_EigenStrain_Method`（1 参数，Activation Type = `PatternBased|TrajectoryBased`，必须）。

**ABQ_AM_EigenStrain_* 参数表**：

| 表类型 | 参数数 | 备注 |
|---|---|---|
| `ABQ_AM_EigenStrain_Method` | 1 | 必须，激活方式 |
| `ABQ_AM_EigenStrain_Define` | 6 | eigenstrain 分量定义 |
| `ABQ_AM_EigenStrain_Activation_Advanced` | 5 | 高级激活 |
| `ABQ_AM_EigenStrain_PatternBased_Activation` | 13 | pattern 激活（必须） |
| `ABQ_AM_EigenStrain_PatternBased_Define` | 6 | pattern 定义 |
| `ABQ_AM_EigenStrain_PatternBased_Advanced` | 2 | `SWEEP|LAYERBYLAYER` + One Slice per Time Increment |
| `ABQ_AM_EigenStrain_PatternBased_ScanStrategies` | 1 | 必须，可多组数据 |
| `ABQ_AM_EigenStrain_PatternBased_ScanStrategy_Define` | 8 | 扫描策略 |
| `ABQ_AM_EigenStrain_PatternBased_ScanStrategy_Define_Elset` | 3 | 按单元集指派 |
| `ABQ_AM_EigenStrain_TrajectoryBased_Activation` | — | 轨迹激活 |
| `ABQ_AM_EigenStrain_TrajectoryBased_Rules` | 1 | 规则集 |
| `ABQ_AM_EigenStrain_TrajectoryBased_Rule_Define` | 1 | 引用 EigenStrain_Define 表标签 |

**ABQ_AM_MaterialDeposition_* 参数表**：

| 表类型 | 参数数 | 备注 |
|---|---|---|
| `ABQ_AM_MaterialDeposition` | 2 | 必须：Event Series + Deposition Process（`Roller|Bead`） |
| `ABQ_AM_MaterialDeposition_Bead` | 5 | bead 高宽等 |
| `ABQ_AM_MaterialDeposition_Bead_Orientation` | 3 | bead 方向 |
| `ABQ_AM_MaterialDeposition_Advanced` | 6 | 高级 |
| `ABQ_AM_MaterialDeposition_5AxisStrategy` | 4 | 五轴策略 |
| `ABQ_AM_MaterialDeposition_VariableBeadSize` | 2 | 变宽 bead |
| `ABQ_AM_BladeInterference` | 2 | 刮刀干涉输出：Powder Thickness + Risk Factor |

**关键约束**：`ABQ_AM_MaterialDeposition`、`ABQ_AM_MovingHeatSource`、`ABQ_AM_EigenStrain_TrajectoryBased_Activation` 三类表在同一分析中**不能引用同一 event series**。

## 代码示例
```text
PARAMETER TABLE TYPE, NAME="ABQ_AM_MaterialDeposition", PARAMETERS=2
 STRING, , "Event Series", , ,
 STRING, , "Deposition Process", , "Roller|Bead",
...
EVENT SERIES TYPE, NAME="ABQ_AM_MaterialDeposition", FIELDS=1
 "On/Off State"
```
- **说明**：材料沉积参数表（必须）：引用 toolpath 事件序列并声明沉积工艺类型；配套事件序列至少含 On/Off 字段。

## 参考表
**两条仿真路线对比**：

| 方面 | 热机顺序耦合 | Eigenstrain 法 |
|---|---|---|
| 输入 | 功率、速度、扫描路径等工艺参数 | 预标定的 eigenstrain 场 |
| 成本 | 高（瞬态热 + 应力） | 低（单次应力分析） |
| 精度 | 较高 | 较近似 |
| 适用 | 工艺参数研究、温度历史 | 零件级变形/残余应力快速预测 |

## 常见误区
- **三类表共用同一 event series**：MaterialDeposition / MovingHeatSource / EigenStrain_TrajectoryBased_Activation 必须各用独立 event series。
- **SIM 格式输出时省略内置表类型定义**：自动生成机制不覆盖 SIM 输出，仍需显式提供定义（见 ch001）。
- **把 eigenstrain 当热应变**：eigenstrain 涵盖机械、热、相变全部非弹性来源，热应变只是其子集。
- **pattern-based 还去定义热源轨迹**：pattern 法不需要轨迹；定义了也不会用。

## 要点速记
1. 零件级快速预测用 eigenstrain 法；工艺窗口研究用热机顺序耦合。
2. 按工艺选 deposition process：powder bed 用 Roller，FDM/LDED 用 Bead。
3. table collection 前缀遵循 `ABQ_AM`/`ABQ_TMP`/`ABQ_EIG` 约定。
4. eigenstrain 可由实验、数值模拟或解析公式标定。
5. 打印后可接力做去支撑与服役性能分析。

## 关联
- **ch009**：progressive element activation 与 toolpath-mesh intersection 模块机制。
- **ch011**：`ABQ_AM_MaterialRemoval_*`、`ABQ_AM_MovingHeatSource_*`、`ABQ_AM_ThermoMech_*` 表类型续。
- **ch013**：顺序耦合热-应力分析的场传递机制。
- **外部概念**：inherent strain method（焊接变形预测同源）、Goldak 双椭球热源。
