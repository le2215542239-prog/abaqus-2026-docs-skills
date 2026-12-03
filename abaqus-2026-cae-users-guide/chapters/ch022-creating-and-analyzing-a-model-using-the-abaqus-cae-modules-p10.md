# Chapter 022: Creating and analyzing a model using the Abaqus/CAE modules（10/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：内部生热、inelastic/joule heat fraction、latent heat、比热、gasket/cohesive 热传导与热辐射、电导率、介电、压电、磁导率、声学介质、质量扩散（diffusivity/Soret/压力驱动/溶解度）、凝胶膨胀、湿膨胀、渗透率、孔隙流体膨胀、多孔体积模量、sorption

## 核心要点
本章覆盖 Property 模块 Edit Material 对话框中 **Thermal**、**Electrical/Magnetic**、**Other→Mass Diffusion / Pore Fluid / Acoustic Medium** 菜单下的材料属性。查本章的场景：热分析、热电/压电/电磁耦合、声学、渗流与孔隙介质分析的材料定义。

## 关键概念
- **Inelastic heat fraction**：非弹性耗能转热的比例（绝热或全耦合热-应力分析中的体积热源项）；**Joule heat fraction**：电能耗散转热的比例（热电耦合）。
- **Latent heat**：相变潜热；相变发生在已知温度区间时直接给 solidus/liquidus 温度，否则用用户子程序（HETVAL 可定义内部生热；VHETVAL 用于耦合温度-位移）。
- **Gap conductance / Gap radiation**：gasket/cohesive 单元厚度方向的热传导（可压力相关）与辐射（Effective View Factor vs Gap Clearance，加 Secondary/Main Surface Emissivity）。
- **方向性 Type**：电导率、介电常数、磁导率、扩散率、渗透率均支持 Isotropic / Orthotropic / Anisotropic（1/3/6 个分量）。
- **Soret effect**：温度驱动质量扩散因子，仅 general 扩散律可指定（Fick 律自动计算）。
- **Sorption**：吸湿/脱湿（Absorption/Exsorption 两个 tab），Law 选 **Log**（A>0、B>0、s0、s1）或 **Tabular**（Pore Pressure vs Saturation）；可加 **Include scanning** 扫描线。

## 命令与 API（界面操作路径）

| 行为 | 路径与要点 |
| --- | --- |
| 内部生热 | 菜单栏选 Heat Generation；配合子程序 HETVAL / VHETVAL |
| Inelastic/Joule heat fraction | Thermal 菜单选对应项；填比例系数 |
| Latent heat | Thermal→Latent Heat；填 Latent Heat、Solidus/Liquidus 温度 |
| Specific heat | Thermal→Specific Heat；选 Type；填 Specific Heat（JM⁻¹K⁻¹） |
| Gap conductance | Thermal→Gap Conductance；勾 Use pressure-dependent data；填 Gap Conductance k 与 Gap Clearance / Gap Pressure / Closure |
| Gap radiation | Thermal→Gap Radiation；填两个面发射率 + Effective View Factor vs Gap Clearance 表 |
| Electrical conductivity | Electrical/Magnetic→Electrical Conductivity；Type 选方向性；可勾 **Use frequency-dependent data**（加 Frequency 列）；分量 s11(E)…s33(E) |
| Dielectric | Electrical/Magnetic→Dielectric；填 Dielectric constant 或 D11…D33 |
| Piezoelectric | Electrical/Magnetic→Piezoelectric；直接填压电应力/应变系数矩阵 |
| Magnetic permeability | Electrical/Magnetic→Magnetic Permeability；勾 **Specify using nonlinear B-H curve** 用 B/H 列（注意：**非线性不支持频率相关**）；线性填 mu11(E) 等；time-harmonic eddy current 分析必须定义 |
| Acoustic medium | Other→Acoustic Medium；**Bulk Modulus** tab 填体积模量；**Volumetric Drag** tab 勾 Include volumetric drag 填阻力系数（频率相关仅 Standard 频域有效） |
| Diffusivity | Other→Mass Diffusion→Diffusivity；Type 方向性 + Law（General / Fick）；填 D 或 D11…D33 vs Concentration；General 时 Suboptions 可加 **Soret Effect**、**Pressure Effect**（kappa_p） |
| Solubility | Other→Mass Diffusion→Solubility；填 Solubility |
| Swelling gel | Other→Pore Fluid→Gel；填 r_a(dry)、r_a(f)、k_a、tau_1 |
| Moisture swelling | Other→Pore Fluid→Moisture Swelling；填 Strain vs Saturation（0≤s≤1）；Suboptions→**Ratios** 定义各向异性 |
| Permeability | Other→Pore Fluid→Permeability；填 Specific weight of wetting liquid + k（或 k11…）vs Void Ratio；Suboptions→**Saturation Dependence**（k_s vs Saturation）、**Velocity Dependence**（Forchheimer 律速度系数 vs 孔隙比） |
| Pore fluid expansion | Other→Pore Fluid→Thermal Expansion；Reference temperature + Expansion Coeff |
| Porous bulk moduli | Other→Pore Fluid→Porous Bulk Moduli；填 Bulk mod of grains / fluids |
| Sorption | Other→Pore Fluid→Sorption；Absorption tab 选 Law；Exsorption tab 勾 **Include exsorption**；扫描线斜率默认取最大斜率 1.05 倍 |

## 常见误区
- **非线性 B-H 曲线 + 频率相关**：二者互斥，频率相关仅线性磁导率可用。
- **Soret 因子配 Fick 律**：Fick 律自动算 Soret 因子，仅 general 扩散可手动指定。
- **饱和度越界**：Saturation 必须在 0–1 之间；sorption 的 s1 不能等于 s0（默认 0.01 加一个极小正数）。
- **漏填 Specific weight of wetting liquid**：渗透率定义中该项必填。
- **声学 volumetric drag 期望在时域生效**：频率相关只在 Abaqus/Standard 频域过程中激活。

## 要点速记
1. 方向性属性统一规律：Iso 1 个值、Ortho 3 个、Aniso 6 个分量，Type 下拉切换。
2. 温度/频率/场变量依赖都用对话框 toggle 加列，不要手工拼列。
3. 热电耦合三件事：电导率 + joule heat fraction +（必要时）介电/压电。
4. 渗流分析材料 = 渗透率 + 孔隙流体膨胀 + 多孔体积模量 + sorption，按 Pore Fluid 菜单逐项补齐。
5. 相变温度区间未知时改用用户子程序表达潜热效应。
6. 提取文本中部分单位符号缺失，以原 HTML 文档为准。

## 关联
- **ch021**：EOS、超弹性等机械行为材料。
- **ch023**：gasket 厚度方向行为与各类截面（section）定义。
- **外部概念**：HETVAL/VHETVAL 子程序、Forchheimer 定律、Soret 效应。
