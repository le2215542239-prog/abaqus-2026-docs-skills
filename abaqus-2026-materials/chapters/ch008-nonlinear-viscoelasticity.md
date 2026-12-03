# Chapter 008: Elastic Mechanical Properties / Nonlinear Viscoelasticity

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Hysteresis in Elastomers、Parallel Rheological Framework、Low-Density Foams、Superelasticity

## 核心要点
非线性率相关材料模型：弹性体双网络迟滞模型、并联流变框架（PRF，多黏弹网络+弹塑性平衡网络）、Explicit 低密度率敏泡沫、NiTi 类超弹性模型。大变形聚合物/橡胶的永久变形、非线性松弛、率相关循环行为建模时查阅。

## 关键概念
- **Hysteresis（Standard）**：平衡网络 A + 时间相关网络 B（F 乘法分解为弹性/非弹性部分）；参数：应力比 S、蠕变率应力指数 m（一般 >1）、应变指数 C∈[−1,0]、常数 A（量纲一致）、E（近未变形状态正则化）。复现循环加载迟滞，不含 Mullins 软化。
- **PRF**：任意 N 个黏弹网络并联 + 至多一个平衡网络（可纯弹性或弹塑性，可叠加 Mullins）；所有网络共用同一 hyperelastic 定义、按刚度比缩放；黏弹网络刚度比之和 ≤1，差值即为平衡网络刚度比；网络 id 须为从 1 起连续整数；不定义平衡网络则应力随时间完全松弛。
- **PRF 蠕变律**：power law（推荐）、strain hardening（power law 特例）、hyperbolic-sine、Bergstrom-Boyce（推荐形式+原始形式）、Darveaux、modified Darveaux（用累积蠕变应变代替总时间，适合含空闲段的加载历史）、Anand（2026 GA 新增，变形抗力 s 演化，适合焊点）、用户子程序 `UCREEPNETWORK`/`VUCREEPNETWORK`。
- **PRF 弹塑性**：变形梯度乘法分解 + 不可压各向同性硬化塑性（等效于 permanent set 模型）；Standard 可加非线性随动硬化多背应力（Cauchy 应力换为 Kirchhoff 应力）。
- **Low-density foam**：伪黏-超弹性公式，应变能按主伸长与率相关内变量数值构造；默认 ν=0（主方向解耦）；输入单轴拉伸+压缩曲线（应力应变取绝对值），可给多应变率曲线（正率=加载、负率=卸载）；率效应仅 Explicit 生效，Standard 按准静态。
- **Superelasticity**：奥氏体→马氏体相变；两相均各向同性线弹性，弹性常数按混合物法则随马氏体分数 ξ 内插；相变面为 Drucker-Prager 形式且随温度线性变化；拉压不对称通过不同 α 值实现；卸载相变应变完全回复。

## 命令与 API
- 刚度比：可常数或随温度/场变量变化；和=1 时不建平衡网络。
- TRS 温度效应：PRF 每个黏弹网络可配移位函数（WLF / Arrhenius / tabular / user-defined），蠕变律以 reduced time 改写。
- Low-density foam 松弛参数：τ=μ₀+μ₁|λ−1|^α；默认 μ₀=0.001、μ₁=0.005（时间单位）、α=2。
- Low-density foam 应变率度量（ν=0 时三选）：nominal volumetric（默认，保体积变形无率敏）、各主方向名义率、主方向最大名义率；ν≠0 时仅用最大名义率。
- 数值警告：蠕变模型参数 A<10⁻²⁷ 会导致计算错误，应换单位制或用无此限制的模型（power law、推荐形式 Bergstrom-Boyce）。

## 常见误区
- **low-density foam 率相关曲线相交**：材料失稳，Abaqus 报错；曲线必须互不相交。
- **未给卸载曲线**：默认沿最小变形率的加载曲线卸载，耗能失真。
- **超弹性相变应力水平为负或过大**：卸载时反向相变不完全、结果失真甚至不收敛；所有工作温度下相变应力须保持正值；避免产生大静水拉力下性能退化的参数。
- **superelasticity 材料数据随温度/场变量定义**：不支持（温度经线性相变应力体现）。
- **low-density foam 配负泊松效应**：不支持；横向应变数据须拉伸为负、压缩为正。
- **PRF 期望线性黏弹可复现多应变水平归一化松弛曲线**：线性模型三条曲线重合，必须用 PRF。
- **Bergstrom-Boyce 与 hysteresis 参数直接互换**：BB 用 Kirchhoff 应力，hysteresis 用 Cauchy 应力；hysteresis 的 A 须乘 √2 才与 BB 原始形式等价。
- **近不可压材料用 low-density foam**：ν>0.475 时自动切换偏量公式，Standard 中建议 hybrid 单元。

## 要点速记
1. 循环迟滞无软化用 hysteresis；有首次加载软化叠加 Mullins（ch006）。
2. PRF 选蠕变律：一般聚合物用 power law 或 Bergstrom-Boyce 推荐形式；焊点用 Anand；任意加载历史用 modified Darveaux。
3. 热膨胀仅允许各向同性（PRF/非线性黏弹）。
4. 泡沫加载/卸载曲线成对给出以刻画循环耗能；曲线外延默认按末端斜率。
5. 刚度比之和留给平衡网络的份额决定长期刚度——完全松弛材料令其=1。
6. 超弹性模型注意 Standard 非关联流动时自动启用非对称求解（2024 FD03 起）。

## 关联
- **ch005**：PRF/迟滞模型的 hyperelastic 基础定义。
- **ch006**：PRF 平衡网络叠加 Mullins；泡沫能量耗散。
- **ch007**：TRS 移位函数（WLF/Arrhenius/tabular）细节。
- **ch012**：permanent set 模型（PRF 各向同性硬化特例）；超弹性材料塑性模型。
- **外部概念**：Bergstrom-Boyce 双网络理论、Nitinol 相变、CEL/ALE 与 low-density foam（2024 FD03 起支持）。
