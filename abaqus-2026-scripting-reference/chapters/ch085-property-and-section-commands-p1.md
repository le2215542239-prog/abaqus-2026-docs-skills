# Chapter 085: C++ commands / Property and Section commands（1/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：SectionAssignment、Section、AcousticInfiniteSection、AcousticInterfaceSection、BeamSection、CohesiveSection、CompositeShellSection、CompositeSolidSection、ConnectorSection、EulerianSection、GasketSection、GeneralStiffnessSection、GeometryShellSection、HomogeneousShellSection、HomogeneousSolidSection、LayerProperties、MembraneSection、MPCSection、PEGSection、RebarLayers、SectionLayer、ShellSection、SolidSection、SurfaceSection、TransverseShearBeam

## 核心要点
ODB C++ 接口（`sectionApi`）截面命令第 1/2 部分：Section 抽象基类及各类截面对象（壳/实体/梁/垫片/连接器/声学/膜等）的构造签名与关键参数，以及截面指派 SectionAssignment。

## 关键概念
- **Section**：抽象基类，仅成员 `name()`；访问 `sectionApi.sections()[name]`；SolidSection/ShellSection 也是抽象中间层（ShellSection 多一个 `transverseShear` 成员）。
- **SectionAssignment**：把截面指派给区域；成员 region（OdbSet）、sectionName、offset、suppressed（默认 false）。
- **通用厚度参数**（壳/膜类）：`thicknessType`=UNIFORM/ANALYTICAL_FIELD/DISCRETE_FIELD（壳另有 NODAL_ANALYTICAL_FIELD/NODAL_DISCRETE_FIELD）；thickness 仅 UNIFORM 时用；`poissonDefinition`、`preIntegrate`、`integrationRule`=SIMPSON/GAUSS。
- **ConnectorSection**：assembledType（组合型：BEAM/BUSHING/HINGE/UJOINT/WELD 等 12 种）与 rotationalType/translationalType（基本型）互斥——assembledType 非 "NONE" 时不能给基本型；三者至少一个非 "NONE"。behaviorOptions 挂连接器行为（见 ch076）。
- **CompositeShellSection / CompositeSolidSection**：`layup` 为 SectionLayer 序列；symmetric 让分析对称化铺层。
- **SectionLayer**：`SectionLayer(thickness, material, orientAngle=Float 或用户子程序名, numIntPts, ...)`。
- **RebarLayers / LayerProperties**：`sections()[name].RebarLayers(rebarSpacing=CONSTANT/ANGULAR/LIFT_EQUATION, layerTable)`；LayerProperties 必需 barArea、orientationAngle（Float 角度或取向名）、layerName、material；barSpacing 仅父对象 rebarSpacing="CONSTANT" 时有效。

## 命令与 API
Path 均为 `sectionApi.<Type>`（RebarLayers/TransverseShearBeam 挂在 `sections()[name]` 下）。典型签名：

| 类型 | 必需参数（除 name） | 关键可选参数/默认 |
| --- | --- | --- |
| AcousticInfiniteSection | material | thickness=1.0（>0）；order=10（0–10，九阶多项式数） |
| AcousticInterfaceSection | 无 | thickness=1.0 |
| BeamSection | integration（BEFORE_ANALYSIS/DURING_ANALYSIS）、profile | poissonRatio=0.0；density/referenceTemperature="NONE"；temperatureVar=LINEAR/INTERPOLATED；alphaDamping/betaDamping/compositeDamping；useFluidInertia；material/table/outputPts/centroid/shearCenter |
| CohesiveSection | response（TRACTION_SEPARATION/CONTINUUM/GASKET）、material | initialThicknessType=SOLVER_DEFAULT/GEOMETRY/SPECIFY；initialThickness=1.0（仅 SPECIFY 有效）；outOfPlaneThickness="NONE" |
| EulerianSection | data（材料实例名→材料名的 String 仓库，内部按实例名排序） | 无 |
| GasketSection | material | crossSection=1.0；initialGap=0.0；initialThickness="DEFAULT"；initialVoid；stabilizationStiffness |
| GeneralStiffnessSection | stiffnessMatrix（21 项，顺序 D11,D12,D22,D13,D23,D33,…,D66） | referenceTemperature="NONE"；applyThermalStress；thermalStresses |
| HomogeneousShellSection | thickness、material | numIntPts=5（SIMPSON）/7（GAUSS）；preIntegrate；integrationRule |
| HomogeneousSolidSection | material | thickness=1.0（>0） |
| MembraneSection | material | thickness=1.0；thicknessType；poissonDefinition |
| MPCSection | mpcType（BEAM_MPC/ELBOW_MPC/PIN_MPC/LINK_MPC/TIE_MPC/USER_DEFINED） | userMode=DOF_MODE/NODE_MODE、userType（仅 USER_DEFINED） |
| PEGSection | material | thickness=1.0；wedgeAngle1/2=0.0 |
| SurfaceSection | 无 | useDensity=false、density=0.0 |
| TransverseShearBeam | scfDefinition（ANALYSIS_DEFAULT/COMPUTED/VALUE） | k23/k13="NONE"；slendernessCompensation="COMPUTED" 或 Double（默认 0.25） |

## 代码示例
```cpp
// 均质壳截面 + 指派
odb_HomogeneousShellSection& sh = sectionApi.HomogeneousShellSection(
        "Shell-5mm", 5.0, "Steel", 5, "UNIFORM");
// 连接器截面：基本平移+转动组合
odb_ConnectorSection& cs = sectionApi.ConnectorSection(
        "Hinge-1", "NONE", "REVOLUTE", "NONE");
// 复合壳铺层
odb_SectionLayer& ply = SectionLayer(0.125, "Carbon", 45.0);
odb_CompositeShellSection& comp = sectionApi.CompositeShellSection(
        "Comp-1", {ply}, false, "");
```
- **说明**：演示三种常用截面构造；ConnectorSection 用 assembledType="NONE" + 基本转动型的合法组合。

## 常见误区
- **ConnectorSection 同时给组合型与基本型**：assembledType 非 "NONE" 时禁止再给 rotationalType/translationalType。
- **GeneralStiffnessSection 矩阵项数不对**：必须恰好 21 项（对称 6×6 上三角展开）。
- **numIntPts 乱设**：SIMPSON 用 5、GAUSS 用 7 才等于分析默认。
- **thicknessType 非 UNIFORM 时仍依赖 thickness**：thickness 仅 UNIFORM 生效，其余靠场定义。
- **LayerProperties 的 barSpacing 脱离父设置**：仅当 RebarLayers 的 rebarSpacing="CONSTANT" 时有效。

## 要点速记
1. Section 是抽象基类——总是构造具体截面类型。
2. 连接器连接类型二选一：组合型或基本平移+转动型。
3. 广义刚度截面记住 21 项与顺序 D11…D66。
4. 壳厚度分布五选一；非 UNIFORM 时用 thicknessField/nodalThicknessField。
5. 钢筋层参数的有效性取决于父对象 rebarSpacing 取值。

## 关联
- **ch086（Property and Section 2/2）**：TransverseShearShell、TrussSection。
- **ch075（Beam Section profile commands）**：BeamSection 的 profile 参数指向 profile 对象。
- **ch076（Connector commands）**：ConnectorSection 的 behaviorOptions。
- **外部概念**：Abaqus *SHELL SECTION、*SOLID SECTION、*CONNECTOR SECTION 关键字。
