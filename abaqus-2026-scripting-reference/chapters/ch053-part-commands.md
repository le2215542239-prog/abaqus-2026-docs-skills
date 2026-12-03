# Chapter 053: Python commands / Part commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Part object、Feature object、AcisFile object、Partition commands

## 核心要点
Part 命令覆盖 Part 对象的创建与各种"由 X 建 Part"工厂方法（布尔、网格转换、几何文件、ODB、子结构等），以及 AcisFile 几何文件对象与 Partition 命令入口。批量建部件、网格与几何互转时查阅本章。

## 关键概念
- **Part(name, dimensionality, type, ...)**：创建部件；`dimensionality`=THREE_D/TWO_D_PLANAR/AXISYMMETRIC；`type`=DEFORMABLE_BODY/EULERIAN/DISCRETE_RIGID_SURFACE/ANALYTIC_RIGID_SURFACE；`twist`（仅 AXISYMMETRIC+DEFORMABLE_BODY，默认 OFF）加扭转自由度。异常 InvalidNameError。
- **Part 拷贝构造**：`Part(name, objectToCopy, scale=1, mirrorPlane=NONE, compressFeatureList=OFF, separate=OFF)`；scale/mirrorPlane（XYPLANE/XZPLANE/YZPLANE）指定时强制 compressFeatureList=ON；压缩特征列表后原部件的 datum 与 set 丢失；`separate=ON` 把不连通区域拆成多个部件。
- **PartFromBooleanCut / PartFromBooleanMerge**：装配级布尔（路径 `mdb.models[name].rootAssembly.*`）。Merge 参数：`keepIntersections`（默认 False）、`mergeNodes`=BOUNDARY_ONLY（默认）/ALL/NONE、`nodeMergingTolerance`（默认 10⁻⁶，新节点取平均位置）、`removeDuplicateElements`（默认 ON）、`domain`=GEOMETRY（默认）/MESH/BOTH；参与实例必须同为 native 或同为 orphan mesh。
- **网格↔几何转换**：`PartFromMesh`（copySets 默认 False）、`PartFromMeshMirror`（镜像并与原网格并集——与拷贝构造 mirrorPlane 只留镜像一半不同）、`PartFromExtrude2DMesh(name, part, depth, elementSize)`（仅二维 orphan mesh，非 orphan 报 "Cannot extrude a geometric part"）、`Part2DGeomFrom2DMesh`（由二维网格轮廓建几何，失败时产生带失败 base shell 特征的空几何部件）、`PartFromSection3DMeshByPlane`（仅 8 节点六面体 orphan mesh）、`PartFromInstanceMesh`（装配级）。
- **PartFromNodesAndElements(name, dimensionality, type, nodes, elements)**：由节点/单元直接建 orphan mesh 部件。
- **PartFromOdb(name, odb, fileName=...)**：从输出数据库读 orphan mesh 部件。
- **PartFromSubstructure(name, substructureFile, odbFile)**：从子结构 sim 文件建子结构部件。
- **PartFromGeometryFile(name, geometryFile, dimensionality=..., ...)**：消费 AcisFile（openAcis/openIges 等的返回）建几何部件。
- **AcisFile**：CAD 几何文件句柄对象（含 IgesFile、StepFile、VdaFile 变体）。
- **Partition commands**：对 Part 或 Assembly 的边/面/体做分割，生成 Feature 对象（详见 Feature 命令章）。

## 代码示例
```python
m = mdb.models['Model-1']
p = m.Part(name='Bracket', dimensionality=THREE_D, type=DEFORMABLE_BODY)
# 复制并镜像（只留镜像结果，特征列表被压缩）
p2 = m.Part(name='Bracket-m', objectToCopy=p, mirrorPlane=YZPLANE)
# 装配级布尔合并（保留边界交线）
a = m.rootAssembly
p3 = a.PartFromBooleanMerge(name='Merged',
    instances=(a.instances['A-1'], a.instances['B-1']),
    keepIntersections=True, domain=GEOMETRY)
# 从 ODB 提取 orphan mesh
from odbAccess import openOdb
odb = openOdb('Job-1.odb', readOnly=True)
p4 = m.PartFromOdb(name='mesh', odb=odb)
```
- **说明**：演示建部件、镜像拷贝、布尔合并与从 ODB 建网格部件的典型用法。

## 常见误区
- **compressFeatureList 副作用**：压缩后 datum 和 set 全部丢失；scale/mirrorPlane 会强制压缩。
- **BooleanMerge 类型混用**：native 与 orphan mesh 实例不能混合合并。
- **PartFromMeshMirror vs mirrorPlane**：前者是并集（原+镜像），后者只留镜像。
- **Extrude2DMesh 限 orphan mesh**：几何部件/三维部件/刚体都会报错。

## 要点速记
1. 部件类型四选：DEFORMABLE_BODY/EULERIAN/DISCRETE_RIGID_SURFACE/ANALYTIC_RIGID_SURFACE。
2. 网格↔几何转换一族方法以 PartFrom* / Part2DGeomFrom2DMesh 命名。
3. CAD 几何先 openXxx 得 AcisFile，再 PartFromGeometryFile。
4. 布尔操作在装配层（rootAssembly）执行。
5. Partition 命令作用于 Part/Assembly，产出 Feature。

## 关联
- **ch043**：Mdb 的 openAcis/openIges 等（AcisFile 来源）。
- **ch023**：Feature 命令（Partition 生成的对象）。
- **ch044**：Mesh 命令（PartFromMesh 产物的访问接口）。
- **外部概念**：orphan mesh、子结构（substructure）、布尔运算。
