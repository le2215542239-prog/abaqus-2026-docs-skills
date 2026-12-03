# Chapter 021: Connector Elements / Connector Element Behavior

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Connector Behavior、Connector Elastic Behavior、Connector Damping Behavior、Connector Functions for Coupled Behavior、Connector Friction Behavior、Connector Plastic Behavior、Connector Damage Behavior、Connector Stops and Locks、Connector Failure Behavior、Connector Uniaxial Behavior

## 核心要点
连接行为在连接器的可用相对运动分量上定义类材料响应：弹性、阻尼、摩擦、塑性、损伤、止动（stop）、锁定（lock）、失效与单轴加载/卸载。本章是连接器动力建模的核心参考，查每种行为的定义规则、组合限制与关键字结构。

## 关键概念
- **行为只能定义在可用分量上**；多数行为（弹性、阻尼、stop、lock、摩擦）互相并联求和；塑性必须与弹性/刚性行为串联定义；损伤可只退化弹塑性响应或整个动力响应；失效作用于整体。
- **参考长度/角度（`*CONNECTOR CONSTITUTIVE REFERENCE`）**：弹簧零力的位置（每分量一个，角度用度）；预压缩/预拉伸弹簧 = 线性刚度 + 非零参考长度。Abaqus 不计预压/预伸储存的能量。
- **表格数据**：默认常量外推（可能零刚度导致收敛困难），可改线性外推；Explicit 默认把表格正则化为等间距（容差默认 0.03），可关闭；率相关数据默认线性速率插值，Explicit 可选对数插值并用率滤波因子（默认 0.9）抑制高频振荡。
- **时间积分（Explicit）**：运动学约束/stop/lock/驱动一律隐式；本构行为默认隐式（不影响稳定步长），软弹簧可改显式。

## 命令与 API（行为要点）
- **弹性**：非耦合线性 Fi = Dii·ui（可依赖频率[Standard]/温度/场变量）；耦合对称刚度矩阵只输上三角；Standard 允许非对称矩阵（液膜轴承转子动力用），不检查稳定性；非弹性 F(u) 非线性表。刚性类（rigid-like）行为用自动刚性弹簧把可用分量变刚（Standard 取周边单元平均刚度的 10 倍，无法计算时取大默认值；Explicit 基于 Courant 刚度启发式）；刚性分量与激活的 stop/lock/指定运动同向时 Standard 会过约束。
- **阻尼**：粘性 F = C·v（线性/非线性、耦合矩阵、非对称均可）；结构阻尼（复刚度）仅支持 nondiagonal 阻尼的稳态动力/模态瞬态步。准静态中相对速度 = 位移增量/时间增量。其他线性摄动步忽略连接器阻尼。
- **摩擦**：Φ = P(f) − μ·FN；stick 当 Φ<0，slip 时摩擦力 = μ·FN。FN = 接触力量度（derived component）+ 自平衡内接触力/矩（压装等，可随累计滑移衰减以模拟磨损）。两种方式：**预定义**（按连接类型给几何参数，如 HINGE 需销半径 Rn、摩擦臂 Re、搭接长 L；CYLINDRICAL 需 R；PLANAR 需 R；SLOT/SLIDE-PLANE 无几何参数）与**用户自定义**（potential + derived component）。每行为定义最多 1 个预定义摩擦、1 个耦合用户摩擦；各分量空间不重叠时可多定义。Standard 中 μ>0.2 自动启用非对称求解器。stick 刚度可指定，默认按允许弹性滑移自动算。线性摄动步中不允许滑移。输出：CSF/CSFC、CNF/CNFC、CASU/CASUC、CIVC。
- **塑性**：屈服函数 f = P(f) − σy ≤ 0；关联流动法则。类比金属塑性：力↔应力、本构运动↔应变、塑性相对运动↔塑性应变。硬化：理想塑性、各向同性（表格或指数律）、随动（直接给 C、γ，或由稳定循环试验数据标定；γ 必须常量）、组合等向/随动（最多各 1 个硬化定义）。耦合塑性需用户定义 potential（quadratic/elliptical/maximum norm）；potentials 含 ≥2 项时可用 mode mix ratio（−1..1）做硬化/损伤依赖。刚性塑性技巧：用 CARTESIAN+刚性行为代替 SLOT，以便在"约束"方向定义塑性/损伤。每分量最多 1 个塑性定义；耦合塑性最多 1 个。
- **derived components**：用户自定义合力/方向 g = Σ项（norm 型 √Σ(sᵢaᵢ)² / direct sum / Macauley 和），用于摩擦法向力与塑性屈服；norm 项不能与 direct sum 项混用。
- **损伤**：F_i = (1−d)·F̄_i，d 从 0 单调增至 1（完全失效，默认删除单元，可指定最大退化值保留单元）。起始判据三类：力（上下限，输出 CDIF）、塑性运动（CDIP，可依赖等效塑性速率与 mode mix ratio）、本构运动（CDIM）。演化：能量耗散或运动-based（线性/指数/表格）。默认只退化弹/刚（塑）响应，摩擦/阻尼/stop 不受影响；显式指定受影响分量则退化全部响应。纯弹性连接器损伤只能单向（拉/压一经启动不反向）。线性演化律只在（刚）弹性+理想塑性时严格线性；Standard 与 Explicit 的线性衰减定义不同（力 vs 损伤变量）。
- **Stops / Locks**：stop 为可用分量的位置上下限不等式约束；lock 判据可基于力/矩（用 CTF）、位置，Explicit 还可基于速度（安全带应用），可依赖温度/场变量；判据满足时默认锁定全部分量，也可只锁选定分量。动力分析中锁定会引入大加速度。大位移分析中 stop 附近需小增量防穿透跳变。输出 CSLSTi（0/1）、CRF。
- **失效**：对选定分量给力/矩（或位置）限值；满足后默认释放全部分量（也可仅释放单个可用分量）；Explicit 可基于约束分量。Standard 中建议给释放分量加粘性阻尼防收敛问题。
- **单轴行为（uniaxial）**：每分量独立定义拉伸/压缩的加载/卸载曲线；三类加载行为（非线性弹性、损伤弹性、带永久变形的弹塑性）×五种卸载定义（interpolated / quadratic / exponential / combined / shifted）按 Table 1 组合；未定义某方向则该方向零刚度；不给变形方向时视为对称非线性弹性。率相关模型给不同变形速率的曲线，用粘塑性正则化防止力跳变（建议参数 η1≈0.1、η2≈0.001、p≈1）。

## 参考表

| 输出变量 | 含义 |
| --- | --- |
| CTF | 连接器总力/矩（含约束+本构） |
| CSF / CSFC | 摩擦力 / 耦合摩擦标量 |
| CNF / CNFC | 法向（摩擦产生）力 |
| CASU / CASUC | 累计滑移 |
| CSLSTi | 分量 i 是否被 stop/lock（0/1） |
| CRF | stop/lock 反力 |
| CUPEQ / CUPEQC | 等效塑性相对运动 |
| CDIF / CDIP / CDIM | 力/塑性运动/本构运动损伤起始接近度 |

## 常见误区
- **在内在约束分量上定义塑性/损伤**：不允许；改用 CARTESIAN+刚性行为的"假约束"方案。
- **串/并联用错**：同一行为需"先 stop 后弹塑"或"只让阻尼退化"时，必须用两个串联/并联连接器。
- **表格默认常量外推导致零刚度**：超出数据范围需线性外推。
- **线性摄动中指望摩擦滑移/塑性**：摄动步中不允许，行为以基态线性化。

## 要点速记
1. 行为只作用于可用分量，先确认连接类型的可用分量清单。
2. 预紧弹簧用线性刚度+参考长度/角度，不要硬凑非线性曲线。
3. 摩擦优先用预定义参数；不满足再写 derived component + potential。
4. 耦合塑性/损伤必须配 connector potential。
5. Explicit 中连接器默认隐式积分，软弹簧才考虑显式。
6. 失效/锁定默认释放/锁定全部分量，需要选择性释放时显式指定分量。

## 关联
- **ch017–ch020**：连接单元与连接类型（可用分量的来源）。
- **外部概念**：金属塑性模型（Classical Metal Plasticity）、摩擦行为（Frictional Behavior）、安全带分析示例。
