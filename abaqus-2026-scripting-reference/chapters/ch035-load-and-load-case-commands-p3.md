# Chapter 035: Python commands / Load and Load Case commands（3/4）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：LineLoadState / Moment(+State) / PEGLoad(+State) / PipePressure(+State) / Pressure(+State) / RotationalBodyForce(+State) / ShellEdgeLoad(+State) / SubmodelSB(+State) / SubstructureLoad(+State) / SurfaceCharge(+State) / SurfaceConcentrationFlux(+State) / SurfaceCurrent(+Density/State) / SurfaceHeatFlux

## 核心要点
本章是载荷命令第三块：力矩、压力（含静水/滞止/粘性等分布）、管压、转动力、壳边载荷、子模型/子结构载荷与表面电/热载荷。Pressure 的 distributionType 变体最多，是本章重点。

## 关键概念
- **Pressure distributionType**：UNIFORM / USER_DEFINED / FIELD / HYDROSTATIC / STAGNATION / VISCOUS / TOTAL_FORCE / DISCRETE_FIELD。
- **Moment**：集中力矩，分量 cm1/cm2/cm3 对应 4/5/6 自由度。
- **RotationalBodyForce**：离心/旋转加速/转子动力三选一。
- **ShellEdgeLoad traction**：NORMAL / TRANSVERSE / SHEAR / MOMENT / GENERAL。
- **SubmodelSB**：子模型驱动边界（载荷侧）。

## 命令与 API

### Moment
`mdb.models[name].Moment(name, createStepName, region, cm1=..., cm2=..., cm3=..., amplitude=UNSET, follower=OFF, localCsys=None, distributionType=UNIFORM, field='')`
- cm1/2/3 至少一个非零；follower 方向随节点转动。

### Pressure
`mdb.models[name].Pressure(name, createStepName, region, magnitude, hZero=..., hReference=..., field='', refPoint=..., distributionType=UNIFORM, amplitude=UNSET)`
- magnitude：Float 或 Complex；USER_DEFINED 时可省。
- HYDROSTATIC：需 hZero（零压高度）与 hReference（参考高度）。
- STAGNATION / VISCOUS：需 refPoint（相对速度参考点区域）。
- FIELD / DISCRETE_FIELD：配 field（AnalyticalField 或 DiscreteField 名）。

### PipePressure
`mdb.models[name].PipePressure(name, createStepName, region, magnitude, diameter, hZero=..., hReference=..., field='', amplitude=UNSET, distributionType=UNIFORM)`
- diameter：有效内/外径；distributionType：UNIFORM / HYDROSTATIC / USER_DEFINED / FIELD。

### PEGLoad
`mdb.models[name].PEGLoad(name, createStepName, region, distributionType=UNIFORM, field='', comp1=..., comp2=..., comp3=..., amplitude=UNSET)`
- comp1=参考节点 1 的 dof1 分量；comp2=参考节点 2 的 dof1；comp3=参考节点 2 的 dof2；至少一个非零。

### RotationalBodyForce
`mdb.models[name].RotationalBodyForce(name, createStepName, region, magnitude, point1, point2, distributionType=UNIFORM, field='', centrifugal=OFF, rotaryAcceleration=OFF, rotorDynamicloads=OFF, amplitude=UNSET)`
- 首步创建；point1/point2 定义转轴；centrifugal/rotaryAcceleration/rotorDynamicloads 至少一个 ON 且只能一个 ON。

### ShellEdgeLoad
`mdb.models[name].ShellEdgeLoad(name, createStepName, region, magnitude, distributionType=UNIFORM, field='', amplitude=UNSET, angle=0.0, axis=AXIS_1, localCsys=None, userCsys=None, directionVector=..., follower=ON, resultant=OFF, traction=NORMAL)`
- traction：NORMAL / TRANSVERSE / SHEAR / MOMENT / GENERAL；GENERAL 时可用 angle（绕 axis 附加旋转）、directionVector（两点定向，SHEAR 时投影到面）、localCsys/userCsys。
- resultant=ON 按未变形面积定义（合力恒定）；OFF 按变形面积。

### SubmodelSB / SubstructureLoad
- `SubmodelSB(name, createStepName, region, globalStep, globalDrivingRegion='', absoluteExteriorTolerance=None, exteriorTolerance=0.05, globalIncrement=0)`：globalStep 为全局模型步序号字符串（'1' 表第一步）；globalDrivingRegion 为空则搜全模型；globalIncrement=0 取最后增量（仅线性摄动步）。
- `SubstructureLoad(...)`：子结构载荷（在子结构使用级施加）。

### 表面电/热载荷
- `SurfaceCharge(name, createStepName, region, magnitude, ...)`：表面电荷。
- `SurfaceConcentrationFlux(...)`：表面浓度通量。
- `SurfaceCurrent(...)` / `SurfaceCurrentDensity(...)`：表面电流/电流密度。
- `SurfaceHeatFlux(name, createStepName, region, magnitude, ...)`：表面热流（State 见 ch036）。

## 代码示例
```python
m = mdb.models['Model-1']
# 静水压力
m.Pressure(name='P-hyd', createStepName='Step-1', region=wall,
           magnitude=0.0, distributionType=HYDROSTATIC,
           hZero=10.0, hReference=0.0)
# 离心力
m.RotationalBodyForce(name='CF', createStepName='Step-1',
                      region=rotor, magnitude=314.15,
                      point1=(0,0,0), point2=(0,0,1),
                      centrifugal=ON)
# 壳边剪切载荷
m.ShellEdgeLoad(name='SE-1', createStepName='Step-1',
                region=edgeReg, magnitude=2.0e3,
                traction=SHEAR,
                directionVector=((0,0,0),(1,0,0)))
# 子模型驱动
m.SubmodelSB(name='SB-1', createStepName='Step-1',
             region=drivenReg, globalStep='1')
```
- **说明**：演示静水压力、离心力、壳边剪切与子模型边界四种典型载荷。

## 常见误区
- **HYDROSTATIC 忘给 hZero/hReference**：静水压力两个高度参数必需。
- **RotationalBodyForce 多选**：centrifugal/rotaryAcceleration/rotorDynamicloads 只能一个 ON，且必须至少一个 ON。
- **ShellEdgeLoad 非 GENERAL 时给 directionVector**：方向类参数（angle/axis/directionVector/localCsys）仅 traction=GENERAL 时可用。
- **Pressure 在 STAGNATION/VISCOUS 下忘给 refPoint**：这两种分布需要参考点区域。

## 要点速记
1. Moment 分量是 cm1/cm2/cm3（4/5/6 自由度）。
2. Pressure 有 8 种 distributionType，按类型补 hZero/hReference/refPoint/field。
3. PipePressure 额外要 diameter。
4. RotationalBodyForce 三选一：centrifugal / rotaryAcceleration / rotorDynamicloads。
5. ShellEdgeLoad 的 GENERAL traction 才启用方向与局部系参数。
6. SubmodelSB 的 globalStep 用字符串序号，exteriorTolerance 默认 0.05。

## 关联
- **ch033/ch034**：Load 前两块（基类、体力、连接器力）。
- **ch036**：SurfaceTraction、SurfacePoreFluid 等表面载荷收尾。
- **ch011**：SubmodelBC（子模型位移边界，与 SubmodelSB 配对）。
- **ch024**：AnalyticalField/DiscreteField（FIELD 分布）。
- **外部概念**：静水压力、随动力 vs 固定方向力。
