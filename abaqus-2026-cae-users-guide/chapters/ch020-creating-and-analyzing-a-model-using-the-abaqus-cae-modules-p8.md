# Chapter 020: Creating and analyzing a model using the Abaqus/CAE modules（8/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：crushable foam 硬化与率相关、Drucker-Prager（模型/硬化/蠕变/三轴数据）、Mohr-Coulomb、porous metal plasticity、蠕变律、体积/各向异性膨胀、双层黏塑性、金属损伤起始准则（Ductile/FLD/FLSD/Johnson-Cook/Max & Quad nominal strain-stress/Max principal/M-K/MSFLD/Shear/Hosford-Coulomb）

## 核心要点
本章继续在 **Property 模块 → Edit Material** 对话框定义材料：岩土类塑性（Drucker-Prager、Mohr-Coulomb、多孔金属）以及 Mechanical→**Damage for Ductile Metals** 下的各种损伤起始准则。查本章的场景：填屈服/蠕变/膨胀参数表，或为金属成形、断裂分析选择并填写损伤起始准则。

## 关键概念
- **Shear criterion**：Drucker-Prager 的屈服准则选项——**Linear**（p–t 平面）、**Hyperbolic**（高围压 p–q 平面）、**Exponent Form**。
- **Use Suboption Triaxial Test Data**：Exponent Form 下让 Abaqus 由不同围压的三轴试验数据自动标定材料常数。
- **Drucker-Prager creep 蠕变律**：Law 选 **Strain**（应变硬化幂律 A,n,m）、**Time**（时间硬化幂律）、**SinghM**（Singh-Mitchell：A, alpha, m, t1）、**User**（子程序 CREEP）。
- **Porous metal plasticity（Gurson 类）**：填初始 Relative density 与材料参数 q1、q2、q3；q1=q2=q3=1.0 时退化为原始 Gurson 模型；典型范围 q1=1.0–1.5、q2=1.0、q3=q1²=1.0–2.25。
- **损伤起始准则**：在 Edit Material 菜单栏 Mechanical→Damage for Ductile Metals 下选择；起始后须再定义 **Damage Evolution**（材料退化）。
- **Accumulation power N**：部分准则（Ductile、Johnson-Cook、Shear、Hosford-Coulomb、MSFLD）的累积幂次参数。
- **Tolerance / Growth Tolerance / Unstable Growth Tolerance**：损伤起始判据满足容差；未给值时 Growth 用 default、Unstable 用 infinite。

## 命令与 API（界面操作路径）

| 行为 | 操作路径与要点 |
| --- | --- |
| Crushable foam 硬化 | Suboptions→**Crushable Foam Hardening**：Yield Stress（单轴压缩，正值）vs Vol Plastic Strain（首行必须为 0） |
| Crushable foam 率相关 | Suboptions→**Rate Dependent**：Power Law（D、n）或 Tabular（Yld Stress Ratio vs Eq Plastic Strain Rate） |
| Drucker-Prager 模型 | 菜单栏选 Drucker Prager；Shear criterion 三选一；Flow potential eccentricity ε（默认 0.1；双曲线模型且 dilation=friction 时取 0 保证关联流动）；Flow Stress Ratio K（定义蠕变时须取 1.0）；Exponent Form 填 Init Tension pt、a、b（凸性要求 0<b≤1） |
| Drucker-Prager 硬化 | Suboptions→**Drucker Prager Hardening**：硬化类型选 **Compression / Tension / Shear**；可勾 Use strain-rate-dependent data（加 Rate 列）；填 Yield Stress vs Abs Plastic Strain |
| Drucker-Prager 蠕变 | Suboptions→**Drucker Prager Creep**；仅 Linear 准则 + Abaqus/Standard 有效 |
| 三轴试验数据 | Suboptions→**Triaxial Test Data**：a、b、pt 已知则填入固定值，留空则由 Abaqus 标定；Data table 填 Confining Stress 与 Loading Dirn Stress |
| Mohr-Coulomb | 菜单栏选 Mohr-Coulomb；**Plasticity** tab：Deviatoric eccentricity e 可选 **Calculated default**（由摩擦角算）或 **Specify**；Meridional eccentricity 小正数；填 Friction Angle、Dilation Angle（度）；**Cohesion** tab 填硬化数据 |
| Porous metal | 菜单栏选 Porous Metal Plasticity；Relative density + q1,q2,q3；Suboptions→**Porous Failure Criteria**（Total volume void fraction at total failure fF 默认 1、Critical void volume fraction fC）与 **Void Nucleation**（Mean εN、Standard Deviation sN、Volume Fraction fN，正态分布形核应变） |
| 蠕变律 | 菜单栏选 Creep；Law 下拉选律；Suboptions 可加 **Ornl**、**Potential**（各向异性蠕变） |
| 体积膨胀 | 菜单栏选 Swelling；Law 选 **Input** 填 Strain Rate（体积膨胀应变率）；Suboptions→**Ratios** 填 r11、r22、r33 实现各向异性膨胀 |
| 双层黏塑性 | 菜单栏选 Viscous；Law 选蠕变律；Suboptions→**Potential** 定义各向异性黏性 |

## 参考表（损伤起始准则速查）

| 准则 | 主要数据表列 |
| --- | --- |
| Ductile Damage | Fracture Strain vs Stress Triaxiality（-p/q）、Strain Rate；可勾 Use lode-dependent data；参数 N |
| FLD Damage | Major/Minor Principal Strain（面内极限主应变）；不能评估弯曲损伤 |
| FLSD Damage | Major/Minor Principal Stress；同样不含弯曲 |
| Johnson-Cook Damage | 失效参数 d1–d5、Melting temperature θmelt、Transition temperature θtransition、Reference strain rate；参数 N |
| Max/Quade、Max/Quads、Maxps/Maxpe | Tolerance；XFEM 时可设裂纹方向（Normal/Parallel to local 1-direction）；**Position** 选 **Centroid / Crack tip / Combined** |
| M-K Damage | Groove Size（槽厚/名义厚）、Angle；Frequency（默认 1，昂贵）、Number of imperfections；severity factors f_eq、f_n、f_t 默认 10，全 0 时仅按平衡/相容方程不收敛判定 |
| MSFLD Damage | Definition 选 **MSFLD**（等效塑性应变 + 主次应变率比 α）或 **FLD**（Abaqus 自动转换）；Omega ω 过滤应变率比突变；参数 N |
| Shear Damage | Fracture Strain vs Shear stress ratio、Strain Rate；参数 k_s 与 N |
| Hosford-Coulomb Damage | 材料参数 a、b、c 与 N |

## 常见误区
- **Drucker-Prager 蠕变用在非 Linear 准则或 Explicit 中**：仅 Linear + Abaqus/Standard 支持。
- **蠕变数据与硬化类型不一致**：Creep 数据必须与 Drucker Prager Hardening 所选类型（Compression/Tension/Shear）一致。
- **M-K Frequency 保持 1**：每个增量步都评估所有槽位，代价高；可适当增大。
- **FLD/FLSD/MSFLD 用于含弯曲变形**：这些准则不能评估弯曲导致的损伤。
- **只定义起始准则不定义 Damage Evolution**：起始后材料不会退化，断裂行为不完整。

## 要点速记
1. 岩土模型先选 Shear criterion，再按准则填对应角度与常数，单位为度。
2. 多孔金属失效准则只用于 Abaqus/Explicit。
3. 损伤准则的 Tolerance 系列：不给值就保留 toggle 让 Abaqus 用 default/infinite。
4. 用 Triaxial Test Data 可让 Abaqus 自动标定 Exponent Form 的 a、b、pt。
5. 所有损伤表都支持 Temp 与 Field n 列扩展。
6. 提取文本中部分公式符号缺失，参数符号以原 HTML 文档为准。

## 关联
- **ch019**：金属塑性硬化、cap/clay/concrete 等前置模型定义。
- **ch021**：Hashin/LaRC05 损伤、Mullins 效应、Damage evolution 与 stabilization。
- **外部概念**：Gurson 多孔塑性理论、Cowper-Symonds 过应力律、XFEM 裂纹扩展。
