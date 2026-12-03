# Chapter 032: Creating and analyzing a model using the Abaqus/CAE modules（20/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Interaction 模块各 Manager 与编辑器（interaction/property/contact controls/initialization/constraint/connector section/assignment）、符号约定、创建 interaction/property/constraint 通用步骤、contact stabilization、connector 几何（Connector Builder / Wire Feature / Coincident Point Builder）、connector section 与 assignment、编辑作用区域、Special 菜单

## 核心要点
本章是 Interaction 模块的编辑器操作手册。查本章的场景：创建/编辑相互作用与约束、定义接触稳定化、搭建 connector（wire→section→assignment）的完整流程。

## 关键概念
- **Manager 家族**：Interaction Manager（step-dependent，可复制到其他步）、Interaction Property Manager、Contact Controls Manager、Contact Initialization Manager、Constraint Manager、Connector Section Manager、Connector Section Assignment Manager（只能 create/edit/delete）。
- **编辑器结构**：顶部显示当前步、名称与类型；contact property editor 与材料编辑器同构（菜单选 option → 出现在 Contact Property Options 列表 → 下半部填数据）。
- **符号约定**：interaction/constraint 在面上等间距显示符号；用 analytical field 的按场值缩放并标 +/−；connector 在 wire 第一点显方形、第二点显三角形，orientation 1 显 triad，connection type 标签在线中点。
- **Contact stabilization**：Edit Contact Stabilization 对话框；**Define new stabilization behavior** 或 **Reset values from previous steps**（抵消前步稳定化）；Zero stabilization distance（超出此间隙不施加）、Reduction factor（<1 逐增量减小阻尼，>1 不推荐）、Scale factor（法向）、Tangential factor（切向）、Amplitude envelope。
- **Contact initialization**：修改 general contact 默认的间隙/过闭合调整规则；大调整会导致网格畸变。

## 命令与 API（界面操作路径）

- **创建 interaction**：Interaction→Create → 命名、选 Step（Types for Selected Steps 列表随即刷新）→ 选类型 → Continue → 选区域（视口，可用 angle 方法；或 prompt 区 Sets/Surfaces 按钮从 Region Selection 选；默认自动创建 set/surface，可 toggle 关闭）→ 编辑器填数据 → OK。general contact 类型点 Continue 直接进编辑器。
- **创建 property**：Interaction→Property→Create → 选类型 → Continue 进对应编辑器。
- **Contact controls**：Interaction→Contact Controls→Create（仅面-面/自接触；⚠ 高级用户功能，非默认值可能增加计算量/引发收敛问题）。
- **创建 constraint**：Constraint→Create → 命名选类型 → Continue → 选区域 → 编辑器。
- **编辑作用区域**：Interaction/Constraint→Manager → 双击创建步的单元格或点 Edit → 编辑器中 **Edit Region** 重新选区；只能在**创建步**改区域。
- **Connector 几何三种入口**：
  - **Connector Builder**（Connector→Builder）：一次完成 wire+可选参考点+section+两端方向；选两点（可 Connect to Ground 接地一端，不能两端都接地）；可交换端点；datum/interesting point 自动建参考点；CSYS 1 可选 Create CSYS on axis between points。
  - **Create Wire Feature**（Connector→Geometry→Create Wire Feature）：一次建多条 wire（disjoint/chained/接地）；建议同时创建默认 geometry set 供后续指派/载荷引用——修改 wire feature 时旧 wire 改名（如 OldWire-1-1）并 suppress，用默认 set 名可保住引用对象。
  - **Coincident Point Builder**：框选重合点对批量建 connector，可删行/交换点序。
- **Connector section**：Connector→Section→Create → 选 Category：**Assembled/Complex**（下拉选类型）或 **Basic**（Translational type ± Rotational type）或 **MPC**；对话框显示可用/约束 CORM；Continue 进编辑器 → **Add** 添加 behaviors（Behavior Options 列表管理，Delete 移除）；**Regularization**（Explicit 表格数据正则化，默认误差容差 0.03）与 **Extrapolation**（Constant 默认 / Linear）；Section Data tab 仅特定类型（Flow-Converter/Retractor 的 node b 材料流缩放因子；Slip Ring 的单位长度质量与接触角——Explicit 可选 Compute 自动算）。
- **Connector section assignment**：Connector→Assignment→Create → 选 wire/attachment line（只能装配级；每根 wire 只能关联一个 section）→ Section tab 选 section → **Orientation 1 / Orientation 2** tab 定两端方向（Datum CSYS List / 视口选取；可 Additional rotation angle + About axis；第二端可选 Use CSYS 1）；生成不可修改的 **tag** 标识串。
- **Special 菜单（Interaction 模块）**：**Inertia**（装配级点质量/转动惯量/热容/阻尼）、**Crack**（seam crack、contour integral、XFEM、VCCT）、**Springs/Dashpots**。

## 常见误区
- **改 wire feature 后引用失效**：不用默认 geometry set 选 wire 的 connector 载荷/边界会在修改后失效。
- **在非创建步改 interaction 区域**：编辑器不允许，只能改其他数据。
- **接触稳定化 reduction factor >1**：阻尼逐增量增大，不推荐。
- **connector 两端都接地**：不允许，只能一端 Connect to Ground。
- **大初始化调整**：contact initialization 只用于小间隙/小过闭合，大调整引起网格畸变。

## 要点速记
1. 相互作用对象 = interaction + property + （必要时）controls/initialization/stabilization，分头建再在编辑器里引用。
2. 大量相似 connector 用 Create Wire Feature + geometry set；零散单个用 Connector Builder。
3. connector section assignment 的 tag 不能改，用作追踪标识。
4. 区域选择默认沿用上次方法；切换点 prompt 区 Select in Viewport / Sets / Surfaces。
5. Explicit 的 connector 表格数据注意 Regularization 与 Extrapolation 默认行为。
6. 用 Help→On Context 点编辑器控件获取字段级帮助。

## 关联
- **ch031**：interaction/constraint 类型全景与 contact detection。
- **ch033**：general contact 与具体相互作用的逐步定义。
- **ch035**：约束逐步定义与 contact detection 选项。
- **外部概念**：CORM（components of relative motion）、attachment line、VCCT。
