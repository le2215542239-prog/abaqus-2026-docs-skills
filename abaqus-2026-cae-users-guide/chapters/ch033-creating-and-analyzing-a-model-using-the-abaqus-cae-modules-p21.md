# Chapter 033: Creating and analyzing a model using the Abaqus/CAE modules（21/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：crack/seam 建模、general contact 定义及属性/初始化/稳定化/面属性/formulation 指派、Standard/Explicit 面-面接触与自接触、interference fit、contact controls、fluid cavity/exchange/inflator 及其 activation、model change、Standard-Explicit co-simulation、pressure penetration、acoustic impedance、incident waves、cyclic symmetry

## 核心要点
本章是 Interaction 模块各相互作用类型的逐步定义指南，重点是 general contact 与面-面/自接触。查本章的场景：在 CAE 里建接触、流体腔、过盈配合、声学与循环对称边界。

## 关键概念
- **Seam crack**：Special→Crack；在面上生成重叠节点；seam 不能沿部件边界，须嵌入二维面或实体 cell；对 dependent 实例创建 seam 实际改的是原部件，影响全部实例；XFEM 不能用 seam crack。
- **General contact 域**：**All\* with self**（最简单，全域含自接触）或 **Selected surface pairs**（Edit Included/Excluded Pairs 对话框两列选面组合；(All\*)、(Self) 特殊项；多选生成全部组合；**排除优先于包含**；面顺序无关）。
- **Attribute Assignments**（编辑器底部）：Contact Properties（Global property assignment + Individual property assignments——个别指派优先于全局，重叠时**最后指派生效**）、Contact Initializations、Contact Stabilizations、Surface Properties、Contact Formulation。Standard 中仅属性与稳定化可在后续步修改，其余属性全程固定。
- **Standard 自接触编辑器**：离散化 Node to surface（Degree of smoothing；Use supplementary contact points：Selectively/Never/Always）或 Surface to surface（默认计入壳/膜厚度可 toggle 排除；Constraint position：Node centered/Face centered；Contact tracking：Single configuration (state)/Two configurations (path)；解析刚性面自接触须用 state-based；面-面离散不能用 "hard" pressure-overclosure）。
- **Explicit 接触**：mechanical constraint formulation 选 **Kinematic contact method**（predictor/corrector）或 **Penalty contact method**；可 toggle Active in this step。

## 命令与 API（界面操作路径）

| 类型 | 步骤要点 |
| --- | --- |
| General contact | Interaction→Create → 选步（Standard 仅初始步）→ General contact (Standard/Explicit) → Continue 进编辑器定域与指派；每步只能一个激活 |
| Surface-to-surface | Interaction→Create → Surface-to-surface contact → 选 main/secondary 面；Standard 编辑器有 **Interference Fit** 按钮 |
| Interference fit | Interference Fit 对话框：勾 Gradually remove secondary node overclosure during the step → **Automatic shrink fit**（仅第一 general 步，各节点允许过盈=初始穿透）或 **Uniform allowable interference**；Amplitude 选曲线（(Ramp)=步初施加线性降到零）；Magnitude at start of step；可给 Along direction 方向余弦 |
| Contact controls (Standard) | Stabilization：Automatic stabilization（可给 Factor）或 Stabilization coefficient；Tangent fraction、Fraction of damping at end of step、Clearance at which damping becomes zero；Augmented Lagrange：Stiffness scale factor（默认 1）、Penetration tolerance（Absolute 或 Relative 默认 0.001） |
| Contact controls (Explicit) | Global Search Frequency（默认自接触每 4 增量/面-面每 100 增量全局搜索）；可关 **Fast local tracking** 换保守搜索；Penalty stiffness scaling factor |
| Fluid cavity | 仅初始步；选 cavity point（参考节点，不连单元；对称模型须在对称轴上）+ 包围腔的面；全程不可改 |
| Fluid exchange | 初始步；To environment / Between cavities；选已有 Fluid cavity interaction 1（+2）；Fluid exchange property；Effective exchange area |
| Fluid exchange/inflator activation | 仅动态步激活；选 Amplitude、Delta leakage area、要激活的 exchange 列表；inflator activation 用 Inflation time amplitude + Mass flow amplitude |
| Fluid inflator | 初始步；选 cavity interaction + inflator property（气囊充气） |
| Model change | Region（Geometry/Skins/Stringers/Elements 区域）或 **Restart**（为重启动分析预留；首步停用接触对或首步后建接触对时不可用）；Deactivated/Reactivated in this step；再激活可勾 Reactivate elements with strain |
| Co-simulation | 仅 general static/implicit dynamic/explicit dynamic 步；选数据交换界面区域；不传播、每模型一个、两模型设置一致 |
| Pressure penetration | 仅 Standard；先建面-面接触；从 Contact interaction 列表选接触对；Penetration Regions 表逐行选 secondary/main 上的暴露区域/点 + 流体压力与临界接触压力；解析刚性 main 面时 main 列灰显 |
| Acoustic impedance | 仅含声学自由度的动态步；Definition 选 Tabular 或非反射边界：Planar / Improved planar（摄动步退化为 planar）/ Circular / Spherical / Elliptical / Prolate spheroidal（给半径或长半轴 a、偏心率、中心坐标、方向余弦） |
| Incident waves | 须先在 model attributes 里选 scattered/total wave formulation（全模型统一），再 Interaction→Create→Incident wave |
| Cyclic symmetry | 仅初始步；每模型一个；选对称面等 |

## 常见误区
- **general contact 在 Standard 非初始步创建**：不允许，只能初始步建、后续步改属性/稳定化。
- **域外个别属性指派**：落在 contact domain 外的指派被忽略。
- **Restart 型 model change 滥用**：首步有停用接触对或后续步新建接触对时不能用 Restart 定义。
- **面-面离散 + hard 接触**：Standard 中 surface-to-surface 离散不支持硬接触 pressure-overclosure。
- **cavity point 连到单元**：cavity point 必须是不连任何单元的参考节点。

## 要点速记
1. 接触域用 All* with self 起步，再用 Selected surface pairs 精化；排除优先。
2. 过盈配合优先 Automatic shrink fit（仅首 general 步）。
3. 接触不收敛时先查 initialization/adjustment，再考虑 stabilization，最后才动 contact controls。
4. fluid cavity → exchange/inflator → activation（动态步）的依赖链按顺序建。
5. 声学阻抗边界形状要与实际辐射面匹配，椭圆/球需给几何参数。
6. co-simulation 两模型的 interaction 设置必须逐字一致。

## 关联
- **ch031**：interaction 类型全景与 contact detection。
- **ch034**：foundation、cavity radiation、film/radiation 与接触属性选项细节。
- **ch032**：编辑器通用操作。
- **外部概念**：*CONTACT INITIALIZATION、augmented Lagrangian、scattered/total wave formulation。
