# Chapter 008: Structural Elements / Beam Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Beam Modeling、Choosing a Beam Cross-Section、Choosing a Beam Element、Beam Element Cross-Section Orientation、Beam Section Behavior、Using a Beam Section Integrated during the Analysis、Using a General Beam Section、Beam Element Library、Beam Cross-Section Library

## 核心要点
梁单元是三维连续体的一维近似：轴向拉伸+弯曲+（空间）扭转，Timoshenko 型还有横向剪切变形。基本假设：截面在自身平面内不变形（几何非线性中允许均匀面积变化）。本章覆盖细长/厚梁选择、截面库、截面定向、截面行为两种定义方式、hybrid 与 pipe 单元。

## 关键概念
- **适用判据（slenderness）**：截面尺寸远小于轴向典型尺寸（支承间距、截面突变间距、关注振型波长）。均质材料：截面尺寸 < 轴向尺寸 1/15 时剪切柔度可忽略（用 Euler-Bernoulli）；< 1/8 时 Timoshenko 有效，超过则一维近似失效。
- **截面不变形假设的失效**：非实体截面（管、I、U）大弯曲/大轴力下可能截面塌陷（section collapse），梁理论预测不到；薄壁弯管比梁理论软得多——改用壳或 Standard 的 elbow 单元。
- **Euler-Bernoulli（细长）梁**：`B23`、`B23H`、`B33`、`B33H`，仅 Standard；不考虑横向剪切；三次插值（分布载荷/振动分析准）；小应变大转动；不能用于约 180° 级超大转动与扭转稳定问题；consistent 质量；压力载荷刚度不含。
- **Timoshenko（剪切柔性）梁**：`B21`、`B22`、`B31`、`B31OS`、`B32`、`B32OS`、`PIPE21/22/31/32` 及 hybrid；厚/细梁均可；可大轴向应变；扭转引起的轴向应变假设为小。
- **Open-section 翘曲梁（`B31OS`/`B32OS`，仅 Standard）**：每节点增加翘曲幅值 w 为 DOF 7；薄壁开口截面扭转时翘曲约束显著影响扭转刚度；其它梁单元假设翘曲自由、忽略翘曲轴向应变，薄壁开口截面扭转行为表达不足。交点处翘曲幅值一般须用独立节点+适当约束（加固节点 DOF 7 全约束）。
- **Hybrid 梁（尾 H，仅 Standard）**：轴力与横向剪力作主变量；用于几何非线性大转动且轴向/剪切极刚（悬架连杆、长缆）；更贵但大转动时收敛更快。附加变量：线性 2 个、二次 4 个、三次 3 个。
- **Pipe 单元**：空心圆截面，计入内/外压引起的环向应力→截面拉压屈服不对称。薄壁公式（环向应力常数、忽略径向应力，两产品，1 点穿厚积分）；厚壁公式（仅 Standard，Lamé 方程算环向+径向应力分布，二维积分规则）。附加变量：薄壁线性 1/二次 2（环向应变）；厚壁线性 2/二次 4（环向+径向应变）。

## 单元库（DOF：平面 1,2,6；空间 1–6；OS 加 7）
| 空间梁 | 说明 |
| --- | --- |
| `B31`、`B31H(S)` | 2 节点线性 Timoshenko；接触类问题（铺管、钻柱）首选 |
| `B32`、`B32H(S)` | 3 节点二次 Timoshenko |
| `B33(S)`、`B33H(S)` | 2 节点三次 Euler-Bernoulli |
| `PIPE31`、`PIPE31H(S)`、`PIPE32(S)`、`PIPE32H(S)` | 空间管单元 |
| `B31OS(S)`、`B31OSH(S)`、`B32OS(S)`、`B32OSH(S)` | 开口截面翘曲梁（DOF 7） |
| 平面梁 | `B21`、`B21H`、`B22`、`B23(S)`、`B23H(S)`、`PIPE21`、`PIPE22`（命名示例 `B21H`） |

- 质量公式：线性 Timoshenko 默认 lumped；Standard 二次 Timoshenko 默认 consistent（动态中 1/6, 2/3, 1/6 lumped）；Explicit 二次用 1/6, 2/3, 1/6 lumped；Standard 可选 McCalley-Archer consistent 质量阵。
- 转动惯量：默认精确（各向异性+位移-转动耦合）；可选各向同性近似（Explicit 中缩放弯曲惯量以最大化稳定时间增量）。Standard 自动稳定化的 static 步恒用各向同性。几何非线性瞬态动力+精确惯量→Jacobian 非对称，建议非对称求解器。Explicit 中用梁建板状结构（两方向惯量比 >1000）时精确惯量会急剧缩小稳定时间增量，建议各向同性近似或改壳。

## 截面类型（Beam Cross-Section Library）
- 实体：circular、rectangular、trapezoidal（弯曲时平面保持平面；扭转用 St. Venant 翘曲理论构造单剪应变分量；非圆截面大非弹性扭转时精度受限）。
- 闭口薄壁：box、hexagonal、pipe（抗扭强、翘曲忽略；预定义截面只能一个闭环，多环用 meshed section 或壳）。
- 开口薄壁：channel、hat、I、L、T（剪应力沿壁厚线性变化、壁中心为零；可显著翘曲，宜用 `BxxOS`+DOF 7 约束；分支交于单点的 L/T/X 截面不翘曲、扭转刚度很小）。
- 厚壁管：thick pipe（按实体截面处理）。
- **arbitrary**：用户给系列点连成薄壁段，每段独立厚度；仅空间梁；起点终点重合即闭口（仅单室准）；不连续分支用零厚度段过渡；每段三点 Simpson 积分；开口时含翘曲。
- **generalized**：直接给 A、I11、I12、I22、J（必要时 Γ、W）等几何量；只能线性材料行为（截面响应可非线性）。
- **meshed**：用翘曲单元（WARP2D*）建二维截面网格生成 `jobname.bsp` 供一般梁截面引用；仅线弹性；可全耦合（21 个 6×6 对称刚度系数）。
- channel 与 hat 仅可用于 general beam section；arbitrary/channel/hat/I/trapezoidal 可定义局部坐标原点。

## 截面行为两种定义
1. **分析中积分（section integration: During analysis）**：截面逐点数值积分，材料可为线性/非线性；截面非线性仅由材料非线性引起时用；可指定截面点数（单调塑性默认够用，反复塑性需更多）、截面原点 offset；温度/场变量可按截面点或原点值+1/2 方向梯度输入；`SCF` 标签可定义 slenderness compensation factor（默认 0.25）。
2. **General beam section（预处理算好）**：截面响应线性，或非线性来源不止材料（如 section collapse）时用；meshed/tapered 截面（Standard 线性渐变截面，arbitrary 除外，参数给两端节点）也在此类。关联材料定义时非线性材料属性被忽略；Explicit 必须给密度。
- 有效截面泊松比（仅剪切柔性梁、几何非线性）：−1.0~0.5，默认 0.0（面积不变）；0.5=不可压（金属塑性主导）；Euler-Bernoulli 不可用。
- 横向剪切刚度：`K_α = f_α·(GA)`，f 为防过刚因子；分析开始时算一次（取初始 G，含初始温度/场变量依赖）；UMAT/UHYPER/VUMAT 等无法预估剪切模量时须用户定义横向剪切模量或截面剪切刚度。剪因子 k：rectangular 0.85、circular 0.89、pipe/hexagonal 0.53、box/I/T 0.44、trapezoidal 0.822、elbow 0.85、其余多为 1.0、thick pipe 0.53–0.89。

## 截面定向
- 局部右手系 (n1, n2, t)：t 沿单元轴（节点 1→2），n1 第一截面轴，n2 为梁法向。
- 平面梁 n1 恒为 (0,0,−1)，只能绕第一截面轴弯曲。
- 空间梁须给近似 n1 方向（截面定义中直接给，或单元连接中给轴外附加节点；附加节点优先；都不给默认 (0,0,−1)）；实际 n1 = n2 × t。
- 节点法向可在节点定义第 4/5/6 坐标给方向余弦或用户自定义法向；与单元轴垂直面夹角 >20° 警告；指定法向与 n2 夹角 >90° 默认取反（rule-based reversal），可指定固定不反转（2025 FD01 新功能，见 ch001）。
- 未指定时 Abaqus 对 ≤30 个单元按 20° 分组平均法向；曲线几何用线性梁时建议自行定义法向。
- 弯矩绕形心、扭矩绕剪心；meshed 全耦合截面无形心/剪心，截面力相对梁轴给出。

## 常见误区
- **用普通梁单元建薄壁开口截面扭转问题**：翘曲被假设自由、扭转刚度过低；应换 `B31OS`/`B32OS` 并正确约束 DOF 7。
- **大弯/轴压下的管、I、U 截面用梁**：截面塌陷无法预测；用壳或 elbow。
- **Euler-Bernoulli 用于厚梁或超大转动（~180°）**：剪切柔度被忽略、公式近似失效；换 Timoshenko 二次/线性梁。
- **非圆实体截面大非弹性扭转**：St. Venant 翘曲函数在非弹性下精度受限。
- **闭口多环截面用预定义库截面**：只支持单闭环；用 meshed section 或壳。
- **忽略 hybrid 需求**：大转动+轴向极刚结构用普通梁可能难收敛，换 `BxxH`。

## 要点速记
1. 细长比 <1/15 用 Euler-Bernoulli（`B23/B33`），否则 Timoshenko（`B31/B32`）；接触问题用线性 `B31`。
2. 薄壁开口截面扭转必须 `B31OS/B32OS` + DOF 7 翘曲约束。
3. 管内压重要用 `PIPE` 单元；厚壁管仅 Standard。
4. 材料非线性用"分析中积分"截面；线性或截面塌陷类非线性用 general 截面。
5. 空间梁记得定义 n1 方向（或附加节点）；节点法向可固定防默认反转。
6. 大转动极刚杆件换 hybrid 梁改善收敛。
7. 非标准/多材料截面用 WARP2D 网格截面生成 .bsp（见 ch005）。

## 关联
- **ch005**：WARP2D 翘曲单元建 meshed 截面。
- **ch009**：frame 单元（端部轴力/弯矩/扭矩直算、塑性铰）。
- **ch010**：elbow 单元（薄壁弯管截面变形）。
- **ch007**：truss（仅轴向刚度）。
- **外部概念**：*TRANSVERSE SHEAR STIFFNESS、*SECTION STIFFNESS、Meshed Beam Cross-Sections、Rotary Inertia for Timoshenko Beams。
