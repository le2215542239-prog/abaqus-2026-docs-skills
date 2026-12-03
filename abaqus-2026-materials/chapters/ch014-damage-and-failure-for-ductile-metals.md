# Chapter 014: Progressive Damage and Failure / Damage and Failure for Ductile Metals

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Damage and Failure for Ductile Metals、Damage Initiation for Ductile Metals、Damage Evolution and Element Removal for Ductile Metals

## 核心要点
延性金属渐进损伤：断裂类起始判据（ductile/shear/Johnson-Cook/Hosford-Coulomb）、板料颈缩判据（FLD/FLSD/MSFLD/M-K）、网格无关的演化律（等效塑性位移或断裂能）与单元删除控制。金属断裂、板料成形极限、结构撕裂预测时查阅。

## 关键概念
- **两类断裂机制**：空洞形核-长大-汇合（ductile fracture）与剪切带局部化（shear fracture），对应不同判据形式；判据满足时对应输出变量 ≥1.0；多判据独立评估，未配演化律的判据仅输出（inactive）。
- **ductile 判据**：ε̄_D^pl(η, ε̇^pl)，η=−p/q 应力三轴度；ω_D=∫dε̄^pl/ε̄_D^pl≥1 起始；可加 Lode 角依赖 f(θ̄)。
- **Johnson-Cook 判据（Explicit）**：ε̄_D^pl=[d₁+d₂exp(d₃η)][1+d₄ln ε̇*][1+d₅θ̂]（注意 d₃ 符号与原始文献相反）；熔化/转变温度应与塑性定义一致。
- **Hosford-Coulomb 判据**：Mohr-Marcadet 模型，含 Lode 参数与 Hosford 指数 a（a→0 或∞→Tresca，a=1 或 2→Mises）；c 为单轴拉伸断裂应变；d 控制三轴度影响；n 为硬化指数。
- **shear 判据**：ε̄_S^pl(θ_s, ε̇^pl)，θ_s=(1−k_sη)/2 剪切应力比（铝 k_s≈0.3）。
- **非线性累积**：变形路径非线性时用幂律累积（累积指数 n），ductile/shear/HC（两者）与 JC（Explicit）可用。
- **板料颈缩判据**：FLD（主应变空间成形极限曲线）、FLSD（应力空间）、MSFLD（应变路径无关化，用厚度中面应变评估、弯曲加载不适用）、M-K（Explicit，数值预测颈缩，考虑变形历史）；均限 plane stress/shell/continuum shell/membrane 单元；Explicit 中 α（主应变率比）按累积塑性应变阈值 Δε̄^pl（默认 0.002）周期更新并可选时间过滤（默认 ω=1 不过滤）。
- **演化律两度量**：等效塑性位移 ū^pl（ū^pl=L·ε̄^pl，L 特征长度）或断裂能 G_f（Hillerborg）；û^pl 依赖单元尺寸，不能作材料参数。演化形式：tabular / linear / exponential。
- **多机制合成 D**：可选部分机制按乘法合成 d_mult=1−Π(1−dᵢ)，再与其余取最大 D=max(d_mult, dⱼ)。
- **退化与删单元**：σ=(1−D)σ̄ 标量退化；默认失效即删单元；关闭删除时 D≤D_max（默认 0.99，保留 1% 残余刚度）；Explicit 三维应力状态体积刚度仅负压力（静水拉伸）下退化（类流体）；一维应力状态（truss/rebar/gasket cohesive）仅拉应力退化。

## 命令与 API
- 起始判据输出：`DMICRT`（全部分量）、`DUCTCRT`、`JCCRT`(E)、`SHRCRT`、`FLDCRT`、`FLSDCRT`、`MSFLDCRT`、`MKCRT`(E)、`HCCRT`、`ERPRATIO`（MSFLD 的 α）、`SHRRATIO`（θ_s）；配演化律后输出值上限为 1。
- 演化/状态输出：`SDEG`（总刚度退化 D）、`STATUS`、`STATUSMP`(E)。
- `VUCHARLENGTH`：自定义特征长度（Explicit），缓解大长宽比单元的方向性网格敏感。
- Standard 收敛手段：viscous regularization（黏性损伤变量 dv，黏性系数 μ 为松弛时间；μ 远小于特征时间增量时不影响结果）；延性演化模型 Jacobian 非对称——建议启用非对称求解器。
- 初始条件：初始等效塑性应变/初始应力用于初始化 ω_D、ω_S（假定线性应力路径）；MSFLD 需初始塑性应变张量确定初始 α。

## 常见误区
- **û_f^pl 或 G_f 给 0**：瞬时失效，应力骤降引起动态失稳——不推荐。
- **继续用应力-应变曲线定义软化段**：强烈网格依赖；必须转应力-位移（特征长度）或断裂能。
- **大长宽比单元**：断裂方向未知使特征长度定义引入残余网格敏感，建议单元长宽比近 1。
- **MSFLD/FLD 用于弯曲主导失效**：判据按厚度中面应变评估，弯曲失效应用 ductile/shear。
- **rebar 单元配损伤基体**：rebar 贡献独立，须单独给 rebar 损伤定义才退化；默认删除要求同一积分位置基体+rebar 全部截面点退化。
- **传热分析中期望损伤影响热属性**：热属性不受刚度损伤影响，直到单元删除才移除热贡献。

## 要点速记
1. 三轴度主导的体件断裂用 ductile/JC/HC；剪切断用 shear；板料用 FLD 系/M-K。
2. 非比例加载历史启用非线性累积（幂律）。
3. 演化律按 G_f 给定时，linear 形式仅在起始后理想塑性假设下严格耗能等于 G_f。
4. Standard 软化分析常备：viscous regularization + 非对称求解器。
5. 不希望删单元时关闭删除并设 D_max（默认 0.99）。
6. 判据可与 permanent set、PRF 模型组合（ductile/shear/HC，Explicit 加 JC）。

## 关联
- **ch013**：四要素总框架。
- **ch010**：Mises/Hill/JC/Drucker-Prager 塑性（判据的搭档）；动态失效模型对比。
- **ch015**：纤维复合材料损伤。
- **ch002**：单元删除规则与 STATUS/STATUSMP。
- **外部概念**：Hillerborg 断裂能、MMC 准则、Marciniak-Kuczynski 理论。
