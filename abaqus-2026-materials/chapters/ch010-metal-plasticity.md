# Chapter 010: Inelastic Mechanical Properties / Metal Plasticity

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Classical Metal Plasticity、Models for Metals Subjected to Cyclic Loading、Rate-Dependent Yield、Rate-Dependent Plasticity: Creep and Swelling、Annealing or Melting、Hill Anisotropic Yield/Creep、Nonquadratic Yield、Johnson-Cook Plasticity、Dynamic Failure Models、Porous Metal Plasticity、Cast Iron Plasticity、Two-Layer Viscoplasticity、ORNL、Deformation Plasticity

## 核心要点
金属类非弹性模型全谱：Mises/Hill 经典塑性、循环硬化三模型、率相关屈服、蠕变与膨胀、退火/熔化、各向异性屈服（Hill/Barlat）、Johnson-Cook、动态失效、Gurson 多孔塑性、铸铁、双层黏塑性、ORNL 与 Ramberg-Osgood 变形塑性。金属成形、碰撞、循环加载、高温蠕变选材与参数输入时查阅。

## 关键概念
- **经典金属塑性**：Mises（各向同性）或 Hill（各向异性）屈服面+关联流动；perfect plasticity 或 isotropic hardening；屈服与压力无关（高静水拉伸空洞情形用 Gurson）。Hill 适用于约 25–30% 应变以内。
- **循环硬化三模型**：linear kinematic（Ziegler 律，常硬化模量 C）；nonlinear isotropic/kinematic（背应力演化 α̇ₖ=Cₖε̇^pl−γₖαₖε̇^pl+静回复项，可多背应力叠加；等向分量 σ⁰=σ|₀+Q∞(1−e^(−bε̄^pl))）；multilinear kinematic（Besseling 子体积加权，仅 Standard，不能预测 ratcheting）。能建模：Bauschinger 效应、plastic shakedown；ratcheting 与平均应力松弛仅非线性模型（建议多背应力+近线性一支）。
- **率相关屈服**：直接给不同应变率的硬化表；或屈服应力比 R（Cowper-Symonds 过应力幂律、Chaboche 律、表格）；Johnson-Cook 解析率形式。不能与任何蠕变模型同用；动态分析中屈服应力应随率增大。
- **蠕变律五选**：power law（time/strain hardening 两版；低应力）、hyperbolic-sine（高应力指数依赖）、double power、Anand、Darveaux（后三者适合焊料）；均针对 secondary/steady-state 蠕变；复杂律用 `CREEP` 子程序。循环加载蠕变用 ORNL 或 CREEP/UMAT。
- **退火/熔化**：超过 annealing temperature 即置 PEEQ=0（随动/组合硬化还置背应力=0）；温度回落可再硬化；损伤不退火愈合；退火温度以上须给零硬化数据；适用 Mises/Hill/JC。
- **Johnson-Cook**：σ=[A+B(ε̄^pl)ⁿ][1+C ln ε̇*][1−θ̂ᵐ]；A、B、n 在转变温度以下标定，m 在以上；θ≥θ_melt 时材料如流体且硬化记忆清零；JC 失效 ω=Σ(Δε̄^pl/ε̄_f)≥1，ε̄_f 依赖率、压力偏量比 p/q、温度（d₁–d₅）。
- **Gurson 多孔塑性**：屈服条件含空洞体积分数 f（相对密度 r=1−f，适用 r>0.9）；参数 q₁、q₂、q₃（典型 1.0–1.5、1.0、q₁²，全=1 退化为原始 Gurson）；Explicit 可给 f_c/f_F 失效（空洞汇合快速失承载）；弹性只能各向同性线性，不能配多孔弹性；基体硬化只能各向同性。
- **铸铁塑性**：拉压独立硬化表；plastic Poisson's ratio 默认 0.04（常数，可随温度/场变量）。
- **双层黏塑性（Standard）**：弹塑网络与弹黏网络并联；比 f 分配模量；塑性不含率相关；黏网络用除 hyperbolic 外蠕变律。
- **ORNL（Standard）**：按 NEF 9-5T，304/316 不锈钢；初态双线性随动硬化，应变反转或蠕变应变达 0.2% 时屈服面等向扩展到 tenth-cycle 曲线；可选 α-reset 程序。
- **变形塑性（Standard）**：Ramberg-Osgood 全量理论 Eε=(1+ν)S−(1−2ν)pI+(3/2)α(q/σ₀)ⁿ⁻¹S；用于断裂力学全塑解；可指定单元集监控全塑条件 q>(10α)^(1/(n−1)) σ₀ 自动停步。

## 命令与 API
- Hill：参考屈服应力 σ⁰+6 个 yield ratios R₁₁,R₂₂,R₃₃,R₁₂,R₁₃,R₂₃（必须全正）；各向异性蠕变（Standard）用 creep ratios（全=1 即各向同性）；须配局部 orientation；可用 Lankford r 值换算。
- Barlat（Explicit）：Yld2004-18p（18 系数）与 Yld91（6 系数）；指数 a 或→∞退化为 Hosford/Tresca，a=2 或 4 退化 Mises；Tresca/Hosford 各向同性面也在 Explicit。
- 硬化数据：表格 σ_y(ε̄^pl, θ, fᵢ)，首点塑性应变=0；Standard 可用 `UHARD`（可含率相关：返回屈服应力及导数）。
- 动态失效（Explicit）：shear failure（等效塑性应变判据；可选删单元或偏量应力置零+压力保持压缩——后者禁用于 plane stress/shell/membrane/beam/pipe/truss）；tensile failure（静水压力判据，层裂/pressure cutoff，可与 Mises/JC/EOS 组合）；两者准静态问题勿用，应改用渐进损伤（ch014）。
- 塑性功发热：`*INELASTIC HEAT FRACTION`，用于绝热/耦合温度-位移/热电结构分析。

## 常见误区
- **Johnson-Cook 硬化配 Hill 势**：不允许；JC 率形式是 crushable foam 外的唯一选项（foam 不可用）。
- **率相关屈服与蠕变同用**：禁止——蠕变本身已是率相关机制。
- **各向异性蠕变与各向异性塑性同时激活**：Standard 隐式积分忽略耦合，蠕变应变可能显著误差。
- **Gurson 用于 r<0.9 或期望剪切局部化**：模型基于稀释空洞假设，r≤0.9 结果不物理。
- **shear/tensile failure 用于准静态**：仅适合高应变率真动态；准静态用渐进损伤或 Gurson。
- **非线性等向/随动硬化用于 >25–30% 应变**：不推荐。

## 要点速记
1. 单调金属成形选 Mises/Hill 经典塑性；循环加载必选随动类硬化。
2. Ratcheting 预测用非线性多背应力且一支近线性（γ≈0）。
3. 高率冲击用 Johnson-Cook 或率比表格；蠕变只在 Standard。
4. 空洞损伤用 Gurson（q₁q₂q₃+f_c/f_F）；动态层裂用 tensile failure。
5. 焊接/铸造硬化记忆清除用 annealing temperature。
6. 断裂力学 J 积分全塑解用 deformation plasticity + hybrid/减缩积分单元。

## 关联
- **ch009**：非弹性总览与数据约定。
- **ch014**：延性金属渐进损伤（动态失效模型的推荐替代）。
- **ch011**：压力相关塑性（D-P、Mohr-Coulomb 等）。
- **ch008**：PRF（聚合物并联流变）与 Anand/Darveaux 在 PRF 中的用法。
- **外部概念**：Cowper-Symonds、Chaboche、Lankford r 值、NEF 9-5T、Gurson-Tvergaard。
