# Chapter 033: Analysis Procedures and Techniques / Miscellaneous procedures and techniques

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Direct cyclic and low-cycle fatigue analyses；Complex eigenvalue extraction；CEL analysis of a rotating water disk；Smoothed particle hydrodynamic analysis；Frequency extraction using the AMS eigensolver；Steady-state dynamics with nondiagonal damping using the AMS eigensolver；Media transport；Transferring results between dissimilar meshes in Abaqus/Standard；One-step inverse analysis；Ramping of initial stress；Undrained pore fluid flow and stress analysis

## 核心要点
本章汇集多种分析过程的验证算例：direct cyclic（直接循环/低周疲劳）、complex eigenvalue（复特征值）、CEL、SPH、AMS 特征求解器及其 nondiagonal damping 稳态动力学、media transport（介质输送）、dissimilar mesh 结果传递、one-step inverse、initial stress ramping、undrained 孔隙流体应力分析。需要确认这些"非主流程"功能计算是否正确时查阅。

## 关键概念
- **direct cyclic**：以 Fourier 级数展开直接求稳定循环响应，绕开逐周期瞬态积分；可配 `*DIRECT CYCLIC` + `*TIME POINTS`，支持固定/可变 Fourier 项数与固定/自动增量。
- **complex eigenvalue extraction**：带阻尼系统的复特征值提取；无阻尼时实部应为零、虚部等于前置频率提取步的频率。
- **AMS eigensolver**：Abaqus/Standard 的自动多级子结构特征求解器，验证基准是 Lanczos；支持 residual modes、selective/full modal recovery、import、子模型。
- **nondiagonal damping SSD**：mode-based steady-state dynamics 支持 structural/viscous/material/global damping 等非对角阻尼（配合 AMS）；对照解为 Lanczos subspace-based SSD 与 direct SSD。
- **CEL（Coupled Eulerian-Lagrangian）**：纯 Eulerian 分析须三维建模（二维问题用单层 EC3D8R 薄域近似）；矩形单元精度/性能最佳；共形网格可避免 Eulerian-Lagrangian 接触。
- **SPH（PC3D）**：光滑粒子流体单元；支持 C3D8R 按应变准则转换为 SPH 粒子；EOS 材料用 USUP 线性 Hugoniot；cohesion force 给液体保留拉伸强度。
- **media transport**：周期性介质输送分析（仅 Abaqus/Explicit）；Standard 预拉伸后经 import 传入，块间用 tie constraint，入口/出口节点用 equation constraint 保持位移一致，过 trigger plane 时块重排（block shuffling）。
- **dissimilar mesh transfer**：ancestor 模型变形后的解（含 UMAT 弹性、弹塑性、超弹性）映射到不同网格/单元类型的 descendent 模型并验证状态一致。
- **one-step inverse**：`*ONE-STEP INVERSE`，由最终变形构形反算贴合 blank surface 的初始未变形构形。
- **initial stress ramping**：Abaqus/Explicit 中按 amplitude 渐增地引入初始应力，减少初始应力与外载不平衡引起的初始振荡。
- **undrained pore fluid analysis**：Abaqus/Explicit 不排水孔压-应力分析；参考解来自全饱和介质规定体积变形的解析方程（非线性方程组数值解）。

## 命令与 API
- `*DIRECT CYCLIC`（配 `*TIME POINTS`）；`*ONE-STEP INVERSE`
- AMS 相关：frequency extraction step 中选 AMS eigensolver；residual modes；selective/full modal recovery
- SPH：PC3D 单元；EOS 材料 `type=USUP`；contact inclusions 定义 SPH 与壳/刚体间接触
- 典型输入文件示例：`dircyclic_cload_ffouri_ftinc.inp`（集中循环载荷+固定 Fourier 项+固定增量）、`dircyclic_precload.inp` + restart 系列、`pcfreq_ce4sf_real.inp` / `pcfreq_ce4sf_imag.inp`（复特征值）、`belt_standard.inp` + `belt_explicit.inp`（media transport import）

## 参考表

| 验证算例 | 考核功能 | 模型设置要点 | 验证结论 |
|---|---|---|---|
| direct cyclic 立方体 | 循环载荷稳定化循环 | C3D8/C3D10，kinematic hardening 与 two-layer viscoplasticity | 与逐步 static/quasi-static 经典法的稳定循环应力-应变曲线一致 |
| complex eigenvalue 单元试验 | 复特征值（有/无阻尼） | 单 CPE4 二次单元，一端约束 | 无阻尼时实部为零、频率与前置步相同；质量比例阻尼下与解析公式吻合（公式符号在提取文本中缺失） |
| CEL 旋转水盘 | 纯 Eulerian 分析 | EC3D8R 2240 单元（周向 160×径向 14），Mie-Grüneisen Us−Up EOS 水 | 边界完全约束水体；Us−Up 近不可压，须避免边界引起体积变化 |
| SPH 鸟撞叶片 | PC3D 大变形/失效、接触 | S4RS 叶片 960 单元 + PC3D 鸟体 4160 粒子，EOS 拉伸失效 94 MPa | 鸟体完全解体飞溅；SPH-壳接触验证通过 |
| SPH 单元转换拉伸 | C3D8R→PC3D 转换精度 | 1331 C3D8R，0.1 s 时中部 121 单元转 968 粒子 | 与纯 Lagrangian 参考解反力差仅 1.4%；界面附近应力有局部差异 |
| AMS 频率提取 | AMS 对 Lanczos 一致性 | 含 LINK MPC、Lagrange 乘子约束（接触/connector/distributing coupling）、轮胎 symmetric model generation | 多数模型特征值完全一致；residual modes 高频阶次差异较大（如第 8 阶 40925 vs 35377） |
| 非对角阻尼 SSD | mode-based SSD + AMS | 弹簧-质量-阻尼、connector damping、频变粘弹 CPS4、B23 base motion | 与 Lanczos subspace 解一致；虚部载荷工况相位差 90° 符合预期 |
| media transport | 周期介质输送 | M3D4R 输送带 + C3D8R 包裹 9 块，trigger plane x=−200 | import 后应力状态保持，块重排时应力几乎恒定 |
| dissimilar mesh transfer | 跨网格解传递 | 两材料区矩形块，压缩后换网格/单元类型 | descendent 状态与 ancestor 变形构形一致 |
| one-step inverse | 逆成形一步法 | S3R/S4/S4R/STRI3 | 各单元算得初始构形均贴合 blank surface，差异可忽略 |
| initial stress ramping | 初始应力渐增 | 双单元对比（hyperelastic/plastic），一者 ramping | ramping 单元初始振荡明显减小 |
| undrained 孔压 | 不排水孔流-应力 | C3D4/C3D8R/CPE4R/CAX4R 等 + ALE 自适应网格 | 各单元孔压与参考解析解吻合良好 |

## 常见误区
- **用二维网格做纯 Eulerian 分析**：CEL/Eulerian 必须三维，二维问题要用厚度方向单层单元的薄域近似。
- **近不可压 Us−Up 材料施加引起体积变化的边界条件**：会导致伪压力响应。
- **把 media transport 当作 Standard 功能**：周期介质分析仅 Abaqus/Explicit 可用，Standard 段须显式建 tie 与 equation constraint。
- **期望 SPH 转换模型与 Lagrangian 模型处处一致**：界面附近（尤其棱边）因单元列式不同存在局部应力差异，属正常现象。

## 要点速记
1. AMS 与 Lanczos 结果一致性是这类验证的判据；residual modes 高频阶次允许较大差异。
2. direct cyclic 验证永远对照逐步循环的经典方法。
3. SPH 转换验证看反力与整体应力分布，不看界面逐点应力。
4. CEL 一律三维建模并优先矩形单元。
5. import/传递类算例（media transport、dissimilar mesh）先确认预应力/变形状态被正确携带。

## 关联
- **ch014**：Dynamic analysis（modal dynamic、稳态动力学基础）
- **ch024**：Symmetric model generation（轮胎 AMS 算例用到 symmetric results transfer）
- **ch028**：Standard/Explicit 之间结果传递（import 机制）
- **ch032**：Discrete particle methods（DEM/LKM，与 SPH 同属粒子法）
- **外部概念**：Mie-Grüneisen EOS、smoothed particle hydrodynamics、low-cycle fatigue
