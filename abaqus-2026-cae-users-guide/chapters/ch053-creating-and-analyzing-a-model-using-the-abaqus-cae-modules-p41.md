# Chapter 53: Creating and analyzing a model using the Abaqus/CAE modules（41/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：自动约束/自动标注、单独添加 constraints/dimensions/parameters、parametric equations、编辑 dimensions、reference geometry、project edges、translate/rotate/scale/mirror/drag、trim/extend/auto-trim/split/merge、去 gap/overlap、修复短边、linear/radial patterns、offset、删除对象、undo/redo

## 核心要点
本章覆盖 Sketch module 中约束与尺寸标注（约束/标注/参数三类控制手段）、几何修改（移动复制、裁剪合并）、修复（去缝隙/短边）与阵列复制工具。查本章的场景：草图需要精确控制尺寸与几何关系、编辑已有草图或修复导入草图缺陷。

## 关键概念
- **Constraint**：非数值几何关系（horizontal、vertical、tangent、coincident、fixed 等），编辑时由 constraint solution method 维持。
- **Dimension**：数值化的特殊 constraint，用于精确定位尺寸与距离；是交互式工具，依赖 preselection 实时预览标注类型，接受类型与位置后可输入新值。
- **Parameter**：带变量名的 constraint，可取数值或其他参数的数学表达式（parametric equation）；可与当前草图的 dimension 关联（直接影响草图），也可独立存在（只在被草图参数引用时生效）。用 **Parameter Manager** 增删编辑，也可用其按钮把已选 dimension 转为参数。
- **Auto-Constrain / Auto-Dimension**：自动批量施加约束/标注；可添加的类型在 Sketcher Options 中选择（见 ch052 定制选项）。
- **Reference geometry**：用 **Project References** 把 edges、vertices、orphan element edges、orphan nodes 投影到草图平面——顶点/节点成为 isolated points，边成为 reference edges。
- **Project Edges**：把已有 feature 边投影进草图；prompt area 中 **Constrain to background** 开启时形状位置随原 feature 变化，关闭后为独立对象可自由编辑。
- **Undo/Redo**：Sketcher toolbox 中的 Undo/Redo 工具逐步撤销/重做草图操作（如先 undo 标注再 undo 圆）；不作用于视图操作（放大视图不会被 undo）；历史长度由 undo 级数设置（ch052）控制。

## 命令与 API（工具操作要点）
所有工具在 **Sketcher toolbox**；多数操作在 prompt area 中引导；结束方式：mouse button 2 / 换工具 / cancel 按钮。

**约束与标注**
| 工具 | 要点 |
| --- | --- |
| constraint tool | 打开 **Add Constraint** 对话框 → 选约束类型 → Apply → 选实体；对话框保持打开可连续添加，Cancel 关闭；translate/rotate/scale/mirror 等修改工具可越过约束 |
| dimension tool | 依赖 preselection 预览；preselection 关闭则交互预览不可用 |
| Auto-Constrain / Auto-Dimension | 自动施加，可添加类型由 Sketcher Options 控制 |
| Parameter Manager | 新建参数（输入或从 dimension 转换）；编辑参数/表达式 |
| Edit dimension | 修改 dimension 值；有 equal radius 等约束时联动修改所有受约束对象；关联参数时联动所有引用它的参数 |

**移动/复制（move and copy tools）**
| 工具 | 要点 |
| --- | --- |
| translate | prompt area 选 **Copy** 或 **Move** → 选对象 → 给向量起点/终点（可输入坐标）；Move 只能选 sketch+construction geometry，Copy 还可含 reference geometry；dimensions 不能 translate；后续向量都从上次结束位置起算 |
| rotate | Copy/Move → 选对象 → 选旋转中心 → 输入角度；dimensions 不能 rotate |
| scale | 绕指定点放大/缩小 lines、arcs、circles、ellipses、fillets、splines；Move 受约束与 solution method 控制，Copy 不受限 |
| mirror | 先选草图中已有直线作为 mirror line（sketch/construction/reference 直边皆可）→ Copy/Move → 选对象；dimensions 不能 mirror |
| drag | 一次只能拖一个 vertex/line/dimension；按约束与 solution method 联动修改相连对象，默认 **Minimum move**（移动最少实体满足约束）；Snap to grid 开启时吸附栅格线 |

**修改/修复（modify tools）**
| 工具 | 要点 |
| --- | --- |
| trim/extend | 选要保留一侧的边，再选目标边：第一条边裁剪或延伸到与第二条边的（潜在）交点，交点在第二边内部时第二边被 split；circle/ellipse 只有一条边，须先拆成 arc 才能 trim/extend；spline 不能 extend，trim/split 会删除控制点并固化形状 |
| Auto-trim | 删除光标最近的两个 trim 点之间的边段；边上只有端点作 trim 点时删除整条边；不能 trim fillet——裁剪 fillet 端点所在边会删除该 fillet |
| split | 在与其他 sketch/reference/construction 几何的交点处拆边；也支持 extended intersection（延长后才存在的交点）；用其他草图几何拆边时两条边都在交点处断开 |
| merge | 仅用于闭合小缝隙：移动缝隙侧顶点使其重合（可指定不动的顶点，其余顶点在容差半径内移向该点，也可双向移动）；先约束要保留位置的线/点再 merge；大缝隙请改用 drag |
| Remove gaps and overlaps | 修复导入草图（CAD 容差不同导致）；选边并给 tolerance，小于容差的缝隙/重叠被合并；迭代操作：默认 0.001 起步，未闭合则重选并加大容差 |
| Repair short edges | 两种方法：删除所有所选边，或选候选边并给 length tolerance（短于容差的被移除）；同样建议 0.001 起步迭代；应在 Remove gaps and overlaps 之后执行 |
| offset | 选一组相连边（仅 sketch geometry；construction/reference geometry 与 dimensions 不可 offset）→ 输入或接受默认 offset 距离 → prompt area 按钮接受或反转方向 |
| delete | 选对象删除，prompt area 过滤器可选 Geometry / Dimensions（含 parameters）/ Constraints，默认 Any 不限；sketch 与 construction geometry 可删，reference geometry 不可删；关联 dimensions/constraints 一并删除 |

**阵列**
| 工具 | 对话框字段 |
| --- | --- |
| linear pattern | **Create Linear Pattern** 对话框：Direction-1/Direction-2 各有 **Number**（1–1000，含选中对象；=1 即关闭该方向）、**Spacing**、**Angle**（选直边/直构造线定方向，默认 X/Y 正方向）、**Flip** 反向；至少一个方向 Number>1；sketch+construction geometry 可复制，reference geometry 与 dimensions 不可 |
| radial pattern | **Create Radial Pattern** 对话框：**Number**（2–1000）、**Total angle**（–360° 到 +360°，正值逆时针）、**Center**（默认草图原点，可改选草图中点）；复制限制同 linear |

两种 pattern 均有 **Preview** 预览；副本很多时预览影响性能，可 toggle off。

## 代码示例
本章为 GUI 操作指南，无代码示例。

## 常见误区
- **试图翻译/旋转/镜像 dimension**：dimensions 不能被 translate/rotate/mirror，需编辑其值。
- **用 merge 闭合大缝隙**：merge 只用于小缝隙，大距离移动用 drag。
- **project edges 后直接改投影边而困惑联动**：Constrain to background 开启时投影边随原 feature 走；要独立编辑须投影时关掉该开关。
- **一次给大 tolerance 去 gap**：应 0.001 起步逐步加大，避免过度合并改变几何。
- **先修短边再去 gap**：顺序应为 Remove gaps and overlaps → Repair short edges。
- **对 spline 期望可裁剪后继续编辑形状**：trim/split spline 会移除控制点固化形状。
- **parametric equations 页提取缺失**：原文该页仅提取到三角/双曲函数（cos、acos、cosh、sin、asin、sinh、tan、atan、tanh）说明，函数按钮标签与完整操作流程在提取文本中缺失，未硬编。

## 要点速记
1. 需要精确控制：先 constraint 定关系，再 dimension 定数值，最后 parameter 建立联动方程。
2. 修改 dimension 前先想清楚 equal 约束与参数引用会联动哪些对象。
3. project edges 时按需要决定是否 Constrain to background。
4. 移动复制类工具只有 Copy 才能含 reference geometry；dimensions 不参与平移/旋转/镜像。
5. 修复导入草图按顺序：去 gap/overlap → 修短边，均用小容差迭代。
6. pattern 大量复制时关掉 Preview 保性能。
7. undo/redo 只管草图操作不管视图，历史深度由 undo 级数决定。

## 关联
- **ch052**：Sketcher 定制选项（constraint/dimension 类型开关、undo 级数、snap）与本章工具直接配合。
- **ch054**：stand-alone sketch 的创建/保存/添加与视图重置。
- **外部概念**：Controlling sketch geometry；Constraining, dimensioning, and parameterizing a sketch；Specifying precise geometry。
