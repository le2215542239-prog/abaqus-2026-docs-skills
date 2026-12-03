# Chapter 011: Analysis Techniques（4/7）

> 来源：Abaqus Analysis Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：ABQ_AM_MaterialDeposition_VariableBeadSize、ABQ_AM_MaterialRemoval_*、ABQ_AM_MovingHeatSource_*（Goldak/Uniform/5Axis/Advanced）、ABQ_AM_ThermoMech_* 系列、ABQ_AM_AbsorptionCoeff、ABQ_AM_HeatSourceTrajectory_RuleID 等事件序列类型

## 核心要点
本章是增材制造 special-purpose 技术参数表参考（续 ch010）：材料去除、移动热源（Goldak/Uniform）、热机 pattern 系列、吸收系数属性表与工具轨迹事件序列。编写 AM table collection 时逐字查表名与参数。

## 关键概念
- **Moving heat source**：移动热流模拟激光加热；能量分布类型 `Concentrated|Uniform|Goldak`。
- **Box toolpath 细分**：Uniform 分布把长方体细分为小盒，按体积比分摊体积热流（JT⁻¹L⁻³）；细分越多分布越匀但成本越高；细分数设 0 则自动按特征单元体积分。
- **5 轴策略**：`*_5AxisStrategy` 表定义五轴运动方向；`*_VariableCrossSection` / `VariableBeadSize` 支持沿轨迹变截面。
- **事件序列（event series）字段语义**：MaterialDeposition = On/Off State；PowerMagnitude = 功率（JT⁻¹）；HeatSourceTrajectory_RuleID = 规则 ID；MovingHeatSource_5AxisStrategy_VariableCrossSection = 6 字段。

## 命令与 API
**热源参数表**：

| 表类型 | 参数数 | 关键参数 |
|---|---|---|
| `ABQ_AM_MovingHeatSource` | 2 | Event Series + Energy Distribution（`Concentrated|Uniform|Goldak`），必须 |
| `ABQ_AM_MovingHeatSource_Goldak` | 10 | `SubDivX/Y/Z`、`a`、`b`、`cf`、`cr`、`ff`、`fr`、`BoxSizeFactor` |
| `ABQ_AM_MovingHeatSource_Uniform` | — | `BoxLengthX/Y/Z`、`SubDivX/Y/Z`（Uniform 时必须） |
| `ABQ_AM_MovingHeatSource_5AxisStrategy` | 4 | 五轴 |
| `ABQ_AM_MovingHeatSource_Advanced` | — | 高级 |
| `ABQ_AM_MovingHeatSource_VariableBeadSize` | 2 | 变宽 |

Goldak 双椭球模型：前后椭球半轴 cf/cr、宽度 a、深度 b、前后能量分数 ff/fr。

**材料去除系列**（与沉积镜像）：

| 表类型 | 参数数 |
|---|---|
| `ABQ_AM_MaterialRemoval` | 1（Event Series，必须） |
| `ABQ_AM_MaterialRemoval_Bead` | 5 |
| `ABQ_AM_MaterialRemoval_Bead_Orientation` | 3 |
| `ABQ_AM_MaterialRemoval_Advanced` | — |
| `ABQ_AM_MaterialRemoval_5AxisStrategy` | 4 |
| `ABQ_AM_MaterialRemoval_VariableBeadSize` | 2 |
| `ABQ_AM_MaterialDeposition_VariableBeadSize` | 2 |

**ABQ_AM_ThermoMech_*（pattern-based 热机法，table collection 前缀 `ABQ_TMP`）**：
- `ABQ_AM_ThermoMech_PatternBased_Activation`（13，必须）；`..._Define`（6）；`..._Advanced`（2：Activation Technique `SWEEP|LAYERBYLAYER` + Number of Slices per Time Increment，默认 1）。
- `ABQ_AM_ThermoMech_PatternParameters`（1，必须）：引用 `*ACTIVATE ELEMENTS` 中 table collection 名。
- `ABQ_AM_ThermoMech_ScanParameter_Define`（4，必须，可多表、唯一标签）：`Power`、`Hatch Spacing`、`Speed`、`On Time Fraction`。
- `ABQ_AM_ThermoMech_PatternBased_ScanStrategies`（1，必须，多组）；`..._ScanStrategy_Define`（8）；`..._ScanStrategy_Define_Elset`（3）。
- 属性表 `ABQ_AM_AbsorptionCoeff`（PROPERTIES=1）：激光加热吸收系数（0–1），放入分布式载荷定义的 table collection。

## 代码示例
```text
PARAMETER TABLE TYPE, NAME="ABQ_AM_MovingHeatSource_Goldak", PARAMETERS=10
 INTEGER, , "SubDivX", , ,   INTEGER, , "SubDivY", , ,   INTEGER, , "SubDivZ", , ,
 FLOAT, , "a", , ,   FLOAT, , "b", , ,
 FLOAT, , "cf", , ,  FLOAT, , "cr", , ,
 FLOAT, , "ff", , ,  FLOAT, , "fr", , ,   FLOAT, , "BoxSizeFactor", , ,
```
- **说明**：Goldak 双椭球热源参数表（必须，当 Energy Distribution=Goldak）：三个方向细分数、椭球几何（a、b、cf、cr）、前后能量分数（ff、fr）与盒尺寸因子。

## 参考表
**事件序列类型速查**：

| Event series 类型 | FIELDS | 字段含义 |
|---|---|---|
| `ABQ_AM_MaterialDeposition` | 1 | On/Off State |
| `ABQ_AM_PowerMagnitude` | 1 | Power Magnitude (JT⁻¹) |
| `ABQ_AM_HeatSourceTrajectory_RuleID` | 1 | Rule ID |
| `ABQ_AM_MaterialDeposition_5AxisStrategy_VariableCrossSection` | — | 变截面五轴沉积 |
| `ABQ_AM_MovingHeatSource_5AxisStrategy_VariableCrossSection` | 6 | 变截面五轴热源 |

## 常见误区
- **Goldak 选错能量分布类型**：`ABQ_AM_MovingHeatSource` 的 Energy Distribution 决定必须配 `_Goldak` 还是 `_Uniform` 表；不配则缺数据。
- **细分数盲目加大**：Uniform 细分增加计算成本；设 0 交给自动特征体积匹配通常足够平滑。
- **吸收系数 >1 或缺省**：`ABQ_AM_AbsorptionCoeff` 取值 0–1；缺失时激光能量不被正确吸收。
- **ScanParameter_Define 标签重复**：多个扫描参数表必须各有唯一标签，且每表只允许一组数据。

## 要点速记
1. 热源三选一并配对参数表：Concentrated（无额外表）/ Uniform / Goldak。
2. 去除（machining）与沉积（deposition）表结构镜像，但 Removal 只接受 Event Series 单参数。
3. pattern-based 热机法核心四表：Activation、PatternParameters、ScanParameter_Define、ScanStrategies。
4. 变截面/变宽工况用 `VariableCrossSection` 事件序列或 `VariableBeadSize` 表。
5. 表名与标签逐字复制，枚举值区分大小写。

## 关联
- **ch010**：AM 工艺方法学与 `ABQ_AM_EigenStrain_*` / `MaterialDeposition_*` 表。
- **ch012**：后续事件序列（`VariableCrossSection`、`PowerMagnitude`）与自适应网格。
- **ch009**：toolpath-mesh intersection 模块与用户子程序接口。
- **外部概念**：Goldak 双椭球热源模型、五轴增材（LDED）。
