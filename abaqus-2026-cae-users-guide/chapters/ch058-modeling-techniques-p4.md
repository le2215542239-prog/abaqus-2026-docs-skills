# Chapter 058: Modeling techniques（4/6）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：XFEM、VCCT、gaskets、imperfections、inertia

## 核心要点
本章覆盖 Interaction module 中 XFEM 与 VCCT 两类裂纹扩展建模、gasket 垫片建模，以及 Engineering Features 中的 imperfection（缺陷）与 inertia（惯量）定义。

## 关键概念
- **XFEM**：沿任意解相关路径扩展的裂纹，无需重划网格；仅 3D solid 与 2D planar 模型（不支持 3D shell）；在 Interaction module 定义。
- **Crack domain**：包含已有裂纹及可能起裂/扩展区域的 cells（3D）/faces（2D）/elements（orphan mesh）。
- **Enrichment radius**：静止裂纹裂尖周围计算奇异性的半径，默认为加密集合特征长度的 6 倍，可自指定。
- **VCCT**：基于 LEFM 的虚拟裂纹闭合法，适合沿预定义面的脆性扩展；仅 Abaqus/Standard（3D solid/shell、2D planar/axisymmetric）。
- **Imperfection**：装配级缺陷（file/input/data 三类），存于 Model Tree 的 Engineering Features 容器。
- **Inertia**：point mass/inertia、nonstructural mass、heat capacitance；在 Property（part 级）或 Interaction（assembly 级）module 定义。

## 操作路径
**XFEM crack**：Interaction module → Special→Crack→Create → **XFEM** → 命名 → 选 crack domain（须含已有裂纹及潜在扩展区）→ Edit Crack 对话框：
- 缩减域：toggle **Shrink crack domain using crack location**，指定包裹层数自动形成最小 enrichment zone，**Preview** 高亮并可存为 set（需先定义 crack location）。
- **Allow crack growth** 开=任意路径扩展；关=静止裂纹。
- Crack location：可选 3D solid 的 face（实体面/partition 面/平面 part instance）或 2D 的 edge（不要选 seam、不要先网格化）；也可不指定，由 Abaqus 按最大主应力/应变起裂准则自动定位。
- 必须配合：材料中定义 **damage initiation**（max principal stress 或 strain）；分析类型 static 或 implicit dynamic；可指定 contact interaction property 定义裂开面的接触。
- 两类方法：**traction-separation cohesive behavior**（可加 viscous regularization 阻尼助收敛）与 **LEFM**（基于修正 VCCT 算应变能释放率，须建 fracture criterion contact interaction property）。
- 激活/停用扩展：在 initial step 建 **XFEM crack growth** interaction；在后续步用 Interaction Manager 编辑，toggle **Allow crack growth**（状态显示 Modified，并向后续步传播）。
- 查看：建模时请求 `PHILSM`（signed distance function）场输出；ODB 打开后自动沿 PHILSM=0 建 view cut 显示裂开单元；`PSILSM` 等值面显示初始 crack front；动画+半透明显示内部扩展。

**XFEM 接触属性**：Create Interaction Property → Contact；Constraint enforcement method = **Penalty (Standard)**；可关 `Allow separation after contact`；Behavior=Linear；Stiffness value = Use default 或 Specify；Stiffness scale factor；`Clearance at which contact pressure is zero` 默认 0。

**XFEM contour integral 输出**：Step module → History Output Request → Domain=**Crack**，选 XFEM crack；设频率、contour 数、可选残余应力初始化步；类型 J-integral / Ct-integral / T-stress / Stress intensity factors（同 ch057）。

**VCCT crack（Standard）流程**：
1. 建 fracture criterion contact interaction property：准则选 **VCCT** 或 **Enhanced VCCT**（两个临界能量释放率分别控制起裂与扩展）。
2. 建 surface-to-surface contact interaction 模拟潜在裂纹面（main/secondary）；未粘接部分表现为普通接触。
3. discretization method = **Surface to surface**；**Bonding** tab 开 `Limit bonding to secondary nodes in subset`，选初始粘接节点 set；选断裂准则属性；激活 crack propagation。注意：VCCT 不能从未裂面起裂——须用 clearance 模拟预制缺陷；`Direction of crack growth relative to 1-direction` 仅适用于 XFEM 富集区。
4. Special→Crack→Create → **Debond using VCCT** → 命名 → Edit Crack：选起裂步、选上述 contact interaction；traction 释放方式 `Step`（默认，debond 后下一增量释放）或 `Ramp`（逐渐释放，避免失稳）；可指定 .dat 输出速率/时间增量。
5. （可选）general solutions control 中调 **VCCT Linear Scaling** 加速收敛（起裂前响应近线性）。

**Crack Manager**：Interaction module 创建/编辑/复制/重命名/删除/suppress 各类 crack（Special→Crack 菜单同效）。

**Gasket 建模**：
1. Part module：建薄平板 solid。
2. Property module：gasket 材料（gasket 专用行为子菜单或通用材料）→ gasket section → 赋给 gasket 区。
3. Interaction module：gasket 面与邻接面建 tie 或 contact。
4. Mesh module：top-down swept 或 bottom-up 网格，必须沿 gasket 面法向 sweep/extrude/revolve 保证取向；赋 gasket 单元类型。shell 区域必须 swept；solid 区域任意技术并可单独定义 stack orientation（sweep path 方向即 gasket 轴）。用 Query 验证取向，必要时 Edit Mesh 改 stack 方向；改二阶 gasket 单元前须先转回 conventional 单元。可堆叠单元仅限 hex/wedge/quad。
5. 多层+嵌片 gasket：Partition 出嵌片位置内表面 → Property module 在内表面建 **skin reinforcement** → 不划分网格，Mesh module 赋 3D line gasket 单元类型。
也可不建独立 gasket part，而在 part 内建薄区赋 gasket section（网格兼容性更好）。

**Imperfection**（Interaction module，装配级）：Create Imperfection → 三类：
- **File imperfection**：选区域（viewport 或 Sets），Result file 选 .odb，指定读取位移数据的 Step/Increment。
- **Input imperfection**：选 System 与 Input file（.odb）。
- **Data imperfection**：选 System，在 Imperfection Data 表逐行输入 Node Number 与 comp1/comp2/comp3。
Imperfection Manager 管理；编辑区域用 Edit Imperfection 对话框的 viewport/Sets 选择。

**Inertia**（Property 或 Interaction module，Special→Inertia→Create）：
- **Point mass/inertia**：选点（Geometry/Mesh/Sets）；Mass 可 Isotropic 或 Anisotropic；另有 rotary inertia 设置。
- **Nonstructural mass**：Units 选 `Total Mass / Mass per Volume / Mass per Area / Mass per Length`（随区域类型而变），输入 Magnitude；Total Mass+set 时可选 Distribution：`Mass Proportional`（按结构质量比例，不改质心）或 `Volume Proportional`（按初始体积，可能改质心）。
- **Heat capacitance**：可 `Use temperature-dependent data`、指定 field variables 数；Data 表输入 Capacitance（=密度×比热×体积）。
几何上符号显示在顶点，orphan mesh 显示在节点；Inertia Manager 管理，编辑区域方式同 imperfection。

## 常见误区
- **在 3D shell 模型用 XFEM**：不支持；VCCT 才支持 shell。
- **先网格化 crack location 面/边**：定义初始裂纹位置前不要划分网格。
- **VCCT 用于未预制裂纹的表面**：必须先用 clearance 建模预制缺陷。
- **以为二阶 gasket 单元可直接改 stack 方向**：须先转 conventional 单元再改。
- **gasket 网格不沿法向 sweep**：取向错误导致结果无效。

## 要点速记
1. XFEM 三要素：crack domain + damage initiation 准则 + 合适的分析步。
2. 看 XFEM 裂纹必须请求 PHILSM 场输出。
3. VCCT 要先建 contact property 与 surface-to-surface 接触，再 Debond using VCCT。
4. gasket 网格取向=法向 sweep，取向不对用 Edit Mesh 改 stack。
5. inertia 在 Property（part）或 Interaction（assembly）定义，符号顶点/节点显示。

## 关联
- **ch057**：contour integral crack 与 seam
- **ch059**：load case、midsurface、skin/stringer
- **外部概念**：PHILSM/PSILSM、VCCT/Enhanced VCCT 准则、*IMPERFECTION
