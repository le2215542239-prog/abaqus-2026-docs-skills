# Chapter 060: Modeling techniques（6/6）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：springs/dashpots、submodeling、substructures

## 核心要点
本章讲 Engineering Features 的 springs/dashpots，以及两类模型缩减技术：submodeling（子模型）与 substructure（子结构）在 CAE 中的完整操作流程。

## 关键概念
- **Springs/Dashpots**：线性弹簧/阻尼器，可连接两点（Connect two points）或点接地（Connect points to ground，仅 Abaqus/Standard）；两者并行为并联行为。
- **Submodeling**：用粗网格 global model 的结果驱动局部精细 submodel；基本假设是子模型响应不影响全局响应。
- **Substructure**：把整个模型缩减为保留自由度的超单元；生成于 **Substructure generation** 步，使用期从 `.sim` 文件导入为 part。
- **Retained nodal dofs**：子结构保留（外部）自由度的边界条件，其余自由度视为内部。

## 操作路径
**Springs/Dashpots（Property 或 Interaction module → Special→Springs/Dashpots→Create）**：
- **Connect two points**：逐对选第一/第二点（viewport / Geometry / Mesh / Sets）；选择歧义时用 **Select the Entity Closest to the Screen** 的 Next/Previous 循环确认。Edit Springs/Dashpots 对话框的 **Spring/Dashpot Point Pairs** 表可增删/编辑点对。Axis 选项：`Follow line of action`（沿两点连线）或 `Specify fixed direction`（分别指定 Point 1/Point 2 自由度，仅 Standard；可再选 datum CSYS 或 global CSYS 定取向）。Property 区勾选 **Spring stiffness**（力/相对位移）与 **Dashpot coefficient**（力/相对速度）。
- **Connect points to ground**：仅 Abaqus/Standard；可后续编辑应用区域。
- part 级弹簧随 part 实例化；结果输出：Step module history output request 的 Domain 选 **Springs/Dashpots**。Springs/Dashpots Manager 管理。

**Submodeling 流程**：
1. **分析 global model**：粗网格+简化几何；输出请求必须包含 driven variables（位移/温度/压力等节点结果）。
2. **复制模型并改造**：Part module 删除原 part、在同位置建同名新 part（如壳全局模型转实体子模型时，实体必须包含在壳 part 范围内；均需 3D modeling space）。Step module 可改分析类型（general 或 linear perturbation）。Load module 删除落在被切除区域的载荷/BC/初始条件；保留的载荷/BC 必须与全局模型一致。Mesh module 细化网格；可改单元类型但不能改维度（2D/3D 须一致）。
3. **指定驱动文件**：Model→Edit Attributes → **Submodel** tab → toggle **Read data from job**，输入全局 .odb/.fil 名（两者同名同存时须带扩展名）；壳驱动实体时 toggle **Shell global model drives a solid submodel**。
4. **Submodel 边界条件**：Load module → Create BC → Category=**Other** → Type=**Submodel**；选切割产生的边/面（可叠加对称 BC，普通 BC 优先于 submodel BC）。Edit Boundary Condition：
   - **Driving region**：`Automatic`（自动搜索邻近全局区域）或 `Specify`（完整 set 名，语法 `assembly_name.part_name-1.set_name`）。
   - 壳驱动实体：填全局最大 **Shell thickness**；center zone 默认其 10%。
   - **Exterior tolerance**：absolute（默认=relative 值）与 relative（默认 0.05，全局平均单元尺寸分数，driven node 可超出全局单元的范围）。
   - 实体驱动实体/壳驱动壳：必须填驱动自由度列表（如 `1,2,3`，不可空）。
   - **Global step number**：读取驱动变量的全局步号；linear perturbation 步可指定增量（0=上一步末增量）；时间周期不同可选择缩放全局步时间。
   - 若 driven 节点在全局模型中被 `Fixed at Current Position` 的位移/转动 BC 或 connector 位移 BC 约束，CAE 忽略这些节点的 submodel BC 并在 .dat 中报告。
5. **Submodel load**：Category=Other → Type=**Submodel** 的载荷，选项类似（Driving region/Exterior tolerance/Global step number）；壳面需指定侧。
6. Job module 建新 job 提交。
7. **结果检查**：overlay plot 检查子模型位置（或提交前在 Assembly module 临时实例化全局 part 对位）；应力/应变 contour 在子模型边界应合理连续（验证"不影响全局"假设）。

**Substructure 生成**：
1. Step module 建 **Substructure generation** 步（CAE 把整个模型转为单个子结构；模型含 model instances 时不可用）。可多个生成步、生成步前可有多个预载步；要 retained eigenmodes（耦合声-结构）须先加 frequency extraction 步。
2. 每子结构唯一 **Substructure identifier**：字母 `Z` + ≤9999 数字。
3. **Recovery options**：生成时指定恢复区域（whole model 或 node/element set），使用期只能恢复这些 set；恢复时 CAE 需访问 `.mdl`/`.prt`/`.stt` 文件。
4. **Generation options**：重力载荷向量、频变材料属性、reduced mass/structural damping/viscous damping 矩阵；全局与子结构阻尼控制。
5. Load module 建 **Retained nodal dofs** 边界条件（保留节点在导入后显示为浅蓝色十字）；要在保留自由度之外加载可在生成步定义 load case。
6. Job module 提交；输出文件含 `名称_Zxxxx.sim`。

**Substructure 使用**：
1. 从 `.sim` 导入为 part（File→Import→Part 选 substructure；`.sim` 须与 `.prt/.mdl/.stt` 同目录，且需 `.odb` 用于网格显示）。
2. Assembly module 实例化（半透明显示）；可移动、可施加约束连接其余装配，但有限制。
3. Load module 建 **Substructure load** 定义激活生成时的 load case，可缩放或加 amplitude。
4. Step module field output request：Domain=**Substructure**，Select Substructure Sets 对话框只列生成时定义的 set（不能恢复 CAE 中新建的 set）。
5. 结果：每个子结构实例有独立 ODB（不含在装配 ODB 中）；Visualization module 提供 overlay plots 与 combining data from multiple output databases 把子结构结果合回整体。

## 常见误区
- **全局模型没请求 driven variables**：子模型无数据可驱动。
- **改子模型维度**：2D/3D 必须与全局一致，只能改单元类型。
- **在含 model instances 的模型里建 substructure generation 步**：不支持。
- **期望恢复 CAE 中新建的子结构 set**：只能恢复生成时定义的 set。
- **identifier 不合规**：必须 Z 开头加 ≤9999 数字。

## 要点速记
1. 弹簧阻尼同点并联；两点弹簧默认 Follow line of action。
2. submodel BC 的 driving region 用 Specify 时写完整 set 路径名。
3. exterior tolerance 默认 0.05（相对），壳驱动实体必填 Shell thickness。
4. 子结构保留自由度用 Retained nodal dofs BC 定义。
5. 子结构结果在独立 ODB，用 overlay/combine 合并查看。

## 关联
- **ch059**：springs 输出 Domain 选项、load case
- **ch061–ch071**：Visualization module 结果查看
- **外部概念**：*SUBSTRUCTURE GENERATE、*RETAINED NODAL DOFS、node-based submodeling
