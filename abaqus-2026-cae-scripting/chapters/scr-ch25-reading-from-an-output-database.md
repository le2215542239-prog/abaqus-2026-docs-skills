# Chapter scr-25: Accessing an Output Database / Reading from an output database

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：tutorial ODB 说明 / Making the Odb commands available / Opening an output database / Reading model data / Reading results data / Reading field output data / Using regions to read a subset / Reading history output data / 节点单元信息示例 / 场数据读取示例

## 核心要点
Python 读取 ODB 的完整路径：导入 `odbAccess` → `openOdb` → 经 `odb.rootAssembly` 读模型数据（instances/sets/materials/sections），经 `odb.steps[].frames[].fieldOutputs` 读场数据、`odb.steps[].historyRegions` 读历史数据，并用 `getSubset(region=...)` 按集合取子集。

## 关键概念
- **`odb.rootAssembly.instances`**：实例仓库（键如 `'PART-1-1'`）；实例下有 `nodes`、`elements`、`nodeSets`、`elementSets`。
- **OdbSet**：ODB 中的 region（node set / element set / surface），`odb.rootAssembly.nodeSets['ALL NODES']` 或实例级集合。
- **`frame.fieldOutputs['U']`**：FieldOutput；`.values` 是 FieldValue 序列，FieldValue 成员含 `nodeLabel/elementLabel/integrationPoint/sectionPoint/data/magnitude/mises/maxPrincipal` 等。
- **`getSubset(region=..., position=INTEGRATION_POINT, elementType='CAX4')`**：按集合/位置/单元类型过滤；若 `ELEMENT_NODAL`/`CENTROID` 处无数据，从积分点外推。
- **HistoryRegion**：历史输出挂在 step 下（`step.historyRegions['Node PART-1-1.1000']`）；`historyOutputs['U2'].data` 是 `(frameValue, value)` 元组序列——时域为 (stepTime, value)，频域 (frequency, value)，模态 (mode, value)。
- **`instance.embeddedSpace == THREE_D`**：判断维度；`element.connectivity` 给连接节点号。

## 命令与 API
```python
from odbAccess import *
from abaqusConstants import *   # 用常量时
odb = openOdb(path='viewer_tutorial.odb')
lastFrame = odb.steps['Step-1'].frames[-1]      # -1 指最后一帧
for name in lastFrame.fieldOutputs.keys(): ...  # 列出全部变量
field = lastFrame.fieldOutputs['S']
sub = field.getSubset(region=elset, position=INTEGRATION_POINT, elementType='CAX4')
region = step2.historyRegions['Node PART-1-1.1000']
u2Data = region.historyOutputs['U2'].data       # [(time, u2), ...]
odb.close()
```
- 材料：`odb.materials`；`hasattr(material,'elastic')`/`elastic.moduli`/`elastic.table`；子选项如 `hyperelastic.biaxialTestData.smoothing`。
- 截面：`odb.sections`；`type(s) == HomogeneousSolidSectionType`；轮廓 `odb.profiles`，如 `CircularProfileType` 的 `.r`。
- 截面指派：`instance.sectionAssignments`（`sa.region`、`sa.sectionName`、`region.elements`）。

## 代码示例
```python
from odbAccess import *
odb = openOdb(path='viewer_tutorial.odb')
lastFrame = odb.steps['Step-1'].frames[-1]
displacement = lastFrame.fieldOutputs['U']
center = odb.rootAssembly.instances['PART-1-1'].nodeSets['PUNCH']
centerDisplacement = displacement.getSubset(region=center)
for v in centerDisplacement.values:
    print('Node label = ', v.nodeLabel)
    print('Y displacement = ', v.data[1])
    print('Displacement magnitude =', v.magnitude)
odb.close()
```
- **说明**：`odbRead.py` 核心——取 Step-1 末帧位移场，按 PUNCH 节点集取子集并打印分量与模。

## 参考表
| 读取对象 | 路径 | 键/索引 |
| --- | --- | --- |
| 分析步 | `odb.steps` | 名称字符串 |
| 帧 | `step.frames` | 整数索引（0 基，-1 末帧） |
| 场输出 | `frame.fieldOutputs` | 变量名（'U','S'…） |
| 历史区 | `step.historyRegions` | 自动生成的区域描述键 |
| 历史量 | `historyRegion.historyOutputs` | 变量名（'U2'…） |
| 实例/集合 | `odb.rootAssembly.instances/.nodeSets/.elementSets` | 名称字符串 |

## 常见误区
- **把历史数据挂到 frame 上**：history output 关联 step（`historyRegions`），field output 才关联 frame。
- **忘记 `odb.close()`**：长脚本中不关闭会占文件句柄。
- **直接遍历巨型场**：先用 `getSubset(region=...)` 缩小范围，避免全模型遍历。
- **依赖数据位置假设**：FieldValue 的实际位置由 `position`/`integrationPoint`/`sectionPoint` 成员给出，须查询而非假设。

## 要点速记
1. 用 `abaqus fetch job=viewer_tutorial` 取教程 ODB 做练习。
2. 用 `odb.steps['名'].frames[-1].fieldOutputs['变量']` 定位场数据。
3. 用 `getSubset(region=集合, position=...)` 读子集。
4. 用 `step.historyRegions[键].historyOutputs['U2'].data` 取时程元组。
5. 用 `fieldValues[0].__members__` 查看 FieldValue 全部成员。
6. 读完 `odb.close()`。

## 关联
- **scr-ch24**：所读对象模型的定义。
- **scr-ch27**：读出的场数据上做数学运算。
- **scr-ch22**：`getSubset` 在参数化研究中的实战。
- **外部概念**：Python 序列负索引；`hasattr` 鸭子类型检查。
