# Chapter 063: Python commands / Session commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Session、AutoColors、Color、Drawing、Image、JournalOptions、MemoryReductionOptions、NetworkDatabaseConnector、NumberFormat object

## 核心要点
本章覆盖 `session` 对象的全貌（成员清单）及若干辅助对象：颜色（AutoColors/Color）、自绘图形（Drawing）、图片（Image）、日志选项（JournalOptions）、内存缩减选项、远程 ODB 连接器（NetworkDatabaseConnector）、数字格式（NumberFormat）。查 session 下有什么 repository/选项时看本章。

## 关键概念
- **Session**：Abaqus/CAE 会话顶层对象，所有视口、ODB、XY 数据、打印/动画选项都挂在其下；脚本中全局可用 `session`。
- **sessionState**：字典，键为视口名，值为该视口关联的模型名。
- **Drawing**：用户自绘 OpenGL 风格图元对象（`session.drawings[name]`），通过 setVertices/setNormals/setColors + addArrayDraw/addIndexDraw 渲染。
- **NetworkDatabaseConnector**：访问远程 ODB 的连接器；服务器必须在 Linux 上，只能连远程 ODB，不能连远程 MDB。

## 命令与 API
Session 主要成员（分类摘选）：
- 状态：`attachedToGui`、`replayInProgress`、`kernelMemoryFootprint/MaxFootprint/Limit`（MB）、`currentViewportName`、`sessionState`。
- 选项对象：`journalOptions`、`memoryReductionOptions`、`sketcherOptions`（ConstrainedSketcherOptions）、`viewerOptions`、`animationOptions`、`aviOptions`、`gifOptions`、`imageAnimationOptions`、`imageAnimation`、`mp4Options`、`quickTimeOptions`、`printOptions`、`epsOptions`、`pageSetupOptions`、`pngOptions`、`psOptions`、`svgOptions`、`tiffOptions`、`graphicsOptions/defaultGraphicsOptions`、`graphicsInfo`、`defaultLightOptions`、`defaultViewportAnnotationOptions`、`defaultMesherOptions`、`fieldReportOptions/defaultFieldReportOptions`、`freeBodyReportOptions/defaultFreeBodyReportOptions`、`probeOptions/defaultProbeOptions`、`probeReport/defaultProbeReport`、`currentProbeValues/selectedProbeValues`、`xyReportOptions/defaultXYReportOptions`、`defaultOdbDisplay`、`defaultPlot`、`defaultChartOptions`。
- repository：`viewports`、`odbs`、`scratchOdbs`、`odbData`、`mdbData`、`paths`、`freeBodies`、`streams`、`spectrums`、`xyDataObjects`、`curves`、`xyPlots`、`charts`、`views`、`displayGroups`、`images`、`movies`、`drawings`、`colors`、`queues`、`networkDatabaseConnectors`、`customData`（RepositorySupport）、`autoColors`、`xyColors`、`drawingArea`、`nodeQuery`。
- `AutoColors.setValues(colors)`：colors 为颜色名字符串或 '#RRGGBB' 序列（必填）。
- `Color.setByRGB(rgb)`：rgb 为 3 个 0.0–1.0 Floats；不能修改系统定义颜色。
- `session.Image(name, fileName)`：从文件建 Image；扩展名须为 .bmp/.gif/.jpg/.jpeg/.ico/.pcx/.png/.rgb/.tga/.tif/.xpm 之一；文件不可读/格式不支持/解码失败抛 ValueError。
- `JournalOptions.setValues(replayGeometry=COMPRESSEDINDEX, recoverGeometry=COMPRESSEDINDEX, defaultFormat=None, fieldReportFormat=None, geometryFormat=None)`：replayGeometry/recoverGeometry 取 COORDINATE/INDEX/COMPRESSEDINDEX；三个 Format 为 NumberFormat 对象。
- `MemoryReductionOptions.setValues(reducedMemoryMode=ON, percentThreshold=75.0)`：percentThreshold 为达到 kernelMemoryLimit 百分比时启动缩减模式。
- `NumberFormat(blankPad=ON, format=ENGINEERING, numDigits=6, precision=0)`：format 取 ENGINEERING/SCIENTIFIC/AUTOMATIC；precision=0 表示不截断；创建路径为 `session.(default)fieldReportOptions.NumberFormat` 或 `session.journalOptions.NumberFormat`。
- `session.NetworkDatabaseConnector(name, hostName, directory, remoteAbaqusDriverName='', remoteLoginMechanism=SSH, sshPath='', serverPort=0, connectionPort=0, serverTimeout=86400, allowAutomaticStartup=ON)`：remoteLoginMechanism 取 RSH/SSH；serverPort=0 表示端口自动协商；serverTimeout 为无通信自动退出秒数（86400=1 天）。
- Drawing（`session.drawings[name]`，`Drawing(name)` 重名抛 ValueError）：
  - `setVertices(vertexDimension, vertexData)`：vertexDimension 2–4；不可减少顶点数（ValueError）。
  - `setNormals(normalData)`：每法向 3 个值；只给 1 个则所有顶点共用。
  - `setColors(colorDimension, colorData)`：colorDimension 3–4（第 4 个 alpha 被忽略）；值域 0–1；只给 1 色则共用。
  - `setEdgeColor(edgeColor)` / `setPointColor(pointColor)`：0 或 3 个 Floats；首值 -1 表示用视口背景色。
  - `addArrayDraw(type, startIndex, numVertices, polygonMode=FILL)` / `addIndexDraw(type, indices, polygonMode=FILL)`：type 取 POINTS/LINES/LINE_LOOP/LINE_STRIP/TRIANGLES/TRIANGLE_STRIP/TRIANGLE_FAN/QUADS/QUAD_STRIP；polygonMode 取 FILL/EDGES/POINTS；返回渲染命令总数。
  - `setValues(show=OFF, cullBackfaces=OFF, frontFaceOrder=CCW, smoothShade=ON, edgesInShaded=ON, translucency=1.0, lineSize=0.0, pointSize=0.0, depthTest=ON)`：translucency ∈ [0,1]（>0.3 触发深度排序并禁用双面光照）；lineSize/pointSize ∈ [0,5] mm，0=1 像素。
  - 成员：`vertexCount/normalCount/colorCount` 及各渲染属性。

## 代码示例
```python
# 会话状态与内存
print(session.kernelMemoryFootprint, 'MB')
session.memoryReductionOptions.setValues(percentThreshold=80.0)
# 数字格式与日志
fmt = session.journalOptions.NumberFormat(numDigits=8,
                                          format=SCIENTIFIC)
session.journalOptions.setValues(defaultFormat=fmt,
                                 replayGeometry=COORDINATE)
# 自绘三角形
d = session.Drawing(name='tri')
d.setVertices(3, (0.,0.,0., 1.,0.,0., 0.,1.,0.))
d.setColors(3, (1.,0.,0.))
d.addArrayDraw(TRIANGLES, 0, 3)
d.setValues(show=ON)
# 远程 ODB 连接
session.NetworkDatabaseConnector(name='rmt', hostName='linux1',
    directory='/data/odbs', remoteLoginMechanism=SSH)
```
- **说明**：演示 session 内存/日志选项、NumberFormat、Drawing 图元、远程 ODB 连接器。

## 常见误区
- **试图用 NetworkDatabaseConnector 连 Windows 上的 ODB**：服务器必须在 Linux；也不能访问远程 MDB。
- **setVertices 后想缩小数组**：顶点/法向/颜色数组只能增不能减，否则 ValueError。
- **translucency>0.3 时期待双面光照**：深度排序副作用是禁用半透明面双面光照。
- **Drawing 未 show**：默认 show=OFF，必须 setValues(show=ON) 才渲染。
- **修改系统颜色**：Color.setByRGB 只作用于用户定义颜色。

## 要点速记
1. `session` 是所有后处理对象的总入口，先查成员再深入各 repository。
2. 打印/动画/XY/探针选项对象都是"先 setValues 再执行命令"的模式。
3. replay/recovery 文件几何格式默认 COMPRESSEDINDEX，调试回放时改 COORDINATE。
4. 大模型关注 kernelMemoryFootprint 与 memoryReductionOptions。
5. Image 创建认文件扩展名；Drawing 用于插件级自定义渲染。

## 关联
- **ch055/ch056**：odbData/mdbData、绘图选项对象。
- **ch058**：Print commands（printOptions 等成员的使用）。
- **ch072**：Utility and View commands（View object、SymbolicConstant）。
- **外部概念**：Abaqus/CAE 会话架构（kernel/GUI）、OpenGL 图元渲染。
