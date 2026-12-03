# Chapter 061: Python commands / Section commands（1/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Section、AcousticInfiniteSection、AcousticInterfaceSection、BeamSection、CohesiveSection、CompositeShellSection、CompositeSolidSection、ConnectorSection、EulerianSection、GasketSection、GeneralStiffnessSection、GeometryShellSection、HomogeneousShellSection、HomogeneousSolidSection、LayerProperties、MembraneSection、MPCSection、PEGSection、RebarLayers、SectionLayer、ShellSection、SolidSection、SurfaceSection、TransverseShearBeam、TransverseShearShell object

## 核心要点
本章覆盖几乎所有截面（section）对象的创建方法：均质壳/实体、膜、梁、复材壳/实体、连接单元、声学无限元/界面、垫片、粘聚、Eulerian、MPC、PEG、表面截面，以及辅助对象 SectionLayer、LayerProperties/RebarLayers、TransverseShear*。创建路径多为 `mdb.models[name].XxxSection(...)`（多数也可在 `session.odbs[name]` 下创建 ODB 侧副本）。

## 关键概念
- **Section 基类**：无显式构造；`mdb.models[name].sectionsFromOdb(fileName)` 可从 ODB 读入生成 Section 列表；访问 `mdb.models[name].sections[name]`。
- **ShellSection/SolidSection**：抽象基类，无构造器、无方法；ShellSection 有 `transverseShear`（TransverseShearShell）成员。
- **poissonDefinition/poisson**：壳/膜类截面的有效泊松比开关；DEFAULT 时 Standard 取 0.5、Explicit 取自材料；VALUE 时用 poisson（−1.0 ≤ poisson ≤ 0.5）。
- **thicknessType**：UNIFORM / ANALYTICAL_FIELD / DISCRETE_FIELD（壳另有 NODAL_ANALYTICAL_FIELD / NODAL_DISCRETE_FIELD），配 thicknessField/nodalThicknessField。
- **preIntegrate**：壳截面属性由用户预先给定（ON）还是分析中积分（OFF，默认）；ON 时可配 idealization。

## 命令与 API
- `HomogeneousShellSection(name, material, thickness=0.0, numIntPts=5, thicknessType=UNIFORM, preIntegrate=OFF, poissonDefinition=DEFAULT, poisson=0.5, integrationRule=SIMPSON, temperature=GRADIENT, idealization=NO_IDEALIZATION, nTemp=None, thicknessModulus=None, useDensity=OFF, density=0.0, thicknessField='', nodalThicknessField='')`；thickness 仅 thicknessType=UNIFORM 有效；默认积分点数 SIMPSON→5、GAUSS→7；也可建在 `parts[name].compositeLayups[i]` 下。`GeometryShellSection` 为 `compositeLayups[name].Section(...)` 的同类（无 name/material/thickness/numIntPts）。
- `HomogeneousSolidSection(name, material, thickness=1.0)`：thickness 为 None 或 >0；异常 InvalidNameError、RangeError。
- `CompositeShellSection(name, layup, symmetric=OFF, thicknessType=UNIFORM, preIntegrate=OFF, poissonDefinition=DEFAULT, poisson=0.5, integrationRule=SIMPSON, temperature=GRADIENT, idealization=NO_IDEALIZATION, nTemp=None, thicknessModulus=None, useDensity=OFF, density=0.0, layupName='', thicknessField='', nodalThicknessField='')`：`layup` 为 SectionLayerArray。`CompositeSolidSection(name, layup, symmetric=OFF, layupName='')`。
- `section.SectionLayer(thickness, material, orientAngle=0.0, numIntPts=3, axis=AXIS_3, angle=0.0, additionalRotationType=ROTATION_NONE, plyName='', orientation=None, additionalRotationField='')`：orientAngle 为 Float（角度）或 String（用户子程序方向名）；numIntPts 仅父 CompositeShellSection preIntegrate=ON 有效。
- `BeamSection(name, integration, profile, poissonRatio=0.0, thermalExpansion=OFF, temperatureDependency=OFF, dependencies=0, density=None, referenceTemperature=None, temperatureVar=LINEAR, alphaDamping=0.0, betaDamping=0.0, compositeDamping=0.0, useFluidInertia=OFF, submerged=FULLY, fluidMassDensity=None, crossSectionRadius=None, lateralMassCoef=1.0, axialMassCoef=0.0, massOffsetX=0.0, massOffsetY=0.0, beamShape=CONSTANT, material='', table=(), outputPts=(), centroid=(0,0), shearCenter=(0,0), profileEnd='', beamSectionOffset=(0,0))`：integration 取 BEFORE_ANALYSIS/DURING_ANALYSIS（后者 material 必填）；TAPERED 时 profileEnd 必填且类型须与 profile 相同；useFluidInertia=ON 时 fluidMassDensity 与 crossSectionRadius 必填；table 行为 (E, G, [热膨胀], [温度], [场变量...])。
- `ConnectorSection(name, assembledType=NONE, rotationalType=NONE, translationalType=NONE, integration=UNSPECIFIED, u1-u3ReferenceLength=None, ur1-ur3ReferenceAngle=None, massPerLength=None, contactAngle=None, materialFlowFactor=1.0, regularize=ON, defaultTolerance=ON, regularization=0.03, extrapolation=CONSTANT, behaviorOptions=())`：assembledType（BEAM/BUSHING/CVJOINT/CYLINDRICAL/HINGE/PLANAR/RETRACTOR/SLIPRING/TRANSLATOR/UJOINT/WELD）与 basic 类型（translationalType: AXIAL/CARTESIAN/JOIN/LINK/SLOT/...；rotationalType: REVOLUTE/UNIVERSAL/CARDAN/EULER/ROTATION/...）互斥，三者至少一个非 NONE；SLIPRING 必填 massPerLength；integration 仅 Explicit。
- `CohesiveSection(name, response, material, initialThicknessType=SOLVER_DEFAULT, initialThickness=1.0, outOfPlaneThickness=None)`：response 取 TRACTION_SEPARATION/CONTINUUM/GASKET；initialThicknessType 取 SOLVER_DEFAULT/GEOMETRY/SPECIFY。
- `GasketSection(name, material, crossSection=1.0, initialGap=0.0, initialThickness=DEFAULT, initialVoid=0.0, stabilizationStiffness=DEFAULT)`：DEFAULT 时初厚由节点坐标定、稳定刚度取厚度方向初始压缩刚度的 1e-9 倍。
- `GeneralStiffnessSection(name, stiffnessMatrix, referenceTemperature=None, applyThermalStress=OFF, temperatureDependency=OFF, dependencies=0, poissonDefinition=DEFAULT, poisson=0.5, useDensity=OFF, density=0.0, thermalStresses=(''), scalingData=())`：stiffnessMatrix 按 D11,D12,D22,D13,...,D66 顺序给 21 项；applyThermalStress=ON 时 thermalStresses 给 6 项；scalingData 每行 (Y, alpha, T, F1...Fn)。
- `MembraneSection(name, material, thickness=1.0, thicknessType=UNIFORM, poissonDefinition=DEFAULT, poisson=0.5, thicknessField='')`。
- `SurfaceSection(name, useDensity=OFF, density=0.0)`：无材料，用于表面基（surface-based）定义。
- `EulerianSection(name, data)`：data 为 {材料实例名: 材料名} 字典（内部按实例名排序）。
- `MPCSection(name, mpcType, userMode=DOF_MODE, userType=0)`：mpcType 取 BEAM_MPC/ELBOW_MPC/PIN_MPC/LINK_MPC/TIE_MPC/USER_DEFINED；user* 仅 USER_DEFINED 有效，userMode 取 DOF_MODE/NODE_MODE。
- `AcousticInfiniteSection(name, material, thickness=1.0, order=10)`：order 为无限方向声场多项式阶数 0–10。`AcousticInterfaceSection(name, thickness=1.0)`。
- `PEGSection(name, material, thickness=1.0, wedgeAngle1=0.0, wedgeAngle2=0.0)`：楔形角 x/y 分量。
- `mdb.models[name].sections[name].RebarLayers(rebarSpacing, layerTable)`：rebarSpacing 取 CONSTANT/ANGULAR/LIFT_EQUATION；layerTable 为 LayerPropertiesArray。`section.LayerProperties(barArea, orientationAngle, layerName, material, barSpacing=0.0, layerPosition=0.0, spacingAngle=0.0, extensionRatio=0.0, radius=0.0)`：barSpacing/spacingAngle/(extensionRatio+radius) 分别只在父 rebarSpacing=CONSTANT/ANGULAR/LIFT_EQUATION 时有效。
- `sections[name].TransverseShearShell(k11, k22, k12)`：三个剪切刚度项全必填。`sections[name].TransverseShearBeam(scfDefinition, k23=None, k13=None, slendernessCompensation=0.25)`：scfDefinition 取 ANALYSIS_DEFAULT/COMPUTED/VALUE。

## 代码示例
```python
m = mdb.models['Model-1']
# 均质壳截面
m.HomogeneousShellSection(name='Shell-1', material='Steel', thickness=2.0,
    numIntPts=5, integrationRule=SIMPSON)
# 复材壳截面：先建 SectionLayer 再组成 layup
from section import SectionLayer
sec0 = m.CompositeShellSection(name='Comp-1', layup=[])  # 先占位
lay1 = sec0.SectionLayer(thickness=0.125, material='T300', orientAngle=0.0)
lay2 = sec0.SectionLayer(thickness=0.125, material='T300', orientAngle=90.0)
# 梁截面（分析中积分 + 材料）
m.BeamSection(name='Beam-1', integration=DURING_ANALYSIS,
    profile='PipeProf', material='Steel')
# 连接单元截面
m.ConnectorSection(name='Hinge-1', assembledType=HINGE)
```
- **说明**：演示四类常用截面创建；复材 layup 需先构造 SectionLayerArray（`section.SectionLayer(...)` 逐层创建）。

## 常见误区
- **DURING_ANALYSIS 忘给 material**：BeamSection 在 integration=DURING_ANALYSIS 时 material 必填。
- **ConnectorSection 混用 assembled 与 basic 类型**：assembledType 与 translational/rotationalType 互斥。
- **numIntPts 用在 preIntegrate=OFF 的层上**：SectionLayer.numIntPts 仅父 preIntegrate=ON 有效。
- **GeneralStiffnessSection 给满 36 项**：刚度矩阵按上三角顺序只要 21 项。
- **thicknessField/nodalThicknessField 与 thicknessType 不配套**：字段名参数仅在对应 thicknessType 下生效。

## 要点速记
1. 截面创建在 `mdb.models[name]` 下，引用通过 `mdb.models[name].sections[name]`。
2. 壳截面三件套：thickness、numIntPts、integrationRule；显式分析注意 poisson 默认取自材料。
3. 复材截面用 SectionLayer 数组，symmetric=ON 可自动对称。
4. 从既有 ODB 恢复截面带 `sectionsFromOdb(fileName)`。
5. RebarLayers 挂在 section 上，间距方式决定 LayerProperties 哪些参数有效。
6. 横向剪切刚度：壳给 k11/k22/k12，梁给 k13/k23 + scfDefinition。

## 关联
- **ch062**：Section（2/2）TrussSection。
- **ch059**：SectionAssignment/CompositeLayup（截面的使用端）。
- **ch009**：Beam Section profile commands（BeamSection 的 profile 参数来源）。
- **外部概念**：*SHELL SECTION、*BEAM SECTION、*CONNECTOR SECTION keyword。
