# Chapter 029: Creating and analyzing a model using the Abaqus/CAE modules（17/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：step editor 与 Incrementation tab、Static General/Riks、Dynamic Explicit/Implicit、Heat transfer、Coupled temp-displacement / thermal-electric / thermal-electric-structural / thermal-electrochemical 系列、Direct cyclic、Geostatic、Mass diffusion、Soils、Visco、Anneal、Static linear perturbation、Frequency 提取（Lanczos/AMS/Subspace）

## 核心要点
本章是 Step 模块 **Edit Step** 对话框的逐过程配置指南。查本章的场景：选好 procedure 后按 tab 页逐项配置时间、增量、求解器与特殊选项。

## 关键概念
- **Edit Step 对话框 tab 页**：随 procedure 而变；常见 Basic / Incrementation / Other；Explicit 加 **Mass scaling**；Direct cyclic 加 **Fatigue**。
- **Basic tab**：Description（存入 ODB、Visualization state block 显示）、Time period、Nlgeom、Response（Steady-state/Transient）。
- **Incrementation tab**：**Automatic**（默认，初始增量起步按收敛情况调整）/ **Fixed**；Maximum number of increments（默认 100，超限即停并写 message 文件）；Initial / Minimum（默认 10⁻⁵×总时长，低于则终止）/ Maximum increment size（默认=总时长，隐式动态除外）。所有增量字段都必须有值，删空不给新值则不能创建步。
- **Riks**：载荷由单一标量参数控制，适合极限载荷/软化失稳问题；配置停止判据与弧长增量。
- **Anneal**（Explicit）：置于 dynamic explicit 或 explicit 热-应力步之后；把所有状态变量（应力、背应力、塑性应变、速度；多孔塑性还含孔隙率）置零；无时间尺度、瞬时完成、无需数据；Standard 假设几何线性（指 direct cyclic）。

## 命令与 API（procedure 选择 → 关键 tab 设置）

| Procedure（Create Step 中的名称） | 关键配置 |
| --- | --- |
| Static, General | Basic：Time period、Nlgeom；Incrementation；Other：载荷随时间默认变化 |
| Static, Riks | Basic + Incrementation（弧长增量）+ 停止判据 |
| Dynamic, Explicit | Basic（Time period、Nlgeom 默认 On）、Incrementation、**Mass scaling**、Other（bulk viscosity） |
| Dynamic, Implicit | Basic、Incrementation（最大增量默认依赖多项设置）、Other 求解器 |
| Heat transfer | Response：Steady-state（省略比热内能项）/ Transient（backward Euler，线性问题无条件稳定）；Other：每增量最大允许温度变化、求解器 |
| Coupled temp-displacement | Response 选择后 CAE 提示自动选好 Other tab 的 Default load variation；Transient/Steady-state |
| Coupled thermal-electric | Steady-state 仅直流、忽略电容 |
| Coupled thermal-electric-structural | Steady-state 假设静态位移解 |
| Coupled thermal-electrochemical(-structural)(-pore pressure) | 同上模式：Basic/Incrementation/Other + Response |
| Direct cyclic | **Cycle time period**（单循环时间）；可勾 Use displacement Fourier coefficients from previous direct cyclic step 续算；Fatigue tab 低周疲劳选项 |
| Dynamic, Temp-disp, Explicit | 显式全耦合热-应力；同 Explicit + Mass scaling |
| Geostatic | Basic + Other；无 Incrementation 复杂项；建立地应力场 |
| Mass diffusion | Response Steady-state/Transient；End step when normalized concentration change < n；Max. allowable normalized concentration change 限时间步；Other：仅 **Unsymmetric matrix storage** 有效；Convert severe discontinuity iterations 选 Off/On |
| Soils | Pore fluid response：Steady-state / Transient consolidation（向后差分） |
| Visco | 准静态应力分析+时间相关材料；Basic/Incrementation/Other |
| Static, Linear perturbation | Basic + Other：Equation Solver Method 选 **Direct**（默认稀疏直接）/ **Iterative**（适合百万自由度块状结构）；Matrix storage 选项 |
| Frequency | Eigensolver 三选一：**Lanczos**（默认，通用但慢）、**AMS**（附加功能，大自由度多阶模态时更快，有限制）、**Subspace iteration**（只需给特征值个数，可给最大频率上限） |

## 常见误区
- **增量字段留空**：Incrementation 各项必须填值，删空后必须补新值，否则不能创建步。
- **Maximum number of increments 默认值 100 被低估**：复杂非线性分析 100 增量可能不够，超限分析直接终止。
- **期望 anneal 步推进时间**：anneal 瞬时完成、时间不前进，不能当作"保温"步。
- **Direct cyclic 用几何非线性假设**：该过程假设几何线性。
- **稳态热电分析期望电瞬态**：Steady-state 忽略电容、仅直流。

## 要点速记
1. 选 Response（稳态/瞬态）后留意 CAE 自动改 Other tab 默认载荷变化方式的提示。
2. Description 写清楚——它会进 ODB 并显示在 Visualization 的 state block。
3. 非线性难收敛时先调 Incrementation 的最小/最大增量，再考虑 solution controls。
4. 频率分析大模型多阶模态优先 AMS；一般情况 Lanczos；只关心少数阶用 Subspace。
5. 质量扩散分析只支持非对称矩阵存储，勿改。
6. Riks 用于软化/后屈曲类病态问题。

## 关联
- **ch028**：step 概念、Nlgeom 规则、输出请求传播。
- **ch030**：摄动类 procedure（屈曲/模态/稳态动力学/电磁）与输出、ALE 详细配置。
- **外部概念**：AMS 附加分析能力、backward Euler 积分、弧长法。
