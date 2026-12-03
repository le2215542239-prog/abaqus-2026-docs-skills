# Chapter 036: Creating and analyzing a model using the Abaqus/CAE modules（24/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：检测接触的抑制创建与审查杂项、为检测对创建相互作用、connector 行为定义（elasticity/damping/friction 及切向行为/预定义参数/plasticity/damage 与演化/stop/lock/failure/reference length/time integration/表格设置/derived components/potentials）、connector 指派查询；Load 模块角色、prescribed condition 管理器与编辑器、符号颜色约定

## 核心要点
本章前半收尾 Interaction 模块（connector 各行为的详细配置），后半切入 **Load 模块** 基础。查本章的场景：给 connector section 添加弹性/阻尼/摩擦/塑性/损伤/限位/锁止/失效行为，以及开始施加载荷与边界条件。

## 关键概念
- **抑制创建**：候选表中右键行选 **Suppress**（行变灰）或点 Suppression 列单元格（绿勾=active、红 X=suppressed）；Resume 恢复。
- **Recalculate Separation**：右键接触对行，按 Mesh 或 Geometry 表示重算间距；也适用于表中已有相互作用。
- **Connector 行为通用界面**：Edit Connector Section→Add 选行为；**Force/Moment** 勾选可用 CORM 分量；**Coupling**：Uncoupled（各分量独立，如 D11、D22、D33）/ Coupled（含交叉项 D12 等）；非线性耦合可选 **Coupled on position / Coupled on motion**（可能需非对称求解器改善收敛）；同类行为分量不同定义须分开建多个。
- **Elasticity**：Definition 选 **Linear / Nonlinear / Rigid**。
- **Plasticity**：至少定义一种硬化——**Specify isotropic hardening**（Tabular 或 Exponential Law）/ **Specify kinematic hardening**（Half-cycle / Stabilized / Parameters）；可组合；coupled 塑性须在 Force Potential tab 定义至少一个 potential term。
- **Damage**：Initiation criterion：**Force**（给拉/压上下限）/ **Motion** / **Plastic motion**（须配塑性行为）；coupled 损伤须定义 connector potential；potential 至少两项时可给 Mode-Mix Ratio。
- **Damage evolution**：勾 Specify damage evolution → Evolution tab；Evolution type：**Motion**（Linear/Exponential/Tabular softening，给失效与起始的相对运动差）或 **Energy**（给失效时耗散能）；Specify affected components；多行为组合方式 **Maximum / Multiplicative**。
- **Stop**：给各 CORM 的容许位置上下限（不同分量不同限须多个 stop）。
- **Lock**：Lock 字段选 **All**（任一判据满足锁全部）或 **Specify**；判据可按位置（Position Locking Criteria）或力/矩（Force/Moment Locking Criteria）。
- **Failure**：任一判据满足即失效（非全部）；Standard 中力/矩判据须有能产生力/矩的行为（如 elasticity）。
- **Reference Length**：给本构力/矩为零的参考长度/角度；不填则由初始构形决定。
- **Integration**：选 elasticity/damping/friction 的隐式或显式时间积分（仅 Explicit）。
- **Table Options tab**：统一或逐个行为设置 regularization（仅 Explicit）与 extrapolation；个别设置优先于全 section 设置。

## 命令与 API（界面操作路径）

- **Friction 行为**：Add→Friction → Friction model：**Predefined**（Abaqus 显示滑移方向）/ **User-defined**（自选 Slip direction：Specify direction 或 **Compute using force potential**——须定义 potential term；每分量只允许一个摩擦行为）；Stick stiffness：Use default / Specify；**Tangential Behavior** tab：Friction formulation（如 Penalty）+ Friction Coeff 表（可加 slip-rate/contact-pressure 依赖）；预定义摩擦在 **Predefined Friction Parameters** tab 填几何常数与内力；用户定义在 **Contact Force** tab 选 Intrinsic/derived component。
- **查询 connector 指派**：Tools→Query→Interaction Module Queries→**Connector assignments** → 选 wire/attachment line 查看详情。
- **Load 模块**：Module 列表切到 Load；菜单含 Load/BC/Predefined Field/Load Case 等；**Load case** 用于 static perturbation 与 steady-state dynamic, direct 步。
- **Prescribed condition managers**：Load Manager / BC Manager / Predefined Field Manager / Load Case Manager——step-dependent，可 suppress/resume、复制到其他步。
- **创建 prescribed condition**：菜单 →Create → 命名选类型 → Continue → 选区域 → 编辑器填大小等；**connector 载荷/边界只能施加到有关联 connector section assignment 的 wire**（多选时各 wire 的 section 须有对应可用 CORM）；material flow 边界只能给 wire 端点。
- **符号约定**：集中力箭头黄色；平动自由度边界 sandy brown、转动 magenta；固定自由度的箭头无杆；符号大小一般与量级无关，analytical field 分布时按场值缩放。

## 常见误区
- **耦合行为不配求解器**：coupled elasticity/damping（Coupled on position/motion）引入非对称项，可能需在 step editor 启用非对称求解器。
- **每分量多个摩擦行为**：同一分量只允许一个 friction；多分量摩擦建多个行为。
- **损伤只给起始不给演化**：与材料损伤一样，起始后无退化；勾 Specify damage evolution。
- **plastic motion 起始不配塑性**：该判据必须搭配 plasticity 行为。
- **把 connector 载荷加到无 assignment 的 wire**：不允许，先做 connector section assignment。

## 要点速记
1. connector 行为按"Add→选类型→勾分量→选耦合→填表"流程逐个堆叠。
2. 非线性耦合优先 Uncoupled 简化；必须耦合时考虑求解器设置。
3. 硬化至少选一种；组合各向同性+随动对应 Half-cycle/Stabilized 试验数据。
4. stop/lock/failure 是机构建模三件套：限位、锁定、失效分离。
5. 检测接触先 Suppress 不需要的对再统一创建，比事后删干净。
6. Load 模块善用 Amplitude/Analytical Field/Discrete Field 定义时间与空间变化。

## 关联
- **ch032**：connector section 编辑器结构与 assignment 创建。
- **ch031**：connector 概念与连接类型。
- **ch037+**：Load 模块载荷/边界/预定义场详细类型。
- **外部概念**：CORM、connector potential、Mode-Mix Ratio、CONWEP。
