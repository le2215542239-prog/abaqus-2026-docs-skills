# Chapter 055: Modeling techniques（1/6）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：cohesive elements 建模、bolt loads、composite layups、connectors、continuum shells

## 核心要点
本章涵盖 Abaqus/CAE 中几类高级建模技术的 GUI 操作流程：cohesive 单元（粘接/脱层）、bolt load（螺栓预紧）、composite layup（复合材料铺层）、connector（连接器）与 continuum shell（连续壳）。查"如何在某个模块里建立这类特殊对象"时用本章。

## 关键概念
- **Cohesive elements**：模拟胶接接头、粘接界面断裂与垫片的界面单元；有厚度方向取向，整个 cohesive 层取向必须一致。
- **Bolt load**：螺栓预紧力或长度调整，只能施加于 3D solid、2D solid 和 3D wire part instance，且只能在第一个分析步创建。
- **Composite layup**：以"ply（铺层）"为单位定义复合材料，可含不同区域不同铺层数，优于 composite shell section（后者截面内铺层数不可变）。
- **Connector**：用 assembly-level wire feature 模拟两点间力学关系（link、万向节等），需 connector section + connector section assignment。
- **CORM**（component of relative motion）：连接器局部相对位移/转动分量，分为 available 与 constrained 两类。
- **Continuum shell**：赋给 solid part 的单元，运动学/本构行为类似 conventional shell，厚度由几何确定。

## 操作路径
**Cohesive 建模（几何+网格法）**：
1. Part module：将 cohesive 层建成 solid，即使实际厚度近零——几何厚度建议 ≥10⁻⁴，真实厚度在 cohesive section editor 的 **Initial thickness** 字段指定。
2. Mesh module：bulk material 任意网格；cohesive 区用 swept / bottom-up（仅 3D）网格，必须沿厚度方向 sweep/extrude/revolve 以保证取向；复杂区域先 partition。另一法：Part module 用 **From solid shell** 工具转壳 → Geometry Edit 的 **Remove faces** → 壳网格 mesh part → 生成 offset 实体网格（hex/wedge）。
3. Mesh module：element type assignment 工具赋予 cohesive 单元类型。

**嵌入已有网格（offset mesh 法）**：Mesh module → **Edit Mesh toolset** 的 solid offset mesh 工具，从内部 element faces（用 Selecting interior surfaces 方法选）生成与周边共节点的 hex/wedge 层。注意：偏移层厚度应远小于邻接单元；只能从 3D 单元面偏移，不能生成 quad cohesive。native mesh 应先建 mesh part。

**Tie 约束**：cohesive 层与 bulk 可共节点或 tie。零厚度层 tie 时：offset 工具自动生成 `名称-TopSurf`/`名称-BottomSurf` 两个表面；用 stack orientation query 区分 top（棕色）/bottom（紫色）；定义 tie 时在提示区点 **Surfaces** 选对应表面。

**材料/截面数据**：Property module 建 cohesive section，本构响应选 **Traction Separation / Continuum / Gasket**；Continuum/Gasket 可用普通材料模型，Traction Separation 的材料须用 **Keywords Editor** 手动加入。

**Bolt load（Load module）**：Create Load → Category=Mechanical → **Bolt Load**。指定：① cross-section surface（Interior Surface 已有内部面，或 Bolt Shank Surface 通过 partition 创建；orphan mesh 需选 element faces，只用预紧截面一侧的单元）；② bolt axis（solid 默认取截面法向，可选 datum axis；wire 恒取切向）；③ 加载方法——**Apply force / Adjust length / Fix at current length**（第三种仅后续步可用）；④ 幅值。输出：Step module 输出请求编辑器 Domain 选 **Bolt load**。

**Composite layup（Property module）**：composite layup editor 的 ply table 中逐层指定 name、material、thickness、orientation（CSYS+rotation angle）、integration points、region。ply 名必须在整个 model 内唯一。支持 suppress ply、symmetry（只输入下半层，自动镜像反序生成）、从文本文件读入。region 可为几何或网格，可混用。Orientation 三层结构：layup orientation（Part global / Coordinate system / Discrete orientation / Discrete field / User-defined 子程序 ORIENT，仅 Standard）→ ply CSYS（Layup 或 datum csys，`Datum csys-1.3` 表示第 3 轴为法向）→ rotation angle（绕法向逆时针、相对 1 轴）。Discrete field 定义时 CAE 不显示取向，需 data check 后到 Visualization module 验证。

**Layup 输出**：默认只输出 layup 顶/底面数据；要逐 ply 或内部积分点数据必须编辑输出请求，把 domain 改为 composite layup，选 top/middle/bottom/all/specified section points。默认每 ply：shell/continuum shell 3 个积分点、solid 1 个；pre-integrated shell 恒为 3。

**Layup 查看**：**ply stack plot**（Property 或 Visualization module；阶梯形仅示意，不代表 ply 中断；triad 显示 3=stacking 方向）；ply-based contour（同名 ply 跨多个 layup 时先用 display group 限定）；**envelope plot**（absolute max/max/min 准则 + integration point/centroid/element nodal 位置，显示 critical ply，可做 quilt 图按 ply 着色）；**through thickness X–Y plot**。

**Connector（Interaction module）**：两条路径——**Connector Builder** 一步完成 wire+section+assignment+参考点/坐标系；或分别创建。步骤：建 reference point 与 datum csys → assembly-level wire feature → connector section（basic/assembled/complex/MPC connection type + behavior）→ connector section assignment（指定首末点取向）。Load module 施加 connector force/moment 与 connector displacement/velocity/acceleration（选 wire 最好用默认几何 set 名）。输出：Step module 输出请求 domain 选 **Sets**（含 wires 的 set）。

**Continuum shell**：Part module 建 solid → Property module 对 solid 区域赋 **shell section**（厚度仅用于估算 hourglass stiffness 等，分析用实际节点几何厚度）→ Mesh module 查询/指定 **mesh stack orientation**（从 stack 底到顶一致）→ 赋 continuum shell 单元类型，用 hex 或 wedge 网格。

## 参考表

| 对象 | 创建模块 | 关键工具 |
|---|---|---|
| Cohesive 单元 | Mesh | swept/bottom-up mesh、offset mesh、element type assignment |
| Bolt load | Load | Create Load → Mechanical → Bolt Load |
| Composite layup | Property | composite layup editor（ply table） |
| Connector | Interaction | Connector Builder / wire + section + assignment |
| Continuum shell | Property+Mesh | shell section + stack orientation + hex/wedge mesh |

## 常见误区
- **cohesive 层用多层单元**：厚度方向多于一层会产生不可靠结果，只用单层 solid 单元。
- **用非 sweep 网格做 cohesive**：取向不一致；必须 swept/offset/bottom-up 且沿厚度方向。
- **以为 composite shell section 可替代 layup**：section 内铺层数不可变，复杂铺层必须用 layup。
- **忘记 connector section assignment**：没有 assignment 的 connector section 不会写入 inp 文件。
- **在 2D/axisymmetric wire 上施加 bolt load**：不支持。

## 要点速记
1. cohesive 区几何厚度 ≥10⁻⁴，真实厚度写进 section 的 Initial thickness。
2. bolt load 只能在第一步创建，后续步只能改方法/幅值。
3. layup 逐 ply 输出前必须先改输出请求的 domain 为 composite layup。
4. ply 命名全模型唯一，否则 ply-based 结果显示混乱。
5. 连接器先建 reference point 和 datum csys，再建 wire。
6. continuum shell 网格只能是 hex/wedge，且要先查 stack orientation。

## 关联
- **ch056**：continuum shell 网格细节、fastener、Eulerian 等其他建模技术
- **ch059**：load case、skin/stringer 加强
- **外部概念**：*COHESIVE SECTION、*PRE-TENSION SECTION、ORIENT 用户子程序
