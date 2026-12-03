# Chapter 071: Viewing results（11/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：多 plot state 显示、nodal 平均取向、display body/camera/约束显示、Sweep/Extrude、Mirror/Pattern、曲边细化、无结果单元着色、beam/shell/pipe 渲染、移除单元、legend/title/state block

## 核心要点
本章收尾 Visualization module 的显示控制：多图状态与叠加、相机运动、约束符号、2D 模型的 sweep/extrude 与镜像/阵列、理想化渲染（梁截面/壳厚/热流管）、以及 viewport 注记（legend/title block/state block/triad）。

## 关键概念
- **Allow Multiple Plot States**（toolbox toggle）：同 viewport 任意组合 undeformed/deformed×contour/symbol/material orientation；关闭时按固定优先级保留单一状态。更复杂组合（动画/X–Y/多 ODB）用 **Overlay Plot**。
- **Nodal-averaged orientations**：选"先平均后算标量"时节点取向取某邻接单元的取向，可在 Contour Plot Options→Other 开 triad 显示（默认 1 轴 teal、2 轴 yellow、3 轴 red）；选"先算标量"则不平均取向、不显示。
- **Camera Movement**（View→View Options，仅 Visualization）：相机跟随局部坐标系。

## 操作路径
**Camera Movement**：先 toggle `Move camera with CSYS`，选/建/pick 局部 CSYS（或 `Move Camera With Node`/context bar 按钮建随单节点矩形系；恢复全局：toggle off 或 context bar 按钮）。选项：
- `Move camera with CSYS`：CSYS 原点固定在 viewport，动画/换帧时模型相对该系移动（非运动系时与默认无差）。
- `Follow CSYS rotation`：位置+旋转都固定，模型绕该系旋转（需前者开启）。
- `Move camera to CSYS`：需 `Use movie mode`+前者开启，相机移到 CSYS 原点；Apply 后自动关闭防冲突。画面空白多半因 **Near plane distance** 过大，调小。
- 建议操作视图前暂停动画（动画与视图操作指令会冲突）。

**约束显示**（display groups + ODB Display Options 两级）：Tie=主从面节点间红色蛛网线；Rigid body=区域高亮；Shell-to-solid coupling=黄色蛛网线；Distributing coupling=橙色（控制点↔耦合点）；Kinematic coupling=紫色；MPC（仅 Explicit）=黄线连节点。蛛网线颜色可在 Color Code 对话框改。这些是 Interaction module 约束。

**Display Body Options**：render style/edge/fill/scaling/translucency，plot state–independent、作用于全部 display body；个体定制用基于 part instance 的 display group 或 individual item coloring。

**Sweep/Extrude**（View→ODB Display Options→Sweep/Extrude tab）：
- **General Sweep**（轴对称元素/刚面）：`Sweep elements`/`Sweep analytical rigid surfaces`，`Sweep from/to`（默认 0°→180°，3D 刚面 360°）逆时针，`Number of segments`（越多越光滑越慢；默认轴对称 10、3D 20）。支持 ACAXn/CAXn/CAXAn/CGAXn/DCAXn/DCCAXn/DSAXn/FAXn/MAXn/MGAXn/RAXn/SAXn/SAXAn；含 3D 轴对称刚面或 CAXA 时默认 sweep（两者同在只扫 CAXA）。swept 节点不显示 BC 符号；symbol 只画在原始面；contour 出现在所有扫掠面。
- **Sector Sweep**（循环对称，默认不扫）：`Sweep cyclic symmetry sectors`；`By Number`（逗号列扇区号，逆时针编号）、`By Angle`（from/to 须为扇区角倍数，否则向上取整）、`All Sectors`（360°）。swept 扇区上只有 nodal 量可画 contour，积分点标量/矢量/张量只在原扇区。
- **Extrude**（2D 单元/3D 圆柱刚面，沿 −z）：`Extrude elements`+`Depth`（默认 1.0）；刚面 `Extrude analytical rigid surfaces`+`Auto-compute`（不拉伸包围盒的最大值）或指定。contour 画在所有挤出面，symbol 只在原始面。

**Mirror/Pattern**（Mirror/Pattern tab）：选 Mirror CSYS（ODB 中任意坐标系，可新建）→ toggle 镜像面 → `Mirror display bodies` → 与矩形/圆形 pattern 联用时设 `Order of Operations`。contour 出现在所有面，symbol/material orientation 只在原始面。

**General tab 其他**：** refinement**（Extra Coarse=直线显示曲边/弹簧/阻尼器符号，midside 节点无效；到 Extra Fine；Medium 多数够用，越细越慢）；**no results color**（默认白，如刚面单元）；**Model Change**（移除单元显示：toggle 开=各图状态移除，关=contour 中灰色其余不变；beam profile 显示时不移除）。

**理想化渲染**：
- **Beam profiles**（undeformed/deformed/contour）：需 ODB 有梁方向数据（含场输出的步自动写梁法向）；几何非线性分析需请求 nodal 输出。不渲染沿长锥度（用起始截面）；BRADIUS 按圆截面；二次梁忽略 midside 节点；general beam section→椭圆、truss→圆（面积/惯矩匹配）；显示时禁用 scaling/shrinking；变形缩放不含扭转分量。用途：核对截面与方向。
- **Shell thickness**（所有图状态，仅 3D shell，SAX 类轴对称壳不显示）：top/bottom 单 active 时全厚单色，双 active 时顶到底线性渐变；可加显示 scale factor；显示时同时渲染壳边（有 view cut 除外）；按未变形定义取厚度，大变形/转动下可能失真。
- **Thermal fluid pipe**（undeformed/deformed/contour，无变形）：fluid=实心圆柱、inner/outer wall=薄壁圆筒（同选=厚壁筒）；多区域时表面只见最外层，端面（end cap）显示全部区域温度；显示时禁用 scaling/shrinking；建议建只含管道单元的 display group。

**Viewport Annotation Options**：General（Set all on/off 全部注记）、Triad、Legend（显隐、位置、字体、背景、min/max 值显示；大小只能由字体/位数间接控制；内容随图型与 contour 间隔数）、Title Block（模型与结果标识文本，内容固定）、State Block（step/frame/变量/变形放大系数/特征模态/特征值，内容固定）。

## 常见误区
- **movie mode 下视图全白**：Near plane distance 太大。
- **swept 扇区上看不到积分点 contour**：只有 nodal 量可扫掠显示。
- **锥形梁显示为等截面**：CAE 不渲染锥度。
- **忘暂停动画就转视图**：指令冲突导致视图异常。

## 要点速记
1. 循环对称结果演示用 Sector Sweep By Angle 或 All Sectors。
2. 梁方向/截面检查开 beam profile rendering。
3. 壳厚渐变显示选 Top and bottom section points。
4. 报告图先 Set all off 再按需开 legend/state block。
5. 调试多约束模型用约束符号+display group 分批显隐。

## 关联
- **ch070**：通用显示选项与报告
- **ch063**：contour 选项（nodal-averaged orientations）
- **外部概念**：cyclic symmetry、movie mode、overlay plot
