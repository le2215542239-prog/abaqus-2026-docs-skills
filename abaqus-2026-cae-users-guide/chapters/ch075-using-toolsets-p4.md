# Chapter 075: Using toolsets（4/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：datum axis/plane 旋转法与各 datum plane/CSYS 操作页、Discrete Field toolset（创建/求值/体积分数）、Edit Mesh toolset 概念（节点/单元/网格操作、细化、三种编辑对象的差异、网格改进策略、offset mesh 策略）

## 核心要点
本章前半收尾 Datum toolset 的操作细节，中段讲 Discrete Field toolset 定义单元/节点级空间变化参数，后半建立 Edit Mesh toolset 的总体概念：哪些工具可用于 orphan mesh / meshed part / assembly 中的 part instance，以及 offset mesh 的使用策略。

## 关键概念
- **Rotate from line/plane datum**：2D/axisymmetric 模型选旋转中心点+角度（正角=绕 Z 轴逆时针）；3D 模型选旋转轴（箭头按右手定则指示正向）+角度。Feature → Edit 改角度，变号即反转方向。
- **Discrete field**：把空间变化参数关联到指定单元或节点；在 Property、Interaction、Load 模块可用；Tools → Discrete Field → Create/Edit。
- **Discrete field 数据类型**：Scalar（1 个默认分量值）、Orientation（仅单元；Cartesian/Cylindrical/Spherical；6 个默认分量值；可勾选 `Supplied orientation directions are defined in part space`）、Prescribed condition（6 个默认分量值+至多 6 个自由度值）。
- **Volume fraction tool**：Interaction/Load 模块；按单元计算两个 part instance（其一必须是已划网格的 Eulerian part）的重叠体积分数，用于 Eulerian 模型材料指派。
- **Orphan mesh**：无几何关联的网格，可用全部 Edit Mesh 工具；assembly 中 meshed part instance 只能用部分工具；dependent instance 上只能 edit/drag/project 节点（改动落到原始 part，作用于所有 dependent instance）；orphan mesh 的 instance 永远是 dependent，不能在 assembly 里编辑。

## Discrete Field 求值规则（写 inp 时）
- 标量场：区域内且在场中 → 规定值×场值；在场中无该单元/节点 → 规定值×默认值；不在区域 → 不写入。
- Prescribed condition 场：只考虑激活的自由度，未激活自由度忽略；BC/预定义场算出零值仍写入 inp，载荷算出零值不写入。
- 用于 assembly 级或 history 对象（载荷、相互作用）时，单元/节点号必须用完整名 `Part_instance_name.EID`，如 `PART-2-1.20`。
- Field Data 表右键可剪切/复制/粘贴、插入删行、清空、读写逗号分隔文件。

## Edit Mesh 工具一览（Mesh module → Mesh → Edit）

**节点类**：Create node（全局或 datum CSYS 坐标）；Edit nodes（新坐标或偏移，可批量）；Drag nodes（一次一个，可开 Project to geometry，拖动时自动显示单元质量检查）；Project nodes（投影到顶点/边/面/其他节点/单元边/单元面/datum）；Delete nodes（连带删单元，可选删孤立节点）；Merge nodes（两节点取中点；多节点用 Node merging tolerance 按平均位置合并，可同时删重复单元）；Smooth nodes（外部节点光顺，region 边界上的不行）；Midside node 偏置（bias 参数 0–1，如 0.25 用于裂纹尖端奇异性）；Renumber（起始号+增量或整体偏移，仅 orphan mesh）。

**单元类**：Create element（按单元形状按序选节点）；Delete elements（可选删孤立节点）；Flip shell normals；Collapse edge（消除 quad/tria 的 sliver，native mesh 上新节点投影到几何，可修曲边粗网格）；Split edge（中点或点选位置）；Swap diagonal（相邻同阶、法向一致的三角形）；Split quad→2 tria（5 节点 quad 与 gasket 单元除外）；Combine 2 tria→quad（同阶且法向一致）；Orient stack direction（仅 continuum shell/cohesive/cylindrical/gasket 网格的 hex、wedge、quad 单元；cylindrical 或二阶 gasket 须先改回常规单元再改回）；Renumber elements。

**网格类**：Offset solid layers（按总厚度+层数沿法向偏移，首层可嵌入或留距，面须全 shell 或全 solid，适合 continuum shell/cohesive）；Offset shell layers（按层间距，适合多层复合材料/加强层）；Wrap mesh（平面 orphan mesh 绕全局 Z 轴按半径卷曲）；Collapse short edges / Grow short edges（设最小边长；可限定 element domain；structured mesh 可加 thickness direction 或 reference edge；**二次单元域不可用**）；Tria shell→tet solid（须封闭体）；Solid orphan→shell orphan（自由面生 tria/quad 壳，未合并节点的裂纹面两侧都生成）；Merge layers（选相邻单元组+一条边定方向；非整层会警告网格不相容；二次单元不可）；Subdivide layers（选边/面/All Directions 定方向+等分数；二次单元不可）；Copy mesh pattern（2D 网格式样映射到相似几何）；Associate/Delete mesh-geometry association；Insert cohesive seams（在裂纹区域打开单元对并插入 pore pressure cohesive orphan 单元层，自动建若干 set/surface）。

**细化（Refine）**：Set size（改目标单元尺寸重划）、Remove size（保持边界尺寸只改善内部）、Remesh（平面线性/二次三角网格）。

## 网格改进策略
1. 先用 mesh verify 检查质量；先试改种子/网格控制、Part 模块改几何、Virtual Topology 后重划。
2. **Edit Mesh 是最后手段**，只做节点/单元微调。
3. 回 Part 模块改几何时 CAE 会删除网格，所有手工网格编辑丢失。
4. Offset 策略：薄实体用 solid offset 做 continuum shell；cohesive 层用 solid offset；多层加强用 shell offset；凹面偏移易坍缩/翻转——勾选 **Constant thickness around corners**（等节点偏移距）或在凹区加大单元尺寸；凸面则单元发散。
5. 分支结构：把分支区单元复制到 set → display group 隐藏分支 → 非分支区偏移 → 分支区两侧分别偏移（注意方向，CAE 用单元面颜色指示；勿过早删基础壳单元）→ merge nodes 合并。
6. 薄壁中面壳：Part 模块 From solid shell→Geometry Edit Remove faces 隔离面→划壳网格→offset shell 时 Initial Offset 取半厚。

## 常见误区
- **对含二次单元的域用 collapse/grow/subdivide/merge**：均不支持 quadratic 元素。
- **Grow edges 时用局部 element domain**：不检查域外相邻边，域边界处可能产生短边或翻转单元。
- **在 dependent instance 上做网格编辑**：只有节点 edit/drag/project 可用，且改动影响所有 dependent instance。
- **编完网格又回 Part 改几何**：网格被删除，编辑全部丢失。

## 要点速记
1. Datum 旋转法：2D 绕点、3D 绕轴，右手定则；角度变号即反向。
2. Assembly 级对象的 discrete field 必须用完整单元/节点名（instance 名.编号）。
3. Edit Mesh 前先 verify，先调种子/几何/虚拟拓扑，Edit Mesh 只作微调。
4. 四面体边界预览时可 collapse 三角单元短边去 sliver。
5. Offset solid 是 continuum shell 与 cohesive 层的标准做法，堆叠方向自动一致。
6. 凹面偏移开 Constant thickness around corners。

## 关联
- **ch074**：Datum toolset 概念与 point/axis/plane/CSYS 方法总表。
- **ch076/ch077**：Edit Mesh 各工具的具体操作步骤。
- **ch081/ch082**：Virtual Topology toolset（网格改进的另一手段）。
- **外部概念**：*DISTRIBUTION vs discrete field；Eulerian 分析材料指派；断裂力学裂纹尖端奇异性。
