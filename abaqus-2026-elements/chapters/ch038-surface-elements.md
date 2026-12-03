# Chapter 038: Special-Purpose Elements / Surface Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Surface Elements、General Surface Element Library、Cylindrical Surface Element Library、Axisymmetric Surface Element Library

## 核心要点
Surface 单元是无（或极少）结构刚度的面单元，用于：承载 rebar 层模拟薄加强件、以面密度形式引入附加质量、为约束提供无结构属性的面、配合 tie 约束给梁单元施加分布载荷（如入射波）、Explicit 中配合 tie 为梁定义 general contact 面、Abaqus/Aqua 中可视化重力波。

## 关键概念
- **通用表面单元**（Standard + Explicit）：三维模型；命名 SFM3D<节点数>[R]，例 SFM3D4R = 三维 4 节点减缩积分表面单元。（注：通用库页面的单元类型清单在提取文本中缺失，仅命名规则可用。）
- **圆柱表面单元**（Standard 专用）：SFMCL6（6 节点）、SFMCL9（9 节点）；环向用三角函数插值、面内用等参插值；环向 3 节点、可跨 0°–180° 弧段；适合轮胎等圆形几何；可与普通表面单元同网格，也可嵌入实体/圆柱单元；自由度 1, 2, 3，需 X, Y, Z 坐标。
- **轴对称表面单元**（Standard 专用）：常规（无扭转）SFMAX1（2 节点线性）、SFMAX2（3 节点二次）；广义（带扭转）SFMGAX1、SFMGAX2，允许与 θ 无关的环向载荷产生绕对称轴扭转，变形仍轴对称；广义单元**不能用于动力学或特征频率提取**。
- **法向定义**：通用/圆柱单元按节点顺序右手定则；轴对称单元为节点 1→2 方向逆时针转 90°。正面 = SPOS 面，背面 = SNEG 面（接触定义用）。

## 截面属性
- keyword：`*SURFACE SECTION, ELSET=...`；CAE：Property module → Create Section → Category **Shell** → Type **Surface**。
- 厚度：用户定义的表面单元默认厚度为零；所给截面厚度**只影响接触计算**（contact thickness），单元计算（rebar、质量、转动惯量）一律按零厚度处理。赋给刚体的带厚度表面单元可模拟刚性垫片类部件。
- rebar 层：`*REBAR LAYER`，刚度与质量叠加到表面单元上；加劲表面单元可嵌入宿主实体单元（Embedded Elements）。
- 附加质量：以"单位面积质量"把油箱燃油等质量铺到实体单元面上。

## 载荷（`*DLOAD`，部分仅特定求解器）
BX/BY/BZ、BXNU/BYNU/BZNU（DLOAD/VDLOAD）、GRAV、CENTRIF/CORIO（S）、CENT/HP（S，不支持）、P 系列压力、TRSHR/TRVEC 及 NU 版（UTRACLOAD）、VBF/VP（E，不支持）。
- 重力、离心、旋转加速度、Coriolis 载荷仅当表面单元定义了 rebar 或密度时生效。
- Surface-based 载荷（`*DSLOAD`）与入射波载荷（Acoustic and Shock Loads）可用。

## 输出
- 仅当表面单元承载 rebar 层时提供输出（见 Defining Reinforcement）。

## 常见误区
- **Explicit 接触失效**：general contact 罚弹簧刚度近似正比于表面节点质量；表面节点无质量则不施加接触约束——务必给密度或 rebar。
- **期望厚度产生结构刚度**：截面厚度只影响接触厚度，不参与单元刚度/质量计算。
- **广义轴对称单元用于动力学**：SFMGAX1/SFMGAX2 不支持 dynamic/eigenfrequency 过程。
- **对称轴节点缺约束**：Abaqus/Standard 不对对称轴上节点自动加边界条件，需自行施加径向/对称约束。
- **圆柱单元跨度过大**：环向只能跨 0°–180° 弧段。

## 要点速记
1. 三维通用面选 SFM3D 系列；圆形区域用 SFMCL6/9；轴对称按是否带扭转选 SFMAX/SFMGAX。
2. 需要接触或惯性载荷时给表面单元密度或 rebar。
3. 薄加强件用 *REBAR LAYER + 表面单元，可嵌入实体。
4. 梁上的分布/入射波载荷：表面单元 + surface-based tie 传到梁。
5. Aqua 分析在静水面高度建表面单元集可视化重力波。

## 关联
- **ch006 Membrane Elements**：有实际膜刚度的类似面单元（选型对比）。
- **外部概念**：Defining Reinforcement（rebar layer）、Embedded Elements、Acoustic and Shock Loads、surface-based tie constraint、Abaqus/Aqua 重力波。
