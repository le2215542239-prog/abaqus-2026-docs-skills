# Chapter 040: Python commands / Material commands（4/6）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：LowDensityFoam、MagneticPermeability、MeanFieldHomogenization、MeanFieldInclusion、MeanFieldMatrix、MeanFieldVoid、MohrCoulombHardening、MohrCoulombPlasticity、MoistureSwelling、MullinsEffect、Ornl、Permeability、Piezoelectric、PlanarTestData、Plastic、PlasticityCorrection、PoreFluidExpansion、PorousBulkModuli、PorousElastic、PorousFailureCriteria、PorousMetalPlasticity、Potential、RateDependent、Ratios

## 核心要点
Material 命令第 4 块，覆盖字母 L–R 的材料 option：低密度泡沫、磁导率、平均场均匀化、Mohr-Coulomb 塑性、Mullins 效应、ORNL 本构、渗透率、压电、平面试验数据、经典塑性、多孔介质系列、率相关、屈服比。重点查阅 Plastic 的硬化体系与 PlasticityCorrection。

## 关键概念
- **Plastic(table, hardening=, dataType=, numBackstresses=, rate=, extrapolation=)**：经典金属塑性。`hardening` 取值 ISOTROPIC（默认）/KINEMATIC/COMBINED/JOHNSON_COOK/USER；COMBINED 时 `dataType`=HALF_CYCLE（默认）/PARAMETERS/STABILIZED，`numBackstresses` 默认 1；ISOTROPIC 时 `extrapolation`=CONSTANT（默认）/LINEAR 控制超出表范围的屈服应力外推。各 hardening 表列不同：ISOTROPIC/HALF_CYCLE 为屈服应力、塑性应变（、等效塑性应变率、温度、场变量）；JOHNSON_COOK 为 A、B、n、m、熔点、转变温度。
- **PlasticityCorrection**：塑性修正（对 Plastic 数据做硬化曲线校正）。
- **RateDependent(type=)**：率相关屈服；`type` 取值 Hardening 相关形式（如 JOHNSON_COOK、POWER_LAW、YIELD_RATIO），配 `Ratios`（屈服应力比表）。
- **MeanFieldHomogenization**：平均场均匀化多尺度材料，配 `MeanFieldMatrix`、`MeanFieldInclusion`、`MeanFieldVoid` 子 option。
- **MullinsEffect**：超弹性 Mullins 软化，挂在 hyperelastic 材料上，可配试验数据。
- **Ornl**：ORNL 本构（不锈钢蠕变-塑性，*ORNL）。
- **Permeability**：多孔介质渗透率（type=ISOTROPIC/ORTHOTROPIC/ANISOTROPIC，可与饱和度、速度相关，配 SaturationDependence/VelocityDependence）。
- **PorousElastic**：多孔弹性（对数体积模量 κ），配 `PorousBulkModuli`（固体颗粒/渗透体体积模量）、`PorousFailureCriteria`、`PorousMetalPlasticity`、`PoreFluidExpansion`。
- **Piezoelectric**：压电，`type`=STRESS/STRAIN 形式。
- **Potential**：PorousMetalPlasticity 的子 option，定义屈服势相对密度参数。

## 命令与 API
统一路径 `mdb.models[name].materials[name].<Option>`；子 option 经小写成员（如 `...plastic.RateDependent`、`...porousMetalPlasticity.Potential`）。

| Option | 关键参数 | 说明 |
|---|---|---|
| `LowDensityFoam(table)` | — | 低密度泡沫（含 lateralStrainRatio） |
| `MagneticPermeability(table)` | type=ISOTROPIC/ORTHOTROPIC/ANISOTROPIC | 磁导率 |
| `MohrCoulombPlasticity()` | frictionAngle、dilationAngle 等 | MC 塑性，配 MohrCoulombHardening |
| `MoistureSwelling(table)` | — | 湿膨胀 |
| `PlanarTestData(table)` | smoothing、lateralNominalStrain | 平面试验数据（hyperelastic/hyperfoam） |
| `PlasticityCorrection(...)` | — | 塑性数据修正 |
| `RateDependent(type=, table=)` | — | 率相关屈服 |
| `Ratios(table)` | — | 屈服比表（各向异性屈服） |

## 代码示例
```python
mat = mdb.models['Model-1'].materials['Aluminum']
mat.Plastic(hardening=JOHNSON_COOK,
            table=((3.24e8, 1.14e8, 0.42, 1.0, 925.0, 293.0), ))
mat.plastic.RateDependent(type=JOHNSON_COOK, table=((0.002, 1.0), ))
mat2 = mdb.models['Model-1'].materials['Clay-2']
mat2.PorousElastic(table=((0.2, ), ))
mat2.PorousBulkModuli(table=((1.0e10, 2.2e9), ))
mat3 = mdb.models['Model-1'].materials['MetalVoid']
mat3.PorousMetalPlasticity(relativeDensity=0.95)
mat3.porousMetalPlasticity.Potential(table=((1.5, 0.000375, 2.25), ))
```
- **说明**：演示 Johnson-Cook 塑性 + 率相关子 option（小写成员 `plastic`）、多孔弹性 + 体积模量子 option、多孔金属塑性 + Potential 子 option。

## 常见误区
- **COMBINED dataType 参数误用**：PARAMETERS/STABILIZED 只对 hardening=COMBINED 有效；strainRangeDependency 只对 STABILIZED 有效。
- **Plastic 表列顺序**：ISOTROPIC 且 rate=ON 时列为屈服应力、塑性应变、等效塑性应变率；漏掉率列会导致 RangeError 或数据错位。
- **提取文本缺失**：MohrCoulombPlasticity、Permeability 等页面的部分表格符号在提取文本中缺失，请回查官方页面核对列序。

## 要点速记
1. Plastic 是金属塑性核心 option；硬化模式决定 table 列结构。
2. 子 option 一律先建父 option 再经小写成员访问。
3. Johnson-Cook 硬化表固定六列：A、B、n、m、熔点、转变温度。
4. 多孔介质建模常需组合 PorousElastic + PorousBulkModuli + Permeability。
5. 平均场均匀化（MeanField*）用于多尺度复合材料，Matrix/Inclusion/Void 分别描述基体/夹杂/孔隙。

## 关联
- **ch038**：CyclicHardening、CycledPlastic 与 Plastic 硬化配合。
- **ch041**：SaturationDependence、VelocityDependence（Permeability 子 option）、TensileFailure 等。
- **外部概念**：*PLASTIC、*RATE DEPENDENT、*POROUS ELASTIC keyword；UHARD 用户子程序（hardening=USER）。
