# Chapter 013: Creating and analyzing a model using the Abaqus/CAE modules（1/42）—— Part module 概念：part、feature、类型与建模空间

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Part module 角色与进出；parts/features 关系；base feature；simplify feature list；part instance；modeling space；part types；part size；copying；orphan nodes/elements；rigid parts 与 analytical rigid sketch；rigid part vs rigid body constraint；display body；reference point；point parts；solid/shell/wire/cut/blend features；feature-based modeling 技巧；design/analysis intent；locking

## 核心要点
本章是 Part module 的概念总纲：part=有序 feature 列表、五种 part type、三种 modeling space、base feature 选择表、刚体/display body/reference point 机制，以及"怎么建才好改"的 feature 建模准则；开始建模前必读。

## 关键概念
- **Native part 与 feature**：Part module 创建的 part 以有序 feature 列表存储；feature 含几何+参数+规则（如 through cut 始终穿透，part 变厚时深度自动跟随）。改 part 后 Assembly module 自动重生全部 instance；不能直接改 instance 几何。
- **Parent-child 关系**：新 feature 依赖已有 feature 定位时建立父子关系；删父特征则子特征同删（删 cut 连带其上的 round）；改父特征可能使子特征重生失败（cut 加深成通孔→边上 fillet 丢失）。
- **Part instance**：Assembly/Interaction/Load module 操作的都是 instance；Mesh module 可操作 assembly 或单个 part。
- **Base feature**：建 part 的第一个 feature，须定 shape（solid/shell/wire/point）与生成方式（extrude/revolve/sweep/loft/planar 等）。第三方格式导入的 part=单一 base feature，不可修改、可叠加特征；mesh part 同理（可用 Edit Mesh 增删节点单元）。
- **Orphan nodes/elements**：脱离父几何的网格（来自 .odb/.inp 导入或 Mesh/Edit Mesh 操作）；可作为新 part 的 base feature；其面可作 sketch 平面继续加几何特征。
- **Reference point**：part 只能有一个（标签 RP，重建会提示删除旧点），出现在所有 instance 上；装配级可有多个（RP-1、RP-2…）。刚体 part 的 RP 即 rigid body reference point，对其施加约束/载荷/边界即控制整个刚体运动。

## Part types 与 modeling space
- **类型**：Deformable（默认，任意形状）；Discrete rigid（任意形状，接触分析中的刚体，仅 shell/wire 可划分刚体单元——3D 实体离散刚体须先转 shell 才能实例化）；Analytical rigid（更便宜，轮廓必须光滑，只能用 Sketcher 由线/圆弧/抛物样条构成，单一连通可不闭合曲线；建好后 Part 工具不可用，只能改原草图；不能直接导入——导成 sketch 再建）；Eulerian（材料可流动的域）；Electromagnetic（仅电磁模型）。Model Tree 右键 part→Edit 可改类型（先刚体试算再改 deformable 是常用验证策略）。
- **Modeling space**：Three-dimensional（X,Y,Z；任意特征组合）；Two-dimensional planar（X–Y 平面；只能 planar shell/wire，cut 为 planar through cut）；Axisymmetric（Y 轴为旋转轴；可加 twist 自由度）。指嵌入空间而非拓扑——3D part 可含 2D shell、1D wire。Model Tree 右键可改；导入时按文件/单元类型判定。
- **Base feature 选择表**（按 type×space）：Deformable-3D 任意；Deformable-2D/轴对称：planar shell、planar wire、point；Discrete rigid-3D 任意（实体须转 shell）；Discrete rigid-2D：planar wire、point；Analytical rigid-3D：extruded/revolved shell，2D：planar wire；Eulerian/Fluid-3D：extruded/revolved/swept solid；Electromagnetic-3D 同左，2D：planar shell。
- **Approximate size**：决定 Sketcher 图纸与网格间距，取零件最大尺寸；推荐 10⁻³–10⁴（几何引擎下限 10⁻⁶），超出应换单位制；**建后不可改**（可复制 part 时缩放）。

## Feature 类型速览
- **Solid**（Shape→Solid）：Extrude（可加 draft 角或 twist：给定 twist 中心与 pitch=360° 扭转的挤出距离）、Revolve（construction line 为轴，可加 pitch 沿轴平移）、Sweep（沿路径）、Loft（起始/终止截面+相切约束+中间截面+路径）。仅 3D 空间 part 可用。
- **Shell**（Shape→Shell）：Extrude/Revolve/Sweep/Loft 同上；Planar（在平面或 datum plane 上画轮廓，不能覆盖已有面，只生成伸出部分）；From Solid（实体面转壳=抽空）。2D/轴对称 part 只能用 Planar。厚度由 Property module 的 section 定义。
- **Wire**（Shape→Wire）：可加任意 deformable/discrete rigid part；截面由 section 定义；用 beam/truss/轴对称 shell 单元划分（当前版本对 wire 可指派的 section 类型有限制——具体清单在提取文本中缺失）。
- **Cut**：profile 必须封闭；可一次草图多 profile 生成多个 cut，但作为单一 feature 编辑；不能加到 analytical rigid part。
- **Blend**（Shape→Blend→Round/Fillet 或 Chamfer）：仅 3D solid；2D/轴对称 part 的圆角在草图里画。
- **Point part**：可加 datum/wire；典型用法：带质量/惯性的点（Inertia）+ display body 代表原刚体 + connector（JOIN/REVOLUTE）连到模型。

## 刚体相关
- **Rigid part vs rigid body constraint**：rigid part 属于 part（所有 instance 皆刚），rigid body constraint 属于装配中的区域（可只让部分 instance 刚）；刚体 part 未建 RP 时每个 instance 都必须被 rigid body constraint 包含；Part module 没建 RP 的刚体 instance 不能靠 Assembly module 的 RP 直接作为刚体参考点（但可与 Assembly 建的 RP 组成 rigid body constraint）。
- **Display body**（Interaction module 施加）：仅显示用，可施加于 deformable/rigid、含几何或 orphan 单元的 part，可固定或跟随选定点；不划分网格即可参与展示。
- **Locking**：Model Tree/Part Manager 加锁防止误改（非安全机制）；数据库升级时自动锁全部 part/装配（加快升级），解锁触发重生；用户自锁解锁不重生；升级锁定的 part 先做 set/property 修改再解锁会使修改失效——**先解锁再改**；解锁重生失败时 locked/unlocked 两版都保留。

## Feature 建模准则（Using feature-based modeling effectively）
1. 先用 extrusion/revolution/cut/sweep 建基本体，再加附加特征，再加 round/fillet，**最后才 partition**。
2. 新特征用 reference geometry（已有顶点/边）或尺寸定位，否则后续修改不可预测。
3. 草图要标注尺寸——记录设计意图并驱动重生。
4. 孔/槽草图留出与已有特征的重叠余量（profile 伸出被切面），重生更稳。
5. 能用 solid 就不用 shell（容差要求低、可用 round/chamfer）；先做实体再 From Solid 抽壳；要给抽壳件加新特征时：删掉最后的 solid-to-shell 特征→加实体特征→重新抽壳。
6. 别用 cut 当 suppress 用——冗余特征拖慢重生且失败原因难查；几何缓存可提速但耗内存。
7. 先建完所有 part 再装配、再施加载荷/边界——后改 part（如 partition 已加载面）会导致属性只落在部分区域。
8. 过细特征（fillet、小孔）会主导分析时间：可建精细模型但分析前 suppress，或复制时 Compress features（不可再改参数但重生快）。

## 常见误区
- **实例化 3D 实体离散刚体**：报错——先回 Part module 把实体面转 shell。
- **给 analytical rigid 加 Part 特征**：只能编辑原草图。
- **approximate size 随便填**：建后不可改，填错只能复制缩放。
- **先施加载荷再改几何**：属性定位可能错乱。

## 要点速记
1. Part=feature 列表，设计意图靠 feature 类型（through/blind）表达。
2. 刚体首选 analytical rigid（光滑轮廓），复杂刚体用 discrete rigid。
3. RP 是刚体运动与载荷的唯一抓手，part 级只能有一个。
4. 建模顺序：基本体→附加特征→圆角→partition→装配→属性。
5. 验证用刚体/粗模型试算，正式算前再换回 deformable/解除 suppress。

## 关联
- **ch014**：extrude/revolve/sweep/loft 参数细节与 Part module 各 toolset。
- **ch015**：各特征的任务级创建步骤与 Create Part 对话框。
- **ch016**：Property module——给 shell/wire 配 section。
- **外部概念**：connector、Inertia、rigid body constraint（Interaction module）。
