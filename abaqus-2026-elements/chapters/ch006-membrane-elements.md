# Chapter 006: Structural Elements / Membrane Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Membrane Elements、General Membrane Element Library、Cylindrical Membrane Element Library、Axisymmetric Membrane Element Library

## 核心要点
膜单元表示空间中的薄表面：只有面内刚度、无弯曲刚度（如气球橡胶膜），也常用于实体结构中的薄加强层（弦式加强应改用 rebar）。三维通用膜两产品均有；圆柱膜、轴对称膜仅 Standard。

## 关键概念
- **无弯曲刚度**：面外载荷在平整无应力膜上会引起数值奇异——需预张力/初始拉应力或已有面外变形后才能抵抗。
- **通用膜（general membrane）**：三维模型、变形可在三维演化；命名如 `M3D4R`（三维 4 节点减缩积分膜）。
- **圆柱膜（仅 Standard）**：环向三角函数插值、截面等参插值；环向 3 节点、跨 0–180°；材料点输出在随平均材料转动的 corotational 系；可与常规膜直接共节点（如 `M3D4` 边接 `MCL6` 截面边）。
- **轴对称膜（仅 Standard）**：常规（`MAX1`、`MAX2`，不允许绕对称轴扭转）与广义（带扭转，`MGAX*`）；广义膜允许与 θ 无关的环向载荷/材料各向异性；**广义轴对称膜不能用于动态或特征频率提取分析**。
- **单元法向**：通用/圆柱膜按节点顺序右手定则；轴对称膜为节点 1→2 方向逆时针转 90°。接触中正法向面为 SPOS、负法向面为 SNEG。

## 单元库（提取文本支持的类型）
| 单元 | 说明 | Active DOF |
| --- | --- | --- |
| `M3D4`、`M3D4R` | 三维 4 节点膜（R=减缩积分） | 1,2,3 |
| `M3D8`、`M3D8R` | 三维 8 节点膜 | 1,2,3 |
| `M3D9`、`M3D9R` | 三维 9 节点膜（接触次级面自动由 M3D8(R) 转换） | 1,2,3 |
| `MCL6`、`MCL9` | 圆柱膜（6/9 节点），仅 Standard | 1,2,3 |
| `MAX1`、`MAX2` | 常规轴对称膜（线性/二次），仅 Standard | 1,2（u_r, u_z） |
| `MGAX*` | 广义轴对称膜（带扭转），仅 Standard | 1,2,5（扭转角 ϕ） |

> 提取异常：General/Axisymmetric Membrane Element Library 的完整 Element Types 表（如 `M3D3`、`M3D6` 及 `MGAX1`、`MGAX2` 确切命名）在提取文本中缺失（疑为图片表），上表仅列正文明确出现的类型；请回读官方页面核对。

## 命令与 API
- `*MEMBRANE SECTION`：膜截面定义，须关联区域与材料。
- 厚度：可定义常截面厚度；Standard 可用 distribution 定义空间变厚度（须有默认值；用 distribution 后不能再用 nodal thickness）；或定义连续变化厚度（节点厚度插值，此时常截面厚度被忽略，所有节点都必须给厚度）。
- **截面泊松比（section Poisson's ratio）**：控制几何非线性中厚度随面内应变的变化，取值 −1.0~0.5。Standard 默认 0.5（强制不可压）；Explicit 默认按材料定义+平面应力条件积分厚度方向应变。0.0=厚度不变；负值=受拉变厚。
- **Hourglass 控制**：减缩积分膜可指定非默认公式/缩放因子；enhanced hourglass 控制仅 `M3D4R` 可用；Standard 中可为减缩积分通用膜指定 total stiffness 法的非默认刚度因子（轴对称膜忽略）。

## 大位移隐式分析要点（Standard）
- 膜结构受压缩载荷会发生屈曲（出平面变形）；无应力平面膜面外刚度为零，出平面载荷导致数值奇异与收敛困难；一旦产生面外变形即能抵抗。
- 对策：对膜施加拉伸载荷或加初始拉应力克服奇异，但幅值须不影响最终解。
- 接触分析中 `M3D8`/`M3D8R` 作次级面时自动转换为 `M3D9`/`M3D9R`。

## 轴对称膜规则
- 坐标 1=r（≥0）、2=z；θ=0 面 r→全局 X、z→全局 Y；对称轴节点边界条件须手动施加；点载荷/力矩按整环总值输入。
- 弹性地基对 `MGAX` 单元只作用于 u_r、u_z 自由度。
- 离心/旋转载荷（CENT/CENTRIF）只允许绕 z 轴。
- 任意材料方向仅通用膜与广义轴对称膜有效；`MAX1`/`MAX2` 不支持 orientation。

## 常见误区
- **对未张紧膜直接加面外载荷**：数值奇异；先张紧或给初始拉应力。
- **用广义轴对称膜做动态/频率分析**：不支持。
- **加强层是弦/筋时误用膜**：应改用 rebar（Defining Rebar as an Element Property）。
- **变厚度混用**：distribution 厚度与 nodal thickness 不能同截面并用。

## 要点速记
1. 膜=只承面内力、无弯曲刚度；薄加强层用膜，弦式加强用 rebar。
2. 三维通用膜选 `M3D4R`（配 hourglass 控制）；圆形几何（轮胎）用 `MCL6/MCL9`。
3. 接触次级面上的 `M3D8(R)` 会自动变 `M3D9(R)`。
4. 大变形隐式分析先解决膜的面外奇异（张力/初应力）。
5. 轴对称膜记住：对称轴手动约束、载荷按整环总值、`MAX1/MAX2` 无 orientation。

## 关联
- **ch003**：膜与实体单元联用（涂层输出表面应力）、圆柱实体 `CCL*` 对照 `MCL*`。
- **ch011**：壳单元（需要弯曲刚度时选壳不选膜）。
- **ch038**：带 rebar 的表面单元。
- **外部概念**：Nodal Thicknesses、Distribution Definition、Element Foundations。
