# Chapter 073: Using toolsets（2/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Creating expression fields、Creating mapped fields (point cloud / ODB mesh)、Search controls for mapped fields、Attachment toolset（点/线创建、编辑、删除、投影）、CAD connection 与双向参数更新、Customize toolset（工具栏可见性/自定义工具栏/快捷键/图标）

## 核心要点
本章讲三类工具集的实际操作：用 Analytical Field toolset 建 expression field 和 mapped field（点云或 ODB 网格映射）；用 Attachment toolset 建紧固件用的 attachment points/lines；以及 Customize toolset 自定义工具栏、快捷键与图标。查"如何给载荷/相互作用定义空间分布场"和"如何布置点焊/铆钉位置"时用本章。

## 关键概念
- **Expression field**：用坐标参数（X,Y,Z / R,Th,Z / R,Th,P）与运算符构造的解析分布场，参数名与运算符区分大小写。
- **Mapped field**：把外部数据源（point cloud 或 ODB mesh）映射到目标模型的分布场；映射后只能改 Default unmapped field value 和 mapper controls，不能改数据源定义。
- **Point cloud 数据源**：支持 **XYZ format**（散点坐标+场值）与 **Grid format**（按平面分层组织的网格点场值）两种文件格式。
- **ODB mesh 数据源**：要求同时打开两个视口——含目标模型的 .cae 与含源场输出的 .odb；在 Visualization module 显示 undeformed contour plot 选定变量/步/帧作为映射源。
- **Default unmapped field value**：映射失败的目标点采用的默认值（默认 0）。
- **Attachment points/lines**：定义点式紧固件（spot weld、铆钉、螺栓）、惯性、弹簧/阻尼器、载荷/边界条件或 connector 连接点的特征；attachment lines 只能建在 assembly 上。它们是会随模型修改 regenerate 的特征。
- **CAD connection**：连接运行 associative interface 插件的 CAD 系统（CATIA V5/V6、Pro/ENGINEER）做 associative import；双向参数更新要求 CAD 侧参数名以 `ABQ_` 开头且唯一，经 `.par_abq` 文件传递。
- **Custom toolbar**：跨模块可见的自定义工具栏，内容与位置跨会话保存。

## 操作要点（模块 → 路径）
- **创建 expression field**：主菜单 **Tools → Analytical Field → Create**（或 Interaction/Load 编辑器中 Distribution 字段旁的图标）→ Type 选 **Expression field** → 在表达式窗口从左侧参数列表与右侧 Operators 列表组合表达式；可换局部坐标系（Datum CSYS List / Use Global CSYS）；Clear Expression 清空。
- **创建 mapped field（point cloud）**：同上入口选 **Mapped field** → Data source 选 **Point cloud** → 可指定局部坐标系、勾选 `Supplied data are defined in part space`、设 Uniform/Nonuniform Scale factor → Point Data 页选 XYZ（导入文件）或 Grid（Add Plane/Edit Plane/Copy Plane/Delete Plane 逐平面录入）→ Mapper Controls 页调容差。
- **创建 mapped field（ODB mesh）**：先在 Visualization module 打开源 .odb 并显示 undeformed contour plot（选好变量、step、frame），再在目标 .cae 中 Create Mapped Field → Data source 选 **ODB mesh** → ODB Mesh Data 页选源 Viewport → Mapper Controls 页调容差。
- **查看映射源数据符号**：Model Tree → Fields → Analytical Fields → 右键 mapped field → **Plot source data**（仅支持 XYZ 格式的点云映射场；符号彩虹色谱红=最大、蓝=最小）。
- **Attachment toolset**：主菜单 **Tools → Attachment**（Interaction/Property/Part 模块 toolbox 也有入口）。三种建点方式：拾取/读 ASCII 文件（Create Attachment Points）；沿方向按间距或点数（Along Direction）；沿边按数量/间距并可多行偏移（Offset From Edges）。建线：选点→选 source faces→选 target faces，投影方式 **Proximity**（最近点）或 **Direction**（指定矢量），可限 Maximum projections along direction 或 Maximum length of projection vector。默认自动建含点的 set（可关 Create set with name）。
- **编辑/删除 attachment**：Tools → Attachment → Edit/Remove；删除会在 Model Tree 留下 **Remove Attachments** 特征；拾取/文件方式创建的点不能直接改，须删了重建；编辑对话框中 `Regenerate on OK` 控制是否立即重生。
- **CAD connection / 参数更新**：Tools → CAD Connection；CAD Parameters 对话框改参数可同时重生 CAE 模型与 CAD 模型；保持 CAD 后台运行可提高性能但占用 CAD license。
- **Customize toolset**：**Tools → Customize** → Toolbars 页 Create 新建自定义工具栏；Functions 页选 Module/Toolset 后把函数拖到工具栏（光标变 +），拖出工具栏（光标变 −）删除——删除不需打开对话框；快捷键在 Functions 页输入组合键点 Assign、Remove 删除；Shortcut Listing 对话框列出全部快捷键。自定义图标支持 .bmp/.gif/.png/.xpm，标准 24×24 像素，存于 home 目录 `abaqus_icons`；删除图像文件则回到默认图标。
- **隐藏/显示工具栏**：点浮动工具栏 "X"、View → Toolbars 菜单勾选、或 Customize 对话框 Toolbars 页批量切换。

## 参考表
| Mapper Controls 容差 | 含义 | 默认 |
|---|---|---|
| Tolerance type | Relative（按平均单元特征尺寸的比例）或 Absolute（模型长度单位） | Relative |
| Positive normal search distance | 沿目标面正法向可映射源点的距离（仅面映射） | 0.05×平均单元尺寸 |
| Negative normal search distance | 沿负法向可映射距离（仅面映射） | 0.15×平均单元尺寸 |
| Neighborhood search distance | 超出此距离的源点被忽略；面/体映射均适用 | — |

映射三遍流程：① 直接插值（忽略邻域容差）；② 邻域内距离加权插值；③ 仍失败则取 Default unmapped field value。

## 常见误区
- **未划分网格就想看映射符号**：应用 mapped field 的载荷/场必须先划分网格才能显示符号。
- **以为 mapped field 可反复改数据源**：ODB mesh 映射创建后源网格规格不可编辑，只能改默认值与 mapper controls。
- **快捷键用 F1 或含功能键/小键盘的组合**：F1 保留给帮助；Ctrl+A 仅限选择操作的 select all；功能键与数字小键盘不能进组合键。
- **修改模型后不检查 attachment**：attachment 是特征，模型改动后投影和数量可能变化，须确认载荷/边界条件仍正确。
- **自定义图标随图标缩放失效**：图标尺寸缩放只作用于内置图标，用户图标始终 24×24 显示。

## 要点速记
1. Expression field 参数与运算符大小写敏感，表达式必要时加括号。
2. 点云映射前先想好坐标系：装配级局部坐标系 vs 勾选 part space。
3. ODB mesh 映射先在 Visualization 摆好源视口的变量/步/帧再建 field。
4. 映射不上的点一律取 Default unmapped field value，默认 0——必要时显式设值。
5. Attachment lines 只建在 assembly；投影面可以是平面或曲面。
6. 双向 CAD 参数更新只支持 CATIA V5/V6、Pro/ENGINEER associative interface，参数须 `ABQ_` 前缀。
7. 自定义工具栏跨模块可见，调模块专属函数会自动切模块。

## 关联
- **ch072**：Using toolsets（1/11），本章的前置分块（Amplitude/Analytical Field 概念等）。
- **ch074**：Datum toolset——expression/mapped field 的局部坐标系依赖 datum CSYS。
- **外部概念**：Abaqus Keywords 指南中 *DISTRIBUTION；fasteners（About fasteners）；associative interfaces。
