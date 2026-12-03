# Chapter 016: Creating and analyzing a model using the Abaqus/CAE modules（4/42）—— Edit Feature 参数、loft 任务页、round/chamfer/mirror、Property module 入门与材料库

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Edit Feature dialog box；creating loft sections/loft path；rounding/chamfering edges；mirroring a part；Property module 进出；materials/profiles/sections/composite layups/rebar；assignable properties；各编辑器（material/profile/section/composite/behaviors/data/evaluate）；material libraries；Property toolbox；create/edit material 任务页

## 核心要点
本章前半收尾 Part module（特征编辑参数、loft 操作细节、blend/mirror），后半进入 Property module：材料/截面/剖面/复合铺层的定义流程、属性指派规则与材料库使用；定义材料与截面时对照本章。

## 关键概念
### Edit Feature 对话框参数（编辑已有特征）
| 参数 | 适用 | 说明 |
| --- | --- | --- |
| Depth | blind 挤出 | 改深度；**不能改距离定义方式**（Blind↔Up to Face 不可互换） |
| Radius | round/fillet、wire 圆角 | 改半径 |
| Flip extrude direction | 加到 base 上的挤出 | 反转挤出方向 |
| Keep internal boundaries | 加到 base 上的挤出/旋转/loft 实体与壳 | 保留交界 face/edge，利于结构化网格 |
| Draft angle | 挤出 | 0=直挤出；创建时未定义 draft 则不可补加 |
| Pitch | 挤出 twist / 旋转 pitch | 创建时未定义则不可补加 |
| Angle | 旋转 | 改旋转角 |
| Flip revolve / Flip pitch direction | 旋转 | 反转旋转/平移方向 |
| Sweep sketch normal to path | 带 pitch 旋转 | 切换截面朝向行为 |
| Edit Section Sketch / Edit Sweep Path Sketch | 草绘特征 | 回 Sketcher 改轮廓/路径 |
| Stitch tolerance | stitch 修复 | 调整缝合间隙容差 |
| Regenerate on OK | 全部 | 默认开；关闭则 OK 时不重生 |

### Loft 操作（Create sections / path 任务页）
- 截面：Edit Loft 对话框中 Insert Before/Insert After 添加；选边红色高亮，列表高亮项视口中 magenta；solid/cut loft 截面须闭合且**首末截面必须平面**；shell loft 全开或全闭；无分支连续环；同一边不可用于两个截面；中间截面可非平面（用 spline wire 或非平面面的边）；截面顺序只能增删调整，**完成的截面不可编辑**。
- 路径（Transition tab，创建后不可改方法）：Specify tangencies（None/Normal/Radial/Specify 0–180°+magnitude 0–100%）；Select path——点 Add 选边（蓝色高亮，Shift/Ctrl 加减，Done 返回），多条路径**不得共享点**，Delete 移除；Global Smoothing 开=未定义路径的边用平均函数生成复杂路径，关=路径影响局部化、未定义处用简单路径；路径创建后不可增删，只能移动其顶点。

### Round / Chamfer / Mirror（Part module 收尾）
- Round/Fillet（Shape→Blend→Round/Fillet）：凸凹边均可；一次操作应用于整组边（之后 edit/delete/suppress 也按组）；逐边分别倒角与整组倒角形状可能不同（顺序相关）；仅 3D solid/shell part；含 wire 的边不可倒。
- Chamfer：输入深入相邻面的距离；同样按组操作；同样不可用于含 wire 的边。
- Mirror（Shape→Transform→Mirror）：原 part 变自身镜像，**保留完整特征历史可继续编辑**（区别于 Part Copy 的镜像=压缩特征）；可选任意 planar face 或 datum plane 作镜像面；可同时保留原几何+镜像几何；mirror 特征无参数、不可编辑，但可 suppress/resume/delete。

## Property module 核心
- **进入**：Module list 选 Property；context bar 出现 Part list 选要赋属性的 part。
- **Material**：name+description+一组 behaviors（菜单五类：General、Mechanical、Thermal、Electrical/Magnetic、Other——提取文本中类别名以图标表示，以界面为准）；behaviors 列表不按分析类型过滤、**不校验数据**（缺 density 等错误在提交 job 时才报）；子项（test data、suboptions 如 Fail Stress）缩进显示，选中可删除；改名须用 Material→Rename。表格数据可右键从 ASCII 文件读入或生成 X–Y data 到 Visualization 校验。
- **Profile**（Profile→Create）：定义梁截面形状尺寸（面积、惯性矩）；编辑器带图示+尺寸字段；独立于 beam section，可多处引用；赋完 beam section 与方向后可用 part display options 显示理想化剖面形状核对。
- **Section**（Section→Create）：独立于区域命名、可任意多区域引用；类型含 solid（homogeneous——2D 须给厚度；generalized plane strain——厚度+绕全局 1/2 轴 wedge 角，仅 2D planar；Eulerian——材料列表，仅 Eulerian part；composite solid）、shell（homogeneous/composite，可含 Rebar Layers 选项对话框——F1 看帮助）、beam、fluid 等。指派到 part 后自动覆盖全部 instance。
- **Composite layup**：每 ply=材料+厚度+参考方向；不同区域 ply 数可不同（composite section 则恒同数）；提交分析时 CAE 自动拆成 constituent composite sections；三种类型：shell、continuum shell、solid。
- **Rebar**：壳截面内定义多层加强筋（层名、材料、单筋面积、间距、方向角或方向名——方向名须配 ORIENT 用户子程序）；角度相对 rebar reference orientation（Assign 菜单指派，选 datum csys+近似壳法向的轴）；Step module 须请求 rebar 输出，Visualization 中按 section point 画材料方向图。

### 属性指派（Assign 菜单）
可指派：Section（有指派的区域绿色显示，重叠指派黄色；Section Assignment Manager 管理）、Beam Section Orientation（wire，定义截面局部 1 方向）、Material Orientation（shell/solid，默认全局系，可选 datum csys/discrete field/自定义；Standard 可用用户子程序）、Rebar Reference Orientation（shell）、Element Normal（orphan 单元、shell/membrane 区域、含 wire 的轴对称 part；反转法向则材料 2 向反转——不影响结果但读 section point 输出时注意）、Element Tangent（wire/orphan 单元；反转切向则局部 2 向反转）。
选区方式：视口直选、逐个/angle 法选单元、Set toolset 建集。
**失效规则**：section 被改名/删除后区域不再应用该 section，Job module 报错；但原名仍挂在区域上——重新指派、或新建同名同类型 section（自动应用）、或改回原名即可恢复；section 引用的 material 被改名/删除同理（Query toolset 可查区域当前 section 名）。

### Material Evaluate（Material→Evaluate→name 或 Material Manager 中 Evaluate）
- 对 hyperelastic/hyperfoam/viscoelastic（仅时域且含 hyperelastic/hyperfoam/elastic 数据；频域 viscoelastic 不能评估，评估数据写 .dat）执行标准试验，完成进 Visualization 显示 X–Y 图+稳定极限与系数对话框；结果存 material_name_i.dat（i 递增）。
- 评估生成与材料同名的 job——**材料名须遵守 job 命名规则**。
- 典型流程：用试验数据定义、Strain energy potential 选 Unknown → Evaluate 一次算多种势 → 图上加试验数据曲线对比 → 回编辑器把 Unknown 改成最佳势；已有系数则评估绘图验证；不满意改数据再评估，可迭代优化系数。

### Material libraries（Property module Model Tree 区的 Material Library tab）
- .lib 文件视为自动加载的 plug-in，存于安装目录/home/当前目录的 abaqus_plugins（可用 abaqus_v6.env 的 plugin_central_dir 增路径），搜索全部子目录。
- Tree/List 两种视图；Filter 按名称字符过滤（不过滤类别）；Material Library Manager 建/改/整理库、类别、材料及 Specification Tags（默认含来源/描述/单位/厂商牌号）。
- 添加材料到模型：选中后点 Add Material 图标或双击；库中改名不影响模型内材料名；查看/编辑属性须先加进模型。
- 命名建议：同名不同单位的材料用类别或名称区分（如 Steel 1020 US / Steel 1020 SI），或靠 Specification Tags。

## 常见误区
- **以为 CAE 会校验材料完整性**：不校验，提交 job 才报错。
- **改名 section/material 后忘记处理引用**：区域失效、Job 报错；按"同名恢复"技巧修复。
- **用 Unknown 势提交分析**：Unknown 仅供 Evaluate 选势，定稿必须改为具体势。
- **整组倒角后想单边修改**：整组是一个特征，须逐边分别倒角才能单边改。
- **在库里直接改材料属性**：只能在模型里改，再拷回库。

## 要点速记
1. 特征创建时没选 draft/pitch，事后补不了——创建时就想好。
2. loft 首末截面必须平面（solid/cut），路径多段时不得共点。
3. 镜像用 Transform→Mirror 而非 Part Copy，可保留特征历史。
4. 材料流程：library 添加 → Edit Material 核数据 → Section 引用 → Assign 到区域 → 绿色确认。
5. 超弹性材料先用 Unknown+Evaluate 选势再定稿。
6. 指派后看颜色：绿=已指派，黄=重叠，无色=遗漏。

## 关联
- **ch017**：材料行为浏览与弹性/超弹性数据输入任务页。
- **ch018**：hyperfoam、粘弹、塑性硬化任务页。
- **ch013–ch015**：Part module 特征创建。
- **外部概念**：ORIENT 用户子程序、strain energy potential、composite section。
