# Chapter 010: Linear Dynamics

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Natural frequencies and mode shapes、Modal superposition、Damping、Element selection、Mesh design for dynamics、Modifications to the model（cargo crane 冲击载荷）、Results、Plotting mode shapes、Animation of results、Determining the peak pull-out force、Effect of the number of modes、Effect of damping、Comparison with direct time integration、Linear modal dynamics、Nonlinear dynamics、Related examples、Suggested reading、Summary

## 核心要点
本章讲线性动力学全套：固有频率/振型提取、模态叠加法、三种阻尼定义、线性动力过程（瞬态/稳态/响应谱/随机），并用 cargo crane 吊载突然坠落算例演示频率提取 + 瞬态模态动力学的完整工作流与结果验证。做振动分析或评估模态数量/阻尼设置时查阅。

## 关键概念
- **固有频率与振型**：无阻尼自由振动导出特征值问题（K−λM）φ=0，λ=ω²；第 j 阶特征值平方根即固有频率，特征向量即振型。Abaqus/Standard 的 frequency extraction 过程只需指定模态数或最高频率。激励频率接近固有频率会共振。
- **Modal superposition**：位移 = Σ（振型 × 广义坐标），模态方程解耦——10,000 dof 模型若 100 阶模态即可表征，每增量只解 100 个方程。仅适用于小位移、线弹性、无接触的线性问题。
- **线性动力过程**（均基于模态叠加）：
  - **Transient modal dynamics**：瞬态载荷的时程响应；
  - **Steady-state dynamics**：谐激励幅值/相位随频率（发动机悬置、旋转机械）；
  - **Response spectrum**：base motion（如地震）下峰值响应估计，设计用；
  - **Random response**：功率谱密度表达的随机激励响应（湍流、喷气噪声）。
- **Damping（Standard 模态瞬态）**：
  - **Direct modal damping**：直接给每阶模态临界阻尼比 ξ，典型 1%–10%；
  - **Rayleigh damping**：C=αM+βK，α、β 用户定义，与 ξ 有换算关系；超过约 10% 临界阻尼不再可靠；
  - **Composite damping**：按材料给阻尼比再组合。模态基于无阻尼结构，故只适用于轻阻尼结构。
- **单元选择**：冲击/爆炸用一阶单元——lumped mass formulation 比二阶单元的 consistent mass 更适合应力波。其余规则同静力。
- **动力学网格设计**：网格必须能表达被激发的振型——静力够用的粗网格对高阶模态（如板第 6 阶）太粗。
- **非线性动力学**：模态法不可用；Standard 用隐式 direct integration（每时刻组集 M、C、K 并求解，昂贵，适合塑性/粘阻尼耗能快的突发问题）；Explicit 适合应力波重要、历时短（典型 <1 s）及接触/失效等不连续非线性。

## Cargo crane 冲击算例要点
- 问题：10 kN 载荷坠落于吊钩持续 0.2 s；连接点 A–D 最大抗拔力 100 kN，判断是否破坏。短时加载→惯性重要→必须动态分析。
- 工作流：Step 1 = frequency extraction（提取 30 阶模态）；Step 2 = transient modal dynamics；各模态取 5% 临界阻尼（经验值：螺栓连接摩擦耗能——**缺乏数据时必须做阻尼敏感性研究**）。
- **模态充分性判据**：运动方向上的 total modal effective mass ≥ 可动质量的 90%。本例总质量 414.34 kg、约束质量约 28 kg、可动 385 kg；x/y/z 向有效质量分别为 6%/98%/97%——载荷在 2 向，故足够。5 阶模态时 2 向仅 57%，早期响应明显失真（2 向首个显著模态是第 3 阶）。
- **频率上限与时间增量**：最高提取频率 96 Hz（周期 0.0104 s）与固定时间增量 0.005 s 相当——提取周期远小于时间增量的模态无意义，时间增量必须能分辨最高关心频率。
- 结果文件（.dat）三张表：EIGENVALUE OUTPUT（频率、generalized mass）、PARTICIPATION FACTORS（各模态主导方向）、EFFECTIVE MASS。
- 后处理：
  - Frame Selector 选 Extract Frequencies 步的各 frame 画振型；Animate→Scale Factor 动画演示振型；time-history 动画用 Active Steps/Frames 限定步。
  - 峰值拔出力：Results Tree 右键 History Output→**Filter**（如 `*RF1*`），CtrlClick 多选曲线一起 Plot。1%/5%/10% 阻尼对比：阻尼越低峰值越高；即使 1% 阻尼峰值 85 kN < 100 kN，结构安全。
- **与直接积分对比**：复制模型为 explicit；频率步替换为 explicit dynamics 步（0.5 s，关 Nlgeom 保持线性）；B33 与 direct modal damping 在 Explicit 不可用→改用 **B31** + 截面 Damping 页设 **mass proportional（Alpha=15）**；Tip-b 载荷 CF2=−10000 配 amplitude `Bounce`；另加 Tip-a 位移与 Attach 反力 history 请求。结果与模态法仅有小差异；Standard 改 B31+质量比例阻尼后两者几乎不可分辨——验证模态法精度。

## 常见误区
- **模态太少**：早期响应失真；以运动方向有效质量 ≥90% 为判据，并对比不同模态数的时程。
- **盲目取阻尼值**：阻尼显著影响峰值；无数据时做 1%/5%/10% 参数扫描。
- **用静力网格算高阶振动**：网格要分辨被激发的最高阶振型。
- **对非线性问题用模态叠加**：接触/塑性使频率随分析变化，必须直接积分或 Explicit。
- **重阻尼系统用 Rayleigh 阻尼**：>10% 临界阻尼不可靠。

## 要点速记
1. 先跑 frequency extraction，查 participation factors 与 effective mass 再定模态数。
2. 时间增量必须分辨最高关心频率；反之不必提取周期远小于增量的模态。
3. 阻尼取值要做敏感性研究——峰值载荷随阻尼降低而升高。
4. 冲击/爆炸选一阶单元（lumped mass）。
5. 线性问题模态法高效；出现接触/材料非线性改直接积分或 Explicit。

## 关联
- **ch009**：cargo crane 静力模型是本章基础。
- **ch011 / ch012**：非线性出现时转向隐式直接积分或显式动力学。
- **ch016**：多步分析中频率步 + 动力步的组合。
- **外部概念**：特征值问题、模态有效质量、Rayleigh 阻尼、响应谱与 PSD。
