# Chapter 067: Python commands / Step commands (miscellaneous)（1/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：CompositeDamping/Component、Control、DirectDamping(+ByFrequency/Component)、EmagTimeHarmonicFrequency、MassScaling、RandomResponseFrequency、RayleighDamping(+ByFrequency/Component)、ResponseSpectrumComponent、SolverControl、SteadyState*Frequency、StepControl、StructuralDamping(+ByFrequency/Component)、SubstructureGenerateFrequency object

## 核心要点
本章覆盖分析步的杂项参数对象：四类模态阻尼（Composite/Direct/Rayleigh/Structural，各有按模态区间与按频率两种分量）、求解控制（Control/SolverControl/StepControl）、质量缩放（MassScaling）、各频域步的频率区间对象。这些对象大多作为步创建方法的参数传入或挂在步下。

## 关键概念
- **阻尼对象族**：每类阻尼有主对象（`components` 数组）+ 两种分量：按模态区间（`start`/`end` 模态号）与按频率（`frequency`）。访问路径 `mdb.models[name].steps[name].<damping>`。
  - CompositeDampingComponent：start/end（仅两成员）。
  - DirectDampingComponent：start/end/fraction（临界阻尼比）；DirectDampingByFrequencyComponent：frequency/fraction。
  - RayleighDampingComponent：start/end/alpha（质量比例）/beta（刚度比例）；ByFrequency：frequency/alpha/beta。
  - StructuralDampingComponent：start/end/factor（阻尼因子 s）；ByFrequency：frequency/factor。
- **Control**：`mdb.models[name].steps[name].control`，*CONTROLS 求解控制，setValues 修改。
- **SolverControl**：迭代求解器控制（domain decomposition），同为 setValues。
- **StepControl**：`mdb.models[name].steps[name].StepControl(...)` 构造，*STEP CONTROL，基于 sensor 的时间增量细化。
- **MassScaling**：显式分析质量缩放定义数组的元素对象。

## 命令与 API
- `Control.setValues(allowPropagation=ON, resetDefaultValues=OFF, discontinuous=OFF, constraints=DEFAULT, lineSearch=DEFAULT, timeIncrementation=DEFAULT, directCyclic=DEFAULT, concentrationField=DEFAULT, displacementField=DEFAULT, electricalPotentialField=DEFAULT, globalField=DEFAULT, hydrostaticFluidPressureField=DEFAULT, poreFluidPressureField=DEFAULT, rotationField=DEFAULT, temperatureField=DEFAULT, vcctLinearScaling=DEFAULT)`：各容差参数取 DEFAULT 或 Floats 序列（序列中 0 表示用系统默认值）；`globalField` 覆盖所有其他场平衡方程控制；allowPropagation 与 resetDefaultValues 互斥（设一个 ON 自动关另一个）；异常 RangeError。
- `SolverControl.setValues(allowPropagation=ON, resetDefaultValues=OFF, relativeTolerance=DEFAULT, maxIterations=DEFAULT, fillInLevel=DEFAULT)`：fillInLevel 为不完全 LU 分解填充级，仅 geostatic/soil 分析；异常 RangeError。
- `StepControl(name, data, action=CONTINUE, dtRefinement=YES, tolerance=0.001)`：data 为元组的元组，每个内层元组对应 STEP CONTROL 一条数据行（如 (sensor名, 时间增量值, 细化开始sensor限值, 细化结束sensor限值)）；异常 RangeError。
- `MassScaling` 成员：`objective`（SEMI_AUTOMATIC/AUTOMATIC/REINITIALIZE，默认 SEMI_AUTOMATIC）、`occurs`（AT_BEGINNING/THROUGHOUT_STEP）、`type`（UNIFORM/BELOW_MIN/SET_EQUAL_DT/ROLLING，默认 BELOW_MIN）、`factor`、`dt`（目标时间增量）、`frequency`、`numberInterval`、ROLLING 专用 `feedRate`/`extrudedLength`/`crossSection`/`direction`（GLOBAL_X/Y/Z/NONE）、`region`（MODEL 或 Region 对象）。
- 频率区间对象成员：
  - `EmagTimeHarmonicFrequency`：lower、upper、nPoints。
  - `SteadyStateDirectFrequency`/`SteadyStateModalFrequency`/`SteadyStateSubspaceFrequency`：lower、upper、nPoints、bias（默认 3.0；≥4 个频率点时向区间端点偏置以提高分辨率）。
  - `RandomResponseFrequency`：lower、upper、nCalcs（特征频率之间计算点数）、bias。
  - `SubstructureGenerateFrequency`：lower、upper。
  - 频率单位均为 cycles/time。
- `ResponseSpectrumComponent` 成员：`x`/`y`/`z`（方向余弦）、`scale`、`timeDuration`（仅 DSC 模态组合规则时有效）、`respSpectrum`（SPECTRUM keyword 定义的响应谱名）。

## 代码示例
```python
m = mdb.models['Model-1']
st = m.ModalDynamicsStep(name='MD', previous='Freq', timePeriod=2.0,
    directDamping=((1, 10, 0.02),),            # 模态1-10阻尼比0.02
    rayleighDamping=((1, 20, 0.5, 1e-4),))     # alpha,beta
# 求解控制：改善强间断问题效率
st.control.setValues(discontinuous=ON,
                     timeIncrementation=(0,) * 4 + (20,))
# 迭代求解器控制
st.solverControl.setValues(relativeTolerance=1e-5, maxIterations=500)
# 显式步质量缩放
ex = m.ExplicitDynamicsStep(name='EX', previous='Initial', timePeriod=0.1,
    massScaling=((SEMI_AUTOMATIC, MODEL, AT_BEGINNING, 0.0, 1e-6,
                  0, None, None, None, None, 0, None),))
```
- **说明**：演示阻尼分量传入、control/solverControl 修改、MassScaling 数组；massScaling 元组字段顺序请以 ExplicitDynamicsStep 页面表格为准。

## 常见误区
- **混淆 alpha/beta 归属**：Rayleigh 中 alpha=质量比例、beta=刚度比例，写反会显著改变阻尼特性。
- **globalField 与其他场参数同设**：globalField 会覆盖所有其他场平衡方程控制值。
- **allowPropagation 与 resetDefaultValues 同时开**：两者互斥，设一个 ON 另一个自动 OFF。
- **timeDuration 用在非 DSC 组合**：ResponseSpectrumComponent.timeDuration 仅 DSC 模态求和规则有效。
- **MassScaling 的 ROLLING 参数用于普通缩放**：feedRate/extrudedLength/crossSection/direction 仅 type=ROLLING 有意义。

## 要点速记
1. 模态阻尼四种：composite（来自材料）、direct、Rayleigh、structural；按模态区间或按频率给分量。
2. Control 对应 *CONTROLS，SolverControl 对应迭代求解器，StepControl 对应 *STEP CONTROL（sensor 驱动）。
3. 容差序列里的 0 表示回落到系统默认值，DEFAULT 常量整体复位。
4. 频域步的频率区间对象都有 lower/upper/nPoints(+bias)。
5. 质量缩放默认 SEMI_AUTOMATIC + BELOW_MIN，目标时间增量用 dt。
6. 这些对象大多无独立构造器，随步或经步方法创建/修改。

## 关联
- **ch065/ch066**：使用这些参数对象的步创建方法。
- **ch068**：Step miscellaneous（2/2）SubstructureGenerateModes。
- **ch069**：Step output 对象（同挂在步下的另一类成员）。
- **外部概念**：Rayleigh 阻尼、模态叠加阻尼、显式质量缩放（mass scaling）。
