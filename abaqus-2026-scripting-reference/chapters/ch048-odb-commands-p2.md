# Chapter 048: Python commands / Odb commands（2/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：OdbSet、OdbStep、RebarOrientation、ScratchOdb、SectionCategory、SectionPoint、SectorDefinition、UserData、Odb commands（openOdb、upgradeOdb、isUpgradeRequiredForOdb、maxEnvelope、minEnvelope）

## 核心要点
Odb 命令第 2 块，覆盖 Odb 集合/表面创建、模块级 Odb 命令（打开、升级、包络）、ScratchOdb 暂存数据库及 SectionCategory/SectionPoint 等截面元数据。写后处理脚本、自建 .odb 时查阅本章。

## 关键概念
- **openOdb(path, readOnly=, readInternalSets=)**：模块函数（`from odbAccess import openOdb`），CAE 外运行通常一次开一个；`readOnly=False`（默认可读写）、`readInternalSets=False`（默认不读 internal 集）。CAE 内版本 `session.openOdb(name, path=...)` 放进 `session.odbs` 仓库可同时开多个；CAE 内 readOnly 默认 TRUE。旧版库报 `OdbError: The database is from a previous release of Abaqus. Run abaqus upgrade -job <new> -odb <old>`；更新版本的库报安装需升级；无效文件报 `AbaqusError: Cannot open file`。
- **upgradeOdb(existingOdbPath, upgradedOdbPath)**：升级旧 Odb 并写 .log；**isUpgradeRequiredForOdb(path)** 返回 Boolean 判断是否需升级。
- **maxEnvelope / minEnvelope**：对一组相似 FieldOutput 取逐点最大/最小包络；不用关键字参数；矢量/张量必须给不变量（MAGNITUDE/MISES/TRESCA/PRESS/INV3/MAX_PRINCIPAL/MID_PRINCIPAL/MIN_PRINCIPAL）或分量标签；返回两个 FieldOutput：包络值与来源场索引（按传入列表顺序）。异常 OdbError/TypeError。
- **OdbSet 创建方法**：`NodeSet(name, nodes)`/`ElementSet(name, elements)`（装配级传实例数组的序列）；`NodeSetFromNodeLabels`/`ElementSetFromElementLabels`（装配级 labels 形如 `(('Instance-1',(2,3,5,7)), ...)`）；`MeshSurface(name, meshSurfaces=((elems,SIDE1),...))`（侧面标识：实体 FACE1–FACE6、三维壳 SIDE1/SIDE2、二维 FACE1–FACE4、线单元 END/END2）；`MeshSurfaceFromElsets`、`MeshSurfaceFromLabels`。成员：name、instanceNames（Part/实例级为 None）、nodes/elements/faces（跨实例时为序列的序列）、instances、isInternal。异常 InvalidNameError。
- **ScratchOdb(odb)**：`session.ScratchOdb`，创建与指定 Odb 关联的暂存数据库（用于自定义计算结果暂存与可视化）。
- **SectionPoint**：截面点；访问路径极多（经 parts/rootAssembly/elementSets/nodeSets/surfaces/sectionCategories/frames/locations/values 各层级的 `sectionCategory.sectionPoints[i]`）。
- **UserData**：用户自定义数据写入 Odb（脚本向 .odb 附带任意标注数据）。
- **OdbStep / SectorDefinition / RebarOrientation / JobData**：步元数据、循环对称扇区定义、钢筋方向、作业元数据。

## 代码示例
```python
from odbAccess import openOdb, isUpgradeRequiredForOdb, maxEnvelope
if isUpgradeRequiredForOdb('old.odb'):
    upgradeOdb(existingOdbPath='old.odb', upgradedOdbPath='old_up.odb')
odb = openOdb(path='Job-1.odb', readOnly=True)
a = odb.rootAssembly
a.ElementSetFromElementLabels(name='ES',
    elementLabels=(('Part-1-1', (2, 3, 5, 7)), ))
a.MeshSurface(name='Surf-1',
    meshSurfaces=((a.instances['Part-1-1'].elements[217:219], SIDE1), ))
s1 = odb.steps['Step-1'].frames[0].fieldOutputs['S']
s2 = odb.steps['Step-1'].frames[-1].fieldOutputs['S']
env, idx = maxEnvelope((s1, s2), MISES)
```
- **说明**：演示升级判断、只读打开、按 label 建单元集、建网格表面、两帧 Mises 包络。

## 常见误区
- **CAE 内外 openOdb 差异**：CAE 内默认只读且入 session.odbs 仓库；CAE 外默认可读写。
- **包络函数参数**：maxEnvelope/minEnvelope 不用关键字参数；矢量/张量不给不变量或分量会 TypeError。
- **MeshSurface 侧面标识**：实体用 FACE*、壳用 SIDE*，混用会 InvalidNameError/语义错误。
- **双精度限制**：FieldBulkData.data 遇双精度底层数据抛异常（见 ch047）。

## 要点速记
1. 打开前先 isUpgradeRequiredForOdb，必要时 upgradeOdb。
2. 集合三种建法：对象数组、label 序列、（表面）侧面标识对。
3. 跨实例集合的成员（nodes/elements/faces）变成序列的序列。
4. maxEnvelope 返回 (包络场, 来源索引场) 二元组。
5. ScratchOdb 用于临时结果落库，不动原始 .odb。

## 关联
- **ch047**：Odb 对象模型（FieldOutput.addData 用 OdbSet 作 set 参数）。
- **ch044**：Part 侧集合与 label 语义对照。
- **外部概念**：abaqus upgrade 命令行、包络分析、循环对称（SectorDefinition）。
