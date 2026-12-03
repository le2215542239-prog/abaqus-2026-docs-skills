# Chapter 069: Viewing results（9/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：动画播放进阶、Query toolset、probing、stress linearization、ply stack plot

## 核心要点
本章讲动画播放的进阶控制、Visualization module 的 Query toolset（通用查询+probe）、stress linearization（应力线性化）与 ply stack plot 的生成与定制。

## 关键概念
- **Time tracker**：动画时间相关 X–Y 图上的竖线与曲线点符号，标示当前时间；可定制颜色/粗细/样式或抑制。
- **Probe**：cursor 移动时实时显示模型/曲线数据，可累积写文件。
- **Stress linearization**：把截面应力分解为常量 membrane + 线性 bending 应力，X–Y 图显示，仅 ODB。
- **Ply stack plot**：复材铺层的"岩芯样本"图，阶梯外观无物理意义；triad 3 向=stacking 方向，纤维画在 1–2 面。

## 操作路径
**动画播放进阶**：
- movie player（context bar 右侧）：播放/暂停/逐帧/首末帧；同步 viewport 联动；最右按钮开 Frame Selector（无动画时按步名、scale/harmonic 按帧号、time history 按 frame-based/time-based 显示帧或时间）。
- 重复模式：`Once` / `loop` / `loop backward` / `swing`；速度设置同时决定保存动画文件的默认回放帧率。
- X–Y 动画：time tracker 竖线+符号（符号只落在实际数据点上）；非时间轴但源自 ODB 的单曲线图也加竖线。默认用会话 highlight method（性能最好），可自定义。
- 多 viewport：Linked Viewports Manager toggle `Link viewports`+`Animation`，取消个别 viewport 保持独立。time-based 公共时间线可设 time step/min/max time。

**Query toolset**（Tools→Query 或 toolbox）——General Queries：
- **Node**：标签、变形/未变形坐标、位移；可选 local CSYS 显示。
- **Distance**：两节点变形/未变形距离、向量分量、相对位移；最后选的 CSYS 用于计算。
- **Angle**：`3 Nodes`（第二点为顶点）或 `Face/Edge`（两面/两边/一面一边夹角）。
- **Element**（仅 ODB）：单元类型、材料、section、connectivity、积分点处当前场变量。
- **Mesh**：ODB 名、节点/单元数、单元类型。
- **Mass properties**（仅 ODB，按未变形模型数据算）：All elements/viewport/element set/section/material/element type/display group 选域；密度/厚度定义不全时在 Options 中给替代值。
- **Element face normal**：面法向分量（变形/未变形形状结果不同）。
- **Advanced distance**：两组实体（节点/单元/顶点/边/面/cell，可 viewport 或 set 选）间最小距离。
- **Active elements/nodes**：列出当前 display group（减 view cut 移除部分）的 active 节点/单元标签到提示区并写 replay 文件；只有标签无其他数据。
Visualization Module Queries：Probe values、Stress linearization、Active elements/nodes、Ply stack plot。

**Probing**（toolbox Probe 工具 → Probe Values 对话框）：
- 先定 step/frame/变量（Field Output 字段可点击更改；MDB 无帧选择、变量为模型属性）；Result Options 控制计算方法。壳/composite solid 按 Section Points 的 active location 取值（Top→Top；Bottom 或 Top and bottom→Bottom）。
- **Probe nodes**：标签、原始/变形坐标、共享单元、当前场变量（张量/矢量可选 `Selected`/`All Direct`/`All Principals`/`All` 分量）。质心/积分点数据经外推+平均得节点值；unaveraged 数据显示全部贡献。选 `All Direct/All Principals` 时 `Compute scalars before averaging` 无效（恒平均后算标量）。
- **Probe elements**：标签、connectivity、当前场变量；仅 element-based 变量；Position 选 `Integration Pt / Centroid / Element Nodal / Element Face`（逐单元无平均；`All Direct/All Principals`+Element Nodal 时同样恒平均后算标量）。只能 probe 可见（外观）单元——内部单元用 display group/view cut 显露。probe 开裂纹单元只报告 real+phantom 两部分之一的贡献。
- 选择方式：`Select from viewport`（移动即显示，点击累积入存储行）、`Key-in label`（逗号分隔多个）、`Select a display group`（换组时替换表内容）。右键 Edit Visible Columns 控制表列（输出文件含全部列）；行复选框控制 probe annotation 显隐（字体颜色在 Common Plot Options）；右键 Create Display Group 用表中对象建组；**Write to File** 保存。退出：提示区 cancel/Cancel/鼠标中键/生成其他图。
- **Probe X–Y plots**：高亮最近曲线点，显示 legend 文本（数据名≠legend 时前置数据名）、序号、X/Y 坐标；X/Y 轴跟踪箭头助定位；可选只显示实际数据点或沿曲线插值任意点。

**Stress linearization**（Query→Stress linearization）：
1. 命名 stress line（作结果前缀）；可 toggle `Save XY data`（会话内）与 `Save stress line to path`（恒存为 point list path）。
2. 端点：`Manual`（viewport 选节点，或输 `Instance.Node` / 空格逗号分隔坐标）；`From a path`（用已存路径端点，其余点忽略；**不能用 edge list path**）。
3. 模型形状：默认 deformed，toggle `Undeformed` 取未变形。
4. `Number of intervals on stress line`（正整数，默认自动）。
5. `Use Maximum Stress Value`：默认用多值平均，可选最大值。
6. Report：默认写 `linearStress.rpt`（含全部应力分量与线性化不变量）；可改名/关闭/取消 `Append to file` 覆盖。
7. **Computations tab**：勾选要线性化的 membrane/bending 分量；选用于不变量计算的 bending 分量；轴对称模型给 in-plane 曲率半径（默认 Infinite=无曲率）与 out-of-plane 曲率半径（默认 Compute 自动）；非轴对称可选 curvature correction（局部或全局坐标系）。
结果：X–Y 图每分量三条曲线（实际应力、membrane、membrane+bending）；报告含 component 表、Membrane/Bending/Peak 应力与 Max/Mid/Min principal、Tresca、Mises 不变量。截面可跨 part instance 但不得跨越空间间断（孔洞/实例间隙会报错）；轴对称模型端点应垂直内外表面与中面。应力线局部 x 轴=第一点到第二点向量。

**Ply stack plot**（Property 或 Visualization：主菜单相应项→Ply stack plot，新 viewport 显示）：
- **Basic tab**：render style（shaded/filled/wireframe）、ply 边显隐/样式/粗细；排列=staircase（末层到首层递降）或对称于中心层。Visible Plies：Start–End 区间、Start+Number、Center±Number（`Increment by Number` 按窗口步进或 Center 滑块扫过 layup）；Even/Odd ply 颜色（按显示的相对位置，非实际层号）。
- **Fiber tab**：纤维显隐与外观；用户坐标系定义的取向显示 `*`，discrete field 转角显示 `^`；solid layup 中纤维只是 ply table 转角的图示。
- **Reference Plane tab**：`Show reference surface`（conventional shell 的网格与接触都相对参考面）+颜色/透明度；`Show reference outline`+线型。
- **Labels tab**：全部文本统一字体（Set Font for All Labels）、逐项显隐、文本颜色。

## 常见误区
- **把 ply stack 阶梯当 ply 中断**：只是显示机制。
- **用 edge list path 定义 stress line**：不支持。
- **probe 内部单元**：只能 probe 可见单元，先用 view cut/display group。
- **跨越孔洞的应力线截面**：报错，须绕开空间间断。

## 要点速记
1. Query→Element/Mass properties 只适用于 ODB。
2. probe 前先定好 step/frame/变量与 result options。
3. stress line 端点尽量垂直于壁面；跨实例可以、跨间断不行。
4. 线性化报告默认 linearStress.rpt，记得 Append 行为。
5. 查 conventional shell 接触位置先看 ply stack 的 reference surface。

## 关联
- **ch062**：averaging 与 section points
- **ch055**：composite layup 定义
- **外部概念**：membrane/bending 应力分类（ASME）、phantom domain
