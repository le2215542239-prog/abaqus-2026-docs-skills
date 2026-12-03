# Chapter 018: Creating and analyzing a model using the Abaqus/CAE modules（6/42）—— anisotropic hyperelastic、hyperfoam、低密度泡沫、hypo/porous elastic、viscoelastic 与经典金属塑性

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：anisotropic hyperelastic；hyperfoam 直接参数与试验数据（uniaxial/biaxial/planar/simple shear/volumetric）；low-density foam 属性与拉压试验数据；hypoelastic；porous elastic；viscoelasticity 时域/频域/TRS/剪切/体积/combined 试验数据；classical metal plasticity 硬化选项与 isotropic/kinematic/Johnson-Cook 任务页

## 核心要点
本章继续 Property module 材料行为任务页：泡沫类与各向异性超弹性、粘弹性（时域/频域）、以及经典金属塑性的硬化模型输入；写这几类材料时逐字段对照。

## Anisotropic hyperelastic（Mechanical→Elasticity→Hyperelastic，type=Anisotropic）
- Strain energy potential：Fung-Anisotropic（21 个独立分量，FL⁻²，+D，F⁻¹L²）、Fung-Orthotropic（9 个分量+D）、Holzapfel（Holzapfel-Gasser-Ogden：C₁₀、D、k₁、k₂、纤维分散参数 κ，0≤κ≤1/3；Number of local directions 设纤维方向数，默认/最小 1）、User（用户子程序：选 strain-based 或 invariant-based 形式、可压/不可压、Number of property values）。
- 局部方向正交并与所指派材料方向对齐——**最佳实践：用 discrete orientation 指派材料方向**；三种内置形式均可 Use temperature-dependent coefficients 与场变量；viscoelastic 材料须设 Moduli 时间尺度。

## Hyperfoam（Mechanical→Elasticity→Hyperfoam）
- **直接参数**：Strain energy potential order N；Data 表逐行填 μᵢ、αᵢ、νᵢ（i=1..N）；可温度相关；viscoelastic 材料须设 Moduli time scale。
- **试验数据**：勾 Use test data（须配 Test Data 子选项）；Poisson 效应二选一：Use constant Poisson's ratio（常数）或由 volumetric 试验数据/其他数据的 lateral strain 确定。Test Data 编辑器数据列：
  - Uniaxial/Biaxial/Planar Test Data：Nominal Stress、Nominal Strain、Lateral Nominal Strain（已给常数泊松比则不需要）。
  - Simple Shear Test Data：Nominal shear stress、Nominal shear strain、Nominal transverse stress（可选但强烈建议，精度更好）。
  - Volumetric Test Data：Pressure p、Volume Ratio J。

## Low-density foam（Mechanical→Elasticity→Low Density Foam，Explicit）
- Strain rate measure：Volumetric（默认，保体积变形下不产生率敏感）或 Principal（沿主方向）;Extrapolate stress-strain curve beyond maximum strain rate（按斜率外推）；Maximum allowable principal tensile stress（拉伸截止）+ Remove elements exceeding maximum（到达即删单元=简单断裂建模）；Relaxation coefficients mu0、mu1、alpha（默认或自定义）。
- 试验数据（Test Data→Uniaxial Tension/Compression Test Data）：Nominal Stress 与 Nominal Strain 均取绝对值；Nominal Strain Rate 正值=加载、负值=卸载；可温度/场变量相关。

## Hypoelastic 与 Porous elastic
- **Hypoelastic**（Mechanical→Elasticity→Hypoelastic）：选择参数给定方式后在 Data 表输入（选项细节在提取文本中缺失）。
- **Porous elastic**（Mechanical→Elasticity→Porous Elastic）：Shear 选 G（常剪切模量，不受压实影响）或 Poisson（由体积模量+泊松比算瞬时剪切模量，压实后剪切刚度增大）；数据列：Log Bulk Modulus κ（无量纲）、G 或 Poisson's ratio、Tensile Limit（弹性拉伸极限，非负）、Temp、Field n。

## Viscoelasticity（Mechanical→Elasticity→Viscoelastic）
### 时域（Domain=Time）
Time 选项：Prony（直接输入各项 g_i、k_i、tau_i——剪切/体积松弛模量比与松弛时间）；Creep test data / Relaxation test data（由试验数据拟合 Prony 参数，须配 Shear/Volumetric Test Data）；Frequency data（由频率循环试验数据拟合：Omega g*/k* real+imag、Frequency cycles/time）。试验数据拟合可设 Maximum number of terms in the Prony series（从 1 到 NMAX 最小二乘拟合，取满足容差的最小 N）与 Allowable average root-mean-square error。
### 频域（Domain=Frequency，稳态谐振小振幅）
Frequency 选项：Formula（幂律：g1*real/imag、a、k1*real/imag、b——不可压时 k/b 忽略）；Tabular（ωg*、ωk* 实虚部表；Type=Isotropic 连续体或 Traction 垫片厚度方向；Preload=Uniaxial/Volumetric/两者/None——垫片不可用；数据列含 Loss/Storage Modulus、Uniaxial Strain、Volume Ratio、Normalized Loss/Shear Modulus）；Prony（由时域 Prony 级数转换）；Creep/Relaxation test data（同前，可设项数与 RMS 容差）。
### 试验数据编辑器（时域/频域共用）
- Shear Test Data：Long-term normalized shear compliance（creep，j̄s）或 modulus（relaxation，ḡR）+ 数据列 js 或 gR、Time。
- Volumetric Test Data：Long-term normalized volumetric compliance/modulus + 数据列 jK 或 kR、Time。
- Combined Test Data：两个长期归一化量（shear+volumetric）+ 数据列 js/gR、jK/kR、Time。
- **TRS**（Suboption）：Shift function 选 WLF 时输入 Theta 0（参考温度 θ₀）、C1、C2。

## Classical metal plasticity（Mechanical→Plasticity→Plastic）
Hardening 选项总览：Isotropic（屈服面各向同性胀缩）、Kinematic（线性随动硬化，循环加载）、Johnson-Cook（Explicit；屈服应力=等效塑性应变、应变率、温度的解析函数）、User（UHARD 子程序）、Combined（非线性等向/随动混合硬化）。
- **Isotropic**：Use strain-rate-dependent data（加 Rate 列；用屈服应力比的率相关须另选 Rate Dependent 子选项）；可温度/场变量；数据列 Yield Stress、Plastic Strain、Rate、Temp、Field n。
- **Kinematic**：数据列 Yield Stress、Plastic Strain、Temp。
- **Johnson-Cook**：A、B、n、m（转变温度及以下测得）、Melting Temp θᵐᵉˡᵗ（超过则材料如流体）、Transition Temp θᵗʳᵃⁿˢⁱᵗⁱᵒⁿ（及以下无温度相关）。

## 常见误区
- **hyperfoam 同时给常数泊松比又填 lateral strain**：二选一，给了常数泊松比后横向应变列多余。
- **simple shear 不填 transverse stress**：可选但强烈建议填，响应更准。
- **时域粘弹忘给长期归一化量**：Shear/Volumetric/Combined 试验数据都需要 long-term 值。
- **垫片行为选 Uniaxial/Volumetric preload**：Traction 类型不支持 preload。
- **J-C 模型用于 Standard**：Johnson-Cook 硬化是 Explicit 的等向硬化。

## 要点速记
1. 各向异性超弹性先用 discrete orientation 定材料方向，再建材料。
2. 泡沫率相关数据：应变率正=加载、负=卸载。
3. 粘弹拟合设 Prony 最大项数+RMS 容差，让 Abaqus 自动选最少项。
4. 循环加载金属选 Kinematic 或 Combined，单调加载选 Isotropic。
5. 列看不见就拉宽对话框再填数据。

## 关联
- **ch017**：isotropic hyperelastic 与材料编辑器通用操作。
- **ch016**：材料定义总流程与 Evaluate。
- **外部概念**：Prony 级数、WLF shift function、UHARD/UHYPER 用户子程序、gasket 单元。
