# Chapter 011: Working with Abaqus/CAE Model Databases, Models, and Files（3/4）—— IGES 细节与各种格式导入任务页

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：IGES options/entity/log/export；import model from .cae/inp/.odb/Nastran/ANSYS；IGES 导入策略；import sketch/part/assembly 任务页（ACIS、CATIA V5、Elysium、IGES、Parasolid、STEP、VDA-FS、SOLIDWORKS、ODB、substructure、inp）

## 核心要点
本章是 File→Import 的操作手册：IGES 选项详解、可识别的 IGES 实体表、从 inp/ODB/Nastran/ANSYS/.cae 导入模型的规则，以及逐格式的 part 导入对话框（Name-Repair / Part Attributes / Scale / IGES Options 四个 tab）。

## 关键概念
- **IGES options（Create Part from IGES File → IGES Options tab）**：
  - *Trim Curve Preference*：默认按文件信息决定；`Always use parametric data`（按 (u,v) 参数在曲面上重算，曲面挠度过大时 trim 曲线可能不贴面→产生 gap）；`Always use 3D data`（用三维坐标，曲线跟随曲面更稳但导入更慢）。
  - *MSBO*（entity 186，B-rep 实体）：扫描到即自动开启；文件很大时需手动设置。CATIA V5 能导出 MSBO，SOLIDWORKS 不能。
  - *Levels*：只导入列出的层（如 `0:2,4`）；非几何层自动忽略；可删不可加；单层文件不可编辑。
- **IGES log**：每次导入在启动目录写 abaqus_read_iges.log（覆盖），记录转换的实体与问题。
- **IGES export**：默认 standard flavor、单层写出；可按目标 CAD 应用选 flavor。
- **可识别 IGES 实体**：100 圆弧、104 圆锥曲线（1/2/3）、106（11/12/63）、108 有界平面、110 直线、112 参数样条曲线、114 参数样条曲面、116 点、118 直纹面、120 旋转面、122 柱面、123 方向、124 变换、126/128 有理 B 样条曲线/曲面、130/140 偏置曲线/曲面、141–144（Boundary、Curve on parametric surface、Bounded surface、Trimmed surface）、186 MSBO、190/192/194/196/198（平面/圆柱/圆锥/球/环面）、502/504/508/510/514（Vertex list/Edge list/Loop/Face/Shell）。**不支持 composite curves（102）**。

## 从分析类文件导入模型（File→Import→Model）
- **从 .cae**：完整复制模型（不含与模型无直接关系的库级数据）；旧版本 .cae 须先升级；副本与原模型无链接；可勾选导入后立即弹出 Copy Objects 对话框。
- **从 Abaqus input file**：keyword 转为模型对象（如 ELASTIC→Property module）；不支持的 keyword 忽略并警告（可用 Keywords Editor 补）；不要用大小写区分同名组件；inp 不能完整保存模型——勿用于归档。可导入：nodes/elements、sets/surfaces/contact node sets、adaptive mesh controls、materials/sections/orientations、descriptions、interactions 及属性、discrete fasteners、全局坐标系下的 loads/BCs、amplitudes、procedures/output requests/monitor variables。注意：
  - part 以 mesh 导入；ITS* 与 U* 单元不能导入；DCOUP*/DRAG*/FRAME*/GAP*/INTER*/JOINT*/LS* 可导入但截面属性不支持；pore pressure cohesive 可导入但 CAE 中不可见。
  - part/assembly 结构的 inp 保留 part set 与 assembly set 之分（part set 在装配模块只读）；非装配结构的 inp 中 sets 多数导入为 assembly set，section 引用的导入为 part set；**node-based surface 导入为节点 set**（出现在 Set manager 而非 Surface manager）。
  - 仅第一步被停用的 contact pair 的重新激活可导入；assembled fasteners 与 point-based fasteners 不能导入；相同 element-based DLOAD 会合并为 internal surfaces 上的 surface-based 载荷。
  - 超大量属性（约 8000 个以上 step/predefined field）导入很慢。
  - submodel 的 inp 导入后须在 Model→Edit Attributes→Submodel 页重新指定全局解 .odb/.fil 文件名。
- **从 .odb**：每个 part instance 导入为独立 part（已含装配平移旋转，朝向可能与原 part 不同）+ 装配；sections 导入但 section assignment 不导入；beam profile 指派不导入；部分材料定义不写入 .odb（缺失时改从 inp 导入）。
- **从 Nastran input file**：可控元素类型映射、PSHELL/PCOMP→Abaqus sections 的三种生成方式、pre-integrated shell sections、density/mass/rotary inertia 缩放因子、SOL 101/108/111→带 load case 的摄动步、beam offset 用新建节点+刚接耦合处理。
- **从 ANSYS input file**：常见实体的转换详见 Translating ANSYS Input Files to Partial Abaqus Input Files。

## 逐格式 part 导入（File→Import→Part）
- 通用对话框 tab：Name-Repair（命名+自动修复选项）、Part Attributes（modeling space 自动判定；type 默认 deformable，可选 Discrete rigid/Eulerian）、Scale（No scale / Use transform from file, including scale / Multiply all lengths by——缩放会连原点偏移一起放大）、（IGES 另有 IGES Options tab）。导入后可取消（prompt area Stop），完成时提示 validity/precision 问题，用 Query toolset 定位。
- **ACIS**：可含多个 part；不能混合 modeling space（如 solid+轴对称面）或混合类型；导入后成为新 part 的 base feature（不可直接改，可叠加特征）。
- **CATIA V5**：直接导入需 CATIA V5 Associative Interface 许可；只进不出；导入为 base feature。
- **Elysium Neutral**：自动识别 NX/Pro/ENGINEER 来源；导入为 base feature。
- **Parasolid**：经 Elysium 转换器（Unigraphics、SOLIDWORKS、Solid Edge、FEMAP、MSC.Patran 产物）。
- **STEP / SOLIDWORKS**：文件含多 part 时默认全部导入，可 Import part number 指定单个；多 part 可分别建 part 或合并为单个 part（合并时可给 stitching tolerance 缝合）；命名可用文件内名称或自定义名+序号（ImportedPart-1…）。
- **IGES / VDA-FS**：文件含多 part 时合并为单一 part 导入；导入为 base feature。
- **从 .odb 导入 mesh part**：列出实例及类型（deformable/discrete rigid）供勾选；单选可改名、多选不可改；modeling space 与类型不可改；默认 undeformed，勾选 Import deformed configuration 并选 step/frame（位移读 U，无 U 读 UT）；同名 part 提示 overwrite 或 replace mesh——replace 保留原 sets/section assignments（因按节点/单元号引用，新旧网格须相似，如 undeformed↔deformed 互换）。
- **从 inp 导入 part**：每 part 一个 orphan mesh part；sections/materials 不导入。
- **Substructure**：导入 .sim 为 part 定义，.sim 须与其引用的 .prt/.mdl/.stt 同目录、同版本，另需 .odb 供网格显示。
- **Import sketch**：须为可映射到草图平面的二维轮廓；无法翻译为 Sketcher 实体（line/circle/arc/spline）的几何被忽略；3D 几何按规则投影处理（细节在提取文本中缺失）。
- **Import assembly**：可整装配或选定实例导入，追加到现有装配并保持原位；**不支持子装配**——子装配全部展平为单一装配。
- **IGES 导入排错流程**：defeature（CAD 端先简化）→ 调 IGES options → Geometry Edit 修复 → 诊断（Entity Filter 查不支持实体；面上灰/浅色未连线是自动精确化引入的 silhouette lines，应删面或不勾选 Convert to precise representation 重导；试划分网格，不能画网格的面=几何差）→ 回源 CAD 重新导出（无关实体会致失败）。

## 常见误区
- **用 inp 归档模型**：数据不全，归档用 .cae。
- **node-based surface 找不到**：被导入成节点 set 了。
- **ODB 导入后丢材料/section assignment**：这些不写入/不导入，必要时改从 inp 导入。
- **直接改导入的 base feature**：不可改，用附加特征或 Geometry Edit。
- **忘了 .cae 需先升级**：旧版本库导入前必须 upgrade。

## 要点速记
1. IGES 出问题先看 abaqus_read_iges.log 与 Entity Filter。
2. 要保留 part-instance 关系选 Import→Assembly；只要网格选从 .odb/inp 导 part。
3. 导 deformed 形状用 Import Part from ODB + step/frame。
4. 导入后先查 validity/precision（Query→Geometry diagnostics）。
5. 缩放选 Multiply all lengths by 时注意原点偏移也被缩放。
6. 装配导入不支持子装配，层级会展平。

## 关联
- **ch010**：导入概念（精度、invalid part、associative interfaces）。
- **ch012**：Elysium/Parasolid 装配导入与全部导出格式。
- **ch016**：导入网格后在 Property module 重新指派 section。
- **外部概念**：Elysium 转换器、SIM database、Nastran bulk data。
