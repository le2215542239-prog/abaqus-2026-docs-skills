# Chapter 079: C++ commands / Material commands（2/5）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Creep、CrushableFoam、CrushableFoamHardening、CycledPlastic、CyclicHardening、DamageEvolution、DamageInitiation、DamageStabilization、DamageStabilizationCohesive、Damping、DeformationPlasticity、Density、Depvar、DetonationPoint、Dielectric、Diffusivity、DruckerPrager、DruckerPragerCreep、DruckerPragerHardening、Elastic、ElectricalConductivity、Eos、EosCompaction、Expansion、FailStrain

## 核心要点
材料命令第 2/5 部分：字母 C–F 开头的材料行为选项，重点是蠕变/泡沫塑性、损伤起始与演化体系、弹性（Elastic）与状态方程（Eos）。惯例同第 1 部分：`table` + `temperatureDependency` + `dependencies`，行尾追加温度与场变量列。

## 关键概念
- **DamageInitiation 体系**：14 个构造函数（DuctileDamageInitiation、FldDamageInitiation、FlsdDamageInitiation、HashinDamageInitiation、JohnsonCookDamageInitiation、Maxe/Maxs/Maxpe/Maxps、Mk、Msfld、Quade/Quads、Shear）都返回同一 `odb_DamageInitiation&` 类型，签名相同（table + 一组可选常数），差别在 table 列含义。
- **DamageEvolution**：挂在任一 *DamageInitiation() 下；type=DISPLACEMENT/ENERGY，softening=LINEAR/EXPONENTIAL/TABULAR，mixedModeBehavior=MODE_INDEPENDENT/TABULAR/POWER_LAW/BK。
- **DamageStabilization / DamageStabilizationCohesive**：黏性稳定系数（前者按纤维/基体拉压四系数，后者单个 cohesiveCoeff）。
- **Elastic**：type 十种取值（ISOTROPIC/ORTHOTROPIC/ANISOTROPIC/ENGINEERING_CONSTANTS/LAMINA/TRACTION/COUPLED_TRACTION/SHORT_FIBER/SHEAR/BILAMINA）；`moduli`=INSTANTANEOUS/LONG_TERM（默认 LONG_TERM）；`noCompression`/`noTension` 禁止压/拉应力。
- **Eos**：type=USUP/JWL/IDEALGAS/TABULAR/IGNITIONANDGROWTH；solidTable/gasTable 各 5 个参数（A、B、ω、R1、R2），reactionTable 为点火增长模型 14 参数。
- **Depvar**：声明解相关状态变量数 n 与单元删除控制变量 deleteVar（仅 Abaqus/Explicit）。

## 命令与 API

| 对象 | 挂载路径 | 要点 |
| --- | --- | --- |
| Creep | 顶层 | law=STRAIN/TIME/HYPERBOLIC_SINE/USER |
| CrushableFoam | 顶层 | hardening=VOLUMETRIC（屈服应力比 k、kt）/ISOTROPIC（k + 塑性泊松比，–1≤νp≤0.5） |
| CrushableFoamHardening | crushableFoam() 下 | 单轴压缩屈服应力 vs 塑性应变（首行必须为 0） |
| CycledPlastic / CyclicHardening | plastic() 下 | 循环屈服应力-塑性应变；CyclicHardening 的 parameters=ON 时直接给材料常数 |
| Damping | 顶层 | `Damping(alpha=0.0, beta=0.0, composite=0.0, structural=0.0)`；composite 仅 Standard |
| DeformationPlasticity | 顶层 | E、ν、屈服应力、指数 n、屈服偏置（Ramberg-Osgood） |
| Density | 顶层 | distributionType=UNIFORM/ANALYTICAL_FIELD/DISCRETE_FIELD；fieldName 配后两者 |
| Depvar | 顶层 | `Depvar(deleteVar=0, n=0)` |
| DetonationPoint | eos() 下 | 起爆点 X/Y/Z + 延迟时间 |
| Dielectric | 顶层 | type=ISOTROPIC/ORTHOTROPIC/ANISOTROPIC；含 frequencyDependency |
| Diffusivity | 顶层 | type 同上三选一；law=GENERAL/FICK；表列：扩散系数、浓度 |
| DruckerPrager | 顶层 | shearCriterion=LINEAR/HYPERBOLIC/EXPONENTIAL（Explicit 仅 LINEAR）；eccentricity=0.1；testData |
| DruckerPragerCreep / DruckerPragerHardening | druckerPrager() 下 | creep law=STRAIN/TIME/SINGHM/USER；hardening type=COMPRESSION/TENSION/SHEAR |
| Elastic | 顶层 | ISOTROPIC：E、ν；ENGINEERING_CONSTANTS：9 个工程常数；LAMINA：E1、E2、ν12、G12、G13、G23 |
| ElectricalConductivity | 顶层 | type 三选一；含 frequencyDependency |
| Eos | 顶层 | 见"关键概念"；detonationEnergy、gasSpecificTable（比热随温度） |
| EosCompaction | eos() 下 | `EosCompaction(soundSpeed, porosity, pressure, compactionPressure)` 全必需 |
| Expansion | 顶层 | type=ISOTROPIC/ORTHOTROPIC/ANISOTROPIC/SHORT_FIBER；userSubroutine；zero（参考温度/热膨胀零值） |
| FailStrain | elastic() 下 | 纤维向拉/压、横向拉/压、面内剪切共 5 个应变限 |

## 代码示例
```cpp
// 弹性 + 密度 + 韧性损伤起始与演化
odb_Material& m = materialApi.Material("Steel");
m.Elastic({{210000.0, 0.3}});          // ISOTROPIC: E, nu
m.Density({{7.85e-9}});
odb_DamageInitiation& di = m.DuctileDamageInitiation(
        {{0.15, 0.333, 0.0}});         // 断裂应变、应力三轴度、应变率
m.ductileDamageInitiation().DamageEvolution(
        "DISPLACEMENT", {{0.1}},       // 失效时等效位移
        "MAXIMUM", false, 0, "MODE_INDEPENDENT", "ENERGY", "NONE", "LINEAR");
```
- **说明**：演示弹性/密度顶层选项与"损伤起始 → 损伤演化"的两级挂接模式。

## 常见误区
- **把 DamageEvolution 挂在材料顶层**：它必须挂在某个 *DamageInitiation() 对象下。
- **硬化表首行塑性应变非零**：CrushableFoamHardening、DruckerPragerHardening 均要求首值 0。
- **Elastic 的 LAMINA 漏横向剪切模量**：G13、G23 用于壳的横向剪切，文档明确提示需要。
- **DruckerPrager 在 Explicit 中用 HYPERBOLIC/EXPONENTIAL**：Abaqus/Explicit 只支持 LINEAR 准则。
- **Eos 各 table 混用**：solidTable/gasTable 仅 IGNITIONANDGROWTH/JWL 类需要；gasSpecificTable 的温度/场变量开关独立于其他表。

## 要点速记
1. 损伤三件套顺序：DamageInitiation → DamageEvolution →（可选）DamageStabilization。
2. 14 个损伤起始构造函数签名相同，区别只在 table 列含义——先定准则再查表。
3. Elastic 用 `moduli=LONG_TERM` 还是 INSTANTANEOUS 取决于是否配粘弹性。
4. Depvar 的 n 与用户子程序状态变量数一致；deleteVar 仅 Explicit。
5. 提取文本中蠕变/DruckerPrager 的表格符号缺失，系数个数按 law 类型回查原页面。

## 关联
- **ch078 / ch080–ch082（Material 其余部分）**：Plastic、Hyperelastic、Viscoelastic 等配套选项。
- **ch087（Infrastructure commands）**：odb_SequenceSequenceDouble、odb_Union。
- **外部概念**：*ELASTIC、*DAMAGE INITIATION、*DAMAGE EVOLUTION、*EOS、*DEPVAR 关键字。
