# Chapter 081: C++ commands / Material commands（4/5）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Ornl、Permeability、Piezoelectric、PlanarTestData、Plastic、PoreFluidExpansion、PorousBulkModuli、PorousElastic、PorousFailureCriteria、PorousMetalPlasticity、Potential、PressureEffect、RateDependent、Ratios、Regularization、SaturationDependence、ShearRetention、ShearTestData、SimpleShearTestData、Solubility、SoretEffect、Sorption、SpecificHeat、SuperElasticHardening、SuperElasticHardeningModifications

## 核心要点
材料命令第 4/5 部分：字母 O–S 开头的材料行为选项，核心是经典塑性（Plastic）的全部硬化模式，以及多孔介质（渗透/孔隙弹性/多孔金属塑性）、吸湿/扩散配套选项、率相关与正则化。

## 关键概念
- **Plastic**：`Plastic(table, hardening=ISOTROPIC/KINEMATIC/COMBINED/JOHNSON_COOK/USER, rate=false, dataType=HALF_CYCLE/PARAMETERS/STABILIZED, strainRangeDependency=false, numBackstresses=1, temperatureDependency, dependencies)`。表列随硬化模式变化（见下表）。
- **RateDependent**：挂在 crushableFoam()/druckerPrager()/plastic() 下；type=POWER_LAW（系数 D、n）/YIELD_RATIO（屈服应力比 vs 等效塑性应变率）/JOHNSON_COOK（C、参考应变率）。
- **Ornl**：ORNL 核标准蠕变-塑性交互；挂在 creep() 或 plastic() 下；参数 a（默认 0.3）、h（"NONE" 或 Double）、reset（默认 false）；a=0.0 或 h=0.0 选用 1986 版标准。
- **Permeability**：`Permeability(specificWeight, inertialDragCoefficient, table, type=ISOTROPIC/ORTHOTROPIC/ANISOTROPIC, ...)`；表列 = 渗透率分量 + 孔隙比；饱和依赖挂 `permeability().SaturationDependence`。
- **PorousElastic**：shear=G（对数体积模量 κ、剪切模量 G、弹性拉伸限 pt）/POISSON（κ、ν、pt）。
- **PorousMetalPlasticity**：表列 q1、q2、q3（提取文本符号缺失）；relativeDensity 初始相对密度；失效准则挂 `porousMetalPlasticity().PorousFailureCriteria(fraction=1.0, criticalFraction=1.0)`。
- **Sorption**：吸附/解吸曲线，lawAbsorption/lawExsorption=LOG（A、B 系数）/TABULAR（孔隙压力 vs 饱和度）；scanning 扫描线斜率须为正且大于吸/解吸斜率。

## 命令与 API（Plastic 表列与其余对象）

Plastic 各硬化模式表列：

| hardening | 表列 |
| --- | --- |
| ISOTROPIC / COMBINED+HALF_CYCLE | 屈服应力、塑性应变、（等效塑性应变率，若 rate）、温度、场变量 |
| COMBINED+STABILIZED | 屈服应力、塑性应变、（应变范围）、温度、场变量 |
| COMBINED+PARAMETERS | 零塑性应变屈服应力 + 各背应力硬化参数对（C_k、γ_k） |
| KINEMATIC | 屈服应力、塑性应变、温度 |
| JOHNSON_COOK | A、B、n、m、熔点、转变温度 |
| USER | 硬化属性 |

其余对象速查：

| 对象 | 挂载路径 | 要点 |
| --- | --- | --- |
| Piezoelectric | 顶层 | type=STRESS（18 个 e 系数）/STRAIN（d 系数）；提取文本符号缺失，个数按原文 |
| PlanarTestData | hyperelastic()/hyperfoam()/mullinsEffect() 下 | 名义应力-应变；smoothing="NONE" 或 Int |
| PoreFluidExpansion | 顶层 | 孔隙流体热膨胀系数；zero=0.0 |
| PorousBulkModuli | 顶层 | 固体颗粒体积模量 + 渗透流体体积模量 |
| Potential | creep()/plastic()/viscous() 下 | 蠕变/塑性势的 6 个各向异性比值 |
| PressureEffect | diffusivity() 下 | 压应力因子 vs 浓度 |
| Ratios | moistureSwelling()/swelling() 下 | 3 个各向异性比 r1、r2、r3 |
| Regularization | 顶层 | rtol=0.03；strainRateRegularization=LOGARITHMIC/LINEAR |
| ShearRetention | concrete() 下 | 干/湿混凝土各 2 个保持系数（默认 1.0 与极大值） |
| ShearTestData | viscoelastic() 下 | 归一化剪切松弛模量(或蠕变柔量) vs 时间；shrinf 长期值 |
| SimpleShearTestData | hyperfoam() 下 | 名义剪切应力/应变（+可选横向应力） |
| Solubility | 顶层 | 溶解度 vs 温度 |
| SoretEffect | diffusivity() 下 | Soret 因子 vs 浓度 |
| SpecificHeat | 顶层 | law=CONSTANTVOLUME/CONSTANTPRESSURE；比热 vs 温度 |
| SuperElasticHardening | superElasticity() 下 | 屈服应力 vs 总应变 |
| SuperElasticHardeningModifications | superElasticity() 下 | 加/卸载相变起止应力 vs 塑性应变 |

## 代码示例
```cpp
// 组合硬化塑性 + 率相关
odb_Material& m = materialApi.Material("Alloy");
m.Plastic({{250.0, 0.0}, {300.0, 0.02}},
          "COMBINED", false, "HALF_CYCLE",
          false, 1, false, 0);
m.plastic().RateDependent({{40.0, 5.0}}, "POWER_LAW");
// 多孔弹性（G 形式）
m.PorousElastic({{0.04, 3000.0, 0.0}}, "G");
```
- **说明**：演示 Plastic 的 COMBINED 硬化参数组合与 RateDependent、PorousElastic 的挂接。

## 常见误区
- **COMBINED 硬化不给 dataType/numBackstresses 配套**：dataType 仅 COMBINED 有效；PARAMETERS 模式列数随 numBackstresses 翻倍。
- **strainRangeDependency 用错模式**：仅 COMBINED+STABILIZED 时有效。
- **Permeability 漏孔隙比列**：各向异性类型表列末尾都要 void ratio。
- **Sorption 的 scanning 斜率不合约束**：必须为正且大于吸附/解吸曲线斜率，否则 RangeError。
- **Ornl 默认即最新标准**：要 1986 版需显式 a=0.0 或 h=0.0。

## 要点速记
1. Plastic 先定 hardening，再按模式查表列；KINEMATIC 无率相关列。
2. 率相关一律通过父行为的 RateDependent 子选项添加。
3. 多孔介质三件套：Permeability（+SaturationDependence）、PorousElastic、PorousBulkModuli。
4. 损伤/塑性正则化用 Regularization（默认 rtol=0.03、LOGARITHMIC）。
5. 提取文本中 Piezoelectric/PorousMetalPlasticity 的系数符号缺失，以原页面为准。

## 关联
- **ch079（Material 2/5）**：Elastic、Density、Creep、损伤体系。
- **ch082（Material 5/5）**：SuperElasticity 母体、Swelling、Viscoelastic、Viscous 等收尾对象。
- **外部概念**：*PLASTIC、*RATE DEPENDENT、*PERMEABILITY、*POROUS ELASTIC、*SORPTION 关键字、ORNL 核标准。
