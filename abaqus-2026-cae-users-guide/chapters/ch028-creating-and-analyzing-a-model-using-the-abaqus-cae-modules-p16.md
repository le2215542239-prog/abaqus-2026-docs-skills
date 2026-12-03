# Chapter 028: Creating and analyzing a model using the Abaqus/CAE modules（16/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：step 概念、线性与非线性过程、步序列限制、step replacement、输出请求（field/history、传播、管理器、编辑器）、step control、ALE adaptive meshing、integrated/restart/diagnostic/monitor 输出、solution/solver controls、Step Manager、创建/编辑/替换/重置步、Nlgeom

## 核心要点
本章讲 **Step 模块** 的核心概念与管理器操作。查本章的场景：规划分析步序列、配置输出请求传播、理解 Nlgeom 规则、做步替换与重启动输出设置。

## 关键概念
- **Initial step**：CAE 自动创建且唯一，不可改名/编辑/替换/删除；用于定义分析开始时的边界条件、预定义场与相互作用；线性摄动步的 base state 来自初始步。
- **General vs Linear perturbation 步**：general 步定义顺序事件（上一步末状态是下一步初状态）；linear perturbation 步给出相对最后 general 步状态的线性响应，Step Manager 中缩进显示。Create Step 对话框的 **Procedure type** 字段区分二者。
- **步序列限制**：第一步创建后，可选 procedure 列表只保留兼容类型（如首步为 Standard，则 Explicit 过程不再出现）。
- **Nlgeom**：控制几何非线性；Explicit 步默认 On、Standard 步默认 Off；一旦某步开启，后续步全部开启且不可关；linear perturbation 步不能改。
- **Step replacement**：Step→Replace；兼容的步相关对象复制到新步，不兼容的替换等效对象或 suppress/delete（message area 列出）；也可用同类型替换来**重置步默认值**。
- **输出请求传播**：general 步默认 field 请求传播到所有后续 general 步；linear perturbation 步只在**相同 procedure** 间传播；在序列开头插入新步不自动创建默认请求；删除含新请求的步会删除其传播。
- **Step control**：用 sensor 监视仿真状态，达阈值时终止步/分析或调整时间增量。

## 命令与 API（界面操作路径）

- **Step→Create**：命名（唯一，不能叫 Initial）→ 选插入位置 → 选 General/Linear perturbation → 选 procedure → Continue 进 **Edit Step** 对话框。
- **Step Manager**（Step→Manager）：列 Name / Procedure（含稳态/瞬态标记）/ Nlgeom / Time（默认 1.0）；底部按钮创建/编辑/替换/删除；可 suppress/resume 步（步相关属性随步抑制，恢复时各属性保持原状态）。
- **输出请求**：Step→Output→**Field Output Requests / History Output Requests**（各有 Manager：创建/编辑/复制到其他步/改名/删除/suppress/resume，控制跨步传播）；编辑器含 **Domain**（输出区域）、**Frequency**（时间间隔/增量/末增量/时间点和 Explicit 的每时间增量）、**Element output position**、**Output Variables** 列表。注意：变量对单元类型无效时 Abaqus 分析中会移除该变量。
- **Integrated output section**：Step→Output→Integrated Output Sections；默认锚在全局原点不随面运动，可给 reference point 跟踪面平均运动（参考点不得连到模型其他部分）；用于接触面合力等 history 输出。
- **Restart requests**：Step→Output→Restart Requests；Standard 默认不写、Explicit 默认每步首尾写；可设频率与 overlay（只保留每步一个增量，减文件）；`abaqus restartjoin` 可提取重启数据。
- **Diagnostic printing**：Step→Output→Diagnostic Print；逐迭代诊断写入 .sta/.msg 等文件；不影响 ODB 中的诊断信息。
- **DOF monitor**：Step→Output→DOF Monitor；选点（set 或视口拾取）+ 自由度 + 显示/打印频率；提交作业后自动生成该自由度随时间曲线的新视口。
- **ALE adaptive meshing**：Step→Other→ALE Adaptive Mesh Domain（每步只能一个域）；Step→Other→ALE Adaptive Mesh Controls / Constraint；仅 Coupled temp-displacement、Dynamic Explicit、Dynamic Temp-disp Explicit、Soils、Static General 步可用；只动节点不改拓扑。
- **General solution controls**（Step→Other→General Solution Controls，仅 general Standard 步）与 **Solver controls**（迭代线性求解器，仅 Static General/Linear perturbation/Visco/Heat transfer/Geostatic/Soils）。

## 常见误区
- **乱改 solution controls**：默认适合多数非线性分析；不当修改会大幅增加计算时间或导致结果不准——仅供有经验的分析者。
- **步替换后不验证**：replace 会 suppress/delete 不兼容对象，替换后应写 inp（Job 模块）检查属性、单元类型、初始步边界是否仍有效。
- **序列首插步期望自动输出请求**：不自动创建，须手动建或从后续步移动。
- **大模型用默认全场输出 + 高频 frame**：ODB 会非常大；限制 Domain 与频率。
- **线性摄动步中改 Nlgeom**：不允许。

## 要点速记
1. 初始步放全程有效的边界条件与相互作用；分析步序列按"载荷历史"组织。
2. 步抑制是排除某步分析的快速手段，恢复后属性回到原状态。
3. 输出请求传播规则 general 与 perturbation 不同，排错先想传播链。
4. 每步只能定义一个 ALE 域，且只在五类步中可用。
5. 重启文件大时开 overlay 选项只保留每步一个增量。
6. Step Manager 的 Nlgeom/Time 列是最常用的步属性速查位。

## 关联
- **ch029**：Edit Step 对话框与各 procedure 的具体配置。
- **ch030**：buckling/稳态动力学等更多 procedure 与输出/ALE 详细操作。
- **ch003**：step-dependent manager 通用机制（suppress/resume/传播）。
- **外部概念**：abaqus restartjoin、sensor、*.sta/*.msg 文件。
