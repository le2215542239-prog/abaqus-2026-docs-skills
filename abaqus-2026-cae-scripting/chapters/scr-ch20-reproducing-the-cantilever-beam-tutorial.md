# Chapter scr-20: Putting it all Together: Abaqus Scripting Interface Examples / Reproducing the cantilever beam tutorial

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About the cantilever beam example；The cantilever beam example script

## 核心要点
完整脚本复现《Getting Started with Abaqus: Interactive Edition》附录的悬臂钢梁教程：建模→材料→截面→装配→分析步→边界/载荷→网格→提交作业→开 ODB 绘云图，是 ASI 全流程范式。

## 关键概念
- **全流程脚本结构**：按 CAE 模块顺序分节，每节开头 `import` 对应模块（part→material→section→assembly→step→load→mesh→job→visualization）；本例分散导入只为演示"随时导入可扩展对象模型"，官方约定是**所有模块在脚本开头统一导入**。
- **模型**：钢悬臂梁，顶面受压，一端固支（encastre），分析后绘应力/位移。
- **`findAt` 定位**：端面中心 `(-100,0,12.5)`、顶面中心 `(0,10,12.5)`。
- **作业同步**：`submit()` + `waitForCompletion()` 后再开 ODB。

## 命令与 API（按节）
- Part：`ConstrainedSketch(name='beamProfile', sheetSize=250.)`、`sketch.rectangle(point1, point2)`、`Part(name='Beam', dimensionality=THREE_D, type=DEFORMABLE_BODY)`、`BaseSolidExtrude(sketch=..., depth=25.0)`。
- Material/Section：`Material(name='Steel')`、`mySteel.Elastic(table=((209.E3, 0.3),))`、`HomogeneousSolidSection(name=..., material='Steel', thickness=1.0)`、`myBeam.SectionAssignment(region=(myBeam.cells,), sectionName='beamSection')`。
- Assembly：`myAssembly.Instance(name='beamInstance', part=myBeam, dependent=OFF)`。
- Step：`StaticStep(name='beamLoad', previous='Initial', timePeriod=1.0, initialInc=0.1, description=...)`。
- Load：`EncastreBC(name='Fixed', createStepName='beamLoad', region=(endFace,))`、`Pressure(name='Pressure', createStepName='beamLoad', region=((topFace, SIDE1),), magnitude=0.5)`。
- Mesh：`mesh.ElemType(elemCode=C3D8I, elemLibrary=STANDARD)`、`myAssembly.setElementType(regions=..., elemTypes=(elemType,))`、`seedPartInstance(regions=(myInstance,), size=10.0)`、`generateMesh(regions=(myInstance,))`。
- Job：`mdb.Job(name='beam_tutorial', model='Beam', description=...)`、`submit()`、`waitForCompletion()`。
- Visualization：`visualization.openOdb(path=jobName+'.odb')`、`odbDisplay.display.setValues(plotState=CONTOURS_ON_DEF)`、`odbDisplay.commonOptions.setValues(renderStyle=FILLED)`。

## 代码示例
```python
from abaqus import *
from abaqusConstants import *
import part, material, section, assembly, step, load, mesh, job, visualization

myModel = mdb.Model(name='Beam')
myViewport = session.Viewport(name='Cantilever Beam Example',
    origin=(20, 20), width=150, height=120)
# ... 建草图拉伸、钢材料 E=209.E3 ν=0.3、截面指派、实例化 ...
endFace = myInstance.faces.findAt(((-100, 0, 12.5),))
myModel.EncastreBC(name='Fixed', createStepName='beamLoad', region=(endFace,))
topFace = myInstance.faces.findAt(((0, 10, 12.5),))
myModel.Pressure(name='Pressure', createStepName='beamLoad',
    region=((topFace, SIDE1),), magnitude=0.5)
# ... C3D8I 单元、播种 size=10.0、generateMesh ...
myJob = mdb.Job(name='beam_tutorial', model='Beam',
    description='Cantilever beam tutorial')
myJob.submit()
myJob.waitForCompletion()
myOdb = visualization.openOdb(path='beam_tutorial.odb')
myViewport.setValues(displayedObject=myOdb)
myViewport.odbDisplay.display.setValues(plotState=CONTOURS_ON_DEF)
```
- **说明**：全流程骨架节选——固支与压力用 `findAt` 取面，作业完成后自动开 ODB 显示变形云图。

## 常见误区
- **分散导入模块**：本例为演示在各节导入，实际脚本应遵循约定在开头统一 `import`。
- **作业未完成就开 ODB**：必须先 `waitForCompletion()`，否则 ODB 不存在或不完整。
- **region 写错结构**：压力要 `((face, SIDE1),)`，截面指派/单元类型用 `(cells,)`——都是序列包序列。

## 要点速记
1. 按模块分节组织大脚本，所有 import 写在开头。
2. 用 `findAt` 坐标选面，不用整数 id。
3. 截面指派、单元类型、载荷的 region 参数都注意嵌套元组结构。
4. `submit()` 后紧跟 `waitForCompletion()` 再进入后处理。
5. 后处理固定套路：`openOdb` → `setValues(displayedObject=odb)` → `plotState=CONTOURS_ON_DEF`。
6. 网格显示用 `assemblyDisplay.setValues(mesh=ON)` + `meshOptions.setValues(meshTechnique=ON)`。

## 关联
- **scr-ch02 / scr-ch03**：零件创建与 ODB 读取的基础版示例。
- **scr-ch16**：`waitForCompletion` 与回调两种同步方式。
- **scr-ch14**：`findAt` 与 region 语义。
- **外部概念**：端到端自动化仿真流水线。
