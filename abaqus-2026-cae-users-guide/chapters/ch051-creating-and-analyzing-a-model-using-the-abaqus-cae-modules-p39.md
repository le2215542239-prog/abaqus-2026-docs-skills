# Chapter 51: Creating and analyzing a model using the Abaqus/CAE modules（39/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Stand-alone sketches、Imported sketches、The Sketcher tools、The Sketcher sheet and grid、How Abaqus/CAE orients your sketch、Realigning the sketch grid、The Sketcher cursors and preselection、Using the chain method to select edges、Sketcher customization options 初始化/保存、Using the Query toolset in the Sketcher、Reference geometry、Construction geometry、Specifying precise geometry、Using constraints/dimensions/parameters、Fully constrained geometry、Modifying by dragging、Trim/Extend/Split/Merge、Patterns、Offsetting objects、Modifying or copying objects by selecting edges

## 核心要点
本章是 Sketch module / Sketcher 的概念总章：sketch 类型、图纸与网格、视图定向、光标与预选择、选择方法，以及约束（constraints）、尺寸（dimensions）、参数（parameters）三套几何控制体系和修改工具（拖动、trim/extend/split/merge、pattern、offset）。画草图、定位特征、排查过约束（magenta）时查本章。

## 关键概念
- **Stand-alone sketch**：存在模型数据库中、不与特征关联的二维轮廓；可编辑/复制/改名/删除，可用 sketch retrieve 工具并入其他 sketch（原点与当前 sketch 重合，可平移/旋转/镜像/缩放）。
- **Imported sketch**：导入 AutoCAD(.dxf)/IGES(.igs)/ACIS(.sat)/STEP(.stp) 文件为 stand-alone sketch；文件必须含可映射到 sketch 平面的二维轮廓，三维几何无法导入。
- **Reference geometry**：Abaqus/CAE 自动投影到 sketch sheet 上的已有边/顶点（限于与 sketch plane 共面者）及全部 datum 点/轴；用于定位与标注。未被使用的 reference geometry 会被丢弃。
- **Construction geometry**：构造线/圆/点，虚线显示，不进入特征；定义旋转特征轴；随 sketch 保存但退出 Sketcher 后不显示。
- **Constraints / Dimensions / Parameters**：无数值的逻辑关系 / 带数值的专用约束 / 命名后可进参数方程的变量。三者共同控制几何。
- **Fully constrained**：不改约束/尺寸/参数就无法改几何；Abaqus/CAE 以绿色显示；过约束（overconstraint）以 magenta 显示。
- **Preselection**：次光标（secondary cursor）跳到可选点上，所见即所选。

## 命令与操作路径
（提取文本中部分菜单路径因图标未提取而缺失，按工具集与对话框整理）

**Sketcher tools 能力一览**（main menu bar 或 Sketcher toolbox）：创建线/圆/弧/椭圆/圆角/样条；添加 construction geometry；加 constraints、dimensions、parameters；translate/rotate/scale/mirror；drag、trim、extend、split、merge；offset、linear pattern、radial pattern。

**图纸与网格（sheet & grid）**：sheet 恒为正方形，尺寸依所绘对象自动计算（新 part/stand-alone sketch 用默认 Sketch options：原点 0,0、网格对齐 1-/2-轴）。网格点默认吸附（Snap to grid，Sketcher Options → General tab 开关）；可见 gridlines 分 major（实线）/minor（细虚线，高放大倍数才显示）；可定制网格点间距、gridline 间距、minor 间隔数、sheet 尺寸。**Realign**：选顶点移动网格原点、选线使其平行 X 轴旋转网格、或重置；realignment 随 sketch 存入模型数据库，只作用于该 sketch。旋转后：左上角显示网格坐标（随定向变），右上角显示 sketch 坐标（不变），prompt area 输入的顶点坐标相对当前网格定向。

**Sketch 定向**：进入 Sketcher 时 sketch plane 平行屏幕。二维/轴对称：part 的 X/Y 轴与网格轴对齐。三维：先选面（或 datum plane），再选一条不垂直于该面的边（默认竖直置于网格右侧，可选其他方位；不能选 datum plane 的边；曲边结果依系统而定）。cut 特征视图向屏内切，非 cut（如拉伸实体）向屏外凸出。

**光标与预选择**：primary cursor（普通鼠标）+ secondary cursor（仅 Sketcher，确认前显示实际将选中的点）。预选择光标形状：顶点、●=线/曲线中点、×=交点、×——=线的投影、∘=线上任意点、+=gridline 交点。预选择符号还预示将自动施加的约束：垂直、∥=相切、H=水平、V=竖直。

**Chain 选择**（仅 Sketcher）：offset/copy 时可选一整条链（每个端点最多连一条边）；prompt area 在 individually / by chain 间切换；Shift+Click 追加、Ctrl+Click 取消。

**精确几何**：定位点时可在 prompt area 文本框输入 X/Y 坐标（相对 sketch 原点）；或先画图再用 dimension 工具（toolbox 或主菜单）标注并改值；修改已有尺寸用 modify dimension 工具。

**Query toolset**（Sketcher 专用）：main menu 或 Query toolset 工具；Detail query 可在 message area 列出未约束自由度数等信息，用于检查全约束进度。

**Customization 初始化/保存**：Sketcher options（snapping、preselection、construction geometry/dimension/parameter/constraint 显示、自动添加的约束与尺寸类型）仅存于会话；Sketch options（sheet size、grid、原点与轴对齐、文字高度/小数位）随每个 sketch 存入模型数据库。新建 part/stand-alone sketch 一律用默认 Sketch options。

## 约束/尺寸/参数速查

**约束类型表**（同一类型可多个实例；行为假定无其他约束）：

| Constraint | 作用 |
| --- | --- |
| Coincident (o) | 共享公共点；两直线变为共线 |
| Concentric | 弧/圆共圆心 |
| Equal length (/) | 所选线等长 |
| Equal radius | 弧/圆等半径 |
| Fixed | 固定弧/圆半径、线角度或顶点位置 |
| Horizontal (H) / Vertical (V) | 对齐 sketch 的 X/Y 轴（不受网格定向影响） |
| Equal distance (\|\|) | 顶点到两顶点/线等距 |
| Parallel (//) | 线平行 |
| Perpendicular | 线垂直 |
| Symmetry (\|) | 关于所选对称线对称 |
| Tangent | 最近点处相切，至少一方为曲线 |

**Dimensions**：线性（点-点/线-线/点-线）、Angular（两线夹角，度）、Radial（圆/弧/圆角半径，椭圆长短半径）。Reference dimensions 标注已被他处控制或投影得来的量，值加括号并自动更新。参数化：给尺寸命名 parameter 后可建参数方程（如 `dim2=(dim1)/2`）；**参数只能在同一 sketch 内定义和使用**，Parameter Manager 中的顺序决定引用次序（被引用的须在前）。

**修改工具**：
- **Dragging**：一次拖一个顶点/边/构造几何/尺寸文字；受 During drag 约束解法与约束限制；不精确，精确移动用尺寸/参数或向量法。
- **按边移动/复制**：Translate（向量起终点）、Rotate（中心+角度，正=逆时针）、Mirror（任一直线或构造线为镜像线，自动加 mirror constraint）、Scale（中心+比例因子）。移动受约束解法影响；复制不受约束影响；不能跨 sketch 复制。
- **Trim/Extend**：选第一条边（靠近要改的一端）再选第二条边定交点；样条可 trim 不可 extend。**Auto-trim**：最快删段，preselection 高亮可删段，不拆分相交边。**Split**：在交点处把第一条边断开（多交点时取离光标最近者）。注意：split/trim 样条后形状保持但控制点被删，不能再编辑形状。**Merge**：闭合小缝隙（Project Edges 或导入造成的对不齐），大缝隙应改用拖动。
- **Offset**：选连续无分支的开/闭环，给定距离，预览选方向；偏移使曲线半径 ≤0 时以新顶点连接邻边。
- **Patterns**：Linear（份数+间距+方向，可加第二方向成矩阵，方向可选 sketch 中的线，默认正向可反转）；Radial（份数+首末拷贝间角度，正角=逆时针，可选中心点）。大量拷贝时关掉 Preview 以免变慢。

## 代码示例
本章为 GUI 操作指南，无代码示例。

## 常见误区
- **过约束（magenta）未解决就退出**：过约束的 sketch 不能用于建特征或存入模型数据库；解决法：undo、删约束/尺寸、或把多余尺寸改为 reference dimension。
- **给 reference geometry 标尺寸导致 magenta**：须把该尺寸改为 reference dimension（自动加括号）。
- **跨 sketch 引用参数**：不允许；参数只在定义它的 sketch 内有效。
- **导入 sketch 离原点太远**：部件远离原点会降低分析精度；把 sketch 顶点移近网格原点。
- **导入含三维几何的文件**：无法转为 sketch，文件必须是二维平面轮廓。
- **用 Merge 闭合大缝隙**：会显著改变几何；大距离移动用 drag 工具。
- **以为 reference geometry 一直保留**：未被用于定位/标注的 reference geometry 退出时被丢弃。

## 要点速记
1. 绿色=全约束，magenta=过约束；建特征前必须消除 magenta。
2. construction geometry 不进特征、退出即隐，但随 sketch 保存，旋转轴靠构造线定义。
3. 三维 sketch 定向 = 选面 + 选边（边不能垂直于面）；cut 向屏内、实体向屏外。
4. 参数方程前先给尺寸命名，且被引用参数须在 Parameter Manager 中排前面。
5. split/trim 样条会失去控制点；merge 只补小缝。
6. Sketcher options 只管当前会话，Sketch options 随 sketch 入库。
7. 大 pattern 先关 Preview 再调参数。

## 关联
- **ch050**：Sketch module 的进入/退出与 stand-alone sketch 角色（本章前导页）。
- **外部概念**：Feature Manipulation toolset、Project References / Project Edges 工具、Auto-Dimension 工具、Partition toolset 的 sketch 分割法。
