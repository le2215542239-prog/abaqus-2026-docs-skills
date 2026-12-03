# Chapter 076: C++ commands / Connector commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：ConnectorBehaviorOption object、CDCTerm、ConnectorDamage、ConnectorDamping、ConnectorElasticity、ConnectorFailure、ConnectorFriction、ConnectorLock、ConnectorOptions、ConnectorPlasticity、ConnectorPotential、ConnectorStop、DerivedComponent、TangentialBehavior

## 核心要点
本章是 ODB C++ 接口（`sectionApi`）中的连接器行为（connector behavior）命令集：弹性、阻尼、塑性、摩擦、损伤、失效、锁止、限位等行为选项及其势函数/派生分量机制。读取或构造 ConnectorSection 的本构行为时查阅。

## 关键概念
- **ConnectorBehaviorOption**：抽象基类（无成员、无显式构造函数），访问路径 `sectionApi.sections()[name].behaviorOptions(i)`。
- **components**：各行为的作用方向，取 1–6 的可用相对运动分量，UNCOUPLED 行为必须指定。
- **coupling**：分量间是否耦合（UNCOUPLED / COUPLED；非线性时还有 COUPLED_POSITION / COUPLED_MOTION）。
- **ConnectorPotential / DerivedComponent / CDCTerm**：耦合行为的势函数贡献项机制——势（potential）由若干贡献组成，每个贡献可用分量号或派生分量（DerivedComponent 下的 CDCTerm 组合）。
- **表格数据惯例**：每行先给本构量（力/位移等），随后按开关依次追加：频率 → 温度 → 场变量 1、2…。
- **odb_Union 型界限参数**：`"NONE"`（无界）或 Double，如 minMotion/maxMotion/minForce/maxForce。

## 命令与 API
Path 均为 `sectionApi.sections()[name].<Type>`（势/派生项类挂在 behaviorOptions(i) 下），异常为 `ValueError` 与 `TextError`（TangentialBehavior 无异常声明）。

| 行为选项 | 关键参数（默认） | 表格首列 |
| --- | --- | --- |
| ConnectorElasticity | behavior=LINEAR/NONLINEAR/RIGID；coupling；frequencyDependency（仅 LINEAR+UNCOUPLED） | LINEAR：刚度；NONLINEAR：力-相对位移对 |
| ConnectorDamping | 同上，无 RIGID | LINEAR：阻尼系数（力/相对速度）；NONLINEAR：力-位移曲线 |
| ConnectorPlasticity | isotropic=true（TABULAR/EXPONENTIAL_LAW）；kinematic=false（HALF_CYCLE/STABILIZED/PARAMETERS）；二者至少一真 | isotropicTable：屈服力、等效塑性运动；kinematicTable 依类型 |
| ConnectorFriction | frictionModel=PREDEFINED/USER_CUSTOMIZED；slipStyle=SPECIFY/COMPUTE；tangentDirection；stickStiffness | 几何缩放常数、内接触力、相对运动、累积滑移 |
| ConnectorDamage | coupling；criterion=FORCE/MOTION/PLASTIC_MOTION；evolution=true；evolutionType=MOTION_TYPE/ENERGY_TYPE；softening=LINEAR/EXPONENTIAL/TABULAR；degradation=MAXIMUM/MULTIPLICATIVE | initiationTable：上下极限力/位移（±1.0E+36 表示不限） |
| ConnectorFailure | releaseComponent="ALL"；min/maxMotion、min/maxForce="NONE" | 无 table |
| ConnectorLock | lockingComponent="ALL"；同上四个界限 | 无 table |
| ConnectorStop | minMotion/maxMotion="NONE"；components | 无 table |
| ConnectorOptions | regularize/regularization=0.03、rateFactor=0.9、interpolation=LINEAR/LOGARITHMIC、extrapolation=CONSTANT/LINEAR（多为 Abaqus/Explicit 用） | 无 table |
| TangentialBehavior | formulation=PENALTY/EXPONENTIAL_DECAY；shearStressLimit；maximumElasticSlip=FRACTION/ABSOLUTE_DISTANCE；fraction=10⁻⁴ | PENALTY：摩擦系数；EXPONENTIAL_DECAY：静/动摩擦系数与衰减系数 |
| ConnectorPotential | componentStyle=COMPONENT_NUMBER/DERIVED_COMPONENT；sign；scaleFactor=1.0；positiveExponent=2.0；shiftFactor=0.0；hFunction=ABS/MACAULEY/IDENTITY | — |
| CDCTerm | intrinsicComponents（1–6）；termOperator=RSS/SUM/MACAULEY；termSign；localDependency；indepCompType=POSITION/MOTION；tempDependency | 分量号 + 温度/场变量 |
| DerivedComponent | `DerivedComponent()` 无参数 | — |

## 代码示例
```cpp
// 在连接器截面 1、2 方向上加线性非耦合弹性
odb_ConnectorElasticity& el = sectionApi.sections()["Wire-1"].ConnectorElasticity(
        "LINEAR",       // behavior
        "UNCOUPLED",    // coupling
        0,              // dependencies
        false,          // temperatureDependency
        false,          // frequencyDependency
        {{1.0e5}, {2.0e5}},   // table：各分量刚度
    {},                 // independentComponents
        {1, 2});        // components
// 损伤：FORCE 准则 + 线性软化，上限力 1e4
odb_ConnectorDamage& dmg = sectionApi.sections()["Wire-1"].ConnectorDamage(
        "UNCOUPLED", "FORCE", false, "SUM", 2.0, 0,
        true, "MOTION_TYPE", "LINEAR", false, "MAXIMUM",
        false, 0, "SUM", 2.0, {}, {},
        {{-1.0E+36, 1.0e4}},   // initiationTable：下限不限，上限 1e4
        {{5.0}},               // evolutionTable：失效时相对运动 5
        {}, {1});
```
- **说明**：演示行为选项挂接在 `sections()[name]` 下的调用模式与界限值的 `±1.0E+36` 哨兵用法。

## 参考表
耦合势函数相关取值：

| 参数 | 取值 | 含义 |
| --- | --- | --- |
| potentialOperator（各行为的 *PotentialOperator） | SUM / MAXIMUM | 贡献项求和（可配指数）或取最大 |
| hFunction | ABS / MACAULEY / IDENTITY | IDENTITY 仅当 positiveExponent=1.0 且势算子为 SUM |
| CDCTerm termOperator | RSS / SUM / MACAULEY | 平方和开方 / 直接求和 / Macauley 括号求和 |

## 常见误区
- **UNCOUPLED 行为漏给 components**：非耦合行为必须显式给作用分量，且只能给该连接类型的可用分量（1–6）。
- **isotropic 与 kinematic 同时为 false**：ConnectorPlasticity 要求二者至少一个为 true。
- **COUPLED 时仍填 components**：耦合行为用 connectorPotentials 定义贡献，components 仅用于 UNCOUPLED。
- **"NONE"/"ALL" 字符串与数值混写错类型**：minMotion 等是 odb_Union，要么字符串 `"NONE"` 要么 Double；releaseComponent/lockingComponent 是 `"ALL"` 或 Int。
- **给不适用参数赋值**：如 RIGID 弹性下给 table、frequencyDependency 用在非 LINEAR+UNCOUPLED 情形，均无效或报错。

## 要点速记
1. 所有行为选项都挂在 `sectionApi.sections()[name]` 上，不在顶层创建。
2. 先选 coupling，再决定填 components（UNCOUPLED）还是 connectorPotentials（COUPLED）。
3. 表格行结构记忆口诀：本构量 → 频率 → 温度 → 场变量。
4. 损伤的上下界限用 ±1.0E+36 表示"不限制"，但至少一端要有界。
5. ConnectorOptions 的 regularize/rateFactor 仅对 Abaqus/Explicit 有意义。
6. 势贡献的 hFunction=IDENTITY 要求指数全为 1.0。

## 关联
- **ch085（Property and Section commands 1/2）**：ConnectorSection 对象本身——行为选项的宿主。
- **ch074（Amplitude commands）**：行为中的速率/时间依赖可配合幅值概念理解。
- **外部概念**：Abaqus *CONNECTOR SECTION、*CONNECTOR BEHAVIOR、*CONNECTOR DAMAGE INITIATION 等关键字。
