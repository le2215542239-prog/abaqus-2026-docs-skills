# Chapter 46: Creating and analyzing a model using the Abaqus/CAE modules（34/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Configuring basic settings（bead stiffness/general task）、Configuring advanced options、Configuring the nodal move settings、Configuring the perturbation settings、Creating and editing a design response、Selecting the data source of a design response、Combining design responses（condition-based topology/shape、general topology）、Filtering/Cutoff/Normalizing a design response for a shape optimization、Creating objective functions、Creating constraints、Creating and editing geometric restrictions、Frozen area / Member size / Cyclic / Planar / Rotational / Point symmetry / Minimum width / Thickness control / Clustering restriction（topology/sizing）

## 核心要点
本章讲 Optimization module 中优化的"配方"如何定义：design response（设计响应）→ objective function（目标函数）→ constraint（约束）→ geometric restriction（几何限制），以及 bead/sizing task 的高级配置。定义拓扑/尺寸/形状优化任务时查阅。

## 关键概念
- **Design response**：优化读取的标量响应（如体积、位移、应力、特征频率），作用于 Whole Model、Body (elements) 或 Point (nodes) 区域；可跨多个模型（每个模型需同网格、同截面指派，且都在当前 session 打开），用于模拟非线性载荷工况。
- **Objective function**：对一个或多个 design response 加权组合，Target 三选一：Minimize design response values / Maximize design response values / Minimize the maximum design response values（均以相对参考值的加权和/最大差为准）。
- **Constraint**：限制优化对拓扑的改动；约束无法满足则优化不可行。执行优化时约束写入 history output：体积类响应始终以初始值的分数报告，其余以绝对值报告。
- **Geometric restriction**：限制 Optimization module 能做的几何改动，含 frozen region（不可移除材料的区域）与制造约束（如防止脱模倒扣）。
- **Operator（跨设计区域）**：Sum of values（体积/重量/惯量/重力类只能用 Sum）、Minimum value、Maximum value（应力/接触应力/应变类只能用 Maximum）。跨 step/load case 同样有 Sum/Min/Max。
- **Sigmund filter**：bead/general 优化中平滑解的过滤器；Filter Radius 可按 Relative to average edge length（默认 4，0 表示关闭）或 Absolute value 指定。

## 命令与 API（GUI 操作路径）
- 创建 design response：Optimization module 主菜单 → **Design Response → Create**；在 prompt area 选区域（Whole Model / Body (elements) / Point (nodes)，或点 **Sets** 从已有 set 列表选），点 Done 进入 **Edit Design Response** 对话框。
  - **CSYS**：默认全局坐标系；可点选 datum coordinate system、Datum CSYS List 按名选择，或 Use Global CSYS。
  - **Variable** 页：选变量及分量；内力/内力矩响应必须再选 nodal subset region（构成截面的节点）。
  - **Steps** 页：选模型、step 或 load case；特征频率优化还须选关心的 modes。默认取最后一个 load case 和最后一个 step。
- 组合 design response：condition-based topology/shape 支持两响应运算 Add、Subtract、Multiply、Divide、Minimum、Maximum；单响应运算 Absolute value、Sine、Cosine、Tangent、常用/自然对数、Square root、Exponential、Nth Root、Nth Power、Integer、Nearest integer、Sign、相邻迭代差。general topology 支持同类响应的 difference/absolute difference，以及最多 10 个位移响应的 weighted combination。
- shape optimization 的响应后处理：filter（平滑局部峰值，含最大影响半径、曲率依赖权重）、cutoff filter（截断局部峰值）、normalize（加权组合前归一化，如不同区域受不同载荷时）。
- 创建 objective function：主菜单 **Objective Function → Create** → 命名 → **Edit Objective Function** 对话框选 Target，在 Name 列菜单选 design response；工具行可添加单个/全部有效响应、删除或新建响应；可直接改 weight 与 reference value。
- 创建 constraint：主菜单 **Constraint → Create**，选 design response（或组合）并给定约束值（如体积 ≤ 初始体积 50%）。
- 创建 geometric restriction：主菜单 **Geometric Restriction → Create**（或 Geometric Restriction Manager 中点 Create，或工具箱图标）→ 命名 → 选类型 → 选区域 → **Edit Geometric Restriction** 对话框设置参数。

## 代码示例
本章为 GUI 操作指南，无代码示例。

## 参考表

### 拓扑/尺寸优化 geometric restrictions 对照（本章部分）
| Restriction 类型 | 适用优化 | 关键参数 / 要点 |
|---|---|---|
| Frozen area | topology、sizing | 冻结区域（如接触面、支承面、承载面）不被修改但仍计入重量/惯量；建议冻结施加了 prescribed conditions 的区域，可稳定优化、减少迭代 |
| Member size | topology | 最小/最大构件尺寸（输入值可理解为半径）及桁条间最小距离；最小值须大于 2 倍平均单元尺寸以避免网格相关；计算开销大，先做无限制优化再决定在哪施加；与 demold 组合仅限 general topology |
| Cyclic symmetry | topology、sizing | 沿坐标轴按指定距离复制所选区域；可用全局或 datum 坐标系；可将 frozen region 排除在对称之外 |
| Planar symmetry | topology、sizing | 以坐标轴法向定义对称面，强制结果关于该面对称 |
| Rotational symmetry | topology、sizing | 选坐标轴为对称轴，并输入 repeating segment 角度 |
| Point symmetry | topology、sizing | 关于所选坐标系原点对称 |
| Minimum width | sizing | 防止出现等厚薄条、壳厚度振荡或棋盘格模式；最小宽度须大于平均单元边长 |
| Thickness control (Sizing) | sizing | 壳厚度上下限：Thickness by value（绝对值）或 Thickness by fraction（相对初始厚度分数），分别设 Minimum / Maximum |
| Clustering | sizing、topology | 指定区域优化后形成等厚（sizing）或等伪密度（topology）簇，便于用等厚板料制造；建议先无 clustering 优化，再依初设计划分簇 |

### bead/sizing task 高级配置（optimization task editor 各 tab）
| Tab | 关键设置 |
|---|---|
| Basic | 是否 respect boundary conditions；默认对整个模型冻结边界条件区域，可改为只冻结所选区域 |
| Nodal Move | Nodal update strategy（默认 Conservative，响应敏感时可更激进但易不稳定/不收敛）；Nodal move limit（0–1，默认 0.1，收敛困难时调小）。节点最大位移由 bead optimization constraint 的 bead 高度给定 |
| Perturbation | 跟踪的特征模态数（默认 5）；可将特征频率下限设为首轮目标频率的 25% 以避免跟踪过多局部低频模态；若 design response 用 Kreisselmeier-Steinhauser 公式则无需 mode tracking，但模型须有所跟踪数量特征频率的输出请求；可选跟踪区域提升性能 |
| Advanced | bead 宽度（默认内部计算，可给绝对值）；迭代数（默认 2，影响步长）；Penalty Conditions：Minimum stress ratio（默认 0.001，von Mises 应力低于 比值×设计区最高应力 的区域不加筋）、Maximum membrane stress ratio（默认 1.0，避免膜应力主导区域加筋）；Bead perturbation（默认 0.0001，半解析灵敏度的有限差分步长）；可选 Use Abaqus sensitivities when possible、Use Group Operator when possible（>5000 单元/节点大组）；sizing 任务还有 Growth direction opposite to shell normal 开关 |

## 常见误区
- **design response 跨模型时网格不一致**：多模型组合要求每个模型网格与截面指派完全相同，否则无法使用。
- **选错变量导致响应不可用**：Variable 页可过滤只显示可用于 objective function 或 constraint 的变量，避免创建出不能按预期使用的响应。
- **member size 限制滥用**：计算代价很高且最小值小于 2 倍单元尺寸会使结果网格相关；应先跑一次无限制优化定位需要限制的区域。
- **关闭 Sigmund filter（半径设 0）**：可能得到数值最优但不平滑、不可制造的解。

## 要点速记
1. 先建 design response，再组合成 objective function 与 constraint，最后用 geometric restriction 限定可制造性。
2. 冻结施加边界条件/ prescribed conditions 的区域，可显著减少迭代次数。
3. 体积类约束的 history output 是初始值分数，其余是绝对值。
4. 形状优化组合多个响应前先 normalize，再按 weight 加权。
5. 内力/内力矩响应必须额外选 nodal subset 截面节点。

## 关联
- **ch047**：其余 geometric restrictions（demold、milling、shape/bead 类）与 local stop conditions。
- **ch048**：Job module 中的 optimization process（提交、监控、合并结果）。
- **外部概念**：TOSCA 优化引擎、method of moving asymptotes、Kreisselmeier-Steinhauser 特征频率聚合公式。
