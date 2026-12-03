# Chapter 015: Creating and analyzing a model using the Abaqus/CAE modules（3/42）—— Part module 特征创建任务页全集

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Create Part 的 modeling space/type/base feature/approximate size 任务页；add feature 概览；solid/shell/wire/cut 全部任务页（extrude、revolve、sweep、loft、planar、from solid/shell、from edge、point-to-point、round vertices、hole）；mirroring（在 ch016）

## 核心要点
本章是 Part module Shape 菜单全部工具的逐步骤操作手册；所有 3D 特征共享同一套"选草图面→定草图原点→选定向边→草绘→完成对话框"流程，掌握一次即可类推。

## 关键概念
- **通用草图进入流程**（所有 3D 特征一致）：
  1. Sketch Origin：Auto-Calculate（默认）/ Specify（点选或输入三维坐标，可勾 Set as session default）/ Session Default。
  2. 选草图平面：planar face；无合适面时可选 datum plane 或 orphan element face（planar shell/wire 只许 datum plane）。选不中用 Selection toolbar 调整。
  3. 选一条边定 Sketcher 网格朝向：边不得垂直于草图面；默认"竖直且在右"，可从列表改朝向；无合适直边时先建 datum axis 代替。
  4. 进入 Sketcher 后 CAE 自动旋转 part 对齐网格；可用视图工具观察，reset view 还原。
- **Keep internal boundaries**：sweep/revolve/extrude 类特征可勾选，保留新特征与原 part 间生成的面/边——可能形成可结构化/扫掠网格的区域，免去 partition。
- **Cut 只作用于几何**：cut 区域内的 orphan elements 不受影响。
- **Twist/Draft 互斥与限制**：draft 角须 >−90° 且 <90°，正角=外扩内缩；shell 特征用 draft 时 profile 不能是不连续轮廓（否则逐面单独拔模、边不连接）；sweep 中 draft 与 Keep profile normal constant 互斥。

## Solid 特征（Shape→Solid，仅 3D part）
- **Extrude**：流程见上；Edit Extrusion 对话框——方向箭头可 Flip；end condition：Blind+Depth 或 Up to Face（目标面可不平行、可非平面、须完全容纳挤出截面、**不能是 datum plane 或 orphan 面**）；可 Include twist（pitch；草图须含且仅含一个孤立点作 center of twist，否则返回 Sketcher 补点/选点）或 Include draft；可 Keep internal boundaries。
- **Revolve**：草图须含 construction line 作旋转轴（用 horizontal/vertical/angle/oblique 构造线工具；多条时提示选轴；可借 datum axis 端点定位）；草图不可跨轴；Edit Revolution：角度、Revolve direction Flip、Include translation+pitch（Pitch direction Flip）、Sweep sketch normal to path（仅含 pitch 时可用）、Keep internal boundaries。
- **Sweep**（Create Solid Sweep 对话框）：Path 选 Sketch（二维，路径可闭合但端点须光滑相接、连续不分支、实体不自交）或 Edges（三维，选边/wire，Yes/Flip 定方向）；Profile 选 Sketch（必须封闭、位置任意——沿平行路径扫）或 Face（选已有面）；已定义项旁标 (Defined)；选项同 extrude（twist/draft/normal constant/internal boundaries）。
- **Loft**：不用 Sketcher——截面与路径的边必须已存在（先用 point-to-point spline wire 造）；≥2 截面（solid/cut 闭环无分支；shell 全开或全闭）；路径默认同心光滑曲线可加拉筋相切，或自选连续光滑路径（不光滑报错）。
- **From Shell**（Shape→Solid From Shell）：选要转实体的壳面，button 2；多面时 CAE 自定加料方向，单面时箭头示向可 Flip；沿箭头方向填充成实体。

## Shell 特征（Shape→Shell）
- **Extrude / Revolve / Sweep / Loft**：与 solid 对应工具同流程（sweep 的 Profile 还可选 Edges 选多条边）；end condition 只有 Blind / Up to Face（无 Through All）。
- **Planar**（Shape→Shell→Planar，任意 modeling space）：2D/轴对称 part 直接进 Sketcher 对齐 X/Y 轴；3D part 选平面或 datum plane；壳只生成在伸出 part 面的区域，**不能与面重叠**。
- **From Solid**（Shape→Shell→From Solid）：选要移除的 cell，其余面转壳=抽空实体；配合先倒圆角可快速做曲边壳。

## Wire 特征（Shape→Wire）
- **Sketch（planar wire，任意 space）**：流程同 planar shell；与面重叠的部分被去除。
- **Point-to-point**（任意 space；Part module 中 polyline 或 spline，Assembly/Interaction 中只能 polyline）：可选 disjointed / chained 点或连地（ground）；merge 选项（仅 Part module）：imprint（生成边）、merge（并入 part）、separate；可同时创建含 wire（及顶点）的 geometry set；装配级 wire 用于 connector 且不可划分网格。
- **From Edge**：选 3D shell/solid 的边，CAE 移除相邻面（必要时实体转壳），失面边全部变 wire；**该特征不可修改**。
- **Round vertices**：选顶点（Shift 加选/Ctrl 取消）→Done→输入半径→Done。

## Cut 特征（Shape→Cut）
- **Extrude**：任意 space（2D/轴对称直接在 part 平面草绘且恒为通孔）；3D 流程同 solid extrude，end condition：Blind / Up to Face / Through All；可加 twist/draft。
- **Revolve**：仅 3D；流程同 revolved solid。
- **Sweep**：仅 3D；流程同 swept solid。
- **Loft**：仅 3D；规则同 loft。
- **Hole（圆形孔）**：part 须至少有两条直边（圆柱类 part 不可用）；以到两条直边的距离+直径定位；2D/轴对称恒通孔，3D 选 Through All 或 Blind；距离、直径、盲孔深度可事后编辑，**通孔/盲孔类型不可改**。

## Create Part 参数任务页
- Modeling space：3D / 2D planar / Axisymmetric（轴对称 deformable 可含 twist 自由度）。
- Type：part 类型贯穿后续模块——rigid 不能赋 section/材料、analytical rigid 不能划分网格、Eulerian section 只能给 Eulerian part；建 rigid part 后还须创建 reference point。
- Base feature：选项随 space/type 联动；**创建后不可改类型**；base feature 的修改会联动子特征移动或重生失败。
- Approximate size：10⁻³–10⁴，取成品最大尺寸；单位须全模型一致；建后不可改（Sketcher sheet 不够大时用 Sketch customization 加大）。

## 常见误区
- **Up to Face 选 datum plane**：不允许，须选实体面。
- **loft 想现场画截面**：loft 不进 Sketcher，先备好边。
- **shell 用 draft 且轮廓不连续**：边会散开。
- **planar shell/wire 想盖住已有面**：重叠部分被自动去除。
- **2D part 找 Through All 之外选项**：2D/轴对称 cut 恒为通孔。

## 要点速记
1. 一套草图流程走天下：面→原点→定向边→草绘→对话框。
2. 定向边不合适就先建 datum axis。
3. 想六面体网格，建特征时勾 Keep internal boundaries。
4. 抽空用 Shell From Solid，加料用 Solid From Shell。
5. 打圆孔用 Cut→Hole，比画圆拉伸快且参数可改。

## 关联
- **ch014**：extrude/revolve/sweep/loft 参数语义详解。
- **ch016**：Edit Feature、round/chamfer、mirror 与 Property module 入门。
- **ch006**：Selection toolbar 与选面技巧。
- **外部概念**：Sketcher 工具（Sketch module）、connector wire。
