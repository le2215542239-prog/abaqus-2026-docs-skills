# Chapter 025: Python commands / Field Report commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：FieldReportOptions / FreeBodyReportOptions / OdbFieldVarList / OdbModelFieldVarList / writeFieldReport / writeFreeBodyReport

## 核心要点
本章覆盖把 ODB 场输出写入 ASCII 报告的命令：`session.writeFieldReport`、`session.writeFreeBodyReport`，以及控制表格格式的 FieldReportOptions / FreeBodyReportOptions 和变量列表对象。批量导出结果数据做后处理时查本章。

## 关键概念
- **writeFieldReport**：把 FieldOutput 写到用户自定义 ASCII 文件（`session.writeFieldReport`）。
- **writeFreeBodyReport**：把 FreeBody 对象（自由体切力/力矩）写到 ASCII 文件。
- **FieldReportOptions**：表格报告格式（列数、数字格式、排序、分表等）。
- **OdbFieldVarList**：只读序列，列出当前 step/frame 可用变量（`odbDisplay.fieldVariables`）。
- **OdbModelFieldVarList**：只读序列，列出当前 OdbDisplay 的模型级变量（`odbDisplay.modelVariableList`）。

## 命令与 API

### session.writeFieldReport
必需参数：
| 参数 | 类型 | 说明 |
|---|---|---|
| filename | String | 输出文件名 |
| append | Boolean | 是否追加，默认 ON |
| sortItem | String | 排序依据列 |
| odb | Odb 对象 | 数据来源 |
| step | Int | 0 ≤ step ≤ numSteps−1 |
| frame | Int | 0 ≤ frame ≤ numFramesInStep−1 |
| outputPosition | SymbolicConstant | NODAL / INTEGRATION_POINT / ELEMENT_FACE / ELEMENT_NODAL / ELEMENT_CENTROID / WHOLE_ELEMENT / WHOLE_REGION / WHOLE_PART_INSTANCE / WHOLE_MODEL / GENERAL_PARTICLE |
| displayGroup | DisplayGroup 对象 | 数据子集 |
| variable | 变量描述序列 | 见下 |

`variable` 每项为序列：
- element0：变量名字符串。
- element1：输出位置 SymbolicConstant（同上集合）。
- element2：可选，(COMPONENT 或 INVARIANT, 名称) 元组序列；省略则输出全部分量/不变量。
- element3：可选，字典 `{region: section point}`，如 `{'shell <MAT> <7 section points>':'SPOS, (fraction = 1.0)'}`；省略则全部 section point。

可选参数：
- `numericForm`：COMPLEX_MAGNITUDE（默认）/ COMPLEX_PHASE / REAL / IMAGINARY / COMPLEX_MAG_AT_ANGLE。
- `complexAngle`：Float，配合 COMPLEX_MAG_AT_ANGLE，默认 0。
- `stepFrame`：SPECIFY（默认，单帧）/ ALL（所有激活帧）。

### session.writeFreeBodyReport
- 必需：`fileName`（String）、`append`（Boolean，默认 ON）。
- 可选：`step`（默认当前 step）、`frame`（默认当前 frame）、`stepFrame`=SPECIFY/ALL、`odb`。

### FieldReportOptions.setValues
| 参数 | 类型/取值 | 默认 |
|---|---|---|
| numColumns | Int | 80 |
| numberFormat | NumberFormat 对象 | — |
| printXYData | Boolean | ON |
| printTotal | Boolean | ON |
| printMinMax | Boolean | ON |
| pageWidth | NO_LIMIT / SPECIFY | NO_LIMIT |
| separateTables | Boolean（每变量一表） | OFF |
| sort | ASCENDING / DESCENDING | ASCENDING |
| printLocalCSYS | Boolean | OFF |

### FreeBodyReportOptions.setValues
| 参数 | 取值 | 默认 |
|---|---|---|
| numDigits | Int 小数位 | 3 |
| forceThreshold / momentThreshold | Float | 1e-6 |
| numberFormat | SCIENTIFIC / FIXED / ENGINEERING | SCIENTIFIC |
| reportFormat | NORMAL_ANNOTATED / COMMA_SEPARATED_VALUES | NORMAL_ANNOTATED |
| csysType | GLOBAL / LOCAL | GLOBAL |

## 代码示例
```python
odb = session.openOdb('Job-1.odb')
session.writeFieldReport(
    filename='stress.rpt', append=OFF,
    sortItem='Element Label', odb=odb,
    step=0, frame=5,
    outputPosition=INTEGRATION_POINT,
    displayGroup=session.viewports['Viewport: 1'].odbDisplay.displayGroup,
    variable=(('S', INTEGRATION_POINT, ((COMPONENT, 'S11'),)),))
session.writeFreeBodyReport(fileName='fb.rpt', append=OFF, odb=odb)
```
- **说明**：导出第 0 步第 5 帧积分点应力分量 S11 到 stress.rpt；再导出自由体报告。variable 元组用 (名字, 位置, ((COMPONENT, 分量名),)) 结构。

## 常见误区
- **step/frame 越界**：合法范围 0 到 numSteps−1 / numFramesInStep−1，不是从 1 起。
- **variable 结构缺 element2 却给 element3**：element3 存在时 element2 必填。
- **outputPosition 与变量不符**：变量必须在该位置有数据，否则无输出。
- **忘记 append**：默认 append=ON，覆盖旧文件需显式 append=OFF。

## 要点速记
1. `writeFieldReport` 走 `session` 命名空间，数据来自打开的 Odb 对象。
2. step/frame 都是 0 基索引。
3. 用 displayGroup 限定导出区域。
4. variable 描述可精确到分量/不变量与 section point。
5. FreeBody 报告阈值默认 1e-6，小于阈值的力/力矩不列出。

## 关联
- **ch024**：Field 命令（空间场定义）。
- **ch018**：DisplayGroup（限定导出子集）。
- **ch020**：ViewportAnnotationOptions（legend 数字格式）。
- **外部概念**：ODB field output、free body cut。
