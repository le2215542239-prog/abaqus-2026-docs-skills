# Chapter 081: Using toolsets（10/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Geometry diagnostics 操作、Reference Point toolset、Set/Surface toolset（概念/part 与 assembly set 差异/重生/管理器/创建/编辑/unsorted node set/指定面侧）、Stream 显示、Virtual Topology 概念

## 核心要点
本章覆盖四个工具集：Query 的几何诊断、Reference Point、Set/Surface（含面侧选择规则）、Visualization 的 Stream 显示，以及 Virtual Topology 的概念入门。

## 关键概念
- **Geometry diagnostics**（Tools → Query → Geometry diagnostics）：高亮 invalid entities、imprecise entities、free edges（实体 part 不应有）、solid cells、shell faces、wire edges；小几何：Edges shorter than（≥1×10⁻⁶）、Faces smaller than（≥1×10⁻¹²）、Face corner angles less than（<90°，小角导致高长宽比单元）。勾 **Update validity** 同步更新 Model Tree 有效性标记；**Create Set** 把高亮区域存成几何 set 供 Geometry Edit 选用；勾 `Apply to reference representation` 可查 reference representation（其内容不入 set，不可修复）。
- **Reference point**：Part 模块建 part 级 RP（每 part 仅一个，再建提示删原 RP；出现在每个实例上）；Assembly/Interaction/Load 模块建 assembly 级 RP-1、RP-2…。选已有顶点/datum point 或输坐标；网格划分忽略 RP。用途：generalized plane strain 参考节点、rigid part 的刚体参考点（影响力矩/运动施加与反力矩解释，动态旋转分析须与 rotary inertia 一致）、Interaction 模块 rigid body constraint 的参考点、指派质量/rotary inertia/阻尼 section、equation/coupling/display body 约束、assembly wire/connector 挂点。
- **Set**：geometry set（cell/face/edge/vertex）与 node/element set；用于 section 指派、接触对、载荷/边界、输出请求。
- **Part set vs Assembly set**：part set 建于 Part/Property 模块（Mesh 模块 Object=Part 时），随实例可用但 assembly 模块只读，引用名 `part_instance_name.set_name`；assembly set 建于 Assembly/Step/Interaction/Load（Mesh 模块 Object=Assembly 时），可跨多个实例；删实例不删 assembly set（须手动删）。同一 part 内集合名唯一；不同 part 可同名；assembly set 名全局唯一。
- **Surface**：面/边或单元面/单元边的集合；edge-based surface 可用于 Explicit general contact 与壳边 tie/T 形 tie。
- **Unsorted node set**：默认节点集按编号排序；unsorted 集可自由控制内容顺序，用 `Label`、`X/Y/Z/R/Th/P` 参数的任意 Python 表达式排序（如 `"Z if Label < 1000 else Label"`）。

## 操作要点
- **Set/Surface 创建**：**Tools → Set/Surface → Create**（或 Set/Surface Manager 的 Create）；输名、选类型、Continue，视口选实体后按鼠标键 2；native part 上建 mesh surface 会自动显示网格。unsorted node set：Tools → Set → Create → Node + 勾 `Make unsorted set` → 逐点/沿边（可 Flip 方向）/Free 选择或直接输编号表达式（`5`、`5:10`、`5:10:2`），Add Before/Add After 控制插入位置。
- **编辑**：Tools → Set/Surface → Edit → 名称；重选实体（Shift/Ctrl 增减）；混合类型集（导入或 Boolean union 产生的）会提示选择要重选的实体类型，未选类型保留原样。
- **管理**：Set/Surface Manager 按模块过滤显示；Model Tree 中集合在 part 或 assembly 的 Set 容器下，空集合旁有 `!`，悬停 tooltip 显示成员数；Model Tree 可合并多个集/面（Boolean），导入的 set/surface 只能经 Model Tree 复制。
- **指定面侧/端**：壳面按棕/紫两色选侧（Both=双面，仅 Explicit 3D 壳/膜/刚体接触与 Standard 小滑移面-面接触可用）；多面可用 **Flip a surface** 先统一颜色再选色；编辑时 Brown=原选侧、Purple=另一侧。内部面用同样配色区分两侧 cell。3D wire：红=magenta 端、黄=yellow 端、周线=红色 wire 本身；2D/轴对称用箭头选侧，编辑时 Magenta=原选侧。
- **区域选择**：施加载荷/截面时 prompt area 右侧 Set/Surface 按钮 → Region Selection 对话框选已有集/面；或用 selection groups 复制粘贴。
- **Stream**（Visualization）：先定义 rake（线段/路径+点数），streamline 数=rake 点数；形状由当前 stream variable（velocity/vorticity）驱动，颜色由 primary variable 驱动；每个 part instance 须单独定义 rake，流线不跨实例；**stream 不能存进 ODB**——要保留就录 macro。Stream Manager 控制 Show/Upstream/Downstream 与 rake 点数（圆弧路径或 ≥3 点路径不可改点数）；Options → Stream 调颜色（continuous/banded contour）与线宽、方向箭头。
- **Virtual Topology**（仅 Mesh 模块，作用于 part 或 independent instance）：把小面/小边与相邻合并、忽略边/顶点来简化拓扑以改善网格；结果存为特征（可改名/抑制/恢复/删除，**不能编辑**；restore 生成新特征不改原特征）。Create Virtual Topology 对话框按几何参数自动合并：edge length、face size、stair feature、blend radius 等默认值按模型尺寸算出，均可单独关闭；每参数带测量与高亮工具（高亮不考虑参数间冲突）；Curvature Controls 指示将被**保留**的 corner/blend。限制：合并面/边夹角建议 120°–240°；只能忽略被两个面共享或嵌入面内的边、被两边共享或嵌入面内的顶点；不支持部分网格技术；dependent instance 须换成 independent instance 的副本；大量面合并会变慢或网格不可接受（累计面数超限会警告）；virtual topology 不导出（ACIS 导出时被移除）；含虚拟拓扑的 instance 不能 merge/cut。

## 常见误区
- **重命名/删除 set 或 surface**：关联对象（section、载荷）失效；改回原名或重建同名可恢复关联。
- **依赖 native 网格集合又重划网格**：网格任何改动（含 replay/journal 重建）会使 native 网格集合失效或变化。
- **忽略被其他定义引用的冗余实体**：如圆边可能是压力载荷面的边界——自动虚拟拓扑后仔细检查。
- **把 set 建成混合类型后用错场合**：Set toolset 所建集只能纯节点或纯单元；混合集只能由合并/导入产生，且很多操作只接受单一类型。
- **以为双面 surface 随处可用**：仅限上述两类接触场景。

## 要点速记
1. 修几何前跑 Geometry diagnostics 并存 set，修复工具直接选该 set。
2. Rigid/耦合/惯性类定义一律用 reference point，别依赖顶点。
3. 想在所有实例生效用 part set，只在一处加载用 assembly set。
4. 建 surface 时先 Flip a surface 统一颜色再选色，避免选反侧。
5. Unsorted node set 用 Python 表达式排序控制节点顺序。
6. Stream 结果要留存就录 macro，ODB 不存 stream。

## 关联
- **ch082**：Virtual Topology 操作页（自动创建/合并面/合并边/忽略/恢复）。
- **ch080**：Query toolset 总览。
- **ch079/ch080**：partition 与集合配合定义区域。
- **ch006**：selection groups 与视口选择方法。
- **外部概念**：*NSET/*ELSET/*SURFACE；general contact；generalized plane strain 单元。
