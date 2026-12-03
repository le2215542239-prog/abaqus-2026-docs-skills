# Chapter 064: Python commands / Sketcher commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：ConstrainedSketch、ConstrainedSketchConstraint、ConstrainedSketchDimension、ConstrainedSketcherOptions、ConstrainedSketchGeometry、ConstrainedSketchGeometryArray、ConstrainedSketchImageOptions、ConstrainedSketchOptions、ConstrainedSketchParameter、ConstrainedSketchVertex、ConstrainedSketchVertexArray object

## 核心要点
本章覆盖 Sketcher 脚本接口：`ConstrainedSketch`（草图创建与编辑方法全集）、几何创建（Line/Arc/Circle/Spline/Fillet 等）、约束与尺寸、参数化（Parameter）、sketch 级与会话级选项。写参数化建模脚本时高频使用。

## 关键概念
- **ConstrainedSketch**：`mdb.models[name].sketches[name]`；创建 `mdb.models[name].ConstrainedSketch(name, sheetSize, gridSpacing=None, transform=None)`；transform 为 3×4 矩阵（旋转轴 + 平移向量），默认草图位于 X–Y 平面、居中于原点。复制构造 `ConstrainedSketch(name, objectToCopy)`；复制名为 `__edit__` 时保留参考几何与变换矩阵，否则剥离参考几何并置单位阵。`ConstrainedSketchFromGeometryFile(name, geometryFile)` 从 ACIS 文件建草图。
- **ConstrainedSketchGeometry 成员**：`id`、`curveType`（ARC/CIRCLE/ELLIPSE/LINE/SPLINE）、`type`（REGULAR/REFERENCE/CONSTRUCTION）、`pointOn`。
- **findAt(coordinates, printWarning=True)**：geometry/vertex 数组按坐标定位对象。
- **Parameter**：`sketches[name].Parameter(name, path='', expression='', previousParameter='')` 创建参数并可绑定尺寸；同名参数不允许，previousParameter 形成顺序链。
- **选项两级**：`sketches[name].sketchOptions`（ConstrainedSketchOptions，单个草图）与 `session.sketcherOptions`（ConstrainedSketcherOptions，全局）。

## 命令与 API
ConstrainedSketch 主要方法（路径 `mdb.models[name].sketches[name]`）：
- 几何：`Line(point1, point2)`、`ConstructionLine(point1, point2)`、`CircleByCenterPerimeter(center, point1)`、`ConstructionCircleByCenterPerimeter(...)`、`Arc3Points(point1, point2, point3)`、`ArcByCenterEnds(center, point1, point2, direction)`（direction=CLOCKWISE/COUNTERCLOCKWISE，顺时针从 point1 到 point2）、`ArcByStartEndTangent(point1, point2, vector)`、`EllipseByCenterPerimeter(center, axisPoint1, axisPoint2)`、`Spline(points, constrainPoints=True)`（大点集可设 False 提速）、`FilletByRadius(radius, curve1, nearPoint1, curve2, nearPoint2)`（半径失败抛 RangeError）、`Spot(point)`、`rectangle(point1, point2)`（四条线成矩形）。均返回 ConstrainedSketchGeometry（失败 None）。
- 编辑：`move(vector, objectList)`、`rotate(centerPoint, angle, objectList)`、`scale(scaleValue, scaleCenter, objectList)`、`copyMirror(...)`、`copyMove(vector, objectList)`、`copyRotate(centerPoint, angle, objectList)`、`copyScale(scaleValue, scaleCenter, objectList)`、`offset(distance, objectList, side, filletCorners=None)`（side=LEFT/RIGHT）、`linearPattern(number1, spacing1, angle1, vertexList=(), geomList=(), number2=1, spacing2=spacing1, angle2=angle1+90)`（1≤number≤1000，至少一个方向>1）、`radialPattern(number, totalAngle, centerPoint)`（2≤number≤1000；±360° 为整圈特例）、`mergeVertices(value, vertexList)`、`autoTrimCurve(curve1, point1|parameter1)`、`breakCurve(curve1, point1, curve2, point2)`、`trimExtendCurve(curve1, point1, curve2, point2)`、`dragEntity(entity, points)`、`removeGapsAndOverlaps(tolerance, geomList)`、`repairShortEdges(tolerance=-1.0, geomList)`、`retrieveSketch(sketch)`、`autoDimension(...)`。
- 其他：`assignCenterline(line)`（旋转特征中心线）、`assignCenterOfTwist(point)`、`setPrimaryObject(option)`（STANDALONE/SUPERIMPOSE）、`unsetPrimaryObject()`、`resetView()`、`undo()`、`deleteParameter(name)`、`writeAcisFile(fileName, version=None)`、`writeIgesFile(filename, flavor=None)`（STANDARD/AUTOCAD/SOLIDWORKS/JAMA/MSBO）、`print()`（打印统计）。
- 尺寸：`AngularDimension(...)`、`HorizontalDimension(...)`、`RadialDimension(curve, textPoint, value=None, reference=False, majorRadius=None, minorRadius=None)`、`VerticalDimension(...)`：均有 textPoint（文本位置）、value、reference（False 时仅测量不驱动）；ellipse 时 major/minorRadius 与 value 互斥。
- 约束：Coincident（两顶点/顶点与几何/同类型几何重合）、Concentric（圆/弧/椭圆/点同心）、Fixed（固定位置与形状）、Perpendicular、EqualDistance（中点顶点与两顶点/两线等距，需 vertex 参数）、`TangentConstraint(...)` 相切。
- 几何查询：`geometry.getVertices()`、`geometry.getLength()`、`geometry.getPointAtDistance(point, distance, percentage=False)`。
- `ConstrainedSketchOptions.setValues(sheetSize=None, gridSpacing=None, grid=ON, gridFrequency=1, dimensionTextHeight=12.0, decimalPlaces=None(0–6), constructionGeometry=ON, gridSnap=ON, preselection=ON, sheetAuto=ON, gridOrigin=(0,0), gridAngle=0.0, viewStyle=REGULAR, addImpliedConstraints=ON, maxCoplanarEntities=300, autoConstrainAngularTolerance=0.01, autoConstrainLinearTolerance=1e-6, autoConstrainOptions=(PARALLEL, PERPENDICULAR, IDENTICAL, TANGENT, CONCENTRIC, EQUALRADIUS), dragMethod=MINIMUM_MOVE, editMethod=STANDARD)`；viewStyle 另可取 AXISYM；drag/editMethod 取 MINIMUM_MOVE/STANDARD/WEIGHTED/RELAXATION。`ConstrainedSketcherOptions.setValues(...)` 为全局版（无 sheet/grid 系参数）。
- `ConstrainedSketchImageOptions.setValues(imageName='', showImage=OFF, origin=(0,0), xScale=1.0, yScale=1.0, translucency=1.0)`：负 scale 镜像；imageName 取自 session.images repository。

## 代码示例
```python
m = mdb.models['Model-1']
s = m.ConstrainedSketch(name='profile', sheetSize=200.0)
# 画矩形 + 圆角
s.rectangle(point1=(0.0, 0.0), point2=(80.0, 40.0))
g = s.geometry
s.FilletByRadius(radius=5.0, curve1=g[2], nearPoint1=(80, 40),
                 curve2=g[3], nearPoint2=(80, 40))
# 尺寸驱动
s.HorizontalDimension(vertex1=s.vertices[0], vertex2=s.vertices[1],
                      textPoint=(40, -10), value=80.0)
# 参数化
s.Parameter(name='width', expression='80.0')
# 清理导入草图
s.removeGapsAndOverlaps(tolerance=0.01, geomList=s.geometry.values())
```
- **说明**：演示建草图、几何与圆角、尺寸、参数、导入草图清理。旧例为 Python 2 语法风格，按原文思路保留。

## 常见误区
- **忘记 sheetSize**：ConstrainedSketch 必须给 sheetSize；gridSpacing 默认约 2% sheetSize。
- **reference 维度当驱动用**：reference=True 的尺寸只测量不约束。
- **点序写反导致圆弧方向错**：ArcByCenterEnds 从 point1 顺时针/逆时针到 point2，direction 参数别漏。
- **大点集 Spline 不松约束**：constrainPoints=False 可显著提速。
- **linearPattern 两个方向都为 1**：至少一个方向 number>1，否则 AbaqusException。

## 要点速记
1. 草图几何方法失败返回 None，脚本里要检查返回值。
2. findAt 是定位几何/顶点的通用手段，坐标用 (X, Y) 对。
3. 参数化用 Parameter + expression；尺寸 reference=False 才驱动几何。
4. 导入草图先 removeGapsAndOverlaps 再 repairShortEdges。
5. setPrimaryObject(SUPERIMPOSE) 可叠画到当前视口，用完 unsetPrimaryObject。
6. 全局 sketcher 行为（autoConstrain 容差、drag/editMethod）走 session.sketcherOptions。

## 关联
- **ch023**：Feature commands（草图被拉伸/旋转特征消费）。
- **ch008**：Basic geometry commands（几何数组的底层对象模型）。
- **ch063**：session.sketcherOptions 挂载点。
- **外部概念**：参数化草图、约束求解（MINIMUM_MOVE 等模式）。
