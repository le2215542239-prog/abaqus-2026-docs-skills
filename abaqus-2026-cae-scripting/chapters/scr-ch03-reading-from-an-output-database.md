# Chapter scr-03: About the Abaqus Scripting Interface / Reading from an output database

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：The example script；How does the script work?；Summary

## 核心要点
演示用 ASI 打开输出数据库（ODB）、对不同分析步末帧的场输出做加减运算（叠加/差值），并把计算结果直接以云图显示——无需把新数据写回 ODB。

## 关键概念
- **`import visualization`**：导入复现 Abaqus/CAE Visualization 模块（Abaqus/Viewer）功能的命令集。
- **ODB 对象层次**：`odb.steps['Step-1']` → `step.frames[-1]` → `frame.fieldOutputs['U']`；Python 索引 `0` 为第一个元素、`-1` 为最后一个元素。
- **场输出运算**：`FieldOutput` 对象可直接相减，如 `deltaStress = stress2 - stress1`，结果仍可被视口显示。
- **deformed/primary variable**：deformed variable 决定变形形状；primary variable 决定云图/符号图绘制的量。
- **`odbDisplay`**：视口中控制 ODB 显示的对象（`setDeformedVariable`、`setPrimaryVariable`、`display.setValues`）。

## 命令与 API
- `visualization.openOdb(path='viewer_tutorial.odb')`（讲解页写作 `session.openOdb(path=odbPath)`）— 打开 ODB。
- `myViewport.setValues(displayedObject=myOdb)` — 视口显示 ODB 默认图。
- `myOdb.steps['Step-1']` / `step.frames[-1]` / `frame.fieldOutputs['S']` — 逐级取数据。
- `myViewport.odbDisplay.setDeformedVariable(deltaDisplacement)` — 设变形变量。
- `myViewport.odbDisplay.setPrimaryVariable(field=deltaStress, outputPosition=INTEGRATION_POINT, refinement=(INVARIANT, 'Mises'))` — 设主变量为 Mises 应力。
- `myViewport.odbDisplay.display.setValues(plotState=(CONTOURS_ON_DEF,))` — 在变形形状上绘云图。
- 取示例：`abaqus fetch job=odbExample` 与 `abaqus fetch job=viewer_tutorial`。

## 代码示例
```python
"""odbExample.py — 打开 ODB，叠加两个分析步末帧的变量并绘云图。"""
from abaqus import *
from abaqusConstants import *
import visualization

myViewport = session.Viewport(name='Superposition example',
    origin=(10, 10), width=150, height=100)
myOdb = visualization.openOdb(path='viewer_tutorial.odb')
myViewport.setValues(displayedObject=myOdb)

firstStep = myOdb.steps['Step-1']
secondStep = myOdb.steps['Step-2']
frame1 = firstStep.frames[-1]
frame2 = secondStep.frames[-1]

displacement1 = frame1.fieldOutputs['U']
displacement2 = frame2.fieldOutputs['U']
stress1 = frame1.fieldOutputs['S']
stress2 = frame2.fieldOutputs['S']

deltaDisplacement = displacement2 - displacement1
deltaStress = stress2 - stress1

myViewport.odbDisplay.setDeformedVariable(deltaDisplacement)
myViewport.odbDisplay.setPrimaryVariable(field=deltaStress,
    outputPosition=INTEGRATION_POINT, refinement=(INVARIANT, 'Mises'))
myViewport.odbDisplay.display.setValues(plotState=(CONTOURS_ON_DEF,))
```
- **说明**：读 ODB → 取两 step 末帧的 U/S → 相减得到第二步加载引起的增量 → 直接云图显示增量结果。

## 常见误区
- **以为算出来的新场必须写回 ODB 才能显示**：ASI 允许直接显示未写回 ODB 的 `FieldOutput` 计算结果。
- **索引从 1 开始数**：Python 序列从 0 起，`-1` 指末元素；`frames[-1]` 才是最后一帧。

## 要点速记
1. 用 `import visualization` + `openOdb(path=...)` 打开 ODB。
2. 按 `steps → frames → fieldOutputs` 层次逐层取数据。
3. 用变量引用对象让脚本可读：`frame1 = myOdb.steps['Step-1'].frames[-1]`。
4. 直接对 `FieldOutput` 做加减得到增量场，再 `setPrimaryVariable` 显示。
5. 记住 constructor（大写开头的方法如 `mdb.Model(...)`）创建的对象存入仓库，如 `mdb.models['Model A']`。
6. 任何 GUI 交互操作都有对应脚本命令可用。

## 关联
- **scr-ch23 / scr-ch25**：ODB 访问对象模型与读数据的完整细节。
- **scr-ch27**：场输出的数学运算规则。
- **scr-ch02**：同风格的建模示例脚本。
- **外部概念**：Python 序列索引（0 起、负索引）、面向对象中的 constructor。
