# Chapter 063: Viewing results（3/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：保存 session field output、后处理坐标系与集合、undeformed/deformed 图、contour 图

## 核心要点
本章讲 Visualization module 的基础后处理操作：保存会话场输出、创建后处理坐标系与节点/单元集、未变形/变形/叠加图的生成，以及 contour 图的类型、计算方式与定制。

## 关键概念
- **固定坐标系（fixed CSYS）**：空间固定，由原点+两点定义（原点→点1=X/R 轴，三点定 X–Y/R–θ 平面）。
- **随动坐标系**：跟随 3 节点、圆上 3 节点或单节点；显示随变形缩放系数更新，但结果变换用真实（未缩放）变形。
- **Contour 类型**：line / banded（默认）/ quilt（仅 element-based，逐面单色不平均）/ isosurface；线形单元另有 tick mark 图。
- **渲染方法**：texture-mapped（默认，高性能）与 tessellated（慢但支持 line/isosurface、contour edges、质心收缩、CAXA/SAXA）。

## 操作路径
**保存 session field output**：主菜单相应项打开 **Save Sessions Field Output Variables** 对话框；选 Target step/frame，或 **Create Step** 新建 ODB 步（Domain 选 TIME+周期 / FREQUENCY / ARC_LENGTH / MODAL），把会话场输出写入 ODB（需写权限打开）。

**后处理坐标系**（Visualization 主菜单 Tools→Coordinate System 或相应项）：
- 固定系：viewport 选节点或提示区输坐标；选节点时用当前图状态的真实坐标（忽略变形缩放）。
- 随 3 节点：节点1=原点，1→2 为 X/R 轴，三点定平面。
- 圆上 3 节点：圆心为原点，原点→节点1 为 X/R 轴（选择顺序决定 θ 增加方向），圆法向平行 Z/θ 轴；三节点共线无效。适合空心圆柱轴心/空心球心无节点的场合。
- 随单节点：节点为原点；轴向由节点的平动+转动自由度决定（只有平动自由度时恒平行全局系）。
- 保存：默认关闭 ODB 即失效；保存到 ODB 后不可再修改/改名/删除（只能追加）。Results Tree 的 **Session Coordinate Systems** 容器或 Coordinate System Manager 可改名/删除/保存。

**后处理建集**：主菜单 Create Set 工具创建 node/element set；只有 ODB 以写权限打开时才能创建并保存。

**Undeformed 图**：打开 ODB 即显示（默认最后步最后帧）；datacheck 的 ODB 即可生成；线性扰动步显示 base state。可经 Step/Frame 选择显示其他步（接触面/载荷变化会使各步外观不同）。
**Deformed 图**：Plot→Deformed Shape 或 toolbox 工具；先选 step/frame、deformed variable（无默认时 CAE 尝试选 U；热传递等不写位移的过程无默认、且无任何可用变量时无法生成）、复数形式；形状按 节点坐标 + 缩放×变量值 计算。
**叠加图**：plot 工具或 **Allow Multiple Plot States** 工具同时显示未变形+变形（common options 管变形形状，**Superimpose Plot Options** 单独管未变形形状外观）。

**Contour 图**（Plot→Contours 或 toolbox；MDB 数据只需选 primary variable）：
- 无可见单元时无法生成；CSTATUS（接触状态 sticking/slipping/open）用特殊三值约定。
- 计算：element-based 变量对 line/banded/isosurface 先外推到节点再条件平均（可选先平均再算不变量）；quilt 外推到单元面、逐面加权和、不跨单元平均（适合逐单元评估）。
- **Contour Plot Options 对话框**（Options→Contour 或 toolbox）：
  - **Basic**：contour 类型、间隔数、contour method（Texture-mapped / Tessellated，页底选择）。
  - **Color & Style**：Model Edges 颜色、Spectrum（色谱与 legend 值序）、Line（逐间隔定制线型/粗细，按 legend 从底部数第 N 个间隔；适合黑白打印）、Banded/Isosurface（contour edges 显隐、颜色、样式、粗细；continuous 间隔不适用 contour edges）。
  - **Limits**：自动或手动 min/max（消除极值或固定区间）；动画帧限值可选首末帧/当前帧/逐帧重算；限值会话内有效；custom 间隔会覆盖限值（用间隔最大/最小值）。
  - **Other**：tick mark 显示、nodal averaged 矢量/张量方向、section point/envelope 图。
- **间隔**：默认 12 个离散间隔；可选 discrete/continuous；uniform（等差）或 logarithmic 递进；可自定义间隔值（Edit Intervals 中自上而下递减排列，可插值补充）；legend 比所选间隔多 2 个（顶部/底部超出限值的区间）。
- **min/max 注记**：legend 可显示极值（见 ch064）。
- **梁 contour**：启用 beam rendering 时可沿截面显示云图；基于 SF（section force）/SM（section moment）数据用线弹性理论算更真实的截面应力分布（仅部分截面 profile 支持；random response/response spectrum 不可用；特征频率分析不含梁法向，无法显示扭转/面外模态——数据在 .dat）。
- **Tick mark contour**：线形单元（梁、1D 单元、gasket link、3D line gasket、2D 接触面）的替代显示——在节点处画法向线（tick mark axes），云图曲线以 tick 高度表示数值；part 边界画两条轴；相邻线单元夹角小于 feature angle 时画平均法向单轴（仅计同类显示单元），否则每单元一轴；曲线仅在限值范围内显示。

## 常见误区
- **ODB 只读打开却想保存坐标系/集合**：必须以写权限打开。
- **指望修改已存入 ODB 的坐标系**：只能追加，不能改。
- **对梁用 line-type contour**：不推荐，用 tick mark 或 banded。
- **以为 quilt 也做平均**：quilt 逐面单色，无跨单元平均。
- **texture-mapped 下用 contour edges/收缩**：自动退回 tessellated（且强光下 tessellated 颜色可能与 legend 不符）。

## 要点速记
1. 后处理坐标系/集合默认随 ODB 关闭消失，要保存用写权限。
2. 未变形图只需 datacheck 级 ODB。
3. contour 值=外推+平均的结果，改 averaging 会改 legend 限值。
4. 逐单元检查用 quilt；出版图用 banded；梁用 tick mark。
5. 固定区间对比多帧结果时手动设 contour limits。

## 关联
- **ch062**：averaging/region boundaries/变量选择
- **ch064**：contour 颜色/光谱定制、symbol 与 material orientation 图
- **外部概念**：CSTATUS、SF/SM、texture mapping
