# Chapter 074: Using toolsets（3/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Changing icon assignments、Restoring toolbars、Datum toolset 概念（datum 角色/作为特征/CSYS 重要性）、datum point/axis/plane/CSYS 的全部创建方法及操作页

## 核心要点
本章核心是 Datum toolset：在任意模块经 **Tools → Datum**（或模块 toolbox 图标）打开 Create Datum 对话框，先选 Type（Point / Axis / Plane / CSYS），Method 列表随之切换，再按 prompt area 提示操作。datum 是构造辅助几何——不划分网格、不影响分析，要在模型上加真实几何（如边中顶点）请改用 Partition toolset。

## 关键概念
- **Datum**：作为特征存在的构造几何（点/轴/面/坐标系），可编辑、删除、suppress、resume。
- **Dependent vs Independent datum**：默认为 dependent（随所依赖几何重生；父特征被 suppress/delete 时 datum 同样被 suppress/delete）；创建时可选 independent；创建后二者不可互转。
- **Datum CSYS**：rectangular/cylindrical/spherical 三种；唯一可在创建时命名的 datum；用于材料方向、connector 方向、coupling constraint、inertia relief load、边界条件方向、part instance 定位对齐。提示选点时可选 CSYS 原点，提示选边时可选 CSYS 的轴。
- **坐标基准**：assembly 上的 datum 用全局坐标系；part 上的用 part 坐标系（不确定时先在 part 原点建默认 CSYS）。assembly 上输入坐标创建的 datum 不随 instance 移动；选中 instance 几何创建的 dependent datum 随 instance 移动。

## Datum 创建方法一览（Create Datum → Type → Method）

**Point**（点）：
- **Enter coordinates**：prompt area 输入 X,Y,Z。
- **Offset from point**：选点并输入偏移坐标。
- **Midway between 2 points**：两点中点。
- **Specified distance from 2 edges**：距两边指定距离。
- **Enter edge parameter**：选边后输入 0–1 的参数值（箭头指示参数增大方向，起点=0，终点=1）。
- **Project point on face/plane**：沿法向投影到面/平面，标记最短距离。
- **Project point on edge/datum axis**：投影到边或 datum axis。

**Axis**（轴）：
- **Principal axis**：与主轴共线。
- **Intersection of 2 planes**：两非平行平面（或其延伸）交线。
- **Straight edge**：与直边共线。
- **2 points**：过两点。
- **Axis of cylinder**：圆柱面轴线。
- **Normal to plane, thru point**：过点且垂直于平面。
- **Parallel to line, thru point**：过点且平行于边。
- **3 points on circle**：过三点所定圆的轴。
- **Rotate from line**：选边+旋转轴+角度旋转生成。

**Plane**（面）：
- **Offset from principal plane**：相对主平面偏移，正值沿该面法向正方向（如 Y–Z 面沿 X 轴）。
- **Offset from plane**：任选平面+法向+偏移（可输入值或选点）。
- **3 points**：过三点。
- **Line and point**：过边和点。
- **Point and normal**：过点且法向沿所选边。
- **Midway between 2 points**：两点中点、垂直于连线。
- **Rotate from plane**：选面+旋转轴+角度。

**CSYS**（坐标系）：
- **3 points**（最通用，优先用）：rectangular 系中第二点定 X 轴，X–Y 面过第二、三点；柱/球系同理选原点加可选两点。
- **Offset from CSYS**：相对已有坐标系偏移（输值或选点）。
- **2 lines**：rectangular 系中第一条边定 X 轴，X–Y 面过第二条边。

## 操作路径补充
- 创建入口：任意模块主菜单 **Tools → Datum** 或模块 toolbox datum 图标；编辑坐标用 **Feature → Edit** 后选 datum。
- 典型用例：在曲面上做盲孔拉伸切割时，先建与曲面相切的 datum plane 作为 sketching plane。
- 改 datum 只能改数值参数；要换定义几何必须删除重建。
- 用 display groups 控制 datum 在视口中的显隐。
- 图标指派（续上章）：Tools → Customize → Functions 页选函数 → Select Icon；Import 导入自定义图标；修改作用于所有自定义工具栏，默认工具栏/工具箱图标不可改。
- 恢复默认工具栏：Customize 对话框的 Reset 按钮——**重启 Abaqus/CAE 后才生效**，且点击 Reset 到重启之间的工具栏改动不保存。

## 常见误区
- **用 datum 代替 partition**：datum 不进入模型几何、不划分网格；要在边上加顶点或穿透 cell 加面，必须用 Partition toolset。
- **期望 datum 改依赖关系**：dependent/independent 一经创建不可切换，只能删了重建。
- **suppress 父特征后找不到 datum**：dependent datum 随父特征一起被 suppress/delete，属预期行为。
- **改 datum 的定义几何**：只能改数值参数，换几何必须删除重建。

## 要点速记
1. 建 datum 先想清楚建在 part 还是 assembly——决定坐标系基准与是否随 instance 移动。
2. CSYS 是唯一可命名的 datum，涉及方向定义（材料/connector/约束）时一律建 datum CSYS。
3. 优先用 "3 points" 法建 CSYS，最通用。
4. Edge parameter 取值 0–1，先看箭头确认参数方向。
5. 修改特征前注意其与 dependent datum 的父子关系。
6. Reset 工具栏后必须重启 CAE；期间改动会丢。

## 关联
- **ch073**：自定义工具栏/快捷键/图标（本章仅收尾两条）。
- **ch075**：datum plane 旋转法、CSYS 三方法操作页后续，Discrete Field 与 Edit Mesh toolset 开头。
- **ch079/ch080**：Partition toolset——datum 与 partition 的分工。
- **外部概念**：Feature Manipulation toolset（suppress/resume/delete）；display groups。
