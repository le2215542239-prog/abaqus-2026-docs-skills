# Chapter 068: Viewing results（8/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：X–Y legend 定制、path（路径）结果提取、动画（time history/scale factor/harmonic）与保存

## 核心要点
本章讲 X–Y 图 legend 的定制、Path toolset 的路径定义与路径 X–Y 数据提取、三种 object-based 动画的原理/生成/控制，以及动画文件保存格式。

## 关键概念
- **Path**：由点/线段定义的穿越模型的线，可跨 part instance。四型：Node list（节点标签，随形变适用）、Point list（固定空间坐标）、Edge list（单元边，随形变适用）、Circular（circumferential 环向 / radial 径向，固定坐标）。
- **Time history animation**：按 active steps/frames 逐帧重画真实结果；变形缩放系数恒定。
- **Scale factor animation**：单步单帧，动画缩放系数 0→1（Half cycle）或 −1→1（Full cycle）作用于变形与场值。
- **Harmonic animation**：单步单帧复数结果，角度 0–180° 或 −180°–180° 变化显示 value at angle；适合特征值振型。

## 操作路径
**X–Y legend 定制**（Options→XY Options→Chart Legend，或双击 legend；有活动 procedure 时须先取消）：
- **Contents tab**：Title 文本+字体+颜色；toggle `Show min/max` 在 legend 中报告 min/max X–Y 值（Format 同轴标签：Automatic/Decimal/Engineering/Scientific + Precision）。
- **Area tab**：`Inset` 开=legend 嵌入图网格内，关=与图分栏；位置 `Auto-align`（九宫格）或 `Manual` 滑块；Bounding Box 的 Show border/Fill 加边框底色。
- 整条 X–Y 图的边框/底色在 Plot Options 的 Show border/Fill 设置。

**Path 创建**（Tools→Path→Create；编辑 Tools→Path→Edit 或 Path Manager）：
- **Node list**：表格输 part instance 名+节点标签/范围（`5`、`5:10`、`5:10:2`）；或 viewport 选点（只能选当前 display group 内节点；多实例歧义时关 Select the Entity Closest to the Screen，用 Next/Previous 循环）；或从 node sets 选。从 ASCII 读时首列起、每行须含带引号的实例名 `"INSTANCE_NAME"`（区分大小写）。
- **Point list**：Point Coordinates 表直接输 X,Y,Z（空格/逗号分隔）；或 Node query 取节点未变形坐标；或从 node list path 导入坐标；Add Before/Add After/Replace 插入。
- **Edge list**：三种选边法——`Individually`（逐条，可 Flip 反向，不要求相邻）；`By feature edge`（选起始边+方向，自动沿 feature edge 选到端部）；`By shortest distance`（选起始边+节点，自动找最短路径，同距离多解时任选；须同一 part instance）。表格中 edge label 形式为 `(element number, face number, edge number, direction)`（边沿面外视逆时针编号，direction=±1）。
- **Circular**：`Origin and axis`（两点定轴+一点定默认半径与起始）或 `3 Points on Arc` 定义圆；选段数；Circumferential 需 Radius+Start/End angle（默认全 360°），Radial 需 Radial angle+Start/End Radius（默认 0→圆半径）；选节点时取当前变形状态坐标。径向路径适合 stress linearization。
- 路径默认会话内保存；跨会话存 XML/MDB/ODB。Tools→Path→Plot 仅验证路径形状；看结果须生成 X–Y 数据。

**路径 X–Y 数据**（Create XY Data→Path）：
- **X-values**：可只用指定点或额外包含路径与模型的交点（穿越 element face/edge、surface face/edge 处；交点在用户容差内可省略，容差用脚本 Session object 设）。可路径解释为 undeformed 或 deformed 形状（deformed 时按 viewport 变形缩放系数算坐标）；不落在所选模型形状上的点不生成数据对。转换选项：`True distance`（沿路径真实距离，0 起）、`Normalized distance`（总长分数）、`Sequence ID`（序号）、`X/Y/Z distance`（单方向距离，适合轴对称半径图）、`X/Y/Z coordinate`（坐标值）。
- **Y-values**：节点变量直接读；单元变量在节点处外推+条件平均；非节点位置按单元形状几何插值（不可控）。部分/完全抑制平均时同一路径点产生同 X 多 Y 的数据对——避免办法：全开平均、忽略 region boundaries、避免穿越不连续区/分界线的路径、用 display group 隔离区域、point list 避开高变形/大圆心角柱单元的等参映射共享点。复数形式影响 Y 并在轴标题加缩写（如 `S-Mises CPX:Mg`）。只有当前 display group 的实体参与计算；无结果的点不生成数据对。

**动画生成**：
- 通用步骤：开 ODB → Result 菜单选变量/步帧 → Options/View 定制 → Animate→Time History / Scale Factor / Harmonic。动画在全部 animated viewport 开始，控制按钮出现在 context bar 右侧；viewport 保持在动画 plot state 直到生成其他状态图。
- Time history：先用 Result→Active Steps/Frames 定制包含的步帧；contour legend 默认按首末帧限值固定。
- Scale factor / Harmonic：选单步单帧；**Half cycle / Full cycle** 范围与帧数（帧数=范围等分，越多越平滑）；harmonic 仅对复数场输出有效；默认显示 frame counter（harmonic 指示当前角度）。
- **播放控制**（context bar movie player）：播放/暂停、逐帧前后、首末帧；最右按钮开 **Frame Selector** 直接跳帧（无动画时显示步名；scale/harmonic 显示帧号；time history 按 frame-based/time-based 显示帧或时间）。速度（帧率，同时决定保存文件的默认回放帧率）与重复模式：`loop`（循环）、`loop backward`（倒放循环）、`swing`（正放+倒放平滑往返）。`Once` 单次。
- **多 viewport**：默认所有 animation-eligible viewport 同步播放/停止/步进；**Linked Viewports Manager** 中 toggle `Link viewports`+`Animation` 并可取消个别 viewport 的同步。time-based 动画可定制公共时间线的 time step/min/max time（可 auto-compute）。
- **X–Y 图动画**与底层图定制：动画播放前/中都可用 View/Result/Options 菜单改底层图（legend、缩放系数、变量）。

**动画保存**（Animate→Save As 或 File 菜单的 Save Image Animation）：可选全部或部分 viewport（任意 plot state；动画 viewport 存全部帧）；多个动画 viewport 合成单个文件，帧数不足者重复末帧补齐。格式：
- **MP4**：尺寸 Use size on screen（默认）或指定宽/高（自动保比例）；Codec=`H.264 / AVC`（需 PATH 中有支持 H.264 的 FFmpeg）或 `MPEG-4 Part 2`；Quality 滑块 0–100。
- **AVI**：Linux 选 `Rle (8 bits/pixel)`/`Raw (8/32 bits/pixel)`（8 位可能失色）；Windows 选 None-8/24 bits 或系统 codec（部分 codec 有 Configure；脚本保存 MPEG-4 AVI 有问题时在 Xvid 关 `Display encoding status`）；Quality 滑块。
- **QuickTime**：`Raw (24 bits/pixel)` 或 `Rle (24 bits/pixel)`（无损）。
- **GIF**：仅尺寸选项。
- **VRML / Compressed VRML**：Selection 与 Frame Rate 不可定制；客户端播放模糊时开客户端 plug-in 的 antialiasing，或回 CAE 加大 viewport 注记字号重存。

## 常见误区
- **point list 路径在变形后取不到数据**：坐标固定空间，可能不落在变形形状上。
- **路径结果出现同 X 多 Y**：平均被抑制或路径跨不连续区，按上法处理。
- **以为 harmonic/scale factor 动画是时间演化**：它们来自单步单帧。
- **H.264 不可用**：需 FFmpeg 在 PATH 且启用 H.264 编码。

## 要点速记
1. 建路径先开节点/单元标签显示，歧义选择用 Next/Previous。
2. 应力线性化用 radial circular path。
3. time history 前先裁剪 active steps/frames。
4. 振型演示用 harmonic Full cycle。
5. 保存动画前定好帧率与 viewport 尺寸。

## 关联
- **ch061**：active steps/frames、复数形式
- **ch069**：动画进阶控制、Query/probe、stress linearization、ply stack
- **外部概念**：value at angle、isoparametric mapping、FFmpeg
