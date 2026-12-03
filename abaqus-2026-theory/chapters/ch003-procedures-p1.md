# Chapter 003: Procedures（1/3）

> 来源：Abaqus Theory Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About procedures and basic equations、Nonlinear solution methods、Quasi-Newton solution technique、Direct cyclic algorithm、Eigenvalue buckling prediction、Modified Riks algorithm、Implicit dynamic analysis、Intermittent contact/impact、Subspace dynamics、Equivalent rigid body dynamic motion、Explicit dynamic analysis、Eigenvalue extraction、Variables associated with natural modes、Linear dynamic analysis using modal superposition、Damping options for modal dynamics、Modal dynamic analysis、Response spectrum analysis、Steady-state linear dynamic analysis、Random response analysis、Base motions、Direct steady-state dynamic analysis、Subspace-based steady-state dynamic analysis、Steady-state transport analysis、Mass diffusion analysis、Effective stress principle for porous media

## 核心要点
本章覆盖 Abaqus 分析过程的理论：非线性求解（Newton/BFGS/Riks）、隐式与显式动力积分、特征值提取（Lanczos/子空间迭代）、模态叠加类线性动力（modal dynamic、response spectrum、steady-state、random response）、质量扩散与多孔介质有效应力原理。查"某分析步在数值上怎么求解"时读本章。提取文本中公式符号大量丢失，公式语义以文字陈述。

## 关键概念
- **基本有限元方程**：虚功原理离散化 ⇒ 非线性平衡方程组 F^N(u^M)=0；动力情形加入一致质量矩阵 M 与惯性项。Jacobian（切线刚度）= 材料刚度项 + initial stress matrix（初应力/几何刚度项）+ load stiffness matrix（载荷刚度项，压力/离心力等随位置变化的载荷产生）。
- **Newton 法（Abaqus/Standard 默认）**：每次迭代求解 K·c = −F，收敛判据同时检查力残差与位移修正（默认两者都查）。历史相关变量在增量内按线性插值积分（不能按 Newton 迭代次累加）。自动增量步：静力按最大力残差预判收敛性；隐式动力按 half-increment residual（半步残差，Hibbitt & Karlsson 1979）调步长。
- **Quasi-Newton（BFGS）**：用户须显式选择。用割线条件递推更新 Jacobian 的逆的近似；实现用 kernel 矩阵（即实际 Jacobian），默认每 8 次未收敛迭代重建一次 kernel。适合 Jacobian 对称、良态、迭代间变化小的大问题（如受限屈服的小位移弹塑性、隐式动力小步长）。
- **Direct cyclic algorithm**：直接求周期载荷下的稳定循环响应（低周疲劳）。位移与残差用截断 Fourier 级数表示，Jacobian 恒为弹性刚度矩阵（只分解一次）⇒ modified Newton。Fourier 项数自适应；不含接触/摩擦等界面非线性；周期性条件默认从开始就施加，近 ratcheting 时可延迟施加以减少 drift。
- **Eigenvalue buckling prediction**：在预应力基态上做线性扰动，求使非平凡增量位移存在的载荷因子 λ（屈曲模态）。不区分基态与扰动构形几何。
- **Modified Riks algorithm（弧长法）**：载荷幅值 λ 与位移一起在缩放解空间中沿弧长推进；方向由与前增量解的点积定号；平衡搜索在与切线正交的平面内进行，Abaqus 实现每次迭代后更新为与最新切线正交（对塑性问题重要）。路径总长由用户载荷给定，增量数由时间增量数据+自动增量控制。
- **Implicit dynamic（HHT 算子）**：Abaqus/Standard 用 Hilber-Hughes-Taylor 算子（Newmark 的推广，α 参数控制数值阻尼：α=0 退化为梯形规则；α=−1/3 提供显著阻尼，自动步长时推荐 α≈−0.05 以滤除步长变化引入的高频噪声；数值耗散通常 <1% 总能量）。也可用 backward Euler。转动积分在随体轴系中进行以保转动惯量精度。一阶单元用 lumped mass（行和到对角），其余用 consistent mass。经验法则：Δt ≤ T/10（T 为关注模态周期）。
- **Intermittent contact/impact**：硬接触冲击按"fully plastic impact"假设——冲击瞬间两面在冲击方向瞬时同速；用冲量方程（impulse equations）跨冲击时刻传播解，Lagrange 乘子 H 即界面压力冲量；乘子变负（拉力）即分离。冲击实际时刻由线性插值估计并重解增量。软接触把冲击当弹性事件、不解冲量方程，真实冲击工况不推荐（chattering）。
- **Subspace dynamics**：把运动方程投影到少量特征模态（全局 Ritz 基），用显式中心差分积分；投影质量阵对角，稳定极限由所用模态的最高频率决定；固定步长 = min(用户值, 80%×稳定步长)。不可用于接触问题。
- **Explicit dynamic（Abaqus/Explicit）**：中心差分，条件稳定；稳定步长由最高单元膨胀模态频率决定（Δt ≈ L_e/c_d，特征单元长度/膨胀波速）；引入阻尼反而降低稳定步长。波速由当前有效 hypoelastic 模量（等效 Lamé 常数）推算；应变增量过小时回退到初始模量。全自动步长：先用逐单元估计，之后切换到全局频率估计器（含流体单元、JWL EOS、无限元、材料阻尼、dashpot、厚壳厚梁、温度相关非各向同性弹性时不用全局估计器）。
- **Equivalent rigid body motion**：按等效平动/角动量定义部件质心位置、等效刚体平动速度与角速度、等效转动（平均 Euler 转角）；转动自由度本身不进入计算——全由 rotary inertia 单元组成的部件会算出零转动的病态结果。
- **Eigenvalue extraction**：对称系统提供 subspace iteration（Bathe-Wilson 起始向量：对角质量向量+最大质量项处单位向量；默认子空间维数 m=min(2p, p+8)，p 为请求模态数）与 Lanczos（shifted block Lanczos，Grimes/Lewis/Simon 1994；每 run 一个 shift，谱变换加速收敛；Sturm sequence check 检测遗漏模态；sentinel/trust interval 策略更新 shift）。归一化可选最大分量为 1 或广义质量为 1。
- **模态变量**：participation factor Γαi（模态 α 在方向 i 的参与度）；effective mass m_eff=(Γαi)²mα——某方向全部模态有效质量之和≈模型总质量，显著偏小说明遗漏了重要模态；composite modal damping 由材料阻尼分数按质量矩阵加权组装。
- **Modal damping 选项**：critical damping fraction（1%–10% 典型，纯数学概念，不可推广到非线性）、structural damping（与模态幅值成正比，进入刚度虚部）、Rayleigh damping（α、β 两系数，可精确折算为模态阻尼）。
- **Response spectrum analysis**：线性峰值响应估计（抗震设计）。谱由单自由度系统积分生成，按频率/阻尼对数插值；最多 3 个正交方向谱。模态组合方法：绝对值和（最保守）、SRSS（频率分离好时合理）、NRL（最大模态绝对值+其余 SRSS）、Ten Percent、CQC（Der Kiureghian）、Grouping、Double Sum（后四者满足 US NRC Regulatory Guide 1.92）。非线性显著时不适用。
- **Steady-state dynamics 三法**：modal（基于无阻尼特征模态，频响扫频，测点在固有频率附近偏聚集）、direct（直接解复数方程组，基态可含材料/几何/接触非线性，支持声学、压电、频域黏弹，输出幅值与相位）、subspace（投影到无阻尼模态子空间，可含频率相关阻尼/刚度，投影阵不再对角）。
- **Random response**：非确定性平稳、遍历激励用 CSD（cross-spectral density）矩阵描述；输出响应量的 PSD 及 RMS。均值恒为零（绕静平衡位形的动力响应）；white noise 自相关为 δ 函数。
- **Base motions**：总响应 = 相对响应 + 基座运动；基座加速度转为惯性载荷 −M·T·ü；主基座自由度须同受同一刚体运动。相对量输出 U/V/A，总量输出 TU/TV/TA。
- **Steady-state transport**：稳态滚动（轮胎类）。运动学用随地面运动的移动坐标架：刚体滚动用 Eulerian（空间）描述、变形用 Lagrangian（材料）描述，把移动接触场问题转成纯空间依赖问题。
- **Mass diffusion**：扩展 Fick 定律，允许溶解度非均匀。基本变量为 normalized concentration ϕ=c/s（活度），跨材料界面连续（界面处 Sievert's law 成立）；通量由化学势梯度驱动，含 Soret 效应因子 κs（温度梯度驱动）与压力应力因子 κp。瞬态用 backward Euler（改进 Crank-Nicholson）。D、κs 或 κp 依赖浓度时 Jacobian 非对称。
- **Effective stress principle（多孔介质）**：总应力 = 有效应力 + 孔隙流体压力项；有效应力 σ̄ = σ + χ·u_w 形式（提取文本符号缺失）；χ 依赖饱和度与表面张力，全饱和时 =1，非饱和时 Abaqus 直接取 χ=饱和度；非润湿流体（气）压力假设为常值且可忽略。

## 命令与 API
本章为数值算法理论，无 keyword 语法。相关过程对应 Analysis User's Guide 中的 step 定义（*STATIC、*DYNAMIC、*BUCKLE、*FREQUENCY、*STEADY STATE DYNAMICS、*RESPONSE SPECTRUM、*RANDOM RESPONSE、*DIRECT CYCLIC、*MASS DIFFUSION 等）。

## 常见误区
- **在非线性/接触问题中用 modal superposition**：叠加与正交性仅对纯线性系统成立；subspace 动力法也只适合不显著改变模态形状的 mild 非线性，且不能用于接触。
- **用 response spectrum 处理强非线性激励**：谱法只给线性峰值估计，强非线性须用 time history + dynamic 步。
- **BFGS 当默认求解器**：默认是 full Newton；BFGS 须显式启用且仅对 Jacobian 对称良性问题划算。
- **Direct cyclic 含接触**：其 Jacobian 恒为弹性刚度，界面非线性不计入，会出收敛困难。
- **冲击工况用软接触**：软接触不耗动能，真实高速冲击下产生 chattering、小步长与收敛问题。

## 要点速记
1. 默认 Newton；只有对称良态大问题才考虑 BFGS（显式启用）。
2. 收敛看两条：力残差与位移修正同时小。
3. 隐式动力步长经验上限 Δt≈T/10；自动步长基于 half-increment residual。
4. 有效质量求和检验模态截断是否足够。
5. Explicit 稳定步长由最小单元 L_e/c_d 决定；加阻尼反而缩短稳定步长。
6. 谱分析的模态组合方法按频率间距选：分离好→SRSS，密集→CQC/Ten Percent。
7. 多孔介质有效应力中的 χ 在无试验数据时取饱和度。

## 关联
- **ch004**：Procedures（2/3）——多孔介质离散平衡、耦合扩散、声学/压电/热-电耦合、传热、子结构/子模型、断裂力学、应力线性化。
- **ch005**：Procedures（3/3）——频率分析的 DSA 与有限差分步长选择。
- **ch002**：虚功原理、应力率、能量平衡是本章所有方程的基础。
- **外部概念**：Hilber-Hughes-Taylor α 法、BFGS 割线更新、Lanczos/Sturm 序列、随机振动 PSD/CSD 理论（Clough & Penzien）。
