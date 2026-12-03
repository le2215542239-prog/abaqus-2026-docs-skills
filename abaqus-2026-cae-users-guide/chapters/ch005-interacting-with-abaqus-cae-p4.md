# Chapter 005: Interacting with Abaqus/CAE（4/7）—— linked viewports、背景图/影片、相机模型与视图操纵工具、3D compass

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：annotation 隐藏/跨库复制/排序；linked viewports 及选项；background images/movies；camera modes and view terminology；view options；view manipulation tools（pan/rotate/magnify/box zoom/auto-fit/cycle/custom views/numerically specify）；3D compass 全套页面

## 核心要点
本章讲 viewport 联动、背景图/影片，以及 Abaqus/CAE 的相机模型（camera target、frustum、近/远裁剪面、视场角）和全套视图操纵工具的行为细节；做结果对比展示或写视图相关脚本前查本章。

## 关键概念
- **Linked viewports**：会话内只允许一组联动 viewport；激活后默认全部加入，标题栏左侧显示红色链环图标。入口：Viewport 菜单 / Viewport toolbar / Linked Viewports Manager（可逐个取消勾选排除 viewport）。
- **Camera modes**：default mode 相机只能在模型外、视深无限；movie mode 相机可进入模型内部，并有 near/far clipping plane（只裁剪显示，不切模型；切模型用 Visualization 的 view cut）。设置近/远面距离可提升大模型显示性能。
- **Camera target**：多数视图操纵的控制点，默认与视图中所有对象的中心重合；pan/rotate/magnify 的 alternate mode 会使其偏离中心。
- **Frustum / field-of-view angle**：movie mode 的可视棱台；视场角取左右、上下两组平面夹角中较大者；magnify、box zoom、auto-fit 都是通过改变视场角实现缩放。
- **Background image/movie**：viewport 专属，仅会话内有效（不存入库）；图片全模块可见（.bmp/.png/.gif/.jpg/.tif/.xpm/.pcx/.ico/.tga/.rgb），movie 只在 Visualization module 显示且叠在背景图之上；Sketch module 另有 Sketcher 背景图，覆盖模块级背景图。

## Linked viewports 共享选项（Linked Viewports Manager）
默认全部共享；带 ★ 者仅 Visualization module 有效：View manipulations、Rotation centers、Viewport annotation options、★Animation、★Display groups、★Field output、★Frames（Frame navigation 用 ODB Frame 按钮同步步/帧；Frame selection 用 Step/Frame 对话框同步）、★Plot options、★Plot states、★Section points（按类别同步需各 viewport 截面类别齐全；envelope 图不受限）、★View cuts、★XY data from history output。标准工具的联动与各 viewport 朝向无关（向左 pan 则全部向左）；3D compass 的联动依赖各 viewport 朝向。

## 背景图/影片定制（View→Image/Movie Options 或 Image/Movie Options 对话框）
- 先添加文件到会话（命名+路径），再勾选 Show image / Show movie during animation 激活。
- Position and scale：Fit to viewport（居中并适配宽/高，movie 有 Best 选项取变形较小方向）、Auto-align（九宫格位置）、Manual（输入 Origin 定位左下角）；Auto-align/Manual 可设 X scale、Y scale（默认 1）。
- Translucency 滑块：0.00 全透明—1.00 不透明（默认不透明）。
- 背景图可包含在打印图像中；背景影片激活时打印输出当前帧。movie 也可从 Results Tree 的 Movies 容器或 Movie Manager（Tools→Movie 或相应菜单）管理。

## 视图操纵工具（View Manipulation toolbar）
| 工具 | 行为 | Alternate mode（Shift） |
| --- | --- | --- |
| pan | 相机在平行 viewport 的平面内移动（"快照"式，隐藏面仍隐藏） | 相机在真实模型上移动，隐藏面会暴露；无 perspective 时同标准模式 |
| rotate | 绕中心旋转；进入时显示假想球轮廓，球内拖动=trackball 旋转（拖过整圆=180°），球外拖动=绕屏幕法线旋转；可先选/输入旋转中心 | 改变 camera target |
| magnify | 改变视场角缩放，相机不动；默认配置向右为正、向左为负（rubberband 水平），非默认配置上正下负 | 视场角不变、相机前后移动（movie mode 下可穿模） |
| box zoom | 框选矩形区域放大填满 viewport | — |
| auto-fit | 模型填满并居中 viewport（朝向不变）；X–Y 图则重置坐标轴到指定 min/max | 菜单选项 Auto-fit after rotations 控制旋转后是否自动适配 |
| cycle | 在保存的最近 8 个视图间前后循环（prompt area 选 Backward/Forward） | — |

细节：X–Y 图显示时 rotate 禁用、predefined views 无效；拖拽可从 viewport 起一直拖到屏幕边缘；斜向拖动 magnify 可得更细控制。

## Custom views 与数值指定视图
- Views toolbar（默认隐藏，`View→Toolbars→Views`）：6 个立方体面 predefined views + isometric + 最多 4 个 user-defined views。保存时 Scale & Position 选项：**Auto-fit**（只存朝向，应用时自动适配）或 **Save current**（朝向+缩放+位置全存，适合多 viewport 并排对比）。user view 默认不跨会话保存，需存到 XML/.cae/.odb。
- `View→Specify`（或双击 3D compass）数值指定视图：
  - **Rotation Angles**：三角度按 (1,2,3) 顺序右手旋转；模式 Increment About Model Axes / Increment About Screen Axes（屏幕轴原点在 camera target）/ Total Rotation From (0,0,1)（先回默认位再转）。
  - **Viewpoint**：输入观察点 1,2,3 坐标，模型转到该向量指出屏幕的方向；可加 Up vector（不得与 Viewpoint 平行相等）。
  - **Zoom**：放大因子（>1 放大，必须 >0）；Absolute（先 fit 再乘因子）或 Relative（乘当前视图）。
  - **Pan**：输入 viewport 宽/高的分数位移（X 右正、Y 上正）。

## 3D compass（viewport 右上角，全模块/全 procedure 可用）
- 拖 free rotation handle=自由旋转（持续拖动持续旋转）；拖三条圆弧=绕对应轴旋转（按指针投影路径）；沿轴/沿平面 pan（等效标准 pan+zoom 的组合，且会平移旋转中心）。
- 点击轴标签应用 predefined view（该轴垂直于屏幕），再点同一标签翻到背面；6 个预定义视图与 Views toolbar 相同。
- 右键定制：Edit（打开 Specify View）、Make XY/XZ… the Privileged Plane（默认 X–Z 为基座 privileged plane，决定"up"方向；只改罗盘形状不改视图）、Hide（恢复须用 `Viewport→Viewport Annotation Options`）、Help。
- View Options（`View→View Options` 或 View Options toolbar）：切换 camera mode、设置 near/far 面距离；Visualization 中还有 Camera Movement——相机跟随局部坐标系运动（可选是否跟随旋转，movie mode 下可把相机置于坐标系原点）。

## 常见误区
- **用 near/far plane 当剖切**：它只是裁剪显示，不切模型；要看内部用 view cut。
- **指望背景图/影片随模型保存**：仅存于会话，关会话即失。
- **以为 linked viewports 可多组**：全局只有一组，其余皆独立。
- **Hide 3D compass 后找不到恢复入口**：须走 Viewport Annotation Options。
- **alternate mode 在 default camera mode 下穿模**：相机撞到模型外壳即停。

## 要点速记
1. 对比两个 ODB：link viewports + 共享 Field output/Frames/Plot states。
2. 复现精确视角用 View→Specify 记录 Rotation Angles 或 Viewpoint。
3. 保存对比用视图选 Save current，否则选 Auto-fit。
4. movie mode + Shift 拖动 magnify 可飞入模型内部。
5. 每个 viewport 可放不同背景图辅助装配对位。
6. cycle 工具回溯最近 8 个视图，比手动找回快。

## 关联
- **ch004**：viewport 管理与 annotation 基础。
- **ch006**：视图操纵的任务级操作步骤与 3Dconnexion 设备。
- **ch007**：graphics display options 与打印输出。
- **外部概念**：view cut、display group、session objects 的保存。
