# Chapter scr-02: About the Abaqus Scripting Interface / Creating a part

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：The example script；How does the script work?

## 核心要点
通过一个完整的最小示例演示 ASI 脚本如何复现 Abaqus/CAE 的建模操作：创建模型、草图、拉伸成三维变形体零件，并在新视口中着色显示。

## 关键概念
- **`from abaqus import *`**：导入 `mdb`、`session` 等核心对象入口。
- **`from abaqusConstants import *`**：导入 ASI 定义的 Symbolic Constants（如 `THREE_D`、`DEFORMABLE_BODY`、`SHADED`）。
- **sketch / part 模块**：`import sketch`、`import part` 提供草图与零件相关对象访问，它们是 Python module。
- **`backwardCompatibility.setValues(includeDeprecated=True, reportDeprecated=False)`**：启用向后兼容、不报告废弃命令。
- **模型对象链**：`mdb.Model` → `Model.ConstrainedSketch` → `Model.Part` → `Part.BaseSolidExtrude`；视口属于 `session`。
- **`abaqus fetch job=modelAExample`**：用 fetch 工具把示例脚本复制到工作目录。

## 命令与 API
- `mdb.Model(name='Model A')` — 新建模型。
- `myModel.ConstrainedSketch(name='Sketch A', sheetSize=200.0)` — 在 200×200 图幅上建草图。
- `mySketch.Line(point1=(x1,y1), point2=(x2,y2))` — 画直线段。
- `myModel.Part(name='Part A', dimensionality=THREE_D, type=DEFORMABLE_BODY)` — 建三维变形体零件。
- `myPart.BaseSolidExtrude(sketch=mySketch, depth=20.0)` — 草图拉伸成实体基特征。
- `session.Viewport(name=..., origin=(10,10), width=150, height=100)` — 新建视口。
- `myViewport.setValues(displayedObject=myPart)` — 视口显示零件。
- `myViewport.partDisplayOptions.setValues(renderStyle=SHADED)` — 着色渲染（示例脚本中为 `partDisplay.setValues`，讲解页为 `partDisplayOptions`）。

## 代码示例
```python
"""modelAExample.py — A simple example: Creating a part."""
from abaqus import *
from abaqusConstants import *
backwardCompatibility.setValues(includeDeprecated=True,
                                reportDeprecated=False)
import sketch
import part

myModel = mdb.Model(name='Model A')
mySketch = myModel.ConstrainedSketch(name='Sketch A', sheetSize=200.0)

xyCoordsInner = ((-5, 20), (5, 20), (15, 0), (-15, 0), (-5, 20))
xyCoordsOuter = ((-10, 30), (10, 30), (40, -30), (30, -30), (20, -10),
                 (-20, -10), (-30, -30), (-40, -30), (-10, 30))
for i in range(len(xyCoordsInner)-1):
    mySketch.Line(point1=xyCoordsInner[i], point2=xyCoordsInner[i+1])
for i in range(len(xyCoordsOuter)-1):
    mySketch.Line(point1=xyCoordsOuter[i], point2=xyCoordsOuter[i+1])

myPart = myModel.Part(name='Part A', dimensionality=THREE_D,
    type=DEFORMABLE_BODY)
myPart.BaseSolidExtrude(sketch=mySketch, depth=20.0)

myViewport = session.Viewport(name='Viewport for Model A',
    origin=(10, 10), width=150, height=100)
myViewport.setValues(displayedObject=myPart)
myViewport.partDisplay.setValues(renderStyle=SHADED)
```
- **说明**：完整演示 ASI 脚本骨架——导入、建模、草图循环画线、拉伸成零件、视口显示。

## 常见误区
- **忘了导入 abaqusConstants**：`THREE_D`、`SHADED` 等常量来自 `abaqusConstants`，不导入会 NameError。
- **找不到示例脚本**：示例脚本默认不安装，`abaqus fetch` 失败时需重装并勾选 Abaqus sample problems。

## 要点速记
1. 用 `abaqus fetch job=<scriptName>` 抓取官方示例脚本学习。
2. 脚本开头固定写 `from abaqus import *` 与 `from abaqusConstants import *`。
3. 建模走对象链：`mdb.Model → ConstrainedSketch → Part → BaseSolidExtrude`。
4. 显示走 `session.Viewport` + `setValues(displayedObject=...)`。
5. 用顶点坐标元组 + for 循环批量画草图线段。

## 关联
- **scr-ch01**：脚本的各种运行入口（本例若已在 CAE 中运行，用 File 菜单执行）。
- **scr-ch09**：SymbolicConstants 等 ASI 数据类型详解。
- **scr-ch13**：`mdb`/`session` 所在的对象模型结构。
- **外部概念**：Python 模块导入、元组序列、for 循环。
