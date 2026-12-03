# Chapter 006: Interacting with Abaqus/CAE（5/7）—— 视图操纵任务操作、3Dconnexion 设备、对象选择方法

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：view triad 定制；perspective；center/pan/rotate/magnify/zoom/auto-fit/cycle/custom/save/specified view 任务页；3Dconnexion motion controllers；viewport 可选对象、selection group、几何/物理对应、单选/多选、angle/feature edge/face curvature/topology/limiting angle/layer/analytic 选择法、adjacent、组合技巧、排除选择

## 核心要点
本章是视图操纵工具的任务级操作步骤（含快捷键）与 viewport 对象选择的完整方法论；建模时频繁"选不中、选多了"就查本章后半部分。

## 关键概念
- **Perspective**：默认开启，作用于除 X–Y 图外所有模块的图；关闭后平行线保持平行。View Options toolbar 切换，仅影响当前 viewport，仅会话内保存。
- **View triad**：X/Y/Z 对应 1/2/3 方向，只作参考、随 3D compass 转动；用 View 菜单项控制显示、大小、位置、外观与标签字体颜色。
- **Selection group**：把高亮实体复制进临时存储（最多 5 组，超出覆盖旧的，仅会话有效），后续 procedure 中可 Paste to Selection 追加；先选对象再选 procedure 的模式下不可用。典型用法：Geometry Diagnostics 查出小面→存 selection group→Geometry Edit 修复时粘贴。
- **几何/物理对应**：wire part 的端面=顶点、圆周面=连线；axisymmetric shell=边，施加 prescribed condition 或接触时必须选 inside/outside surface。

## 视图操纵任务操作
- **Rotate**（`View→Rotate` 或 F3）：默认绕 viewport 中心；改旋转中心：viewport 内右键 `Set As Rotation Center`，或 prompt area 点 Select 后选高亮顶点/输入坐标（Visualization 中可选 node，变形/未变形状态都跟随；Sketcher 草图点不可选）；右键 `Use Default Rotation Center` 恢复。球外拖动=绕屏幕法线旋转；建议多次小旋转。退出：button 2 / prompt area cancel / 再点工具 / 点其他工具。
- **Pan**：`View→Pan`；Shift=alternate（带透视移动，更真实）。
- **Magnify**：默认配置右拖放大左拖缩小，非默认配置上拖放大下拖缩小；Shift=移动相机；滚轮也可缩放（X–Y 图效果取决于光标位置）。
- **Box zoom**：框选放大至填满 viewport。
- **Auto-fit**（F6 或菜单）：单 viewport 立即适配；多 viewport 时点目标 viewport；朝向不变；linked viewport 同步缩放。`Auto-fit after rotations` 选项控制旋转后自动适配。
- **Cycle**：在最近 8 个视图间循环（linked viewport 同步）。
- **Center**：viewport 内右键选 center 选项。
- **Custom views**：Views toolbar（`View→Toolbars→Views`）应用 7 预定义 + 4 用户视图；保存用 Save Views 对话框，Scale & Position 选 Auto-fit（只存朝向）或 Save current（全存）；linked viewport 同步。
- **Specify View**（`View→Specify`）：Rotation Angles（正=绕轴逆时针；Mode 三选一）/ Viewpoint + up vector / Zoom（Absolute|Relative）/ Pan（viewport 尺寸分数）；linked viewport 同步。

## 3Dconnexion motion controllers（SpaceBall 等）
一手操纵视图、一手用鼠标选择；设备作用于光标下的对象（viewport/滚动条），否则作用于当前 viewport。旋转中心设置与 rotate 工具共享（右键 Set As Rotation Center 或 prompt area Select），退出 rotate 模式后仍有效。Application Functions 可映射到设备可编程按钮：Movie Mode（默认=绕 camera target 转；alternate=相机绕自身转）、Decrease/Increase/Reset Abaqus Sensitivity、Auto-fit、Keep in View（防止把 target/旋转中心移出 viewport）、Zoom to Cursor（按住 button 2 时把 pan/rotate 替换为以光标为中心的缩放，默认启用）、Wireframe/Shaded、Perspective、Manipulate Layers（overlay plot 全层/当前层）、Page Up/Down、Set/Clear Rotation Center、Set View Center。Linux 默认按钮映射：4=Movie mode、5/6/7=灵敏度、8=Auto-fit、9=Keep in view、A=Zoom to cursor、B=Wireframe/Shaded。

## 对象选择方法
- **基本操作**：click 单选（选 cell 点其任一面；选点注意标记——顶点实心圆、datum 空心圆、边中点/弧心菱形）；Shift+click 追加；Ctrl+click 取消；点空白处全部取消；button 2 确认。预选高亮（preselection）可预览将选对象；预选歧义时多对象高亮且光标带省略号（...），接受后用 prompt area 按钮循环切换。
- **Drag-select**：拖矩形框选；Selection toolbar 可调框选区域形状与"框内哪些对象被选中"。
- **Procedure 中的限制**：只能选对当前步骤合法的类型（如 partition 边时只能选边），且只能选当前 display group 内对象；先选对象后选 procedure 时不限类型，启动 procedure 时自动过滤。
- **批量选择法**（prompt area 切换 individually / by angle / by feature edge / by face curvature / by topology / by limiting angle / by layer / by analytic，可用 Shift 追加、Ctrl 取消、可混用并随时改角度）：
  - **by angle**（0°–90°）：从所选面/边/单元面/节点出发，选中所有相邻对象直到相邻间转角 ≥ 输入角。正六边形选边需 >60°。Sketch 中选草图边时用 chain 法替代。
  - **by feature edge**：先按"相邻单元面夹角 > 输入角"识别所有 feature edge，再沿所选边/节点追踪（遇大于该角的交叉 feature edge 截断），选中沿线的单元/节点。
  - **by face curvature**：选中曲率相近、连接处夹角 <20° 的相连面；平面则纳入共面的相邻平面；不连通的相似曲率面不选。
  - **by topology**：结构化网格专用——选单元面=选穿网一排，选单元边=选一层；tet 网格结果不可预期。
  - **by limiting angle**（orphan 单元面）：以"与最初所选面的总夹角"为限，遇限即停（与 by angle 的逐边夹角不同）。
  - **by layer**：从所选面向四周扩展 N 层，可越过尖角——注意可能破坏逻辑边界，导致几何难修复/难划分。
  - **by analytic**：识别 plane/cylinder/cone/sphere/torus 等基本解析形状的逻辑边界。
  - **Add Adjacent Entities**：右键已选对象，扩展到全部同类相邻对象（edge 共顶点、vertex 共边、face 共顶点/边、node 共边、element 共边/节点），不在当前显示中的也会加入 display group。
- **排除低维实体**：选 cell 自带其 face/edge/vertex，选 edge 自带端点；可用排除功能去掉低维实体（例如建 set 时不带入端点，避免 overconstraint）。实体 orphan 单元的同一单元多个面不能合并为一个几何面。

## 常见误区
- **layer 法一把梭**：跨越特征角的选择会让生成的几何面难以修复和划分网格，应分面创建。
- **给壳施加载荷不选侧**：shell/wire 必须指定 inside/outside 或端面，否则 prescribed condition 施加错误。
- **依赖 selection group 跨会话**：仅会话有效且最多 5 组，长期复用请用 display group 或 set。
- **忘记 display group 限制**：看不见的对象选不到，先调 display group。

## 要点速记
1. 选不中先调 Selection toolbar 的过滤器与 drag 形状。
2. 大曲面用 by angle / face curvature，网格用 topology / feature edge。
3. Shift 追加、Ctrl 取消、button 2 确认——所有选择法可叠加。
4. F3 旋转、F6 适配，右键 Set As Rotation Center 定旋转心。
5. 重复使用的选区存 selection group（限 5 组）。
6. 选边建 set 时排除端点可避免过约束。

## 关联
- **ch005**：相机模型与 linked viewports 概念。
- **ch007**：selection filters、graphics display options 与打印。
- **ch013–ch015**：Part module 中的几何/特征概念（cell/face/edge 的含义）。
- **外部概念**：display group、Geometry Edit toolset、Sketcher chain method。
