# Chapter 021: Creating and analyzing a model using the Abaqus/CAE modules（9/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Hashin / LaRC05 损伤、Mullins 效应、Damage evolution、Damage stabilization、deformation plasticity、damping、热膨胀、brittle cracking/shear/failure、状态方程（EOS）、黏度、超弹性、crush stress、Ramberg-Osgood / Tabular 塑性修正、热传导

## 核心要点
本章仍在 **Property 模块 → Edit Material** 对话框：纤维复合材料损伤起始（Hashin、LaRC05）、弹性体 Mullins 软化、损伤演化与稳定化，以及 Mechanical→Other 下的变形塑性、阻尼、热膨胀、脆性开裂、状态方程等。查本章的场景：复合材料失效分析、炸药/冲击 EOS 建模、脆性断裂、超弹性（Nitinol 类）材料定义。

## 关键概念
- **Hashin damage**：纤维增强复合材料起始准则；可选 1973 或 1980 版本；填纵向/横向拉压与剪切强度 6 项。
- **LaRC05 damage**：另一类复合材料起始准则；填 Tolerance 与强度表。
- **Mullins effect**：弹性体应力软化；Definition 选 **Constants**（r>1，m≥0，beta≥0，m 与 beta 不同时为 0）、**Test Data Input**（卸-再加载试验标定）或 **User Defined**（UMULLINS / VUMULLINS，Mullins Properties 数组填入 PROPS）。
- **Damage evolution**：Suboptions→Damage Evolution；Type 选 **Displacement** / **Energy**；Softening 选 **Linear / Exponential / Tabular**（Tabular 仅 Displacement）。
- **Damage stabilization**：对 Maxe/Quade、Maxs/Quads、Maxps/Maxpe 牵引-分离准则输入黏性系数改善收敛。
- **EOS 类型**：**Ideal Gas**（R、环境压力）、**JWL**（爆轰波速 D、A、B、ω、R1、R2、爆轰能密度、预爆轰体积模量）、**Us-Up**（c0、s、Gamma0）、**Tabular**（f1、f2、体积应变，须从最拉到最压降序排列）、**Ignition and growth**。
- **Rayleigh damping**：Alpha（质量比例，T⁻¹）、Beta（刚度比例，T）、Composite（临界阻尼比，仅 Standard）、Structural（虚刚度阻尼）。

## 命令与 API（界面操作路径）

| 行为 | 操作路径与要点 |
| --- | --- |
| Hashin damage | 菜单栏选 Hashin Damage；选 1973/1980 模型；配 Suboptions→**Damage Evolution**（数据表为 Fiber/Matrix × Tensile/Compressive Fracture Energy 四项）与 **Damage Stabilization** |
| Mullins effect | 菜单栏选 Mullins Effect；Test Data Input 时通过 Suboptions 加 **Biaxial Test / Planar Test / Uniaxial Test**（Nominal Stress vs Nominal Strain），删除试验后自动重编号保持连续 |
| Damage evolution | Mixed mode behavior（cohesive）：**Mode-Independent / Tabular / Power Law / BK**；Mode Mix Ratio：**Energy / Traction**；Degradation：**Maximum**（默认）/**Multiplicative**；可勾 Use rate-dependent data |
| Deformation plasticity | 菜单栏选 Deformation Plasticity；填 Young's Modulus E、Poisson's Ratio、Yield Stress σ0、Exponent n、Yield Offset |
| Damping | 菜单栏选 Damping；填 Alpha、Beta、Composite、Structural |
| Thermal expansion | 菜单栏选 Thermal Expansion；Type 选方向性（Iso/Ortho/Aniso，分别 1/3/6 个系数 alpha）；勾 **Use user subroutine UEXPAN** 改由子程序定义；否则填 Reference temperature + 系数表 |
| Brittle cracking | 菜单栏选 Brittle Cracking；Type 选 **Strain / Displacement / GFI**（断裂能）；Suboptions→**Brittle Shear**（必须提供，剪模量随开裂应变退化）、**Brittle Failure**（1/2/3 个开裂应变分量达限则材料点失效，单元全部失效则删除单元） |
| EOS | 菜单栏选 Eos；JWL 配 Suboptions→**Detonation Point**（X、Y、Z、Detonation Delay Time 默认 0）；Us-Up/Tabular 可配 **Eos Compaction**（多孔材料参考声速、孔隙率、塑性起始压力、全压实压力）；JWL/Us-Up/Tabular 可配 **Tensile Failure**（同金属塑性拉伸失效界面） |
| Ignition and growth EOS | Detonation energy + 四个 tab：**Solid Phase / Gas Phase**（A、B、ω、R1、R2）、**Reaction Rate**（I、a、b、x、G1、c、d、y、G2、e、g、z、Fig(max)、FG1(max)、FG2(min)）、**Gas Specific**（比热） |
| Viscosity | 菜单栏选 Viscosity；填 Dynamic Viscosity |
| Superelasticity | 菜单栏选 Superelasticity；硬化表（屈服应力 vs 总应变，分段线性）；Suboptions→**Superelastic Hardening Modifications**：相变应力随塑性应变变化（Start/End of Transformation Loading/Unloading 四应力 + Plastic Strain），或勾 **User** 用 USUPERELASHARDMOD / VUSUPERELASHARDMOD |
| Crush stress | 菜单栏选 Crush Stress（限制压溃界面接触压力，CZone 分析）；Suboptions→**Velocity Factor**（Scaling factor vs Relative velocity） |
| 塑性修正 | 菜单栏选 Plasticity Correction；Definition 选 **Ramberg-Osgood**（K、n）或 **Tabular**（Yield Stress vs Plastic Strain） |
| Thermal conductivity | 菜单栏选 Thermal Conductivity（详见 ch022） |

## 常见误区
- **只定义 Hashin/LaRC05 起始而不给演化**：起始后无退化；纤维复合材料演化数据表固定为四种断裂能。
- **Mullins 参数约束**：r>1；m、β ≥0 且不同时为 0。
- **Tabular EOS 应变顺序**：体积应变必须从最拉伸到最压缩降序排列，顺序错会导致错误 EOS。
- **脆性开裂不给 brittle shear**：定义不完整——开裂后 Mode II 剪切行为必须提供。
- **Composite damping 用于 Explicit**：该值仅 Abaqus/Standard 有效。

## 要点速记
1. 损伤三件套：起始准则 → Damage Evolution →（必要时）Damage Stabilization，按序在 Suboptions 里补齐。
2. Mullins 用试验数据时，每个试验类型可多次添加，删除后编号自动连续。
3. EOS 的 Tabular 数据注意体积应变降序这一硬性约定。
4. 超弹性相变应力随塑性应变的修正常态数据四应力表，或用 USUPERELASHARDMOD。
5. JWL 炸药别忘了 Suboptions→Detonation Point 给起爆点坐标与延迟时间。
6. 提取文本中公式符号缺失，参数符号以原 HTML 文档为准。

## 关联
- **ch020**：金属损伤起始准则（与本章 Hashin/LaRC05 互补）。
- **ch022**：热、电、声学、质量扩散与孔隙介质材料属性。
- **外部概念**：XFEM、cohesive element 混合模式断裂（Power Law / BK 准则）。
