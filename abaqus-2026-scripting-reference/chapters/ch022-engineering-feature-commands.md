# Chapter 022: Python commands / Engineering Feature commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：EngineeringFeature / AssembledFastener / ContourIntegral / Crack / DebondVCCT / DiscreteFastener / Fastener / HeatCapacitance / Inertia / NonstructuralMass / PointFastener / PointMassInertia / SpringDashpot / SpringDashpotToGround / TwoPointSpringDashpot / XFEMCrack / Imperfection / FileImperfection / InputImperfection / DataImperfection

## 核心要点
本章覆盖 engineeringFeatures 仓库下的全部工程特征对象：紧固件（点/离散/装配）、裂纹（ContourIntegral、DebondVCCT、XFEMCrack）、惯性类（热容、非结构质量、点质量）、弹簧阻尼器、几何缺陷。访问路径统一为 `mdb.models[name].parts[name].engineeringFeatures` 或 `mdb.models[name].rootAssembly.engineeringFeatures`；多数构造器虽两处可见但仅装配下有效。

## 关键概念
- **EngineeringFeature**：容器对象，无构造器，持有 fasteners/cracks/inertias/springDashpots/imperfections 等子仓库。
- **Fastener 抽象基类**：PointFastener、DiscreteFastener、AssembledFastener 的父类，支持 `suppress()`/`resume()`。
- **Crack 抽象基类**：ContourIntegral 等的父类，支持 `suppress()`/`resume()`。
- **Inertia 抽象基类**：HeatCapacitance、NonstructuralMass、PointMassInertia 的父类。
- **SpringDashpot 抽象基类**：SpringDashpotToGround、TwoPointSpringDashpot 的父类。
- **Imperfection 抽象基类**：FileImperfection、InputImperfection、DataImperfection 的父类（仅装配下访问）。

## 命令与 API

### 紧固件
- `AssembledFastener(name, region, templateModel, controlSet, templateSurfaces, assignedSurfaces, propertyPrefix, orientMethod=NORMALS, localCsys=None, scriptName='')`：基于模板模型的装配紧固件；orientMethod 取 NORMALS/CSYS。
- `DiscreteFastener(name, region, influenceRadius, ur1=ON, ur2=ON, ur3=ON, coupling=CONTINUUM, rotatonalCoupling=ROTATIONAL_STRUCTURAL, weightingMethod=UNIFORM, localCsys=None)`：influenceRadius 为 WHOLE_SURFACE 或 Float；coupling 取 CONTINUUM/STRUCTURAL；weightingMethod 取 UNIFORM/LINEAR/QUADRATIC/CUBIC。
- `PointFastener(name, region, physicalRadius, directionVector=None, targetSurfaces=MODEL, ur1/2/3=ON, attachmentMethod=FACETOFACE, influenceRadius=DEFAULT, searchRadius=DEFAULT, maximumLayers=ALL, coupling=CONTINUUM, weightingMethod=UNIFORM, adjustOrientation=ON, localCsys=None)`：attachmentMethod 取 FACETOFACE/EDGETOFACE/FACETOEDGE/EDGETOEDGE。

### 裂纹
- `ContourIntegral(name, crackFront, crackTip, extensionDirectionMethod, symmetric=OFF, listOfRegions=OFF, crackFrontName=name+'Front', crackTipName=name+'Tip', crackNormal=(), qVectors=(), midNodePosition=0.5, collapsedElementAtTip=NONE)`：extensionDirectionMethod 取 CRACK_NORMAL（需 crackNormal）或 Q_VECTORS（需 qVectors）；collapsedElementAtTip 取 NONE/SINGLE_NODE/DUPLICATE_NODES。
- `DebondVCCT(name, initiationStep, surfToSurfInteraction, debondingForceAmplitude=STEP, printToDATFrequency=1)`：debondingForceAmplitude 取 STEP/RAMP；surfToSurfInteraction 为 SurfaceToSurfaceContactStd 名。
- `XFEMCrack(name, crackDomain, allowCrackGrowth=ON, crackLocation=..., singularityCalcRadius=None, interactionProperty=..., autoDetectValue=...)`：allowCrackGrowth=OFF 时必需 crackLocation；elemId/nodeId/hasCrackFront/crackPlaneDist/crackFrontDist 仅供 input 文件读取器使用。

### 惯性
- `HeatCapacitance(name, region, table, temperatureDependency=OFF)`：table 为热容数据行。
- `NonstructuralMass(name, region, units, magnitude, distribution=MASS_PROPORTIONAL)`：units 取 TOTAL_MASS/MASS_PER_VOLUME/MASS_PER_AREA/MASS_PER_LENGTH；distribution 取 MASS_PROPORTIONAL/VOLUME_PROPORTIONAL（仅 TOTAL_MASS）。
- `PointMassInertia(name, region, mass=0.0, mass1=0.0, mass2=0.0, mass3=0.0, i11=0.0, i22=0.0, i33=0.0, i12=0.0, i13=0.0, i23=0.0, localCsys=None, alpha=0.0, composite=0.0)`：各向同性 `mass` 与各向异性 `mass1/2/3` 互斥；alpha/composite 仅 Abaqus/Standard。

### 弹簧阻尼器
- `SpringDashpotToGround(name, region, dof, orientation=None, springBehavior=OFF, dashpotBehavior=OFF, springStiffness=0.0, dashpotCoefficient=0.0)`：springBehavior 与 dashpotBehavior 至少一个为 ON。
- `TwoPointSpringDashpot(name, regionPairs, axis, dof1=0, dof2=0, orientation=None, springBehavior=OFF, dashpotBehavior=OFF, springStiffness=0.0, dashpotCoefficient=0.0)`：axis 取 NODAL_LINE/FIXED_DOF；dof1/dof2/orientation 仅 FIXED_DOF 时有效。

### 缺陷（Imperfection）
- `FileImperfection(name, file, step, linearSuperpositions, region=..., increment=...)`：线性叠加表为 (模态号, 缩放因子)；increment 默认取该 step 最后增量。
- `InputImperfection(name, file, system=R)`：file 为外部 input 文件名；system 取 R/C/S。
- `DataImperfection(name, imperfectionTable, system=R)`：表行为 (节点号, x扰动, y扰动, z扰动)。

## 代码示例
```python
a = mdb.models['Model-1'].rootAssembly
a.engineeringFeatures.PointMassInertia(
    name='Mass-1', region=reg, mass=2.5, i11=0.01, i22=0.01, i33=0.02)
a.engineeringFeatures.SpringDashpotToGround(
    name='Spr-1', region=reg2, dof=3,
    springBehavior=ON, springStiffness=1.0e4)
a.engineeringFeatures.XFEMCrack(
    name='Crack-1', crackDomain=domain, allowCrackGrowth=ON)
```
- **说明**：演示在装配 engineeringFeatures 仓库下创建点质量、接地弹簧与 XFEM 裂纹。

## 常见误区
- **在 part 层创建紧固件/裂纹**：构造器虽在 parts 下可见，但 PointFastener/DiscreteFastener/AssembledFastener/ContourIntegral/DebondVCCT/XFEMCrack 仅装配下受支持。
- **springBehavior/dashpotBehavior 全 OFF**：两者必须至少一个 ON，否则定义无效。
- **mass 与 mass1/2/3 混用**：PointMassInertia 各向同性与各向异性质量互斥。
- **CRACK_NORMAL 忘给 crackNormal**：extensionDirectionMethod=CRACK_NORMAL 时必须提供 crackNormal，Q_VECTORS 时必须提供 qVectors。

## 要点速记
1. 工程特征统一走 `engineeringFeatures` 仓库，紧固件/裂纹仅装配层有效。
2. 抽象基类（Fastener/Crack/Inertia/SpringDashpot/Imperfection）都支持 suppress/resume。
3. 弹簧阻尼器至少启用一种行为（spring 或 dashpot）。
4. XFEMCrack 不扩展时必须给 crackLocation。
5. 缺陷三种来源：结果文件（File）、外部 input（Input）、直接数据表（Data）。

## 关联
- **ch020**：EngineeringFeatureDisplayOptions 控制符号显示。
- **ch031**：SurfaceToSurfaceContactStd（DebondVCCT 引用）。
- **ch015**：Constraint 命令（coupling 相关概念）。
- **外部概念**：VCCT 脱粘、XFEM 裂纹扩展、线性叠加缺陷（屈曲后分析）。
