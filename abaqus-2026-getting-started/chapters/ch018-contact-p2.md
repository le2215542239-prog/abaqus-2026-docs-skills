# Chapter 018: Contact（2/2）

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Overconstraining the model / Mesh refinement / Initial contact overclosure / Circuit board drop test analysis / Defining the model geometry / Defining the material and section properties / Creating the assembly / Defining the step and requesting output / Defining contact / Defining tie constraints / Assigning mass properties to the chips / Specifying loads and boundary conditions / Meshing the model and defining a job / Postprocessing / Rerunning the analysis with output filtering / Compatibility between Abaqus/Standard and Abaqus/Explicit / Related Abaqus examples / Suggested reading / Summary

## 核心要点
本章是 Contact 下半部分：过约束与初始过闭合处理、tie 约束用于网格细化、电路板跌落试验（Explicit general contact）完整算例、history 输出的 antialiasing 滤波，以及 Standard/Explicit 接触兼容性。查本章的场景：Explicit 冲击/跌落接触建模、消除初始穿透、滤波高频输出。

## 关键概念
- **overconstraint（过约束）**：同一节点上的 kinematic 接触约束与 multi-point constraint 若非完全正交会互相冲突，Explicit 试图同时满足时产生噪声解；penalty 接触与 MPC 不冲突（执行不如 MPC 严格）。
- **initial overclosure（初始过闭合）**：Explicit 自动调整接触面节点的未变形坐标以消除初始穿透——balanced 主从调整两面、纯主从只调从面；第一步中的调整无应变无应力；第二步及以后的新接触面若过闭合，调整在单个极短增量内完成，产生巨大加速度（例：1.0E−3 m 过闭合 / 1.0E−7 s 增量 → 2.0E11 m/s²），引发波速超限与网格畸变警告。
- **general contact 的 offset**：未解决的初始穿透存为 offset，避免大初始加速度。
- **tie constraint**：防止初始接触面穿透/分离/相对滑动，是网格细化的简便手段；缝隙再小也会有节点绑不上——分析开始时两面必须精确贴合；约束平动并可选转动自由度。
- **antialiasing filter**：内置抗混叠滤波 = 二阶低通 Butterworth，截止频率 = 采样率的 1/6；也可自定义 Butterworth / Chebyshev Type I / Type II 实时滤波器。

## 命令与 API
- General contact（Explicit）：Edit Interaction → Contact Domain 默认 `All* with self`（自动全包含面自接触），Global property assignment 选接触属性（如 Fric：Penalty 摩擦、μ=0.3）。
- Tie：Model Tree → Constraints → Tie；main surface 选双面定义的 Board（prompt 区选 Both sides），secondary 选 chip 节点集；只关心质量效应时关闭 Tie rotational DOFs。
- 点质量：Assembly → Engineering Features → Inertias → Create Inertia，对集合赋质量（例 0.005 kg）。
- 跌落模拟技巧：不模拟 1 m 自由落体，初始位置贴近地面并在 initial step 用 predefined field 给初速度 V3 = −4.43 m/s。
- 作业精度：job editor → Precision → Double-analysis only（Explicit 双精度降低解噪声）。
- History output 带滤波：同一节点建多个集合（如 BotChip / BotChip-all / BotChip-largeInc）复制输出请求，分别设不同采样率并激活 Antialiasing filter；滤波变量名带后缀（如 A3_ANTIALIASING）。
- 单元：泡沫 C3D8R（enhanced hourglass control）、板 S4R、地板单个 R3D4；扫掠网格（medial axis）。

## 代码示例
```text
跌落试验输出请求设置（Drop 步，time period = 0.02 s）：
- 每个芯片：U3, V3, A3 history output，每 7×10⁻⁵ s 输出
- BotBoard 顶面（section point 5）：LE11, LE22, LE12, LEP，每 7×10⁻⁵ s
- 滤波版：复制请求，激活 Antialiasing，采样率 7×10⁻⁴ s
```
- **说明**：对比不同采样率与滤波后的加速度历史，并用积分验证滤波数据的自洽性（滤波加速度积分应与速度/位移记录一致）。

## 常见误区
- **contact surface 节点上加朝向接触方向的 BC**：Standard 中禁止；有摩擦时任何自由度都不能约束这些节点，否则 zero pivot。
- **试图一步加完所有载荷**：Standard 接触分析应分多步、缓慢加载、先建立稳定接触状态（必要时加临时 BC，只要不产生永久变形就不影响最终结果）。
- **初始网格有微小穿透**：Explicit 第一步可无应变调整，但后续步定义的新接触面绝不能过闭合。
- **Standard/Explicit 接触定义互相导入**：不允许——两者接触公式（主从权重、penalty 刚度、small-sliding 传载路径）不同，接触定义不能跨产品转移。
- **低频采样高频信号**：冲击加速度等高频结果要以高输出率请求并加 antialiasing 滤波；需要更强滤波时再做后处理滤波。
- **Standard 中用二阶单元做接触**：尽量用一阶单元。

## 要点速记
1. 接触分析 = 谨慎的分步逻辑：步数宁多勿少。
2. Explicit 初始过闭合只在第一步免应变调整；后续步的新接触面必须无穿透。
3. tie 约束做网格过渡时，两面必须初始精确贴合。
4. 跌落/冲击先贴地给初速度，别模拟自由落体段。
5. Explicit 接触噪声大时用双精度 + antialiasing 滤波。
6. Standard/Explicit 接触定义不兼容，换求解器要重建接触。

## 关联
- **ch017**：Contact 上半部分——算法、面定义、摩擦、诊断。
- **ch019**：Explicit 准静态/成形的能量判据。
- **ch013**：能量输出变量（ALLIE/ALLSD 对比验证稳定化）。
- **外部概念**：Butterworth/Chebyshev 滤波、采样定理（aliasing）、penalty vs kinematic 约束。
