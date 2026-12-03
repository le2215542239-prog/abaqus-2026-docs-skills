# Chapter 031: Python commands / Interaction commands（4/4）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：slidingTransitionAssignments / SmoothingAssignment / StabilizationAssignment / StdContactControl / StdInitialization / StdStabilization / StdXplCosimulation(+State) / SurfaceBeamSmoothingAssignment / SurfaceCrushTriggerAssignment / SurfaceFeatureAssignment / SurfaceFrictionAssignment / SurfaceOffsetAssignment / SurfaceThicknessAssignment / SurfaceToSurfaceContactExp / SurfaceToSurfaceContactStd / SurfaceToSurfaceExpState / SurfaceToSurfaceStdState / SurfaceVertexCriteriaAssignment / ThermalConductance / WearProperty / WearSurfacePropertyAssignment / XFEMCrackGrowth(+State)

## 核心要点
本章是 Interaction 命令的最后一块：面-面接触对（Std/Exp）、Standard 接触控制/初始化/稳定化、Std-Xpl 协同仿真、表面属性 Assignment 族、热传导、磨损属性与 XFEM 裂纹扩展。精细控制接触对行为时查本章。

## 关键概念
- **SurfaceToSurfaceContactStd / Exp**：显式的主/次表面接触对（区别于 ch028 的通用接触域）。
- **StdContactControl / StdInitialization / StdStabilization**：Standard 接触求解控制、初始过盈调整、粘性稳定化。
- **StdXplCosimulation**：Standard-Explicit 协同仿真区域。
- **Surface\*Assignment**：按表面覆盖厚度/偏移/特征角/摩擦/平滑等，统一 `changeValuesInStep(stepName, index, value)`。
- **WearProperty**：Archard 磨损属性；XFEMCrackGrowth：接触面裂纹扩展相互作用。

## 命令与 API

### SurfaceToSurfaceContactExp
`mdb.models[name].SurfaceToSurfaceContactExp(name, createStepName, main, secondary, sliding, interactionProperty, mechanicalConstraint=KINEMATIC, weightingFactorType=DEFAULT, weightingFactor=0.0, contactControls='')`
- sliding：FINITE / SMALL；mechanicalConstraint：KINEMATIC / PENALTY；weightingFactorType：DEFAULT / SPECIFIED（配 weightingFactor）。

### SurfaceToSurfaceContactStd
`mdb.models[name].SurfaceToSurfaceContactStd(name, createStepName, main, secondary, sliding, interactionProperty, interferenceType=NONE, overclosure=0.0, interferenceDirectionType=COMPUTED, direction=..., amplitude=..., smooth=0.2, hcrit=0.0, extensionZone=0.1, adjustMethod=NONE, adjustTolerance=0.0, adjustSet=..., enforcement=SURFACE_TO_SURFACE, thickness=ON, contactControls='', tied=OFF, initialClearance=OMIT, halfThreadAngle=None, pitch=...)`
- interferenceType：NONE / SHRINK_FIT / UNIFORM（UNIFORM 配 overclosure）。
- interferenceDirectionType：COMPUTED / DIRECTION_COSINE（后者需 direction 三元组）。
- adjustMethod：NONE / OVERCLOSED / TOLERANCE / SET（SET 配 adjustSet）。
- enforcement：NODE_TO_SURFACE / SURFACE_TO_SURFACE；smooth 0.0–0.5 仅 NODE_TO_SURFACE；extensionZone 0.0–0.2。
- initialClearance：OMIT / COMPUTED；tied=ON 全程绑定。

### StdContactControl
`mdb.models[name].StdContactControl(name, stiffnessScaleFactor=1.0, penetrationTolChoice=RELATIVE, relativePenetrationTolerance=1e-3, absolutePenetrationTolerance=None, frictionOnset=IMMEDIATE, automaticTolerances=OFF, maxchp=0, perrmx=0.0, uerrmx=0.0, stabilizeChoice=NONE, dampFactor=1.0, dampCoef=0.0, tangFraction=1.0, eosFraction=0.0, zeroDampingChoice=COMPUTE, zeroDamping=None, enforceWithLagrangeMultipliers=DEFAULT)`
- penetrationTolChoice：RELATIVE / ABSOLUTE（两种容差互斥）；frictionOnset：IMMEDIATE / DELAYED。
- maxchp 必须与 perrmx 或 uerrmx 同用；automaticTolerances 与 maxchp/perrmx/uerrmx 互斥。
- stabilizeChoice：NONE / AUTOMATIC（配 dampFactor）/ COEFFICIENT（配 dampCoef）；zeroDampingChoice：COMPUTE / SPECIFY。

### StdInitialization / StdStabilization
- `StdInitialization(name, overclosureType=ADJUST, interferenceDistance=None, clearanceDistance=None, openingTolerance=None, overclosureTolerance=None)`：overclosureType 取 ADJUST/INTERFERENCE/CLEARANCE；CLEARANCE 时必须给 clearanceDistance。
- `StdStabilization(name, zeroDistance=None, ...)`：稳定化归零间隙等。

### StdXplCosimulation
`mdb.models[name].StdXplCosimulation(name, createStepName, region, incrementation=ALLOW_SUBCYCLING, stepSize=0.0, stepSizeDefinition=DEFAULT)`
- incrementation：ALLOW_SUBCYCLING / LOCKSTEP；stepSizeDefinition：DEFAULT / SPECIFIED（配 stepSize）。

### 表面 Assignment 族（value 元组内容）
| Assignment | value 元组 |
|---|---|
| slidingTransitionAssignments | (ELEMENT_ORDER_SMOOTHING / LINEAR_SMOOTHING / QUADRATIC_SMOOTHING,) |
| SmoothingAssignment | (NONE / REVOLUTION / SPHERICAL / TOROIDAL,) |
| StabilizationAssignment | 接触稳定化名 |
| SurfaceBeamSmoothingAssignment | (Float 平滑值,) |
| SurfaceCrushTriggerAssignment | (TRIGGER/NO_TRIGGER/NO_CRUSH, crush应力, 起始角, 延续角) |
| SurfaceFeatureAssignment | (主特征角或 PERIMETER/ALL/PICKED/NONE, 次特征角, ORIGINAL/CURRENT)；useDynFeatEdge=ON 控制 Explicit 动态特征边 |
| SurfaceFrictionAssignment | (Float 摩擦系数,) |
| SurfaceOffsetAssignment | (偏移分数,) |
| SurfaceThicknessAssignment | (Float 或 ORIGINAL/THINNING, 比例因子)；THINNING 仅 Explicit |
| SurfaceVertexCriteriaAssignment | (Float 或 ALL_VERTICES/NO_VERTICES,) |
| WearSurfacePropertyAssignment | 磨损属性名（String） |

### ThermalConductance
`interactionProperties[name].ThermalConductance(definition=TABULAR, clearanceDependency=ON, pressureDependency=OFF, temperatureDependencyC=OFF, massFlowRateDependencyC=OFF, dependenciesC=0, clearanceDepTable=..., temperatureDependencyP=OFF, ...)`
- definition：TABULAR / USER_DEFINED；按间隙或压力两套依赖表。

### WearProperty
`mdb.models[name].WearProperty(name, fricCoefDependency=OFF, unitlessWearCoefDependency=OFF, referenceStress=..., surfaceWearDistanceDependency=OFF, temperatureDependency=OFF, contactPressureDependency=OFF, dependencies=0)`
- Archard 磨损；unitlessWearCoefDependency=ON 时必须给 referenceStress。

### XFEMCrackGrowth
`mdb.models[name].XFEMCrackGrowth(name, createStepName, ...)`：接触面 XFEM 裂纹扩展相互作用；State 仅含 status。

## 代码示例
```python
m = mdb.models['Model-1']
# Standard 面-面接触：小滑移 + 调整
m.SurfaceToSurfaceContactStd(
    name='SS-1', createStepName='Step-1',
    main=mainSurf, secondary=secSurf, sliding=SMALL,
    interactionProperty='IntProp-1',
    adjustMethod=TOLERANCE, adjustTolerance=0.01)
# 接触控制：增广拉格朗日穿透容差
m.StdContactControl(name='CC-1',
                    penetrationTolChoice=RELATIVE,
                    relativePenetrationTolerance=5.0e-4)
# 特征角 assignment 修改
m.contacts['...']  # assignment 经 changeValuesInStep 修改
```
- **说明**：演示接触对创建、接触控制与容差设定；Assignment 对象在接触域创建后按步修改。

## 常见误区
- **maxchp 单用**：必须与 perrmx 或 uerrmx 配合；且不能与 automaticTolerances 同用。
- **两种穿透容差同给**：relativePenetrationTolerance 与 absolutePenetrationTolerance 互斥。
- **THINNING 用于 Standard**：SurfaceThicknessAssignment 的 THINNING 仅 Abaqus/Explicit。
- **StdInitialization CLEARANCE 忘给 clearanceDistance**：该类型下为必需。

## 要点速记
1. 接触对三要素：main、secondary、sliding（FINITE/SMALL）。
2. Standard 接触求解问题先查 StdContactControl/Initialization/Stabilization。
3. Assignment 全部走 changeValuesInStep(stepName, index, value)。
4. tied=ON 等价于把接触面绑定（同 Tie 约束效果）。
5. 磨损模型用 WearProperty + WearSurfacePropertyAssignment。
6. StdXplCosimulation 的 region 同时承担数据导入与导出。

## 关联
- **ch028–ch030**：Interaction 前三块（通用接触、属性、assignment 宿主）。
- **ch022**：XFEMCrack（裂纹域定义，与 XFEMCrackGrowth 配合）。
- **ch015**：Tie 约束（与 tied=ON 对比）。
- **外部概念**：小滑移 vs 有限滑移、增广拉格朗日、Archard 磨损。
