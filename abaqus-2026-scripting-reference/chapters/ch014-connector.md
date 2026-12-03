# Chapter 014: Python commands / Connector commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：ConnectorBehaviorOption、CDCTerm、ConnectorDamage、ConnectorDamping、ConnectorElasticity、ConnectorFailure、ConnectorFriction、ConnectorLock、ConnectorOptions、ConnectorPlasticity、ConnectorPotential、ConnectorStop、DerivedComponent、TangentialBehavior

## 核心要点
本章定义连接器截面（ConnectorSection）的各类行为选项：弹性、阻尼、塑性、摩擦、损伤、失效、锁止、限位，以及派生分量（DerivedComponent/CDCTerm/Potential）构成的耦合贡献定义。创建 wire/连接器单元的本构行为时查阅。

## 关键概念
- **ConnectorBehaviorOption**：所有行为选项的抽象基类，无成员/构造器；访问 `mdb.models[name].sections[name].behaviorOptions[i]`。
- **创建路径**：行为选项由模块级函数创建——`import connectorBehavior; connectorBehavior.ConnectorElasticity(...)`（ODB 侧 `odbConnectorBehavior`），再赋给 ConnectorSection 的 behaviorOptions。
- **components**：各行为作用的相对运动分量（1–6，仅可用分量）。
- **耦合（coupling）**：UNCOUPLED / COUPLED；非线性行为另有 COUPLED_POSITION / COUPLED_MOTION；耦合时用 ConnectorPotential + DerivedComponent + CDCTerm 定义各分量的贡献。
- **依赖性开关**：`*Temperature`（Boolean）与 `*Dependencies`（Int，场变量个数）成对出现，决定 table 数据列数。

## 命令与 API

### ConnectorElasticity
`behavior` ∈ LINEAR（默认）/NONLINEAR/RIGID；`coupling` 同上（RIGID 不适用）；`frequencyDependency`（仅 LINEAR+UNCOUPLED）；`table`、`independentComponents`（NONLINEAR 耦合时至少一个）、`components`。

### ConnectorDamping
`type` ∈ VISCOUS（默认）/STRUCTURAL；`behavior`：VISCOUS 时 LINEAR/NONLINEAR，STRUCTURAL 时仅 LINEAR；coupling 同弹性；`dependencies` 仅 VISCOUS。

### ConnectorPlasticity
`isotropic`（默认 ON；OFF 时 kinematic 必须 ON）+ `isotropicType` ∈ TABULAR（默认）/EXPONENTIAL_LAW + `isotropicTemperature`/`isotropicDependencies`；`kinematic`（默认 OFF；OFF 时 isotropic 必须 ON）+ `kinematicType` ∈ HALF_CYCLE（默认）/STABILIZED/PARAMETERS + `kinematicTemperature`/`kinematicDependencies`。

### ConnectorFriction（Coulomb 型或滞后型）
`frictionModel` ∈ PREDEFINED（默认）/USER_CUSTOMIZED；USER_CUSTOMIZED 时：`slipStyle` ∈ SPECIFY/COMPUTE（沿力势数据计算滑移方向）、`tangentDirection`（1–6）、`stickStiffness`（省略则自动计算）、`slipDependency`、`temperatureDependency`、`dependencies`；`componentType` ∈ POSITION/MOTION/NO_INDEPENDENT_COMPONENTS。

### TangentialBehavior（切向摩擦，挂在行为选项下）
`formulation` ∈ PENALTY（默认）/EXPONENTIAL_DECAY；`exponentialDecayDefinition` ∈ COEFFICIENTS/TEST_DATA；`slipRateDependency`/`pressureDependency`/`temperatureDependency`/`dependencies`；`shearStressLimit`（None=无上限）；`maximumElasticSlip` ∈ FRACTION（默认，配 `fraction`=1e-4 特征尺寸比）/ABSOLUTE_DISTANCE（配 `absoluteDistance`）——仅 Abaqus/Standard；`table` 首列为滑移方向摩擦系数 μ，后续列按依赖开关追加。

### ConnectorStop / ConnectorLock / ConnectorFailure
- Stop：`minMotion`/`maxMotion`（None=无界）+ `components`——相对位置限位
- Lock：同 Stop + `minForce`/`maxForce` + `lockingComponent`（Int 或 ALL，默认 ALL）——满足准则后锁定分量
- Failure：参数同 Lock，`releaseComponent`（Int 或 ALL，默认 ALL）——满足准则后失效释放

### ConnectorDamage
- `criterion` ∈ FORCE（默认）/MOTION/PLASTIC_MOTION；`coupling` ∈ UNCOUPLED/COUPLED
- initiation 侧：`initiationTemperature`、`initiationDependencies`；耦合时 `initiationPotentialOperator` ∈ SUM（默认）/MAXIMUM、`initiationPotentialExponent`（默认 2.0，SUM 时）
- evolution 侧：`evolution`（默认 ON）、`evolutionType` ∈ MOTION_TYPE（默认）/ENERGY_TYPE；MOTION_TYPE 时 `softening` ∈ LINEAR/EXPONENTIAL/TABULAR；`degradation` ∈ MAXIMUM（默认）/MULTIPLICATIVE（多损伤机制）；`useAffected`+`affectedComponents`
- 表数据：`initiationTable`——FORCE/MOTION 准则为 (下限, 上限, [温度, 场变量…])，用 ±1.0E+36 表示不限（至少给一个限值）；PLASTIC_MOTION 为 (等效塑性位移, [模态混合比], 速率, …)；`evolutionTable`（evolution=ON）
- 非耦合用 `components`；耦合用 `initiationPotentials`/`evolutionPotentials`（ConnectorPotentialArray）

### ConnectorPotential / DerivedComponent / CDCTerm
- ConnectorPotential：`componentStyle` ∈ COMPONENT_NUMBER（默认，配 `componentNumber` 1–6）/DERIVED_COMPONENT；`sign`、`scaleFactor`、`positiveExponent`（默认 2.0，operator=MAXIMUM 时忽略）、`shiftFactor`、`hFunction` ∈ ABS（默认）/MACAULEY/IDENTITY（IDENTITY 要求 positiveExponent=1.0 且行为选项的 potential exponent=1.0，即 SUM）
- DerivedComponent()：无参，容器对象；下挂 CDCTerm
- CDCTerm(intrinsicComponents, table, termOperator=RSS, termSign=POSITIVE, localDependency=OFF, indepCompType=POSITION, indepComponents=…, tempDependency=OFF, fieldDependencies=0)
  - `termOperator` ∈ RSS（平方和开方，默认）/SUM（直接和）/MACAULEY
  - table 列序：内禀分量号（可有第二个…）→ 独立分量号 → 温度 → 场变量…
  - 异常 ValueError、TextError

### ConnectorOptions（正则化/外推设置，主要面向 Explicit）
`useBehRegSettings`(ON)；OFF 时 `regularize`(ON)、`defaultTolerance`(ON)、`regularization`(0.03)；率相关表格：`defaultRateFactor`(ON)、`rateFactor`(0.9)、`interpolation` ∈ LINEAR/LOGARITHMIC；外推：`useBehExtSettings`(ON)、`extrapolation` ∈ CONSTANT（默认）/LINEAR。

## 代码示例
```python
import connectorBehavior as cb
elas = cb.ConnectorElasticity(behavior=NONLINEAR, coupling=UNCOUPLED,
    components=[1], table=((0.0, 0.0), (1.0, 500.0), (2.0, 1200.0)))
stop = cb.ConnectorStop(minMotion=-5.0, maxMotion=5.0, components=[1])
mdb.models['Model-1'].sections['ConnSect'].setValues(
    behaviorOptions=[elas, stop])
```
- **说明**：为连接器截面定义单轴非线性弹性与 ±5 行程限位（setValues 的用法以 Section 命令页面为准）。

## 常见误区
- **isotropic 与 kinematic 同时 OFF**：ConnectorPlasticity 要求二者至少一个 ON。
- **H 函数乱选 IDENTITY**：仅在指数全为 1.0 的 SUM 势中合法，否则 ValueError。
- **table 列数与依赖开关不符**：每开一个温度/场变量依赖，table 每行就要多一列，否则 TextError。
- **UNCOUPLED 行为却给 potentials**：potentials 仅 coupling=COUPLED 时使用；非耦合用 `components`。
- **限界用 0 代替 None**：minMotion/maxMotion/minForce/maxForce 的 None 表示无界，0 是真实界值。

## 要点速记
1. 行为选项经 `connectorBehavior.Xxx(...)` 创建，放入 ConnectorSection 的 behaviorOptions。
2. 单轴行为 UNCOUPLED + components；多轴耦合 COUPLED + Potential/DerivedComponent/CDCTerm。
3. table 列数 = 行为数据列 + 温度（可选）+ fieldDependencies 列。
4. 损伤 = initiation（准则 FORCE/MOTION/PLASTIC_MOTION）+ evolution（MOTION_TYPE/ENERGY_TYPE）。
5. Explicit 中表格行为留意 ConnectorOptions 的 regularization 设置。

## 关联
- **ch007**：ConnectorOrientation 定义连接器局部方向。
- **ch015**：连接器常与 Coupling 约束配合使用。
- **ch010**：ConnDisplacementBC/ConnVelocityBC 作用于连接器。
- **外部概念**：ConnectorSection、连接类型（JOIN、HINGE、UJOINT 等）、Abaqus/Explicit 正则化。
