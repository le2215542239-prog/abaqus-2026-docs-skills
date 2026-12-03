# Chapter 036: Python commands / Load and Load Case commands（4/4）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：SurfaceHeatFluxState / SurfacePoreFluid(+State) / SurfaceTraction(+State)

## 核心要点
本章是载荷命令收尾块：SurfaceHeatFlux、SurfacePoreFluid、SurfaceTraction 三个表面载荷及其状态对象。SurfaceTraction 是通用表面力（剪切/任意方向），参数与 ShellEdgeLoad 高度相似。

## 关键概念
- **SurfaceTraction traction**：SHEAR（默认）/ GENERAL；GENERAL 启用方向向量、局部系与附加旋转。
- **directionVector**：两点 VertexArray（或坐标元组）；SHEAR 时投影到区域表面。
- **follower / resultant**：随动方向；按未变形面积（合力恒定）vs 变形面积定义。
- **State 对象**：magnitude + magnitudeState（UNSET/SET/UNCHANGED/MODIFIED）+ amplitudeState + status。

## 命令与 API

### SurfaceHeatFlux
`mdb.models[name].SurfaceHeatFlux(name, createStepName, region, magnitude, field='', distributionType=UNIFORM, amplitude=UNSET)`
- magnitude：Float；USER_DEFINED 时可省；distributionType：UNIFORM / USER_DEFINED / FIELD。
- State 成员：`magnitude`、`magnitudeState`（UNSET/SET/UNCHANGED/MODIFIED）、`amplitude`、`amplitudeState`（UNSET/SET/UNCHANGED/FREED）、`status`。

### SurfacePoreFluid
`mdb.models[name].SurfacePoreFluid(name, createStepName, region, magnitude, field='', distributionType=UNIFORM, amplitude=UNSET)`
- 表面孔隙流体流量；distributionType：UNIFORM / USER_DEFINED / FIELD；USER_DEFINED 时 magnitude 可省。

### SurfaceTraction
`mdb.models[name].SurfaceTraction(name, createStepName, region, magnitude, distributionType=UNIFORM, field='', amplitude=UNSET, angle=0.0, axis=AXIS_1, localCsys=None, userCsys=None, directionVector=..., follower=ON, resultant=OFF, traction=SHEAR)`
- magnitude：Float 或 Complex；USER_DEFINED 时可省。
- traction：SHEAR（默认）/ GENERAL。
- directionVector：长度 2 的 VertexArray 或坐标元组；traction 为 GENERAL 或 SHEAR 时可用；SHEAR 时投影到区域表面。
- angle / axis（AXIS_1/AXIS_2/AXIS_3）：directionVector 绕轴的附加旋转。
- localCsys / userCsys：自由度局部坐标系（None 用全局系）。
- follower=ON：方向随转动变化（仅 GENERAL 可改）。
- resultant=ON：按单位未变形面积定义以保持合力恒定；OFF 按变形面积。

## 代码示例
```python
m = mdb.models['Model-1']
# 均匀表面热流
m.SurfaceHeatFlux(name='SHF-1', createStepName='Step-1',
                  region=topSurf, magnitude=5.0e3)
# 表面剪切牵引：沿 X 向
m.SurfaceTraction(name='ST-1', createStepName='Step-1',
                  region=sideSurf, magnitude=1.0e3,
                  traction=SHEAR,
                  directionVector=((0,0,0),(1,0,0)))
# 一般方向牵引：局部系 + 随动
m.SurfaceTraction(name='ST-2', createStepName='Step-1',
                  region=curvedSurf, magnitude=800.0,
                  traction=GENERAL, localCsys=datumCsys,
                  follower=ON, resultant=ON)
```
- **说明**：演示热流、剪切牵引与一般方向牵引三种表面载荷的创建。

## 常见误区
- **SHEAR 下改 follower**：follower 只能在 traction=GENERAL 时修改。
- **directionVector 用在法向类载荷**：仅 SHEAR/GENERAL 牵引支持方向向量。
- **magnitude 在 USER_DEFINED 下照给**：用户子程序分布时 magnitude 可省，给了也无效。
- **resultant 语义混淆**：resultant=ON 是按未变形面积保持合力，OFF 是按变形面积。

## 要点速记
1. 三个表面载荷签名统一：name/createStepName/region/magnitude + distributionType/field/amplitude。
2. SurfaceTraction 默认 SHEAR，GENERAL 才开全部方向参数。
3. SHEAR 牵引的方向向量会投影到表面。
4. follower 与 resultant 仅在步类型允许时提供。
5. State 对象的 magnitudeState 可取 MODIFIED（其余成员多为 UNSET/SET/UNCHANGED/FREED）。

## 关联
- **ch033–ch035**：Load 前三块（基类、体力、连接器力、压力、壳边载荷）。
- **ch035**：ShellEdgeLoad（参数与 SurfaceTraction 对应）。
- **ch024**：AnalyticalField（FIELD 分布）。
- **ch004**：Amplitude。
- **外部概念**：表面牵引 vs 压力、随动载荷。
