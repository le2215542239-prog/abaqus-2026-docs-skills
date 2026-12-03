# Chapter 39: Creating and analyzing a model using the Abaqus/CAE modules（27/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：边界条件编辑器（connector velocity/acceleration、base motion、secondary base motion、retained nodal DOFs、temperature、pore pressure、fluid cavity pressure、electric potential、magnetic vector potential、normalized concentration、acoustic pressure、connector material flow、Eulerian、Eulerian mesh motion、electric potential electrolyte、ion concentration）与预定义场编辑器（initial velocity、hardening、initial stress、geostatic stress、temperature、field variable、material assignment、initial state）

## 核心要点
本章覆盖 Load module 中其余边界条件（base motion、孔压、流体腔压力、电位、声压、Eulerian 流入/流出等）和全部 predefined field（初速度、硬化、初始应力、地应力、温度场、场变量、材料指派、initial state）的编辑器操作。查"某特殊 BC/初始场在 CAE 哪里建、填什么"时用本章。

## 关键概念
- **Base motion**：模态叠加类分析（modal dynamic、steady-state dynamic、random response）中对基础施加的运动；方向恒为全局 U1–U3/UR1–UR3，不受节点变换影响。绕非坐标原点旋转时需指定 **Center of rotation**。
- **Secondary base**：在 frequency extraction 步定义，把被驱动节点分组为次级基础，供后续含多个独立 base motion 的模态动态/稳态动态步引用。
- **标量类 BC 通用三件套**：Method（Specify magnitude / Fixed at current magnitude）→ Distribution（Uniform / User-defined DISP / analytical field）→ Magnitude + Amplitude。initial step 中 Magnitude 恒为零且字段不可用。
- **Eulerian 流入/流出条件**：Inflow: Free / None / Void；Outflow: Zero pressure / Free / Nonreflecting / Equilibrium；Flow type 可选 Inflow、Outflow 或 Both。
- **Predefined field 的 Status**（非创建步编辑时）：Propagated（保持上一步值，不可填数据）/ Modified（改定义）/ Reset to initial（重置回 initial step 定义）。

## 命令与 API
操作路径：BC 为 **Load module → Create Boundary Condition → Step → Category → Types for Selected Step → region → 编辑器**；预定义场为 **Predefined Field → Create**（或 toolbox 图标）。material assignment 与 initial state 场直接在 viewport 选 part instance。

## 代码示例
本章为 GUI 操作指南，无代码示例。

## 参考表

### 边界条件编辑器

| BC 类型 | Category | 关键字段 / 选项 | 注意事项 |
|---|---|---|---|
| Connector velocity / acceleration | Mechanical | 各相对运动分量（仅 wires 公共分量）；Distribution（Explicit 不可用）；DISP 子程序 | toggle on 后修改的值若再 toggle off 会丢失，重新打开恢复默认/传递值 |
| Base motion（Displacement/Velocity/Acceleration base motion） | Mechanical | Basic tab: Degree-of-freedom（全局方向）；Secondary base；Amplitude 曲线；Amplitude scale factor（默认 1.0）；Center of rotation | 稳态动态可切换 Define imaginary (out-of-phase) portion；random response 步在 Correlation tab 定义相关（Approach: Correlated / Uncorrelated / User（子程序 UCORR）；PSD 列选 PSD amplitude；Real/Imaginary 列填缩放因子） |
| Secondary base motion | Mechanical | 在 frequency extraction 步创建 | 配合后续多基础 modal dynamic / steady-state dynamic 使用 |
| Retained nodal DOFs | Mechanical | 勾选保留为 substructure 外部自由度的 DOF | 仅能在 Substructure generation 步创建 |
| Temperature | Other | Method + Distribution + Magnitude + Amplitude | 同标量 BC 三件套 |
| Pore pressure | Other | 超静孔压或总孔压 Magnitude | 无重力载荷时必须用超静孔压；有重力载荷时必须用总孔压 |
| Fluid cavity pressure | Other | 各步赋值 + Amplitude 控制变化率 | 与 fluid cavity interaction 关联，用于 fluid exchange 流量计算 |
| Electric potential | Electrical/Magnetic/Electrochemical | Magnitude + Amplitude；DISP | 热-电耦合、压电分析 |
| Electric potential electrolyte | Electrical/Magnetic/Electrochemical | 同上 | 热-电化学耦合分析 |
| Ion concentration | Electrical/Magnetic/Electrochemical | 同上 | 热-电化学耦合分析 |
| Magnetic vector potential | Electrical/Magnetic | 分量实部+虚部；User-defined: UDEMPOTENTIAL | 电磁分析 |
| Normalized concentration | Other | Magnitude + Amplitude；DISP | 质量扩散分析 |
| Acoustic pressure | Other | Magnitude + Amplitude；DISP | 声学介质区域 |
| Connector material flow | Other | 选 wire 端点；Magnitude；DISP（Standard） | 约束 connector 端点材料流量 |
| Eulerian | Mechanical | Flow type: Inflow/Outflow/Both；Inflow: Free/None/Void；Outflow: Zero pressure/Free/Nonreflecting/Equilibrium | 施加于 Eulerian 区域边界面 |
| Eulerian mesh motion | Mechanical | 指定跟随对象（Lagrangian 面或 Eulerian 材料实例）；约束 bounding box 收缩/膨胀/平移 | 仅可用于带 Eulerian section 的 part；不能用于 initial step；bounding box 不可视 |

### Predefined field 编辑器（均在 initial step 创建）

| 场类型 | Category | 关键字段 | 注意事项 |
|---|---|---|---|
| Velocity（初速度） | Mechanical | Distribution；Definition: Translational only / Rotational only / Translational & rotational；V1/V2/V3；Angular velocity + 旋转轴（3D: Axis point 1/2；2D: Axis point 绕 z 轴；轴对称: Axis radius） | 仅 initial step 可建/改；至少一个方向非零 |
| Hardening | Mechanical | Definition: Kinematic hardening / Crushable foam / Rebar（仅 Standard）/ Section points / User-defined（HARDINI，仅 Standard）；Number of backstresses（1–10，默认 1）；Data 表：Equiv Plast Strain、Vol Plast Strain、Rebar Layer Name、Section Point Number、Alpha 1_11…Alpha k_ij | 仅 initial step |
| Stress（初始应力） | Mechanical | 区域初始应力场 | 仅 initial step 可建/改 |
| Geostatic stress | Mechanical | 竖向应力随竖向坐标分段线性变化（3D/轴对称为 z 向，2D 为 y 向） | 仅 continuum 单元；Explicit 中梁/壳不能给随高程变化的初始应力 |
| Temperature | Other | 编辑器直接指定 / UTEMP / analytical / discrete field 时需选 region；其他分布在 prompt area 点 Done 用计算温度 | 非创建步用 Status: Propagated/Modified/Reset to initial |
| Field variable | Other | 同上模式；User-defined: UFIELD / VUFIELD | 同上 |
| Material assignment | Other | 选 Eulerian part instance 的区域，指定各 material instance 的体积分数百分比 | 每个 Eulerian instance 只能有一个该场，反之亦然；百分比不足 100% 时剩余为 void；未指派区域默认 void |
| Initial state | Other | Job name；Step: Last step / Specify；Frame: Last / Specify；Update reference configuration | 前一分析文件须在 CAE 启动目录；默认以原参考构型计总位移/应变，toggle 后改为以导入构型为参考；提交 job 时才真正导入，当前模型网格不更新 |

## 常见误区
- **Base motion 用局部方向**：base motion 方向恒为全局方向，节点变换不影响它。
- **在 initial step 给标量 BC 填 Magnitude**：该步 Magnitude 恒为零，字段不可用。
- **有重力载荷的渗流模型仍填超静孔压**：含 gravity 时 pore pressure BC 必须填总孔压。
- **期望 Eulerian mesh motion 的 bounding box 可视化**：它由 Abaqus 内部构造，CAE 中不可见。
- **initial state 导入后看不到网格变化**：导入在 job 提交时才发生，CAE 视图中模型不变，属正常。
- **material assignment 百分比不满 100% 当错误**：不足部分自动按 void 处理。

## 要点速记
1. 标量 BC 记三件套：Method → Distribution → Magnitude/Amplitude；Explicit 中无 Distribution。
2. 多基础模态叠加：先在 frequency 步建 secondary base，再在动态步引用。
3. 初速度、硬化、初始应力等场只能在 initial step 创建和编辑。
4. 地应力只适用于 continuum 单元；Explicit 中梁壳不支持随高程变化的初始应力。
5. Eulerian 流入/流出分开控制，非反射出流选 Nonreflecting。
6. 接力分析用 Initial state 场，注意文件目录与 Update reference configuration 的含义。

## 关联
- **ch037**：Load module 通用创建流程与符号含义。
- **ch038**：热/电/流体/质量扩散载荷与位移/速度类 BC。
- **外部概念**：模态叠加过程、random response 的 PSD 与 UCORR、Eulerian analysis、Initial Conditions。
