# Chapter 41: Creating and analyzing a model using the Abaqus/CAE modules（29/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：How do mesh elements correspond to Abaqus elements?；Element type assignment；What kinds of elements must be generated outside the Mesh module?；Preferred element types list；Generating a mesh；Determining which regions are meshable；What should I do if a region fails to mesh?；Incremental meshing；Medial axis vs advancing front；Mesh transition；Verifying your mesh；Querying your mesh；Why partition / partition-seed 关系 / Regenerating partitions；Virtual topology；Adaptive remeshing；When will Abaqus/CAE delete a mesh?；Preserving nodal precision；Vertices and nodes；Structured/Mapped meshing 概念；Geometric order 变更

## 核心要点

本章讲 Mesh module 的"判定与对策"层：mesh 单元形状如何映射到 Abaqus 单元类型、Element Type 对话框、preferred element types、medial axis 与 advancing front 算法取舍、mesh 验证/查询指标、partition 与 virtual topology 对可划分性与 seeds 的影响、mesh 失败与删除的触发条件。查"某区域为什么划不动 / 该选哪个算法 / 怎么验网格质量"时用本章。

## 关键概念

- **拓扑等价**：mesh 单元形状（linear quad 等）对应一族 Abaqus 单元（如 CPE4、CAX4R、S4R、DC2D4、AC2D4 均拓扑等价于线性四边形）；可替换为任何同形状单元，CAE 提交分析前**不做类型检查**（可在应力分析里误指定 DC2D4）。
- **Element Type 对话框**（Mesh → Element Type）：上半部选 element library（Standard/Explicit）、geometric order、family；下半部按形状 tab（Quad/Tri/Hex/Tet/Wedge 等，1–3 个 tab）选具体控制（如 reduced integration、finite membrane strains），底部显示命中的单元名与简述（如 S4R）。
- **Preferred element types list**：未指派过单元类型的 region 在划分时按此列表优先匹配；在 `abaqus_v6.env` 或 `custom_v6.env` 的 `onCaeStartup()` 中设置，仅交互式 CAE 有效，须在加载 Mesh module 前创建。
- **Mesh transition**：mesh 从粗到细的过渡区；仅 quad/hex mesh 有 minimize mesh transition 开关（Mesh Controls 对话框右侧），默认开启（减畸变但节点偏离 seeds 更多）。
- **Medial axis**：先把区域分解为简单子区域再按 structured 填充；简单且单元多时比 advancing front 快；含 virtual topology 的区域**不能用**。
- **Advancing front**：从边界向内部系统推进生成 quad；quad-dom/hex-dom 网格严格贴合 seeds（旋转剖面触及旋转轴除外）；窄区可能出现 skew；可与 imprecise part、virtual topology 共存；可允许 mapped meshing。
- **Incremental meshing**：可分区增量划分，CAE 尽量保留既有 mesh；seam crack 部件必须一次性划分。

## 命令与 API

- **Mesh → Element Type…**：查看/修改默认单元指派；每个几何 region 有默认指派（如 shell region 默认 quad+tri 各一）。
- **Mesh → Mesh Controls…**：改 element shape / technique / algorithm；bottom-up 技术只能在此指派；`Reset to Defaults` 恢复默认。
- **Verify Mesh 对话框**（Mesh → Verify…）：
  - *Analysis checks*：按 inp 处理器（Standard/Explicit）的单元质量检查，高亮 error/warning 单元；不支持 beam/gasket/cohesive 单元。
  - *Shape metrics*：shape factor（仅 tri/tet，0–1，1 最优）、small/large face corner angle、aspect ratio。
  - *Size metrics*：geometric deviation factor（默认阈值 0.2，仅 native mesh）、short/long edge、stable time increment（仅 Explicit，需材料+截面；不考虑 mass scaling/点质量/转动惯量/非结构质量/rebar；支持 elastic、hyperelastic、hyperfoam、acoustic）、声学单元最大允许频率（约 10 单元/波长准则）。
  - 消息区同时报告：region 名、单元总数、高亮数与百分比、平均值、最差值。
- **Query toolset**（mesh 查询）：节点/单元总数与各形状数量、单元类型与 connectivity、shell/membrane 正负法向、beam/truss 切向、mesh stack 方向、边界面的不兼容界面/裂缝/缝隙、free 或 non-manifold 边、未划分区域。
- **preferred elements 环境文件写法**：

```python
def onCaeStartup():
    import mesh
    prefElems = (mesh.C3D8T, mesh.C3D10MT, mesh.S8R)
    session.defaultMesherOptions.setValues(guiPreferredElements=prefElems)
```

## 代码示例

```python
def onCaeStartup():
    import mesh
    prefElems=(mesh.C3D8T, mesh.C3D10MT, mesh.S8R)
    session.defaultMesherOptions.setValues(guiPreferredElements=prefElems)
```

- **说明**：在环境文件中注册 preferred element types；划分未指派过类型的 region 时优先从该列表匹配，Element Type 对话框也默认选中它们；点击对话框的 Defaults 则回到系统默认类型。

## 参考表

**Medial axis vs Advancing front**

| 对比项 | Medial axis | Advancing front |
|---|---|---|
| 原理 | 区域分解为简单子区→structured 填充 | 边界起向内部推进 |
| 速度（简单大区） | 更快 | 较慢 |
| 贴合 seeds | 较差（重分布以减畸变） | quad-dom/hex-dom 严格贴合 |
| 单元尺寸均匀性 | 过渡最小化时较好 | 窄区可能 skew，但总体尺寸/长宽比更均匀（利于 Explicit 稳定步长） |
| virtual topology | 不支持 | 支持 |
| imprecise part | 表现差 | 可用 |
| 多区域界面剪切 | 界面可能 sheared | 源侧节点对齐 seeds，剪切小 |

**Element shape 验证默认阈值**

| 准则 | Quad | Tri | Hex | Tet | Wedge |
|---|---|---|---|---|---|
| Shape factor | N/A | 0.01 | N/A | 0.0001 | N/A |
| 小面角(°) | 10 | 5 | 10 | 5 | 10 |
| 大面角(°) | 160 | 170 | 160 | 170 | 160 |
| Aspect ratio | 10 | 10 | 10 | 10 | 10 |

**须在 Mesh module 外生成的单元（摘）**：CONN2D2/CONN3D2、GAPCYL/GAPSPHER/GAPUNI、ITSCYL/ITSUNI、JOINTC → Interaction module 等效 connector；DASHPOTA/DASHPOT1/2、SPRINGA/SPRING1/2、MASS、ROTARYI、HEATCAP → Property/Interaction module engineering feature。pyramid（C3D5、AC3D5）可导入/写出 inp 但 CAE 无生成算法。

## 常见误区

- **对称部件不等于对称 mesh**：CAE 不保证对称 mesh；free mesh 通常不对称。
- **实例间 mesh 兼容性无法直接指定**：需 Assembly module 的 Merge/Cut 合并实例后再划分；seeding 只能在简单情形帮助兼容。
- **改 mesh 属性会删 mesh**：改 seeds/element shape/technique 等会使 top-down mesh 失效并被删（仅 element order 与 family 例外）；改几何则 top-down 与 bottom-up 都无条件删除；bottom-up mesh 在 seeds/partition/virtual topology 变更时保留（但关联性丢失）。可勾选 `Automatically delete meshes invalidated by mesh control changes` 跳过警告。
- **orphan 单元降阶不可逆**：quadratic→linear 丢失 midside 节点位置信息，再升回 quadratic 无法还原。
- **part 远离坐标原点损失精度**：节点坐标以 part 自身坐标系单精度存储；建模时把基特征草图放在原点附近。
- **增量划分顺序**：seeds 变更总是向外传播——从内部向边界划分；一组相邻 swept 3D 区域则从一侧贯通到另一侧；tri/tet 与 advancing front quad-dom 区域永远可随时重划。

## 要点速记

1. 用 Mesh defaults 颜色判定可划分性；橙色区域改 element shape（hex→tet）或加 partition 即可救活。
2. mesh 失败四类主因：seeding 不足（局部加密或 virtual topology 合并小边）、坏几何（Query/geometry diagnostics）、tet 边界三角形差（先 preview boundary mesh）、gasket 区域限制。
3. 需要严格按 seeds 布点或区域含 virtual topology → 选 advancing front；简单大区求快 → medial axis。
4. partition 会重分布 seeds 以容纳新顶点；想让两侧 seeds 对齐，先把边单元数设为偶数再 partition。
5. vertices 处自动出现 fully constrained seeds，节点必落在顶点上；画草图时对齐同心圆顶点避免畸变。
6. 修改几何后 partition 作为特征可再生；再生可能造成不可划分区域，增删改 partition 修复。
7. adaptive remeshing：给 region 挂 remeshing rule，基于误差指示器在多轮分析间自动细化。

## 关联

- **ch040**：Mesh module 角色、颜色编码、seeds 基础。
- **ch042**：structured/mapped/swept/free/bottom-up 的具体几何条件。
- **abaqus-2026-elements**：单元库与各单元行为（Element Type 对话框中选型的依据）。
