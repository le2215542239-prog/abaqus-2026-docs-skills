# Chapter 008: Mechanical Constitutive Theories（1/2）

> 来源：Abaqus Theory Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About mechanical constitutive models、About plasticity models、Integration of plasticity models、Metal plasticity、Isotropic elasto-plasticity、Stress potentials (Mises/Hill)、Rate-dependent plasticity (creep)、Cyclic loading models、Porous metal plasticity、Cast iron plasticity、ORNL theory、Deformation plasticity、Plastic heat generation、Porous elasticity、Granular/polymer models、Critical state (Cam-clay)、Drucker-Prager/Cap、Mohr-Coulomb、Crushable foams、Concrete (smeared crack)、Concrete damaged plasticity、Brittle cracking model、Jointed materials、Hyperelasticity、Fitting hyperelastic constants

## 核心要点
本章覆盖 Abaqus 力学本构库的理论与数值积分：弹塑性框架（应变率加性分解、backward Euler 积分、Newton 局部迭代）、金属塑性（Mises/Hill、硬化、率相关、蠕变）、多孔金属（Gurson）、地质材料（Drucker-Prager/Cap、Mohr-Coulomb、Cam-clay）、可压碎泡沫、混凝土三模型与超弹性。公式符号在提取文本中部分丢失，关键公式保留原文。

## 关键概念
- **总框架**：本构实现 = 在积分点上对状态做时间积分（local，无梯度效应）；Abaqus/Standard 隐式求解还须提供材料刚度阵（consistent tangent）。塑性（弹性不受非弹性变形影响）与损伤（弹性刚度退化）相区分。用户可用 UMAT（Standard）/VUMAT（Explicit）写自定义模型。
- **加性应变率分解**：ε̇ = ε̇el + ε̇pl，以 rate of deformation 为应变率度量；仅在弹性应变远小于 1 时是乘性分解 F = F^el·F^pl 的一致近似（Rice 论证）。聚合物等大弹性应变材料不适用。
- **塑性模型数值积分**：流动规则与硬化律用 backward Euler（无条件稳定）；应变增量用中心差分，增量初状态量按 Hughes-Winget 算法旋转以计刚体转动；增量末端代数问题用 Newton 求解（单屈服面率无关情形推导了完整迭代式）；Mises+线弹性情形可精确或单变量求解。
- **金属塑性选项**：率无关（关联流动，低温低应变率）或率相关。率相关引入方式：overstress power law（σ = σ₀(1+(ε̇^pl/D)^p) 形式）、屈服应力比 R(ε̇^pl) 表格、直接给不同应变率的硬化曲线、UHARD 子程序。蠕变用内置简单律或 CREEP 子程序；循环载荷的 Bauschinger 效应用硬化模型或 ORNL 选项（304/316 不锈钢核应用设计评估模型）。
- **硬化模型**：isotropic hardening（屈服面扩大，适合大塑性应变且方向不反复反转的问题）；kinematic hardening（屈服面平移，模拟 Bauschinger 效应）；三种随动模型——linear kinematic（低周疲劳评估，须按预估应变水平线性化数据；Mises 或 Hill 面）、nonlinear isotropic/kinematic（可模拟 ratcheting、平均应力松弛、循环硬化，可叠加多个背应力；仅 Mises）、multilinear kinematic（仅 Standard；分段线性，易标定，不能预测 ratcheting）。
- **应力势**：Mises（各向同性，π 平面圆）与 Hill（各向异性扩展）；两者只依赖偏应力 ⇒ 塑性不可压缩 ⇒ 塑性主导问题（极限载荷/成形）须用减缩积分、选择减缩或 hybrid 单元（plane stress 除外）。
- **Isotropic elasto-plasticity**：弹性拆成体积（K）+偏量（G）两部分；率相关用 backward Euler 积分后可数值反演出 q。
- **率相关塑性积分策略**：小蠕变量可用显式 forward Euler（Cormeau 稳定限公式监控）；高应变率、几何非线性或与率无关塑性同时激活时一律用隐式 backward Euler；初值由问题在偏应力方向上的投影得到。
- **Porous metal plasticity（Gurson）**：屈服条件 ϕ=(q/σy)²+2q₁f·cosh(−3q₂p/2σy)−(1+q₃f²)=0；q₁,q₂,q₃=q₁² 为 Tvergaard 常数（全取 1 还原 Gurson 原始式）；f=0 退化为 Mises，f=1 无承载力。流动非偏量（压力相关）。f 演化 = 已有空洞长大（质量守恒 ḟgr=(1−f)ε̇^pl:I）+ 塑性应变控制的形核（Chu-Needleman 正态分布，均值 εN、标准差 sN、份额 fN；静水受压时不形核）。积分用 Aravas (1987) backward Euler 方案。
- **Cast iron**：复合屈服面——拉伸 Rankine 立方（最大主应力），压缩 Mises 圆柱；拉压屈服强度差 ≥3 倍；拉伸有非弹性体积变化、压缩几乎没有；拉伸须非关联流动。引入第三不变量组成的无量纲量描述偏平面形状。
- **Deformation plasticity**：Ramberg-Osgood 关系 Eε=σ+α(|σ|/σ₀)^{n−1}σ；多轴推广 Eε=(1+ν)S−(1−2ν)pI+(3/2)α(q/σ₀)^{n−1}S。无卸载准则（本质是非线性弹性），只适合连续单调加载的全塑性断裂力学分析（J 积分）；塑性部分不可压缩，建议减缩积分/hybrid 单元。
- **塑性生热**：非弹性功转热的比率用于耦合温度-位移分析（inelastic heat fraction）。
- **Porous elasticity（对数多孔弹性）**：孔隙比 e 的变化与 ln p 线性相关（κ 为材料参数）；可有零或非零拉伸强度；体积关系可积分解析出 p；偏量弹性可选常数 G 或常数 ν（后者刚度随压力增大）。
- **Granular/polymer（扩展 Drucker-Prager 族）**：三种屈服面——linear（Standard/Explicit，偏平面非圆形、偏平面内关联、独立膨胀/摩擦角，近似 Mohr-Coulomb 的抹平面，对局部化研究有限制）、hyperbolic 与 exponent（仅 Standard，偏平面 Mises 圆，子午面双曲流动势 ⇒ 一般非关联）。等向硬化/理想塑性，可含率相关与蠕变；面向单调加载。
- **Critical state（modified Cam-clay，仅 Standard）**：有效应力框架（饱和土+Darcy 流）。临界状态面 = 主有效应力空间中的锥；p–q 面内为斜率 M 的直线。屈服面在子午面由两段椭圆弧构成，关联流动；硬化/软化只依赖体积塑性应变：压缩时屈服面长大、膨胀时缩小。弹性用线弹性或多孔弹性。
- **Drucker-Prager/Cap**：屈服面 = 剪切破坏面 + cap（与压力轴相交）+ 过渡区；cap 提供静水压缩下的塑性压实硬化并控制剪胀；cap 区关联流动、其余非关联；可含蠕变（剪切与静水两种机制，定义蠕变后弹性必须为线性）。
- **Crushable foams**：两种模型——volumetric hardening（拉压不对称，受压硬化、受拉/纯剪理想塑性）与 isotropic hardening（Deshpande-Fleck 2000，拉压对称，屈服面由含体积与偏量贡献的等效塑性应变驱动）。屈服面与流动势都是 p–q 平面椭圆（流动势中心在原点 ⇒ 非关联）；率敏感用分段线性或 overstress power law。
- **混凝土三模型**：
  - **smeared crack 模型**（仅 Standard）：Coulomb 型 crack detection 面（p–q 不变量）；开裂引入各向异性；适合单调加载、低围压（<4–5 倍单轴抗压）；配 rebar 单元模拟钢筋，bond slip 只能靠 tension stiffening 近似。
  - **Concrete damaged plasticity（CDP，Standard+Explicit）**：Lubliner et al. (1989)/Lee-Fenves (1998)。标量损伤弹性 σ=(1−d)·D₀:ε̃^el，有效应力框架；两个硬化变量（拉/压等效塑性应变）独立刻画拉压损伤、控制屈服面演化与刚度退化；循环载荷下刚度恢复；非关联流动（Drucker-Prager 型双曲流动势）；适合循环/动力与准脆性材料（岩、砂浆、陶瓷）；不适用于高静水围压。
  - **brittle cracking 模型**（仅 Explicit）：只模拟脆性受拉开裂（压缩假定为线弹性）；smeared crack 不追踪单条宏观裂缝；用 Hillerborg 特征长度（characteristic length）处理软化导致的网格敏感性。
- **Jointed material（仅 Standard）**：高密度平行节理抹成连续滑移系；每系可张开（pa≤0）或摩擦滑移；张开节理在法向无弹性刚度（产生各向异性弹性）；闭合按应变判据监控；另有 Drucker-Prager 体材料破坏机制；泊松比须 <0.5。
- **Hyperelasticity**：应变能势 U(Ī₁, Ī₂, J)；Cauchy 应力由势的变分定义；近不可压缩时用 mixed 公式——以独立变量 J̄ 替代 J、Lagrange 乘子 p̂ 施加约束，Lagrange 乘子场无需跨单元连续；纯位移公式在近不可压缩时刚度近奇异、Explicit 中膨胀波速增大缩短稳定步长、积分点压力振荡。常数拟合由试验数据（fithyperconst 页）支持。

## 常见误区
- **率无关模型用于高应变率事件**：应用率相关选项（overstress law 或表格）。
- **加性分解用于大弹性应变材料（聚合物）**：不一致；须用超弹性+专门模型。
- **塑性主导问题用全积分一阶单元**：塑性不可压缩导致体积锁死；用减缩积分或 hybrid。
- **linear kinematic hardening 直接套实测曲线**：它假设塑性段常斜率，须先按预估应变水平线性化。
- **deformation plasticity 用于有卸载的问题**：无卸载准则，卸载响应错误。
- **CDP 用于高围压压实**：超出模型范围（低围压开裂/压碎机制）。
- **jointed material 设 ν≥0.5**：模型不允许弹性不可压缩。

## 要点速记
1. 所有塑性模型共享：加性分解 + backward Euler + Hughes-Winget 旋转。
2. 选模型先问三件事：率相关与否、屈服面形状（Mises/Hill/压力相关）、硬化类型（等向/随动/组合）。
3. 循环载荷用 nonlinear isotropic/kinematic 并可叠加多背应力。
4. 空洞金属用 Gurson（Tvergaard 系数），受压硬化、受拉软化+形核。
5. 土壤：粘土用 Cam-clay，岩土/混凝土骨料用 Drucker-Prager/Cap 或 Mohr-Coulomb。
6. 混凝土：Standard 静力用 smeared crack 或 CDP，Explicit 动力/循环用 CDP 或 brittle cracking。
7. 橡胶类用 hyperelastic + mixed（hybrid）单元处理近不可压缩。

## 关联
- **ch009**：各向异性超弹性、滞后、Mullins 效应、永久变形、黏弹性（时域/频域）。
- **ch002**：应变率分解的成立条件、Kirchhoff 应力与客观率。
- **ch006**：hybrid/减缩积分单元与不可压缩塑性的配套。
- **外部概念**：Gurson-Tvergaard 微孔洞模型、Cam-clay 临界状态土力学、连续损伤力学（Lubliner/Lee-Fenves）、Ramberg-Osgood。
