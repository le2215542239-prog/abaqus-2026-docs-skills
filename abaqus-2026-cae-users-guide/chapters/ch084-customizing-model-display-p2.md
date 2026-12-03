# Chapter 084: Customizing model display（2/3）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：多重 color mapping、Auto-Color List、color macro、Display Group toolset（创建/Boolean 运算/选择方法/绘制/多视口）、Overlay Plot（Overlay Plot Layer Manager）、View Cut（形状/显示/重定位/合力合力矩/XFEM/优化/slicing）

## 核心要点
本章三个显示工具集：Display Group（**Tools → Display Group**）控制视口显示哪些对象；Overlay Plot（**View → Overlay Plot**）一个视口叠多图；View Cut（**Tools → View Cut**）切开模型看内部，Visualization 模块还能算截面合力/合力矩。

## Display Group
- **组成**：一次 Boolean 运算只能涉及一种组件类型；混合类型靠增量多次运算。可用组件随模块变化：part 相关模块（几何/datum/单元/节点/参考点/集合/已有 display group）；assembly 相关模块（加 part instances、assembly wires、surfaces）；Visualization ODB（再加坐标系与 tie/coupling/rigid body 约束）。
- **Boolean 运算**：**Replace / Add / Remove / Intersect / Either**（Create Display Group 对话框）；toolbar 另有 Replace All 与 Undo/Redo；toolbar 的 Replace Selected/Remove Selected 是先在视口选组件的同义操作。
- **选择方法**：Pick from viewport；Element/Node labels（`1:10`、`1:10:2`）；Visualization 还可按 Element type、Material/Section assignment、Composite Layups/Plies、**Result value**（按场变量值过滤，节点外推+平均，默认阈值 75%，忽略当前 display group；空区间得空组）；Set/Surface/Internal sets 名；All；坐标系（Odb/User/All）。
- **默认行为**：未特选节点时组内默认含所有单元连接的全部节点；一旦选过特定节点，后续运算只含所选节点。
- **内置 All 组**：自动包含当前 part/assembly/ODB 全部对象，不可编辑/改名/删除，用于一键回到整体显示。
- **保存与持久性**：`Save As`（存视口内容）/ `Save Selection As`（存对话框所选）；默认仅存会话，可存 XML/.cae/.odb；**保存的 display group 不随模型改动更新**（删/抑制特征、partition 可能使其失效）。
- **访问范围**：只能在同类型模块使用（Part 模块建的组只在 Part/Property 可见）。
- **绘制**：非 Visualization：Tools → Display Group → Plot → 组名。Visualization：ODB Display Group Manager——Plot（替换）/Add（叠加）/Remove；组实例列表可 **lock/unlock**（锁定的组不受 plot state/选项改动影响，但视图操作与 color coding 仍影响全部；内容可编辑）；组按列表顺序绘制，重叠时排前者优先；可 synchronize 让所有组用同一 plot options。
- **多视口**：同一 display group 可用于不同视口/模型（须对每个模型有效）；link 的视口间可显示公共项（`Show common list between linked viewports`）。
- 删除被多视口使用的组时 CAE 警告：那些视口将重置为整体模型。
- 与 Assembly Display Options 的 Instance 页互斥：那里关掉的实例无法用 display group 显示。

## Overlay Plot
- **Overlay Plot Layer Manager**（View → Overlay Plot → Layer Manager 或 toolbox 图标）：创建层时层捕获当前视口全部内容；每层可改模型（开新 ODB）、plot type、plot options、view；可多 ODB 自动建层（co-simulation 对比）。
- 层操作：Move Up/Down 调叠放顺序；**Layer offset** 滑块沿屏幕 Z 向错开层（正值按列表顺序绘制、末层最上；负值反转）。
- 视图操纵：`View manipulation layer` 选 All/Current 决定作用于全部层还是当前层；3D compass 只能用于全部层。
- 同步：Layer Options 下的同步图标（view manipulation / plot state / plot options / field output）让可见层一致。
- 状态切换：manager 的 Plot Single / Plot Overlay（或 toolbox 图标）在单图与叠图状态间切换；overlay 态的自定义视图基于 overlay plot 坐标系。
- 备选：单 ODB 单步单帧要叠加变形/未变形/contour/symbol/material orientation，用 **Allow Multiple Plot States** 工具即可（单层）。

## View Cut
- **形状**：Plane（各模块都有）；Visualization 另有 Cylinder、Sphere、**Isosurface**（场变量等值面；默认 Override primary variable averaging=100% 保证切面连续，可关以用 Result Options 的阈值；变量须在体内部有值——面上存的变量不行；等值面切绑定创建时的 primary variable，不可改，可用不同变量的多个等值面切看交线）。
- **创建**：Tools → View Cut → Create（Create Cut 对话框）→ 命名、选形状（创建后不可改）、Isosurface 的 averaging 选项、`Follow model deformation`（Lagrangian 切——按 First/Last/Current 参考帧随模型变形）、平面/柱/球的定位方式 Key-in（原点+法向轴+可选 axis 2）或 From CSYS（带 `*` 的坐标系已存进 ODB）。新切自动激活，默认位于模型一半处。
- **显示**：below/on/above 三部分独立开关与 plot options（Visualization 可同时显示 above+below；其他模块一次一个；on 可设 cap color：Specify 固定色或 Use body color 动态跟随，开半透明时隐藏 cap，矢量格式 SVG/PS/EPS-vector 与 VRML/3DXML 导出不含 cap）。below 定义：平面=法向负侧；柱/球=半径内侧；等值面=isovalue 小于指定值。
- **激活数**：非 Visualization 一次一个激活切；Visualization 可勾 `Allow for multiple cuts` 多切同显（此时隐藏 free body cut）。选中 ≠ 激活；默认沿 X/Y/Z 平面各建一个切。
- **重定位**：平面可平移+绕两轴旋转；柱/球改半径；等值面改 contour value；非 Visualization 模块改模型后切面回到中点。
- **合力/合力矩**（仅 ODB）：可按 display group/element set/整模型计算；仅 solid 几何、composite solid section、shell/beam section；要求 ODB 含 NFORC（composite solid）或 SF/SM（shell/beam）；不支持轴对称模型；重定位/动画时实时更新；可在模型全长或指定区域按间隔显示矢量序列（slicing）。变形/未变形图数值可能不同（应力积分面积随单元与变形变）。
- **动画**：ODB 数据可带切动画；tessellated contour、swept/shrunk/extruded、medium 以上细化图不可用切。默认缓存切面结果提性能（可关以省内存）。
- **自动切**：打开含 XFEM 裂纹或优化结果的 ODB 自动建等值面切（signed distance=0 / 材料属性=0）；这类切不可创建/删除/编辑；激活时不显示边界条件。
- **Slicing 页**（仅 Visualization、单切激活）：沿切的全程或沿预定义 path 按间隔显示切片；可同时显示各切片处合力/力矩；旋转切可旋转切片与轴；折叠/大曲率模型切片可能同时切到多处——用 display group 或改 path 限制。多切激活时 free body 报告仍计入 cut-specific slicing 选项。
- 管理：View Cut Manager 选切后可 position/edit/copy/rename/delete；激活状态只存会话（可存 XML/.cae/.odb 保留）。

## 常见误区
- **指望 display group 跟随模型改动**：不会，改几何后要重建/编辑组。
- **在 Assembly Display Options 关掉实例后用 display group 找它**：找不到，先恢复可见性。
- **isosurface 切想换变量**：绑死创建时的 primary variable，须新建。
- **拿 view cut 合力对照不同 plot state**：变形/未变形间数值不同属预期。

## 要点速记
1. 复杂显示子集：Boolean 增量叠加，善用 Add/Remove/Intersect/Either。
2. 结果驱动筛选用 Result value；动画性能优先用 STATUS 场变量。
3. 多 ODB 对比用 overlay plot + layer offset 消除重叠视觉异常。
4. 截面内力：确认 ODB 已请求 NFORC/SF/SM，否则合力显示为空。
5. 切的重要定义（含激活状态）存 XML/.cae/.odb 才能跨会话。
6. XFEM/优化 ODB 打开即自动出切，别试图删它。

## 关联
- **ch083**：display options、color coding（与本章 display group/overlay 联动）。
- **ch085**：slicing 页细节收尾（本章已并入要点）。
- **ch078**：free body cut（view cut 合力是其延伸）。
- **外部概念**：contour averaging（Result Options）；Lagrangian vs Eulerian 切面。
