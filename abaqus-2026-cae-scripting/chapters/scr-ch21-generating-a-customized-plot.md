# Chapter scr-21: Putting it all Together: Abaqus Scripting Interface Examples / Generating a customized plot

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Opening the tutorial output database / Opening an output database and displaying a contour plot / Printing a contour plot at the end of each step

## 核心要点
演示如何用脚本打开教程输出数据库 `viewer_tutorial.odb`，创建视口、显示变形云图（contour on deformed shape），并把云图打印为 PNG 文件——包括"每个分析步末帧各输出一张"的批处理模式。适合写无人值守的后处理报告脚本。

## 关键概念
- **`visualization.openOdb(path=...)`**：打开 ODB 并返回 Odb 对象，供视口显示；与 `session.openOdb` 等价路径之一。
- **`session.Viewport(name, origin, width, height)`**：创建视口，`origin` 为左下角像素坐标。
- **`displayedObject`**：通过 `myViewport.setValues(displayedObject=myOdb)` 把 ODB 关联到视口。
- **`plotState=(CONTOURS_ON_DEF,)`**：显示变形图上的云图（`abaqusConstants` 中的 SymbolicConstant）。
- **`setFrame(step=i, frame=j)`**：Python 索引从 0 开始——第 3 个 step 用 `step=2`，第一帧 `frame=0`。
- **`contourOptions.setValues(numIntervals, maxAutoCompute=OFF, maxValue, minAutoCompute=OFF, minValue)`**：固定云图区间使多张图可比。
- **`session.printToFile(fileName, format=PNG, canvasObjects=(myViewport,))`**：把视口渲染为图像文件。

## 命令与 API
| API | 作用 |
| --- | --- |
| `abaqus fetch job=viewer_tutorial` | 取回教程 ODB |
| `abaqus fetch job=viewerOpenOdbAndContour` / `viewerPrintContours` | 取回示例脚本 |
| `session.printOptions.setValues(rendition=COLOR, vpDecorations=OFF, vpBackground=OFF)` | 彩色输出、去装饰、去黑底 |
| `session.psOptions.setValues(orientation=LANDSCAPE)` | PostScript 横版 |
| `myViewport.viewportAnnotationOptions.setValues(triad=OFF, title=OFF, state=OFF)` | 关闭坐标三脚架/标题/状态标注 |
| `myViewport.odbDisplay.basicOptions.setValues(coordSystemDisplay=OFF)` | 关闭坐标系显示 |

## 代码示例
```python
from abaqus import *
from abaqusConstants import *
import visualization

myViewport = session.Viewport(name='Print contour plot after each step',
    origin=(10, 10), width=150, height=100)
try:
    myOdb = visualization.openOdb(path='viewer_tutorial.odb')
except (AbaqusException) as value:
    print('Error:', value)
myViewport.setValues(displayedObject=myOdb)
myViewport.odbDisplay.display.setValues(plotState=(CONTOURS_ON_DEF,))

mySteps = myOdb.steps
numSteps = len(mySteps)
myViewport.odbDisplay.contourOptions.setValues(numIntervals=10,
    maxAutoCompute=OFF, maxValue=0.1,
    minAutoCompute=OFF, minValue=0.0)

for i in range(numSteps):
    stepKey = list(mySteps.keys())[i]
    step = mySteps[stepKey]
    numFrames = len(step.frames)
    myViewport.odbDisplay.setFrame(step=i, frame=numFrames-1)
    fileName = stepKey.replace(' ', '')
    session.printToFile(fileName, PNG, (myViewport,))
```
- **说明**：遍历 ODB 全部分析步，跳到每步最后一帧显示云图，并以去除空格的 step 名为文件名批量输出 PNG。

## 常见误区
- **忘记索引从 0 起**：`setFrame(step=2, frame=0)` 是"第 3 步第 1 帧"；按 1 起算会错位或越界。
- **不固定云图上下限**：自动缩放会使不同帧的颜色不可比；须设 `maxAutoCompute=OFF`/`minAutoCompute=OFF` 并显式给 `maxValue`/`minValue`。
- **直接打印默认视口**：默认黑底和视口装饰会进图片；用 `vpBackground=OFF`、`vpDecorations=OFF` 清除。
- **ODB 打开失败未处理**：`openOdb` 抛 `AbaqusException`，批量脚本应用 try/except 包裹。

## 要点速记
1. 用 `visualization.openOdb(path=...)` 打开 ODB，再用 `setValues(displayedObject=...)` 绑定视口。
2. 用 `plotState=(CONTOURS_ON_DEF,)` 在变形图上显示云图。
3. 用 `odbDisplay.setFrame(step=i, frame=j)` 定位帧，索引从 0 起。
4. 固定 `contourOptions` 的 min/max，保证多张图图例一致。
5. 用 `session.printToFile(fileName, PNG, (viewport,))` 输出 PNG。
6. 打印前关掉 `viewportAnnotationOptions` 里的 triad/title/state，画面更干净。

## 关联
- **scr-ch25**：从 ODB 读取场/历史数据（本例只显示不读数）。
- **scr-ch22**：同样基于教程 ODB 的参数化研究脚本。
- **外部概念**：Python 异常处理、0 基索引。
