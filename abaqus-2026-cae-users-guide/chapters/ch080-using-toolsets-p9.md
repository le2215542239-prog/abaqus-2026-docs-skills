# Chapter 080: Using toolsets（9/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Partition 的 face/cell 分割方法总览与全部操作页、Query toolset（general queries、module-specific queries、mass properties 查询）

## 核心要点
本章前半是 Partition toolset（**Tools → Partition**，Type=Edge/Face/Cell）全部方法的操作细节；后半是 Query toolset（**Tools → Query**，Job 模块不可用）的查询项总览与 mass properties 详解。

## Partition：Edge 方法操作
- **Specify parameter by location**：边上点选位置，不满意再点，满意点 prompt area 的 **Create Partition**。
- **Enter parameter**：输 0–1 参数（箭头指示增大方向）；此法建的 partition 可用 Feature Manipulation 改参数。
- **Pick midpoint/datum point**：选中点或边上 datum point；不能直接改，移动所依据的点则 partition 跟随。
- **Use datum plane**：选一组边+一个 datum plane，交点处分割；适合对齐一组 partition。

## Partition：Face 方法
- **Sketch**：直接在面上草绘，或在 datum plane/平行面上草绘后投影；3D 时须选一条不垂直于草绘面的边定 Sketcher 网格方向（默认竖直居右，可改；没合适边就建 datum axis）；投影距离三法：**Through All**（选方向）、**Enter Value**（默认值即贯穿，事后可改距离）、**Select Point**（点定方向与距离）。草绘可超界面边界，partition 不越出面边。
- **Shortest path between 2 points**：两点间最短路径（曲面得曲线）；点可不属于该面甚至属于别的 instance。
- **Curved path**：选面上两条边（不必连续，夹角须 <180°），各取一点，生成与两边垂直的 Bézier 曲线。
- **Use datum plane**：选面+datum plane。
- **Extend another face**：用另一面（平面/圆柱/圆锥/球面，可属别的 part）的延伸交线分割。
- **Intersect by other faces**：用与其他面（相交或相切）的交线；Assembly 模块可跨 instance 分割，适合定义接触/约束区域；part 只有一个面时报错。
- **Project edges**：把边垂直投影到面上分割；可只用投影或沿切向延伸到面边界；非平面/投影不连续会明显改变投影形状；边可属 active 或 reference representation（中面模型）。
- **Auto-partition**：仅 Mesh 模块；quad 自由网格前先把面分成 3–5 逻辑边的区域，便于人工查看/修改后再划分。

## Partition：Cell 方法
- **Define cutting plane**：平面贯穿 cell；三法定面——Point & normal（点+直边/datum axis 法向）、3 Points（不共线三点）、Normal to edge（边上一点+法向沿该边，边可为曲线但不能用 datum axis；适合垂直曲边切）。
- **Use datum plane**：选 cells + datum plane。
- **Extend face**：把面（平面/圆柱/圆锥/球面）延伸成无限面切 cell；无限面不相交时报错；可跨 instance。
- **Extrude/Sweep edges**：扫掠边集（须同面、同 part、相连）为剖面。**Extrude along direction**：路径为直边/datum axis 且垂直剖面所在平面，无限延伸；**Sweep along edge**：路径起点须在剖面平面内且切向垂直该平面，partition 只延伸到路径末端。
- **N-sided patch**：连边环（Loop 自动搜环 / Edges 手选闭环）或 3–5 个 corner points（在 cell 边界边上；两点间有边则沿边弯曲，无边则直连连可能不完整）；patch 必须完全贯穿 cell；结果不越出 patch——适合局部隔离分割。
- **Sketch planar partition**：在平面/datum plane 上草绘平面分割；常用于断裂力学裂纹面。

## Query toolset
- 入口：**Tools → Query**（Job 模块不可用）；结果在 message area 并写入 replay file；方向类查询（壳法向、梁切线、mesh 缝隙、stack 方向）用箭头/高亮显示。
- **General Queries**：Point/Node（坐标，可选局部 CSYS）、Distance（两实体最短距+分量）、Angle（Face/Curve：边-边/面法向/边-面法向，恒正 ≤180°；或 3 Points）、Feature（名称/状态/父/子/参数）、Shell element normals（shaded 显示：顶面棕、底面紫；轴对称 wire 用青色箭头；Property/Mesh 模块可反转）、Beam element tangents（青色箭头）、Mesh stack orientation（hex/wedge 顶棕底紫、quad 箭头、不一致面红色高亮；不含 composite layup 中的改动）、Mesh（toggle `Display detailed report` 得 Mesh statistics 表，可按 instance/单元类型分组）、Element（编号/拓扑/Abaqus 单元名如 C3D8I/连接性）、Mesh gaps/intersections（输节点-面最大距，高亮穿越/过近边界面的单元边）、Mass properties、Geometry diagnostics、Sets/Surfaces（含 Highlight 开关）、Geometry/Element face normal（可选 CSYS，曲面须给评估点）、Advanced distance（两组实体间最小距离，可按 set 选）。
- **Module-specific queries**（部分）：Part——part attributes、regeneration warnings（set/surface 因几何改动无法重生时列出原名/原面数/现面数）、substructure statistics；Property——section assignments、缺 section 区域、beam/material/rebar orientations、ply stack plot（新视口显示复材层合剖面）、disjoint ply regions；Assembly——instance attributes 与位置（原点、平移/旋转合计、约束数）；Mesh——Free/Non-manifold edges、Unmeshed regions、Unassociated geometry；Visualization——Probe values、Stress linearization、Active elements/nodes、ply stack plot；Step/Load 只有 general queries。

## Mass properties 查询要点
- 可选整个 assembly/part、part instances、几何区域、面（总面面积）、单元、单元面；Options 里调精度（Low/Medium/High，仅几何选择）、默认密度/厚度、`Use mesh when available for accurate properties`、惯性矩参考点。
- 警告情形：缺 thickness（或为 0 / 变厚度）→排除质量/质心/惯性矩；密度缺失→排除质量类计算但保留面积/体积；缺 section assignment→同上；shell offset 与 reinforcement 不计；composite section 用 smeared properties；wire 上 nonstructural mass 不计；未划网几何的质心/惯性矩精度低。
- CAE 按连续体分布质量计算，求解器按离散模型计算——粗网格时与 .dat 中惯性矩可能差别大；Visualization 模块始终按未变形模型数据算。
- 未关联几何的网格与几何共存会重复计体积/面积——先查 unmeshed regions/unassociated geometry。
- 有 Eulerian section 指派的 part 不能查质量属性（Eulerian part 本身无该指派时可查）。

## 常见误区
- **Sweep path 不满足约束**：Extrude 须路径⊥剖面平面；Sweep 须起点在剖面平面且切向⊥该平面。
- **N-sided patch 用不连通点**：patch 只直连点、不沿 cell 轮廓，partition 可能不完整。
- **拿 CAE 质量属性对照求解器 .dat**：粗网格时惯性矩差异可能很大，属预期。
- **在 Job 模块找 Query**：Job 模块没有 Query toolset。

## 要点速记
1. 面分割首选 Sketch——可参数化、可事后改尺寸。
2. 跨 instance 定义接触区域用 Intersect by other faces。
3. 局部隔离分割用 N-sided patch，它不越界。
4. 要控制 quad 自由网格，先 Auto-partition 再手动调。
5. 查质量前补齐 density/thickness/section，否则对应区域被排除。
6. 几何诊断与 unassociated geometry 查询是修复与网格工作的入口检查。

## 关联
- **ch079**：Partition 引入与边分割概念、Geometry Edit。
- **ch081**：几何诊断工具操作、Reference Point、Set/Surface toolset。
- **ch074/ch075**：Datum toolset——partition 大量使用 datum plane/axis。
- **外部概念**：Sketcher（Sketch module）；free meshing 的逻辑边分区。
