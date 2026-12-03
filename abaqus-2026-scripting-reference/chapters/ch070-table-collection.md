# Chapter 070: Python commands / Table Collection commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：ActivateElements、DataTable、ElementProgressiveActivation、EventSeries、EventSeriesType、ParameterColumn、ParameterTable、PropertyTable、PropertyTableData、TableCollection object

## 核心要点
本章覆盖表集合（Table Collection，对应 *TABLE COLLECTION）框架：TableCollection 容器、ParameterTable/ParameterColumn/DataTable（参数表）、PropertyTable/PropertyTableData（属性表），以及消费这些表的对象——EventSeries/EventSeriesType（事件序列，如移动载荷路径）与 ElementProgressiveActivation/ActivateElements（单元渐进激活，常用于增材/焊接模拟）。

## 关键概念
- **TableCollection**：`mdb.models[name].TableCollection(name)`；挂在 `mdb.models[name].tableCollections[name]`，是参数表与属性表的容器。
- **ParameterTable**：列式参数表；`tableCollections[name].ParameterTable(name)` 创建，用 `Column(type, ...)` 加列（ParameterColumn），`DataTable(label)` 加数据行标签。
- **PropertyTable**：属性表类型（properties + variables），`PropertyTableData` 填数据并支持温度/场变量依赖。
- **EventSeries**：`mdb.models[name].EventSeriesData(name, createStepName, eventSeriesType, ...)`（注意方法名是 EventSeriesData）；描述随时间变化的字段数据，可带空间变换。
- **ElementProgressiveActivation**：`mdb.models[name].rootAssembly.ElementProgressiveActivation(name, ...)`；配合 ActivateElements 在分析中按事件序列逐个激活单元。

## 命令与 API
- `mdb.models[name].TableCollection(name)` → TableCollection 对象。
- `tableCollections[name].ParameterTable(name)` → ParameterTable。
- `parameterTables[name].Column(type, unit='', description='', default=None, allowedValues=None)` → ParameterColumn：type 取 STRING/INTEGER/FLOAT；default 类型随 type；allowedValues 为允许值集合。
- `parameterTables[name].DataTable(label)` → DataTable（放入 dataTables 数组）；异常 AbaqusException。
- `tableCollections[name].PropertyTable(name, properties, variables=())`：properties 为属性名 String 数组（必填），variables 为独立变量名数组；异常 RangeError。
- `tableCollections[name].propertyTables[name].PropertTableData(label=None, regularize=None, extrapolate=None, isTemp=False, fieldNums=0, regularizeTolerance=None, data=None)`（方法名按原文拼写 PropertTableData）：regularize/extrapolate 为 SymbolicConstant（规整化/外推类型）；data 为属性值 + 独立变量 + 场变量的 doubles 数组；异常 RangeError。
- `mdb.models[name].EventSeriesData(name, createStepName, eventSeriesType, transformType=NONE, timeSpan=STEP_TIME, transformations=None, fileName='', data=None)`：transformType 取 NONE/BOTH/TRANSLATE/ROTATE；timeSpan 取 TOTAL_TIME/STEP_TIME；data 为 EventSeriesType 中字段的 double 数组；异常 RangeError。
- `mdb.models[name].EventSeriesType(name, createStepName, fields=())`：fields 为字段名 String 数组；异常 RangeError。
- `mdb.models[name].rootAssembly.ElementProgressiveActivation(name, elset=None, deformation=OFF, freeSurfaceType=NONE)`：elset 为待激活单元 Region；deformation=ON 让未激活单元跟随已激活单元变形（大变形时）；freeSurfaceType=FACET 时每个单元在增量开始调用用户子程序 UEPACTIVATIONFACET，NONE 时所有暴露面都参与对流/辐射边界；区域不纯为单元时抛 AbaqusException。
- `mdb.models[name].ActivateElements(tableCollection, activation, eigenTimeConst=None, expansionTimeConstant=None)`：tableCollection 为 TableCollection 名，activation 为渐进激活名；两个时间常数分别控制激活时特征应变与热应变的爬升；异常 RangeError。

## 代码示例
```python
m = mdb.models['Model-1']
# 表集合 + 参数表
tc = m.TableCollection(name='TC-1')
pt = tc.ParameterTable(name='PT-1')
pt.Column(type=FLOAT, unit='mm', description='weld speed', default=5.0)
pt.DataTable(label='row1')
# 属性表 + 数据
prop = tc.PropertyTable(name='Mat', properties=('k', 'cp'),
                        variables=('T',))
prop.PropertTableData(label='d1', isTemp=True, data=(...))
# 事件序列
est = m.EventSeriesType(name='EST', createStepName='Weld',
                        fields=('x', 'y', 'z', 'power'))
es = m.EventSeriesData(name='ES', createStepName='Weld',
    eventSeriesType='EST', timeSpan=STEP_TIME, data=(...))
# 渐进激活
a = m.rootAssembly
epa = a.ElementProgressiveActivation(name='EPA-1', elset=a.sets['Bead'])
m.ActivateElements(tableCollection='TC-1', activation='EPA-1',
                   eigenTimeConst=0.001)
```
- **说明**：演示 TableCollection→ParameterTable→Column/DataTable、PropertyTable/Data、EventSeries、渐进激活的串联用法；data 数组结构以各页表格为准。

## 常见误区
- **找不到 EventSeries 方法**：创建方法名为 `mdb.models[name].EventSeriesData(...)`，不是 EventSeries。
- **elset 混入几何对象**：ElementProgressiveActivation 的 Region 必须只含单元，否则 AbaqusException。
- **ParameterColumn 的 default 类型错配**：default 的数据类型必须与 type（STRING/INTEGER/FLOAT）一致。
- **PropertyTableData 忘记独立变量**：data 数组要同时包含属性值、variables 与场变量，缺一不可。
- **拼写差异**：PropertyTableData 的创建方法在文档中为 `PropertTableData`（缺字母 y），调用前以页面为准。

## 要点速记
1. TableCollection 是所有参数/属性表的顶层容器。
2. 参数表走 Column（列定义）+ DataTable（行标签）两步。
3. 属性表支持温度（isTemp）与场变量（fieldNums）依赖，配 regularize/extrapolate。
4. EventSeries 需先有 EventSeriesType 定义字段，再填 data。
5. 焊接/增材类渐进激活：ElementProgressiveActivation + ActivateElements + EventSeries 三件套。
6. freeSurfaceType=FACET 走 UEPACTIVATIONFACET 用户子程序自定义自由面。

## 关联
- **ch024**：Field/DataTable（另一套数据表对象，勿混淆）。
- **ch065**：Step commands（EventSeries/激活的 createStepName）。
- **ch034**：Amplitude/EventSeries 类时间变化定义（相关概念）。
- **外部概念**：*TABLE COLLECTION、*EVENT SERIES、*PROGRESSIVE ELEMENT ACTIVATION keyword。
