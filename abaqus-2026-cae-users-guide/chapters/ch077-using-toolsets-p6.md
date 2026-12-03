# Chapter 077: Using toolsets（6/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Wrap mesh、Collapse/Grow short edges、Convert tri→tet / solid→shell、Merge/Subdivide layers、Copy mesh pattern、mesh-geometry associativity（查看/删除）、Insert cohesive seams、Refinement（Set size/Remove size/Remesh）、Edit Mesh undo/redo 与缓存、Feature Manipulation toolset 概念（regeneration/geometric state/cache/self-intersection/position constraint）与 Model Tree 管理特征、feature edit/rename/suppress

## 核心要点
本章收尾 Edit Mesh toolset（Mesh → Edit，Category=Mesh/Refinement 的各方法）并引入 Feature Manipulation toolset（Feature 菜单或 Model Tree 右键）管理特征生命周期。

## Edit Mesh：Mesh 类工具操作
- **Wrap**：把 X–Y 平面上的 planar orphan mesh 绕全局 Z 轴按半径卷成圆柱面；平面 (0,0) 点映射到 (R,0,0)。只能 wrap part（不能 wrap instance），要提前规划实例定位；360° 整圈卷后 seam 边可能有节点缝隙，用 merge nodes 缝合。脚本方法：`part.wrapMesh(radius=5.0)`。part 须为 3D modeling space（Model Tree 右键 part 可改）。
- **Collapse short edges**：Edge tolerance（默认约平均单元尺寸的 10%）以内短边合并端点；可 Specify 限定 element domain；structured mesh 可加 Thickness direction（用方向矢量量测单元）与 Reference edge（只检查拓扑平行于参考边的边；域含不连通分段时参考边只能用于单一连续段，需分多次操作）；确认前 CAE 高亮将坍缩的单元；无短边时报错并给出最短边长。二次单元域不可用。
- **Grow short edges**：选项同上；注意 CAE 完全不检查域外边，域内生长可能使域外单元过小或翻转；二次单元不可用。
- **Convert tri to tet**：封闭三角壳→四面体实体网格，orphan 网格专用，Yes 确认。
- **Convert solid to shell**：实体 orphan 网格自由面生成 tria/quad 壳；未合并节点的裂纹面两侧都生成。
- **Merge layers**：选相邻单元组+一条边定合并方向；非整层合并会警告网格不相容；二次单元不可。
- **Subdivide layers**：选单元后选边（一方向）/实体面（两方向）/All Directions（壳二、实体三）；会产生 nonconforming 网格时先警告。
- **Refinement**：Set size（输全局目标尺寸，圆圈预览）→ Remesh（线性/二次平面三角网格）；Remove size 保持边界尺寸只改善内部；hybrid part 可先 suppress 几何特征再 refine orphan 部分。
- **Associate Mesh with Geometry**（Mesh 菜单）：选顶点/边/面，关联的节点/单元边/单元面黄色高亮；Shift/Ctrl 加减选、by angle 可用；选择不受"最靠近屏幕"过滤限制（可选内部面/边），drag-select 时小心误关联。top-down 网格的关联自动建立、不可查看编辑。删除关联（Delete associativity）使相应网格变 orphan——用于固定部分网格、改其他区域几何。
- **Insert cohesive seams**：在裂纹区（选 solid cell 面、3D orphan 单元面、壳边、2D orphan 单元边）打开单元对并插入 pore pressure cohesive orphan 单元层；裂纹区须先划好网格；自动建辅助 set/surface 供后续 section 指派。

## Edit Mesh 的 Undo/Redo
- 对 Edit Mesh 与 bottom-up 网格支持多级 undo/redo；Edit Mesh 对话框 Undo 区的按钮旁有将撤销/重做操作的简述。
- 历史按所选 part/instance/assembly 分别记录，切换对象即切换历史。
- 缓存机制：以内存缓存记录编辑历史；缓存大小按单元数计（如 10 万单元网格 + 50 万单元缓存 ≈ 至少 5 级 undo）；要保证任意操作至少 1 级 undo，缓存设为不少于网格单元数。用 Part mesh / Instance mesh 查询单元数。
- 启用 undo 是全局且跨会话持久的；禁用 undo 释放内存并丢失全部缓存。任何改网格的新操作会使该对象的 redo 信息丢失；删区域网格、top-down 重划、导致删网格的 partition 也会清 undo/redo。

## Feature Manipulation toolset
- 入口：主菜单 **Feature**、Model Tree 右键特征、模块 toolbox。工具：Edit / Regenerate / Suppress / Resume / Delete。
- **作用域**：part 特征只能在 Part 模块编辑（改动自动应用到所有实例）；assembly 特征只能在 Assembly/Mesh 模块编辑。
- **Regeneration**：改特征后重算几何；默认只重生受影响的最少特征集；Feature Editor 里 `Regenerate on OK` 控制编辑后是否立即重生；Model Tree 黄色对勾 = 待重生；可强制重生（Feature → Regenerate 或 Features 容器右键）。
- **Geometric state 与 cache**：CAE 自动保存几何状态快照（默认每个 part 和 assembly 各 5 个），重生从最近快照起算；**Feature → Options** 调自动保存数量、手动保存当前状态、清空缓存；清缓存省内存但重生变慢；每个 model 独立缓存。
- **Self-intersection checks**：Feature Options 中开关，默认关；防止 loft 等复杂特征自相交（自相交特征可能无法划分网格）；开着会拖慢创建与重生。
- **Position constraints 重生顺序**：默认先重生所有位置约束再重生依赖它们的 partition/datum；若约束引用了在 Assembly 模块从 instance 上选出的实体，则改按创建顺序重生——先于约束创建的 partition/datum 可能不随 instance 移动；Feature Options 的 Constraints 字段控制该行为。
- **Suppress/Resume**：被 suppress 的特征不显示、不能 partition/划分网格、不参与重生、不写入 inp——**但引用它的 prescribed conditions 仍会写进 inp**，须 resume、改指到其他区域或删除该条件。suppress 父特征连带子特征；resume 子特征自动连带父特征，反之不连带。base feature 不能 suppress。
- **Delete**：删父特征连带全部子特征，不可恢复。
- **Edit**：只能改数值参数与截面草图；由屏幕拾取几何定义的特征不能改定义几何，须删了重建。
- **Model Tree 管理**：assembly constraints、suppressed、failed 特征在视口不可见，必须用 Model Tree 操作；可框选多个特征批量 suppress/resume/delete；特征图标显示状态；右键可查信息（message area 显示）、Rename。
- 复制 part 时可把特征列表简化为简单定义（Part → Copy），重生更快但不能再改参数。

## 常见误区
- **suppress 后直接提交作业**：引用被 suppress 特征的载荷/边界条件仍写入 inp，分析可能失败。
- **默认开着 self-intersection checks**：默认是关的；做 loft 类复杂特征时应主动打开。
- **以为 resume 父特征会带出子特征**：不会，须显式选择子特征。
- **wrap 后忘记缝 seam**：整圈 wrap 必须 merge nodes 缝合。
- **删关联后忘记 orphan 化后果**：被删关联的网格成为 orphan，后续几何修改不再影响它。

## 要点速记
1. 每次 orphan 网格编辑后核查 section/载荷/相互作用是否仍落在正确区域。
2. Collapse/Grow 加 reference edge 处理 structured mesh；二次单元域禁用。
3. Undo 缓存按单元数配置，至少等于网格单元数才能保底 1 级撤销。
4. 复杂模型先用 Feature → Options 调几何缓存与 self-intersection 策略再批量改特征。
5. 批量管理 suppressed/failed 特征只能走 Model Tree。
6. 编辑型特征只能改参数，定义几何变了就删旧建新。

## 关联
- **ch075/ch076**：Edit Mesh 概念与节点/单元工具。
- **ch078**：Feature resume/regenerate 操作页、Filter、Free Body Cut、Geometry Edit 开头。
- **ch013**：part 与特征的父子关系。
- **外部概念**：bottom-up meshing；pore pressure cohesive 单元；断裂力学建模。
