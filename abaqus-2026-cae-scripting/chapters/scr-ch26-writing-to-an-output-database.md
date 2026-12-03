# Chapter scr-26: Accessing an Output Database / Writing to an output database

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Creating a new output database / Writing model data / Writing results data / Writing field output data / Default display properties / Writing history output data / Exception handling

## 核心要点
用 Python 从零创建 ODB：`Odb()` 构造空库 → 写模型数据（Part/addNodes/addElements/Instance/sets/Material/Section/assignSection）→ 写结果数据（Step/Frame/FieldOutput.addData、HistoryPoint/HistoryRegion/HistoryOutput.addData）→ `odb.save()`。常用于保存派生结果（计算后写回新 ODB）。

## 关键概念
- **`Odb(name, analysisTitle, description, path)`**：构造空 ODB，同时自动创建 RootAssembly；`odb.save()` 落盘。
- **Part 只含离散数据**：ODB 中的 part 无 CAE 原生几何，只是节点/单元/面/集合的集合；`type` 目前只支持 `DEFORMABLE_BODY`。
- **`addNodes(nodeData=((label,x,y,z),...), nodeSetName=...)` / `addElements(elementData=((label,conn...),...), type='S4', elementSetName=..., sectionCategory=...)`**：节点单元只能加到 Part，不能加到 Instance——**先建网格再做实例**。
- **集合构造器**：`instance.ElementSetFromElementLabels(name, elementLabels)`；装配级集合需带实例名：`assembly.NodeSetFromNodeLabels(name, nodeLabels=((instanceName, labels),))`（标签在实例内唯一，装配内不唯一）。
- **`odb.Step(name, description, domain=TIME, timePeriod=1.0)`**：`domain` 可为 TIME/FREQUENCY/MODAL；`previousStepName` 控制插入位置。`step1.Frame(incrementNumber=1, frameValue=0.1, description='')`。
- **`frame.FieldOutput(name, description, type, componentLabels, validInvariants)` + `addData(position, instance, labels, data, sectionPoint, localCoordSystem)`**：每次 `addData` 调用为一层 section point 建一层数据；`localCoordSystem` 可是单个变换（作用于全部值）或与数据等长的变换列表。
- **历史写入**：`HistoryPoint(element=instance1.elements[0])` → `step.HistoryRegion(name, description, point=...)` → `h.HistoryOutput(name, description, type=SCALAR)` → `addData(frameValue=timeData, value=u1Data)`；frameValue 与 value 数量必须一致。
- **默认显示**：`step.setDefaultField(field)` / `step.setDefaultDeformedField(field)`；deformed 变量不能是不变量或分量（一般用位移 U）；逐 step 循环设置。
- **异常**：打开/写入失败抛 `OdbError`，用 `try/except OdbError as e` 捕获。

## 代码示例
```python
odb = Odb(name='myData', analysisTitle='derived data',
          description='test problem', path='testWrite.odb')
part1 = odb.Part(name='part-1', embeddedSpace=THREE_D, type=DEFORMABLE_BODY)
part1.addNodes(nodeData=nodeData, nodeSetName='nset-1')
part1.addElements(elementData=elementData, type='S4',
                  elementSetName='eset-1', sectionCategory=sCat)
instance1 = odb.rootAssembly.Instance(name='part-1-1', object=part1)
step1 = odb.Step(name='step-1', description='', domain=TIME, timePeriod=1.0)
frame1 = step1.Frame(incrementNumber=1, frameValue=0.1, description='')
uField = frame1.FieldOutput(name='U', description='Displacements', type=VECTOR)
uField.addData(position=NODAL, instance=instance1,
               labels=nodeLabelData, data=dispData)
step1.setDefaultDeformedField(uField)
odb.save()
```
- **说明**：建库→建 Part 网格→实例化→Step/Frame→FieldOutput→addData→设默认变量→保存 的最小完整链条。

## 参考表
| 数据类型 | 分量 | 可用不变量 |
| --- | --- | --- |
| VECTOR | 1, 2, 3 | MAGNITUDE |
| TENSOR_3D_FULL | 11, 22, 33, 12, 13, 23 | MISES, TRESCA, PRESS, INV3, MAX/MID/MIN_PRINCIPAL |
| TENSOR_3D_PLANAR / TENSOR_2D_PLANAR | 11, 22, 33, 12 | 上列 + MAX/MIN_INPLANE_PRINCIPAL、OUTOFPLANE_PRINCIPAL |
| TENSOR_3D_SURFACE / TENSOR_2D_SURFACE | 11, 22, 12 | MAX/MIN_PRINCIPAL、MAX/MIN_INPLANE_PRINCIPAL |

## 常见误区
- **给实例加节点/单元**：只能加到 Part；实例化之后再想补网格已晚。
- **先建 Section 再建 Material**：材料不存在时 `HomogeneousSolidSection` 抛异常。
- **装配级集合漏实例名**：标签跨实例不唯一，必须 `((instanceName, labels),)` 形式。
- **历史 addData 长度不齐**：`frameValue` 与 `value` 项数必须相等。
- **不捕获 OdbError**：`openOdb` 路径无效即抛错；与 MDB 的异常处理模式相同。

## 要点速记
1. 用 `Odb(name=..., path=...)` 建库，`odb.save()` 保存。
2. 节点单元加给 Part（`addNodes`/`addElements`），再用 `a.Instance` 实例化。
3. 用 `ElementSetFromElementLabels`/`NodeSetFromNodeLabels` 建集合，`assignSection` 指派截面。
4. 用 `frame.FieldOutput(...)` + `addData(...)` 写场；每次 addData 是一层截面点。
5. 用 `HistoryPoint → HistoryRegion → HistoryOutput.addData` 写历史。
6. 用 `setDefaultField`/`setDefaultDeformedField` 让 CAE 打开即显示目标变量。
7. 用 `try/except OdbError` 包住打开与写入。

## 关联
- **scr-ch25**：读路径的对称写路径。
- **scr-ch28**：完整"创建输出数据库"示例脚本。
- **外部概念**：构造器-方法两段式对象构建；事务式 save。
