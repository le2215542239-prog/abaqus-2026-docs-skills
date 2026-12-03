# Chapter 006: Python commands / Annotation commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Annotation object、AnnotationsToPlotArray object、Arrow object、Text object、Viewport object

## 核心要点
本章定义视口注释对象（箭头 Arrow、文字 Text）及其叠放顺序管理。需要在结果图、报告截图上程序化添加标注、引线时查阅。

## 关键概念
- **Annotation**：抽象基类，无显式构造器；Arrow 与 Text 派生自它。访问路径：`import annotationToolset`；`mdb.annotations[name]`、`session.odbs[name].userData.annotations[name]`、`session.viewports[name].annotationsToPlot[i]`。
- **AnnotationsToPlotArray**：视口中待绘制注释的有序序列，提供按索引调整叠放次序的方法。
- **锚点（anchor）**：SymbolicConstant 九宫格位置（BOTTOM_LEFT … TOP_RIGHT），或两个 Float（视口宽/高百分比），或三个 Float（模型坐标系点）。
- **偏移（offset/startPoint/endPoint）**：相对锚点的毫米偏移对。

## 命令与 API

### Annotation 基类方法（叠放顺序与移动）
- `bringToFront()`、`sendToBack()`：置顶/置底
- `bringForward()`、`sendBackward()`：上移/下移一层
- `moveBefore(...)`、`moveAfter(...)`：移到同一仓库中另一对象之前/之后（必填参数在提取文本中缺失，按惯例为另一 Annotation 对象引用）
- `translate(...)`：在视口平面内平移（参数在提取文本中缺失）

### AnnotationsToPlotArray
- `bringForward(index)` 及对应的同族方法：按序列索引调整注释次序。

### Arrow(name, startPoint=(0,0), endPoint=(0,0), startAnchor=BOTTOM_LEFT, endAnchor=BOTTOM_LEFT, startHeadStyle=NONE, endHeadStyle=FILLED_ARROW, startGap=0.0, endGap=0.0, color="White", lineStyle=SOLID, lineThickness=VERY_THIN)
- 创建路径：`mdb.Arrow`、`session.odbs[name].userData.Arrow`
- `startPoint`/`endPoint`：相对 startAnchor/endAnchor 的 X/Y 毫米偏移
- 头部样式：ARROW、FILLED_ARROW、HOLLOW_CIRCLE、FILLED_CIRCLE、HOLLOW_DIAMOND、FILLED_DIAMOND、HOLLOW_SQUARE、FILLED_SQUARE、NONE
- `startGap`/`endGap`：端点与箭头头部间距（mm）；`lineStyle`：SOLID/DASHED/DOTTED/DOT_DASH；`lineThickness`：VERY_THIN/THIN/MEDIUM/THICK
- 异常：InvalidNameError

### Text(name, text="", offset=(0,0), anchor=BOTTOM_LEFT, referencePoint=BOTTOM_LEFT, rotationAngle=0.0, color="White", font="-*-verdana-medium-r-normal--120-*", backgroundStyle=TRANSPARENT, backgroundColor=…, box=OFF, justification=JUSTIFY_LEFT)
- 创建路径：`mdb.Text`、`session.odbs[name].userData.Text`
- `referencePoint`：文本自身框内的参考点（宽高百分比九宫格），anchor 决定参考点落在视口何处
- `backgroundStyle`：MATCH / TRANSPARENT（默认）/ OTHER；`box`：是否画边框；`justification`：JUSTIFY_LEFT/JUSTIFY_CENTER/JUSTIFY_RIGHT（多行文本对齐）
- `rotationAngle`：绕 referencePoint 的旋转角度（度）

### Viewport.plotAnnotation(annotation, index=0)
把注释对象绘入视口的注释序列，index 指定位置。

## 代码示例
```python
import annotationToolset
from abaqusConstants import *
arrow = mdb.Arrow(name='Arrow-1', startAnchor=(50, 50),
    endAnchor=CENTER, endHeadStyle=FILLED_ARROW, color='Red')
text = mdb.Text(name='Text-1', text='Max stress here',
    anchor=TOP_LEFT, offset=(10, -5), box=ON)
vp = session.viewports['Viewport: 1']
vp.plotAnnotation(annotation=text, index=0)
text.bringToFront()
```
- **说明**：创建一个指向视口中心的红色箭头与带边框的文字注释，把文字绘入视口并置顶。

## 常见误区
- **混淆 anchor 与 referencePoint**：anchor 定位到视口；referencePoint 是文本框自身的对齐点，两者配合决定最终落位。
- **以为 Arrow 默认有起点箭头**：startHeadStyle 默认为 NONE，需要起点头部须显式指定。
- **offset 当成像素**：所有 offset/point 单位是毫米（相对锚点），不是像素也不是百分比。

## 要点速记
1. 注释对象建在 `mdb` 或 `session.odbs[name].userData` 下，再用 `Viewport.plotAnnotation` 上屏。
2. 叠放次序用 bringToFront/sendToBack/bringForward/sendBackward/moveBefore/moveAfter 管理。
3. 锚点三选一：九宫格常量、视口百分比二元组、模型坐标三元组。
4. 文字背景默认 TRANSPARENT，要底纹设 backgroundStyle=OTHER/MATCH。
5. 修改后若被遮挡，先检查注释栈次序而非坐标。

## 关联
- **ch013**：注释绘入的 Viewport/Canvas 对象。
- **ch020**：ViewportAnnotationOptions 等显示选项。
- **外部概念**：annotationToolset 模块、视口坐标系与模型坐标系换算。
