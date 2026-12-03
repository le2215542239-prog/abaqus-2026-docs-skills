# Chapter 45: Creating and analyzing a model using the Abaqus/CAE modules（33/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Optimization module toolbox / About design responses、objective functions、constraints、geometric restrictions、stop conditions、optimization processes、tasks / Viewing and troubleshooting an optimization / Creating an optimization task / Shape optimization 配置（Basic、Advanced、Durability、Mesh Smoothing Quality）/ Sizing optimization 配置（Basic、Convergence、Perturbation、Thickness、Advanced）/ Topology optimization 配置（General：Basic、Density、Convergence、Perturbation、Advanced；Condition-based stiffness：Basic、Advanced）

## 核心要点
本章覆盖 Optimization module 的概念体系与 optimization task editor 各标签页配置：design responses、objective functions、constraints、geometric restrictions、stop conditions、optimization processes，以及 topology（general 与 condition-based）、sizing、shape 优化的 basic/advanced 设置。创建优化任务、调收敛与算法参数时查阅。

## 关键概念
- **Optimization task**：优化的完整定义（design responses、objectives、constraints、geometric restrictions）；运行时由 Job module 的 **optimization process** 引用并迭代求解。
- **Design response（设计响应）**：优化的输入，与模型某区域关联的单一标量，可关联特定 step 或 load case。来源：直接读 output database（刚度、应力、特征频率、位移），或由 Optimization module 从节点位置/单元布局计算（重量、质心、惯性）。
- **Objective function（目标函数）**：引用一个或多个 design response；多响应时求和，可设 weighting factor（默认 1.0，改动会显著影响最终设计）。
- **Constraint（约束）**：限制单个 design response 的值（不可组合多响应）；满足约束优先于目标函数的最小/最大化——算法先满足约束再优化目标。condition-based topology/shape 优化只允许 volume 约束（等于固定值或初始值的分数）；general topology 优化可选除 Kreisselmeier-Steinhauser 特征频率响应外的任意 design response，且支持 <、>、= 固定值或初始值分数。
- **Geometric restriction（几何限制）**：独立于优化的制造/几何约束，如 frozen region（不可去除材料的区域）、防倒扣/可脱模、轴承面直径不可变。
- **Stop condition（停止条件）**：global 定义最大迭代数；local 在到达局部极小（或极大）时结束。
- **Kreisselmeier-Steinhauser formula**：用单一公式聚合评估多个特征频率的 design response 公式；使用它时无需 mode tracking，但不能作为 general topology 优化的约束。

## 命令与 API（GUI 操作路径）
- **创建任务**：Optimization module → Create Optimization Task（optimization task editor）；工具可从主菜单或 Optimization module toolbox 访问。
- **查看结果**：Optimization Process Manager 中点结果查看按钮。每个 design cycle 生成一个 .odb，存于 jobname\SAVE.odb 目录；须先合并为单个 ODB 才能在 Visualization module 查看——合并后每个 design cycle 为一个 frame，用 Step/Frame dialog 逐帧查看，可做 time history 动画；topology 优化可开 translucency 观察内部单元去除。
- **约束 history 输出**：volume design response 的 history 输出恒为初始值的分数，其余 design response 输出绝对值。

### Optimization task editor 标签页速查

| 任务类型 | 标签页 | 关键字段与默认 |
| --- | --- | --- |
| Shape | Basic（mesh smoothing） | 优化修改表面节点时自动对内层节点做 mesh smoothing 以防表面单元畸变；仅 triangular/quadrilateral/tetrahedral 单元参与 smoothing；开始优化前网格质量要好（尤其形状将变化的区域） |
| Shape | Advanced | 算法：General optimization (sensitivity-based) 或 Condition-based optimization（默认，应变能目标 + 体积约束）；Growth scale factor 与 Shrink scale factor（默认 1.0；>1 加速、<1 减速；接触区域可输负值反向——高应力区收缩、低应力区生长）；shape vectors 每 cycle 更新（默认，网格质量更好）或仅首 cycle 后固定；step size 由节点最小允许位移（默认）或平均位移决定；midside node 插值：Linearly by position（默认）或 By optimization displacement of corner nodes（防单元弯曲时选）；Edge length for movement vector（默认 5.0，大值=更大平滑半径）；Max. influence radius for equivalent stress 应力滤波（最大影响距离 + 曲率系数默认 0.2 + 距离权重）；Equality constraint tolerance（体积约束收敛容差，默认 0.001）；General 模式可勾 Use Abaqus sensitivities when possible 与 Use Group Operator when possible（>5000 单元/节点大组加速） |
| Shape | Durability | 在优化环内挂 durability solver；需启用 durability analysis、配置 solver，并创建 damage design response 作为目标（最小化关键区域最大损伤）；避免静力峰值应力区与损伤峰值区不一致导致耐久性下降 |
| Shape | Mesh Smoothing Quality | Target mesh quality：Low（默认）/Medium/High（tet 多时可能需 High）；可关目标质量算法；Report poor quality elements；Report solver quality criteria violation（可选遇到劣质单元即停止优化便于排错）；Convergence level（默认 Low）；geometric restrictions 应用频率（默认 Low）；Local gradient 策略的 Feature recognition angle（默认 30°） |
| Sizing | Basic | 是否 freeze 载荷/边界条件区域（推荐冻结，防被优化去除，稳定并减少迭代） |
| Sizing | Convergence | 开始检查收敛的迭代（默认 4）；判据满足方式（默认两个判据都满足）；目标函数变化判据（默认 0.001）；单元厚度平均变化判据（默认 0.005，厚度是 sizing 的设计变量） |
| Sizing | Perturbation | 跟踪的特征模态数（默认 5 个最低频率）；可将特征频率下限设为首次迭代目标频率的 25% 以避免跟踪过多局部低频模态；用 K-S 公式时无需 mode tracking；模型须有不少于跟踪数的特征频率输出请求；可选跟踪区域 |
| Sizing | Thickness | Thickness update strategy（method of moving asymptotes，默认 Normal；响应敏感难满足约束时选保守速率，激进速率可能不稳定）；Maximum change per design cycle |
| Sizing | Advanced | Use Abaqus sensitivities when possible；Use Group Operator when possible |
| Topology (General) | Basic | freeze 载荷/边界条件区域（推荐） |
| Topology (General) | Density | Density update strategy（默认 Normal，敏感时选保守）；初始相对密度：Optimization product default（体积为约束时按约束精确计算；体积为目标时每单元 50%）或 Specify（0.0 < 密度 ≤ 1.0，仅体积为目非标约束时用；>0.5 配合体积约束可稳定非线性/接触问题）；Minimum density（>0.0）、Maximum density（≤1.0，不建议改上界）、Maximum change per design cycle |
| Topology (General) | Convergence | 与 sizing 相同结构：默认第 4 次迭代起查、两判据都满足、目标函数变化 0.001、单元密度平均变化 0.005（密度是 topology 的设计变量） |
| Topology (General) | Perturbation | 同 sizing Perturbation；默认跟踪全模型节点模态，大模型可限定区域（表面或集中/刚性质量点）提升性能 |
| Topology (General) | Advanced | General optimization 算法；Delete soft elements in region（移除只剩软邻居的软单元，非线性模型推荐；需要时会重新激活）；可限定只删有软邻居的孤立软单元（邻域半径按 Average edge length 或自定值）；删除方法：Favor continuity (Standard)（保硬单元岛连续性，输入 Relative material density threshold）、Favor continuity (Aggressive)（不顾连续性）、Maximum shear strain、Minimum principal strain、Maximum elastoplastic strain、Volume compression（相对体积 = 变形体积/原体积，低于阈值且受压则删），各配相应阈值；配合 Conservative density update + 每 cycle 小密度变化可提高精度 |
| Topology (Condition-based stiffness) | Basic | freeze 载荷/边界条件区域（推荐） |
| Topology (Condition-based stiffness) | Advanced | Condition-based optimization 算法；属性修改速率：Very small / Small / Moderate / Medium / Large（自动算 design cycle 数）或 Dynamic（自定最大 cycle 数，最小 10、默认 15；减 cycle 数可能改变桁架构型但不影响总刚度）；首 cycle 删除体积（百分比或绝对值，默认去除优化区域体积的 5%；低应力大面积模型可加大加速，过大会导致失败或结构粗糙） |

## 代码示例
本章为 GUI 操作指南，无代码示例。

## 参考表
- **优化结果查看行为差异**：Visualization module 的显示取决于 ODB 来自 topology、shape、sizing 还是 bead 优化；topology 可看单元逐步去除与应力/变形变化（translucency 看内部空洞）；shape 可看表面节点位置增量变化。（提取文本中 bead 优化相关页面未包含，该处内容在本章提取文本中缺失。）
- **condition-based vs general（topology/shape）**：condition-based 固定"应变能目标 + 体积约束"，约束只能是体积（等式）；general 可自由组合目标与约束（约束支持不等式），但 K-S 特征频率响应不能作约束。

## 常见误区
- **用 weighting factor 平�

衡目标时不做试验**：权重对最终设计影响显著，且主导响应会随优化进程变化。
- **scale factor 调大求快**：过大导致网格质量恶化、单元坍塌、无法收敛；前几轮迭代表面节点变化小（如细密网格）才考虑加大。
- **初始密度乱设**：Specify 初始密度仅推荐在体积是目标而非约束时使用；改密度上界不推荐。
- **形状优化前网格质量差**：优化只 smoothing tri/quad/tet，其他单元被忽略；差网格会导致分析提前终止、优化中断（可用 Report solver quality criteria violation 并让优化停止来定位）。
- **忘记特征频率输出请求**：跟踪 N 个模态要求模型输出请求至少包含 N 个特征频率。

## 要点速记
1. 约束满足优先于目标优化；condition-based 优化只能加体积约束。
2. 载荷/边界条件区域建议 freeze，稳定优化并减少迭代。
3. sizing 的设计变量是单元厚度，topology 是单元相对密度；收敛判据默认 0.001（函数变化）/0.005（变量平均变化），第 4 次迭代起查。
4. 先用默认 scale factor（1.0）与默认质量设置（Low）跑一轮，再按结果逐步调。
5. 优化各 design cycle 的 ODB 须先合并才能在 Visualization module 逐帧查看。
6. General (sensitivity-based) 模式下勾 Use Abaqus sensitivities 与 Use Group Operator 提升性能。

## 关联
- **ch044**：Optimization module 入门（模块进入/退出、模块职责）与 Optimization Process Manager。
- **外部概念**：method of moving asymptotes、Kreisselmeier-Steinhauser formula、Tosca/Abaqus 优化求解器、adaptivity process。
