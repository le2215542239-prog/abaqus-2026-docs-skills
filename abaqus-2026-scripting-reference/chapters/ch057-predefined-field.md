# Chapter 057: Python commands / Predefined field commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：PredefinedField object、Field/FieldState、FluidCavityPressure、FluidElectricPotential、IMAField、IMARegion、InitialState、IonConcentration、KinematicHardening、MaterialAssignment、PredefinedFieldState、SolidElectricPotential、Stress、Temperature/TemperatureState、Velocity

## 核心要点
本章覆盖预定义场（predefined field，即初始条件类）对象的创建方法与状态对象：Field（*INITIAL CONDITIONS, TYPE=FIELD）、Temperature、Velocity、Stress、InitialState、KinematicHardening、Eulerian 材料体积分数（MaterialAssignment/IMAField/IMARegion）以及流体腔/电位/离子浓度等特殊场。所有创建方法都挂在 `mdb.models[name]` 下。

## 关键概念
- **PredefinedField**：基类，提供 `move(fromStepName, toStepName)`（把某步的场状态移到另一步，异常 TextError）等公共行为；典型方法还有 suppress/resume/delete（继承体系）。
- **PredefinedFieldState.status**：传播状态，取值 NOT_YET_ACTIVE、CREATED、PROPAGATED、MODIFIED、DEACTIVATED、DEACTIVATED_TO_INITIAL、NO_LONGER_ACTIVE、RESET_TO_INITIAL、TO_BE_COMPUTED、PROPAGATED_FROM_COMPUTED、BUILT_INTO_BASE_STATE、TYPE_NOT_APPLICABLE、INSTANCE_NOT_APPLICABLE；不同场类型只用其中子集。
- **distributionType**：场空间分布方式，常见取值 UNIFORM、USER_DEFINED、FROM_FILE、FIELD、FROM_FILE_AND_USER_DEFINED、DISCRETE_FIELD；个别场为 MAGNITUDE/ANALYTICAL_FIELD（KinematicHardening）或 MAGNITUDE/FIELD_ANALYTICAL（Velocity）。
- **crossSectionDistribution**：截面分布：CONSTANT_THROUGH_THICKNESS（默认）、GRADIENTS_THROUGH_SHELL_CS、GRADIENTS_THROUGH_BEAM_CS、POINTS_THROUGH_SECTION；决定 magnitudes 序列的形状。
- **State 对象命名约定**：每个成员对应一个 `xxxState`（UNSET/SET/UNCHANGED）传播状态成员，如 `fileNameState`、`magnitudesState`、`amplitudeState`。
- **IMA（Initial Material Assignment）**：Eulerian 分析中按体积分数分配材料实例。

## 命令与 API
- `mdb.models[name].Field(name, createStepName, region, outputVariable=None, fieldVariableNum=None, distributionType=UNIFORM, crossSectionDistribution=CONSTANT_THROUGH_THICKNESS, field='', amplitude=UNSET, fileName='', beginStep=None, beginIncrement=None, endStep=None, endIncrement=None, interpolate=OFF, magnitudes=None)` → Field 对象。`outputVariable` 在 FROM_FILE* 时必填；begin/endStep 可用 FIRST_STEP/LAST_STEP，begin/endIncrement 可用 STEP_START/STEP_END；interpolate 取 OFF/ON/MIDSIDE_ONLY。
- `FieldState` 成员：outputVariable、fileName(+State)、beginStep/beginIncrement/endStep/endIncrement(+State)、amplitude(+State)、magnitudes(+magnitudesState)、status。
- `mdb.models[name].Temperature(name, createStepName, region, distributionType=UNIFORM, crossSectionDistribution=..., field='', amplitude=UNSET, fileName='', beginStep=None, beginIncrement=None, endStep=None, endIncrement=None, interpolate=OFF, magnitudes=None, absoluteExteriorTolerance=0.0, exteriorTolerance=0.0)`；两个 tolerance 不能与 midside 同用。`TemperatureState` 另含 `midside`/`midsideState`。
- `mdb.models[name].Velocity(name, region, velocity1, velocity2, velocity3, omega, axisBegin, axisEnd, field='', distributionType=MAGNITUDE)`：region、三个平动速度分量、角速度 omega 及转轴两端点均为必填。
- `mdb.models[name].Stress(name, region, distributionType=UNIFORM, sigma11=None, sigma22=None, sigma33=None, sigma12=None, sigma13=None, sigma23=None)`：distributionType 仅 UNIFORM/FROM_FILE；FROM_FILE 时忽略 region。
- `mdb.models[name].InitialState(name, instances, fileName, endStep=LAST_STEP, endIncrement=STEP_END, updateReferenceConfiguration=OFF)`：fileName 为生成初始状态数据的 job 名。
- `mdb.models[name].KinematicHardening(name, region, numBackStress=1, equivPlasticStrain=(), backStress=(), sectPtNum=(), definition=KINEMATIC_HARDENING, rebarLayerNames=(), distributionType=MAGNITUDE)`：definition 取 KINEMATIC_HARDENING/CRUSHABLE_FOAM/REBAR/SECTION_PTS/USER_DEFINED；sectPtNum 仅 SECTION_PTS、rebarLayerNames 仅 REBAR 有效。
- `mdb.models[name].MaterialAssignment(name, instanceList, useFields=OFF, assignmentList=(), fieldList=(), colorList=())`：instanceList 中所有实例必须赋同一 Eulerian section；useFields=OFF 用 `assignmentList=[(Region, (体积分数Floats)), ...]`，ON 用 `fieldList=[(Region, (DiscreteField名Strings)), ...]`；元组长度须与 Eulerian section 的材料实例名数量一致；`colorList` 为 (R,G,B) Ints 0–255。
- `IMAField` 成员：`region`、`discFieldList`（含体积分数数据的离散场名元组）；`IMARegion` 成员：`region`、`fractionList`（每材料实例的体积分数元组）。
- `mdb.models[name].FluidCavityPressure(name, fluidCavity, fluidPressure)`：fluidCavity 为 Fluid Cavity Interaction 名，fluidPressure 为初始流体压力。
- `mdb.models[name].FluidElectricPotential(name, region, distributionType=UNIFORM, field='', value=None)`、`mdb.models[name].SolidElectricPotential(...)`（签名相同）、`mdb.models[name].IonConcentration(...)`（签名相同，value 为初始离子浓度）：distributionType 取 UNIFORM/FIELD/DISCRETE_FIELD。

## 代码示例
```python
mdb = session.openMdb('beam.cae')
m = mdb.models['Model-1']
a = m.rootAssembly
# 初始温度场：均匀 + 幅值
m.Temperature(name='T0', createStepName='Initial',
    region=a.sets['AllNodes'], distributionType=UNIFORM,
    magnitudes=(20.0,))
# 初应力场
m.Stress(name='S0', region=a.sets['Core'], sigma11=-50.0, sigma22=-50.0)
# 初始状态导入（重启动）
m.InitialState(name='IS', instances=(a.instances['Part-1-1'],),
    fileName='Job-1', endStep=LAST_STEP, endIncrement=STEP_END)
# Eulerian 材料体积分数分配
m.MaterialAssignment(name='MA', instanceList=(a.instances['Eul-1'],),
    assignmentList=((a.sets['Water'], (1.0, 0.0)),))
```
- **说明**：演示四类常用预定义场的创建；实际需按模型替换 set/instance 名。

## 参考表
| crossSectionDistribution | magnitudes 形状 |
| --- | --- |
| CONSTANT_THROUGH_THICKNESS | 单个 Double |
| GRADIENTS_THROUGH_SHELL_CS | (均值, 厚度方向梯度) |
| GRADIENTS_THROUGH_BEAM_CS | (均值, N1 梯度, N2 梯度) |
| POINTS_THROUGH_SECTION | 每个截面点一个 Double |

## 常见误区
- **FROM_FILE 时仍指望 region 过滤**：Field/Temperature/Stress 在 distributionType=FROM_FILE 时 region 被忽略。
- **outputVariable 缺失**：distributionType=FROM_FILE 或 FROM_FILE_AND_USER_DEFINED 时 outputVariable 是必填。
- **field 参数乱用**：仅当 distributionType=FIELD/DISCRETE_FIELD（或 Velocity 的 FIELD_ANALYTICAL）时才有效。
- **tolerance 与 midside 同用**：Temperature 的 absoluteExteriorTolerance/exteriorTolerance 不能与 midside 共用。
- **MaterialAssignment 混用不同 Eulerian section 的实例**：instanceList 中所有实例必须赋同一 Eulerian section。

## 要点速记
1. 预定义场创建在 `mdb.models[name]` 下，通常需 createStepName（Field/Temperature 必填）。
2. 状态对象 `xxxState` 成员跟随主成员，取值 UNSET/SET/UNCHANGED。
3. 读文件场用 begin/endStep + begin/endIncrement 定位，配合 FIRST_STEP/LAST_STEP/STEP_START/STEP_END。
4. Velocity 需同时给平动分量与转轴（axisBegin/axisEnd）。
5. 用 `move(fromStepName, toStepName)` 在步之间搬移场状态。
6. magnitudes 的形状由 crossSectionDistribution 决定，写脚本时先定后者。

## 关联
- **ch024**：AnalyticalField/DiscreteField 对象（distributionType=FIELD 引用的场）。
- **ch010/ch011**：Boundary Condition commands（与预定义场同为"载荷/约束"族但作用于自由度）。
- **ch065/ch066**：Step commands（createStepName 引用、Initial 步概念）。
- **外部概念**：*INITIAL CONDITIONS keyword；Eulerian 体积分数法。
