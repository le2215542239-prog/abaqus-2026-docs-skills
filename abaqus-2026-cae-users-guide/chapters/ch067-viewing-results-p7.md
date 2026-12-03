# Chapter 067: Viewing results（7/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：truncate 运算、X–Y 轴选项（Scale/Tick Marks/Title/Axes）、曲线与图面/标题/图例定制

## 核心要点
本章讲 X–Y 图的版式定制：truncate 运算、Axis Options 四个 tab（刻度/刻度线/轴标题/轴线与标签）、Chart Options（网格/位置/大小）、plot title 与 legend 的外观控制。

## 关键概念
- **Axis Options 对话框**打开途径：Options→XY Options→Axis；toolbox 工具；Results Tree 的 X Axes/Y Axes 容器右键 Axis Options；直接双击图中的轴。注意：有活动 procedure 时图中元素不可选，须先取消当前 procedure。
- **Decibel scales**：`10 dB`（适合 wave power/intensity）、`20 dB`（适合 wave amplitude）；可设 `dB Reference`（默认 1）适配环境/介质。
- **多轴图**：不同 quantity type 的曲线各有一轴；网格线只按第一条曲线的轴绘制。

## 操作路径
**truncate 运算**（Operate on XY Data）：`truncate(X,F)`——删除 X 小于下限或大于上限的点。上限：光标放第二逗号前输数值；下限：追加 `startX=value`。可选：
- `truncOrder`：2（默认，边界处线性拟合生成新点）、3（spline 插值生成新点）、1（不生成边界新点）。
- `truncTol`（默认 0.005，即相邻点平均 X 间距的 0.5%）：边界附近已有点距边界小于该容差时不再生成插值点。

**Scale tab**：
- 轴刻度：`Linear` / `Log`（10 为底）/ `10 dB` / `20 dB`（后两者开启 dB Reference 字段）。
- **Max/Min**：输值或 toggle `Auto-compute`（取数据最高/最低点）。
- **Tick Mode**：Major 间隔计算方式 `Automatic`（自动取整）/ `By increment`（输间隔）/ `By count`（设总数）；Minor ticks 用 `Ticks per increment`（线性/dB 轴）或 `Ticks per decade`（对数轴）设置。

**Tick Marks tab**：独立控制 X/Y 轴 major/minor 刻度线的长度、粗细、样式。major 刻度决定主网格线与数值标签位置；minor 更短、无标签、决定次网格线。刻度线颜色跟随轴颜色。

**Title tab（轴标题）**：输入自定义标题或 toggle `Use default`；字体（Select Font）、颜色。

**Axes tab**：
- **Placement**：`Min Edge`（X=底/Y=左）、`Max Edge`（X=顶/Y=右）、`Min/Max Edge`（两侧）、`Center`。
- **Labels**（数值标签）：Placement=`None`/`Inside`（曲线侧）/`Outside`；Frequency=每隔几个 major tick 标一次（0=不标；最大=major tick 数+1）；Format=`Automatic`（极大/极小用科学计数，其余无指数）/`Decimal`/`Engineering`（指数恒为 3 的倍数，如 20.5E+03）/`Scientific`；Precision=有效数字（非 decimal）或小数位（decimal）；字体、颜色。
- **Style**：轴线的线型、粗细、颜色。

**Chart Options**（Grid Display / Grid Position / Area tab）：
- **Grid Display**：major/minor×X/Y 四组网格线各自显隐、颜色、样式、粗细（间隔由 tick 控制，不在此设）；Grid Area 的 Show border/Fill 围整个网格区。
- **Grid Position（位置）**：`Auto-align`（viewport 九宫格：中心/四角/四边中点）或 `Manual`（X/Y 滑块移左下角，0,0=viewport 左下）。
- **Grid Position（大小形状）**：`Fit to chart`（充满 viewport 并变形适配）、`Square`（Size 滑块正方形）、`Manual`（X/Y 滑块分别拉伸）。

**Plot title**：Title tab 中 `Use default` 或自定义文本；字体、颜色。Area tab：**Inset** 开=标题嵌在图内，关=标题与图分栏显示；位置用 Auto-align（九宫格）或 Manual 滑块（0,0=左下、100,100=右上）；Bounding Box 的 Show border/Fill 加边框与底色。

**Legend**：可整体显隐（XY plot legend toggle）；每条目含曲线色样线段+数据对象名（文本可在 Curve Options 中自定义）；其余特征（含 min/max 值报告）由 Viewport Annotation Options 控制。

**Curve Options**（Options→XY Options→Curve、toolbox、Results Tree Charts 容器右键 Chart Options）：Curves 字段按名多选曲线；Attributes 区控制线（Show 开时设颜色/样式/粗细，显示在曲线与 legend 中）、符号（Show symbol 开时定制数据点符号）、legend 文本。默认颜色来自 X–Y auto colors 列表，可在 Results Tree 的 XY Plots 容器右键 **Edit XY-Auto-Colors** 增删/移动/改色。

## 常见误区
- **在 procedure 激活时点选图中轴/曲线**：不可选，先取消 procedure。
- **在 Chart Options 里找网格间隔**：网格间隔由 tick mode 决定。
- **改 axis 颜色后期望刻度线不同色**：刻度线颜色恒随轴。
- **label Frequency 设很大**：最大只能是 major tick 数+1。

## 要点速记
1. 出版图：轴标题+单位、合适 Format/Precision、隐藏多余网格线。
2. 对数轴用 By count 控制刻度密度。
3. 多 quantity type 曲线图先确认每条曲线挂哪根轴。
4. truncate 截掉稳态前的瞬态段再做滤波/拟合。
5. 统一多图风格：改 XY-Auto-Colors 列表而非逐曲线改。

## 关联
- **ch065/066**：X–Y 数据来源与运算
- **ch068**：legend 进阶、path 与动画
- **外部概念**：dB 刻度、quantity type 多轴
