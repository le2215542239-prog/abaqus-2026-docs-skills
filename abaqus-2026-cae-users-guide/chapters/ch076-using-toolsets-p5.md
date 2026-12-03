# Chapter 076: Using toolsets（5/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：导入实体组合工具划四面体网格的策略、Edit Mesh 对话框总览、节点工具（Create/Edit/Drag/Project/Delete/Merge/Midside/Smooth/Renumber）、单元工具（Create/Delete/Flip normal/Orient stack/Collapse/Split edge/Swap diagonal/Split quad/Combine tri/Renumber）、Offset solid/shell layers 操作

## 核心要点
本章是 Edit Mesh toolset 的操作手册：所有工具从 **Mesh module → Mesh → Edit** 打开 Edit Mesh 对话框，先选 Category（Node / Element / Mesh）再选 Method。每个工具随后按 prompt area 提示选择对象并执行。

## 关键概念
- **Edit Mesh 对话框**：Mesh 模块 toolbox 底部也有入口；含 Undo/Redo 控制。
- **对象上下文**：context bar 的 Object 字段选 Part 或 Assembly；多数工具只作用于 orphan mesh 或 bottom-up 网格；renumber 只用于无几何 part，且对 instance 的 renumber 落在 part 级、影响全部实例。
- **选择方法**（节点/单元通用）：Individually（Shift+Click 加选、Ctrl+Click 减选）、by angle（0–90°，沿相邻面扩展到夹角超限）、by feature edge、Sets（Region Selection 对话框选已有集合）；默认沿用上次方法，点 Select in Viewport / Sets 切换。

## 节点工具操作
- **Create**：可选 datum CSYS 作为坐标参照（prompt area 点 Select 选坐标系），逐点输坐标。
- **Edit**（可批量）：Edit Nodes 对话框显示所选节点坐标 min/max；Specification method 选 **Offsets**（输偏移或 Measure offset vector 两点取矢量）或 **Coordinates**（输值或 Measure；多节点某轴不一致时显示 `As is`，可改 Specify）；native mesh 边界节点默认移动后再 **Project to geometry** 投回原几何（可关）；OK 移完继续选新节点，Apply 保持选择。对话框内 Undo/Redo 只管节点位置。
- **Drag**：一次拖一个节点；自动开启单元质量检查（warning=黄、error=品红），随拖动实时更新；drag 不改变节点-几何关联。
- **Project**：把节点投到顶点/边/面/节点/单元边/单元面/datum；同样不改变关联关系；适合 bottom-up 网格贴几何。
- **Delete**：连带删关联单元，提示是否删孤立节点；Edit Mesh 对话框 Undo 可恢复；相关 set 自动更新。
- **Merge**：两节点→中点新节点；多节点→输 Node merging tolerance，过大时 CAE 检测同单元重复节点并询问是否继续，待合并节点品红高亮，合并后取平均位置；set 相应更新。
- **Midside node**：选节点输 0–1 bias 参数（0.25=裂纹尖端四分之一边长）；不检查是否为断裂力学要求的退化单元。
- **Smooth**：Laplacian 光顺，只作用于外部节点、边界节点不动；适合 bottom-up/swept 网格前改善表面网格。

## 单元工具操作
- **Create**：prompt area 选 Element shape，按连接顺序选节点；点 **Tip** 看单元形状与连接图。
- **Delete**：可勾 `Delete associated unreferenced nodes`；set 自动更新。
- **Flip normal**：切 shaded 显示（正面棕、背面紫）；可选 Geometry/Mesh 区域；勾 `Highlight conflicting edges` 显示法向冲突的黄边；orphan 单元选 **Flip all** 或 **Select normal**（指定参考单元对齐）。
- **Orient stack direction**：仅 orphan 网格；hex/wedge 底面紫顶面棕，quad 用箭头，不一致面/边红色高亮；选单元后拾取参考面（hex/wedge）或参考边（quad）。
- **Collapse edge / Split edge**：quad/tria 边操作；split 后可配 Swap diagonal 调整对角线；split quad 时 CAE 自动选最优形状的边。
- **Swap diagonal (tri)**：一次选一条公共边并确认；相邻三角形须法向一致、同阶。
- **Split (quad→2 tria)**：5 节点 quad 与 gasket 除外；可跨多单元（同 part）。
- **Combine (2 tria→quad)**：同阶、法向一致。
- **Renumber**：By Start Label（起始号+增量）或 By Offset；选择方式 All/Part、Specify-Unordered、Directed Path（沿 feature edge 起止）、Sequence（按拾取顺序）；起点紫色显示。

## Offset 工具操作（Category=Mesh → Method=Offset）
- 选源面三种法：Individually、Surfaces（仅 quad/tria 面）、by angle；壳面法向须一致。
- **Solid layers**：Total thickness（正值；cohesive 分析可输 0 造零厚度单元）+ Number of layers。
- **Shell layers**：Distance between layers（可为 0，多层加强共享节点）+ Number of layers。
- 公共选项：偏移方向按颜色选侧或 Both；Specify initial offset（负值=过盈）；**Constant thickness around corners**（尖角/凹面防坍缩）；Share nodes with base shell/surface（首层无偏移时）；Delete base shell elements（orphan 壳源）；Create a set for new elements / Separate set for each layer（set 名追加 `Layer-层号`）；solid 还可 Create top and bottom surfaces（`BottomSurf`/`TopSurf` 后缀，首层须未嵌入）。

## 导入实体划四面体的组合策略
1. 或直接建 tetrahedral boundary mesh；或：Part 模块 Shape → Shell → From Solid 转壳 → 划线性三角网格 → Mesh → Create Mesh Part 生成 orphan mesh → Edit Mesh 的 **Collapse edges** 清理短边 → 手工修剩余坏单元 → **Convert**（tri→tet）转实体四面体 → Assembly 模块替换原实例；要二阶四面体再给 orphan mesh 指派 quadratic 单元类型。

## 常见误区
- **拖动节点指望它建立几何关联**：drag/project 均不改变关联状态。
- **Node merging tolerance 设太大**：可能产生扭曲网格，CAE 会警告——认真对待。
- **native 网格单元删/节点删**：仅限 orphan 或 bottom-up 网格。
- **编辑 orphan 网格后不核查**：编辑后必须验证 section 指派、载荷、相互作用等基于节点/单元/面的特征仍正确。
- **Edit Nodes 对话框的 Undo 当全局撤销用**：它只回退节点位置，其他操作要用 Edit Mesh 对话框的 Undo。

## 要点速记
1. 入口固定：Mesh 模块 Mesh → Edit，先 Category 后 Method。
2. 删节点必删关联单元，删单元可选清孤立节点。
3. Flip normal 先看棕/紫面与黄色冲突边。
4. Offset 首选 set/layer 命名后缀（Layer-n、TopSurf/BottomSurf）便于后续 section 指派。
5. 凹面/尖角偏移一律勾 Constant thickness around corners。
6. 对 dependent instance 只能 edit/drag/project 节点，改动波及全部实例。

## 关联
- **ch075**：Edit Mesh 概念、工具清单与策略（先读）。
- **ch077**：Wrap、Collapse/Grow、Convert、Merge/Subdivide、associativity、cohesive seams、undo/redo。
- **ch006**：视口选择方法（by angle / by feature edge 等）。
- **外部概念**：bottom-up meshing、mesh verify、断裂力学裂纹尖端网格。
