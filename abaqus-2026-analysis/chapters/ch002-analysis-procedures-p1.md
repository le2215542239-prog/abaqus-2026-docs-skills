# Chapter 002: Analysis Procedures（1/5）

> 来源：Abaqus Analysis Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Solving Analysis Problems、Defining an Analysis、General and Perturbation Procedures、Multiple Load Case Analysis、Multiple Nonlinear Load Case Analysis、Step Cycling、Direct/Iterative Linear Equation Solver、Static/Quasi-Static/Direct Cyclic、Eigenvalue Buckling、Postbuckling、Fatigue Crack Growth、Low-Cycle Fatigue、Dynamic Procedures、Implicit/Explicit Dynamic、Direct/Mode-Based/Subspace-Based Steady-State Dynamic、Natural/Complex Frequency Extraction、Transient Modal Dynamic

## 核心要点
本章覆盖 Abaqus 分析的定义框架（step/procedure/incrementation）以及结构类分析过程：静力、屈曲、疲劳、动力学（隐式/显式/模态/稳态）。当需要选择分析过程、理解 general 与 perturbation step 的区别、或配置求解器时查阅。

## 关键概念
- **Step（分析步）**：问题历史的划分（如热瞬态、蠕变保持、动力瞬态）；每个 step 只能选一种 analysis procedure。
- **General analysis step**：可含线性或非线性响应；起点继承上一 general step 的终态，total time 持续累加。
- **Linear perturbation step**：仅 Abaqus/Standard，围绕 base state（预载/预变形状态）的线性扰动分析，不影响后续 general step。
- **Base state**：线性扰动所围绕的状态；若前置 general step 含几何非线性，则 base state 为变形后构形且含应力刚化。
- **三种非线性来源**：材料非线性、几何非线性、边界非线性（接触、弹簧、薄膜、辐射、MPC）。
- **Load case**：一个 step 内的一组载荷/温度/边界条件集合（线性扰动），比等价多 step 分析高效；**nonlinear load case**：由 manifest 文件组织的一组完整载荷历史。
- **Step cycling**：Abaqus/Standard 重复一个或一串 step 指定循环数（电池老化、磨损、疲劳），可按 cycle frequency 限制输出。

## 命令与 API
**默认幅值变化（Table 1，部分）**：Static→Ramp；瞬态类（direct-integration dynamic、coupled temp-disp transient、uncoupled heat transfer transient、mass diffusion transient、transient eddy current、transient modal dynamic）→Step；Quasi-static→Step；Uncoupled heat transfer（稳态）→Ramp；Steady-state transport→Ramp；Magnetostatic→Ramp。direct cyclic step 无默认幅值，每个载荷/边界条件必须显式定义 amplitude。

**求解器选择**：
- **Direct sparse solver（multifront）**：适合稀疏结构（辐条轮、框架、壳）；对"块状"结构效率低。
- **Iterative solver（Krylov + preconditioner）**：仅 Abaqus/Standard、仅三维、同一分析中只能单独使用；适合大型、良态、块状模型；默认相对残差容差 1e-6；全程 in-core；支持 MPI+线程混合并行（含多 GPU AMG，见 ch001）。

**特征值提取方法**：

| 方法 | 特点 |
|---|---|
| Lanczos（SIM 默认） | 最通用；需给最大频率或特征值个数；默认 block size = min(7, n) |
| AMS | 大模型多模态最快；不支持压电单元、不支持 .fil 输出 |
| Subspace iteration | 少量模态（<20）时可能更快 |

**特征值屈曲**：`(K_MN^0 − λ_i K_MN^Δ)v_i^M = 0`，临界载荷 = 预载 + λ×增量载荷；只能对称矩阵（跟随载荷刚度被对称化）；不能用于含子结构的模型；模态形状归一化（最大位移分量=1），不代表真实变形幅值。

**Riks（modified arc-length）法**：载荷比例因子 λ 作为额外未知量，P = P₀ + λ(P_ref − P₀)；用弧长 l 度量解进程；可指定最大 λ 或指定自由度的最大位移来结束 step；仅用 1% 应变增量外推。

## 代码示例
```text
*STEP
*STATIC            ! 静力 general step，默认 Ramp 幅值
1.0, 1.0, 1e-05, 1.0   ! 初始增量, 总时长, 最小增量, 最大增量
...
*STEP
*BUCKLE            ! 特征值屈曲（线性扰动）
LANCZOS, 10        ! 求解器, 提取10阶模态
```
- **说明**：演示 step 切换：先用 `*STATIC` 做预载，再进入 `*BUCKLE` 提取屈曲模态与载荷乘子。非线性载荷历史组织见 manifest 文件：`MANIFEST, EVOLUTION TYPE=HISTORY` 后跟模型输入文件与各 nonlinear load case 输入文件。

## 参考表
**动力学过程选择**：

| 需求 | 推荐过程 |
|---|---|
| 非线性动力响应 | 隐式 direct-integration（Abaqus/Standard） |
| 短时冲击/波传播/大模型 | Abaqus/Explicit（central-difference，条件稳定，时间增量受稳定极限约束） |
| 线性时程响应 | Transient modal dynamic（模态叠加，积分算子对分段线性载荷精确） |
| 谐响应 | Mode-based SSD（最便宜）→ Subspace-based SSD（中间档）→ Direct-solution SSD（最准，支持非对称刚度、非模态阻尼、黏弹性） |

**隐式动态应用类型**（影响数值阻尼与收敛）：Transient fidelity（最小耗散）、Moderate dissipation（默认、通用）、Quasi-static（高耗散，用于稳定化）。

## 常见误区
- **扰动 step 中把载荷写成总载荷**：linear perturbation step 的载荷是扰动量，不是总量；结果也应解释为围绕 base state 的扰动。
- **瞬态过程使用 Ramp 幅值**：瞬态类过程默认 Step 幅值；改 Ramp 可能导致移除温度边界时反应热流瞬时归零等意外结果。
- **在 Abaqus/Explicit 中直接给非零位移边界条件不给 amplitude**：显式不允许位移跳变，无 amplitude 的非零位移边界被忽略，强制为零速度边界。
- **迭代求解器与直接求解器混用于同一分析**：不允许；迭代求解器必须在整个分析中唯一。
- **对显式分析省略密度**：所有激活自由度必须有质量或转动惯量（刚体、Eulerian 单元除外）。

## 要点速记
1. 先用 general step 建立预载，再用 linear perturbation step 研究叠加响应。
2. 需要大变形就在 step 中开启几何非线性（NLGEOM）；一旦开启，后续 step 无法关闭。
3. 屈曲只估临界载荷用特征值法；关心后屈曲/坍塌用 Riks 或自动稳定化。
4. 循环响应求稳定解用 direct cyclic（Fourier 级数 + 弹性刚度仅求逆一次）；线弹性疲劳裂纹扩展用 classical incremental（Paris law）。
5. 稳态动力学优先 mode-based；含显著阻尼/黏弹性/非对称矩阵时退到 direct-solution。
6. 大循环次数用 step cycling 并限制输出频率控制 odb 大小。

## 关联
- **ch003**：热、电化学、电磁等其余分析过程。
- **ch007**：非线性求解收敛控制参数，承接 incrementation/收敛概念。
- **ch012**：自适应网格与疲劳裂纹扩展重网格（fatigue crack propagation with adaptive remeshing）。
- **外部概念**：Newton-Raphson 迭代、Paris law、Coffin-Manson 关系。
