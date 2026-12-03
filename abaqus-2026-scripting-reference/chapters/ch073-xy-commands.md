# Chapter 073: Python commands / XY commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：XYData object、Area object、AreaStyle object、Axis object、AxisData object、Chart object、CurveOptions object、DefaultChartOptions object、DefaultPlot object、Legend object、LineStyle object、QuantityType object、SymbolStyle object、TextStyle object、Title object、XYCurve object、XYPlot object、XYReportOptions object、Session object（XY 相关方法）、writeXYReport

## 核心要点
本章覆盖 Visualization 模块的 X–Y 绘图对象模型：从 `XYData`（数据）到 `XYCurve`（曲线）、`Chart`（图表）、`XYPlot`（图窗），以及轴、图例、样式等显示属性对象。写后处理脚本生成或定制 X–Y 曲线/报告时查阅。

## 关键概念
- **XYData**：由 X–Y 数据对序列构成的数据对象，存于 `session.xyDataObjects[name]`；是曲线的数据源。
- **XYCurve**：绘制 X–Y 数据并保存其显示属性的对象，路径 `session.curves[name]` 或 `session.charts[name].curves[name]`。
- **XYPlot**：用于显示 Chart 对象的顶层图窗，`session.xyPlots[name]`。
- **Chart**：图表对象，包含 `curves`、`axes1`/`axes2`（AxisArray）、`area`、`gridArea`、`legend`、网格线样式等成员。
- **Axis / AxisData**：轴外观（位置、刻度）与轴数据（范围、对数刻度、标签格式）两类对象。
- **QuantityType**：物理量类型对象，用于按量纲把曲线关联到对应坐标轴（`useQuantityType=ON` 时生效）。
- **样式对象**：`LineStyle`、`SymbolStyle`、`AreaStyle`、`TextStyle` 控制线、符号、填充区域、文本外观。
- **XYReportOptions / writeXYReport**：控制并执行把 XYData 写入 ASCII 报告文件。
- **linearizeStress**：沿应力线做应力线性化并生成 xyData。

## 命令与 API

### 数据创建
- `session.XYData(data, name=..., sourceDescription='', contentDescription='', positionDescription='', legendLabel=..., xValuesLabel='', yValuesLabel='', axis1QuantityType=..., axis2QuantityType=...)`：由 X–Y 对序列创建 XYData；`data` 为 Float 对序列（必需）。`xyPlot.XYData` 路径下不给 name 时生成临时名 `_temp#_`（临时对象）。
- `session.XYData(objectToCopy, ...)`：复制现有 XYData。
- `session.XYDataFromFile(fileName, name=..., ...)`：从 ASCII 文件读入 X–Y 数据。

### 图表操作（Chart / XYPlot）
- `autoColor(lines=..., symbols=...)`：按 `xyColors` 调色板为所有曲线分配颜色。
- `autoSymbol()`：为所有曲线分配符号。
- `fitCurves()`：重置 transform，取消缩放/平移。
- `getAxis1(curve)` / `getAxis2(curve)`：返回曲线（或 QuantityType）对应的 Axis 对象；QuantityType 未使用时抛 `ValueError: QuantityType not found`。
- `XYPlot.next()` / `previous()`：在每张图保存的 8 个 transform 记录间切换。
- Chart 关键成员：`name`、`useQuantityType`（默认 ON）、`aspectRatio`（-1 表示 gridArea 占满）、`curves`、`axes1`、`axes2`、`area`、`gridArea`、`legend`、`majorAxis1GridStyle` 等。

### 轴设置
- `Axis.setValues(...)`：`labelFrequency`（默认 1）、`labelPlacement`（NONE/INSIDE/OUTSIDE）、`placement`（MIN_EDGE/MAX_EDGE/MIN_MAX_EDGE/CENTER，默认 MIN_MAX_EDGE）、`tickLength`（默认 2.0 mm）、`tickPlacement`（NONE/INSIDE/OUTSIDE/ACROSS）、`labelStyle`/`lineStyle`/`tickStyle`/`titleStyle`。
- `AxisData.setValues(...)`：`labelFormat`（AUTOMATIC/DECIMAL/SCIENTIFIC/ENGINEERING）、`labelNumDigits`（1–7，默认 2）、`scale`（LINEAR/LOG/DB/DB2）、`dbReference`（默认 1.0）、`minAutoCompute`/`minValue`、`maxAutoCompute`/`maxValue`、`tickMode`（AUTOCOMPUTE/INCREMENT/TOTAL_NUMBER）、`tickIncrement`、`tickCount`（0–30）、`minorTickCount`（0–20）、`title`、`useSystemTitle`。

### 样式对象（均有对应构造函数，Path 为 `session.*` 或 `xyPlot.*`）
- `LineStyle(color, show, style=SOLID/DASHED/DOTTED/DOT_DASH, thickness=0.2)`
- `SymbolStyle(color="White", show=ON, marker=FILLED_CIRCLE/…/POINT, size=2.0)`
- `AreaStyle(color="White", fill=ON, style=SOLID)`
- `TextStyle(color, show, font, rotationAngle=0.0)`
- `CurveOptions(symbolColor, showSymbol, symbolMarker, symbolSize=2.0, lineColor, showLine, lineStyle, lineThickness=0.2)`

### 图例、标题、区域
- `Legend.setValues(show=ON, showMinMax=OFF, title='', numberFormat=AUTOMATIC, numDigits=2, textStyle, titleStyle)`
- `Title.setValues(text, area, useDefault=OFF, style)`；默认标题取 XYPlot 名。
- `Area.setValues(style, border, positionMethod=AUTO_ALIGN/MANUAL, alignment=BOTTOM_LEFT 等九宫位, sizeMethod=AUTOMATIC/MANUAL, originOffset, widthScale, heightScale, inset=OFF, pl/pr/pt/pb=1.0)`

### 报告与应力线性化
- `session.writeXYReport(fileName, xyData, appendMode=ON)`：把 XYData 序列写入 ASCII 文件。
- `XYReportOptions.setValues(pageWidth=80, numDigits=6, interpolation=OFF, xyData=ON, totals=OFF, minMax=OFF, pageWidthLimited=OFF, numberFormat=ENGINEERING, layout=SINGLE_TABLE/SEPARATE_TABLES)`。
- `session.linearizeStress(name, path 或 startPoint/endPoint, modelShape=UNDEFORMED/DEFORMED, components, xyMembraneComps, xyBendingComps, intervals=40, curvatureCorrection=OFF, saveXy=OFF, writeReport=ON, reportFile='linearStress.rpt', ...)`：返回 xyData 对象列表。

## 代码示例
```python
import visualization
# 由数据对创建 XYData 并绘图
xy = session.XYData(name='force-disp',
                    data=((0.0, 0.0), (1.0, 120.5), (2.0, 255.2)),
                    legendLabel='Test A')
curve = session.Curve(xyData=xy)
xp = session.XYPlot(name='Load curve')
chart = xp.charts.values()[0]
chart.setValues(curvesToPlot=(curve,))
# 轴设为对数刻度并格式化标签
axis = chart.axes1[0]
axis.axisData.setValues(scale=LOG, labelFormat=ENGINEERING, labelNumDigits=4)
# 输出报告
session.writeXYReport(fileName='load.rpt', xyData=(xy,), appendMode=OFF)
```
- **说明**：演示 XYData → Curve → Chart 的典型流水线，以及轴属性与报告输出。文档旧例为 Python 2 风格时以原文为准。

## 参考表

| 对象 | 作用 | 关键参数/成员 |
| --- | --- | --- |
| XYData | 数据对容器 | data、legendLabel、axis1QuantityType |
| AxisData | 轴数据属性 | scale、tickMode、minValue/maxValue |
| Legend | 图例 | show、showMinMax、numDigits |
| XYReportOptions | 报告格式 | layout、numberFormat、totals、minMax |

QuantityType 的 `type` 取值示例：NONE、STRESS、STRAIN、FORCE、DISPLACEMENT、VELOCITY、ENERGY、FREQUENCY、TEMPERATURE、TIME、PRESSURE、VOLUME_FRACTION 等数十种物理量纲，默认 NONE。

## 常见误区
- **以为 `xyPlot.XYData` 不给 name 也能持久保存**：此时生成 `_temp#_` 临时对象，需显式给 name 才入仓库。
- **直接用 minValue/maxValue 却未关自动范围**：必须先设 `minAutoCompute=OFF` / `maxAutoCompute=OFF`，否则手动范围不生效。
- **XYReportOptions 全部输出开关都关**：`xyData`、`totals`、`minMax` 全 OFF 会报错"At least one of the data print methods must be selected"。
- **linearizeStress 采样点落在显示组边界上**：中间点须在 display group 内且位于实体连续单元内，否则报 Text Error；应调整端点、intervals 或显示组。

## 要点速记
1. 数据流顺序记牢：XYData → Curve → Chart → XYPlot。
2. 手动轴范围前先关闭 `minAutoCompute`/`maxAutoCompute`。
3. 多曲线自动配色/配符号用 `autoColor`/`autoSymbol`，别逐条手设。
4. 对数轴用 `scale=LOG`；`tickIncrement` 此时按"每十倍频程"解释（0.05–1）。
5. 报告至少打开 xyData/totals/minMax 之一。
6. 按量纲分轴时保持 `useQuantityType=ON` 并给 XYData 指定 QuantityType。

## 关联
- **ch083/ch084（Odb commands）**：XYData 常来自 ODB（`session.odbs[name].userData.xyDataObjects`），后处理取数后绘图。
- **外部概念**：Visualization 模块对象模型、Abaqus/CAE 的 X–Y Plot 与报告对话框。
