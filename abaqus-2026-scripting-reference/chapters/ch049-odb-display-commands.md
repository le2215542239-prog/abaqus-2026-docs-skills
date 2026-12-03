# Chapter 049: Python commands / Odb Display commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：OdbDisplay、CommonOptions、ContourOptions、DefaultOdbDisplay、DisplayBodyOptions、OrientationOptions、SuperimposeOptions、SymbolOptions、ViewCut、ViewerOptions

## 核心要点
Odb Display 命令控制可视化模块中 ODB 的显示方式：渲染样式、云图、符号、剖切（ViewCut）、叠加、显示体、方向符号等。脚本化出图（云图截图、剖切面动画）时查阅本章。对象挂在 `session.viewports[name].odbDisplay`（或 layers 下的 odbDisplay）。

## 关键概念
- **OdbDisplay / DefaultOdbDisplay**：视口 ODB 显示状态对象；承载 commonOptions、contourOptions、symbolOptions、viewCuts 等成员。
- **CommonOptions.setValues(...)**：通用显示选项；`renderStyle`=WIREFRAME/FILLED/HIDDEN/SHADED（默认 SHADED）；`visibleEdges`=ALL/EXTERIOR（默认）/FEATURE/FREE/NONE（NONE 仅 SHADED 可用）；`deformationScaling`=AUTO（默认）/UNIFORM/NONUNIFORM 配 `uniformScaleFactor`/`nonuniformScaleFactor`；边线颜色 `edgeColorWireHide`（默认 "White"）/`edgeColorFillShade`（"Black"）；线型 SOLID/DASHED/DOTTED/DOT_DASH，线宽 VERY_THIN/THIN/MEDIUM/THICK；标签开关 `elemLabels`/`faceLabels`/`nodeLabels`（均默认 OFF，颜色默认 Cyan/Red/Yellow）；节点符号 `nodeSymbolType`=HOLLOW_CIRCLE（默认）等十种；`elementShrink`+`elementShrinkFactor`（默认 5%，上限 90）；`normals`+`normalDisplay`（ELEMENT/SURFACE）。
- **ContourOptions**：云图；`contourType`=LINE/BANDED（默认）/QUILT/ISOSURFACE；`contourMethod`=TEXTURE_MAPPED（默认）/TESSELLATED；`contourStyle`=UNIFORM（默认）/CONTINUOUS，`numIntervals` 2–24（默认 12）；`intervalType`=UNIFORM/LOG/USER_DEFINED；范围 `maxAutoCompute`/`minAutoCompute`（默认 ON）与 `maxValue`/`minValue`；动画限值 `animationAutoLimits`=FIRST_AND_LAST/CURRENT_FRAME/RECOMPUTE_EACH_FRAME/ALL_FRAMES（默认）；色谱 `spectrum`（默认 "Rainbow"）；越限颜色 `outsideLimitsMode`=SPECTRUM/SPECIFY 配 `outsideLimitsAboveColor`（"Grey80"）/`outsideLimitsBelowColor`（"Grey20"）；`tickmarkPlots` 线单元刻度图。
- **ViewCut(name, shape, ...)**：剖切；`shape`=PLANE/CYLINDER/SPHERE/ISOSURFACE；定义方式二选一：`origin`+`normal`/`axis2`/`cylinderAxis`，或 `csysName`（DatumCsys 名）；ISOSURFACE 不需要 origin/normal。`followDeformation`（默认 OFF）配 `referenceFrame`=FIRST_FRAME（默认）/LAST_FRAME/CURRENT_FRAME；`overrideAveraging`（默认 ON）把等值面单元场设为 compute-average 阈值 100%。`setValues` 参数：`angle`、`motion`=TRANSLATE（默认）/ROTATE、`position`、`radius`、`rotationAxis`（默认 AXIS_2）、`value`（ISOSURFACE 值）、`showModelAboveCut`（默认 OFF）/`showModelOnCut`（ON）/`showModelBelowCut`（ON）/`showFreeBodyCut`（OFF）。`updateVariable()` 使等值面与当前主变量一致。成员 `active`、`cutRange`、`crossSectionalArea`（free body cut 时截面积）。
- **SymbolOptions**：符号（箭头/矢量）显示选项；**OrientationOptions**：坐标系/材料方向显示；**DisplayBodyOptions**：显示体样式；**SuperimposeOptions**：叠加图（多 ODB/多步叠加）；**ViewerOptions**：查看器级选项。

## 代码示例
```python
vp = session.viewports['Viewport: 1']
od = vp.odbDisplay
od.commonOptions.setValues(renderStyle=SHADED, visibleEdges=FEATURE,
                           deformationScaling=UNIFORM, uniformScaleFactor=2.0)
od.contourOptions.setValues(contourType=BANDED, numIntervals=16,
                            intervalType=UNIFORM, spectrum='Reversed Rainbow',
                            minAutoCompute=OFF, minValue=0.0)
od.ViewCut(name='Cut-1', shape=PLANE, origin=(0,0,0), normal=(1,0,0),
           showModelAboveCut=OFF, followDeformation=ON)
```
- **说明**：演示渲染样式与变形缩放、云图区间与色谱定制、平面剖切（跟随变形）的创建。

## 常见误区
- **NONE 边线限制**：visibleEdges=NONE 只在 renderStyle=SHADED 下合法。
- **云图范围**：设 maxValue/minValue 前须关对应 *AutoCompute，否则被自动范围覆盖。
- **ViewCut 参数互斥**：origin 与 csysName 二选一；ISOSURFACE 形状不需要 origin/normal。
- **等值面平均**：overrideAveraging 默认 ON 会强制 compute-average；要保留当前场选项须显式 OFF。

## 要点速记
1. 显示选项修改统一用 `setValues(...)`，可用 `options=` 从另一个对象复制再覆盖。
2. 云图三要素：contourType、intervalType/numIntervals、spectrum。
3. 剖切后默认显示切面上和切面下模型，上方模型默认隐藏。
4. 动画云图限值用 animationAutoLimits 控制（默认 ALL_FRAMES）。
5. 所有选项挂在 viewport 的 odbDisplay 成员树（含 layer 变体路径）。

## 关联
- **ch013**：Canvas/Viewport 命令（viewport 容器）。
- **ch047**：Odb 对象（odbDisplay 关联的数据源）。
- **ch054**：Path/Probe（自由体切面 showFreeBodyCut 与 FreeBody 配合）。
- **外部概念**：Visualization 模块 GUI 选项对话框的一一对应关系。
