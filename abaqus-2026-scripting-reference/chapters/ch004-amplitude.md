# Chapter 004: Python commands / Amplitude commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Amplitude object、ActuatorAmplitude、BaselineCorrection、Correlation、DecayAmplitude、EquallySpacedAmplitude、ModulatedAmplitude、PeriodicAmplitude、PsdDefinition、SmoothStepAmplitude、SolutionDependentAmplitude、SpectrumAmplitude、TabularAmplitude、UserAmplitude

## 核心要点
本章定义各类幅值（Amplitude）对象：描述载荷/边界条件随时间或频率的变化曲线。给 BC、Load、约束等引用 `amplitude` 参数时查阅本章选型与签名。

## 关键概念
- **Amplitude**：基类对象；成员 `name`、`timeSpan`（STEP 默认 / TOTAL，指定时间按分析步时间还是总时间度量）。
- **timeSpan**：所有振幅对象共有的可选参数；STEP 表示相对当前步起点的局部时间，TOTAL 表示分析总时间。
- **Correlation**：谱分析中描述互谱相关的对象；成员 `approach`（CORRELATED 默认 / MOVING_NOISE / UNCORRELATED / USER）、`data`（实部/虚部缩放因子对；MOVING_NOISE 时为噪声速度分量 1、2、3）、`timeSpan`。
- **创建路径**：均在 `mdb.models[name]`（model 级）或 `session.odbs[name]`（ODB 级）仓库中创建；`BaselineCorrection` 例外，挂在某个振幅对象下：`mdb.models[name].amplitudes[name].BaselineCorrection`。

## 命令与 API（选型速查）

| 对象 | 必填参数 | 关键可选参数 | 用途 |
|---|---|---|---|
| ActuatorAmplitude | name | timeSpan | 作动器/传感器控制 |
| TabularAmplitude | name, data | smooth(SOLVER_DEFAULT 或 0–0.5), timeSpan | 任意 (时间,幅值) 点对表 |
| SmoothStepAmplitude | name, data | timeSpan | 平滑阶跃，点对之间二阶连续过渡 |
| EquallySpacedAmplitude | name, fixedInterval, data | begin(0.0), smooth, timeSpan | 等时间间隔的幅值序列 |
| PeriodicAmplitude | name, frequency, start, a_0, data | timeSpan | 傅里叶级数周期幅值（data 为 (a_i, b_i) 对） |
| ModulatedAmplitude | name, initial, magnitude, start, frequency1, frequency2 | timeSpan | 双频调幅 A₀+A sin(ω₁t)cos(ω₂t) 型 |
| DecayAmplitude | name, initial, maximum, start, decayTime | timeSpan | 指数衰减 |
| SolutionDependentAmplitude | name | initial(1.0), minimum(0.1), maximum(1000.0), timeSpan | 幅值由求解过程自适应调整 |
| SpectrumAmplitude | name, method, data | specificationUnits, eventUnits, solution, timeIncrement, gravity, criticalDamping, timeSpan, amplitude | 响应谱（method=DEFINE/CALCULATE） |
| PsdDefinition | name, data | unitType(FORCE/BASE/DB), referenceGravityAcceleration, referenecePower, user, timeSpan, amplitude | 随机响应的功率谱密度定义 |
| UserAmplitude | （无必填） | timeSpan | 由用户子程序定义 |

补充规则：
- `SpectrumAmplitude`：`timeIncrement` 在 method=CALCULATE 时必填；`specificationUnits` 取 DISPLACEMENT/VELOCITY/ACCELERATION（默认）/GRAVITY；`eventUnits` 取 EVENT_DISPLACEMENT/EVENT_VELOCITY/EVENT_ACCELERATION（默认）/EVENT_GRAVITY；GRAVITY 时用 `gravity`；`solution` 取 ABSOLUTE_VALUE（默认）/RELATIVE_VALUE；`criticalDamping`=ON 时仅对给定阻尼范围计算。
- `PsdDefinition`：data 含频响函数实部、虚部与频率/频带序号（取决 unitType）；`user=ON` 时 data 不适用（由用户子程序 UPSD 定义），且 unitType 不得为 DB。注意参数名原文拼写为 `referenecePower`（保留原文）。
- `BaselineCorrection(intervals=())`：修正时间区间端点，须为正且单调递增 Float 序列。
- `smooth`：SOLVER_DEFAULT 由求解器决定平滑度；Float 取值 0 ≤ smooth ≤ 0.5。
- 各构造器异常均为 InvalidNameError、RangeError（BaselineCorrection 仅 RangeError）。

## 代码示例
```python
mdb.models['Model-1'].TabularAmplitude(
    name='Ramp', timeSpan=STEP,
    data=((0.0, 0.0), (0.5, 1.0), (1.0, 1.0)))
mdb.models['Model-1'].PeriodicAmplitude(
    name='Cyclic', frequency=5.0, start=0.0, a_0=0.0,
    data=((1.0, 0.0), (0.0, 0.5)))
```
- **说明**：创建一个斜坡-保持型表格幅值和一个傅里叶级数周期幅值。文档示例为旧 Python 2 风格，此处已按 Python 3 书写。

## 常见误区
- **用 TabularAmplitude 做突加载荷**：突变处的过冲会污染动态响应，改用 SmoothStepAmplitude。
- **timeSpan 误设**：STEP 与 TOTAL 混用会使幅值曲线整体平移/截断；多步分析中先确认时间度量基准。
- **EquallySpacedAmplitude 传 (t, A) 对**：它只接收幅值序列 + `fixedInterval` + `begin`，与 TabularAmplitude 的 data 格式不同。
- **SpectrumAmplitude method=CALCULATE 忘给 timeIncrement**：此时该参数为必填。

## 要点速记
1. 所有振幅对象先定 timeSpan（STEP/TOTAL），再谈曲线形状。
2. 任意曲线用 TabularAmplitude；需要平滑过渡用 SmoothStepAmplitude。
3. 周期激励用 PeriodicAmplitude；随机振动/响应谱用 PsdDefinition / SpectrumAmplitude。
4. data 中时间/频率必须为正数（PeriodicAmplitude 的 start 亦为正）。
5. 振幅名通过 BC/Load 的 `amplitude` 参数按字符串引用。

## 关联
- **ch003**：AdaptiveMeshConstraint 的 `amplitude` 引用。
- **ch010/ch011**：各 BC 对象的 `amplitude` 参数。
- **外部概念**：响应谱分析、随机响应分析（PSD）、用户子程序 UAMP/UPSD。
