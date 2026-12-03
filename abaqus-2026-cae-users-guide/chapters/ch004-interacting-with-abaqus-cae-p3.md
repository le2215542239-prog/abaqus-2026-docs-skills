# Chapter 004: Interacting with Abaqus/CAE（3/7）—— Model/Results Tree 视图控制与 viewport/annotation 管理

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：The Results Tree；popup menus；changing the tree view；GUI settings；What is a viewport/annotation；Viewport menu 与 toolbar；Annotation Manager；full screen；创建/选择/移动/缩放/cascade/tile viewport；minimize/maximize/restore/delete；annotation 创建与编辑全套任务页

## 核心要点
本章讲 Model Tree/Results Tree 的右键菜单与视图裁剪（Set As Root 等）、abaqus_2026.gpr 中的 GUI 设置，以及 viewport 的创建/布局管理和箭头/文字 annotation 的完整操作；需要多视图对比结果或给图加标注时查本章。

## 关键概念
- **Viewport**：canvas 上的显示窗口，可移动/缩放/最小化/最大化/重叠，数量不限；当前 viewport 由深灰标题栏标识，所有操作都作用于它（点边框/标题栏切换，选中时标题栏变蓝）。每个 viewport 关联特定 model 与 module——用不同 viewport 关联不同 model/module 可实现"多模块并行"。
- **Viewport decorations vs annotations**：标题栏+边框=decorations；legend、state block、title block、view triad、3D compass 是 Abaqus/CAE 生成的 annotations（只能改显示属性，不能改内容，用 Viewport Annotation Options 控制）。
- **Arrow/Text annotation**：用户自建标注，位置由 anchor point 控制——可锚定 viewport 几何（Predefined 角点/中心/边中点、% Viewport X,Y）或 model 坐标（Model point X,Y,Z）；模型旋转时锚定模型的标注跟随旋转。保存于 .cae/.odb（viewport 本身不保存，标注不与 viewport 关联）。
- **GUI settings**：退出时自动写入 home 目录的二进制文件 abaqus_2026.gpr；不可手工编辑，删除即恢复默认（不可恢复）。

## Model Tree / Results Tree 操作
- **右键（button 3）菜单**：默认动作加粗显示，双击或 Enter 触发——容器项默认 Create，非容器项默认 Edit。所有项有 Switch Context；容器项有通用命令；特定项镜像其 manager 的动作（create/edit/delete/rename/suppress/resume）。Results Tree 还提供 display group 布尔操作：replace、add、remove、intersect、either。特例：step 右键切换 Nlgeom；job 右键提交分析；history output 变量右键可把变量加入已有图。
- **树视图控制**（树背景右键）：`Set As Root`（把容器设为根，只显示其子树；上方出现 Set Root to Model Database/Session Data 与 Up One Level 图标）、`Show Empty Containers`（默认开；状态跨会话保留）、`Expand All` / `Collapse All`、`Set Root to Displayed Object`（仅 Model Tree：以当前 viewport 显示的 part/assembly 为根）。
- **Results Tree 结构**：Session Data 下含 Output Databases 容器（每个 .odb 含 History Output、Steps（→frames）、Instances、Materials、Sections、Element/Node/Surface Sets 等容器）与 Model Database 容器；点击 history output 变量即在当前 viewport 绘制；可激活/停用 step/frame 或显示指定 frame 的 field output。

## Viewport 管理（Viewport 菜单 / Viewport toolbar）
- 创建：`Viewport→Create`（或 Viewport toolbar），自动成为当前 viewport；当前最大化时新 viewport 也最大化。
- 布局：`Viewport→Tile Horizontally / Tile Vertically`（同尺寸填满绘图区，按编号排列）、`Viewport→Cascade`（左上向右下层叠）；minimized viewport 不参与排布。先 Tile/Cascade 才能看到最小化/最大化/删除按钮。
- 单窗口按钮：minimize（缩为左下小标题栏）、maximize（铺满 canvas，按钮移到主菜单栏右侧）、restore（恢复前尺寸/位置）、delete（不可恢复；最后一个 viewport 不可删；删除后自动另选当前 viewport，不可指定）。
- 移动：拖标题栏；缩放：拖边框（光标变双向箭头）。F11 或 View 菜单全屏；全屏时无菜单/工具栏（Visualization 有 Animation Controls 工具栏；提前把工具栏 undock 为浮动可在全屏使用）。

## Annotation 操作
- 创建路径：`Viewport→Create Annotation→Arrow / Text / Arrow & Text`（或 Viewport toolbar）。组合式：先选箭头目标（模型节点/顶点或 prompt area 输入坐标），再点文本位置，弹出 Arrow & Text Editor；创建后箭头与文本独立保存、可分别编辑。
- 编辑入口：Annotation Manager（`Viewport→Annotation Manager`，可 copy 标注及其属性）；或 `Viewport→Edit Annotations` 后双击 viewport 中的标注。
- Arrow Editor：line style/thickness（改粗细同时改箭头大小）/color；Start Point、End Point 两个 tab 各自设置 anchor 方式、offset（mm）、箭头符号、gap；**Pick Anchor** 按钮可换锚点而保持标注当前位置（重新计算 offset）。
- Text Editor：Show bounding box、背景（Match viewport/Transparent/Other color）、Set Font、文字颜色、Left/Center/Right 对齐、旋转角（绕 Reference Point 逆时针）；Location tab 设 Reference Point（Predefined/% Text X,Y）、offset 与 anchor。
- 视口内直接操作（Edit Annotations 模式）：拖动=移动，Ctrl+释放=复制；单选箭头时端点 handle 变大可独立拖动改方向，Ctrl 拖拽生成 radial copies；右键 Hide 隐藏；双击进编辑器。移动/复制不改变 anchor point。
- 跨库复制与绘制：annotation 可在 model database 与 output database 间复制；`Viewport→Plot Annotations` 选 MDB/ODB 来源（悬停 radio 显示文件路径 tooltip）后勾选绘制。警告：只有以写权限打开的 .odb 才能保存标注。
- 新建标注时的大部分定制会应用到之后新建的标注；编辑已有标注只影响所选。

## 常见误区
- **以为 annotation 随 viewport 保存**：viewport 不保存；标注存于数据库、与 viewport 无关，重开数据库需用 Plot Annotations 重新放置。
- **只读打开 .odb 却想保存标注**：可以创建/复制，但无法保存。
- **Apply 之后想撤销**：编辑器提示 Apply 后无法恢复原设置，除非重建或重新编辑。
- **删除 viewport 想找回**：delete 不可恢复，且无法控制哪个 viewport 接任 current。

## 要点速记
1. 复杂模型用 Set As Root 裁剪 Model Tree，只盯当前子树。
2. 双击树项=默认动作（容器 Create、叶子 Edit），右键看全部动作。
3. 多 viewport 各绑一个 model/module，点标题栏即切换上下文。
4. 标注锚定 Model point 才会跟随模型旋转。
5. 用 Pick Anchor 换锚点可避免标注跑位。
6. 先 Tile/Cascade 再找最小化/删除按钮。

## 关联
- **ch003**：Model Tree 键盘快捷键与 manager 体系。
- **ch005**：annotation 隐藏/复制/排序、linked viewports、背景图。
- **ch009**：.cae/.odb 的打开权限与保存。
- **外部概念**：display group 布尔操作、Viewport Annotation Options。
