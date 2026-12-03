# Chapter 054: Python commands / Path and Probe commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Path、CurrentProbeValues、FreeBody、NodeQuery、ProbeOptions、ProbeReport、SelectedProbeValues、Spectrum、Stream

## 核心要点
Path and Probe 命令覆盖可视化模块中的路径（沿路径提取 XY 数据）、自由体（FreeBody 合力/合力矩）、探针（Probe 交互查询）及色谱 Spectrum、流线 Stream。脚本化沿路径出曲线、自由体载荷提取、自定义色谱时查阅本章。对象多为 session 级仓库。

## 关键概念
- **Path(name, type, expression, ...)**：`session.Path`。`type`=NODE_LIST/POINT_LIST/EDGE_LIST/CIRCUMFERENTIAL/RADIAL：
  - NODE_LIST：expression 为序列的序列，内层 = (实例名 String, Ints 或范围 String 序列)。
  - POINT_LIST：expression 为三元 Float 坐标元组序列。
  - EDGE_LIST：内层 = (实例名, 四 Int 元组序列)——四元依次为单元 label、面索引（1 基）、面边索引（1 基）、边方向（正=起点→终点，负=反向）。
  - CIRCUMFERENTIAL/RADIAL：expression 为三个坐标点定义坐标系；`circleDefinition`=ORIGIN_AXIS（前两点在旋转轴上，第三点在 x 轴）或 POINT_ARC（三点在圆弧上）；`numSegments` 等分段数；CIRCUMFERENTIAL 另有 startAngle/endAngle/radius（CIRCLE_RADIUS 或 Float）；RADIAL 另有 radialAngle/startRadius/endRadius。异常 KeyError、PthError（ModelError/ErrorUnsupportedNodeData/ErrorIncorrectPathData/ErrorEmptyPathName/ErrorPathNotFound/ErrorNoOdbPathDisplay 等）；三点共线报 ValueError。
- **FreeBody**：`session.FreeBodyFromEdges(name, edges, summationLoc=CENTROID|NODAL_AVERAGE|SPECIFY, summationPoint=, componentResolution=NORMAL_TANGENTIAL|CSYS, csysName=)`；edges 为 DisplayGroup leaf 对象；另有按面/单元的变体（仓库 freeBodies）。
- **ProbeOptions**：探针设置；`probeEntity`=NODE/ELEMENT（默认 ELEMENT）；`probeOutputPosition`：probeEntity=NODE 时仅 NODAL；ELEMENT 时 INTEGRATION_POINT（默认）/ELEMENT_FACE/ELEMENT_NODAL/ELEMENT_CENTROID。探测返回内容包括 partInstance、elementID、elementType、elementConnectivity、elementFieldResults、nodeId、baseCoordinates、deformedCoordinates、attachedElements、nodeFieldResults。
- **CurrentProbeValues / SelectedProbeValues / ProbeReport**：当前/选中探针值对象与探针报告生成。
- **Spectrum(name, colors)**：`session.Spectrum`；colors 为颜色名序列，自定义云图色谱。
- **Stream(name, numPointsOnRake, pointA=, pointB=, path=)**：流线 rake；pointA/pointB 为三元 Float 元组或视口选中节点的字符串表示；也可用 Path 对象定义 rake。
- **NodeQuery**：节点查询对象（按条件检索节点）。

## 代码示例
```python
session.Path(name='NodesPath', type=NODE_LIST,
    expression=(('PART-1-1', ('1:20:2', )), ))
session.Path(name='CircPath', type=CIRCUMFERENTIAL,
    expression=((0,0,0), (0,0,1), (1,0,0)),
    circleDefinition=ORIGIN_AXIS, numSegments=36,
    startAngle=0.0, endAngle=180.0, radius=CIRCLE_RADIUS)
session.FreeBodyFromEdges(name='FB-1', edges=leaf,
    summationLoc=SPECIFY, summationPoint=(0,0,0),
    componentResolution=CSYS, csysName='Csys-1')
session.Spectrum(name='MySpec', colors=('Blue', 'Green', 'Yellow', 'Red'))
```
- **说明**：演示节点列表路径、半圆周路径（原点-轴定义）、指定求和点与坐标系的自由体、自定义四色色谱。

## 常见误区
- **EDGE_LIST 索引 1 基**：面索引与面边索引都从 1 起；方向用正负号区分。
- **CIRCUMFERENTIAL/RADIAL 三点共线**：expression 三点必须不共线，否则 ValueError。
- **probeEntity=NODE 的位置**：只能 NODAL；给积分点位置无效。
- **summationLoc=SPECIFY**：必须同时给 summationPoint。

## 要点速记
1. Path 五种类型：节点/点/边列表与圆周/径向两类几何路径。
2. 路径建好后再经 XYData 工具沿路径提取场数据。
3. 自由体求和点默认质心（CENTROID），可 NODAL_AVERAGE 或 SPECIFY。
4. 探针输出位置受 probeEntity 约束，先定实体类型。
5. Spectrum 是命名字符串色谱，供 ContourOptions.spectrum 引用。

## 关联
- **ch018/ch019**：Display Group Leaf（FreeBodyFromEdges 的 edges 参数来源）。
- **ch049**：Odb Display 命令（ContourOptions 的 spectrum 引用 Spectrum）。
- **ch025**：Field Report 命令（writeFreeBodyReport 对应自由体报告）。
- **外部概念**：XY data、自由体切面（free body cut）、流线图。
