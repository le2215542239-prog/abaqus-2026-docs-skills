# Chapter 074: C++ commands / Amplitude commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Amplitude object、ActuatorAmplitude、BaselineCorrection、DecayAmplitude、EquallySpacedAmplitude、ModulatedAmplitude、PeriodicAmplitude、PsdDefinition、SmoothStepAmplitude、SolutionDependentAmplitude、SpectrumAmplitude、TabularAmplitude、UserAmplitude

## 核心要点
本章是 ODB C++ 接口（`amplitudeApi`）中的幅值（Amplitude）对象命令集，用于读取/构造分析中的时间或频率幅值曲线。用 C++ 后处理程序访问或创建幅值定义时查阅。

## 关键概念
- **Amplitude**：基类，成员 `name()`（仓库键）、`timeSpan()`（时间跨度，`"STEP"` 或 `"TOTAL"`，默认 `"STEP"`）。
- **TabularAmplitude**：由时间/频率-幅值对表格定义的幅值，最常用。
- **EquallySpacedAmplitude**：等时间间隔给出幅值数据。
- **SmoothStepAmplitude**：平滑过渡的表格幅值（时间/频率-幅值对）。
- **PeriodicAmplitude**：傅里叶级数型周期幅值（圆频率 + 系数序列）。
- **ModulatedAmplitude**：双频率调幅幅值。
- **DecayAmplitude**：指数衰减幅值（initial、maximum、start、decayTime）。
- **SolutionDependentAmplitude**：由求解器按解自适应调整的幅值，有 initial/minimum/maximum 界限。
- **ActuatorAmplitude**：作动器幅值（仅 name、timeSpan）。
- **PsdDefinition / SpectrumAmplitude**：随机振动功率谱密度与响应谱定义，单位体系参数较多。
- **UserAmplitude**：用户子程序定义的幅值（`numVariables`）。
- **BaselineCorrection**：挂接在 `amplitudes()[name]` 下，定义基线修正时间区间。

## 命令与 API
所有构造函数 Path 为 `amplitudeApi.<Type>`（BaselineCorrection 为 `amplitudeApi.amplitudes()[name].BaselineCorrection`），返回对应 `odb_*` 对象引用；异常均为 `InvalidNameError` 与 `RangeError`。

| 构造函数原型（C++） | 必需参数 | 关键可选参数 |
| --- | --- | --- |
| `ActuatorAmplitude(const odb_String& name, const odb_String& timeSpan)` | name | timeSpan="STEP" |
| `BaselineCorrection(const odb_SequenceDouble& intervals)` | 无 | intervals：正且单调递增的时间区间端点 |
| `DecayAmplitude(name, double initial, double maximum, double start, double decayTime, timeSpan)` | 前 5 项 | timeSpan；start、decayTime ≥ 0 |
| `EquallySpacedAmplitude(name, double fixedInterval, const odb_SequenceDouble& data, double begin, odb_Union smooth, timeSpan)` | name、fixedInterval（>0）、data | begin=0.0；smooth="SOLVER_DEFAULT" 或 0–0.5 |
| `ModulatedAmplitude(name, initial, magnitude, start, frequency1, frequency2, timeSpan)` | 前 6 项（频率>0） | timeSpan |
| `PeriodicAmplitude(name, double frequency, double start, double a_0, const odb_SequenceSequenceDouble& data, timeSpan)` | 前 5 项 | timeSpan |
| `PsdDefinition(name, data, unitType, referenceGravityAcceleration, referenecePower, bool user, timeSpan, amplitude)` | name、data | unitType="FORCE"/"BASE"/"DB"；user=false；amplitude="" |
| `SmoothStepAmplitude(name, data, timeSpan)` | name、data（时间/频率-幅值对） | timeSpan |
| `SolutionDependentAmplitude(name, initial, minimum, maximum, timeSpan)` | name | initial=1.0、minimum=0.1、maximum=1000.0 |
| `SpectrumAmplitude(name, method, data, specificationUnits, eventUnits, solution, timeIncrement, gravity, criticalDamping, timeSpan, amplitude)` | name、method（"DEFINE"/"CALCULATE"）、data | specificationUnits="ACCELERATION"；solution="ABSOLUTE_VALUE"；gravity=1.0 |
| `TabularAmplitude(name, data, smooth, timeSpan)` | name、data | smooth="SOLVER_DEFAULT" 或 0–0.5 |
| `UserAmplitude(name, int numVariables, timeSpan)` | name、numVariables | timeSpan |

注：文档中幅值公式的符号（如常数项、系数、圆频率 ω 等）在提取文本中缺失，上述参数语义以参数名为准。

## 代码示例
```cpp
// 构造表格幅值并读取其时间跨度
odb_Amplitude& amp = amplitudeApi.TabularAmplitude(
        "Ramp",                         // name
        {{0.0, 0.0}, {1.0, 1.0}},       // data: 时间-幅值对
        "SOLVER_DEFAULT",               // smooth
        "STEP");                        // timeSpan
odb_String span = amp.timeSpan();       // "STEP"
```
- **说明**：演示 TabularAmplitude 的构造参数顺序与基类成员访问；其余类型构造模式相同（name 在前、timeSpan 殿后）。

## 参考表
PsdDefinition 的 `unitType` 含义：

| 值 | 含义 |
| --- | --- |
| FORCE | 功率单位（力平方/频率） |
| BASE | 以重力定义基础运动（需 referenceGravityAcceleration） |
| DB | 分贝单位（需 referenecePower，拼写按原文） |

SpectrumAmplitude 的 `specificationUnits` 可取 DISPLACEMENT/VELOCITY/ACCELERATION/GRAVITY；`eventUnits` 取 EVENT_DISPLACEMENT/EVENT_VELOCITY/EVENT_ACCELERATION/EVENT_GRAVITY。

## 常见误区
- **把 smooth 当布尔**：smooth 是字符串 `"SOLVER_DEFAULT"` 或 0–0.5 的 Double，超出范围抛 RangeError。
- **timeSpan 大小写随意写**：仅接受 `"STEP"`、`"TOTAL"`。
- **PsdDefinition 同时给 user=true 和 data**：user=true 时频率函数由子程序 UPSD 定义，data 不适用且 unitType 不能为 "DB"。
- **SpectrumAmplitude 用 CALCULATE 却不给 timeIncrement**：method="CALCULATE" 时 timeIncrement 必需。

## 要点速记
1. 所有幅值构造函数第一个参数都是仓库键 name，最后通常是 timeSpan。
2. 表格类数据一律用 `odb_SequenceSequenceDouble` 传时间/频率-幅值对。
3. smooth 用 `"SOLVER_DEFAULT"` 让求解器决定平滑度。
4. 注意文档中 `referenecePower` 的拼写错误是原文如此。
5. BaselineCorrection 只挂在已有 amplitude 下，不在顶层创建。

## 关联
- **ch087（Infrastructure commands）**：`odb_String`、`odb_SequenceDouble`、`odb_Union` 等基础类型定义。
- **ch083/ch084（Odb commands）**：Amplitude 对象在 ODB 中的仓库与访问路径。
- **外部概念**：Abaqus *AMPLITUDE 关键字、随机振动 PSD、响应谱分析。
