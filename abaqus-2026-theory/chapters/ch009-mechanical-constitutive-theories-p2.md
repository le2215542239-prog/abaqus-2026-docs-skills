# Chapter 009: Mechanical Constitutive Theories（2/2）

> 来源：Abaqus Theory Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Anisotropic hyperelastic material behavior、Hysteresis、Mullins effect、Permanent set、Viscoelasticity、Finite-strain viscoelasticity、Frequency domain viscoelasticity

## 核心要点
本章覆盖橡胶类材料的高级本构：各向异性超弹性（Fung、纤维增强不变量公式）、Bergström-Boyce 滞后模型、Mullins 效应（Ogden-Roxburgh）、permanent set，以及黏弹性的三种表述（小应变时域、大应变时域、频域稳态振动）。查弹性体/聚合物率相关与损伤软化行为时读本章。

## 关键概念
- **Anisotropic hyperelasticity 两种表述**：
  - **Strain-based**：应变能写成（修正）Green 应变张量分量的函数；假设参考构形中优选材料方向与正交坐标系对齐，变形后才可变非正交。代表：generalized Fung form（Fung et al. 1979 的二维指数形式经 Humphrey 1995 推广到三维；各向异性 21 个独立常数、正交各向异性 9 个；弹性体积比 J^el 由总 J 与热膨胀体积比相除得到）。
  - **Invariant-based**（Spencer 1984 纤维增强连续介质理论）：应变能写成变形张量与各纤维族方向单位向量 A₀ 的不可约不变量集合的函数——含 Ī₁、Ī₂、J 及伪不变量 Ī₄(α)、Ī₅(α)、跨族项（纤维间夹角余弦为几何常数）。初始纤维方向不必正交。代表：Holzapfel-Gasser-Ogden (2000) 动脉壁模型。
  - 用户可通过两套用户子程序（strain-based 与 invariant-based 各一）自定义应变能势。
  - 近不可压缩时同样有刚度阵近奇异/Explicit 稳定步长缩短问题，用 mixed（hybrid）公式。
- **Hysteresis（Bergström-Boyce 1997，仅 Standard）**：力学响应拆成两个并联网络——A 为平衡网络（长时间松弛趋向的状态，标准各向同性超弹性），B 为时间相关网络（分子 reptation 松弛）。F 同时作用于两网络，B 网络内做乘性分解 F = F^e·F^cr。参数：S（B/A 应力比）、m>1（有效蠕变率的有效应力指数）、C∈[−1,0]（蠕变应变指数）、A（量纲常数）、E（正则化未变形附近的蠕变率）。链伸长（chain stretch）按 Arruda-Boyce (1993) 与宏观主伸长关联。数值实现：B 网络用隐式指数积分（Weber-Anand 1990），精确保持非弹性不可压缩；切线刚度阵非对称。适用于多循环大应变率相关行为；不模拟 Mullins 效应。
- **Mullins effect（Ogden-Roxburgh 1999）**：填充橡胶前几次循环的显著软化。增广能量函数 U(λ, η)，损伤变量 η 由历史最大偏应变能驱动演化（材料常数 r、m[能量量纲]、β；erf 反函数参与）。模型预测从任意应变水平出发的卸载-再加载沿同一曲线回到原点；**不能**捕捉卸载后的永久应变；纯体积变形不产生损伤。
- **Permanent set（Standard+Explicit）**：填充弹性体卸载后的永久变形。用等向硬化 Mises 塑性（关联流动）叠加在超弹性基体上；F 乘性分解 F=F^e·F^p；塑性率由 Kirchhoff 应力偏量驱动；求解用 Weber-Anand (1990)、Simo (1992) 标准技术。
- **小应变黏弹性（时域）**：遗传积分（hereditary integral）形式，剪切模量 G 与体积模量 K 为 reduced time 的函数；reduced time 经 shift function A_θ 与温度相关。常用 WLF 方程（C1、C2 曾被视为 Tg 处的"普适"常数，实际因聚合物而异；Abaqus 允许以任意参考温度给常数，并给出与普适常数的换算关系）；其他 shift 形式可用 UTRS 用户子程序。松弛模量用 Prony 级数（指数项和）；Abaqus 假设体积与剪切松弛时间相同（τiK=τiG），但项数可不同。增量积分假设偏应变在 reduced time 上线性变化，递推更新各项黏（蠕变）应变；切线模量只依赖 reduced 步长。reduced time 增量的计算利用 1/A_θ 对温度近似线性。平面应力/单轴等 reduced 应力状态须单独处理（只对总应力态退化，级数各项不退化）。
- **Finite-strain viscoelasticity**：超弹性或 hyperfoam 模型的时域推广。瞬时响应由超弹性公式给出（Kirchhoff 应力拆偏量+静水两部分；F̄=J^{−1/3}F）。大应变遗传积分在参考构形建立后经 push-forward（Simo 1987）映到当前构形。松弛模量同样用 Prony 级数（g∞+Σgi=1，k∞+Σki=1）；hyperfoam 瞬时响应时体积/剪切同时同等松弛。内部应力 τiH、τiD 存储于积分点并向前积分；Jacobian 由 Jaumann corotational 率形式导出；实现中用 Cauchy 应力（与 Kirchhoff 按 J 换算）。
- **Frequency domain viscoelasticity（仅 Standard）**：弹性体稳态振动的小幅黏弹响应。流程：先做静态预载（时间足够长，黏性响应衰减完，按纯弹性算）得预变形状态，再以直接稳态动力过程（direct steady-state dynamics）在预变形基态上做线性扰动分析。适用前提：振动幅值小（运动学与材料响应都可线性化）、预应变与时间效应可分离假设成立（Morman-Nagtegaal 1983）。完全不可压缩材料的压力仅由结构载荷决定，频域公式第二式不适用。

## 常见误区
- **用 hysteresis 模型模拟最初几次循环软化**：那是 Mullins effect，两者互补不重叠（hysteresis 面向多循环稳态率相关）。
- **用 Mullins 模型预测残余变形**：该模型卸载回原点；永久变形用 permanent set（叠加塑性）。
- **strain-based 各向异性超弹性用于初始纤维不正交的材料**：须用 invariant-based。
- **频域黏弹用于大幅振动**：线性扰动假设失效。
- **WLF 常数照搬"普适"值**：C1/C2 因材料而异，应按参考温度标定。

## 要点速记
1. 各向异性超弹性：初始方向正交 → strain-based（Fung）；任意方向/多纤维族 → invariant-based（HGO）。
2. 弹性体率相关多循环 → hysteresis；首次软化 → Mullins；永久变形 → permanent set。
3. 黏弹松弛数据用 Prony 级数输入；温度相关性用 WLF 或 UTRS。
4. 大应变黏弹 = 超弹性/hyperfoam 瞬时响应 + Prony 松弛。
5. 频域黏弹只用于"预载弹性基态 + 小幅稳态振动"。
6. 近不可压缩一律考虑 hybrid/mixed 公式。

## 关联
- **ch008**：各向同性超弹性基础、加性/乘性分解、UMAT/VUMAT。
- **ch003**：直接稳态动力分析（频域黏弹的载体过程）、Explicit 稳定步长与波速。
- **ch006**：hybrid 单元与近不可压缩处理。
- **外部概念**：WLF 时温等效、Prony 级数、Bergström-Boyce 双网络模型、Ogden-Roxburgh 伪弹性。
