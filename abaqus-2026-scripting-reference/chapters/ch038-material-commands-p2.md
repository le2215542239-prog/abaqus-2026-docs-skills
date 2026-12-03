# Chapter 038: Python commands / Material commands（2/6）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Creep、CrushableFoam、CrushableFoamHardening、CrushStress、CrushStressVelocityFactor、CycledPlastic、CyclicHardening、DamageEvolution、DamageInitiation、DamageStabilization、DamageStabilizationCohesive、Damping、DeformationPlasticity、Density、Depvar、DetonationPoint、Dielectric、Diffusivity、DruckerPrager、DruckerPragerCreep、DruckerPragerHardening、Elastic、ElectricalConductivity、Electrode、Electrode Particle

## 核心要点
Material 命令第 2 块，覆盖字母 C–E 的材料 option：蠕变、可压碎泡沫、损伤起始/演化/稳定化、阻尼、变形塑性、密度、用户场变量数、介电、扩散率、Drucker-Prager 系列、弹性、电导率、电极。重点参考 Elastic 的各向异性类型体系和损伤起始的众多准则构造器。

## 关键概念
- **Creep(table, law=, time=)**：蠕变；`law` 取值 STRAIN（默认）/TIME/HYPERBOLIC_SINE/USER/ANAND/DARVEAUX/DOUBLE_POWER/POWER_LAW/TIME_POWER_LAW；`time` 取值 CREEP 或 TOTAL（默认），决定相关律的时间度量。不同 law 对应不同表列（提取文本中各列符号缺失）。
- **Elastic(table, type=, noCompression=, noTension=, moduli=)**：弹性；`type` 取值 ISOTROPIC（默认）、ENGINEERING_CONSTANTS、LAMINA、ORTHOTROPIC、ANISOTROPIC、TRACTION、COUPLED_TRACTION、SHEAR、BILAMINA、SHORT_FIBER（无表数据）。`moduli`=INSTANTANEOUS/LONG_TERM（默认 LONG_TERM），用于粘弹性长期/瞬时模量。
- **DamageInitiation**：由一组专用构造器创建：`DuctileDamageInitiation`、`ShearDamageInitiation`、`FldDamageInitiation`、`FlsdDamageInitiation`、`MkDamageInitiation`、`MsfldDamageInitiation`、`JohnsonCookDamageInitiation`、`HashinDamageInitiation`、`MaxeDamageInitiation`、`MaxsDamageInitiation`、`MaxpeDamageInitiation`、`MaxpsDamageInitiation`、`QuadeDamageInitiation`、`QuadsDamageInitiation`、`LaRC05DamageInitiation`、`HosfordCoulombDamageInitiation`，均返回 DamageInitiation 对象。
- **DamageEvolution**：挂在损伤起始对象成员 `damageEvolution` 下；`type`=ENERGY/DISPLACEMENT，`softening`=LINEAR/EXPONENTIAL/TABULAR，`mixedModeBehavior`=MODE_INDEPENDENT/POWER_LAW/BK/TABULAR 等。
- **Depvar(n)**：声明用户材料（UMAT/VUMAT）中解相关状态变量个数。
- **DruckerPrager**：`shearCriteria` 等参数配合 `DruckerPragerHardening`、`DruckerPragerCreep` 子 option。

## 命令与 API
统一路径 `mdb.models[name].materials[name].<Option>`（或 `session.odbs[...]`）；子 option 经小写成员访问，如 `...druckerPrager.DruckerPragerHardening`。

| Option | 关键参数 | 说明 |
|---|---|---|
| `CrushableFoam()` | 配 CrushableFoamHardening、CrushStress、CrushStressVelocityFactor | 可压碎泡沫（Abaqus/Explicit） |
| `CycledPlastic(table)` | — | 循环塑性（两杆模型，ORNL 配套） |
| `CyclicHardening(table)` | — | 随动硬化的循环硬化参数 |
| `DamageStabilization(table)` / `DamageStabilizationCohesive(table)` | — | 损伤稳定化粘度系数 |
| `Damping(table)` | alpha、beta 等 | 瑞利阻尼（*DAMPING） |
| `DeformationPlasticity(table)` | — | Ramberg-Osgood 变形塑性 |
| `Density(table)` | temperatureDependency、dependencies | 密度 |
| `Depvar(n)` | n=Int | 用户材料状态变量数 |
| `DetonationPoint(table)` | — | 炸药起爆点（JWL EOS 配套） |
| `Dielectric(table)` | type=ISOTROPIC/ORTHOTROPIC/ANISOTROPIC | 介电常数 |
| `Diffusivity(table)` | type=ISOTROPIC/ORTHOTROPIC/ANISOTROPIC | 扩散率（传质） |
| `ElectricalConductivity(table)` | type=ISOTROPIC/... | 电导率 |
| `Electrode(...)` / `ElectrodeParticle(...)` | — | 电池电极 / 电极颗粒（电化学） |

## 代码示例
```python
mdb.models['Model-1'].materials['Steel'].DuctileDamageInitiation(
    table=((0.25, 0.333, 0.0), (0.1, 1.5, 0.0)))
mdb.models['Model-1'].materials['Steel'].ductileDamageInitiation.DamageEvolution(
    type=DISPLACEMENT, table=((0.001, ), ))
mdb.models['Model-1'].materials['Steel'].Elastic(
    type=ISOTROPIC, table=((210.0e9, 0.3), ))
mdb.models['Model-1'].materials['Steel'].Density(table=((7800.0, ), ))
mdb.models['Model-1'].materials['Steel'].Creep(law=TIME, table=((1.0e-25, 5.0, -0.5), ))
```
- **说明**：演示损伤起始 + 损伤演化（经小写成员 `ductileDamageInitiation`）、各向同性弹性（E、ν）、密度与蠕变的典型挂接方式。

## 常见误区
- **DamageInitiation 构造器名混淆**：构造器是 `DuctileDamageInitiation(...)` 等而非 `DamageInitiation(...)`；访问成员用小写形式。
- **Elastic type 与表列不匹配**：ANISOTROPIC 需 21 个常数、ENGINEERING_CONSTANTS/LAMINA/ORTHOTROPIC 各 9 个、TRACTION 用于 warping/cohesive 单元；SHORT_FIBER 无表数据。
- **Creep law 与 time 组合**：只有部分 law 区分 CREEP/TOTAL 时间度量；ANAND/DARVEAUX 等律表列结构特殊，需逐条核对文档。
- **提取文本缺失**：本块多个表格的符号（如蠕变各律的列符号、弹性各常数符号）在提取文本中缺失，写 table 前请回查官方页面。

## 要点速记
1. 弹性常数时间依赖用 `moduli=INSTANTANEOUS/LONG_TERM`，粘弹性分析必须分清。
2. 损伤三段式：DamageInitiation → DamageEvolution →（可选）DamageStabilization。
3. 用户材料必须配 `Depvar(n)` 声明状态变量数。
4. `noCompression=ON`/`noTension=ON` 可造出只拉/只压弹性。
5. Hashin/LaRC05 等复合材料准则含强度列表数据，列序严格固定。

## 关联
- **ch037**：A–C 开头材料 option（Conductivity 等与 Diffusivity 同型）。
- **ch039**：Eos、Expansion、Hyperelastic 等后续 option。
- **外部概念**：*DAMAGE INITIATION/*DAMAGE EVOLUTION keyword、UMAT 的 STATEV（对应 Depvar）。
