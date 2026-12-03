# Chapter 44: Creating and analyzing a model using the Abaqus/CAE modules（32/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Remeshing Rules Manager / Changing mesh controls for previously meshed regions / Manually resizing and remeshing / Creating a remeshing rule（Step and Indicator、Sizing Method、Constraints）/ Setting the mesh algorithm / Adding layers of wedge elements / Assigning mesh controls / Redefining region corners / Global renumbering / Sweep path 与 stack orientation / Element shape / Meshing technique / Element type 关联 / Creating/Deleting a mesh、mesh part / Obtaining mesh information / Verifying element quality / Optimization module 入门（enter/exit、role、tasks）

## 核心要点
本章是 Mesh module 的"属性与网格管理"操作集合：mesh controls（单元形状、meshing technique、algorithm、sweep path、stack orientation、boundary layer）、element type 关联、全局重编号、网格查询与质量验证、mesh part，以及 remeshing rule 的创建与配置；末尾引入 Optimization module 的基本概念。配置区域网格属性或做自适应重划分时查阅。

## 关键概念
- **Mesh Controls dialog**：指定区域内 element shape 与 meshing technique；某些情况还可选 transition 选项、redefine region corners。主菜单 Mesh → Controls 打开。
- **Remeshing Rules Manager**：创建、编辑、复制、重命名、suppress/resume、删除 remeshing rule；Name 与 Description 两列。主菜单相应命令打开。
- **Sizing method（重划分尺寸算法）**：Default method and parameters（除 ENDENERI、HFLERI 用 Uniform error distribution 外，其余 error indicator 用 Minimum/maximum control）；Uniform error distribution（力求每个单元都满足误差目标，通常得到全局收敛网格）；Minimum/maximum control（控制 base solution 最小/最大值位置的网格密度，配 Mesh Bias：Strong 更聚焦高值区，Weak 更平缓）。
- **Error target**：Automatic target reduction（每次迭代按固定量降误差，误差指示达 1% 视为满足，仅作防过算保护）或 Fixed target(s)（输入百分比目标）。
- **Medial axis vs Advancing front**：两种自由网格算法，哪个更好难以预测，需试验。
- **Boundary layer**：自由 tet 网格时沿区域边界面叠加 wedge 单元层（壁面最薄，向内渐厚）。
- **Mesh part**：从已划分网格的 part/assembly 创建的纯网格 part（无几何特征，由节点、单元、surface、set 定义）；set、surface、section assignment 从源对象复制，载荷与相互作用随之传递；可再加几何特征或用 Edit Mesh 修改。
- **Stack orientation**：continuum shell、cohesive、cylindrical、gasket 单元有明显方向性；sweep 网格默认 stack 方向沿 sweep path；可用 stack orientation 工具基于所选面（作为栈顶）统一指定，与 sweep 方向无关。

## 命令与 API（GUI 操作路径）

### Remeshing rule 创建与配置
路径：主菜单 → Adaptivity 相关命令 → Create Remeshing Rule dialog。先选应用区域（或 Done 选整个模型；区域 modeling space 必须同质，不能固体壳体混选；建议用 Partition 隔离应力奇异区并排除在规则外）。

| 标签页 | 关键字段 |
| --- | --- |
| Step and Indicator | Step（规则只在该 step 生效，仅 Abaqus/Standard procedures）；输出频率（每个 increment 或 step 末；未收敛时若按 increment 保存可用最近值手动续划）；Error Indicator Variables（可多选，每个变量伴随写出对应 base solution 变量） |
| Sizing Method | Method：Default / Uniform error distribution / Minimum/maximum control；Error Indicator Targets：Automatic target reduction 或 Fixed target(s)（Minimum/maximum control 时分别给最大、最小值位置目标）；Mesh Bias（Strong/Weak，仅 Minimum/maximum control） |
| Constraints | 最小/最大单元尺寸（限制 sizing function，非绝对约束，生成网格只近似）；最大单元数（sizing function 调整目标误差与尺寸使单元数不超限，实际仍可能超出） |

Manual remeshing：主菜单相应命令手动应用规则，需输入前次分析生成的 output database 名；用于研究规则效果或续跑中断的 adaptivity 过程；满意后再用同一规则驱动 Job module 的自动迭代。

### Mesh controls 与属性操作
| 操作 | 路径 | 要点 |
| --- | --- | --- |
| Element shape | Mesh → Controls | 2D：Quad / Quad-dominated（默认）/ Tri（实体面上唯一可用）；3D：Hex（默认）/ Hex-dominated（过渡区允许 wedge）/ Tet / Wedge。已划分区域会提示删除网格或取消 |
| Meshing technique | Mesh → Controls → Technique | 默认 top-down 技术按几何与单元形状自动指派；多区域不同技术时显示 As is；改单元形状引发自动指派时显示 Multiple。bottom-up 必须手动指派/移除，几何修改后子区域继承；点 Defaults 可恢复 top-down。区域面按将用技术着色（bottom-up 区域面默认粉色=自由网格，structured 面绿色；bottom-up 实体区域 light tan，tet 区域粉色） |
| Mesh algorithm | Mesh Controls dialog → Algorithm | Medial axis / Advancing front；Minimize the mesh transition（默认开，减少畸变；关掉网格更贴近 seeds）；Use mapped meshing where appropriate（默认开；关掉简单面质量可能变差）；tet 时可选默认算法或 6.4 及更早算法（默认更稳健，尤复杂形状与薄体）；Non-standard interior element growth（增长率 1.0–2.0，加大内部单元提效率） |
| Redefine region corners | Mesh Controls dialog 相应按钮 | 仅 structured 表面区域；未选角点的相邻两边内部合并为一条逻辑边（如五边形去一角变四边形走 quad 模式）。structured 表面需 3–5 条逻辑边；含 virtual topology 时必须恰选 4 个角 |
| Sweep path | Mesh Controls dialog → Redefine sweep path | 区域有多个合法扫掠路径时可重选；gasket 单元轴、continuum shell/cohesive 的 stack 方向、cylindrical 单元的环向都与 sweep path 对齐 |
| Stack orientation | Mesh module 工具 | 对非 tet 单元胞指定；选面为栈顶；可一次作用于多个 cell，后续新划分 cell 的方向会对齐既有方向 |
| Wedge boundary layer | Mesh → Controls → 勾 Insert boundary layer → Assign Controls | Boundary Layer dialog：Wall element height（首层厚度）、Growth factor（1.0–2.0）、层数；显示 Boundary layer thickness；Inactive faces 排除近平面/对称面；可 Create set 保存边界层单元。失败时先查预览（尖角处自交等）再调参数 |
| Element type 关联 | 主菜单相应命令 → Element Type dialog | 可为区域内所有可能出现的单元形状预设类型；element type 表现为 feature，partition 后子区域继承父区域设置 |
| Global renumbering | Mesh module 主菜单相应命令 → Global Numbering Control dialog | 设置 node/element 的 start label；dependent instance 的操作在 part 层级生效（影响所有实例）；已划分则立即重编号并保持原顺序与增量，未划分则划分时生效 |
| Profile 触及旋转轴的 revolved 实体 | Partition 工具 | 需用 partition 把区域分成两块才能全 hex 扫掠（如圆柱体直接不能 swept mesh） |

### 网格创建、删除、查询与验证
- **Deleting a mesh**：主菜单 Mesh 删除命令（Part/Instance/Region 级）；删除网格不删除底层 seeds，可改布种后重建。
- **Changing mesh controls for previously meshed regions**：改动 mesh controls 会使已有网格失效，弹窗提示 Delete Meshes 或 Cancel；可勾 Automatically delete meshes invalidated by mesh control changes 本会话免提示。
- **Creating a mesh part**：主菜单相应命令，从当前已划分 part/assembly 或所选已划分实例创建；仅已划分区域纳入 mesh part。
- **Obtaining mesh information**：Tools → Query → Query dialog 选项：
  - Shell element normals（顶面棕色、底面紫色）；Beam element tangents（青色箭头）；Mesh stack orientation（hex/wedge 顶棕底紫，quad 用箭头，高亮方向不一致的面/边）
  - Mesh（节点/单元总数、各形状单元数；勾 Display detailed report 打开 Mesh Statistics dialog，可按实例或单元类型列表）
  - Element（标签、拓扑、分析用单元类型、节点连接）
  - Mesh gaps/intersections（高亮不兼容界面、裂纹/缝隙、穿插面；可保存相关单元/几何 set）
  - Free/Non-manifold edges（free=只属于一个外表面单元的边；non-manifold=被两个以上外表面共享；solid part 不应存在，shell part 视设计而定）
  - Unmeshed regions（高亮未划分区域，可存 set）；Unassociated geometry（Query Unassociated Geometry dialog 高亮未关联网格的几何）
- **Verifying element quality**：主菜单 verify 工具。按 Element 逐个查询时 message area 显示：part/instance 名、element index、形状、三角形/tet 的 shape factor、面内最小/最大角、aspect ratio、geometric deviation factor、stable time increment、声学单元最大允许频率、最短/最长边、是否通过 Abaqus/Standard 与 Abaqus/Explicit 的 input file processor 检查；也可按 Part/Part Instances/Geometric Regions 批量验证。

### Optimization module 入门
- **进入/退出**：context bar 的 Module list 选 Optimization；退出直接切其他模块，优化定义随 model database 保存（File → Save）。
- **模块职责**：创建 optimization tasks（优化定义，Job module 的 optimization process 引用它运行）、design responses（从 ODB 直接或间接提取的标量，如体积、总应变能）、objective functions（引用一个或多个 design response 的目标，如最小化总应变能=最大化刚度）、constraints（限制拓扑/形状改变量，引用单个 design response，不可组合；不满足则优化不可行）、geometric restrictions（frozen region、防倒扣等制造约束）、stop conditions（迭代次数或目标函数变化量阈值）。

## 代码示例
本章为 GUI 操作指南，无代码示例。

## 参考表
（见上文"Mesh controls 与属性操作"与 remeshing rule 标签页两张表。）

## 常见误区
- **把 Constraints tab 的最小/最大尺寸当绝对限制**：它们只约束 sizing function，生成网格中个别单元边可超出。
- **改 mesh controls 后旧网格还在**：设置变更会使旧网格失效，必须删网格重建才生效。
- **mapped meshing 与自适应重划分同用**：resize 算法可能收敛慢、迭代多，必要时关 Use mapped meshing where appropriate。
- **boundary layer 配非自由 tet 网格**：Insert boundary layer 仅在选择自由 tet 网格时出现。
- **对 dependent instance 做重编号以为只影响所选实例**：操作在 part 层级生效，影响所有实例。

## 要点速记
1. Mesh Controls dialog 是 element shape、technique、algorithm、boundary layer 的统一入口（Mesh → Controls）。
2. Element type 是 feature，partition 后子区域自动继承。
3. 验证网格用 verify 工具（逐单元或按区域），分析前务必执行。
4. Solid part 不应有 free/non-manifold edges；用 Query 检查。
5. Sweep path 决定 gasket/shell/cohesive/cylindrical 单元的方向性，必要时 Redefine sweep path 或指定 stack orientation。
6. Mesh part 复制 set/surface/section assignment，可直接承接原载荷与相互作用。

## 关联
- **ch043**：seeding、remeshing rule 概念、兼容网格为本章操作的前提。
- **ch045**：Optimization module 的 task 创建与 topology/sizing/shape 配置细节。
- **外部概念**：Solution-Based Mesh Sizing、Singularities、Error indicator 输出变量、optimization process（Job module）。
