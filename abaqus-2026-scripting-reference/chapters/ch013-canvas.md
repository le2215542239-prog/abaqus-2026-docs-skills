# Chapter 013: Python commands / Canvas commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：AttributeColorMap object、DrawingArea object、Layer object、Viewport object、ImageOptions object、MovieOptions object、Highlight commands

## 核心要点
本章覆盖画布层对象：Viewport（视口）、Layer（叠加层）、AttributeColorMap（按属性着色）、背景图/影片（ImageOptions/MovieOptions）与高亮命令。编写自动截图、多视口布局、按材料/截面着色脚本时查阅。

## 关键概念
- **Viewport**：`session.viewports[name]`，画布上的显示窗口；构造器 `session.Viewport(name, origin=(0,0), width=120.0, height=80.0, border=ON, titleBar=ON, titleStyle=SYSTEM, customTitleString="")`；width/height ∈ [30, 屏幕毫米数]，超限 RangeError；**最后一个视口不可删**（SystemError）。
- **DrawingArea**：画布绘制区；成员 `width`、`height`（mm）、`origin`（左下角坐标）。
- **Layer**：`session.viewports[name].Layer(name, copyViewName=…)`；displayMode=OVERLAY 时各层各显示一个 Displayable（Part/Assembly/ConstrainedSketch/Odb/XYPlot）；成员 `displayedObject`、`view`、`odbDisplay`；`moveBefore(name)`/`moveAfter(name)` 调层序。
- **AttributeColorMap**：`session.viewports[name].colorMappings[name]`；`mapType` ∈ MATERIAL_MAP/SECTION_MAP/PART_MAP/ELSET_MAP/AVERAGING_REGION_MAP/ELTYPE_MAP。
- **Highlight 命令**：`highlight(object)`，在当前视口高亮单个对象（MDB 支持 Vertex/Edge/Face/Surface/Cell/Node/Element/Feature/Datum/Instance/Set/Load/BC/Predefined field/Display group；ODB 支持 Node/Element/Display group；同时高亮 surface 和 face 时仅高亮 face 的边）。

## 命令与 API

### Viewport 关键方法
- 布局：`makeCurrent()`、`maximize()`、`minimize()`、`restore()`、`offset(deltaX=0, deltaY=0)`、`bringToFront()`、`sendToBack()`
- 刷新/性能：`disableRefresh()`/`enableRefresh()`、`forceRefresh()`（脚本结束前强制刷新，否则默认只在脚本结束时累计刷新一次）、`disableColorCodeUpdates()`/`enableColorCodeUpdates()`（大量着色操作时显著提速，着色 OFF 时无效）
- 着色：`setColor(initialColor, translucency=…)`（'As is' 时 translucency 无效）、`setColor(colorMapping=…)`（用 AttributeColorMap）、`setColor(leaf=…, edgeColorWireHide=…, edgeColorFillShade=…, fillColor=…, nodeSymbolColor/Type/Size=…)`；`enableMultipleColors()`/`disableMultipleColors()`
- 查询：`getActiveElementLabels(useCut=…, printResults=…)`、`getActiveNodeLabels(...)`（dict，键 OdbInstance 名；displayedObject 非 Odb 返回 None）、`getPrimVarMinMaxLoc()`（dict：min/max 的 instance 名、单元/节点标签、位置；非云图返回 None）
- 其他：`addDrawings(names=…)`/`removeDrawings(names=…)`、`timeDisplay(numFrames=0, numSeconds=10, degreesPerFrame=0.0)`（性能计时刷新）
- setValues 附加参数：`displayedObject`、`displayMode`（SINGLE/OVERLAY）、`visibleLayers`、`viewManipLayers`（ALL/CURRENT）、`currentLayer`、`layerOffset`（−1…1）
- 成员：`windowState`（NORMAL/MAXIMIZED/MINIMIZED）、`currentWidth/currentHeight/currentOrigin/iconOrigin`、`applyLinkedCommands`（ON，视口联动）、`colorMappings` 仓库、`layers` 仓库、`view/odbDisplay/partDisplay/assemblyDisplay/viewportAnnotationOptions/lightOptions/imageOptions/movieOptions/animationController/annotationsToPlot/drawings`、`initialColor`（'As is'/'Default'/十六进制）、`animationConnect`

### AttributeColorMap 方法
- `setValues(overrides=…, defaultOverrides=…)`：至少给一个。字典键为属性名（如 'Part-1'），值为 `(0|1, wire色, edge色, face色)` 四元组，0/1 为激活状态
- `updateOverrides(...)`：追加覆盖；`setDefaults()`：复位
- defaultOverrides 可含尚未创建的键，对象创建时自动取色；成员另有 `attributeColors`

### ImageOptions / MovieOptions.setValues(...)（两者同构）
- `imageName`/`movieName`（session 仓库中的名字）、`showImage`/`showMovie`（OFF）
- `positionMethod`：FIT_TO_VIEWPORT（默认，配 `fitMethod` BEST_FIT/FIT_WIDTH/FIT_HEIGHT）/ AUTO_ALIGN（配 `alignment` 九宫格 + xScale/yScale）/ MANUAL（配 xScale/yScale + `origin`）
- `xScale`/`yScale` 负值 = 镜像翻转（位置不变）；`translucency` 0.0–1.0（0 全透明 1 不透明）；`options` 可从另一 Options 对象复制，其他参数覆盖之
- 异常 RangeError

## 代码示例
```python
vp = session.Viewport(name='VP-2', origin=(100, 10), width=150, height=100)
vp.makeCurrent()
vp.setValues(displayedObject=session.odbs['result.odb'])
# 按材料着色
vp.setColor(colorMapping=vp.colorMappings['Material'])
# 背景图
vp.imageOptions.setValues(imageName='logo', showImage=ON,
    positionMethod=AUTO_ALIGN, alignment=BOTTOM_RIGHT, translucency=0.8)
vp.forceRefresh()
```
- **说明**：创建视口、显示 ODB、按材料映射着色并叠加半透明背景图，最后强制刷新。

## 常见误区
- **脚本中截图不刷新**：脚本内循环改显示后直接 printToFile 可能拿到旧帧，先 `forceRefresh()`。
- **大循环不改色不提速**：`disableColorCodeUpdates` 只在 color coding ON 时有效；反之也无副作用，但别指望它提速几何操作。
- **overrides 值少元素**：四元组 (0|1, wire, edge, face) 缺一不可。
- **删唯一视口**：最后一个 Viewport 不可删除（SystemError）。

## 要点速记
1. 一切视口操作经 `session.viewports[name]`；新视口用 `session.Viewport(...)`。
2. 批量脚本先 disableRefresh，结束 forceRefresh。
3. 按属性着色用 `setColor(colorMapping=…)` + AttributeColorMap 的 updateOverrides。
4. OVERLAY 模式用 Layer 仓库与 visibleLayers 控制叠加显示。
5. 高亮调试用全局 `highlight(object)`，一次一个对象。

## 关联
- **ch005**：animationController、Movie/ImageAnimation。
- **ch006**：annotationsToPlot 注释序列。
- **ch018/ch019**：Leaf 对象与 display group 着色。
- **ch020**：各类 *DisplayOptions 与 LightOptions。
- **外部概念**：canvas 坐标系（毫米）、Displayable 抽象类型。
