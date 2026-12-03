# Chapter 082: C++ commands / Material commands（5/5）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：SuperElasticity、Swelling、TensileFailure、TensionCutOff、TensionStiffening、TriaxialTestData、Trs、UniaxialTestData、UserDefinedField、UserMaterial、UserOutputVariables、VelocityDependence、Viscoelastic、Viscosity、Viscous、VoidNucleation、VolumetricTestData

## 核心要点
材料命令第 5/5 部分：字母 S–V 收尾的对象——超弹性母体 SuperElasticity、粘弹性 Viscoelastic、粘性/肿胀、拉伸失效类选项、用户材料与试验数据对象。

## 关键概念
- **SuperElasticity**：表列 = 马氏体 E、ν、相变应变、加载/卸载相变起止应力、压缩加载相变起始、参考温度等；`nonassociated`（"NONE" 或体积相变应变）。硬化修正挂 `superElasticity().SuperElasticHardening[Modifications]`。
- **Viscoelastic**：`Viscoelastic(domain, table, frequency, type, preload, time, errtol=0.01, nmax=13, volumetricTable)`。`domain`=TIME/FREQUENCY（FREQUENCY 仅 Abaqus/Standard）。TIME 时 time=PRONY/CREEP_TEST_DATA/RELAXATION_TEST_DATA/FREQUENCY_DATA；FREQUENCY 时 frequency=FORMULA/TABULAR/PRONY/CREEP_TEST_DATA/RELAXATION_TEST_DATA。errtol 单位是百分比（0.01=1%）；nmax 为 Prony 级数最大项数（≤13）。
- **Trs**：时温等效移位函数，挂在 viscoelastic()/viscosity() 下；definition=WLF（参考温度 + 两个标定常数）/ARRHENIUS/USER。
- **试验数据对象**：UniaxialTestData（hyperelastic/hyperfoam/lowDensityFoam/mullinsEffect 下）、VolumetricTestData（hyperelastic/hyperfoam/viscoelastic 下，volinf 仅粘弹性有效）、TriaxialTestData（druckerPrager 下，a/b/pt 为可固定常数）——均给名义应力-应变类表格。
- **用户自定义**：UserMaterial（type=MECHANICAL/THERMAL/THERMOMECHANICAL；unsymm 仅 Standard；mechanicalConstants/thermalConstants）、UserDefinedField()（重定义场变量，无参数）、UserOutputVariables(n)。
- **TensileFailure**：挂在 plastic() 下；静水截断应力（拉为正）；elementDeletion 默认 True；pressure/shear=BRITTLE/DUCTILE。

## 命令与 API

| 对象 | 挂载路径 | 要点 |
| --- | --- | --- |
| Swelling | 顶层 | law=INPUT（体积肿胀应变率表）/USER |
| TensionCutOff | mohrCoulombPlasticity() 下 | 拉伸截断应力 vs 拉伸塑性应变（首行塑性应变 0） |
| TensionStiffening | concrete() 下 | type=STRAIN/DISPLACEMENT；开裂后残余应力比例 vs 应变/位移 |
| VelocityDependence | permeability() 下 | 速度系数（仅允许 0.0）+ 孔隙比 |
| Viscosity | 顶层 | type 默认 NEWTONIAN；粘度 vs 温度 |
| Viscous | 顶层 | law=STRAIN/TIME/USER；粘性系数表 |
| VoidNucleation | porousMetalPlasticity() 下 | 成核应变正态分布均值、标准差、成核孔隙体积分数 |

## 代码示例
```cpp
// 时域粘弹性：直接给 Prony 级数
odb_Material& m = materialApi.Material("Polymer");
m.Viscoelastic("TIME",
        {{0.2, 10.0}, {0.1, 100.0}},   // Prony 对：g_i, tau_i
        "FORMULA", "ISOTROPIC", "NONE", "PRONY");
// WLF 移位函数
m.viscoelastic().Trs("WLF", {{296.0, 17.44, 51.6}});
// 用户材料
m.UserMaterial("THERMOMECHANICAL", false, {210000.0, 0.3}, {12.0});
```
- **说明**：演示 Viscoelastic 时域 Prony 输入、Trs 子选项挂接与 UserMaterial 常数数组。

## 常见误区
- **FREQUENCY 域用于 Explicit**：频域粘弹性仅 Abaqus/Standard 可用。
- **errtol 当成绝对误差**：它是百分数（0.01 = 1%）。
- **nmax 超 13**：Prony 级数项数上限 13。
- **UniaxialTestData 挂错父对象**：它在 hyperelastic/hyperfoam/lowDensityFoam/mullinsEffect 四种父级下，路径不同。
- **unsymm 在 Explicit 中开**：UserMaterial 的非对称刚度选项仅 Abaqus/Standard 有效。
- **VelocityDependence 第一列非 0**：文档注明该系数仅允许 0.0。

## 要点速记
1. 粘弹性先选 domain，再选 time/frequency 子定义；试验数据模式才用 errtol/nmax。
2. 超弹性记住表列顺序：马氏体弹性常数 → 相变应变 → 四个相变应力。
3. 用户子程序材料用 UserMaterial + Depvar + UserOutputVariables 配套。
4. TensileFailure 默认允许单元删除，不想要就显式 elementDeletion=false。
5. 提取文本中 Viscoelastic FORMULA/TABULAR 的表格符号（实部/虚部记号）缺失，以原页面为准。

## 关联
- **ch081（Material 4/5）**：Plastic、RateDependent、ShearTestData 等配套对象。
- **ch078–ch080（Material 1/5–3/5）**：材料体系其余部分。
- **外部概念**：*VISCOELASTIC、*TRS、*USER MATERIAL、*TENSILE FAILURE、*SUPERELASTICITY 关键字。
