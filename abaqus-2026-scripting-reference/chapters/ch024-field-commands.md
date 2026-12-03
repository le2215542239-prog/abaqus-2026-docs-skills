# Chapter 024: Python commands / Field commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Field / AnalyticalField / DataTable / DiscreteField / ExpressionField / MappedField / OdbMeshRegionData

## 核心要点
本章覆盖场（Field）对象族：解析场基类、表达式场、离散场、映射场及其 ODB 数据源对象。场用于在空间上定义变化的量（材料属性、温度、初始条件等）。定义空间分布载荷或属性时查本章。

## 关键概念
- **Field**：抽象基类，成员 `name`、`description`，无构造器。
- **AnalyticalField**：解析场基类，增加 `localCsys`（None 表示全局系）。
- **ExpressionField**：以 Python 表达式定义的解析场。
- **DiscreteField**：以节点/单元离散数据表定义的场。
- **MappedField**：把点云或 ODB 网格数据映射到目标区域的场。
- **OdbMeshRegionData**：MappedField 的 ODB 网格区域数据源。

## 命令与 API

### ExpressionField
`mdb.models[name].ExpressionField(name, expression, localCsys=None, description='')`
- `expression`：Python 表达式字符串；可用变量依坐标系不同为 `X, Y, Z`（直角）、`R, Th, Z`（柱）、`R, Th, P`（球）。
- 异常：TextException。

### DiscreteField
`mdb.models[name].DiscreteField(name, defaultValues, fieldType, location=NODES, dataWidth=1, data=..., description='', orientationType=CARTESIAN, partLevelOrientation=OFF)`
- `fieldType`：SCALAR / ORIENTATION / PRESCRIBEDCONDITION_DOF。
- `location`：NODES（默认）/ ELEMENTS。
- `data`：DataTableArray 对象。
- `orientationType`：CARTESIAN / CYLINDRICAL / SPHERICAL（用于 ORIENTATION）。
- 异常：AbaqusException。

### DataTable 成员
| 成员 | 类型 | 说明 |
|---|---|---|
| dataWidth | Int | 数据宽度：1=标量，6=orientation，21=4D 张量 |
| name | String | 索引 |
| instanceName | String | 实例名 |
| domain | Int 元组 | 域内节点/单元/积分点标识 |
| table | Float 元组 | 域内数据 |

### MappedField
`mdb.models[name].MappedField(name, regionType=POINT, partLevelData=OFF, pointDataFormat=XYZ, gridPointPlane=XYPLANE, defaultUnMappedValue=0.0, mappingAlgorithm=SURFACE, searchTolType=RELATIVE, boundarySearchTol=0.01, neighborhoodSearchTol=1e6, negativeNormalSearchTol=0.15, positiveNormalSearchTol=0.05, scaleCoordinates=OFF, gridPointData=(), xyzPointData=(), coordinateScalingFactors=(1.0,1.0,1.0), localCsys=None, description='')`
- `regionType`：MESH（ODB 网格）/ POINT（点云，默认）。
- `pointDataFormat`：GRID / XYZ（默认）。
- `mappingAlgorithm`：SURFACE（默认）/ VOLUMETRIC。
- `xyzPointData`：每行 (x, y, z, value)。
- `defaultUnMappedValue`：映射不到数据时返回值。

### OdbMeshRegionData
`mdb.models[name].analyticalFields[name].OdbMeshRegionData(odbFileName, variableLabel, stepIndex=0, frameIndex=0, outputPosition=UNDEFINED_POSITION, dataType=SCALAR, storageType=FLOAT, quantityToPlot=FIELD_OUTPUT, averageElementOutput=OFF, useRegionBoundaries=OFF, regionBoundaries=NONE, includeFeatureBoundaries=ON, featureAngle=20.0)`
- `outputPosition`：UNDEFINED_POSITION / NODAL / INTEGRATION_POINT / ELEMENT_FACE / ELEMENT_NODAL / ELEMENT_CENTROID / WHOLE_ELEMENT / WHOLE_REGION / WHOLE_PART_INSTANCE / WHOLE_MODEL / GENERAL_PARTICLE，必须与变量写入位置一致。
- `dataType`：当前仅支持 SCALAR（枚举含 ENUMERATION/BOOLEAN/INTEGER/VECTOR/QUATERNION_2D/QUATERNION_3D/TENSOR 等）。
- `storageType`：FLOAT / DOUBLE / INTEGER / BOOLEAN。
- `regionBoundaries`：NONE / ODB_REGIONS（ELEMENT_SET/DISPLAY_GROUPS 当前不支持）。

## 代码示例
```python
m = mdb.models['Model-1']
# 表达式场：随 X 线性变化的温度
m.ExpressionField(name='TempGrad',
                  expression='100.0 + 50.0*X')
# 映射场：从 ODB 读取节点温度映射到当前模型
f = m.analyticalFields['Mapped-1']
f.OdbMeshRegionData(odbFileName='thermal.odb',
                    variableLabel='NT11',
                    stepIndex=0, frameIndex=-1+1,
                    outputPosition=NODAL)
```
- **说明**：演示两类常用场：表达式场直接给空间函数；OdbMeshRegionData 配置 ODB 数据源供映射场使用（frameIndex 取 0 到 numFrames−1）。

## 常见误区
- **outputPosition 与变量不匹配**：只能读取分析时实际写入 ODB 的位置；写错位置读不到数据。
- **表达式变量名写错**：柱坐标用 `R, Th, Z`，球坐标用 `R, Th, P`；写错变量名抛 TextException。
- **dataWidth 不匹配**：orientation 必须为 6、4D 张量必须为 21，标量为 1。
- **partLevelData 与 localCsys 同用**：partLevelData=ON 时忽略 localCsys。

## 要点速记
1. 场经 `mdb.models[name].ExpressionField/DiscreteField/MappedField` 创建。
2. 表达式场变量随坐标系变化：直角 X/Y/Z，柱 R/Th/Z，球 R/Th/P。
3. 离散场数据宽度决定类型：1 标量、6 orientation、21 4D 张量。
4. 映射场数据源是点云（默认）或 ODB 网格（regionType=MESH）。
5. ODB 源的 outputPosition/dataType 必须与变量本身对齐。

## 关联
- **ch025**：Field Report 命令（输出场数据）。
- **ch004**：Amplitude（时间域）vs Field（空间域）。
- **ch027**：Input File Parser（场在 input 文件中的表示）。
- **外部概念**：analytical field vs discrete field、场映射算法。
