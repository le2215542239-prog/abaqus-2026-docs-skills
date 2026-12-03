# Chapter 009: Structural Elements / Frame Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Frame Elements、Frame Section Behavior、Frame Element Library

## 核心要点
Frame 单元（仅 Abaqus/Standard）是 2 节点初始直、细长梁单元，用于框架类结构的弹性/弹塑性设计计算：通常一根单元表示连接两个节点的整根构件。弹性响应按 Euler-Bernoulli 理论+四次横向位移插值；塑性集中在端部（塑性铰，lumped plasticity）；可选屈曲压杆（buckling strut）响应。只能用于 static、implicit dynamic、eigenfrequency extraction 分析。

## 关键概念
- **弹性响应**：横向位移四次多项式插值（曲率沿轴二次变化），单根单元精确再现端部集中力/力矩与常值分布载荷的静弹解；轴向位移二次插值；三维扭转线性插值。三维算 15 个节点力/力矩（每端：轴力+2 剪力+2 弯矩+扭矩；中点：轴力+2 剪力），二维 8 个。
- **Lumped plasticity**：塑性变形只在端部以塑性转动（铰）与塑性轴向位移发展；屈服面（plastic interaction surface）为椭球，是该端轴力与三个弯矩分量的函数；非线性随动硬化；铰无长度——硬化率需按单元长度与载荷工况标定，极限载荷不受铰长度假设影响。
- **Buckling strut**：可选单轴响应——所有横向力/力矩为零；受压时轴向力受屈曲包络约束、按损伤弹性模量关联；受拉超过屈服力后按各向同性硬化塑性；反向加载时包络沿应变轴平移塑性应变量。唯象近似薄壁管状构件屈曲/后屈曲。
- **分析中切换**：仅 pipe 截面可在分析中由"ISO"方程+"strength"方程判据触发一次性切换到 buckling strut 响应。
- **质量公式**：lumped（动态与重力载荷）；平动质量按二次插值，转动惯量各向同性集中于两端；buckling strut 无转动惯量。

## 单元库
| 单元 | 说明 | Active DOF | 附加变量 |
| --- | --- | --- | --- |
| `FRAME2D` | 2 节点平面框架（提取文本中类型名行缺失，由上下文确认） | 1,2,6 | 2（轴向+横向位移） |
| `FRAME3D` | 2 节点空间框架 | 1,2,3,4,5,6 | 3 |

- 节点坐标：平面 X,Y；空间 X,Y,Z；法向方向余弦不用（给了也忽略）。
- 空间框架可在连接表后给轴外附加节点定义近似 n1 方向。
- 不能用 Orientations 定义局部材料方向。
- 截面方向：平面框架 n1 恒为 (0,0,−1)；空间框架须给近似 n1（截面定义或附加节点，附加节点优先，默认 (0,0,−1)）；n2 = t × n1。

## Frame Section Behavior（*FRAME SECTION）
- 几何与材料属性合并在 frame section 中定义，**无需单独 material 定义**；弹性参数：E、扭转剪切模量 G、热膨胀系数 α、截面形状；几何特性沿单元与分析过程恒定。
- 温度/场变量可沿长度线性变化；E、G、α 可依赖温度/场变量；热应变截面内常数，仅轴力 N 受热应变影响。
- **有效库截面**：box、circular、I、pipe、rectangular（Abaqus 自动算几何量）；general 截面可直接给面积与惯量（不能用于塑性）。
- **弹塑性**：可直接指定 N、M、T 随共轭塑性变量的曲线（每个塑性变量至少 3 个数据对），或用基于材料屈服应力的默认塑性响应（四点塑性变量：塑性轴力、两方向塑性弯矩、塑性扭矩；默认响应随单元长度不同而不同）。椭球屈服面仅对 pipe 截面较准确，其余截面慎用。
- 初始轴力/弯矩/扭矩可通过 Initial Conditions 引入对应初始弹性应变/曲率/扭转。

## 输出
- 输出相对 corotational 坐标系；截面力/力矩、弹性应变/曲率在端部与中点；塑性位移/转动仅端部。
- 无应力输出（公式基于截面特性）。
- 弹性曲率/应变：`SE1` 类（轴向）、`SKE1/SKE2/SKE3`（曲率与扭转）；塑性：`SEP1`（轴向位移）、`SKP1/SKP2/SKP3`（塑性转动）；背应力：`SALPHA1`（轴力）、`SALPHA2/SALPHA3`（弯矩）、`SALPHA4`（扭矩）。

## 常见误区
- **用于接触问题**：单元中部有一个内部节点且无接触约束，可能穿透接触面产生"下垂"效应——接触问题慎用。
- **用于大应变**：框架单元假设小应变（允许大转动/大位移），大应变问题用梁单元。
- **直接拿默认塑性曲线用于不同长度单元**：默认响应按生成时长度标定；硬化率重要时须按实际长度/工况标定。
- **非 pipe 截面用椭球屈服面期待精确**：仅 pipe 较准；general 截面不能配塑性。
- **用于 Explicit 或稳态动力等过程**：仅 static/implicit dynamic/eigenfrequency。

## 要点速记
1. 一根 frame 单元=一根构件，别细分（塑性铰在端部）。
2. 框架设计/倒塌载荷预测（塑性铰机制）首选 `FRAME2D`/`FRAME3D`。
3. 受压屈曲只承轴力的细长杆件开 buckling strut；pipe 截面可分析中自动切换。
4. 几何+材料一起写进 frame section，不需要 *MATERIAL。
5. 有接触或需要应力输出时改用梁单元（ch008）。

## 关联
- **ch008**：梁单元（大应变、接触、任意截面、应力输出时）。
- **ch007**：truss（纯轴向、无弯矩时的更简选择）。
- **外部概念**：Buckling strut response for frame elements、Frame elements with lumped plasticity、*FRAME SECTION。
