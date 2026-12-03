# Chapter 035: Creating and analyzing a model using the Abaqus/CAE modules（23/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：fluid exchange/acoustic impedance/incident wave/actuator-sensor/fluid inflator/wear 属性、tie/rigid body/display body/coupling/adjust points/MPC/shell-to-solid/embedded region/equation 约束逐步定义、contact detection 的 Search Options/Names/Entities/Rules/Advanced 各 tab、搜索执行、视口确认、候选表布局、审查与修改接触对

## 核心要点
本章前半补齐相互作用属性定义，后半是 **约束逐步定义** 与 **contact detection 对话框各 tab** 的细节。查本章的场景：写约束定义、批量自动建 tie/接触对并精修。

## 关键概念
- **Fluid exchange property**：定义类型 **Bulk viscosity**（黏性+水动力阻力系数）/ **Mass flux** / **Mass rate leakage**（压差驱动，质量流率与压差绝对值从零起必须为正）/ **Volume flux** / **Volume rate leakage**；数据可随平均压力、温度、场变量变化。
- **Incident wave property**：填 Speed of sound in fluid 与 Fluid density；Definition：**Planar / Spherical / Diffuse（给 Seed number）/ Air blast / Surface blast**（CONWEP，需给 TNT 当量与单位换算系数）；Spherical 的传播模型：Acoustic（幅值∝1/距离）/ **UNDEX charge**（Physical/Material/Bubble Model 三 tab）/ Generalized decay（A、B、C 常数）。
- **Acoustic impedance property**：Data type 选阻抗（实部/虚部）或导纳；可频率相关。
- **Wear property**：接触面磨损属性。
- **约束编辑器颜色约定**：主/控制对象红高亮，次对象 magenta 高亮。

## 命令与 API（Constraint→Create 各类型要点）

- **Tie**：选主面（Surface 或 Node Region）→ 次面 → prompt 区可 **Switch Surfaces**（须同类型）互换；Discretization：**Analysis default**（Standard=面-面、Explicit=点-面）/ Node to surface / Surface to surface（优化应力精度）；可勾 Exclude shell element thickness；Position Tolerance：computed default / Specify distance；勾 **Adjust secondary surface initial position**（初始把次面节点移到主面）、Tie rotational/temperature/pore pressure/electric potential DOFs。批量建 tie 用 contact detection 工具。
- **Rigid body**：Region type 逐类添加——**Body**（单元区域）/ **Pin**（节点仅平动）/ **Tie**（节点平动+转动）/ **Analytical Surface**；选参考点；可勾 **Adjust point to center of mass at start of analysis**、Constrain selected regions to be isothermal（全耦合热-应力）。
- **Display body**：选 part instance；Motion control：**No motion**（默认）/ **Follow single point** / **Follow three points**（第一点=原点、第二=X 向、第三=X–Y 平面；三点须不共线且全程不共线）；跟随点须在非 display body 的其他实例上。
- **Coupling**：选控制点 + 约束区域；勾转动自由度；Translational/Rotational Coupling type：Continuum distributing / Structural distributing；Weighting method（Uniform 等）。
- **Adjust points**：把点移到指定面；⚠ 螺栓孔中心点作 attachment point 的装配紧固件模板不要用（会被错误移到孔周随机位置）。
- **MPC**：选控制点→选次节点区域（可跨实例）；MPC type：**Beam / Tie / Link / Pin / Elbow（ELBOW31/32 单元）/ User-defined**（子程序 MPC，选 DOF-by-DOF 或 Node-by-Node 编码模式 + Constraint type 整数）；可改 CSYS。
- **Shell-to-solid coupling**：选壳边面 + 实体面；两者须属不同实例（或壳边是实体模型中面区域）；CAE 仅在同部件内壳/实体截面近垂直且两侧有实体面时自动创建。
- **Embedded region**：选嵌入区（红）→ host 区（magenta）或 **Whole Model**；容差：Weight factor roundoff（默认 10⁻⁶）、Absolute exterior（默认 0=用 fractional）、Fractional exterior（默认 0.05，按 host 平均单元尺寸）；两 exterior 容差都给时取小者。
- **Equation**：表格每行一项：系数 + set 名 + 自由度 + ID；至少两项；首行 set 可多节点，后续 set 节点数须相等。

## 参考表（contact detection 对话框 tab）

| Tab | 关键选项 |
| --- | --- |
| Search Options | Search domain：Whole model / Instance（选实例）/ Displayed entities；Include pairs within separation tolerance |
| Names | Name prefix；toggle off Name each surface found 不建命名面；Create additional named surfaces：All main / All secondary / All 组合面 |
| Entities | Account for shell thickness and offset（默认开）；几何实体开关 Planar / Cylindrical/Spherical/Toroidal 等 |
| Rules | Use tie constraints when separation ≤ 阈值（默认关）；Set tie position tolerance to separation value when nonzero；Adjust separated interactions by the separation value |
| Advanced | Merge pairs when surfaces are within angle（默认 20°）；Include overclosed surfaces（默认开）；横向偏移面默认不成对 |

候选表列（可配布局）：Suppression、Name、Separation、Main/Secondary surface 与 instance 名、Type（interaction 或 tie）等；视口确认选项：Selected pairs（主红次 magenta）/ 单独主/次面 / Search domain / 组合高亮。修改接触对定义时可直接编辑各单元格参数。

## 常见误区
- **tie 主次面选反想重来**：用 prompt 区 Switch Surfaces（同类型才可用）。
- **display body 跟随点共线**：Follow three points 三点共线会使方向失效。
- **adjust points 用于孔中心 attachment**：点会被投到孔周随机位置——该场景禁用。
- **嵌入区节点在 host 外不报**：靠 exterior tolerance 控制；两个都给取小值。
- **检测规则默认全关**：Rules tab 的 tie 转换/容差规则默认 disabled，需要时显式开启。

## 要点速记
1. 批量 tie 优先走 contact detection + Rules 阈值规则，而不是手建。
2. 刚性体记得勾质心调整，避免参考点偏心引起虚假转动。
3. equation 约束各 set 节点数必须一致，先规划好 set。
4. 搜索域用 Displayed entities + display group 可大幅缩小检测范围。
5. 候选表 Separation 红 0=相交需处理；黑 0=恰好接触。
6. 每对接触创建前用视口高亮确认主/次面角色。

## 关联
- **ch031**：contact detection 算法与默认参数。
- **ch033**：相互作用的逐步定义。
- **ch036**：抑制相互作用、连接器行为细节。
- **外部概念**：CONWEP 爆炸载荷、UNDEX、*EMBEDDED ELEMENT、MPC 子程序。
