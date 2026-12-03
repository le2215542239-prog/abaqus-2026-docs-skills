# Chapter 039: Python commands / Material commands（3/6）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Electrode Particle Layer、Electrolyte、Eos、EosCompaction、Expansion、FailStrain、FailStress、FailureRatios、FluidLeakoff、GapConductance、GapConvection、GapFlow、GapRadiation、GasketMembraneElastic、GasketThicknessBehavior、GasketTransverseShearElastic、Gel、HeatGeneration、Hyperelastic、Hyperfoam、Hypoelastic、Hysteresis、InelasticHeatFraction、JouleHeatFraction、LatentHeat

## 核心要点
Material 命令第 3 块，覆盖字母 E–L 的材料 option：状态方程（EOS）、热膨胀、失效应变/应力、间隙传热（传导/对流/流动/辐射）、垫圈行为、超弹性、超泡沫、低弹性、滞后、非弹性热分数、焦耳热分数、潜热。重点查阅 Hyperelastic 的应变能势体系与 Eos 的爆轰参数。

## 关键概念
- **Eos(type=)**：状态方程；`type` 取值 USUP、JWL、IDEALGAS（默认）、TABULAR、IGNITIONANDGROWTH。IGNITIONANDGROWTH 用 `solidTable`（A_s、B_s、ω_s、R1s、R2s）、`gasTable`、`reactionTable`（起压 I、共体积 a、燃烧率系数 G1/G2 及各指数）描述点火增长模型；IDEALGAS 用 `gasSpecificTable`（单位质量比热）。
- **Hyperelastic(type=, testData=, n=)**：超弹性；`type` 取值 ARRUDA_BOYCE、MARLOW、MOONEY_RIVLIN、NEO_HOOKE、OGDEN、POLYNOMIAL、REDUCED_POLYNOMIAL、USER、VAN_DER_WAALS、YEOH、VALANIS_LANDEL、UNKNOWN（默认）。`testData=ON`（默认）时材料由试验数据拟合，需挂 BiaxialTestData 等子 option；`n` 为应变能势阶数（testData=ON 且 POLYNOMIAL 时仅 1 或 2；OGDEN 或 testData=OFF 时 1–6）。
- **Hyperelastic 各向异性**：`materialType`=ISOTROPIC/ANISOTROPIC；`anisotropicType`=FUNG_ANISOTROPIC（默认）/FUNG_ORTHOTROPIC/HOLZAPFEL/USER_DEFINED；`formulation`=STRAIN（默认）/INVARIANT。
- **Hyperfoam**：可压缩泡沫超弹性，响应由试验数据或系数表给出。
- **FailStrain / FailStress**：Abaqus/Explicit 单元失效的简单应变/应力判据，配 `FailureRatios`（成形极限图的失效比）。
- **GasketThicknessBehavior**：垫圈厚度方向压力–闭合行为，配 `GasketMembraneElastic`、`GasketTransverseShearElastic`。
- **InelasticHeatFraction / JouleHeatFraction**：非弹性耗散/焦耳热转热的比例系数。
- **Expansion(type=)**：热膨胀；`type` 取 ISOTROPIC/ORTHOTROPIC/ANISOTROPIC，含 `user`（UEXPAN）等选项。

## 命令与 API
| Option | 关键参数 | 说明 |
|---|---|---|
| `ElectrodeParticleLayer(...)` / `Electrolyte(...)` | — | 电池电化学：电极颗粒层 / 电解液 |
| `EosCompaction(table)` | — | EOS 压实（状态方程子 option） |
| `Expansion(table, type=, zero=)` | type、zero（热膨胀零温） | 热膨胀系数 |
| `FailStrain(table)` / `FailStress(table)` | temperatureDependency、dependencies | 单元失效判据 |
| `FailureRatios(table)` | — | 失效比（FLSD） |
| `FluidLeakoff(table)` | — | 孔隙流体滤失 |
| `GapConductance(table)` | pressureDependency | 间隙热传导 |
| `GapConvection(table)` | — | 间隙热对流 |
| `GapFlow(table)` | — | 间隙流体流动 |
| `GapRadiation(table)` | — | 间隙辐射 |
| `Gel(table)` | — | 凝胶（溶胀） |
| `HeatGeneration()` | — | 生热（体热源） |
| `Hypoelastic(table)` | — | 低弹性（率形式） |
| `Hysteresis(table)` | — | 滞后（结构阻尼） |
| `LatentHeat(table)` | — | 潜热（相变） |

## 代码示例
```python
m = mdb.models['Model-1'].materials['Rubber']
m.Hyperelastic(testData=ON, type=OGDEN, n=3)
m.hyperelastic.UniaxialTestData(table=((1.5e6, 0.1), (2.0e6, 0.2)))
m.hyperelastic.BiaxialTestData(table=((1.6e6, 0.1), ))
# 直接给系数时：
m2 = mdb.models['Model-1'].materials['Foam']
m2.Hyperfoam(testData=OFF, table=((1.0e6, 2.0, 0.0), ))
# 状态方程：
m3 = mdb.models['Model-1'].materials['Explosive']
m3.Eos(type=JWL, detonationEnergy=6.0e6)
m3.DetonationPoint(table=((0.0, 0.0, 0.0), ))
```
- **说明**：演示 Hyperelastic 用试验数据（子 option 挂 UniaxialTestData/BiaxialTestData）、Hyperfoam 直接给系数、JWL EOS 配 DetonationPoint 的用法。

## 常见误区
- **Hyperelastic 默认 testData=ON**：直接给系数时必须显式 `testData=OFF`，否则 table 被忽略/报错。
- **温度依赖限制**：OGDEN n≥4、POLYNOMIAL n≥3、REDUCED_POLYNOMIAL n≥4 时在 Abaqus/Explicit 不允许温度依赖。
- **EOS 参数表对应错类型**：solidTable/gasTable/reactionTable 只对 IGNITIONANDGROWTH 有意义，IDEALGAS 用 gasSpecificTable。
- **提取文本缺失**：本块多数表格的数学符号（如各应变能势系数符号、反应表各指数符号）在提取文本中以占位符出现，写表数据前需回查官方页面。

## 要点速记
1. 超弹性用试验数据时挂 `UniaxialTestData`/`BiaxialTestData`/`PlanarTestData`/`VolumetricTestData` 子 option。
2. `moduliTimeScale=INSTANTANEOUS/LONG_TERM` 区分瞬时与长期响应（配粘弹性）。
3. 垫圈必须组合 `GasketThicknessBehavior` + 膜/横向剪切弹性子 option。
4. 间隙传热四件套（GapConductance/GapConvection/GapFlow/GapRadiation）挂在相互作用属性而非结构材料语义，注意路径。
5. 生热相关比例：`InelasticHeatFraction`（默认把塑性耗散转热）、`JouleHeatFraction`（焦耳热）。

## 关联
- **ch038**：BiaxialTestData、Elastic 的 moduli 参数与 Hyperelastic 的 moduliTimeScale 呼应。
- **ch040**：Plastic、RateDependent 等后续 option。
- **外部概念**：*HYPERELASTIC/*EOS keyword；Abaqus/Explicit 对温度依赖的阶数限制。
