# Chapter 010: Python commands / Boundary Condition commands（1/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：BoundaryCondition object、AccelerationBaseMotionBC/…State、AccelerationBC/…State、AcousticPressureBC/…State、BoundaryConditionState、ConcentrationBC/…State、ConnAccelerationBC/…State、ConnDisplacementBC/…State、ConnVelocityBC/…State、DisplacementBaseMotionBC/…State、DisplacementBC/…State、ElectricPotentialBC/…State、ElectricPotentialElectrolyteBC/…State、EulerianBC

## 核心要点
本章（上半）覆盖边界条件基类与机械类/标量类 BC 的创建：位移/速度/加速度、基座运动、连接器运动，以及声压、浓度、电位、Eulerian 流动边界。任何固定/驱动自由度脚本都用这里的构造器。

## 关键概念
- **BoundaryCondition**：抽象基类（无构造器）。成员：`name`、`category`（MECHANICAL/THERMAL）、`region`、`localCsys`（None=全局系）。基类方法：`deactivate(stepName)`、`move(fromStepName, toStepName)`、`reset(stepName)`、`resume()`、`suppress()`、`delete(indices=[...])`（前三个抛 TextError）。
- **State 对象**：每步传播状态，成员 = 各分量值 + 对应 `xxState`（UNSET/SET/UNCHANGED/FREED/MODIFIED）+ `amplitudeState` + `status`（NOT_YET_ACTIVE/CREATED/PROPAGATED/MODIFIED/DEACTIVATED/NO_LONGER_ACTIVE/TYPE_NOT_APPLICABLE/INSTANCE_NOT_APPLICABLE/…FROM_BASE_STATE/BUILT_INTO_MODES）+ `amplitude`。
- **distributionType**：空间分布方式——UNIFORM（默认）/ USER_DEFINED / FIELD（解析场，配 `fieldName`）；DisplacementBC 另有 DISCRETE_FIELD。
- **UNSET/SET 约定**：各自由度分量可选但至少指定一个；SET 表示约束该自由度（值为 0 也要写 SET 或数值）。
- **fixed**：Boolean，步起始时保持当前值不再变化（默认 OFF）。

## 命令与 API

### 自由度型 BC（路径 `mdb.models[name].XxxBC`）
- **DisplacementBC**(name, createStepName, region, fieldName="", u1..ur3=UNSET, fixed=OFF, amplitude=UNSET, distributionType=UNIFORM, localCsys=None, buckleCase=NOT_APPLICABLE)
  - u1–ur3 为 Float、Complex 或 UNSET/SET；`buckleCase` ∈ NOT_APPLICABLE/STRESS_PERTURBATION/BUCKLING_MODES/PERTURBATION_AND_BUCKLING（BUCKLE 分析专用）
  - `setValues(...)`：修改创建步数据（参数同构造器，除 name/createStepName）
  - `setValuesInStep(stepName, u1..ur3=SET|UNCHANGED|FREED, amplitude=UNCHANGED|FREED, buckleCase=…)`：修改传播数据
- **AccelerationBC**：同构，分量 a1–a3/ar1–ar3，无 fixed/buckleCase，有 distributionType(UNIFORM/USER_DEFINED/FIELD)
- **ConnAccelerationBC / ConnDisplacementBC / ConnVelocityBC**：连接器局部方向（a/u/v 1–3 平动、4–6 转动）；`region` 为 wire 区域，或改用 `fastenerName`+`fastenerSetName`（两者必须同时给，与 region 互斥）；region 在 Conn 系列中是**可选**参数

### 基座运动 BC
- **DisplacementBaseMotionBC / AccelerationBaseMotionBC**(name, createStepName, dof=U1, amplitudeScaleFactor=1.0, centerOfRotation=…, correlation=…, secondaryBase="", useComplex=OFF, amplitude=UNSET)
  - `dof` ∈ U1/U2/U3/UR1/UR2/UR3；`centerOfRotation`（ModelDot，仅 UR 自由度用）；`correlation` 为 CorrelationArray（随机响应）；`secondaryBase` 关联 SecondaryBaseBC 名；`useComplex` 定义幅值的虚部（面外分量）

### 标量型 BC（签名相同模式）
- **AcousticPressureBC / ConcentrationBC / ElectricPotentialBC / ElectricPotentialElectrolyteBC**(name, createStepName, region, fieldName="", magnitude=0, distributionType=UNIFORM, amplitude=UNSET, fixed=OFF)
  - magnitude 在 distributionType=USER_DEFINED 时可省略；分别对应声压、质量扩散浓度、电势、电解质电势

### EulerianBC(name, createStepName, region, definition=INFLOW, inflowType=FREE, outflowType=ZERO_PRESSURE)
- `definition` ∈ INFLOW/OUTFLOW/BOTH；`inflowType` ∈ FREE/NONE/VOID；`outflowType` ∈ ZERO_PRESSURE/FREE/NON_REFLECTING/EQUILIBRIUM
- 有 `setValues`（可改 region）与 `setValuesInStep(stepName, …)`

## 代码示例
```python
from abaqusConstants import *
m = mdb.models['Model-1']
# 固支：所有自由度 SET
m.DisplacementBC(name='Fix', createStepName='Initial',
    region=m.rootAssembly.sets['FixEnd'],
    u1=SET, u2=SET, u3=SET, ur1=SET, ur2=SET, ur3=SET)
# 第二步中修改传播状态：释放 u3
m.boundaryConditions['Fix'].setValuesInStep(stepName='Step-2', u3=FREED)
# 基座激励
m.AccelerationBaseMotionBC(name='Quake', createStepName='Step-1',
    dof=U2, amplitude='QuakeAmp', amplitudeScaleFactor=9.8)
```
- **说明**：演示固支 BC 创建、跨步释放自由度、基座加速度激励三种典型用法。

## 常见误区
- **分量全 UNSET**：自由度型 BC 至少一个分量必须 SET/给值，否则 BC 无效。
- **在 Initial 步外用 fixed**：`fixed` 表示保持步初当前值，常与预应力/预应变流程配合，别与 SET 混淆。
- **ConnBC 同时给 region 和 fastenerName**：互斥，二者择一；用 fastenerName 时必须同给 fastenerSetName。
- **setValues 与 setValuesInStep 混用**：前者改创建步原始数据，后者改指定步的传播数据（常量语义也从 UNSET/SET 变为 SET/UNCHANGED/FREED）。

## 要点速记
1. BC 创建在 `mdb.models[name]`，步间管理用基类 deactivate/resume/suppress/move/reset/delete。
2. 约束自由度写 SET 或数值；释放用 setValuesInStep 的 FREED。
3. 非均匀分布选 distributionType=FIELD 并给 `fieldName`（AnalyticalField/DiscreteField）。
4. 基座运动用 *BaseMotionBC 系列；多基础激励配 SecondaryBaseBC 与 correlation。
5. `localCsys` 决定自由度方向参照系，斜向约束必配 DatumCsys。

## 关联
- **ch011**：其余 BC 类型（VelocityBC、SubmodelBC、TemperatureBC 等）。
- **ch004**：`amplitude` 引用；基座运动的 correlation 引用 Correlation 对象。
- **ch017**：`localCsys` 的 DatumCsys。
- **外部概念**：Abaqus/Explicit 的固定/驱动自由度差异、BUCKLE 分析。
