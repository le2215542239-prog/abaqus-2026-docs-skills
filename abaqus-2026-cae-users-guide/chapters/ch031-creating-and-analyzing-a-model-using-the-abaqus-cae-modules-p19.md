# Chapter 031: Creating and analyzing a model using the Abaqus/CAE modules（19/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：solver controls、Interaction 模块角色、interactions 类型总览、interaction properties、constraints 类型总览、contact detection 工具（对话框/算法/扩展与合并/overclosure/自接触/壳/默认参数/容差/审查/保存/困难特征/限制）、connectors 概念（connection types、behaviors、friction、derived components 与 potentials）

## 核心要点
本章从 Step 模块收尾（Solver Controls Manager）进入 **Interaction 模块**：相互作用的类型全景、约束类型全景，以及 contact detection 自动搜索工具与 connector 概念。查本章的场景：决定用哪种 interaction/constraint、用自动接触检测建接触对、理解 connector 建模框架。

## 关键概念
- **Solver Controls**（Step→Other→Solver Controls→Customize）：每步可 Propagate from previous step / Reset defaults / Specify；参数 Relative tolerance、Max. number of iterations、ILU factorization fill-in level（0–3，仅 Geostatic/Soils）。
- **Interaction 是 step-dependent 对象**：创建时须指明在哪些步激活；有些只能在初始步（fluid cavity、cyclic symmetry、elastic foundation、actuator/sensor）。
- **Interaction property**：与 interaction 分离定义再引用——Contact（切向摩擦/法向行为/阻尼/热导/辐射/摩擦生热）、Film condition、Fluid cavity/exchange/inflator 等。
- **Contact detection**：两步流程——搜索候选 → 在 contact pair candidates 表中审查修改后再创建。默认扩展相邻面 20°、合并 20° 内接触对、消除不重叠面对；Separation 列红 0=相交（overclosed）、黑 0=恰好接触。
- **Connector 三件套**：wire feature（几何）+ connector section（连接类型+行为）+ connector section assignment（指派到 wire 并给端点局部方向）。
- **Connection types**：Basic（translational/rotational，可单用或一平一转组合）、Assembled（预定义组合）、Complex（不可组合）、MPC。
- **Connector behaviors**：Elasticity、Damping、Friction、Plasticity、Damage、Stop、Lock、Failure、Reference Length、Integration（仅 Explicit）。

## 命令与 API（界面操作路径）

- **Interaction 类型总览**（Interaction→Create）：General contact（全域单相互作用，每步只能一个激活；CAE 不支持 penalty stiffness scale factor 与 node-based surface）、Surface-to-surface / Self-contact、Pressure penetration（仅 Standard，须先建面-面接触定 main/secondary 面）、Fluid cavity（初始步定义，全程不可改）、Fluid exchange / Fluid inflator（安全气囊）、XFEM crack growth、Model change（单元移除/再激活；不能用于 Riks 与摄动步）、Cyclic symmetry（仅初始步）、Elastic foundation（仅 Standard，仅初始步，不可停用）、Cavity radiation（仅 Standard；全隐式或 surface radiation 近似——近似仅三维封闭腔、黑体假设）、Surface/Concentrated film condition 与 radiative（仅热传递/耦合步）、Standard-Explicit co-simulation（每模型一个，两模型设置必须一致，不传播）、Incident wave、Acoustic impedance、Actuator/sensor（仅 Standard，须 UEL 子程序）。
- **Constraint 类型总览**（Constraint→Create）：**Tie**（网格不同也能熔合两面）、**Rigid body**（区域绑定到参考点）、**Display body**（仅显示不参与分析，可固定或跟随节点）、**Coupling**（面运动耦合到单点）、**Adjust points**（把点移到指定面）、**MPC**、**Shell-to-solid coupling**（壳边-实体面）、**Embedded region**（嵌入 host 区域）、**Equation**（自由度间线性方程）。
- **Contact detection**：主菜单 Interaction→Find Contact Pairs（或 Constraint 检测）；填搜索域与 separation tolerance（默认按模型面尺寸算；应与预期位移同量级；范围 1×10⁻⁵–1×10⁵）；选项：Extend each surface found by angle（默认 20°）、Merge pairs when surfaces are within angle、Include opposing surfaces that do not overlap、Include pairs with surfaces on the same instance、Account for shell thickness and offset；Advanced tab 可把当前参数存为默认（存于 abaqus_2026.gpr；搜索域不保存，恒为 Whole model）。
- **候选表审查**：点单元格改参数；右键扩展选项与手动 Add；勾 Show previously created interactions and ties 显示已有；红色 0 表示过闭合须处理（contact adjustment 或 interference fit）。
- **默认参数**（Rules/Names tab 可调）：Type=Interaction、Sliding=Finite sliding、Discretization=**Surface-to-surface**（注意与传统编辑器的 node-to-surface 默认不同）、Adjust=Off/0（相交面）/On（tie）、Creation step=Initial、Surface smoothing=Automatic；命名规则 prefix-CPn-实例名。

## 常见误区
- **不审查候选表直接创建**：断开的面定义、过闭合与 enclosed face 都会导致收敛困难；创建前逐一目检。
- **主/次面自动指派盲目信任**：刚性面恒为 main；两变形面按网格粗细分（无网格信息按面积）；不考虑刚度差异——刚度悬殊时手动核对。
- **网格模型搜索**：导入网格常为单实例，须开启 same instance 搜索；重划网格后基于单元面的 surface 及相互作用全部失效。
- **壳法向不一致**：orphan 壳单元 SPOS 方向不一致会使扩展/合并失效。
- **层叠壳/薄板、大转动机构、凹面**：检测工具会给出多余或漏掉的接触对——限制搜索域、调扩展角，或手工 Add。

## 要点速记
1. 相互作用选类型先想"哪个分析产品 + 哪个步"可用。
2. general contact 与面-面/自接触可共存，但每步只能一个 general contact。
3. separation tolerance 宁小勿大：过大产生大量冗余接触对拖慢性能。
4. connector 建模先画 wire，再定义 section，最后 assignment 到 wire 并定端点方向。
5. 预定义摩擦每种连接类型只能一个；不够用时换 user-defined（Slip Ring 除外）。
6. 用 derived components + potentials 定义耦合摩擦/塑性/损伤行为。

## 关联
- **ch032**：Interaction 模块编辑器与管理器的具体操作。
- **ch033**：general contact 与各相互作用的逐步定义。
- **ch035**：tie/coupling 等约束的逐步定义与 contact detection 选项细节。
- **外部概念**：UEL 子程序、XFEM、CEL 分析、abaqus_2026.gpr 设置文件。
