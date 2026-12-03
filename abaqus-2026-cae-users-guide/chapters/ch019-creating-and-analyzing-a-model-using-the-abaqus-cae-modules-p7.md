# Chapter 019: Creating and analyzing a model using the Abaqus/CAE modules（7/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：UHARD 用户子程序、非线性各向同性/随动循环硬化、率相关屈服、各向异性屈服与蠕变、ORNL 模型、退火温度、拉伸失效、cap plasticity、cast iron plasticity、clay plasticity、concrete damaged plasticity、concrete smeared cracking、crushable foam

## 核心要点
本章集中在 **Property 模块** 的 **Edit Material** 对话框中定义各类金属/岩土/混凝土塑性本构。查本章的场景：需要在 CAE 界面里填塑性硬化表、率相关、ORNL、cap/clay/concrete/crushable foam 等模型参数。

## 关键概念
- **Edit Material 对话框**：所有材料行为的入口；行为从菜单栏选（Mechanical→Plasticity→…），子行为从 **Suboptions** 菜单选，弹出 **Suboption Editor**。
- **Hardening 字段下拉**：选硬化类型（Isotropic / Kinematic / Combined / User / Johnson-Cook 等）。
- **Data table**：表格输入区；勾选 **Use temperature-dependent data** 会多出 Temp 列；**Number of field variables** 控制场变量列数。
- **Suboption**：主行为之下的补充定义（如 Cyclic Hardening、Rate Dependent、Tensile Failure、Cycled Plastic）。
- **屈服面尺寸 σ⁰ 与背应力 α**：非线性随动/各向同性组合硬化模型的两个演化量。
- **Cap plasticity**：p–t（Standard）/ p–q（Explicit）平面内的 Drucker-Prager/Cap 模型。
- **Cam-clay（clay plasticity）**：以临界状态应力比 M、对数塑性体积模量等定义的黏土模型。

## 命令与 API（界面操作路径）

所有操作都在 **Property 模块** 中进行：

| 模型/行为 | 操作路径 |
| --- | --- |
| 经典金属塑性（UHARD） | Edit Material 菜单栏选 Plastic；Hardening 选 **User**；Data table 填硬化属性个数（对应 UHARD 的数据个数） |
| 非线性随动+各向同性硬化 | Hardening 选 **Combined**；Data type 选 **Half Cycle / Parameters / Stabilized**；**Number of backstresses**（默认 1，最多 10）；各向同性部分：Suboptions→**Cyclic Hardening**，可 toggle **Use parameters**（输 Equiv Stress、Q-infinity、b）或用表格（Equiv Stress vs Equiv Plastic Strain） |
| 率相关屈服 | Suboptions→**Rate Dependent**；Hardening 选 **Power Law**（Cowper-Symonds：Multiplier D、Exponent n）/ **Tabular**（Yld Stress Ratio vs Eq Plastic Strain Rate）/ **Johnson-Cook**（C、Epsilon dot zero） |
| 各向异性屈服/蠕变 | Suboptions→**Potential**；填 R11, R22, R33, R12, R13, R23 |
| ORNL 模型 | Suboptions→**Ornl**；填 A（kinematic shift 饱和率，默认 0.3，A=0 用 1986 版标准）、H（相对蠕变应变的 kinematic shift 率）；可 toggle **Invoke reset procedure**；循环屈服应力数据用 Suboptions→**Cycled Plastic** |
| 退火温度 | Suboptions→**Anneal Temperature**；填 Anneal Temperature + Field n |
| 拉伸失效 | Suboptions→**Tensile Failure**；可 toggle **Allow element deletion**；Pressure 选 **BRITTLE**（压应力须保持受压）/**DUCTILE**（受 hydrostatic cutoff stress 限制）；Shear 选 BRITTLE/DUCTILE；填 Hydrostatic cutoff stress（拉伸为正） |
| Cap plasticity | 菜单栏选 Cap Plasticity；填 Material Cohesion d、Angle of Friction β（度）、Cap Eccentricity R(>0)、Init Yld Surf Pos、Transition Surf Rad α（默认 0.0；含蠕变时须为 0）、Flow Stress Ratio K（仅 Standard，含蠕变时取 1.0）；硬化：Suboptions→**Cap Hardening**（静水压力屈服应力 vs 体积非弹性应变表格）；蠕变：**Cap Creep Cohesion / Cap Creep Consolidation** |
| Cast iron plasticity | 菜单栏选 Cast Iron；三个 tab：**Plasticity**（Plastic Poisson's Ratio νpl，默认 0.04）、**Compression Hardening**（Sigmac vs Epsilonc，首行塑性应变必须为 0）、**Tension Hardening**（Sigmat vs Epsilont） |
| Clay plasticity | 菜单栏选 Clay Plasticity；Hardening 选 **Exponential**（可填 Intercept e1——给出后忽略 Init Yld Surf Size；另填 Log Plas Bulk Mod λ、Stress Ratio M、Wet Yld Surf Size、Flow Stress Ratio K）或 **Tabular**（Stress Ratio M、Init Vol Plas Strain、Wet Yld Surf Size、K）；Tabular 时配 Suboptions→**Compressive Clay Hardening** / **Tensile Clay Hardening**（屈服应力随体积塑性应变单调增/减，首行塑性应变=0）；可选 **Softening Regularization**（Crack Band Length、Exponent、Bound，均 >0） |
| Concrete damaged plasticity | 菜单栏选 Concrete Damaged Plasticity；**Plasticity** tab：Dilation Angle ψ、Eccentricity ε（默认 0.1）、fb0/fc0（默认 1.16）、K（默认 2/3）、Viscosity Parameter（仅 Standard）；**Compressive Behavior** tab：Yield Stress vs Inelastic Strain（可应变率/温度相关）；**Tensile Behavior** tab：Type 选 **Strain / Displacement / GFI**（断裂能） |
| 混凝土压缩/拉伸损伤 | 对应 tab 页内 Suboptions→**Compression Damage / Tension Damage**；填 Damage Parameter vs Inelastic/Cracking Strain；Tension recovery wₜ（默认 0.0，不恢复）/ Compression recovery w꜀（默认 1.0，裂缝闭合后受压刚度不受影响） |
| Concrete smeared cracking | 菜单栏选 Concrete Smeared Cracking；填 Comp Stress vs Plastic Strain（首个点必须零塑性应变）；配 Suboptions：**Tension Stiffening**（必需）、**Shear Retention**（不定义则默认完全保留剪刚度）、**Failure Ratios**（Ratio1=1.16、Ratio2=0.09、Ratio3=1.28、Ratio4=1/3） |
| Crushable foam | 菜单栏选 Crushable Foam；Hardening 选 **Volumetric**（体积压实塑性应变控制）或 **Isotropic**（p–q 平面椭圆屈服面自相似演化）；填 Compression Yield Stress Ratio、Hydrostatic Yield Stress Ratio（默认 1.0）、Plastic Poisson's Ratio（Isotropic 时） |

## 参考表

| 字段 | 含义 |
| --- | --- |
| Use temperature-dependent data | 数据表增加 Temp 列 |
| Number of field variables | 增加 Field n 列（预定义场变量依赖） |
| Data type = Half Cycle / Stabilized | 用单向半循环 / 稳定循环应力-应变数据标定随动硬化 |
| Number of backstresses | 组合硬化背应力个数，1–10 |

## 常见误区
- **Tabular 硬化首行非零塑性应变**：cast iron、clay 硬化表的第一个塑性应变值必须为 0，否则输入错误。
- **cap 模型含蠕变时**：Transition Surf Rad 必须设为 0，Flow Stress Ratio 取 1.0。
- **clay Exponential 给了 Intercept**：Abaqus 会忽略 Init Yld Surf Size，两者不要混用。
- **smeared cracking 不给 tension stiffening**：该模型要求必须定义开裂后行为。
- **UHARD 数据个数与子程序不一致**：Data table 中硬化属性个数必须与 UHARD 中读取的 PROPS 个数一致。

## 要点速记
1. 所有塑性定义都在 Property 模块 Edit Material 对话框；主行为走菜单栏，补充行为走 Suboptions。
2. 率相关、各向异性、退火、拉伸失效都是 Suboption，不是独立材料。
3. 硬化表先给零塑性应变点，再单调给出后续点。
4. 温度/场变量依赖通过对话框开关加列，不要在数据里混入表头。
5. concrete damaged plasticity 不给损伤数据时退化为纯塑性模型。
6. 提取文本中公式符号与部分菜单项名称缺失，参数符号以原 HTML 文档为准。

## 关联
- **ch020**：继续讲 crushable foam 硬化/率相关、Drucker-Prager、多孔金属塑性与损伤准则。
- **ch018**：弹性与超弹性等前置材料定义。
- **外部概念**：Abaqus/Standard 与 Abaqus/Explicit 对部分参数（如 K、Viscosity Parameter）的支持差异。
