# Chapter 52: Creating and analyzing a model using the Abaqus/CAE modules（40/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Sketcher 定制选项（preselection、sheet/grid、realign grid、construction geometry 显示、coplanar 投影上限、undo 级数、dimension 格式、constraint 定制、背景图片）与绘制工具（点、线/多边形、矩形、圆、三种 arc、椭圆、fillet、spline、construction lines/circle、Set as Construction）

## 核心要点
本章覆盖 Sketch module 的 Sketcher 定制选项（Sketcher Options 对话框各字段）与基本几何绘制工具。查本章的场景：要调整草图栅格/吸附/约束行为，或要查询某个绘制工具的用法与限制。

## 关键概念
- **Preselection（预选）**：光标靠近对象时高亮显示，便于选择；还用于指示将创建的 horizontal、vertical、colinear、perpendicular、coincident 约束。默认启用。当预选点与栅格点同时靠近光标时，preselection 优先于 snap-to-grid。
- **Sheet size**：草图板边界恒为正方形，边长等于 sheet size。创建 part/stand-alone sketch 时由 approximate size 推算初始值（part：10⁻³–10⁴ 单位；sketch：10⁻³–10⁵ 单位）。Abaqus/CAE 无特定单位制，但模型内单位必须一致。
- **Grid spacing / Minor intervals**：主栅格线间距；minor gridlines 在放大时才显示（动态显示），用于精确定位。显示 minor 需同时显示 major。
- **Realigning the sketch grid**：改变栅格原点或旋转后，视口左上角显示 grid coordinates（相对当前栅格），右上角显示 sketch coordinates（相对原始栅格，不随重对齐变化）。realign 不改已有几何，只影响新绘制实体；例外：水平/竖直 dimension 始终对齐默认栅格旋转。
- **Construction geometry**：辅助定位的虚线几何，不出现在 part 上；水平/竖直/斜/角度 construction line 还可用作旋转体/面的旋转轴。
- **Dimension 格式**：默认文本高度 12 points，与 sheet size/zoom 无关；Decimal places 控制小数位；Show dimensions 可隐藏标注；Show parameter names 显示参数名而非数值。
- **Constraint 定制**：constraint 是非数值几何关系；Sketcher 求解方法在拖拽/编辑时维持约束，但 sketch modification 工具（如 Translate）可强行越过约束（Fixed constraint 也能被 Translate 移动）。
- **Undo 级数**：默认 10 级，作用于会话内所有草图；切换草图或切换模块时清空 undo 缓存。复杂大草图可减少级数提升性能。

## 命令与 API（Sketcher Options 对话框字段）
入口：Sketcher 工具栏 → 打开 **Sketcher Options** 对话框（各定制项分布在不同 tabbed page）。

| 字段/选项 | 位置 | 作用与存储范围 |
| --- | --- | --- |
| **Preselect geometry** | Options 开关 | 开关预选；设置保留整个 CAE 会话、对所有草图生效 |
| **Sheet size** + **Auto** toggle | sheet/grid 页 | Auto 解锁字段，控制 CAE 是否自动改当前及新草图的 sheet size |
| **Grid spacing** + **Auto** toggle | 同上 | 主栅格间距（与 sheet size 同单位）；Snap to grid 启用时光标吸附栅格点 |
| **Minor intervals** | 同上 | 每条主栅格线之间的细分数 |
| **Show gridlines** | 同上 | 显示/隐藏 major 与 minor gridlines |
| **Show construction geometry** | 同上 | 隐藏 construction geometry；预选仍会对隐藏构造几何的交点吸附 |
| **coplanar 投影上限** | feature 创建/编辑时 | 自动投影到背景的 coplanar entities 数量上限，默认 300，会话级 |
| **undo 级数** | Options | 默认 10；会话级，换草图/换模块清空缓存 |
| **Dimension text height / Decimal places / Show dimensions / Show parameter names** | Dimensions tabbed page | 文本高度与小数位随草图保存；其余 dimension 选项会话级 |
| **Show constraints / Add constraints during entity creation / linear & angular tolerance / Auto-Constrain 类型** | Constraints 页 | constraint 定制选项整个会话生效，不随草图或模型保存 |
| **背景图片** | Images 页 | 添加图片后可在 Sketcher 背景显示（仅 Sketch module），可移动、水平/竖直拉伸，视口缩放时按比例缩放 |

注意：sheet size 与 grid 设置随当前草图保存；新草图沿用最近设置决定是否重算与是否显示栅格。背景图片仅存在于会话中，不写入 model database 或 output database；支持格式 .bmp、.png、.tif、.xpm、.pcx、.ico、.tga、.rgb。Sketcher 背景图与 module-wide 背景图同时开启时，进入 Sketch module 后 Sketcher 图在上层。

## 代码示例
本章为 GUI 操作指南，无代码示例。

## 参考表（绘制工具对照）
所有工具均在 **Sketcher toolbox** 中选取；绘制过程由 prompt area 提示引导；结束方式三选一：窗口任意处点击 mouse button 2 / 选择 toolbox 中其他工具 / 点击 prompt area 的 cancel 按钮。

| 工具 | 用法要点 |
| --- | --- |
| isolated point | 在目标位置逐点点击 |
| lines / polygons | 按顺序点击各点连成线段、连续折线或多边形 |
| rectangle | 点击两个对角 |
| circle | 圆心 + 圆周上任意一点 |
| arc（Center with Two Endpoints） | 圆心 + 两个端点 |
| arc（Through Three Points） | 两个端点（选第二端点时显示预定半径示例弧）+ 弧上第三点 |
| arc（tangent to a line） | 在选定点处与线/曲线相切，止于第二选定点 |
| ellipse | 圆心 + 第一轴端点 + 距第一轴决定第二轴长的任意点；椭圆的 radial dimension 含 major 和 minor radius 两项；不能拖动顶点改尺寸，须编辑 radial dimension |
| fillet | 输入半径后选两条 line 或 circle（构造圆亦可）；之后移动所选线/圆时 fillet 随动并保持相切 |
| spline | 连接一系列点，三次样条拟合，一阶二阶导连续；创建后不能增删顶点（须删除重画）；仅端点成为 part 顶点，中间点不出现在 Sketcher 之外 |
| horizontal construction line | 平行于栅格 X 轴 |
| vertical construction line | 平行于栅格 Y 轴 |
| oblique construction line | 两点定义任意斜线 |
| angled construction line | 与栅格 X 轴成指定角度 |
| construction circle | 圆心 + 圆周点 |
| Set as Construction | 选中项（可 drag-select、ShiftClick、CtrlClick 多选，红色高亮），prompt area 点 Done 或 mouse button 2 后转为虚线构造几何 |

## 常见误区
- **以为 realign grid 会带动已有几何**：只影响新实体；已有 horizontal/vertical construction line 不随栅格旋转变化，但水平/竖直 dimension 始终对齐默认栅格。
- **解析刚性面上的大角度圆弧**：属于 analytical rigid surface 的弧不能大于 180°，需拼接两段弧；deformable body 与 discrete rigid surface 无此限制。
- **在 spline 上补顶点**：不支持，只能删除重建；要起始相切则在起点处放两个与目标线共线的相邻顶点（三点顶点 spline 即抛物线）。
- **忽视顶点位置影响网格**：草图点会成为 part 顶点，Mesh module 在这些顶点处放 fully constrained seeds 和节点，直接影响网格质量。
- **误以为 constraint 绝对不可违反**：constraint solution method 不阻止 sketch modification 工具越过约束（如 Translate 可移动 Fixed 约束的线）。

## 要点速记
1. 先设 sheet size 与 grid spacing，再开 Snap to grid 精确绘图。
2. 用 construction geometry 辅助定位；需要隐藏时用 Show construction geometry，吸附依然有效。
3. 网格 realign 只影响新实体；检查视口左上/右上两组坐标确认对齐状态。
4. analytical rigid surface 的弧勿超 180°。
5. 用 Set as Construction 把已有几何转构造线，而不是删了重画。
6. undo 默认仅 10 级且换模块即清空，大改前先考虑提升级数或分步保存。

## 关联
- **ch053**：Sketcher 的约束/标注/修改/阵列工具，与绘制工具配合完成草图。
- **ch054**：stand-alone sketch 的创建/保存/载入与视图重置。
- **外部概念**：The Sketcher cursors and preselection；How Sketcher customization options are initialized and saved；Working with background images and movies in viewports。
