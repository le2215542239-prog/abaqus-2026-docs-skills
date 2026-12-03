# Chapter 083: Customizing model display（1/3）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：几何/网格显示选项（render style、边可见性、curve refinement、feature angle、子结构半透明、beam profile、shell 厚度、datum/坐标系/参考点显示、网格显示、光照、实例可见性、属性符号显示、保存显示选项）、Color coding（概念、初始色、半透明、按属性着色、Visualization 着色、多重 color mapping）

## 核心要点
本章讲如何定制模型在视口中的显示：View → Part/Assembly Display Options 控制渲染与可见性，Color Code 工具栏/对话框控制按属性着色。设置默认只作用于当前视口、存续于会话；File → Save Display Options 存入 `abaqus_2026.gpr` 跨会话保留。

## 关键概念
- **Render style**：Wireframe（最快，内外边全可见）、Hidden（被遮边隐藏或虚线）、Shaded（光照填充，面上边恒黑）；Render Style toolbar 有快捷图标。
- **Edge visibility**：hidden 模式可 `Show dotted lines in hidden render style`；shaded 模式可关 `Show edges in shaded render style`；曲面默认显示灰色 **silhouette edges**（仅视觉辅助，不可选择/分割，可关）。网格边：All edges（内部边须配合 wireframe）、Exterior edges、**Feature edges**（相邻单元法向差超过 feature angle 的边，默认 20°；角越大边越少）、**Free edges**（仅属单一单元的边——定位网格孔洞/裂纹）。
- **Curve refinement**：曲面显示用多面体逼近，5 级（Extra Coarse 加速大模型显示 → Extra Fine 供精确打印）；Assembly 模块还用该逼近做接触检测与 attachment line 定位。
- **Highlighted faces 显示风格**：stippling（大模型性能最好）、isolines（wireframe 下更清晰）、facet（调试网格朝向）。
- **保存显示设置**：存入 home 或当前目录的 `abaqus_2026.gpr`；保存是全量覆盖；删该文件恢复默认；命令行 `noSavedOptions` 启动时不加载；可用 Abaqus Scripting Interface API 编辑。
- **Color coding**：两层着色——先 Initial color（默认灰）打底，再按 color mapping（对象名→Auto-Color List 颜色，按字母序匹配）叠加；名称决定颜色，重排列表不改色；共享区域取字母序靠后的对象颜色。模块默认 mapping（如 Mesh defaults 按 meshability）只在本模块可用、不可编辑。
- **多重 color mapping**：Color Code 对话框可同时开至多 3 个 mapping 页（如 Boundary conditions + Loads），左者优先；不可重排，要改顺序须关掉按序重开。
- **Translucency**：非 Visualization 模块用 Color Code toolbar 的半透明工具（滑块调百分比）；Visualization 模块在 Common/Superimpose Plot Options 的 Other 页。

## 操作要点（View → Part Display Options / Assembly Display Options）
- **Mesh 页**：`Show native mesh`；`Show bottom-up geometry`（默认开）/ `Show non-bottom-up geometry`（默认关）；native mesh 显示范围（仅 Mesh 模块 / 所有 part 相关 / assembly 相关模块）；`Show node labels` / `Show element labels`。
- **Attribute 页**：`Show attribute in`——仅创建它的模块 / 所有 assembly 相关模块；Show 列表勾 Loads、BCs 等类别；Symbol 页调符号 Size、Density、orphan mesh 区域符号比例（0–1，1=每个网格实体都画）；各属性页（如 Load 页）按类别/类型细化（Set all on/off）。
- **Datum/Reference point/CSYS**：可分类型开关 datum 点/轴/面/坐标系与参考点显示；Model Tree 中点 CSYS 快捷方式红色高亮、右键 Suppress/Resume；Visualization 模块用 Results Tree 的 ODB/Session Coordinate Systems 容器或 display groups 控制。
- **Instance visibility**：Assembly Display Options 批量/单个开关实例显示（被抑制或不在当前 display group 的实例不能由此显示）；Model Tree 右键 Hide/Show；视口右键 Hide Instance。
- **Beam profile**：显示前须有 beam section+profile+orientation 指派；显示时禁用 view cut 与缩放/收缩；tapered beam 全程按起始截面渲染；general section 显示为匹配面积/惯性的椭圆，truss 显示为匹配面积的圆。
- **Shell thickness**：仅 3D 壳单元（SAX1 等轴对称壳不显示）；可加 scale factor；用 discrete field 定义厚度/偏移时该选项无效（按零厚度显示）。
- **光照**（View → Light Options）：Ambient（环境光，过强会抹掉 shading）；显卡支持 GLSL 时可开 **Phong shading**（比默认 Gouraud 更真实，网格隐藏时有性能开销）；Shininess 控制高光尺寸；Viewpoint Infinite/Local；位置光按 Latitude/Longitude 布置，Directional（平行光）/Point（点光），Diffuse 与 Specular 分别调。**打印 banded contour 到 EPS/PS/SVG 前先关 shading**，否则 tessellated contour 颜色失真。
- **Perspective**：默认开（更真实）；关掉则平行线保持平行；对 X–Y 图无效。

## Color coding 操作
- 快速应用：Color Code toolbar 右侧列表选 mapping；定制用 **Color Code 对话框**（View → Color Code 或工具栏图标）：改单对象颜色、切换对象着色激活状态（不激活者显示初始色）、排序/过滤。
- **Visualization 模块**：ODB 显示时可用映射：part instances、elements、nodes、constraints、materials、sections、display groups、averaging regions、internal sets、layups、plies；模型数据库显示时只有 Part instances。整体边/填充色在 Common/Superimpose Plot Options 的 Color & Style 页；单对象颜色默认覆盖整体色（可在 Color & Style 改优先级；contour 图不适用）。
- **按节点/单元着色**（Color Code 对话框 By 列表）：Pick from viewport、Element/Node labels（`1:4`、`1:21:5` 区间语法）、**Result value**（按 field output 变量值过滤——below/inside/outside/above 区间；单元量先外推并按 Result Options 的 averaging threshold 在节点平均；忽略当前 display group）、All elements/nodes、Node sets、Internal sets、Display groups、Part instances。节点/单元着色不支持自动配色、列不可排序、关对话框或切视口不保留——频繁保存 color macro。
- 改名对象会丢颜色关联；删对象一般删其颜色定义，但 material/section 删除后颜色残留（需应用 mapping 或切模块刷新）。

## 常见误区
- **以为显示设置自动跨会话**：默认只存会话；要保存须 File → Save Display Options。
- **silhouette edge 当真边选**：它只是视觉辅助，不可选。
- **开着 shading 打印 banded contour EPS**：颜色会被高光冲淡，与图例不符。
- **开 Beam profile 显示还想用 view cut**：二者互斥。
- **discrete field 定义厚度后查壳厚度显示**：无效，恒显示零厚度。

## 要点速记
1. 大模型：Extra Coarse + stippling 高亮 + Exterior/Feature edges。
2. 找网格孔洞：Mesh edges 选 Free edges。
3. 干净打印图：关 datum/参考点显示、关 shading。
4. 颜色由对象名驱动——改名前先想清楚。
5. 多 mapping 同显最多 3 个，左优先，顺序靠重开调整。
6. 节点/单元定制颜色随时存 color macro。

## 关联
- **ch084**：display groups、overlay plot、view cut；Auto-Color List 与 color macro。
- **ch002**：`abaqus_2026.gpr` 文件与启动选项。
- **ch081**：display groups 与集合的配合。
- **外部概念**：OpenGL/GLSL 渲染；contour plot options。
