# Chapter 023: Creating and analyzing a model using the Abaqus/CAE modules（11/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：gap 面法向/切向流动与热对流、gasket 厚度方向/横向剪切/膜行为与接触面积输出，以及 Create Section 全流程：homogeneous solid、generalized plane strain、Eulerian、composite solid、electromagnetic solid、homogeneous/composite shell、membrane、surface、general shell stiffness、beam 截面

## 核心要点
本章分两块：① gasket/间隙的渗流与换热材料行为（Edit Material→Other）；② Property 模块主菜单 **Section→Create** 创建各类截面。查本章的场景： gasket 单元建模、为部件区域创建并配置截面属性。

## 关键概念
- **Fluid leak-off**：gap 面法向渗流；Type 选 **Coefficients**（直接给 Top/Bottom 系数）或 **User**（子程序 UFLUIDLEAKOFF）。
- **Gap flow（切向流动）**：Type 选流体模型 **Newtonian**（黏度，可勾 Maximum permeability）/ **Power law**（K、n）/ **Bingham plastic**（K、屈服应力）/ **Herschel-Bulkley**（K、n、屈服应力）。
- **Gap convection**：Nusselt 数定义——**Flux**（常通量解）/ **Temperature**（常温度解）/ **Tabular**。
- **Gasket thickness-direction**：Units 选 **Stress**（pressure vs closure，所有 gasket 单元）或 **Force**（force 或 force/length vs closure，仅 link 与三维线单元）；Yield onset method 选 **Relative slope drop**（默认 0.1）或 **Closure value**；Tensile stiffness factor 默认 0.001。
- **Section integration**：壳/梁截面选 **During analysis**（分析中积分）或 **Before analysis**（预积分）。
- **Symmetric layers**：复合材料层对称时只输入底到中心层，Abaqus 反向复制到顶部并在 ply stack plot 中加 `Sym_` 前缀。
- **Element Relative Thickness**：composite solid/shell 层厚是相对厚度，实际厚度=单元厚度×该层占比，总和不必为 1。

## 命令与 API（界面操作路径）

通用入口：主菜单栏 **Section→Create**（或 Section Manager 中点 Create，或 Property 模块 toolbox 的 create section 工具），弹出 **Create Section** 对话框：输入名称、选 **Category** 与 **Type**，点 **Continue** 进入对应 section editor。

| 截面类型 | Category / Type | 要点 |
| --- | --- | --- |
| Homogeneous solid | Solid / Homogeneous | 选材料；二维区域必须给 Plane stress/strain thickness（不需要时被忽略） |
| Generalized plane strain | Solid / Homogeneous（广义平面应变单元） | 必须先建 reference point 作参考节点；可给绕全局 1、2 轴的 wedge angles |
| Eulerian | Solid / Eulerian | 只列出 Eulerian 域中可能出现的材料，不创建材料；只能整体赋给 Eulerian 部件；默认域内为 void，用 material assignment predefined field 注入材料 |
| Composite solid | Solid / Composite | 仅 Abaqus/Standard、仅位移自由度的三维实体单元；横向剪切显著/需层间应力时使用；数据表每行一层：Material、Element Relative Thickness、Orientation Angle（角度或 orientation 名——给名字则须提供 ORIENT 子程序）、Integration Points（只能奇数）、Ply Name（命名须全部命名）；厚度方向多单元时每层会重复，结果将不正确 |
| Electromagnetic solid | Solid / Electromagnetic, Solid | 选材料 + 二维厚度 |
| Homogeneous shell | Shell / Homogeneous | Basic tab：Shell thickness 选 **Value / Element distribution / Nodal distribution**（解析场标 (A)、离散场标 (D)）；Advanced tab：Section Poisson's ratio（Standard 默认 0.5 不可压缩；0.0 定厚；范围 −1.0–0.5）、温度沿厚度（Linear through thickness / Piecewise linear over n values）、Density（单位面积附加质量）、Transverse Shear Stiffnesses |
| Composite shell | Shell / Composite | 预积分可选 **Idealization**：No idealization / Smeared properties（不知铺层顺序）/ Membrane only / Bending only；分析中积分选 **Thickness integration rule**：Simpson（仅奇数积分点，默认 3）/ Gauss（≤7，默认 2）；可加 rebar layers |
| Membrane | Shell / Membrane | 材料 + Membrane thickness（Value/分布场） |
| Surface | Shell / Surface | 可勾 Density 引入附加质量；可加 rebar layers |
| General shell stiffness | Shell / General shell stiffness | Stiffness tab 直接输入壳刚度矩阵对称半（行排列 D11…到 D66）；Dependencies tab 定义热应力与温度/场变量缩放 |
| Beam（During analysis） | Beam / Beam | 选 profile；Basic tab：材料、Section Poisson's ratio、温度定义（Linear by gradients / Interpolated from temperature points）；Stiffness tab：Use consistent mass matrix formulation（McCalley-Archer，否则 lumped）、Specify transverse shear + Slenderness compensation；Fluid Inertia tab：Fully/Half submerged、Fluid density、Section radius、附加质量系数 |
| Beam（Before analysis，general） | Beam / Beam | Beam shape along length：**Constant** 或 **Tapered**（起止 profile 须同形状，线性缩放，仅 Standard）；Material definition type 选 Material name 或直接给截面刚度/质量；Alpha/Beta/Composite 阻尼；Output Points tab 定义截面输出点 |

gasket 材料行为（Edit Material→Other→Gasket 系列）：Thickness Direction、Transverse Shear（单位制须与厚度方向一致）、Membrane（E、ν）、Contact Area（配合 Force 单位制输出平均压力 CS11）。

## 常见误区
- **composite solid 厚度方向划多个单元**：每个单元都会包含全部铺层，结果错误——厚度方向只能一个单元。
- **Tapered beam 用于 Explicit 或两端 profile 不同形状**：仅 Standard 支持且两端同形。
- **给 orientation 名字却不提供 ORIENT 子程序**：分析会失败；逐层角度分布请用 composite layup editor。
- **Eulerian section 期望直接含材料**：它只列候选材料，需 material assignment predefined field 注入。
- **gasket 横向剪切与厚度方向单位制不一致**：两者必须统一选 Stress 或 Force。

## 要点速记
1. 建截面三步：Section→Create → 选 Category/Type → Continue 进编辑器。
2. 二维区域的 solid 截面必须填 Plane stress/strain thickness。
3. 对称铺层勾 Symmetric layers 只输一半，生成层带 Sym_ 前缀。
4. 壳厚分布用 Element distribution / Nodal distribution 挂解析场或离散场。
5. Simpson 积分点只能奇数，Gauss 最多 7 个。
6. continuum shell 的 Section Poisson's ratio 不能取 0.5。

## 关联
- **ch024**：truss/gasket/cohesive/acoustic 截面、rebar layers、profile 定义与 composite layup。
- **ch025**：截面指派（section assignment）与材料方向。
- **外部概念**：ORIENT 用户子程序、UFLUIDLEAKOFF、McCalley-Archer 一致质量矩阵。
