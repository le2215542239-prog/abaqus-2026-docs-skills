# Chapter scr-14: Using the Abaqus Scripting Interface / Copying, deleting, and renaming Abaqus Scripting Interface objects

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Creating a copy of an object；More on copying objects；Deleting objects；Renaming objects；Abaqus/CAE sequences；Namespace；Specifying what is displayed in the viewport；Specifying a region

## 核心要点
讲 ASI 对象的复制构造、删除语义、改名注意事项，以及相关的序列表格参数、命名空间隔离、视口显示控制和 `findAt` 区域指定法。

## 关键概念
- **copy constructor**：多数 Abaqus 对象支持复制构造，格式 `ObjectName(name='name', objectToCopy=objectToBeCopied)`；文档大多不列出；可跨模型复制（如从 `mdb.models['Metric']` 复制到 `mdb.models['SAE']`）；有些对象要用抽象基类型 constructor 复制（如用 `Section` 复制 `HomogeneousSolidSection`）。
- **删除**：`del mdb.models['Model-1'].materials['aluminum']` 删对象须用完整路径；`del myMaterial` 只删变量不删对象，对象仍在仓库中可取回；XYData、Leaf 等临时对象例外——遵循标准 Python 语义，引用删除对象即删除。
- **改名**：改名后指向该对象的变量可能失效（stale），务必改名后重建变量。
- **Abaqus/CAE 序列**：表格编辑器数据对应 "sequence of sequences of Floats/Ints"（二维数组，一行为一个序列）；ASI 还定义自己的同类型对象序列。
- **命名空间**：journal（GUI/CLI）与 script 两个命名空间互相隔离；但对象仓库两边都可见——用完整路径 + 仓库键可跨空间引用对象；变量 `p1` 两边互不影响。
- **视口显示**：`session.viewports[name].setValues(displayedObject=object)`；`displayedObject` 可为 Part、Assembly、Sketch、Odb、XYPlot 或 `None`（空视口）；频繁刷新视口会拖慢脚本，可留空或显示无关对象。
- **region 参数**：可为预定义 Set/Surface 或临时 Region 对象；**不要用整数 id** 选几何实体（增删 feature 或版本升级会变），用 `findAt` 以任意点坐标定位；`findAt` 初始容差 1E-6（ACIS），找不到时放宽到非精确几何容差；同名同实例实体可用 `+` 合并；也可用命名区域如 `odb.rootAssembly.nodeSets['CENTER']`。

## 命令与 API
- `impactModel.Section(name='s2', objectToCopy=firstSection)` — 基类型复制。
- `del <完整路径>` — 删对象；`del <变量>` — 删引用。
- `session.viewports[name].setValues(displayedObject=None)` — 清空视口。
- `inst.vertices.findAt(((-40,30,0),), ((40,0,0),))` — 多点定位顶点；返回实体序列。
- 区域组装：`region=(pillarVertices, myEdge1+myEdge2, topFace)`；面+侧：`region=((topFace+bottomFace, SIDE1),)`。

## 代码示例
```python
# 复制（可跨模型）
secondBolt = mdb.models['SAE'].Part(name='boltPattern', objectToCopy=firstBolt)

# 删除对象 vs 删除变量
del mdb.models['Model-1'].materials['aluminum']
myNewMaterial = mdb.models['Model-1'].materials['aluminum']  # 重新取回

# findAt 选区域并施加载荷
topFace = doorInstance.faces.findAt(((-25,30,10),))
bottomFace = doorInstance.faces.findAt(((-25,0,10),))
myModel.Pressure(name='pillarPressure', createStepName='impact',
    region=((topFace+bottomFace, SIDE1),), magnitude=10E4)
```
- **说明**：演示复制构造、删除语义差异、用 `findAt` 构建面区域并施加压力载荷。

## 常见误区
- **用整数 id 选几何**：`faces[3]` 的 id 会随特征增删或版本变化；改用 `findAt`。
- **指望 findAt 在交点处稳定**：任意点被两个实体共享时返回先遇到的实体，结果不可依赖。
- **改名后继续用旧变量**：可能引用失效，改名后重新赋值变量。
- **脚本中频繁刷新视口**：显著拖慢执行；用 `displayedObject=None` 或显示无关对象。

## 要点速记
1. 复制对象用 `ObjectName(name=..., objectToCopy=...)`，跨模型也行。
2. 删对象用完整路径 `del`；`del` 变量不影响对象。
3. 改名后立即重建所有指向该对象的变量。
4. 几何选择一律用 `findAt` 坐标，不用整数 id。
5. 同名实体用 `+` 合并进同一 region；面需指定 SIDE1。
6. 批量处理脚本先 `displayedObject=None` 避免视口刷新开销。

## 关联
- **scr-ch13**：ownership 层级决定删除的级联行为。
- **scr-ch22**：`findAt` + 命名区域 CENTER 的参数化研究实例。
- **scr-ch09**：仓库与键。
- **外部概念**：浅/深复制语义、命名空间隔离。
