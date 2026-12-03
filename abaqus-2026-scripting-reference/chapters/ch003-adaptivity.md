# Chapter 003: Python commands / Adaptivity commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：AdaptiveMeshConstraint/…State、AdaptiveMeshControl、AdaptiveMeshDomain、AdaptivityIteration、AdaptivityProcess、DisplacementAdaptiveMeshConstraint/…State、ErrorIndicatorResult、Model object、RemeshingRule、RuleResult、VelocityAdaptiveMeshConstraint/…State

## 核心要点
本章覆盖两类自适应功能：ALE 自适应网格（adaptive meshing，Abaqus/Explicit 的网格平滑/重映射）与基于误差指标的 adaptive remeshing（自适应重划分流程）。定义 ALE 网格运动约束、控制重映射算法，或编写迭代式重划分脚本时查阅。

## 关键概念
- **AdaptiveMeshConstraint**：ALE 风格网格约束的抽象基类，无显式构造器；派生出 Displacement/Velocity 两种具体类型。成员：`name`、`category`（MECHANICAL/THERMAL）、`region`、`localCsys`。
- **AdaptiveMeshDomain**：`mdb.models[name].steps[name].AdaptiveMeshDomain` 创建，指定自适应网格作用的区域与频率。
- **AdaptiveMeshControl**：`mdb.models[name].AdaptiveMeshControl`，控制重映射/平滑算法与权重。
- **AdaptivityProcess / AdaptivityIteration**：`mdb.AdaptivityProcess` 创建迭代式自适应重划分流程；每次迭代（`mdb.adaptivityProcesses[name].AdaptivityIteration`）记录 jobName、modelName、odbPath、remeshingErrors。
- **RemeshingRule**：定义误差指标变量与尺寸计算方法，驱动 adaptive remeshing。
- **RuleResult / ErrorIndicatorResult**：记录某次迭代中某规则/误差指标变量的计算结果。
- **motionType**：网格相对材料的运动方式——INDEPENDENT（默认）、FOLLOW、USER_DEFINED。

## 命令与 API

### AdaptiveMeshConstraint 基类方法（派生对象通用）
`deactivate(stepName)`、`move(fromStepName, toStepName)`、`reset(stepName)`、`resume()`、`suppress()`、`delete(indices=[...])`。前三者异常 TextError。

### AdaptiveMeshControl（关键可选参数）
- `remapping`：FIRST_ORDER_ADVECTION / SECOND_ORDER_ADVECTION（默认）
- `smoothingAlgorithm`：STANDARD / GEOMETRY_ENHANCED（默认）；`smoothingPriority`：UNIFORM（默认）/ GRADED
- `momentumAdvection`：ELEMENT_CENTER_PROJECTION（默认）/ HALF_INDEX_SHIFT；`meshingPredictor`：CURRENT / PREVIOUS
- 权重（Float）：`curvatureRefinement`(1.0)、`volumetricSmoothingWeight`(1.0)、`laplacianSmoothingWeight`(0.0)、`equipotentialSmoothingWeight`(0.0)、`originalConfigurationProjectionWeight`(1.0)、`standardVolumetricSmoothingWeight`(0.0)
- 角度：`initialFeatureAngle`、`transitionFeatureAngle`（默认 30.0°，0°–180°）、`meshConstraintAngle`（默认 60.0°）

### AdaptiveMeshDomain(region, controls=…, frequency=10, initialMeshSweeps=5, meshSweeps=1)
`frequency`：每多少增量步执行一次自适应网格；`meshSweeps`：每次的网格扫描次数。

### Displacement/Velocity AdaptiveMeshConstraint
`DisplacementAdaptiveMeshConstraint(name, createStepName, region, u1..ur3, amplitude=UNSET, motionType=INDEPENDENT, localCsys=None)`：u1–ur3 为 Float 或 UNSET/SET，**至少指定一个**。Velocity 版参数对应 `v1..vr3`，无 `motionType` 之上的差异（参数顺序：localCsys 在 amplitude 后、motionType 最后）。

### AdaptivityProcess(name, job, maxIterations=3, jobPrefix="")
`job`：作为所有迭代作业原型的 ModelJob；`maxIterations`：最大迭代次数。

### RemeshingRule(name, stepName, variables, …)
- `sizingMethod`：DEFAULT / UNIFORM_ERROR / MINIMUM_MAXIMUM
- UNIFORM_ERROR 用 `errorTarget`；MINIMUM_MAXIMUM 用 `maxSolutionErrorTarget`、`minSolutionErrorTarget`、`meshBias`；目标 0.0 表示自动误差目标递减
- `minElementSize`/`maxElementSize` 配合 `specifyMinSize`(OFF)/`specifyMaxSize`(ON)
- `coarseningFactor`、`refinementFactor`：DEFAULT_LIMIT / NOT_ALLOWED / Int
- `outputFrequency`：LAST_INCREMENT（默认）/ ALL_INCREMENTS；`elementCountLimit=None` 表示无上限
- `region` 默认 SymbolicConstant MODEL（整个适用模型）

### Model 级方法
`mdb.models[name].adaptiveRemesh(odb)`：用上一步分析的误差指标结果按活动 RemeshingRule 重划分网格，返回 AdaptivityIteration 对象。

### State 对象
Displacement/VelocityAdaptiveMeshConstraintState：各分量值（Float 或 Complex）+ 对应 `xxState`（UNSET/SET/UNCHANGED/FREED/MODIFIED）+ `amplitudeState` + `status`（CREATED、PROPAGATED、MODIFIED、DEACTIVATED、NO_LONGER_ACTIVE、TYPE_NOT_APPLICABLE 等 12 种）+ `amplitude`。

## 代码示例
```python
from abaqusConstants import *
mdb.models['Model-1'].DisplacementAdaptiveMeshConstraint(
    name='Constraint-1', createStepName='Step-1', region=region,
    u1=UNSET, u2=0.0, u3=UNSET, motionType=INDEPENDENT)
mdb.AdaptivityProcess(name='Adapt-1', job=myJob, maxIterations=4)
```
- **说明**：定义一个固定 u2 方向的 ALE 位移网格约束，并创建最多 4 次迭代的自适应重划分流程。

## 常见误区
- **六个位移/速度分量全留 UNSET**：构造器允许全部为可选，但至少一个分量必须 SET 或给值，否则约束无效。
- **给不适用的 step 配 amplitude**：仅在振幅引用对指定 step 有效时才提供 `amplitude`。
- **混淆 errorTarget 与 min/maxSolutionErrorTarget**：前者对应 UNIFORM_ERROR，后两者对应 MINIMUM_MAXIMUM，混用无效。

## 要点速记
1. ALE 约束用 Displacement/VelocityAdaptiveMeshConstraint；误差驱动重划分用 AdaptivityProcess + RemeshingRule。
2. 步间管理状态用 deactivate/resume/suppress/move/reset/delete 系列基类方法。
3. 迭代产物从 `mdb.adaptivityProcesses[name].iterations[i]` 读取 RuleResult/ErrorIndicatorResult。
4. 用 `Model.adaptiveRemesh(odb)` 手动触发一次重划分。
5. RemeshingRule 的 variables 必须先在输出请求中作为误差指标变量输出。

## 关联
- **ch004**：`amplitude` 参数引用 Amplitude 对象。
- **ch017**：`localCsys` 引用 DatumCsys。
- **外部概念**：ALE adaptive meshing（Abaqus/Explicit）与 adaptive remeshing（误差驱动）的区别。
