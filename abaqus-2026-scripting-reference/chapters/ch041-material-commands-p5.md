# Chapter 041: Python commands / Material commands（5/6）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Regularization、SaturationDependence、ShearRetention、ShearTestData、SimpleShearTestData、Solubility、SoretEffect、Sorption、SpecificHeat、SuperElasticHardening、SuperElasticHardeningModifications、SuperElasticity、Swelling、TensileFailure、TensionCutOff、TensionStiffening、TriaxialTestData、Trs、UniaxialTestData、UserDefinedField、UserMaterial、UserOutputVariables、VelocityDependence、Viscoelastic、Viscosity

## 核心要点
Material 命令第 5 块，覆盖字母 R–V 的材料 option：正则化、饱和度依赖、剪切保持、各类试验数据、溶解度、吸附、比热、超弹性（形状记忆合金）、溶胀、拉伸失效、拉伸截止/刚化、三轴/单轴试验数据、用户材料、用户输出变量、粘弹性、粘度。重点查阅 Viscoelastic 的时域/频域体系与 UserMaterial。

## 关键概念
- **Viscoelastic(domain=, table=)**：粘弹性。`domain`=TIME 或 FREQUENCY（仅 Abaqus/Standard）。时域 `time`=PRONY（默认）/CREEP_TEST_DATA/RELAXATION_TEST_DATA/FREQUENCY_DATA；频域 `frequency`=FORMULA（默认）/TABULAR/PRONY/CREEP_TEST_DATA/RELAXATION_TEST_DATA。由试验数据拟合时 `errtol`（默认 0.01=1%）控制最小二乘误差、`nmax`（默认 13，最大 13）限制 Prony 级数项数。PRONY 表列为剪切模量比、体积模量比、松弛时间；另有 `volumetricTable` 用于含预载的体积数据。
- **Trs**：时温等效（热流变简单材料）的移位函数（W LF/Arrhenius 类），与 Viscoelastic 配合。
- **UserMaterial(type=, unsymm=, mechanicalConstants=, thermalConstants=)**：用户材料（UMAT/VUMAT）；`type`=MECHANICAL（默认）/THERMAL/THERMOMECHANICAL；`unsymm`（仅 Standard）声明非对称刚度；`effmod`（仅 Explicit）声明 VUMAT 返回有效体积/剪切模量；`hybridFormulation`（仅 Standard）取 TOTAL/INCREMENTAL/INCOMPRESSIBLE/NONE（默认，用求解器默认）。
- **UserOutputVariables(n)**：用户材料中输出变量（UVARM/SDV 输出）个数。
- **UserDefinedField**：用户定义场（USDFLD）声明。
- **SuperElasticity**：形状记忆合金超弹性，配 `SuperElasticHardening`、`SuperElasticHardeningModifications`。
- **Sorption(absorptionTable=, lawAbsorption=, exsorption=, scanning=)**：吸附/解吸；`lawAbsorption/lawExsorption`=TABULAR（默认，孔隙压力–饱和度表）或 LOG（A、B 系数）；`scanning` 为扫描线斜率（须为正且大于吸/解吸斜率）。
- **TensileFailure / TensionCutOff / TensionStiffening**：混凝土类模型的拉伸失效与拉伸刚化（TensionStiffening type=STRAIN/DISPLACEMENT/GFI）。
- **SpecificHeat(table)**：比热，支持温度与场变量依赖。

## 命令与 API
| Option | 关键参数 | 说明 |
|---|---|---|
| `Regularization(table)` | — | 正则化（率相关平滑） |
| `SaturationDependence(table)` / `VelocityDependence(table)` | — | Permeability 子 option |
| `ShearRetention(table)` | — | 开裂后剪切保持（混凝土） |
| `ShearTestData` / `SimpleShearTestData` / `TriaxialTestData` / `UniaxialTestData(table)` | smoothing、temperatureDependency、dependencies | 试验数据子 option |
| `Solubility(table)` | — | 溶解度 |
| `SoretEffect(table)` | — | Soret 效应（热扩散） |
| `Swelling(table)` | — | 溶胀 |
| `Viscosity(table, type=)` | type 默认 NEWTONIAN | 流体粘度 |

## 代码示例
```python
mat = mdb.models['Model-1'].materials['Polymer']
mat.Viscoelastic(domain=TIME, time=PRONY,
    table=((0.3, 0.3, 10.0), (0.2, 0.2, 100.0)))
mat.Trs(table=((8.86, 101.2), ))  # WLF 移位函数 C1、C2
mat2 = mdb.models['Model-1'].materials['UserMat']
mat2.UserMaterial(type=MECHANICAL, unsymm=OFF,
                  mechanicalConstants=(2.1e11, 0.3))
mat2.Depvar(13)
mat2.UserOutputVariables(4)
```
- **说明**：演示时域 Prony 级数粘弹性（每项为剪切模量比/体积模量比/松弛时间）+ Trs 移位函数，以及用户材料的常数传递与 Depvar/UserOutputVariables 配套。

## 常见误区
- **Viscoelastic domain 限制**：FREQUENCY 仅 Abaqus/Standard；type/preload 参数仅在 frequency=TABULAR 时有效。
- **UserMaterial 平台差异**：unsymm、hybridFormulation 仅 Standard；effmod 仅 Explicit。
- **scanning 斜率**：必须为正且大于吸附/解吸线斜率，否则 RangeError。
- **提取文本缺失**：Trs、SuperElasticity、Sorption(LOG) 等页面的部分表列符号在提取文本中缺失，请回查官方页面。

## 要点速记
1. Prony 级数最多 13 项；从试验数据拟合时用 errtol/nmax 控制。
2. 用户材料三件套：UserMaterial + Depvar + UserOutputVariables。
3. 试验数据子 option（UniaxialTestData 等）挂在 hyperelastic/hyperfoam/mullinsEffect/viscoelastic 等父 option 下。
4. 混凝土拉伸行为用 TensionStiffening 或 TensionCutOff，二者语义不同（刚化 vs 截断）。
5. Sorption 用于孔隙介质吸湿，须同时理解 absorption/exsorption/scanning 三线。

## 关联
- **ch038**：Elastic.moduli 与 Viscoelastic 时间尺度配合。
- **ch042**：Viscous、VoidNucleation、VolumetricTestData、evaluateMaterial。
- **外部概念**：*VISCOELASTIC/*TRS keyword；UMAT/VUMAT/USDFLD 用户子程序；WLF 方程。
