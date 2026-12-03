# Chapter 007: Contact Property Models / Mechanical Contact Properties

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Mechanical Contact Properties、Contact Pressure-Overclosure Relationships、Contact Damping、Contact Blockage、Frictional Behavior、User-Defined Interfacial Constitutive Behavior、Interaction of Debonded Surfaces、Contact Cohesive Behavior、Contact Wear、Thermal Contact Properties、Electrical Contact Properties、Pore Fluid Contact Properties

## 核心要点
本章是全部接触属性模型（法向、摩擦、阻尼、cohesive、磨损、热、电、孔隙流体、用户自定义）的总参考。为 surface interaction 选模型、定参数时查本章。

## 关键概念
- **Hard contact（默认法向）**：不接触不传压、约束处不穿透（严格或近似，取决于执行方法）、接触压力无上限、压力降零即分离、不传拉应力。
- **Softened contact**：linear（给斜率 k）、tabular（p-h 数据对递增，h₀ 为零压过盈，超范围按末斜率外推）、exponential（给 c₀、p₀；Explicit 可给刚度上限 kmax，默认 kinematic=∞、penalty=默认罚刚度）、几何缩放默认刚度（仅 Explicit general contact）。node-based 面/GAP/ITT 用"力-过盈"；beam secondary 面 Standard 用力/长度，Explicit general contact 用力/面积。
- **No separation**：接触后法向不再分离；常与 rough friction 组合成完全粘结。Explicit 中与 softened 组合时延伸出拉伸段（exponential 与 scale-factor 关系不可用）。
- **Coulomb 摩擦（默认无摩擦）**：τcrit=μp；μ 可依赖于滑移率、p、平均温度、场变量；或直接给静/动摩擦系数+指数衰减 μ=μk+(μs−μk)e^(−dc·γ̇)（仅各向同性）。τmax 剪应力上限（建议上限 σY/√3）；rough friction（μ=∞）禁止滑移。anisotropic：Explicit 用 surface 属性方向偏好因子 ϵ（临界剪应力椭圆），Standard 用 μ1/μ2。
- **摩擦约束执行**：Standard 默认 penalty stiffness 法（允许弹性滑移 γcr=0.005×特征面尺寸，Ff=0.005 可改）；可选 Lagrange multiplier（精确 stick，仅 fretting 等关键场合值得）；Explicit contact pair 默认 kinematic，general contact 恒 penalty。
- **Surface-based 摩擦系数（仅 Explicit）**：界面 μ=√(μA·μB)+ϕ·min(μA,μB) 型组合规则，默认 ϕ=0.3；可被传统 property assignment 覆盖。
- **Contact damping**：Standard 仅法向、系数随间隙变化；Explicit 接触时常数，可给压力/速度系数或临界阻尼分数（默认 0.03，tangent fraction 默认 Standard 0.0 / Explicit 1.0；hard kinematic 无阻尼）。Explicit 中影响稳定时间增量。
- **速率滤波（仅 Explicit）**：依赖滑移率/分离率的属性用滤波速率（默认滤波因子 0.9），表格速率依赖默认对数插值；Standard 不滤波、线性插值。

## 命令与用户子程序
- 摩擦跨步修改：Standard 用 `*CHANGE FRICTION`（amplitude 须 tabular/smooth step、0–1 单调、step time、相对值）；Explicit 为 history data。
- 用户子程序：**UINTER**（Standard）、**VUINTER**（Explicit contact pair）、**VUINTERACTION**（Explicit general contact）——取代全部内置界面模型，不可与其他接触属性并存；须自判接触状态；Standard 需提供 Jacobian（非对称时用非对称求解器）；标志 LOPENCLOSE（0 open/1 closed/−1 未用）、LSTATE、LSDI（=1 触发 severe discontinuity iteration）、LPRINT。Explicit 中须用 penalty 执行；默认 tracking thickness=∞。摩擦专用：FRIC / VFRIC / VFRICTION（通用）、FRIC_COEF / VFRIC_COEF（仅系数，保留收敛启发式；VFRIC_COEF 仅 general contact）。热导 GAPCON、电导 GAPELECTR。

## Cohesive 接触行为（重点）
- 定义在 surface interaction 内；linear elastic traction-separation + 可选 damage（initiation + evolution）。默认刚度=接触罚刚度（罚刚度缩放时同步缩放）；可 uncoupled（Knn,Kss,Ktt）或 fully coupled 刚度矩阵。
- **适用范围**：Standard general contact（全部 formulation）与 contact pair（仅 node-to-surface）；Explicit 仅 node-to-face 与圆 beam 边的 edge-to-edge；不能用于 CEL。
- **Initiation 准则**（任一，1.0 即满足，纯压缩不触发）：max stress、max separation、quadratic stress、quadratic separation；输出变量 CSMAXSCRT/CSMAXUCRT/CSQUADSCRT/CSQUADUCRT。无 evolution 时仅作评估输出。
- **Evolution**：标量损伤 D：0→1；有效分离 δm=√(⟨δn⟩²+δs²+δt²)；按有效分离（linear/exponential/表格 D）或按断裂能 Gc（linear/exponential；mode mix 可用表格、power law、BK 准则）。卸载恒线性回原点。Standard 可用 viscous regularization 改善收敛（能量入 ALLCD）。
- **粘结规则**：默认仅初始接触的约束粘结；可限制子集、可 rebond、可"首次接触粘结"（Standard general contact 不支持）；接触后新约束晚一个增量激活 cohesivity。与 regular contact 的共存：法向正压时 p-h 关系仍在（stiff permanent 粘结除外）；切向未损伤=纯 cohesive，损伤累积期=cohesive+摩擦加权，完全破坏=仅摩擦。
- **与 tie 的比较**：可替代 surface-based tie 做永久粘结（可用接触输出、可避免过约束数值问题），但不约束转动自由度。初始接触状态至关重要——初始小间隙会初始化为 unbonded（见 ch008）。
- Explicit 中可用 VCCT 判据模拟脆性裂纹扩展（不能与 damage 型 traction-separation 同用，可与 cohesive 单元并用）。

## Contact Wear（Archard）
- 磨损率∝磨损系数×接触应力×滑移率；四个变体（无量纲/集总系数 × 是否显含摩擦系数）；系数可依赖磨损距离、p、温度、场变量。磨损距离仅作为接触穿透的节点偏移（滞后一增量），不改底层单元；大磨损用 Explicit ALE（默认每 10 增量把磨损转为网格运动）。
- 支持：Standard general contact + contact pairs（补充 formulation edge/vertex 不累积磨损；线性摄动步不累积；steady-state transport 特殊处理见 ch001）；Explicit 仅 general contact + solid 元素；analytical rigid 面不支持。
- 大循环数策略：Explicit 直接把系数乘 N；Standard 用 `*STEP CYCLING`（初始批大小、最大增量磨损目标、停止条件）；输出 CWEAR。

## 热 / 电 / 孔隙流体（简表）
| 模型 | 要点 |
|---|---|
| Thermal conductance k | q=k(θA−θB)；默认闭合=大 k、张开=0；可分别给 k(p)（闭合，从 p=0 起表）与 k(d)（张开，≥2 点，末点后=0）；可依赖平均温度/质量流率/场变量；对流用 k(ṁ)；Standard 子程序 GAPCON；k 强温依赖时用非对称求解 |
| Gap radiation | q=C[(θA−θZ)⁴−(θB−θZ)⁴]，C=σF/(1/εA+1/εB−1)；需给绝对零 θZ 与 Stefan-Boltzmann σ；view factor F(d) ≥2 点从 d=0 起；接触时辐射仍在 |
| Gap heat generation | 摩擦耗散/电流耗散转热：份额 η（默认 1.0）、分配因子 f（默认 0.5 两面均分）；用 UINTER/VUINTER/VUINTERACTION 时全部关闭需自补；输出 SFDR/SJD 系列 |
| Electrical conductance σg | J=σg(φA−φB)；规则同热导（p/d/温度/场变量；电解质还依赖离子浓度 DOF 32）；子程序 GAPELECTR；另有离子/物种扩散（DOF 33/34）流 qn 与间隙变化流 qg |
| Pore fluid | 两侧均有孔压 DOF 才生效（否则视为不渗透，接触压力含孔压贡献但摩擦只用有效压力）；qn 跨界面流 + qg 间隙变化流（稳态=0）；默认无限渗透（连续孔压），或给 k(p,θ̄,场变量)；指定 k 后恒 direct 执行；默认间隙截止=特征单元长度 |

## 常见误区
- **隐式动力冲击用 softened**：Standard 不再用冲击算法（变弹性碰撞），易"chattering"导致小增量。
- **Explicit penalty 高刚度**：稳定时间增量随刚度增大而减小；可用 contact mass scaling 缓解；kinematic 不受影响。
- **Explicit 含 node-based 面的热接触**：Standard 完全耦合分析中 node-based 面不传热不产热；Explicit 每节点面积恒 1.0。
- **接触对壳顶面传热**：contact pair 中 shell 热接触只走 NT11（底面），顶面接触会非物理传热——改用 general contact。
- **node-based 面 + 可选剪应力上限（Explicit）**：不允许。
- **热/电模型用于远距离面**：为接触或近距设计，远距离不准确且拖性能。
- **多温度自由度壳**：element-based 面选最近侧温度 DOF，node-based 面恒选第一个。

## 要点速记
1. 法向默认 hard；仅在确有软层或数值需要时才 softened，并选对 p vs 力的单位约定。
2. 摩擦默认无；改变量摩擦/弹性滑移用 amplitude（单调 0–1）；关键 stick/slip 分辨才上 Lagrange。
3. cohesive 替代 tie 做永久粘结可拿界面应力输出；要损伤就 initiation+evolution 成对定义。
4. cohesive 前先保证初始接触状态正确（初始间隙=unbonded）。
5. 磨损先确认求解器/formulation 支持范围；长寿命磨损用 step cycling 或系数放大。
6. 用户子程序（UINTER 系列）接管全部界面行为，接触状态与 SDI 由你负责。
7. 热、电、孔流属性都塞进同一 contact property definition，按分析类型取用。

## 关联
- **ch003–ch006**：属性指派到 general contact / contact pair 的语法。
- **ch008**：接触初始化（cohesive 初始粘结状态、穿透解决）。
- **ch009 / ch010**：约束执行方法（direct/penalty/augmented/kinematic）。
- **ch014**：GAP/DGAP/ITT 元素共用 softened/阻尼/热模型。
- **外部概念**：VCCT/LEFM、CZone（Explicit 层合压溃）、pressure penetration 流体穿透载荷、cohesive elements（厚度型替代）。
