# Chapter 029: Python commands / Interaction commands（2/4）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：ContactTangentialBehavior / CyclicSymmetry(+State) / ElasticFoundation(+State) / ExpContactControl / ExpInitialization / FilmCondition(+Prop/State) / FluidCavity(+Property/State) / FluidExchangeActivation(+State) / FluidExchange(+Property/State) / FluidInflatorActivation(+State) / FluidInflator(+Property/State) / FractureCriterion / GapDiffusivity

## 核心要点
本章是 Interaction 命令第二块：接触切向（摩擦）行为、循环对称、弹性地基、Explicit 接触控制/初始化、膜换热、流体腔（FluidCavity/Exchange/Inflator 三族）、断裂准则与间隙扩散。建摩擦、热边界与气囊类模型时查本章。

## 关键概念
- **TangentialBehavior**：接触摩擦，挂在 `interactionProperties[name]` 下。
- **CyclicSymmetry**：主/次表面 + 对称轴定义的循环对称相互作用。
- **ElasticFoundation**：单位面积（梁为单位长度）地基刚度，必须建于 'Initial' 步。
- **FluidCavity 三族**：FluidCavity（腔体）、FluidExchange（腔间/对环境交换）、FluidInflator（充气器），各自配 Property 与 Activation。
- **FractureCriterion**：VCCT / ENHANCED VCCT 断裂准则。

## 命令与 API

### ContactTangentialBehavior
`mdb.models[name].interactionProperties[name].TangentialBehavior(formulation=FRICTIONLESS, directionality=ISOTROPIC, slipRateDependency=OFF, pressureDependency=OFF, temperatureDependency=OFF, dependencies=0, exponentialDecayDefinition=COEFFICIENTS, table=..., shearStressLimit=None, maximumElasticSlip=FRACTION, fraction=0.0, absoluteDistance=0.0, elasticSlipStiffness=None, nStateDependentVars=0, useProperties=OFF)`
- formulation：FRICTIONLESS / PENALTY / EXPONENTIAL_DECAY / ROUGH / LAGRANGE / USER_DEFINED。
- 表数据：PENALTY/LAGRANGE → (μ1, [μ2 各向异性], [滑移率], [压力], [温度], [场变量…])；EXPONENTIAL_DECAY+COEFFICIENTS → (静μ, 动μ, 衰减系数)；+TEST_DATA → (μ, 滑移率)；USER_DEFINED → (摩擦属性)。
- maximumElasticSlip：FRACTION（配 fraction）/ ABSOLUTE_DISTANCE（配 absoluteDistance）。

### CyclicSymmetry
`mdb.models[name].CyclicSymmetry(name, createStepName, main, secondary, repetitiveSectors, axisPoint1, axisPoint2)`
- main/secondary：主/次表面 Region；repetitiveSectors：扇区总数；axisPoint1/2：对称轴两点（各含恰好一个点；2D 只用 axisPoint1）。

### ElasticFoundation
`mdb.models[name].ElasticFoundation(name, createStepName, surface, stiffness)`
- createStepName 必须为 'Initial'；stiffness 为单位面积刚度（梁为单位长度）。State 对象含 stiffness + stiffnessState（UNSET/SET/UNCHANGED/FREED）。

### ExpContactControl / ExpInitialization
`mdb.models[name].ExpContactControl(name, globTrkChoice=DEFAULT, globTrkInc=..., fastLocalTrk=ON, scalePenalty=1.0, warpCheckPeriod=20, warpCutoff=20.0)`
- globTrkChoice：DEFAULT/SPECIFY（SPECIFY 时 globTrkInc 生效，面-面默认 100、自接触默认 4）；scalePenalty 缩放罚刚度；warpCheckPeriod/warpCutoff 控制高翘曲面检查。
- ExpInitialization：Explicit 接触初始化，仓库 `mdb.models[name]`。

### FilmCondition 族
- `FilmConditionProp(name, temperatureDependency=OFF, dependencies=0, property=...)`：表行为 (膜系数 h, [温度], [场变量…])。
- `FilmCondition(name, createStepName, region, definition, interactionProperty='', sinkTemperature=0.0, sinkAmplitude='', filmCoeff=0.0, filmCoeffAmplitude='', field='', sinkFieldName='', sinkDistributionType=UNIFORM, dynamicSurfaceActivation=...)`
- definition：EMBEDDED_COEFF / PROPERTY_REF / USER_SUB / FIELD；sinkDistributionType：UNIFORM / ANALYTICAL_FIELD / DISCRETE_FIELD（后两者需 sinkFieldName）。
- FilmConditionState：各成员的传播状态（UNSET/SET/UNCHANGED/FREED）+ status。

### FluidCavity 族
- `FluidCavityProperty(name, definition=HYDRAULIC, fluidDensity=None, molecularWeight=None, useExpansion=OFF, expansionTempDep=OFF, expansionDependencies=0, referenceTemperature=0.0, expansionTable=..., useBulkModulus=OFF, bulkModulusTempDep=OFF, bulkModulusDependencies=0, bulkModulusTable=..., useCapacity=OFF, capacityType=POLYNOMIAL, capacityTempDep=OFF, capacityDependencies=0, capacityTable=...)`
  - HYDRAULIC 必须给 fluidDensity；PNEUMATIC 必须给 molecularWeight。capacityType 取 POLYNOMIAL（5 个系数一行）/ TABULAR。
- `FluidCavity(name, createStepName, cavityPoint, cavitySurface, interactionProperty, ambientPressure=0.0, thickness=1.0, useAdiabatic=OFF, checkNormals=ON)`：cavityPoint 为腔体参考点；useAdiabatic 仅 pneumatic。
- `FluidExchange(name, createStepName, firstCavity, interactionProperty, definition=TO_ENVIRONMENT, secondCavity=..., exchangeArea=1.0)`：definition 取 TO_ENVIRONMENT/BETWEEN_CAVITIES（后者需 secondCavity）。
- `FluidExchangeActivation(name, ...)` / `FluidInflatorActivation(name, ...)`：交换/充气器的激活控制。
- `FluidInflatorProperty(name, definition, effectiveArea=...)`：definition 取 DUAL PRESSURE / PRESSURE AND MASS / TANK TEST / TEMPERATURE AND MASS；effectiveArea 仅前两者。
- `FluidInflator(name, createStepName, ...)`：充气器相互作用，引用 FluidInflatorProperty。

### FractureCriterion
`mdb.models[name].interactionProperties[name].FractureCriterion(initTable, type=VCCT, mixedModeBehavior=BK, temperatureDependency=OFF, dependencies=0, tolerance=0.2, specifyUnstableCrackProp=OFF, unstableTolerance=DEFAULT)`
- type：VCCT / ENHANCED VCCT；mixedModeBehavior：BK / POWER / REEDER。
- initTable：VCCT+BK/REEDER → (G_Ic, G_IIc, G_IIIc, η, [温度], [场变量…])；VCCT+POWER → 三个指数；ENHANCED VCCT → 起裂与扩展各三个临界能量释放率再加指数。

### GapDiffusivity
`interactionProperties[name].Diffusivity(...)`：间隙扩散率（浓度沿间隙梯度驱动），表数据定义扩散系数。

## 代码示例
```python
m = mdb.models['Model-1']
ip = m.interactionProperties['IntProp-1']
# 罚摩擦，各向同性 μ=0.3
ip.TangentialBehavior(formulation=PENALTY, table=((0.3,),))
# 弹性地基
m.ElasticFoundation(name='EF-1', createStepName='Initial',
                    surface=surf, stiffness=2.0e4)
# 流体腔（液压）
m.FluidCavityProperty(name='FCProp', definition=HYDRAULIC,
                      fluidDensity=1000.0)
m.FluidCavity(name='FC-1', createStepName='Step-1',
              cavityPoint=rp, cavitySurface=cavSurf,
              interactionProperty='FCProp')
```
- **说明**：演示摩擦属性、弹性地基与液压腔的创建顺序：先属性后相互作用。

## 常见误区
- **ElasticFoundation 建在非 Initial 步**：必须 createStepName='Initial'。
- **FluidCavityProperty 缺关键参数**：HYDRAULIC 忘给 fluidDensity、PNEUMATIC 忘给 molecularWeight 都会定义不完整。
- **BETWEEN_CAVITIES 忘给 secondCavity**：双腔交换必须提供第二个 FluidCavity 名。
- **TangentialBehavior 表列数与依赖开关不符**：启用 slipRate/pressure/temperature 依赖后表列必须相应增加。

## 要点速记
1. 摩擦走 `interactionProperties[name].TangentialBehavior`，默认 FRICTIONLESS。
2. 弹性地基只在 Initial 步创建。
3. 流体腔三件套：Property → Cavity/Exchange/Inflator → Activation。
4. 膜换热 definition 决定用内嵌系数、属性引用、用户子程序还是场。
5. FractureCriterion 的表结构随 type 与 mixedModeBehavior 变化，核对列数。

## 关联
- **ch028**：Interaction 基类、接触属性容器。
- **ch030/ch031**：SurfaceToSurface 接触与其余 assignment。
- **ch004**：Amplitude（sinkAmplitude、filmCoeffAmplitude 引用）。
- **ch024**：AnalyticalField（field/sinkFieldName 引用）。
- **外部概念**：VCCT 断裂、气囊充气模型、循环对称分析。
