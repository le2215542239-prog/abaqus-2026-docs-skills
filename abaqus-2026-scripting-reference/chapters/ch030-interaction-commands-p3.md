# Chapter 030: Python commands / Interaction commands（3/4）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：GapElectricalConductance / GapHeatGeneration / GeometricProperties / IncidentWave(+Property/State) / InitializationAssignment / InteractionProperty / InteractionState / MainSecondaryAssignment / Model（contactDetection）/ ModelChange / NormalBehavior / PolarityAssignments / PressurePenetration(+State) / Radiation / RadiationToAmbient(+State) / RegionPairs / SelfContactExp(+State) / SelfContactStd(+State) / SlidingFormulationAssignment

## 核心要点
本章是 Interaction 命令第三块：间隙热电行为（电导、生热、扩散相关）、入射波载荷、法向接触行为、压力穿透、辐射类相互作用、自接触，以及接触域的各类 Assignment 对象与 Model.contactDetection 自动探测。

## 关键概念
- **Assignment 对象族**：通用接触域上的逐对修改器，统一接口 `changeValuesInStep(stepName, index, value)`。
- **NormalBehavior**：接触法向压力-过盈关系。
- **IncidentWave**：水下/空气爆炸入射波（UNDEX、AIR_BLAST 等）。
- **ModelChange**：单元/接触对的生死（移除与再激活）。
- **contactDetection**：Model 方法，自动探测接触并批量生成 SurfaceToSurfaceContactStd/Exp 与 Tie。

## 命令与 API

### 间隙属性（interactionProperties 下）
- `ElectricalConductance(definition=TABULAR, Type=SOLID, clearanceDependency=ON, pressureDependency=OFF, temperatureDependencyC=OFF, ionConcentrationDependencyC=OFF, dependenciesC=0, clearanceDepTable=..., temperatureDependencyP=OFF, ionConcentrationDependencyP=OFF, dependenciesP=0, pressureDepTable=...)`：definition 取 TABULAR/USER_DEFINED；Type 取 SOLID/LIQUID；表按间隙或压力依赖分别给出 (电导率, 间隙/压力, [温度], [离子浓度], [场变量…])。
- `HeatGeneration(conversionFraction=1.0, secondaryFraction=0.5, mechanicalInteractionFraction=..., mechanicalInteractionWeightingFactor=..., electricalConductionSolidsFraction=..., electricalConductionSolidsWeightingFactor=..., electricalConductionLiquidsFraction=..., electricalConductionLiquidsWeightingFactor=...)`：摩擦/电流耗散能转热的比例与分配权重。
- `GeometricProperties(contactArea=1.0, padThickness=None, trackingThickness=None, dependentVariables=0, numProperties=0, useUnsymmetricEqunProcedure=..., modelType=...)`：2D 表面出平面厚度/节点表面截面积、界面层厚度、用户相互作用模型参数（MODELTYPE_USER 等）。

### NormalBehavior
`interactionProperties[name].NormalBehavior(contactStiffness=DEFAULT, pressureOverclosure=HARD, allowSeparation=ON, maxStiffness=None, table=..., constraintEnforcementMethod=DEFAULT, overclosureFactor=0.0, overclosureMeasure=0.0, contactStiffnessScaleFactor=1.0, initialStiffnessScaleFactor=1.0, clearanceAtZeroContactPressure=0.0, stiffnessBehavior=...)`
- pressureOverclosure：HARD / EXPONENTIAL / LINEAR / TABULAR / SCALE_FACTOR；表仅 EXPONENTIAL/TABULAR。
- constraintEnforcementMethod：DEFAULT / AUGMENTED_LAGRANGE / PENALTY / DIRECT；contactStiffness 仅 LINEAR 或 HARD+增广/罚时有效。

### IncidentWave 族
- `IncidentWaveProperty(name, definition=PLANAR, propagationModel=ACOUSTIC, soundSpeed=..., fluidDensity=..., specificHeatRatio=None, gravity=None, atmosphericPressure=None, dragCoefficient=None, dragExponent=2.0, waveEffects=ON, chargeDensity=None, chargeMass=None, constantK1/K2/A/B/Kc=None, duration=None, maximumSteps=1500, relativeStepControl=1e-11, absoluteStepControl=1e-11, stepControlExponent=0.2, genDecayA/B/C=0.0, seedNumber=..., massTNT=..., massFactor=1.0, lengthFactor=1.0, timeFactor=1.0, pressureFactor=1.0)`
  - definition：PLANAR / SPHERICAL / DIFFUSE / AIR_BLAST / SURFACE_BLAST。
  - propagationModel（仅 SPHERICAL）：ACOUSTIC / UNDEX_CHARGE / GENERALIZED_DECAY；UNDEX 参数组（chargeMass、K 常数等）与广义衰减参数（genDecayA/B/C）分别对应。
  - AIR_BLAST/SURFACE_BLAST 用 massTNT + 单位换算因子（mass/length/time/pressureFactor）。
- `IncidentWave(name, createStepName, sourcePoint, standoffPoint=..., ...)`：sourcePoint 波源点、standoffPoint 参考点。

### PressurePenetration
`mdb.models[name].PressurePenetration(name, createStepName, contactInteraction, mainPoints, secondaryPoints, penetrationPressure, criticalPressure, amplitude=UNSET, penetrationTime=0.001)`
- contactInteraction 为 SurfaceToSurfaceContactStd 名；penetrationPressure 为流体压力元组（稳态动力可用 Complex）；criticalPressure 为开始穿透的临界接触压力元组。

### 辐射类
- `interactionProperties[name].Radiation(mainEmissivity, secondaryEmissivity, table)`：表为 (有效视角系数, 间隙)。
- `RadiationToAmbient(name, createStepName, region, emissivity, field='', distributionType=UNIFORM, radiationType=AMBIENT, ambientTemperature=0.0, ambientTemperatureAmp=..., dynamicSurfaceActivation=...)`：radiationType 取 AMBIENT/CAVITY；distributionType 取 UNIFORM/ANALYTICAL_FIELD（仅 AMBIENT）。

### 自接触
- `SelfContactExp(name, createStepName, surface, interactionProperty, mechanicalConstraint=KINEMATIC, contactControls=...)`：mechanicalConstraint 取 KINEMATIC/PENALTY。
- `SelfContactStd(name, createStepName, surface, interactionProperty, enforcement=SURFACE_TO_SURFACE, thickness=ON, smooth=0.2, contactControls='')`：enforcement 取 NODE_TO_SURFACE/SURFACE_TO_SURFACE；smooth 范围 0.0–0.5（仅 NODE_TO_SURFACE）；thickness 仅 SURFACE_TO_SURFACE。

### Assignment 对象（统一 `changeValuesInStep(stepName, index, value)`）
| 对象 | value 取值 |
|---|---|
| InitializationAssignment | 接触初始化名（String） |
| MainSecondaryAssignment | MAIN / SECONDARY / BALANCED（BALANCED 仅 Standard） |
| PolarityAssignments | SPOS / SNEG / TWO_SIDED |
| SlidingFormulationAssignment | NONE / SMALL_SLIDING |
| ContactPropertyAssignment（ch028） | 接触属性名（String） |

### RegionPairs.setValuesInStep
`setValuesInStep(stepName, useAllstar=..., addPairs=..., removePairs=...)`：add/removePairs 为 region 对或 SymbolicConstant（GLOBAL/SELF）序列；ContactExp 中第二元素可为 Eulerian 材料面名字符串。

### Model.contactDetection
`mdb.models[name].contactDetection(name='CP-', createStepName='Initial', searchDomain=MODEL, defaultType=CONTACT, interactionProperty=..., separationTolerance=..., extendByAngle=20, mergeWithinAngle=20, searchSingleInstances=OFF, nameEachSurfaceFound=ON, createUnionOfMainSurfaces=OFF, createUnionOfSecondarySurfaces=OFF, ...)`
- defaultType：CONTACT / CONTACT_STANDARD / CONTACT_EXPLICIT / TIE；CONTACT 时按模型中是否有 ExplicitDynamicsStep/TempDisplacementDynamicsStep 自动选 Exp 或 Std。

### ModelChange
`mdb.models[name].ModelChange(name, createStepName, isRestart=OFF, regionType=GEOMETRY, region=..., activeInStep=OFF, includeStrain=OFF)`
- regionType：GEOMETRY / SKINS / STRINGERS / ELEMENTS；activeInStep=False 表示移除、True 表示再激活（includeStrain 控制带应变激活）。

## 代码示例
```python
m = mdb.models['Model-1']
# 法向行为：线性压力-过盈
m.interactionProperties['IntProp-1'].NormalBehavior(
    pressureOverclosure=LINEAR, contactStiffness=1.0e5)
# 自动接触探测
m.contactDetection(name='CD-', createStepName='Step-1',
                   defaultType=CONTACT_STANDARD,
                   interactionProperty='IntProp-1')
# 自接触（Explicit）
m.SelfContactExp(name='SC-1', createStepName='Step-1',
                 surface=surf, interactionProperty='IntProp-1',
                 mechanicalConstraint=PENALTY)
```
- **说明**：演示法向行为定义、用 contactDetection 批量建立接触、以及显式自接触的创建。

## 常见误区
- **UNDEX 参数用于其他 definition**：chargeMass/K 常数等仅 SPHERICAL+UNDEX_CHARGE 有效。
- **BALANCED 用于 Explicit**：MainSecondaryAssignment 的 BALANCED 仅 Abaqus/Standard。
- **contactStiffness 给错关系**：只有 LINEAR 或 HARD+AUGMENTED_LAGRANGE/PENALTY 时可指定接触刚度。
- **ModelChange 区域类型混用**：regionType=ELEMENTS 才能直接给单元集合做生死。

## 要点速记
1. 法向行为默认 HARD + DEFAULT 约束执行。
2. 间隙电导表分 clearance 与 pressure 两套依赖。
3. 入射波先建 IncidentWaveProperty 再建 IncidentWave。
4. 自接触 Standard 默认 SURFACE_TO_SURFACE，Explicit 默认 KINEMATIC。
5. contactDetection 是批量建接触对的最快途径。
6. Assignment 对象统一用 changeValuesInStep 按步修改。

## 关联
- **ch028**：ContactExp/ContactStd（assignment 的宿主）。
- **ch029**：TangentialBehavior（与 NormalBehavior 配对）。
- **ch031**：SurfaceToSurface 接触与其余 assignment。
- **外部概念**：压力穿透（密封失效）、UNDEX 爆炸载荷、单元生死。
