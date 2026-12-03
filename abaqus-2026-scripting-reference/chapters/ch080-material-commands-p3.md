# Chapter 080: C++ commands / Material commands（3/5）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：FailStress、FailureRatios、FluidLeakoff、GapConductance、GapConvection、GapFlow、GapRadiation、GasketMembraneElastic、GasketThicknessBehavior、GasketTransverseShearElastic、Gel、HeatGeneration、Hyperelastic、Hyperfoam、Hypoelastic、Hysteresis、InelasticHeatFraction、JouleHeatFraction、LatentHeat、LowDensityFoam、MagneticPermeability、MohrCoulombHardening、MohrCoulombPlasticity、MoistureSwelling、MullinsEffect

## 核心要点
材料命令第 3/5 部分：字母 F–M 开头的材料行为选项，包括失效准则、间隙（gap）传热/流动、垫片（gasket）行为、超弹性/超泡沫（Hyperelastic/Hyperfoam）与 Mullins 效应、Mohr-Coulomb 塑性等。挂载与表格惯例同前两部分。

## 关键概念
- **Hyperelastic**：应变能势类型 `type`：ARRUDA_BOYCE、MARLOW、MOONEY_RIVLIN、NEO_HOOKE、OGDEN、POLYNOMIAL、REDUCED_POLYNOMIAL、USER、VAN_DER_WAALS、YEOH、UNKNOWN（默认）。`testData` 默认 true（给试验数据，Abaqus 拟合）；`testData=OFF` 时 table 直接给系数。阶数 n：POLYNOMIAL 试验数据限 1–2，OGDEN 或直接系数 1–6。`moduliTimeScale`=INSTANTANEOUS/LONG_TERM。
- **Hyperfoam**：`testData` 默认 false；`n`（1–6，默认 1）；`poisson`（"NONE" 或 Double，仅 testData=true 时有效）；moduli 同时间尺度含义。
- **MullinsEffect**：`definition`=USER/CONSTANTS/TEST_DATA（默认 CONSTANTS）；成员含 uniaxialTests/biaxialTests/planarTests 序列。
- **GasketThicknessBehavior**：垫片厚度方向加载曲线；`type`=ELASTIC_PLASTIC（≥3 行）/DAMAGE（≥2 行）；首行必须为单 0；tensileStiffnessFactor 默认 10⁻³；yieldOnset + yieldOnsetMethod=RELATIVE_SLOPE_DROP/CLOSURE_VALUE；variableUnits=STRESS/FORCE；卸载曲线 unloadingTable 及其温度/场变量开关独立。
- **Gap 系列**：GapConductance（导热，可 pressureDependency）、GapConvection（type=FLUX/TEMPERATURE/TABULAR，仅 TABULAR 有 table）、GapFlow（type=NEWTONIAN/POWER_LAW/BINGHAM_PLASTIC/HERSCHEL-BULKLEY；kmax 仅 NEWTONIAN 有意义）、GapRadiation（主/次表面发射率 + 视角系数 vs 间隙）。
- **MohrCoulombPlasticity**：表列 = 高围压下摩擦角（度）+ 剪胀角；deviatoricEccentricity（"NONE" 或 0.5–1.0）、meridionalEccentricity=0.1、useTensionCutoff；硬化曲线挂 `mohrCoulombPlasticity().MohrCoulombHardening`（黏聚力 vs 塑性应变，首行塑性应变 0）。

## 命令与 API（其余对象）

| 对象 | 挂载路径 | 要点 |
| --- | --- | --- |
| FailStress | elastic() 下 | 纤维向/横向拉压强度、面内剪切强度、交叉项系数（默认 0）、双轴应力限 |
| FailureRatios | concrete() 下 | 四个比值，默认 1.16 / 0.09 / 1.28 / 1/3 |
| FluidLeakoff | 顶层 | type=COEFFICIENTS/USER；表列：顶/底面滤失系数 |
| GasketMembraneElastic | 顶层 | E、ν |
| GasketTransverseShearElastic | 顶层 | 横向剪切刚度；variableUnits=STRESS/FORCE |
| Gel | 顶层 | 凝胶颗粒干/湿半径、数密度、长期溶胀松弛时间 |
| HeatGeneration | 顶层 | `HeatGeneration()` 无参数；开启体积生热 |
| Hypoelastic | 顶层 | 瞬时 E、ν + 第一/二/三应变不变量；user=true 用 UHYPEL |
| Hysteresis | hyperelastic() 下 | 应力缩放因子、蠕变参数、有效应力指数、蠕变应变指数 |
| InelasticHeatFraction | 顶层 | fraction：非弹性耗散转热比例，0–1，默认 0.9 |
| JouleHeatFraction | 顶层 | fraction：焦耳热比例，默认 1.0 |
| LatentHeat | 顶层 | 单位质量潜热、固相线、液相线温度 |
| LowDensityFoam | 顶层 | mu0=10⁻⁴、mu1=0.5×10⁻²、alpha=2.0；elementRemoval 配合 maxAllowablePrincipalStress；strainRateType=PRINCIPAL/VOLUMETRIC |
| MagneticPermeability | 顶层 | type 三选一；nonlinearBH=ON 且 ORTHOTROPIC 时需 table2、table3；含 frequencyDependency |
| MoistureSwelling | 顶层 | 体积湿胀应变 vs 饱和度（饱和度有合法区间，提取文本缺失具体值） |

## 代码示例
```cpp
// 超弹性（试验数据拟合）+ Mullins 效应
odb_Material& rubber = materialApi.Material("Rubber");
odb_Hyperelastic& he = rubber.Hyperelastic(
        {},                  // table：testData=ON 时不用
        "OGDEN", "LONG_TERM", false, 3);
// 垫片厚度方向行为
odb_GasketThicknessBehavior& g = materialApi.Material("Gasket").
        GasketThicknessBehavior({{0.0}, {50.0, 0.1}, {200.0, 0.3}},
                                false, 0, 1.0e-3, "ELASTIC_PLASTIC");
```
- **说明**：演示 Hyperelastic 试验数据模式（table 传空）与 Gasket 加载表的首行必须为单 0 的要求。

## 常见误区
- **testData 与 table 的关系搞反**：Hyperelastic 默认 testData=true（table 无效）；给系数必须显式 testData=OFF。
- **Gasket 加载表首行不是 0**：文档明确"the first sequence must contain only 0"。
- **GapConvection 非 TABULAR 时给 table**：FLUX/TEMPERATURE 型没有 table 参数。
- **kmax 用在非牛顿流体**：kmax 仅 type=NEWTONIAN 时有意义。
- **elementRemoval 单独开**：须先定义 maxAllowablePrincipalStress，否则该开关无效。
- **GapRadiation 提取文本异常**：该页正文误写为 "creates a GapConductance object / Path GapConductance"，应为 GapRadiation 自身的页面瑕疵，引用时注意核对原页面。

## 要点速记
1. 超弹性先选 type 再决定 testData 与 n 的合法范围。
2. 垫片模型记三要素：加载表首行 0、行数下限（DAMAGE≥2 / ELASTIC_PLASTIC≥3）、卸载表独立开关。
3. 生热比例记默认：InelasticHeatFraction 0.9、JouleHeatFraction 1.0。
4. Mohr-Coulomb 的偏心率合法域：偏平面 0.5–1.0，子午面默认 0.1。
5. 磁导率非线性正交各向异性要备齐 table/table2/table3 三个方向。

## 关联
- **ch078（Material 1/5）**：Concrete 与 BiaxialTestData 等配套对象；FailureRatios/ShearRetention 挂在 concrete() 下。
- **ch079（Material 2/5）**：Elastic、Density 等基础选项。
- **ch081/ch082（Material 4/5、5/5）**：Plastic、Viscoelastic 及试验数据对象（UniaxialTestData 等）。
- **外部概念**：*HYPERELASTIC、*MULLINS EFFECT、*GASKET THICKNESS BEHAVIOR、*GAP CONDUCTANCE 关键字。
