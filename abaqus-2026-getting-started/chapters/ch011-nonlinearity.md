# Chapter 011: Nonlinearity

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Linear vs. nonlinear analyses、Material/Boundary/Geometric nonlinearity、Nonlinear load-displacement curve、Steps, increments, and iterations、Equilibrium iterations and convergence、Automatic incrementation control、Including nonlinearity in an analysis、Modifications to the model（skew plate）、Job diagnostics、 frames/X–Y/表格后处理、Running in Abaqus/Explicit、Related examples、Suggested reading、Summary

## 核心要点
本章系统引入非线性：三大来源、Standard 的 Newton-Raphson 增量迭代与收敛判据、自动增量控制参数，并用 skew plate 几何非线性重分析演示 Nlgeom、输出控制与 Job Diagnostics 诊断。调试不收敛或判断是否需要非线性分析时查阅。

## 关键概念
- **线性 vs. 非线性**：线性分析刚度矩阵只组集求逆一次，载荷工况可叠加；非线性问题刚度随变形变化，每个载荷工况必须单独求解。Standard 非线性分析成本是线性的许多倍（每次迭代≈一次完整线性分析）；Explicit 非线性成本来自稳定时间增量缩小。
- **非线性三来源**：
  - **Material**：金属屈服（不可逆）、橡胶超弹性、应变率相关、失效、温度相关（见 Materials 章）；
  - **Boundary**：分析中边界条件改变（接触碰撞挡块、板材吹塑贴模），极度不连续（见 Contact 章）；
  - **Geometric**：位移大小影响结构响应——大变形大转动、snap through（位移不必大！浅曲面板跳跃时刚度变负）、load stiffness（载荷刚度改善收敛；壳膜力/梁索轴力提供横向刚度的 membrane stiffness）。
- **Steps / increments / frames**：step 分为若干 increment，每个增量末结构达近似平衡；选择写出结果的增量称为 **frames**。增量 0（初始状态）默认保存。
- **Newton-Raphson 收敛判据**（两条都要满足）：
  1. 最大力残差 Rmax < 力残差容差（默认 **0.5%** 时空平均力 q̃）；
  2. 最大位移修正 cmax < **1%** 最大增量位移 Δumax。
  例外：最大残差 < 10⁻⁸×时空平均力视为 linear increment，直接接受。
- **自动增量控制**：
  - 用户只需给初始时间增量 Δt_init（占总 step time 比例即首增量载荷比例；多数分析 5%–10% 足够）；不给则第一步试图施加全部载荷——高度非线性问题会反复 cutback 浪费时间。
  - 发散时增量减为 25% 重试，默认最多 **5 次 cutback**；连续两增量 <5 次迭代即收敛则增量自动放大 50%。
  - 默认每步最大增量数 **100**（上限而非必须）；默认最小时间增量 = 10⁻⁵×step time，低于此终止分析；最大增量默认不限。
  - 静力分析 step time 通常设 1.0（无物理意义，除非率相关/惯性）。
- **Explicit 对比**：中心差分不显式迭代、不组切线刚度阵；时间增量只依赖模型最高频率，全自动（element-by-element 保守估计，可切换 global 估计；fixed 模式不检查稳定性，须自查能量时程）。

## Skew plate 几何非线性重分析
- 复制模型 `Linear`→`Nonlinear`；编辑 Apply Pressure 步：Basic 页打开 **Nlgeom**，time period 1.0；Incrementation 页 initial increment size **0.1**（最大增量数默认 100）。
- **一旦某步开 Nlgeom，后续所有步都被视为几何非线性**（后续步没开也强制计入并警告）。
- 局部材料方向：壳/梁/桁架单元总随变形转动；实体单元仅在引用非默认局部方向时转动；**节点处局部方向不转动**。
- 输出控制：field output 改为 Preselected defaults，每 2 个增量写一次控制 .odb 大小；只要最终结果可选 Last increment 或大频率（每步末总会保存）。保留 midspan 节点位移 history 请求。
- Job `NlSkewPlate`；用 **Job Diagnostics**（自动保存每 step/increment/attempt/iteration 的诊断信息）看收敛历史：展开 Job History 到 iteration，Residuals 页显示平均力、时空平均力、最大残差力/位移增量/位移修正及所在节点 dof，可高亮定位；Warnings 页列 numerical singularity/zero pivot/negative eigenvalue 警告——必须查明原因。
- 默认后处理用最后增量；Result→Step/Frame 或 Frame Selector 切到其他 frame；Allow Multiple Plot States 叠加变形/未变形图。
- 结果：非线性中跨挠度比线性小约 9%（膜效应分担载荷、压强方向随变形改变），并出现非零面内位移 U1/U2——线性分析对该板不充分。
- 可选：改 Explicit（加密度 7800、替换为 explicit dynamic 步、切 Explicit 单元库）研究突加动载。

## 常见误区
- **不给初始增量**：高度非线性时第一步全载荷导致反复 cutback；给 5–10% step time。
- **误判 snap through 类问题为线性**：位移小不等于几何线性，刚度剧变/负刚度即几何非线性。
- **忘记 Standard 默认小变形、Explicit 默认大变形**：两求解器默认假设相反。
- **忽视 Job Diagnostics 警告**：numerical singularity、zero pivot、negative eigenvalue 都须调查。
- **非线性分析全增量输出**：.odb 体积爆炸，按需设写出频率。

## 要点速记
1. 非线性三来源：材料、几何、边界（接触），可任意组合。
2. Standard=增量+Newton-Raphson 迭代；Explicit=无迭代小步长推进。
3. 收敛双判据：残差 <0.5% 平均力 且 位移修正 <1% 增量位移。
4. 开 Nlgeom 后后续步自动继承；壳膜刚度与载荷刚度随变形计入。
5. 不收敛时先看 Job Diagnostics 的 Residuals 与 Warnings 定位问题节点。

## 关联
- **ch008**：skew plate 线性模型是本章对照基准。
- **ch014 / ch015**：材料非线性（塑性、超弹性）。
- **ch017 / ch018**：边界非线性（接触）。
- **ch012 / ch013**：Explicit 稳定时间增量细节。
- **外部概念**：Newton-Raphson 迭代、切线刚度阵、snap-through 失稳。
