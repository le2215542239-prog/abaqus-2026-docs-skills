# Chapter 012: Python commands / Calibration commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Calibration object、Behavior object、DataSet object

## 核心要点
本章覆盖材料标定（material calibration）命令：把试验数据组织为 DataSet，定义标定行为 Behavior，由 Calibration 容器管理。用 Abaqus/CAE 的标定工具从试验曲线生成材料参数时查阅。

## 关键概念
- **Calibration**：标定容器对象；`mdb.models[name].Calibration(name)` 创建（异常 InvalidNameError）。
- **DataSet**：试验数据点集；挂在标定对象下 `mdb.models[name].calibrations[name].DataSet`。
- **Behavior**：标定行为定义（各向同性弹性 ElasIsoBehavior、弹塑性 ElasPlasIsoBehavior、超弹 FeFpBehavior 等类型），字段按行为类型生效。

## 命令与 API

### DataSet(name, data=…, type="STRESS/STRAIN", form="NOMINAL")
- `data`：Float 对序列——stress/strain、force/displacement 或 transverse strain/axial strain 点对
- `type`："STRESS/STRAIN"（默认）/ "FORCE/DISPLACEMENT" / "AXIALSTRAIN/TRANSVERSESTRAIN"
- `form`："NOMINAL"（默认，原文默认值拼写为 "NOMINAl"）/ "TRUE"——名义/真实应力应变
- 异常 InvalidNameError

### Behavior 关键字段（按行为类型适用）
- **ElasIsoBehavior**：`E`（Young's modulus）、`nu`（Poisson's ratio）、`ds1Name`、`ds2Name`（两个数据集名）、`materialName`
- **ElasPlasIsoBehavior**：`ds1Name`、`ds2Name`、`yieldPoint`、`ultimatePoint`、`plasticPoints`（塑性段应力/应变点列）、`PoissonsRatio`、`elasticModulus`（弹性段模量）、`plasticPointsRange`
- **FeFpBehavior**（超弹/泡沫类标定）：`uniaxialName`、`biaxialName`（单/双轴数据集名）、`interpolation`（'linear' 或 'logarithmic'）、`uniWeight`/`biWeight`（权重，两者之和须为 1.0）
- FeFpBehavior 的 Mullins 与永久变形数据集：`uMullinsReload`、`uMullinsUnload`、`uPermSet`（字符串列表，DataSet 名）、`uPrimary`（Primary 数据集名字符串）、`uPYieldPoint`（永久数据集屈服点坐标元组）；双轴对应 `bMullinsReload`、`bMullinsUnload`、`bPermSet`、`bPrimary`、`bPYieldPoint`
- 通用：`name`（行为名）

## 代码示例
```python
cal = mdb.models['Model-1'].Calibration(name='Steel-Cal')
cal.DataSet(name='Uniaxial-1',
    data=((0.0, 0.0), (0.002, 400.0), (0.05, 480.0)),
    type='STRESS/STRAIN', form='TRUE')
```
- **说明**：创建标定容器并录入一条真实应力-塑性应变试验曲线数据集。

## 常见误区
- **数据集 form 不匹配**：标定弹塑性需真实应力/塑性应变；用 NOMINAL 数据标定大变形材料会得到错误曲线。
- **uniWeight + biWeight ≠ 1.0**：FeFpBehavior 中两权重之和必须为 1.0，否则标定无意义。
- **字段张冠李戴**：Behavior 各字段严格按行为类型生效（如 E/nu 仅 ElasIsoBehavior），传错类型字段被忽略。

## 要点速记
1. 标定三件套：Calibration（容器）→ DataSet（试验曲线）→ Behavior（材料行为）。
2. DataSet 的 type 与 data 点对含义必须一致。
3. 大变形材料用 form="TRUE" 录入数据。
4. 多数据集加权标定时核对权重和为 1.0。

## 关联
- **ch024**：AnalyticalField/DiscreteField 等 Field 对象与数据集概念相邻。
- **外部概念**：Abaqus/CAE 材料标定插件、超弹 Marlow/Ogden 拟合流程。
