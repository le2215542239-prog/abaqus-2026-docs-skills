# Chapter 007: Analysis Solution and Control

> 来源：Abaqus Analysis Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Solving Nonlinear Problems、About Convergence and Time Integration Criteria、Commonly Used Control Parameters、Convergence Criteria for Nonlinear Problems、Time Integration Accuracy in Transient Problems、Modifying the Default Convergence Checks

## 核心要点
本章讲 Abaqus/Standard 非线性求解机制：增量-迭代、Newton 法及替代技术、收敛判据、自动增量控制、自动稳定化与求解控制参数。分析不收敛或需要调容差时查阅。

## 关键概念
- **Step / Increment / Iteration**：step 是历史阶段；increment 是 step 内的时间步；iteration 是增量内寻求平衡的一次尝试。
- **力残差判据**：最大残差 R_max^α 与时空平均通量 q̃^α 之比 ≤ R_n^α（默认 5×10⁻³）。
- **修正量判据**：最大解修正 c_max^α 与最大增量解 Δu_max^α 之比 ≤ C_n^α（默认 10⁻²）；两判据同时满足才收敛（或用外推 ĉ = c·r_max/r₀ 判定）。
- **Zero flux**：场通量近似为零时（q̄ < ε_l·q̃_max，ε_l 默认 10⁻⁵）改用备选残差判据 R_ε^α（默认 10⁻³）。
- **Severe discontinuity iteration**：接触开闭等突变迭代，与平衡迭代区分计数。
- **Line search**：改进 Newton 鲁棒性的搜索算法。

## 命令与 API
**替代求解技术**：
- **Quasi-Newton**：减少 Jacobian 分解次数；仅对称系统；不可用于 `Fully Coupled Thermal-Stress`、`Abaqus/Aqua` 等必然非对称的过程；适合大系统、每增量多迭代、刚度变化小（隐式动态、局部塑性小变形）。
- **LCP contact（线性互补）**：接触约束在线性扰动框架内求解；全局装配-求解仅 1 次（对比传统 5–10 次），但 LCP 迭代成本随潜在约束数近立方增长；潜在约束 >10000 或装配体高稀疏度时传统方法更优；需给 gap 初始猜测。

**自动增量控制（默认）**：16 次迭代不收敛或发散 → 增量缩减为 25% 重试；缩减到用户最小值以下或超过 5 次尝试 → 终止；连续 2 个增量迭代 <5 次 → 增量放大 150%。

**自动稳定化**：对局部不稳定（起皱、材料软化）加体积比例黏性力 f_v = c·M*·v（M* 为单位密度人工质量矩阵）；阻尼因子可恒定或自适应（adaptive，推荐）；能量耗散应远小于应变能，需检查 `ALLSD`（稳定化耗能）与 `ALLIE` 之比。

**时间积分精度控制（瞬态）**：

| 过程 | 精度度量 |
|---|---|
| 隐式动态 | half-increment residual |
| 瞬态热传导 | 温度增量 Δθ |
| 固结 | 孔压增量 Δu_w |
| 蠕变/黏弹性 | 非弹性应变率变化（creep tolerance） |

缩减规则：Δt_new = d·Δt（d 默认 0.85）；放大规则：连续 N_c（默认 3）个增量满足 w_J < β（默认 0.75）则放大。

**收敛度量选择**（`*CONTROLS` 或 CAE）：Strict（默认，残差+修正双判据）/ Moderate / Relaxed——多物理场强耦合默认偏严时可用 relaxed，可全局或按场指定，也可跨 step 改变。

## 代码示例
```text
*CONTROLS, PARAMETERS=FIELD, FIELD=DISPLACEMENT
0.01, 1.0, 10.0, , , 1.E-4
```
- **说明**：修改位移场的收敛控制：残差比 0.01、修正量判据 1.0（即不检查修正量）、初始时间平均力 10.0、零通量判据 1e-4。`.dat`/`.msg` 中非默认控制以 `***` 标记。控制值一直有效直到重新设定。

## 参考表
**常用求解控制参数（符号见文档公式）**：

| 参数 | 含义 | 默认 |
|---|---|---|
| R_n^α | 残差/平均通量比判据 | 5×10⁻³ |
| C_n^α | 修正量/增量解比判据 | 10⁻² |
| q̃_0^α | 初始时间平均通量 | 上一步值（Step 1 为 10⁻²） |
| ε_l | 零通量比 | 10⁻⁵ |
| R_ε^α | 零通量时残差判据 | 10⁻³ |

## 常见误区
- **不收敛先调容差**：不收敛多因建模错误（约束不足、接触定义错），应先排查模型再放宽控制。
- **把 R_n 设大当"加速手段"**：放宽容差可能接受远离真解的结果。
- **C_n = 1.0 滥用**：等于关闭修正量检查，仅在特殊场景使用。
- **quasi-Newton 用于非对称问题**：会导致失败；非对称系统不可用。
- **LCP 用于大规模装配接触**：约束多时 LCP 成本立方增长，比传统方法慢一个量级。

## 要点速记
1. 先给合理的初始增量，不要让 Abaqus 反复缩减浪费 CPU。
2. 局部不稳定优先用自适应自动稳定化，并核查稳定化耗能占比。
3. 多物理场耦合收敛困难时按场切换 moderate/relaxed 收敛度量。
4. 大对称系统、刚度缓变时试 quasi-Newton 降成本。
5. 不收敛排查顺序：模型 → 增量 → 稳定化 → 容差。
6. 控制的修改持续有效，restart 后仍生效，必要时显式重置默认。

## 关联
- **ch002**：分析过程与求解器选择；不稳定问题的 Riks/稳定化入口。
- **ch013**：参数化研究可用于容差敏感性扫描。
- **外部概念**：Newton-Raphson 收敛半径、BFGS 更新、互补问题（LCP）。
