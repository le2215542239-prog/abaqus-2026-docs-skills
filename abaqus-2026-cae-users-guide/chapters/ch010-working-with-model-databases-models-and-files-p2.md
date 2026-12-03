# Chapter 010: Working with Abaqus/CAE Model Databases, Models, and Files（2/4）—— 模型管理、keywords、session objects、导入概念

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Compress MDB；manipulating models；opening a model；copying objects between models；model attributes；save/load session objects；Keywords Editor；model descriptions；*Conflicts；no-parts input file；Macro Manager；import/export 概念（associative interfaces、Elysium、assembly、solid 表示、valid/precise、precision/tolerance、invalid parts、repair、attributes、scale）

## 核心要点
本章前段讲 .cae 内的模型级操作与 Keywords Editor、session objects 的保存复用；后段是导入导出的概念基础（CAD 实体表示、精度/容差、invalid part 处理）；导入 CAD 模型出问题先查本章。

## 关键概念
- **模型操作**：Model→Create/Copy/Rename/Delete 或 Model Manager；context bar 的 Model list 切换当前 viewport 关联的模型；Compress（File→Compress）缩小删过内容的 .cae。
- **跨模型复制**（Model→Copy Objects）：可复制 parts、part instances、materials、discrete fields、analytical fields 等；选 instance 默认连带 part；不能单复制 assembly/loads/steps（复制整模型再编辑）；**依赖对象不自动带**（复制 section 不复制其 material，须另行复制）；目标模型有同名 instance 时先删后建，原有 set/surface 失效。
- **Keywords Editor**（Model→Edit Keywords）：把 CAE 不支持的 keyword（如 IMPEDANCE）加入模型；仅在生成网格后可用；内容随模型存库、修改模型后仍保留（可能失效导致分析失败）；缩进仅为显示、不写入 inp；重启分析忽略 Keywords Editor 的修改。
- **\*Conflicts**：Keywords Editor 与 CAE 后续修改指向同一 keyword 时，inp 中出现 *Conflicts 语句并导致提交报错——须在 Keywords Editor 中删除多余 keyword/数据行和所有 *Conflicts；无法解决的冲突可写出完整 inp（Job→Write Input）手工编辑后以 inp 为源建 job。
- **No-parts input file**：Model→Edit Attributes 勾选 Do not use parts and assemblies in input files，或命令行 `mdb.models[modelName].setValues(noPartsInputFile=ON)`，或环境文件 `cae_no_parts_input_file=ON`（会话内不可改）。无标签冲突时保留 node/element 编号，有冲突则警告后重编号。

## Session objects 与 descriptions、macros
- Session objects（display groups、view cuts、paths 等）与 session options（对话框设置）默认仅会话有效；可存到 .cae、.odb（须写权限）或 XML settings file；存 .odb 的随打开自动加载，其他需 File→Load Session Objects。按类别整存整取（不能只存部分 display group）；注意依赖（free body cut 引用 display group，须一起存）。
- Model/material descriptions 在 Edit Model Attributes / Edit Material 中填写，以注释行写入 inp（模型描述在文件头前，材料描述在材料定义前），不写 .odb。
- Macro Manager（File→Macro Manager）：Create 录制交互为命令存 abaqusMacros.py（录制中 Create/Delete/Run/Reload 不可用，Stop recording 保存）；不可覆盖同名宏。

## 导入导出的概念基础
- **可导入/导出的类型**：.odb（作为 mesh part 导入，可选 undeformed/deformed 及 step/frame；也可整模型导入，含 sets/surfaces/materials/sections/beam profiles）、.cae（跨库导入模型）、Abaqus/Nastran/ANSYS input file、ACIS、CATIA V4/V5、Parasolid、STEP、IGES、VDA-FS、SOLIDWORKS、Elysium Neutral File、DXF sketch 等。
- **实体表示**：wireframe（只有边/顶点，无法算体积/划分网格）→ trimmed surface（曲面几何+trim curves；交边被两面重复定义，逼近误差产生 gap；IGES/VDA-FS 用此）→ B-rep（共享边不重复，含拓扑信息；ACIS 内部用 B-rep；IGES 称 MSBO；VDA-FS 无 B-rep）。容差匹配才能成功重建实体；ACIS 精度 10⁻⁶。厂商对 IGES/VDA-FS 标准解释不一，导出选项要配对。
- **Valid / precise / imprecise / invalid**：imprecise=需用更松容差才能闭合体积，多数操作可用，尽量直接用；invalid=无法闭合体积（大 gap、edge 偏离 surface），可用 Geometry Edit 修复，或选择忽略状态（Invalid (ignored)，警告：操作可能失败/不稳定）；不修复也不忽略的 invalid part 只能作 display body 或施加 rigid body constraint。有效性不会自动重算——在 Part Manager 或 Model Tree 右键手动刷新，或用 Geometry diagnostics query。升级后变 invalid 的 locked part 可不解锁直接忽略以便重新划分网格。
- **Healing**：把邻近实体几何改为精确匹配（imprecise vertex=直径为局部精度的假想球、edge=假想管，球/管内点视为重合）；转 precise 常成功但耗时、增加复杂度、后续处理变慢；复杂曲面多的 part 易失败——首选回 CAD 提高精度重新导出。
- **导入策略**：终产品是有限元网格——先在 CAD 删除不需要的小特征（小特征导致局部细网格并主导分析时间，也常是精度错误根源）；tri/tet 或 advancing front 网格可用 Virtual Topology 忽略细节。
- **Import parts vs import assembly**：import parts 时原装配的 part-instance 关系丢失（实例化 9 次的螺栓变成 9 个相同 part，但位置保留）；import assembly 保持关系（9 个 instance 对应 1 个 part）、保留名称与 CAD 颜色、可只导入选定实例。
- **导入 part 属性**：建模空间自动判定（3D / planar 可选 2D 或 3D / 不跨 Y 轴的 planar 可选 axisymmetric，Y 轴为旋转轴可加 twist 自由度）；类型默认 deformable，可选 Discrete rigid 或 Eulerian；analytical rigid 不能直接导入——把几何导成 sketch 再建 analytical rigid part。可在导入时缩放或保持文件尺寸。
- **Associative interfaces**：选件，经 CAD Connection toolset 连接运行中的 CAD 系统（SOLIDWORKS、CATIA V5、Pro/ENGINEER 等），一键导入装配、CAD 修改后快速更新，CAE 中定义的 loads/BCs/sets/surfaces 及几何修改（partition、fillet）随再次导入自动重生（拓扑大改可能失败）；CAE 的几何修改不回写 CAD（Pro/ENGINEER 接口例外，可回改部分参数）。Elysium plug-ins 可导入 Parasolid 系 CAD（SOLIDWORKS、NX、Solid Edge、FEMAP、MSC.Patran）的零件与装配。

## 常见误区
- **复制 section 后找不到材料**：依赖对象要单独复制。
- **Keywords Editor 改完又改模型**：可能产生 *Conflicts 或失效引用，提交报错。
- **导入失败先怪格式**：多数问题是容差/小特征；先简化 CAD 模型并提高导出精度。
- **指望 invalid (ignored) 完全等价于 valid**：操作可能失败，应尽快在源 CAD 修复。

## 要点速记
1. 删过内容先 Compress/Save As 再归档 .cae。
2. 跨模型复制后立刻补复制依赖对象（material、profile 等）。
3. Keywords Editor 是"最后手段"，改后检查 *Conflicts。
4. 常用的 display groups/paths 存到 .odb 随文件自动加载。
5. 导入前在 CAD 删小特征、提精度；导入后用 Geometry diagnostics 查问题区。
6. 要保 part-instance 关系用 import assembly 而不是 import parts。

## 关联
- **ch009**：.cae/.odb 管理与 network ODB。
- **ch011–ch012**：IGES 细节与各格式导入导出任务页。
- **ch014**：Geometry Edit/Virtual Topology 在 Part module 的位置。
- **外部概念**：ACIS、B-rep、IGES MSBO、Virtual Topology toolset。
