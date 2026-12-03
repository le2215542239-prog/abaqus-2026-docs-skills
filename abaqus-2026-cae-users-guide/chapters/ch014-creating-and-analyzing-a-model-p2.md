# Chapter 014: Creating and analyzing a model using the Abaqus/CAE modules（2/42）—— extrude/revolve/sweep/loft 参数与 Part module 各 toolset、Create Part 对话框

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：extrusion distance/direction、twist、draft；revolve axis/direction/pitch 截面控制；sweep path/profile；loft sections/path/tangency/self-intersection；Sketcher 配合；Datum/Feature Manipulation/Partition/Query/Reference Point/Geometry Edit/Set toolset；Part toolbox；Part Manager；Create Part 任务页与对话框

## 核心要点
本章讲四种成形方法的全部参数语义（Blind/Up to Face/Through All、draft、twist、pitch、loft 相切）与 Part module 八个 toolset 的职责；创建/编辑特征时逐参数对照本章。

## 关键概念与参数
### Extrude（Shape→Solid/Shell/Cut→Extrude）
- **距离方式**：Blind（指定距离，可后续编辑距离）；Up to Face（选单一目标面，可不平行于草图面、可非平面，但必须完全容纳挤出截面；之后只能改草图，要换面须重建特征）；Through All（仅 cut，完全穿透，之后只能改草图）。
- **方向**：创建时 Edit Extrusion 对话框点 Flip 按钮（视口箭头随之反向）；编辑已有特征用 Edit Feature 的 Flip extrude direction；新 part 的 base 特征无方向可选。
- **Draft**（拔模角）：内外环反向（外扩内缩，同向变锥，便于脱模）；可用于 solid/shell/cut 挤出；**带 draft 的实体不 partition 成结构化区域就不能划分六面体网格**。
- **Twist**（扭转）：绕平行于挤出方向的轴旋转轮廓；center of twist=草图中孤立点；pitch=扭转 360° 对应的挤出距离；用于扭转缆、螺旋齿轮等。

### Revolve（Shape→…→Revolve）
- 草图必须含代表旋转轴的 construction line；新 part 自动给过原点竖直构造线（可删了重画）；添加特征时需自画；多条构造线时提示选轴；可借助 datum axis 端点定位构造线做同心特征；草图可在轴任一侧但**不可跨线**。轴对称 part 的构造线在 Y 轴且只能画在右侧、不可删。
- Edit Revolution 对话框：角度、Revolve direction 箭头可 Flip；Include translation 加 pitch（360° 的轴向平移量，做弹簧/螺纹），Pitch direction 可 Flip。
- **截面控制**：带 pitch 时路径为螺旋线——`Sweep sketch normal to path`（截面始终垂直螺旋路径=保持草图截面，做螺旋弹簧）；不勾选则草图平行于轴，截面随 pitch 增大而畸变（圆变椭圆，做螺纹牙型）。编辑时用 Move sketch normal to path 切换。

### Sweep（Shape→…→Sweep）
先定 path 再定 profile 的两段操作；path 可用 Sketcher（二维）或选已有边/wire（三维，如 point-to-point spline wire）；profile 可草绘或选几何（solid/cut 选一个面，shell 选若干边）；profile 可偏离 path——CAE 把 path 平移到过 profile 处生成；`Keep profile normal constant` 控制 profile 朝向是否随路径转动；draft 用于直线 sweep 路径效果最好；草绘的 path/profile 之后可用 Feature Manipulation 编辑。仅 3D deformable/discrete part 可用。

### Loft（Shape→…→Loft）
- **Sections**：至少 2 个，可加中间截面；solid/cut loft 每截面必须为无分支闭环；shell loft 全开放或全封闭；可平面或非平面；创建后截面数与顺序不可改；不能直接改截面——改产生这些边的特征（推荐用 datum plane 上的 planar wire 作截面，最稳健）。
- **Path**（Transition tab）：Specify tangencies（默认，穿过各截面中心的光滑路径，可加端部相切条件）；Select path（选已有边/多条路径，必须光滑且按截面连接顺序；单路径 loft 类似变截面 sweep；路径不可直接编辑，可编辑生成 spline wire 顶点的特征）。
- **Tangency**（起止截面独立设置，影响随距离衰减，中间截面不受影响）：None（默认，非平面截面唯一选项，两端须同时 None，直线逼近）；Normal（端部 90° 离开/接近=局部像直挤出）；Radial（0°=像 90° draft；警告：两截面顶点数不同且两端都 Radial 可能失败）；Specify（Angle + Magnitude %，Normal≈90°/25%，Radial≈0°/25%）。
- **Self-intersection checks**（Feature Options 中勾选）：创建时检测自交，失败则不建 loft；复杂 loft 检测耗时显著；不检测则无论几何是否合法都创建。

## Part module 的 toolsets
- **Sketcher 配合**：建 base feature/加特征/改特征都自动进出 Sketcher；加特征须选草图平面，part 相对草图面的朝向由 CAE 规则决定。
- **Datum toolset**：datum 是 part 的 feature、随之重生、随 instance 出现；datum plane 可直接作草图面（草图投影到 part 上，解决无合适面时的定向孔）；datum axis 用于控制草图网格朝向；Sketcher 中 datum point 投影可选，但 datum axis/plane 不可引用。显示开关：View→Part Display Options→Datum。
- **Feature Manipulation toolset**：Model Tree 右键特征——Edit（改参数或进草图）、Regenerate（复杂 part 可推迟重生）、Rename、Suppress（不可 suppress base feature；父被 suppress 子同被 suppress；被 suppress 特征不可见/不可划分网格/不参与分析）、Resume（全部/最近一批/所选；父恢复子同恢复）、Delete（不可恢复）、Query（信息写 message area 并以注释写入 abaqus.rpy）、Options（Feature Options 调重生性能）。
- **Partition toolset**：partition 是 part 级 feature，所有 instance 共享；不想共享就在 Assembly module 建 independent instance 再 partition；已施加载荷/集后再 partition 原 part 可能使属性区域意外改变——先检查区域有效性。
- **Query toolset**（Part module 特有）：Part attributes（名称/space/type/shape/实体计数）、Regeneration warnings（因几何变化无法重生的 set/surface）、Substructure statistics（retained nodes、eigenmodes、载荷、恢复矩阵/质量矩阵可用性等）。
- **Reference Point toolset**：每 part 一个 RP；Model Tree 右键可改标签。
- **Geometry Edit toolset**：修复 invalid/imprecise 区域（配合 Query 定位）。
- **Set toolset**：创建 part sets（Part module 的 Set Manager 只显示 part sets）；实例化后 Assembly 自动生成对应的 part instance sets；可用于 Geometry Edit 选区与 Property module 的 section 指派。

## Create Part 对话框与任务流
字段：Name（不得与 model 同名）、Modeling Space（3D/2D planar/Axisymmetric；轴对称 deformable 可勾 Include twist 自由度）、Type（deformable/discrete rigid/analytical rigid/Eulerian）、Base Feature（shape+生成方式，**创建后不可改**；space/type 之后可用 Model Tree 右键 Edit 修改）、Approximate size（创建后不可改；草图阶段可用 Sketch 定制选项加大 sheet）。
任务流（Part→Create 或 toolbox 工具）：命名选参数→Continue→进 Sketcher（3D revolved 自动给 Y 轴竖直构造线，两侧可画不跨线；axisymmetric 构造线在左侧、只能画右侧）→swept part 先画 path 退出再自动重启画 profile→button 2 结束工具→prompt area Done→Edit Base Extrusion 输入 Depth（可选 Twist/Draft）或旋转角→显示新 part→继续加特征。
Part Manager：create/copy/rename/delete、Lock/Unlock（Status 显示 Locked）、Update validity/Ignore invalidity（Status 显示 Invalid / Invalid (ignored)）；context bar 的 Part list 切换当前 part。
Part Copy 对话框选项：完全相同复制 / Compress features（重生快但参数不可再改）/ Scale part by（连带压缩特征；可用于修正导入比例，或先缩小→修复→放大回原尺寸）/ Mirror part about plane（X–Y/Y–Z/X–Z，连带压缩；其他平面镜像用专门 mirror 工具）/ Separate disconnected regions into parts（拆分 IGES/VDA 缝合导入的连体 part；mesh part 也可拆分）。

## 常见误区
- **带 draft 的实体直接划六面体**：必须先 partition 成结构化区域。
- **loft 两端都 Radial 且截面顶点数不同**：可能创建失败。
- **先 partition 后发现属性跑偏**：partition 是 part 级 feature，会影响已指派区域。
- **改 loft 路径/截面本身**：不可直接改，要改生成它们的底层特征。
- **给 base feature 做 suppress**：不允许。

## 要点速记
1. 通孔用 Through All、定位孔用 Up to Face、定深用 Blind。
2. 弹簧用 revolve+pitch+Sweep sketch normal to path；螺纹保持不勾。
3. loft 截面用 datum plane 上的 planar wire 画，最稳。
4. 复杂 part 编辑时推迟 Regenerate，改完一次性重生。
5. suppress 做方案对比，delete 不可逆。
6. 镜像非主平面用专门 mirror 工具而非 Part Copy。

## 关联
- **ch013**：part/feature/type 概念与建模准则。
- **ch015**：各特征任务级步骤（extrude/revolve/sweep/loft/cut 等）。
- **ch016**：Edit Feature 对话框与 Property module 入门。
- **外部概念**：Sketcher（Sketch module）、Virtual Topology、Geometry Edit 修复技术。
