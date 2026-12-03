# Chapter 42: Creating and analyzing a model using the Abaqus/CAE modules（30/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Two/Three-dimensional structured meshing；Using structured meshing near concave boundaries；What is mapped meshing / When can Abaqus/CAE apply mapped meshing?；What is swept meshing?；Swept meshing of surfaces / of three-dimensional solids / of cylindrical solids；几何特征阻止 swept meshing；What is free meshing?；Free meshing with quad/quad-dominated / tri/tet elements；Tetrahedral boundary mesh；What can I do with a boundary mesh?；What is bottom-up meshing?；The bottom-up meshing domain；Bottom-up meshing methods；Selecting parameters；Connecting sides；Improving boundary mesh quality；Creating a bottom-up mesh；Bottom-up 示例（beginning/continuing/partitioning/boundary mesh）

## 核心要点

本章是 Mesh module 各划分技术的"几何条件手册"：structured（2D/3D）与 mapped 的适用条件、swept（面/实体/柱体）的拓扑与几何要求、free（quad/quad-dominated/tri/tet）行为与 tet boundary mesh 预览、bottom-up 的 domain/方法/参数与完整操作流程。查"我的区域能不能用某技术、需要怎么 partition"时用本章。

## 关键概念

- **Structured meshing**：把规则形状（正方形/立方体等）的预定义 mesh pattern 变换到目标区域；控制力最强；2D 区域须为 3/4/5 条逻辑边（浅夹角邻边自动并为一条逻辑边），全 quad 时边界单元边总数须为偶数。
- **Mapped meshing**：structured 的子集，仅指**四边 2D 区域**的正方形 pattern；不能直接指派，在 free tri 或 advancing front quad 划分时由 CAE "where appropriate" 自动应用，并对两侧 seeds 数做微调使其对边相等。
- **Swept meshing**：两阶段——先在 source side 生成 2D mesh，再沿 sweep path 复制到 target side；CAE 默认选最复杂的一侧为 source side；sweep path 方向可用 mesh controls 控制，且决定 gasket/continuum shell/cohesive/cylindrical 单元的默认堆叠方向。
- **Free meshing**：无预定义 pattern；2D 默认 quad free；tet free 几乎可划任意 3D 实体；3D hex free **不支持**。
- **Tetrahedral boundary mesh**：tet free 第一阶段在实体表面生成三角形边界网格；prompt 区勾选 `Preview boundary mesh` 可在生成内部 tet 前预览（边界单元白色、最终 mesh 青色；查询称 Tri boundary elements）；失败面被高亮，可存为 set 局部加密。
- **Bottom-up meshing**：手工增量地在任意实体区域建 hex mesh；domain 为几何 cell（native mesh，关联几何）或 orphan 单元；四方法：Sweep / Extrude / Revolve / Offset（offset 仅限 orphan 单元）。

## 命令与 API

- **Mesh → Mesh Controls…**：指派 structured/swept/free/bottom-up；`Redefine Region Corners`（按钮）手工合并边/定义角点，控制 2D structured pattern 或挽救 connecting side。
- **Mesh → Create Bottom-Up Mesh…**（或 toolbox 图标）：打开 Create Bottom-Up Mesh 对话框；未划分区域半透明显示（Color Code 工具栏调透明度）；`Fetch Last Selections` 复用上次的 domain/source/connecting/target/vector/axis 选择（加 partition 后几何选择失效，mesh 选择仍可用）；对话框底部 Undo 域可撤销/重做 bottom-up 变更。
- **Extrude 参数**：Source side + Vector（两点）+ Number of layers；深度三选一：`Use vector length` / `Specify`（输入深度）/ `Project to target`（选 target side，网格贴合其形状但不匹配节点）；`Bias ratio` = 首层厚/末层厚，默认 1.0。
- **Revolve 参数**：Source side + Axis + Angle（度）+ Number of layers；旋转方向沿轴起点看向终点为顺时针；source side 不得与旋转轴相交（可有边与轴重合，生成 wedge 层），沿轴不应有 tri 单元。
- **Offset 参数**：Total thickness + Number of layers；shell 源须指定偏置侧（Brown/Purple/Both）；尖角处勾 `Constant thickness around corners` 防畸变/塌陷。
- **Options 区**：`Extend existing sets` 把新单元加入父单元所在 set；`Create a set for new elements`；orphan 时可每层一个 set（名称后缀 `-Layer-n`）。

## 代码示例

本章为 GUI 操作指南，无代码示例。

## 参考表

**三大 top-down 技术对比**

| 技术 | 颜色 | 适用几何 | 单元形状 | 控制力 |
|---|---|---|---|---|
| Structured | green | 简单 2D（3/4/5 逻辑边）、简单 3D | 2D 任意；3D 须 Hex/Hex-dominated | 最强 |
| Swept | yellow | 可由 source side 沿路径扫掠复制的面/实体 | 面：Quad/Quad-dom；实体：Hex/Hex-dom/Wedge | 中 |
| Free | pink | 几乎任意形状 | 2D：Tri/Quad/Quad-dom；3D：仅 Tet | 最弱（不可预测 pattern） |

**3D structured 可划分条件（须全部满足）**

| 条件 | 处理手段 |
|---|---|
| 无孔、无孤立面/边/顶点 | 孔周 partition 成半/四分之一 |
| 圆弧 ≤ 90°，避免凹边 | partition 拆分 180° 弧 |
| 每个面自身可 2D structured（≥3 边） | partition 细分 |
| 每个顶点恰有 3 条边相交 | partition（如金字塔劈半） |
| 区域 ≥4 个侧面；含 virtual topology 时必须恰为 6 面 | virtual topology 合并面至 6 面 |
| 侧面夹角尽量接近 90°，>150° 须 partition 消除 | partition |
| 非立方体：每侧=单一面；立方体：侧可为同几何面上的 4 边面集且能形成规则网格 | — |

**Bottom-up 四方法**

| 方法 | 路径 | 适用 | 特有参数 |
|---|---|---|---|
| Sweep | 任意（可经 connecting sides 或 source→target 插值） | 截面沿路径变化 | Source side、Connecting sides（可选但推荐）、Target side、Number of layers |
| Extrude | 直线 | 恒定截面 | Vector、深度（vector length / Specify / Project to target）、Bias ratio |
| Revolve | 圆弧 | 恒定截面+圆形路径 | Axis、Angle、Number of layers |
| Offset | 法向偏置 | 仅 orphan 单元 | Total thickness、Constant thickness around corners |

## 常见误区

- **凹边界附近的 structured mesh**：内部节点可能落到几何之外产生无效畸变网格（边界节点总在边界上）；须加密 seeds 或 partition 处理高曲率凹边。
- **swept 的 target side 不合法**：target 必须是单一面且无孤立边/顶点；可用 virtual topology 合并 target 面使其可扫掠，但之后只能用 advancing front。
- **旋转区域触轴**：剖面触及旋转轴时只能选 Hex-dominated（沿轴生成 wedge 层）；含轴上的边则无法生成 hex/wedge；全 360° 旋转体要求剖面边齐全（触轴情形缺轴上那条边才可划）。
- **connecting sides 不合法**：每个几何面须 4 条逻辑边、角点与扫掠一致、与 source side 共边、整体呈规则网格；单个 connecting side 不能混合几何面与 mesh 实体；不满足时报"cannot map the mesh on the connecting sides into a regular grid"。
- **省略 connecting sides 的代价**：mesh 不强制贴合侧面，载荷/边界所在侧面须手工做 mesh-geometry 关联。
- **用 virtual topology 强行满足 swept 几何特征**：可能放行但 mesh 质量差甚至无效，务必用 verify tool 验证。

## 要点速记

1. 先按颜色判断技术归属；复杂模型欲用 structured，先整体指派让 CAE 自动筛出可用面（不可用的回落为 pink free）。
2. mapped meshing 不能指派，只能"允许"：free tri 或 advancing front 时自动用于细长矩形面，质量最好。
3. tet free 前先 `Preview boundary mesh` 看边界三角形，比直接生成内部 tet 省时；失败面存 set 局部加密 seeds。
4. swept 失败时：partition 简化、virtual topology 合并面、或对复杂区改用 free tet。
5. bottom-up 只在 top-down 失败后用；每次生成后评估网格是否可接受、并验证与几何的关联。
6. bottom-up 相邻两次划分用上一次 mesh 的单元面作 source side 递进；示例：sweep（几何面源）→ extrude（单元面源+vector+10 层）→ 第三段补齐。
7. 给 bottom-up 区域生成四边形 boundary mesh 可走 top-down 流程预演并合并节点，提升 source/connecting side 质量。

## 关联

- **ch040**：top-down/bottom-up 总概念、颜色编码、mesh 流程。
- **ch041**：medial axis vs advancing front（swept hex/hex-dom 与 free quad 的算法选择）、mesh 验证、virtual topology。
- **外部概念**：`abaqus fetch job=bottomup_mesh_example_part.sat` 获取官方 bottom-up 示例件（ACIS 导入）。
